# From Rack to Tokens: Zero-Touch GPU Node Lifecycle and Queue-Driven Autoscaling for LLM Inference

Nov 23, 2026 · @Rahul

**Abstract.** This project builds the system that takes a GPU server from powered-off hardware to serving tokens, and back again. The source of truth is NetBox, which records every machine, interface, address and lifecycle state. Machines are controlled out of band through their baseboard management controllers (BMCs) over Redfish and IPMI. They network-boot over DHCP, PXE/iPXE, TFTP and HTTP, are registered in DNS, are imaged and joined to Kubernetes, and must pass burn-in before they receive work. A health subsystem watches GPU telemetry, and on a fault it drains, quarantines, repairs and returns nodes to service. On top of that fleet, a queue-driven autoscaler adds and removes serving capacity, including scale-to-zero and spot-instance drain, and accounts for cost per million tokens. The whole system runs on one workstation, using KVM virtual machines as servers with emulated BMCs; GPUs are simulated.

**Project 6 of 6** in the inference-systems series. It requires an Ubuntu workstation (16 GB RAM) with hardware virtualisation enabled for KVM (check with `kvm-ok`).

## 1. Problem and motivation

AI clouds and frontier labs operate fleets of thousands of GPU servers, and every hour a server is not serving is lost revenue. Bringing a server online, keeping it healthy and retiring it is now a dedicated engineering discipline. Recent postings make this explicit:

