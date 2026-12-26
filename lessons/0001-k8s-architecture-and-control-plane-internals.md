# Lesson 0001: Kubernetes Architecture, Control Plane Internals & the Kubernetes API

---

## 1. What Is It?

**Kubernetes (K8s)** is a system that runs and manages containers across many servers (called **nodes**). Instead of logging into each server one by one to start apps, Kubernetes groups all your servers into one shared pool and reads a single central list of rules (through the **Kubernetes API**, where **API** means Application Programming Interface) to keep everything running.

* **Category**: Container Orchestration / Cluster Control Plane / Declarative API.
* **Problem It Solves**: Without Kubernetes, if a server crashes at 3:00 AM, someone has to wake up, SSH into a healthy server, and restart the app by hand. Kubernetes watches your cluster 24/7 and repairs problems automatically.
* **Where It Is Used**: Production backends, payment platforms, databases, and microservices—such as the Paloma cluster (`knode-01` through `knode-06`) running `mart-app`, `mart-banking`, `store-pg`, `nats-box`, Cilium, APISIX, and ArgoCD.

```
+-----------------------------------------------------------------------+
|                        KUBERNETES CLUSTER                             |
|                                                                       |
|  +-------------------------------+   +-----------------------------+  |
|  |     CONTROL PLANE NODES       |   |        WORKER NODES         |  |
|  |      ("The Head Office")      |   |    ("The Factory Floor")    |  |
|  |                               |   |                             |  |
|  |  • kube-apiserver (Front Door)|<──|  • kubelet (Floor Foreman)  |  |
|  |  • etcd (Filing Cabinet)      |   |  • containerd (Machinery)   |  |
|  |  • kube-controller-manager    |   |  • kube-proxy / Cilium      |  |
|  |  • kube-scheduler             |   |  • Your Pods (mart-sales)   |  |
|  +-------------------------------+   +-----------------------------+  |
+-----------------------------------------------------------------------+
```

*Plain-text explanation*: The cluster has two kinds of machines. The **Control Plane** is the brain ("Head Office") that accepts commands, saves cluster state, makes placement decisions, and runs repair loops. **Worker Nodes** are the muscle ("Factory Floor") where your actual containers run. Notice the arrow goes from `kubelet` to `kube-apiserver`—worker agents pull work from and report back to the API Server over HTTPS (Hypertext Transfer Protocol Secure).

```mermaid
flowchart LR
    user["Engineer / ArgoCD (kubectl apply)"] -->|"HTTPS + AuthN/AuthZ"| api["API Server (kube-apiserver)"]
    api <-->|"Read / Write State (gRPC)"| etcd["Cluster Database (etcd)"]
    api <-->|"Watch & Reconcile"| cm["Controller Manager (kube-controller-manager)"]
    api <-->|"Watch Unscheduled Pods & Bind"| sched["Scheduler (kube-scheduler)"]
    api <-->|"Watch Assigned Pods & Report Status"| kub["Node Agent (kubelet on knode-02..06)"]
    kub -->|"CRI gRPC"| rt["Container Runtime (containerd)"]
    rt -->|"Starts Linux Containers"| pod["App Pods (mart-app / mart-banking)"]
```

*Plain-text explanation*: Every action in Kubernetes flows through `kube-apiserver`. Nobody—not `kubectl`, not `kubelet`, and not the scheduler—ever talks directly to `etcd`. Only `kube-apiserver` reads and writes to `etcd`. All other components watch `kube-apiserver` for changes and send updates back through it.

---

## 2. Why Do We Use It?

### Before vs. After Kubernetes

```
BEFORE (Manual Server Management):
1. You SSH into server-01 and run "docker run mart-sales".
2. At 3:00 AM, server-01 loses power.
3. mart-sales is dead until a human wakes up and starts it on server-02.
4. Every server has different scripts, manual ports, and guesswork.

AFTER (Kubernetes Declarative API + Control Plane):
1. You tell the Kubernetes API: "I want 3 copies of mart-sales running."
2. That wish is saved in etcd.
3. Controller Manager creates 3 Pod objects; Scheduler places them on knode-02, knode-03, knode-04.
4. If knode-02 dies, Kubernetes notices within ~40s–5m and starts a replacement on knode-05 automatically.
```

### Key Benefits
1. **Declarative Control (Tell K8s *What*, Not *How*)**: You write a YAML file describing your desired end state (for example, 3 replicas of `mart-banking`). You do not write a bash script saying "log into server 2, check if process exists, start process."
2. **One Standard API for Everything**: Built-in objects (Pods, Deployments, Services) and custom add-on objects (CloudNativePG `Cluster`, Cilium `CiliumNetworkPolicy`, ArgoCD `Application`) all live in the same API server and work with `kubectl`.
3. **Self-Healing Loops**: Controllers never run just once and walk away. They watch the cluster forever and fix drift whenever reality stops matching your YAML.
4. **Clean Extensions Without Forking Kubernetes**: Using **CRDs** (Custom Resource Definitions) and **Operators**, teams add database or gateway features to Kubernetes without modifying upstream Kubernetes code.

### When Should You Avoid Kubernetes?
* **One Small App on One Server**: A personal website or small internal tool is much simpler on Docker Compose or a single VM (Virtual Machine).
* **No Time for Operations**: Running your own Kubernetes control plane (like `kubeadm` on `knode-01..06`) requires regular certificate checks, `etcd` backups, and version upgrades. If nobody owns cluster ops, choose a managed service or simpler tooling.

---

## 3. How Does It Work? (The Mental Model & Internals)

### 3.1 The Company Analogy

Think of a Kubernetes cluster like a well-organized factory company:

```
HEAD OFFICE (Control Plane)
  • kube-apiserver          = Front Reception Desk (checks ID badge, checks permissions, logs every order)
  • etcd                    = Master Filing Cabinet (the ONLY place official truth is written down)
  • kube-controller-manager = Quality & Staffing Manager (counts workers vs. orders and hires replacements)
  • kube-scheduler          = Dispatch Desk (looks at empty factory benches and assigns new orders)

FACTORY FLOOR (Worker Nodes: knode-02..06)
  • kubelet                 = Floor Foreman on each machine (reads orders for their machine, reports status)
  • containerd              = The Machinery (downloads image blueprints and runs isolated containers)
  • Cilium / kube-proxy     = Internal Mail & Routing (gives every Pod an IP and delivers packets)
```

---

### 3.2 Control Plane Internals

#### A. `kube-apiserver`: The Front Door and 7-Stage Request Pipeline

`kube-apiserver` is **stateless** (it stores nothing on its own local disk). Because it is stateless, production clusters can run multiple `kube-apiserver` instances behind a load balancer or VIP (Virtual IP, such as `192.0.2.215:6443` on Paloma).

Every time you run `kubectl apply -f deploy.yaml`, your request walks through 7 stages inside `kube-apiserver`:

```
kubectl apply -f deploy.yaml (converted to JSON over HTTPS)
   │
   ▼
[ 1. Authentication (AuthN) ] ──> Who are you? (Checks client cert in kubeconfig, or bearer token)
   │
   ▼
[ 2. Authorization (AuthZ) ] ───> Are you allowed? (Checks RBAC rules: Role / ClusterRole)
   │
   ▼
[ 3. Mutating Admission ] ───────> Changes or adds defaults (e.g., injects sidecar or default StorageClass)
   │
   ▼
[ 4. Schema Validation ] ────────> Checks OpenAPI schema (Are field types valid? Any unknown typos?)
   │
   ▼
[ 5. Validating Admission ] ─────> Enforces policy rules (e.g., Pod Security, Kyverno, OPA Gatekeeper)
   │
   ▼
[ 6. Write to etcd ] ────────────> Saves final JSON/Protobuf object into etcd (waits for Raft quorum)
   │
   ▼
[ 7. HTTP 200 / 201 Response ] ──> Tells kubectl "deployment.apps/mart-sales configured"
```

