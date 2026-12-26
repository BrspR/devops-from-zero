# Lesson 0012: Scheduling, Resources and Autoscaling — Who Gets Which Place?

---

## Before you start

In Lesson 0005 you met the scheduler. It picks a node for each new Pod. In this lesson you learn what it looks at, and how you can guide it.

**After this lesson you will be able to:**

* Tell Kubernetes how much processor time and memory a program needs, and explain what happens if the number is wrong.
* Find out why a Pod stays `Pending`, and why another one is `OOMKilled`.
* Send Pods to certain nodes, keep them away, or spread them.
* Let Kubernetes add copies when there is more work.
* Empty a node for maintenance without stopping the shop.

**Lessons to read first:** Lesson 0004 (Pods, Deployments, labels), Lesson 0005 (scheduler, kubelet), and Lesson 0007 (exit codes, budgets).

**What you need:** Docker, `kind` and `kubectl`, an internet connection, and about 4 GB of free memory. You make a new practice cluster with three nodes. On Windows, use a WSL terminal. On macOS, all commands work in the normal Terminal.

**How to split it:**

* **First sitting (numbers):** Sections 1, 2 and 3.1, then 6.1 and 6.2. After that 3.2, and then 6.3.
* **Second sitting (places):** Section 3.3, then 6.4 and 6.5.
* **Third sitting (rules for a team):** Section 3.4, then 6.6.
* **Fourth sitting (more copies, and maintenance):** Sections 3.5 and 3.6, then 6.7 and 6.8.
* **Fifth sitting:** Section 7, the stories in Section 9, and the exercises in 10 and 12. Clean up (6.9) at the very end.
* **Skip on the first read:** all 🔎 blocks, and 6.10, which is "read along".

This is a long lesson, but its parts are independent. After the first sitting you already know what most people get wrong.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Resources** | Here: processor time (CPU) and memory |
| **Request** | What a container *books*. The scheduler keeps this much free for it |
| **Limit** | The most that a container may use |
| **Millicore (`m`)** | A thousandth of a processor core. `500m` is half a core |
| **`Mi`, `Gi`** | Units for memory. `1Gi` is `1024Mi`. Roughly: megabytes and gigabytes |
| **Allocatable** | The part of a node that Pods can book |
| **Throttling** | Linux slows a container down, because it has used up its CPU limit |
| **OOM** | "Out of memory" |
| **QoS class** | Quality of service: a rank that Kubernetes gives each Pod |
| **Eviction** | A Pod must leave its node |
| **Taint / toleration** | A "keep out" sign on a node / the pass that lets a Pod in anyway |
| **Affinity / anti-affinity** | "I want to be near …" / "I want to be away from …" |
| **Quota** | An upper border for a whole namespace |
| **Metrics Server** | An extra program that measures the use of CPU and memory |
| **HPA** | HorizontalPodAutoscaler: changes the number of copies by itself |
| **PDB** | PodDisruptionBudget: "keep at least this many" (Lesson 0007) |

---

## 1. What Is It?

Think of a small hotel group. Each hotel has a fixed number of beds. Guests do not walk in without a word. They **book**.

The person at the booking desk looks into the book: "This hotel has 20 beds, and 18 are booked. You need three? Then not this one." The desk does not walk through the rooms and count who is really asleep. **Only the bookings count.**

This is exactly how Kubernetes works:

| In the hotel | In Kubernetes |
| :--- | :--- |
| A hotel with a fixed number of beds | A node with a fixed amount of CPU and memory |
| The booking | The **request** |
| "You may never use more than four beds" | The **limit** |
| The booking desk | The scheduler |
| A sign "staff only" at the door | A **taint** |
| The staff card | A **toleration** |
| "Never put both of our cooks in the same hotel" | **Anti-affinity** |
| "This company may book 20 beds in total" | A **quota** |
| "During repairs, only one guest moves at a time" | A **PodDisruptionBudget** |
| "Book more rooms when many visitors come" | The **autoscaler** |

```mermaid
flowchart LR
    P["New Pod with its bookings"] --> S["Scheduler: which node has room?"]
    S --> N["Node: the container runs"]
    N --> L["Linux: watches the limits"]
    N --> M["Metrics Server: measures the real use"]
    M --> H["HPA: more or fewer copies"]
```

In words: a new Pod arrives with its bookings. The scheduler looks for a node with enough free space. The container starts there. From now on, Linux makes sure that it does not use more than its limit. The Metrics Server measures what it really uses. The autoscaler reads these numbers, and changes the number of copies.

If you remember only one sentence, take this one: **the request is for the booking desk, and the limit is for the guard.** They are used at different times, by different parts of the system.

---

## 2. Why Do We Use It?

### Life without it

Nobody writes any numbers. For the scheduler, each program then costs nothing. So it may put too many of them on one node.

One evening, many customers come. All programs need more memory at the same time. The memory of the node is full, and Linux must stop something. Which one? Programs without a booking are among the first. This can be the least important one, or the front door of the whole shop.

At Paloma, it was the front door. The gateway APISIX, through which every customer comes, ran without any numbers. Nobody noticed, until somebody asked: "If this node gets full tonight, who has to go first?" Story 1 in Section 9 tells you more.

### Life with it

* **Places fit.** A Pod only lands on a node that still has enough free space.
* **Trouble stays small.** A program with a memory leak hits its own limit, and only this one is stopped.
* **Failures are planned.** The copies are on different nodes. If one node dies, the others go on.
* **Maintenance is boring.** You empty a node, and customers notice nothing.

### What does it save?

**Utilisation** is what you really use, divided by what you have paid for. A computer with four cores that uses one of them has a utilisation of 25%. A computer that does almost nothing costs nearly as much as a busy one. So it pays to put several programs on one node. The numbers in this lesson make this possible without a fight.

**A common pool is easier to plan.** Three teams each buy their own servers. Each team must buy enough for its own best day. But the best days are rarely the same. If all three share one cluster, you only plan for the *sum*, and the sum is much steadier than each single part. One team's quiet week helps another team's busy one.

### When should you be careful?

* **Autoscaling does not help a database that has one writer.** More copies do not make it write faster (Lesson 0029 explains this).
* **Strict placement rules can block you.** "Never two on the same node" with more copies than nodes means: the last one waits forever.
* **Do not guess wildly.** A request that is much too large blocks space that nobody uses. A request that is too small brings you back to the evening above.

---

## 3. How Does It Work?

### 3.1 Request and limit

For each container you can write four numbers:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 256Mi
```

**The units.** `100m` is a tenth of a processor core. `1` is a whole one. For memory, use `Mi` and `Gi`, with a capital letter and the small `i`. (Without the `i`, `M` means a slightly smaller unit. And a small `m` would be a thousandth of a byte. This is a famous typing mistake.)

Some nodes have special parts, such as a graphics card (**GPU**) for machine learning. Such parts can be booked, too. A small extra program on the node must first announce them. Then you ask for whole pieces, for example `nvidia.com/gpu: 1`.

**The request** is used by the scheduler. It adds up all requests on a node, and compares the sum with **Allocatable**. This is the size of the node, minus a part for the system itself. The scheduler *never* looks at the real use. So a node can be "full" although it is almost asleep:

```text
 node with 8 GiB
 booked:       ███████████████████░  7.5 GiB   → "Insufficient memory" for a Pod that wants 1 GiB
 really used:  █████░░░░░░░░░░░░░░░  2 GiB
