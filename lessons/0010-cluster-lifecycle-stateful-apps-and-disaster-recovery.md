# Lesson 0010: Cluster Lifecycle, Stateful Apps, Disaster Recovery & Production Mastery

---

## 1. What Is It?

**Cluster lifecycle** covers everything that happens to Kubernetes nodes and control-plane servers from birth to retirement: preparing the Linux OS, bootstrapping with `kubeadm`, adding nodes, draining safely for maintenance, upgrading Kubernetes without downtime, renewing certificates, and resetting or replacing broken nodes. **Stateful apps** (like PostgreSQL and NATS JetStream) keep durable data on disk and require careful identity, storage, and replication design. **Disaster recovery (DR)** is your tested ability to rebuild cluster state (`etcd`) and customer data (databases, object stores) when hardware or human mistakes break production.

* **Category**: Cluster Administration, Stateful Data Services, Systematic Troubleshooting, and Production Architecture.
* **Upstream vs. Third-Party**:
  * **Upstream Kubernetes**: `kubeadm`, `kubelet`, `etcd`, `StatefulSet`, **Headless Service**, **PVC** (PersistentVolumeClaim), and **PDB** (PodDisruptionBudget).
  * **Third-Party / Infrastructure**: **CloudNativePG (CNPG)** operator, **Barman** backup tool, **MinIO** object storage, **NATS JetStream**, **Cilium** CNI (Container Network Interface), **APISIX** gateway, **chrony** NTP (Network Time Protocol), and **VMware ESXi** hypervisors.
  * *Note*: Managed Kubernetes services (EKS, GKE, AKS) hide `kubeadm`, `etcd`, and control-plane certificates behind the cloud provider. On bare-metal/VMware estates like Paloma (`knode-01`..`knode-06`), **you** own the control plane, `etcd`, certificates, networking, and backups.
* **Problem It Solves**: Clusters do not stay static. Kernels need patches, certificates expire after one year, Kubernetes minor versions age out of support, disks fill up, and ESXi clocks drift. Without disciplined procedures and tested restores, one routine reboot can take down the API gateway or corrupt a database.
* **Where It Is Used in Paloma**:
  * `knode-01`..`knode-06` running on VMware ESXi (`.98`, `.99`), bootstrapped with `kubeadm`, networked with Cilium and Netplan.
  * `store-pg` (3-instance CloudNativePG PostgreSQL cluster) and `nats-box` (NATS JetStream) in `mart-app`.
  * WAL (Write-Ahead Log) archiving and base backups in MinIO (plus required off-cluster copies).

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     THE APARTMENT BUILDING ANALOGY                      │
│                                                                         │
│ • kubeadm join token  = A 24-hour temporary key card for a new tenant   │
│ • cordon / drain      = "No new tenants" sign, then safely moving       │
│                         existing tenants out before renovating a floor  │
│ • StatefulSet         = Assigned numbered apartments (0, 1, 2) where    │
│                         each tenant always keeps their own storage locker│
│ • etcd snapshot       = The building's master tenant directory (who     │
│                         lives in which room—NOT the furniture inside)   │
│ • Database backup     = Copies of every tenant's valuables stored in    │
│                         a DIFFERENT building across town                │
└─────────────────────────────────────────────────────────────────────────┘
```

In plain words, managing stateless apps (Deployments) is easy because every Pod is replaceable. Managing clusters and stateful databases is where engineering discipline matters: you protect quorum, keep clocks honest, drain nodes without dropping public traffic, and prove your backups actually restore before an emergency hits.

---

## 2. Why Do We Use It?

### Ad-Hoc Guessing vs. Disciplined Lifecycle & DR

```
BEFORE (ad-hoc admin habits):
• Reboot knode-03 directly ──> Cilium APISIX VIP stays on dead node ──> Public outage!
• "WAL archiving is green, we are safe" ──> Never took a base backup ──> ❌ Unrestorable!
• Upgrade kubelet before kube-apiserver ──> Version skew violation ──> Node stops syncing!

AFTER (lifecycle + DR discipline):
• Move VIP label ──> Switchover CNPG primary ──> cordon ──> drain ──> patch ──> uncordon ──> ✅ Zero 5xx
• Nightly CNPG Base Backup + WAL + Off-Cluster copy + Monthly Restore Drill ──> ✅ Proven RPO / RTO
• Follow kubeadm version skew (Control Plane first, 1 minor hop at a time) ──> ✅ Clean upgrades
```

### Key Benefits
1. **Zero-downtime maintenance**: `kubectl drain` uses the Kubernetes Eviction API, respecting PDBs so you do not kill the last healthy replica by mistake.
2. **Repeatable, reliable nodes**: Standardized prerequisites (`chrony`, Netplan, `containerd` systemd cgroups, registry mirrors) make node 6 behave identically to node 1.
3. **True recoverability**: Combining **etcd snapshots** (cluster objects) with **CNPG base backups + WAL** (database **PITR** — Point-in-Time Recovery) protects both infrastructure state and customer transactions.
4. **Fast incident resolution**: A 12-step diagnostic playbook prevents panic and wild guessing during production outages.

### When Should You Avoid Certain Actions?
* **Do not run `etcdutl snapshot restore` to fix one accidentally deleted Deployment.** Re-apply that object from Git (ArgoCD). An `etcd` restore rewinds the **entire cluster** back to the snapshot timestamp.
* **Do not run `kubeadm upgrade` on a whim or skip minor versions.** Upgrade on a planned schedule, one minor version at a time (e.g., `1.30` -> `1.31` -> `1.32`).
* **Do not assume a `StatefulSet` alone makes a database highly available.** Kubernetes restarts crashed Pods, but it does not replicate SQL rows or promote a replica to primary—you need an operator like CloudNativePG for that.
* **Do not store your only backups inside the same cluster or node they protect.** If `knode-02` dies, both MinIO and its backups die together.

---

## 3. How Does It Work? (Architecture & Internals)

### 3.1 Cluster Installation & Lifecycle (`kubeadm`)

**`kubeadm`** is the official upstream Kubernetes tool for bootstrapping and upgrading clusters. Before running `kubeadm init` or `kubeadm join` on any Ubuntu/Linux node, four OS prerequisites must be right:
1. **Swap disabled** (`swapoff -a` and commented out in `/etc/fstab`): Predictable memory accounting and Pod eviction behavior require swap off (unless explicitly configuring experimental node swap support).
2. **Kernel modules & sysctl**: Load `overlay` and `br_netfilter`, and enable `net.ipv4.ip_forward = 1` and `net.bridge.bridge-nf-call-iptables = 1` so bridged Pod packets flow through Linux routing/iptables/eBPF cleanly.
3. **Container runtime (`containerd`) + cgroup driver**: Since Kubernetes **v1.24** removed `dockershim`, clusters talk over **CRI** (Container Runtime Interface) to `containerd` or `CRI-O`. Both `containerd` (`SystemdCgroup = true` in `/etc/containerd/config.toml`) and `kubelet` must use the **`systemd`** cgroup driver so resource accounting does not split under pressure.
4. **Static IP & Accurate Time**: Configure Netplan static IPs (a node IP change breaks `kubelet` certs and `etcd` peers) and `chrony` NTP pointing at a reliable upstream server (`192.0.2.4`).

```
BIRTH:  ESXi VM ──> Netplan static IP + chrony NTP ──> swap off + br_netfilter + containerd
        ──> kubeadm init (first control plane) ──> Install CNI (Cilium) ──> Ready
        ──> kubeadm join (workers: token + CA cert hash) ──> kubelet TLS bootstrap ──> Ready

LIFE:   Move L2 VIP + Switchover DB Primary ──> cordon ──> drain ──> patch/upgrade ──> uncordon

DEATH:  cordon ──> drain ──> kubectl delete node <name> ──> kubeadm reset (on old VM) ──> Delete VM
```

#### HA Control Plane, Load Balancing & Version Skew Policy
* **HA Control Plane**: Production clusters run **3 control-plane nodes** (for etcd quorum) behind a stable VIP or TCP load balancer (HAProxy / Keepalived / L2 VIP) on port `6443`, set via `controlPlaneEndpoint` in `kubeadm`. Every worker `kubelet` talks to that endpoint instead of a single node IP.
* **Kubernetes Version Skew Policy (v1.24–v1.32)**:
  * **`kube-apiserver` vs. `kubelet`**: Since Kubernetes **v1.28**, `kubelet` may be up to **3 minor versions older** than `kube-apiserver` (it was 2 minor versions in v1.24–v1.27). **`kubelet` must NEVER be newer than `kube-apiserver`!**
  * **Control plane components** (`kube-controller-manager`, `kube-scheduler`): Up to 1 minor version older than `kube-apiserver`.
  * **`kubectl`**: Within `+1` or `-1` minor version of `kube-apiserver`.
  * **`kubeadm` upgrades**: Upgrade **one minor version per hop** (e.g., `1.30` -> `1.31`, never `1.30` -> `1.32`). Always upgrade the first control-plane node (`kubeadm upgrade apply`), then secondary control-plane and worker nodes (`kubeadm upgrade node`), draining workers before upgrading `kubelet`!

```mermaid
flowchart TD
    Pre["OS Prep: Swap Off, br_netfilter, containerd SystemdCgroup, Netplan, Chrony"] --> Init["First Control Plane: kubeadm init"]
    Init --> CNI["Install CNI Plugin (Cilium)"]
    Init -->|"Bootstrap Token (24h TTL) + CA Hash"| JoinW["Workers: kubeadm join"]
    Init -->|"Upload Certs (2h TTL) + --control-plane"| JoinCP["Extra Control Planes: kubeadm join"]
    CNI --> Ready["Cluster Ready"]
    JoinW --> Ready
    JoinCP --> Ready
