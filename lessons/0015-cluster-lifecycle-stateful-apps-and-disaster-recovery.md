# Lesson 0015: Cluster Lifecycle, Stateful Apps and Disaster Recovery

---

## Before you start

**What you will be able to do after this lesson**

* Describe the life of a cluster: how it is created, maintained, upgraded and retired.
* Empty a server safely before you repair it, without stopping the programs that customers use.
* Explain why a database needs more care than a web page.
* Make a backup of a database, destroy the data, and bring it back.
* Follow a calm, fixed order of steps when something is broken.

**Read these lessons first**

* Lesson 0005 (the parts of a cluster) and Lesson 0007 (Deployments and Pods).
* Lesson 0008 (storage: PersistentVolume and PersistentVolumeClaim).
* Lesson 0012 (scheduling and PodDisruptionBudgets).
* Lesson 0014 (Git as the source of truth).

**What you need on your laptop**: Docker, `kind` and `kubectl`. You also need about 4 GB of free memory for a small cluster with three nodes.

On Windows, use a WSL terminal, as in the earlier lessons. On macOS, all commands work in the normal Terminal.

**How to read this lesson.** This is the last Kubernetes theory lesson, and it brings many ideas together. Do not read it all at once. Here is a plan:

1. **First sitting (machines):** Sections 1, 2 and 3.1 to 3.3. Then do the preparation and Part A in Section 6.
2. **Second sitting (memory and disks):** Sections 3.4 and 3.5. Then do Parts B and C, and read 7.1. One exercise uses it.
3. **Third sitting (backups):** Section 3.6. Then do Part D.
4. **Fourth sitting (staying calm):** Sections 3.7 to 3.9, and the stories in Section 9. Then do the exercises.

Sections 4 and 5 are for looking things up, for example when you must choose between your own cluster and a rented one (5.4).

**Do you want a quick success first?** Start with Part D. It needs only Docker. You delete a database and bring it back.

You can skip Part E and every block marked "🔎 Going deeper" on the first read. The exercises do not need them. Large companies have whole teams for these tasks. Nobody expects you to master them quickly.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Node** | One computer in the cluster. |
| **Control plane** | The programs that manage the cluster, and the nodes they run on. |
| **`kubeadm`** | The official tool that turns Linux machines into a cluster. |
| **Cordon** | Put up a sign: "no new Pods on this node". |
| **Drain** | Move the existing Pods away from a node. |
| **etcd** | The database in which Kubernetes remembers everything. |
| **Quorum** | More than half of the members. They must agree before a change counts. |
| **Stateless / stateful** | The program keeps no data / the program keeps data that must survive. |
| **StatefulSet** | A controller for Pods that need a fixed name and their own disk. |
| **Operator** | A program that knows how to run one special kind of software, such as a database. |
| **Primary / replica** | The database copy that accepts changes / a copy that follows it. |
| **Backup** | A copy of data that is stored somewhere else. |
| **Restore** | Bringing the data back from a backup. |
| **Disaster recovery (DR)** | The plan, and the practice, for coming back after a big loss. |
| **RPO** | How much data you may lose, measured in time. |
| **RTO** | How long the repair may take. |

---

## 1. What Is It?

Imagine that you manage an apartment building.

* A **new tenant** needs a key. The first key card works only for one day.
* Before you **renovate a floor**, you put up a sign: "no new tenants here". Then you help the people on that floor to move to other floors.
* Some tenants can live anywhere. Others have a **numbered apartment and a locker**, and they need exactly their own locker.
* The office has a **directory**: who lives where. It does not contain anybody's furniture.
* The valuable things are also insured. A **copy of important papers** is stored in another building, in case of fire.

In Kubernetes these ideas have names:

```
┌────────────────────────────────────────────────────────────────────────┐
│  Apartment building                       Kubernetes                   │
│                                                                        │
│  One-day key card for a new tenant    =   kubeadm join token           │
│  "No new tenants on this floor"       =   cordon                       │
│  Helping people to move out           =   drain                        │
│  Numbered apartment with own locker   =   StatefulSet with own disk    │
│  Directory in the office              =   etcd                         │
│  Copies of papers in another building =   off-cluster database backup  │
└────────────────────────────────────────────────────────────────────────┘
```

Look at the last two lines again. The directory is not the furniture. If you copy only the directory, you know who lived there, but their things are gone. This is one of the most important ideas in this lesson: **a copy of etcd is not a copy of your customer data.**

The lesson has three big topics:

1. **Cluster lifecycle**: everything that happens to the machines from the first day to the last.
2. **Stateful applications**: programs that keep data, such as databases.
3. **Disaster recovery**: coming back after something terrible.

> 🔎 **Going deeper (optional, skip on first read): who owns which part?**
>
> * From Kubernetes itself: `kubeadm`, `kubelet`, `etcd`, StatefulSet, PersistentVolumeClaim and PodDisruptionBudget.
> * From other projects: CloudNativePG (runs PostgreSQL), Barman (backup tool for PostgreSQL), MinIO (file storage), NATS JetStream (messages), Cilium (network), APISIX (gateway), chrony (clock) and VMware ESXi (virtual machines).
> * If you rent Kubernetes from a cloud provider, such as EKS, GKE or AKS, the provider takes care of the control plane, etcd and their certificates. If you run your own machines, as Paloma does, all of this is your job.

---

## 2. Why Do We Use It?

Machines do not stay as they are. Security updates arrive. Certificates expire. Disks become full. Kubernetes versions become too old. A person deletes the wrong thing.

You cannot prevent all of this. You can decide whether it is a normal Tuesday or a catastrophe.

### Three stories, two endings

| Situation | Without a routine | With a routine |
| :--- | :--- | :--- |
| A server needs a restart | You restart it. The shop is offline for minutes. | You move the work away first. Customers notice nothing. |
| "We have backups" | Nobody ever tried a restore. On the bad day, it does not work. | You practise every month. You know that it works and how long it takes. |
| A Kubernetes upgrade | You update the machines in a random order. Some stop talking to the others. | You follow the official order, one version at a time. |

### What you gain

* **Maintenance during the day.** No more restarts at three in the morning.
* **Equal machines.** Node 6 behaves like node 1, because both were prepared in the same way.
* **Real safety.** You know that the data can come back, because you have done it.
* **Less panic.** A fixed list of steps helps your brain when it is under stress.

### Four things that you should not do

* **Do not restore etcd to rescue one deleted Deployment.** That would take the *whole cluster* back in time. Apply this one object again from Git.
* **Do not skip versions** in an upgrade. Go from 1.31 to 1.32, and then to 1.33.
* **Do not expect a StatefulSet to protect a database.** It restarts Pods. It does not copy your data between them.
* **Do not keep the only backup next to the original.** If the building burns, both are gone.

---

## 3. How Does It Work?

### 3.1 The life of a cluster

A cluster has a birth, a daily life and an end.

**Birth.** You start with Linux machines. The tool **`kubeadm`** makes a cluster out of them.

1. Prepare each machine: fixed address, correct clock, container runtime.
2. On the first machine, run `kubeadm init`. It creates the control plane.
3. Install a network plugin (a CNI, Lesson 0010). Before this, all nodes show `NotReady`. That is normal.
4. On each other machine, run `kubeadm join`. It needs a **token**, a temporary password that works for 24 hours.

```mermaid
flowchart TD
    Pre["Prepare the machines"] --> Init["Create the first control plane (kubeadm init)"]
    Init --> CNI["Add the network"]
    CNI --> Join["Other machines join (kubeadm join)"]
    Join --> Ready["The cluster is ready"]
```

In words: prepare the machines, create the first control plane, and add the network. Then the other machines join. When all of them show `Ready`, the cluster can work.

You have already used a cluster that was born like this. `kind` runs `kubeadm` for you, inside Docker containers.

**Daily life.** Machines need repairs and updates. Section 3.2 shows how to do this safely.

**The end.** An old machine leaves in the opposite order: empty it, remove it from the list (`kubectl delete node`), clean it (`kubeadm reset`) and switch it off.

### 🔎 Going deeper (optional, skip on first read): preparing a machine

Before `kubeadm` works, Linux needs four things.

1. **Swap is off.** Swap is disk space that Linux uses as slow extra memory. By default, the kubelet refuses to start when swap is on, because memory limits become unreliable. Turn it off with `swapoff -a`, and remove it from `/etc/fstab`, so that it stays off after a restart. Newer Kubernetes versions can work with swap, but you must configure it on purpose.
2. **Network settings in the kernel.** Load the modules `overlay` and `br_netfilter`. Allow forwarding with `net.ipv4.ip_forward = 1`, and set `net.bridge.bridge-nf-call-iptables = 1`. Then packets can travel between Pods and machines.
3. **A container runtime.** Since version 1.24, Kubernetes no longer talks to Docker directly (Lesson 0006). It uses `containerd` or CRI-O. The runtime and the kubelet must use the same method for resource limits: the `systemd` cgroup driver. In containerd, the setting is `SystemdCgroup = true`.
4. **A fixed address and a correct clock.** Certificates and etcd contain the address of the machine, so it must not change. On Ubuntu, **Netplan** sets the address. **chrony** keeps the clock right (Section 3.7).

Here is the picture from Section 3.1 again, with these details:

```mermaid
flowchart TD
    Pre["OS prep: swap off, br_netfilter, containerd SystemdCgroup, Netplan, chrony"] --> Init["First control plane: kubeadm init"]
    Init --> CNI["Install CNI plugin (for example Cilium)"]
    Init -->|"Bootstrap token (24 hours) + CA hash"| JoinW["Workers: kubeadm join"]
    Init -->|"Uploaded certificates (2 hours) + --control-plane"| JoinCP["More control planes: kubeadm join"]
    CNI --> Ready["Cluster ready"]
    JoinW --> Ready
    JoinCP --> Ready
```

Workers join with a normal token. More control-plane nodes need a second secret, which is valid for only two hours.

What does `kubeadm init` create?

* A **CA** (certificate authority). This is the office that signs all identity papers of the cluster (Lesson 0011).
* Four files in `/etc/kubernetes/manifests/`: for etcd, the API server, the controller manager and the scheduler. The kubelet starts them directly. Such Pods are called **static Pods**.

A new worker checks the API server with the **CA certificate hash** in the join command. So it cannot be fooled by a false server.

---

### 3.2 Emptying a node: cordon and drain

