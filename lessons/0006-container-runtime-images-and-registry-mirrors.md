# Lesson 0006: Container Runtime, Images, Registry Mirrors & Node Operations

---

## Before you start

In Lesson 0005 the kubelet said to someone: "Please start this container." In this lesson you meet that someone. You also learn why an image
sometimes does not arrive.

**After this lesson you will be able to:**

* Explain what a container runtime does, and why Kubernetes needs one.
* Follow an image from the registry to a running process on a node.
* Tell the common image errors apart: not found, not allowed, not reachable.
* Choose between a tag and a digest, and between the three pull policies.
* Look at containers directly on a node with `crictl`.
* Recognise a node that is short of disk or memory.

**Lessons to read first:** Lesson 0003 (images, layers, tags, registries), Lesson 0004 (`describe`, events) and Lesson 0005 (kubelet).

**How to split it:**

* **First sitting:** Sections 1, 2, 3.1 and 3.2, then the hands-on 6.1 and 6.3.
* **Second sitting:** 3.3 to 3.6, then 6.2, and the tree in Section 4.
* **Third sitting:** 3.7, Sections 7.0 to 7.2, the stories in Section 9, and the exercises.
* **Skip on the first read:** all 🔎 blocks, and the parts marked "read along".

**For practice** you need Docker and the `kind` cluster from Lesson 0004. Section 6.1 checks it, and creates it if it is missing. Commands for `knode-02`,
`knode-03` and so on belong to our example company. You only read them.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Container runtime** | The program on each node that fetches images and starts containers |
| **containerd** | A very common container runtime. Say "container-dee" |
| **CRI** | Container Runtime Interface: the common language between the kubelet and any runtime |
| **runc** | The small tool that starts the actual Linux process |
| **OCI** | Open Container Initiative: the group that wrote the common rules for images |
| **Pull** | To fetch an image from a registry |
| **Registry mirror** | A nearby copy of a registry. Also called a cache |
| **Digest** | The fingerprint of an image, such as `sha256:9f86...` |
| **Pull policy** | The rule that says when to ask the registry again |
| **Pull secret** | A stored login for a private registry |
| **Pause container** | A tiny container that holds the network of a Pod |
| **Node condition** | A health sign of a node, such as `Ready` or `DiskPressure` |
| **Garbage collection (GC)** | Automatic cleaning of things that nobody uses |
| **Eviction** | The kubelet removes a Pod, because the node is in trouble |

---

## 1. What Is It?

### The picture to keep in your head

Think of a theatre.

* The **scheduler** decides in which theatre a play is shown.
* The **kubelet** is the stage manager of that theatre. The stage manager has the plan, but does not build anything.
* The **container runtime** is the stage crew. The crew fetches the scenery from the store, sets it up, and opens the curtain.

Without a crew, the plan stays on paper.

### The definition

The **container runtime** is the program on each node that does the practical work:

1. It fetches the image from the registry.
2. It prepares the files for the container.
3. It starts the process, and keeps it in its box.

Kubernetes itself never starts a process. The kubelet asks the runtime. They talk in a fixed language, the **CRI** (Container Runtime Interface).
Because the language is fixed, you may choose the runtime. The most common one is **containerd**.

```
+-------------------------------------------------------------------------+
|                    FROM YAML TO A RUNNING LINUX PROCESS                 |
|                                                                         |
|  kubectl apply ──> kube-apiserver ──> kube-scheduler picks "knode-03"   |
|                                              │                          |
|                                              ▼                          |
|                                     kubelet on knode-03                 |
|                                              │  (CRI over a             |
|                                              ▼   local socket)          |
|                                         containerd                      |
|                                    ┌─────────┴─────────┐                |
|                                    ▼                   ▼                |
|                             1. Fetch the image   2. Prepare the Pod's   |
|                                (mirror first)       network ("pause")   |
|                                    │                   │                |
|                                    └─────────┬─────────┘                |
|                                              ▼                          |
|                                            runc                         |
|                                   3. Starts your app                    |
+-------------------------------------------------------------------------+
```

**In words:** read from the top down. You already know the first line from Lesson 0005. Then the kubelet on the chosen node calls containerd. containerd does
two things: it fetches the image, and it prepares a network for the Pod. Then a small tool named **runc** starts your program. A **socket** is a door for
programs on the *same* computer. It looks like a file. Here it is `/run/containerd/containerd.sock`.

### Where will you meet it?

Most days you will not think about the runtime at all. You meet it when a Pod shows `ImagePullBackOff`, when it hangs in `ContainerCreating`, or when a node
says `DiskPressure`. These three are among the most common problems in the daily life of a cluster.

---

## 2. Why Do We Use It?

### Why is there a separate runtime?

In the beginning, Kubernetes used Docker for this job. But Docker does many things that a cluster does not need. It builds images, it has its own networks,
and it has a friendly command line for people. Kubernetes needs only the engine, not the whole car.

containerd is that engine. Docker itself uses containerd inside. So Kubernetes began to talk to the engine directly.

```
BEFORE (Kubernetes v1.23 and older, with "dockershim"):
kubelet ──> dockershim (a translator inside the kubelet) ──> Docker ──> containerd ──> runc

AFTER (Kubernetes v1.24 and newer):
kubelet ──> CRI ──> containerd ──> runc
```

**In words:** the upper way has two extra stations. The **dockershim** was a translator that the Kubernetes project had to maintain. A shim is a thin piece
that fills a gap. It was removed in version 1.24. The lower way is shorter, and less can break.

### Does Kubernetes no longer support Docker?

You may have read this headline. It frightened many people, and it is misleading.

* **Images that you build with Docker work as before.** They follow the common OCI rules, and every runtime understands them. In Lesson 0004 you did exactly
  this.
* What changed: on a cluster node you normally find no `docker` command. You use `crictl` there. Section 6 shows it.

### What a good setup gives you

1. **A small, stable engine** on each node.
2. **Images that arrive even when the internet is slow or blocked.** A mirror in your own network keeps a copy. Our example company Paloma does this for all
   public registries.
3. **A choice of runtime for special cases.** A 🔎 block at the end of Section 3 shows it.

### When does this knowledge matter most?

* **`ImagePullBackOff` or `ErrImagePull`**: the image does not arrive.
* **`ContainerCreating` for minutes**: something between the image and the start hangs.
* **A node is `NotReady`, or has `DiskPressure` or `MemoryPressure`**: the node itself is ill.

### When can you ignore it?

If a cloud company runs your nodes, it also looks after containerd. Then learn the image errors and the pull policies, and leave the inside of the node to
them.

---

## 3. How Does It Work?

### 3.1 From an image to a process

Four words describe the way. Think of a frozen meal.

| Step | Word | Frozen meal | In the runtime |
| :---: | :--- | :--- | :--- |
| 1 | **Image** | The closed box in the freezer | Read-only layers, stored once on the node |
| 2 | **Snapshot** | The meal on a plate, with room for your own salt | The layers put together, plus one thin writable layer |
| 3 | **Container** | The note: "heat at 180 degrees, with this sauce" | The description: which command, which variables, which limits |
| 4 | **Task** | The meal in the oven, hot | The living process |

You know the layers from Lesson 0003. If five services use the same base layer, the node stores that layer only once.

Why should you care that steps 3 and 4 are different things? Because after a crash the *task* is gone, but the *container* may still be there for a while. That
is why `kubectl logs --previous` can show you the last words of a crashed program.

### 3.2 The pause container: who holds the address?

In Lesson 0004 you learned that a Pod has one IP address, and that all its containers share it. Now a question: if your app crashes and starts again, why does
the Pod keep its address?

Because somebody else holds it. Before your app starts, containerd starts a very small container named **pause**. It does nothing. It only sits there and keeps
the network of the Pod open.

```
Step 1: The kubelet asks for a "Pod sandbox" (an empty, prepared Pod).
Step 2: containerd starts the pause container.
        • The network plugin gives it an IP address.
        • pause keeps this network open.
Step 3: containerd starts your app inside the same network.
Step 4: Your app crashes and starts again.
        • pause is still there, so the address stays the same.
```

**In words:** pause is like a friend who keeps your table in a café while you fetch the coffee. You can go and come back several times. The table is still
yours.

👉 **Now try 6.1 and 6.3.** You will stop a container from below, and see that the address survives.

### 3.3 Tag or digest: which version is it really?

From Lesson 0003 you know the two ways to name a version:

* A **tag**, such as `:v2.4.1` or `:latest`, is a sticky note. Somebody can move it to another image.
* A **digest**, such as `@sha256:4b825dc6...`, is a fingerprint. It always means exactly one image.

