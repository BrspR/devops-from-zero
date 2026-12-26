# Lesson 0004: Your First Kubernetes App

---

## Before you start

**After this lesson you will be able to:**

* Explain what Kubernetes does, and when you do not need it.
* Start a small Kubernetes cluster on your own laptop, and delete it again.
* Run an app as a Pod, then as a Deployment, and say why the second is better.
* Give the app one steady address with a Service, and open it in your browser.
* Run more copies, ship a new version without a gap, and roll back a bad one.
* Break things on purpose, and find the cause with three commands.

**Lessons to read first:** Lesson 0002 for YAML and ports. Lesson 0003 for images and containers.

**What you need:** Docker, about 4 GB of free memory, and the images `shop-api:1.0` and `shop-api:2.0` from Lesson 0003.
Section 6.1 installs two small tools.

If these images are missing, go to the folder `~/devops-lab/0003` and build them again (Lesson 0003, Sections 6.3 and 6.5).

You cannot damage anything here. The whole cluster lives in one container on your laptop. If all goes wrong, you delete it, and
make a new one with one command.

**How to split it:**

* **First sitting:** Sections 1 and 2, then 3.1 and 3.2, then 6.1 and 6.2.
* **Second sitting:** 3.3 and 3.4, then 6.3. After that 3.5, and then 6.4.
* **Third sitting:** 3.6, then 6.5 to 6.8, and Section 7.
* **Fourth sitting:** Sections 9, 10 and 12, and at the very end the cleaning in 6.9.
* Sections 4 and 5 are for looking things up. Skip the 🔎 block on the first read.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Kubernetes (K8s)** | A system that runs containers on a group of computers and keeps them running |
| **Cluster** | A group of computers that work as one |
| **Node** | One computer in the cluster |
| **Control plane** | The part of the cluster that decides and remembers |
| **kubectl** | The command that talks to Kubernetes. Many people say "kube control" or "kube cuttle" |
| **kind** | "Kubernetes in Docker": a practice cluster on your laptop |
| **Pod** | The smallest thing that Kubernetes runs. A wrapper around one or more containers |
| **Deployment** | An order: "always keep this many Pods of this version" |
| **ReplicaSet** | The helper of a Deployment that counts the Pods |
| **Replica** | One of several equal copies |
| **Label** | A small tag on an object, such as `app: shop-api` |
| **Selector** | A search for labels: "all objects with `app: shop-api`" |
| **Service** | One steady name and address in front of changing Pods |
| **Namespace** | A labelled area in the cluster, like a folder |
| **Manifest** | A YAML file that describes what you want from Kubernetes |
| **Rolling update** | Replacing old copies by new ones, a few at a time |

---

## 1. What Is It?

### The problem, in daily life

In Lesson 0003 you were the manager of a few containers. You started them, watched them and replaced them. That works for three
containers.

Now imagine a restaurant with 200 tables. You cannot serve them alone. You hire a head waiter. You do not tell the head waiter
each step. You say: "There must always be ten waiters in the room." If one goes home ill, the head waiter calls another. You do not
even need to know.

**Kubernetes** is that head waiter for containers. You say what you want. It arranges it, watches it, and repairs it, all day and
all night.

The name is an old Greek word for the person who steers a ship. The short form is **K8s**: K, then eight letters, then s.

### Say what you want, not how

This is the most important idea of the lesson.

* With Docker you gave **orders**: "Start this container. Stop that one."
* With Kubernetes you write a **wish**: "I want three copies of `shop-api`, version 1.0."

Kubernetes writes your wish down. This is the **desired state**. Then it looks at what really runs. This is the **actual state**. If
they differ, it acts. Then it looks again, forever.

It works like the heating at home. You set 21 degrees. You do not switch the heater on and off yourself. A thermostat compares the
wish with the room, and acts on the difference.

```mermaid
flowchart LR
    A["You write a wish: 3 copies"] --> B["Kubernetes remembers it"]
    B --> C["Compare wish and reality"]
    C -->|"equal"| C
    C -->|"only 2 are running"| D["Start 1 more"]
    D --> C
```

**In words:** your wish is stored. Kubernetes compares it with reality again and again. If all is equal, it only keeps looking. If a
copy is missing, it starts one, and looks again. People call this circle the **reconciliation loop**. To reconcile means to bring two
things into agreement.

---

## 2. Why Do We Use It?

### Life without it

Paloma's payment service, `mart-banking`, runs in one container on one server.

* The program crashes at 03:00. A person must wake up.
* The server breaks. A person must move everything to another one.
* On a busy day, one copy is not enough. A person starts more, and changes the settings of the front door.
* For each new version, there is a gap between "old one stopped" and "new one ready".

### Life with it

* A crashed container is started again.
* If a node dies, its Pods are created on other nodes.
* More copies need one changed number.
* A new version comes in step by step. Customers do not see a gap.

None of this is magic. A person could do every step. Kubernetes does it at 03:00, in seconds, without a bad mood.

### Why do these ideas work so well?

**Speed is only good if the shop stays open.** Everybody can change a program ten times a day if it may be down each time. The real question is: how many changes can you make *while customers keep buying*? Three ideas make this possible:

* **Replace, do not repair.** Each version is a new, complete image. Nobody changes a running copy by hand. So you always know what is inside, and how it was made. And the old image still exists, so the way back is short.
* **Write the wish, not the steps.** A file that says "three copies" can be read, reviewed and tested before anything happens. You can put two versions side by side, and see the one line that changed. A list of commands tells you how to get from A to B. It rarely tells you how to get back.
* **Repair without end.** The wish is checked all the time, and not only on the first day. This works in both directions. If a fourth copy appears by mistake, Kubernetes removes it.

There is a quiet gain, too. The hours that nobody spends on repairs can go into the product.

**It also helps the teams.**

* A Service stands between the *copies* of a program and its callers. An **API**, a fixed way to ask a program for something, stands between the *teams*. Behind both, things can change without a meeting.
* All teams release, check and repair their programs in the same way. A person who knows one service can find their way in the next one.
* The Kubernetes API is a clear border between two jobs. The people of the *cluster* promise: "What you write here will run." They do not need to know the apps. The people of the *apps* do not need to know the machines. So a small team can look after the clusters of many others.

