# Lesson 0007: Workload Controllers & Pod Lifecycle

---

## Before you start

In Lesson 0004 you made a Deployment, and it kept your Pods alive. In Lesson 0006 you saw how a container is started. This lesson is about the
time in between: how a Pod is born, how Kubernetes asks if it is well, how it ends, and who looks after it.

**After this lesson you will be able to:**

* Read the words in `kubectl get pods`, such as `Pending`, `CrashLoopBackOff` and `0/1`.
* Find out why a container stopped, from its exit code and its last log.
* Choose between the three health checks, and avoid the mistake that restarts everything.
* Explain how a Pod ends politely, so that no customer request is lost.
* Pick the right controller: Deployment, StatefulSet, DaemonSet, Job or CronJob.

**Lessons to read first:** Lesson 0004 (Deployment, Service, rolling update) and Lesson 0005 (controllers, kubelet).

**How to split it:**

* **First sitting:** Sections 1 and 2, 3.1 and 3.2, then the lab 6.1 and 6.2.
* **Second sitting:** 3.3 and 3.4, then 6.3 and 6.4.
* **Third sitting:** 3.5 to 3.9, then 6.5 to 6.7.
* **Fourth sitting:** Sections 7.1, 9, 10 and 12. Clean up (6.8) at the very end.
* **Skip on the first read:** all 🔎 blocks, and 6.9 to 6.11, which are "read along".

**For practice** you need the `kind` cluster and the image `shop-api:1.0` from Lessons 0003 and 0004. Section 6.1 checks both.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Workload** | Any program that you run on the cluster |
| **Workload controller** | The manager that creates and replaces Pods for you |
| **Lifecycle** | The stages from birth to end |
| **Phase** | One word for the stage of a Pod, such as `Pending` or `Running` |
| **Exit code** | The number that a program leaves when it ends. `0` means good |
| **Probe** | A health question that the kubelet asks again and again |
| **CrashLoopBackOff** | "It starts and crashes again and again, so I wait longer each time" |
| **Grace period** | The time a program gets to finish politely |
| **Init container** | A helper that runs and finishes *before* the main container starts |
| **Sidecar** | A helper that runs *beside* the main container |
| **StatefulSet** | A controller for Pods that need a fixed name and their own disk |
| **DaemonSet** | A controller that runs one Pod on every node |
| **Job / CronJob** | A task that runs to its end / the same, on a timetable |
| **PDB** | PodDisruptionBudget: "during maintenance, keep at least this many Pods" |

---

## 1. What Is It?

### The picture to keep in your head

Think of a restaurant.

A **Pod** is one waiter on duty. A waiter arrives, gets ready, serves guests, and goes home. No waiter works forever.

A **workload controller** is the shift manager. The manager does not serve anybody. The manager looks at the plan ("three waiters tonight"), counts,
and calls a new one when somebody is missing.

Different jobs need different managers:

* waiters, where anybody can serve any table;
* cooks with a fixed place and their own knives;
* one guard at every door;
* a painter who comes once, does the job, and leaves;
* a cleaner who comes every night at three.

Kubernetes has a manager for each of these five.

### The definition

A **Pod** is the smallest thing that Kubernetes runs: one container, or a few that belong closely together. A **workload controller** is an object that creates Pods,
counts them, replaces them and updates them. You write the plan. The controller keeps it true.

```
+-----------------------------------------------------------------------+
|                 A POD ALONE, OR A POD WITH A MANAGER                  |
|                                                                       |
|  POD ALONE:                                                           |
|    The node dies, or the Pod is deleted ──> gone. Nobody notices.     |
|                                                                       |
|  POD WITH A MANAGER:                                                  |
|    Deployment ("3 copies")                                            |
|         │ creates                                                     |
|         ▼                                                             |
|    ReplicaSet (counts)                                                |
|         ├──> Pod 1  (running)                                         |
|         ├──> Pod 2  (its node died) ──> a new Pod takes its place     |
|         └──> Pod 3  (running)                                         |
+-----------------------------------------------------------------------+
```

**In words:** if only the *container* crashes, the kubelet starts it again, also in a lonely Pod. But if the *Pod* is deleted or its node dies, a lonely Pod is lost.
With a Deployment above it, the ReplicaSet counts "2, but 3 wanted" and creates a new one.

### Where do you meet it at Paloma?

| Controller | Example |
| :--- | :--- |
| Deployment | `mart-sales`, `mart-auth`, `mart-banking` |
| StatefulSet | `nats`, the message carrier |
| DaemonSet | The network agent `cilium`, and the agent that collects logs on each node |
| Job | A change to the tables of a database, once per release |
| CronJob | Cleaning old logs every night |

The database `store-pg` has its own operator (Lesson 0005, Section 3.8). It behaves much like a StatefulSet: fixed names, and a disk for each Pod.

---

## 2. Why Do We Use It?

### Before and after

```
WITHOUT CONTROLLERS:
1. You start 3 Pods by hand.
2. A node dies at night. One Pod is gone. Nobody replaces it.
3. For a new version you delete the old Pods. During this time, the shop is closed.

WITH CONTROLLERS AND PROBES:
1. The Deployment says "3 copies". The number stays 3, also at night.
2. A health check lets guests in only when the new Pod is ready.
3. A budget (PDB) stops maintenance work from taking away too many Pods at once.
4. Is the release bad? "kubectl rollout undo" brings the old version back.
```

**In words:** the first list needs a person who is always awake. In the second list, the plan is written down, and the cluster watches it.

### What you gain

1. **Repair without you.** Lost Pods are replaced.
2. **Updates without a gap.** A new Pod must say "ready" before an old one leaves.
3. **A polite end.** A Pod that must go can finish the requests it has already accepted.
4. **The right manager for each kind of work.**

### When is a bare Pod fine?

For a quick test. You did it in Lesson 0004 with `kubectl run tester --rm -it ...`. For a real service, never.

---

## 3. How Does It Work?

### 3.1 The life of a Pod

```
 Pending ───────────> Running ───────────> Succeeded  (finished, all good)
 (waiting for a       (at least one            or
  node or an image)    container started)  Failed     (finished, with an error)
```

**In words:** a new Pod is `Pending`. It waits for a place, or for its image. Then it is `Running`. A web service stays there for its whole life. A task that has an end becomes `Succeeded` or `Failed`.

This one word is called the **phase**. There is a fifth one, `Unknown`: the control plane has lost contact with the node.

**`Running` does not mean "works".** It means that a container has started. The question "may guests come in?" has its own answer: the column `READY`.

| What you see | What it means |
| :--- | :--- |
| `1/1  Running` | One of one containers is ready. Good |
| `0/1  Running` | The program runs, but it is not ready. It gets no requests |
| `0/1  CrashLoopBackOff` | It starts and dies, again and again |
| `0/1  Completed` | It has finished its task. Normal for a Job |

`kubectl` mixes several facts into the column `STATUS`. So you find words there that are not phases, such as `ErrImagePull`, `ContainerCreating` or `Terminating`. They are more exact, and they help you more.

### 3.2 Why did it stop? Exit codes

When a container ends, it leaves a number (Lesson 0002). `kubectl describe pod` shows it under `Last State`.

| Exit code | Plain meaning | First thing to check |
| :---: | :--- | :--- |
| `0` | "I am finished, all is well" | Should this program have an end? A web service should not |
| `1` or `2` | "I found a problem, and gave up" | The log |
| `137` | Killed with force (128 + 9) | Is the reason `OOMKilled`? Then it used too much memory |
| `143` | Ended after the polite signal (128 + 15) | Usually normal: somebody asked it to stop |

**OOM** means "out of memory". The container wanted more than its limit allows, and Linux stopped it.

**`CrashLoopBackOff` is not a cause.** It is a description: the container starts, crashes, and is started again. Before each new try, the kubelet waits longer: 10 seconds, 20, 40, and so on, up to five minutes. The cause is in the
log of the *last* try. You get it with `kubectl logs POD --previous`.

👉 **Now try 6.1 and 6.2.** You make a Pod crash, and find out why.

### 3.3 Three questions about health

A process can be alive and still be useless. Perhaps it is still loading. Perhaps it hangs. So the kubelet can ask questions, called **probes**.