*Plain-text explanation*: Notice the strict order between stage 3 and stage 5. **Mutating webhooks run before Validating webhooks.** Why? Because if a mutating webhook injects a default label or sidecar container into your Pod, the validating webhook needs to inspect the *final* modified Pod before letting it into `etcd`.

#### B. `etcd`: Raft Consensus, Quorum Math, and Read Consistency

`etcd` is a distributed key-value store. It is the **only stateful part** of the Kubernetes control plane. Every Deployment, Pod, Secret, and Node object is stored inside `etcd` under `/registry/...`.

To keep all control plane nodes agreeing on the exact same truth, `etcd` uses the **Raft consensus algorithm**:
* One node is elected **Leader**; the others are **Followers**.
* All writes go through the Leader, which copies the write to Followers.
* A write succeeds only when a **quorum** (majority) of nodes confirm they wrote it to disk.

**Quorum Formula**:
$$\text{Quorum} = \left\lfloor \frac{N}{2} \right\rfloor + 1$$

| Total `etcd` Nodes ($N$) | Quorum Needed | Failures Survived | Notes |
| :---: | :---: | :---: | :--- |
| **1** | 1 | 0 | Dev/lab only (`mart-lab`). Zero fault tolerance. |
| **2** | 2 | 0 | **Bad!** Losing 1 node breaks quorum. Worse than 1 node. |
| **3** | 2 | 1 | Standard production HA (High Availability). |
| **4** | 3 | 1 | **Wasteful!** Still survives only 1 failure, with higher latency. |
| **5** | 3 | 2 | High-HA production clusters needing 2-node failure survival. |

* **Linearizable Reads** (Default in K8s): When `kube-apiserver` reads from `etcd`, the `etcd` leader checks with quorum peers to guarantee the answer is 100% up to date (prevents stale reads during a network split).
* **Serializable Reads**: Reads directly from one `etcd` member's local memory. Faster, but might return slightly stale data if that member is behind the leader.
* **Compaction vs. Defragmentation**: `etcd` keeps old revisions of keys (MVCC = Multi-Version Concurrency Control). Kubernetes runs automatic **compaction** (`--auto-compaction-retention`) to mark old history as reusable inside `etcd`'s database file (`member/snap/db`), **but compaction does not shrink the file size on disk**. You must run `etcdctl defrag` (carefully, one member at a time) to reclaim disk space back to Linux.

#### C. `kube-controller-manager`: The Watch / Informer / Workqueue Loop

`kube-controller-manager` bundles dozens of separate controllers (Deployment controller, ReplicaSet controller, Node controller, Garbage Collector, Namespace controller) into one Linux binary.

Instead of polling `kube-apiserver` every second ("Did anything change? Did anything change?"), controllers use a super-efficient **Watch + Informer + Cache + Workqueue** pipeline:

```mermaid
flowchart LR
    api["API Server (kube-apiserver)"] -->|"1. List + Watch HTTP stream (ADDED/MODIFIED/DELETED)"| ref["Reflector (client-go)"]
    ref -->|"2. Updates local memory"| cache["Informer Local Cache (Read fast without hitting etcd)"]
    ref -->|"3. Pushes object key (ns/name)"| wq["Workqueue (Deduplicates keys & retries failures)"]
    wq -->|"4. Worker pops key"| rec["Reconcile Function (Compare Spec vs Status)"]
    rec -->|"5. Sends fix via API"| api
```

*Plain-text explanation*:
1. **List & Watch**: The controller first lists all objects it cares about, gets a `resourceVersion`, and opens a long-lived HTTP `Watch` stream (`?watch=true&resourceVersion=...`) using HTTP chunked transfer encoding. `kube-apiserver` pushes events (`ADDED`, `MODIFIED`, `DELETED`) immediately when `etcd` changes.
2. **Informer & Local Cache**: The controller stores objects in an in-memory cache so reading state is instant and puts almost zero load on `etcd`.
3. **Workqueue**: When an event arrives, only the object's key (like `mart-app/mart-sales`) goes into a workqueue. If 10 events fire in 1 millisecond, the workqueue collapses them into one item so the controller runs once against the latest state.
4. **Reconcile**: The controller reads **Desired State (`spec`)**, checks **Actual State (`status`)**, and sends API requests to close any gap.

#### D. `kube-scheduler`: Two-Step Placement (Filtering & Scoring)

When a new Pod is saved to `etcd`, its `.spec.nodeName` field is empty (`""`). `kube-scheduler` watches for unscheduled Pods and places each one in two phases:

1. **Filtering (Predicates)**: Throw out any node that *cannot* run the Pod (not enough free CPU/RAM for `requests`, node is cordoned `unschedulable`, node has a Taint the Pod does not tolerate, or `nodeSelector` does not match). If **zero** nodes pass filtering, the Pod stays `Pending` with a `FailedScheduling` event.
2. **Scoring (Priorities)**: Give every surviving node a score from 0 to 100 (for example, preferring nodes that spread Pods across hosts or already have free headroom). The highest-scoring node wins, and the scheduler sends a **Binding** API call to set `.spec.nodeName` on the Pod.

#### E. `kubelet` syncLoop and Static Pods

On every node (`knode-01..06`), `kubelet` runs as a normal Linux `systemd` service (`/usr/bin/kubelet`), **not** as a container. Its heart is a loop called `syncLoop` that listens to two sources:
1. **API Server**: Pods assigned to this node via `.spec.nodeName`.
2. **Local Disk (`/etc/kubernetes/manifests/`)**: **Static Pod** YAML files!

Control plane components (`kube-apiserver.yaml`, `etcd.yaml`, `kube-controller-manager.yaml`, `kube-scheduler.yaml`) on `kubeadm` clusters live in `/etc/kubernetes/manifests/`. `kubelet` reads those files directly—even if the API server is completely dead—and tells `containerd` to start them. `kubelet` then creates a read-only **mirror Pod** in `kube-system` (like `kube-apiserver-knode-01`) so you can see them with `kubectl get pods -n kube-system`.

---

### 3.3 The Kubernetes API: GVK, GVR, Object Anatomy & Lifecycle Mechanics

When you talk to `kube-apiserver` (or write YAML), you must understand how Kubernetes names and tracks every object.

#### A. GVK vs. GVR (How YAML Maps to HTTP URLs)

* **GVK (`Group`, `Version`, `Kind`)**: Used inside YAML manifests to identify *what kind of object* you are creating.
  * Example: `apiVersion: apps/v1` (Group=`apps`, Version=`v1`) and `kind: Deployment`.
  * Special case (**Core / Legacy Group**): Pods, Services, ConfigMaps, Secrets, Nodes, and Namespaces were in Kubernetes v1.0 before API groups existed. Their group is empty (`""`), so you write `apiVersion: v1`.
* **GVR (`Group`, `Version`, `Resource`)**: The lowercase plural HTTP REST path used by `kube-apiserver`.
  * Core group path: `/api/v1/namespaces/{namespace}/pods` (note `/api/`, singular!).
  * Named group path: `/apis/apps/v1/namespaces/{namespace}/deployments` (note `/apis/`, plural!).
  * Cluster-scoped resource path (like `Node` or `ClusterRole`): `/api/v1/nodes` or `/apis/storage.k8s.io/v1/storageclasses` (no `/namespaces/{ns}/` segment).

**API Stability Levels**:
* `v1alpha1` / `v1alpha2`: Experimental, disabled by default, may change or disappear without warning.
* `v1beta1` / `v1beta2`: Tested and generally enabled; format may still change slightly before GA (General Availability), with deprecation warnings across releases.
* `v1`: Stable and production-ready with long-term backward compatibility guarantees.

#### B. Anatomy of Every Kubernetes Object

Almost every Kubernetes object shares 5 top-level keys:
1. `apiVersion`: Group + Version (GVK part 1 & 2).
2. `kind`: Object type in PascalCase singular (GVK part 3).
3. `metadata`: Identity (`name`, `namespace`, `labels`, `annotations`, `uid`, `resourceVersion`, `generation`, `ownerReferences`, `finalizers`, `managedFields`, `creationTimestamp`).
4. `spec`: **What you want** (desired state).
5. `status`: **What is happening right now** (observed state, updated by controllers or `kubelet` via the `/status` subresource—users should not edit `status` directly).

