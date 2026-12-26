# Lesson 0008: Scheduling, Resources, Quotas & Autoscaling

> **Kubernetes Version Scope**: Covers upstream Kubernetes **v1.24–v1.32** (including `autoscaling/v2` HPA, `policy/v1` PDB, v1.30 GA for **Scheduling Gates**, and v1.32 alpha context for Pod-level resources and in-place Pod resize). Clearly separates **upstream Kubernetes** (`kube-scheduler`, `ResourceQuota`, `LimitRange`, `HPA`, `PDB`) from **add-ons and third-party tools** (`Metrics Server`, `VPA`, `Cluster Autoscaler`, `Karpenter`).

---

## 1. What Is It?

Every Pod tells Kubernetes how much CPU and memory it **needs** (`requests`) and the most it is allowed to **use** (`limits`). The **scheduler (`kube-scheduler`)** checks those numbers—plus node labels, taints, affinity, and spread rules—to pick the best worker node, while **quotas**, **disruption budgets**, and **autoscalers** control namespace budgets, safe maintenance, and automatic scaling.

* **Category**: Scheduling, Resource Management, Capacity Control & Autoscaling.
* **Problem It Solves**: Without these controls, Pods land on overloaded nodes, one noisy container starves its neighbours, the Linux kernel kills critical gateways at random when RAM runs out, and traffic spikes cause outages.
* **Where It Is Used**: Every workload in the cluster—for example, `APISIX` spread across `knode-02`..`knode-05`, `store-pg` on `mart-lab`, and the `mart-sales` / `mart-banking` services in `mart-app`.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      THE HOTEL BOOKING ANALOGY                          │
│                                                                         │
│ • Node                 = A hotel with a fixed number of beds (CPU/RAM). │
│ • Request              = The beds you BOOK. The front desk (scheduler)  │
│                          counts bookings, not who is currently asleep.  │
│ • Limit                = The maximum beds you may occupy. Exceed memory │
│                          limit ──> security throws you out (OOMKill).   │
│ • QoS Class            = Your guest tier. If the hotel runs out of room,│
│                          guests with NO booking (BestEffort) leave 1st. │
│ • nodeSelector/Affinity= "Book me a hotel that has a swimming pool."    │
│ • Taint / Toleration   = "VIP Staff Only" sign; you need a matching pass│
│ • Anti-Affinity        = "Never put two of our team in the same hotel." │
│ • ResourceQuota        = "Team Sales can book at most 20 beds total."   │
│ • LimitRange           = "Every guest must book at least 1 bed."        │
│ • PDB                  = "At most 1 guest may be checked out at a time."│
│ • HPA / VPA            = Book more rooms when busy / resize each room.  │
└─────────────────────────────────────────────────────────────────────────┘
```

**What this analogy shows**: Scheduling is about **reservations (`requests`)**, while Linux kernel enforcement is about **hard ceilings (`limits`)**. Mixing those two up is the root cause of almost every capacity surprise in Kubernetes.

```mermaid
flowchart LR
    P["New Pod (Pending)"] -->|"1. Check Quota & LimitRange"| ADM["API Admission"]
    ADM -->|"2. Check schedulingGates (v1.30 GA)"| Q["Scheduler Queue"]
    Q -->|"3. Filter (Fit + Labels + Taints)"| SC["4. Score (Best Node Rank)"]
    SC -->|"5. Bind spec.nodeName"| K["kubelet + Linux cgroups"]
    K -->|"6. Real CPU/RAM Metrics"| MS["Metrics Server (metrics.k8s.io)"]
    MS -->|"7. Adjust Replicas"| HPA["HPA (autoscaling/v2)"]
```

**How to read this diagram**: A new Pod first passes namespace `LimitRange` and `ResourceQuota` checks at admission. Next, if it has no `schedulingGates`, it enters the scheduler queue, gets **filtered** (drop nodes that cannot fit it), **scored** (rank surviving nodes), and **bound** to one node. Once running, `kubelet` enforces cgroup limits while **Metrics Server** feeds real usage to **HPA** to scale replicas up or down.

---

## 2. Why Do We Use It?

### Before vs. After

```
BEFORE (No requests/limits = "resources: {}", no anti-affinity, no PDB):
• Scheduler thinks every Pod costs 0 CPU and 0 RAM ──> packs onto full nodes.
• Node runs out of RAM ──> Pod is BestEffort ──> killed first (happened to APISIX!).
• One container burns 100% CPU ──> neighbours slow down without clear reason.
• Node drain kills all replicas at once ──> site downtime.

AFTER (Right-sized requests/limits + Spread + PDB + HPA):
• Scheduler reserves exact CPU/RAM ──> only places Pods where they actually fit.
• Memory pressure ──> Burstable/Guaranteed Pods are protected ahead of BestEffort.
• Replicas spread across knode-02..05; PDB guards drains; HPA follows traffic.
```

### Key Benefits
1. **Predictable placement**: A Pod only lands on a node that has enough unbooked capacity.
2. **Controlled failure**: Quality of Service (**QoS**) tiers decide *which* Pod dies first under memory pressure—not random chance.
3. **High availability during maintenance**: Pod Anti-Affinity, Topology Spread Constraints, and PodDisruptionBudgets (**PDBs**) keep services online while nodes reboot or upgrade.
4. **Automatic elasticity**: **HPA** adds replicas during peak hours and scales back down when traffic drops.

### When Should You Avoid Certain Features?
* **Avoid CPU limits on latency-sensitive gateways**: A CPU limit throttles the app even when the node has idle CPU cores. That is why `APISIX` on Paloma runs with **no CPU limit** (requests only).
* **Avoid HPA on single-writer databases**: Adding Postgres replicas with HPA does not work—`CNPG` manages `store-pg` replication itself.
* **Avoid `required` Pod Anti-Affinity when `replicas > eligible nodes`**: Extra Pods stay `Pending` forever. Even when `replicas == eligible nodes`, rollouts slow down because surge Pods have nowhere to land. Use `preferred` or `maxSurge: 0`.
* **Avoid VPA `Auto` mode on 1-replica apps**: VPA applies new resource sizes by evicting the Pod, which causes downtime if there is only one replica.

---

## 3. How Does It Work?

### 3.1 Scheduler Internals: Queue → Filter → Score → Bind

When you create a Pod, `spec.nodeName` is empty and its phase is `Pending`. Inside `kube-scheduler`, four steps happen:
1. **Scheduling Queue (and Scheduling Gates, GA v1.30)**:
   * New Pods enter the active queue. PriorityClasses put high-priority Pods ahead of low-priority ones.
   * **Scheduling Gates (`spec.schedulingGates`, GA in v1.30)**: If this list is non-empty, the Pod stays in `SchedulingGated` state and **does not even enter the scheduling cycle** until an external controller removes the gate. This saves scheduler CPU when waiting on external quotas or batch dependencies.
2. **Filtering (Predicates)**: Drops every node that cannot run the Pod:
   * Is the node `Ready` and schedulable (`spec.unschedulable` is `false`, i.e., not cordoned)?
   * Do the Pod's `requests` fit inside the node's remaining **Allocatable** CPU/RAM?
   * Does the node match `nodeSelector`, required `nodeAffinity`, required `podAffinity`/`podAntiAffinity`, and `topologySpreadConstraints` (`DoNotSchedule`)?
   * Does the Pod tolerate all node **Taints**?
   * If **zero** nodes survive filtering, the Pod stays `Pending` and gets a `FailedScheduling` event (or triggers **Preemption** if the Pod has a high `PriorityClass`).
3. **Scoring (Priorities)**: Ranks all surviving nodes from 0 to 100 using weighted rules:
   * `preferredDuringSchedulingIgnoredDuringExecution` weights
   * `topologySpreadConstraints` (`ScheduleAnyway`)
   * `ImageLocality` (prefers nodes that already cached the container image)
   * `NodeResourcesBalancedAllocation` / least-requested spread
4. **Binding**: Picks the highest-scoring node (ties broken randomly) and writes `spec.nodeName` via the API server. Only then does the `kubelet` on that node pull the image and start the container.
* **Custom Schedulers (`spec.schedulerName`)**: Defaults to `default-scheduler`. You can run a second scheduler (e.g., `my-batch-scheduler` or Kueue/Volcano) and set `schedulerName` on specific Pods so only that scheduler places them.

#### PriorityClasses & Preemption
* A **`PriorityClass`** (`scheduling.k8s.io/v1`) gives Pods an integer importance score (higher = more important; built-in `system-cluster-critical` is `2000000000`).
* If a high-priority Pod cannot fit anywhere, **Preemption** kicks out lower-priority Pods on a node so the high-priority Pod can start (respecting PDBs on a best-effort basis). Set `preemptionPolicy: Never` if you want a Pod to wait in line first without evicting running Pods.

#### Placement Controls Compared

| Control | Lives On | Meaning |
| :--- | :--- | :--- |
| **`nodeSelector`** | Pod | Simple key=value match: "Node must have these labels." |
| **`nodeAffinity`** | Pod | Advanced label match (`In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`) with hard (`required`) or soft (`preferred`) rules. |
| **`podAffinity` / `podAntiAffinity`** | Pod | Place near (`Affinity`) or away from (`AntiAffinity`) Pods matching a label, grouped by `topologyKey` (e.g., `kubernetes.io/hostname` or `topology.kubernetes.io/zone`). |
| **`topologySpreadConstraints`** | Pod | Keep replica counts balanced across nodes or zones within `maxSkew` (more flexible than anti-affinity when `replicas > nodes`). |
| **Taints & Tolerations** | Node (Taint) + Pod (Toleration) | Node says "Keep out unless you carry this pass." **Important**: A toleration *allows* a Pod onto a tainted node—it does **not** force or attract it there! |

* **Three Taint Effects**:
  * `NoSchedule`: New Pods without a matching toleration cannot land here. Running Pods stay.
  * `PreferNoSchedule`: Scheduler avoids the node if possible, but will place Pods there if no other node fits.
  * `NoExecute`: Blocks new Pods **and evicts running Pods** that lack a matching toleration (immediately, or after `tolerationSeconds`).
* **Cordoning (`kubectl cordon`)**: Sets `node.spec.unschedulable: true`. The control plane automatically adds taint `node.kubernetes.io/unschedulable:NoSchedule` so new Pods skip the node while existing Pods keep running.

---

### 3.2 CPU, Memory, Units, Throttling, OOMKill & QoS

#### Requests vs. Limits (Two Completely Separate Systems)

```
       REQUESTS (Scheduler Booking)                  LIMITS (Linux Kernel Enforcement)
  ┌────────────────────────────────────┐        ┌────────────────────────────────────────┐
  │ kube-scheduler sums requests on    │        │ kubelet configures Linux cgroups v2:   │
  │ each node against Allocatable.     │        │ • limits.cpu    ──> cpu.max (THROTTLE) │
  │ Never looks at real usage!         │        │ • limits.memory ──> memory.max (OOM!)  │
  └────────────────────────────────────┘        └────────────────────────────────────────┘