| Probe | The question | If the answer is no |
| :--- | :--- | :--- |
| **Startup** | "Have you finished getting up?" | It waits, and asks again. If it takes too long, it restarts the container |
| **Readiness** | "Can you serve guests *now*?" | No new requests. **No restart** |
| **Liveness** | "Are you stuck?" | The container is **restarted** |

Think of a waiter. *Startup*: is the uniform on? *Readiness*: is there a free hand right now? *Liveness*: has the waiter fainted?

If you remember one thing, remember this pair: **readiness closes the door, liveness restarts.**

While the startup probe has not said yes, the other two are not asked. This protects slow programs from being restarted while they are still getting up.

A probe can ask in four ways: call a web page (`httpGet`, any code from 200 to 399 is good), open a port (`tcpSocket`), run a command (`exec`, exit code 0 is good), or call a gRPC service (`grpc`).

**The most expensive mistake.** Suppose that the liveness probe also checks the database. The database pauses for half a minute. Now *all* copies of *all* services answer "no", and all are restarted at once. A small pause becomes a
big outage. So: **liveness asks only about the program itself.** Whether a dependency belongs in the readiness probe is a decision, not a rule. If all copies share one database, a pause then closes all doors at once.

And what if the program *is* the database? Then ask it in its own language. PostgreSQL brings a small command for this, `pg_isready`. An `exec` probe can run it. An open port alone proves little.

👉 **Now try 6.3.** You break readiness and liveness, and see the difference.

### 3.4 A polite end

A Pod must leave: an update, fewer copies, or work on the node. Two things begin *at the same time*:

```
The Pod gets the status "Terminating"
  │
  ├── Path A, the door:      The Service takes this Pod off its list.
  │                          Every node learns this. It takes a moment.
  │
  └── Path B, the program:   1. The "preStop" step runs, if there is one.
                             2. The program gets the signal TERM: "please finish".
                             3. Kubernetes waits, up to 30 seconds by default.
                             4. Still there? It is stopped by force (KILL).
```

**In words:** on path A, the restaurant takes the waiter off the seating plan. On path B, somebody tells the waiter to go home. Nobody checks that A is finished before B begins.

This leads to a small, famous problem. A quick program closes at once, but for a second or two some nodes still send guests. These guests see an error, often a `502`.

The usual answer has two parts:

1. **A short pause before the end.** A `preStop` step such as `sleep 5` gives path A time to finish.
2. **A program that listens to `TERM`.** It takes no new work, finishes what it has begun, and then leaves. Your `shop-api` hears this signal.

The waiting time is the **grace period**, `terminationGracePeriodSeconds`. The time of `preStop` is part of it.

👉 **Now try 6.4.** You watch a Pod say goodbye.

### 3.5 Helpers in the same Pod

Most Pods have one container. Sometimes a helper is useful.

* An **init container** runs *before* the main one, and must finish with success. Example: wait until the database answers. Or it fetches something that the app needs at its start, such as a certificate, and puts it into a folder that both containers share. If there are several, they run one after the other.
* A **sidecar** runs *beside* the main one, for its whole life. Example: a small program that sends the logs to another place.

They share the network of the Pod. So they reach each other at `localhost`, and two of them cannot use the same port. They can also share a folder, if you add a volume (Lesson 0008).

Why two containers, and not one large one? Each container has its own limits. If the small helper eats more and more memory, only the helper is stopped. The main program goes on.

**What belongs into one Pod?** Ask this: *"Would the two still work if they ran on two different computers?"*

* **No**, because they share a folder or need `localhost`: one Pod.
* **Yes**, because they talk over the network: two Pods.

So a web program and its database do *not* belong together, although they need each other. They also grow differently. You may want ten copies of the web program, and never ten copies of the database.

In modern clusters (v1.29 and newer) you write a sidecar as an init container with one more line: `restartPolicy: Always`. It looks strange, but it brings a clear order. The sidecar starts *before* the main container, and stops *after* it.

👉 **Now try 6.5.** You see a Pod that waits for its init container.

### 3.6 Five managers for five kinds of work

| Controller | It promises | Good for |
| :--- | :--- | :--- |
| **Deployment** | "There are always N equal copies" | Web services and APIs |
| **StatefulSet** | "Each copy keeps its name and its disk" | Databases, message systems |
| **DaemonSet** | "One copy on every node" | Collecting logs, network agents |
| **Job** | "This task is finished successfully once" | Changing a database, importing data |
| **CronJob** | "This Job starts at these times" | Nightly cleaning, reports |

**Why does a database need a StatefulSet?** The Pods of a Deployment are like taxis: any will do. The Pods of a StatefulSet are like dentists: you want *yours*, because your records are there. They have fixed names, such as `nats-0`, `nats-1` and `nats-2`. If `nats-1`
is replaced, the new Pod is again called `nats-1`, and gets the same disk. They start in order, 0, 1, 2, and stop in the opposite order.

**A DaemonSet has no number of copies.** The number of nodes decides. A new node joins, and gets its copy by itself.

**How do you choose?** Do you want *some* copies, and the place does not matter? Take a Deployment. Do you want *exactly one on each node*? Take a DaemonSet. You could try to force it with a Deployment and placement rules, but then you must correct the number with each new node. Does the work have an *end*? Take a Job. A Deployment would start the finished program again and again.

All five make normal Pods. So `kubectl logs`, `exec` and `describe` work in the same way for each of them.

👉 **Now try 6.6.** You run a task that has an end.

### 3.7 How quickly does an update move?

You know the rolling update from Lesson 0004. Two numbers control it:

* **`maxSurge`**: how many *extra* Pods may exist during the update?
* **`maxUnavailable`**: how many may be *missing*?

Example: 3 copies, `maxSurge: 1`, `maxUnavailable: 0`. Then there are at most 4 Pods, and never fewer than 3 ready ones. First one more comes, and only then one goes. This is careful, and it needs room for one extra Pod.

If you write nothing, both are 25 %. Both cannot be 0. Then nothing could move.

The other strategy is `Recreate`: stop all old ones, and then start the new ones. Guests notice a gap. You need it when two versions must never run side by side.

**How do you choose the numbers?** You pay with one of two things:

* A large `maxUnavailable` makes the update fast, and needs no extra room. But for a while, fewer Pods serve the guests. At night this can be fine. With `100%` it behaves almost like `Recreate`.
* A large `maxSurge` keeps all places open, and needs extra room on the nodes. With `100%`, a complete second set starts beside the old one. This is close to blue-green (Lesson 0013).

Both can be a number or a percentage. Take a percentage if the number of copies changes often.

**The update needs an eye.** This eye is the readiness probe (3.3). Without one, a Pod counts as ready as soon as its program has started. Then Kubernetes happily replaces all good Pods with broken ones.

**Who does the work?** The Deployment controller, inside the cluster. `kubectl` only leaves the order there. So you may close your laptop in the middle of an update. It goes on without you.

**Who counts the Pods?** The Deployment tells its ReplicaSets how many Pods they should have. If you scale a ReplicaSet by hand, the Deployment soon sets it back. Always scale the Deployment.

### 3.8 A budget for maintenance

Someone wants to update a node, and moves all its Pods away (**draining**, Lesson 0012). What if two of your three copies are on this node?

A **PodDisruptionBudget** says: "of these Pods, at least 2 must stay healthy." The drain then takes one, waits until its replacement is ready, and takes the next.

* It protects against *planned* work, called voluntary disruption. It cannot stop a power failure.
* It can also block. With 2 copies and "at least 2", nobody may ever leave. Then the drain waits forever.

👉 **Now try 6.7.** You read a budget, and see it change from 0 to 1.

### 3.9 More about agents and tasks

**A DaemonSet on some nodes only.** Perhaps only two nodes have a fast disk, and one agent should run there. Give these nodes a label, for example `disk=fast`. Write the same label under `nodeSelector` in the DaemonSet. If you add the label to another node, a Pod starts there. If you remove the label, the Pod is stopped.

**A DaemonSet can also prepare nodes.** Its Pod can put a file or a program on the disk of the node. New nodes are then prepared by themselves, and nobody has to log in. Be careful: such a Pod needs strong rights on the node (Lesson 0011).

