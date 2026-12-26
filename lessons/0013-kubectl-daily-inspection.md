# Lesson 0013: kubectl — Daily Inspection, API Discovery & Object Schemas

> Part of the **human-way command series** (0011–0019). Every command in this lesson follows the human rule: **at most one pipe (`|`)**, **zero `&&` or `;` chains**, **zero loops**, and about 3 switches per command. Everything in this lesson is **read-only**—safe to run on production at any time. Complex formats (`jsonpath`, `custom-columns`, `go-template`, `jq`) live strictly inside **Advanced (optional)** or **AI command (for reading, not typing)** boxes.

---

## 1. What Is It?

`kubectl` (aliased to `k` in your `~/.bashrc`) is the official command-line remote control for a Kubernetes cluster. Every `k get`, `k describe`, or `k explain` sends an HTTPS request to the **API Server** (`kube-apiserver`), which reads the cluster state stored in `etcd` and sends it back to your screen.

This lesson covers the **inspection and API discovery** half of `kubectl`: picking the right cluster safely (`kubeconfig`), reading workloads (`get`, `describe`, `top`, `events`), discovering API schemas (`api-resources`, `api-versions`, `explain --recursive`), and understanding Kubernetes object metadata, labels, annotations, and ownership.

* **Category**: Cluster inspection, API schema discovery, and read-only troubleshooting.
* **Problem It Solves**: Shows you *what* is running, *where* it is scheduled, *who* owns it, and *why* it failed—across 6 nodes and dozens of namespaces—without SSHing into individual servers.
* **Where It Is Used**: Every daily check on Paloma production (`knode-01..06`, `.215`) and `mart-lab` (`198.51.100.23`), plus CKA/CKAD certification tasks.
* **Everyday Analogy**: Think of `kubectl` as the security and control desk of a large hospital:
  * `k get` = the main monitor board (one summary line per room).
  * `k describe` = the room's incident clipboard (who entered, what alarms rang in `Events:`).
  * `k top` = the live power and water usage meter.
  * `k explain` = the building blueprint manual (built straight into the desk, works offline).

### ASCII Architecture View

```text
  you ── k get po -n mart-app ──► kubeconfig file ──► API Server (knode-01:6443) ──► etcd
                                  (which cluster?     (authenticates & checks RBAC,   (reads stored
                                   which cert/user?    never touches containers!)      JSON state)
                                   which default ns?)
```

### Mermaid API & Ownership Flow View

```mermaid
flowchart TD
    U["Operator (k command)"] --> KC["kubeconfig (Cluster + User + Context)"]
    KC --> API["kube-apiserver (:6443 HTTPS)"]
    API --> ETCD["etcd (Stored Objects: spec & status)"]
    D["Deployment (mart-banking)"] -->|"metadata.ownerReferences"| RS["ReplicaSet (mart-banking-7cdb77b766)"]
    RS -->|"metadata.ownerReferences"| P["Pod (mart-banking-7cdb77b766-xgv4c)"]
    SVC["Service (mart-banking)"] -.->|"spec.selector matches Pod labels"| P
    SVC --> ES["EndpointSlice (Ready Pod IPs only)"]
```

**Plain-text explanation of the diagram**: Your `kubectl` command reads your chosen `kubeconfig` to find the API Server address and your client credentials, then reads object state from `etcd`. Inside the cluster, objects connect in two distinct ways: **ownership** (a Deployment creates and owns a ReplicaSet via `ownerReferences`, and the ReplicaSet owns Pods) and **label selection** (a Service uses `spec.selector` to find Ready Pods carrying `app=mart-banking` and writes their IPs into an `EndpointSlice`).

---

## 2. Why Do We Use It?

### Before vs. After

```text
BEFORE (Docker Swarm / single-node SSH habits):
  ssh node-1 → docker ps → ssh node-2 → docker ps → compare output by hand.

AFTER (Kubernetes API inspection):
  k get po -A -o wide            → Every Pod, every node, IP, and readiness on one screen.
  k describe po X -n mart-app    → Exact failure reason in the Events block at the bottom.
  k explain deploy.spec.strategy → Official API field documentation offline in 1 second.
```

### Key Benefits
1. **Cluster-wide visibility**: Inspect all 6 nodes (`knode-01..06`) and every namespace from one terminal.
2. **Events explain 80% of incidents**: `k describe` surfaces scheduling failures, image pull errors, probe failures, and OOM (Out Of Memory) kills in plain sentences.
3. **Zero blast radius**: Every read-only command (`get`, `describe`, `explain`, `api-resources`, `top`, `auth can-i`) only reads from the API Server—you cannot break production while inspecting.

### When Should You Avoid `kubectl`?
* **When a node itself or container runtime is broken**: If `kubelet` crashed, `/var` disk is 100% full, or `kube-apiserver` is down, `kubectl` cannot connect or sees stale node state. SSH to the node and use `df -h`, `systemctl status kubelet`, and `sudo crictl ps`.
* **When inspecting database rows or NATS messages**: `kubectl` manages Kubernetes resources, not SQL rows or JetStream queues. Use `psql` and `nats` (Lesson 0018).

---

## 3. How Does It Work? (The Mental Model)

### 3.1 `kubeconfig` Structure, Security & Cluster Selection

`kubectl` decides which cluster to talk to by checking three places **in strict order** (first match wins):

```text
1. --kubeconfig FILE       (flag on this one command only — safest for quick checks!)
2. $KUBECONFIG             (environment variable for this terminal window)
3. ~/.kube/config          (default file if neither flag nor variable is set)
```

Inside any `kubeconfig` YAML file, there are **three building blocks** plus one pointer:
* **`clusters`**: The API Server URL (`server: https://192.0.2.215:6443`) and its CA certificate (`certificate-authority-data`) so `kubectl` trusts the server.
* **`users`**: Who you are—client certificate + private key (`client-certificate-data`, `client-key-data`), bearer token, or OIDC plugin.
* **`contexts`**: A named bookmark gluing together **1 cluster + 1 user + 1 optional default namespace**.
* **`current-context`**: Which bookmark `kubectl` uses right now.

**Security rule for `kubeconfig` files**: Because `kubeconfig` embeds private keys or admin tokens, **anyone who reads that file becomes cluster admin**!
* Lock down file permissions on your laptop and servers: `chmod 600 ~/.kube/config2` (owner read/write only; never `644` or world-readable, and never commit a `kubeconfig` to Git).
* Never pass kubeconfig credentials over chat or paste `client-key-data` into notes.

**Your real kubeconfig files** (differ by laptop—check with `hostname`):

| Machine | Prod Admin File | Lab / Dev File | Warning |
| :--- | :--- | :--- | :--- |
| **Ops laptop** | `~/.kube/prod-cluster.yaml` | `~/.kube/dev-cluster.yaml` | Always check `server:` with `k config view --minify` |
| **Second laptop** | `~/.kube/config2` | `~/.kube/config3` | Both files name the context `kubernetes-admin@kubernetes`! Check `$KUBECONFIG`! |
| **Default `~/.kube/config`** | Mixed (`dev-paloma`, `production-paloma`) | `dev-paloma-test` | **Trap**: easy to forget which context is active—prefer explicit `export KUBECONFIG=...` |