**The problem.** The machine `node-2` needs a new kernel, and so it must restart. Twelve Pods are running on it.

**The idea.** Do it like the renovation in the building:

1. **Cordon**: "no new Pods here". The running ones stay for the moment.
2. **Drain**: ask each Pod to leave. Their controllers start replacements on other nodes.
3. Do the work, and restart the machine.
4. **Uncordon**: take the sign away.

```
Before          Cordon + drain                 After the work
[n1] A B        [n1] A B C                     [n1] A B C
[n2] C D   ──>  [n2] (empty, SchedulingOff) ──> [n2] (empty, but open again)
[n3] E          [n3] E D                       [n3] E D
```

Follow the letters. `C` and `D` move from `n2` to the other nodes. After the work, `n2` is empty. Kubernetes does not move old Pods back. New Pods will fill it again with time.

`drain` is polite. It respects **PodDisruptionBudgets** (PDB, Lesson 0012). A PDB is a rule such as "two copies must always run". If moving a Pod would break the rule, `drain` waits and tries again.

`drain` often stops and complains. These two messages are normal:

* *"cannot delete DaemonSet-managed Pods"*: a DaemonSet runs one Pod on *every* node, so this Pod cannot move. Add `--ignore-daemonsets`.
* *"cannot delete Pods with local storage"*: a Pod uses temporary space on this node (`emptyDir`), which will be lost. If that is fine, add `--delete-emptydir-data`.

Some Pods really cannot move. If the data of a Pod is on the disk of this one machine, the Pod must wait until the machine comes back. Plan a short stop for it, and tell the people who use it.

**The address must move too.** Customers reach a cluster through one public address. In some clusters, one node holds this address at a time, like one person at the front door. At Paloma it works like this, and a label on the node decides who may stand at the door.

If you empty that node, the gateway Pod leaves, but the address stays. Customers knock at a door with nobody behind it, although other gateway Pods are running elsewhere. So the rule is: **first move the address, then drain.** At Paloma, that means "remove the label from this node first".

**Now try it.** Do the preparation and Part A in Section 6. You will drain a node on your own laptop.

### 🔎 Going deeper (optional, skip on first read): two special cases at Paloma

**The public address, in detail.** Paloma's gateway, APISIX, is reachable at one public address inside the network, a **VIP** (virtual IP). One node at a time "holds" this address. A record called a **Lease** says which one. The network plugin Cilium chooses the node, but it does **not** check whether the gateway Pod on that node is healthy.

The Service uses `externalTrafficPolicy: Local`, which means "only use a Pod on this same node" (Lesson 0009). So if you drain that node, the Pod leaves, but the address stays. All customers reach a node without a gateway. The shop is offline, although three other copies are running.

The solution is a node label. Only nodes with the label `apisix.paloma.example/l2` may hold the address. **Remove the label first**, wait about 15 seconds until another node takes over, and only then drain.

**The database.** If the node runs the primary copy of the database, switch the role to another node first (`kubectl cnpg promote`). A planned change takes a moment. A surprise takes longer.

---

### 3.3 Upgrading Kubernetes

A new minor version (such as 1.32) appears about three times a year. Each one gets updates for about 14 months. So you must upgrade regularly.

Imagine that you change the language in an office. The boss must learn the new language *before* the workers. Otherwise they send letters that the boss cannot read. In Kubernetes, the boss is the API server.

So the order is fixed:

1. The first control-plane node.
2. The other control-plane nodes.
3. The workers, one at a time: drain, upgrade, uncordon.

And there are two rules:

* **One minor version at a time.** From 1.30 to 1.31, never directly to 1.32.
* **A kubelet must never be newer than the API server.** It may be a little older.

> 🔎 **Going deeper (optional, skip on first read): the exact version rules**
>
> The allowed difference between versions is called **version skew**.
>
> * `kubelet`: up to three minor versions older than the API server (two before version 1.28). Never newer.
> * Controller manager and scheduler: up to one minor version older than the API server.
> * `kubectl`: one minor version older or newer.
>
> The commands are `kubeadm upgrade apply` on the first control-plane node, and `kubeadm upgrade node` on all others.
>
> **Several control-plane nodes.** Production clusters use three. The workers then need one stable address for all of them. It is a load balancer or a VIP on port `6443`. You set it as `controlPlaneEndpoint` during `kubeadm init`. Adding it later is possible, but it is laborious, because the address is written into certificates.

---

### 3.4 etcd: the memory of the cluster

**etcd** is a small database. Every object of Kubernetes is stored in it: Deployments, Services, Secrets and so on. When you type `kubectl get pods`, the answer comes from there.

Remember the directory in the office. etcd knows *that* a database Pod exists and *which* disk it uses. It does **not** contain the rows in that database.

#### Why three copies, and not two?

If etcd is lost, the cluster loses its memory. So important clusters run several copies, called **members**. They must agree on every change. A change counts when **more than half** of all members have written it down. This majority is the **quorum**.

Think of a club with a rule: "a decision needs more than half of all members".

| Members | Needed (quorum) | How many may be missing? |
| :---: | :---: | :---: |
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 2 | 1 |
| 5 | 3 | 2 |

Look at the line with two members. Both must be present. If one is ill, nothing can be decided. So two members are *worse* than one: there are now two that can fail. This is why you always see 1, 3 or 5.

When the quorum is lost, etcd refuses changes. Running programs continue to run. But nobody can start, change or repair anything until the majority is back.

#### Snapshots

A **snapshot** is a photo of the complete etcd content at one moment. It is one file. You can restore the cluster's memory from it.

A restore takes the whole cluster back to that moment. Objects that were created later disappear from the memory. That is why it is the *last* tool, not the first one.

**Now try it.** In Part C in Section 6, you take such a photo and check it.

> 🔎 **Going deeper (optional, skip on first read): more about etcd and certificates**
>
> * The method by which the members agree is called **Raft**. One member is the leader. It receives the changes and sends them to the others. Lesson 0030 explains this kind of agreement.
> * The formula is: quorum = members divided by 2, rounded down, plus 1.
> * **Two tools.** `etcdctl` talks to a running etcd, for example `etcdctl snapshot save`. `etcdutl` works with files, for example `etcdutl snapshot status` and `etcdutl snapshot restore`. In etcd 3.5, `etcdctl snapshot restore` was deprecated. In 3.6, it was removed.
> * **Never restore into the folder of a running etcd.** Stop it first, move the old folder aside, and restore into an empty one.
> * A restore creates a new cluster identity. If you have several members, restore the *same* file on all of them before you start them.
> * **Watchers can be confused after a restore**, because the version numbers jump back. The options `--bump-revision` and `--mark-compacted` of `etcdutl snapshot restore` help with this. Read the etcd documentation before you use them.
> * **Secrets are readable in etcd** by default. They are only encoded. If you need encryption, configure it in the API server (`EncryptionConfiguration`, Lesson 0011). Then save the encryption key together with the snapshot and with `/etc/kubernetes/pki/`. Without the key, the snapshot is useless.
> * **Certificates.** The CA from `kubeadm` is valid for 10 years. The other certificates are valid for **one year**. `kubeadm upgrade` renews them automatically. `kubeadm certs renew all` renews them by hand. A cluster that nobody upgrades for a year stops working on one particular day.

---

### 3.5 Programs that keep data

#### Two kinds of programs

A web server is like a cashier. If one goes home, any other cashier can take the place. It is **stateless**: it keeps nothing important.

A database is like an accountant with years of notes. You cannot replace this person with a stranger. It is **stateful**.

A Deployment is made for cashiers. The Pods have random names, such as `web-74b7897c8d-x9z2p`, and nobody misses one.

#### Should the database live in the cluster at all?

Data is the hardest thing to move into a cluster. The copies are not equal, some steps were always done by hand, and the old data must come along. So you have three honest choices:

1. **Leave it outside.** The old server or a rented database stays where it is. A Service gives it a name inside the cluster (Lesson 0009, Section 3.14). You can move it later, or never.
2. **One single Pod with a good disk.** There is no copying of data, so nothing about copying can break. If the node dies, or when you update, the database is away for some minutes. This is no worse than one normal server. For a small program, it can be the right choice. Use a StatefulSet (the next heading explains it) with `replicas: 1`, and not a bare Pod. Nobody brings a bare Pod back.
3. **Several copies that follow each other.** This is for data that must always be there. It needs the most knowledge, or an operator (see below).

#### StatefulSet: a fixed name and an own locker

A **StatefulSet** gives three promises:

1. **A fixed name.** The Pods are called `db-0`, `db-1` and `db-2`. If `db-1` dies, the new Pod is again `db-1`.
2. **A fixed address.** Each Pod has its own name in DNS, for example `db-1.db.default.svc.cluster.local`. This needs a special Service without a common address, a **headless Service** (`clusterIP: None`, Lesson 0009).
3. **An own disk.** Each Pod gets its own PersistentVolumeClaim (PVC). When `db-1` comes back, it gets the disk of `db-1` again.

```
StatefulSet "db"
├── db-0  ──  disk data-db-0     started first
├── db-1  ──  disk data-db-1     started when db-0 is ready
└── db-2  ──  disk data-db-2     started when db-1 is ready
                                 (when you scale down, db-2 leaves first)
```

The numbers show the order. Pods start from the smallest number upwards, and they stop from the largest number downwards. By default, the disks stay when Pods are removed. This is a safety net against mistakes.

#### What a StatefulSet cannot do

Many beginners start three PostgreSQL Pods in a StatefulSet and believe that they now have a safe database. What do they really have? Three separate, empty databases that do not know each other.

A StatefulSet manages Pods, names and disks. It knows nothing about SQL. It cannot copy rows from one Pod to another. It cannot decide which copy is the boss.

How do copies find each other without help? The fixed names and the fixed order make it possible. Each Pod runs the same small start script, often from a ConfigMap. The script looks at its own name. "I am `db-0`, so I start the group." "I am `db-1`, so I wait until `db-0` answers, and then I join." This works for the first start. But such a script does not know what to do on a bad day, when `db-0` is gone.

For this you need an **operator**. An operator is a program with the knowledge of an experienced administrator. For PostgreSQL, Paloma uses **CloudNativePG** (short: CNPG). It does this work:

* It chooses one Pod as the **primary**. Only the primary accepts changes.
* It keeps the other Pods, the **replicas**, up to date. They receive every change from the primary.
* If the primary dies, it makes a replica the new primary. This is called **failover**.
* It creates backups.