```

In words: the upper bar shows the bookings, and the lower bar shows the real use. Three quarters of the memory are free, but nobody can book them. The repair is not a larger node. It is honest numbers.

**The limit** is used by Linux on the node, all the time while the container runs. What happens at the limit depends on the kind:

* **CPU: it becomes slower.** Processor time can be shared in small pieces. At the limit, the container must wait for its next piece. This is called **throttling**. Nothing crashes.
  Below the limit, free processor time is shared in the ratio of the *requests*. Example: a node has two free cores, and two programs want everything. One has requested `100m`, the other `300m`. The first one gets about half a core, the second one about one and a half. So a request also decides how large your piece is on a busy day.
* **Memory: it is killed.** You cannot give somebody "slower memory". So Linux ends the program. You see `OOMKilled` and the exit code `137` (Lesson 0007).

👉 **Now try 6.1 and 6.2.** You book far too much, and the Pod waits.

### 3.2 Who must go first?

Now imagine that the memory of a *whole node* becomes scarce. Then it is not enough that one container respects its limit. Somebody must leave.

Kubernetes gives each Pod a rank, the **QoS class**. You do not write it yourself. It follows from your four numbers:

| Class | When? | When memory gets scarce |
| :--- | :--- | :--- |
| **`Guaranteed`** | Every container has CPU *and* memory limits, and each request is equal to its limit | Among the last |
| **`Burstable`** | There is at least one number, but not the full set above | In the middle |
| **`BestEffort`** | No number at all | Among the first |

Behind this is a fair idea: whoever uses more than they booked must leave before those who kept their promise. A Pod without a booking uses more than it booked from the first byte on.

**What are good numbers?** Measure the program for some weeks, including a busy day. A common starting point:

* **Memory request:** a little more than it uses normally.
* **Memory limit:** clearly above the highest value that you have seen.
* **CPU request:** what it needs on a normal busy day. Always set it.
* **CPU limit:** this is a choice. Without it, a program may use idle processor time of the node. For a program that must answer quickly, many teams leave it out. For batch work and for programs of strangers, they set it.

> 🔎 **Going deeper (optional, skip on first read): why a CPU limit can make a fast program slow**
>
> Linux gives out the CPU limit in short windows, usually 100 milliseconds long. A limit of `500m` means: 50 milliseconds of processor time in each window.
>
> Imagine four threads (workers inside the program) that all start at the same moment. Together they use up the 50 milliseconds after only 12.5 milliseconds. Then all four must stand still for the other 87.5 milliseconds. This happens even if the node has idle cores.
>
> The *average* use looks low. But some customers wait almost 100 milliseconds longer. The counter `nr_throttled` in 6.10 shows it. The *request* does not have this effect. It gives the container a share of the processor, and this share matters only when the node is busy.

👉 **Now try 6.3.** You start a program that takes too much memory, and you look at its class.

### 3.3 Which node? Attract, repel, spread

The scheduler works in two steps (Lesson 0005): first it crosses out the nodes that do not fit, and then it gives points to the rest. You have three groups of tools to guide it.

**1. Attract: "I want to go there."**

Nodes have labels, like all objects. With a `nodeSelector`, a Pod says: "Only a node with the label `disk: fast`." A longer form with more possibilities is called **node affinity**. It also knows soft wishes: "I would prefer …"

**2. Repel: "Keep out."**

A **taint** is a sign on the node: "Nobody in here, except those with a pass." The pass is a **toleration** in the Pod. The sign has one of three strengths:

| Effect | Meaning |
| :--- | :--- |
| `NoSchedule` | No new Pods without a pass. The ones that are already there may stay. |
| `PreferNoSchedule` | Please not here, if there is another place. |
| `NoExecute` | No new ones, and the ones without a pass must leave. |

You have already met such a sign without knowing it. The control plane nodes of a larger cluster have one, so that your programs do not disturb the head office.

> **A pass is not a ticket.** A staff card lets you in, but it does not take you there. A Pod with a toleration *may* go to the special node. It can still land somewhere else. If a node should serve only one kind of Pod, you need both: a taint to keep the others out, and a `nodeSelector` to bring yours in.

**3. Spread: "Not all in the same place."**

If all copies run on one node, and this node dies, all copies are gone. The scheduler tries to share the copies of one program among the nodes. But this is only a soft wish. And once a Pod has its place, the scheduler never moves it. If you need a promise, there are two tools:

* **Pod anti-affinity**, strict (`required`): never two on the same node. With four copies and three nodes, the fourth copy waits forever.
* **Topology spread constraints**: "Share them equally." `maxSkew: 1` means that the fullest and the emptiest node may differ by one copy at most. This also works with many copies.

Both ask: *what counts as "the same place"?* The field `topologyKey` answers. It names a label of the nodes. `kubernetes.io/hostname` means "each node is its own place". There are also labels for whole data centres.

👉 **Now try 6.4 and 6.5.**

### 3.4 Rules for a whole team

Several teams share one cluster. What if one team books everything? For a namespace, there are two rules. People often mix them up.

* A **ResourceQuota** is a border for *all together*: "In this namespace, not more than 8 GiB may be booked in total, and not more than 20 Pods."
* A **LimitRange** is a rule for *each single one*: "Each container gets 128 MiB if it says nothing, and never more than 4 GiB."

They belong together. If a quota counts memory requests, then every new Pod *must* have a memory request. Otherwise it is refused. A LimitRange fills in the missing number, and the Pod is accepted.

The refusal has a nasty side. If you create a *Deployment*, the command answers `created`, and no Pod appears. The refusal is written in the events of the ReplicaSet, not on your screen.

👉 **Now try 6.6.**

### 3.5 More work, more copies

The **HorizontalPodAutoscaler** (HPA) changes the number of copies. It looks every 15 seconds, and it calculates like this:

```text
needed copies = copies now × (measured use ÷ wanted use), rounded up
```

An example: you have 2 copies. Each one uses 90% of its CPU request. You want 60%. So 2 × (90 ÷ 60) = 3. The HPA starts a third one.

Four things must be there. If one of them is missing, nothing happens:

1. **The Metrics Server.** Kubernetes itself does not measure. This extra program collects the numbers. In `kind`, it is *not* installed.
2. **A CPU request in the Pod.** The percent value means "percent *of the request*", not of the node. Without a request, there is nothing to divide by. The HPA then shows `<unknown>`.
3. **A minimum and a maximum.** The maximum protects you from an endless bill, and from a full cluster.
4. **Room on the nodes.** The HPA adds Pods, not nodes. If the cluster is full, the new Pods stay `Pending`.

CPU is a good signal when more requests mean more calculation. It is a poor signal for a program that mostly waits for a database. Its CPU stays low, although guests are waiting. For such a program, take another number, for example the length of the queue.

It is quick to add and slow to remove. Before it goes down, it waits five minutes by default. Otherwise the number would jump up and down all the time.

> 🔎 **Going deeper (optional, skip on first read): two relatives**
>
> * **VPA (VerticalPodAutoscaler)** does not change the number of copies, but the *numbers of each copy*. It is an extra program. Its mode `Off` is the most useful one for the beginning. It then only gives advice: "This container should book 300 MiB." In other modes, it changes the Pods, and usually it must restart them for this. Do not let VPA and HPA react to the same measurement. They would work against each other.
> * **Node autoscalers** add whole machines when Pods are `Pending`. Two well-known ones are **Cluster Autoscaler** and **Karpenter**. They need a system that can create machines by command, such as a cloud. In a cluster with fixed servers, a person must do this.
> * The HPA can also use other numbers than CPU, for example "messages that are waiting". This needs one more program, which translates them.

👉 **Now try 6.7.** You send a crowd of visitors, and watch the copies grow.

### 3.6 Empty a node without stopping the shop

You want to update a node. You do it in three steps:

1. **`cordon`**: close the door. No new Pods. The old ones stay.
2. **`drain`**: ask all Pods to leave. Their controllers start new ones on other nodes. (`drain` also does step 1 for you.)
3. **`uncordon`**: open the door again, after the work.

The PodDisruptionBudget (Lesson 0007) makes this safe. Before each Pod leaves, `drain` asks: "May this one go now?" If too few would remain, the answer is no, and `drain` waits and asks again.

* It works for *planned* disturbances only. A power failure asks nobody.
* A budget that never allows anybody to go blocks the maintenance. With 3 copies and "at least 3 must stay", `drain` never comes to an end.

After `uncordon`, the node stays quite empty for a while. The scheduler places only *new* Pods. It does not move running ones back.

👉 **Now try 6.8.** You are blocked by a budget, repair it, and empty the node.

---

### 🔎 Going deeper (optional, skip on first read): inside the scheduler

* **More filters.** Besides the requests, the scheduler checks: is the node `Ready` and not cordoned? Do labels, taints and spread rules fit?
* **Points.** Among other things, a node gets points for soft wishes, for a balanced use of CPU and memory, and for already having the image. If several nodes have the same result, one of them is chosen at random.
* **Priority and preemption.** A `PriorityClass` gives Pods a number. If an important Pod finds no place, the scheduler may remove less important ones. This is called *preemption*. With `preemptionPolicy: Never`, the important Pod only moves to the front of the queue.
* **Scheduling gates** (stable since 1.30). A Pod with the field `schedulingGates` is not even considered until another program removes the gate. Its status is `SchedulingGated`.
* **Other schedulers.** With `schedulerName`, a Pod chooses a different scheduler. Some systems for large calculations bring their own.

### 🔎 Going deeper (optional, skip on first read): a node under pressure

* **Capacity and Allocatable.** Capacity is the whole machine. Allocatable is what remains after parts for the kubelet, for the operating system, and for a small emergency reserve.
* **Overcommitment.** The sum of all *limits* may be larger than the node. At Paloma, one production node had about 141%, and the lab 411%. This works as long as not everybody needs the maximum at the same time.
* **Eviction by the kubelet.** If free memory or disk space falls below a border, the kubelet sets a condition such as `MemoryPressure` or `DiskPressure`, and it starts to remove Pods. For memory, it first looks at Pods that use more than they requested. Then it looks at the priority, and at how much more they use. The QoS class is a good summary of this, but it is not the rule itself. The node also gets a taint, so that no new Pods arrive.
* **Eviction by Linux.** If memory disappears too quickly, the Linux kernel acts before the kubelet. It chooses by a number, `oom_score_adj`. For `BestEffort` it is `1000`, for `Guaranteed` it is `-997`, and for `Burstable` it is in between. A higher number means "earlier".
* **Disk space** can be booked too, as `ephemeral-storage`. It counts logs, temporary volumes, and files that the container writes. Who uses more than the limit is evicted.
* **Huge pages** are large blocks of memory for special programs, such as some databases. Request and limit must be equal.
* **Changing the numbers of a running Pod.** For a long time, this was impossible, and a new Pod was needed. Since Kubernetes 1.35, changing CPU and memory while the Pod runs is a stable feature ("in-place resize"). It needs a special form of the command, with `--subresource resize`. The QoS class cannot change this way. If you change the numbers in a *Deployment*, you still get new Pods.
* **Numbers for the whole Pod.** Since Kubernetes 1.38, it is also a stable feature to write `resources` once for the whole Pod, and not only for each container. The containers then share it. In this lesson we stay with the numbers for each container, because you will meet them everywhere.

---

## 4. Decision Tree

```text
Which numbers do I write?
├── Memory .............. request: a little above normal use.  limit: clearly above the highest value.
└── CPU ................. request: always.
    ├── Customers wait for the answer ......... often no CPU limit
    └── Batch work, or programs of strangers .. with a CPU limit