**Daily safety habit**: One terminal window = one cluster. Set `KUBECONFIG` once at the top and verify:
1. Point this terminal at production:
   ```bash
   export KUBECONFIG=~/.kube/config2
   ```
2. Verify both context and server IP:
   ```bash
   k config view --minify | grep server
   ```
   **What you should see**: `server: https://192.0.2.215:6443` (prod) or `198.51.100.23:6443` (lab).

---

### 3.2 `get` vs `get -o yaml` vs `describe`

```text
k get po X         ──► 1 summary row built from .status             (fast overview)
k get po X -o yaml ──► Full stored API object (metadata/spec/status) (exact truth)
k describe po X    ──► Human summary + linked Events from API Server (why something failed)
```
* **Important**: `Events` are separate Kubernetes API objects (`Event`) stored temporarily (default TTL **1 hour**). If a Pod crashed 3 hours ago, `k describe` may show `<none>` under Events—use `k logs --previous` (Lesson 0014) instead.

### 3.3 API Groups, Versions, Scope & `EndpointSlices`

Every Kubernetes resource sits inside an **API Group** and **API Version**:
* **Core (`""`) group**: `v1` — Pods, Services, ConfigMaps, Secrets, Nodes, Namespaces (`apiVersion: v1`).
* **Named groups**: `apps/v1` (Deployments, ReplicaSets, StatefulSets, DaemonSets), `networking.k8s.io/v1` (Ingress, NetworkPolicy), `discovery.k8s.io/v1` (`EndpointSlice`), `gateway.networking.k8s.io/v1` (Gateway API, GA in K8s v1.29+), `apisix.apache.org/v2` (`ApisixRoute` CRD), `argoproj.io/v1alpha1` (`Application` CRD).
* **Namespaced vs. Cluster-scoped**:
  * *Namespaced* (live inside `-n <namespace>`): Pods, Deployments, Services, Secrets, ConfigMaps, PVCs, `ApisixRoute`.
  * *Cluster-scoped* (no `-n`, shared cluster-wide): Nodes, Namespaces, PersistentVolumes (`pv`), StorageClasses (`sc`), `ClusterRole`, CRDs (`CustomResourceDefinition`).
* **Version note (K8s v1.21–v1.32)**: `EndpointSlices` (`discovery.k8s.io/v1`) replaced legacy `Endpoints` (`v1`) for scaling large Services across thousands of Pods. Both still work with `k get ep` and `k get endpointslices`, and `k describe svc` reads `Endpoints` / `EndpointSlice` status for you.

---

## 4. Decision Tree

```text
What do you need to find out?
│
├── Which cluster & namespace am I talking to? ──────► k config view --minify
├── What resource types exist in this cluster (CRDs)? ► k api-resources | grep cilium
├── What do fields in a YAML spec mean? ─────────────► k explain deploy.spec.strategy --recursive
│
├── What Pods/Deployments are running right now?
│   ├── Quick scan across all namespaces ────────────► k get po -A   (add | grep name)
│   ├── Which Node & Pod IP? ────────────────────────► k get po -A -o wide
│   ├── Watch state changes live ────────────────────► k get po -n mart-app -w
│   ├── Filter by exact label ───────────────────────► k get po -n mart-app -l app=mart-banking
│   └── Filter by cluster field (node/phase) ────────► k get po -A --field-selector spec.nodeName=knode-02
│
├── Why is a Pod Pending, Unhealthy, or Crashing? ───► k describe po <pod> -n mart-app
├── What happened recently in a namespace? ──────────► k get events -n mart-app --sort-by=.lastTimestamp
├── Does a Service have ready backend Pods? ─────────► k get endpointslices -n mart-app | grep banking
├── Who owns a Pod (Deployment, Job, or bare Pod)? ──► k get po <pod> -n mart-app -o yaml | grep -A 6 ownerReferences
├── Current CPU & memory usage (needs Metrics Server)► k top no   /   k top po -n mart-app --sort-by=memory
└── Can I (or a ServiceAccount) perform an action? ──► k auth can-i delete pods -n mart-app
```

---

## 5. Tradeoff Analysis

| Inspection Tool | Speed | Shows Node / Pod IP | Shows `Events` | Shows Exact Spec & Metadata | Best Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `k get <res>` | **Fastest** | No | No | No (summary only) | Daily health scan (`READY`, `STATUS`, `RESTARTS`) |
| `k get <res> -o wide` | Fast | **Yes** | No | Partially | Finding which node hosts a Pod, or Node OS/runtime |
| `k describe <res>` | Medium | Yes | **Yes** | Mostly | Diagnosing *why* a Pod/Node/Service is broken |
| `k get <res> -o yaml` | Verbose | Yes | No | **100% Exact** | Verifying images, env vars, probes, `ownerReferences`, `finalizers` |
| `k explain <path>` | Instant | — | — | Schema docs | Learning unfamiliar native or CRD fields offline |

---

## 6. Command Deep Dive (Ordered by Daily Use)

### 6.0 Essential Flag Reference Table

| Flag / Subcommand | Plain-English Meaning | When You Use It |
| :--- | :--- | :--- |
| `-n <namespace>` | Target a single namespace | `-n mart-app`, `-n nats-system`, `-n argocd` |
| `-A` (`--all-namespaces`) | Search across **all** namespaces | First look during an outage: `k get po -A` |
| `-o wide` | Add extra columns (Pod IP + Node; Node Internal-IP + OS + Container Runtime) | "Which node is this Pod running on?" |
| `-o yaml` / `-o json` | Print the complete raw API object | Checking exact image tags, probes, `ownerReferences`, `finalizers` |
| `-o name` | Print only `<type>/<name>` (e.g. `pod/mart-banking-abc`) | Grabbing exact names cleanly |
| `-w` (`--watch`) | Stream updates live as objects change (`Ctrl+C` to stop) | Watching a rollout or crash loop in real time |
| `-l <selector>` | Filter on the API Server using **labels** | `-l app=mart-banking` or `-l 'app in (mart-banking,mart-sales)'` |
| `--show-labels` | Append a `LABELS` column to `k get` | Discovering which labels exist on Pods or Nodes |
| `-L <label-key>` | Promote one label key into its own column | `-L cnpg.io/instanceRole` → shows `primary` / `replica` |
| `--field-selector` | Filter by **object fields** (`status.phase!=Running`, `spec.nodeName=knode-02`) | Finding all non-Running Pods or Pods on one node |
| `--sort-by=.<path>` | Sort rows by a JSONPath field (no `{}` braces!) | `--sort-by=.lastTimestamp` on events |
| `--no-headers` | Omit the table header row | Clean line counts with `\| wc -l` |
| `--context <name>` | Temporarily override `current-context` for one command | Quick check on another context in the same kubeconfig |
| `--kubeconfig <file>` | Temporarily use a different kubeconfig file for one command | Safe one-off check of `mart-lab` from a prod terminal |