With `:latest`, two nodes can run different code under the same name. One fetched it on Monday, the other on Tuesday. Then "it fails sometimes", and nobody
knows why.

A good rule: use a new, clear tag for every build, and never move it. If you want to be completely sure, use the digest.

`kubectl describe pod` shows both. `Image:` is what you *asked for*. `Image ID:` is what *really runs*, with its digest. When old code seems to run, compare the
`Image ID`.

### 3.4 Pull policy: when to ask the registry again

The node may already have the image. Should it ask the registry anyway? The field `imagePullPolicy` decides.

| Policy | In plain words | If the registry is down |
| :--- | :--- | :--- |
| `IfNotPresent` | "Use the copy in the cupboard. Go to the shop only if there is none." | Starts, if the copy is there |
| `Always` | "Before each start, call the shop and ask if there is a newer one." | **Does not start**, even with a copy in the cupboard |
| `Never` | "Never go to the shop." | Starts, if the copy is there |

`Always` does not download everything each time. It compares the digest, and takes the copy if nothing changed. But it must reach the registry.

If you write nothing, Kubernetes chooses for you:

* The tag is `:latest`, or there is no tag → `Always`
* Any other tag, or a digest → `IfNotPresent`

This is one more reason for clear tags. With them, your Pods can start again on the same node even on the day when the registry has a problem.

### 3.5 Private registries: showing your ticket

Company images are not public. The node must log in. The login is stored in a **Secret** in the cluster, and the Pod points to it with the field
`imagePullSecrets`. (A Secret is an object for confidential values. Lesson 0011 explains it.)

Two facts explain most problems here:

1. **A Secret belongs to one namespace.** A Pod in `mart-banking` cannot use a Secret in `mart-app`. It needs its own copy.
2. **The Pod must point to it.** A Secret that exists, but that nobody mentions, does nothing.

At Paloma this Secret is named `gitlab-regcred`. "regcred" is short for "registry credentials".

### 3.6 Registry mirrors: a shop around the corner

Imagine that every household orders each egg from a farm 500 kilometres away. It is slow. When the road is closed, nobody has breakfast. A shop around the corner
solves this. It orders once, and serves the whole street.

A **registry mirror** is that shop. It stands in your own network, fetches an image once, and gives it to every node.

This is useful everywhere, because of speed and download limits. In some networks it is necessary. Paloma's servers cannot reach several foreign registries at
all. So the nodes ask mirrors such as `cache.k8s.paloma.example` first.

```
A Pod asks for: registry.k8s.io/pause:3.10
   │
   ▼
containerd looks for a file for this registry:
/etc/containerd/certs.d/registry.k8s.io/hosts.toml
   │
   ├── The file names a mirror ──> ask the mirror first ──> ✅ the image arrives
   │
   └── No file, or the mirror does not have it ──> ask the original registry
```

**In words:** on each node there is a folder with one subfolder for each registry. In it, a small file says: "try this address first." The YAML of your app does
not change. It still says `registry.k8s.io/pause:3.10`.

**The most important sentence about mirrors: this file exists separately on every node.** If five nodes have it and the sixth does not, everything works, except
when a Pod lands on the sixth. "It fails only on one node" is the typical sound of this mistake.

👉 **Now try 6.2.** You will cause three different image errors, and learn to tell them apart.

### 3.7 When the node itself is ill

The kubelet reports the health of its node. These signs are called **conditions**.

| Condition | Healthy | What it means if it is not |
| :--- | :---: | :--- |
| `Ready` | `True` | The kubelet reports a problem (`False`), or nobody has heard from it for a while (`Unknown`) |
| `MemoryPressure` | `False` | Memory is almost used up |
| `DiskPressure` | `False` | The disk is almost full |
| `PIDPressure` | `False` | Too many processes are running |

Be careful: for `Ready`, `True` is good. For the other three, `False` is good.

What does the kubelet do when space gets short? It tidies up, like a careful host:

1. When the disk is more than 85% full, it deletes images that nobody uses, until it is at 80%. This is **garbage collection**.
2. If space or memory still runs out, it removes Pods. This is **eviction**. Pods that never said how much they need are among the first to go (Lesson 0012
   explains the order).
3. The node takes no new Pods until it is better.

An evicted Pod is not repaired. Its Deployment creates a new one, on a healthier node.

👉 **Now try** `kubectl describe node shop-control-plane` in your practice cluster, and find the block `Conditions:`.

---

### 🔎 Going deeper (optional, skip on first read): who does what inside containerd

```mermaid
flowchart LR
    kub["kubelet"] -->|"CRI over a local socket"| ctd["containerd"]
    ctd -->|"1. Pull and unpack layers"| img["Content store and OverlayFS snapshots"]
    ctd -->|"2. Create sandbox and container"| shim["containerd-shim-runc-v2"]
    shim -->|"3. Start the process"| runc["runc"]
    runc -->|"4. Isolate with the kernel"| lin["Linux namespaces and cgroups"]
    cli["Tools for people: crictl, ctr"] -.->|"look inside"| ctd
```

**In words:** the kubelet speaks **gRPC**, a quick way for programs to call each other. containerd stores the layers. For each Pod it starts a small helper, the
**shim**. The shim calls `runc`, and `runc` starts the process and ends. The shim stays as the parent of your process.

Why this helper? Because containerd can then be restarted or updated without stopping your containers. Your process belongs to the shim, not to containerd.

**Snapshots in more detail.** Linux puts the layers together with **OverlayFS**. The read-only layers are called `lowerdir`. The thin writable layer on top is
called `upperdir`. Everything lives under `/var/lib/containerd`.

**The pieces are separate projects.** Kubernetes defines the CRI. containerd, CRI-O and runc are made by other groups under the CNCF (Cloud Native Computing
Foundation) and the OCI.

### 🔎 Going deeper (optional, skip on first read): cgroup drivers

**Cgroups** limit how much memory and processor time a process may use (Lesson 0003). Two programs could manage these limits: systemd, or the runtime by itself. On
a Linux with systemd there should be only one manager, so choose systemd.

The kubelet and containerd must agree. The settings are `cgroupDriver: systemd` in the kubelet, and `SystemdCgroup = true` in containerd.

If they disagree, it is as if two people edited the same shopping list without telling each other. The kubelet may refuse to start and speak of a
`misconfigured cgroup driver`. With newer versions there may be no clear message. Instead, Pods keep restarting, also those of the control plane. Clusters made
with `kubeadm` use systemd by default, so you will meet this mainly after a node was set up by hand.

### 🔎 Going deeper (optional, skip on first read): WebAssembly and `RuntimeClass`

Not everything must be a Linux container. **WebAssembly** (short: **Wasm**) is a compact format for programs. It came from web browsers. A Wasm program needs no Linux
inside its box, so it is very small, and it can start in less than a thousandth of a second. The same file runs on different processor types.

* **WASI** (WebAssembly System Interface) gives such a program careful access to files and network.
* A special shim, built with a project named `runwasi`, takes the place of `runc`. Examples are Spin and WasmEdge.
* A **`RuntimeClass`** object gives this runtime a name in the cluster. A Pod chooses it with `runtimeClassName`.
* The `.wasm` file is packed as an OCI artifact and stored in a normal registry. So the pipeline and the login for the registry stay the same.

**A short history of smaller boxes.** A virtual machine brings a whole operating system, and needs a minute or so to start. A container shares the kernel, and needs seconds or less. A Wasm module brings only the program. Each step is smaller and quicker, and none has replaced
the one before.

**Why is it interesting?**

* *Scale to zero.* If a program starts in a millisecond, you do not need a copy that waits for visitors.
* *One build for all processors.* A container image is built for `amd64` or `arm64` (Lesson 0003). A Wasm file is not.
* *Closed by default.* A normal process may use what its user may use. A Wasm program may open no file and no connection, unless somebody hands it this right at the start. This is called **capability-based security**.

**What is the price?** It is young. Not every language and library works. Threads and network access are still limited in many runtimes. A program must be built for Wasm; you cannot put any Linux program in.

`RuntimeClass` is also used for stronger walls. **Kata Containers** gives each Pod a tiny virtual machine. **gVisor** puts a second, protective kernel in between.

Such runtimes need some memory for themselves. With **`overhead.podFixed`** you tell the scheduler how much, so that it can count correctly.

### 🔎 Going deeper (optional, skip on first read): one box for very different programs

Why does Kubernetes not start containers directly? Think of a parcel service. It does not care if you send books or shoes. Everything goes into a standard box with a label. Then the same trucks and scanners
work for all.

The Pod is this box. Inside can be:

