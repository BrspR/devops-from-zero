# Lesson 0005: Kubernetes Architecture, Control Plane Internals & the Kubernetes API

---

## Before you start

In Lesson 0004 you deleted a Pod, and a new one appeared. Somebody inside the cluster did that. In this lesson you meet everyone who
works there.

**After this lesson you will be able to:**

* Name the main parts of a cluster, and say in one sentence what each one does.
* Follow a `kubectl apply` from your keyboard to a running container.
* Say which part is broken when Pods are missing, waiting or not starting.
* Read the common fields of every Kubernetes object, such as `metadata`, `spec` and `status`.
* Explain why a production cluster has three or five copies of its database, and never two or four.

**Lessons to read first:** Lesson 0003 (containers) and Lesson 0004 (Pods, Deployments, Services).

**How to split it:** this is one of the heaviest lessons in the book. On the first read, skip every block with the 🔎 sign.

* **First sitting:** Sections 1, 2, 3.1 and 3.2, then 6.1.
* **Second sitting:** 3.3 and 3.4, then the experiment in 6.2.
* **Third sitting:** 3.5 to 3.7, then 6.3 to 6.5, and the stories in Section 9.
* **Later:** 3.8, 3.9, Section 7, and the 🔎 blocks.

After the first two sittings you know enough to work with a cluster. Many people who use Kubernetes every day have never read the deep parts.

**For practice** you need the `kind` cluster from Lesson 0004. If you deleted it, `kind create cluster --name shop` brings it back. Commands for
`knode-01` and the other company servers are **read along**.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Control plane** | The part of the cluster that decides and remembers. The "head office" |
| **Worker node** | A computer that runs your apps. The "factory floor" |
| **API** | Application Programming Interface: a fixed way for programs to ask each other for things |
| **API server** (`kube-apiserver`) | The reception desk. Every request goes through it |
| **etcd** | The database of the cluster. People say "et-see-dee" |
| **Controller** | A small program that compares the wish with reality, and repairs the difference |
| **Scheduler** | The program that picks a node for each new Pod |
| **kubelet** | The helper on each node that starts containers and reports back |
| **Container runtime** | The program that really runs containers, such as containerd |
| **Static Pod** | A Pod that the kubelet starts from a file on its own disk |
| **Quorum** | The majority that must agree before a decision counts |
| **HA** | High Availability: the system survives the loss of one part |
| **CRD** | Custom Resource Definition: a way to teach Kubernetes a new kind of object |
| **Finalizer** | A note on an object that says "do not delete me until this work is done" |
| **Namespace** | A room in the cluster, with its own names, rights and budget |
| **Cloud native** (optional) | Built for a world where machines come and go |

---

## 1. What Is It?

### The picture to keep in your head

Think of a company that makes things.

There is a **head office**. Nobody makes products there. People take orders, write them in a big book, plan the work, and check that it is
done.

There is a **factory floor** with many workbenches. The real work happens there. Each bench has a foreman, who reads the orders for this
bench and reports back.

A Kubernetes cluster is built in the same way.

* The head office is the **control plane**.
* The workbenches are the **worker nodes**.
* The foreman of each node is the **kubelet**.
* The products are your **Pods**.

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

**In words:** on the left is the head office with four programs. On the right is a worker node with three helpers and your Pods. Look at the
arrow. It goes *from* the kubelet *to* the front door. The foreman asks the office for work, and reports to it. The connection is encrypted
(HTTPS).

### The definition

**Kubernetes** (short: **K8s**) runs containers across many servers. It joins the servers into one pool. You write down what you want in one
central place, the **Kubernetes API**. Kubernetes then keeps it true.

* **What people call it:** a *container orchestrator*. An orchestrator is a conductor. It does not play an instrument. It makes sure that
  everybody plays together.
* **What it solves:** a server breaks at 03:00. Without Kubernetes, a person wakes up, logs in to another server, and starts the app by hand. With
  Kubernetes, this happens without a person.
* **Where it is used:** web shops, payment systems, and many other services. Our example company Paloma uses six servers, `knode-01` to `knode-06`. They
  run services such as `mart-sales` (orders) and `mart-banking` (payments), and a database named `store-pg`.

### One rule explains the whole drawing

**Everyone talks to the API server. Nobody talks around it.**

`kubectl` talks to the API server. The scheduler does. Each kubelet does. In a normal cluster, only the API server talks to etcd, the filing
cabinet.

```mermaid
flowchart LR
    user["You or ArgoCD (kubectl apply)"] -->|"HTTPS"| api["API server"]
    api <-->|"read and write"| etcd["etcd (database)"]
    api <-->|"watch and repair"| cm["Controller manager"]
    api <-->|"watch and place Pods"| sched["Scheduler"]
    api <-->|"watch and report"| kub["kubelet on each node"]
    kub --> rt["containerd (runtime)"]
    rt --> pod["Your Pods"]
```

**In words:** the API server is in the middle. You are on the left. The database, the controllers, the scheduler and the kubelets all connect to the
middle, and never directly to each other. The kubelet then asks the runtime to start the containers. (ArgoCD is a tool that applies files from Git.
Lesson 0014 explains it.)

Why build it like this? Because one desk can check every visitor, and one book holds the truth. If the scheduler is broken, the others go on
working. They do not even know it.

---

## 2. Why Do We Use It?

### Before and after

```
BEFORE (a person looks after servers):
1. You log in to server-01 and type "docker run mart-sales".
2. At 3:00 AM, server-01 loses power.
3. mart-sales is gone until a person wakes up and starts it on server-02.
4. Each server has its own scripts and its own secrets.

AFTER (Kubernetes looks after servers):
1. You tell the Kubernetes API: "I want 3 copies of mart-sales."
2. That wish is saved in etcd.
3. A controller creates 3 Pods. The scheduler gives them to three nodes.
4. If one node dies, Kubernetes notices, and starts a replacement on another node.
```

How quickly does it notice? After about 40 to 50 seconds without a sign of life (it depends on the version), a node is marked as not ready. By default, its Pods are replaced after
about five more minutes. The waiting is on purpose. A node may only have a short network problem.

### What the architecture gives you

1. **You say what, not how.** You write "3 copies of `mart-banking`". You do not write "log in to server 2, look for the process, start it". This style
   is called *declarative*.
2. **One language for everything.** Pods, Services, databases and network rules are all objects in the same API. You use the same `kubectl` for all of
   them.
3. **It repairs itself.** The controllers never finish. They compare and correct for as long as the cluster lives.
4. **You can extend it.** New kinds of objects can be added without changing Kubernetes itself. At Paloma, the database `store-pg` is such an object.
   Section 3.8 explains how.

### When should you avoid it?

* **One small app on one server.** Docker Compose (Lesson 0003) is much simpler.
* **Nobody has time for operations.** A cluster that you run yourself needs updates, backups of etcd, and care for its certificates. If nobody owns this
  work, use a *managed* Kubernetes, where a cloud company runs the head office for you. Or use something simpler.

---

## 3. How Does It Work?

### 3.1 The staff list

```
HEAD OFFICE (control plane)
  • kube-apiserver          = Reception desk    (checks who you are, takes every order)
  • etcd                    = Filing cabinet    (the only place where the truth is written)
  • kube-controller-manager = Quality manager   (counts, compares, orders a replacement)
  • kube-scheduler          = Dispatch desk     (decides which bench gets a new order)

FACTORY FLOOR (each worker node)
  • kubelet                 = Foreman           (reads orders for this bench, reports back)
  • containerd              = Machinery         (fetches images, runs containers)
  • Cilium or kube-proxy    = Internal mail     (brings packets to the right Pod)
```

**In words:** four roles sit in the office, and three on each bench. If you remember only one thing from this lesson, remember this list. When
something is wrong, you can ask: "Whose job was that?"

Here is what you see when one of them is missing:

| Who is broken? | What still works | What you notice |
| :--- | :--- | :--- |
| **API server** | Running Pods keep running | `kubectl` gets no answer. Nothing can be changed |
| **etcd** | Running Pods keep running | The API server cannot answer or save |
| **Controller manager** | You can still create objects | A new Deployment gets no Pods. Lost Pods are not replaced |
| **Scheduler** | Existing Pods are fine | New Pods stay `Pending`, without any event |
| **kubelet** on one node | The other nodes | This node becomes `NotReady` |

Look at the second column again. **If the head office closes, the factory does not stop at once.** Your customers can still use the app. You only lose
the ability to change and repair things. This fact keeps people calm in a real incident.

### 3.2 The journey of one `kubectl apply`

You type `kubectl apply -f deployment.yaml` with three replicas. What happens?

1. **Reception.** The API server asks: who are you, are you allowed to do this, and is the form filled in correctly?
2. **Filing.** The Deployment is written into etcd. `kubectl` prints `created`. At this moment, *not one container is running yet*.
3. **Counting.** The Deployment controller sees a new Deployment, and creates a ReplicaSet. The ReplicaSet controller sees "3 wanted, 0 there", and
   creates three Pod objects. They have no node.
