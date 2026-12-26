# Lesson 0008: Storage, CSI & Persistent Volumes

---

## Before you start

In Lesson 0007 Pods came and went. That is fine for a web page. But where do the orders of the customers stay? This lesson gives your Pods a place to keep things.

**After this lesson you will be able to:**

* Say what is lost when a container restarts, when a Pod is replaced, and when a node dies.
* Ask for a disk with a few lines of YAML, and use it in a Pod.
* Explain the three words PV, PVC and StorageClass with a picture.
* Protect important data from a wrong `kubectl delete`.
* Find out why a disk request is `Pending`, or why it hangs in `Terminating`.

**Lessons to read first:** Lesson 0003 (volumes in Docker), Lesson 0004 (Pods, namespaces) and Lesson 0007 (life of a Pod, StatefulSet).

**How to split it:**

* **First sitting:** Sections 1 and 2, and 3.1, then the lab 6.1 and 6.2.
* **Second sitting:** 3.2 to 3.4, then 6.3.
* **Third sitting:** 3.5 to 3.8, then 6.4 and 6.5.
* **Fourth sitting:** Sections 7.1 to 7.3, 9, 10 and 12. Clean up (6.6) at the very end.
* **Skip on the first read:** all 🔎 blocks, and 6.7 to 6.9, which are "read along".

**For practice** you need the `kind` cluster from Lesson 0004. Section 6.1 checks it, and creates it if it is missing.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Volume** | A folder that is given to a container from outside |
| **Mount** | To make a disk or folder appear at a certain path |
| **emptyDir** | An empty folder that lives as long as the Pod |
| **PersistentVolume (PV)** | A real piece of storage that the cluster knows |
| **PersistentVolumeClaim (PVC)** | A request: "I need 10 GiB" |
| **StorageClass** | A kind of storage on offer, such as "fast" or "standard" |
| **Provision** | To create the storage |
| **Bind / Bound** | A request and a piece of storage now belong together |
| **Access mode** | The rule for who may use the storage at the same time |
| **Reclaim policy** | The rule for what happens to the data when the request is deleted |
| **CSI** | Container Storage Interface: the common language between Kubernetes and storage systems |
| **Snapshot** | A picture of a disk at one moment |
| **GiB (`Gi`)** | A unit of size. 1 GiB is a little more than 1 GB |

---

## 1. What Is It?

### The picture to keep in your head

Think of renting a car.

* You go to the counter and fill in a form: "I need a small car." This form is the **PersistentVolumeClaim (PVC)**.
* The company offers classes: small, family, sports. These are the **StorageClasses**.
* In the car park stands a real car with a number plate. This is the **PersistentVolume (PV)**.
* You drive. That is the **Pod**.

You do not need to know where the car was bought, or how the car park is organised. You fill in a form, and get a car that fits.

```
+-------------------------------------------------------------------------+
|  Pod      "I drive."                  uses the PVC by its name          |
|   │                                                                     |
|   ▼                                                                     |
|  PVC      "I need 10 GiB, class fast" the form. Lives in a namespace    |
|   │  ▲                                                                  |
|   ▼  │ bound together, one to one                                       |
|  PV       "I am disk 4711, 10 GiB"    the car. Belongs to the cluster   |
|   │                                                                     |
|   ▼                                                                     |
|  Real storage: a disk of the node, a network disk, a cloud disk         |
+-------------------------------------------------------------------------+
     StorageClass "fast" = the counter that hands out the cars by itself
```

**In words:** read from the top down. The Pod knows only the name of its form. The form is tied to one real volume. The volume points to the real disk. The StorageClass describes how new volumes are made, so that nobody must prepare them by hand.

### The definition

**Kubernetes storage** gives Pods folders whose content outlives them. A **volume** is such a folder, given to a container from outside. A **persistent** volume stays when the Pod is gone. "Persistent" means "it stays".

### Where do you meet it at Paloma?

* The database `store-pg` keeps orders and payments on persistent volumes.
* `nats` keeps messages that nobody has read yet.
* **MinIO**, a store for files, keeps uploaded documents.
* Many small services need no persistent volume at all. That is good. A Pod without data is easy to replace.

---

## 2. Why Do We Use It?

### What is lost, and when?

Everything that a container writes goes to its thin writable layer (Lesson 0003), unless you give it another place. This table is the heart of the lesson:

| Where the app writes | Container restarts | Pod is replaced | Node dies |
| :--- | :---: | :---: | :---: |
| The container's own files | ❌ lost | ❌ lost | ❌ lost |
| `emptyDir` volume | ✅ stays | ❌ lost | ❌ lost |
| Persistent volume on a disk of the node | ✅ stays | ✅ stays | ⚠️ not reachable |
| Persistent volume in a storage system or cloud | ✅ stays | ✅ stays | ✅ stays |

**In words:** go down the rows, and the data becomes safer. Look at the third row. "Persistent" does not automatically mean "safe from a dead node". It depends on where the real disk is.

And one more thing: **a persistent volume is not a backup.** If a program deletes the wrong table, the disk keeps this mistake very faithfully. Backups come in Lesson 0015.

### What you gain

1. **Data that outlives Pods.** You can update the database program and keep the data.
2. **Self-service.** A developer writes "10 GiB" in a file. Nobody has to open a ticket and wait for a disk.
3. **The same YAML in different places.** Your laptop, a company and a cloud have different disks. Often you change only the name of the class.

### When do you not need it?

* The app keeps nothing. Then use no volume.
* It needs a place for temporary work. Then use `emptyDir`.
* It needs only settings or keys. Then use a ConfigMap or a Secret (Lesson 0011).
* You can buy the database as a service. For a small team, this is often the wiser choice.

---

## 3. How Does It Work?

### 3.1 `emptyDir`: a desk for the day

An **`emptyDir`** is an empty folder that is created together with the Pod. All containers of the Pod can use it. When the Pod goes, the folder goes too.

Each container decides where the folder appears. The app may see it as `/var/log/shop`, and its helper as `/input`. It is still one and the same folder.

It is like a desk in a shared office. You may use it all day, even if you fall asleep for a moment. In the evening it is cleared.

Good for: unpacking a file, a cache, or sharing files between an app and its sidecar. Give it a limit (`sizeLimit`), so that a mistake in one app does not fill the disk of the whole node.

👉 **Now try 6.1 and 6.2.** You write to three places, and see which one forgets first.

