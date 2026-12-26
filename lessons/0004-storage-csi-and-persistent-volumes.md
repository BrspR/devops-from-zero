# Lesson 0004: Storage, CSI & Persistent Volumes

---

## 1. What Is It?

By default, any file written inside a container goes into a **temporary writable layer** that vanishes forever the moment the container crashes or restarts. **Kubernetes Storage**—built around **Volumes**, **PersistentVolumes (PV)**, **PersistentVolumeClaims (PVC)**, **StorageClasses**, and **CSI** (Container Storage Interface)—gives your Pods external, durable disks that survive container restarts, Pod rescheduling, and node failures.

* **Category**: Stateful Storage / Container Storage Interface (CSI).
* **Problem It Solves**: Without persistent storage, databases (`store-pg`), message queues (`nats-box` / JetStream), and object stores (MinIO) would wipe all customer records every time a Pod restarts.
* **Where It Is Used**: Every stateful service in Paloma (`store-pg` on fast block storage, `nats` JetStream streams, `minio` buckets, ClickHouse telemetry, and scratch `emptyDir` folders).

```
+-------------------------------------------------------------------------+
|                        THE CAR RENTAL ANALOGY                           |
|                                                                         |
|  • StorageClass (fast-nvme)     = The Car Rental Company & Fleet Tier   |
|    ("We provide 4x4 SUVs from VMware/SAN automatically on demand.")     |
|                                                                         |
|  • PersistentVolumeClaim (PVC)  = Your Reservation Ticket (Namespaced)  |
|    ("In mart-app, I request 50 GiB ReadWriteOnce from fast-nvme.")      |
|                                                                         |
|  • PersistentVolume (PV)        = The Actual Car in the Lot (Cluster)   |
|    ("The real 50 GiB virtual disk allocated on SAN / ESXi / Ceph.")     |
|                                                                         |
|  • Pod + volumeMounts           = The Driver Using the Car              |
|    ("Mount that disk at /var/lib/postgresql/data inside store-pg.")     |
+-------------------------------------------------------------------------+
```

*Plain-text explanation*: Developers do not hardcode SAN IP addresses or disk UUIDs inside app deployments. They create a **PVC** (a storage request ticket inside their namespace). Kubernetes and the **CSI driver** read the **StorageClass**, create a real disk, wrap it in a cluster-scoped **PV**, bind them 1-to-1, and attach/mount it into the Pod.

```mermaid
flowchart LR
    pod["Pod (store-pg-1 in mart-app)"] -->|"mounts via claimName"| pvc["PVC (pgdata-pvc — Namespaced)"]
    pvc <-->|"1-to-1 Bound"| pv["PV (pvc-94a2... — Cluster-Scoped)"]
    sc["StorageClass (fast-nvme)"] -->|"Dynamic Provisioning"| csiCtrl["CSI Controller Plugin (Creates Disk & VolumeAttachment)"]
    csiCtrl -->|"Creates"| pv
    csiCtrl -->|"Calls Storage API"| san["External Storage (VMware vSphere / SAN / Ceph / EBS)"]
    csiNode["CSI Node Plugin (DaemonSet on knode-03)"] -->|"Formats & Bind-Mounts Disk"| pod
```

*Plain-text explanation*: Notice the split inside **CSI**: the **Controller Plugin** runs cluster-wide tasks (create/delete disks on the storage backend, attach/detach disks to nodes), while the **Node Plugin** runs as a DaemonSet on every worker node (`knode-02..06`) to format and mount the disk into the Pod's Linux directory.

---

## 2. Why Do We Use It?

### Container Writable Layer vs. Pod Volumes vs. Persistent Storage

```
1. CONTAINER WRITABLE LAYER (OverlayFS upperdir):
   App writes to /tmp/file ──> Container crashes/restarts ──> ❌ GONE!

2. POD VOLUME (emptyDir):
   App writes to /cache    ──> Container restarts inside SAME Pod ──> ✅ Survives container crash!
                           ──> Pod deleted or moved to new node   ──> ❌ GONE!

3. PERSISTENT VOLUME (PV + PVC via CSI):
   App writes to /var/lib/postgresql/data ──> Saved on SAN / VMDK / Ceph
   Pod deleted & rescheduled to knode-05  ──> Disk detaches from old node, attaches to knode-05 ──> ✅ DATA INTACT!
```

### Key Benefits
1. **Data Survives Pod & Node Loss**: Databases keep all tables and WAL (Write-Ahead Log) files across upgrades and crashes.
2. **Self-Service Dynamic Provisioning**: Developers request storage in YAML; the CSI driver creates the underlying disk automatically in seconds.
3. **Storage Portability**: App manifests only name a `StorageClass` (`fast-nvme`); moving from VMware ESXi to Ceph or AWS EBS does not require rewriting app code.

### When to Use What (and When to Avoid `hostPath`)
* **PV / PVC**: Databases (`store-pg`), NATS JetStream, MinIO, ClickHouse, any data that must survive Pod deletion.
* **`emptyDir`**: Scratch work folders, unzipping temporary files, sharing generated files between a Native Sidecar and main container, or fast RAM cache (`medium: Memory`).
* **`ConfigMap` / `Secret` volumes**: Injecting `.yaml`/`.conf` settings or TLS keys.
* **Avoid `hostPath` in normal apps!** `hostPath` mounts a raw folder from the worker node (`knode-02`) directly into the container. Why is it dangerous?
  1. **Not portable**: If the Pod moves to `knode-03`, your data is stuck behind on `knode-02`.
  2. **Severe security risk**: Mounting host paths (like `/` or `/var/run/docker.sock`) lets a compromised container read host files or escape to root! Kubernetes **Pod Security Standards (`Restricted`)** explicitly forbid `hostPath`. Use it *only* for infrastructure DaemonSets (log collectors reading `/var/log/pods` read-only) or use **Local PVs** (see §3.6) when you truly need local NVMe speed.

---

## 3. How Does It Work? (Lifecycle, Modes & CSI Internals)

### 3.1 The 6-Stage End-to-End Storage Lifecycle

Every dynamic CSI volume walks through six exact stages:

```
[ 1. Provision ] ──> PVC created; CSI Controller calls SAN/cloud API to create disk + creates PV object.
        │
        ▼
[ 2. Bind ] ───────> PV Controller matches PVC (size, accessModes, storageClassName) and sets both to "Bound".
        │
        ▼
[ 3. Attach ] ─────> Scheduler picks node (e.g. knode-03). AttachDetachController creates a VolumeAttachment;
        │            CSI Controller attaches disk to knode-03 VM/host.
        ▼
[ 4. Mount ] ──────> kubelet on knode-03 tells CSI Node Plugin to Stage (format/mount globally)
        │            and Publish (bind-mount into the Pod's container directory).
        ▼
[ 5. Use ] ────────> Container reads & writes normally (with kubernetes.io/pvc-protection finalizer guarding PVC).
        │
        ▼
[ 6. Reclaim ] ────> When Pod stops & PVC is deleted: Delete policy wipes disk; Retain policy keeps PV ("Released").
```