```

**What this diagram shows**: Requests are used **only by the scheduler** (and HPA utilization math, plus Linux CPU `cpu.weight` under contention). Limits are enforced **only by the Linux kernel** on the worker node.

#### Units: CPU Millicores & Memory Binary vs. Decimal
* **CPU (Compressible)**: `1` = 1 full vCPU core; **`100m`** = 100 millicores (0.1 core). If a container hits its CPU limit, the kernel slows it down (**throttling**) rather than killing it.
* **Memory (Incompressible)**: Memory cannot be "slowed down"—if a container tries to exceed its memory limit, the Linux kernel immediately kills the process with **OOMKill (Out Of Memory Kill, exit code `137` = 128 + SIGKILL 9)**.
  * **Binary units (use these!)**: `Ki`, **`Mi`** (mebibyte = 1024² bytes), **`Gi`** (gibibyte = 1024³ bytes).
  * **Decimal units (avoid mixing!)**: `M` (1000² bytes), `G` (1000³ bytes). `512Mi` ≈ `536.8M`.

#### Why CPU Limits Cause Latency Spikes (CFS Throttling)
The Linux **CFS (Completely Fair Scheduler)** enforces `limits.cpu` as a time budget inside every **100 ms** window (written to `cpu.max` in cgroup v2):

```
limits.cpu: 500m  ──>  cpu.max = "50000 100000"  (50 ms CPU time per 100 ms window)
[ 100 ms window ]
  ██████████░░░░░░░░░░░░░░░░░░░░  4 threads burn 50 ms in just 12.5 ms wall time!
  ▲                               Then ALL threads are FROZEN for the remaining 87.5 ms,
  │                               even if the node has 8 completely idle CPU cores!
```

**Why this matters**: Average CPU in `kubectl top` looks low (`150m`), yet `p99` request latency spikes to 90+ ms because threads wait for the next 100 ms refill. Removing `limits.cpu` (while keeping `requests.cpu` so CFS weights protect fair share) eliminates this throttling!

#### QoS Classes (Who Dies First When RAM Runs Out?)
Kubernetes assigns every Pod a **QoS (Quality of Service)** class automatically at creation (it cannot be changed on a running Pod):

| QoS Class | Exact Rule | Linux `oom_score_adj` | Eviction / OOM Order |
| :--- | :--- | :---: | :--- |
| **`Guaranteed`** | **Every** container (including initContainers) sets CPU **and** memory `requests` AND `limits`, and `request == limit` for both. | `-997` | **Last** (almost never killed) |
| **`Burstable`** | At least one container sets a CPU or memory request/limit, but does not meet `Guaranteed`. | `2` to `999` | **Middle** (pods furthest over request go first) |
| **`BestEffort`** | **Zero** CPU or memory requests or limits on every container (`resources: {}`). | `1000` | **First** (first victim!) |

**Example Incident**: `APISIX` used to run with `resources: {}` (**BestEffort**, `oom_score_adj: 1000`) on overcommitted prod nodes—making the main API gateway the kernel's #1 choice to kill! Adding `requests: 250m / 512Mi` and `limits.memory: 2560Mi` (with **no CPU limit**) moved `APISIX` to **Burstable** with a guaranteed reservation.

#### Node Capacity vs. Allocatable, Pod-Level Resources, Ephemeral Storage & HugePages
* **Node `Capacity` vs. `Allocatable`**: `Capacity` is the raw hardware on the server (`knode-02` RAM/CPU). **`Allocatable`** is what Pods can actually book after subtracting `kube-reserved` (for kubelet/containerd), `system-reserved` (OS/systemd), and `eviction-hard` buffer (usually ~100Mi).
* **Container-level vs. Pod-level `resources` (v1.32 Note)**: Normally you set `resources` on each container (`spec.containers[*].resources`), and container resources are immutable once the Pod starts. Note two modern upstream developments: **Pod-level resources (`spec.resources`)** arrived as **Alpha in Kubernetes v1.32** (so multi-container Pods can share one Pod budget), and **In-Place Pod Resize** (Alpha v1.27+, advancing toward Beta) lets running containers resize CPU/memory without recreating the Pod when enabled. On standard v1.24–v1.32 clusters, changing `resources` triggers a rolling Pod replacement.
* **`ephemeral-storage` (`requests` / `limits`)**: Covers container writable layers, container logs, and `emptyDir` volumes. If a container exceeds `limits.ephemeral-storage`, the `kubelet` **evicts** the Pod!
* **`HugePages` (`hugepages-2Mi` / `hugepages-1Gi`)**: Pre-allocated large Linux memory pages that reduce CPU TLB (Translation Lookaside Buffer) misses for ultra-fast databases or DPDK packet engines. Rules: `requests` must equal `limits`, cannot be overcommitted, and cannot be used in `BestEffort` Pods.

#### `ResourceQuota` & `LimitRange` (Namespace Guardrails)
* **`ResourceQuota`**: Sets a **total ceiling** for an entire namespace (e.g., `mart-app` can book at most `4` CPU requests, `8Gi` RAM requests, `16Gi` RAM limits, and `20` Pods).
  * **Important Trap**: Once a `ResourceQuota` requires `requests.cpu` or `limits.memory`, any new Pod submitted **without** those fields is **rejected** at admission unless a `LimitRange` fills them in!
* **`LimitRange`**: Acts per-Pod or per-Container inside one namespace:
  * Injects **`defaultRequest`** and **`default`** limits if a developer forgets to write `resources:`.
  * Enforces **`min`** and **`max`** boundaries per container/Pod, and `maxLimitRequestRatio` to stop extreme overcommitment.

#### Node Pressure, Eviction & Overcommitment
* **Overcommitment**: Total `limits` on a node often exceed 100% of physical RAM (for example, Paloma prod runs ~141% memory limits; `mart-lab` hit **411%**!). This works because Pods rarely peak simultaneously—until they do.
* **Node Pressure & Eviction**: When free memory or disk drops below `kubelet` thresholds (`evictionHard`, default `memory.available<100Mi`, `nodefs.available<10%`), the `kubelet` marks Node Conditions (`MemoryPressure=True`, `DiskPressure=True`, `PIDPressure=True`) and evicts Pods (`status.phase: Failed`, reason `Evicted`). The node lifecycle controller then adds matching taints (like `node.kubernetes.io/disk-pressure:NoSchedule`, seen on `knode-02` during its disk pressure episodes).

---

### 3.3 Autoscaling & Voluntary Disruptions

#### Metrics Server (`metrics.k8s.io`)
Core `kube-apiserver` does **not** track live CPU/RAM usage. The **Metrics Server** (an official Kubernetes SIG add-on deployed in `kube-system`) scrapes each `kubelet` every 15–60s and exposes live metrics via an aggregated `APIService` (`metrics.k8s.io`) for `kubectl top` and **HPA**.

#### Horizontal Pod Autoscaler — HPA (`autoscaling/v2`, Upstream GA)
Every 15 seconds, `kube-controller-manager` runs the HPA control loop:
1. Reads current metric value (from `metrics.k8s.io` for CPU/Memory, `custom.metrics.k8s.io` via `prometheus-adapter` for RPS/latency, or `external.metrics.k8s.io` for NATS/SQS queue depth).
2. Computes: `desiredReplicas = ceil(currentReplicas * (currentValue / targetValue))`.
3. **10% Tolerance**: If the ratio is between `0.9` and `1.1`, HPA makes no change (prevents jitter).
4. **Scale-Down Stabilization (`stabilizationWindowSeconds`, default 300s)**: Keeps the highest recommended replica count from the last 5 minutes before shrinking, preventing rapid up/down flapping.
5. Clamps result between `minReplicas` and `maxReplicas`.
* **Crucial**: CPU/Memory `Utilization` targets measure a percentage **of the Pod's `request`**, NOT of the worker node! Without `resources.requests.cpu`, HPA prints `<unknown>` and refuses to scale.

#### Vertical Pod Autoscaler — VPA (`autoscaling.k8s.io/v1`, Third-Party/Separate Add-On)
**VPA** is **not** built into core Kubernetes; it is a separate Kubernetes Autoscaler add-on (`Recommender`, `Updater`, `Admission Controller`).
* **`updateMode: "Off"`**: Safest production mode! VPA observes usage and writes right-sizing advice into `status.recommendation` without touching running Pods.
* **`updateMode: "Auto"` / `"Recreate"`**: Updates Pod requests by **evicting** running Pods (unless paired with experimental in-place resize). Never run VPA and HPA on the **same** CPU or memory metric—they will fight each other!

#### Cluster Autoscaler vs. Karpenter (Node Provisioners — Third-Party / Cloud)
When HPA creates more Pods and nodes run out of room, Pods go `Pending`. Node autoscalers add new worker VMs—note that bare-metal `kubeadm` clusters (like Paloma `knode-01`..`06`) have fixed physical/VM nodes unless integrated with an infrastructure API:

| Feature | Cluster Autoscaler (CA) | Karpenter (AWS / Cloud Add-On) |
| :--- | :--- | :--- |
| **Upstream or Add-On?** | Separate SIG Autoscaling add-on | Third-party / CNCF open-source project |
| **How It Scales Nodes** | Adjusts existing Cloud Node Groups / ASGs (uniform VM sizes). | Provisions right-sized VMs **directly** via cloud APIs (no Node Groups needed). |
| **Speed & Flexibility** | ~2–5 minutes; bound to pre-defined Node Group shapes. | ~30–60 seconds; picks optimal CPU/RAM/Spot/Architecture per Pending Pod. |

#### PodDisruptionBudgets — PDB (`policy/v1`, Upstream GA)
A **PDB** protects applications during **voluntary disruptions** (`kubectl drain`, cluster upgrades, node scaling down):
* `kubectl drain` calls the **Eviction API**, which checks every matching PDB. If `ALLOWED DISRUPTIONS` is `0`, eviction is **blocked** until enough replicas are Ready elsewhere.
* **Involuntary disruptions** (hardware crash, power loss, kernel OOMKill, disk failure) **bypass PDBs** completely—nothing can stop a dead server!

---

## 4. Decision Tree

```
Setting CPU & Memory?
├── Memory: request = steady usage + safety margin; limit = comfortably above 30-day peak
├── CPU: ALWAYS set a request (for scheduler + CFS fair share + HPA)
│   ├── Latency-sensitive gateway / API (APISIX, mart-auth) ──> NO CPU limit
│   └── Batch job / untrusted / noisy tenant               ──> Set CPU limit
└── Must survive OOM before all normal apps? ──> requests == limits (CPU & RAM) ──> Guaranteed

