# Lesson 0003: Workload Controllers & Pod Lifecycle

---

## 1. What Is It?

A **Pod** is the smallest unit Kubernetes can schedule and run—think of it as a protective shipping box holding one or more tightly coupled containers that share the same IP address and storage volumes. A **Workload Controller** (such as a **Deployment**, **StatefulSet**, **DaemonSet**, **Job**, or **CronJob**) is the automated manager that creates, watches, scales, updates, and replaces Pods so you never have to baby-sit individual containers by hand.

* **Category**: Workload Orchestration / Application Lifecycle Management.
* **Problem It Solves**: Standalone Pods are **mortal**—if a server dies or a Pod gets evicted, a bare Pod is gone forever. Controllers watch your desired replica count 24/7, replace dead Pods automatically, roll out new versions with zero downtime, and clean up safely.
* **Where It Is Used**: Every real workload in Paloma (`mart-sales`, `mart-auth`, `mart-banking` as Deployments; `store-pg` and `nats` as StatefulSets; `cilium` and `signoz-otel-agent` as DaemonSets; DB migrations as Jobs; ClickHouse log cleanup as CronJobs).

```
+-----------------------------------------------------------------------+
|                    WHY YOU NEED CONTROLLERS OVER PODS                 |
|                                                                       |
|  BARE POD (Fragile):                                                  |
|    Pod dies or node reboots ──> Pod is GONE forever. Outage!          |
|                                                                       |
|  DEPLOYMENT CONTROLLER (Self-Healing):                                |
|    Deployment ("replicas: 3")                                         |
|         │ owns                                                        |
|         ▼                                                             |
|    ReplicaSet ("mart-sales-7f8b4c9d6")                                |
|         │ maintains 3 Pods                                            |
|         ├──> Pod-1 (Running)                                          |
|         ├──> Pod-2 (Crashed / Node Died) ──> Replaced automatically!  |
|         └──> Pod-3 (Running)                                          |
+-----------------------------------------------------------------------+
```

*Plain-text explanation*: You almost never deploy bare Pods in production. Instead, you create a **Deployment**, which creates and manages a **ReplicaSet**, which creates and watches your **Pods**. If one Pod dies, the ReplicaSet immediately notices `2 != 3` and creates a brand-new replacement Pod.

```mermaid
flowchart TD
    dep["Deployment (mart-sales — Manages Rollouts & Rollbacks)"] -->|"owns via ownerReferences"| rsNew["New ReplicaSet (mart-sales-5a3d2e1b — v2.2, 3 replicas)"]
    dep -->|"keeps at 0 for instant rollback"| rsOld["Old ReplicaSet (mart-sales-7f8b4c9d6 — v2.1, 0 replicas)"]
    rsNew -->|"owns (pod-template-hash: 5a3d2e1b)"| p1["Pod 1 (Running)"]
    rsNew -->|"owns (pod-template-hash: 5a3d2e1b)"| p2["Pod 2 (Running)"]
    rsNew -->|"owns (pod-template-hash: 5a3d2e1b)"| p3["Pod 3 (Running)"]
    pdb["PodDisruptionBudget (minAvailable: 2)"] -.->|"Protects during node drain"| p1
```

*Plain-text explanation*: Notice the three-tier hierarchy (`Deployment` → `ReplicaSet` → `Pod`). Each ReplicaSet gets a deterministic suffix (`pod-template-hash`) computed from its Pod template. When you update `mart-sales` from `v2.1` to `v2.2`, the Deployment creates a second ReplicaSet, gradually shifts Pods over, and keeps the old ReplicaSet scaled to `0` so `kubectl rollout undo` is instant.

---

## 2. Why Do We Use It?

### Before vs. After Workload Controllers

```
BEFORE (Bare Pods):
1. You create 3 Pods manually.
2. One node reboots for kernel patching -> 1 Pod disappears forever.
3. To upgrade from v1 to v2, you must delete old Pods (downtime!) and apply new YAML.

AFTER (Workload Controllers + PDBs + Probes):
1. Deployment declares "replicas: 3" and RollingUpdate rules.
2. Readiness probe ensures new Pods only get traffic once database/Consul connections are warm.
3. PodDisruptionBudget (PDB) stops "kubectl drain" from killing too many Pods at once.
4. Bad release? One command ("kubectl rollout undo") switches traffic back in seconds.
```

### Key Benefits
1. **Self-Healing & Scaling**: Controllers replace crashed Pods and let you scale from `3` to `10` replicas cleanly.
2. **Zero-Downtime Rolling Updates**: New Pods pass health checks *before* old Pods are shut down.
3. **Graceful Shutdown**: Pods get removed from Service endpoints and receive `SIGTERM` so in-flight HTTP/gRPC requests finish cleanly instead of dropping mid-flight.
4. **Right Tool per Workload Shape**: Stateless APIs (Deployments), ordered stateful clusters (StatefulSets), node agents (DaemonSets), one-off tasks (Jobs), and schedules (CronJobs) each get exact lifecycle guarantees.

### When Should You Use a Bare Pod?
* Almost **only** for quick one-off debugging (like running `kubectl run netshoot --rm -it --image=nicolaka/netshoot -- /bin/bash` to test DNS or TCP connectivity). Never for real services.

---

## 3. How Does It Work? (Pod Lifecycle & Controller Mechanics)

### 3.1 Inside a Pod & the 9-Step Creation Flow

Why does Kubernetes wrap containers in a **Pod** instead of running raw containers? Because a Pod lets helper containers (like a log shipper or proxy) live right next to your main app container on the **exact same node**, sharing:
* **Network (`NET` namespace)**: One Pod IP address; containers inside talk to each other over `localhost` (so two containers in the same Pod **cannot** listen on the same TCP port!).
* **Volumes (`MNT` namespace)**: Shared `emptyDir` or persistent volumes mounted into multiple containers.
* **IPC / UTS**: Shared memory and hostname.
* **Optional Shared PID (`shareProcessNamespace: true`)**: Lets containers see each other's OS processes.

**The 9-Step Pod Placement & Creation Flow**:
```
1. Engineer writes YAML (Pod or Deployment -> ReplicaSet creates Pod).
2. kubectl apply sends JSON over HTTPS to kube-apiserver.
3. kube-apiserver authenticates (AuthN), checks RBAC (AuthZ), runs mutating/validating admission.
4. kube-apiserver validates schema and saves the Pod to etcd (spec.nodeName is empty).
5. kube-scheduler watches for unscheduled Pods, runs Filtering (CPU/RAM/taints/selectors) and Scoring.
6. kube-scheduler binds the Pod to the winning node (sets spec.nodeName = "knode-03").
7. kubelet on knode-03 sees the newly assigned Pod via its Watch stream.
8. kubelet tells containerd (CRI) to create the pause sandbox, pull images, run initContainers, and start app containers.
9. kubelet runs startup/readiness/liveness probes and updates Pod.status back to kube-apiserver.
```

---

### 3.2 Pod Phases vs. Container States vs. Pod Conditions

Beginners often confuse **Pod Phase**, **Container State**, and **Pod Conditions**. They are three different layers:

1. **Pod Phase (`.status.phase`)** — high-level summary of the whole Pod:
   * `Pending`: Accepted by Kubernetes, waiting for scheduling (`FailedScheduling`) or waiting for image download/init containers.
   * `Running`: Bound to a node and at least one main container has been created (or is running/restarting). **Note**: `Running` does *not* automatically mean `Ready` for traffic!
   * `Succeeded`: All containers exited with code `0` and will not restart (normal for finished `Job` Pods).
   * `Failed`: All containers stopped and at least one exited with non-zero code (or was killed by the system).
   * `Unknown`: Control plane lost contact with `kubelet` on that node.