**Common resource shortnames**: `po` (pods), `deploy` (deployments), `rs` (replicasets), `sts` (statefulsets), `ds` (daemonsets), `svc` (services), `ep` (endpoints), `no` (nodes), `ns` (namespaces), `cm` (configmaps), `secret`, `pvc`, `pv`, `sc` (storageclasses), `ing` (ingresses), `netpol` (networkpolicies), `cj` (cronjobs), `crd`, `app` (ArgoCD applications).

---

### 6.1 Daily #1 — Safely Checking & Switching Clusters (`kubeconfig`)

1. Check which context and API Server you are currently pointing at:
   ```bash
   k config current-context
   ```
   ```bash
   k config view --minify | grep server
   ```
2. List all contexts inside your current kubeconfig (the `*` marks the active one):
   ```bash
   k config get-contexts
   ```
3. Perform a **safe one-command peek** at another cluster without switching your terminal's `$KUBECONFIG`:
   ```bash
   k --kubeconfig ~/.kube/config3 get po -n mart-app
   ```
4. Switch context or default namespace inside a multi-context kubeconfig (use cautiously—prefer `-n` on prod so you never forget where you are):
   ```bash
   k config use-context production-paloma
   ```
   ```bash
   k config set-context --current --namespace=mart-app
   ```

---

### 6.2 Daily #2 — Viewing Workloads (`get`)

1. Check all Pods, filter by name, or check all Pods on one node:
   ```bash
   k get po -A
   ```
   ```bash
   k get po -A | grep bank
   ```
   ```bash
   k get po -A -o wide | grep knode-02
   ```
2. Watch Pods change state live during a deployment (`Ctrl+C` to exit):
   ```bash
   k get po -n mart-app -w
   ```
3. Check Deployments, Nodes, or `get all`:
   ```bash
   k get deploy -n mart-app
   ```
   ```bash
   k get no -o wide
   ```
   ```bash
   k get all -n mart-app | grep banking
   ```
   **Important warning on `k get all`**: Despite its name, `get all` **does not** include ConfigMaps, Secrets, PVCs, Ingresses, NetworkPolicies, or CRDs (`ApisixRoute`, `Cluster`, `Application`). Ask for those explicitly!

---

### 6.3 Daily #3 — Diagnosing Failures (`describe` & `events`)

1. Read a Pod's summary and jump to its `Events:` block:
   ```bash
   k describe po mart-banking-7cdb77b766-xgv4c -n mart-app
   ```
   ```bash
   k describe po mart-banking-7cdb77b766-xgv4c -n mart-app | grep -A 15 Events:
   ```
   *(If `describe` returns `NotFound`, you likely forgot `-n mart-app` and `kubectl` looked in `default`.)*

2. Check Node health (`Conditions:` such as `DiskPressure`, `MemoryPressure`, `Ready`) and reserved CPU/memory (`Allocated resources`):
   ```bash
   k describe no knode-02 | grep -A 6 Conditions:
   ```
   ```bash
   k describe no knode-02 | grep -A 10 'Allocated resources'
   ```

3. View cluster/namespace Events sorted chronologically (newest at the bottom):
   ```bash
   k get events -n mart-app --sort-by=.lastTimestamp
   ```
   ```bash
   k get events -A --sort-by=.lastTimestamp | grep -i warn
   ```
   ```bash
   k get events -n minio --field-selector involvedObject.name=minio-84985858dc-ppqn4
   ```

---

### 6.4 Daily #4 — Live CPU & Memory Usage (`top`)

```bash
k top no
```
```bash
k top po -n mart-app --sort-by=memory
```
```bash
k top po -A --sort-by=cpu | grep -v kube-system
```
* Requires **Metrics Server** running in the cluster. Shows **current** snapshot usage—for historical graphs over days, check Grafana/Prometheus.

---

### 6.5 Weekly — Label Selectors (Equality vs. Set-Based) & Field Selectors

Kubernetes supports **two** filtering mechanisms on the API Server:

1. **Equality-based label selectors** (`=`, `==`, `!=`):
   ```bash
   k get po -n mart-app -l app=mart-banking
   ```
   ```bash
   k get po -n mart-app -l 'app=mart-banking,env!=sandbox'
   ```
2. **Set-based label selectors** (`in`, `notin`, key exists, key missing):
   ```bash
   k get po -n mart-app -l 'app in (mart-banking,mart-sales)'
   ```
   ```bash
   k get po -n mart-app -l cnpg.io/cluster=store-pg -L cnpg.io/instanceRole
   ```
   *(Using `-L cnpg.io/instanceRole` adds a dedicated `INSTANCEROLE` column showing `primary` vs `replica`—your daily command for Postgres!)*
   ```bash
   k get po -n mart-app --show-labels | grep store-pg
   ```
3. **Field selectors** (filter on specific resource fields rather than labels—limited to fields indexed by the API Server):
   ```bash
   k get po -A --field-selector status.phase!=Running
   ```
   ```bash
   k get po -A --field-selector spec.nodeName=knode-02
   ```
   **Difference**: Labels (`-l`) are arbitrary key-value tags you attach to objects; fields (`--field-selector`) are built-in object fields like `metadata.name`, `status.phase`, or `spec.nodeName`.

---

### 6.6 Weekly — Inspecting Services, Endpoints & Exact YAML

1. Check Service ports, selectors, and populated backends (`Endpoints` and `EndpointSlices`):
   ```bash
   k describe svc mart-banking -n mart-app | grep -E 'TargetPort|Endpoints'
   ```
   ```bash
   k get ep mart-banking -n mart-app
   ```
   ```bash
   k get endpointslices -n mart-app | grep banking
   ```
2. Extract exact config or ownership from `-o yaml`:
   ```bash
   k get deploy mart-banking -n mart-app -o yaml | grep image:
   ```
   ```bash
   k get deploy mart-banking -n mart-app -o yaml | grep -A 8 readinessProbe
   ```
   ```bash
   k get po marketer-profit-backfill -n mart-app -o yaml | grep -A 6 ownerReferences
   ```
   **Tracing ownership**: Look at `ownerReferences` → Deployment owns ReplicaSet → ReplicaSet owns Pod. If `ownerReferences` is missing, it is a **bare Pod** (unmanaged—if deleted, nothing recreates it).

---

### 6.7 Monthly — API Discovery (`api-resources`, `api-versions`, `explain --recursive`, CRDs)

Discover resources and schemas straight from the live API Server (100% offline-capable in CKA):