**Must a database run in Kubernetes at all?** No. It needs experience with Kubernetes *and* with the database. If your team is small and you are in a cloud, a **managed database** is often the better choice. The provider then does the copies, the failover and the backups, and you pay for it.

The database cluster at Paloma is called `store-pg`, and its Pods are `store-pg-1`, `store-pg-2` and `store-pg-3`. Programs do not connect to a Pod directly. They use the Service `store-pg-rw` ("read and write"). It always leads to the current primary. `store-pg-ro` ("read only") leads to the replicas.

**Now try it.** In Part B in Section 6, you delete a Pod of a StatefulSet and see that its disk comes back.

> 🔎 **Going deeper (optional, skip on first read): more StatefulSet and operator details**
>
> * CNPG does not use a StatefulSet at all. It creates the Pods and disks itself, because it needs more control over the order.
> * **`partition`** allows a careful update. With `partition: 2`, only Pods with the number 2 or higher get the new version. You test it there, and then lower the number.
> * **`minReadySeconds`** (stable since 1.25) waits some seconds after a Pod is ready before the next one is changed.
> * **`persistentVolumeClaimRetentionPolicy`** (stable since 1.32) decides whether disks are deleted when you scale down (`whenScaled`) or delete the StatefulSet (`whenDeleted`). The default is `Retain`, which means "keep".
> * **`podManagementPolicy: Parallel`** starts all Pods at the same time.
> * With network storage, a Pod can move to another node and take its disk with it. With `local-path` storage, the disk is a folder on one node, so the Pod must stay there.
> * **When a node goes silent**, a StatefulSet is careful. Perhaps the node is dead. Perhaps only its network is broken, and the old Pod still writes. Two Pods with the same name could then damage the data. So the Pod hangs in `Terminating`, and *no* replacement starts.
> * A person must first make sure that the machine is really switched off. Then they remove the node from the cluster, or mark it with the taint `node.kubernetes.io/out-of-service`. After that, the new Pod starts elsewhere with the same name and the same network disk. Some clouds do this step for you.
> * **NATS JetStream** is another stateful system at Paloma. It passes messages between programs and stores them. It runs as a StatefulSet with three Pods. Its members agree with Raft, like etcd. A PDB with `maxUnavailable: 1` makes sure that a drain moves only one at a time.

---

### 3.6 Backups that really work

#### Replicas are not backups

A replica copies *everything* in seconds, including your mistakes. If someone deletes a table by accident, it disappears from all replicas too. A replica helps when a machine dies. A backup helps when the data is wrong.

#### Two questions before you choose

* **How much data may we lose?** If the last backup is from last night, you lose today. This is the **RPO** (recovery point objective).
* **How long may the repair take?** This is the **RTO** (recovery time objective).

For a photo blog, a day may be fine for both. For payments, one hour of lost data can be a disaster. Ask these questions *before* the disaster.

#### Two kinds of database backup

**1. A dump** is like writing the whole book again by hand. The tool `pg_dump` reads the database and writes a file with all tables and rows. It is easy to understand. You can restore one table, and you can move to another PostgreSQL version. But it shows only one moment.

**2. A base backup plus a diary.** This is more powerful. PostgreSQL writes every change into a diary before it does anything else. The diary is called **WAL** (write-ahead log).

* The **base backup** is a full copy of the files at one moment, for example at 01:00.
* The **WAL** contains every change since then.

To restore, you take the base backup and play the diary forward. You can stop at any second. "Bring me back to 14:03:20, just before the mistake." This is called **point-in-time recovery**, or **PITR**.

```
01:00                    14:03:20      14:04
 │                          │            │
 [base backup]──WAL──WAL──WAL──WAL──WAL──X  someone deletes a table
 │                          │
 └── copy this ──> replay ──┘ stop here: the table is still there
```

The line shows one day. The base backup stands at the left. The WAL follows it all day long. During a restore, you start at the left and stop just before the `X`.

> ⚠️ **The diary alone is worthless.** WAL without a base backup is a list of changes without a beginning: "add 5 to the value", but nobody knows the value. This really happened at Paloma. Thousands of WAL files were saved, every light was green, and nothing could have been restored. Section 9 tells the story.

**And a photo of the whole disk?** The storage system can also copy the complete disk of a machine. This needs no knowledge about the database, and the restored machine is exactly like the old one. But the photo is large, because it contains the operating system too. And it may catch the database in the middle of a write. PostgreSQL can usually repair this from its diary, if all its files are in the *same* photo. Read the advice of the makers before you depend on it.

| | Photo of the disk | Dump | Base backup + WAL |
| :--- | :--- | :--- | :--- |
| Can go back to | The moment of the photo | The moment of the dump | Any second |
| Size | Large | Small | Large, because each change is kept |
| Moves to another version or system | Rarely | Easily | Only to the same main version |

**Three ways to lose data.** The data can be **gone**. It can be **wrong**, because a bug or a person changed it. Or it can be there, but **unreadable**: it is encrypted, and the key is lost. A copy on another server helps only against the first. For the third, keep a copy of the key in a safe place that is *not* next to the backup, and practise a restore with it.

It also helps to encrypt the backup with a different key than the original. (A photo of the disk, or a replica, usually keeps the same key.)

#### Where should backups live?

A well-known rule is **3-2-1**: three copies, on two kinds of storage, one of them in another place. The last part is the most important. At Paloma, backups first go to MinIO, a storage program *inside the same cluster*, on one node. So they must also be copied to a different place.

```mermaid
flowchart LR
    Primary["Primary database"] -->|"every change"| Rep2["Replica"]
    Primary -->|"diary (WAL), all day"| Store["Storage inside the cluster"]
    Rep2 -->|"full copy, every night"| Store
    Store -->|"copy, every night"| OffSite["Another place"]
```

In words: the primary sends its changes to the replica, and its diary to the storage. The replica produces the nightly full copy, so that the primary has less work. Then everything is copied to a place outside the cluster. Without the last arrow, one broken disk could destroy the storage with all backups.

**Protect a backup like the original.** It contains the same customer data. Many thefts did not touch the busy, well-guarded database. Somebody found an old copy in a forgotten place. So encrypt backups, limit who can read them, and delete them when they are too old (Lesson 0037).

> 📋 **A backup exists only after a successful restore.** Before that, it is a file and a hope.

Practise in two ways. A few times per year, a *person* does it with the written steps, so that the steps stay correct and nobody is afraid of them. And a *job* does it regularly: it restores the newest backup into an empty test database, asks a few questions with known answers, and sends an alert if something is wrong.

**Now try it.** Part D in Section 6 is the most valuable exercise of this lesson. You need only Docker.

---

### 3.7 Time is part of your infrastructure

Do you remember the story from Lesson 0014, about clocks that were two to three minutes fast? Why is that a serious problem?

* Certificates and login tokens have a start and an end time. A wrong clock makes a valid one look invalid.
* Payments get wrong timestamps.
* The nodes send regular signs of life to the cluster. These use the clock too.

Computers get the time from a time server, with a protocol called **NTP** (network time protocol). On Linux, the program **chrony** often does this.

chrony normally corrects a wrong clock *slowly*. It lets the clock run a little faster or slower, until it is right. But directly after a restart, chrony may correct the clock with one *jump*. Databases do not like that: suddenly a new payment looks older than an old one. So do not restart chrony on a machine with a running database. The command `chronyc add server <address>` adds a time server without a restart.

> 🔎 **Going deeper (optional, skip on first read): why the clocks jumped**
>
> Paloma's nodes are virtual machines on VMware ESXi. The ESXi machines had no NTP at all, and their own clocks were wrong. During each backup snapshot, ESXi copied its wrong time into the virtual machine: a jump of 171 seconds. chrony then corrected the clock slowly. The next backup pushed it again.
>
> Three lessons from this:
>
> * The host must have correct time too. It must not take the time from a virtual machine that runs on it. That would be a circle.
> * Do not run `systemctl restart chrony` on a machine with a live database. After a start, chrony may *step* the clock, which means a sudden jump. `chronyc add server <address>` adds a time server without a jump.
> * Check that somebody receives the alert.

---

### 3.8 A calm method when something is broken

When a system fails, everybody wants to do something immediately. Random changes usually make it worse. A fixed order helps. Here are twelve steps in four groups.

**Understand**

1. **What exactly is wrong?** "The shop is broken" is not enough. "Payments return error 502 since 14:05" is good.
2. **How big is it?** One Pod, one node, one namespace, or everything? What do the broken parts share?

**Look (change nothing yet)**

3. **State**: `kubectl get pods` and `kubectl describe`.
4. **Events**: the last part of `kubectl describe`. It often contains the answer.
5. **Logs**: `kubectl logs`, and `--previous` after a crash.
6. **Resources**: is there enough CPU and memory? Can the Pod be placed somewhere?
7. **Network**: does the Service have endpoints? Does DNS work?
8. **Storage**: is a PVC waiting? Is a disk full?
9. **Machine**: is the node healthy? Is the kubelet running? Is the clock right?

**Act**

10. **Write down one idea and test it** without changing anything. "If the database is unreachable, then this connection test must fail."
11. **Make the smallest safe change.** One change at a time. If Git manages the object, change it in Git.

**Finish**

12. **Check and write it down.** Does it work for a real customer? What was the cause? Which alert would have told you earlier?

You do not always need all twelve. Often step 4 already shows the reason. But when you are lost, go back to step 1.

---

### 3.9 Ready for production?

Several teams often share one cluster, each with its own namespace. Remember one thing about this: a namespace separates *names*, not machines. Pods in different namespaces still run on the same nodes, share the same Linux kernel, and can reach each other over the network, unless a NetworkPolicy forbids it (Lesson 0010).

Before real customers depend on a system, ask these four questions:

1. **Survival.** Are there several copies, on different machines? Are requests, limits and probes set?
2. **Return.** Is there a backup in another place? Who tested the restore, and when?
3. **Notice.** Will a person receive an alert?
4. **Control.** Is everything in Git, protected, and without passwords?