```

**Diagram Explanation**: `kubeadm init` creates the **CA** (Certificate Authority) and starts static Pods (`/etc/kubernetes/manifests/*.yaml`) for `etcd`, `kube-apiserver`, `kube-controller-manager`, and `kube-scheduler`. Nodes remain `NotReady` until a CNI plugin (like Cilium) is installed. New workers join using a short-lived bootstrap token (`24h` default) plus a CA certificate hash to verify they are talking to the real API server.

#### What `kubectl drain` Actually Does (and Paloma's VIP + Local-Path Rules)
1. **Cordon**: Marks the node `spec.unschedulable: true` (`SchedulingDisabled`) so no new Pods land there.
2. **DaemonSet & emptyDir check**: Skips DaemonSets (`--ignore-daemonsets`) and blocks if Pods use scratch `emptyDir` unless you pass `--delete-emptydir-data`.
3. **Eviction API + PDBs**: Sends an Eviction request per Pod. If a PodDisruptionBudget allows it, the Pod terminates cleanly and a replacement schedules elsewhere. If a PDB blocks it, `drain` gets HTTP `429` and retries until `--timeout`.
4. **Paloma VIP Trap**: With `externalTrafficPolicy: Local`, Cilium's L2 announcer holds the APISIX VIP (`192.0.2.219`) via a Kubernetes Lease and **does not check Pod health**. If you drain the lease-holder node first, the APISIX Pod leaves while the VIP stays—dropping all public traffic! **Always remove `apisix.paloma.example/l2` from that node (~15s failover) BEFORE draining.**
5. **`local-path` Storage Rule**: Pods using node-local storage (like MinIO on `knode-02`) **cannot move** to another node. Draining `knode-02` causes planned downtime for that Pod until `knode-02` returns.

---

### 3.2 `etcd`, Raft Quorum & Certificate Lifecycle

**`etcd`** is Kubernetes's distributed key-value database—the cluster's memory. It stores every API object (Deployments, Services, Secrets, CRDs, PV/PVC pointers). It does **NOT** store PostgreSQL table rows, MinIO bucket files, or NATS message bytes!

* **Raft & Quorum Math**: `etcd` uses the **Raft** consensus algorithm so one leader handles writes and replicates them to followers. A write succeeds only if a **quorum** (strict majority) agrees:
  $$\text{Quorum} = \lfloor N / 2 \rfloor + 1$$
  * **1 member**: Quorum = `1` (tolerates `0` failures).
  * **3 members**: Quorum = `2` (tolerates `1` failure).
  * **5 members**: Quorum = `3` (tolerates `2` failures).
  * *Why 2 members is bad*: Quorum for 2 is `(2/2)+1 = 2`, meaning losing either node breaks the whole cluster—worse availability than a single node! Always use an odd number (`1`, `3`, or `5`).
* **Snapshots & Restore (etcd 3.5 / 3.6)**:
  * Save a consistent point-in-time snapshot with `etcdctl snapshot save`.
  * Verify integrity with `etcdutl snapshot status` (note: `etcdctl snapshot restore` was deprecated in etcd 3.5 and removed in 3.6; **`etcdutl snapshot restore`** is the modern tool!).
  * **Never restore onto a live running `etcd` data directory!** Stop the control-plane static Pods first, move `/var/lib/etcd` aside, restore into a clean `--data-dir`, and restore the manifests. Note that restoring creates a **new cluster ID**, so multi-member control planes must restore from the **exact same snapshot file** on every member before starting back up.
  * **Encryption at Rest**: By default, `etcd` stores Secrets as base64-encoded plaintext! Enable an `EncryptionConfiguration` (e.g., `aescbc` or KMS provider) on `kube-apiserver` if compliance requires encrypted Secrets at rest—and back up that encryption key alongside your `etcd` snapshot and `/etc/kubernetes/pki/`!
* **Certificates**: `kubeadm` generates a cluster CA (valid 10 years) and leaf certificates for `kube-apiserver`, `etcd`, `front-proxy`, and `kubelet` (valid **1 year**). `kubeadm upgrade apply` renews them automatically, or you can renew manually with `kubeadm certs renew all` before expiry.

---

### 3.3 Stateful Workloads, StatefulSets, CloudNativePG & NATS

A regular `Deployment` treats Pods like interchangeable workers with random names (`web-74b7897c8d-x9z2p`) sharing one storage pool. Stateful applications like databases or message brokers need a **StatefulSet**, built on **three pillars**:

1. **Ordered, Predictable Pod Identity**: Pods are named `<sts>-0`, `<sts>-1`, `<sts>-2`. By default (`podManagementPolicy: OrderedReady`), Pod `0` must be `Running` and `Ready` before Pod `1` is created, and scaling down deletes in reverse order (`2`, then `1`, then `0`).
2. **Stable DNS via Headless Service**: Pairing a StatefulSet with a Service that sets `clusterIP: None` tells CoreDNS to create direct A/AAAA records per Pod:
   `<pod-name>.<service-name>.<namespace>.svc.cluster.local` (e.g., `nats-0.nats-headless.mart-app.svc.cluster.local`).
3. **Dedicated Storage per Pod (`volumeClaimTemplates`)**: Each replica gets its own private PVC (`data-nats-0`, `data-nats-1`, `data-nats-2`). If `nats-1` crashes on `knode-03` and restarts on `knode-04`, Kubernetes guarantees it re-attaches to `data-nats-1` (assuming network-attached CSI storage; `local-path` stays pinned to one node).

* **StatefulSet Version Features (K8s v1.25–v1.32)**:
  * **`updateStrategy.rollingUpdate.partition`**: Setting `partition: 2` updates **only** Pods with ordinal `>= 2` (`sts-2`), letting you canary-test a new image on one replica before rolling `1` and `0`.
  * **`minReadySeconds`** (GA in **v1.25**): Forces the controller to wait N seconds after a Pod becomes `Ready` before moving to the next Pod during a rolling update.
  * **`persistentVolumeClaimRetentionPolicy`** (Alpha v1.23 -> Beta v1.27 -> **GA in v1.32**): Controls whether PVCs are `Retain` (default—safe!) or `Delete` when scaling down (`whenScaled`) or deleting the StatefulSet (`whenDeleted`).

#### Why a StatefulSet Alone Does NOT Make a Database Highly Available
Kubernetes does **not** understand SQL transactions, WAL streaming, or primary election. If you put three Postgres containers inside a raw `StatefulSet`, you just get three isolated, out-of-sync databases! High availability requires an intelligent **Operator** (such as **CloudNativePG**):

* **Upstream `StatefulSet`** vs. **CloudNativePG (`Cluster` CRD)**:
  * CloudNativePG (`postgresql.cnpg.io/v1`) does **not** even use a Kubernetes `StatefulSet` under the hood! Instead, the CNPG operator directly manages Pods (`store-pg-1`, `store-pg-2`, `store-pg-3`) and PVCs itself so it knows which Pod is **Primary** (read/write, pointed to by `store-pg-rw` Service) and which Pods are **Replicas** (read-only, `store-pg-ro`), handles automatic failover, runs `switchover` (`kubectl cnpg promote`), and ships WAL segments + base backups via Barman.
* **Paloma NATS (`nats-box` & JetStream)**:
  * NATS JetStream runs as a 3-Pod StatefulSet with one PVC per Pod and Raft consensus across stream replicas, guarded by a PDB (`maxUnavailable: 1`) so node drains only restart one broker at a time.
* **CNPG Backup Anatomy (Base Backup + WAL = PITR)**:
  ```
  BASE BACKUP (T0) = Full physical copy of Postgres data files (the anchor)
  WAL SEGMENTS     = Every transaction after T0, archived continuously to MinIO
  PITR RESTORE     = Copy Base Backup ──> Replay WAL up to exact second T1

  ⚠️ TRAP: WAL archiving alone (without a Base Backup) = UNRESTORABLE!
           Check status.firstRecoverabilityPoint — empty means ZERO restorable backups!
  ```

```mermaid
flowchart LR
    Primary["store-pg-1 (Primary Pod)"] -->|"Streaming Replication"| Rep2["store-pg-2 (Replica Pod)"]
    Primary -->|"WAL Archiving"| MinIO["MinIO S3 (in-cluster, knode-02)"]
    Rep2 -->|"Barman Base Backup (prefer-standby)"| MinIO
    MinIO -->|"Scheduled Off-Cluster Sync (CRITICAL)"| OffSite["Off-Cluster Backup Host / Site"]
```

**Diagram Explanation**: In Paloma, `store-pg-1` streams changes continuously to replicas (`store-pg-2`) and archives WAL segments to MinIO. Base backups (`ScheduledBackup`) read from a replica (`prefer-standby`) to avoid loading the primary. Because MinIO itself runs on `knode-02` (`local-path`), you **must** copy `cnpg-backups/` off-cluster to a separate failure domain—otherwise a `knode-02` disk failure wipes both the DB backup store and data together.

#### Time Is Infrastructure & Zero-Downtime DB Migrations
* **Clocks & NTP**: TLS validation, JWT expiration (`exp`), `cert-manager` health checks, Postgres transaction timestamps, and Kubernetes `Lease` heartbeats all depend on accurate clocks. On VMware ESXi, if the host lacks NTP, every VM snapshot copies the ESXi host's wrong clock into the guest VM (`+171s` jump in Paloma!). Never run `systemctl restart chrony` on a live database node (`makestep` can jump time backwards/forwards under Postgres); add servers live with `chronyc add server`.
* **Zero-Downtime Schema Migrations**: Rolling updates run old and new app code simultaneously. Always follow **Expand -> Migrate -> Contract**: (1) add new nullable column, (2) deploy code that reads/writes both and backfill rows, (3) drop the old column in a later release.

---

### 3.4 The 12-Step Systematic Troubleshooting Playbook

When production breaks, follow this repeatable 12-step diagnostic method instead of guessing blindly:
1. **Define the observed symptom**: Exactly what is failing (HTTP 502, Pod stuck `Pending`, DB timeouts) and since when?
2. **Determine the affected scope**: One Pod, one namespace (`mart-app`), one node (`knode-02`), or the entire cluster?
3. **Inspect object state and conditions**: `kubectl get pods -A` and `kubectl describe` (`Ready`, `Conditions`, exit codes).
4. **Inspect events**: Read the `Events:` section at the bottom of `kubectl describe` or `kubectl get events --sort-by=.lastTimestamp`.
5. **Inspect controller and container logs**: `kubectl logs <pod> --previous` (for crashes) and controller logs (`argocd-repo-server`, `cnpg-controller-manager`).
6. **Check scheduling and resource availability**: Node CPU/RAM (`kubectl top nodes`), taints, affinity rules, `ResourceQuota`, `LimitRange`.
7. **Check networking and DNS**: `Endpoints`/`EndpointSlices` (`<none>` = selector/probe mismatch), CoreDNS, `NetworkPolicy`, Cilium L2 leases.
8. **Check storage**: PVC `Pending` (`StorageClass`, capacity), `VolumeAttachment` stuck on a dead node, `DiskPressure`.
9. **Check node and runtime health**: `kubectl describe node`, `crictl ps -a`, `systemctl status kubelet`, `chronyc tracking`, `df -h`.
10. **Form and test a hypothesis**: Run a safe read-only probe (`netshoot` `nc -zv`, `curl -v`, `nslookup`) to prove your theory before changing anything.
11. **Apply the smallest safe corrective action**: Fix in Git if ArgoCD-managed, promote primary before drain, or roll back a bad release.
12. **Verify recovery and document the cause**: Confirm HTTP 200s, zero restarts, healthy metrics, and add an alert/runbook so it never repeats silently.

---

### 3.5 HA, Multi-Tenancy & Production Architecture

* **Failure Domains & Placement**: Spread workloads across separate physical ESXi hosts (`podAntiAffinity` or `topologySpreadConstraints` with `topologyKey: kubernetes.io/hostname` or `topology.kubernetes.io/zone`), and guard stateful/critical apps with `PodDisruptionBudgets` (`minAvailable` or `maxUnavailable: 1`).
* **Multi-Tenancy — Why Namespaces Are NOT Enough**:
  * **Important Rule**: A Kubernetes `Namespace` provides logical grouping and an **RBAC** (Role-Based Access Control) scope—it does **NOT** provide complete security isolation on its own!
  * All Pods on a node share the **same Linux kernel**; by default, any Pod in namespace A can connect over the network to any Pod in namespace B; and noisy neighbors can exhaust node disk I/O or network bandwidth.
  * Real multi-tenancy inside a shared cluster requires layering: **RBAC least privilege** + **Pod Security Standards (`restricted`)** + **Default-Deny `NetworkPolicy`** + **`ResourceQuota` & `LimitRange`** + dedicated node pools (taints/tolerations). For untrusted external tenants or strict regulatory separation (PCI/banking isolation), use **dedicated clusters**.
* **Cluster Sizing & Node Pools**: Separate **control-plane nodes** (3 nodes, tainted `NoSchedule` so app workloads do not starve `etcd`/`apiserver`), **stateless app worker pools**, and **stateful/storage worker pools** (high IOPS NVMe disks for Postgres/NATS/ClickHouse).
* **Production Readiness Review (PRR) Checklist**:
  1. Are requests, limits, readiness/liveness probes, and PDBs set?
  2. Are there 3-2-1 off-cluster backups with a tested restore drill and known **RPO** (Recovery Point Objective) / **RTO** (Recovery Time Objective)?
  3. Are alerts wired to a real receiver (not `"null"`)?
  4. Is GitOps (`~/manifests`) clean with branch protection and zero plain secrets in Git?

---

## 4. Decision Tree

```
What cluster/stateful action are you about to perform?
│
├── 1. NODE MAINTENANCE (OS patch, kernel reboot, ESXi disk resize):
│   ├── Does this node hold the APISIX L2 VIP lease? ──> Remove label apisix.paloma.example/l2- first (~15s)!
│   ├── Does it run the CNPG primary Pod?            ──> Run "kubectl cnpg promote" switchover first!
│   ├── Does it hold local-path PVs (e.g., MinIO)?   ──> Schedule maintenance window (downtime for that app).
│   └── Then: cordon ──> drain --ignore-daemonsets --delete-emptydir-data ──> work ──> uncordon ──> restore label.
│
├── 2. KUBERNETES VERSION UPGRADE:
│   ├── More than 1 minor version behind? ──> Plan sequential 1-minor-version hops (never skip!).
│   └── Always order: First CP (upgrade plan -> apply) -> Other CPs (upgrade node) -> Workers (drain -> upgrade node -> kubelet -> uncordon).
│
├── 3. DATABASE BACKUP OR COPY:
│   ├── Disaster Recovery (PITR to any second)? ──> CNPG Base Backup + WAL + off-cluster copy!
│   ├── Dev refresh / single table / cross-version? ──> "pg_dump -Fc" (no -it!).
│   │   ├── Fast dump (<30s)? ──> Replica Pod is fine.
│   │   └── Slow dump (>30s, risk of "conflict with recovery")? ──> Dump read-only from Primary.
│
└── 4. RECOVERY FROM OUTAGE:
    ├── One Deployment/Config broken? ──> Fix in Git / ArgoCD sync (DO NOT restore etcd!).
    ├── Control plane / etcd quorum corrupted? ──> DANGEROUS: etcdutl snapshot restore to empty --data-dir.
    └── Entire cluster + disks lost? ──> Build new kubeadm cluster -> ArgoCD restores apps -> CNPG restores DB from off-cluster backup.
```

---

## 5. Tradeoff Analysis

### 5.1 Physical Backup (CNPG/Barman) vs. Logical Dump (`pg_dump`)

| Dimension | CNPG Base Backup + WAL (Physical) | `pg_dump -Fc` (Logical SQL/Archive) |
| :--- | :--- | :--- |
| **What it does** | Copies raw PostgreSQL data directory blocks + streams every WAL file. | Connects as a SQL client and exports schema + data for one database. |
| **Advantages** | Enables **PITR** (restore to any exact second); fast on huge DBs; covers all DBs and roles together. | Portable across major Postgres versions; can export/restore single tables (`-t`) or change owners (`--no-owner`). |
| **Disadvantages** | Must restore to the same major PostgreSQL version; restores the whole cluster together. | Slower on large DBs (rebuilds indexes); only captures one snapshot moment; long dumps on replicas can hit `conflict with recovery`. |
| **Operational Complexity** | Medium (needs Barman/object store + base backup + retention + off-cluster sync). | Low (single `kubectl exec` command). |
| **Security Implications** | Contains every database and role; encrypt object store + restrict S3 credentials. | Dump files contain plain customer rows—delete partial/local dumps immediately after use! |
| **Best Use Case** | **Production Disaster Recovery** (`store-pg` nightly + PITR). | Refreshing `mart-lab` from prod, pre-migration safety dump, rescuing one table. |

### 5.2 `etcd` Snapshot Restore vs. GitOps Cluster Rebuild

| Dimension | `etcdutl snapshot restore` | Rebuild Cluster + ArgoCD GitOps |
| :--- | :--- | :--- |
| **What it restores** | Every Kubernetes object at snapshot time (including manual objects, Secrets, live PV/PVC bindings). | Only manifests committed in Git (ArgoCD). |
| **Advantages** | Fast recovery of exact cluster identity and non-Git objects (like lab live-applied `store-pg`). | Clean fresh cluster; zero stale drift; easy to upgrade K8s version during rebuild. |
| **Disadvantages** | **Rewinds the entire cluster** to snapshot time; risky multi-member coordination; does NOT restore PV disk data or DB rows! | Misses hand-applied objects or Secrets not managed by Git/External Secrets. |
| **When to Choose** | Control plane `etcd` corruption/quorum loss with intact worker PV disks. | Total site loss / migrating to brand-new hardware + restoring data from off-cluster backups. |

### 5.3 Shared Multi-Tenant Cluster vs. Dedicated Clusters

| Dimension | Shared Cluster (Namespaces + Policies) | Dedicated Clusters per Team / Env |
| :--- | :--- | :--- |
| **Cost & Efficiency** | Lower infrastructure overhead (fewer control planes and monitoring stacks). | Higher hardware and operational overhead per cluster. |
| **Security Isolation** | Shared Linux kernel, shared CNI, shared `etcd`; relies heavily on RBAC, NetworkPolicy, PSS, Quotas. | Hard blast-radius boundary (separate API servers, `etcd`, kernels, upgrades). |
| **Best Use Case** | Internal trusted microservices (`mart-app` services sharing `mart-prod` or `mart-lab`). | Separating `prod` from `lab`, or isolating untrusted external tenants / strict compliance zones. |

---

## 6. Command Deep Dive (Human-Way, Daily-First)

> **Human-Way Rule**: Every runnable command has **at most one pipe** (`| grep`), **no `&&` chains**, **no loops**, **no `awk`**, **no `sed`**, and **no `$(...)`**. Mutating/dangerous commands are separated into clear numbered steps with verification checks. Always verify `KUBECONFIG` (`config2` = prod, `config3` = lab) first!

### Key CLI Flags Reference

| Command / Flag | What It Does | When You Use It |
| :--- | :--- | :--- |
| `kubectl cordon <node>` | Marks node `SchedulingDisabled` without moving running Pods. | First step before draining a node. |
| `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --timeout=10m` | Evicts Pods safely respecting PDBs; skips DaemonSets; aborts if stuck 10m. | Safely emptying a node for maintenance or upgrade. |
| `kubectl cnpg status <cluster> -n <ns>` | Prints primary, replica lag, WAL archiving, and first recoverability point. | Checking `store-pg` health and backup readiness in one screen. |
| `kubectl cnpg promote <cluster> <pod> -n <ns>` | Gracefully switches the primary role to a chosen replica. | Before draining the node holding the CNPG primary. |
| `kubeadm upgrade plan` / `apply` / `node` | Checks version health (`plan`), upgrades first CP (`apply`), or updates node configs (`node`). | Sequential Kubernetes minor/patch upgrades. |
| `etcdutl snapshot status <file> --write-out=table` | Verifies snapshot hash, revision, and key count (`TOTAL KEYS > 0`). | Proving an `etcd` snapshot file is valid and non-empty. |
| `chronyc tracking` / `chronyc -n sources` | Shows clock offset and NTP source reachability (`377` = 8/8 polls ok). | Investigating clock drift or post-snapshot time jumps. |

---

### 6.1 Stage 1 — Inspection & Discovery (Read-Only)

**Step 1: Check cluster nodes, control-plane count, and conditions**
```bash
KUBECONFIG=~/.kube/config2 kubectl get nodes -o wide
KUBECONFIG=~/.kube/config2 kubectl get nodes -l node-role.kubernetes.io/control-plane
KUBECONFIG=~/.kube/config2 kubectl describe node knode-02 | grep -A 8 Conditions
```
* **What you should see**: Node versions, internal IPs, OS/kernel, and `Conditions`. Watch for `DiskPressure=True`, `MemoryPressure=True`, or `Ready=False`.

**Step 2: Check which node holds the APISIX VIP lease**
```bash
KUBECONFIG=~/.kube/config2 kubectl -n kube-system get leases | grep l2announce
```
* **What you should see**: `cilium-l2announce-apisix-apisix-gateway   knode-02   ...`. The `HOLDER` column is the node currently answering ARP for `192.0.2.219`.

**Step 3: Check CloudNativePG (`store-pg`) health AND real backup recoverability**
```bash
KUBECONFIG=~/.kube/config2 kubectl get cluster -n mart-app
KUBECONFIG=~/.kube/config2 kubectl get cluster store-pg -n mart-app -o yaml | grep -E "firstRecoverabilityPoint|lastSuccessfulBackup"
KUBECONFIG=~/.kube/config2 kubectl get backups,scheduledbackups -n mart-app
```
* **What you should see**: `store-pg` shows `Cluster in healthy state` and lists the PRIMARY pod (e.g., `store-pg-1`). Both `firstRecoverabilityPoint` and `lastSuccessfulBackup` **must show timestamps**! If empty or `backups` returns `No resources found`, you have **zero restorable backups** even if WAL archiving says `True`.

> ### Advanced (optional): Compact backup timestamp check with `jsonpath`
> If you prefer just the raw timestamps without field names:
> ```bash
> kubectl get cluster store-pg -n mart-app -o jsonpath='{.status.firstRecoverabilityPoint}{"\n"}{.status.lastSuccessfulBackup}{"\n"}'
> ```
> Normally `kubectl get cluster ... -o yaml | grep -E "firstRecoverabilityPoint|lastSuccessfulBackup"` is easier to type and read by eye.

**Step 4: Check CNPG plugin status and confirm primary/replica inside Postgres**
```bash
KUBECONFIG=~/.kube/config2 kubectl cnpg status store-pg -n mart-app
KUBECONFIG=~/.kube/config2 kubectl exec -n mart-app store-pg-2 -c postgres -- psql -U postgres -Atc "select pg_is_in_recovery()"
```
* **What you should see**: `First Point of Recoverability: <timestamp>` and replicas `streaming`. In `psql`, `t` = replica (safe for quick reads), `f` = primary.

**Step 5: Check `etcd` health, member list, and certificate expiry (on `knode-01`)**
```bash
sudo etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key endpoint health
sudo etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key endpoint status --write-out=table
sudo kubeadm certs check-expiration
```
* **What you should see**: `is healthy` on every endpoint, exactly **one** member with `IS LEADER` = `true`, empty `ERRORS` column, and remaining days before certificate expiration (`RESIDUAL TIME`).

---

### 6.2 Stage 2 — Connectivity & Probing (Read-Only)

**Step 1: Verify network, gateway, API port, and duplicate IPs on a new/existing node**
```bash
ip -br addr show ens34
ip route show default
nc -vz 192.0.2.215 6443
arping -c 5 -I ens34 192.0.2.233
```
* **What you should see**: Static IP on `ens34`, `default via 192.0.2.193`, `Connection to 192.0.2.215 6443 port [tcp/*] succeeded!`, and `arping` replies from **one** MAC address only (two MACs = duplicate IP conflict on the LAN!).

**Step 2: Generate a node join command (treat output as a secret!)**
```bash
sudo kubeadm token list
sudo kubeadm token create --print-join-command
```
* **What you should see**: A `kubeadm join 192.0.2.215:6443 --token <id>.<secret> --discovery-token-ca-cert-hash sha256:<hash>` command (token TTL defaults to `24h`). To join another control-plane node, first run `sudo kubeadm init phase upload-certs --upload-certs` (key valid `2h`) and append `--control-plane --certificate-key <key>`.

---

### 6.3 Stage 3 — Mutation, Upgrades & DR (Proceed Carefully)

> [!CAUTION]
> **DANGEROUS & MUTATING OPERATIONS**:
> * `kubectl drain --delete-emptydir-data` destroys scratch `emptyDir` data on evicted Pods.
> * `etcdutl snapshot restore` rewinds the **entire Kubernetes cluster** to snapshot time—never run it without backing up `/var/lib/etcd` and stopping control-plane static Pods first!
> * `kubeadm reset` tears down Kubernetes on the node (wipes `/etc/kubernetes/`, stops `kubelet`, leaves `/var/lib/etcd` and CNI interfaces needing cleanup).
> * Never restore a `pg_dump` into production (`config2`)!

#### A. Safe Node Maintenance Sequence (Paloma Standard)
1. **Move APISIX L2 VIP off the node (if it holds the lease)**:
   ```bash
   kubectl label node knode-03 apisix.paloma.example/l2-
   ```
   *Verify*: Re-run `kubectl -n kube-system get leases | grep l2announce` (~15s) and confirm `HOLDER` moved to another node.
2. **Switch CNPG primary off the node (if it runs `store-pg` primary)**:
   ```bash
   kubectl cnpg promote store-pg store-pg-2 -n mart-app
   ```
   *Verify*: `kubectl get cluster -n mart-app` shows `store-pg-2` as PRIMARY.
3. **Cordon and drain safely**:
   ```bash
   kubectl cordon knode-03
   kubectl drain knode-03 --ignore-daemonsets --delete-emptydir-data --timeout=10m
   ```
   *What you should see*: `node/knode-03 cordoned`, Pod evictions, ending with `node/knode-03 drained`.
4. **Perform OS patching / reboot, then bring the node back**:
   ```bash
   kubectl uncordon knode-03
   kubectl label node knode-03 apisix.paloma.example/l2=true
   ```
   *Verify*: `kubectl get node knode-03` shows `Ready` without `SchedulingDisabled`.

#### B. Safe `kubeadm` Cluster Upgrade (One Minor Version at a Time)
*(Replace `1.NN.P` with your exact target version, e.g., `1.32.2`.)*

**On the FIRST control-plane node (`knode-01`):**
1. Pre-pull images (verify your registry mirror works first!):
   ```bash
   sudo kubeadm config images pull
   ```
2. Upgrade the `kubeadm` package (4 short human steps):
   ```bash
   sudo apt-mark unhold kubeadm
   sudo apt-get update
   sudo apt-get install -y kubeadm=1.NN.P-*
   sudo apt-mark hold kubeadm
   ```
3. Check upgrade plan (read-only), then apply:
   ```bash
   sudo kubeadm upgrade plan
   sudo kubeadm upgrade apply v1.NN.P
   ```
   *What you should see*: `[upgrade/successful] SUCCESS! Your cluster was upgraded to "v1.NN.P".`
4. Drain `knode-01`, upgrade `kubelet` and `kubectl`, restart `kubelet`, and uncordon:
   ```bash
   kubectl drain knode-01 --ignore-daemonsets --delete-emptydir-data --timeout=10m
   sudo apt-mark unhold kubelet kubectl
   sudo apt-get install -y kubelet=1.NN.P-* kubectl=1.NN.P-*
   sudo apt-mark hold kubelet kubectl
   sudo systemctl daemon-reload
   sudo systemctl restart kubelet
   kubectl uncordon knode-01
   ```

**On every OTHER node (secondary control planes and workers):**
1. Upgrade `kubeadm` package as above, then update node config:
   ```bash
   sudo kubeadm upgrade node
   ```
   *What you should see*: `[upgrade] The configuration for this node was successfully updated!`
2. Drain the node from a workstation, upgrade `kubelet` + `kubectl`, run `sudo systemctl daemon-reload`, run `sudo systemctl restart kubelet`, and `kubectl uncordon <node>`.

#### C. CNPG Base Backup & Logical `pg_dump` / `pg_restore`
1. **Trigger a one-off CNPG base backup**:
   ```bash
   KUBECONFIG=~/.kube/config2 kubectl cnpg backup store-pg -n mart-app
   ```
   *Verify*: `kubectl get backup -n mart-app` reaches `PHASE: completed`, and `firstRecoverabilityPoint` now contains a timestamp.
2. **Take a logical dump from prod (NO `-it`—TTY corrupts binary dumps!)**:
   ```bash
   KUBECONFIG=~/.kube/config2 kubectl exec -n mart-app store-pg-2 -c postgres -- pg_dump -U postgres -d mart_banking -Fc -Z6 --no-owner --no-privileges > mart_banking.dump
   ```
   *Verify*: Inspect contents before trusting it: `pg_restore --list mart_banking.dump | head -n 20`.
3. **Restore ONLY into `mart-lab` (`config3`)**:
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl exec -i -n mart-app store-pg-1 -c postgres -- pg_restore -U postgres --no-owner --role=admin -d mart_banking < mart_banking.dump
   ```
   *(Remember to delete `mart_banking.dump` afterwards—it holds customer data!)*

#### D. `etcd` Snapshot Save, Verification & DANGEROUS Full Restore (`knode-01`)
1. **Save snapshot and verify immediately**:
   ```bash
   sudo etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key snapshot save /var/backups/etcd-2026-09-23.db
   sudo etcdutl snapshot status /var/backups/etcd-2026-09-23.db --write-out=table
   ```
   *Verify*: `TOTAL KEYS` is well above `0`. Copy `/var/backups/etcd-2026-09-23.db` AND `/etc/kubernetes/pki/` **off the node immediately**!

2. **DANGEROUS — Full `etcd` Snapshot Restore (Single-member example on `knode-01`)**:
   *(In multi-member clusters, stop static Pods on ALL control-plane nodes first, restore the SAME snapshot file on each node with its own `--name` and peer URL, then move manifests back on all nodes.)*
   1. Move static Pod manifests aside so `kubelet` stops `etcd` and `kube-apiserver`:
      ```bash
      sudo mkdir -p /root/manifests-hold
      sudo mv /etc/kubernetes/manifests/*.yaml /root/manifests-hold/
      ```
   2. Wait until `crictl` shows neither `etcd` nor `kube-apiserver` running:
      ```bash
      sudo crictl ps | grep -E "etcd|apiserver"
      ```
      *(Wait until output is completely empty!)*
   3. Move the broken `etcd` data directory aside (do NOT delete it yet):
      ```bash
      sudo mv /var/lib/etcd /var/lib/etcd.broken
      ```
   4. Restore into a fresh `/var/lib/etcd` using `etcdutl`:
      ```bash
      sudo etcdutl snapshot restore /var/backups/etcd-2026-09-23.db --data-dir /var/lib/etcd --name knode-01 --initial-cluster knode-01=https://192.0.2.215:2380 --initial-advertise-peer-urls https://192.0.2.215:2380
      ```
   5. Put manifests back so `kubelet` restarts `etcd` and `kube-apiserver`:
      ```bash
      sudo mv /root/manifests-hold/*.yaml /etc/kubernetes/manifests/
      ```
   *Verify*: Wait ~60s, then run `kubectl get nodes` and `kubectl get pods -A`.

---

### 6.4 Stage 4 — Verification & Netplan Safety

```bash
kubectl get nodes
kubectl get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded
sudo netplan generate
sudo netplan try --timeout 120
sudo netplan apply
```
* **What you should see**: `netplan generate` checks YAML syntax cleanly. `netplan try` is your SSH seatbelt—it asks `Press ENTER before the timeout to accept` and automatically rolls back in 120 seconds if a typo locks you out of SSH!

---

### 6.5 Stage 5 — Low-Level OS, Chrony NTP & ESXi Disk Rescan

**Step 1: Check clock sync & add an NTP server live without stepping Postgres**
```bash
chronyc tracking
chronyc -n sources
journalctl -u chrony | grep -E "time jump|wrong by"
sudo chronyc add server 192.0.2.4 iburst prefer
```
* **What you should see**: `System time` within microseconds/milliseconds (not `171 seconds fast`!). In `chronyc -n sources`, `^*` marks the active source and `Reach` = `377` (all 8 recent UDP 123 polls succeeded). Remember: `chronyc add server` takes effect safely without stepping the clock; also add the line to `/etc/chrony/chrony.conf` for reboots, and never run `systemctl restart chrony` on a live DB node!

**Step 2: Rescan ESXi disk changes without loops**
```bash
ls /sys/class/scsi_host/
echo "- - -" | sudo tee /sys/class/scsi_host/host0/scan
echo 1 | sudo tee /sys/class/block/sdb/device/rescan
lsblk
```
* **What you should see**: After scanning `host0` (or `host1`, `host2` shown by `ls`), `lsblk` shows the new disk or grown size (e.g., `sdb  100G`).

---

## 7. Configuration Breakdown: Line by Line & Field-Level Reference

### 7.1 `StatefulSet` (with K8s v1.32 PVC Retention Policy & Partition)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: nats
  namespace: mart-app
spec:
  serviceName: "nats-headless"
  replicas: 3
  podManagementPolicy: OrderedReady
  minReadySeconds: 10
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 2
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain
    whenScaled: Retain
  selector:
    matchLabels:
      app: nats
  template:
    metadata:
      labels:
        app: nats
    spec:
      containers:
        - name: nats
          image: nats:2.10-alpine
          ports:
            - containerPort: 4222
          volumeMounts:
            - name: jetstream-data
              mountPath: /data
  volumeClaimTemplates:
    - metadata:
        name: jetstream-data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: local-path
        resources:
          requests:
            storage: 20Gi
```

#### Field-Level Reference: `StatefulSet`

```
FIELD:           StatefulSet -> .spec.serviceName
TYPE:            String
MEANING:         Name of the governing Headless Service (clusterIP: None) that creates per-Pod DNS records.
EXPECTED VALUES: Must match an existing Service in the same namespace. Required.
EXAMPLE:         serviceName: "nats-headless"
WHY IT EXISTS:   Gives every ordinal Pod a permanent DNS name (<pod>.<serviceName>.<ns>.svc.cluster.local).
OPERATIONAL USE: Required so clustered peers (NATS, Kafka, ZooKeeper) can address pod-0, pod-1, pod-2 directly.
OUTPUT INTERPRETATION: CoreDNS resolves nats-0.nats-headless.mart-app.svc.cluster.local to nats-0's Pod IP.
TROUBLESHOOTING: If peer DNS lookups fail, verify the Service exists with clusterIP: None and matching selector labels.
RELATED FIELDS:  Service -> .spec.clusterIP: None

FIELD:           StatefulSet -> .spec.podManagementPolicy
TYPE:            String
MEANING:         Controls whether Pods start/stop sequentially one-by-one or all in parallel.
EXPECTED VALUES: "OrderedReady" (default) or "Parallel".
EXAMPLE:         podManagementPolicy: OrderedReady
WHY IT EXISTS:   Lets strict systems initialize pod-0 first, while allowing Raft clusters like NATS to start faster with Parallel.
OPERATIONAL USE: Keep OrderedReady when startup order matters; use Parallel if Pods self-discover and waiting slows recovery.
OUTPUT INTERPRETATION: Under OrderedReady, pod-1 stays uncreated until pod-0 is Ready.
TROUBLESHOOTING: If pod-0 fails readiness, pod-1 and pod-2 will NEVER start under OrderedReady!
RELATED FIELDS:  .spec.minReadySeconds

FIELD:           StatefulSet -> .spec.updateStrategy.rollingUpdate.partition
TYPE:            Integer (>= 0)
MEANING:         Ordinal threshold for staged updates: only Pods with index >= partition receive the new Pod template.
EXPECTED VALUES: Non-negative integer (default: 0, which updates all Pods in reverse order N-1 down to 0).
EXAMPLE:         partition: 2
WHY IT EXISTS:   Enables safe Canary updates on a stateful cluster (update only pod-2 first, verify health, then lower to 0).
OPERATIONAL USE: Set partition: 2 before testing a new DB/broker version on a 3-node cluster.
OUTPUT INTERPRETATION: With replicas: 3 and partition: 2, pod-2 gets the new image while pod-1 and pod-0 stay untouched!
TROUBLESHOOTING: "Why did my StatefulSet only update pod-2 and stop?" -> Check if partition is still > 0!
RELATED FIELDS:  .spec.updateStrategy.type

FIELD:           StatefulSet -> .spec.volumeClaimTemplates
TYPE:            Array of PersistentVolumeClaim templates
MEANING:         Blueprint stamped out into one dedicated PVC per Pod ordinal (<vol>-<sts>-0, <vol>-<sts>-1).
EXPECTED VALUES: Standard PVC spec list; immutable after StatefulSet creation (except storage size on expandable StorageClasses).
EXAMPLE:         volumeClaimTemplates: [{metadata: {name: jetstream-data}, spec: {accessModes: ["ReadWriteOnce"], resources: {requests: {storage: 20Gi}}}}]
WHY IT EXISTS:   Ensures every replica gets its own isolated disk that follows its Pod identity across restarts.
OPERATIONAL USE: Inspect generated PVCs with "kubectl get pvc -n mart-app".
OUTPUT INTERPRETATION: Creates PVCs named jetstream-data-nats-0, jetstream-data-nats-1, jetstream-data-nats-2.
TROUBLESHOOTING: If pod-1 hangs in Pending, inspect "kubectl describe pvc jetstream-data-nats-1" (StorageClass or capacity issue).
RELATED FIELDS:  .spec.persistentVolumeClaimRetentionPolicy

FIELD:           StatefulSet -> .spec.persistentVolumeClaimRetentionPolicy
TYPE:            Object ({whenDeleted: Retain|Delete, whenScaled: Retain|Delete})
MEANING:         Defines whether StatefulSet-owned PVCs are kept or automatically deleted on scale-down or deletion (GA in K8s v1.32).
EXPECTED VALUES: "Retain" (default, safest) or "Delete" for both whenDeleted and whenScaled.
EXAMPLE:         persistentVolumeClaimRetentionPolicy: {whenDeleted: Retain, whenScaled: Retain}
WHY IT EXISTS:   Balances automatic storage cleanup for ephemeral caches against safety for critical databases.
OPERATIONAL USE: Always keep "Retain" for production stateful stores so a typo scaling replicas to 1 does not wipe data!
OUTPUT INTERPRETATION: With Retain, deleting the StatefulSet leaves PVCs Bound and recoverable in the namespace.
TROUBLESHOOTING: Setting whenScaled: Delete and accidentally scaling down destroys that replica's disk forever!
RELATED FIELDS:  .spec.volumeClaimTemplates
```

---

### 7.2 CloudNativePG `Cluster` & `ScheduledBackup` (`store-pg`)

```yaml
# Excerpt of CNPG Cluster backup configuration (prod store-pg)
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: store-pg
  namespace: mart-app
spec:
  instances: 3
  backup:
    retentionPolicy: "30d"
    target: prefer-standby
    barmanObjectStore:
      destinationPath: s3://cnpg-backups/
      endpointURL: http://minio.minio.svc:9000
      s3Credentials:
        accessKeyId:
          name: cnpg-minio-creds
          key: ACCESS_KEY_ID
        secretAccessKey:
          name: cnpg-minio-creds
          key: ACCESS_SECRET_KEY
      wal:
        compression: gzip
      data:
        compression: gzip
```

```yaml
# Nightly ScheduledBackup (creates a Backup CR every night at 22:30 UTC)
apiVersion: postgresql.cnpg.io/v1
kind: ScheduledBackup
metadata:
  name: store-pg-nightly
  namespace: mart-app
spec:
  schedule: "0 30 22 * * *"
  immediate: true
  backupOwnerReference: self
  cluster:
    name: store-pg
  method: barmanObjectStore
  target: prefer-standby
```

#### Field-Level Reference: CNPG `Cluster`, `ScheduledBackup` & `kubeadm`/`etcd`

```
FIELD:           CNPG Cluster -> .spec.instances
TYPE:            Integer
MEANING:         Number of PostgreSQL Pods (1 primary + N-1 streaming replicas) managed by the CloudNativePG operator.
EXPECTED VALUES: Positive integer (1 for dev, 3 for production HA).
EXAMPLE:         instances: 3
WHY IT EXISTS:   Lets CNPG orchestrate primary election, streaming replication, and fencing—not just raw Pods.
OPERATIONAL USE: Check with "kubectl get cluster -n mart-app" (INSTANCES and READY columns).
OUTPUT INTERPRETATION: instances: 3 creates store-pg-1, store-pg-2, store-pg-3 (NOT a StatefulSet!).
TROUBLESHOOTING: If READY < INSTANCES, run "kubectl cnpg status store-pg -n mart-app" to see which replica is lagging or failing.
RELATED FIELDS:  .status.currentPrimary, .status.firstRecoverabilityPoint

FIELD:           CNPG Cluster -> .spec.backup.barmanObjectStore.destinationPath
TYPE:            String (S3 URI)
MEANING:         Object storage bucket path where Barman uploads WAL files and physical base backups.
EXPECTED VALUES: S3/object-store URI (e.g., "s3://cnpg-backups/").
EXAMPLE:         destinationPath: s3://cnpg-backups/
WHY IT EXISTS:   Separates Postgres backup data from database Pod PVCs so backups survive Pod/PVC deletion.
OPERATIONAL USE: Pair with endpointURL, credentials Secret, and off-cluster replication if MinIO runs in-cluster.
OUTPUT INTERPRETATION: Creates <bucket>/<cluster-name>/wals/ and <bucket>/<cluster-name>/base/.
TROUBLESHOOTING: If MinIO is in-cluster on local-path (knode-02), replicate this path off-cluster!
RELATED FIELDS:  .spec.backup.retentionPolicy, .status.firstRecoverabilityPoint

FIELD:           CNPG Cluster -> .status.firstRecoverabilityPoint
TYPE:            String (RFC3339 Timestamp, read-only)
MEANING:         The earliest point in time to which this cluster can actually be restored via PITR.
EXPECTED VALUES: Timestamp string once at least one base backup exists; empty string "" if none exists.
EXAMPLE:         firstRecoverabilityPoint: "2026-09-21T22:31:05Z"
WHY IT EXISTS:   Proves you have BOTH a valid base backup AND continuous WAL from that moment onward.
OPERATIONAL USE: Check daily and alert if missing! Empty = UNRESTORABLE database!
OUTPUT INTERPRETATION: Empty output even with ContinuousArchiving=True means WAL exists with no base backup to replay onto.
TROUBLESHOOTING: Apply a Backup CR or ScheduledBackup immediately, then verify this field populates.
RELATED FIELDS:  .status.lastSuccessfulBackup

FIELD:           ScheduledBackup -> .spec.schedule & .spec.immediate
TYPE:            String (6-field cron!) / Boolean
MEANING:         Cron timer (SECONDS first!) triggering Backup objects; immediate: true runs one backup right on creation.
EXPECTED VALUES: 6-field cron ("sec min hour day month weekday"); immediate: true or false.
EXAMPLE:         schedule: "0 30 22 * * *"
WHY IT EXISTS:   Automates nightly base backups so WAL retention can prune old segments and PITR stays current.
OPERATIONAL USE: Be careful—a standard 5-field Linux cron string is invalid or parsed wrongly here!
OUTPUT INTERPRETATION: Creates Backup CRs named store-pg-nightly-<timestamp>.
TROUBLESHOOTING: If backups never run, check 6-field syntax and operator logs in cnpg-system.
RELATED FIELDS:  .spec.backupOwnerReference, .spec.suspend

FIELD:           kubeadm ClusterConfiguration -> .kubernetesVersion & .controlPlaneEndpoint
TYPE:            String / String (host:port)
MEANING:         Target Kubernetes release and the stable VIP/DNS load-balancer address for the API server.
EXPECTED VALUES: SemVer ("v1.32.2") and DNS/IP:port ("192.0.2.215:6443" or "k8s-api.paloma.example:6443").
EXAMPLE:         controlPlaneEndpoint: "192.0.2.215:6443"
WHY IT EXISTS:   Allows multi-node HA control planes to share one stable API address so workers survive a control-plane loss.
OPERATIONAL USE: Set during "kubeadm init" before adding extra control-plane nodes.
OUTPUT INTERPRETATION: Written into kubeconfig files and kube-proxy/kubeadm ConfigMaps.
TROUBLESHOOTING: Changing a single-node IP to a VIP later requires regenerating apiserver SAN certs and updating kubeconfigs!
RELATED FIELDS:  etcd.local.dataDir (default: /var/lib/etcd)
```

---

## 8. What Can You Change? (Customization)

| Setting | Where to Change | Default | Blast Radius if Wrong |
| :--- | :--- | :--- | :--- |
| Join token TTL | `kubeadm token create --ttl 2h` | `24h` | **Low**: shorter is safer; expired tokens only block new joins. |
| Drain timeout | `kubectl drain --timeout=10m` | none (forever) | **Low**: prevents `drain` hanging infinitely against a PDB. |
| StatefulSet `partition` | `spec.updateStrategy.rollingUpdate.partition` | `0` | **Medium**: leaving it `> 0` freezes upgrades on lower-index Pods. |
| PVC retention policy | `spec.persistentVolumeClaimRetentionPolicy` | `Retain` | **Critical**: setting `Delete` can destroy disks on accidental scale-down! |
| CNPG `retentionPolicy` | Cluster `spec.backup.retentionPolicy` | none | **Medium**: too short shrinks PITR window; deletes nothing without base backup. |
| `max_standby_streaming_delay` | CNPG `spec.postgresql.parameters` | `30s` | **Medium**: too low cancels replica `pg_dump`; too high adds replica lag. |
| `hot_standby_feedback` | CNPG `spec.postgresql.parameters` | `off` | **Medium**: `on` prevents dump cancels but can cause primary table bloat. |
| Node IP / Netplan | `/etc/netplan/*.yaml` | — | **Critical**: changing a node IP breaks `kubelet` certs and `etcd` peer URLs. |
| NTP servers (`chrony`) | `/etc/chrony/chrony.conf` + `chronyc add` | distro pools | **High**: wrong clock breaks TLS, JWTs, `cert-manager`, DB timestamps. |

---

## 9. Troubleshooting Common Problems (3 Real Incidents + Quick-Triage Matrix)

### Scenario 1: "We Have Backups" — But Nothing Is Restorable
* **Symptom**: Prod `store-pg` reports `ContinuousArchiving=True` and MinIO shows 6,642 WAL files under `cnpg-backups/store-pg/wals/`. Everything looks green.
* **Gather**:
  ```bash
  KUBECONFIG=~/.kube/config2 kubectl get cluster store-pg -n mart-app -o yaml | grep -E "firstRecoverabilityPoint|lastSuccessfulBackup"
  KUBECONFIG=~/.kube/config2 kubectl get backups,scheduledbackups -n mart-app
  ```
  Both timestamps are empty, and `backups` returns `No resources found`. MinIO has only `wals/`, zero `base/` directories.
* **Hypothesis**: WAL archiving was enabled without ever taking a base backup. Without a base backup, WAL has nothing to replay onto, AND retention cannot expire old WAL files so MinIO fills up forever.
* **Test**: Run `kubectl cnpg backup store-pg -n mart-app`. Watch `kubectl get backup -n mart-app -w` until `completed`. Re-check `firstRecoverabilityPoint`—it populates!
* **Fix & Prevent**: Add nightly `ScheduledBackup`, sync `cnpg-backups/` off-cluster to a separate host/site, run monthly restore drills, and alert when `lastSuccessfulBackup` is older than 26 hours.

### Scenario 2: `pg_dump` From Replica Fails With `canceling statement due to conflict with recovery`
* **Symptom**: Dumping a large DB (`mart_pay_connector`, 576 MB, ~3 min) from `store-pg-2` fails partway through, leaving a partial `.dump` file containing customer data.
* **Gather**: Check replica settings via `psql`: `max_standby_streaming_delay = 30s`, `hot_standby_feedback = off`.
* **Hypothesis**: While the 3-minute dump reads a consistent snapshot, the primary vacuums old row versions and streams that WAL record to the replica. The replica pauses replay for 30 seconds, then cancels the dump query so replication does not stall forever.
* **Fix**: Dump large databases read-only from the **primary** (or dump from a temporary backup restore), and **delete the partial `.dump` file immediately**.

### Scenario 3: Clocks Jump +171 Seconds, `cert-manager` CrashLoops
* **Symptom**: Prod `cert-manager` has 51 restarts (`clock health check failed`); DB transactions save timestamps 2 minutes in the future.
* **Gather**: `chronyc tracking` shows `171.6 seconds fast`; `journalctl -u chrony` logs `Forward time jump detected!` every few hours walking `knode-01` -> `knode-05` in 5-minute steps.
* **Hypothesis**: The scheduled VMware ESXi backup/snapshot job copies the ESXi host clock into each guest VM when taking a snapshot, and the ESXi hosts (`.98`, `.99`) have NTP stopped.
* **Fix**: Configure NTP on the ESXi hosts pointing to `192.0.2.4` (never to a VM they host!), add `chronyc add server 192.0.2.4 iburst prefer` live on nodes (plus `/etc/chrony/chrony.conf`), and **do NOT restart `chrony` on the DB node** (a restart can step the clock). Alert on `NodeClockSkewDetected` with a real Alertmanager receiver!

### Full Quick-Triage Matrix (Ch 24 Failure Coverage)

| Symptom / Failure Mode (X) | Likely Root Cause (Y) | First Diagnostic Command |
| :--- | :--- | :--- |
| **Pod `Pending` / `FailedScheduling`** | Insufficient CPU/RAM, taints, nodeSelector, affinity, or `Unschedulable` node | `kubectl -n <ns> describe pod <pod>` |
| **`CrashLoopBackOff`** | App bug, missing env/DB connection, failing livenessProbe, exit code 1/137 | `kubectl -n <ns> logs <pod> --previous` |
| **`ImagePullBackOff` / `ErrImagePull`** | Bad tag, missing `imagePullSecret`, or missing registry mirror on node | `kubectl -n <ns> describe pod <pod>` |
| **`OOMKilled` (Exit Code 137)** | Container hit memory `limit` or node `MemoryPressure` | `kubectl -n <ns> describe pod <pod>` |
| **`CreateContainerConfigError`** | Referenced `ConfigMap` or `Secret` (or specific key) is missing | `kubectl -n <ns> describe pod <pod>` |
| **`ContainerCreating` / Sandbox fail** | CNI IP exhaustion, CSI volume attach error, or `containerd` socket issue | `kubectl -n <ns> describe pod <pod>` |
| **`NodeNotReady`** | `kubelet` stopped, network down, or node `DiskPressure`/`MemoryPressure` | `kubectl describe node <node>` |
| **`DiskPressure` / `MemoryPressure`** | `/var/lib/containerd` or `/var/log/pods` full; unpruned images or ClickHouse | `df -h` on node + `crictl images` |
| **DNS failure inside Pod** | `CoreDNS` Pods down, `/etc/resolv.conf` wrong, or Egress `NetworkPolicy` blocking UDP/TCP 53 | `kubectl -n kube-system get pods -l k8s-app=kube-dns` |
| **Service routing failure** | Service `selector` mismatch or Pods failing `readinessProbe` (`Endpoints: <none>`) | `kubectl -n <ns> get endpointslices -l kubernetes.io/service-name=<svc>` |
| **`NetworkPolicy` block** | Default-deny selected Pod without matching Ingress/Egress allow rule | `kubectl -n <ns> get networkpolicy` |
| **PVC `Pending` / Mount fail** | Missing `StorageClass`, disk full, or `RWO` volume still attached to dead node (`Multi-Attach`) | `kubectl -n <ns> describe pvc <pvc>` |
| **Probe failure / Rollout stuck** | App slow to start (needs `startupProbe`), wrong path/port, or PDB blocking eviction | `kubectl -n <ns> rollout status deploy/<name>` |
| **Job failure** | Exceeded `backoffLimit` or `activeDeadlineSeconds`, or non-zero exit code | `kubectl -n <ns> describe job <job>` |
| **API Server unreachable** | `kube-apiserver` static Pod down, expired certs, or `etcd` lost quorum | `sudo crictl ps -a` on control-plane node |
| **CNI / CSI failure** | `cilium-agent` or CSI node-driver DaemonSet Pod crashing | `kubectl -n kube-system get pods` |
| **`etcd` problem / Resource exhaustion** | Disk latency too high, DB size quota hit, or < `(N/2)+1` members alive | `sudo etcdctl <TLS flags> endpoint status --write-out=table` |

---

## 10. Key Callouts & Pedagogical Drills

### ⚠️ Exam Alert (CKA)
* **`kubeadm` upgrade order**: Run `kubeadm upgrade apply vX.Y.Z` **only on the first control-plane node**; run `kubeadm upgrade node` on all other nodes. Drain before upgrading `kubelet`, uncordon after.
* **Version skew rule**: `kubelet` can be up to 3 minor versions *older* than `kube-apiserver` (since v1.28), but **never newer**!
* **`etcdutl snapshot restore` requires a fresh/empty `--data-dir`**, and you must update `/etc/kubernetes/manifests/etcd.yaml` if you restore to a new path. Remember: `etcdctl snapshot restore` is removed in etcd 3.6!

### 🧠 Retrieval Practice
1. Why can a CNPG cluster show `ContinuousArchiving=True` and have thousands of WAL files in MinIO, yet still be **100% unrestorable**?
2. Before rebooting a node that holds both the Cilium APISIX L2 lease and the `store-pg` primary, what two actions must you take **before** `kubectl drain`?
3. Why is a 2-member `etcd` cluster worse for availability than a 1-member `etcd` cluster?

### ⚡ Common Mistake
* **Keeping backups inside the same failure domain**: Putting MinIO on `local-path` on `knode-02` and storing `store-pg` backups only in that MinIO means losing `knode-02` loses your backups too. Always copy backups off-cluster!
* **Using `kubectl exec -it ... pg_dump > file.dump`**: The `-t` flag allocates a TTY and injects carriage returns that silently corrupt the binary dump! Use `-i` only on restore, and neither `-i` nor `-t` on `pg_dump`.

### 📋 Key Concept
* **A backup does not exist until a restore has succeeded.** Green archiving status only proves bytes are *leaving* the database. Only a non-empty `firstRecoverabilityPoint` combined with regular automated **restore drills** into a scratch cluster proves you can recover within your RPO and RTO.

### 💡 Pro Tip
* If `etcdctl` is not installed directly on your control-plane host, run it inside the `etcd` Pod (`kubectl -n kube-system exec etcd-knode-01 -- etcdctl ... snapshot save /var/lib/etcd/snap.db`). Because `/var/lib/etcd` is a hostPath mount, the snapshot lands right on `knode-01`'s disk—move it off the node immediately!

### 🔬 Hands-On Exercise (Progressive Mini-Labs on `mart-lab`, `KUBECONFIG=~/.kube/config3`)

#### Mini-Lab 1: PDB Drain Blocking Drill (Safe `--dry-run=server`)
1. Create a temporary namespace, a 1-replica Deployment, and a strict PDB:
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl create ns drill-0010
   KUBECONFIG=~/.kube/config3 kubectl -n drill-0010 create deployment web --image=registry.k8s.io/pause:3.9 --replicas=1
   KUBECONFIG=~/.kube/config3 kubectl -n drill-0010 create pdb web --selector=app=web --min-available=1
   ```
2. Find which node runs the Pod, then simulate a drain:
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl -n drill-0010 get pod -o wide
   KUBECONFIG=~/.kube/config3 kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data --dry-run=server --timeout=30s
   ```
   *What you should see*: `Cannot evict pod as it would violate the pod's disruption budget` retrying until timeout—nothing is evicted and the node stays schedulable.
3. Clean up:
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl delete ns drill-0010
   ```

#### Mini-Lab 2: StatefulSet Ordered Identity & PVC Retention Drill
1. Apply a 2-replica `Headless Service` + `StatefulSet` in a throwaway namespace `sts-lab` (with `volumeClaimTemplates` requesting `100Mi` and `persistentVolumeClaimRetentionPolicy: {whenDeleted: Retain, whenScaled: Retain}`).
2. Watch `kubectl -n sts-lab get pods -w`: confirm `sts-0` becomes `Ready` before `sts-1` is even created.
3. Write a test file inside `sts-0`, delete Pod `sts-0`, verify the recreated `sts-0` keeps the same name and still has the file.
4. Delete the StatefulSet and verify `kubectl -n sts-lab get pvc` still shows both PVCs `Bound` (safe `Retain` behavior), then run `kubectl delete ns sts-lab`.

---

## 11. Cheat Sheet

| Action | Human-Way Command |
| :--- | :--- |
| Check node conditions / CP count | `kubectl get nodes -o wide` / `kubectl describe node <n> \| grep -A 8 Conditions` |
| Create node join token | `sudo kubeadm token create --print-join-command` |
| Find APISIX L2 VIP holder | `kubectl -n kube-system get leases \| grep l2announce` |
| Move VIP off / back on node | `kubectl label node <n> apisix.paloma.example/l2-` / `apisix.paloma.example/l2=true` |
| Cordon / drain / uncordon | `kubectl cordon <n>` / `kubectl drain <n> --ignore-daemonsets --delete-emptydir-data --timeout=10m` / `kubectl uncordon <n>` |
| Upgrade plan / apply / node | `sudo kubeadm upgrade plan` / `sudo kubeadm upgrade apply vX.Y.Z` / `sudo kubeadm upgrade node` |
| Check / renew kubeadm certs | `sudo kubeadm certs check-expiration` / `sudo kubeadm certs renew all` |
| CNPG health & switchover | `kubectl cnpg status store-pg -n mart-app` / `kubectl cnpg promote store-pg <pod> -n mart-app` |
| Check real PITR recoverability | `kubectl get cluster store-pg -n mart-app -o yaml \| grep -E "firstRecoverabilityPoint\|lastSuccessfulBackup"` |
| Logical DB dump (no `-it`!) | `kubectl exec -n mart-app <pod> -c postgres -- pg_dump -U postgres -d <db> -Fc -Z6 --no-owner --no-privileges > db.dump` |
| Restore DB dump (lab only!) | `KUBECONFIG=~/.kube/config3 kubectl exec -i -n mart-app <pod> -c postgres -- pg_restore -U postgres --no-owner --role=admin -d <db> < db.dump` |
| etcd snapshot save / verify | `sudo etcdctl <TLS flags> snapshot save <file>` / `sudo etcdutl snapshot status <file> --write-out=table` |
| etcd restore (DANGEROUS!) | `sudo etcdutl snapshot restore <file> --data-dir /var/lib/etcd --name <n> --initial-cluster ...` |
| Safe Netplan test / NTP status | `sudo netplan try --timeout 120` / `chronyc tracking` / `chronyc -n sources` |

---

## 12. Exercises, Assessment, Final Capstone & Progress

### A. Knowledge Check
1. Why does a `StatefulSet` alone NOT give you a highly available PostgreSQL database, even though it gives stable Pod names, ordered startup, and dedicated PVCs?
2. Why is Kubernetes's `etcd` snapshot **not** a substitute for database backups (`CNPG` / `pg_dump`) and off-cluster object backups?
3. Why are Kubernetes `Namespaces` alone NOT considered complete security isolation for untrusted multi-tenancy?
4. Why should you NEVER run `systemctl restart chrony` on a live PostgreSQL node after editing `/etc/chrony/chrony.conf`?

### B. Command Practice (Predict Output First!)
1. You run `kubectl -n mart-app scale sts nats --replicas=1` on a 3-Pod NATS StatefulSet (`nats-0`, `nats-1`, `nats-2`) whose `persistentVolumeClaimRetentionPolicy.whenScaled` is `Retain`.
   * Which Pods are terminated, and in what order?
   * What happens to `data-nats-2` and `data-nats-1` PVCs?
2. You run `sudo etcdutl snapshot status /var/backups/etcd-2026-09-23.db --write-out=table`. What field confirms the snapshot actually holds cluster state rather than an empty/corrupt 0-byte file?

### C. YAML / API Reading
Inspect this StatefulSet snippet and answer the questions below:
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: ledger-cache
spec:
  serviceName: ledger-headless
  replicas: 4
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 2
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Delete
    whenScaled: Retain
```
1. If you change the container image from `v1.0` to `v1.1`, which Pods (`ledger-cache-0..3`) will update and in what order?
2. What happens to all 4 PVCs if someone runs `kubectl delete sts ledger-cache`? What happens if someone runs `kubectl scale sts ledger-cache --replicas=2`?

### D. Troubleshooting Scenario (Read Hints Before Solution!)
**Symptom**: After patching Linux packages on `knode-02`, you run `kubectl drain knode-02 --ignore-daemonsets --delete-emptydir-data`. Halfway through, customers report `paloma.example` is completely down (`504 Gateway Timeout` / connection refused), even though 3 other APISIX Pods are `Running` on `knode-03`, `knode-04`, and `knode-05`!
* **Hint 1**: Check `kubectl -n apisix get svc apisix-gateway -o yaml | grep externalTrafficPolicy`.
* **Hint 2**: Check `kubectl -n kube-system get leases | grep l2announce`.
* **What happened, how do you restore service right now, and how do you prevent it next time?**

### E. Final Production Capstone Project (Mastery Integration)
Design and document (in a `capstone-paloma/` manifest repo layout) a complete, production-ready Kubernetes system combining **all 10 lessons**:

1. **Architecture Components Required**:
   * **Frontend (`mart-web`)** + **Backend API (`mart-api`)**: Deployments with non-root `securityContext`, `readOnlyRootFilesystem: true`, `requests`/`limits`, `startupProbe`/`readinessProbe`/`livenessProbe`, `podAntiAffinity`, and `PodDisruptionBudget`.
   * **Database (`store-pg`)**: 3-instance CloudNativePG `Cluster` with `ScheduledBackup`, off-cluster backup sync plan, and PDB.
   * **Edge & Networking**: Gateway/Ingress TLS (`cert-manager` or APISIX Route), internal `ClusterIP` Services, and **default-deny `NetworkPolicy`** with explicit allow rules (Frontend -> API `:8080`, API -> `store-pg` `:5432`, DNS `:53`).
   * **Security**: Dedicated `ServiceAccount` per workload with least-privilege `Role`/`RoleBinding`, Pod Security Standards (`restricted` on app namespace), and External/Sealed Secrets (no raw secrets in Git!).
   * **Packaging, GitOps & Observability**: Kustomize `base/` + `overlays/prod/`, ArgoCD `Application` + `AppProject`, Prometheus `ServiceMonitor` + Alertmanager real webhook receiver (no `"null"`!), centralized Fluent Bit/Loki or OTel/SigNoz logging/tracing.
   * **DR & Runbooks**: Documented `etcd` snapshot + CNPG PITR restore drill steps, plus safe node drain runbook.

2. **Required Capstone Walkthrough Tasks**:
   * Trace a customer HTTPS request packet from browser -> WAF -> VIP -> APISIX -> `mart-web` -> `mart-api` -> `store-pg` (including DNS, Cilium eBPF, and `X-Forwarded-For`).
   * Demonstrate zero-downtime deployment and rollback via Git (`git revert`) + ArgoCD.
   * Inject and diagnose three simulated faults (broken `ServiceMonitor` port name, blocked PDB drain, and `ImagePullBackOff` typo).

3. **Capstone Evaluation Rubric**:

| Criterion | Passing Standard (Production Ready) |
| :--- | :--- |
| **Correctness** | All YAML valid; `kubectl apply --dry-run=server` passes; traffic flows end-to-end with real client IP preserved. |
| **Security** | Non-root Pods, `restricted` PSS, least-privilege RBAC, default-deny NetworkPolicies, zero plaintext secrets in Git. |
| **Reliability** | 3-replica HA, anti-affinity across nodes, PDBs, health probes, and off-cluster tested backups (non-empty `firstRecoverabilityPoint`). |
| **Observability** | Working `ServiceMonitor`, structured JSON logs with correlation IDs, OTel traces, and Alertmanager routed to a live receiver. |
| **Maintainability** | Clean Kustomize base/overlay structure with pinned immutable tags and documented GitOps promotion flow. |
| **Troubleshooting** | Accurate 12-step root-cause isolation on all injected faults without guesswork or destructive commands. |

### F. Competency Checklist
Before declaring Part 4 complete, verify you can:
- [ ] Explain `kubeadm init`/`join`, OS prerequisites (`swapoff`, `br_netfilter`, `containerd` systemd cgroups), and Kubernetes v1.28+ version skew rules.
- [ ] Safely drain a Paloma node holding the Cilium APISIX L2 lease and CNPG primary without causing an outage.
- [ ] Calculate `etcd` quorum, save/verify snapshots with `etcdutl`, and execute a safe `etcdutl snapshot restore` to a clean `--data-dir`.
- [ ] Explain StatefulSet's 3 pillars, `partition`, `whenDeleted`/`whenScaled` (GA v1.32), and why CNPG uses its own operator rather than a raw StatefulSet.
- [ ] Distinguish CNPG physical backups (Base + WAL = PITR) from logical `pg_dump`, and verify `firstRecoverabilityPoint`.
- [ ] Apply the 12-step systematic troubleshooting method across Pods, scheduling, networking, DNS, storage, runtime, and `etcd`.

---

### Answer Key

#### Section A (Knowledge Check)
1. **Why StatefulSet != HA DB**: StatefulSet only manages Pod names, startup order, and per-Pod PVCs. It does not configure PostgreSQL streaming replication, detect split-brain, promote a replica when the primary dies, or ship WAL backups—an Operator like CNPG provides those database-aware brains.
2. **Why `etcd` snapshot != DB backup**: `etcd` stores only Kubernetes API metadata (Deployments, Secrets, PVC pointers). It does NOT hold the bytes inside PersistentVolumes (Postgres rows, MinIO buckets, NATS streams).
3. **Why Namespaces != full security isolation**: Pods across namespaces share the same Linux kernel on worker nodes, share network reachability unless `NetworkPolicy` blocks it, and can compete for node disk/CPU I/O without `LimitRange`/`ResourceQuota` and node pools.
4. **Why avoid `systemctl restart chrony` on a DB node**: `chrony.conf` typically includes `makestep 1 3`, which lets `chrony` abruptly **step** (jump) the system clock on startup—jumping time under a live PostgreSQL instance can corrupt time-based locks or audit ordering. `chronyc add server` adjusts the clock smoothly by slewing instead.

#### Section B (Command Practice)
1. **`nats` scale down**: Reverse ordinal order—`nats-2` terminates cleanly first, then `nats-1` terminates, leaving only `nats-0` running. Because `whenScaled: Retain`, both `data-nats-2` and `data-nats-1` PVCs stay `Bound` and intact.
2. **`etcdutl snapshot status`**: Check `TOTAL KEYS` (must be well above `0`, typically hundreds/thousands of keys) and `HASH` / `REVISION` to prove the snapshot file is readable and non-empty.

#### Section C (YAML / API Reading)
1. **`partition: 2` on 4 replicas (`0..3`)**: Only Pods with ordinal `>= 2` update, in reverse order: first **`ledger-cache-3`**, then **`ledger-cache-2`**. Pods `1` and `0` stay on `v1.0` until you lower `partition`.
2. **PVC retention**: Because `whenDeleted: Delete`, running `kubectl delete sts ledger-cache` **deletes all 4 PVCs** (dangerous for databases!). Because `whenScaled: Retain`, scaling down to `2` keeps `ledger-cache-2` and `ledger-cache-3` PVCs safely retained.

#### Section D (Troubleshooting Scenario)
* **What happened**: `apisix-gateway` uses `externalTrafficPolicy: Local` (to preserve client IP), and `knode-02` held the Cilium L2 announcement lease for VIP `.219`. Draining `knode-02` evicted its local APISIX Pod, yet Cilium L2 does not watch Pod health—so `knode-02` kept answering ARP for `.219` and dropping all incoming traffic!
* **Immediate fix**: Remove the L2 label from `knode-02` right now (`kubectl label node knode-02 apisix.paloma.example/l2-`) so another labelled node with a healthy APISIX Pod wins the lease within ~15 seconds.
* **Prevention**: Always move the L2 lease off a node **before** running `kubectl drain`!

---

### Bonus Scenario Quiz (CKA & Real-Incident Prep)

**Question 1**: You inspect prod `store-pg`. `ContinuousArchiving=True`, MinIO shows thousands of WAL files, yet `status.firstRecoverabilityPoint` is empty and `kubectl get backups -n mart-app` returns nothing. What is true?
* A) Healthy; WAL archiving alone is a complete backup.
* B) The database is unrestorable because there is no base backup for the WAL files to replay onto.
* C) The 30-day retention policy is deleting base backups too fast.
* D) Replicas are not streaming, so archiving failed.

**Answer: B**. PITR requires a base backup (full physical copy) plus subsequent WAL segments. Without a base backup, `firstRecoverabilityPoint` remains empty and retention deletes nothing.
* *Why not A?* WAL only stores incremental changes; changes without a base copy cannot rebuild a database.
* *Why not C?* Retention never deletes a base backup that was never taken, and cannot even prune WAL without one.
* *Why not D?* Archiving is running (`wals/` has files), and streaming replication is a separate mechanism.

**Question 2**: You must reboot `knode-03`, which currently holds the Cilium `l2announce` lease for APISIX (`externalTrafficPolicy: Local`) AND runs the `store-pg` primary. Which order is safe?
* A) `kubectl drain knode-03 --ignore-daemonsets --delete-emptydir-data`, reboot, uncordon.
* B) Remove `apisix.paloma.example/l2` from `knode-03`, promote another `store-pg` Pod to primary, then cordon, drain, reboot, uncordon, and re-add the label.
* C) Reboot `knode-03` directly so Kubernetes reschedules everything fast.
* D) Scale APISIX to `0`, drain, reboot, scale APISIX back up.

**Answer: B**. Moving the L2 lease prevents a VIP blackhole, and controlled `cnpg promote` avoids PDB drain stalls and unplanned DB failover.
* *Why not A?* Draining first drops VIP traffic until the lease expires and can stall on the primary's PDB.
* *Why not C?* Hard rebooting drops active DB transactions and breaks the VIP until node lease timeout.
* *Why not D?* Scaling APISIX to `0` causes an immediate cluster-wide gateway outage.

**Question 3**: On `knode-04` (running a Postgres replica), you add `server 192.0.2.4 iburst prefer` to `/etc/chrony/chrony.conf` and run `sudo chronyc reload sources`. Yet `chronyc -n sources` still does not list `192.0.2.4`. What should you do?
* A) Run `sudo systemctl restart chrony` so it reads `chrony.conf`.
* B) Wait 10 minutes and run `chronyc reload sources` again.
* C) Run `sudo chronyc add server 192.0.2.4 iburst prefer` live, and keep the `chrony.conf` edit for future reboots.
* D) Force the clock manually with `date -s`.

**Answer: C**. `chronyc reload sources` only reads `sources.d/*.sources`, never `chrony.conf`. `chronyc add server` adds the source safely without stepping the clock.
* *Why not A?* Restarting `chrony` risks `makestep` jumping the clock under a running PostgreSQL replica.
* *Why not B?* `reload sources` will never parse `chrony.conf`, no matter how long you wait.
* *Why not D?* Manual `date -s` creates an abrupt time jump—the exact hazard we want to avoid.