4. **Dispatch.** The scheduler sees Pods without a node. It picks one for each, and writes the name of the node into the Pod.
5. **Work.** The kubelet on that node sees: "This one is mine." It asks containerd to fetch the image and start the container.
6. **Report.** The kubelet reports `Running`, and later `Ready`.

Nobody sends an order to a colleague. Each one watches the book at the reception, notices something for its own job, and writes the result back.

So `created` means "I have written down your wish". It does not mean "it works". Everyone mixes this up in the beginning.

👉 **Now try 6.1.** You walk into the head office on your own laptop.

### 3.3 Controllers: the repair loop

A **controller** repeats four steps for as long as it lives:

1. Read the wish. In the object this is the part `spec`.
2. Look at reality. This is reported in the part `status`.
3. If they differ, do one thing to bring them closer.
4. Begin again.

There are dozens of controllers: one for Deployments, one for ReplicaSets, one for nodes, and so on. Most are packed into one program, the
`kube-controller-manager`.

This also answers a question that many beginners have: "Why does the Pod come back when I delete it?" The controller does not know that *you* did it. It
only sees "3 wanted, 2 there".

That is also why the loop is so strong. You change the number in the file. A node dies. A dead node comes back with its old Pods. These are three different events, but the loop needs no special plan for each. It counts, compares, and corrects.

### 3.4 The scheduler: finding a place in two steps

For each new Pod the scheduler asks two questions.

1. **Where could it run?** It crosses out nodes that do not fit. Perhaps there is too little free memory. Perhaps the node is closed for maintenance
   (**cordoned**). Perhaps the node says "only special Pods here" (a **taint**, Lesson 0012). This step is called **filtering**.
2. **Where would it run best?** The remaining nodes get points. For example, a node gets more points if it has more free space, or if it has no copy of
   the same app yet. This step is called **scoring**. The best node wins.

If no node remains after step 1, the Pod waits with the status `Pending`, and you find an event named `FailedScheduling`. The scheduler tries again when
something changes.

The scheduler does not start anything. It only writes a name into the Pod's field `nodeName`. In the API this act is called **binding**.

👉 **Now try 6.2.** You send the scheduler home, and see what stops.

### 3.5 etcd and the majority rule

etcd is the only place in the control plane that remembers. If you lose it without a backup, you lose the knowledge of the whole cluster. So production
clusters keep several copies on several servers.

Several copies bring a new question: **what if they disagree?** Imagine that the cable between two groups of servers breaks. Both groups still work. If each
group accepts changes, there are two truths. This is called **split brain**.

etcd solves it like a club with a voting rule. A change counts only when **more than half of all members** have written it down. This majority is the
**quorum**. Two groups can never both have more than half.

One member is the **leader**. All changes go through the leader, who asks the others (the **followers**) to write them down too. The set of rules for
this is an algorithm called **Raft**.

| Members | Majority needed | How many may fail? | Good idea? |
| :---: | :---: | :---: | :--- |
| **1** | 1 | 0 | Only for practice and small labs |
| **2** | 2 | 0 | No. If one fails, the other has no majority. More risk than with one |
| **3** | 2 | 1 | Yes. The normal choice for production |
| **4** | 3 | 1 | No. One more server to pay for, and still only one may fail |
| **5** | 3 | 2 | Yes, if you must survive two failures |

**In words:** divide the number of members by two, round down, and add one. That is the majority. An even number costs more and does not help. This is why
you see three or five, almost never two or four.

As a formula: $\text{Quorum} = \lfloor N / 2 \rfloor + 1$. Lesson 0030 comes back to this idea for other databases.

### 3.6 Static Pods: who starts the starters?

Here is a riddle. The API server runs in a Pod. But Pods are created through the API server. Who starts the first one?

The answer is the **kubelet**. It is a normal service of Linux, managed by systemd (Lesson 0002). It is not a Pod. It gets its orders from two places:

1. From the API server, like everyone else.
2. **From a folder on its own disk:** `/etc/kubernetes/manifests/`.

Every YAML file in that folder is started at once, even if there is no API server yet. Such a Pod is a **static Pod**. In clusters built with the
tool `kubeadm`, the four programs of the head office are started in this way.

You can see them with `kubectl get pods -n kube-system`. What you see there is only a mirror image, called a **mirror Pod**. If you delete the mirror, it comes
back. To stop a static Pod, you must move its file out of the folder.

### 3.7 Every object has the same shape

When you know the shape of one Kubernetes object, you know them all.

```yaml
apiVersion: apps/v1        # which group and version of the API
kind: Deployment           # what sort of object
metadata:                  # who it is: name, namespace, labels
  name: mart-sales
spec:                      # what you WANT
  replicas: 3
status:                    # what IS (written by Kubernetes, never by you)
  readyReplicas: 2
```

**In words:** three wanted, two ready. So something is happening, or something is wrong. Comparing `spec` with `status` is the quickest health check there is.

Kubernetes also adds small notes under `metadata`. You do not write them, but you will meet them:

| Field | Plain meaning | When it helps you |
| :--- | :--- | :--- |
| `uid` | The passport number. Never used twice | Is this the same Pod as an hour ago, or a new one with the same name? |
| `generation` | Counts the changes of your *wish* (`spec`) | Has the controller seen my last change? |
| `resourceVersion` | Changes with *every* write, also of the `status` | Two people save at the same time. The second gets `409 Conflict` instead of erasing the first |
| `ownerReferences` | "My parent is ..." | Which Deployment does this Pod belong to? |
| `finalizers` | "Do not delete me before this work is done" | Why does it hang in `Terminating`? |
| `managedFields` | Which tool wrote which field | Who changed my setting back? |

**What happens when you delete something with children?** You delete a Deployment. It has a ReplicaSet, which has Pods. A controller named **garbage collector**
follows the `ownerReferences`, and removes the children too. Usually this happens quietly in the background.

**Why does something hang in `Terminating`?** Think of moving out of a flat. You want to leave, but the landlord keeps your name on the door until the keys
are back. A finalizer is that note on the door. Some controller must do a job first, such as releasing a disk. Then it removes the note, and the object
disappears. If that controller is broken, the note stays, and you wait forever.

👉 **Now try 6.3 and 6.4.** You read these fields on a real object.

### 3.8 Teaching Kubernetes new words: CRDs and operators

Kubernetes knows Pods and Services. It does not know "a PostgreSQL database with one copy and a nightly backup".

You can teach it:

1. A **CRD** (Custom Resource Definition) adds a new `kind` to the API. From then on, you can store such objects, and `kubectl get` shows them.
2. A **controller** for this new kind does the work.

Both together are called an **operator**. The idea: take the knowledge of an experienced human operator, and put it into a program. Paloma's database
`store-pg` is run by an operator named CloudNativePG. It creates Pods and disks, makes backups, and picks a new main database if the old one dies.

A CRD without its controller is only a form that nobody processes. You can fill it in, it is stored, and nothing happens. Remember this when a new object
"does nothing".

The API server learns the new word while it is running. Nobody restarts it. From this moment it checks the fields of such objects against the form in the CRD, and refuses wrong ones.

The full name of a CRD is its plural word, then a domain: `backups.example.com`. So two companies can both invent a "backup", and the two do not collide. A form can also grow. Then the CRD lists several versions. `served` means "you may still use this version", and `storage` marks the one version in which the objects are saved.

**Three kinds of extension.** Not every new word brings the same amount of help:

1. **Only a form.** The object stores a setting, for example "10% of the visitors get the new version". Another program reads it. The gain over a ConfigMap: the API server checks the fields.
2. **A translator.** You write one short object, such as "a load test with 100 requests per second". The controller makes the Pods and Services for it. After that, it no longer looks after them.
3. **An operator.** It makes the parts *and* stays with them. It makes backups, repairs and updates.

New words behave like old ones. They live in namespaces, `kubectl` can show them, and rights are given in the same way (Lesson 0011).

**Be careful with extensions.**

* Installing one needs the highest rights in the cluster. Some extensions see every object that anybody creates, also passwords. So check who made it, and what rights it asks for.
* Every extension makes your cluster a little special. If you have several clusters, install the same ones everywhere, from files in Git.
* First ask whether the normal kinds are enough. Often a Deployment and a DaemonSet do the job.
* Do not store the data of your program (orders, customers) as Kubernetes objects. etcd is small, and made for settings.

Do you want to write one yourself one day? Start with a ready toolbox such as **Kubebuilder**. The form in the CRD can check types, ranges and simple rules, and fill in default values. For harder checks, the API server can ask your own program over HTTPS. This is called an **admission webhook**. The program needs a certificate that the API server trusts. It may run inside the cluster or outside.