> 🔎 **Going deeper (optional, skip on first read): separation and size**
>
> **Failure domains.** A *failure domain* is everything that fails together. Two Pods on one node share a failure domain. So do two virtual machines on one physical server. Spread copies with `podAntiAffinity` or `topologySpreadConstraints` (Lesson 0012), and protect them with a PDB.
>
> **A namespace is a label on the door, not a wall.** Several teams can share a cluster. This is called *multi-tenancy*. But all Pods on a node share one Linux kernel. By default, every Pod can talk to every other Pod in all namespaces. One greedy program can slow down all others. For a shared cluster, combine several protections:
>
> * RBAC with small rights
> * Pod Security Standards at the level `restricted`
> * a NetworkPolicy that denies everything by default
> * ResourceQuota and LimitRange
> * separate nodes for special workloads
>
> For strangers, or for strict legal rules, use separate clusters.
>
> **Node groups.** Larger clusters separate three kinds of nodes: control-plane nodes (no other work on them), nodes for stateless programs, and nodes with fast disks for databases.

---

## 4. Decision Tree

```
What are you going to do?
│
├── Repair or restart a node
│   ├── Does it hold a public address (VIP)?       -> Move the address first
│   ├── Does it run the primary database?          -> Switch the primary first
│   ├── Does a Pod keep its data on this disk?     -> Plan a short stop
│   └── Then: cordon -> drain -> work -> uncordon
│
├── Upgrade Kubernetes
│   ├── More than one minor version behind?        -> Several small steps, never a jump
│   └── Order: first control plane -> other control planes -> workers one by one
│
├── Copy a database
│   ├── To be safe against disasters               -> Base backup + WAL, and a copy elsewhere
│   └── To move data or save one table             -> pg_dump
│       └── A long dump from a replica is cancelled? -> Read from the primary (Story 2)
│
└── Bring something back
    ├── One object is missing or wrong             -> Git / ArgoCD. NOT an etcd restore.
    ├── Data in the database is wrong              -> Restore the database backup
    ├── etcd is destroyed                          -> Restore the etcd snapshot (careful!)
    └── Everything is lost                         -> New cluster -> ArgoCD brings the programs
                                                      -> backup brings the data
```

Start with the task on the left. The most common mistake is in the last branch: people use a big tool for a small problem. Choose the smallest one that works.

---

## 5. Tradeoffs

### 5.1 Base backup with WAL, or a dump?

| | Base backup + WAL | `pg_dump` |
| :--- | :--- | :--- |
| **What it copies** | The files of the whole database server | The tables and rows of one database |
| **Restore to any second** | Yes | No, only to the moment of the dump |
| **Restore a single table** | No | Yes |
| **Another PostgreSQL major version** | No | Yes |
| **Large databases** | Fast to restore | Slow, because indexes are built again |
| **Effort** | More parts: storage, schedule, monitoring | One command |
| **Protect it, because…** | It contains all databases and users | It contains readable customer data. Delete old files. |
| **Use it for** | Disaster recovery | Moving data, a safety copy before a change, one lost table |

Many teams use both.

### 5.2 Restore etcd, or build a new cluster from Git?

| | Restore an etcd snapshot | New cluster + GitOps |
| :--- | :--- | :--- |
| **Comes back** | Every object, also the ones that were never in Git | Only what is in Git |
| **Goes lost** | Everything after the snapshot | Objects that somebody created by hand |
| **Brings back database rows?** | No | No |
| **Risk** | High. Several careful steps. | Lower. The old cluster stays untouched. |
| **Choose it when** | etcd is broken, but the machines and disks are fine | The machines are gone, or you want a clean start |

### 5.3 One shared cluster, or several?

| | One shared cluster | Separate clusters |
| :--- | :--- | :--- |
| **Cost and work** | Lower | Higher |
| **Separation** | Depends on many rules | Strong |
| **A big mistake hits** | Everybody | One cluster |
| **Good for** | Teams that trust each other | Production and testing, strangers, strict rules |

### 5.4 Your own cluster, or a rented one?

| | You build it | You rent it (EKS, GKE, AKS and others) |
| :--- | :--- | :--- |
| Control plane, etcd, their backups | Your work | Work of the provider |
| Upgrades | You choose the day, and you do them | Started with a click, but there is a last date |
| Freedom | Every setting is yours | The provider has decided some things for you |
| People | Needs a team that can do this at night, too | A small team is enough |

In words: a small company usually rents, so that its few people can care for the product. Building your own makes sense if you must run on your own machines, if you need special settings, or if you are large enough for a team of its own. Between the two, there are products that help you with the installation on your own machines.

One more point about freedom. Kubernetes has young functions that are still being tried out. They are called **alpha**, and they are switched off at first. In your own cluster you can switch them on. A rented one usually does not allow it, or only in special test clusters.

---

## 6. Commands and Hands-On

Parts A to D run on your laptop. You will drain a real (small) node, watch a StatefulSet, save the memory of a cluster and rescue a database. Part E shows the same work in a company. Read along there.

### Preparation: a cluster with three nodes

**Step 1.** Save this as `~/lab.yaml`.

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

Each line under `nodes` is one node. `kind` creates one Docker container for each.

**Step 2.** Create the cluster, and look at the nodes.

```bash
kind create cluster --name lab --config ~/lab.yaml
```

```bash
kubectl get nodes
```

**What you should see**: three nodes, `lab-control-plane`, `lab-worker` and `lab-worker2`. For the first half minute, they may show `NotReady`. That is normal. Ask again.

If `kind` says that a cluster `lab` already exists, you made it earlier. Use it, or delete it with `kind delete cluster --name lab` and start again. If the creation fails, Docker often has too little memory. On macOS and Windows, you can change this in the settings of Docker Desktop.

**Step 3.** Check that `kubectl` talks to this cluster.

```bash
kubectl config current-context
```

**What you should see**: `kind-lab`. Continue only with this answer. If you see another name, run `kubectl config use-context kind-lab`.

### Part A — Drain a node

**Step A1.** Start a small web program with two copies.

```bash
kubectl create deployment web --image=nginx:1.27-alpine --replicas=2
```

```bash
kubectl get pods -o wide
```

**What you should see**: two Pods. The column `NODE` shows where each one runs, usually on different workers.

**Step A2.** Put up the sign.

```bash
kubectl cordon lab-worker
```

```bash
kubectl get nodes
```

**What you should see**: `lab-worker` now shows `Ready,SchedulingDisabled`. It still works, but it accepts no new Pods.

**Step A3.** Move the Pods away.

```bash
kubectl drain lab-worker --ignore-daemonsets
```

```bash
kubectl get pods -o wide
```

**What you should see**: a warning about ignored DaemonSet Pods, then lines with `evicting pod`, and at the end `node/lab-worker drained`. Now both Pods are on `lab-worker2`. If a Pod had to move, it has a new name and a small `AGE`. Pods are not carried across. New ones are created.

**Step A4.** Imagine that you repaired the machine. Open it again.

```bash
kubectl uncordon lab-worker
```

```bash
kubectl get pods -o wide
```

**What you should see**: the node is open, but both Pods stay on `lab-worker2`. Kubernetes does not move them back.

**Step A5.** Now add a protection rule: two copies must always run.

```bash
kubectl create poddisruptionbudget web --selector=app=web --min-available=2
```

```bash
kubectl get pdb
```

**What you should see**: `ALLOWED DISRUPTIONS` is `0`. There are two copies, and two are required. So nobody may leave.

**Step A6.** Try to drain the second worker. The option `--timeout=30s` stops the command after 30 seconds.

```bash
kubectl drain lab-worker2 --ignore-daemonsets --timeout=30s
```

**What you should see**: repeated lines with this text, and then an error because the time is over:

```
Cannot evict pod as it would violate the pod's disruption budget.
```

The rule protected your program. You did not break anything. Many people meet this for the first time during a real upgrade, and they think that the cluster is broken.

**Step A7.** Solve it. Give the program a third copy, so that one may leave.

```bash
kubectl scale deployment web --replicas=3
```

```bash
kubectl get pods -o wide
```

Wait until all three are `Running`. The new one is on `lab-worker`, because the failed drain left the "no new Pods" sign on `lab-worker2`. Then drain again:

```bash
kubectl drain lab-worker2 --ignore-daemonsets --timeout=120s
```

**What you should see**: the Pods leave one after the other, and the command ends with `drained`. At every moment, two copies were running.

**Step A8.** Clean up this part.

```bash
kubectl uncordon lab-worker2
```

```bash
kubectl delete pdb web
```

```bash
kubectl delete deployment web
```

### 🔎 Going deeper (optional, skip on first read): pull the plug

A drain is a polite goodbye. A real power failure is not. You can try this too, because each node of your practice cluster is one container. Start two copies again, as in step A1. Look where they run:

```bash
kubectl get pods -o wide
```

Then stop one node:

```bash
docker stop lab-worker2
```

```bash
kubectl get nodes
```

After about a minute, `lab-worker2` shows `NotReady`. The Pods on it are still in the list. Kubernetes waits about five minutes, because perhaps only the network is broken. Then new Pods appear on the other node. This waiting time surprises many people. It is the reason why one copy is not enough for an important program.

Bring the node back, and wait until it is `Ready`. Then delete the Deployment, as in step A8.

```bash
docker start lab-worker2
```

Some people build a small cluster from old computers or tiny boards at home, and really pull the cable. It costs a little money and a weekend, and you will never forget what you see.

### Part B — A StatefulSet keeps its name and its disk

**Step B1.** Save this as `~/db.yaml`. It is not a real database. It is a sleeping container with a disk, which is enough to see the idea.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  clusterIP: None
  selector:
    app: db
  ports:
    - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db
  replicas: 2
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      terminationGracePeriodSeconds: 5
      containers:
        - name: box
          image: busybox:1.36
          command: ["sleep", "36000"]
          volumeMounts:
            - name: data
              mountPath: /data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 100Mi