### 3.2 From a form to a disk

You create a **PVC**. What happens?

```
1. Provision   The storage system makes a disk. Kubernetes notes it down as a PV.
2. Bind        PVC and PV now belong together. Both say "Bound".
3. Attach      The disk is connected to the node of the Pod.
4. Mount       It appears as a folder in the container.
5. Use         The app reads and writes.
6. Reclaim     Somebody deletes the PVC. Now a rule decides: delete the disk, or keep it?
```

**In words:** steps 1 and 2 are about the form and the car. Steps 3 and 4 bring the car to the driver. Step 6 is the return. Each step can fail, and each failure looks different. This is useful: if you know at which step you are, you know where to look.

| It hangs at | You see |
| :--- | :--- |
| 1 or 2 | The PVC is `Pending` |
| 3 or 4 | The PVC is `Bound`, but the Pod stays in `ContainerCreating` |
| 6 | The PVC stays in `Terminating` |

The work in steps 1, 3 and 4 is done by a **CSI driver**. That is a plug-in from the maker of the storage. It works like the driver of a printer: Kubernetes says "print", and the driver knows the machine.

### 3.3 `Pending` can be healthy

You create a PVC, look at it, and see `Pending`. Many people begin to search for a mistake now. Often there is none.

The question is *when* the disk is made. The StorageClass decides it, with the field `volumeBindingMode`:

* **`Immediate`**: at once, before anybody knows where the Pod will run.
* **`WaitForFirstConsumer`**: only when the first Pod wants to use it.

The second one is usually better. Imagine that the disk is made in building A, but only building B has a free node. A disk in the wrong building is useless. So Kubernetes first finds a node for the Pod, and then makes the disk there.

The price is this small confusion: a PVC without a Pod waits. The event says `waiting for first consumer to be created before binding`. Read it as "I am ready. Bring me a Pod."

### 3.4 Names and namespaces

* A **PVC** lives in a namespace. Only Pods of the same namespace can use it.
* A **PV** belongs to the whole cluster. It has no namespace.
* One PVC and one PV belong together, always one to one.

👉 **Now try 6.3.** You ask for a disk, wait, and use it.

### 3.5 Who may use it at the same time?

| Access mode | Short | In plain words | Typical storage |
| :--- | :---: | :--- | :--- |
| `ReadWriteOnce` | RWO | One **node** may read and write | Normal disks |
| `ReadOnlyMany` | ROX | Many nodes may read | Shared folders with data that nobody changes, such as a map or a price list |
| `ReadWriteMany` | RWX | Many nodes may read and write | Network folders, such as NFS |
| `ReadWriteOncePod` | RWOP | One single **Pod** may read and write | Modern disk drivers (v1.29 and newer) |

Two surprises wait here.

**Surprise 1: "Once" means one node, not one Pod.** Two Pods on the *same* node may both use an RWO volume. If two databases write into the same files, the files are destroyed. If you need "only one Pod", use RWOP.

**Surprise 2: a wish is not magic.** If you write RWX, a normal disk does not become a shared folder. The driver refuses, and the PVC stays `Pending`.

For databases use RWO or RWOP. For files that many Pods share, use a network folder. Often better still is a file store such as MinIO, which the apps call over HTTP.

### 3.6 What happens to the data at the end?

Someone deletes the PVC. Now the **reclaim policy** decides:

* **`Delete`**: the PV and the real disk are deleted too. This is the usual default. It is tidy, and it is dangerous.
* **`Retain`**: the PV stays, with the status `Released`. The data is still there. A person must decide what to do with it.

For anything that you would miss, choose `Retain`.

Where is the policy written? Each PV carries its *own* copy, taken from the StorageClass at birth. So for a disk that already exists, look at the PV, and change it there. The class matters only for new disks.

A PV with the status `Released` does not serve a new PVC by itself. It still has the name of the old one on it. This protects the old data from strangers.

👉 **Now try 6.4.** You delete a claim "by mistake", and get the data back.

### 3.7 Why a PVC hangs in `Terminating`

You delete a PVC while a Pod still uses it. Kubernetes does not pull the disk away from a running program. It waits. The PVC shows `Terminating`, until no Pod uses it any more.

The mechanism is a **finalizer** (Lesson 0005): a note on the object, `kubernetes.io/pvc-protection`. Find the Pod, stop it, and the PVC disappears by itself. **Do not remove the note by hand.** It protects your data. A similar note protects a PV that is still bound.

👉 **Now try 6.5.**

### 3.8 A disk that grows

A database grows. If the StorageClass allows it (`allowVolumeExpansion: true`), you change the number in the PVC from `50Gi` to `100Gi`. The driver makes the disk bigger, and then the file system on it.

* **Growing is possible. Shrinking is not.** So start small, and grow.
* Usually it works while the Pod runs. Some drivers need a restart of the Pod.

### 3.9 `hostPath`: the shortcut to avoid

A **`hostPath`** volume shows a folder of the node inside the container. It works at once, and so it is tempting. There are two problems:

1. **The data does not travel.** If the Pod moves to another node, it finds another folder there, or none.
2. **It is a hole in the wall.** A container that can see the files of the node may be able to take over the node. Strict clusters forbid it (Lesson 0011).

It is meant for programs that look after the node itself, such as an agent that reads its logs.

---

### 🔎 Going deeper (optional, skip on first read): made by hand, or made on demand

* **Static provisioning**: an administrator prepares a disk or an NFS folder, and writes the PV by hand. A PVC that fits is then bound to it. This is still used for old shared folders.
* **Dynamic provisioning**: the administrator writes one StorageClass. For each PVC, the driver makes the disk and the PV. This is the normal way today.

What if a PVC names no class? Then it gets the default class of the cluster. In `kubectl get storageclass` you recognize it by the word `(default)` behind its name. If no class is the default, such a PVC waits for a disk that somebody made by hand.

When Kubernetes looks for a PV that fits, it compares size, access modes and class.

### 🔎 Going deeper (optional, skip on first read): the two halves of a CSI driver

```mermaid
flowchart LR
    pod["Pod store-pg-1"] -->|"uses"| pvc["PVC pgdata-pvc"]
    pvc <-->|"bound one to one"| pv["PV pvc-94a2..."]
    sc["StorageClass fast-nvme"] -->|"tells how"| ctrl["CSI controller plug-in"]
    ctrl -->|"creates"| pv
    ctrl -->|"calls the storage system"| san["vSphere, Ceph, cloud disk"]
    node["CSI node plug-in on each node"] -->|"formats and mounts"| pod
```