2. **Container State (`.status.containerStatuses[*].state`)** — exact status of *each* container inside the Pod:
   * `Waiting`: Not running yet—look at `.reason` (`ContainerCreating`, `ImagePullBackOff`, `ErrImagePull`, `CreateContainerConfigError`, **`CrashLoopBackOff`**).
   * `Running`: Executing normally (`startedAt` timestamp).
   * `Terminated`: Exited—check `.exitCode` and `.reason`!
     * `exitCode: 0` = clean exit
     * `exitCode: 1` (or `2`) = application runtime error (e.g., missing Consul config or DB unreachable)
     * `exitCode: 137` (`128 + 9`) = **`SIGKILL`** — check `reason: OOMKilled` (exceeded memory limit) or forced kill after `terminationGracePeriodSeconds`
     * `exitCode: 143` (`128 + 15`) = **`SIGTERM`** — graceful shutdown signal

   *Note on `CrashLoopBackOff`*: This is **not** a distinct error—it means the container starts, crashes quickly, `kubelet` restarts it, it crashes again, and `kubelet` waits exponentially longer between tries (`10s → 20s → 40s → 80s → 160s → 300s` max cap). Always check `kubectl logs <pod> --previous` and `Last State` in `kubectl describe pod`!

3. **Pod Conditions (`.status.conditions`)** — boolean readiness checklist (`True` or `False`):
   * `PodScheduled`: Scheduler picked a node.
   * `PodReadyToStartContainers`: Pod sandbox and networking are ready (K8s v1.28+ / v1.29+).
   * `Initialized`: All regular `initContainers` completed (`exit 0`), and all **native sidecar** `initContainers` have started cleanly.
   * `ContainersReady`: Every container in the Pod passed its `readinessProbe`.
   * `Ready`: Pod is allowed to receive traffic in Service `EndpointSlices`.

---

### 3.3 Init Containers vs. Classic Sidecars vs. Native Sidecars

Multi-container Pods follow three patterns:

1. **Classic `initContainers` (Run-to-Completion Setup)**:
   * Defined under `spec.initContainers` (without `restartPolicy: Always`).
   * Run **one by one in strict order** before main `spec.containers` start.
   * Every init container must exit with code `0` before the next starts. Ideal for waiting for Postgres (`store-pg`) or fetching initial setup files.

2. **Classic Sidecars (Pre-v1.28 Workaround)**:
   * Putting a log shipper or proxy in `spec.containers` alongside your main app.
   * **Problem**: Kubernetes starts all `spec.containers` in parallel (main app might crash before proxy is ready!), and in a **Job**, a forever-running sidecar container prevents the Job Pod from ever reaching `Succeeded`!

3. **Native Sidecars (`initContainers[*].restartPolicy: Always`)** — *Alpha v1.28, Beta enabled by default v1.29, GA v1.33*:
   * You place the sidecar inside `spec.initContainers` AND add **`restartPolicy: Always`** on that init container.
   * **Why this is huge**:
     1. **Starts first**: Kubernetes starts the native sidecar *before* main containers, and waits for its `startupProbe`/`readinessProbe` before starting the next container.
     2. **Stays running**: Unlike normal init containers, it keeps running alongside the main app for the Pod's whole life (and supports `livenessProbe`/`readinessProbe`).
     3. **Shuts down last**: On Pod termination, main containers shut down *first*, and the native sidecar shuts down *last* so logs and proxy connections are never cut off early.
     4. **Jobs finish cleanly**: When a Job's main container exits `0`, `kubelet` terminates the native sidecar automatically so the Job marks `Complete`!

```mermaid
sequenceDiagram
    participant K as kubelet
    participant I as Init Container (db-wait)
    participant NS as Native Sidecar (init + restartPolicy Always)
    participant M as Main App (mart-sales)

    K->>I: 1. Start regular Init Container
    I-->>K: Exits 0 (Completed)
    K->>NS: 2. Start Native Sidecar & wait until Ready
    NS-->>K: Running & Passed startup/readinessProbe
    K->>M: 3. Start Main App Container
    Note over NS,M: Both run together during Pod lifetime
    K->>M: 4. On Pod delete: SIGTERM Main App FIRST
    M-->>K: Main App exits cleanly
    K->>NS: 5. SIGTERM Native Sidecar LAST
```

*Plain-text explanation*: Native Sidecars give you deterministic startup ordering (`Init` → `Native Sidecar Ready` → `Main App`) and reverse shutdown ordering (`Main App stops` → `Native Sidecar stops`), solving both sidecar race conditions and hanging Jobs in modern Kubernetes (`v1.29+`).

---

### 3.4 Probes (`startupProbe`, `readinessProbe`, `livenessProbe`)

| Probe | Question Answered | What Happens If It Fails |
| :--- | :--- | :--- |
| **`startupProbe`** | "Has the app finished slow booting yet?" | Holds off `livenessProbe` and `readinessProbe` until startup succeeds. If `startupProbe` exhausts its `failureThreshold`, `kubelet` **restarts** the container. |
| **`readinessProbe`** | "Should users send traffic to this Pod right now?" | Pod stays `Running`, **`Ready` becomes `False` (`0/1`)**, and Pod IP is **removed from Service `EndpointSlices`** (no container restart!). |
| **`livenessProbe`** | "Is the app process wedged/deadlocked?" | `kubelet` **kills and restarts** the container (`RESTARTS` counter increments). |

*Supported probe checks*: `httpGet` (HTTP 200–399 = pass), `tcpSocket` (TCP handshake = pass), `exec` (command exits `0` = pass), and **`grpc`** (native gRPC health check protocol, GA in K8s v1.27+).

---

### 3.5 Graceful Shutdown Sequence (`SIGTERM`, `preStop`, `terminationGracePeriodSeconds`)

When a Pod is deleted (scale-down, rolling update, or `kubectl drain`), two tracks happen **in parallel**—and understanding this prevents 502/503 errors during deploys:

```
Time = 0s: Pod deletion begins (status = Terminating)
  │
  ├── Track A (Networking — EndpointSlice Controller + Cilium/kube-proxy):
  │     Removes Pod IP from Service EndpointSlices & updates node rules (~1–2 seconds!)
  │
  └── Track B (Node — kubelet on worker node):
        1. Runs preStop hook (if defined, e.g., "sleep 5" so Track A finishes!)
        2. Sends SIGTERM (PID 1) to containers (main containers first; native sidecars after)
        3. Waits up to terminationGracePeriodSeconds (default 30s; includes preStop time!)
        4. If still alive after grace period -> sends SIGKILL (forced immediate kill)
```

*Plain-text explanation*: Because EndpointSlice removal and `SIGTERM` start at the *same* instant, a fast-exiting app might close its HTTP port *before* every node's proxy rules finish removing its IP—causing brief 502 errors! Adding a short `preStop` (`sleep 5`) lets network rules drain first, and handling `SIGTERM` inside your app lets open requests finish before exit.

---

### 3.6 Quality of Service (`QoS`) Classes (Quick Intro)

Kubernetes assigns every Pod a `status.qosClass` automatically based on its containers' CPU/memory `requests` and `limits` (covered deeply in Lesson 0008):
* **`Guaranteed`**: Every container sets equal `requests == limits` for both CPU and memory (never evicted before lower tiers; last to be OOM-killed).
* **`Burstable`**: At least one container sets a memory or CPU request/limit, but not all match `Guaranteed`.
* **`BestEffort`**: No container sets any CPU or memory requests/limits (evicted **first** under `MemoryPressure`).

---

### 3.7 The Five Workload Controllers + PodDisruptionBudgets