Where should it run?
├── Only on certain nodes ..................... node label + nodeSelector
├── A node only for one kind of Pod ........... taint + toleration + nodeSelector
└── Copies on different nodes
    ├── Fewer copies than nodes ............... strict anti-affinity is possible
    └── As many as nodes, or more ............. topology spread constraints

How do I protect it?
├── The amount of work changes ................ HPA (with CPU requests and Metrics Server)
├── Nodes will be maintained .................. at least 2 copies + PodDisruptionBudget
└── Many teams in one cluster ................. quota + LimitRange for each namespace
```

Start with the first question for *every* program. The other two are only needed when somebody will be unhappy if this program is missing.

---

## 5. Tradeoffs

### 5.1 A small or a large request?

| | Too small | Too large |
| :--- | :--- | :--- |
| **For the scheduler** | Packs too much on one node | Says "full" too early |
| **When memory is scarce** | This Pod goes early | This Pod is safe |
| **Cost** | Low, until the bad evening | Space that nobody uses |

### 5.2 With or without a CPU limit?

| | With a CPU limit | Without (only a request) |
| :--- | :--- | :--- |
| **Speed when many customers come** | Can suddenly become slow | Uses idle processor time |
| **Protection of the neighbours** | A hard border | A fair share when the node is busy |
| **Best possible class** | `Guaranteed` | `Burstable` |
| **Good for** | Batch work, builds | Gateways and web programs |

### 5.3 Anti-affinity or spread?

| | Strict anti-affinity | Topology spread |
| :--- | :--- | :--- |
| **The rule** | Never two in one place | Share them equally |
| **More copies than nodes** | The rest stays `Pending` | Works |
| **Updates** | Can become slow, because the new Pod needs a free node | Easier |

### 5.4 More copies or larger copies?

| | HPA: more copies | VPA: larger copies |
| :--- | :--- | :--- |
| **Part of Kubernetes?** | Yes (but it needs the Metrics Server) | No, an extra program |
| **Good for** | Programs that can work side by side | Finding good numbers |
| **Danger** | The maximum fills the cluster | Usually restarts the Pods |

---

## 6. Commands and Hands-On

Sections 6.1 to 6.9 are for your laptop. Section 6.10 shows a company.

### 6.1 A cluster with three nodes

To choose between nodes, you need more than one.

**Step 1.** Make a folder, and go in.

```bash
mkdir -p ~/devops-lab/0012
```

```bash
cd ~/devops-lab/0012
```

**Step 2.** Save this as `cluster.yaml`. It asks for one head office and two workers.

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

**Step 3.** Create the cluster. This takes some minutes.

```bash
kind create cluster --name place --config cluster.yaml
```

**What you should see:** at the end, `Set kubectl context to "kind-place"`. If it says that the cluster already exists, you made it before. Then run `kubectl config use-context kind-place`.

If your laptop has little memory, you may delete the older cluster `shop` first. You can make it again at any time.

**Step 4.** Look at the nodes.

```bash
kubectl get nodes
```

**What you should see:** three nodes: `place-control-plane`, `place-worker` and `place-worker2`. Wait until all of them are `Ready`.

**Step 5.** Create a namespace. If it says `AlreadyExists`, go on.

```bash
kubectl create namespace shop
```

**Step 6.** Make it the normal place for your commands.

```bash
kubectl config set-context --current --namespace=shop
```

### 6.2 A Pod that asks for too much

**Step 7.** What has been booked on a node? `-A 8` shows eight more lines after the match.

```bash
kubectl describe node place-worker | grep -A 8 "Allocated resources"
```

**What you should see** (your numbers will be different):

```text
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests    Limits
  --------           --------    ------
  cpu                100m (1%)   100m (1%)
  memory             50Mi (0%)   50Mi (0%)
```

This is the booking book. The percent value is the part of Allocatable.

**Step 8.** Save this as `too-big.yaml`. The program itself does nothing. It is called `pause`, and it only waits. But it books 500 GiB of memory.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: too-big
spec:
  containers:
    - name: app
      image: registry.k8s.io/pause:3.10
      resources:
        requests:
          memory: 500Gi
```

```bash
kubectl apply -f too-big.yaml
```

**Step 9.** Look at it.

```bash
kubectl get pod too-big
```

**What you should see:** `Pending`. It will stay so, today and tomorrow.

**Step 10.** Ask why.

```bash
kubectl describe pod too-big | grep -A 5 Events
```

**What you should see:** a long line. Its important part is this:

```text
0/3 nodes are available: 1 node(s) had untolerated taint {node-role.kubernetes.io/control-plane: }, 2 Insufficient memory.
```

**How to read it:** like a small list. There are 3 nodes, and 0 fit. One node has a "keep out" sign, and that is the head office. Two do not have enough unbooked memory. 1 + 2 = 3, so every node has given its reason. (After it, you may read something with `preemption`. It means: "Removing other Pods would not help either.")