* one or more normal containers,
* a Wasm program,
* a **serverless function**. A tool such as Knative starts it when a request arrives, and removes the last copy when nobody calls (**scale to zero**),
* a whole virtual machine. A project named **KubeVirt** does this, for old programs that cannot live in a container.

The scheduler and the controllers see only Pods. They need no special knowledge about the content.

**The box also adds things that a bare container does not have:** rules for the node, health probes, a restart policy, safety settings, a polite end, shared volumes, and a shared address. It costs very little memory or processor time.

**Which runtime for which node?** Nodes in one cluster can be different. Some may have only `containerd` with `runc`, others also a Wasm runtime. A `RuntimeClass` can carry a node rule in
`scheduling.nodeSelector`, so that its Pods land only where the runtime is installed. If a Pod asks for a handler that its node does not know, it stays in `ContainerCreating`, and an event tells you why.

### 🔎 Going deeper (optional, skip on first read): numbers and shutdown of a node

* A silent kubelet is noticed after `node-monitor-grace-period`. This was 40 seconds for many versions, and is 50 seconds in newer ones. Then the node gets the taint
  `node.kubernetes.io/unreachable`. A taint is a "keep away" sign. By default, Pods tolerate this sign for five minutes. Then they are replaced on another node. In old
  versions the five minutes were an option named `pod-eviction-timeout`.
* The usual limits for eviction are `memory.available<100Mi`, `nodefs.available<10%` and `imagefs.available<15%`. `nodefs` is the main disk of the node. `imagefs` is the
  place for images. They are often the same disk.
* **Graceful node shutdown**: the kubelet can delay the shutdown of the computer until Pods have finished politely. First the normal Pods, then the critical ones. The
  feature is on by default since v1.21, but you must set the times (`shutdownGracePeriod`, `shutdownGracePeriodCriticalPods`). Without them it does nothing.

---

## 4. Decision Tree: Why Does My Pod Not Start?

```
Look at the Pod first: kubectl get pods, then kubectl describe pod
│
├── ErrImagePull / ImagePullBackOff  (the image does not arrive)
│   ├── Event says "unauthorized", "denied" or "401/403"?
│   │   └── NOT ALLOWED. Is there a pull secret in the SAME namespace,
│   │       and does the Pod mention it?
│   ├── Event says "manifest unknown" or "not found"?
│   │   └── NOT FOUND. A typing mistake in the name or tag,
│   │       or the pipeline never pushed this tag.
│   └── Event says "i/o timeout", "no such host" or "dial tcp"?
│       └── NOT REACHABLE. A network problem of THIS node.
│           Is the mirror file missing there?
│           └── On the node: sudo crictl pull <image>
│
├── ContainerCreating for minutes  (the image is there, the start hangs)
│   └── Read the events:
│       ├── network or CNI error? -> the network plugin on that node (Lesson 0010)
│       ├── volume or mount error? -> storage (Lesson 0008)
│       └── sandbox or runtime error? -> containerd on that node, or a full disk
│
└── The node shows NotReady, DiskPressure or MemoryPressure
    ├── kubectl describe node <node>   -> read "Conditions"
    └── on the node: journalctl -u kubelet, and df -h
```

**In words:** for image errors there are only three families: *not found*, *not allowed*, *not reachable*. The event text tells you which one. Read it before you try
anything. Many hours are lost because someone creates a new password for a problem that was a typing mistake.

---

## 5. Tradeoffs

### 5.1 Which runtime?

| | `containerd` | `CRI-O` | Docker Engine |
| :--- | :--- | :--- | :--- |
| **What it is** | The common choice, used by most clusters and cloud services | Made only for Kubernetes. The default in OpenShift | A full tool for people, with containerd inside |
| **On a cluster node?** | Yes | Yes | Not directly since v1.24 |
| **Good for** | Almost everybody | Red Hat and OpenShift users | Building images on your laptop |

### 5.2 Which image name and pull policy?

| Choice | What you gain | What you pay |
| :--- | :--- | :--- |
| `:latest` with `Always` | You never change the YAML | Nobody knows which code runs. If the registry is down, Pods cannot start |
| `:v1.4.2` with `IfNotPresent` | Clear, quick, and it survives a short registry problem | You must write the new tag for each version (a pipeline can do it) |
| `@sha256:...` with `IfNotPresent` | Absolutely exact | Hard for people to read |

### 5.3 A mirror, or directly from the internet?

| | Mirror in your network | Directly |
| :--- | :--- | :--- |
| **Speed** | Quick after the first time | Depends on your line |
| **If the internet is down** | Known images still arrive | Nothing arrives |
| **Work for you** | One more service to run, and a file on every node | None |
| **Risk** | A full disk or an old copy in the mirror | Download limits, blocked addresses |

### 5.4 Normal containers or WebAssembly? (optional, belongs to the 🔎 block about WebAssembly)

| | Linux container (`runc`) | Wasm module |
| :--- | :--- | :--- |
| **Start** | From a fraction of a second to a few seconds | About a millisecond or less |
| **Size** | Often 20 MB to 1 GB | Often less than a few MB |
| **What can run?** | Nearly any Linux program, also databases | Only programs that were built for it |
| **Good for** | `mart-sales`, `store-pg`, nearly everything | Small functions that must start very quickly |

---

## 6. Commands and Hands-On

> **The human rule:** one command per step, at most one pipe. Look first, change second.

### 6.1 Prepare the practice cluster

**Step 1.** Is the cluster there?

```bash
kind get clusters
```

**What you should see:** `shop`. If you see `No kind clusters found.`, create it, and wait until it is finished:

```bash
kind create cluster --name shop
```

If Docker is not running, both commands fail. Start Docker first.

**Step 2.** Are you talking to it?

```bash
kubectl config current-context
```

**What you should see:** `kind-shop`. If you see another name, switch:

```bash
kubectl config use-context kind-shop
```

> **Did you give your cluster another name?** Then replace `shop` in all commands. The node of a cluster named `abc` is called `abc-control-plane`.

### 6.2 Make the three image errors yourself

The best way to lose the fear of `ImagePullBackOff` is to cause it.

**Error 1: not found.** This tag does not exist.

```bash
kubectl run wrong-tag --image=nginx:no-such-tag -n default
```

**Error 2: not reachable.** This registry does not exist.

```bash
kubectl run wrong-host --image=registry.invalid/shop:1.0 -n default
```

**Error 3: never fetch.** The image is not on the node, and we forbid asking for it.

```bash
kubectl run never-pull --image=nginx:1.27 --image-pull-policy=Never -n default
```

If a command answers `AlreadyExists`, the Pod is still there from an earlier try. Delete it (see the end of this section), and run the command again.

Now look at all three.

```bash
kubectl get pods -n default
```

**What you should see:** `ErrImagePull` or `ImagePullBackOff` for the first two, and `ErrImageNeverPull` for the third. If you see `ContainerCreating`, wait a few seconds,
and ask again.

The first two look the same in this list. Only the events show the difference.

```bash
kubectl describe pod wrong-tag -n default
```

```bash
kubectl describe pod wrong-host -n default
```

**What you should see:** for the first, words like `not found`. For the second, words like `no such host`. The exact text differs between versions. This is the reason why we
always read the events.

> **`ErrImagePull` or `ImagePullBackOff`?** It is the same problem at two moments. The first means "I tried, and it failed". The second means "I am waiting before I try
> again". The waiting time grows up to five minutes. So after your repair it can take some minutes. If you do not want to wait, delete the Pod, and its Deployment makes a new
> one at once.

Remove the three Pods:

```bash
kubectl delete pod wrong-tag wrong-host never-pull -n default
```

### 6.3 Look behind the curtain of a node

**Step 1.** Create a Pod that works.

```bash
kubectl run web --image=nginx:alpine -n default
```

**Step 2.** Note its IP address and its restarts.

```bash
kubectl get pod web -n default -o wide
```

**What you should see:** `Running`, `0` restarts, and an address in the column `IP`. If the address is `<none>`, the Pod is not ready yet. Ask again.

**Step 3.** Walk into the node.

```bash
docker exec -it shop-control-plane bash
```

**Step 4.** List the Pods as the runtime sees them.

```bash
crictl pods
```

**What you should see:** one line for each Pod. Each line is a *sandbox*: the prepared Pod that is held open by its pause container.

**Step 5.** Find the container of `web`.

```bash
crictl ps | grep web
```

**What you should see:** one line that begins with a container ID, such as `4f1c2ab93d0e1`.

**Step 6.** Stop this container from below. Use your own ID.

```bash
crictl stop 4f1c2ab93d0e1
```

**Step 7.** Leave the node.

```bash
exit
```

**Step 8.** Wait a few seconds, and look at the Pod again.