1. **`Deployment` (`apps/v1`)**: For stateless apps (`mart-sales`, `mart-auth`, `mart-banking`). Manages `ReplicaSet`s, `RollingUpdate` (`maxSurge`, `maxUnavailable`) or `Recreate`, `revisionHistoryLimit` (default 10), and `kubectl rollout undo`.
2. **`StatefulSet` (`apps/v1`)**: For databases and consensus systems (`store-pg`, `nats`). Gives stable DNS names (`nats-0`, `nats-1`, `nats-2`), sequential startup (`0→1→2`), reverse shutdown (`2→1→0`), per-Pod PVCs via `volumeClaimTemplates`, and `updateStrategy.rollingUpdate.partition` for canarying one ordinal at a time.
3. **`DaemonSet` (`apps/v1`)**: Runs **one Pod per node** (or matching `nodeSelector`), e.g., Cilium, `signoz-otel-agent`, `node-exporter`. New nodes automatically receive a Pod.
4. **`Job` (`batch/v1`)**: Run-to-completion tasks (DB migrations, batch imports). Key fields: `completions` (how many successful runs needed), `parallelism` (how many Pods run concurrently), `backoffLimit` (retry cap before `Failed`, default 6), `activeDeadlineSeconds` (max runtime clock before killing Job), `ttlSecondsAfterFinished` (auto-cleanup timer).
5. **`CronJob` (`batch/v1`)**: Creates a `Job` on a cron schedule (`"0 3 * * *"`). Key fields: `concurrencyPolicy` (`Allow` = overlap allowed, `Forbid` = skip new run if old is still running, `Replace` = kill old Job and start new one) and `startingDeadlineSeconds` (how many seconds late a missed schedule is still allowed to start; if missed >100 times, CronJob stops firing!).
6. **`PodDisruptionBudget` (`policy/v1`)**: Protects apps during **voluntary** disruptions (`kubectl drain`, cluster upgrades, node maintenance—*not* sudden hardware crashes). You set `minAvailable` OR `maxUnavailable`.
   * **Modern v1.27+ / v1.31 GA field — `unhealthyPodEvictionPolicy`**:
     * `IfHealthyBudget` (default): Only evicts unhealthy Pods if healthy budget allows—**trap**: a broken Pod stuck in `CrashLoopBackOff` can block `kubectl drain` forever!
     * `AlwaysAllow`: Allows draining/evicting unhealthy Pods even if the PDB budget is already violated.

---

## 4. Decision Tree: Choosing the Right Workload Controller & Probe

### 4.1 Picking the Right Controller

```
What does your workload do?
│
├── Must run forever (always-on service)?
│   ├── Identical stateless copies (any Pod can take any request)?
│   │   └── Use: Deployment (mart-sales, mart-banking)
│   ├── Needs stable hostname (nats-0), dedicated disk per Pod, or ordered start/stop?
│   │   └── Use: StatefulSet (nats, or Operator-managed DBs like store-pg)
│   └── Must run one copy on every (or labeled) cluster node?
│       └── Use: DaemonSet (Cilium, log/metric agents)
│
└── Runs to completion and exits?
    ├── Runs once (or on demand, like DB migration)?
    │   └── Use: Job
    └── Runs on a recurring time schedule?
        └── Use: CronJob
```

### 4.2 Picking the Right Probe

```
What failure are you trying to catch?
│
├── App takes 45–120s to warm up on boot (e.g. JVM / large cache)?
│   └── Add startupProbe (protects app from premature liveness kills during boot)
│
├── App is busy loading Consul config or lost DB briefly and shouldn't get traffic?
│   └── Add readinessProbe (pulls Pod out of Service endpoints WITHOUT restarting it)
│
└── App is deadlocked and only a restart can fix it?
    └── Add livenessProbe (never point livenessProbe at an external DB — if DB blips, all Pods restart!)
```

---

## 5. Tradeoff Analysis

### 5.1 Deployment Update Strategies: `RollingUpdate` vs. `Recreate`

| Dimension | `RollingUpdate` (Default) | `Recreate` |
| :--- | :--- | :--- |
| **Downtime** | **Zero** (when `readinessProbe` + `maxUnavailable: 0` or `replicas >= 2`) | **Yes** — all old Pods die before new Pods start |
| **Peak CPU/RAM** | Higher (needs headroom for `maxSurge` new Pods while old Pods drain) | Lower (zero overlap) |
| **Schema / Lock Safety** | Two app versions run side-by-side briefly | Only one version runs at a time |
| **Best For** | APIs, frontends, microservices (`mart-sales`, `mart-auth`) | Apps holding exclusive locks or incompatible DB formats |

### 5.2 `Deployment` vs. `StatefulSet` vs. `DaemonSet`

| Dimension | `Deployment` | `StatefulSet` | `DaemonSet` |
| :--- | :--- | :--- | :--- |
| **Pod Names** | Random hash (`sales-7f8b-x2kf`) | Ordinal (`nats-0`, `nats-1`) | Node-bound random suffix |
| **Storage** | Shared PVC or ephemeral | Per-Pod PVC via `volumeClaimTemplates` | Usually node `hostPath` / `emptyDir` |
| **Placement** | Anywhere resources fit | Ordered / spreads via anti-affinity | Exactly 1 per matching node |
| **Scaling** | `replicas: N` | `replicas: N` (sequential) | Scales automatically with node count |

### 5.3 Classic Sidecar vs. Native Sidecar (`initContainers[*].restartPolicy: Always`)

| Dimension | Classic Sidecar (`spec.containers`) | Native Sidecar (`initContainers` + `restartPolicy: Always`) |
| :--- | :--- | :--- |
| **Startup Order** | Unordered race against main app | **Guaranteed ready before main app starts** |
| **Shutdown Order** | Random (proxy may die before app) | **Main app stops first; sidecar stops last** |
| **Job Compatibility** | Broken — sidecar hangs `Job` forever | **Works cleanly** — `kubelet` stops sidecar when Job finishes |
| **K8s Version Needed** | Any version | Alpha v1.28, **Beta (default on) v1.29+**, GA v1.33 |

---

## 6. Command Deep Dive (Daily-First Order)

> **Human-Way Rule**: Short commands, max one pipe (`| grep`), no `&&` chains, no loops, no `$(...)`. Read-only checks first, mutating rollout commands clearly labeled.

### 6.1 Daily Deployment & Rollout Operations

| Command / Flag | What It Does | When You Use It |
| :--- | :--- | :--- |
| `k get deploy,rs,pods -n mart-app` | Shows desired/ready counts across Deployments, ReplicaSets, and Pods | Daily health check of a namespace |
| `k rollout status deploy/mart-sales -n mart-app` | Watches an ongoing rollout until complete or stalled | Verifying a deploy or ArgoCD sync finished |
| `k rollout history deploy/mart-sales -n mart-app` | Lists saved ReplicaSet revisions and `CHANGE-CAUSE` | Checking revision numbers before rolling back |
| `k rollout undo deploy/mart-sales -n mart-app` | Rolls back to the previous ReplicaSet (**mutating**) | Fast emergency recovery from a bad release |
| `k rollout undo deploy/mart-sales --to-revision=2 -n mart-app` | Rolls back to a specific revision (**mutating**) | Skipping a bad intermediate release |
| `k rollout restart deploy/mart-sales -n mart-app` | Updates a template annotation to trigger a zero-downtime rolling restart (**mutating**) | Reloading Consul configs or rotated Secrets at startup |
| `k scale deploy/mart-sales --replicas=5 -n mart-app` | Changes replica count immediately (**mutating**) | Handling traffic spikes (note: ArgoCD `selfHeal` may revert!) |

**Step-by-step rollout & rollback**:
1. Inspect current Pods and ReplicaSets before changing anything (read-only):
   ```bash
   kubectl get rs -n mart-app | grep mart-sales
   ```
   *What you should see*: One active ReplicaSet with `DESIRED/CURRENT/READY` matching `3`, and older ReplicaSets at `0`.