---

### 3.2 Static vs. Dynamic Provisioning & Binding Modes

* **Static Provisioning**: Admin manually creates a disk on SAN/NFS, writes a `PersistentVolume` YAML pointing to it, and a `PVC` binds to that pre-made PV. Used for legacy shared NFS mounts.
* **Dynamic Provisioning (Modern Standard)**: Admin defines a `StorageClass`. Whenever a user creates a `PVC`, the CSI provisioner creates the disk and matching `PV` automatically.

#### `volumeBindingMode`: `Immediate` vs. `WaitForFirstConsumer`

```
Option A: volumeBindingMode: Immediate (Old Default — Risky!)
1. User creates PVC "pg-data".
2. CSI creates the disk IMMEDIATELY in Zone A / Datastore 1 before any Pod exists!
3. Later, Pod starts; kube-scheduler sees Zone A is out of CPU and tries Zone B.
4. Pod is STUCK Pending forever because the disk is stranded in Zone A!

Option B: volumeBindingMode: WaitForFirstConsumer (Recommended!)
1. User creates PVC "pg-data". PVC stays in "Pending" ("Waiting for first consumer").
2. User creates Pod (or StatefulSet) referencing "pg-data".
3. kube-scheduler picks the best node with free CPU/RAM (e.g. knode-03 in Zone B).
4. ONLY THEN does CSI provision & bind the disk on knode-03's datastore/zone!
```

---

### 3.3 Access Modes: What They Guarantee vs. What They Do NOT!

| Access Mode | Abbreviation | Meaning | Typical Backend |
| :--- | :---: | :--- | :--- |
| **`ReadWriteOnce`** | `RWO` | Read/write by **one single Node** at a time. | Block storage (VMware VMDK, EBS, Ceph RBD, Local PV) |
| **`ReadOnlyMany`** | `ROX` | Read-only by **many Nodes** simultaneously. | NFS, CephFS, shared static assets |
| **`ReadWriteMany`** | `RWX` | Read/write by **many Nodes** simultaneously. | Network filesystems (NFS, CephFS, EFS) |
| **`ReadWriteOncePod`** | `RWOP` | Read/write by **one single Pod** in the entire cluster (Beta v1.27, **GA v1.29+**). | CSI block drivers supporting single-pod lock |

> **Critical Reality Check — What AccessModes Do and Do NOT Guarantee**:
> 1. **`ReadWriteOnce` (`RWO`) restricts at the *Node* level, NOT the *Pod* level!** If you have two Pods scheduled on the *same* worker node (`knode-03`), both Pods **can** mount the same `RWO` PVC at the same time—which can corrupt a database if two writers open the same files! Use **`ReadWriteOncePod` (`RWOP`)** if you need strict single-Pod enforcement.
> 2. **AccessModes are capability labels matched during binding, not magic locks**: Writing `RWX` on a `PVC` will not magically turn a VMware VMDK or EBS disk into a shared filesystem—the CSI driver simply rejects it or stays `Pending`.

---

### 3.4 `volumeMode` (`Filesystem` vs. `Block`), Reclaim Policies & Expansion

* **`volumeMode: Filesystem` (Default)**: Kubernetes formats the disk (`ext4` or `xfs`) and mounts it as a folder (`volumeMounts[].mountPath`).
* **`volumeMode: Block`**: Exposes the raw, unformatted block device inside the container (`volumeDevices[].devicePath`, e.g., `/dev/xvda`). Used by specialized high-performance storage engines (Ceph OSDs, custom DB engines) that manage raw blocks themselves.

**Reclaim Policies (`reclaimPolicy` on `StorageClass` / `persistentVolumeReclaimPolicy` on `PV`)**:
* **`Delete`** (common default): Deleting the `PVC` automatically deletes the `PV` **and wipes the physical disk** on SAN/cloud.
* **`Retain`** (mandatory for production DBs!): Deleting the `PVC` keeps the `PV` in `Released` state and **preserves all data on disk**. Another PVC cannot automatically claim a `Released` PV until an admin inspects/clears `.spec.claimRef`. *(Note: the old `Recycle` policy is deprecated—never use it.)*

**Online Volume Expansion (`allowVolumeExpansion: true`)**:
* If the `StorageClass` sets `allowVolumeExpansion: true`, you can grow a `Filesystem` PVC live by editing `.spec.resources.requests.storage` (say `50Gi` → `100Gi`).
* CSI expands the backend disk first, then `kubelet` sees `FileSystemResizePending` and expands the Linux filesystem (`resize2fs`/`xfs_growfs`) automatically once mounted (some older CSI drivers require restarting the Pod for FS resize; modern CSI drivers support online node resize).
* **You can NEVER shrink a PVC!** Shrinking is unsupported in Kubernetes.

---

### 3.5 CSI Architecture, VolumeSnapshots & `VolumeAttributesClass`

Before **CSI** (Container Storage Interface), storage drivers were compiled directly inside Kubernetes source code ("in-tree"), which meant fixing one vendor disk bug required upgrading all of Kubernetes. Modern Kubernetes uses **out-of-tree CSI plugins** running as Pods:
* **CSI Controller Plugin** (Deployment, usually with sidecars `csi-provisioner`, `csi-attacher`, `csi-resizer`, `csi-snapshotter`): Talks to the SAN/vSphere/cloud API and creates `VolumeAttachment` objects.
* **CSI Node Plugin** (DaemonSet on every node + `csi-node-driver-registrar`): Talks to `kubelet` over a host Unix socket (`/var/lib/kubelet/plugins/...`) to run `NodeStageVolume` and `NodePublishVolume`.

**Snapshots & Restore (`VolumeSnapshot` / `VolumeSnapshotClass`)**:
* Installed as CRDs (`snapshot.storage.k8s.io/v1`) alongside your CSI driver + snapshot controller.
* Taking a `VolumeSnapshot` creates a point-in-time copy of a PVC.
* Restoring is declarative: create a *new* PVC with `spec.dataSource` pointing to `kind: VolumeSnapshot`, `apiGroup: snapshot.storage.k8s.io`, and `name: <snapshot-name>`.

**`VolumeAttributesClass` (K8s v1.29 Alpha / v1.31 Beta)**:
* Upstream Kubernetes added `VolumeAttributesClass` (`storage.k8s.io/v1beta1` in v1.31) so operators can change storage *performance parameters* (like IOPS or throughput tiers) on a live PVC by updating `spec.volumeAttributesClassName`—without migrating data to a brand-new disk (requires a CSI driver that implements `ControllerModifyVolume`).

---

### 3.6 Local Persistent Volumes & Topology-Aware Storage