```bash
kubectl get pod web -n default -o wide
```

**What you should see:** `RESTARTS` went from 0 to 1. The IP address is **the same as before**. The kubelet noticed that the container was gone, and started a new one in the same
Pod. The pause container kept the table free.

**Step 9.** Remove the Pod.

```bash
kubectl delete pod web -n default
```

Keep the cluster. The exercises use it, and so does Lesson 0007.

### 6.4 What `kubectl` can tell you about images and nodes

| Command | What it does | When you use it |
| :--- | :--- | :--- |
| `kubectl describe pod <pod> -n <namespace>` | Shows image, image ID, exit code and events | Always the first step |
| `kubectl get nodes -o wide` | Shows the state, the version and the runtime of each node | Is a node `NotReady`? Which runtime? |
| `kubectl describe node <node>` | Shows the conditions and events of a node | Why does it take no Pods? |
| `kubectl get runtimeclass` | Lists special runtimes | Is there Wasm or a sandbox? Often the list is empty |

Try the second one now. In the column `CONTAINER-RUNTIME` you see `containerd://` and a version.

### 6.5 Read along: checking images and nodes in a company cluster

> You can skip 6.5 and 6.6 on the first read. The names come from Paloma.

**Look before you log in to a node:**

1. Read the events of the Pod.
   ```bash
   kubectl describe pod mart-sales-7f8b4c9d6-x9k2m -n mart-app | grep -A 15 Events
   ```
   *What you should see*: lines such as `Pulling image "..."`, and then the reason, for example `unauthorized` or `i/o timeout`.
2. Is the pull secret in this namespace?
   ```bash
   kubectl get secret -n mart-app | grep regcred
   ```
   *What you should see*: `gitlab-regcred   kubernetes.io/dockerconfigjson   1   ...`
3. How are the nodes?
   ```bash
   kubectl get nodes -o wide
   ```
   *What you should see*: `Ready` for each node, and `containerd://` with a version.

**Store a login for a private registry.** The command is long, but it is only a form with these fields: name of the Secret, address of the registry, user, password, email, and namespace.

```bash
kubectl create secret docker-registry gitlab-regcred --docker-server=git.paloma.example:5050 --docker-username=<username> --docker-password=<token> --docker-email=<email> -n mart-app
```

* Replace `<username>`, `<token>` and `<email>`. The email can be left out.
* Do not use your personal password. Create a token that can only *read* the registry. In GitLab, this is a **deploy token** with the permission `read_registry`. If it is stolen, the damage
  is small, and you can cancel it without locking yourself out.
* Then the Pod must mention it: `imagePullSecrets` with `- name: gitlab-regcred`. Section 7.0 shows the place.
* Do you not want to write this line into every Pod? Put `imagePullSecrets` into the ServiceAccount (Lesson 0011). Then each new Pod that uses this account gets the login by itself.

### 6.6 Read along: `crictl` on a node

`crictl` is the `docker ps` of a cluster node. On company servers you log in with SSH and put `sudo` in front. In your `kind` node you are already root, so you can try every line there
without `sudo`.

| Command | What it does | When you use it |
| :--- | :--- | :--- |
| `sudo crictl pods` | Lists the Pods (sandboxes) of this node | Was the Pod prepared at all? |
| `sudo crictl ps` | Lists running containers | When `kubectl` does not work |
| `sudo crictl ps -a` | Also lists ended containers | To find a crashed one |
| `sudo crictl logs <container-id>` | Prints the log | Even if the API server is down |
| `sudo crictl pull <image>` | Tries to fetch an image, through the mirrors | Is it the network of this node? |
| `sudo crictl images` | Lists stored images and their size | Is the image already here? What fills the disk? |
| `sudo crictl rmi --prune` | Deletes images that no container uses | To free space (**changes the node**) |

**A calm check of a node:**

1. Is the runtime alive?
   ```bash
   sudo systemctl status containerd
   ```
   *What you should see*: `active (running)`.
2. What does the kubelet say?
   ```bash
   sudo journalctl -u kubelet -n 50 --no-pager
   ```
   *What you should see*: no error that repeats again and again. A line with `PLEG is not healthy` means that the kubelet gets answers from the runtime too slowly.
3. Is there space?
   ```bash
   df -h /var/lib/containerd
   ```
   *What you should see*: clearly less than `85%` in the column `Use%`.
4. Can this node fetch an image?
   ```bash
   sudo crictl pull docker.io/library/nginx:alpine
   ```
   *What you should see*: `Image is up to date for ...`

> **Careful with this test for private images.** `crictl pull` does not know the pull secrets of Kubernetes. So `unauthorized` is the expected answer here for a private image. It still proves
> something: the network works.

### 🔎 Going deeper (optional, skip on first read): `ctr`, the tool below `crictl`

`ctr` belongs to containerd itself. You need it rarely, for example to load an image from a file on a node without internet.

containerd has its own namespaces. They are not the namespaces of Kubernetes. All images of Kubernetes are in the one named `k8s.io`. If you forget `-n k8s.io`, the list is empty, and you may
think that everything is lost. It is not.

| Tool | Made for | Where it looks |
| :--- | :--- | :--- |
| `crictl` | People who run Kubernetes | Automatically in `k8s.io` |
| `ctr` | Developers of containerd | In `default`. **You must add `-n k8s.io`** |

1. List images:
   ```bash
   sudo ctr -n k8s.io images ls | grep mart
   ```
   *What you should see*: names, sizes and processor types, such as `linux/amd64`.
2. List living processes:
   ```bash
   sudo ctr -n k8s.io tasks ls
   ```
   *What you should see*: `TASK`, `PID` and `STATUS`.
3. Load an image from a file (**changes the node**):
   ```bash
   sudo ctr -n k8s.io images import /tmp/sales-v2.1.tar
   ```

#### Advanced (optional): the address of a sandbox

Reading `crictl pods` by eye is normally enough. To see the network of one sandbox:

```bash
sudo crictl inspectp <pod-sandbox-id> | grep -A 3 '"ip"'
```

---

## 7. Config Line by Line

### 7.0 The part you will write yourself: the Pod

As a user of a cluster, you write only these lines. Everything else in this section is for people who look after nodes.

```yaml
spec:
  imagePullSecrets:
    - name: gitlab-regcred
  containers:
    - name: sales
      image: git.paloma.example:5050/mart/sales:v2.4.1
      imagePullPolicy: IfNotPresent
```

* `imagePullSecrets` — "use this login". It is a list, and it stands next to `containers`, not inside a container. The Secret must be in the same namespace.
* `image` — registry `git.paloma.example:5050`, project `mart`, name `sales`, tag `v2.4.1`.
* `imagePullPolicy` — "use the local copy if there is one". For a tag like this one it is the default, so you could leave the line out.

### 7.1 The settings of `containerd`: `/etc/containerd/config.toml`

This file is written in **TOML**, another simple text format. `[name]` begins a group, and `key = value` is a setting. You will rarely write it from zero. Look for two lines:
`config_path` (where the mirror files are) and `SystemdCgroup` (explained in the 🔎 block "cgroup drivers" in Section 3).

```toml
version = 2                                                # containerd config schema version 2

[plugins."io.containerd.grpc.v1.cri"]
  sandbox_image = "registry.k8s.io/pause:3.10"             # Pause container used to hold Pod net/IPC namespaces

  [plugins."io.containerd.grpc.v1.cri".registry]
    config_path = "/etc/containerd/certs.d"                # Enables per-registry hosts.toml mirror directory!

  [plugins."io.containerd.grpc.v1.cri".containerd]
    default_runtime_name = "runc"                          # Default low-level runtime for Pods

    [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
      runtime_type = "io.containerd.runc.v2"               # Uses containerd-shim-runc-v2 per container

      [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
        SystemdCgroup = true                               # CRITICAL: must match kubelet cgroupDriver: systemd
```

**Restart or no restart?** The file `config.toml` is read only when containerd starts. So after you add `config_path` for the first time, run `sudo systemctl restart containerd` once.
From then on, the files *inside* the folder `certs.d/` are read at every pull. You can add or change them without a restart.

> **Version note:** this is the format of containerd 1.x (`version = 2`). containerd 2.x uses `version = 3`, and the groups have new names, such as
> `plugins."io.containerd.cri.v1.images"`. The ideas are the same. Look at the first line of the file before you copy anything into it.

---

### 7.2 The mirror files: `/etc/containerd/certs.d/<registry>/hosts.toml`

The name of the folder is the name of the registry *as you write it in the image*. For `nginx:alpine`, that is `docker.io`, because Docker Hub is the default.