2. Restart pods cleanly (for example after updating Consul config — **mutating**):
   ```bash
   kubectl rollout restart deploy/mart-sales -n mart-app
   ```
3. Watch the rollout progress:
   ```bash
   kubectl rollout status deploy/mart-sales -n mart-app
   ```
   *What you should see*: `deployment "mart-sales" successfully rolled out`.

---

### 6.2 Tracing `Deployment → ReplicaSet → Pod` via `ownerReferences` & `pod-template-hash`

When two ReplicaSets exist or you want to prove which Deployment owns a failing Pod:
1. Show Pod labels including `pod-template-hash` (read-only):
   ```bash
   kubectl get pods -n mart-app --show-labels | grep mart-sales
   ```
   *What you should see*: Labels like `app=mart-sales,pod-template-hash=7f8b4c9d6`.
2. Check the Pod's `ownerReferences` to confirm its parent ReplicaSet (read-only):
   ```bash
   kubectl get pod <pod-name> -n mart-app -o yaml | grep -A 6 ownerReferences
   ```
   *What you should see*: `kind: ReplicaSet` and `name: mart-sales-7f8b4c9d6`.
3. Check that ReplicaSet's `ownerReferences` to confirm its parent Deployment (read-only):
   ```bash
   kubectl get rs mart-sales-7f8b4c9d6 -n mart-app -o yaml | grep -A 6 ownerReferences
   ```
   *What you should see*: `kind: Deployment` and `name: mart-sales`.

#### Advanced (optional): Compact ownership & restart table
The step-by-step commands above are normally enough. If a namespace has 40 Pods and you want to see every Pod's phase, QoS class, and owning ReplicaSet in one view:
```bash
kubectl get pods -n mart-app -o custom-columns=NAME:.metadata.name,PHASE:.status.phase,QOS:.status.qosClass,OWNER:.metadata.ownerReferences[0].name
```

---

### 6.3 Pod Debugging, Logs, and Ephemeral Containers (`kubectl debug`)

| Command / Flag | What It Does | When You Use It |
| :--- | :--- | :--- |
| `k describe pod <pod> -n mart-app` | Shows Conditions, Container State/Last State, Exit Codes, and `Events` | First diagnostic step for any failing Pod |
| `k logs <pod> -n mart-app --tail 100` | Prints last 100 log lines of the current container | Checking live application logs |
| `k logs <pod> -n mart-app --previous` | Prints logs from the **crashed container before restart** | Essential for `CrashLoopBackOff`! |
| `k logs <pod> -c <container> -n mart-app` | Picks a specific container (or init/sidecar container) | Multi-container Pods |
| `k exec -it <pod> -n mart-app -- /bin/sh` | Opens an interactive shell inside a running container | Inspecting local files/env inside containers that have a shell |
| `k debug -it <pod> -n mart-app --image=nicolaka/netshoot --target=<ctr>` | Attaches an **ephemeral container** (stable v1.25+) into a running Pod without restarting it | Debugging distroless/scratch Pods that have no `sh`, `curl`, or `ss`! |
| `k debug <pod> -n mart-app -it --copy-to=debug-pod --share-processes` | Copies a crashing Pod into a debug clone so you can inspect it safely | Debugging Pods stuck in `CrashLoopBackOff` where `exec` cannot attach |

**Step-by-step live troubleshooting**:
1. Check `kubectl describe pod <pod> -n mart-app` and read `State`, `Last State` (`Reason: OOMKilled`, `Exit Code: 137`), `Conditions`, and `Events`.
2. If the container restarted, grab the crash log before it is lost:
   ```bash
   kubectl logs <pod> -n mart-app --previous --tail 50
   ```
3. If the container is `Running` but uses a minimal image without `curl` or `sh`, attach an ephemeral debug container (requires cluster/RBAC permission for `pods/ephemeralcontainers`):
   ```bash
   kubectl debug -it <pod> -n mart-app --image=nicolaka/netshoot --target=<container-name>
   ```

---

### 6.4 Jobs, CronJobs & PDBs

1. Manually trigger a CronJob right now without waiting for its cron schedule (mutating):
   ```bash
   kubectl create job --from=cronjob/clickhouse-system-log-gc manual-gc-01 -n signoz
   ```
2. Watch Job Pod logs:
   ```bash
   kubectl logs -f job/manual-gc-01 -n signoz
   ```
3. Check PodDisruptionBudgets before draining a node (read-only):
   ```bash
   kubectl get pdb -A
   ```
   *What you should see*: `MIN AVAILABLE`, `MAX UNAVAILABLE`, and **`ALLOWED DISRUPTIONS`**. If `ALLOWED DISRUPTIONS` is `0`, `kubectl drain` will pause and refuse to evict that workload's Pods!

---

## 7. Configuration Breakdown: Line by Line & Field-Level Reference

### 7.1 Production Deployment Manifest (with Native Sidecar, Probes & Graceful Shutdown)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mart-sales
  namespace: mart-app
spec:
  replicas: 3                                              # Desired number of healthy Pods
  revisionHistoryLimit: 5                                  # Keep 5 old ReplicaSets for rollback (default 10)
  progressDeadlineSeconds: 600                             # Mark rollout ProgressDeadlineExceeded after 10 min stuck
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0                                    # Never drop below 3 ready Pods during rollout
      maxSurge: 1                                          # Create at most 1 extra Pod (4 max temporarily)
  selector:
    matchLabels:
      app: mart-sales                                      # MUST match template.metadata.labels!
  template:
    metadata:
      labels:
        app: mart-sales
    spec:
      terminationGracePeriodSeconds: 45                    # Total window for preStop + SIGTERM before SIGKILL
      imagePullSecrets:
      - name: gitlab-regcred
      initContainers:
      - name: wait-for-pg                                  # Regular Init Container: runs first & exits 0
        image: busybox:1.36
        command: ["sh", "-c", "until nc -z store-pg-rw.mart-app.svc 5432; do sleep 2; done"]
      - name: log-shipper                                  # Native Sidecar (K8s v1.29+): starts before app, stops after
        image: fluent/fluent-bit:3.1
        restartPolicy: Always                              # Turns an initContainer into a Native Sidecar!
        startupProbe:
          httpGet: { path: /api/v1/health, port: 2020 }
      containers:
      - name: sales
        image: git.paloma.example:5050/mart/sales:v2.4.1
        ports:
        - name: http
          containerPort: 8080
        resources:
          requests: { cpu: "200m", memory: "256Mi" }
          limits:   { cpu: "1000m", memory: "512Mi" }
        lifecycle:
          preStop:
            exec:
              command: ["sh", "-c", "sleep 5"]             # Lets EndpointSlices drain before SIGTERM arrives
        startupProbe:
          httpGet: { path: /healthz, port: 8080 }
          periodSeconds: 5
          failureThreshold: 24                             # Up to 120s (24 * 5s) to finish booting
        readinessProbe:
          httpGet: { path: /ready, port: 8080 }
          periodSeconds: 5
          failureThreshold: 2
        livenessProbe:
          httpGet: { path: /healthz, port: 8080 }
          periodSeconds: 15
          failureThreshold: 3