**You can move.** The same files work on your laptop, in a company cluster, and at most cloud providers. But there is a condition. If your program uses a special database that only one cloud sells, you are tied to this cloud again. Sometimes this is a fair price. Then decide it on purpose.

**You can grow.** The nodes are alike. A new machine joins the cluster, and gets work by itself. But Kubernetes cannot buy a machine for you. In your own building, this may take weeks. So look at the free space *before* the busy season (Lesson 0012).

### When should you avoid it?

Kubernetes solves the problems of *many* containers on *several* computers. It also brings its own work: updates, security, new
words, new ways to fail.

* One small app on one server is happy with Docker Compose.
* A small team without time for it may prefer a hosting service.
* Do not choose it only because job adverts mention it. Learning it on a laptop, as you do now, is a very good idea. Putting a small
  shop on it is a different decision.

---

## 3. How Does It Work?

### 3.1 The cluster

```
 You                     THE CLUSTER
  |          +---------------------------------------------+
  | kubectl  |  CONTROL PLANE          NODES               |
  +--------->|  (decides and           (do the work)       |
             |   remembers)                                |
             |  +-------------+   +--------+   +--------+  |
             |  | API server  |-->| node 1 |   | node 2 |  |
             |  | and helpers |   | Pod A  |   | Pod B  |  |
             |  +-------------+   +--------+   +--------+  |
             +---------------------------------------------+
```

**In words:** you type `kubectl`. It sends your wish to the **API server**, the reception desk of the cluster. An **API** is a fixed way
for programs to talk to each other. The control plane stores the wish, and picks a node for each Pod. The nodes run the containers.
You never talk to a node directly.

In your practice cluster, one node does both jobs. Lesson 0005 opens the control plane and shows each part.

A cluster can live in three places: on your laptop for practice, at a cloud provider that you pay, or on your own machines. The commands and files are the same. But one practice node hides some things. You cannot see how Pods move to another node when a machine dies. Lesson 0015 builds a small cluster with three nodes for this.

### 3.2 Pod: the smallest unit

Kubernetes does not run bare containers. It runs **Pods**. A Pod is a thin wrapper around one container, or sometimes a few that must
stay close together. (A pod is a group of whales, and the logo of Docker is a whale.)

* A Pod has its own IP address in the cluster.
* Containers in the same Pod share that address, and can talk through `localhost`.
* A Pod is **temporary**. When it is gone, it does not come back. A *new* Pod takes its place, with a new name and a new address.

Most Pods have exactly one container. Start with that.

👉 **Now try 6.1 and 6.2.** You make a cluster, and run your first Pod.

### 3.3 Deployment: the promise

You will rarely create a Pod by hand. If it disappears, nobody replaces it.

You create a **Deployment**. It says: "always keep three Pods like this one." It works through a helper, the **ReplicaSet**, which
counts Pods.

Why several copies at all? If one dies, the others still answer. If more customers come, they share the work. And a long calculation
can be cut into pieces, one for each copy.

```
Deployment  shop-api            "3 copies of version 1.0, please"
    |
    v
ReplicaSet  shop-api-6d9f...    counts: are there 3?
    |
    +--> Pod shop-api-6d9f...-abcde
    +--> Pod shop-api-6d9f...-fghij
    `--> Pod shop-api-6d9f...-klmno
```

**In words:** you talk to the Deployment at the top. The Deployment makes a ReplicaSet for this version. The ReplicaSet makes the Pods.
When you ship a new version, the Deployment makes a *second* ReplicaSet, and moves the Pods over slowly. Look at the names: each one
begins with the name of its parent.

### 3.4 Labels: how things find each other

How does the ReplicaSet know which Pods are its own? It does not keep a list of names. It looks for a **label**.

A label is a tag with a key and a value: `app: shop-api`. You can put labels on any object. A **selector** is the question: "who has
the label `app: shop-api`?"

Think of colours on suitcases at an airport. You do not know each suitcase. You say: "All with a red ribbon belong to us."

This is loose on purpose. Pods come and go, and the ribbon is enough.

Why not folders, as on a computer? A file can be in only *one* folder. But the same Pod belongs to the app `shop-api`, *and* to the team `sales`, *and* to the test environment. Next year the teams may be different. With labels, you give each Pod several ribbons, and ask for any mixture that you need today.

Labels also explain a very common mistake. If one letter of the label is wrong, nothing is found, and often there is no error message.

👉 **Now try 6.3.** You destroy a Pod, and see it replaced.

### 3.5 Service: one steady address

Pods change all the time, and so do their addresses. How can `mart-panel` find `mart-sales` tomorrow?

A **Service** gives a group of Pods one name and one address that stay. It uses a selector to find its Pods, and shares the requests
among them.

It is like the telephone number of a company. You call one number. Someone who is at work today answers. You do not need their private
number.

```
other Pods --> http://shop-api  -->  SERVICE  --+--> Pod 1
                (steady name)       (selector:  +--> Pod 2
                                    app=shop-api)`--> Pod 3
```

**In words:** another Pod calls the name `shop-api`. The Service receives the call, and gives it to one of the Pods that carry the right
label. If Pod 2 is replaced, the Service forgets the old address and learns the new one by itself.

There are several types of Service. Today we use the normal one, **ClusterIP**. It works only inside the cluster. To look at it from
your laptop, you use a tunnel called **port-forward**. Lesson 0009 explains the other types.

👉 **Now try 6.4.**

### 3.6 Ready or only running?

A program can be started, but not yet ready. A shop with the lights on may still be locked.

So Kubernetes asks each Pod a question, again and again: "Are you ready?" This is a **readiness probe**. Our app answers at
`/healthz`. Only Pods that say yes receive requests. This small question is what makes updates without a gap possible.

👉 **Now try 6.5 to 6.8.** You ship a good version, a broken one, and go back.

### 🔎 Going deeper (optional, skip on first read)

**What happens after `kubectl apply`?**

1. `kubectl` sends your YAML to the API server.
2. The API server checks who you are, and if the YAML is valid. Then it stores it in a database named etcd.
3. A **controller** for Deployments notices the new wish, and creates a ReplicaSet.
4. The controller for ReplicaSets notices that Pods are missing, and creates them. They have no node yet. Their status is `Pending`.
5. The **scheduler** picks a node for each Pod.
6. On that node, a helper called **kubelet** sees "this Pod is mine". It fetches the image and starts the container.
7. The kubelet asks the readiness question, and reports the answer.

