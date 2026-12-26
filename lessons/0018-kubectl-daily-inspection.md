# Lesson 0018: kubectl — Look Around in a Cluster

---

## Before you start

**What you will be able to do after this lesson**

* Make sure that you talk to the right cluster.
* See which programs run, where they run, and which ones have a problem.
* Find out *why* a program does not start.
* Look up what a field in a YAML file means, without searching the internet.

**Read these lessons first**

* Lesson 0004 (your first program in Kubernetes).
* Lesson 0007 (Pods, Deployments, ReplicaSets) and Lesson 0009 (Services).
* Lesson 0016 (`grep`).

**What you need**: Docker, `kind` and `kubectl` on your laptop, as in the earlier lessons. You will build a small practice cluster with four programs. Three of them are broken *on purpose*.

On Windows, use a WSL terminal. On macOS, all commands work in the normal Terminal.

**How to read this lesson.** Every command in this lesson only *looks*. The practice cluster is the only thing that you create. So relax: you cannot break anything by looking. Here is a plan:

1. **First sitting:** Sections 1, 2 and 3.1. Then do 6.1 to 6.3.
2. **Second sitting:** Section 3.2. Then do 6.4. This is the heart of the lesson.
3. **Third sitting:** Sections 3.3 to 3.5. Then do 6.5 to 6.8.
4. **Fourth sitting:** Sections 6.9 to 6.11, the stories in Section 9, and the exercises.

You may skip Section 6.13, Section 9a and everything marked "🔎 Going deeper" on the first read.

We write `k` instead of `kubectl`. Lesson 0016 explained this short name. If it does not work in your terminal, run `alias k=kubectl`.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **API server** | The reception desk of a cluster. Every question goes there. |
| **kubeconfig** | A file with the address of the cluster and your identity card. |
| **Context** | A bookmark in this file: "this cluster, with this user". |
| **Namespace** | A room inside a cluster. Names are unique only within one room. |
| **Resource / object** | Anything that Kubernetes stores: a Pod, a Service, a Node … |
| **Label** | A small name tag on an object, such as `app=web`. |
| **Selector** | A rule that finds objects by their labels. |
| **Annotation** | A longer note on an object, for tools and people. |
| **Event** | A short message about something that happened. |
| **CRD** (Custom Resource Definition) | A new kind of object that somebody added to a cluster. |
| **Controller** | A program that compares what you want with what exists, and corrects it. |

---

## 1. What Is It?

Imagine a large hospital with hundreds of rooms. You are at the information desk. You can ask:

* "Which patients are here?" You get a list with one line for each patient. This is **`get`**.
* "What happened to the patient in room 12?" You get the whole story, with all the notes. This is **`describe`**.
* "How much oxygen does everybody use right now?" This is **`top`**.
* "What does this word on the form mean?" You get a page of the handbook. This is **`explain`**.

`kubectl` is this information desk for a Kubernetes cluster. You ask on your laptop. The cluster answers.

This lesson is about *asking*. Lesson 0019 is about *acting*.

```text
 you ──► k get pods ──► kubeconfig ──► API server ──► etcd
                        which cluster?  who are you?   the memory
                        which user?     may you ask?   of the cluster
```

In words: `kubectl` first reads your kubeconfig file, to learn where the cluster is and who you are. Then it asks the API server. The API server checks whether you may ask this. It reads the answer from etcd, the memory of the cluster (Lesson 0005).

`kubectl` never talks to the containers directly here. It reads what the cluster *knows* about them.

---

## 2. Why Do We Use It?

**Without `kubectl`:** you have six servers. You log in to the first one and list its containers. Then you log in to the second one. After the sixth, you have forgotten what was on the first. And the containers may have moved in the meantime.

**With `kubectl`:** one command shows every program on every server.

**The benefits:**

1. **One view** of the whole cluster.
2. **Reasons, not only facts.** The events tell you in simple sentences why something does not start.
3. **Safe.** Commands such as `get`, `describe`, `explain` and `top` change nothing.

**When does it not help?**

* **The cluster itself does not answer.** Then you must log in to a server and look there (Lesson 0015).
* **You want to see data inside a database or a message queue.** Use the tools for them (Lesson 0023).

---

## 3. How Does It Work?

### 3.1 The kubeconfig: address and identity card

`kubectl` needs to know which cluster you mean. It looks in three places and takes the **first** one that it finds:

```text
1. --kubeconfig FILE     only for this one command
2. $KUBECONFIG           a variable, for this terminal window
3. ~/.kube/config        the default file
```

A kubeconfig file has three lists and one pointer:

* **clusters**: addresses of API servers.
* **users**: identity cards. Usually a certificate with a private key, or a token.
* **contexts**: bookmarks. Each one joins one cluster and one user, and perhaps a default namespace.
* **current-context**: the bookmark that is open now.

**Several files at once.** `KUBECONFIG` may name more than one file, with `:` between them. `kubectl` then shows the contexts of all of them. `kubectl config view --flatten` prints them as one file, with all keys inside, so treat this output like a password. Two contexts with the same name do not
mix: the first file wins. Rename one of them before you join files.

> **This file is a key.** Whoever has it can do everything that you can do. Make it readable only for yourself with `chmod 600 ~/.kube/config`. Never put it into Git, and never send it in a chat.