Placing Pods on Nodes?
├── Specific node hardware/role? ──> Node label + nodeSelector / nodeAffinity
├── Keep OTHER apps off dedicated nodes? ──> Node Taint + Toleration + nodeAffinity
├── Keep replicas on separate nodes?
│   ├── Replicas < eligible nodes ──> required podAntiAffinity (or topologySpread maxSkew: 1)
│   ├── Replicas == eligible nodes ──> required + maxSurge: 0 (avoids slow surge waits)
│   └── Replicas > eligible nodes ──> preferred podAntiAffinity or topologySpreadConstraints
└── Hold Pod until external check passes (v1.30+)? ──> spec.schedulingGates

Autoscaling & Protection?
├── Stateless app with varying load ──> HPA (autoscaling/v2) + CPU request + PDB
├── Unsure what requests to set?    ──> VPA in updateMode: "Off" (read recommendations)
└── Multi-replica app needing uptime during drains ──> PDB (maxUnavailable: 1)
```

```mermaid
flowchart TD
    D1{"What problem are you solving?"}
    D1 -->|"CPU & Memory Sizing"| R1{"Latency-sensitive path?"}
    R1 -->|"Yes (Gateway / API)"| R2["Set CPU + RAM requests, RAM limit, NO CPU limit"]
    R1 -->|"No (Batch / Untrusted)"| R3["Set CPU + RAM requests AND limits"]
    D1 -->|"Pod Placement"| P1{"Dedicate node or spread replicas?"}
    P1 -->|"Dedicate Node"| P2["Taint Node + Toleration + nodeAffinity"]
    P1 -->|"Spread Replicas"| P3{"Replicas greater than nodes?"}
    P3 -->|"Yes"| P4["topologySpreadConstraints or preferred anti-affinity"]
    P3 -->|"No"| P5["required podAntiAffinity (+ maxSurge 0 if equal)"]
    D1 -->|"Scaling & Upgrades"| S1["HPA (autoscaling/v2) + PDB (policy/v1)"]