No part gives an order to another part. Each one looks at the stored wishes and does its own small job. That is why the system
survives when one part is away for a minute. Lessons 0005 and 0007 follow this path in detail.

**Two kinds of commands.** `kubectl create deployment ...` is an order. It is quick for a test. `kubectl apply -f file.yaml` is a wish in a
file. The file can be stored in Git, reviewed and repeated. For real work, use files. A file also explains the app to a new colleague: its
port, its memory, its settings, without reading the program code.

---

## 4. Decision Tree

### Which object do I need?

```
What do you want to run?
|
+-- A web service or worker that must always run
|       --> Deployment
|
+-- A job that runs once and ends (send all invoices)
|       --> Job (Lesson 0007)
|
+-- A job every night at 02:00
|       --> CronJob (Lesson 0007)
|
+-- A database that needs its own disk and a fixed name
|       --> StatefulSet, or an operator (Lessons 0007 and 0015)
|
+-- One Pod for a five-minute test
        --> a bare Pod is fine
```

### Who must reach it?

```
Who calls the app?
|
+-- Nobody (it only works through a list)  --> no Service needed
+-- Other Pods in the cluster              --> Service, type ClusterIP
+-- Only me, for a test                    --> kubectl port-forward
+-- People on the internet                 --> Ingress or Gateway (Lesson 0010)
```

**In words:** start at the top, and take the first line that fits. An **Ingress** or **Gateway** is the front door for web requests from
outside.

---

## 5. Tradeoffs

| Choice | What you gain | What you pay |
| :--- | :--- | :--- |
| **Kubernetes** instead of Docker Compose | Repairs itself, uses several computers, updates without a gap | Much more to learn and to care for |
| **Deployment** instead of a bare Pod | Lost Pods are replaced. You can roll back | A few more lines of YAML |
| **More replicas** | One can fail and nobody notices | More memory and processor time |
| **One replica** | Cheap and simple | A short gap when its node fails |
| **Rolling update** | No gap | Old and new run at the same time for a while. Both must work with the same data |
| **Update with a stop** (`Recreate`) | Never two versions at once | Users wait during the change |
| **YAML files** instead of quick commands | Can be reviewed and repeated | Slower for a one-minute test |

The line about rolling updates is easy to overlook. For some seconds or minutes, both versions work with the same database. Lesson 0033
shows how to plan for that.

---

## 6. Commands and Hands-On

### 6.1 Install the tools and make a cluster

You need `kubectl` and `kind`.

* **macOS:** `brew install kubectl kind`
* **Linux and WSL:** each tool is one program. You download it, make it executable, and move it to a folder where the shell finds it.

On Linux and WSL, first find out which kind of processor you have:

```bash
uname -m
```

**What you should see:** `x86_64` on most computers. If you see `aarch64`, write `arm64` instead of `amd64` in the two addresses below.

Get `kubectl`:

```bash
curl -LO https://dl.k8s.io/release/v1.34.0/bin/linux/amd64/kubectl
```

```bash
chmod +x kubectl
```

```bash
sudo mv kubectl /usr/local/bin/
```

Get `kind`:

```bash
curl -Lo kind https://kind.sigs.k8s.io/dl/v0.30.0/kind-linux-amd64
```

```bash
chmod +x kind
```

```bash
sudo mv kind /usr/local/bin/
```

There may be newer versions. You find them on the official pages "Install and Set Up kubectl on Linux" (kubernetes.io) and "Quick Start"
(kind.sigs.k8s.io).

**Step 1.** Check `kubectl`.

```bash
kubectl version --client
```

**What you should see:** `Client Version: v1.` and more numbers.

**Step 2.** Check `kind`.

```bash
kind version
```

**Step 3.** Create a cluster with the name `shop`.

```bash
kind create cluster --name shop
```

**What you should see:** a few steps with check marks, such as `Preparing nodes` and `Starting control-plane`. At the end it says
`Set kubectl context to "kind-shop"`. The first time, it downloads a large image, so be patient.

> **If it fails the first time:**
>
> * `Cannot connect to the Docker daemon` — start Docker first.
> * `node(s) already exist for a cluster with the name "shop"` — you have this cluster already. Use it, and go to step 4.
> * It hangs or stops at `Starting control-plane` — often Docker has too little memory. In Docker Desktop you can give it more under Settings → Resources.
> * You want another name? That is fine. Then write your name instead of `shop` after `--name`, and expect `kind-YOURNAME` in step 4.

**Step 4.** Ask which cluster you are talking to.

```bash
kubectl config current-context
```

**What you should see:** `kind-shop`

> **Make this a habit for life.** A **context** says which cluster your commands go to. Later you may have a practice cluster and a real one.
> Sooner or later, everybody types a command into the wrong one. People who look first do it less often.

**Step 5.** Look at the nodes.

```bash
kubectl get nodes
```

**What you should see:** one node. If it says `NotReady`, wait half a minute and try again.

```
NAME                 STATUS   ROLES           AGE   VERSION
shop-control-plane   Ready    control-plane   60s   v1.34.0
```

Your version may be different. This "computer" is really a container. Run `docker ps`, and you will find it.

**Step 6.** Put your images into the cluster. The cluster has its own store and cannot see the images of your Docker.

```bash
kind load docker-image shop-api:1.0 --name shop
```

```bash
kind load docker-image shop-api:2.0 --name shop
```

**What you should see:** a line that says that the image is loading, or that it is already present.

If it fails the first time and says that a `content digest` is not found, your `kind` is too old for your Docker. Update `kind`, and load again.

**Step 7.** Make a folder for the files.

```bash
mkdir -p ~/devops-lab/0004
```

```bash
cd ~/devops-lab/0004
```

**Step 8.** Create a namespace, our own area.

```bash
kubectl create namespace shop
```

If it says `AlreadyExists`, you did this step before. Go on.

**Step 9.** Make it the normal place for your commands.

```bash
kubectl config set-context --current --namespace=shop
```

Without this step, you must add `-n shop` to every command. At a company, many people type `-n` each time, because it is clearer.

> **A short form:** many people use `k` instead of `kubectl`. You can set it with `alias k=kubectl`. This book writes the full word in the
> first twelve lessons.