**In words:** the driver has two parts. The **controller plug-in** works for the whole cluster. It creates and deletes disks, and connects them to nodes. The **node plug-in** runs on every node as a DaemonSet. It formats the disk and mounts it into the Pod.

Earlier, the code for all storage systems was inside Kubernetes ("in-tree"). To repair a mistake for one vendor, everybody needed a new Kubernetes. A mistake in this code could even disturb the control plane itself. With CSI, each driver is a separate program with its own release dates.

* The controller part usually has small helpers beside it: `csi-provisioner`, `csi-attacher`, `csi-resizer`, `csi-snapshotter`.
* For each connection between a disk and a node there is an object named `VolumeAttachment`. The attach/detach controller creates it.
* The node part introduces itself to the kubelet through `csi-node-driver-registrar`. Then the kubelet calls it through a socket under `/var/lib/kubelet/plugins/`. First comes `NodeStageVolume` (format, and mount once for the node), then `NodePublishVolume` (show it in the Pod).

### 🔎 Going deeper (optional, skip on first read): what the disk itself can do

* **HDD and SSD.** An **HDD** (hard disk drive) has spinning plates and a moving arm. It is cheap for large amounts, but each jump to another place takes milliseconds. An **SSD** (solid state drive) has no moving parts, and is many times quicker for small, scattered reads. Databases want an SSD. Old backups are fine on an HDD.
* **RAID** (redundant array of independent disks) joins several disks into one. Some forms spread the data to be faster. Others keep copies, so that one disk may die without loss. RAID protects against a dead disk only. If you delete a file, it is deleted on all copies.

### 🔎 Going deeper (optional, skip on first read): file system or raw disk

* `volumeMode: Filesystem` (default): Kubernetes formats the disk, for example with `ext4` or `xfs`, and shows it as a folder. You use `volumeMounts` and `mountPath`.
* `volumeMode: Block`: the container gets the raw disk as a device, such as `/dev/xvda`. You use `volumeDevices` and `devicePath`. Only special programs want this, for example storage systems such as Ceph.

### 🔎 Going deeper (optional, skip on first read): snapshots and performance classes

**Snapshots.** If the driver supports it, you can take a picture of a volume. Three kinds of objects are added to the cluster as CRDs (Lesson 0005): `VolumeSnapshotClass`, `VolumeSnapshot` and `VolumeSnapshotContent`. To restore, you create a *new* PVC, and name the snapshot under `dataSource`. The old volume is not touched.

A snapshot usually lives in the same storage system as the disk. If this system burns, both are gone. So it does not replace a backup in another place. For a database, also read what its makers say about consistent snapshots.

**`VolumeAttributesClass`.** With it you can change the *speed* of a disk that is in use, without moving the data. It was alpha in v1.29 and beta in v1.31, and it became stable in v1.34. The driver must support it (`ControllerModifyVolume`).

### 🔎 Going deeper (optional, skip on first read): local disks and places

* A **local persistent volume** (`pv.spec.local`) is a disk inside one node. It is very quick. Unlike `hostPath`, the PV says in `nodeAffinity` on which node the disk is. So the scheduler always sends the Pod to the right node. Use it with `WaitForFirstConsumer`. If the node dies, the data is not reachable. So use it only when the app keeps copies on several nodes by itself, as many databases do.
* **Topology**: in clusters with several buildings or racks, `WaitForFirstConsumer` makes the disk where the Pod runs. With `allowedTopologies` in the StorageClass you can also limit the places, for example to certain zones (`topology.kubernetes.io/zone`).

---

## 4. Decision Tree: Where Should This Data Live?

```
What happens if this data is gone tomorrow?
│
├── "Nothing. It is temporary."
│   ├── A folder for work or a cache          ──> emptyDir with a sizeLimit
│   └── Must it be extremely quick?           ──> emptyDir in memory
│                                                 (it counts as memory of the container!)
│
└── "That would be bad."  ──> a PVC
    │
    ├── Must Pods on DIFFERENT nodes write to it at the same time?
    │   ├── Yes ──> ReadWriteMany on a network folder,
    │   │           or better: a file store such as MinIO
    │   └── No  ──> ReadWriteOnce (or ReadWriteOncePod: strictly one Pod)
    │
    ├── Which StorageClass?
    │   ├── Normal case              ──> dynamic, with WaitForFirstConsumer
    │   └── A quick disk in one node ──> local PV, only if the app keeps its own copies
    │
    └── What if someone deletes the PVC by mistake?
        ├── I would miss the data    ──> Retain, and a real backup
        └── I can make it again      ──> Delete
```

**In words:** begin with the question at the top, not with the technology. Most apps end in the first branch, or need no volume at all.

---

## 5. Tradeoffs

### 5.1 Three kinds of disks

| | Disk from a storage system (RWO) | Network folder (RWX) | Disk inside the node (local PV) |
| :--- | :--- | :--- | :--- |
| **Speed** | Good | Slower. Everything goes over the network | The quickest |
| **Can the Pod move to another node?** | Yes. The disk is connected there | Yes, at any time | No. It stays with this node |
| **Good for databases?** | Yes | Usually not. Locks and safe writing are difficult there | Only if the database keeps copies on several nodes |

### 5.2 Make the disk now, or wait for the Pod?

| | `WaitForFirstConsumer` | `Immediate` |
| :--- | :--- | :--- |
| **When is it made?** | When the Pod has a node | At once |
| **What do you see before?** | `Pending`. This is normal | `Bound` |
| **Is it in the right place?** | Yes | Not always |

### 5.3 Keep or delete?

| | `Retain` | `Delete` |
| :--- | :--- | :--- |
| **Someone deletes the PVC by mistake** | The data is still there | The data is gone |
| **Cleaning** | You must do it. Old disks cost money | Automatic |
| **Good for** | Databases, uploaded files | Tests, caches |

---

## 6. Commands and Hands-On

> **The human rule:** one command per step, at most one pipe. Look first, change second.

### 6.1 Prepare the practice cluster

**Step 1.** Is the cluster there?

```bash
kind get clusters
```

**What you should see:** `shop`. If not, create it with `kind create cluster --name shop`.

**Step 2.** Are you talking to it?

```bash
kubectl config current-context
```