**Why this matters so much.** At Paloma, there are two files: `~/.kube/config2` for production, and `~/.kube/config3` for the lab. In both files, the context has the *same name*. So the name does not tell you where you are. Only the address does. Many accidents in this profession begin with the sentence "I thought I was in the test cluster".

**Now try it.** Build the practice cluster in Section 6.1, and check where you are in 6.2.

### 3.2 Three ways to look at the same object

```text
k get po X           one line             fast overview
k get po X -o yaml   the full record      the exact truth
k describe po X      a readable report    including the events: WHY?
```

`po` is the short form of `pods`. Most kinds have a short form.

**Events disappear.** Kubernetes normally keeps them for only one hour. If a Pod had a problem yesterday, the list may be empty. That does not mean that nothing happened.

**Now try it.** In Section 6.4, the events tell you the reason for three broken programs.

### 3.3 Two kinds of connections

Objects in a cluster are connected in two ways. This picture shows both:

```mermaid
flowchart TD
    D["Deployment web"] -->|"owns"| RS["ReplicaSet web-6d5f9c7b8"]
    RS -->|"owns"| P["Pod web-6d5f9c7b8-abcde"]
    SVC["Service web"] -.->|"finds by label app=web"| P
```

* **Owning** (solid arrows). The Deployment made the ReplicaSet, and the ReplicaSet made the Pod. If you delete the Pod, its owner makes a new one.
* **Finding by label** (dotted arrow). The Service does not own the Pod. It looks for all Pods with the name tag `app=web`, and it sends visitors to those that are ready.

Many problems become clear when you ask: "Who owns this?" and "Who should find this?"

**Now try it.** Sections 6.5 to 6.7 show you both kinds of connections.

### 3.4 Every object has an address

The API server speaks HTTP, like a website. Each object has its own path. For example, the Pod `web-1` in the namespace `shop` lives at `/api/v1/namespaces/shop/pods/web-1`. `kubectl` only sends HTTP requests to such paths, and prints the answers in a nice form. You can watch it: add `-v=6` to any command, and you see the addresses that it calls.

This is why so many tools exist. Everything that `kubectl` can do, another program can do as well, with the same rights and the same rules:

* **In the terminal**: `k9s` shows a cluster like a file manager.
* **In a window or a browser**: Headlamp or Lens. The old "Kubernetes Dashboard" is no longer developed.
* **In the editor**: extensions, for example for Visual Studio Code.
* **Inside `kubectl`**: plug-ins. The tool `krew` finds and installs them.

They are comfortable. But first learn the plain commands. They work on every server and in every pipeline. ⚠️ A web page for a cluster is a door to the cluster. Never put it on the open internet.

How do you reach such a page, or the API itself, without opening a door? With `kubectl proxy`. It makes a private tunnel: your own computer listens on `localhost:8001`, and `kubectl` passes each request on with *your* rights. When you press `Ctrl+C`, the tunnel is gone. While it runs, every program on your computer can use it, so do not leave it open.

**Do the versions fit?** `k version` shows two numbers: the version of your `kubectl` and the version of the server. They may differ by one minor version, such as 1.33 and 1.34. With a larger difference, some commands can behave strangely.

### 3.5 Label or annotation?

Both are small notes on an object, with a key and a value. The difference is the purpose:

* A **label** is for *finding*. `k get po -l team=sales` works, and Services look for labels. A value has at most 63 characters. It may use letters, digits, `-`, `_` and `.`, and it begins and ends with a letter or a digit. For the name, the same rules hold.
* An **annotation** is for *telling*. Examples: the number of the build, a link to the documentation, the reason for the last change, or a setting for a tool. You cannot search for it with `-l`.

**If you are not sure, begin with an annotation.** Make it a label on the day when you want to search for it.

**A label does not fall down to the children.** You put a label on a Deployment. Its Pods do not get it. The Pods are made from the `template`, and only labels in the template reach them. If you add one there, the template is a new one, and so Kubernetes replaces all Pods.

**The same search inside a file.** In YAML, the search stands under `selector`. You will meet two forms:

* `matchLabels` lists pairs, such as `app: web`.
* `matchExpressions` can say more, with the words `In`, `NotIn`, `Exists` and `DoesNotExist`. For example: `tier` is `In` the list `web, api`.

If there are several lines, all of them must fit. A Deployment understands both forms. A Service is older, and knows only the simple list of pairs, directly under `selector`.

A key can have a prefix with a slash: `example.com/build-number`. Use a domain that belongs to you. Then your key never collides with the key of another tool. Prefixes with `kubernetes.io` or `k8s.io` belong to the Kubernetes project.

Nobody checks the text in an annotation. If a tool expects `"true"` and you write `"ture"`, there is no error message. And do not use annotations as a database. They are small notes for *this* object, and not a store for your data.

> 🔎 **Going deeper (optional, skip on first read): API groups and versions**
>
> Kubernetes has many kinds of objects. They are sorted into groups:
>
> * The core group has no name. You write only `apiVersion: v1`. It contains Pods, Services, ConfigMaps, Secrets, Nodes and Namespaces.
> * `apps/v1`: Deployments, ReplicaSets, StatefulSets, DaemonSets.
> * `networking.k8s.io/v1`: Ingress, NetworkPolicy.
> * `discovery.k8s.io/v1`: EndpointSlice, the list of addresses behind a Service. It replaces the older kind `Endpoints`, which is marked as deprecated since Kubernetes 1.33 but still works.
> * `gateway.networking.k8s.io/v1`: Gateway API, if somebody installed it.
> * Groups from CRDs, such as `argoproj.io/v1alpha1` (ArgoCD) or `apisix.apache.org/v2` (the gateway APISIX).
>
> Most objects live in a namespace. Some belong to the whole cluster: Nodes, Namespaces, PersistentVolumes, StorageClasses, ClusterRoles and CRDs. For them, `-n` has no effect.