**Updating a DaemonSet.** It goes node by node. By default, one node may be without its Pod at a time (`maxUnavailable: 1`). With `minReadySeconds`, you also wait a moment after each node. For 50 nodes and 60 seconds, the update takes 50 minutes or more. That sounds slow. But if the new version is bad, only one node is hurt when you notice it. `kubectl rollout status` works here too.

**Three ways to give work to a Job:**

| Pattern | Settings | Example |
| :--- | :--- | :--- |
| One task, once | Nothing. Both numbers are 1 | Change the tables of a database |
| A fixed number of tasks | `completions: 10`, `parallelism: 3` | Ten reports, at most three at the same time |
| A list of open work (a **queue**) | `parallelism: 5`, no `completions` | Five workers take pictures from a list until it is empty |

In the last pattern, Kubernetes cannot know how much work there is. So a worker says it: it ends with success when the list is empty. From this moment, the Job starts no new Pods. The other workers finish their last piece. `parallelism` also protects others: 100 workers at once could overload the database.

**What happens after an error?** With `restartPolicy: OnFailure`, the container starts again in the same Pod. With `Never`, the Job makes a new Pod for each try. You then see a row of failed Pods, but you can read the log of each one. In both cases, `backoffLimit` ends the tries.

**A task can also wait.** The Pod of a Job looks for a node like every other Pod. If no node has enough room, it stays `Pending`, and the task has not even begun.

**A task can also hang.** It does not fail, and it does not finish. Set `activeDeadlineSeconds`, or give the container a liveness probe (3.3).

**Write tasks so that they may run twice.** In rare cases, a Job starts its Pod two times, for example when a node goes silent. "Set the price to 10" may run twice. "Add 10 to the price" may not. The technical word for a safe repetition is **idempotent**.

**Do not choose the labels of a Job yourself.** Each Job gives its Pods its own unique label. So an old Job and a new one never count each other's Pods.

**A Job knows nothing about other Jobs.** If many tasks must run in a fixed order, use a larger tool for it, such as Argo Workflows.

---

### 🔎 Going deeper (optional, skip on first read): what the containers of a Pod share

* **Network** (the `NET` namespace): one IP address, one list of ports.
* **Volumes**: a folder can appear in several containers, for example an `emptyDir`.
* **IPC and UTS**: shared memory between processes, and the host name.
* **Processes**, only if you ask for it with `shareProcessNamespace: true`.

All containers of one Pod always run on the same node. A Pod is never split. So use one Pod for two programs only if they must share a folder, memory or `localhost`. Do you only want two programs to be near each other? Make two Pods, and use a
rule for the scheduler (**Pod affinity**, "place me near Pods with this label"). Then you can scale and update each one alone.

**One job for each container.** Suppose that a web server also fetches new pages from Git. Then every update of the Git tool needs a new web server image. Two containers with a shared `emptyDir` are better: `git-sync` writes the files, and `nginx` shows them.
Other common helpers send logs away, or encrypt the traffic (a service mesh, Lesson 0010).

**The full way of a new Pod, in nine steps** (Lesson 0005 told it in six):

```
1. You write YAML (a Pod, or a Deployment whose ReplicaSet creates the Pod).
2. kubectl apply sends it over HTTPS to the API server.
3. The API server checks who you are, what you may do, and runs the admission steps.
4. It checks the form, and saves the Pod in etcd. The field spec.nodeName is empty.
5. The scheduler sees the Pod, crosses out nodes, and gives points to the rest.
6. It binds the Pod to the winner (spec.nodeName = "knode-03").
7. The kubelet on knode-03 sees the new Pod.
8. It asks containerd for the sandbox and the images, runs the init containers, and starts the app.
9. It asks the probes, and reports the status back.
```

### 🔎 Going deeper (optional, skip on first read): phase, state and condition

Three kinds of facts live in the `status` of a Pod. Beginners mix them up, and so do experts.

**1. The phase of the Pod** (`.status.phase`): `Pending`, `Running`, `Succeeded`, `Failed` or `Unknown`.

**2. The state of each container** (`.status.containerStatuses[*].state`):

* `Waiting`, with a reason: `ContainerCreating`, `ErrImagePull`, `ImagePullBackOff`, `CreateContainerConfigError` or `CrashLoopBackOff`.
* `Running`, with the time of its start.
* `Terminated`, with an exit code and a reason, such as `Completed`, `Error` or `OOMKilled`.

**3. The conditions of the Pod** (`.status.conditions`), each `True` or `False`:

* `PodScheduled`: a node was found.
* `PodReadyToStartContainers`: sandbox and network are prepared (v1.29 and newer).
* `Initialized`: all normal init containers have finished, and the native sidecars have started.
* `ContainersReady`: all containers say that they are ready.
* `Ready`: the Pod may receive requests. Its address is marked as ready in the `EndpointSlice` of the Service.

The waiting time of `CrashLoopBackOff` goes back to the beginning after a container has run for ten minutes without a problem.

### 🔎 Going deeper (optional, skip on first read): classic and native sidecars

**The classic way** puts the helper into `spec.containers`, next to the app. This has two problems:

* All these containers start together. The app may start before its proxy is there, and crash.
* In a Job, the helper never ends. So the Job never ends either, although the real work is finished.

**The native way** puts it into `spec.initContainers` with `restartPolicy: Always`. It arrived as alpha in v1.28, is on by default since v1.29 (beta), and is stable since v1.33.

```mermaid
sequenceDiagram
    participant K as kubelet
    participant I as Init container (db-wait)
    participant NS as Native sidecar
    participant M as Main app (mart-sales)

    K->>I: 1. Start the init container
    I-->>K: Finished with exit code 0
    K->>NS: 2. Start the sidecar
    NS-->>K: Started (startup probe passed, if there is one)
    K->>M: 3. Start the main app
    Note over NS,M: Both run together
    K->>M: 4. The Pod is deleted: TERM to the main app first
    M-->>K: The main app has ended
    K->>NS: 5. TERM to the sidecar last
```

**In words:** the drawing goes from the top down. The init container works and leaves. The sidecar starts and stays. Then the app starts. At the end, the app leaves first, and the sidecar last. So the last lines of the log are still sent.

A detail that many texts get wrong: the kubelet waits until the sidecar has **started**, not until it is *ready*. If the app needs a sidecar that really works, give the sidecar a **startup probe**. Then "started" means "the startup probe said yes".

In a Job, the kubelet stops the sidecar when the main container has finished. The Job can then complete.

### 🔎 Going deeper (optional, skip on first read): how a Deployment remembers versions

```mermaid
flowchart TD
    dep["Deployment mart-sales"] -->|"owns"| rsNew["New ReplicaSet, version 2.2, 3 Pods"]
    dep -->|"keeps for a rollback"| rsOld["Old ReplicaSet, version 2.1, 0 Pods"]
    rsNew --> p1["Pod 1"]
    rsNew --> p2["Pod 2"]
    rsNew --> p3["Pod 3"]
    pdb["PodDisruptionBudget: at least 2"] -.->|"protects during a drain"| p1
```

**In words:** the Deployment has one ReplicaSet for each version. The new one has three Pods. The old one has none, but it is kept with its complete Pod template. For a rollback, the numbers are turned around. Nothing must be built again.

Only a change in the Pod **template** (image, variables, limits) makes a new ReplicaSet and starts an update. A change of `replicas` only changes a number.

The name of a ReplicaSet ends with a short code, the **`pod-template-hash`**. It is calculated from the Pod template. The same code is a label on each Pod. So the ReplicaSets of two versions never count each other's Pods. `revisionHistoryLimit` says how many old ones are kept. The default is 10.

### 🔎 Going deeper (optional, skip on first read): more switches of the controllers

* **Pod**: `restartPolicy` says what the kubelet does when a container ends. `Always` is the default, and the only choice in a Deployment. `OnFailure` starts again only after an error. `Never` leaves it. This restarts *containers* in the same Pod. A lost Pod is never revived; its
  controller makes a new one.