#### C. `UID`, `resourceVersion`, and `generation`

* **`metadata.uid`**: A unique UUID generated by the API server when the object is created. If you delete a Pod named `web-1` and create a new Pod also named `web-1`, they have **different `uid` values**.
* **`metadata.resourceVersion`**: An internal string tied to `etcd`'s revision counter. It changes on **every** write (including `status` updates). Kubernetes uses it for **optimistic concurrency control** (if two controllers try to update the same object at once, the one holding an old `resourceVersion` gets `409 Conflict` instead of silently overwriting the other's work) and for resuming `Watch` streams.
* **`metadata.generation`**: An integer (`1`, `2`, `3`...) that increments **only when `.spec` changes** (not when `.status` or `.metadata` changes). Controllers compare `.metadata.generation` against `.status.observedGeneration` to tell you whether they have finished processing your latest YAML edit!

#### D. `ownerReferences`, Garbage Collection & Propagation Policies

Controllers link child objects to parent objects using `metadata.ownerReferences`. For example:
`Deployment (mart-sales)` → owns `ReplicaSet (mart-sales-7f8b4c9d6)` → owns `Pod (mart-sales-7f8b4c9d6-x9k2m)`.

When you delete the parent (`kubectl delete deploy mart-sales`), the **Garbage Collector** checks the deletion **propagation policy**:
1. **`Background` (Default for `kubectl delete`)**: API server deletes the Deployment immediately and returns right away. The Garbage Collector deletes its ReplicaSet and Pods asynchronously in the background.
2. **`Foreground` (`--cascade=foreground`)**: API server adds a `foregroundDeletion` finalizer to the Deployment and puts it in `Terminating` state. The Garbage Collector deletes all dependents that have `blockOwnerDeletion: true` *first*, and only removes the Deployment once children are gone.
3. **`Orphan` (`--cascade=orphan`)**: Deletes ONLY the Deployment and removes `ownerReferences` from the ReplicaSet, leaving the ReplicaSet and Pods running as orphans. (Very useful in emergencies when you need to recreate a Deployment spec without killing live Pods!)

#### E. `finalizers` (Safety Locks Before Deletion)

A **finalizer** is a string key inside `metadata.finalizers` (for example, `kubernetes.io/pvc-protection` on a PVC, or `finalizer.argocd.argoproj.io` on an ArgoCD Application).

```
User runs "kubectl delete pvc data-pg"
   │
   ▼
Does metadata.finalizers contain any entries?
   ├── NO  ──> Object is immediately removed from etcd.
   └── YES ──> API server sets metadata.deletionTimestamp (Status shows "Terminating")
               Object stays in etcd (read-only for spec) until the owning controller
               cleans up external disks/resources and removes its finalizer string!
```

*Plain-text explanation*: Finalizers prevent Kubernetes from erasing an API object before the external cleanup finishes (like detaching a SAN disk or deleting a cloud load balancer). If the controller responsible for removing that finalizer is dead or uninstalled, the object gets stuck in `Terminating` forever!

#### F. `managedFields`, Client-Side Apply vs. Server-Side Apply (SSA)

* **Client-Side Apply (older `kubectl apply` default)**: `kubectl` stores your last applied YAML inside a giant annotation (`kubectl.kubernetes.io/last-applied-configuration`) and calculates a three-way merge on your laptop. That breaks down when multiple tools (ArgoCD + HPA + Helm) touch different fields of the same object.
* **Server-Side Apply (`kubectl apply --server-side`, introduced in K8s v1.16, GA in v1.22)**: The API server itself tracks **field ownership** in `metadata.managedFields`. For instance, `argocd-controller` owns `spec.template.spec.containers[0].image`, while `kube-controller-manager` (HPA) owns `spec.replicas`. If two different managers try to change the *same* field, SSA catches the conflict safely instead of silently clobbering it.

#### G. Extending the API: CRDs & Operators

Kubernetes lets you register brand-new object types without recompiling `kube-apiserver`:
1. **CRD (`CustomResourceDefinition`)**: Tells `kube-apiserver` about a new `Group/Version/Kind` (like `clusters.postgresql.cnpg.io/v1` for `store-pg`) and its **OpenAPI v3 validation schema**. Immediately, `etcd` stores it and `kubectl get clusters` works.
2. **Operator = CRD + Custom Controller**: A CRD alone is just an entry in `etcd`. An **Operator** is a controller Pod running inside your cluster (like the CloudNativePG operator or ArgoCD controller) that watches those custom resources and automates human operational tasks (creating Pods, PVCs, backups, failovers).

---

## 4. Decision Tree: Control Plane Topology & API Write Methods

### 4.1 Choosing a Control Plane Topology

```
Where is this cluster running?
│
├── Local laptop learning / quick CI test?
│   └── Single-node cluster (Kind, Minikube, K3s) — 1 node runs Control Plane + Worker
│
├── Lab / Dev cluster (e.g., mart-lab)?
│   └── 1 Control Plane node (1 etcd) + Worker nodes
│       • Simple, low RAM/CPU cost
│       • Warning: Zero HA — if the control plane node reboots, API stops
│
└── Production cluster (e.g., Paloma knode-01..06)?
    │
    ├── Standard HA (< 500–1,000 nodes) ──> Stacked etcd (3 Control Plane nodes behind VIP/LB)
    │   • etcd runs as a Static Pod on each of the 3 control plane nodes
    │   • Easiest to manage and upgrade with kubeadm
    │
    └── Massive scale (> 1,000 nodes or extreme etcd IOPS) ──> External etcd
        • 3 or 5 dedicated etcd servers separate from kube-apiserver nodes
        • Higher setup and certificate maintenance complexity
```

### 4.2 Choosing How to Modify API Objects (`apply` vs `SSA` vs `patch` vs `replace`)

```
Need to create or update a Kubernetes object?
│
├── Managing manifests from Git / CI / ArgoCD?
│   ├── Single tool manages the file ──> kubectl apply -f file.yaml (or GitOps sync)
│   └── Multiple controllers share fields (e.g. HPA + ArgoCD) ──> kubectl apply --server-side -f file.yaml
│
├── Making a quick surgical change to one field (e.g. scaling or adding an annotation)?
│   └── Use kubectl patch / kubectl scale / kubectl annotate
│
└── Replacing an immutable field (like Job spec.template or Pod image via replace)?
    └── Use kubectl replace --force (deletes & recreates — causes brief disruption!)
```

---

## 5. Tradeoff Analysis

### 5.1 Stacked `etcd` vs. External `etcd`

| Dimension | Stacked `etcd` (Standard `kubeadm` HA) | External `etcd` (Dedicated DB Nodes) |
| :--- | :--- | :--- |
| **Minimum Control Nodes** | 3 servers | 6 servers (3 API/Scheduler/CM + 3 dedicated `etcd`) |
| **Setup & Upgrades** | Automated by `kubeadm` | Manual certs, peering, and separate upgrades |
| **Disk I/O Isolation** | Shares host CPU/disk with API Server | Dedicated NVMe I/O for `etcd` only |
| **Failure Blast Radius** | Losing 1 control node loses both 1 API & 1 `etcd` | Losing an API node leaves `etcd` intact |
| **Best For** | 95% of production clusters (including Paloma) | Very large clusters (>1,000 nodes) with heavy watch churn |

### 5.2 Client-Side Apply vs. Server-Side Apply (SSA)