1. List all resource types the cluster supports (including CRDs):
   ```bash
   k api-resources | grep -i cilium
   ```
   ```bash
   k api-resources --namespaced=false
   ```
   **What you should see**: `NAME`, `SHORTNAMES`, `APIVERSION`, `NAMESPACED` (`true`/`false`), `KIND`.
2. List all enabled API group/version pairs:
   ```bash
   k api-versions | grep -i gateway
   ```
3. Read built-in field documentation (single level or full recursive tree):
   ```bash
   k explain deploy.spec.strategy.rollingUpdate
   ```
   ```bash
   k explain deploy.spec.template.spec.containers.readinessProbe --recursive
   ```
   ```bash
   k explain apisixroute.spec.http
   ```
   **Why `--recursive` is a superpower**: It prints the entire nested tree of field names and data types under that path so you never guess indentation or spelling.
4. Inspect installed CRDs (Custom Resource Definitions):
   ```bash
   k get crd | grep argoproj
   ```
   ```bash
   k get crd applications.argoproj.io -o yaml | grep -A 15 openAPIV3Schema
   ```

---

### 6.8 Monthly — Permissions (`auth can-i` & Impersonation) and Raw API Health

1. Check your own RBAC permissions:
   ```bash
   k auth can-i delete pods -n mart-app
   ```
   ```bash
   k auth can-i '*' '*' -A
   ```
2. **Test another user's or ServiceAccount's permissions safely with `--as`** (impersonation—does not touch workloads):
   ```bash
   k auth can-i get secrets -n mart-app --as=system:serviceaccount:mart-app:default
   ```
   **What you should see**: `no` (least privilege working!) or `yes`.
3. Check modern control plane health endpoints (replaces deprecated `k get cs`):
   ```bash
   k get --raw '/readyz?verbose'
   ```
   ```bash
   k version
   ```

---

### 6.9 Advanced (optional) — `custom-columns`, `jsonpath`, `go-template`, and `jq`

Normally, `k get ... -o wide`, `k describe`, and `| grep` are faster to type and easier to read by eye. Use these formatting tools **only** when building a repeatable report across 20+ objects:

1. **`custom-columns`** (pick exact fields into a custom table):
   ```bash
   k get no -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints[*].key,CIDR:.spec.podCIDR
   ```
2. **`jsonpath`** (pull one nested array or field):
   ```bash
   k get po -n mart-app -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.nodeName}{"\n"}{end}'
   ```
3. **`go-template`** (handles missing/optional fields gracefully):
   ```bash
   k get no -o go-template='{{range .items}}{{.metadata.name}} {{.status.nodeInfo.kubeletVersion}}{{"\n"}}{{end}}'
   ```
4. **`jq`** (external CLI tool, great for complex JSON filtering/reshaping):
   ```bash
   k get po -n mart-app -o json | jq -r '.items[] | "\(.metadata.name) -> \(.status.phase)"'
   ```
**Why the plain human way is usually enough**: `k describe no knode-06 | grep -A 3 Taints:` gives you the exact taints on the one node you care about in 2 seconds without memorizing JSONPath brackets or Go template syntax.

---

## 7. Output Line-by-Line & Field-Level Reference Blocks

### 7.1 `k get po -A -o wide`
```text
NAMESPACE  NAME                            READY  STATUS   RESTARTS      AGE  IP           NODE      NOMINATED NODE  READINESS GATES
mart-app   mart-banking-7cdb77b766-xgv4c   0/1    Running  6 (22s ago)   14m  198.51.100.144  knode-03  <none>          <none>
│          │            │          │        │      │        │             │    │            └ Worker node running this Pod
│          │            │          │        │      │        │             │    └ Pod IP (changes when Pod is recreated, NOT on container restart)
│          │            │          │        │      │        │             └ Time since Pod was created
│          │            │          │        │      │        └ Container restart count + how long ago last restart happened
│          │            │          │        │      └ Summary state: Running / Pending / CrashLoopBackOff / ImagePullBackOff / Completed
│          │            │          │        └ Ready containers / Total containers (0/1 = readinessProbe failing!)
│          │            │          └ Random 5-char Pod suffix generated by ReplicaSet
│          │            └ ReplicaSet pod-template-hash (changes whenever Pod template changes)
│          └ Deployment base name
└ Namespace
```

### 7.2 `k describe po` → `Events:` Block
```text
Events:
  Type     Reason     Age                 From               Message
  ----     ------     ----                ----               -------
  Normal   Scheduled  14m                 default-scheduler  Successfully assigned mart-app/mart-banking-7cdb77b766-xgv4c to knode-03
  Normal   Pulled     13m (x7 over 14m)   kubelet            Container image "git.paloma.example:5050/mart/banking:latest-e2b1dff5" already present
  Warning  Unhealthy  22s (x40 over 13m)  kubelet            Readiness probe failed: HTTP probe failed with statuscode: 503
  Warning  BackOff    10s (x25 over 12m)  kubelet            Back-off restarting failed container mart-banking
```

### 7.3 Field-Level Reference Blocks (API Object Metadata & Inspection Fields)

```text
FIELD: .metadata.ownerReferences
TYPE: Array of Objects (OwnerReference)
MEANING: Lists the parent controller object(s) (such as a ReplicaSet, StatefulSet, DaemonSet, or Job) that own and manage this object's lifecycle.
EXPECTED VALUES: Optional array; populated automatically by controllers. Bare Pods and top-level Deployments have no ownerReferences.
EXAMPLE:
  ownerReferences:
  - apiVersion: apps/v1
    kind: ReplicaSet
    name: mart-banking-7cdb77b766
    uid: 4d2f91b0-...
    controller: true
    blockOwnerDeletion: true
WHY IT EXISTS: Enables Kubernetes garbage collection (cascade deletion) and prevents controllers from fighting over the same Pods.
OPERATIONAL USE: Inspect with `k get po X -o yaml | grep -A 6 ownerReferences` before trying to scale or delete an unfamiliar Pod.
OUTPUT INTERPRETATION: Presence of ReplicaSet/Job explains what will recreate or own the Pod; empty ownerReferences means a bare Pod that will NOT come back if deleted.
TROUBLESHOOTING: If deleting a Deployment leaves orphaned Pods behind, check if the Pods lost their ownerReferences or if deletion used `--cascade=orphan`.
RELATED FIELDS: .metadata.uid, .spec.selector, .metadata.finalizers
```

```text
FIELD: .metadata.finalizers
TYPE: Array of Strings
MEANING: Pre-deletion hooks that block etcd from removing an object until the responsible controller finishes cleanup and removes its string from the list.
EXPECTED VALUES: Optional array of domain-qualified strings, e.g. `kubernetes.io/pvc-protection`, `resources-finalizer.argocd.argoproj.io`.
EXAMPLE:
  finalizers:
  - kubernetes.io/pvc-protection
WHY IT EXISTS: Prevents data loss or leaked cloud/external resources by forcing controllers to clean up storage mounts or child apps before deletion completes.
OPERATIONAL USE: Inspected whenever a Pod, Namespace, PVC, or ArgoCD Application stays stuck in `Terminating` state.
OUTPUT INTERPRETATION: While any string remains in `finalizers` AND `deletionTimestamp` is set, the object stays visible as `Terminating`.
TROUBLESHOOTING: A Namespace stuck in `Terminating` usually has a stuck resource or a dead CRD controller/webhook preventing finalizer removal; a PVC stuck `Terminating` is still mounted by a Pod.
RELATED FIELDS: .metadata.deletionTimestamp, .metadata.ownerReferences
```