`/etc/containerd/certs.d/docker.io/hosts.toml`:
```toml
server = "https://registry-1.docker.io"                    # Real upstream Docker Hub endpoint

[host."https://cache.dockerhub.paloma.example"]                # Local mirror tried FIRST
  capabilities = ["pull", "resolve"]                       # Mirror can resolve tags/digests AND download layers
```

`/etc/containerd/certs.d/registry.k8s.io/hosts.toml`:
```toml
server = "https://registry.k8s.io"                         # Upstream Kubernetes system registry

[host."https://cache.k8s.paloma.example"]
  capabilities = ["pull", "resolve"]
```

**Line by line:**

* `server` — the original. It is asked if no mirror helps.
* `[host."https://..."]` — a mirror. You may write several. They are tried in order.
* `capabilities = ["pull", "resolve"]` — what the mirror may do. `resolve` means "tell me which digest belongs to this tag". `pull` means "give me the layers". If you leave out
  `resolve`, the node still asks the original for each tag, and your mirror seems to be ignored.

If your nodes cannot reach the original registries, do this for every registry that you use: often `docker.io`, `registry.k8s.io`, `gcr.io`, `ghcr.io` and `quay.io`. And do it on
**every** node.

---

### 7.3 The settings of the kubelet: `/var/lib/kubelet/config.yaml`

These lines decide when the node tidies up and when it throws Pods out. You can look at the real file in your `kind` node with
`docker exec shop-control-plane cat /var/lib/kubelet/config.yaml`. (`kind` switches the disk limits off, so you will see different numbers there.)

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cgroupDriver: systemd                                      # Must match containerd SystemdCgroup = true
containerRuntimeEndpoint: unix:///run/containerd/containerd.sock
imageGCHighThresholdPercent: 85                            # Start deleting unused images at 85% disk full
imageGCLowThresholdPercent: 80                             # Stop deleting unused images once down to 80%
evictionHard:
  memory.available: "100Mi"                                # Trigger MemoryPressure & evict Pods below 100Mi free
  nodefs.available: "10%"                                  # Trigger DiskPressure below 10% free rootfs
  imagefs.available: "15%"                                 # Trigger DiskPressure below 15% free imagefs
shutdownGracePeriod: 60s                                   # Total graceful shutdown window on node reboot
shutdownGracePeriodCriticalPods: 20s                       # Last 20s reserved for system-critical Pods
```

---

### 🔎 Going deeper (optional, skip on first read): a `RuntimeClass` for Wasm

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: wasmtime-spin                                      # Referenced by Pod spec.runtimeClassName
handler: spin                                              # Maps to containerd runtime / shim (containerd-shim-spin-v2)
overhead:
  podFixed:
    memory: "10Mi"                                         # Optional fixed overhead added to Pod scheduling math
    cpu: "10m"
scheduling:
  nodeSelector:
    wasm-ready: "true"                                     # Ensures scheduler only picks nodes with the Spin shim installed
```

---

### 🔎 Going deeper (optional, use it like a dictionary): the fields in detail

Open a block when you meet the field. You do not need to read them in a row.

#### 1. `.spec.containers[*].image`
* **FIELD**: `.spec.containers[*].image` (and `.spec.initContainers[*].image`)
* **TYPE**: `string`
* **MEANING**: Registry address, repository path, and tag or immutable `@sha256:...` digest of the OCI container image.
* **EXPECTED VALUES**: Optional in schema (required in practice); defaults to `docker.io/library/<name>:latest` if registry/tag are omitted.
* **EXAMPLE**: `image: "git.paloma.example:5050/mart/sales:v2.4.1"` or `image: "git.paloma.example:5050/mart/sales@sha256:9f86d081..."`
* **WHY IT EXISTS**: Tells `containerd` exactly where to fetch the root filesystem and startup metadata.
* **OPERATIONAL USE**: Pinning immutable releases in GitOps (`~/manifests`) and auditing which exact build is running in production.
* **OUTPUT INTERPRETATION**: `kubectl describe pod` shows both `Image:` (what you asked for) and `Image ID:` (the resolved `@sha256:...` digest actually running on the node).
* **TROUBLESHOOTING**: If `Image` looks right but old code still runs, check `Image ID`! Using a mutable tag like `:latest` with `IfNotPresent` keeps running stale cached bytes.
* **RELATED FIELDS**: `.spec.containers[*].imagePullPolicy`, `.spec.imagePullSecrets`.

#### 2. `.spec.containers[*].imagePullPolicy`
* **FIELD**: `.spec.containers[*].imagePullPolicy`
* **TYPE**: `string` (enum)
* **MEANING**: Controls when `kubelet` instructs `containerd` to contact the remote registry before starting the container.
* **EXPECTED VALUES**: `"Always"`, `"IfNotPresent"`, `"Never"`. Defaults to `"Always"` if tag is `:latest` or omitted; defaults to `"IfNotPresent"` for any explicit version tag or digest.
* **EXAMPLE**: `imagePullPolicy: IfNotPresent`
* **WHY IT EXISTS**: Balances image freshness against startup speed and resilience if a registry goes offline.
* **OPERATIONAL USE**: Setting `IfNotPresent` on tagged production builds so Pods can still restart if GitLab registry is temporarily unreachable.
* **OUTPUT INTERPRETATION**: In `kubectl describe pod` Events, the event `Pulled` has two texts. `Successfully pulled image "..."` means that the registry was asked. `Container image "..." already present on machine` means that the local copy was used.
* **TROUBLESHOOTING**: `ErrImageNeverPull` means `imagePullPolicy: Never` was set, yet the image does not exist locally on that worker node.
* **RELATED FIELDS**: `.spec.containers[*].image`, `.spec.imagePullSecrets`.

#### 3. `.spec.imagePullSecrets`
* **FIELD**: `.spec.imagePullSecrets` (Pod spec) or `ServiceAccount.imagePullSecrets`
* **TYPE**: `array` of `LocalObjectReference` (`{ name: string }`)
* **MEANING**: List of `kubernetes.io/dockerconfigjson` Secret names in the **same namespace** holding registry credentials.
* **EXPECTED VALUES**: Optional array; each `name` must exist in the Pod's namespace.
* **EXAMPLE**:
  ```yaml
  imagePullSecrets:
  - name: gitlab-regcred
  ```