* **Pod**: most fields of an existing Pod cannot be changed. The image can, and a few others. For the rest, the API server answers `pod updates may not change fields other than …`. So change the template in the Deployment, and let new Pods come. Do not repair files inside a running container. The next Pod does not have your repair.
* **ReplicaSet**: it only counts Pods with the right labels. So it also **adopts** a Pod that you made by hand, if the labels fit and the Pod has no other owner. If there are too many Pods then, it removes one. This is useful when you want to turn a single test Pod into a real Deployment. It is a nasty surprise when you give a test Pod the label of a real app by mistake.
* **Deployment**: `minReadySeconds` waits some seconds after a new Pod is ready before the update goes on. A program that crashes after five seconds is then noticed early.
* **Deployment**: `kubectl rollout pause` stops an update in the middle, and `kubectl rollout resume` continues it. While it is stopped, old and new Pods both get requests. This is a simple canary (Lesson 0013), but you cannot choose the exact share.
* **Deployment**: the note `kubernetes.io/change-cause` in its annotations appears in `kubectl rollout history`. Write there why you made this version. Without it, the column shows `<none>`.
* **Deployment**: `progressDeadlineSeconds` (default 600). After this time without progress, the rollout is marked as failed. The clock starts again with each new Pod that becomes ready. So it limits one step, and not the whole update. Kubernetes does *not* go back by itself. But an alarm or your pipeline can read the mark (`Progressing` is `False`), and call a person or go back.
* **Deployment**: `revisionHistoryLimit`. Think in days. If you release once a day and want to go back up to two weeks, keep 14.
* **StatefulSet**: `volumeClaimTemplates` gives each Pod its own disk (Lesson 0008). `updateStrategy.rollingUpdate.partition` updates only the Pods with a number at or above this value. So you can test a new version on the last copy only.
* **DaemonSet**: with a `nodeSelector` it runs only on some nodes.
* **Job**: `completions` (how many successes are needed), `parallelism` (how many at once), `backoffLimit` (how many tries again, default 6), `activeDeadlineSeconds` (the longest time), `ttlSecondsAfterFinished` (delete the finished Job after this time).
* **CronJob**: `concurrencyPolicy` says what happens if the last run is still busy. `Allow` starts another one (default), `Forbid` skips this time, `Replace` stops the old one. `startingDeadlineSeconds` says how late a missed run may still start. `timeZone`, such as `"Europe/Berlin"`, chooses the clock.
* **PDB**: `unhealthyPodEvictionPolicy`. With `IfHealthyBudget` (default), a Pod that is broken anyway can block a drain. With `AlwaysAllow`, broken Pods may always be moved away. The field is on by default since v1.27.

### 🔎 Going deeper (optional, skip on first read): three classes of service

Kubernetes puts each Pod into a class (**QoS**, quality of service). It looks at requests and limits. Lesson 0012 explains it fully.

* **`Guaranteed`**: every container has limits for processor and memory, and the requests are equal to them. Among the last to be removed when memory runs out.
* **`Burstable`**: something is set, but not everything is equal.
* **`BestEffort`**: nothing is set. Among the first to be removed.

---

## 4. Decision Trees

### 4.1 Which controller?

```
What does your program do?
│
├── It runs forever
│   ├── All copies are equal, and any one can answer?
│   │   └── Deployment         (mart-sales, mart-banking)
│   ├── Each copy needs a fixed name, its own disk, or an order?
│   │   └── StatefulSet        (nats, databases)
│   └── One copy is needed on every node?
│       └── DaemonSet          (cilium, log agents)
│
└── It works and then ends
    ├── Once, or when you ask for it?
    │   └── Job                (change a database)
    └── Again and again, at fixed times?
        └── CronJob            (clean up every night)
```

**In words:** first ask: does it have an end? Then ask what is special about the copies. If nothing is special, take a Deployment. That is the most common answer.

### 4.2 Which probe?

```
Which problem do you want to catch?
│
├── "It needs a minute to start, and must not be disturbed."
│   └── Startup probe
│
├── "Sometimes it is busy, or not prepared. Then it should get no guests."
│   └── Readiness probe        (almost every web service needs this one)
│
└── "Sometimes it hangs, and only a restart helps."
    └── Liveness probe         (never ask about a database here!)
```

**In words:** begin with readiness. Add startup if the program is slow to get up. Add liveness only if you know that the program can hang. A wrong liveness probe does more harm than none.

---

## 5. Tradeoffs

### 5.1 Replace step by step, or all at once?

| | `RollingUpdate` (default) | `Recreate` |
| :--- | :--- | :--- |
| **Do guests notice?** | No, if the readiness probe is right | Yes, there is a gap |
| **Extra room needed?** | Yes, for `maxSurge` Pods | No |
| **Do two versions run together?** | Yes, for a short time | Never |
| **Good for** | Web services such as `mart-sales` | Programs that must be alone, for example because of a lock |

### 5.2 Deployment, StatefulSet or DaemonSet?

| | Deployment | StatefulSet | DaemonSet |
| :--- | :--- | :--- | :--- |
| **Names of Pods** | Random: `sales-7f8b4c9d6-x2kfp` | Numbered: `nats-0`, `nats-1` | Random ending |
| **Disk** | None, or one shared by all | One for each Pod | Often a folder of the node |
| **How many?** | You choose | You choose | As many as there are nodes |
| **Start and stop** | All together | In order | On each node by itself |

### 5.3 Classic or native sidecar? (optional, belongs to the 🔎 block about sidecars)

| | Classic (in `containers`) | Native (in `initContainers` with `restartPolicy: Always`) |
| :--- | :--- | :--- |
| **Starts before the app?** | Not guaranteed | Yes |
| **Stops after the app?** | Not guaranteed | Yes |
| **Works in a Job?** | The Job never ends | Yes |
| **Needs** | Any version | v1.29 or newer (stable in v1.33) |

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

**What you should see:** `kind-shop`. If not, run `kubectl config use-context kind-shop`. (If your cluster has another name, use `kind-YOURNAME`, and your name after `--name` below.)

**Step 3.** Bring the image into the cluster.

```bash
kind load docker-image shop-api:1.0 --name shop
```

**What you should see:** it is loading, or it is already present. If the image does not exist, build it again (Lesson 0003, Section 6.3).

**Step 4.** Create the namespace. If it says `AlreadyExists`, go on.

```bash
kubectl create namespace shop
```

**Step 5.** Make it the normal place for your commands.

```bash
kubectl config set-context --current --namespace=shop
```

**Step 6.** Make a folder.

```bash
mkdir -p ~/devops-lab/0007
```

```bash
cd ~/devops-lab/0007
```

### 6.2 A Pod that crashes

**Step 1.** Start `shop-api` with a wrong setting. The program wants a number as `PORT`. We give it a word.

```bash
kubectl run crash --image=shop-api:1.0 --env=PORT=eighty
```

**Step 2.** Watch for a minute. Leave with Ctrl + C.

```bash
kubectl get pods -w
```

**What you should see:** `Error`, then `CrashLoopBackOff`, then a new try. The number under `RESTARTS` grows. The breaks become longer.

**Step 3.** How did it end?

```bash
kubectl describe pod crash | grep -A 6 "Last State"
```

**What you should see:**

```
    Last State:     Terminated
      Reason:       Error
      Exit Code:    1
```

If nothing is printed, the container has crashed only once so far. Wait a few seconds, and try again.

**Step 4.** What did it say before it died?

```bash
kubectl logs crash --previous
```

**What you should see:** a Python error that ends with `ValueError: invalid literal for int() with base 10: 'eighty'`. That is the cause. `CrashLoopBackOff` was only the symptom.

**Step 5.** Remove it.

```bash
kubectl delete pod crash
```

### 6.3 Readiness closes the door, liveness restarts

**Step 1.** Write a Deployment with a *wrong* readiness probe. The page `/wrong` does not exist.

```bash
nano probes.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: probes
spec:
  replicas: 1
  selector:
    matchLabels:
      app: probes
  template:
    metadata:
      labels:
        app: probes
    spec:
      containers:
        - name: shop
          image: shop-api:1.0
          readinessProbe:
            httpGet:
              path: /wrong
              port: 8080
            periodSeconds: 5
```

**Step 2.** Send it.

```bash
kubectl apply -f probes.yaml
```

**Step 3.** Wait half a minute, and look.

```bash
kubectl get pods -l app=probes
```

**What you should see:** `0/1`, `Running`, and `0` restarts. It is alive, but the door stays closed.

**Step 4.** Ask why.

```bash
kubectl describe pod -l app=probes | grep Unhealthy
```

**What you should see:** `Readiness probe failed: HTTP probe failed with statuscode: 404`.