| Dimension | Client-Side Apply (`kubectl apply`) | Server-Side Apply (`kubectl apply --server-side`) |
| :--- | :--- | :--- |
| **Where diff logic runs** | On your laptop (`kubectl` client) | Inside `kube-apiserver` |
| **Tracking mechanism** | `last-applied-configuration` annotation (262 KB limit risk on huge CRDs!) | `metadata.managedFields` (structured per-manager ownership) |
| **Multi-actor safety** | Poor — easy to overwrite HPA `replicas` or webhook defaults | Strong — detects conflicts (`--force-conflicts` if intentional) |
| **Best For** | Quick single-user scripts & legacy workflows | GitOps (ArgoCD), Operators, large CRDs (Cilium, CNPG, Istio) |

### 5.3 Garbage Collection Deletion Policies

| Policy | Command Flag | Behavior | When to Use |
| :--- | :--- | :--- | :--- |
| **Background** | `--cascade=background` (default) | Parent disappears immediately; children cleaned up asynchronously | Everyday `kubectl delete deploy ...` |
| **Foreground** | `--cascade=foreground` | Parent stays `Terminating` until all children finish deleting | Automation/scripts waiting until every Pod is truly gone |
| **Orphan** | `--cascade=orphan` | Parent deleted; children stay alive with `ownerReferences` stripped | Fixing a broken Deployment spec without dropping live Pods |

---

## 6. Command Deep Dive (Daily-First Order)

> **Human-Way Rule**: We keep every command short, readable, and safe—at most one pipe (`| grep`), no `&&` chains, no loops, no `$(...)`. Always run read-only inspection commands *before* any mutating command.

### 6.1 API Discovery & Schema Exploration (`api-resources`, `api-versions`, `explain`)

| Command / Flag | What It Does | When You Use It |
| :--- | :--- | :--- |
| `k api-resources` | Lists all resource types the cluster knows (Core + CRDs), short names, API group, and whether namespaced | Finding exact plural names, short names (`po`, `rs`, `sc`), or CRD groups |
| `k api-resources --namespaced=false` | Shows only cluster-scoped resources (`Node`, `PV`, `StorageClass`, `ClusterRole`) | Checking whether a resource needs `-n <namespace>` |
| `k api-versions` | Lists all enabled `group/version` pairs on the API server | Checking which API version (`apps/v1`, `policy/v1`, `gateway.networking.k8s.io/v1`) is active |
| `k explain <resource>.<field>` | Prints live OpenAPI documentation straight from `kube-apiserver` | Checking field types, valid enum values, and defaults without leaving terminal |
| `k explain <resource> --recursive` | Shows the full field tree under an object | Finding exact field paths like `.spec.strategy.rollingUpdate` |

**Step-by-step discovery**:
1. Check if the cluster knows a resource (for example, CloudNativePG clusters or StorageClasses):
   ```bash
   kubectl api-resources | grep cluster
   ```
   *What you should see*: Rows showing `NAME`, `SHORTNAMES`, `APIVERSION`, `NAMESPACED`, and `KIND` (for example, `clusters   postgresql.cnpg.io/v1   true   Cluster`).
2. Inspect the fields of `metadata.ownerReferences` or `Deployment.spec.strategy`:
   ```bash
   kubectl explain deployment.spec.strategy.rollingUpdate
   ```
   *What you should see*: Field types (`intOrString`), descriptions, and defaults (`25%`) directly from your cluster's exact Kubernetes version.

---

### 6.2 Inspecting Object Anatomy, `managedFields`, and Raw API Paths

| Command / Flag | What It Does | When You Use It |
| :--- | :--- | :--- |
| `k get deploy mart-sales -n mart-app -o yaml` | Prints the full stored object including `metadata`, `spec`, and `status` | Checking `generation`, `resourceVersion`, `ownerReferences`, and `status` |
| `k get deploy mart-sales -n mart-app -o yaml --show-managed-fields` | Includes `metadata.managedFields` (hidden by default since K8s v1.21) | Seeing which controller or user owns each field |
| `k get --raw /livez?verbose` | Queries the API server liveness checks directly (HTTP GET) | Verifying `etcd`, `poststarthook`, and API server health |
| `k get --raw /readyz?verbose` | Queries readiness checks directly | Checking if the API server is ready to serve traffic |
| `k get --raw /apis/apps/v1` | Calls a GVR REST endpoint directly as raw JSON | Learning how `kubectl` talks REST under the hood |
| `k get pods -n mart-app -w` | Opens a live `Watch` stream showing `ADDED`/`MODIFIED`/`DELETED` updates | Watching rollouts or restarts happen in real time without polling |

**Step-by-step inspection**:
1. Check API server health checks (read-only):
   ```bash
   kubectl get --raw /livez?verbose
   ```
   *What you should see*: Lines ending in `ok` for `ping`, `log`, `etcd`, and `livez check passed` at the bottom.
2. Check if any `etcd` health check is failing:
   ```bash
   kubectl get --raw /readyz?verbose | grep etcd
   ```
   *What you should see*: `[+]etcd ok` and `[+]etcd-readiness ok`.
3. Inspect a Pod's `ownerReferences` and `resourceVersion` (read-only):
   ```bash
   kubectl get pod -n mart-app -o yaml | grep -A 6 ownerReferences
   ```
   *What you should see*: The `kind: ReplicaSet`, `name`, `uid`, and `controller: true` pointing to the parent ReplicaSet.

#### Advanced (optional): Extracting specific API fields cleanly
The simple commands above (`kubectl get ... -o yaml | grep ...` and reading by eye) are normally enough for daily troubleshooting. When you have 50 objects and want a compact table of `NAME`, `GENERATION`, and `OBSERVED`, you can use `-o custom-columns`:
```bash
kubectl get deploy -n mart-app -o custom-columns=NAME:.metadata.name,GEN:.metadata.generation,OBS:.status.observedGeneration
```

---

### 6.3 Server-Side Apply, Diff, and Safe Deletion (`apply`, `diff`, `delete`)

| Command / Flag | What It Does | When You Use It |
| :--- | :--- | :--- |
| `k diff -f deploy.yaml` | Runs a server-side dry-run and shows a line-by-line diff against live cluster state | **Always run before applying** risky production changes |
| `k apply --server-side -f deploy.yaml` | Applies manifest using Server-Side Apply (`managedFields`) | Safe GitOps / multi-controller updates |
| `k delete deploy test-app --cascade=orphan` | Deletes Deployment object while keeping ReplicaSet and Pods running | Emergency: detach workload without downtime (**mutating**) |
| `k delete deploy test-app --cascade=foreground` | Waits for child ReplicaSets and Pods to terminate before finishing | Scripts that need cleanup to finish before next step (**mutating**) |

---

### 6.4 Control Plane Diagnostics (`etcdctl`, `kubeadm`, `journalctl`, `crictl`)

> **Warning — Destructive Operations**: Commands like `etcdctl snapshot restore`, `etcdctl defrag` (causes brief pauses on that member), or editing `/etc/kubernetes/manifests/*.yaml` directly affect the cluster brain. Always take a fresh `etcd` snapshot and read current status first.

**Step 1: Check cluster certificate expiry (read-only, run on a control plane node like `knode-01`)**:
```bash
sudo kubeadm certs check-expiration
```
*What you should see*: A table listing `apiserver`, `apiserver-etcd-client`, `etcd-server`, etc., with `RESIDUAL TIME` (kubeadm defaults to 1 year; renew before 0 days!).

**Step 2: Check `etcd` cluster member health (read-only, run on control plane node)**:
```bash
sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key endpoint status --write-out=table
```
*What you should see*: A table showing `ENDPOINT`, `ID`, `VERSION`, `DB SIZE`, `IS LEADER` (`true` on one node), and `RAFT TERM`. Notice if `DB SIZE` is approaching your `--quota-backend-bytes` limit (default 2 GiB unless raised to 8 GiB).

**Step 3: Save a verified `etcd` backup (safe snapshot, run on control plane node)**:
```bash
sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key snapshot save /tmp/etcd-backup.db
```
*What you should see*: `Snapshot saved at /tmp/etcd-backup.db`.

**Step 4: Verify the snapshot is not empty or corrupt**:
```bash
sudo ETCDCTL_API=3 etcdctl --write-out=table snapshot status /tmp/etcd-backup.db
```
*What you should see*: `HASH`, `REVISION`, `TOTAL KEYS` (must be `> 0`), and `TOTAL SIZE`.