* **Local Persistent Volumes (`pv.spec.local` + `nodeAffinity`)**: Unlike unsafe `hostPath`, a `local` PV explicitly binds to a specific node via `.spec.nodeAffinity` and works with `StorageClass` `volumeBindingMode: WaitForFirstConsumer` so `kube-scheduler` always schedules the Pod onto the node that physically holds that NVMe drive!
* **Topology-Aware Storage (`allowedTopologies`)**: On multi-zone or multi-rack clusters, setting `allowedTopologies` on a `StorageClass` paired with `WaitForFirstConsumer` ensures disks are provisioned in the exact same rack/zone (`topology.kubernetes.io/zone`) as the Pod.

---

### 3.7 Stuck `Terminating` PVCs & Protection Finalizers

Kubernetes automatically adds two safety finalizers:
* `kubernetes.io/pvc-protection` on **PVCs**: Stops a PVC from being deleted while **any Pod is still using it**! If you run `kubectl delete pvc pgdata`, the PVC enters `Terminating` and safely waits until the Pod stops.
* `kubernetes.io/pv-protection` on **PVs**: Stops a PV from being deleted while still `Bound` to a PVC.

> **Never blindly remove `kubernetes.io/pvc-protection` with `kubectl patch` while a Pod is still running and writing!** Removing the lock out from under a running database can wipe its disk while Postgres still has files open! Always stop/delete the consuming Pod first.

---

## 4. Decision Tree: Choosing Kubernetes Storage

```
What does your workload need to store?
│
├── Temporary scratch files, unzip space, or inter-container sharing within ONE Pod?
│   ├── Ultra-fast RAM speed needed (watch Pod memory limits!)? ──> emptyDir: { medium: Memory }
│   └── Normal node ephemeral disk? ──> emptyDir: { sizeLimit: "10Gi" }
│
└── Data MUST survive Pod deletion and node rescheduling (Persistent Storage)
    │
    ├── Do multiple Pods across DIFFERENT nodes need simultaneous READ+WRITE?
    │   ├── Yes (shared media/uploads) ──> AccessMode: ReadWriteMany (RWX) via NFS / CephFS / MinIO S3 API
    │   └── No (databases like store-pg, NATS JetStream)
    │       ├── Need strict single-Pod lock (K8s 1.29+)? ──> ReadWriteOncePod (RWOP)
    │       └── Standard block disk? ──> ReadWriteOnce (RWO)
    │
    ├── How should the PV be created?
    │   ├── CSI driver installed (VMware vSphere, Ceph, EBS)?
    │   │   └── Dynamic StorageClass + volumeBindingMode: WaitForFirstConsumer
    │   └── Fixed local NVMe drive on one specific node?
    │       └── Local PV (with nodeAffinity + WaitForFirstConsumer — NOT raw hostPath!)
    │
    └── What should happen if someone accidentally deletes the PVC?
        ├── Production database / financial records ──> reclaimPolicy: Retain
        └── Ephemeral dev/CI runner disk ──> reclaimPolicy: Delete
```

---

## 5. Tradeoff Analysis

### 5.1 Block Storage (`RWO`) vs. Shared File Storage (`RWX`) vs. Local PV

| Dimension | Block Storage (`RWO` — VMDK / SAN / Ceph RBD) | Shared File (`RWX` — NFS / CephFS) | Local NVMe PV (`local` + `nodeAffinity`) |
| :--- | :--- | :--- | :--- |
| **Performance** | High (low-latency block I/O) | Lower (network protocol & metadata lock overhead) | **Maximum** (direct local PCIe NVMe) |
| **Pod Mobility** | Detaches & reattaches to another node if node dies | Accessible from any node anytime | **Pinned to 1 node** — if node dies, Pod cannot move! |
| **Database Safety** | **Ideal** for PostgreSQL (`store-pg`), NATS | **Avoid for transactional DBs** (POSIX lock & fsync issues) | Good only if DB replicates at app level (e.g. CNPG / ClickHouse) |

### 5.2 `WaitForFirstConsumer` vs. `Immediate`

| Dimension | `WaitForFirstConsumer` (Recommended) | `Immediate` |
| :--- | :--- | :--- |
| **When PV is created** | Only after `kube-scheduler` picks a node for the Pod | Immediately when PVC is created |
| **PVC Status before Pod starts** | `Pending` (normal!) | `Bound` right away |
| **Multi-zone / topology safety** | **High** — disk is always created where Pod can actually run | **Low** — disk can strand in wrong zone/datastore |

### 5.3 `Retain` vs. `Delete` Reclaim Policy

| Dimension | `reclaimPolicy: Retain` | `reclaimPolicy: Delete` |
| :--- | :--- | :--- |
| **Accidental `kubectl delete pvc`** | Data stays safe; PV moves to `Released` | Physical disk and all data are wiped immediately |
| **Ops Cleanup** | Admin must manually archive or reclaim disk | Automatic |
| **Use Case** | Production databases (`store-pg`), MinIO, NATS | Disposable test clusters, CI caches |

---

## 6. Command Deep Dive (Daily-First Order)

> **Human-Way Rule**: Short commands, at most one pipe (`| grep`), no `&&` chains, no loops, no `$(...)`. Read-only checks before mutating commands; dangerous commands clearly warned.

### 6.1 Daily Inspection (`sc`, `pvc`, `pv`, `volumeattachments`)

| Command / Flag | What It Does | When You Use It |
| :--- | :--- | :--- |
| `k get sc` | Lists StorageClasses, provisioner, reclaim policy, binding mode, and `(default)` | Checking available storage tiers |
| `k get pvc -n mart-app` | Lists PVCs (`Pending`/`Bound`/`Terminating`), bound PV name, capacity, access modes | Daily storage status check |
| `k get pv` | Lists cluster-scoped PVs (`Available`/`Bound`/`Released`/`Failed`) and `CLAIM` | Finding orphaned `Released` PVs or checking capacity |
| `k describe pvc <pvc> -n mart-app` | Shows status, conditions (`FileSystemResizePending`), `Finalizers`, and `Events` | First step for `Pending` or stuck PVCs |
| `k get volumeattachments` | Lists active CSI disk-to-node attachments | Debugging `Multi-Attach error` when Pods fail to move nodes |
| `k get pods -n kube-system \| grep csi` | Checks CSI controller & node plugin Pods (namespace varies by driver) | Confirming CSI driver health |

**Step-by-step storage inspection**:
1. Check available StorageClasses (read-only):
   ```bash
   kubectl get sc
   ```
   *What you should see*: Name, `PROVISIONER` (e.g. `csi.vsphere.vmware.com`), `RECLAIMPOLICY`, `VOLUMEBINDINGMODE`, `ALLOWVOLUMEEXPANSION`.
2. Check PVCs in the namespace (read-only):
   ```bash
   kubectl get pvc -n mart-app
   ```
   *What you should see*: `STATUS: Bound`, `VOLUME: pvc-...`, `CAPACITY`, `ACCESS MODES` (`RWO`), `STORAGECLASS`.
3. If a PVC is `Pending`, inspect its Events (read-only):
   ```bash
   kubectl describe pvc pgdata-pvc -n mart-app | grep -A 12 Events
   ```
   *What you should see*: Either `WaitForFirstConsumer` (waiting for a Pod — normal!) or an explicit provisioner error message.