```text
FIELD: .metadata.resourceVersion
TYPE: String (opaque monotonic version string tracked by etcd)
MEANING: Represents the exact internal version of this object in etcd at the moment it was read.
EXPECTED VALUES: Server-assigned numeric string (e.g. `"84920144"`); read-only for humans—never invent or hardcode it.
EXAMPLE: resourceVersion: "84920144"
WHY IT EXISTS: Implements optimistic concurrency control (so two controllers editing the same object don't silently overwrite each other) and lets watches (`-w`) resume from an exact point.
OPERATIONAL USE: Explains `409 Conflict` errors when two tools update an object simultaneously; used internally by `kubectl get -w` and `kubectl replace`.
OUTPUT INTERPRETATION: Every update to spec or status bumps `resourceVersion` to a higher number.
TROUBLESHOOTING: Seeing `Operation cannot be fulfilled ... the object has been modified` means someone (or ArgoCD/HPA) updated the object between your read and write—re-fetch and retry.
RELATED FIELDS: .metadata.generation, .metadata.uid
```

```text
FIELD: .metadata.generation
TYPE: Integer (64-bit)
MEANING: A sequence number incremented by the API Server **only** when `.spec` (desired state) changes—ignoring `.status` updates.
EXPECTED VALUES: Starts at `1` on creation and increases by `1` per `.spec` change.
EXAMPLE: generation: 14
WHY IT EXISTS: Lets controllers and operators compare `metadata.generation` with `status.observedGeneration` to prove whether the controller has processed the latest spec yet.
OPERATIONAL USE: Verifying that a Deployment, CNPG Cluster, or CRD controller has caught up with your latest change.
OUTPUT INTERPRETATION: `metadata.generation == status.observedGeneration` means the controller saw your latest spec; `observedGeneration < generation` means reconciliation is still pending or stuck.
TROUBLESHOOTING: If you changed a Deployment or CRD spec and nothing happened, check if `observedGeneration` is lagging behind `generation` (controller down or validation failing).
RELATED FIELDS: .status.observedGeneration, .metadata.resourceVersion
```

```text
FIELD: .metadata.annotations vs .metadata.labels
TYPE: Map of String -> String
MEANING: `labels` are short key-value tags used by selectors to group and select objects; `annotations` store arbitrary non-identifying metadata for tools, humans, or controllers.
EXPECTED VALUES: Labels must be <=63 chars and alphanumeric/`-`/`_`/`.`; annotations can hold long strings, JSON, URLs, or timestamps.
EXAMPLE:
  labels:
    app: mart-banking
  annotations:
    argocd.argoproj.io/refresh: hard
WHY IT EXISTS: Keeps label indexes fast for API selectors while allowing unlimited extra metadata (Image Updater rules, Cert-Manager hints, Nginx/APISIX config) in annotations.
OPERATIONAL USE: Use labels with `-l` and Services; use annotations to trigger ArgoCD refreshes or store `kubectl.kubernetes.io/restartedAt`.
OUTPUT INTERPRETATION: Changing a label can break Service Endpoints or ReplicaSet ownership; changing an annotation will never break label selectors.
TROUBLESHOOTING: Putting a long description or URL in `labels` fails API validation; putting a Pod selection key in `annotations` means Services will never find the Pod.
RELATED FIELDS: .spec.selector.matchLabels, .spec.template.metadata.labels
```

```text
FIELD: kubeconfig contexts[].context (cluster, user, namespace)
TYPE: Object inside kubeconfig YAML
MEANING: Binds a target Kubernetes cluster endpoint and a user credential together with an optional default namespace.
EXPECTED VALUES: `cluster` (matches a cluster name), `user` (matches a user name), `namespace` (optional string, defaults to `default`).
EXAMPLE:
  context:
    cluster: kubernetes
    namespace: mart-app
    user: kubernetes-admin
WHY IT EXISTS: Allows one `kubectl` binary to switch safely between lab, staging, and production without re-entering server IPs or client certificates.
OPERATIONAL USE: Inspected via `k config get-contexts` and `k config view --minify` before running any cluster command.
OUTPUT INTERPRETATION: `*` in `get-contexts` marks `current-context`; empty `NAMESPACE` column means `default`.
TROUBLESHOOTING: If `k get po` works in one terminal and hits the wrong cluster in another, inspect `echo $KUBECONFIG` and `k config view --minify | grep server`.
RELATED FIELDS: current-context, clusters[], users[]
```

---

## 8. What Can You Change? (Customization)

| Knob | Where You Set It | Default | Effect & Blast Radius |
| :--- | :--- | :--- | :--- |
| `alias k=kubectl` | `~/.bashrc` | Already set on your machine | Saves 6 characters every command. |
| Bash tab-completion for `k` | `source <(kubectl completion bash)` + `complete -o default -F __start_kubectl k` | Not automatic for alias | Tab-completes Pod names, flags, and namespaces—huge speedup. |
| Default namespace in context | `k config set-context --current --namespace=mart-app` | `default` | Less typing, **but risky** on prod if you forget which namespace is active. |
| `KUBECONFIG` per terminal | `export KUBECONFIG=~/.kube/config2` | `~/.kube/config` | Isolates production to one distinct terminal window (give it a red terminal profile!). |
| `chmod 600` on kubeconfig | File permissions on `~/.kube/*` | Often `600` | Protects cluster admin keys from other local users/tools. |
| `kubectx` / `kubens` | Optional third-party binaries | Not installed on servers | Handy on laptops, unnecessary when using one `$KUBECONFIG` per terminal. |

---

## 9. Troubleshooting Common Problems

### Scenario 1: `Error from server (NotFound): pods "mart-pay-connector-..." not found`
1. **Symptom**: `k describe po mart-pay-connector-6dcdc458b9-hd5x9` fails with `NotFound`.
2. **Gather**: Run `k get po -A | grep pay-connector`.
3. **Hypothesis**: Either (a) you forgot `-n mart-app` so `kubectl` looked in `default`, or (b) a rollout replaced the Pod with a new random hash suffix and you pasted an old name.
4. **Fix**: Copy the live Pod name from step 2 and include `-n mart-app` (or use `deploy/mart-pay-connector` for `logs` and `exec`).