**Step 5.** Open the file again. Change the word `readinessProbe` to `livenessProbe`, and nothing else. Send it.

```bash
kubectl apply -f probes.yaml
```

**Step 6.** Watch for a minute. Leave with Ctrl + C.

```bash
kubectl get pods -l app=probes -w
```

**What you should see:** the new Pod is `1/1 Running`, because nobody asks about readiness any more. But after about 15 seconds `RESTARTS` begins to grow. Three wrong answers in a row, and the kubelet restarts the container.

The same wrong page, and two very different results. The program itself was healthy all the time.

**Step 7.** Repair it: change `/wrong` to `/healthz`, and apply again. The restarts stop. Wait until `kubectl get pods -l app=probes` shows only one Pod, with `1/1`. The next part
needs exactly this one.

### 6.4 Watch a Pod say goodbye

**Step 1.** Follow the log of the Pod.

```bash
kubectl logs -f deployment/probes
```

**Step 2.** In a second terminal, delete the Pod.

```bash
kubectl delete pod -l app=probes
```

**What you should see:** in the first terminal, the last line is `got a stop signal, closing the shop`. The program heard `TERM`, and left at once.

A program that does not listen would stay for the whole grace period of 30 seconds, and then be killed. If your Pods always need 30 seconds to go, this is the reason.

### 6.5 A Pod with an init container

**Step 1.** Write the file. The helper only sleeps for 20 seconds. In real life it would wait for a database.

```bash
nano init.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: with-init
spec:
  initContainers:
    - name: prepare
      image: busybox:1.36
      command: ["sleep", "20"]
  containers:
    - name: shop
      image: shop-api:1.0
```

**Step 2.** Send it.

```bash
kubectl apply -f init.yaml
```

**Step 3.** Look several times during the next half minute.

```bash
kubectl get pod with-init
```

**What you should see:** first `Init:0/1` ("0 of 1 helpers are finished"), then `PodInitializing`, then `Running`. If a Pod hangs in `Init:0/1`, look at the log of the *helper*: `kubectl logs with-init -c prepare`.

### 6.6 A task with an end: Job and CronJob

**Step 1.** Start a Job.

```bash
kubectl create job count --image=busybox:1.36 -- sh -c "echo counting; sleep 5; echo done"
```

Everything after `--` is the command inside the container. If it says `already exists`, delete the old Job first with `kubectl delete job count`.

**Step 2.** Look at the Job and its Pod.

```bash
kubectl get jobs,pods
```

**What you should see:** after some seconds the Job shows `Complete` and `1/1`. The Pod shows `Completed` with `0/1`. For a Job, `0/1` is fine: the work is over.

**Step 3.** Read what it said.

```bash
kubectl logs job/count
```

**What you should see:** `counting` and `done`. If you see only `counting`, or an error about `ContainerCreating`, you were too fast. Try again.

The Job is over, but it stays in the list, together with its Pod. This is on purpose: you can still read the log. Delete the Job when you do not need it any more. Or write `ttlSecondsAfterFinished: 3600` into its `spec`. Then it is removed one hour after its end.

**Step 4.** Now a CronJob that runs every minute.

```bash
kubectl create cronjob tick --image=busybox:1.36 --schedule="* * * * *" -- date
```

The five places of a schedule are: minute, hour, day of the month, month, day of the week. A star means "every". So `0 3 * * *` means "at 03:00 every day".

**Step 5.** Do not wait for the clock. Start it now.

```bash
kubectl create job tick-now --from=cronjob/tick
```

**Step 6.** After two minutes, look again.

```bash
kubectl get jobs
```

**What you should see:** `tick-now`, and one Job for each full minute, with a number in its name.

**Step 7.** Stop the clock. Otherwise it runs forever.

```bash
kubectl delete cronjob tick
```

### 6.7 Read a budget

**Step 1.** Give the Deployment two copies.

```bash
kubectl scale deployment probes --replicas=2
```

**Step 2.** Create a budget: at least 2 must stay.

```bash
kubectl create poddisruptionbudget probes --selector=app=probes --min-available=2
```

**Step 3.** Read it.

```bash
kubectl get pdb
```

**What you should see:** `MIN AVAILABLE 2` and **`ALLOWED DISRUPTIONS 0`**. (Check with `kubectl get pods -l app=probes` that both Pods are `1/1`. Otherwise the `0` has another reason.) Two are there, two must stay, so nobody may leave. A drain would wait here.

**Step 4.** Add one copy, wait until it is ready, and read again.

```bash
kubectl scale deployment probes --replicas=3
```

```bash
kubectl get pdb
```

**What you should see:** `ALLOWED DISRUPTIONS 1`. Now one Pod may be moved. Still `0`? The third Pod is not ready yet. Ask again.

### 6.8 Clean up (at the very end)

The exercises in Sections 10 and 12 use these objects. Do them first.

```bash
kubectl delete pdb/probes deployment/probes pod/with-init job/count job/tick-now
```

If one of them does not exist, `kubectl` says `NotFound` and deletes the others. Keep the cluster for Lesson 0008.

### 6.9 Read along: daily rollout commands at a company

> You can skip 6.9 to 6.11 on the first read. The names come from Paloma.

| Command | What it does | When you use it |
| :--- | :--- | :--- |
| `kubectl get deploy,rs,pods -n mart-app` | Shows all three levels | The daily look |
| `kubectl rollout status deploy/mart-sales -n mart-app` | Follows an update to its end | After each deploy |
| `kubectl rollout history deploy/mart-sales -n mart-app` | Lists the saved versions | Before you go back |
| `kubectl rollout undo deploy/mart-sales -n mart-app` | Goes back one version (**changes the cluster**) | A bad release |
| `kubectl rollout undo deploy/mart-sales --to-revision=2 -n mart-app` | Goes back to version 2 (**changes the cluster**) | The last two were bad |
| `kubectl rollout restart deploy/mart-sales -n mart-app` | Replaces all Pods step by step (**changes the cluster**) | The program reads its settings only at the start |
| `kubectl scale deploy/mart-sales --replicas=5 -n mart-app` | Changes the number of copies (**changes the cluster**) | More guests. ArgoCD may change it back (Lesson 0014) |

**A careful restart:**

1. Look at the ReplicaSets before you change anything.
   ```bash
   kubectl get rs -n mart-app | grep mart-sales
   ```
   *What you should see*: one with `3 3 3`, and older ones with `0 0 0`.
2. Restart (**changes the cluster**).
   ```bash
   kubectl rollout restart deploy/mart-sales -n mart-app
   ```
3. Follow it to the end.
   ```bash
   kubectl rollout status deploy/mart-sales -n mart-app
   ```
   *What you should see*: `deployment "mart-sales" successfully rolled out`.

### 6.10 Read along: who is the parent of this Pod?

You can do the same in your practice cluster with the Pods of `probes`.

1. Show the labels.
   ```bash
   kubectl get pods -n mart-app --show-labels | grep mart-sales
   ```
   *What you should see*: `app=mart-sales,pod-template-hash=7f8b4c9d6`. The second label names the ReplicaSet.
2. Ask the Pod for its parent.
   ```bash
   kubectl get pod <pod-name> -n mart-app -o yaml | grep -A 6 ownerReferences
   ```
   *What you should see*: `kind: ReplicaSet`, `name: mart-sales-7f8b4c9d6`.
3. Ask the ReplicaSet for its parent.
   ```bash
   kubectl get rs mart-sales-7f8b4c9d6 -n mart-app -o yaml | grep -A 6 ownerReferences
   ```
   *What you should see*: `kind: Deployment`, `name: mart-sales`.

#### Advanced (optional): one table for many Pods

```bash
kubectl get pods -n mart-app -o custom-columns=NAME:.metadata.name,PHASE:.status.phase,QOS:.status.qosClass,OWNER:.metadata.ownerReferences[0].name
```

### 6.11 Read along: look inside a Pod