```

**How to read these trees**: Start with whether you are sizing containers, placing Pods across nodes, or scaling workloads. Notice that dedicating a node always needs **two** pieces (a taint to keep others out, plus `nodeAffinity`/`nodeSelector` to pull your workload in), while gateways avoid CPU limits to prevent CFS throttling.

---

## 5. Tradeoff Analysis

### CPU Limit vs. No CPU Limit (Requests Only)

| Dimension | With CPU Limit (`limits.cpu`) | Without CPU Limit (Request Only) |
| :--- | :--- | :--- |
| **Tail Latency (`p99`)** | Can spike due to CFS 100ms quota throttling even on idle nodes | Smooth; uses spare idle CPU freely |
| **Noisy Neighbour Protection** | Hard ceiling (`cpu.max`) | Protected under contention by CFS `cpu.weight` (from `requests.cpu`) |
| **QoS Class** | Can reach `Guaranteed` | `Burstable` at best |
| **Best For** | Batch jobs, CI runners, untrusted workloads | Gateways (`APISIX`), REST/gRPC APIs (`mart-sales`) |

### `podAntiAffinity` vs. `topologySpreadConstraints`

| Dimension | `podAntiAffinity` (`required`) | `topologySpreadConstraints` (`DoNotSchedule`) |
| :--- | :--- | :--- |
| **Rule Style** | Binary: "Never put two matching Pods on the same node/zone." | Skew-based: "Difference between fullest and emptiest node/zone ≤ `maxSkew`." |
| **When `replicas > nodes`** | Extra Pods stay `Pending` forever! | Places 2nd Pod on each node cleanly while staying balanced. |
| **Best For** | Strictly 1 Pod per node (e.g., 4 `APISIX` Pods on 4 workers). | General microservices scaling from 2 to 10+ replicas across 4 nodes. |

### HPA vs. VPA

| Dimension | HPA (`autoscaling/v2`) | VPA (`autoscaling.k8s.io/v1` Add-On) |
| :--- | :--- | :--- |
| **Upstream Built-In?** | **Yes** (part of `kube-controller-manager`) | **No** (separate add-on CRD) |
| **What Changes?** | Number of Pod replicas (`scale` subresource) | CPU & memory `requests` (and proportional `limits`) |
| **Disruption Risk** | Zero downtime (adds/removes replicas) | `Auto` mode evicts Pods to resize (unless in-place resize enabled) |
| **Best For** | Stateless apps (`mart-sales`, web APIs) | Sizing recommendations (`updateMode: "Off"`), single-instance/stateful advice |

---

## 6. Command Deep Dive (Human-Way CLI)

> **Human-Way Rules**: Every command below uses at most **one pipe** (`| grep`, `| head`, or `| tail`), **no `&&` chains**, **no loops**, **no `awk`/`sed`/`eval`**, and **no `$(...)` subshells**. Permanent changes in production go into the `manifests` Git repo for `ArgoCD` (`selfHeal` reverts manual edits). Pass `KUBECONFIG=` explicitly (`config2` = prod, `config3` = `mart-lab`).

### 6.1 Stage 1 — Inspection (Read-Only)

#### 1. Check how full a node is (booked requests vs. real usage)
```bash
KUBECONFIG=~/.kube/config2 kubectl describe node knode-02 | grep -A8 "Allocated resources"
KUBECONFIG=~/.kube/config2 kubectl describe node knode-02 | grep -E "Taints:|MemoryPressure|DiskPressure|PIDPressure"
```
* **What it does**: `describe node` sums all non-terminated Pod `requests` and `limits` on `knode-02` against `Allocatable`, and prints node `Taints` and pressure `Conditions`.
* **What you should see**:
  ```
  Allocated resources:
    (Total limits may be over 100 percent, i.e., overcommitted.)
    Resource           Requests      Limits
    --------           --------      ------
    cpu                2950m (73%)   6 (150%)
    memory             5870Mi (76%)  9100Mi (118%)
  ```
  Keep Requests under ~85% so a drained node's Pods still have somewhere to go.

#### 2. Check real live CPU & Memory usage (`kubectl top`)
```bash
KUBECONFIG=~/.kube/config2 kubectl top node
KUBECONFIG=~/.kube/config2 kubectl top pod -n mart-app --containers --sort-by=memory
```
* **What it does**: Queries `metrics-server` (`metrics.k8s.io`) for real cgroup usage right now.
* **What you should see**: Rows like `mart-sales-7d9...   sales   12m   180Mi`. Compare `180Mi` against the Pod's memory `request`: way lower means wasted reservations; way higher means risk of OOM/eviction.

#### 3. Check a Pod's QoS Class, Scheduling Events, and OOMKill history
```bash
KUBECONFIG=~/.kube/config2 kubectl describe pod <pod-name> -n mart-app | grep -E "QoS Class:|Reason:|Exit Code:"
KUBECONFIG=~/.kube/config2 kubectl get pods -A --field-selector=status.phase=Pending
KUBECONFIG=~/.kube/config2 kubectl describe pod <pending-pod> -n mart-app | tail -15
```
* **What it does**: Shows the Pod's computed `QoS Class` (`Guaranteed`, `Burstable`, or `BestEffort`), any `OOMKilled` (`Exit Code: 137`) in `Last State`, and `FailedScheduling` node-by-node breakdown for `Pending` Pods.
* **What you should see**: For `Pending` Pods: `0/5 nodes are available: 1 node(s) had untolerated taint {node-role.kubernetes.io/control-plane: }, 4 Insufficient memory.` Read it like a checklist—every node in the cluster is accounted for.

#### 4. Inspect Node labels, ResourceQuotas, LimitRanges, HPAs, and PDBs
```bash
KUBECONFIG=~/.kube/config2 kubectl get nodes -L apisix.paloma.example/l2
KUBECONFIG=~/.kube/config2 kubectl get resourcequota,limitrange -n mart-app
KUBECONFIG=~/.kube/config2 kubectl get hpa,pdb -A
```
* **What it does**: Checks node placement labels, namespace quota usage, HPA targets (`TARGETS cpu: 45%/70%`), and PDB `ALLOWED DISRUPTIONS`.
* **What you should see**: In `get pdb`, watch `ALLOWED DISRUPTIONS`. **`0` means `kubectl drain` will hang!** In `get hpa`, `<unknown>/70%` means metrics-server is down or the Pod has no CPU request.

### 6.2 Stage 2 — Probing the Metrics Pipeline

```bash
KUBECONFIG=~/.kube/config2 kubectl get apiservices | grep metrics
KUBECONFIG=~/.kube/config2 kubectl get --raw /apis/metrics.k8s.io/v1beta1/nodes | head -c 400
```
* **What it does**: Confirms the aggregated `metrics.k8s.io` API is healthy and serving JSON (`NodeMetricsList`)—the exact endpoint HPA reads.
* **What you should see**: `v1beta1.metrics.k8s.io   kube-system/metrics-server   True`. If it shows `False (MissingEndpoints)`, `kubectl top` and all CPU/memory HPAs will fail.

### 6.3 Stage 3 — Mutation (Emergency / Lab; Commit Permanent Edits to Git)

#### 1. Add or remove Node labels and Taints
```bash
KUBECONFIG=~/.kube/config3 kubectl label node knode-02 disktype=ssd
KUBECONFIG=~/.kube/config3 kubectl label node knode-02 disktype-
KUBECONFIG=~/.kube/config3 kubectl taint nodes knode-05 dedicated=db:NoSchedule
KUBECONFIG=~/.kube/config3 kubectl taint nodes knode-05 dedicated=db:NoSchedule-
```
* **What it does**: A trailing `-` removes the label or taint. Taints only affect new scheduling unless the effect is `NoExecute`.
* **What you should see**: `node/knode-02 labeled`, `node/knode-05 tainted`, `node/knode-05 untainted`.

#### 2. Safe Node Maintenance: Cordon, Dry-Run Drain, Drain, Uncordon
Step 1: Preview which Pods would move (safe read-only dry-run):
```bash
KUBECONFIG=~/.kube/config2 kubectl drain knode-03 --ignore-daemonsets --delete-emptydir-data --dry-run=server
```
Step 2: **Paloma Rule**: If `knode-03` holds the APISIX L2 VIP lease, remove its `apisix.paloma.example/l2` label first so the VIP moves cleanly (~15s).
Step 3: Drain the node (respects PDBs via the Eviction API):
```bash
KUBECONFIG=~/.kube/config2 kubectl drain knode-03 --ignore-daemonsets --delete-emptydir-data
```
Step 4: After maintenance, re-enable scheduling on `knode-03`:
```bash
KUBECONFIG=~/.kube/config2 kubectl uncordon knode-03
```
* **What you should see**: `node/knode-03 cordoned`, `evicting pod ...`, `node/knode-03 drained`, then `node/knode-03 uncordoned`.

#### 3. Clean up old `Evicted` / `Failed` Pods (⚠️ check logs first!)
```bash
KUBECONFIG=~/.kube/config3 kubectl get pods -n mart-app --field-selector=status.phase=Failed
KUBECONFIG=~/.kube/config3 kubectl delete pods -n mart-app --field-selector=status.phase=Failed
```
* **Warning**: This also deletes failed `Job` Pods—check them first if you still need their logs.

### 6.4 Stage 4 — Verification

```bash
KUBECONFIG=~/.kube/config2 kubectl rollout status deploy/apisix -n apisix --timeout=20m
KUBECONFIG=~/.kube/config2 kubectl get pods -n apisix -o wide
KUBECONFIG=~/.kube/config2 kubectl describe hpa mart-sales -n mart-app
```
* **What you should see**: `deployment "apisix" successfully rolled out`, `-o wide` shows one `APISIX` Pod per worker (`knode-02..05`), and `describe hpa` shows `AbleToScale True` and `ScalingActive True`.

### 6.5 Stage 5 — Low-Level OS Inspection (On a Worker Node via `ssh knode-02`)

Step 1: Find the container ID and its cgroup path:
```bash
sudo crictl ps --name apisix
sudo crictl inspect <container-id> | grep -i cgroupsPath
```
Step 2: Read cgroup v2 CPU throttling and memory OOM counters (replace `<cgroup-dir>` with the path under `/sys/fs/cgroup/`):
```bash
cat /sys/fs/cgroup/<cgroup-dir>/cpu.max
cat /sys/fs/cgroup/<cgroup-dir>/cpu.stat
cat /sys/fs/cgroup/<cgroup-dir>/memory.events
```
* **What you should see**:
  * `cpu.max`: `max 100000` (no CPU limit) or `50000 100000` (`500m` limit).
  * `cpu.stat`: `nr_throttled` and `throttled_usec`. If `nr_throttled / nr_periods` is over a few percent on an API/gateway, remove its CPU limit!
  * `memory.events`: `oom_kill 0` (or >0 if the kernel killed a process inside this container's cgroup).

Step 3: Check kernel OOM logs and process OOM score:
```bash
sudo journalctl -k | grep -i "Killed process"
cat /proc/<pid>/oom_score_adj
```
* **What you should see**: `Memory cgroup out of memory: Killed process ...` (cgroup hit its limit, not necessarily whole-node RAM exhaustion). `oom_score_adj` is `-997` for `Guaranteed`, `1000` for `BestEffort`.

> ### Advanced (optional)
> **Why the simple human command is normally enough**: `kubectl describe pod <pod> | grep -E "QoS Class:|Reason:|Exit Code:"` and `kubectl describe nodes | grep -E "Name:|Taints:"` give you the exact same facts without fragile syntax.
>
> If you want compact single-table views across all Pods or Nodes, use `custom-columns` or `jsonpath`:
> ```bash
> # QoS class and node for every Pod in apisix
> KUBECONFIG=~/.kube/config2 kubectl get pod -n apisix -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass,NODE:.spec.nodeName
>
> # Last exit reason and exit code for a restarting Pod
> KUBECONFIG=~/.kube/config2 kubectl get pod -n mart-app <pod> -o jsonpath='{range .status.containerStatuses[*]}{.name}{"\t"}{.lastState.terminated.reason}{"\t"}{.lastState.terminated.exitCode}{"\n"}{end}'
>
> # Taints across all nodes
> KUBECONFIG=~/.kube/config2 kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
> ```

---

## 7. Configuration Breakdown: Line by Line & Field-Level Reference

### 7.1 Pod Resources, Placement, Topology Spread, Scheduling Gates & Priority

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority-gateway
value: 1000000
globalDefault: false
preemptionPolicy: PreemptLowerPriority
description: "Used for critical ingress gateways like APISIX."
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: apisix-demo
  namespace: apisix
spec:
  replicas: 4
  selector:
    matchLabels:
      app: apisix
  template:
    metadata:
      labels:
        app: apisix
    spec:
      priorityClassName: high-priority-gateway
      schedulerName: default-scheduler
      # schedulingGates:         # GA in v1.30: holds Pod until gate is removed
      # - name: example.com/wait-for-quota
      nodeSelector:
        kubernetes.io/os: linux
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: node-role.kubernetes.io/control-plane
                operator: DoesNotExist
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: apisix
            topologyKey: kubernetes.io/hostname
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: ScheduleAnyway
        labelSelector:
          matchLabels:
            app: apisix
      tolerations:
      - key: dedicated
        operator: Equal
        value: gateway
        effect: NoSchedule
      containers:
      - name: apisix
        image: apache/apisix:3.9.0-debian
        resources:
          requests:
            cpu: 250m
            memory: 512Mi
            ephemeral-storage: 256Mi
          limits:
            memory: 2560Mi
            ephemeral-storage: 1Gi
```