### 3.9 Namespaces: rooms in one building

A **Namespace** is a room in the cluster. It gives you four things:

1. **Names are free again.** A Service `web` may exist in the room `test` and in the room `shop`. In one room, a name may be used once for each kind of object.
2. **Keys for rooms.** A team may change everything in `test`, and only look in `shop` (Lesson 0011).
3. **A budget for each room.** One team cannot use up the whole cluster (Lesson 0012).
4. **Easy cleaning.** If you delete a Namespace, everything in it is deleted too: Pods, Services, Secrets, and also the requests for disks. There is no question, and no way back.

Do not mix this up with the *namespaces of Linux*. Those build the walls of one container (Lesson 0003). A Kubernetes Namespace only sorts objects. It is written with a capital letter to show the difference.

**Some objects have no room.** Nodes, StorageClasses, PersistentVolumes, ClusterRoles, and Namespaces themselves belong to the whole building. You see it in the column `NAMESPACED` of
`kubectl api-resources`.

**Every cluster is born with four rooms:**

| Namespace | What is inside |
| :--- | :--- |
| `default` | Everything for which you name no Namespace. Better give each app its own room |
| `kube-system` | The staff of the cluster. Do not put your own apps there |
| `kube-public` | A few facts that everybody may read, even without a login |
| `kube-node-lease` | The signs of life of the nodes |

The last one is a clever saving. Each kubelet must say "I am still here" every few seconds. The full report of a node is long. So the kubelet renews a tiny object, a **Lease**, and sends the long
report less often. This keeps etcd quiet.

**How thick are the walls?** Thin. All rooms share the nodes, the Linux kernel, and the head office. And without a NetworkPolicy (Lesson 0010), a Pod may call Pods in every other room. People speak of **tenants**, the
parties who share a cluster:

* **Soft multi-tenancy**: teams who trust each other share one cluster, each in its own Namespace. This is cheap and quick.
* **Hard multi-tenancy**: customers who do not know each other, or strange code. Give each one a cluster of its own. If a program breaks out of its container, a Namespace does not stop it.

---

### 🔎 Going deeper (optional, skip on first read): the seven stages inside the API server

Every `kubectl apply` passes these stages. If one says no, the request ends there, and nothing is saved.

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
[ 6. Write to etcd ] ────────────> Saves the final object into etcd (waits for Raft quorum)
   │
   ▼
[ 7. HTTP 200 / 201 Response ] ──> Tells kubectl "deployment.apps/mart-sales configured"
```

**In words, like an airport:**

1. **Authentication** — show your passport. The API server checks a certificate or a token.
2. **Authorization** — show your boarding pass. You are known, but may you do *this*? The rules are called **RBAC**, Role-Based Access Control (Lesson 0011).
3. **Mutating admission** — someone adds a luggage tag. "Mutating" means changing. Here missing values can be filled in, or a helper container added.
4. **Schema validation** — is the form complete, and is each value of the right type?
5. **Validating admission** — the security check. It may only say yes or no.
6. **Write** — your name goes into the list.
7. **Answer** — you get your receipt.

Why does stage 3 come before stage 5? Because the security check must look at the *final* luggage. If something could be added after the check, the check
would be worthless.

Stages 3 and 5 can call programs outside the API server. Such a call is a **webhook**. If the program behind a webhook is down, it can block the whole
cluster. Scenario 2 in Section 9 shows this.

The API server itself is **stateless**. That means it keeps nothing on its own disk. So you can run several of them side by side, behind one shared address.
Such an address is called a **VIP** (virtual IP). In a cluster with such an address, one API server may fail without anybody noticing.

### 🔎 Going deeper (optional, skip on first read): how controllers watch without shouting

A controller could ask every second: "Any news? Any news?" With hundreds of controllers and thousands of objects, the API server would do nothing but
answer. So they work differently.

```mermaid
flowchart LR
    api["API server"] -->|"1. List, then Watch stream"| ref["Reflector"]
    ref -->|"2. Updates local memory"| cache["Informer cache"]
    ref -->|"3. Puts the key ns/name in a queue"| wq["Workqueue"]
    wq -->|"4. A worker takes one key"| rec["Reconcile: compare spec and status"]
    rec -->|"5. Sends the fix"| api
```

**In words:**

1. **List and watch.** The controller asks once for the full list. Then it keeps one long connection open. The API server sends each change: `ADDED`,
   `MODIFIED` or `DELETED`. The controller remembers the `resourceVersion` of the last message, so it can continue there after a break. On the network this
   is one HTTP answer that never ends (`?watch=true&resourceVersion=...`).
2. **Informer and cache.** The controller keeps a copy in its own memory. Reading from it is quick, and does not disturb etcd.
3. **Workqueue.** Only the name of the changed object goes into a queue, such as `mart-app/mart-sales`. If it changes ten times in one moment, the queue
   holds it once. If the work fails, the name goes back into the queue.
4. **Reconcile.** A worker takes a name, looks at the newest state, compares, and
5. sends the correction to the API server.

Notice step 4. The controller does not act on the *message*. It looks at the *current state*. So a lost message does no lasting harm. Engineers call this
**level-triggered**: like a water tank that is filled whenever the level is low, not only when somebody rings a bell.

### 🔎 Going deeper (optional, skip on first read): how etcd reads, and why its file grows

**Two ways to read.**

* A **linearizable** read is guaranteed to be up to date. The leader first makes sure that it still has the majority. This is what Kubernetes asks for when the
  answer must be correct.
* A **serializable** read comes from the memory of one member. It is quicker, but may be slightly old.

**Why the file grows.** etcd does not overwrite. It keeps old versions of each object for a while. This is called **MVCC**, Multi-Version Concurrency
Control. Watches need this history to continue after a break.

* **Compaction** deletes old versions inside the file. The API server asks etcd to do this every few minutes by default. etcd can also do it by itself,
  with the option `--auto-compaction-retention`.
* Compaction leaves empty space *inside* the file. The file on the disk does not get smaller. It is like taking books off a shelf: the shelf stays as wide as
  before.
* **Defragmentation** (`etcdctl defrag`) makes the file smaller. During this work the member does not answer. So do it one member at a time.

Kubernetes stores its objects in etcd under keys that begin with `/registry/`.

### 🔎 Going deeper (optional, skip on first read): names, versions and addresses in the API

**GVK and GVR.** These two short words confuse many people.

* **GVK** is **Group, Version, Kind**. You use it in YAML. `apiVersion: apps/v1` and `kind: Deployment` mean group `apps`, version `v1`, kind `Deployment`.
* **GVR** is **Group, Version, Resource**. It is the web address of the same thing, in small letters and in the plural: `deployments`.

`kubectl` translates one into the other for you. Here are the addresses:

| What | Address |
| :--- | :--- |
| Pods (the old **core** group) | `/api/v1/namespaces/{namespace}/pods` |
| Deployments (a **named** group) | `/apis/apps/v1/namespaces/{namespace}/deployments` |
| Nodes (they belong to the whole cluster) | `/api/v1/nodes` |
| StorageClasses (whole cluster, named group) | `/apis/storage.k8s.io/v1/storageclasses` |

**Which language do they speak?** You write YAML. `kubectl` turns it into JSON and sends it over HTTPS. The programs of the control plane mostly use **Protobuf** with each other, a short format for machines (Lesson 0028). The built-in objects lie in etcd in this format too.

The core group is older than the idea of groups. Its name is empty. So you write only `apiVersion: v1`, and the address begins with `/api/` and not with
`/apis/`. Pods, Services, ConfigMaps, Secrets, Nodes and Namespaces live there.

**How stable is a version?**

* `v1alpha1`: an experiment. Normally switched off. It may disappear.
* `v1beta1`: tested, but details may still change. Since Kubernetes 1.24, *new* beta versions are switched off by default.
* `v1`: stable. You can rely on it for a long time. The official word is GA, General Availability.

**Three ways to delete a parent.**

1. **Background** (the normal way): the Deployment disappears at once. The garbage collector removes its children a little later.
2. **Foreground** (`--cascade=foreground`): the children go first. Until then, the Deployment stays with the status `Terminating` and a finalizer named
   `foregroundDeletion`. Only children marked with `blockOwnerDeletion: true` hold it back.
3. **Orphan** (`--cascade=orphan`): only the Deployment is deleted. The ReplicaSet and the Pods live on without a parent. This is useful when you must recreate
   a Deployment without stopping the app.

**How a finalizer works, step by step:**

```
User runs "kubectl delete pvc data-pg"
   │
   ▼
Does metadata.finalizers contain any entries?
   ├── NO  ──> Object is immediately removed from etcd.
   └── YES ──> API server sets metadata.deletionTimestamp (Status shows "Terminating")
               Object stays in etcd until the owning controller
               cleans up external disks/resources and removes its finalizer string!