**Step 5: Inspect `kubelet` and control plane Static Pods on the node (read-only)**:
```bash
sudo journalctl -u kubelet -n 50 --no-pager
```
```bash
sudo crictl ps | grep kube-apiserver
```
*What you should see*: Active `kubelet` logs with no `connection refused` or certificate errors, and `kube-apiserver` in `Running` state.

---

## 7. Configuration Breakdown: Line by Line & Field-Level Reference

### 7.1 Static Pod Manifest: `/etc/kubernetes/manifests/kube-apiserver.yaml`

Control plane services on `kubeadm` clusters run as Static Pods managed locally by `kubelet`.

```yaml
apiVersion: v1                                         # Core API group, version v1
kind: Pod                                              # Static Pods are always kind: Pod
metadata:
  name: kube-apiserver                                 # Base name (kubelet appends -knode-01 for mirror Pod)
  namespace: kube-system                               # System namespace for control plane components
spec:
  hostNetwork: true                                    # Uses node's real network interfaces & IP directly
  priorityClassName: system-node-critical              # Protects API Server from OOM/eviction under pressure
  containers:
  - name: kube-apiserver
    image: registry.k8s.io/kube-apiserver:v1.32.0      # Version-pinned upstream API server image
    command:
    - kube-apiserver
    - --advertise-address=192.0.2.215               # IP announced to cluster members (knode-01 IP)
    - --allow-privileged=true                          # Allows privileged Pods (needed by CNI/CSI DaemonSets)
    - --authorization-mode=Node,RBAC                   # Node authorizer for kubelets + RBAC for users/apps
    - --client-ca-file=/etc/kubernetes/pki/ca.crt      # CA that verifies client certificates (kubectl)
    - --enable-admission-plugins=NodeRestriction       # Stops a kubelet from modifying another node's Pods
    - --etcd-servers=https://127.0.0.1:2379            # Local etcd client endpoint (TLS encrypted)
    - --secure-port=6443                               # HTTPS port for all cluster traffic
    - --service-cluster-ip-range=10.96.0.0/12          # Virtual IP CIDR reserved for ClusterIP Services
    - --tls-cert-file=/etc/kubernetes/pki/apiserver.crt
    - --tls-private-key-file=/etc/kubernetes/pki/apiserver.key
```

### 7.2 Static Pod Manifest: `/etc/kubernetes/manifests/etcd.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: etcd
  namespace: kube-system
spec:
  hostNetwork: true                                    # Required so etcd peers can reach ports 2379/2380
  priorityClassName: system-node-critical              # Never evict etcd under memory pressure
  containers:
  - name: etcd
    image: registry.k8s.io/etcd:3.5.16-0
    command:
    - etcd
    - --data-dir=/var/lib/etcd                         # Host directory storing Raft WAL and boltdb snapshot
    - --listen-client-urls=https://127.0.0.1:2379,https://192.0.2.215:2379
    - --listen-peer-urls=https://192.0.2.215:2380   # Port 2380 is for peer-to-peer Raft replication
    - --heartbeat-interval=100                         # Leader sends heartbeat every 100 ms
    - --election-timeout=1000                          # Wait 1000 ms before starting a new leader election
    - --quota-backend-bytes=8589934592                 # 8 GiB DB limit (default 2 GiB fills quickly on busy clusters)
    - --auto-compaction-retention=1                    # Compact MVCC key revisions older than 1 hour