| Command | What it does | When you use it |
| :--- | :--- | :--- |
| `kubectl describe pod <pod> -n mart-app` | State, last state, exit code, events | Always first |
| `kubectl logs <pod> -n mart-app --tail 100` | The last 100 lines | What does it say now? |
| `kubectl logs <pod> -n mart-app --previous` | The log of the crashed try | `CrashLoopBackOff` |
| `kubectl logs <pod> -c <container> -n mart-app` | The log of one container | Pods with helpers |
| `kubectl exec -it <pod> -n mart-app -- /bin/sh` | A shell inside | To look, never to repair |
| `kubectl debug -it <pod> -n mart-app --image=nicolaka/netshoot --target=<container>` | Adds a temporary container with tools | The image has no shell |
| `kubectl debug <pod> -n mart-app -it --copy-to=debug-pod --share-processes` | Makes a copy to play with | The original crashes too quickly |

Small images often have no shell and no `curl`. That is good for safety, and bad for a search. `kubectl debug` puts a toolbox *next to* the program, without a restart. This is called an **ephemeral container**. "Ephemeral" means "short-lived". You need a permission for it
(`pods/ephemeralcontainers`). Delete the copy `debug-pod` when you are finished.

---

## 7. Config Line by Line

### 7.1 A Deployment as a company would write it

This file is long. Do not be afraid of it. You know almost every part already. Read it in the five groups that are explained below.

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

A note on style: `{ path: /ready, port: 8080 }` is the same as two lines under each other. It is a short form of YAML.

**Group 1, the promise (`replicas`, `strategy`).** Three copies. During an update there may be one more, and never one less. If nothing moves for 600 seconds, the update is marked as failed.

**Group 2, the label (`selector`, `template.metadata.labels`).** Both must be equal, as in Lesson 0004.

**Group 3, the helpers (`initContainers`).** The first one waits until the door 5432 of the database opens. In words, its command says: "try the door; while it is closed, sleep two seconds and try again." The second one sends logs. Its line `restartPolicy: Always` makes it a
sidecar.

**Group 4, the polite end.** `preStop` waits five seconds, so that the nodes can take the Pod off their lists. Everything together may take 45 seconds. (`sleep` must exist in the image. Newer Kubernetes versions also have a built-in `sleep` action for this.)

**Group 5, the health questions.** To know how long a probe is patient, multiply `periodSeconds` by `failureThreshold`:

* startup: 5 × 24 = up to 120 seconds to get up;
* readiness: 5 × 2 = after about 10 seconds the door closes;
* liveness: 15 × 3 = after about 45 seconds of silence it is restarted.

Readiness is quick, because closing the door is harmless. Liveness is slow, because a restart is not.

### 7.2 A CronJob and a budget

This CronJob cleans up every night at three. Below the line `---` a second object begins, the budget for `mart-sales`.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: clickhouse-system-log-gc
  namespace: signoz
spec:
  schedule: "0 3 * * *"                                    # Daily at 03:00, by the clock of the control plane (often UTC)
  concurrencyPolicy: Forbid                                # Never start a new Job if previous one is still running
  startingDeadlineSeconds: 300                             # Skip this run if it is more than 5 minutes late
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
            image: busybox:1.36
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

**In words, the CronJob:** every night at 03:00, start a Job. If the last one is still busy, skip this night (`Forbid`). If a run fails, try up to three more times (`backoffLimit`). Stop it after 30 minutes (`activeDeadlineSeconds`), and delete the finished Job after one day. Notice the
nesting: a CronJob contains a Job, and the Job contains a Pod.

**Which clock?** If you write nothing, the clock of the control plane counts, and it is often UTC. To be sure, add `timeZone: "Europe/Berlin"`, or your own zone, next to `schedule`.

**In words, the budget:** of all Pods with the label `app: mart-sales`, at least two must stay healthy during planned work. Pods that are broken anyway may always be moved.

### 🔎 Going deeper (optional, use it like a dictionary): the fields in detail

#### 1. `.spec.strategy.rollingUpdate.maxSurge` & `.maxUnavailable`
* **FIELD**: `.spec.strategy.rollingUpdate.maxSurge` and `.maxUnavailable` (on `Deployment`)
* **TYPE**: `intOrString` (integer like `1`, or percentage string like `"25%"`)
* **MEANING**: `maxSurge` caps how many extra Pods above `.spec.replicas` may exist during a rollout; `maxUnavailable` caps how many Pods may be unavailable during a rollout.
* **EXPECTED VALUES**: Optional; both default to `"25%"` (cannot both be `0` at the same time!).
* **EXAMPLE**: `maxSurge: 1`, `maxUnavailable: 0`
* **WHY IT EXISTS**: Balances rollout speed against capacity safety and zero-downtime guarantees.
* **OPERATIONAL USE**: Setting `maxUnavailable: 0, maxSurge: 1` for critical APIs (`mart-banking`) so full capacity stays online throughout every deploy.
* **OUTPUT INTERPRETATION**: With `replicas: 3`, `maxSurge: 1`, `maxUnavailable: 0`, `kubectl get pods` temporarily shows 4 Pods (`3` old ready + `1` new starting).
* **TROUBLESHOOTING**: With `maxSurge: 0` (common in small labs), an old Pod must leave before a new one comes. If the new one never becomes ready, you stay one copy short. Also, if the cluster has zero free CPU for 1 surge Pod, `maxUnavailable: 0` causes the rollout to stall waiting for surge space.
* **RELATED FIELDS**: `.spec.replicas`, `.spec.strategy.type`, `.spec.progressDeadlineSeconds`.

#### 2. `.spec.initContainers[*].restartPolicy` (Native Sidecars)
* **FIELD**: `.spec.initContainers[*].restartPolicy`
* **TYPE**: `string` (enum)
* **MEANING**: When set to `"Always"`, promotes an init container into a **Native Sidecar** that starts before main containers, stays alive alongside them, and stops after them. The kubelet waits until it has *started* (its startup probe has passed, if it has one). It does not wait for readiness.
* **EXPECTED VALUES**: Optional (`"Always"` or omitted). Standard init containers omit it and run once to exit `0`. Requires K8s `v1.28+` (`SidecarContainers` alpha), enabled by default in `v1.29+` (beta), GA `v1.33`.
* **EXAMPLE**: `restartPolicy: Always` (inside `spec.initContainers[0]`)
* **WHY IT EXISTS**: Fixes classic sidecar startup/shutdown race conditions and stops forever-running sidecars from blocking `Job` completion.
* **OPERATIONAL USE**: Running Envoy/Istio proxies, Vault agents, or Fluent Bit log shippers cleanly alongside apps and Jobs.
* **OUTPUT INTERPRETATION**: In `kubectl get pod`, a Native Sidecar is counted in the `READY` column (e.g., `2/2` = 1 native sidecar + 1 main container), unlike regular init containers (`Init:0/1`).
* **TROUBLESHOOTING**: On K8s `<= v1.27`, the field does not exist. On `v1.28` without the feature gate, the API server silently removes it. Then the sidecar is a normal init container that never ends, and the Pod stays in `Init:0/1`.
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
* **TROUBLESHOOTING**: Never check an external DB inside `livenessProbe`—if `store-pg` hiccups for 5 seconds, `livenessProbe` restarts *every* microservice Pod at once, creating a cascading storm! If you check a dependency at all, do it in `readinessProbe`.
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
* **TROUBLESHOOTING**: After a long outage, a CronJob without `startingDeadlineSeconds` may count more than 100 missed runs. The controller then complains (`Cannot determine if job needs to be started`, or an event about too many missed times). Depending on the version, it does not start the Job. The
  cure is to *set* `startingDeadlineSeconds`, for example to `300`. Then only the missed runs inside this window are counted. Do not choose less than 10, because the controller looks only about every 10 seconds.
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
* **TROUBLESHOOTING**: A PDB with `minAvailable: 1` on a Deployment with `replicas: 1` (or `maxUnavailable: 0`) permanently blocks `kubectl drain`! Always make sure that `replicas` is greater than `minAvailable`. `unhealthyPodEvictionPolicy: AlwaysAllow` does not help here, because it is only for Pods that are already broken.
* **RELATED FIELDS**: `.spec.selector`, `.status.disruptionsAllowed`.

---

## 8. What Can You Change?

**Blast radius** means: how much breaks if I get it wrong?