```

**In words:** a **PVC** is a request for a disk (Lesson 0008). When you delete it, the API server looks for notes on the door. With no note, it is gone at once.
With a note, the API server only writes the time of the request into `deletionTimestamp`. The object waits until the last note is removed. Typical notes are
`kubernetes.io/pvc-protection` on a disk request, and `resources-finalizer.argocd.argoproj.io` on an ArgoCD application.

**Client-side and server-side apply.** Suppose that two tools change the same Deployment. ArgoCD sets the image. An autoscaler (a program that changes the
number of copies, Lesson 0012) sets `replicas`. Who wins?

* **Client-side apply** is the default of `kubectl apply`. `kubectl` stores your last file in a long note on the object, the annotation
  `kubectl.kubernetes.io/last-applied-configuration`. Next time it compares three things on your laptop: the last file, the new file, and the live object. With
  several tools this can go wrong, because the note knows only one of them.
* **Server-side apply** (`kubectl apply --server-side`, stable since v1.22) moves this work to the API server. It remembers for each *field* who set it. If two tools
  want the same field, you get a clear conflict message, and nothing is lost silently.

### 🔎 Going deeper (optional, skip on first read): where Kubernetes comes from

**The history.** Google ran nearly all its services in containers long before Docker became popular. A system named **Borg** decided which machine ran what. Later came a second one, named
**Omega**. In 2014, engineers from Google made Kubernetes public as a new, open project. In 2015 it was given to a new neutral foundation, the **CNCF** (Cloud Native Computing Foundation). So
Kubernetes is not a copy of Borg. It was written new, by people who had already made the mistakes once.

**The race.** Around 2016, several tools wanted to be *the* orchestrator. Docker Swarm and Mesos were the best known. Kubernetes won. It was open, many large companies supported it, and other
people could extend it.

**Why did Google give it away?** Many customers were tied to the largest cloud company. A layer that looks the same on every cloud makes it easier to move. This gives you two things:

* **The machines are hidden.** Your YAML says "three copies, half a gigabyte each". It does not say which server, or whose server.
* **You can take your app with you.** The same Deployment runs on a laptop, in your own server room, and in a cloud. But not everything moves so easily. Disks, load balancers, and the login system of each cloud
  are different.

**The "operating system of the cloud".** You will hear this phrase. Linux hides the processors and memory chips of one computer, and gives each program a turn. Kubernetes does the same one level higher. It
hides many computers, and gives each Pod a place.

**Three words that people mix up:**

| Word | Plain meaning |
| :--- | :--- |
| **Microservices** | One app is cut into small programs. Each has its own team, its own versions and its own number of copies. The opposite is a **monolith**, one large program |
| **Cloud native** | An app that is *built* for changing machines. It can grow by adding copies, it survives the loss of a copy, and it can be updated in small steps |
| **In the cloud** | The app runs on rented computers. An old program on a rented server is in the cloud, but it is not cloud native. And a cloud native app can run in your own cellar |

**Names.** Kubernetes objects are written with a capital letter: a Service, a Deployment. In normal writing, a "service" can be anything. Old texts say *master node*. Today the word is **control plane node**.
And be careful with old books and blog posts. There are about three new versions of Kubernetes each year, and each one is supported for about 14 months. An example that is three years old may no longer work.

### 🔎 Going deeper (optional, skip on first read): more about the office and the floor

**No customers in the office.** On a laptop, one node does everything. In production, normal apps should not run on the control plane nodes. A hungry app could take the memory that etcd needs. `kubeadm`
protects these nodes with a taint (Lesson 0012), so normal Pods stay away.

**Three offices, three places.** Three control plane nodes in one rack all lose power together. Put them in different racks, buildings or zones. A **zone** is a part of a cloud with its own power and
network. The places must be near each other, because the members of etcd must agree on every change.

**A fifth member of staff.** In a cloud there is also the **cloud controller manager**. It speaks with the cloud company. When you create a Service of the type `LoadBalancer`, it orders a real load balancer. It also notices
when a machine has been deleted. In your own building, or in `kind`, it is missing. Then something else must do this work.

**One more point for the score.** When the scheduler gives points, a node that already has the image gets a few more. The Pod can start sooner there.

**What kind of computer can be a node?** A real server, a virtual machine, or a rented one, with the processor type `amd64` or `arm64`. The control plane needs Linux. A worker may also run Windows Server, for
Windows containers. A container always needs the matching system, so such Pods get the rule `nodeSelector: kubernetes.io/os: windows`.

---

## 4. Decision Trees: How Big a Control Plane, and How to Change Objects

### 4.1 How many control plane nodes do I need?

```
Where is this cluster running?
│
├── Local laptop learning / quick CI test?
│   └── Single-node cluster (Kind, Minikube, K3s) — 1 node runs Control Plane + Worker
│
├── Lab / Dev cluster (e.g., mart-lab)?
│   └── 1 Control Plane node (1 etcd) + Worker nodes
│       • Simple, low RAM/CPU cost
│       • Warning: Zero HA — if the control plane node reboots, the API stops
│
└── Production cluster?
    │
    ├── Standard HA (up to many hundreds of nodes) ──> Stacked etcd (3 Control Plane nodes behind a VIP or load balancer)
    │   • etcd runs as a Static Pod on each of the 3 control plane nodes
    │   • Easiest to manage and upgrade with kubeadm
    │
    └── Very large scale, or an extremely busy etcd ──> External etcd
        • 3 or 5 dedicated etcd servers separate from the API server nodes
        • More servers, more certificates, more work