**What you should see:** `kind-shop`. If not, run `kubectl config use-context kind-shop`. (Another cluster name? Then it is `kind-YOURNAME`.)

**Step 3.** Create a namespace for this lesson. If it says `AlreadyExists`, go on.

```bash
kubectl create namespace storage-lab
```

**Step 4.** Make it the normal place for your commands.

```bash
kubectl config set-context --current --namespace=storage-lab
```

**Step 5.** Make a folder.

```bash
mkdir -p ~/devops-lab/0008
```

```bash
cd ~/devops-lab/0008
```

**Step 6.** Which kinds of storage does this cluster offer?

```bash
kubectl get storageclass
```

**What you should see:**

```
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
standard (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  5m
```

Read it with the words from Section 3. The class is named `standard`. It is used if you name no class. It deletes the data together with the claim. It waits for a Pod. Its disks cannot grow. Behind it is only a folder on the node. That is fine for practice.

### 6.2 Three places to write, and which one forgets

**Step 1.** Write the file. It has two parts, separated by `---`: a claim, and a Pod that uses it.

```bash
nano notes.yaml
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: notes-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 100Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: notes
spec:
  containers:
    - name: writer
      image: busybox:1.36
      command: ["sh", "-c", "touch /tmp/alive; while [ -e /tmp/alive ]; do sleep 1; done"]
      volumeMounts:
        - name: desk
          mountPath: /desk
        - name: safe
          mountPath: /safe
  volumes:
    - name: desk
      emptyDir: {}
    - name: safe
      persistentVolumeClaim:
        claimName: notes-data
```

The command in the middle looks wild. In words: "make the file `/tmp/alive`, and stay as long as it exists." So we can end the program by deleting this file. The two `volumeMounts` say: the volume `desk` appears at `/desk`, and the volume `safe` at `/safe`. The names must match the names under `volumes`.

**Step 2.** Send it.

```bash
kubectl apply -f notes.yaml
```

**Step 3.** Wait until the Pod is `Running`. The first time, it downloads an image.

```bash
kubectl get pod notes
```

**Step 4.** Write the same word into three places: the container itself, the desk, and the safe.

```bash
kubectl exec notes -- sh -c "echo hello > /tmp/note"
```

```bash
kubectl exec notes -- sh -c "echo hello > /desk/note"
```

```bash
kubectl exec notes -- sh -c "echo hello > /safe/note"
```

**Step 5.** End the program. The kubelet starts the container again.

```bash
kubectl exec notes -- rm /tmp/alive
```

**Step 6.** Wait until `RESTARTS` shows `1` and the Pod is `Running` again. If you go on too early, you still see the old container, or an error `container not found`.

```bash
kubectl get pod notes
```

**Step 7.** Which notes are still there?

```bash
kubectl exec notes -- ls /tmp/note /desk/note /safe/note
```

**What you should see:** `/desk/note` and `/safe/note`, and an error for `/tmp/note`: `No such file or directory`. The container's own files are new.
The last line, `command terminated with exit code 1`, is normal here. `ls` did not find everything.

**Step 8.** Now replace the whole Pod. The claim stays. Deleting can take half a minute, because this little program does not react to the polite stop signal (Lesson 0007).

```bash
kubectl delete pod notes
```

```bash
kubectl apply -f notes.yaml
```

**Step 9.** When it is `Running`, look again.

```bash
kubectl exec notes -- ls /tmp/note /desk/note /safe/note
```

**What you should see:** only `/safe/note`, and two errors for the others. The desk was cleared. The safe remembers.

You have just made the first two columns of the table in Section 2 yourself.

### 6.3 Ask for a disk, and wait

**Step 1.** Write a claim without a Pod.

```bash
nano waiting.yaml
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: waiting
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 100Mi
```

**Step 2.** Send it.

```bash
kubectl apply -f waiting.yaml
```

**Step 3.** Look at both claims.

```bash
kubectl get pvc
```

**What you should see:** `notes-data` is `Bound`, and `waiting` is `Pending`.

**Step 4.** Is something wrong? Ask.

```bash
kubectl describe pvc waiting
```

**What you should see:** at the end, `waiting for first consumer to be created before binding`. Nothing is wrong. Nobody needs this disk yet.

**Step 5.** Look at the real volumes.

```bash
kubectl get pv
```

**What you should see:** one PV, with a long name such as `pvc-3f0c...`. In the column `CLAIM` you read `storage-lab/notes-data`. There is none for `waiting`.

### 6.4 Delete by mistake, and recover

We will save the data *before* the mistake.

**Step 1.** Copy the name of your PV from the last list. Give it the policy `Retain`. Use your own name instead of `pvc-3f0c`.

```bash
kubectl patch pv pvc-3f0c -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

`patch` changes one field of an object. The text in quotes is the field, written in **JSON**, a sister of YAML. On Windows, type this in the Ubuntu window of WSL. There the quotes work.

**Step 2.** Check it.

```bash
kubectl get pv
```

**What you should see:** `Retain` in the column `RECLAIM POLICY`.

**Step 3.** Now the "mistake". Delete the Pod and the claim. (Again, this takes about half a minute.)

```bash
kubectl delete -f notes.yaml
```

**Step 4.** Look at the PV.

```bash
kubectl get pv
```

**What you should see:** the status `Released`. (Still `Bound`? Wait a few seconds, and look again.) The claim is gone. The volume and the data are still there. With `Delete`, this list would now be empty, and the note would be gone.

**Step 5.** The PV still carries the name of the old claim. Remove this name, so that it may serve again.

```bash
kubectl patch pv pvc-3f0c -p '{"spec":{"claimRef":null}}'
```

**What you should see:** `patched`. With `kubectl get pv` the status is now `Available`.

> In a company, do this only after you know what is on the disk. From now on, any claim that fits could take it.

**Step 6.** Ask for exactly this volume. Open `notes.yaml`, and add two lines under the first `spec:`, at the same column as `accessModes:`. Use your own name.

```yaml
  storageClassName: standard
  volumeName: pvc-3f0c