---

## 4. Decision Tree

```text
What do you want to know?
│
├── Which cluster am I talking to? ............. k config view --minify
│
├── What is running?
│   ├── Everything ............................. k get po -A
│   ├── Also the server and the IP address ..... k get po -A -o wide
│   ├── Only programs with one label ........... k get po -n NS -l app=web
│   └── Watch it change ........................ k get po -n NS -w
│
├── Why does a Pod not work? ................... k describe po NAME -n NS
├── What happened in this namespace? ........... k get events -n NS --sort-by=.lastTimestamp
├── Does a Service find ready Pods? ............ k describe svc NAME -n NS
├── Who owns this Pod? ......................... k describe po NAME -n NS | grep 'Controlled By'
├── Who uses the most memory? .................. k top po -A --sort-by=memory
│
├── Which kinds of objects exist here? ......... k api-resources
├── What does this YAML field mean? ............ k explain deploy.spec.strategy
└── Am I allowed to do this? ................... k auth can-i delete pods -n NS
```

`NS` stands for a namespace. For most problems, two commands are enough: `get` to find the sick Pod, and `describe` to learn the reason.

---

## 5. Tradeoffs

| Command | Strong at | Weak at |
| :--- | :--- | :--- |
| `k get` | A fast overview of many objects | It does not say why |
| `k get -o wide` | Which server, which IP address | Long lines |
| `k describe` | Reasons and events, easy to read | One object at a time; not every field |
| `k get -o yaml` | Every field, exactly as stored | Long and hard to read |
| `k explain` | The meaning of a field | It knows nothing about *your* objects |
| `k top` | Use of CPU and memory *now* | No history; needs an extra program in the cluster |

---

## 6. Commands, Step by Step

### 6.1 Build a small, broken cluster

**Step 1.** Create a practice cluster. This takes a minute or two.

```bash
kind create cluster --name look
```

**What you should see**: at the end, `Set kubectl context to "kind-look"`.

If `kind` says that the cluster already exists, you made it earlier. Use it. If you choose another name for the cluster, your context is `kind-<your name>`.

**Step 2.** Make a new folder, and go in.

```bash
mkdir -p ~/look-lab
```

```bash
cd ~/look-lab
```

Save the following text there as `look.yaml`. You know all of these parts from earlier lessons. Section 7.1 explains what is wrong with three of them. Do not look yet!

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: shop
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
        team: sales
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: shop
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sleepy
  namespace: shop
spec:
  replicas: 1
  selector:
    matchLabels:
      app: sleepy
  template:
    metadata:
      labels:
        app: sleepy
        team: payment
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          readinessProbe:
            httpGet:
              path: /ready
              port: 80
---
apiVersion: v1
kind: Service
metadata:
  name: sleepy
  namespace: shop
spec:
  selector:
    app: sleepy
  ports:
    - port: 80
      targetPort: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hungry
  namespace: shop
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hungry
  template:
    metadata:
      labels:
        app: hungry
        team: payment
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          resources:
            requests:
              memory: 900Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: typo
  namespace: shop
  labels:
    app: typo
spec:
  containers:
    - name: nginx
      image: nginx:1.27-alpien
```

**Step 3.** Send it to the cluster.

```bash
cd ~/look-lab
```

```bash
k apply -f look.yaml
```

**What you should see**: seven lines that end with `created`. If you run the command a second time, the lines end with `unchanged`. That is fine. Now wait a minute, because the cluster has to download the images.

### 6.2 Where am I?

Make this your first habit, every day, in every terminal.

**Step 4.**

```bash
k config current-context
```

```bash
k config view --minify | grep server
```

**What you should see**:

```text
kind-look
    server: https://127.0.0.1:40217
```

(Your number is different.) `127.0.0.1` is your own laptop. So you are safe. `--minify` means "show only the open bookmark".

**Step 5.** See all bookmarks.

```bash
k config get-contexts
```

**What you should see**: a table. The star `*` marks the current one.

### 6.3 What is running?

**Step 6.** Show all Pods in all namespaces. `-A` means "all rooms".

```bash
k get po -A
```

**What you should see**: some Pods of Kubernetes itself in `kube-system`, and your own in `shop`.

**Step 7.** Look only into your room.

```bash
k get po -n shop
```

**What you should see** (the endings of the names are different for you):

```text
NAME                      READY   STATUS             RESTARTS   AGE
hungry-7f9c5d6b8-q2wzx    0/1     Pending            0          70s
sleepy-5b8d7c9f4-7kd2m    0/1     Running            0          70s
typo                      0/1     ImagePullBackOff   0          70s
web-6d5f9c7b8-abcde       1/1     Running            0          70s
web-6d5f9c7b8-fghij       1/1     Running            0          70s
```

**How to read it**:

* `READY 1/1`: one of one container is ready. This is what you want to see.
* `READY 0/1`: not ready. Something is wrong, or it needs more time.
* `STATUS`: a short summary. Be careful: `Running` alone does not mean "healthy" (Lesson 0016).
* `RESTARTS`: how often a container was started again. A growing number is a warning.

The status of `typo` can change between `ErrImagePull` and `ImagePullBackOff`. Both mean the same problem.

If you see `ContainerCreating`, the image is still being downloaded. Wait a little, and ask again.

Three patients. Let us visit them.

### 6.4 Why does it not work?

**Step 8.** The first patient is `hungry`. Use the name from *your* list.

```bash
k describe po hungry-7f9c5d6b8-q2wzx -n shop
```

**What you should see**: a long page. Do not read it all. **Scroll to the end, to `Events:`.**

```text
Events:
  Type     Reason            Age   From               Message
  ----     ------            ----  ----               -------
  Warning  FailedScheduling  2m    default-scheduler  0/1 nodes are available: 1 Insufficient memory. ...