```

### 7.2 Job, CronJob & PodDisruptionBudget Manifests

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: clickhouse-system-log-gc
  namespace: signoz
spec:
  schedule: "0 3 * * *"                                    # Runs daily at 03:00 (controller-manager timezone)
  concurrencyPolicy: Forbid                                # Never start a new Job if previous one is still running
  startingDeadlineSeconds: 300                             # Skip if controller missed schedule by > 5 minutes
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 2
  jobTemplate:
    spec:
      completions: 1
      parallelism: 1
      backoffLimit: 3                                      # Retry failed Pod up to 3 times
      activeDeadlineSeconds: 1800                          # Kill Job if it runs longer than 30 minutes
      ttlSecondsAfterFinished: 86400                       # Auto-delete finished Job after 24 hours
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: gc
            image: bitnamilegacy/kubectl:1.32.4
            command: ["sh", "-c", "echo running gc"]
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: mart-sales-pdb
  namespace: mart-app
spec:
  minAvailable: 2                                          # Keep at least 2 Pods running during drain/upgrades
  unhealthyPodEvictionPolicy: AlwaysAllow                  # Allow draining stuck/CrashLooping Pods (v1.27+ beta / v1.31 GA)
  selector:
    matchLabels:
      app: mart-sales
```

### 7.3 Field-Level Reference Blocks

#### 1. `.spec.strategy.rollingUpdate.maxSurge` & `.maxUnavailable`
* **FIELD**: `.spec.strategy.rollingUpdate.maxSurge` and `.maxUnavailable` (on `Deployment`)
* **TYPE**: `intOrString` (integer like `1`, or percentage string like `"25%"`)
* **MEANING**: `maxSurge` caps how many extra Pods above `.spec.replicas` may exist during a rollout; `maxUnavailable` caps how many Pods may be unavailable during a rollout.
* **EXPECTED VALUES**: Optional; both default to `"25%"` (cannot both be `0` at the same time!).
* **EXAMPLE**: `maxSurge: 1`, `maxUnavailable: 0`
* **WHY IT EXISTS**: Balances rollout speed against capacity safety and zero-downtime guarantees.
* **OPERATIONAL USE**: Setting `maxUnavailable: 0, maxSurge: 1` for critical APIs (`mart-banking`) so full capacity stays online throughout every deploy.
* **OUTPUT INTERPRETATION**: With `replicas: 3`, `maxSurge: 1`, `maxUnavailable: 0`, `kubectl get pods` temporarily shows 4 Pods (`3` old ready + `1` new starting).
* **TROUBLESHOOTING**: If `maxSurge: 0` is set (common in tight labs) and a new Pod fails `readinessProbe`, old Pods are killed first or capacity drops! Also if the cluster has zero free CPU for 1 surge Pod, `maxUnavailable: 0` causes the rollout to stall waiting for surge space.
* **RELATED FIELDS**: `.spec.replicas`, `.spec.strategy.type`, `.spec.progressDeadlineSeconds`.

#### 2. `.spec.initContainers[*].restartPolicy` (Native Sidecars)
* **FIELD**: `.spec.initContainers[*].restartPolicy`
* **TYPE**: `string` (enum)
* **MEANING**: When set to `"Always"`, promotes an init container into a **Native Sidecar** that starts before main containers, stays alive alongside them, and stops after them.
* **EXPECTED VALUES**: Optional (`"Always"` or omitted). Standard init containers omit it and run once to exit `0`. Requires K8s `v1.28+` (`SidecarContainers` alpha), enabled by default in `v1.29+` (beta), GA `v1.33`.
* **EXAMPLE**: `restartPolicy: Always` (inside `spec.initContainers[0]`)
* **WHY IT EXISTS**: Fixes classic sidecar startup/shutdown race conditions and stops forever-running sidecars from blocking `Job` completion.
* **OPERATIONAL USE**: Running Envoy/Istio proxies, Vault agents, or Fluent Bit log shippers cleanly alongside apps and Jobs.
* **OUTPUT INTERPRETATION**: In `kubectl get pod`, a Native Sidecar is counted in the `READY` column (e.g., `2/2` = 1 native sidecar + 1 main container), unlike regular init containers (`Init:0/1`).
* **TROUBLESHOOTING**: On K8s `<= v1.27` (or `v1.28` without feature gate), setting `restartPolicy: Always` on an init container is rejected by API schema validation.
* **RELATED FIELDS**: `.spec.initContainers`, `.spec.restartPolicy`, `.spec.containers[*].startupProbe`.

#### 3. `.spec.containers[*].livenessProbe` & `.readinessProbe`
* **FIELD**: `.spec.containers[*].livenessProbe` / `.readinessProbe` / `.startupProbe`
* **TYPE**: `object` (`Probe`)
* **MEANING**: Periodic health checks run by `kubelet` inside the node to decide container restart (`liveness`), Service endpoint membership (`readiness`), or boot completion (`startup`).
* **EXPECTED VALUES**: Optional; key subfields: `periodSeconds` (default `10`), `timeoutSeconds` (default `1`), `failureThreshold` (default `3`), `successThreshold` (default `1`), `initialDelaySeconds` (default `0`).
* **EXAMPLE**:
  ```yaml
  readinessProbe:
    httpGet: { path: /ready, port: 8080 }
    periodSeconds: 5
    failureThreshold: 2
  ```
* **WHY IT EXISTS**: Process PID 1 being alive does not mean an app is ready for HTTP traffic or isn't deadlocked.
* **OPERATIONAL USE**: Keeping unready Pods out of `EndpointSlices` during boot/shutdown and auto-recovering wedged processes.
* **OUTPUT INTERPRETATION**: Failing `readinessProbe` shows `Running` + `0/1 READY` + `Readiness probe failed` event; failing `livenessProbe` shows `RESTARTS` climbing + `Killing` event.
* **TROUBLESHOOTING**: Never check an external DB inside `livenessProbe`—if `store-pg` hiccups for 5 seconds, `livenessProbe` restarts *every* microservice Pod at once, creating a cascading storm! Put DB checks in `readinessProbe` instead.
* **RELATED FIELDS**: `.spec.containers[*].startupProbe`, `.status.conditions` (`Ready`, `ContainersReady`).

#### 4. `.spec.terminationGracePeriodSeconds`
* **FIELD**: `.spec.terminationGracePeriodSeconds` (on `Pod.spec`)
* **TYPE**: `integer` (`int64`, seconds)
* **MEANING**: Maximum time `kubelet` waits after starting `preStop` and sending `SIGTERM` before forcibly killing remaining containers with `SIGKILL`.
* **EXPECTED VALUES**: Non-negative integer; defaults to `30` seconds if omitted.
* **EXAMPLE**: `terminationGracePeriodSeconds: 45`
* **WHY IT EXISTS**: Gives apps and databases time to finish active requests, flush buffers, and close connections cleanly.
* **OPERATIONAL USE**: Increasing for slow-draining workers/DBs, or pairing with a `preStop` sleep so Service routing updates finish before app shutdown.
* **OUTPUT INTERPRETATION**: If `Last State` shows `Exit Code: 137` during shutdown after exactly 30s, the app ignored `SIGTERM` (or needed longer than 30s) and was killed with `SIGKILL`.
* **TROUBLESHOOTING**: Setting it too small (`5s`) drops live requests; setting it too high (`600s`) makes rolling updates and node drains slow if an app hangs on `SIGTERM`.
* **RELATED FIELDS**: `.spec.containers[*].lifecycle.preStop`, `.spec.activeDeadlineSeconds`.