### 6.2 Your first Pod

**Step 1.** Write the file.

```bash
nano pod.yaml
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shop-alone
  labels:
    app: shop-alone
spec:
  containers:
    - name: shop
      image: shop-api:1.0
      ports:
        - containerPort: 8080
```

Almost every Kubernetes file has these four parts at the left edge:

* `apiVersion` — which version of the Kubernetes language this object uses.
* `kind` — what sort of object it is.
* `metadata` — its name and labels.
* `spec` — the wish: what you want. "Spec" is short for specification.

**Step 2.** Send the wish.

```bash
kubectl apply -f pod.yaml
```

`-f` means "from this file". **What you should see:** `pod/shop-alone created`

**Step 3.** Look at it.

```bash
kubectl get pods
```

**What you should see:**

```
NAME         READY   STATUS    RESTARTS   AGE
shop-alone   1/1     Running   0          8s
```

* `READY 1/1` — one of one containers is ready.
* `STATUS` — what the Pod is doing now.
* `RESTARTS` — how often a container was started again. A growing number is a warning.

**Step 4.** Read its log.

```bash
kubectl logs shop-alone
```

**What you should see:** `shop-api 1.0 listens on port 8080`

**Step 5.** Open a tunnel from your laptop to the Pod.

```bash
kubectl port-forward pod/shop-alone 8090:8080
```

**What you should see:** `Forwarding from 127.0.0.1:8090 -> 8080`. The window is now busy.

If it says `address already in use`, a container from Lesson 0003 may still use port 8090. Take another left number, such as `8095:8080`. If it says that the
Pod is not running, wait a few seconds and try again.

**Step 6.** In a second terminal, or in your browser:

```bash
curl http://localhost:8090
```

**What you should see:** `Hello from shop-api | version 1.0 | host shop-alone`. The host is the name of the Pod.

Your app runs in Kubernetes. Stop the tunnel with Ctrl + C.

**Step 7.** Ask for the whole story of the Pod.

```bash
kubectl describe pod shop-alone
```

**What you should see:** a long text. Go to the end, to `Events:`. There is a small diary: `Scheduled`, `Pulled`, `Created`, `Started`.
When something is wrong, the reason is usually here. Section 7 comes back to it.

**Step 8.** Delete it, and see if it returns.

```bash
kubectl delete pod shop-alone
```

```bash
kubectl get pods
```

**What you should see:** `No resources found in shop namespace.` It is gone, and nobody replaces it. You never asked for "always".

### 6.3 A Deployment: now it repairs itself

**Step 1.** Write the file. Take your time with the spaces.

```bash
nano deployment.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: shop-api
  template:
    metadata:
      labels:
        app: shop-api
    spec:
      containers:
        - name: shop-api
          image: shop-api:1.0
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /healthz
              port: 8080
            periodSeconds: 5
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              memory: 128Mi
```

Section 7 explains every line. In short: "keep two copies of the Pod described under `template`."

**Step 2.** Send it.

```bash
kubectl apply -f deployment.yaml
```

**Step 3.** Look at everything with our label.

```bash
kubectl get deployments,replicasets,pods -l app=shop-api
```

`-l` filters by label. **What you should see:** two Pods and one ReplicaSet, with names like `shop-api-6d9f7c5b8-x2x7k`.

The Deployment itself is missing from this list. Do you see why? In our file, only the *Pods* get the label. The ReplicaSet copies it from
them. The Deployment has none. A label search finds only what has the label. Run the command without `-l`, and you see it.

**Step 4.** Destroy one Pod. Use a name from your own list.

```bash
kubectl delete pod shop-api-6d9f7c5b8-x2x7k
```

**Step 5.** Look at once.

```bash
kubectl get pods
```

**What you should see:** still two Pods. One is only a few seconds old, and has a new name. You did not start it. The wish was "two", so
Kubernetes made it two again.

This is the moment when Kubernetes becomes clear for many people. Do it a few more times. It is allowed to be fun.

### 6.4 A Service: one steady name

**Step 1.** Write the file.

```bash
nano service.yaml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: shop-api
spec:
  selector:
    app: shop-api
  ports:
    - port: 80
      targetPort: 8080
```

* `selector` — send requests to all Pods with the label `app: shop-api`.
* `port: 80` — the door of the Service.
* `targetPort: 8080` — the door of the Pod behind it.

**Step 2.** Send it.

```bash
kubectl apply -f service.yaml
```

**Step 3.** Look at it.

```bash
kubectl get service shop-api
```

**What you should see:** type `ClusterIP`, an address in the column `CLUSTER-IP`, and `80/TCP`.

**Step 4.** Check that it found its Pods. This is the most useful check for Services.

```bash
kubectl get endpointslices -l kubernetes.io/service-name=shop-api
```

**What you should see:** a line with port `8080` and two addresses in the column `ENDPOINTS`. An **endpoint** is the address of one Pod behind
the Service. If the column shows `<unset>`, the Service has nobody to send requests to.

**Step 5.** Visit it from inside the cluster. This starts a small Pod with `curl`, and gives you a shell in it.

```bash
kubectl run tester --rm -it --restart=Never --image=curlimages/curl -- sh
```

The first start can take a minute, because the image is downloaded. If you see `If you don't see a command prompt, try pressing enter`, press Enter.

Now type this line several times:

```bash
curl http://shop-api
```

**What you should see:** the greeting, and a host name. After some tries, you see both Pod names. The Service shares the requests. Leave
with `exit`. `--rm` then deletes the Pod.

You used only a name, `shop-api`. The cluster has its own DNS.

**Step 6.** Visit it from your laptop.

```bash
kubectl port-forward service/shop-api 8090:80
```

Open `http://localhost:8090` in your browser. Stop the tunnel with Ctrl + C.

> **Good to know:** `port-forward` picks *one* Pod and stays with it. So you always see the same host. If that Pod is deleted, the tunnel
> breaks, and you start it again. It is a tool for looking, not a way for customers to come in.

### 6.5 More copies

**Step 1.** In `deployment.yaml`, change `replicas: 2` to `replicas: 4`.

**Step 2.** Ask what would change. This only looks.

```bash
kubectl diff -f deployment.yaml
```

**What you should see:** the same `-` and `+` lines as with `git diff` in Lesson 0001.