```

**How to read it**: Kubernetes looked for a server and found none. `Insufficient memory` means "not enough memory". This Pod asks for 900 GiB. Nobody has that much.

`Pending` always means: this Pod has no place yet, or its container could not start yet.

**Step 9.** The second patient is `typo`. This time, show only the events. `-A 15` means "and 15 lines after it".

```bash
k describe po typo -n shop | grep -A 15 Events:
```

**What you should see**: `Failed to pull image "nginx:1.27-alpien"`, and a little later `ImagePullBackOff`. The name of the image has a typing mistake. `BackOff` means that Kubernetes waits longer and longer before it tries again.

**Step 10.** The third patient is the most interesting. `sleepy` says `Running`, but `0/1`.

```bash
k describe po -n shop -l app=sleepy | grep -A 15 Events:
```

**What you should see**:

```text
  Warning  Unhealthy  3s (x12 over 2m)  kubelet  Readiness probe failed: HTTP probe failed with statuscode: 404
```

The program runs. But Kubernetes asks it again and again "are you ready?" at the address `/ready`. This page does not exist, so the answer is 404. For Kubernetes, that means "no".

`x12 over 2m` means "this happened 12 times in two minutes".

You have just found three different faults with one method: **`get`, then `describe`, then read the events.** This method solves a large part of all everyday problems.

**Step 11.** Look at all events of the room at once, the newest at the bottom.

```bash
k get events -n shop --sort-by=.lastTimestamp
```

### 6.5 Labels: find things by their name tag

**Step 12.** Show the labels.

```bash
k get po -n shop --show-labels
```

**What you should see**: an extra column, for example `app=web,pod-template-hash=6d5f9c7b8,team=sales`.

**Step 13.** Ask for one label, and then for one of several values.

```bash
k get po -n shop -l app=web
```

```bash
k get po -n shop -l 'app in (web,sleepy)'
```

**What you should see**: first only the two `web` Pods, then three Pods.

This is more exact than `grep`. `grep web` would also find a Pod with the name `webhook`.

**Step 14.** Make a column out of a label. The capital `-L` does this.

```bash
k get po -n shop -L team
```

**What you should see**: a new column `TEAM` with `sales` and `payment`. For `typo`, it is empty.

**Step 15.** A surprise: ask for all Pods that do *not* belong to `sales`.

```bash
k get po -n shop -l 'team!=sales'
```

**What you should see**: `hungry`, `sleepy`, *and* `typo`. `typo` has no label `team` at all. For Kubernetes, "no label" also counts as "not sales".

You can also ask only whether the label *exists*. `-l team` finds all Pods that have a label `team`, whatever its value is. `-l '!team'` finds all Pods without it. The quotes are important, because the shell uses `!` for itself. A comma means "and": `-l 'app=web,!canary'`.

**Step 16.** You can also ask for some fixed fields of the object, instead of labels.

```bash
k get po -A --field-selector status.phase!=Running
```

**What you should see**: `hungry` and `typo`. But where is `sleepy`? Its phase *is* `Running`, although it is not ready. Remember this trap.

### 6.6 Does the Service find its Pods?

**Step 17.** Compare the two Services.

```bash
k describe svc web -n shop | grep -E 'Selector|Endpoints'
```

```bash
k describe svc sleepy -n shop | grep -E 'Selector|Endpoints'
```

**What you should see**: `web` has two addresses after `Endpoints:`. `sleepy` has none.

This connects everything. The Pod `sleepy` is not ready. So the Service has nobody to send visitors to. A customer would see an error 503, although the Pod says `Running`.

> There is also `k get endpointslices -n shop`. This list can show addresses of Pods that are *not* ready. So for the question "is anybody ready?", use `describe svc`.

### 6.7 Who owns this?

**Step 18.**

```bash
k describe po -n shop | grep -E '^Name:|Controlled By'
```

**What you should see**: `Controlled By: ReplicaSet/web-6d5f9c7b8` for the `web` Pods. After `Name: typo`, this line is missing. `typo` is a *bare Pod*. If somebody deletes it, nobody makes a new one.

**Step 19.** Go one level up.

```bash
k describe rs -n shop -l app=web | grep 'Controlled By'
```

**What you should see**: `Deployment/web`. So the chain is Deployment, ReplicaSet, Pod.

### 6.8 The exact truth

**Step 20.** Which image does `web` use? `-o yaml` prints the full record.

```bash
k get deploy web -n shop -o yaml | grep image:
```

**What you should see**: `- image: nginx:1.27-alpine`.

**Step 21.** There is a command that sounds as if it showed everything:

```bash
k get all -n shop
```

**What you should see**: Pods, Services, Deployments and ReplicaSets. But "all" is not true. ConfigMaps, Secrets, volumes, Ingresses, network policies and all CRDs are missing. Ask for them by name, for example `k get cm -n shop`.

Three small entries in this record help you to understand it. You find them under `metadata`:

* `resourceVersion` changes with *every* change of the object, also when Kubernetes only updates the status.
* `generation` grows only when somebody changes the *wish*, the part called `spec`. So a growing `generation` means "somebody wanted something else".
* `finalizers` is a list that most objects do not have. Each entry means: "do not remove this record before this cleanup is done". If an object stays in `Terminating` for a long time, look here first.

### 6.9 The built-in handbook

**Step 22.** What does `strategy` mean in a Deployment?

```bash
k explain deploy.spec.strategy
```

**What you should see**: the kind, a short description, and the fields `rollingUpdate` and `type` with their allowed values.

**Step 23.** Show the whole tree of fields below one point.

```bash
k explain deploy.spec.template.spec.containers.readinessProbe --recursive
```

**What you should see**: a list of field names, moved to the right like in a YAML file. This helps you to get the indentation right. The text comes from the API server, so you need a running cluster but no internet.

**Step 24.** Which kinds of objects does this cluster know?

```bash
k api-resources
```

**What you should see**: a long table with the full name, the short name, the version, and whether it lives in a namespace. If a company adds a CRD, it appears here too.

And if you forget how a *command* works, ask the command: `k get --help`. It shows examples first, then all options. This works for every command, also without a cluster.

### 6.10 Am I allowed to do this?

**Step 25.** Ask before you act. Nothing is changed.

```bash
k auth can-i delete pods -n shop
```

**What you should see**: `yes`. In your own cluster, you are the boss.

**Step 26.** Ask the same for somebody else. `--as` means "pretend that I am …". Here it is the default service account, the identity that programs in this namespace use (Lesson 0011).

```bash
k auth can-i get secrets -n shop --as=system:serviceaccount:shop:default
```

**What you should see**: `no`. That is good. A normal program should not read the secrets of others.

### 6.11 How much do they use?

**Step 27.**

```bash
k top no
```

**What you should see** in a fresh kind cluster: `error: Metrics API not available`. This is not your fault. `top` needs the Metrics Server, an extra program (Lesson 0012). In a company cluster, it usually exists. Then you see something like this:

```text
NAME       CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
worker-1   410m         10%      5120Mi          64%
```

`410m` means 410 thousandths of a CPU core. To sort Pods, use `k top po -A --sort-by=memory`. It shows only this moment. For a longer period, use a monitoring system such as Prometheus (Lesson 0014).

### 6.12 Clean up (later)

**Keep the cluster for now.** The exercises in Sections 10 and 12 use it. After them, delete it with:

```bash
kind delete cluster --name look
```

---

### 6.13 Read along: a normal morning at Paloma

> **You may skip this section on the first read.** Continue with Section 7.

Paloma is the example company of this book. Its production cluster has six servers, `knode-01` to `knode-06`. You cannot run these commands, but you know all of them now.

**1. Choose the cluster, and check it.**

```bash
export KUBECONFIG=~/.kube/config2
k config view --minify | grep server
```

The answer is `server: https://192.0.2.215:6443`. This is production. The rule of the team: **one terminal window for one cluster.**