```

**Step 7.** Send it.

```bash
kubectl apply -f notes.yaml
```

**Step 8.** When the Pod runs, open the safe.

```bash
kubectl exec notes -- cat /safe/note
```

**What you should see:** `hello`. You have recovered data after a deleted claim. Many people do this for the first time in a real emergency. You have practised it.

### 6.5 A claim that does not want to go

**Step 1.** Delete the claim while the Pod still runs. The command does not come back. Leave it with Ctrl + C. The order is already given.

```bash
kubectl delete pvc notes-data
```

**Step 2.** Look.

```bash
kubectl get pvc
```

**What you should see:** `notes-data` with `Terminating`.

**Step 3.** Who holds it?

```bash
kubectl describe pvc notes-data
```

**What you should see:** `Finalizers: [kubernetes.io/pvc-protection]`, and in the line `Used By:` the Pod `notes`.

**Step 4.** Stop the Pod. (Again, this takes about half a minute.)

```bash
kubectl delete pod notes
```

**Step 5.** Look again. The claim is gone by itself.

```bash
kubectl get pvc
```

**Before you use `notes.yaml` again**, take out the line `volumeName:`. The PV is `Released` once more, so a new claim with this name would wait forever. Without the line, you get a new, empty disk.

### 6.6 Clean up (at the very end)

Do this after the exercises in Sections 10 and 12.

```bash
kubectl delete namespace storage-lab
```

A PV with `Retain` stays, because it belongs to no namespace. Find its name, and delete it.

```bash
kubectl get pv
```

```bash
kubectl delete pv pvc-3f0c
```

Set the normal namespace back:

```bash
kubectl config set-context --current --namespace=default
```

Keep the cluster for Lesson 0009.

### 6.7 Read along: daily inspection at a company

> You can skip 6.7 to 6.9 on the first read. The names come from Paloma.

| Command | What it does | When you use it |
| :--- | :--- | :--- |
| `kubectl get sc` | Lists the StorageClasses | What is on offer? |
| `kubectl get pvc -n mart-app` | Lists the claims of a namespace | The daily look |
| `kubectl get pv` | Lists all volumes of the cluster | Is one `Released` and forgotten? |
| `kubectl describe pvc <pvc> -n mart-app` | State, finalizers, users, events | The first step for each problem |
| `kubectl get volumeattachments` | Which disk is connected to which node? | `Multi-Attach error` |
| `kubectl get pods -n kube-system \| grep csi` | Is the driver running? (The namespace can differ) | New claims stay `Pending` |

1. Look at the classes.
   ```bash
   kubectl get sc
   ```
   *What you should see*: for example `fast-nvme` with the provisioner `csi.vsphere.vmware.com`.
2. Look at the claims.
   ```bash
   kubectl get pvc -n mart-app
   ```
   *What you should see*: `Bound`, a volume name, the size and `RWO`.
3. If one is `Pending`, read its events.
   ```bash
   kubectl describe pvc pgdata-pvc -n mart-app | grep -A 12 Events
   ```
   *What you should see*: either `waiting for first consumer` (normal), or a real error from the driver.

#### Advanced (optional): which volumes would be deleted?

In a large cluster, one table shows the policy of every volume:

```bash
kubectl get pv -o custom-columns=PV:.metadata.name,CAPACITY:.spec.capacity.storage,RECLAIM:.spec.persistentVolumeReclaimPolicy,STATUS:.status.phase,CLAIM:.spec.claimRef.name
```

### 6.8 Read along: make a volume bigger

Your practice class does not allow this, so you only read.

1. Does the class allow it? Look for `true` in the column `ALLOWVOLUMEEXPANSION`.
   ```bash
   kubectl get sc
   ```
2. Change the size (**changes the cluster**, and there is no way back to a smaller one).
   ```bash
   kubectl patch pvc pgdata-pvc -n mart-app -p '{"spec":{"resources":{"requests":{"storage":"100Gi"}}}}'
   ```
3. Follow it.
   ```bash
   kubectl describe pvc pgdata-pvc -n mart-app
   ```
   *What you should see*: the capacity goes from `50Gi` to `100Gi`, and the event `FileSystemResizeSuccessful`. In between you may see the condition `FileSystemResizePending`: the disk is already bigger, and the file system is not yet.

If a tool such as ArgoCD or a database operator owns the PVC, change the size there, in Git.

### 6.9 Read along: snapshots

This needs a driver with snapshots. See the 🔎 block "snapshots and performance classes" in Section 3.

1. Is there a class for snapshots?
   ```bash
   kubectl get volumesnapshotclass
   ```
2. Which snapshots exist?
   ```bash
   kubectl get volumesnapshot -n mart-app
   ```
3. After you have applied a new one, wait until `Ready To Use` is `true`.
   ```bash
   kubectl describe volumesnapshot pgdata-snap-01 -n mart-app
   ```
4. To restore, apply a new PVC with a `dataSource` (Section 7.4).

---

## 7. Config Line by Line

### 7.1 The offer: a `StorageClass`

An administrator writes this once. You usually only read it.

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

**In words:** "I am the class `fast-nvme`. The driver of vSphere makes my disks. If a claim is deleted, keep the data. Disks may grow. Wait for the Pod before you make one." The lines under `parameters` are different for every driver. `noatime` tells Linux not to note down each time that a file is read. This saves some work.

### 7.2 The form: a `PersistentVolumeClaim`

This is the part that you write yourself.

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

**In words:** "I need 50 GiB of the class `fast-nvme`, for one node at a time." If you leave out `storageClassName`, the default class is used. Write it down for important data, so that nobody has to guess.

### 7.3 The driver: a Pod that uses the claim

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

**In words:** there are always two halves. At the bottom, `volumes` says *what* there is: `db-data` is the claim, and `shm-ram` is a folder in memory. In the container, `volumeMounts` says *where* each one appears. The name connects the two halves. A real database Pod needs more, such as a password. This example shows only the storage.

### 7.4 A snapshot, and a new claim made from it (optional)

This belongs to the 🔎 block "snapshots and performance classes" in Section 3. The first object takes the picture. The second one is a normal claim with one extra part, `dataSource`: "begin with this picture, not with an empty disk."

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

### 🔎 Going deeper (optional, use it like a dictionary): the fields in detail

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
* **OUTPUT INTERPRETATION**: If a Pod uses a `Block` PVC with `volumeMounts` (instead of `volumeDevices`), the Pod is accepted, but it does not start. An event says that the volume has `volumeMode Block`, but is specified in `volumeMounts`.
* **TROUBLESHOOTING**: Compare `volumeMode` in `kubectl get pvc <name> -o yaml` with the part of the Pod that uses it.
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

## 8. What Can You Change?

**Blast radius** means: how much breaks if I get it wrong?

| Setting | Where to Change | Default | Blast Radius / Risk |
| :--- | :--- | :--- | :--- |
| **PVC Requested Size (Grow only)** | `PVC.spec.resources.requests.storage` | None | **Low**: Online expansion (cannot shrink!). |
| **`StorageClass` `reclaimPolicy`** | `StorageClass.reclaimPolicy` (only affects *new* PVs) or `PV.spec.persistentVolumeReclaimPolicy` (existing PVs!) | `Delete` | **High**: This field of a `StorageClass` cannot be edited. A new class changes only *new* PVs. Patch existing PVs directly to `Retain`. |
| **`volumeBindingMode`** | `StorageClass.volumeBindingMode` | `Immediate` | **High**: Immutable! Must delete and recreate `StorageClass` (existing PVs stay intact). |
| **`allowVolumeExpansion`** | `StorageClass.allowVolumeExpansion` | `false` | **Low**: Safe to toggle to `true` on an existing `StorageClass`. |
| **`mountOptions`** | `StorageClass.mountOptions` | Driver default | **Medium**: Only affects new PVs; wrong mount options prevent Pods from starting (`MountVolume.MountDevice failed`). |

---

## 9. Troubleshooting

### The calm method

1. **At which step does it hang?** `kubectl get pvc`. `Pending` means step 1 or 2. `Bound`, but the Pod does not start, means step 3 or 4.
2. **Read the events of the claim, and then of the Pod.** `kubectl describe pvc <name>`, and `kubectl describe pod <pod>`.
3. **Is the disk still connected somewhere else?** `kubectl get volumeattachments`.
4. **Is the driver well?** Look at the log of its Pods: `kubectl logs -n kube-system <csi-pod> -c <container>`.
5. **Only then look at the node itself**, with `lsblk` (lists the disks) and `dmesg` (messages of the kernel).

You have already seen Scenarios 1 and 3 in your own cluster (6.3 and 6.5). The others need a company cluster, so read along.

---

### Scenario 1: The claim stays `Pending`
* **What people see**: A new service does not start. `kubectl get pvc -n mart-app` shows `Pending`.
* **What it means**: No disk has been made yet. Either nobody has asked for it yet, or it is not possible.
* **Step by step**:
  1. Run `kubectl describe pvc <pvc-name> -n mart-app`.
  2. Read `Events`:
     * **Case A**: `Waiting for first consumer to be created before binding` → **Normal!** `WaitForFirstConsumer` is waiting for a Pod. Start the Pod/Deployment, or inspect why the Pod itself is `Pending` (e.g., `FailedScheduling` due to insufficient CPU).
     * **Case B**: `storageclass.storage.k8s.io "fast-ssd" not found` → Typo in `storageClassName`. Check `kubectl get sc`.
     * **Case C**: No events or `ProvisioningFailed` → Check CSI controller Pod logs (`kubectl get pods -A | grep csi`).
* **What it teaches**: read the event before you repair. In case A there is nothing to repair.

### Scenario 2: `Multi-Attach error`: the disk is still at the old node
* **What people see**: The node `knode-02` has died. A Deployment starts a new Pod on `knode-04`, but it hangs in `ContainerCreating`. The event says:
  `Multi-Attach error for volume "pvc-123": Volume is already exclusively attached to one node and can't be attached to another`.