* **`requests` (`250m` CPU, `512Mi` RAM) + `limits.memory` (`2560Mi`) with no `limits.cpu`**: Makes QoS `Burstable`, guarantees scheduler space, protects against memory leaks, and avoids CFS CPU throttling on the gateway.
* **`nodeSelectorTerms`**: Multiple terms are **ORed**; multiple `matchExpressions` inside one term are **ANDed**.
* **`podAntiAffinity` + `topologyKey: kubernetes.io/hostname`**: Keeps `APISIX` Pods on separate worker nodes.
* **`topologySpreadConstraints`**: Prefers (`ScheduleAnyway`) spreading replicas evenly across zones (`maxSkew: 1`).

#### Field-Level Reference: Scheduling & Resources

```yaml
FIELD: .spec.containers[*].resources.requests and .limits (cpu, memory, ephemeral-storage)
TYPE: Map of ResourceName to Quantity string
MEANING: requests reserve node capacity for scheduling (and set CPU fair-share weight); limits set hard kernel cgroup ceilings (CPU throttling, memory OOMKill, ephemeral-storage eviction).
EXPECTED VALUES: cpu in cores/millicores ("250m", "1"); memory and ephemeral-storage in binary units ("512Mi", "2Gi").
EXAMPLE: requests: { cpu: "250m", memory: "512Mi" }, limits: { memory: "2560Mi" }
WHY IT EXISTS: Separates placement reservations from runtime containment so clusters can safely overcommit idle limits without packing nodes beyond real steady demand.
OPERATIONAL USE: Always set CPU and memory requests; set memory limits above 30-day peak; omit CPU limits on latency-sensitive gateways/APIs unless strict multi-tenant capping is needed.
OUTPUT INTERPRETATION: "kubectl describe node" shows summed requests and limits under Allocated resources.
TROUBLESHOOTING: Pod Pending with "Insufficient memory" means requests don't fit (even if real usage is low). Exit code 137 OOMKilled means container hit limits.memory.
RELATED FIELDS: .status.qosClass, ResourceQuota, LimitRange
```

```yaml
FIELD: .spec.nodeSelector and .spec.affinity.nodeAffinity
TYPE: Map / NodeAffinity object
MEANING: Restricts which nodes a Pod may run on based on Node metadata.labels.
EXPECTED VALUES: nodeSelector is key: value pairs; nodeAffinity supports requiredDuringSchedulingIgnoredDuringExecution (hard) and preferredDuringSchedulingIgnoredDuringExecution (weighted 1-100 soft).
EXAMPLE: operator: DoesNotExist on key: node-role.kubernetes.io/control-plane
WHY IT EXISTS: Directs workloads to specific hardware (SSD, GPU, arch) or keeps app Pods off control-plane nodes.
OPERATIONAL USE: Use nodeSelector for simple exact matches; use nodeAffinity for NotIn/DoesNotExist or soft preferences.
OUTPUT INTERPRETATION: "IgnoredDuringExecution" means changing a node's labels later does NOT evict already-running Pods.
TROUBLESHOOTING: Pending with "node(s) didn't match Pod's node affinity/selector" -> Check "kubectl get nodes --show-labels" for typos.
RELATED FIELDS: .spec.tolerations, Node .metadata.labels
```

```yaml
FIELD: .spec.affinity.podAntiAffinity and .spec.topologySpreadConstraints[*]
TYPE: PodAntiAffinity object / Array of TopologySpreadConstraint
MEANING: Spreads matching Pods across failure domains defined by topologyKey (node hostname, rack, or cloud zone).
EXPECTED VALUES: topologyKey: "kubernetes.io/hostname" or "topology.kubernetes.io/zone". topologySpreadConstraints uses maxSkew (integer >= 1) and whenUnsatisfiable ("DoNotSchedule" or "ScheduleAnyway").
EXAMPLE: maxSkew: 1, topologyKey: kubernetes.io/hostname, whenUnsatisfiable: DoNotSchedule
WHY IT EXISTS: Prevents a single node failure or reboot from taking down all replicas of an application.
OPERATIONAL USE: Use required podAntiAffinity when strictly 1 replica per node is needed; use topologySpreadConstraints when replica counts may exceed node counts.
OUTPUT INTERPRETATION: Pending with "didn't match pod anti-affinity rules" means every eligible node already runs a matching Pod.
TROUBLESHOOTING: Slow rolling updates when replicas == eligible nodes -> Set Deployment strategy maxSurge: 0 or switch to preferred / ScheduleAnyway.
RELATED FIELDS: Deployment .spec.strategy.rollingUpdate.maxSurge
```

```yaml
FIELD: .spec.tolerations[*] and Node .spec.taints[*]
TYPE: Array of Toleration / Taint objects
MEANING: Node taints repel Pods; Pod tolerations permit (but do NOT attract) a Pod to schedule onto a tainted node.
EXPECTED VALUES: operator: "Equal" (matches key+value) or "Exists" (matches key, or all taints if key omitted); effect: "NoSchedule", "PreferNoSchedule", or "NoExecute" (with optional tolerationSeconds).
EXAMPLE: { key: "dedicated", operator: "Equal", value: "db", effect: "NoSchedule" }
WHY IT EXISTS: Dedicates nodes to special workloads (DBs, GPUs) and automatically pushes Pods off unhealthy or cordoned nodes.
OPERATIONAL USE: Always pair a taint + toleration with nodeAffinity if you want your Pod ONLY on that tainted node.
OUTPUT INTERPRETATION: "kubectl describe node" lists active taints (e.g., node.kubernetes.io/disk-pressure:NoSchedule).
TROUBLESHOOTING: Pending with "had untolerated taint" -> Either remove the unexpected node taint (like disk-pressure) or add the matching toleration.
RELATED FIELDS: Node .spec.unschedulable, .spec.affinity.nodeAffinity
```

```yaml
FIELD: .spec.priorityClassName and PriorityClass (.value, .preemptionPolicy)
TYPE: String / Integer / String
MEANING: Assigns scheduling queue priority and controls whether the scheduler may evict (preempt) lower-priority Pods to make room.
EXPECTED VALUES: PriorityClass.value up to 1,000,000,000 for user workloads; preemptionPolicy: "PreemptLowerPriority" (default) or "Never".
EXAMPLE: priorityClassName: high-priority-gateway
WHY IT EXISTS: Ensures critical gateways and databases get scheduled ahead of batch jobs during cluster congestion.
OPERATIONAL USE: Assign high PriorityClass to APISIX and CNPG; assign low priority with preemptionPolicy: Never to non-urgent batch jobs.
OUTPUT INTERPRETATION: Preempted Pods show "Preempted" in events before being replaced.
TROUBLESHOOTING: Referencing a non-existent priorityClassName causes Pod creation to be rejected immediately at admission!
RELATED FIELDS: PodDisruptionBudget
```

```yaml
FIELD: .spec.schedulerName and .spec.schedulingGates[*] (GA v1.30)
TYPE: String / Array of PodSchedulingGate { name: string }
MEANING: schedulerName chooses which scheduler places the Pod; schedulingGates holds a Pod out of the scheduling queue until all named gates are cleared.
EXPECTED VALUES: schedulerName defaults to "default-scheduler". schedulingGates is an array of unique gate names (e.g., "example.com/quota-check").
EXAMPLE: schedulingGates: [{ name: "paloma.example/wait-for-db" }]
WHY IT EXISTS: Custom schedulers support specialized batch/AI placement; schedulingGates stops kube-scheduler from wasting cycles retrying unready Pods.
OPERATIONAL USE: Gate Pods at creation via admission webhook/controller, then patch schedulingGates to empty when prerequisites finish.
OUTPUT INTERPRETATION: Gated Pods show status "SchedulingGated" instead of constantly generating FailedScheduling events.
TROUBLESHOOTING: Pod stuck in "SchedulingGated" -> Check which controller was supposed to remove the gate name.
RELATED FIELDS: .spec.nodeName
```

```yaml
FIELD: Node .spec.unschedulable, .status.capacity, and .status.allocatable
TYPE: Boolean / ResourceList / ResourceList
MEANING: unschedulable marks a cordoned node so new Pods skip it; capacity is raw hardware; allocatable is capacity minus kube/system/eviction reservations.
EXPECTED VALUES: unschedulable: true or false. capacity and allocatable report cpu, memory, ephemeral-storage, pods.
EXAMPLE: spec.unschedulable: true (set by "kubectl cordon knode-03")
WHY IT EXISTS: Lets admins safely drain nodes and keeps the scheduler from booking 100% of raw RAM (leaving room for kubelet and OS).
OPERATIONAL USE: Always compare Pod requests against Allocatable, not physical server RAM.
OUTPUT INTERPRETATION: "kubectl get nodes" shows "Ready,SchedulingDisabled" when unschedulable is true.
TROUBLESHOOTING: Forgot to "kubectl uncordon" after maintenance -> Remaining nodes fill up and new Pods go Pending!
RELATED FIELDS: Node .spec.taints[*] (node.kubernetes.io/unschedulable:NoSchedule)
```