#### Advanced (optional): Mapping PVCs to PVs and Reclaim Policies in One View
The simple commands above are normally enough. When auditing a large cluster for production `Delete` risks:
```bash
kubectl get pv -o custom-columns=PV:.metadata.name,CAPACITY:.spec.capacity.storage,RECLAIM:.spec.persistentVolumeReclaimPolicy,STATUS:.status.phase,CLAIM:.spec.claimRef.name
```

---

### 6.2 Online Volume Expansion (`patch`)

Always check that the StorageClass has `ALLOWVOLUMEEXPANSION: true` before expanding!

1. Verify StorageClass allows expansion (read-only):
   ```bash
   kubectl get sc
   ```
2. Increase PVC size (remember: **never shrink** — **mutating**):
   ```bash
   kubectl patch pvc pgdata-pvc -n mart-app -p '{"spec":{"resources":{"requests":{"storage":"100Gi"}}}}'
   ```
3. Watch resize progress and check for `FileSystemResizePending`:
   ```bash
   kubectl describe pvc pgdata-pvc -n mart-app
   ```
   *What you should see*: Capacity updates from `50Gi` to `100Gi`, and Events show `VolumeResizeSuccessful` / `FileSystemResizeSuccessful`.

---

### 6.3 Snapshots & Restore (`volumesnapshots`)

1. List available snapshot classes and existing snapshots (read-only):
   ```bash
   kubectl get volumesnapshotclass
   ```
   ```bash
   kubectl get volumesnapshot -n mart-app
   ```
2. Apply a `VolumeSnapshot` manifest (`kubectl apply -f pg-snapshot.yaml`) and wait for `READYTOUSE: true`:
   ```bash
   kubectl describe volumesnapshot pgdata-snap-01 -n mart-app
   ```
3. Restore by applying a new PVC referencing `dataSource` (see §7.4).

---

## 7. Configuration Breakdown: Line by Line & Field-Level Reference

### 7.1 `StorageClass` (`fast-nvme.yaml`)

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-nvme
  annotations:
    storageclass.kubernetes.io/is-default-class: "false"
provisioner: csi.vsphere.vmware.com                       # CSI driver handling dynamic disk creation
reclaimPolicy: Retain                                      # Keep physical disk safe if PVC is accidentally deleted
allowVolumeExpansion: true                                 # Permit live PVC storage growth
volumeBindingMode: WaitForFirstConsumer                    # Wait until kube-scheduler chooses a Pod's node
mountOptions:
- noatime                                                  # Optional Linux mount flag (reduces unnecessary metadata writes)
parameters:
  storagepolicyname: "NVMe-Production-Policy"              # Driver-specific parameter (vSphere policy / pool / fsType)
```

### 7.2 `PersistentVolumeClaim` (`pgdata-pvc.yaml`)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pgdata-pvc
  namespace: mart-app                                      # Namespaced: only Pods in mart-app can mount this PVC
spec:
  accessModes:
  - ReadWriteOnce                                          # Single-node R/W (or ReadWriteOncePod on K8s v1.29+)
  volumeMode: Filesystem                                   # Formatted filesystem (default) vs raw "Block"
  storageClassName: fast-nvme                              # Matches StorageClass name above
  resources:
    requests:
      storage: 50Gi                                        # Requested disk size
```

### 7.3 `Pod` Using PVC + `emptyDir` (`pod-storage.yaml`)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: storage-demo
  namespace: mart-app
spec:
  containers:
  - name: postgres
    image: postgres:16-alpine
    volumeMounts:
    - name: db-data                                        # Matches spec.volumes[0].name
      mountPath: /var/lib/postgresql/data                  # Folder inside container
    - name: shm-ram                                        # Fast RAM-backed shared memory scratch space
      mountPath: /dev/shm
  volumes:
  - name: db-data
    persistentVolumeClaim:
      claimName: pgdata-pvc                                # Points to PVC in mart-app
  - name: shm-ram
    emptyDir:
      medium: Memory                                       # Uses tmpfs (RAM! Counts against container memory limit!)
      sizeLimit: 1Gi
```

### 7.4 `VolumeSnapshot` & Restoring a PVC (`snapshot-restore.yaml`)

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: pgdata-snap-01
  namespace: mart-app
spec:
  volumeSnapshotClassName: csi-snapclass
  source:
    persistentVolumeClaimName: pgdata-pvc
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pgdata-restored
  namespace: mart-app
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: fast-nvme
  dataSource:                                              # Clones snapshot into a brand-new PVC!
    name: pgdata-snap-01
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
  resources:
    requests:
      storage: 50Gi                                        # Must be >= snapshot restoreSize
```

### 7.5 Field-Level Reference Blocks

#### 1. `StorageClass.volumeBindingMode`
* **FIELD**: `.volumeBindingMode` (on `StorageClass`, `storage.k8s.io/v1`)
* **TYPE**: `string` (enum)
* **MEANING**: Controls whether dynamic provisioning and PV-to-PVC binding happen immediately upon PVC creation or wait until a Pod using the PVC is scheduled.
* **EXPECTED VALUES**: `"Immediate"` (API default if omitted) or `"WaitForFirstConsumer"`. Immutable after creation!
* **EXAMPLE**: `volumeBindingMode: WaitForFirstConsumer`
* **WHY IT EXISTS**: Prevents provisioning a disk in an incompatible zone/node before the scheduler knows where the Pod can fit.
* **OPERATIONAL USE**: Always use `WaitForFirstConsumer` for zone-aware cloud disks, local PVs, and multi-datastore hypervisors.
* **OUTPUT INTERPRETATION**: With `WaitForFirstConsumer`, seeing a brand-new unused PVC sit in `Pending` with event `waiting for first consumer to be created before binding` is **normal and healthy**.
* **TROUBLESHOOTING**: If Pods fail scheduling with `node(s) had volume node affinity conflict`, check whether an older `Immediate` StorageClass created the PV in the wrong zone.
* **RELATED FIELDS**: `.allowedTopologies`, `PersistentVolume.spec.nodeAffinity`.

#### 2. `PersistentVolumeClaim.spec.accessModes`
* **FIELD**: `.spec.accessModes` (on `PVC` and `PV`, `apiVersion: v1`)
* **TYPE**: `array` of `string`
* **MEANING**: Declares how the volume may be mounted across nodes or Pods.
* **EXPECTED VALUES**: `"ReadWriteOnce"` (`RWO`), `"ReadOnlyMany"` (`ROX`), `"ReadWriteMany"` (`RWX`), `"ReadWriteOncePod"` (`RWOP`, GA v1.29+). Required field.
* **EXAMPLE**:
  ```yaml
  accessModes:
  - ReadWriteOnce
  ```