**Step 3.** Send it.

```bash
kubectl apply -f deployment.yaml
```

**Step 4.** Look.

```bash
kubectl get pods
```

**What you should see:** four Pods. Ask for the endpoints again (6.4, step 4). The Service already knows the new ones. The column shows
only three addresses and then `+ 1 more...`. No Pod is missing. The list is only shortened.

Look at the names. All four begin with the same ReplicaSet name. You changed only the *number*, not the Pod itself, so the same ReplicaSet counts further. A new
ReplicaSet appears only when something under `template` changes, as in the next part.

There is a quick command too: `kubectl scale deployment shop-api --replicas=4`. It changes the cluster but not your file. The next `apply`
brings the old number back. Prefer the file.

### 6.6 Ship version 2.0 without a gap

**Step 1.** Open a second terminal, and watch the Pods live.

```bash
kubectl get pods -w
```

`-w` means "watch". Leave it running.

**Step 2.** In the first terminal, change the image in `deployment.yaml` to `shop-api:2.0`, and send it.

```bash
kubectl apply -f deployment.yaml
```

**Step 3.** Follow the update.

```bash
kubectl rollout status deployment/shop-api
```

**What you should see:** lines such as `Waiting for deployment "shop-api" rollout to finish: 2 out of 4 new replicas have been updated...`.
At the end: `deployment "shop-api" successfully rolled out`.

In the second terminal, new Pods become ready, and only then old ones show `Terminating`. That is a **rolling update**. Stop the watching
with Ctrl + C.

**Step 4.** Look at the ReplicaSets.

```bash
kubectl get replicasets
```

**What you should see:** two. The new one has 4 Pods. The old one has 0. Kubernetes keeps the old one, so that it can go back quickly.

**Step 5.** Check the version, with port-forward and `curl` as before. You should see `version 2.0`.

### 6.7 Ship something broken, and roll back

**Step 1.** Change the image to a version that does not exist: `shop-api:3.0`. Send it with `kubectl apply -f deployment.yaml`.

**Step 2.** Look at the Pods.

```bash
kubectl get pods
```

**What you should see:** three or four old Pods with `Running`, and one or two new ones with `ErrImagePull` or `ImagePullBackOff`.

```
NAME                        READY   STATUS             RESTARTS   AGE
shop-api-5c8d7f9b44-7h2kq   0/1     ImagePullBackOff   0          40s
shop-api-5c8d7f9b44-m9x6d   0/1     ImagePullBackOff   0          40s
shop-api-7b6c9d5f8-4jx9m    1/1     Running            0          6m
shop-api-7b6c9d5f8-9wq2l    1/1     Running            0          6m
shop-api-7b6c9d5f8-tz5vd    1/1     Running            0          6m
```

**Pull** means to fetch an image. **BackOff** means "I tried, it failed, I wait a little longer before each new try".

Now the good news. The old Pods still work. Kubernetes stops the update, because the new Pods never become ready. Your customers notice
nothing.

**Step 3.** Find the reason. Use the name of the broken Pod from your list.

```bash
kubectl describe pod shop-api-5c8d7f9b44-7h2kq
```

Read the `Events:` at the end. **What you should see:** `Failed to pull image "shop-api:3.0"`, and words such as `not found` or `pull access
denied`.

**Step 4.** Look at the history of versions.

```bash
kubectl rollout history deployment/shop-api
```

**What you should see:** a list of numbered **revisions**. The last one is the broken one.

**Step 5.** Go back to the version before.

```bash
kubectl rollout undo deployment/shop-api
```

**What you should see:** `deployment.apps/shop-api rolled back`

**Step 6.** Check.

```bash
kubectl rollout status deployment/shop-api
```

```bash
kubectl get pods
```

The broken Pods are gone.

**Step 7.** Repair the file. This step is often forgotten. Your `deployment.yaml` still says `3.0`. The next `apply` would break the app again.
Change it to `shop-api:2.0`, and send it. **What you should see:** `deployment.apps/shop-api unchanged` or `configured`, and no new Pods.

At Paloma, a tool named ArgoCD compares the cluster with the files in Git all the time. There you roll back by changing Git (Lesson 0014).

### 6.8 Break it in three more ways

Try each one. Before you look, say what you expect. After each, bring the good file back, `apply` it, and wait until `kubectl get pods` shows only
Pods with `1/1`. Then begin the next one. Use the `curl` from inside the cluster, as in 6.4, step 5.

| Do this | What happens | What you learn |
| :--- | :--- | :--- |
| In `service.yaml`, change the selector to `app: shop` | `apply` works. The endpoints show `<unset>`. `curl http://shop-api` fails | A wrong label gives no error |
| In `deployment.yaml`, change the probe path to `/wrong` | New Pods show `Running`, but `READY` stays `0/1` | Running is not the same as ready |
| Under the image, add the lines below | The new Pod shows `CrashLoopBackOff` | The program starts, fails, and is started again |

For the third one, add these lines at the same column as `image:`

```yaml
          env:
            - name: PORT
              value: "eighty"
```

To see why it crashes, read the log of the *previous* try:

```bash
kubectl logs shop-api-5f7d8c9b6-abcde --previous
```

Use the name of the crashing Pod from your own list. If it says that there is no previous container, it has crashed only once so far. Wait a few seconds.

**What you should see:** a Python error that ends with `invalid literal for int()`. The program wanted a number.

### 6.9 Clean up (at the very end)

Do this after the exercises in Sections 10 and 12. They use the cluster. **Do you go on with Lesson 0005 soon?** Then you may keep the cluster, and skip this part. Lessons 0005
to 0011 use it too.

**Step 1.** Delete what your files describe.

```bash
kubectl delete -f service.yaml -f deployment.yaml
```

**Step 2.** Delete the whole cluster.

⚠️ **Warning:** this removes everything in this practice cluster. Your files on the laptop stay.

```bash
kind delete cluster --name shop
```

**What you should see:** `Deleting cluster "shop" ...`

Keep your YAML files. In later lessons you can make the cluster again in a few minutes. Do it now once more, if you can. The second time
feels very different.

---

## 7. Config Line by Line