---

### 7.2 `ResourceQuota` & `LimitRange` (`namespace-guardrails.yaml`)

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: mart-lab-quota
  namespace: mart-app
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "20"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: mart-lab-defaults
  namespace: mart-app
spec:
  limits:
  - type: Container
    defaultRequest:
      cpu: 100m
      memory: 128Mi
    default:
      memory: 512Mi
    min:
      cpu: 50m
      memory: 64Mi
    max:
      memory: 4Gi
```

* **Why pair them together?** `ResourceQuota` rejects any Pod that lacks `requests`/`limits` for quoted resources. `LimitRange` automatically fills in `defaultRequest` (`100m` / `128Mi`) and `default` limit (`512Mi` RAM) so Pods without explicit `resources:` still succeed and never run as `BestEffort`.

```yaml
FIELD: .spec.hard (ResourceQuota) and .spec.limits[*] (LimitRange)
TYPE: Map of ResourceName to Quantity / Array of LimitRangeItem
MEANING: ResourceQuota caps total resources across an entire namespace; LimitRange sets per-container/Pod defaults, min, and max bounds.
EXPECTED VALUES: ResourceQuota keys include requests.cpu, requests.memory, limits.cpu, limits.memory, pods, persistentvolumeclaims. LimitRange types: Container, Pod, PersistentVolumeClaim.
EXAMPLE: hard: { requests.cpu: "4", pods: "20" }
WHY IT EXISTS: Prevents one team or runaway deployment from exhausting cluster nodes in multi-team clusters (soft multi-tenancy).
OPERATIONAL USE: Inspect "kubectl describe resourcequota -n <ns>" to see Used vs Hard. Always pair a compute ResourceQuota with a LimitRange.
OUTPUT INTERPRETATION: ReplicaSet FailedCreate error: "exceeded quota: ..., requested: memory=256Mi, used: ..., limited: ...".
TROUBLESHOOTING: "must specify limits.memory" on Pod creation -> Namespace has a ResourceQuota requiring limits, and no LimitRange default exists!
RELATED FIELDS: .spec.containers[*].resources
```

---

### 7.3 `HorizontalPodAutoscaler` (`autoscaling/v2`), `VerticalPodAutoscaler` (Add-On) & `PodDisruptionBudget` (`policy/v1`)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: mart-sales
  namespace: mart-app
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: mart-sales
  minReplicas: 2
  maxReplicas: 6
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: apisix-pdb
  namespace: apisix
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app: apisix
```

#### Field-Level Reference: `HPA`, `VPA` (Add-On) & `PDB`

```yaml
FIELD: .spec.metrics[*], .minReplicas, .maxReplicas, .behavior.scaleDown.stabilizationWindowSeconds (HPA autoscaling/v2)
TYPE: Array / Integer / Integer / Integer
MEANING: Defines the target metric (Resource, Pods, Object, External), replica bounds, and how long HPA waits before shrinking replicas.
EXPECTED VALUES: Resource targets use Utilization (e.g., 70 = 70% of request) or AverageValue. stabilizationWindowSeconds defaults to 300 (5m) for scaleDown, 0 for scaleUp.
EXAMPLE: averageUtilization: 70, stabilizationWindowSeconds: 300
WHY IT EXISTS: Scales stateless workloads with real traffic while preventing rapid up-and-down flapping.
OPERATIONAL USE: Set minReplicas >= 2 for HA; ensure every container in the target Pod defines requests.cpu when scaling on CPU Utilization.
OUTPUT INTERPRETATION: "kubectl get hpa" shows TARGETS (e.g., cpu: 42%/70%). "<unknown>" means metrics-server is broken or CPU request is missing.
TROUBLESHOOTING: "describe hpa" shows ScalingActive: False -> Check metrics-server ("kubectl get apiservices | grep metrics") or Pod CPU requests.
RELATED FIELDS: .spec.scaleTargetRef, .spec.containers[*].resources.requests
```

```yaml
FIELD: .spec.targetRef and .spec.updatePolicy.updateMode (VerticalPodAutoscaler — Third-Party Add-On CRD)
TYPE: CrossVersionObjectReference / String
MEANING: Points VPA to a Deployment/StatefulSet and sets whether VPA only advises or actively evicts and resizes Pods.
EXPECTED VALUES: updateMode: "Off" (recommend only), "Initial" (apply only on Pod start), "Recreate" or "Auto" (evicts running Pods to resize).
EXAMPLE: updateMode: "Off"
WHY IT EXISTS: Helps engineers discover true CPU and memory requests from historical usage instead of guessing.
OPERATIONAL USE: Run VPA with updateMode: "Off", read "kubectl describe vpa <name>" Recommendations, then commit tuned values to Git.
OUTPUT INTERPRETATION: Recommendation shows Lower Bound, Target, Upper Bound, and Uncapped Target.
TROUBLESHOOTING: Pods randomly restarting during quiet periods -> VPA is in Auto/Recreate mode! Never run VPA Auto + HPA on the same CPU/memory metric.
RELATED FIELDS: .spec.resourcePolicy.containerPolicies[*]
```

```yaml
FIELD: .spec.minAvailable, .spec.maxUnavailable, and .spec.selector (PodDisruptionBudget policy/v1)
TYPE: IntOrString / IntOrString / LabelSelector
MEANING: Limits how many matching Pods may be voluntarily evicted at the same time (e.g., during kubectl drain).
EXPECTED VALUES: Use EITHER minAvailable OR maxUnavailable (integer like 1 or percentage like "25%"), never both.
EXAMPLE: maxUnavailable: 1
WHY IT EXISTS: Protects service availability during planned maintenance and cluster upgrades.
OPERATIONAL USE: Watch ALLOWED DISRUPTIONS in "kubectl get pdb -A"; keep it >= 1 during normal operations.
OUTPUT INTERPRETATION: ALLOWED DISRUPTIONS 0 means voluntary evictions are currently blocked.
TROUBLESHOOTING: "kubectl drain" hangs with "Cannot evict pod as it would violate the pod's disruption budget" -> A PDB has minAvailable == current replicas (e.g., 3 of 3).
RELATED FIELDS: Deployment .spec.replicas
```

---

## 8. What Can You Change? (Customization)

| Setting | Where to Change | Default | Blast Radius |
| :--- | :--- | :--- | :--- |
| **Container `requests` / `limits`** | Pod template `resources` (Git) | None (`BestEffort`) | **Medium**: Triggers rolling replacement of that Deployment. |
| **Node labels** | `kubectl label node` | Built-in `kubernetes.io/*` | **High**: Can move `APISIX` L2 VIP if `apisix.paloma.example/l2` changes! |
| **Node taints** | `kubectl taint nodes` | Control-plane taint only | **High**: Can make workloads `Pending` across the whole cluster. |
| **Anti-affinity `required` ↔ `preferred`** | Pod template `affinity` | None | **Medium**: Changes rollout speed and node-spread strictness. |
| **HPA `min`/`max`/target** | HPA manifest (`autoscaling/v2`) | — | **Low–Medium**: Too high `maxReplicas` can fill cluster nodes. |
| **PDB `maxUnavailable`/`minAvailable`** | PDB manifest (`policy/v1`) | None | **Medium**: Too strict (`0` allowed) blocks all node drains. |
| **Deployment `maxSurge`/`maxUnavailable`** | Deployment `strategy` | `25%` / `25%` | **Medium**: Controls rollout speed under strict anti-affinity. |
| **Kubelet eviction thresholds** | Kubelet config (`evictionHard`) | `memory.available<100Mi`, `nodefs.available<10%` | **High**: Node-wide eviction behavior under pressure. |

---

## 9. Troubleshooting Common Problems

### Scenario 1: Gateway at Risk — `APISIX` Running as `BestEffort` (Example Incident)
* **Symptom**: A cluster audit asks: "If `knode-03` runs out of RAM tonight, which Pod gets killed first?"
* **Gather**:
  ```bash
  KUBECONFIG=~/.kube/config2 kubectl describe pod -n apisix | grep -E "Name:|QoS Class:"
  KUBECONFIG=~/.kube/config2 kubectl describe node knode-03 | grep -A8 "Allocated resources"
  ```
* **Hypothesis**: `APISIX` has `resources: {}`, giving it QoS `BestEffort` (`oom_score_adj: 1000`). On overcommitted nodes (`Limits > 100%`), the Linux OOM killer picks `BestEffort` Pods **first**—taking down the entire API gateway!
* **Test**: On `knode-03`, inspect `cat /proc/<apisix-pid>/oom_score_adj` (prints `1000`). Check Prometheus history (`container_memory_working_set_bytes`): steady ~325 MiB, 30-day peak 841 MiB, CPU peak 0.32 cores.
* **Fix**: Set `requests: { cpu: 250m, memory: 512Mi }` and `limits: { memory: 2560Mi }` (with **no CPU limit** to prevent CFS throttling) in `apisix-values.yaml`, roll out, and confirm `QoS Class: Burstable`. (Remember to remove `apisix.paloma.example/l2` before rolling the VIP lease-holder node!)