* **WHY IT EXISTS**: Ensures Kubernetes only attaches block disks to single nodes while allowing shared filesystems (`NFS`/`CephFS`) to mount across many nodes.
* **OPERATIONAL USE**: Picking `RWO`/`RWOP` for single-writer databases and `RWX` only when multiple Pods on different nodes genuinely share a directory.
* **OUTPUT INTERPRETATION**: `kubectl get pvc` abbreviates this column as `RWO`, `ROX`, `RWX`, or `RWOP`.
* **TROUBLESHOOTING**: Remember `RWO` allows two Pods *on the same node* to mount the same volume! Switch to `RWOP` (if supported by your CSI driver) or a `StatefulSet` to prevent double-mounting. Also requesting `RWX` on a block-only CSI driver leaves the PVC stuck in `Pending`.
* **RELATED FIELDS**: `.spec.volumeMode`, `.spec.storageClassName`.

#### 3. `StorageClass.reclaimPolicy` & `PV.spec.persistentVolumeReclaimPolicy`
* **FIELD**: `StorageClass.reclaimPolicy` / `PersistentVolume.spec.persistentVolumeReclaimPolicy`
* **TYPE**: `string` (enum)
* **MEANING**: Determines what happens to the PV and underlying physical disk when the bound PVC is deleted.
* **EXPECTED VALUES**: `"Delete"` (default on `StorageClass` if omitted) or `"Retain"`. (`"Recycle"` is deprecated.)
* **EXAMPLE**: `reclaimPolicy: Retain`
* **WHY IT EXISTS**: Protects critical data from accidental `kubectl delete pvc` or namespace deletion, while letting temporary storage auto-cleanup.
* **OPERATIONAL USE**: Always audit `kubectl get pv` to confirm every production database PV (`store-pg`) shows `Retain`—you can even patch an existing PV from `Delete` to `Retain` live!
* **OUTPUT INTERPRETATION**: When a `Retain` PVC is deleted, `kubectl get pv` shows `STATUS: Released`. The data is safe, and the PV cannot auto-bind again until `.spec.claimRef` is cleared by an admin.
* **TROUBLESHOOTING**: If you see many `Released` PVs piling up, check whether they contain old data you still need before archiving and deleting the backend disks.
* **RELATED FIELDS**: `PersistentVolume.status.phase`, `PersistentVolume.spec.claimRef`.

#### 4. `StorageClass.allowVolumeExpansion`
* **FIELD**: `.allowVolumeExpansion` (on `StorageClass`, `storage.k8s.io/v1`)
* **TYPE**: `boolean`
* **MEANING**: Enables or blocks growing a bound PVC by increasing `.spec.resources.requests.storage`.
* **EXPECTED VALUES**: `true` or `false` (defaults to `false` if omitted).
* **EXAMPLE**: `allowVolumeExpansion: true`
* **WHY IT EXISTS**: Lets operators resize growing database disks without downtime or data migration.
* **OPERATIONAL USE**: Enabling on `StorageClass`es used by PostgreSQL, MinIO, NATS, and ClickHouse.
* **OUTPUT INTERPRETATION**: If `kubectl patch pvc` fails with `only dynamically provisioned pvc can be resized and the storageclass that provisions the pvc must support resize`, `allowVolumeExpansion` is `false` or missing on the StorageClass.
* **TROUBLESHOOTING**: If PVC capacity stays at the old size with condition `FileSystemResizePending`, the backend disk grew, and `kubelet` needs a running Pod mounting the volume (or a Pod restart for offline-only CSI drivers) to grow the filesystem.
* **RELATED FIELDS**: `PVC.spec.resources.requests.storage`, `PVC.status.conditions`.

#### 5. `PersistentVolumeClaim.spec.volumeMode`
* **FIELD**: `.spec.volumeMode` (on `PVC` and `PV`)
* **TYPE**: `string` (enum)
* **MEANING**: Selects whether the storage is formatted and mounted as a Linux directory (`Filesystem`) or exposed as a raw block device (`Block`).
* **EXPECTED VALUES**: `"Filesystem"` (default) or `"Block"`. Immutable once bound.
* **EXAMPLE**: `volumeMode: Filesystem`
* **WHY IT EXISTS**: Most apps expect POSIX files (`/var/lib/postgresql/data`), while Ceph/virtualized workloads sometimes need raw block I/O.
* **OPERATIONAL USE**: Matching `volumeMode` with Pod usage (`volumeMounts` requires `Filesystem`; `volumeDevices` requires `Block`).
* **OUTPUT INTERPRETATION**: Mismatching `Block` PVC with `volumeMounts` (instead of `volumeDevices`) fails Pod admission immediately.
* **TROUBLESHOOTING**: Check `kubectl get pvc -o yaml` if a Pod rejects `volumeMounts` with `must use volumeDevices for block volume`.
* **RELATED FIELDS**: `Pod.spec.containers[*].volumeMounts`, `Pod.spec.containers[*].volumeDevices`.

#### 6. `Pod.spec.volumes[*].emptyDir` vs. `.hostPath`
* **FIELD**: `.spec.volumes[*].emptyDir` (`medium`, `sizeLimit`) and `.hostPath` (`path`, `type`)
* **TYPE**: `object`
* **MEANING**: `emptyDir` creates a temporary Pod-scoped directory on the node (or tmpfs RAM when `medium: Memory`). `hostPath` exposes an existing file or directory directly from the host node's filesystem.
* **EXPECTED VALUES**: `emptyDir.medium`: `""` (node disk, default) or `"Memory"`. `hostPath.type`: `"Directory"`, `"DirectoryOrCreate"`, `"File"`, etc.
* **EXAMPLE**:
  ```yaml
  - name: tmp-cache
    emptyDir:
      sizeLimit: 2Gi
  ```
* **WHY IT EXISTS**: `emptyDir` supports temporary Pod-lifetime scratch data and multi-container file sharing. `hostPath` exists for node-level system DaemonSets (like CNI or log agents).
* **OPERATIONAL USE**: Use `emptyDir` with `sizeLimit` so runaway temp writes trigger Pod eviction instead of filling the whole node disk.
* **OUTPUT INTERPRETATION**: If a Pod exceeds `emptyDir.sizeLimit`, `kubelet` evicts the Pod (`Evicted`, reason `Evicted`). With `medium: Memory`, writes count against the container's `resources.limits.memory` and can trigger `OOMKilled`!
* **TROUBLESHOOTING**: Never use `hostPath` for stateful apps—Pods lose data when rescheduled and fail `Restricted` Pod Security admission.
* **RELATED FIELDS**: `Pod.spec.containers[*].volumeMounts`, `PersistentVolume.spec.local`.

---

## 8. What Can You Change? (Customization & Blast Radius)