* **What it means**: An RWO disk may be connected to one node only. In the books of the cluster it is still connected to `knode-02`. Kubernetes cannot know if that node is dead, or only cut off from the network and still writing. So it is careful, and waits.
* **Step by step**:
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
     ⚠️ This is the dangerous step. `--force` does not stop the program. It only removes the Pod from the books. If the node is switched off, that is fine. If it still runs, two programs may write to one disk.
  4. The controller waits about six more minutes, because it had no goodbye from the old node. Then it connects the disk to `knode-04`, and the new Pod starts.
* **A cleaner way for a node that is certainly off**: since v1.28 you can mark it with the taint `node.kubernetes.io/out-of-service=nodeshutdown:NoExecute`. Kubernetes then removes its Pods and frees its disks without the long wait. Remove the mark when the node is back.
* **What it teaches**: the lock is there to protect the data. Prove that the old writer is dead, and only then break the lock.

### Scenario 3: The claim hangs in `Terminating`
* **What people see**: Somebody deleted the PVC `old-data`. Hours later it is still there, with `Terminating`.
* **What it means**: A Pod still uses it. This may even be a Pod that is being deleted itself.
* **Step by step**:
  1. Inspect the PVC finalizers and events (read-only):
     ```bash
     kubectl describe pvc old-data -n mart-app
     ```
     Look at the line `Used By:`. Normally it names the Pod, and you can go to step 3.
  2. If it does not, search in all Pods of the namespace (read-only):
     ```bash
     kubectl get pods -n mart-app -o yaml | grep -B 2 -A 5 old-data
     ```
  3. Delete that consuming Pod first (for example an old finished Job Pod):
     ```bash
     kubectl delete pod <consuming-pod> -n mart-app
     ```
  4. Immediately after the Pod disappears, the PVC Protection Controller clears `kubernetes.io/pvc-protection` and the PVC finishes deleting cleanly! Removing a finalizer by hand is the very last resort, when there is certainly no Pod any more.
* **What it teaches**: `Terminating` is a question: "who still needs this?" Find the answer, and the rest happens by itself.

### Scenario 4 (optional): The disk is bigger, but the app does not see it
* **What people see**: The claim was changed from `50Gi` to `100Gi`. But `df -h` in the database container still shows `50G`.
* **What it means**: There are two layers: the disk, and the file system on it. The disk has grown, and the file system has not yet.
* **Step by step**:
  1. Check PVC conditions (read-only):
     ```bash
     kubectl describe pvc pgdata-pvc -n mart-app
     ```
     Look for `Conditions: FileSystemResizePending`.
  2. If the CSI driver only supports offline filesystem resize, trigger a graceful rolling restart of the Pod so `kubelet` runs `NodeExpandVolume` during remount.
  3. If you manage the disks of the nodes yourself, Linux may not have noticed the new size. Look at the disks of the node (read-only):
     ```bash
     lsblk
     ```
     If needed, find the SCSI host number with `ls /sys/class/scsi_host/` and rescan that specific host (for example `host0` or `host2`):
     ```bash
     echo "- - -" | sudo tee /sys/class/scsi_host/host0/scan
     ```