**Step 11.** The program needs almost nothing. So book honestly. Change `500Gi` to `16Mi` in the file, and save. The booking of an existing Pod cannot be changed with a normal `apply`. So delete the Pod, and create it again.

```bash
kubectl delete pod too-big
```

```bash
kubectl apply -f too-big.yaml
```

```bash
kubectl get pod too-big
```

**What you should see:** `Running` after a few seconds. Nothing was wrong with the program or with the nodes. Only the number was wrong.

### 6.3 A Pod that takes too much

**Step 12.** Save this as `hog.yaml`. The tool `dd` copies data. Here it takes one single bite of 200 MiB, and it must keep this bite in memory. But the limit is 64 MiB.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hog
spec:
  restartPolicy: Never
  containers:
    - name: hog
      image: busybox:1.36
      command: ["dd", "if=/dev/zero", "of=/dev/null", "bs=200M", "count=1"]
      resources:
        requests:
          cpu: 50m
          memory: 32Mi
        limits:
          memory: 64Mi
```

`restartPolicy: Never` means: do not try again. So we can look at it in peace.

```bash
kubectl apply -f hog.yaml
```

**Step 13.** Wait some seconds, and look.

```bash
kubectl get pod hog
```

**What you should see:** `OOMKilled`. If it is still `ContainerCreating`, the image is being downloaded. Ask again.

**Step 14.** Read the details.

```bash
kubectl describe pod hog | grep -E "Reason:|Exit Code:|QoS Class:"
```

**What you should see:**

```text
      Reason:       OOMKilled
      Exit Code:    137
QoS Class:                   Burstable
```

Compare this with `too-big`. That one booked too much, and it *never started*. This one booked little, it *did start*, and then it took more than its limit. The first was stopped by the scheduler, and the second by Linux.

**Step 15.** Give it a limit that fits. Change `memory: 64Mi` to `memory: 300Mi` under `limits`, and save. Then delete it and create it again.

```bash
kubectl delete pod hog
```

```bash
kubectl apply -f hog.yaml
```

```bash
kubectl get pod hog
```

**What you should see:** `Completed`. The bite now fits, and the program ends normally.

**Step 16.** And a Pod without any number? `kubectl run` creates one.

```bash
kubectl run quiet --image=registry.k8s.io/pause:3.10
```

```bash
kubectl describe pod quiet | grep "QoS Class"
```

**What you should see:** `BestEffort`. In an emergency, this Pod is among the first to go. Nobody warned you when you created it.

### 6.4 Send Pods to a node, and keep them away

**Step 17.** Save this as `fast.yaml`. This Pod wants a node with the label `disk: fast`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: fast
spec:
  nodeSelector:
    disk: fast
  containers:
    - name: app
      image: registry.k8s.io/pause:3.10
```

```bash
kubectl apply -f fast.yaml
```

```bash
kubectl describe pod fast | grep -A 5 Events
```

**What you should see:** `Pending` again, but with another reason: `2 node(s) didn't match Pod's node affinity/selector`. No node has this label yet.

**Step 18.** Give the second worker the label.

```bash
kubectl label node place-worker2 disk=fast
```

```bash
kubectl get pod fast -o wide
```

**What you should see:** `Running` on `place-worker2`. If it still says `Pending`, ask again after a few seconds. You did not touch the Pod. The scheduler noticed that something had changed, and tried again.

**Step 19.** Now a sign "keep out" on the same node.

```bash
kubectl taint node place-worker2 dedicated=reports:NoSchedule
```

The form is `key=value:effect`.

**Step 20.** Start four copies of a web server.

```bash
kubectl create deployment crowd --image=nginx:1.27-alpine --replicas=4
```

```bash
kubectl get pods -l app=crowd -o wide
```

**What you should see:** in the column `NODE`, all four are on `place-worker`. And `fast` is still running on `place-worker2`. `NoSchedule` stops only *new* Pods.

**Step 21.** Remove the sign. The minus at the end means "take it away".

```bash
kubectl taint node place-worker2 dedicated=reports:NoSchedule-
```

**What you should see:** `node/place-worker2 untainted`. The four Pods stay where they are. Nobody moves running Pods.

```bash
kubectl delete deployment crowd
```

### 6.5 Spread the copies

**Step 22.** Save this as `web.yaml`. It has three copies, and a strict rule: never two on the same node.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  app: web
              topologyKey: kubernetes.io/hostname
      containers:
        - name: web
          image: nginx:1.27-alpine
          resources:
            requests:
              cpu: 20m
              memory: 32Mi
            limits:
              memory: 128Mi
```

The long name `requiredDuringSchedulingIgnoredDuringExecution` has two halves. "Required during scheduling": the rule is strict when a place is chosen. "Ignored during execution": later, nobody is thrown out because of it.

```bash
kubectl apply -f web.yaml
```

```bash
kubectl get pods -l app=web -o wide
```

**Before you read on:** you have two workers and three copies. What do you expect?

**What you should see:** two are `Running`, on different nodes. The third is `Pending`. `kubectl describe pod` says `didn't match pod anti-affinity rules`. A third worker does not exist.

**Step 23.** "Share them equally" fits better here. In `web.yaml`, delete the whole part from `affinity:` to `topologyKey: kubernetes.io/hostname`. Write this in its place, at the same depth as `containers:`:

```yaml
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: web
```

`ScheduleAnyway` makes it a wish: "Share them equally, but if this is not possible, start them anyway." The strict form is `DoNotSchedule`.

**Step 24.** Delete the old Deployment, and create the new one.

```bash
kubectl delete deployment web
```

```bash
kubectl apply -f web.yaml
```

```bash
kubectl get pods -l app=web -o wide
```

**What you should see:** three Pods `Running`, usually two on one worker and one on the other.

Why did we delete it, and not only `apply`? The strict rule also works in the other direction. The *old* Pods say: "No other `web` next to me." So the new Pods would find no place, and the update would hang. In production, you would solve this without a gap, for example with one more node for a short time.

> 🔎 **Going deeper (optional, skip on first read): a trap with `DoNotSchedule`**
>
> The spread rule normally also counts nodes with a taint, such as the control plane. That node never gets a copy, so its number stays 0. With `maxSkew: 1` and `DoNotSchedule`, no worker may then have more than one copy, and the third Pod stays `Pending`. Two remedies: exclude the control plane with a node affinity, or write `nodeTaintsPolicy: Honor` into the rule.

### 6.6 Rules for a team

**Step 25.** Make a namespace for a team, with a quota.

```bash
kubectl create namespace team-a
```

```bash
kubectl create quota small --hard=requests.memory=256Mi,pods=5 -n team-a
```

**Step 26.** Start a Pod without numbers.

```bash
kubectl run one --image=registry.k8s.io/pause:3.10 -n team-a
```

**What you should see:** an error with `forbidden: failed quota: small: must specify requests.memory`. The quota counts memory. So every Pod must say how much it books.

**Step 27.** The same as a Deployment.

```bash
kubectl create deployment two --image=registry.k8s.io/pause:3.10 -n team-a
```

```bash
kubectl get deployment two -n team-a
```

**What you should see:** `created`, and then `0/1`. No error on your screen! And there is no Pod that you could ask. The reason is one level higher:

```bash
kubectl get events -n team-a | grep FailedCreate
```

There you find the same sentence as in Step 26. Remember this: **a Deployment without Pods? Look at the events.**

**Step 28.** Help the team with default numbers. Save this as `defaults.yaml`.

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: team-a
spec:
  limits:
    - type: Container
      defaultRequest:
        memory: 100Mi
      default:
        memory: 200Mi