### The Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: shop-api
  template:
    metadata:
      labels:
        app: shop-api
    spec:
      containers:
        - name: shop-api
          image: shop-api:1.0
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /healthz
              port: 8080
            periodSeconds: 5
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              memory: 128Mi
```

| Line | In plain words |
| :--- | :--- |
| `apiVersion: apps/v1` | Deployments belong to the group `apps`. Pods and Services use the plain `v1` |
| `kind: Deployment` | The sort of object |
| `metadata.name` | Its name. It must be unique among Deployments in this namespace |
| `spec:` | Here begins the wish |
| `replicas: 2` | Two copies |
| `selector.matchLabels` | "The Pods with this label are mine." It cannot be changed later |
| `template:` | The mould for each Pod. Everything below describes a Pod, not the Deployment |
| `template.metadata.labels` | The label that each new Pod gets. **It must match the selector above** |
| `template.spec.containers` | A list, because a Pod may have more than one container |
| `- name: shop-api` | The name of the container inside the Pod |
| `image: shop-api:1.0` | Which image, with a fixed tag |
| `containerPort: 8080` | A note, like `EXPOSE` in a Dockerfile. It opens nothing |
| `readinessProbe:` | The question "are you ready?" |
| `httpGet`, `path`, `port` | Ask with HTTP at `/healthz`, port 8080. An answer from 200 to 399 means yes |
| `periodSeconds: 5` | Ask every five seconds |
| `resources.requests` | What the Pod needs. The scheduler looks for a node with this much free |
| `cpu: 50m` | 50 thousandths of one processor. `1000m` is a whole one |
| `memory: 64Mi` | 64 mebibytes, about 67 million bytes |
| `limits.memory: 128Mi` | The upper border. If the program uses more, it is killed and started again |

Behind a `#` you can write a note for people, such as `replicas: 2  # one per server room`. Kubernetes does not read it. Keep such files
in Git, like the program itself: with a history, with notes, and with a second person who reads each change.

You will see `app: shop-api` in three places: the Deployment's selector, the Pod's label, and the Service's selector. Draw a line between
them on paper. If all three match, half of all beginner problems disappear.

There are also two `spec:` and two `metadata:` in the file. The outer ones belong to the Deployment. The inner ones, under `template`, belong
to the Pod.

### Reading `kubectl describe pod`

Read this output from the bottom up. This is a shortened example:

```
Status:           Pending
Containers:
  shop-api:
    Image:          shop-api:3.0
    State:          Waiting
      Reason:       ImagePullBackOff
    Ready:          False
Events:
  Type     Reason     Age   From               Message
  Normal   Scheduled  45s   default-scheduler  Successfully assigned shop/shop-api-... to shop-control-plane
  Normal   Pulling    20s   kubelet            Pulling image "shop-api:3.0"
  Warning  Failed     18s   kubelet            Failed to pull image "shop-api:3.0": ... not found
  Normal   BackOff    5s    kubelet            Back-off pulling image "shop-api:3.0"
```

* **Events** tell the story in order. `Normal` lines are steps. `Warning` lines are the interesting ones.
* `Scheduled` — a node was found. So the problem is not a lack of space.
* `Failed ... not found` — the image or the tag does not exist. Here is the cause.
* **State / Reason** — a short summary of the same problem.
* Events are kept only for a limited time, one hour by default. If the list is empty, the problem may be older than the diary.

---

## 8. What Can You Change?

| Field | What it does | If it is wrong |
| :--- | :--- | :--- |
| `replicas` | Number of copies | `0` stops the app without deleting it. Too many: some stay `Pending` |
| `image` | Version of the app | `ImagePullBackOff` |
| `env` | Settings of the program | The app may crash. A change here starts a rolling update |
| `readinessProbe` | When a Pod may receive requests | Too strict: never ready. Missing: requests arrive too early |
| `resources.requests` | Reserved space | Too high: `Pending`. Too low: nodes get crowded |
| `resources.limits.memory` | Upper border | Too low: `OOMKilled`, which means "killed because out of memory" |
| `strategy` | How an update happens | `RollingUpdate` (normal) or `Recreate` (stop, then start) |
| Service `port` | The door of the Service | Callers must use this number |
| Service `targetPort` | The door of the Pod | A wrong number gives `Connection refused` |

### 🔎 Going deeper (optional, skip on first read)

**The pace of a rolling update.** Two numbers control it. `maxSurge` says how many extra Pods may exist during the update. `maxUnavailable`
says how many may be missing. Both are 25% by default. With 4 replicas this means one extra and one missing. With 2 replicas, Kubernetes
rounds the "missing" number down to 0, and the "extra" number up to 1. So it always starts a new Pod first.

**A cluster with more nodes.** kind can pretend to have several computers. Put this in `kind.yaml`:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

Create it with `kind create cluster --name shop --config kind.yaml`. Then `kubectl get pods -o wide` shows on which node each Pod runs. You need
more memory for this.

---

## 9. Troubleshooting

### Three commands for almost everything

1. `kubectl get pods` — **what** is wrong? Read `STATUS`, `READY` and `RESTARTS`.
2. `kubectl describe pod NAME` — what does **Kubernetes** say? Read the events.
3. `kubectl logs NAME` — what does the **program** say? Add `--previous` after a crash.

A simple rule tells you which one comes first. If the container never started, there is no log, so use `describe`. If it started and then
failed, the log knows more.

### Story 1: `Pending` for ten minutes

A colleague wants to reserve a little processor time. They write `cpu: 100` under `requests`, and forget the letter `m`. The new Pod stays
`Pending`.

1. Describe one of them.

   ```bash
   kubectl describe pod shop-api-7b6c9d5f8-2mk8p
   ```

2. **What you should see:** `FailedScheduling`, and `0/1 nodes are available: 1 Insufficient cpu`. The same line may also name `memory`, or say
   `Too many pods`.
3. No node has room for this amount. `100` means one hundred whole processors. `100m` means a tenth of one. One letter made it a thousand times
   bigger.
4. Correct the number, and apply again. In other cases, ask for fewer replicas, or add a node.

**What it teaches:** `Pending` usually means "no node fits". Your program is innocent. It has not even started.

### Story 2: The Service answers nobody

All Pods are `1/1 Running`. But `curl http://shop-api` from another Pod fails.

1. Ask who stands behind the Service.

   ```bash
   kubectl get endpointslices -l kubernetes.io/service-name=shop-api
   ```