#### 5. `Job.spec.backoffLimit` & `CronJob.spec.concurrencyPolicy`
* **FIELD**: `Job.spec.backoffLimit` / `CronJob.spec.concurrencyPolicy`
* **TYPE**: `integer` (`backoffLimit`), `string` (`concurrencyPolicy`)
* **MEANING**: `backoffLimit` sets max Pod retries before marking a Job `Failed`. `concurrencyPolicy` tells a CronJob what to do if the previous Job is still running when the next schedule arrives.
* **EXPECTED VALUES**: `backoffLimit` defaults to `6`. `concurrencyPolicy` is `"Allow"` (default), `"Forbid"`, or `"Replace"`.
* **EXAMPLE**: `backoffLimit: 3` and `concurrencyPolicy: Forbid`
* **WHY IT EXISTS**: Prevents broken batch Jobs from looping forever and prevents overlapping CronJobs from corrupting data or exhausting node RAM.
* **OPERATIONAL USE**: Setting `concurrencyPolicy: Forbid` on DB backup/cleanup CronJobs so two runs never collide.
* **OUTPUT INTERPRETATION**: `kubectl describe job` shows `BackoffLimitExceeded` when retries are exhausted.
* **TROUBLESHOOTING**: If a CronJob stops creating new Jobs after a cluster outage, check `startingDeadlineSeconds`—if more than 100 schedules were missed, the CronJob controller logs `Cannot determine if job needs to be started` and skips firing until `startingDeadlineSeconds` is adjusted or removed.
* **RELATED FIELDS**: `Job.spec.activeDeadlineSeconds`, `Job.spec.completions`, `Job.spec.parallelism`, `CronJob.spec.startingDeadlineSeconds`.

#### 6. `PodDisruptionBudget.spec` (`minAvailable`, `maxUnavailable`, `unhealthyPodEvictionPolicy`)
* **FIELD**: `PodDisruptionBudget.spec` (`policy/v1`)
* **TYPE**: `intOrString` (`minAvailable` / `maxUnavailable`), `string` (`unhealthyPodEvictionPolicy`)
* **MEANING**: Limits how many matching Pods can be voluntarily evicted simultaneously (during `kubectl drain` or cluster upgrades).
* **EXPECTED VALUES**: Set **either** `minAvailable` **or** `maxUnavailable` (never both). `unhealthyPodEvictionPolicy` (v1.27+ beta / v1.31 GA) is `"IfHealthyBudget"` (default) or `"AlwaysAllow"`.
* **EXAMPLE**: `minAvailable: 2`, `unhealthyPodEvictionPolicy: AlwaysAllow`
* **WHY IT EXISTS**: Prevents maintenance operations from accidentally taking down all replicas of a service at once.
* **OPERATIONAL USE**: Protecting HA microservices and quorum apps (`nats`, `store-pg`, `mart-sales`) during `knode-02..06` kernel/K8s upgrades.
* **OUTPUT INTERPRETATION**: In `kubectl get pdb`, `ALLOWED DISRUPTIONS: 0` means no voluntary eviction is permitted right now—`kubectl drain` will block until a Pod becomes healthy or PDB is adjusted.
* **TROUBLESHOOTING**: A PDB with `minAvailable: 1` on a Deployment with `replicas: 1` (or `maxUnavailable: 0`) permanently blocks `kubectl drain`! Always ensure `replicas > minAvailable` or use `unhealthyPodEvictionPolicy: AlwaysAllow`.
* **RELATED FIELDS**: `.spec.selector`, `.status.disruptionsAllowed`.

---

## 8. What Can You Change? (Customization & Blast Radius)

| Setting | Where to Change | Default | Blast Radius / Risk |
| :--- | :--- | :--- | :--- |
| **`replicas`** | Deployment / StatefulSet `.spec.replicas` | `1` | **Low**: Scales Pods up/down (ArgoCD `selfHeal` reverts manual edits unless changed in Git). |
| **`maxSurge` / `maxUnavailable`** | Deployment `.spec.strategy.rollingUpdate` | `25%` / `25%` | **Medium**: `maxUnavailable: 0` preserves capacity; `maxSurge: 0` risks brief dip if probes lag. |
| **`terminationGracePeriodSeconds`** | Pod `.spec.terminationGracePeriodSeconds` | `30`s | **Medium–High**: Too low drops active requests; too high slows rollouts/drains. |
| **Probe Thresholds** | Container `startup`/`readiness`/`livenessProbe` | `period: 10s, fail: 3` | **High**: Aggressive `livenessProbe` causes false restart loops; missing `readinessProbe` causes 502s. |
| **`concurrencyPolicy`** | CronJob `.spec.concurrencyPolicy` | `Allow` | **Medium**: `Allow` on heavy jobs can OOM nodes if jobs pile up. |
| **PDB Budget** | `PodDisruptionBudget.spec` | None | **High (Ops)**: `ALLOWED DISRUPTIONS: 0` blocks node `drain` during maintenance. |

---

## 9. Troubleshooting Common Problems

### Diagnostic Workflow
1. **Check Status & Phase**: `kubectl get pods -n <ns> -o wide` (`Pending` vs `0/1 Running` vs `CrashLoopBackOff` vs `Terminating`).
2. **Read Events & Exit Codes**: `kubectl describe pod <pod> -n <ns>`.
3. **Read Current & Previous Logs**: `kubectl logs <pod> -n <ns> --previous`.
4. **Trace Controller Ownership**: Check ReplicaSet/Deployment rollout status and PDBs.

---

### Scenario 1: `CrashLoopBackOff` After a Config or Secret Change
* **Symptom**: `kubectl get pods -n mart-app` shows `mart-auth-...` in `CrashLoopBackOff` with `RESTARTS` climbing (`1`, `2`, `3`...).
* **Hypothesis**: The app starts, fails to read a required Consul key or fails DB connection, and exits with code `1`.
* **Step-by-Step Verification & Fix**:
  1. Check `Last State` exit code and reason (read-only):
     ```bash
     kubectl describe pod <pod-name> -n mart-app | grep -A 8 "Last State"
     ```
     *What you should see*: `Reason: Error`, `Exit Code: 1` (if `Reason: OOMKilled` and `Exit Code: 137`, it ran out of memory limit instead!).
  2. Read the logs from the crashed attempt (read-only):
     ```bash
     kubectl logs <pod-name> -n mart-app --previous --tail 50
     ```
  3. Fix the missing Consul key or Secret, or roll back the bad Deployment release immediately:
     ```bash
     kubectl rollout undo deploy/mart-auth -n mart-app
     ```

### Scenario 2: Pod is `Running` (`0/1 READY`) and Traffic Returns 503
* **Symptom**: Rollout restarted `mart-sales`, Pod shows `Running`, yet `READY` stays `0/1` and APISIX returns `503`.
* **Hypothesis**: `readinessProbe` is failing (for example, pointing to `/ready` on the wrong port, or dependency check failing).
* **Step-by-Step Verification & Fix**:
  1. Check `Events` on the Pod (read-only):
     ```bash
     kubectl describe pod <pod-name> -n mart-app | grep -A 15 Events
     ```
     *What you should see*: `Warning Unhealthy ... Readiness probe failed: HTTP probe failed with statuscode: 500` (or `connection refused`).
  2. Check Service endpoints (read-only):
     ```bash
     kubectl get endpointslices -n mart-app | grep mart-sales
     ```
     *What you should see*: Missing Pod IP until `readinessProbe` passes. Fix the app dependency or `readinessProbe` path/port in Git.

### Scenario 3: `kubectl drain knode-03` Hangs Forever Because of a PDB
* **Symptom**: You run `kubectl drain knode-03 --ignore-daemonsets --delete-emptydir-data` during maintenance, and it prints `Cannot evict pod as it would violate the pod's disruption budget`.
* **Hypothesis**: A `PodDisruptionBudget` has `ALLOWED DISRUPTIONS = 0`—either because another replica is already `CrashLoopBackOff` (with default `IfHealthyBudget`) or because `minAvailable` equals `replicas`.
* **Step-by-Step Verification & Fix**:
  1. Check all PDBs (read-only):
     ```bash
     kubectl get pdb -A
     ```
  2. Inspect the blocking PDB:
     ```bash
     kubectl describe pdb <pdb-name> -n <namespace>
     ```
  3. Fix the unhealthy Pod on another node first, or temporarily scale up by 1 replica (`replicas + 1`), or set `unhealthyPodEvictionPolicy: AlwaysAllow` on non-quorum workloads so broken Pods never block maintenance.

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) | Command to Run |
| :--- | :--- | :--- |
| `0/1 Running` + `503` errors | `readinessProbe` failing | `kubectl describe pod <pod> -n <ns>` |
| `CrashLoopBackOff` (`Exit Code: 1`) | App startup crash / missing config | `kubectl logs <pod> -n <ns> --previous` |
| `OOMKilled` (`Exit Code: 137`) | Memory `limits` too low or memory leak | `kubectl describe pod <pod> -n <ns>` |
| `Init:0/1` or `Init:CrashLoopBackOff` | Init container or Native Sidecar failing | `kubectl logs <pod> -c <init-name> -n <ns>` |
| `ProgressDeadlineExceeded` on rollout | New Pods stuck `Pending` or failing readiness | `kubectl rollout status deploy/<name> -n <ns>` |
| `kubectl drain` stuck on PDB | `ALLOWED DISRUPTIONS: 0` | `kubectl get pdb -A` |