### If you see this, look there

| What you see | What is probably behind it | Command to run |
| :--- | :--- | :--- |
| PVC `Pending` (`Waiting for first consumer`) | Normal! Start the Pod (or check why Pod is `Pending`) | `kubectl get pods -n <ns>` |
| PVC `Pending` (`storageclass not found`) | Typo in `storageClassName` | `kubectl get sc` |
| `Multi-Attach error` in Pod Events | `RWO` disk still attached to old/dead node | `kubectl get volumeattachments` |
| PVC stuck `Terminating` | A Pod still mounts it (`pvc-protection` finalizer) | `kubectl get pods -n <ns> -o yaml \| grep <pvc>` |
| `No space left on device` in app logs | PVC capacity full (`df -h` inside Pod) | `kubectl patch pvc ...` (if `allowVolumeExpansion: true`) |
| `FileSystemResizePending` | CSI resized disk; needs Pod mount/restart for FS resize | `kubectl describe pvc <pvc> -n <ns>` |

---

## 10. Callouts

### ⚠️ Exam Alert

* **PVs are Cluster-Scoped; PVCs are Namespaced**: Never put `namespace:` on a `PersistentVolume` manifest, and always match the Pod's namespace on its `PersistentVolumeClaim`.
* **Volumes Cannot Be Shrunk**: Kubernetes allows growing a PVC (`10Gi` → `20Gi`) when `allowVolumeExpansion: true`, never shrinking (`20Gi` → `10Gi`).
* **Local PV vs. `hostPath`** (🔎 block "local disks and places"): Exam questions asking for persistent node-local storage with `WaitForFirstConsumer` want a **`local`** PV with `nodeAffinity`, not `hostPath`.

### 🧠 Retrieval Practice

* What is lost when a container restarts? What is lost when a Pod is replaced?
* Which of these belongs to a namespace: PV or PVC?
* A new claim is `Pending`, and no Pod uses it. Is this a fault?

Then:

1. Walk through the 6 stages of a volume lifecycle from PVC creation to deletion.
2. Why does `ReadWriteOnce` (`RWO`) *not* stop two Pods on the **same** worker node from mounting the same volume, and which access mode fixes that?
3. Why should `StorageClass` use `volumeBindingMode: WaitForFirstConsumer` instead of `Immediate`?
4. What is the difference between `reclaimPolicy: Retain` and `reclaimPolicy: Delete` when a PVC is deleted?

### ⚡ Common Mistake

**Believing that a new StorageClass protects old disks.** The team notices that its class says `Delete`. It makes a new class with `Retain`, and feels safe. But every existing PV still carries its own `Delete`. Look at the PVs with `kubectl get pv`, and change each important one there, as in Section 6.4.

### 📋 Key Concept

**Say what you need, not how it is made.** The claim says "50 GiB, one writer, class fast". It says nothing about vSphere, Ceph or a cloud. The StorageClass and the driver know that part. So the same app can move to another place, and only the class changes.

### 💡 Pro Tip

**Give a database a real disk.** Use RWO storage on an SSD, with `Retain`. Do not put the files of PostgreSQL on a shared network folder. The way back over the network is slow, locks may not work as expected, and in the worst case the files are damaged.

### 🔬 Hands-On Exercise

First do 6.2 to 6.5, if you have not done them yet. Then try this in your practice cluster:

1. Give the claim `waiting` a Pod. (If you have already cleaned up, first repeat 6.1 and the steps 1 and 2 of 6.3.) Copy only the Pod from `notes.yaml`, the part below `---`, into a new file `consumer.yaml`. Change its name to `consumer`, and the claim to `waiting`. Apply it.
2. Watch the claim. When does it change to `Bound`?
   ```bash
   kubectl get pvc -w
   ```
3. Write a claim named `shared` that asks for `ReadWriteMany`, and a Pod that uses it. What happens? Read the events of the claim. (See "Surprise 2" in Section 3.5.)
4. Try to make `waiting` bigger. It must already be `Bound`: change `100Mi` to `200Mi` in `waiting.yaml`, and apply. Read the answer. Which column in `kubectl get storageclass` explains it?
5. Ask the built-in dictionary:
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

## 12. Exercises

### A. Knowledge check

**Warm-up**

* W1. An app writes a cache to an `emptyDir`. The container crashes. Is the cache lost? And if the Pod is deleted?
* W2. Match: *the form*, *the real car*, *the class at the counter*. With: PV, PVC, StorageClass.
* W3. Is a persistent volume a backup? Say why, in one sentence.

**Main questions**

1. Explain why `hostPath` is unsuitable and dangerous for production application data compared to CSI-backed PVCs. (Optional: also compare it to `local` PVs, from the 🔎 block "local disks and places".)
2. (Optional, from the 🔎 block "the two halves of a CSI driver".) What is the difference between the **CSI Controller Plugin** and the **CSI Node Plugin**?
3. Why does Kubernetes add the `kubernetes.io/pvc-protection` finalizer to PVCs automatically, and what happens if you run `kubectl delete pvc` while a Pod is still running?

### B. Predict the output

1. You create a new `PVC` referencing `storageClassName: fast-nvme` (`volumeBindingMode: WaitForFirstConsumer`), and no Pod exists yet. What will `kubectl get pvc` show in the `STATUS` column?
2. You run `kubectl get pv` after deleting a `PVC` whose `PV` had `reclaimPolicy: Retain`. What will the `STATUS` column show for that `PV`, and can a brand-new `PVC` immediately bind to it?
3. You run `kubectl patch pvc pgdata-pvc -n mart-app -p '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'` on a `50Gi` PVC. What will happen?

### C. Read the YAML

Read this class and this claim. Assume that the driver offers only normal disks, and no shared folders.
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
2. If you later realize you need `Retain` for existing volumes created from `standard-block`, is it enough to replace `standard-block` with a class that says `Retain`?
3. Can a Pod in namespace `mart-banking` mount `shared-uploads` directly?

### D. Troubleshooting scenario

`knode-02` lost its power. A colleague has already removed the old Pod `nats-0` with `--force`. The StatefulSet made a new `nats-0` on `knode-04`, but it hangs in `ContainerCreating`. (A StatefulSet never runs two Pods with the same name. So the new one could only come after the old one was removed.) Running `kubectl describe pod nats-0 -n nats-system` shows:
`Warning FailedAttachVolume attachdetach-controller Multi-Attach error for volume "pvc-88aa": Volume is already exclusively attached to one node and can't be attached to another`.