### Scenario 2: Pod Stuck in `Pending` Forever (MinIO / Workload Scheduling)
1. **Symptom**: `k get po -n minio` shows `0/1 Pending` for minutes.
2. **Gather**: `k describe po minio-84985858dc-ppqn4 -n minio | grep -A 15 Events:`.
3. **Read the `FailedScheduling` message**:
   * `had untolerated taint`: Node taint blocks it (e.g., `knode-06` is tainted for SigNoz only).
   * `Insufficient memory` / `Insufficient cpu`: Pod `requests` exceed remaining allocatable resources on every eligible node.
   * `pod has unbound immediate PersistentVolumeClaims` or `volume node affinity conflict`: Storage PVC is bound to a different node (`local-path`).
4. **Fix**: Adjust requests, taints/tolerations, or node placement in `~/manifests` based on the exact `FailedScheduling` message.

### Scenario 3: "I ran a check and half the Pods are missing—am I on the wrong cluster?"
1. **Symptom**: Expected workloads do not appear, or node names look unfamiliar (`mart-lab` vs `knode-01..06`).
2. **Gather**: Run two quick read-only checks:
   1. `k config view --minify | grep server`
   2. `k get no`
3. **Fix**: Set the intended kubeconfig explicitly (`export KUBECONFIG=~/.kube/config2` for prod, `~/.kube/config3` for lab) or pass `--kubeconfig` for a one-off read.

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) |
| :--- | :--- |
| `0/1 Running` | Readiness probe failing → `k describe po X -n Y \| grep -A 15 Events:` (`Unhealthy`) |
| `CrashLoopBackOff` | Container crashed repeatedly → `k logs X -n Y --previous` (Lesson 0014) |
| `ImagePullBackOff` / `ErrImagePull` | Registry mirror, wrong tag, or missing `gitlab-regcred` → `describe` Events |
| `Pending` | Scheduler blocked → `describe` Events (`FailedScheduling`) |
| `OOMKilled` in `Last State` | Container hit memory `limits` (Exit Code `137`) |
| `Evicted` Pods | Node under `DiskPressure` / `MemoryPressure` → `k describe no X \| grep -A 6 Conditions:` |
| Service `ENDPOINTS <none>` | Selector label mismatch or 0 Ready Pods |
| `The connection to the server ... was refused` | Wrong `$KUBECONFIG`, VPN disconnected, or API Server down |
| `Unauthorized` / `You must be logged in` | Expired client certificate or invalid bearer token in kubeconfig |
| `the server doesn't have a resource type "app"` | ArgoCD CRD not installed on this cluster (check `$KUBECONFIG`!) |

---

## 9a. AI → Human Translator

Real commands captured from session transcripts. Learn to **read** the AI command, then type the clean **Human** steps.

### 9a.1 Node Overview with Taints and Labels
**AI command (for reading, not typing):**
```bash
export KUBECONFIG=~/.kube/config2; timeout 20 kubectl get nodes -o wide 2>&1; echo ---; timeout 20 kubectl get nodes -o custom-columns='NAME:.metadata.name,TAINTS:.spec.taints[*].key,EFFECT:.spec.taints[*].effect' 2>&1; echo ---; timeout 20 kubectl get nodes --show-labels 2>&1 | tr ',' '\n' | grep -vE 'beta.kubernetes|kubernetes.io/(arch|os)=' | head -80
```
**Piece-by-piece breakdown**: ① Set prod kubeconfig (`;`). ② `get nodes -o wide` with 20s timeout (`;`). ③ Custom columns table of node taints (`;`). ④ Dump all labels, replace `,` with newlines via `tr`, strip noisy arch/OS labels, slice 80 lines.
**Human version (4 clean steps):**
1. Point at prod:
   ```bash
   export KUBECONFIG=~/.kube/config2
   ```
2. View all nodes + IPs + kubelet versions:
   ```bash
   k get no -o wide
   ```
3. Check taints on the node you care about (`knode-06`):
   ```bash
   k describe no knode-06 | grep -A 3 Taints:
   ```
4. Read labels neatly formatted one per line:
   ```bash
   k describe no knode-06 | grep -A 12 Labels:
   ```

### 9a.2 Listing Every Running Container Image Cluster-Wide
**AI command (for reading, not typing):**
```bash
kubectl get pods -A -o jsonpath='{range .items[*]}{range .spec.containers[*]}{.image}{"\n"}{end}{range .spec.initContainers[*]}{.image}{"\n"}{end}{end}'
```
**Piece-by-piece breakdown**: ① Get all Pods across all namespaces. ② Nested `jsonpath` loop over every Pod, every regular container, and every initContainer printing `.image`.
**Human version:**
```bash
k get po -A -o yaml | grep 'image:'
```
**What to look for**: Duplicate lines appear for multi-replica apps, which is completely fine when your goal is spotting registries (`docker.io` vs `git.paloma.example:5050` vs `quay.io`).

### 9a.3 Events + Active ReplicaSets with `awk`
**AI command (for reading, not typing):**
```bash
kubectl -n mart-app get events --sort-by=.lastTimestamp | grep -E 'banking-consumer-(user|heading)-sync' | tail -4 | cut -c1-230
kubectl -n mart-app get rs --no-headers | grep -E 'banking-consumer-(user|heading)-sync' | awk '$2>0'
```
**Piece-by-piece breakdown**: ① Sorted events filtered for 2 consumers, trimmed to 4 lines and 230 columns. ② ReplicaSets filtered by name, then `awk '$2>0'` hides scaled-down old revisions (`DESIRED = 0`).
**Human version (2 commands):**
1. Read recent consumer events:
   ```bash
   k get events -n mart-app --sort-by=.lastTimestamp | grep banking-consumer
   ```
2. Read ReplicaSets directly—your eyes immediately spot `DESIRED = 1` (live) vs `0` (old rollback revision):
   ```bash
   k get rs -n mart-app | grep banking-consumer
   ```

### 9a.4 Inspecting Cilium ConfigMap Keys
**AI command (for reading, not typing):**
```bash
kubectl -n kube-system get cm cilium-config -o jsonpath='{.data}' 2>&1 | tr ',' '\n' | grep -iE 'devices|kube-proxy|l2-announce|enable-l2|ipv4-native|masquerade'
```
**Piece-by-piece breakdown**: ① Dump `cilium-config` `.data` as single-line JSON via `jsonpath`. ② Split commas with `tr`. ③ Grep 6 settings.
**Human version:**
```bash
k get cm cilium-config -n kube-system -o yaml | grep -iE 'l2|kube-proxy|devices'
```
**What to look for**: `-o yaml` already prints one ConfigMap key per line—zero `jsonpath` or `tr` needed.

### 9a.5 Reading Pod CIDRs for Every Node
**AI command (for reading, not typing):**
```bash
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.podCIDR}{"\n"}{end}'
```
**Piece-by-piece breakdown**: Loops across all Nodes in `jsonpath`, printing Node name and its `.spec.podCIDR`.
**Human version:**
```bash
k get no -o yaml | grep -E 'name: knode|podCIDR:'
```