| Setting | Where to Change | Default | Blast Radius / Risk |
| :--- | :--- | :--- | :--- |
| **PVC Requested Size (Grow only)** | `PVC.spec.resources.requests.storage` | None | **Low**: Online expansion (cannot shrink!). |
| **`StorageClass` `reclaimPolicy`** | `StorageClass.reclaimPolicy` (only affects *new* PVs) or `PV.spec.persistentVolumeReclaimPolicy` (existing PVs!) | `Delete` | **High**: Editing `StorageClass` does NOT change already-created PVs! Patch existing PVs directly to `Retain` for safety. |
| **`volumeBindingMode`** | `StorageClass.volumeBindingMode` | `Immediate` | **High**: Immutable! Must delete and recreate `StorageClass` (existing PVs stay intact). |
| **`allowVolumeExpansion`** | `StorageClass.allowVolumeExpansion` | `false` | **Low**: Safe to toggle to `true` on an existing `StorageClass`. |
| **`mountOptions`** | `StorageClass.mountOptions` | Driver default | **Medium**: Only affects new PVs; wrong mount options prevent Pods from starting (`MountVolume.MountDevice failed`). |

---

## 9. Troubleshooting Common Problems

### Diagnostic Workflow
1. **Check PVC Status & Events**: `kubectl get pvc -n <ns>` → `kubectl describe pvc <name> -n <ns>`.
2. **Check Pod Events & `VolumeAttachment`s**: `kubectl describe pod <pod> -n <ns>` → `kubectl get volumeattachments`.
3. **Check CSI Controller & Node Plugin Logs**: `kubectl logs -n kube-system <csi-pod> -c <container>`.
4. **Check Node Disk / Kernel (`lsblk`, `dmesg`)**: Only after CSI/Kubernetes layer points to a node mount failure.

---

### Scenario 1: PVC Stuck in `Pending`
* **Symptom**: `kubectl get pvc -n mart-app` shows `STATUS: Pending`.
* **Diagnosis Steps**:
  1. Run `kubectl describe pvc <pvc-name> -n mart-app`.
  2. Read `Events`:
     * **Case A**: `Waiting for first consumer to be created before binding` → **Normal!** `WaitForFirstConsumer` is waiting for a Pod. Start the Pod/Deployment, or inspect why the Pod itself is `Pending` (e.g., `FailedScheduling` due to insufficient CPU).
     * **Case B**: `storageclass.storage.k8s.io "fast-ssd" not found` → Typo in `storageClassName`. Check `kubectl get sc`.
     * **Case C**: No events or `ProvisioningFailed` → Check CSI controller Pod logs (`kubectl get pods -A | grep csi`).

### Scenario 2: `Multi-Attach error for volume` (Pod Stuck in `ContainerCreating`)
* **Symptom**: Old node `knode-02` crashed or network-partitioned. Deployment started a replacement Pod on `knode-04`, which hangs in `ContainerCreating`. `kubectl describe pod` shows:
  `Multi-Attach error for volume "pvc-123": Volume is already exclusively attached to one node and can't be attached to another`.
* **Hypothesis**: The `RWO` disk is still attached to the dead/terminating Pod on `knode-02`, so CSI refuses to attach it to `knode-04`.
* **Step-by-Step Verification & Fix**:
  1. Check `VolumeAttachment` objects (read-only):
     ```bash
     kubectl get volumeattachments | grep pvc-123
     ```
  2. Check if the old Pod on `knode-02` is stuck in `Terminating` (read-only):
     ```bash
     kubectl get pods -n mart-app -o wide
     ```
  3. **Verify `knode-02` is truly dead or the process has stopped**, because force-deleting a Pod while its process is still alive and writing to the disk can cause split-brain corruption! Once confirmed dead/stopped:
     ```bash
     kubectl delete pod <old-terminating-pod> -n mart-app --force --grace-period=0
     ```
  4. Once the old Pod and `VolumeAttachment` clear, `AttachDetachController` attaches the disk to `knode-04` and the new Pod starts.

### Scenario 3: PVC Stuck in `Terminating` Forever
* **Symptom**: You ran `kubectl delete pvc old-data -n mart-app`, and it stays in `Terminating` for hours.
* **Hypothesis**: `kubernetes.io/pvc-protection` finalizer is blocking deletion because a Pod (even a `Completed` Job Pod or `Terminating` Pod) still references `old-data`!
* **Step-by-Step Verification & Fix**:
  1. Inspect the PVC finalizers and events (read-only):
     ```bash
     kubectl describe pvc old-data -n mart-app
     ```
  2. Find every Pod in `mart-app` still referencing `old-data` (read-only):
     ```bash
     kubectl get pods -n mart-app -o yaml | grep -B 2 -A 5 old-data
     ```
  3. Delete that consuming Pod first (for example an old finished Job Pod):
     ```bash
     kubectl delete pod <consuming-pod> -n mart-app
     ```
  4. Immediately after the Pod disappears, the PVC Protection Controller clears `kubernetes.io/pvc-protection` and the PVC finishes deleting cleanly! *(Only patch out finalizers manually as an absolute last resort when no Pod exists anywhere and you understand the risk.)*

### Scenario 4: Disk Expanded in PVC, But Container Still Sees Old Size
* **Symptom**: You patched `pgdata-pvc` from `50Gi` to `100Gi`, yet `df -h /var/lib/postgresql/data` inside `store-pg` still shows `50G`.
* **Hypothesis**: Either `kubelet` hasn't finished `FileSystemResizePending`, or the hypervisor/OS kernel hasn't noticed the new block size yet.
* **Step-by-Step Verification & Fix**:
  1. Check PVC conditions (read-only):
     ```bash
     kubectl describe pvc pgdata-pvc -n mart-app
     ```
     Look for `Conditions: FileSystemResizePending`.
  2. If the CSI driver only supports offline filesystem resize, trigger a graceful rolling restart of the Pod so `kubelet` runs `NodeExpandVolume` during remount.
  3. On bare-metal/VMware nodes where the Linux kernel didn't re-read block size, inspect block devices on that worker node (read-only):
     ```bash
     lsblk
     ```
     If needed, find the SCSI host number with `ls /sys/class/scsi_host/` and rescan that specific host (for example `host0` or `host2`):
     ```bash
     echo "- - -" | sudo tee /sys/class/scsi_host/host0/scan
     ```

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) | Command to Run |
| :--- | :--- | :--- |
| PVC `Pending` (`Waiting for first consumer`) | Normal! Start the Pod (or check why Pod is `Pending`) | `kubectl get pods -n <ns>` |
| PVC `Pending` (`storageclass not found`) | Typo in `storageClassName` | `kubectl get sc` |
| `Multi-Attach error` in Pod Events | `RWO` disk still attached to old/dead node | `kubectl get volumeattachments` |
| PVC stuck `Terminating` | A Pod still mounts it (`pvc-protection` finalizer) | `kubectl get pods -n <ns> -o yaml \| grep <pvc>` |
| `No space left on device` in app logs | PVC capacity full (`df -h` inside Pod) | `kubectl patch pvc ...` (if `allowVolumeExpansion: true`) |
| `FileSystemResizePending` | CSI resized disk; needs Pod mount/restart for FS resize | `kubectl describe pvc <pvc> -n <ns>` |