* **WHY IT EXISTS**: Lets `kubelet` authenticate to private registries like `git.paloma.example:5050` without exposing credentials in plain Deployment specs.
* **OPERATIONAL USE**: Granting namespaces (`mart-app`, `mart-banking`) access to private GitLab images (can also be attached once to the namespace's `ServiceAccount`).
* **OUTPUT INTERPRETATION**: Missing or wrong secret causes `Failed to pull image ...: unauthorized` or `denied: access forbidden`.
* **TROUBLESHOOTING**: Secrets cannot be referenced across namespaces! If `gitlab-regcred` exists in `mart-app` but not `mart-banking`, Pods in `mart-banking` fail with `ImagePullBackOff`.
* **RELATED FIELDS**: `.spec.containers[*].image`, `ServiceAccount.imagePullSecrets`.

#### 4. `.spec.runtimeClassName` & `RuntimeClass`
* **FIELD**: `Pod.spec.runtimeClassName` / `RuntimeClass.handler` / `RuntimeClass.overhead.podFixed`
* **TYPE**: `string` (`runtimeClassName`, `handler`), `ResourceList` (`podFixed`)
* **MEANING**: Selects a non-default CRI runtime handler (such as Wasm `spin` or Kata `kata-qemu`) configured in `containerd`, plus optional scheduling overhead.
* **EXPECTED VALUES**: Optional string matching an existing cluster-scoped `RuntimeClass` object's `.metadata.name`. If omitted, uses `containerd`'s `default_runtime_name` (`runc`).
* **EXAMPLE**: `runtimeClassName: wasmtime-spin`
* **WHY IT EXISTS**: Allows heterogeneous workloads (standard Linux containers, micro-VMs, Wasm sandboxes) to coexist in one Kubernetes cluster.
* **OPERATIONAL USE**: Running Wasm workloads or stronger-isolated multi-tenant workloads only on capable nodes (via `RuntimeClass.scheduling.nodeSelector`).
* **OUTPUT INTERPRETATION**: If `RuntimeClass` does not exist, API admission rejects Pod creation. If the shim is missing on the chosen node, the Pod cannot start. The reason is in the events (`kubectl describe pod`), often as `FailedCreatePodSandBox`. The documentation names `Failed` as the final phase.
* **TROUBLESHOOTING**: Always combine `RuntimeClass.scheduling.nodeSelector` with labels on nodes that actually have the shim binary installed.
* **RELATED FIELDS**: `RuntimeClass.handler`, `RuntimeClass.overhead.podFixed`, `RuntimeClass.scheduling`.

#### 5. `Node.status.conditions`
* **FIELD**: `.status.conditions` (on `Node`, `apiVersion: v1`)
* **TYPE**: `array` of `NodeCondition` objects (`type`, `status`, `reason`, `message`, `lastHeartbeatTime`)
* **MEANING**: Current health signals reported by `kubelet` to `kube-apiserver`.
* **EXPECTED VALUES**: `Ready: "True"`; `MemoryPressure: "False"`; `DiskPressure: "False"`; `PIDPressure: "False"`.
* **EXAMPLE**:
  ```yaml
  - type: DiskPressure
    status: "False"
    reason: KubeletHasNoDiskPressure
    message: kubelet has no disk pressure
  ```
* **WHY IT EXISTS**: Drives `kube-scheduler` taint injection and `kubelet` Pod eviction decisions automatically.
* **OPERATIONAL USE**: Confirming whether a worker node (`knode-02..06`) is healthy enough for Pods or suffering disk/memory exhaustion.
* **OUTPUT INTERPRETATION**: `Ready: Unknown` means `kubelet` stopped sending heartbeats (node crashed, `kubelet` died, or network split). `DiskPressure: True` means image/rootfs storage crossed the eviction threshold.
* **TROUBLESHOOTING**: Check `lastTransitionTime` and `message` in `kubectl describe node <node>`, then SSH to inspect `df -h`, `free -h`, and `journalctl -u kubelet`.
* **RELATED FIELDS**: `Node.spec.taints`, `Node.status.allocatable`.

---

## 8. What Can You Change?

The last row is for everybody. The other rows are settings of a node. Before you restart containerd or the kubelet on a company node, move its Pods away first. This is called
**draining** (Lesson 0012). **Blast radius** means: how much breaks if I get it wrong?

| Setting | Where to Change | Default | Blast Radius / Risk |
| :--- | :--- | :--- | :--- |
| **Registry Mirrors** | `/etc/containerd/certs.d/<registry>/hosts.toml` | None (upstream direct) | **Low–Medium**: No `containerd` restart needed (once `config_path` is set). Must copy to **all** nodes! |
| **Cgroup Driver** | `/etc/containerd/config.toml` (`SystemdCgroup`) & `/var/lib/kubelet/config.yaml` (`cgroupDriver`) | `systemd` (modern) | **Critical**: Mismatch crashes `kubelet`. Requires restarting `containerd` + `kubelet` (drain node first!). |
| **Pause Sandbox Image** | `/etc/containerd/config.toml` (`sandbox_image`) | `registry.k8s.io/pause:3.10` | **Medium**: Requires `systemctl restart containerd`; keep aligned with `kubeadm` version. |
| **Image GC Thresholds** | `/var/lib/kubelet/config.yaml` (`imageGCHighThresholdPercent`) | `85%` high / `80%` low | **Medium**: Lowering frees disk earlier; requires `systemctl restart kubelet`. |
| **Graceful Node Shutdown** | `/var/lib/kubelet/config.yaml` (`shutdownGracePeriod`) | `0s` (disabled unless configured) | **Medium**: Gives Pods clean drain time during OS `reboot`; requires `systemctl restart kubelet`. |
| **`imagePullPolicy`** | Deployment / Pod YAML | `Always` (`:latest`) / `IfNotPresent` (tagged) | **Low**: Only affects that workload's Pods. |

---

## 9. Troubleshooting

### The calm method

1. **Read the events of the Pod.** Do not guess before you have read the exact words: `unauthorized`, `i/o timeout` or `not found`.
2. **Ask: one node or all nodes?** Use `kubectl get pods -o wide`. If only one node is affected, look at that node. If all are, look at the image name, the login or the registry.
3. **Try it on the node.** `sudo crictl pull <image>` shows whether the network and the mirror work.
4. **Check the health of the node.** Use `sudo systemctl status containerd`, `sudo journalctl -u kubelet -n 50`, and `df -h`.

The stories come from company clusters, so you only read them. Look for the *family* of the error in each one.

---

### Scenario 1: `ImagePullBackOff` — Missing or Misplaced `imagePullSecrets`
* **What people see**: A team moves the payment service into its own new namespace, `mart-banking`. The same YAML worked yesterday in `mart-app`. Now the Pods show `ImagePullBackOff`. The
  event says: `Failed to pull image "git.paloma.example:5050/mart/banking:v1.2.0": unauthorized: HTTP Basic: Access denied`.
* **What it means**: The family is *not allowed*. The registry was reached, and it said no. So network and mirror are fine.
* **The idea**: The new namespace has no copy of the Secret `gitlab-regcred`. Or the Deployment does not mention it.
* **Step by step**:
  1. Check secrets in `mart-banking` (read-only):
     ```bash
     kubectl get secret -n mart-banking | grep regcred
     ```
  2. Check if the Deployment specifies `imagePullSecrets` (read-only):
     ```bash
     kubectl get deploy mart-banking -n mart-banking -o yaml | grep -A 3 imagePullSecrets
     ```
  3. Create the secret in `mart-banking` (mutating):
     ```bash
     kubectl create secret docker-registry gitlab-regcred --docker-server=git.paloma.example:5050 --docker-username=<username> --docker-password=<token> -n mart-banking
     ```
  4. Wait for the next try, or delete the failing Pod, so that the ReplicaSet makes a new one at once.
* **What it teaches**: a new namespace is an empty room. Secrets do not move in by themselves.

### Scenario 2: `ErrImagePull` Timeout on Only One Worker Node (`knode-04`)
* **What people see**: "It fails sometimes." Two Pods of a Deployment run, the third does not. `kubectl get pods -o wide` shows the pattern: everything on `knode-04` fails with
  `dial tcp: lookup registry.k8s.io: i/o timeout`.
* **What it means**: The family is *not reachable*, and only one node is affected. So the image name is right, and the registry or mirror works for the others.
* **The idea**: The mirror file was never copied to `knode-04`, or `config_path` is missing in its `config.toml`. This often happens when a node is added later.
* **Step by step** (on `knode-04`):
  1. Check `config_path` (read-only):
     ```bash
     sudo grep config_path /etc/containerd/config.toml
     ```
     *What you should see*: `config_path = "/etc/containerd/certs.d"`.
  2. Check if `hosts.toml` exists (read-only):
     ```bash
     cat /etc/containerd/certs.d/registry.k8s.io/hosts.toml
     ```
  3. Create the missing directory and `hosts.toml` (mutating):
     ```bash
     sudo mkdir -p /etc/containerd/certs.d/registry.k8s.io
     ```
     Write `/etc/containerd/certs.d/registry.k8s.io/hosts.toml` with `server = "https://registry.k8s.io"` and `[host."https://cache.k8s.paloma.example"]` (`capabilities = ["pull", "resolve"]`).
  4. Test at once with `sudo crictl pull registry.k8s.io/pause:3.10`.
* **What it teaches**: "sometimes" often means "on one node". Look at the column `NODE` early. And give the setup of nodes to a tool, so that no node is forgotten.

### Scenario 3: Node `DiskPressure` & `ContainerCreating` Stuck
* **What people see**: Many Pods on `knode-05` have the status `Evicted`. `kubectl describe node knode-05` shows `DiskPressure: True`.
* **What it means**: The kubelet protects the node, because the disk is nearly full. The evicted Pods are the result, not the cause. Deleting them from the list frees almost nothing.
* **The idea**: Something fills the disk: old images, very big logs, or the data of an app that writes to the disk of the node.
* **Step by step** (on `knode-05`):
  1. Check filesystem usage (read-only):
     ```bash
     df -h
     ```
  2. Check largest directories under `/var/lib` or `/var/log` (read-only):
     ```bash
     sudo du -sh /var/lib/containerd
     ```
     `du` means "disk usage". Do the same for `/var/log/pods`, and for the folder where local volumes are stored. The biggest one is your suspect.
  3. Prune unused cached images (safe for running Pods — only deletes unreferenced images):
     ```bash
     sudo crictl rmi --prune
     ```
  4. Check with `kubectl describe node knode-05` that `DiskPressure` goes back to `False`. This can take some minutes, because the kubelet waits to be sure.
* **What it teaches**: cleaning buys time. Then find out *what grew*. If you only clean, you will meet the same problem next month.

### If you see this, look there

| What you see | What is probably behind it | Command to run |
| :--- | :--- | :--- |
| `ImagePullBackOff` (`unauthorized`) | Missing `imagePullSecrets` in Pod's namespace | `kubectl get secret -n <ns>` |
| `ErrImagePull` (`i/o timeout`) | Missing `/etc/containerd/certs.d/` mirror on that node | `sudo crictl pull <image>` (on node) |
| `ErrImageNeverPull` | `imagePullPolicy: Never` with uncached image | `sudo crictl images` (on node) |
| `misconfigured cgroup driver` | `kubelet` `cgroupDriver` vs `containerd` `SystemdCgroup` | `sudo journalctl -u kubelet -n 30` |
| `DiskPressure: True` | `/var/lib/containerd` or `/var/log/pods` full | `df -h` & `sudo crictl rmi --prune` |
| `ctr images ls` returns empty | Missing `-n k8s.io` namespace flag | `sudo ctr -n k8s.io images ls` |

---

## 10. Callouts

### ⚠️ Exam Alert

* **`dockershim` was removed in Kubernetes v1.24**: Modern exam clusters run `containerd` (or `CRI-O`). Use **`crictl`**—not `docker`—to debug containers and pull images on cluster nodes.
* **Secrets are Namespaced**: An `imagePullSecret` in `default` cannot be used by a Pod in `mart-app`. Each namespace needs its own copy.
* **Cgroup Driver Alignment** (🔎 block "cgroup drivers" in Section 3): `containerd` (`SystemdCgroup = true`) and `kubelet` (`cgroupDriver: systemd`) must match on every node.

### 🧠 Retrieval Practice

* Which three families of image errors are there? Give one typical word from the event text for each.
* Why does the IP address of a Pod survive a crash of the app?
* Which pull policy do you get with `:latest`, and why is that a risk?

Then:

1. What are the two things the `pause` container does for every Pod?
2. (From the 🔎 block about `ctr` in Section 6.) Why does `ctr images ls` appear empty on a Kubernetes node unless you add `-n k8s.io`?
3. When you update a `hosts.toml` file under `/etc/containerd/certs.d/` (with `config_path` already set), do you need to restart `containerd`?
4. What is the difference between an image tag (`:v1.2`) and an image digest (`@sha256:...`)?

### ⚡ Common Mistake

**Using `:latest` in production.** With `:latest` the pull policy is `Always`. Now imagine that the registry is down for maintenance, and at that moment a node restarts. No Pod can start
on it, although the image is already on its disk. Two small problems have become one big one. Use a clear tag for every version.

### 📋 Key Concept

**A container is a normal Linux process with walls around it.** There is no second kernel and no hidden computer inside. *Namespaces* limit what the process can see. *Cgroups* limit what
it can use. When you remember this, the node becomes familiar ground: processes, files, disk space, services and logs, as in Lesson 0002.

### 💡 Pro Tip

* **When a pull fails, check the time as well.** If the clock of a node is far wrong, TLS certificates look expired or "not yet valid", and every pull fails. The command `date` answers in a
  second.
* During cluster maintenance or upgrades (`kubeadm upgrade` + `containerd` upgrade), drain the node first (`kubectl drain <node> --ignore-daemonsets --delete-emptydir-data`). Even though `containerd-shim-runc-v2` tries to keep running tasks alive during a `containerd` restart, draining prevents active user traffic from hitting surprises.

### 🔬 Hands-On Exercise
First do Sections 6.1 to 6.3, if you have not done them yet. Then look around in your `kind` node. These steps only read.

1. Check the runtime and its version from outside:
   ```bash
   kubectl get nodes -o wide
   ```
2. Go into the node:
   ```bash
   docker exec -it shop-control-plane bash
   ```
3. List the stored images. If you did Lesson 0004 in this cluster, you find `shop-api` here.
   ```bash
   crictl images
   ```
4. Look for the setting of the mirror folder. If nothing is printed, this node has no mirrors.
   ```bash
   grep config_path /etc/containerd/config.toml
   ```
   If a line is printed, it only says *where* containerd looks. Look into this folder to see if there really are mirrors. `No such file or directory` means: none.
   ```bash
   ls /etc/containerd/certs.d
   ```
5. Check the cgroup driver of the kubelet, and then leave with `exit`:
   ```bash
   grep cgroupDriver /var/lib/kubelet/config.yaml
   ```
6. Which of these facts would you want to know about every node of a company? Write down three.

---

## 11. Cheat Sheet

| Action | Human-Way Command |
| :--- | :--- |
| Check node status & runtime version | `kubectl get nodes -o wide` |
| Inspect node pressure & conditions | `kubectl describe node <node-name>` |
| List `RuntimeClass` objects | `kubectl get runtimeclass` |
| Create registry pull secret | `kubectl create secret docker-registry gitlab-regcred --docker-server=... --docker-username=<user> --docker-password=<token> -n <ns>` |
| List Pod sandboxes on node | `sudo crictl pods` |
| List all containers (including crashed) | `sudo crictl ps -a` |
| Read container logs on node | `sudo crictl logs <container-id>` |
| Test image pull via mirrors on node | `sudo crictl pull <image>` |
| List cached images via `crictl` | `sudo crictl images` |
| Prune unused images on node | `sudo crictl rmi --prune` |
| Inspect `containerd` images (`ctr`) | `sudo ctr -n k8s.io images ls` |
| View `kubelet` logs on node | `sudo journalctl -u kubelet -n 50 --no-pager` |
| View `containerd` logs on node | `sudo journalctl -u containerd -n 50 --no-pager` |

---

## 12. Exercises

### A. Knowledge check

**Warm-up**

* W1. Put in order: *runc starts the process*, *the kubelet asks containerd*, *the scheduler picks a node*, *containerd fetches the image*.
* W2. An event says `no such host`. Which family is it: not found, not allowed, or not reachable?
* W3. You wrote `image: shop-api:2.0` and no pull policy. Which policy is used?

**Main questions**

1. Why did Kubernetes remove `dockershim` in v1.24, and why do Docker-built container images still work in Kubernetes today?
2. Explain the difference between a `containerd` **Image**, **Snapshot (OverlayFS)**, **Container**, and **Task**.
3. (Optional, from the 🔎 block "WebAssembly and `RuntimeClass`".) Why does a Pod running **Wasm** via `RuntimeClass` start in under 1 millisecond compared to a standard Linux container?

### B. Predict the output

1. (Optional, from the 🔎 block about `ctr`.) On `knode-02` (an active Kubernetes worker node running 20 Pods), you run `sudo ctr images ls` (without `-n k8s.io`). What will it print and why?
2. A Deployment sets `image: git.paloma.example:5050/mart/sales:v2.3.0` and leaves `imagePullPolicy` blank. What value does Kubernetes set by default? What if the image was `...:latest`?
3. You run `kubectl describe node knode-03` and see `DiskPressure: True`. What automatic action will `kubelet` perform?

### C. Read the config

(Question 1 uses the 🔎 block "cgroup drivers" in Section 3. Question 2 uses Section 7.1.)

Read these two snippets from `knode-04` and answer the questions below:

Snippet 1 (`/etc/containerd/config.toml`):
```toml
[plugins."io.containerd.grpc.v1.cri".registry]
  config_path = "/etc/containerd/certs.d"
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
  SystemdCgroup = true
```
Snippet 2 (`/var/lib/kubelet/config.yaml`):
```yaml
cgroupDriver: cgroupfs
imageGCHighThresholdPercent: 85
imageGCLowThresholdPercent: 80
```
1. What is misconfigured between Snippet 1 and Snippet 2, and what error will `kubelet` log?
2. If you add a new file `/etc/containerd/certs.d/ghcr.io/hosts.toml`, do you need to restart `containerd`? Why or why not?

### D. Troubleshooting scenario

A Pod in the namespace `mart-banking` is stuck in `ImagePullBackOff`. It wants the image `git.paloma.example:5050/mart/auth:v1.9.0`. You collect two facts:

* On the node of the Pod, `curl -I https://git.paloma.example:5050/v2/` answers at once with `401 Unauthorized`.
* `kubectl describe pod` shows `failed to authorize: failed to fetch anonymous token: unexpected status ... 401 Unauthorized`. "Anonymous" means: without a login.

What is wrong, and where do you look?

**Hints (Read before jumping to the solution!)**:
* *Hint 1*: The network path and DNS to `git.paloma.example:5050` work! So is this a mirror problem?
* *Hint 2*: You know `gitlab-regcred` already exists in `mart-app`. Does that help a Pod in `mart-banking`?
* *Hint 3*: Which two places in `mart-banking` should you inspect?

### E. Practical challenge

1. (Optional, from the 🔎 block "a `RuntimeClass` for Wasm" in Section 7.) Write a complete `RuntimeClass` manifest named `wasmtime-spin` using `handler: spin`, `10Mi` memory overhead, and `nodeSelector: runtime: wasm`.
2. Write the 3 human-way commands you would run on a worker node suffering from `DiskPressure: True` to verify disk usage, inspect cached images, and safely prune unused images.

### F. Competency checklist

**Enough to continue with Lesson 0007:**

- [ ] Explain in two sentences what a container runtime does.
- [ ] Read an event, and name the family of the image error.
- [ ] Choose a good tag, and explain the three pull policies.
- [ ] Say why a pull secret must be in the same namespace.
- [ ] List the containers of a node with `crictl`.

**For your second read:**

- [ ] Explain CRI, `dockershim` removal (v1.24), `containerd`, `runc`, and the `pause` Pod sandbox.
- [ ] Explain the difference between `crictl` and `ctr -n k8s.io`.
- [ ] Configure `/etc/containerd/certs.d/<registry>/hosts.toml` mirrors and explain `config_path`.
- [ ] Choose safely between `Always` vs `IfNotPresent` and tags vs `@sha256:` digests.
- [ ] Create and wire `imagePullSecrets` in the correct namespace.
- [ ] Explain `RuntimeClass`, `PodOverhead`, and how `Wasm` runs via `runwasi`.
- [ ] Diagnose `ImagePullBackOff`, `ContainerCreating`, `DiskPressure`, and `cgroupDriver` mismatches.

---

### Quiz with answers

Cover the answers with your hand. Choose first, then read. (Question 3 uses the 🔎 block "cgroup drivers".)

**Question 1**: A Pod is stuck in `ImagePullBackOff` with `401 Unauthorized`. Testing `curl -I https://git.paloma.example:5050/v2/` from the worker node connects immediately (HTTP 401 challenge, proving TLS and DNS work). What is the most likely cause?
* **A)** `containerd` daemon is stopped.
* **B)** `imagePullSecrets` is missing from the Pod/ServiceAccount, or the Secret is in the wrong namespace.
* **C)** `containerd` does not support OCI images.
* **D)** The worker node disk is 100% full.
* **Correct Answer**: **B**.
  * *Why A is wrong*: If `containerd` were stopped, `kubelet` would fail with CRI socket connection refused, not an HTTP `401 Unauthorized` from the registry.
  * *Why C is wrong*: `containerd` natively uses OCI images.
  * *Why D is wrong*: A full disk triggers `DiskPressure` and filesystem write errors, not `401 Unauthorized`.