```

**In words:** ask first what it costs you when the head office is closed. On a laptop: nothing. In a lab: a coffee break. In production: you cannot repair or
change anything, so pay for three. "Stacked" means that etcd lives on the same servers as the API server. "External" means that it has its own servers. Most
teams should choose stacked.

### 4.2 Which command changes an object?

```
Need to create or update a Kubernetes object?
│
├── The object is described in a file (Git / CI / ArgoCD)?
│   ├── One tool manages it ──> kubectl apply -f file.yaml (or GitOps sync)
│   └── Several tools share its fields (e.g. autoscaler + ArgoCD) ──> kubectl apply --server-side -f file.yaml
│
├── A quick change of one field, for a test or an emergency?
│   └── Use kubectl patch / kubectl scale / kubectl annotate
│
└── A field that may not be changed later (immutable, like a Job's spec.template)?
    └── Use kubectl replace --force (deletes & recreates — causes a short interruption!)
```

**In words:** normally, change the file and apply it. The quick commands are fine for a test. After an emergency, bring the same change into the file, or it will be
lost with the next `apply`. You learned this the hard way in Lesson 0004, Story 3.

---

## 5. Tradeoffs

### 5.1 Stacked `etcd` or external `etcd`

| Question | Stacked `etcd` (the normal `kubeadm` way) | External `etcd` (its own servers) |
| :--- | :--- | :--- |
| **How many control servers for HA?** | 3 | 6 (3 for the API server and its friends, 3 for `etcd`) |
| **Who sets it up?** | `kubeadm` does most of it | You manage certificates and upgrades of `etcd` yourself |
| **Do they disturb each other?** | They share disk and processor | `etcd` has a fast disk for itself |
| **What do you lose when one server dies?** | One API server *and* one `etcd` member | Only one of the two |
| **Good for** | Most clusters | Very large or very busy clusters |

### 5.2 Client-side or server-side apply

| Question | `kubectl apply` | `kubectl apply --server-side` |
| :--- | :--- | :--- |
| **Where is the comparison made?** | On your laptop | In the API server |
| **How does it remember?** | A long note (annotation) on the object. Annotations may have at most 256 KiB, so very large objects can fail | `metadata.managedFields`, with an owner for each field |
| **Several tools on one object?** | Easy to overwrite each other | Conflicts are reported. `--force-conflicts` takes over on purpose |
| **Good for** | One person or one tool | GitOps, operators, very large objects |

### 5.3 Three ways to delete a parent

| Way | Option | What happens | When to use it |
| :--- | :--- | :--- | :--- |
| **Background** | `--cascade=background` (default) | The parent goes at once, the children a little later | Every day |
| **Foreground** | `--cascade=foreground` | The parent waits until its children are gone | A script must know that all Pods are really gone |
| **Orphan** | `--cascade=orphan` | Only the parent goes. The Pods live on | You must recreate the Deployment without stopping the app |

---

## 6. Commands and Hands-On

> **The human rule:** short commands, at most one pipe. Look first, change second.

### 6.1 Visit the head office on your own laptop

Your `kind` cluster has a complete head office. The "node" is a container, so you can walk in. This is hard to do in a company, and free here.

**Step 1.** Make sure that you talk to the practice cluster.

```bash
kubectl config current-context
```

**What you should see:** `kind-shop`. **If you see any other name, stop here.** The next steps break things on purpose.

* Is the cluster missing? Create it with `kind create cluster --name shop`.
* Does another context answer? Switch with `kubectl config use-context kind-shop`.
* Did you give your cluster another name? Then the node is called `YOURNAME-control-plane`. Use this name in all steps below.

**Step 2.** List the staff.

```bash
kubectl get pods -n kube-system
```

`kube-system` is the namespace for the cluster's own Pods. **What you should see:** `etcd-shop-control-plane`, `kube-apiserver-shop-control-plane`,
`kube-controller-manager-shop-control-plane` and `kube-scheduler-shop-control-plane`. There are also `coredns` (the DNS of the cluster), `kube-proxy` and `kindnet` (the
network).

The first four names end with the name of the node. That is how you recognise a static Pod.

**Step 3.** Walk into the node.

```bash
docker exec -it shop-control-plane bash
```

Your prompt changes. You are now "logged in on the server".

**Step 4.** Look into the folder of the static Pods.

```bash
ls /etc/kubernetes/manifests
```

**What you should see:** `etcd.yaml`, `kube-apiserver.yaml`, `kube-controller-manager.yaml` and `kube-scheduler.yaml`.

**Step 5.** Ask the foreman how it is.

```bash
systemctl status kubelet
```

**What you should see:** `active (running)`. The kubelet is a service of Linux, not a Pod. Press `q` if you do not get your prompt back.

**Step 6.** List the running containers of this node. `crictl` is like `docker ps`, but for Kubernetes nodes.

```bash
crictl ps
```

**What you should see:** the same names as in step 2, now as containers.

### 6.2 Experiment: send the scheduler home

You will take one person out of the office, and watch what stops.

**Step 1.** Still inside the node, move the scheduler's file out of the folder.

```bash
mv /etc/kubernetes/manifests/kube-scheduler.yaml /root/
```

The kubelet notices it within about 20 seconds, and stops the scheduler. Check it. Repeat this until it prints nothing:

```bash
crictl ps | grep scheduler
```

**Step 2.** Leave the node.

```bash
exit
```

**Step 3.** Create a test app.

```bash
kubectl create deployment test-app --image=nginx:alpine -n default
```

If it says `already exists`, delete the old one first (step 8), and run this step again.

**Step 4.** Look at the Pod.

```bash
kubectl get pods -n default
```

**What you should see:** `Pending`. (If it is `Running`, you were too fast, and the scheduler was still there. Delete the Deployment as in step 8, and try again from step 3.) Ask why, with `kubectl describe pod -l app=test-app -n default`. The events are empty. That is the clue. If a node were full, the
scheduler would *say* so. Here nobody is at the desk to say anything.

**Step 5.** Bring the scheduler back.

```bash
docker exec shop-control-plane mv /root/kube-scheduler.yaml /etc/kubernetes/manifests/
```

**Step 6.** Wait half a minute, and look again.

```bash
kubectl get pods -n default
```

**What you should see:** `Running`. The Pod waited patiently. The scheduler came back, read the book, and did its job. Nobody had to repeat the order. If it is still `Pending`, wait another half
minute. The kubelet must first notice the file, and then start the scheduler.

**Step 7.** Now you. Do the same with `kube-controller-manager.yaml`. Wait again until its container is gone (`crictl ps | grep controller-manager` prints nothing). Then create a *new* Deployment with another name. What is missing this time? Say it before you look.
(The answer: there is a Deployment, but no ReplicaSet and no Pod.) Bring the file back, and watch it repair itself.

**Step 8.** Clean up.

```bash
kubectl delete deployment test-app -n default
```

Use the same command with the name of your second Deployment from step 7.

After this experiment you know more about the control plane than any drawing can tell you.

### 6.3 Ask the cluster what it knows

| Command | What it does | When you use it |
| :--- | :--- | :--- |
| `kubectl api-resources` | Lists all kinds of objects, with short names and group | You look for the exact name or the short form (`po`, `rs`, `sc`) |
| `kubectl api-resources --namespaced=false` | Only objects that belong to the whole cluster | Do I need `-n`? |
| `kubectl api-versions` | Lists all groups and versions | Is `gateway.networking.k8s.io/v1` available here? |
| `kubectl explain <resource>.<field>` | Explains one field | What does this field mean, and what is allowed? |
| `kubectl explain <resource> --recursive` | Shows the whole tree of fields | Where exactly does this field belong? |

**Step 1.** Look for a kind of object.

```bash
kubectl api-resources | grep deploy
```

**What you should see:** one row: the name `deployments`, the short name `deploy`, the version `apps/v1`, `true` (it lives in a namespace), and the kind `Deployment`.

At a company with an operator for databases, `grep cluster` would also show a row such as `clusters   postgresql.cnpg.io/v1   true   Cluster`. That row exists because of a
CRD (Section 3.8).

**Step 2.** Ask what a field means.

```bash
kubectl explain deployment.spec.strategy.rollingUpdate
```

**What you should see:** the fields `maxSurge` and `maxUnavailable`, their type, and a description. `IntOrString` means that you may write a number or a percentage.

### 6.4 Look at a real object

Create something to look at first. In your practice cluster, apply the file from Lesson 0004:

```bash
kubectl apply -n shop -f ~/devops-lab/0004/deployment.yaml
```

If the namespace or the image is missing, repeat steps 6 to 9 of Section 6.1 there. Then wait until all Pods are `1/1`:

```bash
kubectl get pods -n shop
```

| Command | What it does | When you use it |
| :--- | :--- | :--- |
| `kubectl get deploy shop-api -n shop -o yaml` | Prints the whole object, with `spec` and `status`. It is much longer than your file, because Kubernetes has filled in a default value for many fields that you left out | To see what the cluster really has |
| `kubectl get deploy shop-api -n shop -o yaml --show-managed-fields` | Also shows who owns which field (hidden by default) | Who changed my setting? |
| `kubectl get --raw '/livez?verbose'` | Asks the API server about its health | Is the head office well? |
| `kubectl get --raw '/readyz?verbose'` | Asks if it is ready to work | Is etcd connected? |
| `kubectl get --raw /apis/apps/v1` | Calls a web address of the API directly | To see that `kubectl` is only a web client |
| `kubectl get pods -n shop -w` | Shows changes live | To follow an update |

**Step 1.** Ask the API server for a health report. This only reads.

```bash
kubectl get --raw '/livez?verbose'
```

**What you should see:** many lines with `[+]` and `ok`, and at the end `livez check passed`. A line with `[-]` would show the sick part.

**Step 2.** Look only at etcd.

```bash
kubectl get --raw '/readyz?verbose' | grep etcd
```

**What you should see:** `[+]etcd ok` and `[+]etcd-readiness ok`.

**Step 3.** Find the parent of a Pod.

```bash
kubectl get pod -n shop -o yaml | grep -A 6 ownerReferences
```

`-A 6` shows six more lines after each hit. **What you should see:** `kind: ReplicaSet`, a name, and `controller: true`.

**Step 4.** Compare the wish number with the seen number.

```bash
kubectl get deploy shop-api -n shop -o yaml | grep -i generation
```

**What you should see:** `generation` and `observedGeneration` with the same number. So the controller has seen your last change. If `observedGeneration` is smaller for a
long time, ask yourself whether the controller manager is healthy.

#### Advanced (optional): a table of your own

The simple commands above are enough for daily work. If you have 50 Deployments, a small table helps:

```bash
kubectl get deploy -n shop -o custom-columns=NAME:.metadata.name,GEN:.metadata.generation,OBS:.status.observedGeneration
```

### 6.5 Preview, apply and delete with care

| Command | What it does | When you use it |
| :--- | :--- | :--- |
| `kubectl diff -f deploy.yaml` | Shows what *would* change | **Always before** a change in production |
| `kubectl apply --server-side -f deploy.yaml` | Applies, and remembers the owner of each field | Several tools share the object |
| `kubectl delete deploy test-app --cascade=orphan` | Deletes the Deployment, keeps its Pods | Emergency repair without a stop (**changes the cluster**) |
| `kubectl delete deploy test-app --cascade=foreground` | Waits until the Pods are gone | A script needs a clean end (**changes the cluster**) |

### 🔎 Going deeper (optional, read along): caring for the control plane of a company cluster

You can skip this whole block on the first read.

You need these commands only if you run your own cluster with `kubeadm`. They run *on a control plane node*, such as `knode-01`.

> ⚠️ **Warning:** `etcdctl snapshot restore`, `etcdctl defrag`, and any edit of `/etc/kubernetes/manifests/*.yaml` touch the brain of the cluster. Take a fresh backup of etcd first, and read
> the current state.

**Step 1.** When do the certificates of the cluster end? This only reads.

```bash
sudo kubeadm certs check-expiration
```

*What you should see*: a table with `apiserver`, `apiserver-etcd-client`, `etcd-server` and others, and a column `RESIDUAL TIME` (time left). `kubeadm` makes certificates for one year. When
they end, `kubectl` stops working.

**Step 2.** Is etcd healthy?

The next command is long. It is one command with an address and three files:

* `ETCDCTL_API=3` chooses version 3 of the etcd language. New versions of `etcdctl` do not need it any more.
* `--endpoints` is the address of etcd.
* `--cacert`, `--cert` and `--key` are the ID card. etcd talks only to those who can show one.
* The last words are the real question: `endpoint status`.

```bash
sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key endpoint status --write-out=table
```

*What you should see*: a table with `VERSION`, `DB SIZE`, `IS LEADER` and `RAFT TERM`. Compare `DB SIZE` with the size limit of etcd. The default limit is 2 GiB. Many teams raise it to 8 GiB.

You can try the same in your `kind` cluster, where `etcdctl` is inside the etcd Pod:

```bash
kubectl exec -n kube-system etcd-shop-control-plane -- etcdctl --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key endpoint status --write-out=table
```

**Step 3.** Save a backup. It is called a **snapshot**.

```bash
sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key snapshot save /tmp/etcd-backup.db
```

*What you should see*: `Snapshot saved at /tmp/etcd-backup.db`. The file holds everything, also all passwords of the cluster. Protect it, and store a copy on another computer.

**Step 4.** Check that the backup is good. An unchecked backup is only a hope.

```bash
sudo ETCDCTL_API=3 etcdctl --write-out=table snapshot status /tmp/etcd-backup.db
```

*What you should see*: `HASH`, `REVISION`, `TOTAL KEYS` (more than 0) and `TOTAL SIZE`.

> **Version note:** since etcd 3.5, `snapshot status` and `snapshot restore` belong to a sister tool named `etcdutl`. In etcd 3.6 they were removed from `etcdctl`. If the command is unknown, use
> `sudo etcdutl snapshot status /tmp/etcd-backup.db --write-out=table`. Lesson 0015 practises the backup, and explains the restore.

**Step 5.** Read the kubelet's log, and look for the API server's container.

```bash
sudo journalctl -u kubelet -n 50 --no-pager
```

```bash
sudo crictl ps | grep kube-apiserver
```

*What you should see*: no repeated `connection refused` or certificate errors, and `kube-apiserver` with the state `Running`.

---

## 7. Config Line by Line

You will read these files more often than you write them. `kubeadm` or `kind` writes them for you.

You already know the shape: `apiVersion`, `kind`, `metadata`, `spec`. The API server is a Pod like any other. Only its start command is long.

### 7.1 The API server: `/etc/kubernetes/manifests/kube-apiserver.yaml`

In your `kind` cluster you can print the real file with `docker exec shop-control-plane cat /etc/kubernetes/manifests/kube-apiserver.yaml`. The version below is shortened.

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

**Read it in three groups:**

1. *Where am I?* `hostNetwork: true` means that the Pod uses the network of the node itself. The API server must be reachable before the Pod network exists. `--advertise-address` and
   `--secure-port=6443` say at which door it waits.
2. *Whom do I trust?* `--client-ca-file` names the authority that signs ID cards. A **CA** is a Certificate Authority. `--authorization-mode=Node,RBAC` says which rules decide what someone may do.
   The two `--tls-...` lines are its own ID card.
3. *Whom do I need?* `--etcd-servers` is the address of the filing cabinet. If this is wrong, nothing works.

`--service-cluster-ip-range` is the range from which Services get their addresses. `10.96.0.0/12` is the common default.

### 7.2 etcd: `/etc/kubernetes/manifests/etcd.yaml`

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

**The lines worth remembering:**

* `--data-dir` is the folder with all the knowledge of the cluster. Protect this disk, and make it a fast one.
* Port `2379` is for clients (the API server). Port `2380` is for the talk between the members of etcd.
* `--heartbeat-interval=100` and `--election-timeout=1000` belong together. The leader says "I am here" every 100 milliseconds. If a follower hears nothing for about a second, it asks for a new vote.
* `--quota-backend-bytes` is the largest allowed size of the database. When it is full, etcd stops accepting changes (Scenario 1 in Section 9).

### 🔎 Going deeper (optional, use it like a dictionary): the fields under `metadata`

Do not read this part from start to end. Open it when you meet one of these fields. Each block answers the same questions: what is it, which values are normal, and how does it help when something
is wrong?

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

## 8. What Can You Change?

**Blast radius** means: how much breaks if I get this wrong? All settings in this table belong to the control plane or to a whole node, so the answer is "a lot". Change them on a practice cluster
first, one node at a time, and with a backup.

| Setting | Where to Change | Default | Blast Radius / Risk |
| :--- | :--- | :--- | :--- |
| **API Server Flags** | `/etc/kubernetes/manifests/kube-apiserver.yaml` | Depends on `kubeadm` | **Critical**: Saving edits auto-restarts `kube-apiserver` in ~10s; a YAML typo takes the API down on that node. |
| **`etcd` Quota Size** | `/etc/kubernetes/manifests/etcd.yaml` (`--quota-backend-bytes`) | `2147483648` (2 GiB) | **High**: Raise to `8589934592` (8 GiB) on busy clusters to prevent read-only `database space exceeded` lockups. |
| **`etcd` Election Timeout** | `/etc/kubernetes/manifests/etcd.yaml` (`--election-timeout`) | `1000` ms | **High**: Increase slightly only on high-latency links; keep at least 5–10x `--heartbeat-interval`. |
| **Static Pod Manifest Path** | `/var/lib/kubelet/config.yaml` (`staticPodPath`) | `/etc/kubernetes/manifests` | **Critical**: Changing without moving manifests drops control plane Pods on that node. |
| **Kubelet Cgroup Driver** | `/var/lib/kubelet/config.yaml` (`cgroupDriver`) | `systemd` (modern) | **Critical**: Must match `containerd` (`SystemdCgroup = true`). Mismatch crashes `kubelet`. |

---

## 9. Troubleshooting

### First question: is it the office or the factory?

* `kubectl` answers, but one app is ill. Then the office works. Look at the app (Lessons 0004 and 0007).
* `kubectl` does not answer at all. Then look at the office, in this order:

1. **Can I reach the API server?** Run `kubectl get --raw '/livez?verbose'`. No answer may also mean that your VPN or your network is down. Check that first. It is cheap.
2. **Are its containers running?** On a control plane node: `sudo crictl ps -a | grep kube-apiserver`, then the same for `etcd`.
3. **Does etcd have a majority, and enough space?** Use `etcdctl endpoint status` and `etcdctl alarm list` (with the ID card options from Section 6).
4. **What does the foreman say?** Run `sudo journalctl -u kubelet -n 50 --no-pager`.

The three stories below are from company clusters, so they are **read along**. They are rare and serious. Read them for the way of thinking, not to memorise the commands.

---

### Scenario 1: `etcd` Database Space Exceeded (Cluster Locked Read-Only)
* **What people see**: Every `kubectl apply` fails with `etcdserver: mvcc: database space exceeded`. Reading still works. Nothing can be written, in the whole cluster.
* **What it means**: The filing cabinet is full. etcd reached its size limit (2 GiB by default). It raised an alarm named `NOSPACE`, and now it refuses new paper.
* **The plan in plain words**: look at the alarm, throw away old history, make the file smaller, and switch off the alarm. The order matters. The alarm stays on until *you* switch it off, even when there is
  space again.
* **Step by step** (run on `knode-01`):
  1. Check active alarms (read-only):
     ```bash
     sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key alarm list
     ```
  2. Find the current revision (read-only). Look for `"revision":` in the output, and note its number. Do not take `raftTerm` or `raftIndex`:
     ```bash
     sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key endpoint status --write-out=json
     ```
  3. Compact up to the current revision (replace `<rev>` with the number from step 2):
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
  6. Long-term prevention: raise `--quota-backend-bytes=8589934592` in `/etc/kubernetes/manifests/etcd.yaml`. Also ask *what* filled it. Often one tool creates thousands of objects or events.
* **What it teaches**: full storage is one of the most common causes of trouble in every system. Watch the size *before* it is full.

### Scenario 2: Broken Admission Webhook Blocks the Entire Cluster
* **What people see**: Nobody can create a Pod or a Deployment. `kubectl apply` returns `Internal error occurred: failed calling webhook "...": connection refused`.
* **What it means**: The API server must ask an outside guard before it lets anything in (an *admission webhook*, see the seven stages in Section 3). The guard is not at the desk. The rule says
  `failurePolicy: Fail`, which means "if the guard does not answer, let nobody in".
* **The trap**: the guard is often a Pod in the same cluster. To start, it would have to pass itself.
* **Step by step**:
  1. List webhook configurations (read-only):
     ```bash
     kubectl get validatingwebhookconfigurations
     ```
  2. Check the failing webhook's service/namespace (`kubectl describe validatingwebhookconfiguration <name>`). If the backend Pod has crashed, repair that Pod first!
  3. **Emergency break-glass fix** (only if the webhook Pod cannot start because it is blocking *itself*, or if it belongs to a removed tool): delete or patch the webhook configuration:
     ```bash
     kubectl delete validatingwebhookconfiguration <webhook-name>
     ```
     ⚠️ This removes a guard. Until it is back, its rules are not checked. Save the object to a file first, with `kubectl get validatingwebhookconfiguration <webhook-name> -o yaml > webhook-backup.yaml`.
* **What it teaches**: a safety tool can become the reason for the outage. Ask of every guard: "What happens when it is ill?"

### Scenario 3: Total `etcd` Quorum Loss (2 of 3 Control Nodes Dead)
* **What people see**: `kubectl` hangs, and then says `Error from server: etcdserver: no leader`. The customers may notice nothing, because running Pods keep running.
* **What it means**: Three members were planned. Only one is alive. The majority is two, so nobody can be the leader. etcd refuses to write, and also refuses reads that must be up to date. It prefers no answer to
  a wrong answer.
* **First idea, always**: bring one of the two dead servers back. As soon as two members are alive, etcd works again by itself, and nothing is lost.
* **Last resort** (**Warning — this throws away everything since the backup. Only do it if the dead nodes cannot be recovered**):
  1. Make sure that you have a checked snapshot file (`/tmp/etcd-backup.db`).
  2. Restore onto a clean `--data-dir` (for example `/var/lib/etcd-restored`), update `/etc/kubernetes/manifests/etcd.yaml` to point `--data-dir` there, or rebuild the cluster members using `etcdctl snapshot restore`:
     ```bash
     sudo ETCDCTL_API=3 etcdctl snapshot restore /tmp/etcd-backup.db --data-dir=/var/lib/etcd-restored --name=knode-01 --initial-cluster=knode-01=https://192.0.2.215:2380 --initial-advertise-peer-urls=https://192.0.2.215:2380
     ```
     With etcd 3.6 and newer, the command is `etcdutl snapshot restore` with the same options. Lesson 0015 comes back to this, and practises the snapshot on a laptop.
* **What it teaches**: a restore that you have never practised will not go well at 03:00.

### If you see this, look there

| What you see | What is probably behind it | Command to run |
| :--- | :--- | :--- |
| New Pods stay `Pending`, and there are **no events** | The scheduler is not working (your experiment in Section 6.2) | `kubectl get pods -n kube-system` |
| A new Deployment has **no Pods at all** | The controller manager is not working | `kubectl get pods -n kube-system` |
| A node is `NotReady` | Its kubelet or its network is down | `kubectl describe node <name>` |
| `connection refused` on port `6443` | The API server's static Pod has crashed (wrong option, or a YAML mistake) | `sudo crictl ps -a \| grep apiserver` |
| `etcdserver: no leader` | Quorum lost or severe disk I/O / network latency | `sudo journalctl -u kubelet -n 50` (and check `etcdctl endpoint health`) |
| `mvcc: database space exceeded` | `etcd` hit storage quota (default 2 GiB) | `etcdctl alarm list` |
| `x509: certificate has expired` | 1-year `kubeadm` cluster certs expired | `sudo kubeadm certs check-expiration` |
| `409 Conflict` when applying/patching | Someone else saved first, or two tools want the same field | `kubectl get <res> -o yaml --show-managed-fields` |
| Object stuck in `Terminating` | A finalizer was not removed. Which controller should do it, and is that one healthy? | `kubectl get <res> -o yaml \| grep -A 5 finalizers` |

---

## 10. Callouts

### ⚠️ Exam Alert

CKA, CKAD and CKS are the three well-known Kubernetes exams. In all three you solve tasks in a real terminal:

* **CKA** (administrator): build, run and repair a cluster.
* **CKAD** (application developer): run apps on a cluster.
* **CKS** (security specialist): protect a cluster. You need the CKA first.
* A fourth one, **KCNA**, is for beginners. It has questions with several answers to choose from, and no terminal.

For more practice you can use `kind`, Minikube or K3s on your own machine, or a website with ready-made clusters such as Killercoda. The exams like these points:

* **Static Pods ignore `kube-scheduler`**: Any manifest placed in `/etc/kubernetes/manifests/` (or the path in `staticPodPath` in `/var/lib/kubelet/config.yaml`) is started directly by `kubelet` on that exact node. You cannot delete a Static Pod with `kubectl delete pod`—`kubelet` immediately recreates it until you remove the YAML file from the node's disk!
* **`etcd` Compaction vs. Defrag** (🔎 block "how etcd reads, and why its file grows"): `etcdctl compact` cleans internal history, **not** disk size. You must run `etcdctl defrag` to free OS disk blocks.
* **Core Group REST Path** (🔎 block "names, versions and addresses in the API"): Core resources (`v1`) use `/api/v1/...`, while named groups (`apps/v1`) use `/apis/apps/v1/...`.

### 🧠 Retrieval Practice

Start with the easy ones. Close the page first.

* Name the four programs in the head office, and the job of each.
* Which program puts a node name on a new Pod? Which one starts the container?
* Does your app stop when the API server is down?

Then the harder ones:

1. In a 5-node `etcd` cluster, how many nodes are needed for quorum, and how many node failures can it survive?
2. (🔎 block "the seven stages inside the API server".) Why do Mutating Admission Webhooks always run *before* Validating Admission Webhooks?
3. What is the difference between `metadata.resourceVersion` and `metadata.generation`?
4. If you run `kubectl delete deploy mart-sales --cascade=orphan`, what happens to its Pods?

### ⚡ Common Mistake

**Reading `created` as "it works".** `created` only means that the wish is stored. Always look at the Pods, too.

**Leaving a backup in the wrong folder.** Before you edit `/etc/kubernetes/manifests/kube-apiserver.yaml`, make a copy. Put the copy in `/root/`, and never into the same folder. The kubelet tries to run
*every* file there, even `kube-apiserver.yaml.bak`. Then two API servers fight for port `6443`. (Only files that begin with a dot are ignored.)

### 📋 Key Concept
**Everything in Kubernetes is a loop: read the wish, look at reality, repair, repeat.** A controller does not depend on catching one message at the right moment. It looks at the current state again and again. The
technical name is *level-triggered reconciliation*. If you understand this loop, a new tool for Kubernetes is only a new controller with a new kind of wish.

### 💡 Pro Tip
**Give etcd a fast disk.** Before etcd says "written", the disk must confirm that the data is really there (this confirmation is called `fsync`). On a slow disk this takes long. Then the leader's signs of life come too
late, the others start a new vote, and the whole cluster feels slow. Put `/var/lib/etcd` on a fast SSD that it does not share with heavy work.

### 🔬 Hands-On Exercise
If you have not done the experiment in Section 6.2 yet, do that first. It is the best exercise in this lesson.

Then try these steps in your `kind` cluster. They only read.

1. List the kinds of objects that were added to the basic set. In a fresh `kind` cluster you should see an empty list. In a company cluster you would find databases and network tools here.
   ```bash
   kubectl get crd
   ```
2. Check your API server's live health endpoints:
   ```bash
   kubectl get --raw '/livez?verbose'
   ```
3. Inspect the exact schema of `.metadata.ownerReferences` using built-in API docs:
   ```bash
   kubectl explain pod.metadata.ownerReferences
   ```
4. Compare `generation` and `observedGeneration` of the Deployment `coredns`:
   ```bash
   kubectl get deploy coredns -n kube-system -o yaml | grep -i generation
   ```

---

## 11. Cheat Sheet

| Action | Human-Way Command |
| :--- | :--- |
| List all resource types & short names | `kubectl api-resources` |
| List cluster-scoped resources only | `kubectl api-resources --namespaced=false` |
| List enabled API versions | `kubectl api-versions` |
| Inspect YAML schema of any field | `kubectl explain <kind>.<field>` |
| Check API server & `etcd` health | `kubectl get --raw '/livez?verbose'` |
| Inspect field ownership (`managedFields`) | `kubectl get <res> <name> -o yaml --show-managed-fields` |
| Preview changes before applying | `kubectl diff -f manifest.yaml` |
| Apply using Server-Side Apply | `kubectl apply --server-side -f manifest.yaml` |
| Delete Deployment but keep Pods alive | `kubectl delete deploy <name> --cascade=orphan` |
| Check `kubeadm` cert expiration | `sudo kubeadm certs check-expiration` |
| Check `kubelet` logs on node | `sudo journalctl -u kubelet -n 50 --no-pager` |
| Save `etcd` snapshot | `sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=... --cert=... --key=... snapshot save /tmp/backup.db` |
| Verify `etcd` snapshot | `sudo ETCDCTL_API=3 etcdctl --write-out=table snapshot status /tmp/backup.db` |

---

## 12. Exercises

### A. Knowledge check

**Warm-up**

* W1. Match each job with its owner. Jobs: *stores the truth*, *picks a node*, *starts containers on one node*, *checks every request*, *creates missing Pods*. Owners: API server, etcd, scheduler, kubelet,
  controller manager.
* W2. `kubectl apply` says `created`. Which parts have certainly done their work?
* W3. You delete a Pod of a Deployment, and it comes back. Which part did that, and what did it see?

**Main questions**

1. Why is `kube-apiserver` designed to be stateless while `etcd` is stateful, and how does that help Production High Availability?
2. Why does a 4-node `etcd` cluster offer **no** extra fault tolerance compared to a 3-node `etcd` cluster?
3. (Optional, from the 🔎 block "how controllers watch without shouting".) Explain why controllers use a **Watch + Informer Cache + Workqueue** pattern instead of running `GET` requests in a `while` loop every second.

### B. Predict the output

Say what you expect, and why. Then read the key.

1. You edit `replicas: 3` to `replicas: 4` on `deploy/mart-sales` and save it. Does `metadata.generation` increment? What if a Pod crashes and `status.readyReplicas` changes from `3` to `2`?
2. (Optional, from the 🔎 block "names, versions and addresses in the API".) What does `kubectl get --raw /apis/apps/v1/namespaces/mart-app/deployments/mart-sales` return compared to `kubectl get deploy mart-sales -n mart-app -o json`?
3. You run `kubectl delete pod kube-apiserver-knode-01 -n kube-system`. What happens 5 seconds later?

### C. Read the YAML

Read this part of the output from `kubectl get deploy mart-banking -n mart-app -o yaml` and answer the questions below:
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
1. (Optional, from the 🔎 block "names, versions and addresses in the API".) What is the **GVK** and what HTTP **GVR** path stores this object?
2. Is this Deployment healthy and running, or being deleted? How do you know?
3. Why is the Deployment still sitting in `etcd` even though `deletionTimestamp` is set?

### D. Troubleshooting scenario

**What you see**: You push a new Pod manifest to `mart-app` (`kubectl apply -f worker.yaml`) and get `pod/worker-job created`. Immediately after, `kubectl get pod worker-job -n mart-app` shows `Pending` for 10 minutes. Meanwhile, `kubectl get --raw '/livez?verbose'` returns `ok`.

**Hints (Read before jumping to the solution!)**:
* *Hint 1*: If the Pod object already exists in `etcd`, did `kube-apiserver` and `etcd` succeed?
* *Hint 2*: Which component turns an empty `.spec.nodeName` into an actual node assignment?
* *Hint 3*: Run `kubectl describe pod worker-job -n mart-app` and look at `Events`—if `Events` is completely empty, what should you check on `knode-01`?

### E. Practical challenge

1. Using `kubectl explain`, find the exact field path and data type for:
   * A Deployment's `maxSurge` setting
   * A CustomResourceDefinition's storage flag
2. (Optional, read along, from the 🔎 block "caring for the control plane of a company cluster".) Write down the 4 steps of a safe `etcd` backup-and-verify sequence you would run before upgrading `knode-01` from Kubernetes `v1.31` to `v1.32`.

### F. Competency checklist

**Enough to continue with Lesson 0006:**

- [ ] Explain the roles of `kube-apiserver`, `etcd`, `kube-controller-manager`, `kube-scheduler`, and `kubelet`.
- [ ] Tell the story of one `kubectl apply` in six steps.
- [ ] Say what stops, and what goes on, when each part is down.
- [ ] Explain why three members of etcd are better than two or four.

**For your second read (with the 🔎 blocks):**

- [ ] Trace all 7 stages of a `kubectl apply` request inside `kube-apiserver`.
- [ ] Calculate `etcd` quorum for any odd cluster size (3, 5, 7) and explain why even sizes are avoided.
- [ ] Distinguish `GVK` from `GVR` and Core (`/api/v1`) from Named (`/apis/<group>/<version>`) API paths.
- [ ] Explain `UID`, `resourceVersion`, `generation`, `ownerReferences`, `finalizers`, and `managedFields`.
- [ ] Inspect API schemas with `kubectl explain`, `kubectl api-resources`, and `kubectl get --raw`.
- [ ] Take and verify an `etcd` snapshot and locate Static Pod manifests in `/etc/kubernetes/manifests/`.

---

### Quiz with answers

Cover the answers with your hand. Choose first, then read.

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

### Answer key for exercises A–E

* **W1**: etcd stores the truth. The scheduler picks a node. The kubelet starts containers on one node. The API server checks every request. The controller manager creates missing Pods.
* **W2**: Only the API server and etcd. The wish was checked and stored. All others begin after that.
* **W3**: The ReplicaSet controller, which lives in the controller manager. It saw "3 wanted, 2 there". It does not know or care who deleted the Pod.
* **A1**: The API server keeps nothing on its own disk. So you can run three equal ones behind one shared address. If one crashes, the others take its visitors. etcd holds the only copy of the truth, and its members must agree on every change. So it is stateful, and its number is chosen with care: three or five.
* **A2**: For $N=3$, Quorum $= 2$ (survives $3-2=1$ failure). For $N=4$, Quorum $= \lfloor 4/2 \rfloor + 1 = 3$ (survives $4-3=1$ failure). You pay for a 4th server, increase Raft replication traffic, and get the exact same 1-node fault tolerance.
* **A3**: Asking every second (polling) makes work for the API server and etcd even when nothing changes. With a watch, the API server sends only the changes (`ADDED`, `MODIFIED`, `DELETED`). The controller reads from its own memory. And the queue turns ten quick changes of one object into one piece of work.
* **B1**: Changing `.spec.replicas` increments `metadata.generation` by 1 because `.spec` changed. A Pod crash only changes `.status`, so `metadata.generation` stays the same (while `metadata.resourceVersion` increments).
* **B2**: Both show the same object. `kubectl get ... -o json` calls the same web address in the background. There is one small difference: `kubectl` hides the long part `managedFields`, and the raw answer shows it.
* **B3**: The Pod disappears from the list for a moment, and comes back as `Running`. You deleted only its mirror image in the API. The kubelet still has the file `/etc/kubernetes/manifests/kube-apiserver.yaml`, so the real container keeps running, and the kubelet makes a new mirror. To stop it, move the file.
* **C1**: GVK = `apps/v1`, `Deployment`. HTTP GVR path = `/apis/apps/v1/namespaces/mart-app/deployments/mart-banking`.
* **C2**: It is **being deleted** (`metadata.deletionTimestamp` is set).
* **C3**: `metadata.finalizers` contains `foregroundDeletion`. Because `--cascade=foreground` was used, Kubernetes keeps the Deployment object in `etcd` until its owned ReplicaSet and 2 Pods finish terminating.
* **D (Solution)**:
  1. `kubectl get --raw '/livez?verbose'` passed, so `kube-apiserver` and `etcd` are healthy.
  2. If `kubectl describe pod worker-job -n mart-app` shows a `FailedScheduling` event (e.g., `Insufficient memory`), it is a resource/placement issue.
  3. If `Events` is completely empty and `.spec.nodeName` is still blank, `kube-scheduler` is likely crashed or stuck! Next command on `knode-01`: `sudo crictl ps -a | grep kube-scheduler` and `sudo crictl logs <container-id>`.
* **E1**: `kubectl explain deployment.spec.strategy.rollingUpdate.maxSurge` (`intOrString`, default `25%`), and `kubectl explain customresourcedefinition.spec.versions.storage` (`boolean`, required).
* **E2**: (1) Check `etcd` endpoint status (`endpoint status --write-out=table`), (2) Check cert expiry (`kubeadm certs check-expiration`), (3) Run `etcdctl snapshot save /tmp/etcd-pre-upgrade.db`, (4) Verify with `etcdctl --write-out=table snapshot status /tmp/etcd-pre-upgrade.db` ensuring `TOTAL KEYS > 0`.

---

## Where to go next

Continue with **Lesson 0006: Container Runtime, Images and Registry Mirrors**. You now know that the kubelet asks a runtime to start containers. The next lesson follows an image from the registry to the node, and explains the
famous `ImagePullBackOff`.

Lesson 0007 then shows what a Pod does from its first second to its last.

## Further reading

* **The Kubernetes Book** (Nigel Poulton) — Chapter 2 for the control plane and the worker nodes, and Chapter 15 for the API, its groups and versions, and CRDs.
* **Kubernetes: Up and Running**, 2nd edition — Chapter 3 for the parts of a cluster, and Chapter 16, "Extending Kubernetes", for CRDs and admission control. The book is from 2019, so some API versions are old.
* The official documentation at kubernetes.io: "Kubernetes Components" and "The Kubernetes API".