```

### 7.3 Field-Level Reference Blocks (Core API & Metadata Fields)

#### 1. `.metadata.uid`
* **FIELD**: `.metadata.uid`
* **TYPE**: `string` (UUID v4)
* **MEANING**: Cluster-unique identifier generated by `kube-apiserver` when an object is created.
* **EXPECTED VALUES**: Server-generated UUID string (e.g., `a8f12c90-7b1e-4e92-9c31-1234567890ab`). Read-only; never set manually in YAML.
* **EXAMPLE**: `uid: "9c8b7a60-3d21-4f88-a111-556677889900"`
* **WHY IT EXISTS**: Names can be reused after deletion; `uid` guarantees exact identity across time for garbage collection and `ownerReferences`.
* **OPERATIONAL USE**: Confirming whether a Pod or PVC was recreated (`uid` changed) or is the exact same object.
* **OUTPUT INTERPRETATION**: Different `uid` before and after an incident means the object was deleted and recreated, not merely restarted in place.
* **TROUBLESHOOTING**: If `ownerReferences[].uid` does not match the parent's current `.metadata.uid`, the Garbage Collector treats the child as orphaned and deletes it.
* **RELATED FIELDS**: `.metadata.name`, `.metadata.ownerReferences[].uid`.

#### 2. `.metadata.resourceVersion`
* **FIELD**: `.metadata.resourceVersion`
* **TYPE**: `string` (opaque token, typically numeric string backed by `etcd` revision)
* **MEANING**: Version stamp of the object's state in `etcd`, updated on every write (both `spec` and `status`).
* **EXPECTED VALUES**: Opaque string managed by `kube-apiserver`. Optional on create; must match current server value on `PUT` updates.
* **EXAMPLE**: `resourceVersion: "48291043"`
* **WHY IT EXISTS**: Enables optimistic concurrency control (`409 Conflict` if stale) and resumable `Watch` streams without missing events.
* **OPERATIONAL USE**: Debugging controller race conditions and checking why a `PUT` update returned `409 Conflict`.
* **OUTPUT INTERPRETATION**: Rapidly jumping `resourceVersion` numbers indicate heavy update/status churn on that object (e.g., an operator fighting another controller).
* **TROUBLESHOOTING**: `Too old resource version` errors in `kubelet` or controller logs mean the client fell behind `etcd`'s compaction window and must re-list.
* **RELATED FIELDS**: `.metadata.generation`, `.metadata.managedFields`.

#### 3. `.metadata.generation`
* **FIELD**: `.metadata.generation`
* **TYPE**: `integer` (`int64`)
* **MEANING**: Sequence number representing the version of `.spec` (desired state) only.
* **EXPECTED VALUES**: Starts at `1` on creation; increments by `1` whenever `.spec` changes. Does *not* exist or increment on resources without a `.spec` or status tracking, though standard workloads all track it.
* **EXAMPLE**: `generation: 4`
* **WHY IT EXISTS**: Separates user spec edits from noisy `.status` updates so controllers know if they still need to reconcile a new configuration.
* **OPERATIONAL USE**: Comparing `.metadata.generation` with `.status.observedGeneration` to verify a Deployment or CRD Operator has seen your latest YAML change.
* **OUTPUT INTERPRETATION**: `generation == status.observedGeneration` means the controller picked up the latest spec; `generation > observedGeneration` means the controller has not processed the edit yet (or is stuck/down).
* **TROUBLESHOOTING**: If `generation` keeps incrementing without you touching Git, check if ArgoCD, Helm, or a webhook is fighting an external edit.
* **RELATED FIELDS**: `.status.observedGeneration`, `.metadata.resourceVersion`.

#### 4. `.metadata.ownerReferences`
* **FIELD**: `.metadata.ownerReferences`
* **TYPE**: `array` of objects (`OwnerReference`)
* **MEANING**: List of parent objects that own and control the lifecycle of this dependent object.
* **EXPECTED VALUES**: Optional array; populated automatically by controllers (`Deployment`, `ReplicaSet`, `StatefulSet`, `Job`, Operators).
* **EXAMPLE**:
  ```yaml
  ownerReferences:
  - apiVersion: apps/v1
    kind: ReplicaSet
    name: mart-sales-7f8b4c9d6
    uid: 11223344-5566-7788-99aa-bbccddeeff00
    controller: true
    blockOwnerDeletion: true
  ```
* **WHY IT EXISTS**: Enables cascading Garbage Collection (deleting a Deployment cleans up ReplicaSets and Pods) and lets controllers find their own children cleanly.
* **OPERATIONAL USE**: Tracing a broken Pod back to its ReplicaSet and Deployment, or verifying whether an Operator owns a Secret/PVC.
* **OUTPUT INTERPRETATION**: `controller: true` identifies the managing parent. An object with no `ownerReferences` is standalone (will not be auto-deleted when a parent disappears).
* **TROUBLESHOOTING**: Cross-namespace `ownerReferences` are **forbidden** by Kubernetes—a namespaced object cannot own an object in a different namespace, and a namespaced object cannot own a cluster-scoped object.
* **RELATED FIELDS**: `.metadata.uid`, `.metadata.finalizers`.

#### 5. `.metadata.finalizers`
* **FIELD**: `.metadata.finalizers`
* **TYPE**: `array` of `string`
* **MEANING**: Pre-deletion hooks that block `etcd` removal until listed strings are cleared by responsible controllers.
* **EXPECTED VALUES**: Optional array of DNS-style keys (e.g., `kubernetes.io/pvc-protection`, `foregroundDeletion`, `resources-finalizer.argocd.argoproj.io`).
* **EXAMPLE**:
  ```yaml
  finalizers:
  - kubernetes.io/pvc-protection
  ```
* **WHY IT EXISTS**: Ensures external resources (disks, cloud load balancers, child records) are cleaned up safely *before* Kubernetes forgets the object exists.
* **OPERATIONAL USE**: Diagnosing why a Namespace, PVC, or ArgoCD Application is stuck in `Terminating`.
* **OUTPUT INTERPRETATION**: If `.metadata.deletionTimestamp` is set AND `.metadata.finalizers` is non-empty, Kubernetes is waiting for a controller to finish cleanup and remove its finalizer entry.
* **TROUBLESHOOTING**: Never strip a finalizer blindly—first check why the controller cannot complete cleanup (e.g., a Pod is still mounting the PVC, or the Operator Pod is crashed). Stripping finalizers can orphan real cloud/SAN disks.
* **RELATED FIELDS**: `.metadata.deletionTimestamp`, `.metadata.ownerReferences`.

#### 6. `CustomResourceDefinition` (`.spec.group`, `.spec.scope`, `.spec.versions`)
* **FIELD**: `CustomResourceDefinition.spec` (`group`, `scope`, `versions[*].schema.openAPIV3Schema`)
* **TYPE**: `object` (`apiextensions.k8s.io/v1`)
* **MEANING**: Registers a brand-new custom API resource type (`GVK`/`GVR`) and its OpenAPI schema with `kube-apiserver`.
* **EXPECTED VALUES**: `scope` must be `"Namespaced"` or `"Cluster"`. At least one version must have `served: true` and exactly one version must have `storage: true`.
* **EXAMPLE**:
  ```yaml
  apiVersion: apiextensions.k8s.io/v1
  kind: CustomResourceDefinition
  metadata:
    name: appreleases.devops.paloma.example
  spec:
    group: devops.paloma.example
    scope: Namespaced
    names:
      plural: appreleases
      singular: apprelease
      kind: AppRelease
      shortNames: ["ar"]
    versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: ["appName", "version"]
              properties:
                appName: { type: string }
                version: { type: string }
  ```
* **WHY IT EXISTS**: Lets platform teams and tools like CloudNativePG (`store-pg`), Cilium, and ArgoCD extend Kubernetes natively without modifying Kubernetes source code.
* **OPERATIONAL USE**: Installing Operators, checking why a custom resource YAML failed schema validation, or checking available CRD versions during cluster upgrades.
* **OUTPUT INTERPRETATION**: `kubectl get crd <name>` shows creation age; `kubectl describe crd <name>` shows `Stored Versions` and `Conditions` (`Established: True`, `NamesAccepted: True`).
* **TROUBLESHOOTING**: If `kubectl apply` rejects a custom resource with `strict decoding error` or `Invalid value`, `openAPIV3Schema` blocked an invalid field or missing required key.
* **RELATED FIELDS**: `.spec.versions[*].subresources.status`, `.status.storedVersions`.

---

## 8. What Can You Change? (Customization & Blast Radius)

| Setting | Where to Change | Default | Blast Radius / Risk |
| :--- | :--- | :--- | :--- |
| **API Server Flags** | `/etc/kubernetes/manifests/kube-apiserver.yaml` | Depends on `kubeadm` | **Critical**: Saving edits auto-restarts `kube-apiserver` in ~10s; a YAML typo takes the API down on that node. |
| **`etcd` Quota Size** | `/etc/kubernetes/manifests/etcd.yaml` (`--quota-backend-bytes`) | `2147483648` (2 GiB) | **High**: Raise to `8589934592` (8 GiB) on busy clusters to prevent read-only `database space exceeded` lockups. |
| **`etcd` Election Timeout** | `/etc/kubernetes/manifests/etcd.yaml` (`--election-timeout`) | `1000` ms | **High**: Increase slightly only on high-latency links; keep at least 5–10x `--heartbeat-interval`. |
| **Static Pod Manifest Path** | `/var/lib/kubelet/config.yaml` (`staticPodPath`) | `/etc/kubernetes/manifests` | **Critical**: Changing without moving manifests drops control plane Pods on that node. |
| **Kubelet Cgroup Driver** | `/var/lib/kubelet/config.yaml` (`cgroupDriver`) | `systemd` (modern) | **Critical**: Must match `containerd` (`SystemdCgroup = true`). Mismatch crashes `kubelet`. |

---

## 9. Troubleshooting Common Problems

### Diagnostic Workflow
1. **Check API Reachability**: Can `kubectl` reach port `6443`? Run `kubectl get --raw /livez?verbose`.
2. **Check Control Plane Containers on Node**: SSH into `knode-01` and run `sudo crictl ps -a | grep kube-apiserver` or `etcd`.
3. **Check `etcd` Quorum & Disk Alarms**: Run `etcdctl endpoint status` and `etcdctl alarm list`.
4. **Check `kubelet` Logs**: Run `sudo journalctl -u kubelet -n 50 --no-pager`.

---

### Scenario 1: `etcd` Database Space Exceeded (Cluster Locked Read-Only)
* **Symptom**: Every `kubectl apply`, `create`, or Pod scheduling fails with `etcdserver: mvcc: database space exceeded`. Reads still work, but writes fail cluster-wide.
* **Hypothesis**: `etcd` MVCC history filled the default 2 GiB database quota, triggering the `NOSPACE` alarm.
* **Step-by-Step Verification & Fix** (run on `knode-01`):
  1. Check active alarms (read-only):
     ```bash
     sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key alarm list
     ```
  2. Check current revision (read-only):
     ```bash
     sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key endpoint status --write-out=table
     ```
  3. Compact up to the current revision (replace `<rev>` with the `REVISION` number from step 2):
     ```bash
     sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key compact <rev>
     ```
  4. Defragment each `etcd` member **one node at a time** to actually free disk space:
     ```bash
     sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key defrag
     ```
  5. Disarm the `NOSPACE` alarm so writes resume:
     ```bash
     sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key alarm disarm
     ```
  6. Long-term prevention: raise `--quota-backend-bytes=8589934592` in `/etc/kubernetes/manifests/etcd.yaml`.

### Scenario 2: Broken Admission Webhook Blocks the Entire Cluster
* **Symptom**: You cannot create or delete any Pod or Deployment. `kubectl apply` returns `Internal error occurred: failed calling webhook "...": connection refused`.
* **Hypothesis**: A `ValidatingWebhookConfiguration` or `MutatingWebhookConfiguration` has `failurePolicy: Fail`, and its webhook backend Pod is crashed or scaled to 0.
* **Step-by-Step Verification & Fix**:
  1. List webhook configurations (read-only):
     ```bash
     kubectl get validatingwebhookconfigurations
     ```
  2. Check the failing webhook's service/namespace (`kubectl describe validatingwebhookconfiguration <name>`). If the backend Pod is simply crashed, fix that Pod first!
  3. **Emergency break-glass fix** (only if the webhook Pod cannot start because it is blocking *itself*, or if it belongs to a removed tool): delete or patch the webhook configuration:
     ```bash
     kubectl delete validatingwebhookconfiguration <webhook-name>
     ```

### Scenario 3: Total `etcd` Quorum Loss (2 of 3 Control Nodes Dead)
* **Symptom**: `kubectl` commands hang and return `Error from server: etcdserver: no leader`.
* **Hypothesis**: Only 1 of 3 `etcd` members is alive, so quorum (2) is lost and `etcd` refuses writes and linearizable reads.
* **Fix** (**Warning — Destructive! Only do this if dead nodes cannot be recovered**):
  1. Verify you have a verified snapshot file (`/tmp/etcd-backup.db`).
  2. Restore onto a clean `--data-dir` (for example `/var/lib/etcd-restored`), update `/etc/kubernetes/manifests/etcd.yaml` to point `--data-dir` there, or rebuild the cluster members using `etcdctl snapshot restore`:
     ```bash
     sudo ETCDCTL_API=3 etcdctl snapshot restore /tmp/etcd-backup.db --data-dir=/var/lib/etcd-restored --name=knode-01 --initial-cluster=knode-01=https://192.0.2.215:2380 --initial-advertise-peer-urls=https://192.0.2.215:2380
     ```

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) | Command to Run |
| :--- | :--- | :--- |
| `connection refused` on port `6443` | `kube-apiserver` static pod crashed (bad flag/YAML typo) | `sudo crictl ps -a \| grep apiserver` |
| `etcdserver: no leader` | Quorum lost or severe disk I/O / network latency | `sudo journalctl -u kubelet -n 50` (and check `etcdctl endpoint health`) |
| `mvcc: database space exceeded` | `etcd` hit storage quota (default 2 GiB) | `etcdctl alarm list` |
| `x509: certificate has expired` | 1-year `kubeadm` cluster certs expired | `sudo kubeadm certs check-expiration` |
| `409 Conflict` when applying/patching | Stale `resourceVersion` or Server-Side Apply field conflict | `kubectl get <res> -o yaml --show-managed-fields` |
| Object stuck in `Terminating` | Uncleared `metadata.finalizers` entry | `kubectl get <res> -o yaml \| grep -A 5 finalizers` |

---

## 10. Key Callouts & Exam Alerts

### ⚠️ Exam Alert (CKA / CKAD / CKS)
* **Static Pods ignore `kube-scheduler`**: Any manifest placed in `/etc/kubernetes/manifests/` (or the path in `staticPodPath` in `/var/lib/kubelet/config.yaml`) is started directly by `kubelet` on that exact node. You cannot delete a Static Pod with `kubectl delete pod`—`kubelet` immediately recreates it until you remove the YAML file from the node's disk!
* **`etcd` Compaction vs. Defrag**: `etcdctl compact` cleans internal history, **not** disk size. You must run `etcdctl defrag` to free OS disk blocks.
* **Core Group REST Path**: Core resources (`v1`) use `/api/v1/...`, while named groups (`apps/v1`) use `/apis/apps/v1/...`.

### 🧠 Retrieval Practice
1. In a 5-node `etcd` cluster, how many nodes are needed for quorum, and how many node failures can it survive?
2. Why do Mutating Admission Webhooks always run *before* Validating Admission Webhooks?
3. What is the difference between `metadata.resourceVersion` and `metadata.generation`?
4. If you run `kubectl delete deploy mart-sales --cascade=orphan`, what happens to its Pods?

### ⚡ Common Mistake
* **Editing `/etc/kubernetes/manifests/kube-apiserver.yaml` without making a backup copy outside that folder!** Never leave a backup file *inside* `/etc/kubernetes/manifests/` either! `kubelet` tries to run **every** file in that directory, even `kube-apiserver.yaml.bak`, causing port `6443` conflicts. Always save backups in `/tmp/` or `/root/`.

### 📋 Key Concept
* **Everything in Kubernetes is Level-Triggered Reconciliation**: Controllers do not rely on catching a one-time event and hoping it works. They continuously read *Desired State (`spec`)* from the API server, compare it to *Actual State (`status`)* via Informers and caches, and push fixes until both match.

### 💡 Pro Tip
* Put `/var/lib/etcd` on dedicated fast NVMe SSD storage. Slow disk `fsync` writes cause Raft heartbeats to miss `election-timeout`, triggering constant leader elections that make the whole cluster feel sluggish or drop API connections.

### 🔬 Hands-On Exercise
Run these safe, read-only exploration steps against your lab or dev cluster (`mart-lab`):
1. List all API groups and check if CloudNativePG (`postgresql.cnpg.io`) or Cilium CRDs exist:
   ```bash
   kubectl api-resources | grep cnpg
   ```
2. Check your API server's live health endpoints:
   ```bash
   kubectl get --raw /livez?verbose
   ```
3. Inspect the exact schema of `.metadata.ownerReferences` using built-in API docs:
   ```bash
   kubectl explain pod.metadata.ownerReferences
   ```
4. Pick a running Deployment in `mart-app` and compare `generation` vs `observedGeneration`:
   ```bash
   kubectl get deploy -n mart-app -o yaml | grep -E "generation|observedGeneration"
   ```

---

## 11. Cheat Sheet

| Action | Human-Way Command |
| :--- | :--- |
| List all resource types & short names | `kubectl api-resources` |
| List cluster-scoped resources only | `kubectl api-resources --namespaced=false` |
| List enabled API versions | `kubectl api-versions` |
| Inspect YAML schema of any field | `kubectl explain <kind>.<field>` |
| Check API server & `etcd` health | `kubectl get --raw /livez?verbose` |
| Inspect field ownership (`managedFields`) | `kubectl get <res> <name> -o yaml --show-managed-fields` |
| Preview changes before applying | `kubectl diff -f manifest.yaml` |
| Apply using Server-Side Apply | `kubectl apply --server-side -f manifest.yaml` |
| Delete Deployment but keep Pods alive | `kubectl delete deploy <name> --cascade=orphan` |
| Check `kubeadm` cert expiration | `sudo kubeadm certs check-expiration` |
| Check `kubelet` logs on node | `sudo journalctl -u kubelet -n 50 --no-pager` |
| Save `etcd` snapshot | `sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=... --cert=... --key=... snapshot save /tmp/backup.db` |
| Verify `etcd` snapshot | `sudo ETCDCTL_API=3 etcdctl --write-out=table snapshot status /tmp/backup.db` |

---

## 12. Assessment & Practice Exercises

### A. Knowledge Check
1. Why is `kube-apiserver` designed to be stateless while `etcd` is stateful, and how does that help Production High Availability?
2. Why does a 4-node `etcd` cluster offer **no** extra fault tolerance compared to a 3-node `etcd` cluster?
3. Explain why controllers use a **Watch + Informer Cache + Workqueue** pattern instead of running `GET` requests in a `while` loop every second.

### B. Command Practice (Predict Output First!)
Before running or reading the answer, predict what each command returns and why:
1. You edit `replicas: 3` to `replicas: 4` on `deploy/mart-sales` and save it. Does `metadata.generation` increment? What if a Pod crashes and `status.readyReplicas` changes from `3` to `2`?
2. What does `kubectl get --raw /apis/apps/v1/namespaces/mart-app/deployments/mart-sales` return compared to `kubectl get deploy mart-sales -n mart-app -o json`?
3. You run `kubectl delete pod kube-apiserver-knode-01 -n kube-system`. What happens 5 seconds later?

### C. YAML / API Reading
Read this snippet from `kubectl get deploy mart-banking -n mart-app -o yaml` and answer the questions below:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mart-banking
  namespace: mart-app
  generation: 7
  uid: 5e91b23a-1122-4455-8899-aabbccddeeff
  finalizers:
  - foregroundDeletion
  deletionTimestamp: "2026-12-01T10:15:00Z"
status:
  observedGeneration: 7
  replicas: 2
  readyReplicas: 2
```
1. What is the **GVK** and what HTTP **GVR** path stores this object?
2. Is this Deployment healthy and running, or being deleted? How do you know?
3. Why is the Deployment still sitting in `etcd` even though `deletionTimestamp` is set?