---

## 10. Key Callouts & Exam Alerts

### ⚠️ Exam Alert (CKA / CKAD)
* **PVs are Cluster-Scoped; PVCs are Namespaced**: Never put `namespace:` on a `PersistentVolume` manifest, and always match the Pod's namespace on its `PersistentVolumeClaim`.
* **Volumes Cannot Be Shrunk**: Kubernetes allows growing a PVC (`10Gi` → `20Gi`) when `allowVolumeExpansion: true`, never shrinking (`20Gi` → `10Gi`).
* **Local PV vs. `hostPath`**: Exam questions asking for persistent node-local storage with `WaitForFirstConsumer` want a **`local`** PV with `nodeAffinity`, not `hostPath`.

### 🧠 Retrieval Practice
1. Walk through the 6 stages of a volume lifecycle from PVC creation to deletion.
2. Why does `ReadWriteOnce` (`RWO`) *not* stop two Pods on the **same** worker node from mounting the same volume, and which access mode fixes that?
3. Why should `StorageClass` use `volumeBindingMode: WaitForFirstConsumer` instead of `Immediate`?
4. What is the difference between `reclaimPolicy: Retain` and `reclaimPolicy: Delete` when a PVC is deleted?

### ⚡ Common Mistake
* **Assuming editing `StorageClass.reclaimPolicy` to `Retain` protects already-running PVCs**: Changing a `StorageClass` only affects *future* PVs! Existing PVs created earlier keep their own `.spec.persistentVolumeReclaimPolicy: Delete` until you patch each `PV` directly!

### 📋 Key Concept
* **Storage Abstraction Decouples App Requirements from Hardware**: Developers declare *what they need* (`50Gi`, `ReadWriteOnce`, `fast-nvme`) via a PVC. The StorageClass + CSI driver handle *how it is built* (VMware VMDK, Ceph RBD, SAN LUN, or AWS EBS).

### 💡 Pro Tip
* For critical databases like `store-pg` (CloudNativePG), always run on `RWO` block storage (`NVMe`/`SSD`) with `reclaimPolicy: Retain`—**never** put Postgres data directories on shared NFS (`RWX`), where network latency and POSIX locking quirks degrade performance and risk corruption.

### 🔬 Hands-On Exercise
Run these safe inspections on your lab cluster (`mart-lab`):
1. List all StorageClasses and check which one is `(default)`, its binding mode, and whether `ALLOWVOLUMEEXPANSION` is `true`:
   ```bash
   kubectl get sc
   ```
2. List all PVs and verify `RECLAIM POLICY` on database volumes:
   ```bash
   kubectl get pv
   ```
3. List PVCs in `mart-app` (or `default`):
   ```bash
   kubectl get pvc -n mart-app
   ```
4. Inspect `VolumeAttachment`s across the cluster:
   ```bash
   kubectl get volumeattachments
   ```
5. Check live schema documentation for `ReadWriteOncePod` and `volumeBindingMode`:
   ```bash
   kubectl explain storageclass.volumeBindingMode
   ```

---

## 11. Cheat Sheet

| Action | Human-Way Command |
| :--- | :--- |
| List StorageClasses | `kubectl get sc` |
| List all PVs (cluster-scoped) | `kubectl get pv` |
| List PVCs in a namespace | `kubectl get pvc -n <ns>` |
| Inspect PVC binding events & finalizers | `kubectl describe pvc <pvc> -n <ns>` |
| Inspect active disk-to-node attachments | `kubectl get volumeattachments` |
| Expand PVC size online (grow only) | `kubectl patch pvc <pvc> -n <ns> -p '{"spec":{"resources":{"requests":{"storage":"100Gi"}}}}'` |
| Protect an existing PV with `Retain` | `kubectl patch pv <pv> -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'` |
| List VolumeSnapshots | `kubectl get volumesnapshot -n <ns>` |
| Force delete dead-node Pod holding `RWO` disk | `kubectl delete pod <pod> -n <ns> --force --grace-period=0` *(verify node/process dead first!)* |

---

## 12. Assessment & Practice Exercises

### A. Knowledge Check
1. Explain why `hostPath` is unsuitable and dangerous for production application data compared to CSI-backed PVCs or `local` PVs.
2. What is the difference between the **CSI Controller Plugin** and the **CSI Node Plugin**?
3. Why does Kubernetes add the `kubernetes.io/pvc-protection` finalizer to PVCs automatically, and what happens if you run `kubectl delete pvc` while a Pod is still running?

### B. Command Practice (Predict Output First!)
1. You create a new `PVC` referencing `storageClassName: fast-nvme` (`volumeBindingMode: WaitForFirstConsumer`), and no Pod exists yet. What will `kubectl get pvc` show in the `STATUS` column?
2. You run `kubectl get pv` after deleting a `PVC` whose `PV` had `reclaimPolicy: Retain`. What will the `STATUS` column show for that `PV`, and can a brand-new `PVC` immediately bind to it?
3. You run `kubectl patch pvc pgdata-pvc -n mart-app -p '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'` on a `50Gi` PVC. What will happen?

### C. YAML / API Reading
Inspect this `StorageClass` and `PVC` pair and answer the questions below:
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: standard-block
provisioner: csi.vsphere.vmware.com
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-uploads
  namespace: mart-app
spec:
  accessModes:
  - ReadWriteMany
  storageClassName: standard-block
  resources:
    requests:
      storage: 20Gi
```
1. What happens when you deploy a 3-replica `mart-panel` Deployment mounting `shared-uploads`?
2. If you later realize you need `Retain` for existing volumes created from `standard-block`, is editing `standard-block`'s `reclaimPolicy` enough?
3. Can a Pod in namespace `mart-banking` mount `shared-uploads` directly?

### D. Troubleshooting Scenario
**Symptom**: `knode-02` suffered an unexpected power loss. A StatefulSet Pod `nats-0` is stuck in `ContainerCreating` on `knode-04`. Running `kubectl describe pod nats-0 -n nats-system` shows:
`Warning FailedAttachVolume attachdetach-controller Multi-Attach error for volume "pvc-88aa": Volume is already exclusively attached to one node and can't be attached to another`.

**Hints (Read before jumping to the solution!)**:
* *Hint 1*: Why didn't `nats-0` simply detach automatically when `knode-02` lost power?
* *Hint 2*: What two read-only commands confirm where the `RWO` volume is currently attached and which Pod holds it?
* *Hint 3*: Once you verify `knode-02` is actually offline (not just a brief API blip), what action unblocks `nats-0` on `knode-04`?

### E. Practical Challenge
1. Write a `VolumeSnapshot` YAML (`snap-store-pg`) for PVC `store-pg-1` in namespace `mart-app` using `VolumeSnapshotClass` `vsphere-snap`, and a second `PVC` YAML (`store-pg-clone`, `100Gi`, `ReadWriteOnce`, `fast-nvme`) that restores from that snapshot.
2. Write the exact human-way command to change an *existing* bound PV named `pvc-445566` from `Delete` to `Retain` safely without downtime.