```

* `clusterIP: None` makes the Service headless. It gives each Pod its own DNS name.
* `serviceName: db` connects the StatefulSet with this Service.
* `volumeClaimTemplates` is a stamp for disks. Each Pod gets one.
* `mountPath: /data` is the folder in which the Pod sees its disk.

**Step B2.** Apply it, and watch. Press `Ctrl+C` when both Pods run.

```bash
kubectl apply -f ~/db.yaml
```

```bash
kubectl get pods -w
```

**What you should see**: `db-0` first. Only when it is ready does `db-1` appear. The names have no random letters.

**Step B3.** Look at the disks, and write a note on the first one.

```bash
kubectl get pvc
```

```bash
kubectl exec db-0 -- sh -c 'echo "I belong to db-0" > /data/note'
```

```bash
kubectl exec db-0 -- cat /data/note
```

**What you should see**: two PVCs, `data-db-0` and `data-db-1`, both `Bound` (connected). The last command prints your note.

**Step B4.** Delete the Pod. Then look again.

```bash
kubectl delete pod db-0
```

```bash
kubectl get pods
```

```bash
kubectl exec db-0 -- cat /data/note
```

**What you should see**: a new Pod with the same name, `db-0`. If the last command says that the container is not found or not running, the Pod is still starting. Wait a few seconds, and try again. As soon as it runs, the note is still there. The tenant came back to the same apartment and the same locker.

**Step B5.** Ask DNS for the address of one single Pod. This command starts a small helper Pod and removes it afterwards.

```bash
kubectl run dnstest -it --rm --restart=Never --image=busybox:1.36 -- nslookup db-1.db.default.svc.cluster.local
```

**What you should see**: the name `db-1.db.default.svc.cluster.local` and an IP address. Compare it with `kubectl get pod db-1 -o wide`. It is the same.

**Step B6.** Remove one copy, and look at the disks.

```bash
kubectl scale statefulset db --replicas=1
```

```bash
kubectl get pods
```

```bash
kubectl get pvc
```

**What you should see**: `db-1` is gone, because the highest number leaves first. But `data-db-1` still exists. Your data survives a mistake with the number of copies.

**Step B7.** Clean up. The StatefulSet does not delete its disks, so you delete them yourself. This command destroys the data in them.

```bash
kubectl delete -f ~/db.yaml
```

```bash
kubectl delete pvc data-db-0 data-db-1
```

### Part C — Save the memory of the cluster

**Step C1.** Take a snapshot of etcd. The command is long because etcd wants three files that prove who you are: the office that signed the papers (`cacert`), your paper (`cert`) and your key (`key`).

```bash
kubectl -n kube-system exec etcd-lab-control-plane -- etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key snapshot save /var/lib/etcd/snap.db
```

**What you should see**: some log lines, and at the end `Snapshot saved at /var/lib/etcd/snap.db`.

**Step C2.** Check the file. A backup that you did not check is only a guess.

```bash
kubectl -n kube-system exec etcd-lab-control-plane -- etcdutl snapshot status /var/lib/etcd/snap.db --write-out=table
```

**What you should see**: a small table with `HASH`, `REVISION`, `TOTAL KEYS` and `TOTAL SIZE`. `TOTAL KEYS` must be much larger than zero. In a small cluster it is some hundreds or more.

If you see `executable file not found`, the etcd image in your `kind` version does not contain `etcdutl`. You can skip this step.

**Step C3.** Copy it to another place. In this practice, "another place" is your laptop, outside the node.

```bash
docker cp lab-control-plane:/var/lib/etcd/snap.db ~/snap.db
```

```bash
ls -lh ~/snap.db
```

**What you should see**: a file of a few megabytes. This file contains all Secrets of the cluster. Treat it like a password.

We do not practise the restore here, because it is long and easy to get wrong. An optional block after Part E shows every step for reading.

**Step C4.** Delete the practice cluster. The next part and the exercises do not need it.

```bash
kind delete cluster --name lab
```

```bash
rm ~/snap.db
```

### Part D — Lose a database, and bring it back

This is the most valuable exercise in the lesson. You need only Docker, no cluster. So you can also begin with this part.

**Step D1.** Start a PostgreSQL database in a container. The password is only for this practice.

```bash
docker run -d --name practice-db -e POSTGRES_PASSWORD=practice postgres:17
```

**What you should see**: a long container ID. Wait about ten seconds. The database needs a moment to start.

If Docker says that the name `practice-db` is already in use, you have a container from an earlier try. Remove it with `docker rm -f practice-db`, and start again.

**Step D2.** Create a database with one table and two orders.

```bash
docker exec practice-db createdb -U postgres shop
```

```bash
docker exec practice-db psql -U postgres -d shop -c "CREATE TABLE orders (id int, amount int)"
```

```bash
docker exec practice-db psql -U postgres -d shop -c "INSERT INTO orders VALUES (1, 100), (2, 250)"
```

* `docker exec practice-db …` runs a command inside the container.
* `-U postgres` is the user name. `-d shop` is the database.
* `psql -c "…"` sends one SQL sentence (Lesson 0023 teaches more).

**What you should see**: `CREATE TABLE`, and then `INSERT 0 2`, which means that two rows were added. If you see `connection to server … failed`, the database is still starting. Wait a moment, and repeat the command that failed.

**Step D3.** Look at your data.

```bash
docker exec practice-db psql -U postgres -d shop -c "SELECT * FROM orders"
```

**What you should see**:

```
 id | amount
----+--------
  1 |    100
  2 |    250