### D. Troubleshooting Scenario
**Symptom**: You push a new Pod manifest to `mart-app` (`kubectl apply -f worker.yaml`) and get `pod/worker-job created`. Immediately after, `kubectl get pod worker-job -n mart-app` shows `Pending` for 10 minutes. Meanwhile, `kubectl get --raw /livez?verbose` returns `ok`.

**Hints (Read before jumping to the solution!)**:
* *Hint 1*: If the Pod object already exists in `etcd`, did `kube-apiserver` and `etcd` succeed?
* *Hint 2*: Which component turns an empty `.spec.nodeName` into an actual node assignment?
* *Hint 3*: Run `kubectl describe pod worker-job -n mart-app` and look at `Events`—if `Events` is completely empty, what should you check on `knode-01`?

### E. Practical Challenge
1. Using `kubectl explain`, find the exact field path and data type for:
   * A Deployment's `maxSurge` setting
   * A CustomResourceDefinition's storage flag
2. Write down the exact 4-step safe `etcd` backup-and-verify sequence you would run before upgrading `knode-01` from Kubernetes `v1.31` to `v1.32`.

### F. Competency Checklist
Before moving to Lesson 0002, make sure you can do all of these without guessing:
- [ ] Explain the roles of `kube-apiserver`, `etcd`, `kube-controller-manager`, `kube-scheduler`, and `kubelet`.
- [ ] Trace all 7 stages of a `kubectl apply` request inside `kube-apiserver`.
- [ ] Calculate `etcd` quorum for any odd cluster size (3, 5, 7) and explain why even sizes are avoided.
- [ ] Distinguish `GVK` from `GVR` and Core (`/api/v1`) from Named (`/apis/<group>/<version>`) API paths.
- [ ] Explain `UID`, `resourceVersion`, `generation`, `ownerReferences`, `finalizers`, and `managedFields`.
- [ ] Inspect API schemas with `kubectl explain`, `kubectl api-resources`, and `kubectl get --raw`.
- [ ] Take and verify an `etcd` snapshot and locate Static Pod manifests in `/etc/kubernetes/manifests/`.