### F. Competency Checklist
Before moving to Lesson 0005, confirm you can do all of these:
- [ ] Explain the difference between container writable layers, `emptyDir`, `hostPath`, and PV/PVC storage.
- [ ] Trace all 6 stages of storage lifecycle: Provision → Bind → Attach → Mount → Use → Reclaim.
- [ ] Explain `RWO`, `ROX`, `RWX`, and `RWOP`—including why `RWO` does not block two Pods on the same node.
- [ ] Explain `WaitForFirstConsumer` vs `Immediate`, `Retain` vs `Delete`, and `Filesystem` vs `Block`.
- [ ] Expand a PVC online and interpret `FileSystemResizePending`.
- [ ] Explain CSI Controller vs Node plugins, `VolumeAttachment`, and `VolumeSnapshot` restore.
- [ ] Diagnose `Pending` PVCs, `Multi-Attach error`, and `Terminating` PVCs (`pvc-protection`).

---

### Answer Key

#### Multiple-Choice & Scenario Quiz

**Question 1**: You create a `PVC` requesting `20Gi` from `StorageClass` `fast-nvme` (`volumeBindingMode: WaitForFirstConsumer`). Before any Pod starts, `kubectl get pvc` shows `Pending`. Why?
* **A)** The SAN storage pool is out of space.
* **B)** The CSI driver crashed.
* **C)** `WaitForFirstConsumer` intentionally waits until a Pod using the PVC is scheduled onto a node before creating and binding the PV.
* **D)** `ReadWriteOnce` is unsupported by `StorageClass`.
* **Correct Answer**: **C**.
  * *Why A and B are wrong*: Nothing has failed yet—CSI hasn't even been asked to provision the disk! (`kubectl describe pvc` confirms `Waiting for first consumer...`).
  * *Why D is wrong*: `RWO` is the most common mode supported by almost every block CSI driver.

**Question 2**: Five replicas of a CMS upload service need to read and write shared images simultaneously across 3 different worker nodes. Which access mode must the underlying storage support?
* **A)** `ReadWriteOnce` (`RWO`)
* **B)** `ReadWriteMany` (`RWX`)
* **C)** `ReadOnlyMany` (`ROX`)
* **D)** `ReadWriteOncePod` (`RWOP`)
* **Correct Answer**: **B**.
  * *Why A is wrong*: `RWO` only allows mounting on **one** node at a time; Pods on the other 2 nodes fail with `Multi-Attach error`.
  * *Why C is wrong*: `ROX` mounts read-only across nodes, so uploads would fail with `Read-only file system`.
  * *Why D is wrong*: `RWOP` limits access to **one single Pod** in the entire cluster.

**Question 3**: An engineer accidentally deletes a PVC for a database whose PV has `persistentVolumeReclaimPolicy: Retain`. What happens to the data?
* **A)** The PV and physical disk are wiped immediately.
* **B)** The PVC is removed, the PV transitions to `Released`, and the physical disk and data remain intact for admin recovery.
* **C)** Kubernetes recreates the PVC automatically with all data.
* **D)** The Pod stays running forever with no volume changes.
* **Correct Answer**: **B**.
  * *Why A is wrong*: Only `reclaimPolicy: Delete` wipes the underlying disk on PVC deletion.
  * *Why C is wrong*: Kubernetes never auto-recreates a deleted PVC; an admin must recover or manually clear `.spec.claimRef` to rebind.
  * *Why D is wrong*: Once the consuming Pod is deleted, the PVC finishes deleting and the PV becomes `Released`.

#### Answers to Exercises A–E
* **A1**: `hostPath` ties Pods to one specific node's local directory (data vanishes if rescheduled) and grants risky access to host filesystems (blocked by `Restricted` Pod Security). CSI PVCs work across nodes, and `local` PVs safely enforce `nodeAffinity` and `WaitForFirstConsumer`.
* **A2**: **Controller Plugin** handles cluster-wide storage API actions (Provision/Delete disk, Attach/Detach to nodes via `VolumeAttachment`, Snapshots). **Node Plugin** runs on every worker node to stage/format the block device and bind-mount it into the Pod's container path.
* **A3**: `kubernetes.io/pvc-protection` prevents deleting an actively mounted PVC out from under a running Pod. If you run `kubectl delete pvc`, the PVC enters `Terminating` and waits until every Pod referencing it is deleted.
* **B1**: `STATUS: Pending` (normal until a Pod referencing the PVC is scheduled).
* **B2**: `STATUS: Released`. No—a brand-new PVC cannot auto-bind to a `Released` PV until an admin inspects/backs up the data and manually clears `.spec.claimRef` (or provisions a new PV pointing to that disk).
* **B3**: Rejected! Kubernetes and CSI do not allow shrinking a PVC (`50Gi` → `20Gi`).
* **C1**: The PVC stays `Pending` (and Pods stay `Pending`/`ContainerCreating`) because `csi.vsphere.vmware.com` block storage only supports `RWO`/`RWOP`, **not** `ReadWriteMany` (`RWX`)!
* **C2**: **No!** `StorageClass.reclaimPolicy` only applies to newly provisioned PVs. You must also patch existing PVs (`persistentVolumeReclaimPolicy: Retain`).
* **C3**: **No!** PVCs are strictly namespaced—a Pod in `mart-banking` can only mount PVCs in `mart-banking`.
* **D (Solution)**:
  1. Because `knode-02` died suddenly without graceful shutdown, `kubelet` on `knode-02` never unmounted the disk or deleted the old `Terminating` Pod, and the hypervisor still holds the attach lock.
  2. Run `kubectl get pods -n nats-system -o wide` and `kubectl get volumeattachments | grep pvc-88aa`.
  3. Confirm `knode-02` is genuinely down/rebooting (no active writer), then run `kubectl delete pod nats-0 -n nats-system --force --grace-period=0` (only the old stuck `Terminating` Pod on `knode-02` if StatefulSet created a new one, or force-delete the stuck `Terminating` `nats-0` so it clears the `VolumeAttachment` and recreates cleanly on `knode-04`).
* **E1**:
  ```yaml
  apiVersion: snapshot.storage.k8s.io/v1
  kind: VolumeSnapshot
  metadata:
    name: snap-store-pg
    namespace: mart-app
  spec:
    volumeSnapshotClassName: vsphere-snap
    source:
      persistentVolumeClaimName: store-pg-1
  ---
  apiVersion: v1
  kind: PersistentVolumeClaim
  metadata:
    name: store-pg-clone
    namespace: mart-app
  spec:
    accessModes: [ReadWriteOnce]
    storageClassName: fast-nvme
    dataSource:
      name: snap-store-pg
      kind: VolumeSnapshot
      apiGroup: snapshot.storage.k8s.io
    resources:
      requests:
        storage: 100Gi
  ```
* **E2**:
  ```bash
  kubectl patch pv pvc-445566 -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
  ```