---

## 10. Key Callouts & Exam Alerts

### ⚠️ Exam Alert (CKA / CKAD)
* Exam environments have multiple clusters. **Every task starts with `k config use-context <context>`**—doing the task perfectly in the wrong cluster scores **0 points**.
* `k get all` does **not** return ConfigMaps, Secrets, PVCs, Ingresses, NetworkPolicies, or CRDs.
* `k explain --recursive` and `k api-resources` run offline against the cluster's OpenAPI schema and are 100% allowed during CKA/CKAD—use them instead of guessing YAML indentation.
* `--sort-by` takes a JSONPath expression **without** `{}` curly braces: `--sort-by=.metadata.creationTimestamp`.

### 🧠 Retrieval Practice
1. In what exact order does `kubectl` check for its `kubeconfig` file, and why is `--kubeconfig` safer than `use-context` for a quick check on `mart-lab`?
2. A Pod shows `0/1 Running` with `6` restarts. Which two commands do you run, and which section of the output tells you what broke?
3. How do you check whether `system:serviceaccount:mart-app:default` is allowed to read Secrets without actually exec-ing into a Pod?

### ⚡ Common Mistake
* Forgetting `-n mart-app` and panicking when `k describe po X` says `NotFound`—you were looking in `default`.
* Copying a Pod name from yesterday's terminal paste—the Pod's ReplicaSet hash or suffix changed after a rollout. Run `k get po` first.
* Leaving `KUBECONFIG=~/.kube/config2` (prod!) active in a terminal and assuming you are on `mart-lab`. Always verify with `k config view --minify | grep server`.

### 📋 Key Concept
* **`get` = what is happening; `describe` = why it happened; `explain` = how the object is structured.** Combining these three read-only commands solves most daily Kubernetes puzzles safely.

### 💡 Pro Tip
* Enable bash completion for your `k` alias (see §8)—then `k describe po mart-ba<Tab>` auto-completes live Pod names without copying hashes.
* Keep `k get po -n mart-app -w` open in a second terminal while deploying so you watch Pods transition `ContainerCreating → Running 0/1 → 1/1 → old Terminating` in real time.

### 🔬 Hands-On Exercise (Read-Only, Safe on Prod or Lab)
1. Point your terminal explicitly at the cluster you want to inspect:
   ```bash
   export KUBECONFIG=~/.kube/config2
   ```
2. Confirm the API Server address so you are 100% certain which cluster you are looking at:
   ```bash
   k config view --minify | grep server
   ```
   **What you should see**: `server: https://192.0.2.215:6443` (prod).
3. Find every unready, crashing, or pending Pod across all namespaces:
   ```bash
   k get po -A | grep -E '0/|Crash|Pending|Error'
   ```
4. Check which CNPG Pod is currently the Postgres primary:
   ```bash
   k get po -n mart-app -l cnpg.io/cluster=store-pg -L cnpg.io/instanceRole
   ```
5. Inspect `knode-02` node pressure conditions:
   ```bash
   k describe no knode-02 | grep -A 6 Conditions:
   ```
6. Read the newest Events in `mart-app` (newest appear at the bottom):
   ```bash
   k get events -n mart-app --sort-by=.lastTimestamp
   ```
7. Discover all fields inside `Deployment` rolling update strategy using `explain`:
   ```bash
   k explain deploy.spec.strategy.rollingUpdate --recursive
   ```

---

## 11. Cheat Sheet

| Goal | Human-Way Command |
| :--- | :--- |
| Check active cluster server IP | `k config view --minify \| grep server` |
| Switch kubeconfig for this terminal | `export KUBECONFIG=~/.kube/config2` |
| One-off peek at another cluster | `k --kubeconfig ~/.kube/config3 get po -A` |
| List all Pods | `k get po -A` |
| Find Pods by name | `k get po -A \| grep bank` |
| Pods + Node + Pod IP | `k get po -A -o wide` |
| Watch Pod state changes live | `k get po -n mart-app -w` |
| Filter by exact label | `k get po -n mart-app -l app=mart-banking` |
| Set-based label filter | `k get po -n mart-app -l 'app in (mart-banking,mart-sales)'` |
| Filter by object field | `k get po -A --field-selector status.phase!=Running` |
| Find CNPG Postgres primary | `k get po -n mart-app -l cnpg.io/cluster=store-pg -L cnpg.io/instanceRole` |
| Read Pod failure Events | `k describe po X -n Y \| grep -A 15 Events:` |
| Recent events sorted by time | `k get events -n Y --sort-by=.lastTimestamp` |
| Check Node pressure conditions | `k describe no X \| grep -A 6 Conditions:` |
| Live CPU & memory usage | `k top no` / `k top po -n Y --sort-by=memory` |
| Check running container image | `k get deploy X -n Y -o yaml \| grep image:` |
| Trace Pod owner (`ownerReferences`) | `k get po X -n Y -o yaml \| grep -A 6 ownerReferences` |
| Check Service backend IPs | `k get endpointslices -n Y \| grep X` |
| Offline API field docs | `k explain deploy.spec.strategy --recursive` |
| Discover CRDs / resource types | `k api-resources \| grep -i cilium` |
| Check RBAC permissions (with `--as`) | `k auth can-i delete pods -n Y --as=system:serviceaccount:Y:default` |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check
1. Explain the difference between `metadata.generation` and `metadata.resourceVersion`. Which one changes when only `.status` updates?
2. Why does `k get all -n mart-app` still miss ConfigMaps, Secrets, PVCs, and `ApisixRoute` objects?
3. What is the security risk of a `kubeconfig` file having `644` permissions, and what `chmod` value should every `~/.kube/*` file have?

### B. Command Practice (Predict Before Running!)
Predict what each command shows **before** checking the Answer Key:
1. You run `k get po -n mart-app -l 'app=mart-banking,env!=sandbox'` when `mart-banking` Pods only have label `app: mart-banking` (no `env` label at all). Does `env!=sandbox` include or exclude them?
2. You run `k get po -A --field-selector status.phase=Running` during an incident where `mart-banking` is `0/1 Running`. Will `mart-banking` appear in the output?

### C. YAML / API Reading
Inspect this real object snippet:
```yaml
metadata:
  name: mart-banking-7cdb77b766-xgv4c
  namespace: mart-app
  generation: 1
  ownerReferences:
  - apiVersion: apps/v1
    kind: ReplicaSet
    name: mart-banking-7cdb77b766
    controller: true
  finalizers:
  - example.com/cleanup
```
1. If you run `k delete pod mart-banking-7cdb77b766-xgv4c -n mart-app`, what happens **first** because of `finalizers`, and what happens **after** the Pod disappears because of `ownerReferences`?
2. What Deployment owns this ReplicaSet, and how can you find its name from `mart-banking-7cdb77b766`?