---

## 10. Key Callouts & Exam Alerts

### ⚠️ Exam Alert (CKA / CKAD)
* **Deployments manage ReplicaSets, not Pods directly**: If an exam task asks you to check rollout revisions or find which ReplicaSet is active, inspect `kubectl get rs` and `kubectl rollout history`.
* **`kubectl rollout undo` scales the old ReplicaSet back up**: It does not re-edit your old YAML file or re-pull if cached; it shifts replicas back to the preserved older ReplicaSet.
* **Native Sidecars (`initContainers[*].restartPolicy: Always`)**: Introduced in K8s `v1.28` (alpha), default-on in `v1.29` (beta), GA `v1.33`. Know that they start *before* `spec.containers` and stay running!

### 🧠 Retrieval Practice
1. What is the exact operational difference between `livenessProbe`, `readinessProbe`, and `startupProbe`?
2. During graceful shutdown, why should you add a short `preStop` sleep (`sleep 5`) before your app processes `SIGTERM`?
3. What happens when a Job Pod has a classic sidecar in `spec.containers` vs. a Native Sidecar in `spec.initContainers` (`restartPolicy: Always`)?
4. Why can `ALLOWED DISRUPTIONS` be `0` on a `PodDisruptionBudget` even when your cluster seems fine?

### ⚡ Common Mistake
* **Pointing `livenessProbe` at a downstream database check (`store-pg` or `nats`)**: If the database pauses for 5 seconds during a failover, every app Pod fails its `livenessProbe` and gets restarted at the exact same time—turning a 5-second blip into a massive startup thundering herd! Check downstream dependencies in `readinessProbe` (stop sending traffic), NOT `livenessProbe`!

### 📋 Key Concept
* **Pods Are Mortal and Immutable; Controllers Provide Stability**: Never SSH or `kubectl exec` into a running Pod to edit code or config files—changes vanish when the Pod restarts. Update the controller template (`Deployment` / `StatefulSet`) in Git, and let Kubernetes replace Pods cleanly.

### 💡 Pro Tip
* For Paloma Go microservices (`mart-sales`, `mart-auth`) that read Consul config only once at boot, updating a Consul key does **not** reload running Pods. Always run `kubectl rollout restart deploy/<service> -n mart-app` after changing Consul startup values, and verify with `kubectl rollout status`.

### 🔬 Hands-On Exercise
Run these safe, read-only steps in `mart-app` (or your lab namespace):
1. List Deployments, ReplicaSets, and Pods together:
   ```bash
   kubectl get deploy,rs,pods -n mart-app
   ```
2. Pick one Deployment and check its rollout history:
   ```bash
   kubectl rollout history deploy/mart-sales -n mart-app
   ```
3. Pick one Pod from that Deployment and view its `ownerReferences`, `qosClass`, and `conditions`:
   ```bash
   kubectl describe pod <pod-name> -n mart-app
   ```
4. Check all PDBs across the cluster:
   ```bash
   kubectl get pdb -A
   ```

---

## 11. Cheat Sheet

| Action | Human-Way Command |
| :--- | :--- |
| Check Deployments, ReplicaSets & Pods | `kubectl get deploy,rs,pods -n <ns>` |
| Watch live Pod state changes | `kubectl get pods -n <ns> -w` |
| Watch Deployment rollout progress | `kubectl rollout status deploy/<name> -n <ns>` |
| View rollout revision history | `kubectl rollout history deploy/<name> -n <ns>` |
| Roll back to previous revision | `kubectl rollout undo deploy/<name> -n <ns>` |
| Trigger zero-downtime Pod restart | `kubectl rollout restart deploy/<name> -n <ns>` |
| Scale Deployment replicas | `kubectl scale deploy/<name> --replicas=3 -n <ns>` |
| Inspect Pod events, probes & exit codes | `kubectl describe pod <pod> -n <ns>` |
| Read crashed container's previous logs | `kubectl logs <pod> -n <ns> --previous` |
| Attach ephemeral debug container | `kubectl debug -it <pod> -n <ns> --image=nicolaka/netshoot --target=<ctr>` |
| Trigger CronJob immediately | `kubectl create job --from=cronjob/<cj> manual-run -n <ns>` |
| Check PodDisruptionBudgets | `kubectl get pdb -A` |

---

## 12. Assessment & Practice Exercises

### A. Knowledge Check
1. Why can two containers inside the **same Pod** talk over `localhost`, yet fail to start if both bind to port `8080`?
2. Explain the difference between Pod Phase `Running` and Pod Condition `Ready: True`. Can a Pod be `Running` and `Ready: False` at the same time?
3. Why does a Deployment keep old ReplicaSets scaled to `0` instead of deleting them immediately after a rollout finishes?

### B. Command Practice (Predict Output First!)
1. A Pod `mart-sales-5a3d2e1b-abc12` has been restarting every minute. You run `kubectl logs mart-sales-5a3d2e1b-abc12 -n mart-app` (without `--previous`) right after it restarts. Why might the output look empty or only show 2 startup lines, and what flag fixes it?
2. You have a `Deployment` with `replicas: 3`, `maxSurge: 1`, and `maxUnavailable: 0`. During a rolling update, what is the **maximum** number of Pods that will exist temporarily, and what is the **minimum** number of ready Pods during the update?
3. You run `kubectl get pdb -n mart-app` and see `MIN AVAILABLE: 2`, `ALLOWED DISRUPTIONS: 0`. What happens if you immediately run `kubectl drain knode-03 --ignore-daemonsets` when one of that app's Pods is on `knode-03`?

### C. YAML / API Reading
Inspect this Pod spec snippet and answer the questions below:
```yaml
spec:
  terminationGracePeriodSeconds: 30
  initContainers:
  - name: db-migrate
    image: git.paloma.example:5050/mart/banking:v1.4.0
    command: ["./migrate", "--up"]
  - name: envoy-proxy
    image: envoyproxy/envoy:v1.31-latest
    restartPolicy: Always
  containers:
  - name: banking-api
    image: git.paloma.example:5050/mart/banking:v1.4.0
    startupProbe:
      httpGet: { path: /healthz, port: 8080 }
      periodSeconds: 5
      failureThreshold: 12
    livenessProbe:
      httpGet: { path: /healthz, port: 8080 }
      periodSeconds: 10
      failureThreshold: 3
```
1. In what exact order will `db-migrate`, `envoy-proxy`, and `banking-api` start?
2. Why does `envoy-proxy` stay running instead of exiting like `db-migrate`?
3. How many seconds does `banking-api` have to boot before `livenessProbe` is even allowed to run?

### D. Troubleshooting Scenario
**Symptom**: A Deployment `mart-worker` rolls out image `v3.0.0`. Two minutes later, `kubectl rollout status deploy/mart-worker -n mart-app` hangs, and `kubectl get pods -n mart-app` shows the new Pod in `0/1 Running` with `RESTARTS: 4` and status flipping to `CrashLoopBackOff`.