```

`defaultRequest` fills in a missing request. `default` fills in a missing *limit*. The names are not very friendly, so many people mix them up.

```bash
kubectl apply -f defaults.yaml
```

**Step 29.** Start the Pod again. Then look at the quota.

```bash
kubectl run one --image=registry.k8s.io/pause:3.10 -n team-a
```

```bash
kubectl describe quota small -n team-a
```

**What you should see:** now the Pod is created. In the table, `requests.memory` is `100Mi` of `256Mi`. After some time, it may be `200Mi`. The Deployment from Step 27 tries again and again by itself, and now it is successful too.

**Step 30.** This was the last step in this namespace. Delete it with everything in it.

```bash
kubectl delete namespace team-a
```

### 6.7 Let the copies grow

**Step 31.** Install the Metrics Server. The file comes from its project.

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

**Step 32.** In `kind`, it needs one more switch. The Metrics Server asks each kubelet over a secure connection. In a practice cluster, the kubelets have certificates that nobody has officially signed. This switch says "accept them anyway". **It is for practice only.** In a real cluster, the certificates should be in order.

```bash
kubectl patch deployment metrics-server -n kube-system --type=json -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

(You can read this as: "Add one entry at the end of the list `args`.")

**Step 33.** Wait until it is ready.

```bash
kubectl rollout status deployment metrics-server -n kube-system --timeout=180s
```

**Step 34.** Ask for the first measurement.

```bash
kubectl top node
```

**What you should see:** CPU and memory of each node, *really used* this time. If you read `metrics not available yet` or `Metrics API not available`, wait one minute and try again. If it does not get better, Step 32 is probably missing.

**Step 35.** Now a program that has something to calculate. Save this as `calc.yaml`. The image comes from the Kubernetes project. For each visitor, it calculates for a moment.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: calc
spec:
  replicas: 1
  selector:
    matchLabels:
      app: calc
  template:
    metadata:
      labels:
        app: calc
    spec:
      containers:
        - name: calc
          image: registry.k8s.io/hpa-example
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              cpu: 300m
              memory: 256Mi
---
apiVersion: v1
kind: Service
metadata:
  name: calc
spec:
  selector:
    app: calc
  ports:
    - port: 80
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: calc
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: calc
  minReplicas: 1
  maxReplicas: 4
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

The third object is new. "Look at the Deployment `calc`. Keep between 1 and 4 copies. Each one should use about 50% of its CPU request." Here this is 50% of `100m`, so `50m`.

```bash
kubectl apply -f calc.yaml
```

```bash
kubectl rollout status deployment calc
```

If the Pod does not start, and you read `exec format error` or `no match for platform`, your computer has another kind of processor (for example a Mac with an Apple chip), and the image does not fit. Then read this section without typing, and go on with 6.8.

**Step 36.** Look at the autoscaler.

```bash
kubectl get hpa
```

**What you should see:** in the column `TARGETS` something like `cpu: 1%/50%`: 1% now, 50% wanted. In the first minute it says `<unknown>`, because there is no measurement yet. Ask again.

**Step 37.** Now the visitors. Save this as `visitors.yaml`. Two copies of a small program ask the Service again and again, without a break.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: visitors
spec:
  replicas: 2
  selector:
    matchLabels:
      app: visitors
  template:
    metadata:
      labels:
        app: visitors
    spec:
      containers:
        - name: visitor
          image: busybox:1.36
          command: ["sh", "-c", "while true; do wget -q -O- http://calc > /dev/null; done"]
```

You do not have to understand the line `command` completely. `while true; do … done` means "repeat this forever".

```bash
kubectl apply -f visitors.yaml
```

**Step 38.** Watch. `-w` means "keep showing me changes". Stop with `Ctrl+C`.

```bash
kubectl get hpa -w
```

**What you should see:** after one or two minutes, the percent value rises far above 50, and then `REPLICAS` grows, up to 4. For example:

```text
NAME   REFERENCE         TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
calc   Deployment/calc   cpu: 1%/50%     1         4         1          90s
calc   Deployment/calc   cpu: 290%/50%   1         4         1          2m30s
calc   Deployment/calc   cpu: 290%/50%   1         4         4          2m45s
```

Check it with the formula: 1 × (290 ÷ 50) = 5.8, rounded up 6. But the maximum is 4. So it stops at 4.

**Step 39.** The visitors go home.

```bash
kubectl delete deployment visitors
```

```bash
kubectl get hpa
```

**What you should see:** the percent value falls soon. The copies stay for about five more minutes. This patience is intended. You can go on with 6.8, and look again later.

### 6.8 Empty a node

**Step 40.** First remove the single Pods. No controller looks after them. If they were deleted from a node, nobody would start them again. So `drain` refuses to touch them.

```bash
kubectl delete pod too-big hog quiet fast
```

If one of them does not exist any more, `kubectl` says `NotFound`. That is fine.

**Step 41.** Make sure that `web` has three healthy copies.

```bash
kubectl get deployment web
```

**What you should see:** `3/3`.

**Step 42.** Now a budget that is too strict: of three copies, at least three must stay.

```bash
kubectl create poddisruptionbudget web --selector=app=web --min-available=3
```

```bash
kubectl get pdb
```

**What you should see:** `ALLOWED DISRUPTIONS` is `0`. (Ask again if you were very quick.)

**Step 43.** Try to empty the first worker. `--ignore-daemonsets`: some helpers run on every node and cannot move, so go on anyway. `--delete-emptydir-data`: temporary data of the Pods may be lost. `--timeout=40s`: give up after 40 seconds.

```bash
kubectl drain place-worker --ignore-daemonsets --delete-emptydir-data --timeout=40s
```

**What you should see:** other Pods may leave, but for `web` you read several times `Cannot evict pod as it would violate the pod's disruption budget`, and at the end an error because the time is over. The budget has done what it says. No copy of `web` has left. (If the command was successful at once, no copy of `web` was on this node. Then run `kubectl uncordon place-worker`, and use `place-worker2` in Steps 43 to 48.)

**Step 44.** Look at the nodes.

```bash
kubectl get nodes
```

**What you should see:** `place-worker` has the status `Ready,SchedulingDisabled`. `drain` has already closed the door, and it leaves it closed, even after a failure. Many people forget this.

**Step 45.** Make a better budget: one copy may be missing.

```bash
kubectl delete pdb web
```

```bash
kubectl create poddisruptionbudget web --selector=app=web --max-unavailable=1
```

**Step 46.** Again.

```bash
kubectl drain place-worker --ignore-daemonsets --delete-emptydir-data --timeout=180s
```

**What you should see:** `evicting pod …`, `pod/web-… evicted`, and at the end `node/place-worker drained`. If two copies were on this node, the second one had to wait until the replacement of the first one was ready. (You may read the message about the budget once or twice in between. That is normal now.) The Metrics Server may have moved too. Then `kubectl get hpa` shows `<unknown>` for a minute.

**Step 47.** Where are the copies now?

```bash
kubectl get pods -l app=web -o wide
```

**What you should see:** all three are on `place-worker2`. Now you could update `place-worker`, or restart it.

**Step 48.** Open the door again.

```bash
kubectl uncordon place-worker
```

Look at the Pods once more. They are still all on `place-worker2`. Nobody moves them back. If you want to spread them again, start new ones:

```bash
kubectl rollout restart deployment web
```

### 6.9 Clean up (at the very end)

The exercises in Sections 10 and 12 use this cluster. Do them first. Then:

```bash
kind delete cluster --name place
```

If you still have the cluster `shop`, go back to it with `kubectl config use-context kind-shop`.

---

### 6.10 Read along: the same questions at a company

> **You may skip this section on the first read.** Continue with Section 7.

At Paloma, there are two clusters. The part `KUBECONFIG=…` at the beginning of a command chooses one: `config2` is production, and `config3` is the lab.

**1. How full are the nodes?** First the bookings, and then the real use.

```bash
KUBECONFIG=~/.kube/config2 kubectl describe node knode-02 | grep -A 8 "Allocated resources"
KUBECONFIG=~/.kube/config2 kubectl top node
```

```text
  Resource           Requests      Limits
  --------           --------      ------
  cpu                2950m (73%)   6 (150%)
  memory             5870Mi (76%)  9100Mi (118%)
```