**2. Look into another cluster for one moment**, without changing this terminal:

```bash
k --kubeconfig ~/.kube/config3 get po -n mart-app
```

**3. Search for sick Pods.**

```bash
k get po -A | grep -E '0/|Crash|Pending|Error'
```

**4. What runs on the server `knode-02`?**

```bash
k get po -A -o wide --field-selector spec.nodeName=knode-02
```

**5. Is this server healthy? How much of it is reserved?**

```bash
k describe no knode-02 | grep -A 6 Conditions:
k describe no knode-02 | grep -A 10 'Allocated resources'
```

`DiskPressure` or `MemoryPressure` should be `False`. `Ready` should be `True`.

**6. Which database Pod is the leader?** The database operator writes this into a label:

```bash
k get po -n mart-app -l cnpg.io/cluster=store-pg -L cnpg.io/instanceRole
```

A new column shows `primary` or `replica`.

**7. Events of one object only, or only warnings.**

```bash
k get events -n minio --field-selector involvedObject.name=<pod-name>
k get events -A --field-selector type=Warning
```

**8. Change a bookmark.** This changes the kubeconfig file, not the cluster:

```bash
k config use-context <context-name>
k config set-context --current --namespace=mart-app
```

The second line sets a default namespace. It saves typing. But it also hides where you are, so many teams do not do it for production.

**9. Look at CRDs, API versions and the health of the control plane.**

```bash
k api-resources | grep -i cilium
k api-resources --namespaced=false
k api-versions | grep -i gateway
k get crd | grep argoproj
k explain apisixroute.spec.http
k get --raw '/readyz?verbose'
k version
```

`/readyz?verbose` prints one line for each internal check. `[+]` means "ok", `[-]` means "failed". It replaces the old command `k get cs`.

### 🔎 Going deeper (optional, skip on first read): the most useful switches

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
| `--sort-by=.<path>` | Sort rows by a JSONPath field (braces are not needed) | `--sort-by=.lastTimestamp` on events |
| `--no-headers` | Omit the table header row | Clean line counts with `\| wc -l` |
| `--context <name>` | Temporarily override `current-context` for one command | Quick check on another context in the same kubeconfig |
| `--kubeconfig <file>` | Temporarily use a different kubeconfig file for one command | Safe one-off check of `mart-lab` from a prod terminal |