**Hints (Read before jumping to the solution!)**:
* *Hint 1*: Because the Pod actually started and restarted (`RESTARTS: 4`), is it an `ImagePullBackOff` or `FailedScheduling` problem?
* *Hint 2*: What two commands tell you *why* the container died (`Exit Code` + crash message)?
* *Hint 3*: Once you confirm `v3.0.0` has a bug, what single command restores service fastest without waiting for a new CI build?

### E. Practical Challenge
1. Write a `PodDisruptionBudget` YAML for `mart-banking` (`app: mart-banking`, namespace `mart-banking`) that keeps at least 2 Pods up during maintenance AND allows `kubectl drain` to evict already-crashing Pods (`AlwaysAllow`).
2. Write the 3 human-way commands to trace a Pod named `mart-sales-7f8b4c9d6-x9k2m` in `mart-app` all the way up to its owning `Deployment`.

### F. Competency Checklist
Before moving to Lesson 0004, make sure you can do all of these:
- [ ] Trace the 9-step Pod placement & startup lifecycle from `kubectl apply` to `Ready`.
- [ ] Distinguish Pod phases, container states (`Waiting`/`Running`/`Terminated`), exit codes (`1`, `137`, `143`), and Pod conditions.
- [ ] Explain Init Containers, Native Sidecars (`initContainers[*].restartPolicy: Always`), and Ephemeral Containers (`kubectl debug`).
- [ ] Configure `startupProbe`, `readinessProbe`, and `livenessProbe` safely without causing restart storms.
- [ ] Explain the parallel graceful shutdown flow (`EndpointSlice` removal + `preStop` + `SIGTERM` + `terminationGracePeriodSeconds`).
- [ ] Choose properly among `Deployment`, `StatefulSet`, `DaemonSet`, `Job`, `CronJob`, and `PodDisruptionBudget`.
- [ ] Trace `Deployment → ReplicaSet → Pod` via `ownerReferences` and `pod-template-hash`.

---

### Answer Key

#### Multiple-Choice & Scenario Quiz

**Question 1**: You update `deploy/mart-sales` from `v1` to `v2`. New Pods enter `CrashLoopBackOff` and rollout stalls. What is the fastest safe command to restore production?
* **A)** Delete all Pods manually with `kubectl delete pod`.
* **B)** Run `kubectl rollout undo deploy/mart-sales -n mart-app`.
* **C)** Scale replicas to `0` and then back to `3`.
* **D)** Delete the Deployment and apply the YAML again.
* **Correct Answer**: **B**.
  * *Why A is wrong*: Deleting Pods makes the broken `v2` ReplicaSet recreate the same crashing `v2` Pods.
  * *Why C is wrong*: Scaling to `0` drops all remaining healthy `v1` Pods, causing a full outage, and scaling back up still runs `v2`.
  * *Why D is wrong*: Deleting the Deployment tears down live `v1` Pods too, causing downtime.

**Question 2**: An app needs 60 seconds to warm up its cache before serving HTTP `/healthz`. Its Deployment has NO `startupProbe`, and sets `livenessProbe` with `initialDelaySeconds: 5`, `periodSeconds: 10`, `failureThreshold: 3`. What happens?
* **A)** The Pod waits 60s calmly and becomes Ready.
* **B)** `kubelet` kills and restarts the container around ~25–35 seconds in an endless loop.
* **C)** `readinessProbe` pauses `livenessProbe` automatically.
* **D)** `kube-scheduler` moves the Pod to a faster node.
* **Correct Answer**: **B**.
  * *Why A is wrong*: `livenessProbe` fails at 5s, 15s, and 25s (3 failures), triggering a container restart before the 60s warmup ever finishes!
  * *Why C is wrong*: `readinessProbe` does *not* disable `livenessProbe`; only `startupProbe` disables `livenessProbe` and `readinessProbe` until startup succeeds.
  * *Why D is wrong*: `kube-scheduler` never reschedules a Pod because of probe failures; `kubelet` restarts the container in place on the same node.

**Question 3**: A `CronJob` runs a database cleanup script that occasionally takes 15 minutes, while its `schedule` is every 10 minutes (`*/10 * * * *`). You must guarantee two cleanup Jobs never run at the same time. Which setting do you use?
* **A)** `concurrencyPolicy: Allow`
* **B)** `concurrencyPolicy: Forbid`
* **C)** `backoffLimit: 0`
* **D)** `restartPolicy: Never`
* **Correct Answer**: **B**.
  * *Why A is wrong*: `Allow` permits overlapping Jobs to run at the same time.
  * *Why C is wrong*: `backoffLimit: 0` only stops retrying a failed Job; it does not stop the CronJob from starting a second Job 10 minutes later.
  * *Why D is wrong*: `restartPolicy: Never` controls container restarts inside one Pod, not CronJob overlap.

#### Answers to Exercises A–E
* **A1**: All containers inside a Pod share one Linux `NET` network namespace (one IP and one port table). That lets them call `localhost` directly, but binding the same port (`8080`) twice causes `address already in use`.
* **A2**: `Running` just means the Pod is scheduled and at least one container was created. `Ready: True` means all containers passed their `readinessProbe`s. A Pod waiting on `readinessProbe` is commonly `Running` with `0/1 READY` (`Ready: False`).
* **A3**: Keeping old ReplicaSets (at `0` replicas) preserves the exact Pod templates for `kubectl rollout history` and instant `kubectl rollout undo` rollbacks.
* **B1**: Without `--previous`, `kubectl logs` reads the *brand-new* restarted container instance before it crashed again. Add `--previous` (`kubectl logs <pod> -n mart-app --previous`) to view the crash output from the dead container.
* **B2**: Maximum temporary Pods = `3 + 1 = 4`. Minimum ready Pods = `3 - 0 = 3`.
* **B3**: `kubectl drain` pauses on that Pod and refuses to evict it until `ALLOWED DISRUPTIONS` becomes `>= 1`.
* **C1**: (1) `db-migrate` runs first and must exit `0`; (2) `envoy-proxy` starts next and becomes running/ready; (3) `banking-api` starts last.
* **C2**: Because `envoy-proxy` is inside `initContainers` with `restartPolicy: Always` (Native Sidecar), so `kubelet` keeps it running throughout the Pod's lifetime.
* **C3**: `12 * 5s = 60` seconds maximum (`startupProbe` holds off `livenessProbe` until `startupProbe` succeeds once).
* **D (Solution)**:
  1. Not scheduling or pull—container already started and crashed 4 times.
  2. Run `kubectl describe pod <new-pod> -n mart-app` (check `Last State` / `Exit Code`: e.g. `1` app error vs `137` `OOMKilled`) and `kubectl logs <new-pod> -n mart-app --previous`.
  3. Immediately run `kubectl rollout undo deploy/mart-worker -n mart-app`.
* **E1**:
  ```yaml
  apiVersion: policy/v1
  kind: PodDisruptionBudget
  metadata:
    name: mart-banking-pdb
    namespace: mart-banking
  spec:
    minAvailable: 2
    unhealthyPodEvictionPolicy: AlwaysAllow
    selector:
      matchLabels:
        app: mart-banking
  ```
* **E2**:
  1. `kubectl get pod mart-sales-7f8b4c9d6-x9k2m -n mart-app -o yaml | grep -A 6 ownerReferences` (finds ReplicaSet `mart-sales-7f8b4c9d6`)
  2. `kubectl get rs mart-sales-7f8b4c9d6 -n mart-app -o yaml | grep -A 6 ownerReferences` (finds Deployment `mart-sales`)
  3. `kubectl get deploy mart-sales -n mart-app` (confirms top-level Deployment spec & status)