**Hints (Read before jumping to the solution!)**:
* *Hint 1*: Why was the disk not disconnected when `knode-02` lost its power?
* *Hint 2*: Which two read-only commands show where the disk is connected, and what state the node has?
* *Hint 3*: `knode-02` is certainly off. What will happen by itself, and how can you make it quicker? (Scenario 2 in Section 9 helps.)

### E. Practical challenge

1. (Optional, use Section 7.4 as a model.) Write a `VolumeSnapshot` YAML (`snap-store-pg`) for PVC `store-pg-1` in namespace `mart-app` using `VolumeSnapshotClass` `vsphere-snap`, and a second `PVC` YAML (`store-pg-clone`, `100Gi`, `ReadWriteOnce`, `fast-nvme`) that restores from that snapshot.
2. Write the exact human-way command to change an *existing* bound PV named `pvc-445566` from `Delete` to `Retain` safely without downtime.

### F. Competency checklist

**Enough to continue with Lesson 0009:**

- [ ] Say what survives a restart, a new Pod and a dead node.
- [ ] Write a claim, and use it in a Pod.
- [ ] Explain why a new claim may be `Pending` without a fault.
- [ ] Change a volume to `Retain`, and recover it after a deleted claim.

**For your second read (with the 🔎 blocks):**

- [ ] Explain the difference between container writable layers, `emptyDir`, `hostPath`, and PV/PVC storage.
- [ ] Trace all 6 stages of storage lifecycle: Provision → Bind → Attach → Mount → Use → Reclaim.
- [ ] Explain `RWO`, `ROX`, `RWX`, and `RWOP`—including why `RWO` does not block two Pods on the same node.
- [ ] Explain `WaitForFirstConsumer` vs `Immediate`, `Retain` vs `Delete`, and `Filesystem` vs `Block`.
- [ ] Expand a PVC online and interpret `FileSystemResizePending`.
- [ ] Explain CSI Controller vs Node plugins, `VolumeAttachment`, and `VolumeSnapshot` restore.
- [ ] Diagnose `Pending` PVCs, `Multi-Attach error`, and `Terminating` PVCs (`pvc-protection`).

---

### Quiz with answers

Cover the answers with your hand. Choose first, then read.

**Question 1**: You create a `PVC` requesting `20Gi` from `StorageClass` `fast-nvme` (`volumeBindingMode: WaitForFirstConsumer`). Before any Pod starts, `kubectl get pvc` shows `Pending`. Why?
* **A)** The SAN storage pool is out of space.
* **B)** The CSI driver crashed.
* **C)** `WaitForFirstConsumer` intentionally waits until a Pod using the PVC is scheduled onto a node before creating and binding the PV.
* **D)** `ReadWriteOnce` is unsupported by `StorageClass`.
* **Correct Answer**: **C**.
  * *Why A and B are wrong*: Nothing has failed. The CSI driver hasn't even been asked to provision the disk! (`kubectl describe pvc` confirms `Waiting for first consumer...`).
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

### Answer key for exercises A–E

* **W1**: After a crash of the container it is still there. When the Pod is deleted, it is lost.
* **W2**: The form is the PVC. The real car is the PV. The class at the counter is the StorageClass.
* **W3**: No. If a program deletes or damages data, the volume keeps exactly this damage, and there is no older copy.
* **A1**: `hostPath` ties Pods to one specific node's local directory (data vanishes if rescheduled) and grants risky access to host filesystems (blocked by `Restricted` Pod Security). CSI PVCs work across nodes, and `local` PVs safely enforce `nodeAffinity` and `WaitForFirstConsumer`.
* **A2**: **Controller Plugin** handles cluster-wide storage API actions (Provision/Delete disk, Attach/Detach to nodes via `VolumeAttachment`, Snapshots). **Node Plugin** runs on every worker node to stage/format the block device and bind-mount it into the Pod's container path.
* **A3**: `kubernetes.io/pvc-protection` prevents deleting an actively mounted PVC out from under a running Pod. If you run `kubectl delete pvc`, the PVC enters `Terminating` and waits until every Pod referencing it is deleted.
* **B1**: `STATUS: Pending` (normal until a Pod referencing the PVC is scheduled).
* **B2**: `STATUS: Released`. No—a brand-new PVC cannot auto-bind to a `Released` PV until an admin inspects/backs up the data and manually clears `.spec.claimRef` (or provisions a new PV pointing to that disk).
* **B3**: Rejected! Kubernetes and CSI do not allow shrinking a PVC (`50Gi` → `20Gi`).
* **C1**: The claim asks for `ReadWriteMany`, but this driver offers only normal disks. The claim stays `Pending`, and so do all three Pods. The event of the claim names the reason.
* **C2**: **No.** The class only counts at the birth of a volume. Each existing PV has its own policy, so you must patch each one (`persistentVolumeReclaimPolicy: Retain`).
* **C3**: **No!** PVCs are strictly namespaced—a Pod in `mart-banking` can only mount PVCs in `mart-banking`.
* **D (Solution)**:
  1. The node died without a goodbye. Its kubelet could not unmount the disk. So in the books, the disk still belongs to `knode-02`.
  2. `kubectl get volumeattachments | grep pvc-88aa` shows the disk at `knode-02`. `kubectl get nodes` shows `knode-02` as `NotReady`.
  3. Do not delete the new `nats-0`. It is only waiting. After about six minutes, Kubernetes frees the disk by itself, and the Pod starts. If the node is certainly off and you cannot wait, mark it as out of service, as described in Scenario 2. Check the power of the node first, not only its status in Kubernetes.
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

---

## Where to go next

Continue with **Lesson 0009: Linux Networking Fundamentals, Services & CoreDNS**. Your Pods can now keep things. The next lesson shows how they find and call each other.

Lesson 0015 comes back to data, with backups and restores. Lesson 0023 teaches the commands to ask a database, and to copy it.

## Further reading

* **The Kubernetes Book** (Nigel Poulton) — Chapter 11 for storage, and Chapter 13 for StatefulSets.
* **Kubernetes: Up and Running**, 2nd edition — Chapter 5 for volumes in a Pod, and Chapter 15 for storage and databases. It is from 2019, so it knows little about CSI.
* The official documentation at kubernetes.io: "Volumes", "Persistent Volumes" and "Storage Classes".