**Question 2**: You add `/etc/containerd/certs.d/registry.k8s.io/hosts.toml` on `knode-02`. Pods pulling `registry.k8s.io/pause:3.10` now succeed on `knode-02`, but Pods scheduled to `knode-03` still fail with `ErrImagePull` (`i/o timeout`). Why?
* **A)** You forgot to restart `containerd` on `knode-02`.
* **B)** Mirror configurations under `/etc/containerd/certs.d/` are local to each node, and `knode-03` is missing the file.
* **C)** `knode-03` ignores `hosts.toml` for `pause` images.
* **D)** `RuntimeClass` needs to be created for mirrors.
* **Correct Answer**: **B**.
  * *Why A is wrong*: `knode-02` already worked—proving `config_path` was active and `hosts.toml` took effect without restarting.
  * *Why C is wrong*: `containerd` applies `certs.d` mirrors to all pulls equally, including `pause`, once configured on that node.
  * *Why D is wrong*: `RuntimeClass` selects container/Wasm execution handlers, not registry mirrors.

**Question 3**: After upgrading a node, `kubelet` crash-loops with `kubelet cgroup driver "cgroupfs" is different from containerd cgroup driver "systemd"`. What is the recommended production fix?
* **A)** Reinstall `containerd` from apt.
* **B)** Change `SystemdCgroup = false` in `/etc/containerd/config.toml`.
* **C)** Set `cgroupDriver: systemd` in `/var/lib/kubelet/config.yaml` and restart `kubelet`.
* **D)** Delete the node object with `kubectl delete node`.
* **Correct Answer**: **C**.
  * *Why A is wrong*: Reinstalling `containerd` leaves the mismatch intact.
  * *Why B is wrong*: While matching both on `cgroupfs` technically runs, `systemd` is the modern standard cgroup driver on systemd Linux hosts; splitting cgroup managers causes instability under pressure.
  * *Why D is wrong*: Deleting the Node object from the API server does not fix `kubelet`'s local config file.