**Common resource shortnames**: `po` (pods), `deploy` (deployments), `rs` (replicasets), `sts` (statefulsets), `ds` (daemonsets), `svc` (services), `ep` (endpoints), `no` (nodes), `ns` (namespaces), `cm` (configmaps), `secret`, `pvc`, `pv`, `sc` (storageclasses), `ing` (ingresses), `netpol` (networkpolicies), `cj` (cronjobs), `crd`, `app` (ArgoCD applications).

---

### 🔎 Going deeper (optional, skip on first read): build your own table

### Advanced (optional) — `custom-columns`, `jsonpath`, `go-template`, and `jq`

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

## 7. Config and Output, Line by Line

### 7.1 What was wrong in `look.yaml`?

| Program | The lines | What happened |
| :--- | :--- | :--- |
| `web` | `replicas: 2`, label `app: web` | Nothing is wrong. This is the healthy one. |
| `sleepy` | `readinessProbe` with `path: /ready` | nginx has no page `/ready`. So it is never "ready". With `path: /`, it works. |
| `hungry` | `requests: memory: 900Gi` | `requests` reserves memory. No server has so much. |
| `typo` | `image: nginx:1.27-alpien` | The tag does not exist. It should be `alpine`. |

Look also at the Service `web`:

* `selector: app: web`: find all Pods with this label. It must match the labels in the Pod template.
* `port: 80`: the door of the Service.
* `targetPort: 80`: the door of the container.

### 7.2 One line of `k get po -A -o wide`

```text
NAMESPACE  NAME                           READY  STATUS   RESTARTS     AGE  IP           NODE
mart-app   mart-banking-7cdb77b766-xgv4c  0/1    Running  6 (22s ago)  14m  198.51.100.144  knode-03
```

Read it from left to right:

* `mart-app`: the namespace.
* `mart-banking`: the name of the Deployment.
* `7cdb77b766`: made from the Pod template. When you change the template, this part changes. It belongs to the ReplicaSet.
* `xgv4c`: five random characters, so that every Pod has its own name.
* `0/1`: the container is not ready.
* `6 (22s ago)`: started again six times, the last time 22 seconds ago. Something is really wrong here.
* `14m`: the Pod exists since 14 minutes.
* `198.51.100.144`: the address of the Pod. A new Pod gets a new address. A restart of the container does not change it.
* `knode-03`: the server.

### 7.3 The events of this Pod

```text
Type     Reason     Age                 From               Message
Normal   Scheduled  14m                 default-scheduler  Successfully assigned mart-app/mart-banking-... to knode-03
Normal   Pulled     13m (x7 over 14m)   kubelet            Container image "..." already present on machine
Warning  Unhealthy  22s (x40 over 13m)  kubelet            Readiness probe failed: HTTP probe failed with statuscode: 503
Warning  BackOff    10s (x25 over 12m)  kubelet            Back-off restarting failed container mart-banking
```

* `Scheduled`: a server was found.
* `Pulled`: the image is there.
* `Unhealthy`: the program says "I am not ready" (503).
* `BackOff`: it stops again and again. The reason is probably in its log. Lesson 0019 shows how to read it.

### 🔎 Going deeper (optional, skip on first read): reference for six important fields

These blocks are a dictionary, not a text. They explain fields that you see in `-o yaml`.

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
MEANING: A sequence number that the API Server raises when `.spec` (desired state) changes. Changes of `.status` do not count. (For a Deployment, a changed annotation counts too.)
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

## 8. What Can You Change?

| What | How | What to know |
| :--- | :--- | :--- |
| The short name `k` | `alias k=kubectl` in `~/.bashrc` | Saves a lot of typing. |
| Completion with the Tab key | Two lines in `~/.bashrc`: `source <(kubectl completion bash)` and `complete -o default -F __start_kubectl k` | You type `k describe po we` and press Tab. The rest of the name appears. This is a real joy. |
| Cluster for one terminal | `export KUBECONFIG=<file>` | One window, one cluster. Some people give the production window a red background. |
| Default namespace | `k config set-context --current --namespace=shop` | Practical for practice. Risky for production. |
| Rights of the kubeconfig file | `chmod 600 ~/.kube/config` | Only you can read it. |
| Extra tools `kubectx` and `kubens` | Install them on your laptop | They switch contexts and namespaces quickly. You do not need them. |

---

## 9. Troubleshooting

### Story 1: "It says NotFound, but the Pod exists!"

**What you see.** `k describe po web-6d5f9c7b8-abcde` says `Error from server (NotFound)`. You saw this Pod one minute ago.

**What is happening.** You looked into the wrong room. Without `-n`, `kubectl` looks in the namespace `default`. Or the Pod was replaced, and the new one has another name.

**How to find it.** `k get po -A | grep web`

**The fix.** Add `-n shop`, and copy the fresh name. Or use a label: `k describe po -n shop -l app=web`.

### Story 2: A Pod is `Pending` forever

**What you see.** `0/1 Pending`, for many minutes.

**How to find it.** Read the events. The message after `FailedScheduling` names the reason:

* `Insufficient memory` or `Insufficient cpu`: the Pod reserves more than is free.
* `had untolerated taint`: the server has a "do not enter" sign for normal Pods (Lesson 0012).
* `unbound immediate PersistentVolumeClaims`: the storage is not ready (Lesson 0008).
* `volume node affinity conflict`: the data is on another server, and it cannot move.

**The fix.** Change the reservation, the rules or the storage in the YAML file, not in the running Pod.

**How to avoid it.** Reserve what the program really needs. Lesson 0012 explains how to find this number.

### Story 3: "Half of our programs have disappeared!"

**What you see.** You expect 80 Pods and see 12. Your heart beats faster.

**What is happening.** In most cases, nothing disappeared. You are in another cluster.

**How to find it.**

```bash
k config view --minify | grep server
```

```bash
k get no
```

Do you know this address and these servers?

**The fix.** Set the right `KUBECONFIG`, and look again. And breathe.

**How to avoid it.** Check the address first in every new terminal.

### If you see this, look there

| What you see | What it means, and what to do |
| :--- | :--- |
| `0/1 Running` | It started but is not ready. Read the events (`Unhealthy`). |
| `CrashLoopBackOff` | It stops again and again. Read its last log (Lesson 0019). |
| `ImagePullBackOff`, `ErrImagePull` | The image cannot be loaded: wrong name, no permission, or the registry does not answer. |
| `Pending` | No place, or no storage. Read the events. |
| `OOMKilled` | It used more memory than allowed. |
| `Evicted` | The server had too little disk or memory and sent the Pod away. Look at the node. |
| `Endpoints` is empty | The labels do not match, or no Pod is ready. |
| `The connection to the server … was refused` | Wrong kubeconfig, no VPN, or the API server is down. |
| `Unauthorized`, `You must be logged in` | Your identity card has expired. |
| `Forbidden` | They know you, but you may not do this (Lesson 0011). |
| `the server doesn't have a resource type "app"` | This cluster does not have this CRD. Perhaps it is the wrong cluster. |

---

## 9a. AI → Human Translator

These long commands come from AI assistants. Read them slowly, and see how a person reaches the same goal. The names belong to the example company.

Some signs that you will meet: `;` starts the next command. `timeout 20` stops a command after 20 seconds. `tr ',' '\n'` turns every comma into a new line. `jsonpath` is a small language that picks single values out of an object.

### 9a.1 Node Overview with Taints and Labels
**AI command (for reading, not typing):**
```bash
export KUBECONFIG=~/.kube/config2; timeout 20 kubectl get nodes -o wide 2>&1; echo ---; timeout 20 kubectl get nodes -o custom-columns='NAME:.metadata.name,TAINTS:.spec.taints[*].key,EFFECT:.spec.taints[*].effect' 2>&1; echo ---; timeout 20 kubectl get nodes --show-labels 2>&1 | tr ',' '\n' | grep -vE 'beta.kubernetes|kubernetes.io/(arch|os)=' | head -80
```
**What each piece does:**

1. Set prod kubeconfig (`;`).
2. `get nodes -o wide` with 20s timeout (`;`).
3. Custom columns table of node taints (`;`).
4. Dump all labels, replace `,` with newlines via `tr`, strip noisy arch/OS labels, slice 80 lines.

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
**What each piece does:**

1. Get all Pods across all namespaces.
2. Nested `jsonpath` loop over every Pod, every regular container, and every initContainer printing `.image`.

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
**What each piece does:**

1. Sorted events filtered for 2 consumers, trimmed to 4 lines and 230 columns.
2. ReplicaSets filtered by name, then `awk '$2>0'` hides scaled-down old revisions (`DESIRED = 0`).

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
**What each piece does:**

1. Dump `cilium-config` `.data` as single-line JSON via `jsonpath`.
2. Split commas with `tr`.
3. Grep 6 settings.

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

## 10. Callouts

### ⚠️ Exam Alert (CKA, CKAD)

* The exam uses several clusters. Every task tells you which one. Perfect work in the wrong cluster gives no points.
* `k get all` does not show ConfigMaps, Secrets, PVCs, Ingresses, network policies or CRDs.
* `k explain --recursive` and `k api-resources` are allowed in the exam. Use them instead of guessing.
* `--sort-by` takes a path that begins with a dot: `--sort-by=.metadata.creationTimestamp`.

### 🧠 Retrieval Practice

1. In which three places does `kubectl` look for a kubeconfig, and in which order?
2. A Pod is `0/1 Running`. Which command tells you why?
3. How can you test what a service account may do, without using it?

### ⚡ Common Mistake

* Forgetting `-n`, and believing that the Pod is gone.
* Using a Pod name from yesterday. After an update, Pods have new names.
* Working in a terminal that still points to production.

### 📋 Key Concept

**`get` tells you what. `describe` tells you why. `explain` tells you how it is built.**

### 💡 Pro Tip

Open a second terminal with `k get po -n shop -w`. The `-w` means "watch". While you change something in the first terminal, you see every step live in the second. Press `Ctrl+C` to stop.

### 🔬 Hands-On Exercise

Use the cluster `look`. Repair your patients in the file `look.yaml`:

1. In `sleepy`, change `path: /ready` to `path: /`.
2. In `hungry`, change `900Gi` to `32Mi`.
3. In `typo`, change `alpien` to `alpine`.
4. Run `k apply -f look.yaml`, and watch with `k get po -n shop -w`.
5. Check the Service: `k describe svc sleepy -n shop | grep Endpoints`