### Scenario 2: `helm upgrade --wait` Times Out, Yet Rollout Succeeds (Example Incident)
* **Symptom**: `helm upgrade ... --wait` fails after 10 minutes with `context deadline exceeded`, even though the site is healthy (`HTTP 200`).
* **Gather**:
  ```bash
  KUBECONFIG=~/.kube/config2 kubectl rollout status deploy/apisix -n apisix
  KUBECONFIG=~/.kube/config2 kubectl get pods -n apisix -o wide
  KUBECONFIG=~/.kube/config2 kubectl describe pod -n apisix <pending-pod> | tail -10
  ```
* **Hypothesis**: `APISIX` has **4 replicas**, **4 eligible worker nodes** (`knode-02..05`), and **`required` `podAntiAffinity`**. Because default Deployment `maxSurge: 25%` creates a 5th surge Pod, there is **no 5th free node** for it to land on! The rollout has to terminate one old Pod first, wait for Ready, then repeat—taking ~14 minutes (longer than Helm's 10m timeout).
* **Test**: Watch `kubectl get pods -n apisix -w` and observe the serialized one-by-one node replacement.
* **Fix**: Use `kubectl rollout status` to verify completion; next time set `--timeout 20m` or configure `maxSurge: 0` / `maxUnavailable: 1` so no surge Pod waits for a non-existent 5th node.

### Scenario 3: `mart-lab` Pods Stuck `Pending` — "Insufficient memory" (Example Incident)
* **Symptom**: After adding a new microservice on `mart-lab`, the new Pod stays `Pending`.
* **Gather**:
  ```bash
  KUBECONFIG=~/.kube/config3 kubectl describe node | grep -A8 "Allocated resources"
  KUBECONFIG=~/.kube/config3 kubectl top pod -A --sort-by=memory | head -15
  ```
* **Hypothesis**: Memory requests are **92%** booked on a single 11.4 GiB lab node (and limits overcommitted to **411%**!). `store-pg` running 3 instances with prod-sized `shared_buffers: 2GB` consumes most of the memory requests.
* **Test**: Check `kubectl describe pod <pending-pod> -n mart-app | tail -10` → confirms `0/1 nodes are available: 1 Insufficient memory.`
* **Fix**: Reduce `store-pg` instances from 3 to 2 on `mart-lab` (and tune Postgres `shared_buffers` and memory requests down for lab size) to free booked requests.

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) | Human Command |
| :--- | :--- | :--- |
| `Pending`: `Insufficient cpu/memory` | Booked requests on nodes (not live usage) | `kubectl describe node <n> \| grep -A8 Allocated` |
| `Pending`: `didn't match pod anti-affinity` | Replicas vs eligible nodes + `maxSurge` | `kubectl get pods -n <ns> -o wide` |
| `Pending`: `untolerated taint` | Unexpected node taint (e.g. `disk-pressure`) | `kubectl describe node <n> \| grep Taints` |
| `SchedulingGated` | External gate controller hasn't cleared gate | `kubectl get pod <p> -o yaml \| grep -A4 schedulingGates` |
| Exit code `137`, Reason `OOMKilled` | Memory limit too low or memory leak | `kubectl describe pod <p> \| grep -A5 "Last State"` |
| High `p99` latency, low avg CPU | CPU limit causing CFS throttling | Check `nr_throttled` in node cgroup `cpu.stat` |
| HPA `TARGETS <unknown>` | `metrics-server` down or missing CPU request | `kubectl get apiservices \| grep metrics` |
| `kubectl drain` hangs on PDB | PDB has `ALLOWED DISRUPTIONS: 0` | `kubectl get pdb -A` |

---

## 10. Key Callouts & Pedagogical Drills

### ⚠️ Exam Alert (CKA)
* **`Guaranteed` QoS requires BOTH CPU and memory `requests` AND `limits` set equal on EVERY container.** If only one container omits a CPU limit, the whole Pod becomes `Burstable`! (If you set only `limits`, Kubernetes copies them to `requests` automatically.)
* **A toleration does NOT attract a Pod.** To dedicate a node exclusively, you need **both** a node Taint (keep others out) **and** `nodeSelector`/`nodeAffinity` (pull your Pod in).
* **HPA `averageUtilization` is a percentage of the Pod's `request`**, never of the node's total CPU!

### 🧠 Retrieval Practice
1. Which component uses `requests`, and which component enforces `limits`?
2. A container crashed with exit code `137`. How do you confirm whether it was an `OOMKill` versus a graceful-shutdown `SIGKILL` timeout?
3. You taint `knode-05` with `dedicated=db:NoSchedule` and add a matching toleration to `store-pg`. Why can `store-pg` still land on `knode-02`, and what field stops that?

### ⚡ Common Mistake
* Leaving `resources: {}` on important workloads because "the server has plenty of RAM right now." That tells the scheduler the Pod costs `0` (packing nodes dangerously tight) and marks the Pod `BestEffort`—making it the **first victim** killed by the kernel during memory pressure.

### 📋 Key Concept
* **Requests are for scheduling; limits are for kernel enforcement.** The scheduler never checks live usage (`kubectl top`), and the Linux kernel never checks cluster reservations. Nearly every scheduling or OOM bug happens when those two views drift apart.

### 💡 Pro Tip
* Size containers using 30-day Prometheus history instead of guessing: set `requests.memory` near steady working-set RAM plus margin, `limits.memory` safely above 30-day peak, and leave `limits.cpu` unset on latency-sensitive services (`APISIX`, APIs) while querying `container_cpu_cfs_throttled_periods_total`.

### 🔬 Hands-On Exercise (Lab Only — `mart-lab`)
Run on `~/.kube/config3` inside a throwaway namespace:
1. Create a test namespace:
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl create namespace oom-lab
   ```
2. Save this manifest as `hog.yaml`:
   ```yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: hog
   spec:
     restartPolicy: Never
     containers:
     - name: hog
       image: python:3.12-alpine
       command: ["python", "-c", "b=[]\nwhile True: b.append(bytearray(10*1024*1024))"]
       resources:
         requests:
           memory: 32Mi
           cpu: 50m
         limits:
           memory: 64Mi
           cpu: 50m
   ```
3. Apply it and wait ~10 seconds for Python to allocate past `64Mi`:
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl apply -n oom-lab -f hog.yaml
   ```
4. Inspect QoS Class, termination Reason, and Exit Code (**What you should see**: `QoS Class: Burstable`, `Reason: OOMKilled`, `Exit Code: 137`):
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl describe pod hog -n oom-lab | grep -E "QoS Class:|Reason:|Exit Code:"
   ```
5. Delete `hog` (QoS cannot change on a running Pod), edit `hog.yaml` so `requests.memory` is `64Mi` (equal to `limits.memory`), re-apply, and confirm `QoS Class: Guaranteed`:
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl delete pod hog -n oom-lab
   ```
6. Clean up when finished:
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl delete namespace oom-lab
   ```

---

## 11. Cheat Sheet

| Action | Human-Way Command |
| :--- | :--- |
| Node booked requests vs Allocatable | `kubectl describe node <node> \| grep -A8 "Allocated resources"` |
| Real CPU/RAM usage | `kubectl top node` / `kubectl top pod -n <ns> --containers --sort-by=memory` |
| Check QoS & OOMKill exit reason | `kubectl describe pod <p> -n <ns> \| grep -E "QoS Class:\|Reason:\|Exit Code:"` |
| Check Pending Pod failure reason | `kubectl describe pod <p> -n <ns> \| tail -15` |
| Add / remove Node label | `kubectl label node <n> k=v` / `kubectl label node <n> k-` |
| Add / remove Node taint | `kubectl taint nodes <n> k=v:NoSchedule` / `kubectl taint nodes <n> k=v:NoSchedule-` |
| Check `metrics-server` health | `kubectl get apiservices \| grep metrics` |
| Inspect Quotas, LimitRanges, HPAs, PDBs | `kubectl get resourcequota,limitrange,hpa,pdb -n <ns>` |
| Preview drain safely | `kubectl drain <n> --ignore-daemonsets --delete-emptydir-data --dry-run=server` |
| Drain & uncordon a node | `kubectl drain <n> --ignore-daemonsets --delete-emptydir-data` / `kubectl uncordon <n>` |
| Delete Failed / Evicted Pods | `kubectl delete pods -n <ns> --field-selector=status.phase=Failed` |
| Check cgroup throttling on worker node | `cat /sys/fs/cgroup/<cgroup-dir>/cpu.stat` |
| Check kernel OOM kills on worker node | `sudo journalctl -k \| grep -i "Killed process"` |

---

## 12. Assessment, Exercises & Answer Key

### A. Knowledge Check
1. Why can adding a CPU limit (`limits.cpu: 500m`) hurt `p99` response latency on `APISIX` even when `kubectl top` shows average CPU is only `150m` and the worker node is mostly idle?
2. Why does a namespace `ResourceQuota` that caps `requests.cpu` often cause existing developer Deployments to fail admission unless you also add a `LimitRange`?
3. Explain why `APISIX` running with 4 replicas and `required` `podAntiAffinity` across 4 worker nodes slows down rolling updates, even though 4 == 4.

### B. Command Practice (Predict First)
Predict what happens **before** reading the Answer Key:
1. A Deployment has `replicas: 3` and a `PodDisruptionBudget` with `minAvailable: 3`. You run `kubectl drain knode-03 --ignore-daemonsets`. What does `kubectl get pdb` show for `ALLOWED DISRUPTIONS`, and what will `drain` do?
2. A Pod has 2 containers: `app` has `requests = limits` for CPU and memory; `sidecar` has `requests = limits` for memory, and `requests.cpu: 50m` with **no** `limits.cpu`. What `QoS Class` does `kubectl describe pod` report?

### C. YAML / API Reading
Read this snippet from a Pod spec and answer the questions below:
```yaml
spec:
  schedulingGates:
  - name: paloma.example/wait-for-migration
  tolerations:
  - key: dedicated
    operator: Equal
    value: banking
    effect: NoSchedule
  topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app: mart-banking