### Answer key for exercises A–E

* **W1**: The scheduler picks a node. The kubelet asks containerd. containerd fetches the image. runc starts the process.
* **W2**: Not reachable. The name of the registry could not be turned into an address, so nobody was even asked.
* **W3**: `IfNotPresent`, because the tag is not `latest`.
* **A1**: The dockershim was a translator between the kubelet and Docker, and the Kubernetes project had to maintain it. Docker used containerd inside anyway, so the detour was not needed.
  Images from Docker follow the open **OCI** rules. containerd understands them, and your `Dockerfile` stays as it is.
* **A2**: In simple words: the **image** is the closed package. The **snapshot** is the package, opened on the disk. The **container** is the note that says how to start it. The **task** is the running process.
  In the words of the experts: **Image** = immutable manifest + compressed read-only layers; **Snapshot** = unpacked OverlayFS read-only layers + thin writable layer; **Container** = metadata + OCI spec + mounted rootfs; **Task** = the live Linux PID executing inside namespaces/cgroups.
* **A3**: A Wasm module brings no Linux files and libraries that must be unpacked and started. The shim loads the small program directly into memory, inside a protected area.
* **B1**: Empty output! Kubernetes stores all images and containers in the `k8s.io` containerd namespace (`sudo ctr -n k8s.io images ls`).
* **B2**: For `:v2.3.0`, Kubernetes defaults `imagePullPolicy` to `IfNotPresent`. For `:latest` (or no tag), it defaults to `Always`.
* **B3**: The node cleans up. First, the kubelet deletes images that nobody uses. If this is not enough, it stops Pods and lets them start on other nodes. Until there is space again, the node takes no new Pods.
  In the words of the experts: `kubelet` runs aggressive image garbage collection (`crictl` equivalent) to delete unused cached images and, if pressure continues, evicts lower-priority Pods (`BestEffort` first) and rejects new Pods until disk space recovers.
* **C1**: containerd uses systemd (`SystemdCgroup = true`), but the kubelet has `cgroupDriver: cgroupfs`. They disagree. The classic message in the kubelet's log is
  `misconfigured cgroup driver: kubelet cgroup driver "cgroupfs" is different from ... "systemd"`. In newer versions you may see no clear message, but Pods that keep restarting.
* **C2**: **No restart needed.** Because `config_path = "/etc/containerd/certs.d"` is already enabled in `config.toml`, `containerd` reads `certs.d/` dynamically on every pull.
* **D (Solution)**:
  1. Network/DNS is healthy (`401` proves the registry answered).
  2. Secrets are strictly namespaced—having `gitlab-regcred` in `mart-app` does nothing for `mart-banking`.
  3. Inspect `kubectl get secret -n mart-banking` and `kubectl get deploy <name> -n mart-banking -o yaml | grep -A 3 imagePullSecrets`. Create `gitlab-regcred` in `mart-banking` and ensure the Deployment (or ServiceAccount) references it.
* **E1**:
  ```yaml
  apiVersion: node.k8s.io/v1
  kind: RuntimeClass
  metadata:
    name: wasmtime-spin
  handler: spin
  overhead:
    podFixed:
      memory: "10Mi"
  scheduling:
    nodeSelector:
      runtime: wasm
  ```
* **E2**:
  1. `df -h /var/lib/containerd` (check free disk space)
  2. `sudo crictl images` (inspect cached images)
  3. `sudo crictl rmi --prune` (safely remove unused cached images)

---

## Where to go next

Continue with **Lesson 0007: Workload Controllers and the Pod Lifecycle**. The container is now running. The next lesson shows how it lives, how Kubernetes asks if it is well, and how it ends
politely.

If image errors are your daily problem, read Lesson 0013 (CI/CD) soon after. It shows how a pipeline builds and pushes images with clear tags.

## Further reading

* **The Kubernetes Book** (Nigel Poulton) — Chapter 1 for the story of Kubernetes and Docker, Chapter 2 for the parts of a worker node, and Chapter 9 for WebAssembly on Kubernetes.
* **Kubernetes: Up and Running**, 2nd edition — Chapter 2, "Creating and Running Containers", for image layers and registries. It is from 2019. Where it uses the `docker` command on a cluster
  node, think of `crictl` today.
* The official documentation: "Container Runtimes", "Images" and "Pull an Image from a Private Registry" at kubernetes.io, and the page about registry hosts in the containerd project.