If all nodes are booked to 90%, nobody can empty one of them. Its Pods would not fit on the others. So leave some room.

**2. Compare bookings and real use of the Pods.**

```bash
KUBECONFIG=~/.kube/config2 kubectl top pod -n mart-app --containers --sort-by=memory
```

**3. Who is waiting, and why?**

```bash
KUBECONFIG=~/.kube/config2 kubectl get pods -A --field-selector=status.phase=Pending
KUBECONFIG=~/.kube/config2 kubectl describe pod <pod> -n mart-app | tail -15
```

**4. Rules, signs, autoscalers and budgets.**

```bash
KUBECONFIG=~/.kube/config2 kubectl describe node knode-02 | grep -E "Taints:|MemoryPressure|DiskPressure"
KUBECONFIG=~/.kube/config2 kubectl get resourcequota,limitrange -n mart-app
KUBECONFIG=~/.kube/config2 kubectl get hpa,pdb -A
```

**5. Is the Metrics Server healthy?** The last column must be `True`.

```bash
KUBECONFIG=~/.kube/config2 kubectl get apiservices | grep metrics
```

**6. Maintenance.** `--dry-run=server` shows who would have to move, and changes nothing.

```bash
KUBECONFIG=~/.kube/config2 kubectl drain knode-03 --ignore-daemonsets --delete-emptydir-data --dry-run=server
KUBECONFIG=~/.kube/config2 kubectl drain knode-03 --ignore-daemonsets --delete-emptydir-data
KUBECONFIG=~/.kube/config2 kubectl uncordon knode-03
```

Paloma has a special rule here. One node holds the public address of the gateway. If it is this one, first take away its label `apisix.paloma.example/l2`. Then the address moves to another node, and only after that the node may be emptied.

**7. Old evicted Pods.** They only stay in the list as a memory. Look at them first, because failed Jobs are deleted by this command too.

```bash
KUBECONFIG=~/.kube/config3 kubectl get pods -n mart-app --field-selector=status.phase=Failed
KUBECONFIG=~/.kube/config3 kubectl delete pods -n mart-app --field-selector=status.phase=Failed
```

### 🔎 Going deeper (optional, read along): the numbers of Linux itself

On the node, Linux keeps a folder for each container, a **cgroup** (Lesson 0006). In it are the real limits.

```bash
sudo crictl ps --name apisix
sudo crictl inspect <container-id> | grep -i cgroupsPath
cat /sys/fs/cgroup/<folder>/cpu.max
cat /sys/fs/cgroup/<folder>/cpu.stat
cat /sys/fs/cgroup/<folder>/memory.events
```

* `cpu.max`: `max 100000` means "no CPU limit". `50000 100000` means 50 of every 100 milliseconds, so `500m`.
* `cpu.stat`: compare `nr_throttled` with `nr_periods`. If more than a few percent of the windows were throttled, and customers wait for this program, talk about the CPU limit.
* `memory.events`: the line `oom_kill` counts how often something was killed here.

The kernel also writes a log entry, and each process has its number for emergencies:

```bash
sudo journalctl -k | grep -i "Killed process"
cat /proc/<pid>/oom_score_adj
```

### Advanced (optional): one table for all Pods

```bash
kubectl get pods -A -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass,NODE:.spec.nodeName
```

```bash
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
```

Everything in these tables is also in `kubectl describe`. The tables are nice when you want to compare many objects.

---

## 7. Config Line by Line

### 7.1 The numbers

```yaml
resources:
  requests:
    cpu: 250m
    memory: 512Mi
  limits:
    memory: 2560Mi
```

These are the real numbers of the gateway at Paloma.

* `requests.cpu: 250m`: the scheduler keeps a quarter of a core free. It is also its share when the node is busy.
* `requests.memory: 512Mi`: normally, the program uses about 325 MiB. So there is some room.
* `limits.memory: 2560Mi`: the highest value in 30 days was 841 MiB. The limit is far above it. It is only there to stop a real leak.
* There is no `limits.cpu`. That is on purpose. Every customer waits for this program.
* The class is `Burstable`, because request and limit are not equal.

### 7.2 A quota and its partner

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-quota
  namespace: mart-app
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.memory: 16Gi
    pods: "20"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: team-defaults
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
        memory: 64Mi
      max:
        memory: 4Gi
```

* `hard`: borders for the whole namespace. All Pods together may book 4 cores and 8 GiB.
* The quota counts three numbers of each container: CPU request, memory request and memory limit. So the LimitRange must have a default for all three. Compare them!
* **A trap:** suppose that somebody adds `limits.cpu: "8"` to the quota. The LimitRange has no default for a CPU limit. From now on, every new Pod without a CPU limit is refused. So change both objects together, or do not count CPU limits at all.
* `min` and `max`: the smallest and the largest value for one container.

### 7.3 Autoscaler and budget

The HPA in Step 35 has these parts:

* `scaleTargetRef`: whose copies should change.
* `minReplicas`, `maxReplicas`: the borders. For an important program, the minimum should be at least 2.
* `averageUtilization: 50`: percent of the *request*, as an average over all copies.

With `behavior`, you can change its patience. 300 seconds is the default:

```yaml
behavior:
  scaleDown:
    stabilizationWindowSeconds: 300
```

A budget as a file looks like this:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app: web
```

* `maxUnavailable: 1`: one may be missing. The alternative is `minAvailable`. You may use only one of the two.
* `selector`: for which Pods. It must fit to the labels of the *Pods*.

`maxUnavailable: 1` is often the better choice. It still fits when the number of copies changes.

### 🔎 Going deeper (optional, skip on first read): a gateway with all placement rules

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

* `PriorityClass`: this Pod is more important than others. The number has no unit. Only larger or smaller counts.
* `nodeAffinity` with `DoesNotExist`: only nodes that do *not* have the label of the control plane.
* Several entries in `nodeSelectorTerms` mean "or". Several `matchExpressions` in one entry mean "and".
* `tolerations`: the pass for nodes with the sign `dedicated=gateway:NoSchedule`.
* `ephemeral-storage`: booked disk space for logs and temporary files.

### 🔎 Going deeper (optional, use it like a dictionary): the fields in detail

```text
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

```text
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

```text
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

```text
FIELD: .spec.tolerations[*] and Node .spec.taints[*]
TYPE: Array of Toleration / Taint objects
MEANING: Node taints repel Pods; Pod tolerations permit (but do NOT attract) a Pod to schedule onto a tainted node.
EXPECTED VALUES: operator: "Equal" (matches key+value) or "Exists" (matches key, or all taints if key omitted); effect: "NoSchedule", "PreferNoSchedule", or "NoExecute" (with optional tolerationSeconds).
EXAMPLE: { key: "dedicated", operator: "Equal", value: "db", effect: "NoSchedule" }
WHY IT EXISTS: Dedicates nodes to special workloads (DBs, GPUs) and automatically pushes Pods off unhealthy nodes. (A cordoned node only refuses new Pods.)
OPERATIONAL USE: Always pair a taint + toleration with nodeAffinity if you want your Pod ONLY on that tainted node.
OUTPUT INTERPRETATION: "kubectl describe node" lists active taints (e.g., node.kubernetes.io/disk-pressure:NoSchedule).
TROUBLESHOOTING: Pending with "had untolerated taint" -> Either remove the unexpected node taint (like disk-pressure) or add the matching toleration.
RELATED FIELDS: Node .spec.unschedulable, .spec.affinity.nodeAffinity
```

```text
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

```text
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

```text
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

```text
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

```text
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