2. If there are no addresses, compare the labels.

   ```bash
   kubectl get pods --show-labels
   ```

   ```bash
   kubectl describe service shop-api
   ```

   The line `Selector:` must match a label of the Pods, letter by letter.

3. If there *are* addresses, look at the Pods first. The list also contains Pods that are not ready, and these get no requests.

   ```bash
   kubectl get pods
   ```

   `READY` must be `1/1`. If it is `0/1`, look at the readiness probe.

4. If the Pods are ready, compare `targetPort` with the port in the program's log.

**What it teaches:** no addresses: compare the labels. Addresses, but no answer: first look at `READY`, then compare the ports.

### Story 3: "I rolled back, and one hour later it was broken again"

A colleague used `kubectl rollout undo`. All was well. Then somebody else ran `kubectl apply -f deployment.yaml`, to change the number of replicas.
The bad version came back.

1. The cluster had been repaired. The file had not.
2. `apply` makes the cluster equal to the file, with all its lines, also the bad one.
3. After an emergency rollback, always correct the file too, and commit it.

**What it teaches:** two places that disagree will hurt you later. Decide which one is the truth. In good teams it is Git.

### If you see this, look there

| Status or message | Plain meaning | First step |
| :--- | :--- | :--- |
| `Pending` | No node was found yet | `describe`, events |
| `ContainerCreating` for minutes | The image is still coming, or a disk or a setting is missing | `describe`, events |
| `ErrImagePull`, `ImagePullBackOff` | The image cannot be fetched | Name, tag, login. With kind: did you load it? |
| `CrashLoopBackOff` | It starts, fails, and starts again, with longer breaks | `logs --previous` |
| `Running`, but `0/1` | The readiness question gets no "yes" | `describe`. Check path and port of the probe |
| `OOMKilled` | It used more memory than its limit | Raise the limit, or find the leak |
| `Terminating` for long | It does not react to the stop signal, or something holds it | Wait 30 seconds, then `describe` |
| `The connection to the server ... was refused` | `kubectl` cannot reach a cluster | Is Docker running? Is the context right? |
| `error: no context exists` or a wrong cluster | Your settings point somewhere else | `kubectl config get-contexts` |
| `kind load` says that a content digest is not found | An old `kind` with a new Docker | Update `kind`, and load again |

---

## 10. Callouts

### ⚠️ Exam Alert

* The Pod is the smallest unit that you can deploy. It is not the container.
* A Deployment manages ReplicaSets. A ReplicaSet manages Pods.
* The selector must match the labels in the Pod template. Otherwise the API server refuses the Deployment.
* A Service of the type `ClusterIP` works only inside the cluster.
* A failed *readiness* probe takes the Pod out of the Service. It does not restart it. (A *liveness* probe restarts it. See Lesson 0007.)

### 🧠 Retrieval Practice

1. Why do we not create Pods by hand for a real service?
2. What does a Service use to find its Pods?
3. In which order do you use `get`, `describe` and `logs`, and why?
4. What happens to the old Pods when the new image does not exist?
5. What must you do after `kubectl rollout undo`?

### ⚡ Common Mistake

**Reading `Running` as "it works".** `Running` only says that the process has started. Look at `READY` too. Then send a real request with `curl`. The
app works when a *user* gets the right answer.

### 📋 Key Concept

**Desired state and actual state.** You write a wish. Kubernetes compares and repairs, forever. If something in Kubernetes confuses you, ask two
questions: "What is written as the wish?" and "Who is responsible for making it true?" These two questions solve problems in every later lesson.

### 💡 Pro Tip

**`kubectl explain` is a dictionary inside your terminal.** Try `kubectl explain deployment.spec.replicas`. It explains any field, and it always fits the
version of your cluster.

### 🔬 Hands-On Exercise

Do this from memory as far as you can:

1. Delete the old cluster (6.9, step 2). Create a new one, load `shop-api:1.0` and `shop-api:2.0`, and create the namespace. (Your file `deployment.yaml` now says `2.0`.)
   Make `shop` the normal namespace again (6.1, step 9).
2. Apply the Deployment and the Service.
3. Add an environment variable `GREETING` with your own text, and apply again.
4. Watch the rolling update, and check your text in the browser.
5. Delete all Pods at once with `kubectl delete pods -l app=shop-api`. Look at what happens.
6. Keep this cluster for the exercises in Section 12.

---

## 11. Cheat Sheet

| I want to... | Command |
| :--- | :--- |
| Make a practice cluster | `kind create cluster --name shop` |
| Load a local image | `kind load docker-image shop-api:1.0 --name shop` |
| See which cluster I use | `kubectl config current-context` |
| Send a file | `kubectl apply -f file.yaml` |
| Preview the change | `kubectl diff -f file.yaml` |
| List Pods | `kubectl get pods` |
| List Pods with node and address | `kubectl get pods -o wide` |
| Watch live | `kubectl get pods -w` |
| Read the events of a Pod | `kubectl describe pod NAME` |
| Read the log | `kubectl logs NAME` |
| Read the log of a crash | `kubectl logs NAME --previous` |
| Open a shell inside | `kubectl exec -it NAME -- sh` |
| Open a tunnel | `kubectl port-forward service/shop-api 8090:80` |
| Follow an update | `kubectl rollout status deployment/shop-api` |
| See old versions | `kubectl rollout history deployment/shop-api` |
| Go back one version | `kubectl rollout undo deployment/shop-api` |
| Restart all Pods gently | `kubectl rollout restart deployment/shop-api` |
| Who is behind a Service? | `kubectl get endpointslices -l kubernetes.io/service-name=shop-api` |
| Explain a field | `kubectl explain pod.spec.containers` |
| Delete what a file describes | `kubectl delete -f file.yaml` |
| Delete the cluster | `kind delete cluster --name shop` |

---

## 12. Exercises

### A. Knowledge check

1. Explain desired state and actual state with an example that is not about computers.
2. What does a Deployment do that a bare Pod does not?
3. Why does a Service exist, when every Pod already has an IP address?
4. What is the difference between `port` and `targetPort`?

### B. Predict the output

1. The Deployment wants 3 replicas. You delete 2 Pods. How many do you see a minute later? Are their names the same?
2. You change only `replicas` from 3 to 5. Does Kubernetes create a new ReplicaSet?
3. You delete the Service, but not the Deployment. Do the Pods stop?