| Setting | Where to Change | Default | Blast Radius / Risk |
| :--- | :--- | :--- | :--- |
| **`replicas`** | Deployment / StatefulSet `.spec.replicas` | `1` | **Low**: Scales Pods up/down (ArgoCD `selfHeal` reverts manual edits unless changed in Git). |
| **`maxSurge` / `maxUnavailable`** | Deployment `.spec.strategy.rollingUpdate` | `25%` / `25%` | **Medium**: `maxUnavailable: 0` preserves capacity; `maxSurge: 0` risks brief dip if probes lag. |
| **`terminationGracePeriodSeconds`** | Pod `.spec.terminationGracePeriodSeconds` | `30`s | **Medium–High**: Too low drops active requests; too high slows rollouts/drains. |
| **Probe Thresholds** | Container `startup`/`readiness`/`livenessProbe` | `period: 10s, fail: 3` | **High**: Aggressive `livenessProbe` causes false restart loops; missing `readinessProbe` causes 502s. |
| **`concurrencyPolicy`** | CronJob `.spec.concurrencyPolicy` | `Allow` | **Medium**: `Allow` on heavy jobs can OOM nodes if jobs pile up. |
| **PDB Budget** | `PodDisruptionBudget.spec` | None | **High (Ops)**: `ALLOWED DISRUPTIONS: 0` blocks node `drain` during maintenance. |

---

## 9. Troubleshooting

### The calm method

1. **Where does it stand?** `kubectl get pods -o wide`. Read `READY`, `STATUS` and `RESTARTS` together.
2. **What happened to it?** `kubectl describe pod <pod>`. Read `Last State` and the events.
3. **What did it say?** `kubectl logs <pod>`, and after a crash `kubectl logs <pod> --previous`.
4. **Who is its manager?** Look at the ReplicaSets and the rollout status.

The stories come from Paloma, so you only read them. You have already made Scenarios 1 and 2 yourself, in Sections 6.2 and 6.3.

### Scenario 1: `CrashLoopBackOff` after a change of settings
* **What people see**: Someone changed a setting ten minutes ago. Now `mart-auth`, the login service, shows `CrashLoopBackOff`, and `RESTARTS` grows.
* **What it means**: The image is fine, and the program starts. Then it finds a problem and gives up.
* **The idea**: A setting is missing or wrong. Paloma keeps its settings in **Consul**, a store for settings (Lesson 0024, Section 5.3).
* **Step by step**:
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
     Careful: `rollout undo` brings back the old *Deployment*. If the wrong value is in Consul, it is still there. Then you must repair the value.
* **What it teaches**: ask "what changed last?" and read the log of the *previous* try.

### Scenario 2: `Running`, but `0/1`, and guests see 503
* **What people see**: After a restart, `mart-sales` shows `Running`. But the front door, APISIX, answers `503`.
* **What it means**: The program lives, but its readiness probe says no. So the Service has nobody to send guests to.
* **The idea**: The probe asks at the wrong page or port. Or the program waits for something that is missing.
* **Step by step**:
  1. Check `Events` on the Pod (read-only):
     ```bash
     kubectl describe pod <pod-name> -n mart-app | grep -A 15 Events
     ```
     *What you should see*: `Warning Unhealthy ... Readiness probe failed: HTTP probe failed with statuscode: 500` (or `connection refused`).
  2. Check Service endpoints (read-only):
     ```bash
     kubectl get endpointslices -n mart-app | grep mart-sales
     ```
     *What you should see*: Missing Pod IP until `readinessProbe` passes. Repair the missing part, or correct the path or port of the probe in Git.
* **What it teaches**: `Running` is about the process. `READY` is about the guests.

### Scenario 3: The maintenance that never ends
* **What people see**: You run `kubectl drain knode-03 --ignore-daemonsets --delete-emptydir-data` during maintenance, and it prints `Cannot evict pod as it would violate the pod's disruption budget`.
* **What it means**: This is not a fault. A budget protects a service, and `kubectl drain` respects it. It tries again every few seconds.
* **The idea**: `ALLOWED DISRUPTIONS` is 0. Either the budget wants as many Pods as there are, or one copy is already broken.
* **Step by step**:
  1. Check all PDBs (read-only):
     ```bash
     kubectl get pdb -A
     ```
  2. Inspect the blocking PDB:
     ```bash
     kubectl describe pdb <pdb-name> -n <namespace>
     ```
  3. If a copy is broken, repair it first. If all are healthy, add one more copy for the time of the work. If broken Pods often block you, think about `unhealthyPodEvictionPolicy: AlwaysAllow`. Be careful with it for databases and other systems that need a majority.
* **What it teaches**: do not force it. The budget is telling you that customers would notice.

### If you see this, look there

| What you see | What is probably behind it | Command to run |
| :--- | :--- | :--- |
| `0/1 Running` + `503` errors | `readinessProbe` failing | `kubectl describe pod <pod> -n <ns>` |
| `CrashLoopBackOff` (`Exit Code: 1`) | App startup crash / missing config | `kubectl logs <pod> -n <ns> --previous` |
| `OOMKilled` (`Exit Code: 137`) | Memory `limits` too low or memory leak | `kubectl describe pod <pod> -n <ns>` |
| `Init:0/1` or `Init:CrashLoopBackOff` | Init container or Native Sidecar failing | `kubectl logs <pod> -c <init-name> -n <ns>` |
| `ProgressDeadlineExceeded` on rollout | New Pods stuck `Pending` or failing readiness | `kubectl rollout status deploy/<name> -n <ns>` |
| `kubectl drain` stuck on PDB | `ALLOWED DISRUPTIONS: 0` | `kubectl get pdb -A` |

---

## 10. Callouts

### ⚠️ Exam Alert

* **Deployments manage ReplicaSets, not Pods directly**: If an exam task asks you to check rollout revisions or find which ReplicaSet is active, inspect `kubectl get rs` and `kubectl rollout history`.
* **`kubectl rollout undo` scales the old ReplicaSet back up**: It does not re-edit your old YAML file or re-pull if cached; it shifts replicas back to the preserved older ReplicaSet.
* **Native Sidecars (`initContainers[*].restartPolicy: Always`)**: Introduced in K8s `v1.28` (alpha), default-on in `v1.29` (beta), GA `v1.33`. Know that they start *before* `spec.containers` and stay running!

### 🧠 Retrieval Practice

* What is the difference between `Running` and `READY 1/1`?
* Which command shows the log of the try that crashed?
* Complete the sentence: "Readiness ..., liveness ..."
* Which controller runs one Pod on each node?

Then:

1. What is the exact operational difference between `livenessProbe`, `readinessProbe`, and `startupProbe`?
2. During graceful shutdown, why should you add a short `preStop` sleep (`sleep 5`) before your app processes `SIGTERM`?
3. (Optional, from the 🔎 block "classic and native sidecars".) What happens when a Job Pod has a classic sidecar in `spec.containers` vs. a Native Sidecar in `spec.initContainers` (`restartPolicy: Always`)?
4. Why can `ALLOWED DISRUPTIONS` be `0` on a `PodDisruptionBudget` even when your cluster seems fine?

### ⚡ Common Mistake

**A liveness probe that asks the database.** The database changes its main server, and pauses for half a minute. Every copy of every service answers "no", and all are restarted together. When the database comes back, hundreds of new connections arrive at once. A short pause has become a real outage. Liveness asks
only: "Program, are you stuck?"

### 📋 Key Concept

**Pods come and go. The controller stays.** So do not repair a Pod by hand. A change that you make inside with `kubectl exec` is lost at the next restart. Change the plan, which is the Deployment in Git, and let Kubernetes make new Pods from it.

### 💡 Pro Tip

**A new setting needs a new Pod.** Many programs read their settings only once, at the start. At Paloma this is true for `mart-sales` and `mart-auth`. If you change a value in Consul, nothing happens at first. After such a change, run `kubectl rollout restart deploy/<service>`, and then `kubectl rollout status`.

### 🔬 Hands-On Exercise

First do 6.1 to 6.7, if you have not done them yet. Then use the Deployment `probes` in your practice cluster:

1. Show all three levels together:
   ```bash
   kubectl get deploy,rs,pods
   ```
2. Count the ReplicaSets of `probes`. There is one for each version that you applied. Compare with the history:
   ```bash
   kubectl rollout history deploy/probes
   ```
3. Choose one Pod. Find these lines: `Controlled By`, `Conditions` and `QoS Class`.
   ```bash
   kubectl describe pod <pod-name>
   ```