```text
FIELD: .spec.targetRef and .spec.updatePolicy.updateMode (VerticalPodAutoscaler — Third-Party Add-On CRD)
TYPE: CrossVersionObjectReference / String
MEANING: Points VPA to a Deployment/StatefulSet and sets whether VPA only advises or actively evicts and resizes Pods.
EXPECTED VALUES: updateMode: "Off" (recommend only), "Initial" (apply only on Pod start), "Recreate" (evicts running Pods to resize), "InPlaceOrRecreate" (tries to resize without a restart, and evicts only if needed). "Auto" is an old, deprecated name for this.
EXAMPLE: updateMode: "Off"
WHY IT EXISTS: Helps engineers discover true CPU and memory requests from historical usage instead of guessing.
OPERATIONAL USE: Run VPA with updateMode: "Off", read "kubectl describe vpa <name>" Recommendations, then commit tuned values to Git.
OUTPUT INTERPRETATION: Recommendation shows Lower Bound, Target, Upper Bound, and Uncapped Target.
TROUBLESHOOTING: Pods randomly restarting during quiet periods -> VPA is in Auto/Recreate mode! Never run VPA Auto + HPA on the same CPU/memory metric.
RELATED FIELDS: .spec.resourcePolicy.containerPolicies[*]
```

```text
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

## 8. What Can You Change?

"Blast radius" means: how much breaks if this value is wrong?

| Setting | Where | Default | Blast radius |
| :--- | :--- | :--- | :--- |
| Requests and limits | Pod template | None | **Medium.** A change replaces all Pods of this Deployment |
| Node label | `kubectl label node` | Only the built-in ones | **High** if other things depend on it, like the address of the gateway |
| Taint | `kubectl taint node` | Only on the control plane | **High.** With `NoExecute`, running Pods must leave |
| Strict or soft placement | Pod template | No rule | **Medium.** Too strict: Pods wait forever |
| `maxReplicas` | HPA | You must set it | **Medium.** Too high: the cluster gets full |
| Budget | PDB | No budget | **Medium.** Too strict: nobody can do maintenance |
| Quota | Namespace | No quota | **High** for the team. Too small: no new Pods, also in an emergency |
| Borders for eviction | Kubelet | Memory: 100 MiB free, disk: 10% free | **High.** For all Pods of the node |

---

## 9. Troubleshooting

### Story 1: "Who has to go first?"

**What you see.** Nothing is broken. During a check, somebody asks: if this node runs out of memory tonight, which Pod is stopped first?

**How to find it.**

```bash
KUBECONFIG=~/.kube/config2 kubectl describe pod -n apisix | grep -E "^Name:|QoS Class:"
```

You see `BestEffort` for the gateway. Every customer of the whole company comes through this program.

**What is happening.** The chart did not set any numbers, and nobody noticed. The limits of the other programs on this node were about 141% of its memory. So a full node was quite possible.

**The fix.** The team looked at 30 days of measurements. Then they wrote the numbers that you know from Section 7.1. The class is now `Burstable`, and the memory is really booked.

**How to avoid it.** Put a LimitRange into each namespace. And look for `BestEffort` from time to time, above all for programs that came with a chart.

### Story 2: "The update failed, but everything works"

**What you see.** `helm upgrade --wait` ends after 10 minutes with `context deadline exceeded`. (Helm installs prepared packages. Lesson 0014 explains it.) But the website answers, and the Pods are healthy.

**What is happening.** There are four copies, four suitable nodes, and the strict rule "never two on one node". An update normally starts one *additional* Pod first. But there is no fifth node. So this Pod waits, until an old one has gone. The nodes are then updated one after the other. This took 14 minutes, and Helm waited only for 10.

**How to find it.**

```bash
KUBECONFIG=~/.kube/config2 kubectl rollout status deploy/apisix -n apisix
```

```bash
KUBECONFIG=~/.kube/config2 kubectl get pods -n apisix -o wide
```

You see one `Pending` Pod, and Pods of different ages.

**The fix.** Wait. The update comes to an end by itself.

**How to avoid it.** Give Helm more time (`--timeout 20m`). Or tell the Deployment not to start additional Pods: `maxSurge: 0` and `maxUnavailable: 1` (Lesson 0007). Then an old Pod leaves first, and its place is free.

### Story 3: "The server is bored, but my Pod gets no place"

**What you see.** A new Pod in the lab stays `Pending`. The reason is `Insufficient memory`. But `kubectl top node` shows a lot of free memory.

**What is happening.** The scheduler counts bookings, not real use. In the lab, 92% of the memory was booked. A database had three copies there, with the large numbers of production.

**How to find it.** Compare the two views:

```bash
KUBECONFIG=~/.kube/config3 kubectl describe node | grep -A 8 "Allocated resources"
```

```bash
KUBECONFIG=~/.kube/config3 kubectl top pod -A --sort-by=memory
```

**The fix.** Two copies of the database are enough for a lab. This freed the booked memory at once.

**How to avoid it.** Do not copy the numbers of production into a small cluster. Keep them separate for each environment (Lesson 0014 shows how).

### If you see this, look there

| What you see | What it means, and where to look |
| :--- | :--- |
| `Insufficient cpu` or `Insufficient memory` | Too much is booked. `kubectl describe node`, part "Allocated resources" |
| `untolerated taint` | A sign on the node. Is it intended, or is it `disk-pressure`? |
| `didn't match Pod's node affinity/selector` | A label is missing, or it is misspelled. `kubectl get nodes --show-labels` |
| `didn't match pod anti-affinity rules` | More copies than suitable nodes |
| `OOMKilled`, exit code `137` | The memory limit is too low, or the program has a leak |
| Exit code `137`, but the reason is `Error` | Probably it did not end in time after the polite signal (Lesson 0007) |
| Slow answers, but little CPU use | Perhaps throttling. Is there a CPU limit? |
| `<unknown>` in `kubectl get hpa` | No Metrics Server, no CPU request, or you must wait a minute |
| A Deployment with `0` Pods and no error | A quota? Look at the events |
| `drain` does not come to an end | `kubectl get pdb -A`, column `ALLOWED DISRUPTIONS` |
| `cannot delete Pods that declare no controller` | A single Pod is on the node. Does anybody still need it? |
| After maintenance, one node stays empty | Did somebody forget `uncordon`? |

---

## 10. Callouts

### ⚠️ Exam Alert

* `Guaranteed` needs CPU *and* memory, request equal to limit, in *every* container. One missing number, and the Pod is `Burstable`.
* If you write only a limit, Kubernetes uses the same number as the request.
* A toleration allows. It does not attract.
* The percent value of an HPA is the percent of the *request*.

### 🧠 Retrieval Practice

Answer without looking.

1. Who uses the request, and who uses the limit?
2. What happens at the CPU limit, and what happens at the memory limit?
3. Which four things does an HPA need?
4. Why does a node stay almost empty after `uncordon`?

### ⚡ Common Mistake

* Writing no numbers, "because the server has enough memory".
* Looking at `kubectl top` to understand why a Pod is `Pending`. The scheduler does not look there.
* Creating a budget that allows zero.
* Forgetting `uncordon` after a failed `drain`.

### 📋 Key Concept

**Requests decide where a Pod may start. Limits decide what happens to it while it runs.** Most surprises come from mixing up these two.

### 💡 Pro Tip

Before you change a number, write down three values: the request, the normal use, and the highest use of the last weeks. With these three, the discussion in the team takes two minutes. Without them, everybody guesses.

### 🔬 Hands-On Exercise

Use the cluster `place` and the folder `~/devops-lab/0012`. If the cluster is gone, repeat Steps 1 to 6.

1. Change `hog.yaml`, so that the Pod gets the class `Guaranteed` and still ends with `Completed`.
2. Put the sign `team=blue:NoSchedule` on `place-worker`. Start a Pod with the matching pass that also runs on exactly this node.
3. Take the sign away again.
4. Look at the bookings of `place-worker2`. How much CPU is booked?

**Answers:**