**What you should see**: after a short time, every Pod is `1/1 Running`, and the Service `sleepy` has an address. You are a cluster doctor now.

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

## 12. Exercises

### A. Knowledge check

1. What is the difference between `metadata.generation` and `metadata.resourceVersion`?
2. Why does `k get all` not show your ConfigMaps?
3. Your kubeconfig has the rights `644`. Why is that dangerous? What is better?

### B. Predict before you run

1. Your Pods have the label `app=mart-banking`, but no label `env`. Does `k get po -l 'app=mart-banking,env!=sandbox'` show them?
2. A Pod is `0/1 Running`. Does `k get po -A --field-selector status.phase=Running` show it?

### C. Read this YAML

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

1. Somebody deletes this Pod. What does the `finalizers` entry do? What does the owner do?
2. How do you find the Deployment behind it?

### D. Troubleshooting

Customers see error 503 for all addresses that begin with `/banking`. `k describe svc mart-banking -n mart-app` shows no endpoints. `k get po -n mart-app | grep banking` shows `0/1 Running`.

* Hint 1: when does a Pod become an endpoint of a Service?
* Hint 2: which command shows the reason?

### E. Challenge

Use your cluster `look`, only commands that read, and at most one pipe each.

1. Which address does your terminal talk to?
2. Which fields can you use below `service.spec.ports`?
3. May the default service account of the namespace `shop` create Deployments there?

### F. Can you do this now?

* [ ] I check the cluster address before I work.
* [ ] I can look into another cluster with `--kubeconfig`.
* [ ] I can find a sick Pod and read its events.
* [ ] I can use labels and field selectors, and I know the `0/1 Running` trap.
* [ ] I can look up a field with `k explain`.
* [ ] I can follow the chain Pod, ReplicaSet, Deployment.

### Quiz

**Question 1.** `k describe po mart-banking-7cdb77b766-xgv4c` says `NotFound`. But `k get po -A | grep banking` shows exactly this Pod. What is the most likely reason?
* A) The Pod was deleted between the two commands.
* B) `describe` looked in the namespace `default`.
* C) `describe` does not work with Pods.
* D) You have no permission.

**Question 2.** A Service has no endpoints. Its Pod is `0/1 Running`. What do you run next?
* A) `k get svc -A`
* B) `k describe po <pod> -n mart-app | grep -A 15 Events:`
* C) `k rollout restart deploy/apisix -n apisix`
* D) `k top no`

**Question 3.** Your terminal points to production. You want to look at the Pods in the lab, only once. What is the safest way?
* A) `k config use-context <lab>`
* B) `k --kubeconfig ~/.kube/config3 get po -A`
* C) `export KUBECONFIG=~/.kube/config3` in the same terminal
* D) Add the lab cluster to the production file

---

### Answer Key

**A1.** `resourceVersion` changes with every change of the object, also when only its status changes. `generation` grows only when the *wish* changes, the part called `spec`. (For Pods, `generation` was not used in older versions of Kubernetes.)

**A2.** "All" is only a fixed list of common kinds. ConfigMaps, Secrets, PVCs, Ingresses, network policies and CRDs are not on it.

**A3.** With `644`, every user and every program on this computer can read your key and act as you. Use `chmod 600`.

**B1.** Yes. `!=` also finds objects that do not have this label at all.

**B2.** Yes. The phase is `Running`, although the Pod is not ready.

**C1.** The Pod gets the state `Terminating`. Its record stays until somebody removes the entry `example.com/cleanup` from the list, after the cleanup is done. The ReplicaSet does not wait for this. It no longer counts a Pod that is being deleted, so it creates a new one at once.

**C2.** Look at the owner of the ReplicaSet: `k describe rs mart-banking-7cdb77b766 -n mart-app | grep 'Controlled By'`. The answer is `Deployment/mart-banking`.

**D.** A Service sends visitors only to Pods that are ready. This Pod fails its readiness probe. `k describe po <pod> -n mart-app | grep -A 15 Events:` shows the message `Readiness probe failed`, with the reason.

**E.**
1. `k config view --minify | grep server`
2. `k explain service.spec.ports`
3. `k auth can-i create deployments -n shop --as=system:serviceaccount:shop:default`. The answer is `no`.

**Quiz 1: B.** `-A` looks into all rooms. Without `-n`, `describe` looks only into the default room.
* *Why not A?* It is possible, but much less likely.
* *Why not C?* This is one of its main uses.
* *Why not D?* Then you would read `Forbidden`.

**Quiz 2: B.** The Pod runs but is not ready. Its events tell you why.
* *Why not A?* You already know that the Service exists.
* *Why not C?* The gateway is right to say 503. Nobody behind it is ready.
* *Why not D?* Nothing points to a lack of CPU or memory yet.

**Quiz 3: B.** The switch works for one command. Your terminal does not change.
* *Why not A?* It changes the file, and you may forget to change it back. And the production file may not even contain the lab.
* *Why not C?* Later, you may forget that this window has changed its cluster.
* *Why not D?* You would mix two worlds in one file, for one short look.

---

## Where to go next

**Lesson 0019** goes one step further. You read the logs of a crashed program, step inside a container, and make changes safely.

## Further reading

* Brendan Burns, Joe Beda, Kelsey Hightower, *Kubernetes: Up and Running* (2nd ed.), Chapter 4, "Common kubectl Commands", and Chapter 6, "Labels and Annotations".
* In your terminal: `k get --help`. The examples at the top are very good.