### C. Read the YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mart-notify
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mart-notify
  template:
    metadata:
      labels:
        app: notify
    spec:
      containers:
        - name: notify
          image: mart-notify
```

1. The API server refuses this file. Why?
2. Which image tag is used? Is that a good idea?
3. Name one more thing that you would add.

### D. Troubleshooting scenario

After a deploy of `mart-sales`, the service for orders, you see:

```
NAME                          READY   STATUS             RESTARTS      AGE
mart-sales-6f7d9c8b5-kk2vz    0/1     CrashLoopBackOff   4 (20s ago)   3m
mart-sales-84c5d6f7b9-l9x4t   1/1     Running            0             2d
mart-sales-84c5d6f7b9-pw7cz   1/1     Running            0             2d
```

1. Are customers affected now?
2. Which command do you run next?
3. The log ends with `missing setting DATABASE_HOST`. What are the two sensible ways forward?

### E. Practical challenge

Run two different apps in one namespace: `shop-api` version 1.0 with the name `shop-api`, and version 2.0 with the name `shop-next`. Each has its own
Deployment and Service. Prove from a test Pod that `http://shop-api` and `http://shop-next` give different versions. Which labels must be different?

### F. Competency checklist

- [ ] Create and delete a practice cluster.
- [ ] Explain Pod, ReplicaSet, Deployment and Service in one sentence each.
- [ ] Write a Deployment, and point to the three places where the label must match.
- [ ] Update an app and follow the rollout.
- [ ] Roll back, and repair the file.
- [ ] Find the cause of `ImagePullBackOff`, `CrashLoopBackOff` and `Pending`.
- [ ] Explain why `Running 0/1` gets no requests.

---

### Quiz

**Question 1.** You delete a Pod that belongs to a Deployment. What happens?

* **A)** The app is gone until you apply the file again.
* **B)** The same Pod is started again, with the same name.
* **C)** A new Pod with a new name is created.
* **D)** The Deployment is deleted too.

**Question 2.** `kubectl get endpointslices` shows no addresses for your Service, but three Pods are `1/1 Running`. What is most likely?

* **A)** The image has the wrong tag.
* **B)** The selector of the Service does not match the labels of the Pods.
* **C)** The cluster has too little memory.
* **D)** `containerPort` is missing.

**Question 3.** A new version never becomes ready. The Deployment uses a normal rolling update with 4 replicas. What do customers notice?

* **A)** Everything is down.
* **B)** Probably nothing. Most old Pods keep working, and the update stops.
* **C)** They see the new version with errors.
* **D)** Kubernetes goes back to the old version by itself.

---

### Answer key

#### Quiz

**Question 1: C.** The ReplicaSet counts, sees one missing, and creates one.

* *A is wrong* because this is true only for a bare Pod.
* *B is wrong* because a deleted Pod never returns. The replacement is a new object with a new name and address.
* *D is wrong* because deleting works from parent to child, not from child to parent.

**Question 2: B.** The Pods are healthy, but the Service does not find them.

* *A is wrong* because the Pods would show `ImagePullBackOff`, not `Running`.
* *C is wrong* because the Pods would be `Pending`.
* *D is wrong* because `containerPort` is only a note. The Service works without it.

**Question 3: B.** With 4 replicas, at most one may be missing. At least three old Pods keep serving.

* *A is wrong* because a rolling update waits for "ready" before it goes on.
* *C is wrong* because Pods that are not ready receive no requests from the Service.
* *D is wrong* because a Deployment stops, but does not undo by itself. You must run `rollout undo`, or correct the file.

#### Exercise A

1. For example: a shop wants 20 bottles of milk on the shelf (desired). At noon there are 12 (actual). Someone brings 8. In the evening they count
   again.
2. It replaces lost Pods, runs several copies, updates step by step, and remembers old versions.
3. Pods come and go, and each new one has a new address. The Service keeps one name and address, and it shares the requests.
4. `port` is the door of the Service, which callers use. `targetPort` is the door of the Pod, where the program listens.

#### Exercise B

1. Three. The two new ones have new names.
2. No. A new ReplicaSet appears only when the Pod template changes, such as the image or a variable. The number of copies is not part of the
   template.
3. No. They keep running. But others cannot reach them by the name any more. The Service and the Deployment are independent objects.

#### Exercise C

1. The selector looks for `app: mart-notify`, but the Pods get `app: notify`. The error says that `selector` does not match the template `labels`.
2. None is given, so `latest` is used. That is not a good idea, because you cannot see which version runs, and you cannot go back cleanly.
3. For example a readiness probe, or `resources`.

#### Exercise D

1. Probably not. Two old Pods are ready and serve requests.
2. `kubectl logs mart-sales-6f7d9c8b5-kk2vz --previous`. The container started and failed, so the program has something to say.
3. Either add the missing setting to the manifest and apply it, or roll back first and add it calmly later. If you are not sure about the right value,
   roll back.

#### Exercise E

Copy both files, and change these places for the second app: the names of the Deployment and the Service, and the label in all three places
(`app: shop-next`). If both apps carried `app: shop-api`, the Service would send requests to both versions. You would see 1.0 and 2.0 in turns. That is a
common accident. Some teams also do it on purpose, to give a new version a small part of the traffic. This is called a **canary release**.

---

## Where to go next

Continue with **Lesson 0005: Kubernetes Architecture**. You have seen *that* Kubernetes repairs things. The next lesson shows *who* inside the cluster does
it.

If the next lesson feels heavy, that is normal. Read its simple parts first, and skip the 🔎 boxes. You may also jump to Lesson 0018, which trains the
daily `kubectl` commands.

## Further reading

* **Kubernetes: Up and Running**, 2nd edition — Chapter 3 (deploying a cluster), Chapter 4 (kubectl), Chapter 5 (Pods), Chapter 6 (labels), Chapter 7
  (Services), Chapter 9 (ReplicaSets) and Chapter 10 (Deployments). The book is from 2019, so trust `kubectl explain` more than its YAML.
* **The Kubernetes Book** (Nigel Poulton) — Chapter 3 (getting a cluster), Chapter 4 (Pods), Chapter 6 (Deployments) and Chapter 7 (Services).
* The official tutorial "Learn Kubernetes Basics" at kubernetes.io.