1. Four numbers, and each request equal to its limit. For example, `cpu: 50m` and `memory: 300Mi` in both places. Delete the old Pod if it still exists, apply the file, and check with `kubectl describe pod hog | grep "QoS Class"`.
2. `kubectl taint node place-worker team=blue:NoSchedule`. The Pod needs two things. The pass alone is not enough, because it could also land on `place-worker2`:

   ```yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: blue
   spec:
     nodeSelector:
       kubernetes.io/hostname: place-worker
     tolerations:
       - key: team
         operator: Equal
         value: blue
         effect: NoSchedule
     containers:
       - name: app
         image: registry.k8s.io/pause:3.10
   ```

   If it stays `Pending`, read the events. Perhaps `place-worker` is still closed from Step 43. Then run `kubectl uncordon place-worker`.
3. `kubectl taint node place-worker team=blue:NoSchedule-`
4. `kubectl describe node place-worker2 | grep -A 8 "Allocated resources"`, the line `cpu`.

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
| Close a node, without moving anybody | `kubectl cordon <n>` |
| See the autoscaler work | `kubectl get hpa -w` |

---

## 12. Exercises

### A. Knowledge check

1. A node uses only 25% of its memory. Still, a new Pod is refused with `Insufficient memory`. Explain this to a friend who knows hotels.
2. Why does a quota often belong together with a LimitRange?
3. Why can strict anti-affinity make updates slow, even if there are exactly as many nodes as copies?

### B. Predict before you run

1. A Deployment has 3 copies, and a budget says `minAvailable: 3`. You run `kubectl drain` for a node with one of them. What happens?
2. A Pod has two containers. The first has equal requests and limits for CPU and memory. The second has equal numbers for memory, a CPU request of `50m`, and no CPU limit. Which class does the Pod get?
3. An HPA has 4 copies now. They use 30% on average, and 60% is wanted. The minimum is 1. How many copies does it want?

### C. Read this file

```yaml
spec:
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

1. Does the first part guarantee that the Pod lands on the node with the sign `dedicated=banking:NoSchedule`?
2. There are four suitable nodes. Two of them already have one copy each, and the other two have none. Where may the third copy go? Why?

### D. Troubleshooting

You create an HPA for `mart-profit`. After five minutes, it still says `<unknown>/65%`. `kubectl top pod` shows real numbers for this program.

* Hint 1: is the Metrics Server the problem?
* Hint 2: percent of what?

### E. Challenge

Write a file `checkout.yaml` for your practice cluster:

1. A Deployment `checkout` with 3 copies of `nginx:1.27-alpine`. Requests: `50m` CPU and `32Mi` memory. Limit: `128Mi` memory, and no CPU limit.
2. The copies should be shared equally over the nodes, as a wish.
3. A budget: one copy may be missing.
4. An autoscaler between 3 and 6 copies, at 70% CPU.

Apply it, and check it with `kubectl get deployment,pdb,hpa`.

### F. Can you do this now?

* [ ] I can explain request and limit with the hotel.
* [ ] I can read the reason why a Pod is `Pending`.
* [ ] I know the difference between throttling and `OOMKilled`.
* [ ] I can name the class of a Pod from its numbers.
* [ ] I know why a toleration is not enough to reserve a node.
* [ ] I can find out why an HPA shows `<unknown>`.
* [ ] I can empty a node and open it again.

### Quiz

**Question 1.** A web program sometimes answers very slowly when many customers come at once. Its average CPU use is low. The CPU request is `200m`, and the CPU limit is `300m`. The counter for throttling grows quickly. What helps?
* A) Raise the CPU request to `300m`, and keep the limit.
* B) Remove the CPU limit, or raise it clearly, and keep the request.
* C) Make the memory request equal to the memory limit.
* D) Forbid two copies on the same node.

**Question 2.** A node should run *only* the Pods of the reporting team, and these Pods should run *only* there. What do you need?
* A) A taint on the node
* B) A taint on the node, and a toleration in the Pods
* C) A taint and a label on the node, and a toleration and a `nodeSelector` in the Pods
* D) A quota for the namespace of the team

**Question 3.** A Pod is `OOMKilled` again and again. The node has plenty of free memory. What is true?
* A) The scheduler has chosen the wrong node.
* B) The container has reached its own memory limit.
* C) The memory request is too large.
* D) A PodDisruptionBudget has removed it.

---

### Answer Key

**A1.** The booking desk looks only into the book, and not into the rooms. Almost all beds are *booked*, although most guests are not there. The new guest needs a booking too, and there is not enough left. The remedy: the others should book only what they really need.

**A2.** If a quota counts a number, every new Pod must have this number. Otherwise it is refused. The LimitRange fills in the missing number, so forgetful people are not blocked.

**A3.** An update normally starts one additional Pod first. But each node already has a copy, and two are forbidden. So the new Pod must wait until an old one has gone. The nodes are updated one after the other.

**B1.** `ALLOWED DISRUPTIONS` is `0`. `drain` closes the node for new Pods. Then it tries again and again to move the copy, and it is refused each time. It ends only when you stop it, when its timeout is over, or when the budget changes.

**B2.** `Burstable`. For `Guaranteed`, every number must be there in every container. One CPU limit is missing.

**B3.** 4 × (30 ÷ 60) = 2. It wants two copies. But it waits for some minutes before it goes down.

**C1.** No. It is a pass, and not a ticket. The Pod may go there, but also to any other suitable node.

**C2.** To one of the two empty nodes. If it went to a node that already has one, the fullest would have 2 and the emptiest 0. The difference would be 2, and `maxSkew: 1` allows only 1. `DoNotSchedule` makes the rule strict.

**D.** The Metrics Server works, because `top` shows numbers. But the Pods have no CPU *request*. The HPA wants to calculate "percent of the request", and there is nothing to divide by. Add `requests.cpu` to the Deployment. New Pods start, and after about a minute the value appears.

**E.** One possible solution:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout
spec:
  replicas: 3
  selector:
    matchLabels:
      app: checkout
  template:
    metadata:
      labels:
        app: checkout
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app: checkout
      containers:
        - name: checkout
          image: nginx:1.27-alpine
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              memory: 128Mi
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: checkout
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app: checkout
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: checkout
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: checkout
  minReplicas: 3
  maxReplicas: 6
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

You should see `3/3`, `ALLOWED DISRUPTIONS 1`, and after a minute a percent value in the HPA. If it stays `<unknown>`, did you install the Metrics Server (Steps 31 to 33)?

One more thought for real life: if an HPA changes the number of copies, leave `replicas` out of your file. Otherwise each `apply` sets the number back to 3 for a moment.

**Quiz 1: B.** The limit slows the program down in short moments. The average hides this.
* *Why not A?* The border stays at `300m`, so the throttling stays too.
* *Why not C?* This is about memory. The problem is processor time.
* *Why not D?* The copies would be on different nodes, but each one would still have the same limit.

**Quiz 2: C.** The taint and the toleration keep the others out. The label and the `nodeSelector` bring the team's Pods in.
* *Why not A?* Then nobody can go there, not even the reporting team.
* *Why not B?* The others stay out. But the Pods of the team may also land on other nodes.
* *Why not D?* A quota limits the amount. It does not choose a node.

**Quiz 3: B.** The limit belongs to the container. Free memory of the node does not help.
* *Why not A?* On every node, the same limit would apply.
* *Why not C?* A large request can stop a Pod from starting. It does not kill it.
* *Why not D?* A budget protects Pods. It never removes one.

---

## Where to go next

You now know how Kubernetes runs programs, connects them, protects them, and gives them a place. **Lesson 0013** goes back to the beginning of the way: how does your code become an image, all by itself, after every `git push`?

`drain` comes back in Lesson 0015, together with the updates of whole clusters. Lesson 0032 shows what else helps when too many visitors come.

## Further reading

* Kubernetes documentation (kubernetes.io/docs): "Resource Management for Pods and Containers", "Assigning Pods to Nodes", and "Horizontal Pod Autoscaling".
* Brendan Burns, Joe Beda, Kelsey Hightower: *Kubernetes: Up and Running*, the chapter "Pods" (the part about resource management), and the chapter "ReplicaSets" (the part about autoscaling). The book is from 2019. Its idea is still right, but use `autoscaling/v2` today.