```
1. Can `kube-scheduler` place this Pod onto `knode-02` right now (assuming `knode-02` has enough CPU/RAM)? Why or why not?
2. Once the gate is removed, does the `tolerations` block guarantee this Pod will land on the node tainted `dedicated=banking:NoSchedule`?
3. If there are 4 worker nodes (`knode-02..05`), `knode-02` and `knode-03` each already run 1 `mart-banking` Pod, and `knode-04` and `knode-05` run 0, where can a 3rd Pod land?

### D. Troubleshooting Scenario
**Symptom**: You create an HPA (`autoscaling/v2`) for `mart-profit` in `mart-app` targeting `averageUtilization: 65` CPU. After 5 minutes, `kubectl get hpa -n mart-app` shows `TARGETS cpu: <unknown>/65%` and replicas stay at `2`. You check `kubectl get apiservices | grep metrics` and it reports `v1beta1.metrics.k8s.io ... True`. Also, `kubectl top pod -n mart-app` prints real CPU numbers for `mart-profit`.

* **Hints (read before jumping to the solution!)**:
  1. `metrics-server` is clearly healthy (`APIService` is `True` and `kubectl top` works).
  2. Look closely at the formula HPA uses to convert millicores (`120m`) into a percentage (`65%`). What denominator is missing on `mart-profit`?

### E. Practical Challenge
Design a complete YAML solution for a critical service `mart-checkout` in `mart-app`:
1. A `LimitRange` in `mart-app` giving containers default `requests` (`100m` CPU, `128Mi` RAM) and default memory `limit` (`512Mi`).
2. A `Deployment` (`replicas: 3`) with:
   * `resources`: `requests` (`200m` CPU, `256Mi` RAM), `limits` (`1Gi` RAM, **no CPU limit**).
   * `topologySpreadConstraints` (`maxSkew: 1`, `topologyKey: kubernetes.io/hostname`, `whenUnsatisfiable: DoNotSchedule`) so replicas stay balanced across `knode-02..05`.
   * `nodeAffinity` (`required`) excluding `node-role.kubernetes.io/control-plane` (`DoesNotExist`).
3. A `PodDisruptionBudget` (`policy/v1`) ensuring at least `2` replicas stay up during node drains (`maxUnavailable: 1`).
4. An `HPA` (`autoscaling/v2`) scaling between `3` and `8` replicas at `70%` CPU utilization with a `300s` scale-down stabilization window.

### F. Competency Checklist
Before moving to Lesson 0009, confirm you can do all of the following:
- [ ] Explain why `requests` govern scheduling while `limits` govern Linux kernel cgroup throttling and OOMKill (`137`).
- [ ] Explain why CPU limits can trigger latency spikes via CFS 100ms quota throttling.
- [ ] Predict a Pod's `QoS Class` (`Guaranteed`, `Burstable`, `BestEffort`) and its eviction/OOM order.
- [ ] Choose properly between `nodeSelector`, `nodeAffinity`, `podAntiAffinity`, `topologySpreadConstraints`, and Taints/Tolerations.
- [ ] Diagnose `Pending` Pods (`FailedScheduling`), `<unknown>` HPA targets, and drains blocked by a `PDB`.
- [ ] Separate upstream Kubernetes features (`HPA`, `PDB`, `ResourceQuota`, `LimitRange`, `SchedulingGates`) from add-ons/third-party tools (`Metrics Server`, `VPA`, `Cluster Autoscaler`, `Karpenter`).

---

### Answer Key

#### Section A — Knowledge Check
1. Linux CFS enforces `limits.cpu: 500m` as a `50 ms` time budget per `100 ms` period. If `APISIX` handles a burst across 4 worker threads, it burns `50 ms` of CPU in ~12.5 ms of real time and gets **throttled (frozen)** for the remaining ~87.5 ms of that period—even if the node has idle cores. Short bursts don't raise 1-minute averages in `kubectl top`, yet they cause big `p99` latency spikes.
2. When a `ResourceQuota` restricts `requests.cpu` (or `limits.memory`), the API server **requires** every newly created Pod in that namespace to explicitly specify `requests.cpu` (or `limits.memory`). If a Deployment omits `resources:`, the ReplicaSet's Pod creation is rejected unless a `LimitRange` automatically injects `defaultRequest` / `default` values at admission.
3. Default Deployment rolling updates use `maxSurge: 25%` (which rounds up to **1 extra surge Pod** = 5 total Pods). With 4 worker nodes and `required` `podAntiAffinity`, the 5th Pod has **no node** where another `APISIX` Pod isn't already running, so it stays `Pending` until an old Pod is terminated first—serializing every step.

#### Section B — Command Practice
1. `ALLOWED DISRUPTIONS` is **`0`**. `kubectl drain` uses the Eviction API, which checks the PDB and hangs repeating `Cannot evict pod as it would violate the pod's disruption budget` until the PDB is relaxed (e.g., `maxUnavailable: 1`) or another replica is running.
2. **`Burstable`**. A Pod is `Guaranteed` **only** if **every** container has both CPU and memory requests and limits equal. One container missing a CPU limit drops the entire Pod to `Burstable`.

#### Section C — YAML / API Reading
1. **No.** Because `spec.schedulingGates` is non-empty (`paloma.example/wait-for-migration`), the Pod stays in `SchedulingGated` state and does not even enter the scheduler's active queue until a controller removes the gate.
2. **No.** A toleration only *permits* a Pod onto a tainted node—it does not attract it. Without `nodeSelector` or `nodeAffinity`, it can still land on untainted worker nodes.
3. Only **`knode-04` or `knode-05`**. Placing the 3rd Pod on `knode-02` or `knode-03` would create a count of `2` vs `0` (`skew = 2`), which breaks `maxSkew: 1` with `DoNotSchedule`.

#### Section D — Troubleshooting Scenario
* **Root Cause**: The `mart-profit` containers lack `resources.requests.cpu`. HPA calculates CPU utilization as `(actual CPU usage) / (requests.cpu)`. Even though `metrics-server` provides actual CPU usage, dividing by a missing request is undefined, so HPA prints `<unknown>/65%` and sets `ScalingActive: False`.
* **Solution**: Add `resources.requests.cpu` (e.g., `100m`) to `mart-profit` in Git, let ArgoCD roll it out, and HPA will compute the target percentage within ~1 minute.

#### Section E — Practical Challenge (Sample Solution)
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: mart-app-defaults
  namespace: mart-app
spec:
  limits:
  - type: Container
    defaultRequest:
      cpu: 100m
      memory: 128Mi
    default:
      memory: 512Mi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mart-checkout
  namespace: mart-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mart-checkout
  template:
    metadata:
      labels:
        app: mart-checkout
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: node-role.kubernetes.io/control-plane
                operator: DoesNotExist
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app: mart-checkout
      containers:
      - name: checkout
        image: git.paloma.example:5050/mart/checkout:v1.0.0
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            memory: 1Gi
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: mart-checkout-pdb
  namespace: mart-app
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app: mart-checkout
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: mart-checkout-hpa
  namespace: mart-app
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: mart-checkout
  minReplicas: 3
  maxReplicas: 8
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
```

#### Additional Multiple-Choice Review (With Wrong-Option Rationales)
1. **A service in `mart-app` has low average CPU (`150m`) in `kubectl top`, yet `p99` latency jumps during bursts. `requests.cpu` is `200m`, `limits.cpu` is `300m`, and `cpu.stat` shows `nr_throttled` rising fast. What is the best fix?**
   * A) Raise `requests.cpu` to `300m` and keep the limit.
   * **B) Remove `limits.cpu` (keep `requests.cpu`) so the app can use idle cores during bursts.**
   * C) Set `limits.memory` equal to `requests.memory` to make the Pod `Guaranteed`.
   * D) Add required `podAntiAffinity` so each replica gets its own node.
   * **Why B is right**: `nr_throttled` proves CFS is pausing the container inside 100 ms windows at its `300m` ceiling. Removing `limits.cpu` stops throttling while `requests.cpu` preserves fair-share CPU weight under contention.
   * **Why A, C, D are wrong**: **A** still keeps the `300m` limit that causes throttling. **C** changes memory, not CPU throttling (and omitting `limits.cpu` keeps it `Burstable`, not `Guaranteed`). **D** spreads Pods across nodes but does not remove each container's cgroup CPU ceiling.