---

### Answer Key

#### Multiple-Choice & Scenario Quiz (Comprehension Check)

**Question 1**: In a 5-node `etcd` cluster, how many healthy nodes are required for writes to succeed?
* **A)** 2
* **B)** 3
* **C)** 4
* **D)** 5
* **Correct Answer**: **B** ($\lfloor 5 / 2 \rfloor + 1 = 2 + 1 = 3$).
  * *Why A is wrong*: 2 out of 5 is a minority; two nodes cannot form a majority, so writes fail to prevent split-brain.
  * *Why C and D are wrong*: Quorum only requires a strict majority (3), not 4 or all 5—that is why a 5-node cluster can lose up to 2 nodes and still stay online.

**Question 2**: You run `kubectl apply -f app.yaml` and see `deployment.apps/app created`, yet `kubectl get pods` in that namespace shows zero Pods and zero ReplicaSets. Which component is most likely stuck or down?
* **A)** `kube-scheduler`
* **B)** `kube-controller-manager`
* **C)** `kubelet`
* **D)** `kube-apiserver`
* **Correct Answer**: **B**.
  * *Why A is wrong*: `kube-scheduler` only assigns existing `Pending` Pods to nodes. If `kube-scheduler` were down, the ReplicaSet and Pods would exist—just stuck in `Pending`.
  * *Why C is wrong*: `kubelet` runs containers on worker nodes *after* Pods are created and scheduled.
  * *Why D is wrong*: `kube-apiserver` already succeeded because it saved the Deployment and replied `deployment.apps/app created`.

**Question 3**: A team deletes an old Namespace `test-sandbox`, and 20 minutes later `kubectl get ns test-sandbox` still shows `Terminating`. What is the most common cause?
* **A)** `etcd` has lost quorum.
* **B)** A resource inside the Namespace (or the Namespace itself) has an unresolved `finalizer` whose controller is down or failing.
* **C)** `kube-scheduler` refuses to schedule the delete job.
* **D)** `containerd` has not finished pruning images on the worker nodes.
* **Correct Answer**: **B**.
  * *Why A is wrong*: If `etcd` had lost quorum, `kubectl get ns` would hang or fail, and the initial `delete` write (`deletionTimestamp`) would never have been saved.
  * *Why C is wrong*: Deletion is handled by the Namespace controller and Garbage Collector, not `kube-scheduler`.
  * *Why D is wrong*: Image garbage collection on nodes is independent of API object deletion in `etcd`.

#### Answers to Exercises A–E
* **A1**: `kube-apiserver` keeps no local state, so you can run 3 identical API servers behind a VIP (`192.0.2.215:6443`); if one crashes, traffic shifts seamlessly to the others. `etcd` holds the single source of truth on disk and coordinates Raft replication, so it is stateful and carefully sized to 3 or 5 nodes.
* **A2**: For $N=3$, Quorum $= 2$ (survives $3-2=1$ failure). For $N=4$, Quorum $= \lfloor 4/2 \rfloor + 1 = 3$ (survives $4-3=1$ failure). You pay for a 4th server, increase Raft replication traffic, and get the exact same 1-node fault tolerance.
* **A3**: Polling hammers `kube-apiserver` and `etcd` even when nothing changes. `Watch` + Informer Cache + Workqueue receives real-time push deltas (`ADDED`/`MODIFIED`/`DELETED`), answers reads from local RAM, and collapses burst events into deduplicated keys for reconciliation.
* **B1**: Changing `.spec.replicas` increments `metadata.generation` by 1 because `.spec` changed. A Pod crash only changes `.status`, so `metadata.generation` stays the same (while `metadata.resourceVersion` increments).
* **B2**: They return the exact same JSON representation of the Deployment—`kubectl get ... -o json` literally calls that GVR REST path under the hood.
* **B3**: The mirror Pod disappears briefly and then reappears as `Running`! Because Static Pods are owned by `kubelet` reading `/etc/kubernetes/manifests/kube-apiserver.yaml` on disk, `kubectl delete` only deletes the API mirror object—or restarts it—until the file itself is removed from disk.
* **C1**: GVK = `apps/v1`, `Deployment`. HTTP GVR path = `/apis/apps/v1/namespaces/mart-app/deployments/mart-banking`.
* **C2**: It is **being deleted** (`metadata.deletionTimestamp` is set).
* **C3**: `metadata.finalizers` contains `foregroundDeletion`. Because `--cascade=foreground` was used, Kubernetes keeps the Deployment object in `etcd` until its owned ReplicaSet and 2 Pods finish terminating.
* **D (Solution)**:
  1. `kubectl get --raw /livez?verbose` passed, so `kube-apiserver` and `etcd` are healthy.
  2. If `kubectl describe pod worker-job -n mart-app` shows a `FailedScheduling` event (e.g., `Insufficient memory`), it is a resource/placement issue.
  3. If `Events` is completely empty and `.spec.nodeName` is still blank, `kube-scheduler` is likely crashed or stuck! Next command on `knode-01`: `sudo crictl ps -a | grep kube-scheduler` and `sudo crictl logs <container-id>`.
* **E1**: `kubectl explain deployment.spec.strategy.rollingUpdate.maxSurge` (`intOrString`, default `25%`), and `kubectl explain customresourcedefinition.spec.versions.storage` (`boolean`, required).
* **E2**: (1) Check `etcd` endpoint status (`endpoint status --write-out=table`), (2) Check cert expiry (`kubeadm certs check-expiration`), (3) Run `etcdctl snapshot save /tmp/etcd-pre-upgrade.db`, (4) Verify with `etcdctl --write-out=table snapshot status /tmp/etcd-pre-upgrade.db` ensuring `TOTAL KEYS > 0`.