4. Now a bad update. First make sure that three healthy Pods run: set `replicas: 3` in `probes.yaml`, apply it, and wait until `kubectl get pods` shows three times `1/1`.
   Then add these lines below `image: shop-api:1.0`. The word `env` must be at the same column as `image`:
   ```yaml
             env:
               - name: PORT
                 value: "eighty"
   ```
   Apply it, and look at the Pods. Do the old ones stay?
   ```bash
   kubectl get pods
   ```
   *What you should see:* yes. One new Pod crashes, and the three old ones keep working. The update waits for a new Pod that is ready, and there is none.
5. Go back to the version before:
   ```bash
   kubectl rollout undo deploy/probes
   ```
   Take the lines out of the file as well. Otherwise the next `apply` brings the mistake back.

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

## 12. Exercises

### A. Knowledge check

**Warm-up**

* W1. A Pod shows `0/1 Completed`. Its parent is a Job. Is this a problem?
* W2. Which controller do you choose: (a) a web page with three equal copies, (b) a backup every night, (c) an agent that reads the logs of each node, (d) a database with one disk for each copy?
* W3. A container ended with exit code 137 and the reason `OOMKilled`. What happened?

**Main questions**

1. Why can two containers inside the **same Pod** talk over `localhost`, yet fail to start if both bind to port `8080`?
2. Explain the difference between Pod Phase `Running` and Pod Condition `Ready: True`. Can a Pod be `Running` and `Ready: False` at the same time?
3. Why does a Deployment keep old ReplicaSets scaled to `0` instead of deleting them immediately after a rollout finishes?
4. A Job adds 5 points to every customer account. Why is this dangerous, and how could you write it better? (Section 3.9)
5. Your nodes have no free room, and at night there are few guests. Which of the two update numbers do you raise? (Section 3.7)

### B. Predict the output

1. A Pod `mart-sales-5a3d2e1b-abc12` has been restarting every minute. You run `kubectl logs mart-sales-5a3d2e1b-abc12 -n mart-app` (without `--previous`) right after it restarts. Why might the output look empty or only show 2 startup lines, and what flag fixes it?
2. You have a `Deployment` with `replicas: 3`, `maxSurge: 1`, and `maxUnavailable: 0`. During a rolling update, what is the **maximum** number of Pods that will exist temporarily, and what is the **minimum** number of ready Pods during the update?
3. You run `kubectl get pdb -n mart-app` and see `MIN AVAILABLE: 2`, `ALLOWED DISRUPTIONS: 0`. What happens if you immediately run `kubectl drain knode-03 --ignore-daemonsets` when one of that app's Pods is on `knode-03`?

### C. Read the YAML

Read this part of a Pod. `envoy-proxy` is a helper that passes on network requests. You need Sections 3.3 and 3.5.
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

### D. Troubleshooting scenario

A Deployment `mart-worker` rolls out image `v3.0.0`. Two minutes later, `kubectl rollout status deploy/mart-worker -n mart-app` hangs, and `kubectl get pods -n mart-app` shows the new Pod in `0/1 Running` with `RESTARTS: 4` and status flipping to `CrashLoopBackOff`.

**Hints (Read before jumping to the solution!)**:
* *Hint 1*: Because the Pod actually started and restarted (`RESTARTS: 4`), is it an `ImagePullBackOff` or `FailedScheduling` problem?
* *Hint 2*: What two commands tell you *why* the container died (`Exit Code` + crash message)?
* *Hint 3*: Once you confirm `v3.0.0` has a bug, what single command restores service fastest without waiting for a new CI build?

### E. Practical challenge

(Section 7.2 has an example for the first task, and Section 6.10 for the second.)

1. Write a `PodDisruptionBudget` YAML for `mart-banking` (`app: mart-banking`, namespace `mart-banking`) that keeps at least 2 Pods up during maintenance AND allows `kubectl drain` to evict already-crashing Pods (`AlwaysAllow`).
2. Write the 3 human-way commands to trace a Pod named `mart-sales-7f8b4c9d6-x9k2m` in `mart-app` all the way up to its owning `Deployment`.

### F. Competency checklist

**Enough to continue with Lesson 0008:**

- [ ] Explain `Pending`, `Running`, `READY` and `CrashLoopBackOff` in plain words.
- [ ] Find the cause of a crash with `describe` and `logs --previous`.
- [ ] Say what happens when each of the three probes fails.
- [ ] Choose the right controller for a new program.
- [ ] Explain why a short pause before the end prevents errors.

**For your second read (with the 🔎 blocks):**

- [ ] Trace the 9-step Pod placement & startup lifecycle from `kubectl apply` to `Ready`.
- [ ] Distinguish Pod phases, container states (`Waiting`/`Running`/`Terminated`), exit codes (`1`, `137`, `143`), and Pod conditions.
- [ ] Explain Init Containers, Native Sidecars (`initContainers[*].restartPolicy: Always`), and Ephemeral Containers (`kubectl debug`).
- [ ] Configure `startupProbe`, `readinessProbe`, and `livenessProbe` safely without causing restart storms.
- [ ] Explain the parallel graceful shutdown flow (`EndpointSlice` removal + `preStop` + `SIGTERM` + `terminationGracePeriodSeconds`).
- [ ] Choose properly among `Deployment`, `StatefulSet`, `DaemonSet`, `Job`, `CronJob`, and `PodDisruptionBudget`.
- [ ] Trace `Deployment → ReplicaSet → Pod` via `ownerReferences` and `pod-template-hash`.

---

### Quiz with answers

Cover the answers with your hand. Choose first, then read.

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

### Answer key for exercises A–E

* **W1**: No. The task is finished. `Completed` means exit code 0, and a finished container is not "ready" any more.
* **W2**: (a) Deployment, (b) CronJob, (c) DaemonSet, (d) StatefulSet.
* **W3**: The container wanted more memory than its limit, and Linux stopped it by force. Either the limit is too small, or the program uses more and more memory without giving it back.
* **A1**: All containers inside a Pod share one Linux `NET` network namespace (one IP and one port table). That lets them call `localhost` directly, but binding the same port (`8080`) twice causes `address already in use`.
* **A2**: `Running` just means the Pod is scheduled and at least one container was created. `Ready: True` means all containers passed their `readinessProbe`s. A Pod waiting on `readinessProbe` is commonly `Running` with `0/1 READY` (`Ready: False`).
* **A3**: Keeping old ReplicaSets (at `0` replicas) preserves the exact Pod templates for `kubectl rollout history` and instant `kubectl rollout undo` rollbacks.
* **A4**: In rare cases a Job runs its Pod twice. Then customers get 10 points. Better: note for each account that this gift was given, and skip the accounts that already have the note. Then a second run changes nothing.
* **A5**: `maxUnavailable`. It needs no extra room, and fewer copies are enough at night. `maxSurge` would need free room for extra Pods.
* **B1**: Without `--previous`, `kubectl logs` reads the *brand-new* restarted container instance before it crashed again. Add `--previous` (`kubectl logs <pod> -n mart-app --previous`) to view the crash output from the dead container.
* **B2**: Maximum temporary Pods = `3 + 1 = 4`. Minimum ready Pods = `3 - 0 = 3`.
* **B3**: `kubectl drain` pauses on that Pod and refuses to evict it until `ALLOWED DISRUPTIONS` becomes `>= 1`.
* **C1**: (1) `db-migrate` runs first and must exit `0`; (2) `envoy-proxy` starts next, and keeps running; (3) `banking-api` starts last, as soon as `envoy-proxy` has started.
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

---

## Where to go next

Continue with **Lesson 0008: Storage**. Pods come and go, and you have seen how. The next lesson answers the natural question: where does the data stay?

Lesson 0012 comes back to requests, limits and `OOMKilled`. There you also drain a node without fear.

## Further reading

* **The Kubernetes Book** (Nigel Poulton) — Chapter 4 for Pods, Chapter 6 for Deployments and rolling updates, and Chapter 13 for StatefulSets.
* **Kubernetes: Up and Running**, 2nd edition — Chapter 5 for Pods and health checks, and Chapters 9 to 12 for ReplicaSets, Deployments, DaemonSets and Jobs. It is from 2019, so it does not know startup probes or native sidecars.
* The official documentation at kubernetes.io: "Pod Lifecycle", "Sidecar Containers" and "Specifying a Disruption Budget for your Application".