- Together AI asks for automated, zero-touch provisioning of GPU nodes from firmware and OS imaging through cluster join and validation, and lists PXE/iPXE, Redfish/IPMI and BMC experience ([posting](https://jobs.generalcatalyst.com/companies/together-ai-2/jobs/99550734-engineering-manager-kubernetes-bare-metal-infrastructure), [posting](https://jobs.generalcatalyst.com/companies/together-ai-2/jobs/86601899-junior-senior-staff-software-engineer-inference-compute-infrastructure-engineering)).
- Lambda's fleet roles list PXE, Redfish, IPMI, BMC, DHCP and DNS, NetBox or DCIM tooling, DPUs, and OS imaging ([posting](https://seedtable.com/jobs/40472)).
- Anthropic's Node Infra team owns ingestion, bring-up, health checking and automated repair across GPU, TPU and Trainium nodes ([posting](https://www.indexventures.com/startup-jobs/anthropic/staff-software-engineer-node-infra-5/)).
- OpenAI's Hardware Health team owns drain, quarantine, repair, RMA and return-to-service workflows ([posting](https://openai.com/careers/software-engineer-hardware-health-san-francisco/)).

Health matters as much as provisioning: one unhealthy GPU node can stall or fail a distributed job across many nodes ([NVIDIA Health Validation](https://docs.nvidia.com/health-validation/getting-started/overview.md)).

Above the fleet sits the serving layer. Kubernetes' default autoscaler scales on CPU and memory, which misrepresent load on a GPU-bound model server; the signal that tracks load is the request queue ([analysis](https://dev.to/soniarotglam/why-vllm-autoscaling-on-kubernetes-breaks-and-what-to-use-instead-1231), [vLLM Production Stack](https://docs.vllm.ai/projects/production-stack/en/latest/use_cases/autoscaling-keda.html)). In a real GPU cloud, scaling up does not create a virtual machine from nothing: it powers on and provisions a physical server. This project connects the two layers, so autoscaling decisions drive the real machine lifecycle and its real cold-start time.

## 2. Background

### 2.1 Out-of-band management: BMC, IPMI and Redfish

Every server has a **baseboard management controller (BMC)**, a small independent computer on the motherboard with its own network port. It works even when the server is off or its OS has crashed. Through it, software can power the machine on and off, choose the next boot device, read sensors (temperatures, fans, power), read the hardware event log, and update firmware.

- **IPMI** is the older binary protocol, driven with tools like `ipmitool` (`ipmitool -H <bmc> power on`).
- **Redfish** (DMTF standard) is the modern REST API: JSON over HTTPS. Resources live under `/redfish/v1/`; a server is a `ComputerSystem` under `/redfish/v1/Systems/<id>`. Power is changed with the `ComputerSystem.Reset` action; a one-time boot from the network is set by patching `Boot.BootSourceOverrideTarget` to `Pxe`.

### 2.2 Network boot: DHCP, PXE, iPXE, TFTP, HTTP and DNS

1. The server's firmware broadcasts a **DHCP** request. The DHCP server answers with an IP address plus the boot server (`next-server`) and boot file name.
2. The firmware's **PXE** client downloads a small boot program over **TFTP**.
3. That program is usually **iPXE**, which can fetch the rest over **HTTP**: a kernel and initramfs, and a per-machine script chosen by MAC address.
4. The installer runs unattended using a seed file (Ubuntu **autoinstall** with **cloud-init**), or an image-based flow writes a prebuilt disk image directly, which is faster and more reproducible.
5. **DNS** records (forward and reverse) are created for the host and its BMC so every component can find it by name.

### 2.3 Source of truth: NetBox and DCIM

**NetBox** combines **DCIM** (data-centre infrastructure management: sites, racks, devices, interfaces, cables) and **IPAM** (IP address management: prefixes, addresses, VLANs). It records the *intended* state of the infrastructure, and automation reconciles reality against it. Devices carry a status (planned, staged, active, failed, offline, decommissioning) that can drive workflows, and it exposes REST and GraphQL APIs and webhooks. A FOSDEM 2026 talk describes a zero-touch pipeline for an HPC site of about 100 racks, 150 switches and 300 nodes with NetBox as the source of truth ([slides](https://fosdem.org/2026/events/attachments/QTFECS-zero-touch-hpc-nodes/slides/266339/zero-touc_laolmdm.pdf)). **Drift detection** compares NetBox with what is actually observed and flags differences.

### 2.4 The machine lifecycle

A machine moves through a state machine: registered → inspected → available → provisioning → burn-in → ready → in service → draining → quarantined → repair → back to available, or decommissioned. Each transition has an owner, a timeout and a retry policy. Production tools implementing this include OpenStack Ironic and **Metal3** (Ironic for Kubernetes), **Tinkerbell** and Canonical **MAAS**.

### 2.5 GPU health

- **DCGM** (NVIDIA Data Center GPU Manager) provides passive health watches during jobs and active diagnostics at increasing levels of depth, covering PCIe, memory, thermal and NVLink faults ([DCGM docs](https://docs.nvidia.com/datacenter/dcgm/latest/learn/modules/health-monitoring.html)).
- **XID errors** are numbered GPU driver error events. DCGM maps XID 94 to a contained memory error and XID 95 to an uncontained one; AWS's node-repair guide simulates XID 79 to test automatic repair ([AWS](https://docs.aws.amazon.com/eks/latest/userguide/ml-validate-gpu-node-repair.html)).
- **Active checks** (DCGM diagnostics, GPU Burn stress tests, NCCL communication tests) run before handover or after a repair; **passive checks** watch telemetry continuously ([Together health checks](https://docs.together.ai/docs/health-checks)).
- **Automated remediation**: NVIDIA's NVSentinel watches for errors and can quarantine, drain, label or reset GPUs ([NVSentinel](https://docs.nvidia.com/nvsentinel/getting-started/overview/)). Together AI's auto-repair applies one rule: no repair without a failed health check behind it ([Together](https://together.ai/blog/auto-repair-for-together-gpu-clusters)).

### 2.6 Autoscaling the serving layer

Pod autoscaling changes replicas: **KEDA** feeds Kubernetes' HPA from external metrics such as queue depth and adds **scale-to-zero**. Node autoscaling changes machines: Cluster Autoscaler and **Karpenter** add nodes for Pending pods and remove empty ones. The basic queue rule is:

```latex
\text{desired replicas} = \left\lceil \frac{\text{queue depth}}{\text{target per replica}} \right\rceil
```

For **spot** capacity, the provider sends a notice about two minutes before reclaiming a machine. The correct response is to cordon the node, stop admitting work, finish or requeue in-flight requests through a `preStop` hook within `terminationGracePeriodSeconds`, and respect PodDisruptionBudgets ([Karpenter](https://karpenter.sh/v1.0/concepts/disruption/)).

### 2.7 Unit economics

```latex
\text{cost per 1M tokens} = \frac{\sum_{\text{machines}} \text{hours} \times \text{hourly price}}{\text{tokens served}} \times 10^{6}
```

Cost is read alongside a **service-level objective (SLO)**, for example p95 time-to-first-token under 2 s; **goodput** counts only requests that met it.

## 3. System design

The system has three layers: a virtual data centre, a fleet-lifecycle layer, and a serving layer. Each component is a separate service with its own tests.

**Layer 1: Virtual data centre**

1. **Servers.** Three or four KVM virtual machines (UEFI firmware via OVMF) on an isolated libvirt network with libvirt's own DHCP disabled. Each has a fixed MAC address and UUID and an empty disk, so it behaves like a newly racked server.
2. **BMCs.** `sushy-tools` exposes each VM as a Redfish `ComputerSystem` backed by libvirt, supporting power control and boot-source override ([sushy-tools](https://docs.openstack.org/sushy-tools/latest/user/dynamic-emulator.html)); NVIDIA uses the same emulator to test hardware discovery without physical BMCs ([NVIDIA](https://docs.nvidia.com/infra-controller/documentation/reference/development/testing-with-the-sushy-emulator)). `VirtualBMC` adds an IPMI endpoint per VM, so both protocols are exercised.
3. **Provisioning network services.** `dnsmasq` provides DHCP, TFTP and DNS on the provisioning network (alternatively Kea for DHCP and CoreDNS for DNS). `nginx` serves iPXE scripts, kernels, initramfs and disk images over HTTP.

**Layer 2: Fleet lifecycle**

4. **NetBox** (Docker Compose): site, rack, devices, interfaces with MAC addresses, BMC addresses, IP prefixes and reservations, device status, and custom fields for GPU model and count (simulated).
5. **Provisioning controller** (Python with `pynetbox` and `sushy`, or Go). A reconciliation loop reads desired state from NetBox and drives reality toward it: writes DHCP reservations and DNS records from NetBox data, renders a per-MAC iPXE script and cloud-init seed, sets one-time PXE boot and powers on through Redfish, waits for a phone-home callback from the installed OS, and updates NetBox status. Every step is idempotent, with timeouts and bounded retries.
6. **Cluster join and burn-in.** Installed machines run a k3s agent and join a k3s server, labelled and tainted as GPU nodes. A burn-in job (simulated GPU stress and an inter-node network test) must pass before the taint is removed and the node accepts work.
7. **Health subsystem.** A node agent exports simulated GPU telemetry using DCGM-exporter metric names (temperature, ECC error counts, XID events, NVLink state). A fault injector produces realistic failures. A remediation controller maps each fault to an action from a policy table and records the evidence for every repair.

**Layer 3: Serving and economics**

8. **Gateway, queue and workers.** An OpenAI-style gateway pushes requests to a Redis queue; workers are a timing-faithful simulator or `llama-server` with a small quantised model, exporting vLLM-named metrics such as `num_requests_waiting`.
9. **Autoscaling.** KEDA scales worker pods on queue depth, including to zero. A capacity autoscaler turns Pending pods into machine requests to the provisioning controller (power on and provision an available machine) and returns idle machines (drain, power off, mark available in NetBox). Cold start therefore includes real boot and provisioning time.
10. **Spot simulator and cost ledger.** Machines are tagged on-demand or spot with an hourly price; a chaos controller issues two-minute interruption notices; the ledger records machine-hours by type and tokens served.

## 4. Implementation plan

Fourteen milestones in four phases. Each phase ends with something demonstrable on its own.

**Phase A: Virtual data centre**

| # | Milestone | Tasks | Done when |
| --- | --- | --- | --- |
| M1 | Virtual servers | Install libvirt and QEMU/KVM; create an isolated network without DHCP; create 3 UEFI VMs with fixed MACs and UUIDs and empty disks | VMs start and fall through to network boot with nothing answering |
| M2 | Emulated BMCs | Run `sushy-emulator` against libvirt; add VirtualBMC per VM; write a small client for power, boot override and system inventory | `GET /redfish/v1/Systems` lists all VMs; Redfish and `ipmitool` both power a VM on and off and set one-time PXE boot |
| M3 | Source of truth | Deploy NetBox; model site, rack, devices, interfaces, MACs, BMC IPs, prefixes, status and GPU custom fields with a `pynetbox` import script; write a drift checker comparing NetBox with libvirt and Redfish | All inventory comes from NetBox's API; an injected mismatch (wrong MAC) is reported |

**Phase B: Zero-touch provisioning**

| # | Milestone | Tasks | Done when |
| --- | --- | --- | --- |
| M4 | Network boot | Configure dnsmasq for DHCP, TFTP and DNS; chainload iPXE; serve kernel and initramfs over HTTP; generate reservations and DNS records from NetBox | A VM PXE-boots to the installer and resolves by hostname |
| M5 | Unattended install | Ubuntu autoinstall with a per-MAC cloud-init seed (hostname, SSH key, k3s agent); then an image-based alternative that writes a prebuilt disk image | Hands-off install to a working host; install time recorded for both methods |
| M6 | Provisioning controller | Reconciliation loop: NetBox status `planned` triggers provisioning; Redfish boot and power; phone-home endpoint; status moves to `staged`, then `active`; retries, timeouts and structured logs | Changing one field in NetBox brings a blank VM to a joined Kubernetes node with no manual step; time-to-ready measured |
| M7 | Cluster join and burn-in | k3s server; join with labels and taints; burn-in job gating schedulability | A node becomes schedulable only after burn-in passes; a forced burn-in failure keeps it out |

**Phase C: Health and repair**

| # | Milestone | Tasks | Done when |
| --- | --- | --- | --- |
| M8 | Telemetry and fault injection | Node agent with DCGM-exporter-style metrics; injector for XID 79, 94 and 95, rising ECC counts, thermal throttling and NVLink-down; Prometheus alert rules | Each injected fault appears in Prometheus and fires its alert |
| M9 | Automated remediation | Policy table mapping fault to action (GPU reset, reboot via Redfish, re-image, decommission); cordon and drain respecting PodDisruptionBudgets; NetBox status set to `failed`, then back to `active`; escalation ladder; evidence record per repair | An injected fault takes the node out of service, repairs it, re-runs burn-in and returns it, fully automatically, with an audit trail |

**Phase D: Serving and economics**

| # | Milestone | Tasks | Done when |
| --- | --- | --- | --- |
| M10 | Serving path | Gateway, Redis queue, worker simulator, Prometheus metrics, Grafana dashboards | Requests flow end to end; queue, latency and throughput visible |
| M11 | Queue-based pod scaling | KEDA ScaledObject on queue depth; activation trigger for scale-to-zero; tuned polling and cooldown | Replicas follow a step load up and back to zero |
| M12 | Machine-level scaling | Capacity autoscaler requests machines from the provisioning controller and returns idle ones; optional warm pool of pre-provisioned machines | Machine count follows load; cold start measured from power-on to first token |
| M13 | Spot interruption and drain | Chaos controller; `preStop` drain; requeue; ledger by capacity type | Zero lost requests across 50 interruptions |
| M14 | Evaluation and report | Replay the workload trace through all policies; write-up, diagrams, reproduction script | Section 5 results reproducible with one command |

Resource budget (estimates): three VMs at 1.5–2 GB each, NetBox about 1.5 GB, k3s server about 1 GB, Prometheus, Redis and KEDA about 1 GB, roughly 10 GB in total. Reduce to two VMs if memory is tight, and run Phase D with the simulator workers rather than `llama-server`. Use current published GPU on-demand and spot prices from one provider in the cost model, with the date. Expected effort: six to eight weeks part-time.

## 5. Evaluation

**Fleet-lifecycle metrics**

| Metric | Definition | Why it matters |
| --- | --- | --- |
| Time-to-ready | Power-on to schedulable node, p50 and max | Capacity delay on every scale-up |
| Provisioning success rate | Successful runs ÷ attempts, with failure causes | Reliability of zero-touch flow |
| Mean time to detect | Fault injection to node cordoned | How long bad hardware keeps receiving work |
| Mean time to repair | Cordon to return-to-service | Capacity lost per fault |
| False-positive repairs | Repairs without a confirmed fault | Wasted capacity and trust |
| Drift incidents | NetBox-vs-reality mismatches found | Health of the source of truth |

**Serving and cost metrics:** cost per 1M tokens, idle GPU-hours, p95 and p99 time-to-first-token, SLO attainment and goodput, requests lost to interruptions, and scaling oscillation.

**Experiments.**

1. Installer-based vs image-based provisioning: time-to-ready and failure rate.
2. Parallel provisioning of one vs all machines at once: bottlenecks in DHCP, HTTP and the controller.
3. Fault-injection campaign across all fault types: detection time, repair time and correct action chosen.
4. Autoscaling policies (static, CPU-based HPA, queue-depth, scale-to-zero, spot mix) with real machine cold starts.
5. Warm-pool size vs cost: how many pre-provisioned idle machines minimise cost while meeting the SLO.

## 6. What you will learn and what it demonstrates

**What you will learn:**

- **Server hardware management.** What a BMC is, how IPMI and Redfish control power, boot order, sensors and event logs, and how to automate them.
- **The boot process end to end.** UEFI, DHCP options, PXE, TFTP, iPXE chainloading, kernel and initramfs, unattended installation and image-based provisioning.
- **Network services.** DHCP reservations, forward and reverse DNS, and how provisioning breaks when either is wrong.
- **Infrastructure as data.** Modelling a data centre in NetBox (DCIM and IPAM), driving automation from it, and detecting drift.
- **Controllers and reconciliation.** Writing idempotent control loops with state machines, timeouts and retries, the pattern behind Kubernetes operators.
- **GPU fleet health.** DCGM, XID errors, active vs passive checks, burn-in, and safe automated remediation.
- **Kubernetes operations.** Cluster bootstrap with k3s, labels and taints, cordon and drain, PodDisruptionBudgets, KEDA and node autoscaling.
- **FinOps.** Cost models, unit economics per million tokens, warm pools, and spot vs on-demand trade-offs read against an SLO.

**What it demonstrates to a reviewer:**

- You can take hardware from rack to service without manual steps, the core of fleet and compute roles at GPU clouds.
- You treat health and repair as automated, evidence-based systems rather than manual operations.
- You connect infrastructure decisions to cost and latency, the way platform teams are measured.

## 7. Extensions

- **Slurm.** Run a small Slurm cluster on the same VMs with prolog and epilog scripts that run health checks before and after each job, as many HPC and training clusters do.
- **Firmware lifecycle.** Model firmware versions in NetBox and orchestrate a rolling update through Redfish's `UpdateService`, one machine at a time, with health validation after each.
- **Production tool comparison.** Re-implement Phase B with Metal3 or Tinkerbell and compare against your controller.
- **Programmable data plane.** Write an eBPF/XDP load balancer in front of the workers. On the hardware side, DPUs such as NVIDIA BlueField run networking, storage and security services on the network card, programmed with the DOCA SDK; real DPU work needs the hardware, so the write-up should explain where a DPU would take over functions this project runs in software (overlay networking, storage access, isolation of tenant traffic).
- **Prefix-aware routing and disaggregated serving.** Route requests to workers holding their prompt prefix in cache (Project 3), and split prefill and decode into separately scaled pools.

## 8. Glossary and references

| Term | Meaning |
| --- | --- |
| BMC | Independent management controller on a server's motherboard |
| IPMI | Older binary protocol for BMC control |
| Redfish | DMTF REST/JSON standard for server management |
| Out-of-band management | Controlling hardware independently of its operating system |
| DHCP, DHCP reservation | Automatic IP assignment; a fixed address for a known MAC |
| PXE, iPXE | Firmware network boot; an extensible boot loader fetching over HTTP |
| TFTP | Minimal file transfer protocol used in PXE |
| Kernel, initramfs | Linux kernel and the small in-memory filesystem used at boot |
| Autoinstall, cloud-init | Ubuntu unattended install; first-boot configuration |
| Image-based provisioning | Writing a prebuilt disk image instead of installing |
| Forward and reverse DNS | Name to IP; IP to name |
| NetBox, DCIM, IPAM | Source-of-truth tool; data-centre and IP inventory |
| Source of truth, drift | Authoritative intended state; divergence from it |
| Reconciliation loop | Repeatedly moving actual state toward desired state |
| Zero-touch provisioning | Rack to service with no manual steps |
| Burn-in | Stress testing a node before it receives work |
| DCGM, DCGM exporter | NVIDIA GPU management and diagnostics; its Prometheus exporter |
| XID error | Numbered GPU driver fault event |
| Cordon, drain, quarantine | Block new work; move work off; hold for repair |
| RMA | Returning faulty hardware to the vendor |
| k3s | Lightweight Kubernetes distribution |
| KEDA, Karpenter | Event-driven pod autoscaler; node provisioner |
| Spot instance, interruption notice | Reclaimable discounted capacity; warning before reclaim |
| Warm pool | Pre-provisioned idle machines to hide cold starts |
| SLO, goodput | Latency target; throughput within it |
| DPU, DOCA | Programmable network processor (e.g. BlueField); its SDK |
| Metal3, Tinkerbell, MAAS, Ironic | Production bare-metal provisioning systems |

**References**

1. sushy-tools, *Virtual Redfish BMC*. [docs.openstack.org](https://docs.openstack.org/sushy-tools/latest/user/dynamic-emulator.html)
2. NVIDIA, *Testing hardware discovery with the Sushy BMC emulator*. [docs.nvidia.com](https://docs.nvidia.com/infra-controller/documentation/reference/development/testing-with-the-sushy-emulator)
3. FOSDEM 2026, *Zero-touch HPC nodes* (NetBox as source of truth). [slides](https://fosdem.org/2026/events/attachments/QTFECS-zero-touch-hpc-nodes/slides/266339/zero-touc_laolmdm.pdf)
4. NVIDIA DCGM, *Health monitoring*. [docs.nvidia.com](https://docs.nvidia.com/datacenter/dcgm/latest/learn/modules/health-monitoring.html)
5. NVIDIA NVSentinel. [docs.nvidia.com](https://docs.nvidia.com/nvsentinel/getting-started/overview/)
6. AWS, *Validate EKS node repair with XID injection*. [docs.aws.amazon.com](https://docs.aws.amazon.com/eks/latest/userguide/ml-validate-gpu-node-repair.html)
7. Together AI, *Health checks* and *Auto repair*. [docs](https://docs.together.ai/docs/health-checks), [blog](https://together.ai/blog/auto-repair-for-together-gpu-clusters)
8. vLLM Production Stack, *Autoscaling with KEDA*. [docs.vllm.ai](https://docs.vllm.ai/projects/production-stack/en/latest/use_cases/autoscaling-keda.html)
9. Karpenter, *Disruption*. [karpenter.sh](https://karpenter.sh/v1.0/concepts/disruption/)
10. NVIDIA Dynamo, *Planner*. [docs.nvidia.com](https://docs.nvidia.com/dynamo/latest/components/planner)
11. Job postings cited in Section 1: Lambda, Together AI, Anthropic, OpenAI (links inline).