### D. Troubleshooting Scenario
**Symptom**: Customers report HTTP 503 on `https://paloma.example/banking/*`. You check `k get endpointslices -n mart-app | grep banking` and see no ready endpoints (`ENDPOINTS <none>`), yet `k get po -n mart-app | grep banking` shows `0/1 Running`.
* **Hint 1**: Why does `0/1 Running` keep a Pod out of Service Endpoints/EndpointSlices?
* **Hint 2**: Which single `kubectl` command reveals the `Unhealthy` probe reason?

### E. Practical Challenge
Using only read-only human-way commands (no loops, max 1 pipe):
1. Verify which cluster API IP your terminal points to right now.
2. Discover the exact YAML fields and types allowed under `ApisixRoute.spec.http` using `k explain`.
3. Check whether the `default` ServiceAccount in `mart-app` is allowed to `create` `deployments` in `mart-app`.

### F. Competency Checklist
Before moving to Lesson 0014, verify you can:
- [ ] Explain `clusters`, `users`, `contexts`, and `current-context` inside a `kubeconfig` and secure its permissions (`chmod 600`).
- [ ] Safely inspect a second cluster with `--kubeconfig` without contaminating your current terminal.
- [ ] Distinguish `get`, `get -o wide`, `get -o yaml`, and `describe`, and read `Events:` accurately.
- [ ] Use both equality and set-based label selectors (`-l`) as well as `--field-selector`.
- [ ] Discover unknown native and CRD schemas offline using `k api-resources` and `k explain --recursive`.
- [ ] Explain `ownerReferences`, `finalizers`, `resourceVersion`, and `generation`.

---

### Multiple-Choice Assessment

#### Question 1
`k describe po mart-banking-7cdb77b766-xgv4c` returns `Error from server (NotFound)`, yet `k get po -A | grep banking` lists that exact Pod name. What is the most likely cause?
* A) The Pod was deleted in the 2 seconds between commands
* B) `describe` without `-n` checked the context's default namespace (`default`), whereas the Pod is in `mart-app`
* C) `kubectl describe` does not support Pods
* D) RBAC denied access to `describe`

#### Question 2
APISIX returns HTTP 503 for `/banking/*`. `k get ep mart-banking -n mart-app` shows `<none>`, and `k get po -n mart-app | grep banking` shows `0/1 Running`. What should you run next?
* A) `k get svc -A`
* B) `k describe po <banking-pod> -n mart-app | grep -A 15 Events:` to inspect the failing readiness probe
* C) `k rollout restart deploy/apisix -n apisix`
* D) `k top no`

#### Question 3
Your current terminal is locked to production (`export KUBECONFIG=~/.kube/config2`). You want one quick read-only check of Pods on `mart-lab` (`~/.kube/config3`) without risking future prod commands. Which is safest?
* A) `k config use-context dev-paloma-test`
* B) `k --kubeconfig ~/.kube/config3 get po -A`
* C) `export KUBECONFIG=~/.kube/config3` in the same terminal
* D) Edit `~/.kube/config2` to add the lab cluster

---

## Answer Key

### Section A — Knowledge Check
1. `metadata.resourceVersion` is an etcd version string bumped on **every** change (`spec` or `status`). `metadata.generation` is an integer bumped **only** when `.spec` (desired state) changes.
2. `k get all` is an alias for a fixed group of common core/apps resources (Pods, Services, Deployments, ReplicaSets, StatefulSets, DaemonSets, Jobs, CronJobs). It intentionally excludes ConfigMaps, Secrets, PVCs, Ingresses, NetworkPolicies, and all CRDs.
3. A `kubeconfig` holds client private keys or admin bearer tokens; `644` allows any local process or user on the machine to read your admin credentials. Always set `chmod 600 ~/.kube/*`.

### Section B — Command Practice
1. **Included!** In Kubernetes label selectors, `env!=sandbox` matches objects where `env` has a different value **or where the `env` key does not exist at all**.
2. **Yes!** `status.phase` is `Running` even when `READY` is `0/1`. That is why filtering on `status.phase!=Running` alone misses unready `0/1 Running` Pods.

### Section C — YAML / API Reading
1. First, because `finalizers` is non-empty, Kubernetes sets `metadata.deletionTimestamp` and puts the Pod in `Terminating`—it will **not** vanish from etcd until the controller removes `example.com/cleanup`. Once removed, the ReplicaSet (`ownerReferences`) immediately notices `replicas: 1` is short by 1 and creates a brand-new replacement Pod.
2. Run `k describe rs mart-banking-7cdb77b766 -n mart-app` or `k get rs mart-banking-7cdb77b766 -n mart-app -o yaml | grep -A 6 ownerReferences` to see the parent `Deployment` (`mart-banking`).

### Section D — Troubleshooting Scenario
* **Hypothesis**: Service Endpoints/EndpointSlices only include Pods whose `Ready` condition is `True` (`1/1`). Because the Pod is `0/1 Running`, its readiness probe is failing.
* **Diagnostic command**: `k describe po <banking-pod> -n mart-app | grep -A 15 Events:` (look for `Warning Unhealthy Readiness probe failed: ...`).

### Section E — Practical Challenge
1. `k config view --minify | grep server`
2. `k explain apisixroute.spec.http --recursive`
3. `k auth can-i create deployments -n mart-app --as=system:serviceaccount:mart-app:default`

### Multiple-Choice Assessment Answers
* **Question 1 — Correct: B**
  * **Why B is right**: `-A` searches every namespace; `describe` without `-n` only checks the current context's default namespace (`default`).
  * **Why A is wrong**: Possible only if a rollout happened simultaneously, whereas `get -A` just displayed that exact Pod name.
  * **Why C is wrong**: `k describe po` is a core daily command.
  * **Why D is wrong**: RBAC denials return `Error from server (Forbidden)`, never `NotFound`.
* **Question 2 — Correct: B**
  * **Why B is right**: Endpoints only track **Ready** (`1/1`) Pods. `0/1 Running` proves the Pod exists but is failing its readiness probe; `describe` Events shows the exact HTTP/TCP failure reason (e.g., DB or Consul unreachable).
  * **Why A is wrong**: You already know the Service exists (`k get ep mart-banking` succeeded).
  * **Why C is wrong**: APISIX is behaving correctly by returning 503 when there are zero ready backends.
  * **Why D is wrong**: Nothing points to node CPU/RAM exhaustion yet.
* **Question 3 — Correct: B**
  * **Why B is right**: `--kubeconfig` applies only to that single command; your terminal stays pointed at prod (`config2`) so your next command cannot accidentally hit the lab—or vice versa.
  * **Why A is wrong**: `config2` does not contain `dev-paloma-test` (error), and mutating your kubeconfig context for a quick look creates silent context confusion.
  * **Why C is wrong**: Changes the terminal's cluster mid-session while prod scrollback remains above it—a classic source of running lab commands on prod (or prod commands on lab).
  * **Why D is wrong**: Never hand-edit kubeconfig files for a temporary check.