(2 rows)
```

**Step D4.** Make the backup. `-Fc` chooses a compact file format. The `>` sign saves the output in a file on your laptop, outside the container.

```bash
docker exec practice-db pg_dump -U postgres -d shop -Fc > ~/shop.dump
```

```bash
ls -lh ~/shop.dump
```

**What you should see**: a small file, some kilobytes. If its size is `0`, the backup failed. Look at the error message.

**Step D5.** Now the disaster. Delete the table.

```bash
docker exec practice-db psql -U postgres -d shop -c "DROP TABLE orders"
```

```bash
docker exec practice-db psql -U postgres -d shop -c "SELECT * FROM orders"
```

**What you should see**: `DROP TABLE`, and then `ERROR: relation "orders" does not exist`. The data is gone. Notice how fast that was, and that nobody asked "are you sure?".

**Step D6.** Bring it back. This time the file goes *into* the container. `-i` keeps the input open, and `<` sends the file.

```bash
docker exec -i practice-db pg_restore -U postgres -d shop < ~/shop.dump
```

```bash
docker exec practice-db psql -U postgres -d shop -c "SELECT * FROM orders"
```

**What you should see**: `pg_restore` prints nothing, which is good. The second command shows both orders again.

You have done what many companies have never tried. You have **proved** that a backup works.

**Step D7.** Think about one more thing. Suppose a third order arrived *after* Step D4. It would be missing now. That gap is your RPO. This is why important databases also save the WAL.

**Step D8.** Clean up. If you want to do the hands-on exercise in Section 10 now, do it first, because it uses the same container. `-f` stops and removes the container, and its data with it.

```bash
docker rm -f practice-db
```

```bash
rm ~/shop.dump
```

---

### Part E — Read along: the same work at Paloma

> **You may skip Part E on the first read.** Continue with Section 7. These commands need a company cluster and special rights. You already did the important ones on your laptop.

Read the commands slowly, and connect each one with the idea that you already know. `KUBECONFIG=<file>` chooses the cluster for one command. `config2` is production, and `config3` is the lab.

#### Useful commands in one table

| Command | What it does |
| :--- | :--- |
| `kubectl cordon <node>` | Closes the node for new Pods. Running ones stay. |
| `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --timeout=10m` | Moves the Pods away. Stops trying after 10 minutes. |
| `kubectl cnpg status <cluster> -n <ns>` | Shows primary, replicas and backups on one page. |
| `kubectl cnpg promote <cluster> <pod> -n <ns>` | Makes another Pod the primary, in a planned way. |
| `kubeadm upgrade plan` / `apply` / `node` | Shows the possible versions / upgrades the first control plane / upgrades the others. |
| `etcdutl snapshot status <file> --write-out=table` | Checks a snapshot file. |
| `chronyc tracking` / `chronyc -n sources` | Shows the error of the clock / the time servers. |

#### E1 — Look (changes nothing)

**1. How are the nodes?**

```bash
KUBECONFIG=~/.kube/config2 kubectl get nodes -o wide
KUBECONFIG=~/.kube/config2 kubectl get nodes -l node-role.kubernetes.io/control-plane
KUBECONFIG=~/.kube/config2 kubectl describe node knode-02 | grep -A 8 Conditions
```

* The first command shows all nodes with version, address and Linux version.
* The second one shows only the control-plane nodes.
* The third one shows the health of one node. `Ready` should be `True`. `DiskPressure` and `MemoryPressure` should be `False`.

**2. Which node holds the public address?**

```bash
KUBECONFIG=~/.kube/config2 kubectl -n kube-system get leases | grep l2announce
```

**What you should see**: one line with the name of the Lease and a node name in the column `HOLDER`, for example `knode-02`.

**3. Is the database healthy, and can it really be restored?**

```bash
KUBECONFIG=~/.kube/config2 kubectl get cluster -n mart-app
KUBECONFIG=~/.kube/config2 kubectl get cluster store-pg -n mart-app -o yaml | grep -E "firstRecoverabilityPoint|lastSuccessfulBackup"
KUBECONFIG=~/.kube/config2 kubectl get backups,scheduledbackups -n mart-app
```

* The first command shows `Cluster in healthy state` and the name of the primary.
* The second one is the important one. Both fields must contain a date. `firstRecoverabilityPoint` is the earliest moment to which you can go back. **If it is empty, you cannot restore anything.** Green lights elsewhere do not change that.
* The third one lists the backups that exist.

> **Advanced (optional): only the two dates, with `jsonpath`**
>
> ```bash
> kubectl get cluster store-pg -n mart-app -o jsonpath='{.status.firstRecoverabilityPoint}{"\n"}{.status.lastSuccessfulBackup}{"\n"}'
> ```

**4. Ask PostgreSQL itself.**

```bash
KUBECONFIG=~/.kube/config2 kubectl cnpg status store-pg -n mart-app
KUBECONFIG=~/.kube/config2 kubectl exec -n mart-app store-pg-2 -c postgres -- psql -U postgres -Atc "select pg_is_in_recovery()"
```

**What you should see**: the status page shows the replicas as `streaming`, which means that they follow the primary. The SQL question "are you in recovery?" is answered with `t` (true) by a replica and `f` (false) by the primary.

**5. How are etcd and the certificates?** (On the control-plane node.)

```bash
sudo etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key endpoint health
sudo etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key endpoint status --write-out=table
sudo kubeadm certs check-expiration
```

**What you should see**: `is healthy`, exactly one member with `IS LEADER` = `true`, and an empty column `ERRORS`. The last command lists each certificate with its remaining time.

#### E2 — Add a new node

```bash
sudo kubeadm token list
sudo kubeadm token create --print-join-command
```

**What you should see**: a complete `kubeadm join …` command. You run it on the new machine. It contains a secret, so do not post it in a chat. It is valid for 24 hours.

For an additional **control-plane** node, first run `sudo kubeadm init phase upload-certs --upload-certs`. It prints a key that works for two hours. Then add `--control-plane --certificate-key <key>` to the join command.

#### E3 — Maintain a node (this changes things)

> [!CAUTION]
> * `drain --delete-emptydir-data` deletes temporary data of the Pods on this node.
> * `etcdutl snapshot restore` takes the whole cluster back in time.
> * `kubeadm reset` removes Kubernetes from a machine.
> * Never restore a practice dump into production.
> * Agree on a time with your team, and have the way back ready.

**0. First check: which cluster is this?** In every command below, `config2` means production. Say it aloud before you press Enter.

```bash
KUBECONFIG=~/.kube/config2 kubectl config view --minify | grep server
```

*Check*: the address is the one of the cluster that you want to change.

**1. Move the public address away**, if this node holds it. The minus sign at the end *removes* the label.

```bash
KUBECONFIG=~/.kube/config2 kubectl label node knode-03 apisix.paloma.example/l2-
```

*Check*: after about 15 seconds, the command from E1, number 2, shows another node.

**2. Move the primary database away**, if it runs here.

```bash
KUBECONFIG=~/.kube/config2 kubectl cnpg promote store-pg store-pg-2 -n mart-app
```

*Check*: `kubectl get cluster -n mart-app` shows `store-pg-2` as primary.

**3. Close and empty the node.** You know this from Part A.

```bash
KUBECONFIG=~/.kube/config2 kubectl cordon knode-03
KUBECONFIG=~/.kube/config2 kubectl drain knode-03 --ignore-daemonsets --delete-emptydir-data --timeout=10m
```

*Check*: the last line is `node/knode-03 drained`.

**4. Do the work. Then open the node again, and give the label back.**

```bash
KUBECONFIG=~/.kube/config2 kubectl uncordon knode-03
KUBECONFIG=~/.kube/config2 kubectl label node knode-03 apisix.paloma.example/l2=true
```

*Check*: `kubectl get node knode-03` shows `Ready`, without `SchedulingDisabled`.

#### E4 — Back up and copy the database

**1. Start a base backup now.**

```bash
KUBECONFIG=~/.kube/config2 kubectl cnpg backup store-pg -n mart-app
```

*Check*: `kubectl get backup -n mart-app` shows `completed` after some minutes, and `firstRecoverabilityPoint` has a date.

**2. Make a dump.** It is the same command as in Part D, only longer.

```bash
KUBECONFIG=~/.kube/config2 kubectl exec -n mart-app store-pg-2 -c postgres -- pg_dump -U postgres -d mart_banking -Fc -Z6 --no-owner --no-privileges > mart_banking.dump
```

* `-Z6` is the compression level.
* `--no-owner --no-privileges` leaves out user names, because the target has other users.
* **Do not add `-it`.** The option `-t` creates a terminal, and a terminal changes some bytes. The file would be broken, without a warning.

Look into the file before you trust it. `head -n 20` shows only the first 20 lines.

```bash
pg_restore --list mart_banking.dump | head -n 20
```

**3. Restore it, into the lab only.** Read the name of the access file twice: `config3`.

```bash
KUBECONFIG=~/.kube/config3 kubectl exec -i -n mart-app store-pg-1 -c postgres -- pg_restore -U postgres --no-owner --role=admin -d mart_banking < mart_banking.dump
```

Then delete the file `mart_banking.dump`. It contains real customer data.

#### E5 — Save etcd

```bash
sudo etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key snapshot save /var/backups/etcd-2026-09-23.db
sudo etcdutl snapshot status /var/backups/etcd-2026-09-23.db --write-out=table
```

*Check*: `TOTAL KEYS` is far above zero. Then copy the file **and** the folder `/etc/kubernetes/pki/` to another machine. You need both for a complete rebuild.

### 🔎 Going deeper (optional, skip on first read): check the network of a node

```bash
ip -br addr show ens34
ip route show default
nc -vz 192.0.2.215 6443
arping -c 5 -I ens34 192.0.2.233
```

* `ip addr` shows the address of the network card `ens34`.
* `ip route` shows the way out of this network, the default gateway.
* `nc -vz` tests if a port is open. Port `6443` is the API server. `succeeded!` is good.
* `arping` asks the local network: "who has this address?" All answers must come from **one** MAC address (the serial number of a network card). Two different ones mean that two machines use the same IP address.

### 🔎 Going deeper (optional, skip on first read): upgrade Kubernetes with `kubeadm`

`1.NN.P` stands for your real target version, for example `1.32.2`. The package names are for Ubuntu and Debian. Each minor version has its own package source, so you must first change the version in the Kubernetes entry of `apt`.

**On the first control-plane node:**

1. Upgrade the tool itself. `hold` protects a package from accidental updates. `unhold` allows the change.
   ```bash
   sudo apt-mark unhold kubeadm
   sudo apt-get update
   sudo apt-get install -y kubeadm=1.NN.P-*
   sudo apt-mark hold kubeadm
   ```
2. Download the images for the new version in advance. This also tests whether your registry is reachable.
   ```bash
   sudo kubeadm config images pull --kubernetes-version v1.NN.P
   ```
3. Look at the plan, and then do it.
   ```bash
   sudo kubeadm upgrade plan
   sudo kubeadm upgrade apply v1.NN.P
   ```
   **What you should see**: a line with `SUCCESS!` and your new version.
4. Empty the node, upgrade `kubelet` and `kubectl`, restart the kubelet, and open the node.
   ```bash
   kubectl drain knode-01 --ignore-daemonsets --delete-emptydir-data --timeout=10m
   sudo apt-mark unhold kubelet kubectl
   sudo apt-get install -y kubelet=1.NN.P-* kubectl=1.NN.P-*
   sudo apt-mark hold kubelet kubectl
   sudo systemctl daemon-reload
   sudo systemctl restart kubelet
   kubectl uncordon knode-01
   ```

**On every other node, one after the other:**

1. Upgrade the `kubeadm` package as above. Then run:
   ```bash
   sudo kubeadm upgrade node
   ```
2. Drain the node, upgrade `kubelet` and `kubectl`, restart the kubelet, and uncordon. Look at `kubectl get nodes` before you go to the next one. The column `VERSION` shows the progress.

### 🔎 Going deeper (optional, skip on first read): restoring etcd, step by step

This is dangerous. Use it only when the memory of the cluster is really destroyed. The example is for one control-plane node, `knode-01`. With several nodes, stop etcd on *all* of them first, and use the *same* file on all of them, each with its own `--name` and address.

1. Stop the control plane. The kubelet starts everything that lies in the manifests folder. So move the files away. If the shell cannot read the folder, become root first with `sudo -i`.
   ```bash
   sudo mkdir -p /root/manifests-hold
   sudo mv /etc/kubernetes/manifests/*.yaml /root/manifests-hold/
   ```
2. Wait until nothing is left. Repeat this until it prints nothing.
   ```bash
   sudo crictl ps | grep -E "etcd|apiserver"
   ```
3. Move the damaged data aside. Do not delete it. It may be your last hope.
   ```bash
   sudo mv /var/lib/etcd /var/lib/etcd.broken
   ```
4. Restore into a new folder.
   ```bash
   sudo etcdutl snapshot restore /var/backups/etcd-2026-09-23.db --data-dir /var/lib/etcd --name knode-01 --initial-cluster knode-01=https://192.0.2.215:2380 --initial-advertise-peer-urls https://192.0.2.215:2380
   ```
5. Start the control plane again: put the files back.
   ```bash
   sudo mv /root/manifests-hold/*.yaml /etc/kubernetes/manifests/
   ```
6. Wait about a minute, and check with `kubectl get nodes` and `kubectl get pods -A`.

### 🔎 Going deeper (optional, skip on first read): network, clock and disks of a machine

**Which Pods are not fine?** This lists every Pod that is neither running nor finished:

```bash
kubectl get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded
```

**Change a network address without locking yourself out.**

```bash
sudo netplan generate
sudo netplan try --timeout 120
sudo netplan apply
```

* `generate` checks the file for mistakes.
* `try` uses the new settings, but it goes back after 120 seconds unless you press Enter. If your connection breaks, wait two minutes. This is a seat belt.
* `apply` makes it permanent.

**Check the clock.**

```bash
chronyc tracking
chronyc -n sources
journalctl -u chrony | grep -E "time jump|wrong by"
sudo chronyc add server 192.0.2.4 iburst prefer
```

* `tracking` shows `System time`. The difference should be far below one second.
* `sources` lists the time servers. `^*` marks the one in use. The value `377` under `Reach` means that the last eight questions were all answered.
* `journalctl` shows whether the clock has jumped in the past.
* `add server` adds a time server at once, without a jump. Write it also into `/etc/chrony/chrony.conf`, or it is gone after a restart.

**Make Linux see a new or larger disk of a virtual machine.**

```bash
ls /sys/class/scsi_host/
echo "- - -" | sudo tee /sys/class/scsi_host/host0/scan
echo 1 | sudo tee /sys/class/block/sdb/device/rescan
lsblk
```

* The second line says "look for new disks" to the disk controller `host0`. The first line shows which controllers exist.
* The third line says "read your size again" to the disk `sdb`.
* `lsblk` lists all disks with their size.

---

## 7. Configuration, Line by Line

### 7.1 A StatefulSet for real use

This is like your `db.yaml` from Part B, with more safety options.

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

* `serviceName`: the headless Service that gives the Pods their DNS names. You must create it yourself.
* `podManagementPolicy: OrderedReady`: start one after the other. This is the default.
* `minReadySeconds: 10`: a Pod must be ready for 10 seconds before the next one is changed.
* `partition: 2`: only Pods with the number 2 or higher receive a new version. With three Pods, that is only `nats-2`. When it works well, change the value to `0`.
* `whenDeleted` and `whenScaled`, both `Retain`: never delete a disk automatically.
* `selector` and `labels`: they must match, as in every controller.
* `containerPort: 4222`: the normal port of NATS.
* `volumeMounts`: the disk appears in the folder `/data`.
* `volumeClaimTemplates`: the stamp for the disks. They will be called `jetstream-data-nats-0`, `-1` and `-2`.
* `accessModes: ReadWriteOnce`: only one node may use the disk for writing (Lesson 0008).
* `storageClassName: local-path`: the disk is a folder on the node. It is fast, but it ties the Pod to this node.

### 7.2 A PostgreSQL cluster with nightly backups

```yaml
# Part of the CloudNativePG Cluster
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

* `kind: Cluster` means a *PostgreSQL* cluster here, not a Kubernetes cluster. The name is unlucky.
* `instances: 3`: one primary and two replicas.
* `retentionPolicy: "30d"`: keep what is needed to go back up to 30 days.
* `target: prefer-standby`: take the backup from a replica if possible. *Standby* is another word for replica.
* `destinationPath` and `endpointURL`: the bucket (a big folder) and the address of the storage. It understands S3, a very common language for file storage.
* `s3Credentials`: the user name and password. They are read from a Secret. The YAML contains only the *name* of the Secret.
* `wal` and `data`: compress both kinds of files.

```yaml
# Start a base backup every night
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

* `schedule` has **six** fields here, not five as in Linux cron. The first one is seconds. So this means 22:30:00 every day. The time zone is usually UTC.
* `immediate: true`: also make one backup right now.
* `backupOwnerReference: self`: the created Backup objects belong to this schedule.
* `method` and `target`: how, and from which Pod.

> **Look to the future.** The CloudNativePG project is moving this backup function into a plugin, the *Barman Cloud Plugin*. Read the release notes before you upgrade the operator, or your backups may stop. The old way is planned to be removed in version 1.32 of the operator.

### 🔎 Going deeper (optional, skip on first read): field reference

This is a dictionary. Come back when you need one of these fields at work.

#### `StatefulSet`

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
EXPECTED VALUES: Standard PVC spec list; immutable after StatefulSet creation, also the size. On an expandable StorageClass, you enlarge each PVC itself.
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

#### CloudNativePG and `kubeadm`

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

## 8. What Can You Change?

| Setting | Where | Default | What happens if it is wrong |
| :--- | :--- | :--- | :--- |
| Life of a join token | `kubeadm token create --ttl 2h` | 24 hours | **Low.** Too short: the join fails, and you create a new one. |
| Patience of `drain` | `--timeout=10m` | Waits forever | **Low.** It protects you from an endless wait. |
| `partition` | StatefulSet, `updateStrategy` | `0` | **Medium.** If you forget it, the lower numbers stay on the old version. |
| What happens to disks | `persistentVolumeClaimRetentionPolicy` | `Retain` | **Critical.** `Delete` can destroy data when you scale down. |
| How long backups stay | CNPG `retentionPolicy` | Not set | **Medium.** Too short: you cannot go back far enough. |
| `max_standby_streaming_delay` | PostgreSQL settings | `30s` | **Medium.** Too small: long reads on a replica are cancelled. Too large: the replica falls behind. |
| `hot_standby_feedback` | PostgreSQL settings | `off` | **Medium.** `on` protects long reads, but the primary cleans up less, and its tables grow. |
| Address of a node | `/etc/netplan/*.yaml` | none | **Critical.** Certificates and etcd contain the old address. |
| Time servers | `/etc/chrony/chrony.conf` | From the Linux distribution | **High.** A wrong clock breaks logins, certificates and timestamps. |

---

## 9. Troubleshooting

### Story 1: Thousands of backup files, and nothing to restore

**What you see.** Everything looks green. The database reports `ContinuousArchiving=True`. The storage contains 6,642 WAL files.

**The question that nobody asked.** "Can we restore?"

**How to find it.**

```bash
KUBECONFIG=~/.kube/config2 kubectl get cluster store-pg -n mart-app -o yaml | grep -E "firstRecoverabilityPoint|lastSuccessfulBackup"
KUBECONFIG=~/.kube/config2 kubectl get backups,scheduledbackups -n mart-app
```

Both dates are empty. The second command says `No resources found`. In the storage there is a folder `wals/`, but no folder `base/`.

**What is happening.** Somebody switched on the diary (WAL), but nobody ever made the full copy (base backup). A diary without a beginning cannot be replayed. There is a second problem: without a base backup, the system does not know which old WAL files it may delete. So the disk fills up.

**The fix.** Make a base backup now (`kubectl cnpg backup …`), and wait for `completed`. Check that `firstRecoverabilityPoint` has a date.

**How to avoid it.**

1. Create a `ScheduledBackup` for every night.
2. Copy the files to another place.
3. Set an alert: "the last successful backup is older than 26 hours".
4. Practise a restore every month, into a test database.

### Story 2: The dump that stops after half a minute

**What you see.** You dump a large database from a replica. After a while it stops:

```
canceling statement due to conflict with recovery
```

**What is happening.** Your dump needs about three minutes. It wants to see the data exactly as it was at the start. Meanwhile the primary removes old versions of changed rows and tells the replica to do the same. The replica has a conflict: your dump still needs these rows. It waits for 30 seconds. Then it chooses to follow the primary, and it cancels your dump.

This is no damage. The replica did what its settings say.

**The fix.** Read this large database from the primary. A dump only reads, so it changes nothing. Do it at a quiet hour, because it causes work.

**Do not forget:** the cancelled dump left a half-finished file. It is useless, but it contains real customer data. Delete it.

### Story 3: The clock that jumps

**What you see.** `cert-manager`, the program that renews certificates, has restarted 51 times. Payments are saved with a time two minutes in the future.

**How to find it.**

```bash
chronyc tracking
journalctl -u chrony | grep "time jump"
```

The clock is `171.6 seconds fast`. The log shows a jump every few hours, on one node after the other, five minutes apart.

**What is happening.** The pattern is the clue. Something visits each machine, one after the other. It is the backup job of the virtual machines. Each time, the virtual machine receives the wrong time of its host.

**The fix.** Give the *hosts* a correct time server. Add a good time server to the nodes with `chronyc add server`. Do not restart chrony on the database node.

**How to avoid it.** Alert on wrong clocks, and make sure that the alert reaches a person.

**The general lesson.** When a fault comes at regular times, look for a regular job.

### If you see this, look there

| What you see | Likely cause | First command |
| :--- | :--- | :--- |
| Pod is `Pending` | Not enough CPU or memory, a taint, or a closed node | `kubectl -n <ns> describe pod <pod>` |
| `CrashLoopBackOff` | The program starts and dies again and again | `kubectl -n <ns> logs <pod> --previous` |
| `ImagePullBackOff` | Wrong image name, missing login, or registry not reachable | `kubectl -n <ns> describe pod <pod>` |
| `OOMKilled`, exit code 137 | More memory used than allowed | `kubectl -n <ns> describe pod <pod>` |
| `CreateContainerConfigError` | A ConfigMap or Secret is missing | `kubectl -n <ns> describe pod <pod>` |
| Stays in `ContainerCreating` | Network plugin, disk or container runtime | `kubectl -n <ns> describe pod <pod>` |
| Node is `NotReady` | The kubelet stopped, or the network is down | `kubectl describe node <node>` |
| `DiskPressure` | The disk of the node is almost full | `df -h` on the node |
| Names are not found (DNS) | CoreDNS is down, or a NetworkPolicy blocks port 53 | `kubectl -n kube-system get pods -l k8s-app=kube-dns` |
| Service does not answer | Labels do not match, or no Pod is ready | `kubectl -n <ns> get endpointslices -l kubernetes.io/service-name=<svc>` |
| Connection is blocked | NetworkPolicy without a matching rule | `kubectl -n <ns> get networkpolicy` |
| PVC is `Pending` | No StorageClass, or the storage is full | `kubectl -n <ns> describe pvc <pvc>` |
| `Multi-Attach` error | The disk is still connected to a dead node | `kubectl -n <ns> describe pod <pod>` |
| Rollout does not finish | The readiness probe fails | `kubectl -n <ns> rollout status deploy/<name>` |
| `drain` does not finish | A PDB does not allow it | `kubectl get pdb -A` |
| Job failed | Too many tries, or the time limit is over | `kubectl -n <ns> describe job <job>` |
| `kubectl` gets no answer | API server or etcd is down, or a certificate has expired | `sudo crictl ps -a` on the control plane |
| All Pods on one node have network trouble | The network plugin on this node | `kubectl -n kube-system get pods -o wide` |
| etcd is slow or refuses changes | Slow disk, size limit reached, or quorum lost | `sudo etcdctl <options> endpoint status --write-out=table` |

---

## 10. Callouts

### ⚠️ Exam Alert (CKA)

* `kubeadm upgrade apply` runs **only on the first** control-plane node. All other nodes use `kubeadm upgrade node`. Drain before you change the kubelet, and uncordon afterwards.
* The kubelet may be up to three minor versions older than the API server (since version 1.28). It must never be newer.
* An etcd restore needs an **empty** folder. If you restore to another path, you must also change the path in `/etc/kubernetes/manifests/etcd.yaml`.
* Saving and restoring etcd is a classic CKA task. The exam documentation contains the options for the certificates. You do not need to learn them by heart.

### 🧠 Retrieval Practice

1. Why can a database with thousands of WAL files still be impossible to restore?
2. Why are two etcd members worse than one?
3. What are the three promises of a StatefulSet?
4. What is the difference between RPO and RTO?

### ⚡ Common Mistake

* **The backup lives next to the original.** If both are on the same machine, you have one risk, not two copies.
* **`kubectl exec -it … pg_dump > file`.** The `-t` breaks the file, and you notice it only on the day of the restore. For a dump, use neither `-i` nor `-t`. For a restore, use only `-i`.

### 📋 Key Concept

**A backup exists only after a successful restore.** You proved this for yourself in Part D.

### 💡 Pro Tip

You need `etcdctl`, but it is not installed on the control-plane machine? Use the one inside the etcd Pod, as you did in Part C. If you save the snapshot under `/var/lib/etcd/`, the file appears on the disk of the node, because the Pod uses this folder of the node. Move it away from there, to another machine.

### 🔬 Hands-On Exercise

Repeat Part D, but simulate time. If you deleted the container, begin with Step D1 again. After the backup, insert a third order. Then drop the table and restore. Which order is missing? Write one sentence about what this means for a shop that makes a dump once a day. Then write a second sentence: which method from Section 3.6 would save the third order?

---

## 11. Cheat Sheet

| I want to… | Command |
| :--- | :--- |
| See the health of a node | `kubectl describe node <n> \| grep -A 8 Conditions` |
| Close / empty / open a node | `kubectl cordon <n>` / `kubectl drain <n> --ignore-daemonsets --delete-emptydir-data --timeout=10m` / `kubectl uncordon <n>` |
| See protection rules | `kubectl get pdb -A` |
| Get a join command | `sudo kubeadm token create --print-join-command` |
| Plan / apply / continue an upgrade | `sudo kubeadm upgrade plan` / `sudo kubeadm upgrade apply vX.Y.Z` / `sudo kubeadm upgrade node` |
| Check / renew certificates | `sudo kubeadm certs check-expiration` / `sudo kubeadm certs renew all` |
| Save / check an etcd snapshot | `etcdctl <options> snapshot save <file>` / `etcdutl snapshot status <file> --write-out=table` |
| Restore etcd (dangerous) | `etcdutl snapshot restore <file> --data-dir <empty folder> …` |
| Dump / restore PostgreSQL in Docker | `docker exec <c> pg_dump -U postgres -d <db> -Fc > db.dump` / `docker exec -i <c> pg_restore -U postgres -d <db> < db.dump` |
| Dump PostgreSQL in Kubernetes | `kubectl exec -n <ns> <pod> -c postgres -- pg_dump -U postgres -d <db> -Fc --no-owner --no-privileges > db.dump` |
| See the state of a CNPG cluster | `kubectl cnpg status <cluster> -n <ns>` |
| Switch the primary | `kubectl cnpg promote <cluster> <pod> -n <ns>` |
| Can I restore? | Look for `firstRecoverabilityPoint` in `kubectl get cluster <c> -o yaml` |
| Move Paloma's public address | `kubectl label node <n> apisix.paloma.example/l2-` and later `apisix.paloma.example/l2=true` |
| Check the clock | `chronyc tracking` |
| Test network settings safely | `sudo netplan try --timeout 120` |

---

## 12. Exercises

### A. Knowledge check

1. Why does a StatefulSet alone not give you a safe database?
2. Why is an etcd snapshot not a backup of your customer data?
3. Why are namespaces alone not enough to separate two teams that do not trust each other?
4. Why should you not restart chrony on a machine with a running database?
5. A small program may be away for ten minutes, but its data must not be lost. Do you need three database copies? (Section 3.5)

### B. Predict the output

1. The StatefulSet `nats` has three Pods and the setting `whenScaled: Retain`. You run `kubectl scale statefulset nats --replicas=1`. Which Pods stop, and in which order? What happens to their disks?
2. You run `etcdutl snapshot status snap.db --write-out=table`. Which column tells you that the file is not empty?

### C. Read this YAML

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

1. You change the image from `v1.0` to `v1.1`. Which Pods get it, and in which order?
2. What happens to the disks after `kubectl delete statefulset ledger-cache`? And after `kubectl scale statefulset ledger-cache --replicas=2`?

### D. Troubleshooting

You drain `knode-02` for maintenance. Halfway through, customers report that the whole shop is offline. But three other gateway Pods are `Running` on other nodes.

* Hint 1: read "The address must move too" at the end of Section 3.2 again.
* Hint 2: which node was the "front door" when you started the drain?

What happened? How do you repair it now? How do you avoid it next time?

### E. Capstone: build your own small production

A *capstone* is a final project. It joins what you learned in Lessons 0001 to 0015. Take several days. You can do the first version on your laptop.

**Version 1 (laptop).** Create a folder `~/capstone` in Git, and build this in `kind`:

1. A web program and a small API, each as a Deployment with two copies, requests, limits and probes.
2. A PostgreSQL database with its own disk. One copy is enough.
3. Services between them, and a NetworkPolicy that allows only the connections you need. (Your `kind` network plugin must support policies, Lesson 0010.)
4. A Kustomize base and two overlays.
5. A short text file: "How to restore the database". Test it.

**Version 2 (company size, for reading or for later).**

* The database runs with an operator, three copies, nightly backups and a copy in another place.
* The Pods run without root rights, with a read-only file system and small RBAC rights.
* ArgoCD brings everything from Git into the cluster. No password is in Git.
* Prometheus collects metrics, and alerts reach a person.
* There are written steps for draining a node, restoring etcd and restoring the database.

**Three tasks to prove your understanding:**

1. Draw the way of one customer request: browser, firewall, public address, gateway, web program, API, database. Name the DNS and Service steps too.
2. Release a bad version, and go back with `git revert`.
3. Build in three faults, wait a day, and find them with the twelve steps: a wrong image name, a drain that is blocked by a PDB, and a wrong port name in a Service or ServiceMonitor.

**How good is it?**

| Topic | You are done when… |
| :--- | :--- |
| Correct | `kubectl apply --dry-run=server` accepts all YAML, and a request goes all the way through |
| Secure | No root, small rights, a default "deny" for the network, no password in Git |
| Reliable | Several copies on different nodes, PDBs, and a restore that you have tested |
| Visible | Metrics and logs exist, and an alert reaches you |
| Easy to change | Base and overlays, fixed image tags, a written way to production |
| Repairable | You find a fault step by step, without guessing |

### F. Can you do this now?

* [ ] I can explain the birth, daily life and end of a node.
* [ ] I have drained a node, and I know why a PDB can stop it.
* [ ] I know the order of a Kubernetes upgrade.
* [ ] I can explain quorum with an example.
* [ ] I can explain why a database needs more than a StatefulSet.
* [ ] I have made a database backup, lost the data, and restored it.
* [ ] I can explain base backup, WAL and point-in-time recovery.
* [ ] I know the four groups of the twelve steps: understand, look, act, finish.

---

### Answer Key

**A1.** A StatefulSet gives names, an order and disks. It does not copy rows between the Pods. It does not choose a new primary when the old one dies, and it does not make backups. An operator such as CloudNativePG does that.

**A2.** etcd contains descriptions: "there is a Pod, and it uses this disk". The rows of the database are on the disk itself. A restored etcd without the disks gives you a perfect list of empty boxes.

**A3.** All Pods on a node share the same Linux kernel. Without a NetworkPolicy they can reach each other over the network. And without limits, one team can use up the CPU or the disk of the other. A namespace only separates names and rights.

**A4.** After a start, chrony may correct the clock with one jump. Many programs, and also logs and timestamps, do not expect time to jump. `chronyc add server` corrects the clock slowly.

**A5.** No. One Pod with a good disk is enough, in a StatefulSet with `replicas: 1`. When the node dies, it is away for a while. You still need backups. Copies do not protect you from a wrong `DELETE`, and one disk can break.

**B1.** First `nats-2` stops, then `nats-1`. `nats-0` stays. All three disks stay too, because `whenScaled` is `Retain`. If you scale up again, the Pods find their old data.

**B2.** `TOTAL KEYS`. It must be far above zero. `HASH` and `REVISION` also show that the file can be read.

**C1.** First `ledger-cache-3`, then `ledger-cache-2`. The numbers 1 and 0 stay on `v1.0` until you lower `partition`.

**C2.** `whenDeleted: Delete` deletes all four disks together with the StatefulSet. That is dangerous for important data. `whenScaled: Retain` keeps the disks of `ledger-cache-2` and `ledger-cache-3` when you scale down to 2.

**D.** `knode-02` held the public address. The drain moved its gateway Pod away, but the address stayed on the node. Customers still arrived there, and nobody was behind the door. (The optional block after Section 3.2 explains why the address does not move by itself.)

* *Repair now*: remove the label from the node, so that another node takes the address. At Paloma, the command is `kubectl label node knode-02 apisix.paloma.example/l2-`, and the change takes about 15 seconds. The important part is the idea, not the exact command.
* *Next time*: move the address first, and then drain. Write it down as the first line of the maintenance list.

**E.** There is no single correct solution. Use the table "How good is it?" and be honest. The most valuable parts are the tested restore and the three hidden faults.

---

### Bonus quiz

**Question 1.** The database reports `ContinuousArchiving=True`, and there are thousands of WAL files. But `firstRecoverabilityPoint` is empty, and `kubectl get backups` finds nothing. What is true?

* A) All is well. WAL is a complete backup.
* B) Nothing can be restored, because there is no base backup.
* C) The 30-day rule deletes the base backups too early.
* D) The replicas do not follow the primary.

**Answer: B.**
* *Why not A?* WAL contains only changes. You need a beginning.
* *Why not C?* A backup that never existed cannot be deleted.
* *Why not D?* Following the primary and saving WAL files are two separate things.

**Question 2.** You must restart `knode-03`. It holds the public address, and it runs the primary database. What is the safe order?

* A) Drain, restart, uncordon.
* B) Remove the address label, promote another database Pod, cordon, drain, restart, uncordon, and add the label again.
* C) Restart it directly. Kubernetes will repair everything.
* D) Scale the gateway to `0`, drain, restart, and scale it up again.

**Answer: B.**
* *Why not A?* The address stays on a node without a gateway (Section 3.2). And the primary database is stopped by surprise, instead of handing over its role in a planned way.
* *Why not C?* Open payments break off, and the address and the database need time to move.
* *Why not D?* With zero gateways, everybody is offline.

**Question 3.** A fire destroys all machines and disks of your cluster. On another machine you still have an etcd snapshot from last night, and nothing else. What can you bring back?

* A) Everything, including the orders of the customers.
* B) The descriptions of all Kubernetes objects, but not the data that was on the disks.
* C) Nothing, because a snapshot works only on the old machines.
* D) Only the container images.

**Answer: B.** etcd is the directory in the office, not the furniture (Section 1). You get back the list: these Deployments, these Services, these disks. But the new disks are empty.
* *Why not A?* The rows of the database were on the disks. For them, you need a database backup in another place.
* *Why not C?* A snapshot is a file. You can restore it on new machines, although that needs careful work.
* *Why not D?* Images live in a registry, not in etcd.

---

## Where to go next

You have finished the large theory part about Kubernetes. That is a real achievement.

**Lesson 0016** starts a new, lighter part of the book: the daily commands. It begins with `grep`, the tool that finds one important line among thousands. Later, Lesson 0023 returns to PostgreSQL and NATS, Lesson 0029 explains how databases copy their data, and Lesson 0035 is about incidents and the people who solve them.

## Further reading

* Brendan Burns, Joe Beda, Kelsey Hightower, *Kubernetes: Up and Running* (2nd ed.), Chapter 15, "Integrating Storage Solutions and Kubernetes".
* Nigel Poulton, *The Kubernetes Book*, Chapter 13, about StatefulSets.
* Michael T. Nygard, *Release It!* (2nd ed.), Chapter 7 and the following chapters about running systems in production.
* Documentation: `kubernetes.io/docs`, "Administer a Cluster" (kubeadm upgrades, etcd backups, drain) and `cloudnative-pg.io` (backup and recovery).
