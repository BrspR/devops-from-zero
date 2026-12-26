# Lesson 0024: Write All Files for One Service — From an Empty Folder to a Running Program

---

## Before you start

**What you will be able to do after this lesson**

* Write all Kubernetes files for a small service by yourself.
* Keep one common version, and small differences for test and production.
* See the result on your laptop *before* anything reaches a cluster.
* Find the typical mistakes: a forgotten file, a wrong name, a port that does not fit.
* Follow a code change on its whole way, from `git push` to the new Pod.

**Read these lessons first**

* Lesson 0007 (Deployments) and Lesson 0009 (Services).
* Lesson 0010 (Ingress) for the address from outside.
* Lesson 0014 (Kustomize and GitOps). You wrote a small Kustomize project there. This lesson goes through it more slowly, and with a more realistic example.
* Lesson 0021 (Git) for the last step.

This lesson joins everything. If you have forgotten a word, look at the table below, or go back for a moment. Everybody does this.

**What you need**: Docker, `kind` and `kubectl` on your laptop. Sections 6.1 to 6.6 need only `kubectl`, and no cluster at all.

On Windows, use a WSL terminal. On macOS, all commands work in the normal Terminal. As before, `k` is short for `kubectl`. If needed, run `alias k=kubectl`.

**How to read this lesson.** Here is a plan:

1. **First sitting (the base):** Sections 1, 2 and 3.1. Then do 6.1 to 6.3.
2. **Second sitting (test and production):** Sections 3.2 and 3.3. Then do 6.4 to 6.6.
3. **Third sitting (into the cluster):** Do 6.7 and 6.8.
4. **Fourth sitting:** Sections 3.4 and 3.5, the stories in Section 9, and the exercises.

You may skip Sections 6.10 and 6.11, Section 9a and everything marked "🔎 Going deeper" on the first read.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Manifest** | A YAML file that describes one object for Kubernetes. |
| **Kustomize** | A tool that puts manifests together and changes small parts. It is built into `kubectl`. |
| **Base** | The folder with everything that is the same everywhere. |
| **Overlay** | A small folder with the differences for one environment. |
| **Environment** | One place where the program runs, such as test or production. |
| **Patch** | A small file that says: "change only this". |
| **Render** | Put base and overlay together, so that you see the final YAML. |
| **Generator** | A part of Kustomize that builds a ConfigMap from a file. |
| **Hash** | A short text calculated from the content. Other content, other hash. |
| **Worker** or **consumer** | A program without a web address. It works through messages (Lesson 0023). |
| **CRD** | A new kind of object that somebody added to Kubernetes, for example `ApisixRoute`. |

---

## 1. What Is It?

Imagine a small chain of restaurants. All of them use one handbook. It describes the kitchen, the menu and the safety rules.

But no two restaurants are the same. The one in the city centre is larger, and it has two cooks. The training kitchen has only one. Must you write a complete handbook for each one?

No. You keep **one handbook**. And for each restaurant, you write **a small note**: "Here we have two cooks." If the safety rules change, you change the handbook once, and it is right everywhere.

Kustomize does exactly this with YAML files:

* The handbook is the **base**.
* The note is an **overlay**.
* Kustomize reads both, and writes the complete text for one restaurant. This is called **rendering**.

```mermaid
flowchart LR
    BASE["base: the handbook"] --> K["Kustomize"]
    T["overlays/test: a note"] --> K
    P["overlays/production: a note"] --> K
    K --> RT["Complete YAML for test"]
    K --> RP["Complete YAML for production"]
```

In words: there is one base and there are two notes. Kustomize always takes the base plus *one* note. The result is normal YAML for this one environment.

In this lesson, you build a service called `receipt`. It shows a page with a text. It also has a worker in the background. You will write these files:

```text
receipt/
├── base/
│   ├── kustomization.yaml        the list of all files
│   ├── deployment.yaml           the web program
│   ├── deployment-worker.yaml    the worker
│   ├── service.yaml              the name inside the cluster
│   ├── ingress.yaml              the address from outside
│   └── index.html                the text of the page
└── overlays/
    ├── test/                     smaller, newer version, no worker
    └── production/               two copies, more memory
```

---

## 2. Why Do We Use It?

**Without base and overlays**, people copy the whole folder: `test/` and `production/`. On the first day, both are equal. Then somebody repairs a health check in `test/` and forgets `production/`. After half a year there are 40 differences, and nobody knows which ones are intended.

**With them**:

* You repair something once, and it is repaired everywhere.
* The overlay shows only what is *different*. A colleague reads ten lines, not 400.
* Every file is normal YAML. There are no templates with curly brackets.
* Everything is in Git. So each change has a name, a date and a way back.

**When should you use something else?**

* **For programs of other people** (a gateway, monitoring), use their Helm chart (Lessons 0014 and 0022).
* **For passwords**, never use these files. They are in Git, and everybody who can read the repository can read them (Lesson 0011).
* **For one single object in a small test**, a single file is enough.

---

## 3. How Does It Work?

### 3.1 Which files does a service need?

Ask five questions about the program. Each answer is one file.

| Question | Answer | File |
| :--- | :--- | :--- |
| What should run, and how many? | A web program, one copy | `deployment.yaml` |
| Who calls it from inside the cluster? | Other programs | `service.yaml` |
| Does anybody call it from outside? | Yes, customers | `ingress.yaml` |
| Does it need settings or files? | Yes, a page | A ConfigMap |
| Is there work in the background? | Yes, a worker | `deployment-worker.yaml` |

A worker needs no Service and no Ingress. Nobody calls it. It fetches its own work.

The files belong together through *names*. These connections must fit exactly:

```text
Ingress   ── service name: receipt ─────────►  Service "receipt"
Service   ── selector: app=receipt ─────────►  Pods with the label app=receipt
Service   ── targetPort: http ──────────────►  the container port with the name http
Pod       ── configMap: receipt-page ───────►  ConfigMap "receipt-page"
```

In words: the Ingress finds the Service by its name. The Service finds the Pods by a label, and the door by a port name. The Pod finds its file by the name of the ConfigMap. Most mistakes in manifests are one wrong name in one of these four lines.

The last file, `kustomization.yaml`, is the list. **Kustomize reads only what is on the list.** A file that you forget there is ignored, without any message.

**Now try it.** Do 6.1 to 6.3.

### 3.2 What an overlay can do

| You want to … | Tool | Example |
| :--- | :--- | :--- |
| … put everything into one namespace | `namespace:` | `receipt-prod` |
| … choose the version of an image | `images:` | `newTag: 1.27-alpine` |
| … change some values | A **merge patch** | two copies, more memory |
| … remove an object here | A patch with `$patch: delete` | no worker in test |
| … change one exact place in a list | A **JSON patch** | another host name |

A **merge patch** looks like the original file, but it contains only the changed parts. How does Kustomize know which object you mean? By `kind` and `metadata.name`. And how does it know which container? By the *name of the container*. So these names must be equal to the base.

A **JSON patch** (its full name is JSON 6902) is a direct order: "Replace the value at `/spec/rules/0/host`." The path goes through the YAML like through folders. `0` is the first entry of a list. This is exact, but it is also fragile. If somebody adds another entry at the beginning of the list, `0` is suddenly something else.

Why do we need the second kind? In a list, a merge patch must know how to match the entries. Kubernetes knows this for containers: by name. For many other lists, there is no such rule. Then the merge patch replaces the *whole list*. This is true for the rules of an Ingress, and also for most new kinds of objects (CRDs).

### 3.3 The trick with the hash

Remember Lesson 0014: a running program does not always notice that its ConfigMap has changed.

A **generator** solves this. It builds the ConfigMap from your file, and it adds a hash to the name: `receipt-page-c9tth687t7`. It also writes the new name into the Deployment. If you change one letter in the file, the hash is different. So the name is different. So the Deployment is different. And then Kubernetes starts new Pods all by itself.

**Now try it.** Do 6.4 to 6.6. In the next sitting, do 6.7 and 6.8.

### 3.4 The whole way of a change

In a company, nobody runs `kubectl apply` for production. This is the way:

```mermaid
flowchart TD
    A["1. Developer pushes code"] --> B["2. Pipeline tests and builds an image"]
    B --> C["3. Registry stores the image with a tag"]
    C --> D["4. Image Updater finds the new tag"]
    D --> E["5. It commits the tag into the overlay"]
    E --> F["6. ArgoCD renders base plus overlay"]
    F --> G["7. Kubernetes replaces the Pods"]
```

In words: the developer changes only the code (1). The pipeline makes an image out of it (2) and stores it (3). A robot, the Image Updater, notices the new tag (4). It writes the tag into the manifests repository, at the line `newTag` (5). ArgoCD sees the commit, renders the YAML, and sends it to the cluster (6). Kubernetes replaces the Pods one after the other (7).

So there are **two repositories**: one with the code, and one with the manifests. As an operator, you mostly work in the second one. And you leave the line `newTag` alone. It belongs to the robot.

### 3.5 Folders, versions and stages

**One folder for each service.** Suppose that a shop has three services: the web page, the payments and the receipts. Each one gets its own folder, as `receipt` does in this lesson. Today one team cares for all of them. Later, a second team can take over one folder, and nobody must sort files. Do this at the beginning. Moving files later is work that nobody finds time for.

**One object in one file.** The file name says what is inside: `receipt-deployment.yaml`, or `deployment.yaml` in the folder `receipt`. Several objects in one file are fine only if they are really one thing.

**Stages.** A change travels through several stages before all customers see it:

| Stage | Who uses it? | What do you expect? |
| :--- | :--- | :--- |
| Newest commit | Nobody yet | It may be broken |
| Development | Developers | Automatic tests were green |
| Staging | Testers | It changes only if a fault is found |
| Canary | A few customers | It meets real traffic |
| Release | Everybody | The current version |

Many teams do not need all five. The important thought is another one: **a stage is not a copy of all files. A stage only points to a version.** If you kept separate files for each stage *and* each version, you would soon have thirty folders, and nobody could compare them. So there are two separate movements. First you make a new version. Then you move the pointer of a stage to it.

For the development stage, a robot can move the pointer. It tests the newest commit, for example every hour. If the tests are green, the pointer moves forward. So developers are always close to the newest state, but never on a broken one.

**Where do the versions live?** There are two ways:

* **Tags and branches in Git.** You mark the state with a tag, such as `v1.0`. The folders stay simple. To repair an old version, you make a branch at the tag and copy the repair to it (`git cherry-pick`, Lesson 0021).
* **A folder for each version**, `v1/` and `v2/`. You see all versions side by side, and one merge request can repair several of them. But there are many almost equal files.

Both ways work. Choose one, and stay with it.

⚠️ **Repair every version that still runs, or that you may go back to.** A common mistake: the repair goes only into the newest version. A week later, you must go back one version, and the old fault is there again.

In this lesson, each overlay is one stage. The line `newTag` is its pointer to a version of the program.

---

## 4. Decision Tree

```text
What should change?
│
├── The code of the program ................. Not here! Code repository, then the pipeline.
│
├── Something that is the same everywhere ... base/
│   (port, health check, a new worker)
│
├── Something in one environment only ....... overlays/<environment>/
│   ├── copies, memory, a variable .......... merge patch
│   ├── an entry in a list, or a CRD ........ JSON patch
│   └── this object should not exist here ... $patch: delete
│
├── A settings file ......................... the file of the generator
│
├── A password .............................. NOT in Git. A Secret from a safe place.
│
└── A completely new service ................ Section 6.11, the checklist
```

The most important question is the second one: *everywhere, or only here?* If you are not sure, ask: "Would it be a mistake if test and production were different at this point?" If yes, it belongs into the base.

---

## 5. Tradeoffs

### 5.1 Merge patch or JSON patch?

| | Merge patch | JSON patch |
| :--- | :--- | :--- |
| **Looks like** | A part of the original file | A list of orders |
| **Easy to read** | Yes | Less |
| **Lists** | Good for containers and variables | Good for every list |
| **CRDs** | Usually replaces the whole list | Good |
| **Danger** | A wrong container name adds a second container | A changed order in the base hits the wrong entry |

Start with the merge patch. Use the JSON patch where it does not work.

### 5.2 Kustomize or Helm?

| | Kustomize | Helm |
| :--- | :--- | :--- |
| **Files** | Normal YAML | Templates with `{{ … }}` |
| **Best for** | Your own services | Programs that you give to others |
| **Many options** | Becomes confusing | Made for this |
| **To learn** | A few words | More |

### 5.3 Where do settings live?

| Place | Good for | Not good for |
| :--- | :--- | :--- |
| Generator in Git | Normal settings that may be public in the team | Passwords |
| Secret | Passwords | – |
| Settings server (Paloma uses one called Consul) | Settings that many services share, or that change often | Small projects. It is one more system. |

---

## 6. Commands and Hands-On

Sections 6.1 to 6.9 run on your laptop. Sections 6.10 and 6.11 show a company. Read along there.

### 6.1 The folders

**Step 1.** Create all folders. `-p` also creates the folders above.

```bash
mkdir -p ~/write-lab/receipt/base
```

```bash
mkdir -p ~/write-lab/receipt/overlays/test
```

```bash
mkdir -p ~/write-lab/receipt/overlays/production
```

**Step 2.** Go into the folder `receipt`. **Run all commands of this lesson from here.**

```bash
cd ~/write-lab/receipt
```

If a later command says `no such file or directory`, you are probably in another folder. Repeat this step.

### 6.2 The base

**Step 3.** The web program. Save this as `base/deployment.yaml`. You know most of it from Lesson 0007. Section 7.1 explains every part.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: receipt
  labels:
    app: receipt
spec:
  replicas: 1
  selector:
    matchLabels:
      app: receipt
  template:
    metadata:
      labels:
        app: receipt
    spec:
      containers:
        - name: receipt
          image: nginx
          ports:
            - name: http
              containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: http
            periodSeconds: 5
          livenessProbe:
            tcpSocket:
              port: http
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              memory: 64Mi
          volumeMounts:
            - name: page
              mountPath: /usr/share/nginx/html
      volumes:
        - name: page
          configMap:
            name: receipt-page
```

Notice that the image has no version here. Each environment chooses its own.

**Step 4.** The Service. Save this as `base/service.yaml`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: receipt
spec:
  type: ClusterIP
  selector:
    app: receipt
  ports:
    - name: http
      port: 80
      targetPort: http
```

`targetPort: http` is the *name* of the port in the Deployment. If the number changes there one day, the Service still fits.

**Step 5.** The address from outside. Save this as `base/ingress.yaml`.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: receipt
spec:
  rules:
    - host: receipt.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: receipt
                port:
                  name: http
```

An Ingress is only a wish. It needs an Ingress controller that fulfils it (Lesson 0010). Our practice cluster has none, so this address will not work. We write the file anyway, because a real service has one.

**Step 6.** The worker. Save this as `base/deployment-worker.yaml`. It is only a stand-in: it waits and does nothing.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: receipt-worker
  labels:
    app: receipt-worker
spec:
  replicas: 1
  selector:
    matchLabels:
      app: receipt-worker
  template:
    metadata:
      labels:
        app: receipt-worker
    spec:
      containers:
        - name: receipt-worker
          image: busybox
          command: ["tail"]
          args: ["-f", "/dev/null"]
          resources:
            requests:
              cpu: 10m
              memory: 16Mi
            limits:
              memory: 32Mi
```

Look at the label. It is `receipt-worker`, and not `receipt`. Otherwise the Service would send customers to the worker, and the worker cannot answer.

**Step 7.** The page. Save one line as `base/index.html`:

```text
Hello from the receipt service
```

**Step 8.** The list. Save this as `base/kustomization.yaml`.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
  - ingress.yaml
configMapGenerator:
  - name: receipt-page
    files:
      - index.html
```

* `resources`: the files to read.
* `configMapGenerator`: "Build a ConfigMap with the name `receipt-page` from this file."

### 6.3 Look at the result, and find a mistake

**Step 9.** Render the base. `kustomize` only prints text. It never talks to a cluster.

```bash
k kustomize base
```

**What you should see**: one long YAML text. If you see an error instead, it names the file. Usually one line has too few or too many spaces.

**Step 10.** Show only the kinds and names. `-E` allows `|`, which means "or".

```bash
k kustomize base | grep -E '^kind:|^  name:'
```

**What you should see**:

```text
kind: ConfigMap
  name: receipt-page-c9tth687t7
kind: Service
  name: receipt
kind: Deployment
  name: receipt
kind: Ingress
  name: receipt
```

(If your text in `index.html` is a little different, the letters at the end are different too.)

**Compare this with the table in Section 3.1. What is missing?**

The worker! You wrote the file, but it is not on the list. Kustomize said nothing. This is the most common mistake with Kustomize, and so we made it on purpose.

**Step 11.** Add one line in `base/kustomization.yaml`, below `ingress.yaml`. The part `resources` now looks like this. Leave the rest of the file as it is.

```yaml
resources:
  - deployment.yaml
  - service.yaml
  - ingress.yaml
  - deployment-worker.yaml
```

**Step 12.** Look again.

```bash
k kustomize base | grep -E '^kind:|^  name:'
```

**What you should see**: five objects now, with `receipt-worker`.

### 6.4 The overlay for production

**Step 13.** Save this as `overlays/production/kustomization.yaml`.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: receipt-prod
resources:
  - ../../base
images:
  - name: nginx
    newTag: 1.26-alpine
  - name: busybox
    newTag: "1.36"
patches:
  - path: size-patch.yaml
```

* `namespace`: put all objects there.
* `resources: ../../base`: two folders up, and then into `base`. This line fetches the handbook.
* `images`: wherever the image `nginx` appears, use this tag. `"1.36"` is in quotes, because without them YAML reads it as a number. A tag must be text.
* `patches`: the list of small changes.

**Step 14.** Save this as `overlays/production/size-patch.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: receipt
spec:
  replicas: 2
  template:
    spec:
      containers:
        - name: receipt
          resources:
            limits:
              memory: 128Mi
```

It says: "Take the Deployment `receipt`. Make two copies. In the container `receipt`, allow more memory." Everything else stays as in the base.

**Step 15.** Render it, and look at some lines.

```bash
k kustomize overlays/production | grep -E 'replicas:|image:|memory:|namespace:'
```

**What you should see**: `replicas: 2` for the web program and `1` for the worker, the images with tags, `128Mi`, and the namespace `receipt-prod` for every object.

### 6.5 The overlay for test

The test environment needs three differences: a newer nginx, no worker, and another host name.

**Step 16.** Save this as `overlays/test/delete-worker.yaml`.

```yaml
# Why: the test environment has no messages, so the worker has nothing to do.
apiVersion: apps/v1
kind: Deployment
metadata:
  name: receipt-worker
$patch: delete
```

Always write such a comment with the reason. In one year, somebody will ask. It may be you.

**Step 17.** Save this as `overlays/test/kustomization.yaml`.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: receipt-test
resources:
  - ../../base
images:
  - name: nginx
    newTag: 1.27-alpine
  - name: busybox
    newTag: "1.36"
patches:
  - path: delete-worker.yaml
  - target:
      kind: Ingress
      name: receipt
    patch: |-
      - op: replace
        path: /spec/rules/0/host
        value: receipt-test.example.com
```

The second patch is a JSON patch. `target` says which object. `op: replace` is the order. The path means: in `spec`, in `rules`, the first entry (`0`), the field `host`. The sign `|-` means that the following lines are one text.

**Step 18.** Render both environments into files.

```bash
k kustomize overlays/test > ../test.yaml
```

```bash
k kustomize overlays/production > ../production.yaml
```

If you see `no matches for Id Deployment.v1.apps/receipt-worker`, the worker is not in the base. Then Step 11 is missing.

**Step 19.** Compare them.

```bash
diff ../production.yaml ../test.yaml
```

**What you should see**: only differences that you *wanted*: the namespaces, `replicas`, the nginx tag, the memory, the host name, and the whole worker, which exists only on the left (`<`). This is a complete list of all differences between the two environments. No other method gives it to you so quickly.

### 6.6 Two mistakes that you should know

**Step 20. A wrong object name.** In `size-patch.yaml`, change the *first* name (under `metadata`) to `recipt`. Save, and render.

```bash
k kustomize overlays/production
```

**What you should see**: an error with `no resource matches strategic merge patch`, and the wrong name `recipt`. This mistake is friendly. It tells you about itself. **Change the name back to `receipt`, and save.**

**Step 21. A wrong container name.** Now change the name *under* `containers` to `reciept`. Save, and render into a new file.

```bash
k kustomize overlays/production > ../mistake.yaml
```

```bash
diff ../production.yaml ../mistake.yaml
```

**What you should see**: no error! But there are new lines:

```text
>       - name: reciept
>         resources:
>           limits:
>             memory: 128Mi
```

and the real container has `64Mi` again. Kustomize found no container with this name. So it thought that you want a *second* one. The cluster would refuse this, because the new container has no image. But if you only read your patch, you do not see the mistake. **You see it in the render.** Change the name back to `receipt`, and save.

**Step 22. Is all well again?** Render once more, and compare.

```bash
k kustomize overlays/production > ../check.yaml
```

```bash
diff ../production.yaml ../check.yaml
```

**What you should see**: nothing. No output means "equal". If you still see lines, one of the two names is still wrong. Do not go on before this is empty.

This little test is also good after you have only tidied up the files.

### 6.7 Into the cluster

**Step 23.** Create a practice cluster.

```bash
kind create cluster --name write
```

**Step 24.** Check that you are in the right place.

```bash
k config current-context
```

**What you should see**: `kind-write`. If the cluster already existed, you may have to run `k config use-context kind-write`.

**Step 25.** Create the two namespaces.

```bash
k create namespace receipt-test
```

```bash
k create namespace receipt-prod
```

If you read `AlreadyExists`, that is fine.

**Step 26.** Ask the cluster to check everything, without storing anything. `-k` means "this is a Kustomize folder".

```bash
k apply -k overlays/test --dry-run=server
```

**What you should see**: one line for each object, with `(server dry run)`. If it says that a namespace is not found, repeat Step 25.

**Step 27.** Now for real. Test comes first, always.

```bash
k apply -k overlays/test
```

```bash
k rollout status deploy/receipt -n receipt-test
```

**What you should see**: `successfully rolled out`. The first time, the image must be downloaded. If it takes longer than two minutes, look with `k get po -n receipt-test`.

**Step 28.** Open a door to it. This command keeps running. **Leave this terminal open.**

```bash
k port-forward svc/receipt 8080:80 -n receipt-test
```

If it says that the Pod is not running, you were a little too fast. Wait for the end of Step 27, and try again. If port 8080 is already in use on your laptop, take another number on the left side, for example `8090:80`, and use it in the next step too.

**Step 29.** In a second terminal:

```bash
curl http://localhost:8080
```

**What you should see**: `Hello from the receipt service`. This one line proves all connections from Section 3.1, except the Ingress. Stop the port-forward in the first terminal with `Ctrl+C`.

**Step 30.** Then production.

```bash
k apply -k overlays/production
```

```bash
k rollout status deploy/receipt -n receipt-prod
```

```bash
k get deploy -n receipt-prod
```

**What you should see**: `receipt` with `2/2`, and `receipt-worker` with `1/1`. If the worker still shows `0/1`, its image is being downloaded. Look again after a moment.

### 6.8 Change something, the careful way

**Step 31.** Change the text in `base/index.html`, and save:

```text
Hello, this is version 2
```

**Step 32.** What would change in the cluster? `diff -k` compares your folder with the running state. It changes nothing.

```bash
k diff -k overlays/test
```

**What you should see**: a *new* ConfigMap with another hash at the end (lines with `+`), and in the Deployment the new name. (A line with `generation` may be there too. Kubernetes counts the changes.) If you see nothing at all, the file is not saved yet.

**Step 33.** Apply it.

```bash
k apply -k overlays/test
```

```bash
k rollout status deploy/receipt -n receipt-test
```

```bash
k get po -n receipt-test
```

**What you should see**: a Pod that is only a few seconds old. You changed one line in a text file, and Kubernetes made a proper rollout. That is the trick with the hash. (The old Pod may still be there for a moment, as `Terminating`.)

**Step 34.** Look at the ConfigMaps.

```bash
k get cm -n receipt-test
```

**What you should see**: two with the name `receipt-page-…`. The old one is still there. This is good for a rollback. `kubectl apply -k` does not delete it. ArgoCD with `prune` removes the old one for you. (`kube-root-ca.crt` belongs to Kubernetes.)

Production still shows the old text, because you have not applied it there. But careful: the base is already changed! The next `apply` for production brings version 2. **A change in the base reaches everybody sooner or later.** So always render all overlays when you have changed the base.

### 6.9 Clean up (later)

**Keep everything for now.** The exercises in Sections 10 and 12 use it. After them:

```bash
kind delete cluster --name write
```

The next command deletes your practice files. If you want to keep them as an example for later, leave it out.

```bash
rm -r ~/write-lab
```

---

### 6.10 Read along: the banking service at Paloma

> **You may skip Sections 6.10 and 6.11 on the first read.** Continue with Section 7.

`mart-banking` has the same structure as your `receipt`. It is only larger.

```text
service/banking/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml              the web program, port 8080
│   ├── deployment-consumer-*.yaml   five workers
│   ├── service.yaml                 ports 80 and 50051
│   └── apisixroute.yaml             the address from outside
└── overlays/
    ├── production/                  two copies, two workers deleted
    ├── sandbox/                     the lab, other host name
    └── partner-production/          a second copy for a partner
```

**1. Look, before you touch anything.**

```bash
cd ~/manifests
ls service/banking/base/ service/banking/overlays/*/
git log --oneline -10 -- service/banking/
```

**2. Render and count.**

```bash
k kustomize service/banking/overlays/production > /tmp/bank-before.yaml
grep -c '^kind:' /tmp/bank-before.yaml
grep image: /tmp/bank-before.yaml
```

The count is `6`: one Service, one web program, three workers, one route. The base has five workers, and production deletes two of them.

**3. Change one thing, and compare.** For example, more memory in `resources-patch.yaml`.

```bash
nano service/banking/overlays/production/resources-patch.yaml
k kustomize service/banking/overlays/production > /tmp/bank-after.yaml
diff /tmp/bank-before.yaml /tmp/bank-after.yaml
k diff -k service/banking/overlays/production
```

If the last command also shows another image tag, then the robot was quicker than you. Fetch its commit first with `git pull --rebase`.

**4. Commit, push, and watch.**

```bash
git add service/banking/overlays/production/resources-patch.yaml
git commit -m "banking: production memory limit 1536Mi"
git pull --rebase
git push
k get app -n argocd | grep banking
k rollout status deploy/mart-banking -n mart-app
```

**Three things in these files that you have not seen yet:**

*The worker needs `command` and `args`.* The same image is used for the web program and for the workers. Only the start is different:

```yaml
command: ["./main"]
args: ["--consumer", "NewUserSyncConsumer"]
```

The Dockerfile says `CMD ["./main"]`, and it has no `ENTRYPOINT`. In Kubernetes, `args` replaces `CMD`. So with `args` alone, `./main` would be gone, and the container would try to start a program with the name `--consumer`. Therefore `command` must be there too.

*The address from outside is an `ApisixRoute`.* This is a CRD of the gateway APISIX:

```yaml
apiVersion: apisix.apache.org/v2
kind: ApisixRoute
metadata:
  name: mart-banking-route
spec:
  ingressClassName: apisix
  http:
    - name: mart-banking-main
      match:
        hosts:
          - paloma.example
        paths:
          - /banking/*
      plugin_config_name: mart-forward-auth
      backends:
        - serviceName: mart-banking
          servicePort: 80
      plugins:
        - name: proxy-rewrite
          enable: true
          config:
            regex_uri:
              - ^/banking/(.*)
              - /$1
```

* `match`: which requests belong to this service.
* `plugin_config_name`: first ask the login service whether this visitor may come in.
* `backends`: where the request goes.
* `proxy-rewrite`: cut off `/banking`. The program itself knows only `/health`, not `/banking/health`.

For the lab, a JSON patch replaces `/spec/http/0/match/hosts` with the host name of the lab. A merge patch would replace the whole list `http`, and the backends would be gone.

*The lab has only one node, and it is almost full.* So the overlay says `maxSurge: 0` and `maxUnavailable: 1`: first stop the old Pod, and then start the new one. For a moment, nobody answers. In a lab, this is acceptable.

### 6.11 Read along: the checklist for a new service

The developers bring a new service, `ledger-report`. It needs twelve steps. The bold ones are the ones that people forget.

1. Create the folders `base`, `overlays/production` and `overlays/sandbox`.
2. Copy the base of a similar service, and change all names. Check with `grep -rn banking service/ledger-report/`. Nothing may be left.
3. Use `ClusterIP` for the Service. A `NodePort` opens a door on every server, and its number must be free.
4. Write the workers with `command` *and* `args`, and with their own labels.
5. **Put every file on the list in `base/kustomization.yaml`.**
6. Write the overlays: image tag, size, host name.
7. Write the ArgoCD application for each environment.
8. **Put the application on the list of applications.** It also has a `kustomization.yaml`. Without this, ArgoCD never hears about the service.
9. Tell the Image Updater which tags it may use: `^latest-[0-9a-f]+$` for production, and `^develop-[0-9a-f]+$` for the lab.
10. **Create the settings in Consul for each environment.** One that is missing in the lab is not visible in Git.
11. Give the code repository a pipeline (Lesson 0013).
12. Render both overlays, read them, commit, push, and watch.

Step 9 needs an explanation. `allowTags` is a pattern (Lesson 0016). It decides which images may come in. Once, the lab had a pattern that allowed `latest-` *and* `develop-`. The rule was "take the newest image". The images from `main` were usually newer. So the lab silently ran the production version, and the developers wondered why their changes never appeared. **One environment, one kind of tag.**

---

## 7. The Files, Line by Line

### 7.1 The Deployment

Look at `base/deployment.yaml` again.

* `metadata.name: receipt`: the name of the object. Patches find it by this name.
* `selector.matchLabels`: "These Pods are mine." It must fit to `template.metadata.labels`. **You can never change it later.** Kubernetes refuses with `field is immutable`. *Immutable* means "cannot be changed".
* `containers[].name`: patches find the container by this name. If you rename it, all old patches add a second container.
* `image: nginx`: without a tag. The overlay adds it.
* `ports[].name: http`: a name for the door. The Service and the probes use it.
* `readinessProbe`: "Can you serve customers?" If not, the Pod gets no visitors, but it is *not* restarted.
* `livenessProbe`: "Are you still alive?" If not, the container is restarted. So it must *not* depend on the database. Otherwise a small problem of the database restarts all programs at the same time.
* `requests`: how much space the scheduler keeps free. `limits`: the upper border. More memory than this, and the container is killed (`OOMKilled`).
* `volumeMounts` and `volumes`: the ConfigMap appears as a file in this folder.

### 7.2 The Service

* `selector: app: receipt`: visitors go to Pods with this label.
* `port: 80`: the port that others call.
* `targetPort: http`: the door at the container. If it does not fit, the visitors read `connection refused`, or an error such as `502` or `503` from the gateway.

### 7.3 The rendered name

```text
kind: ConfigMap
  name: receipt-page-c9tth687t7
```

In your file, you wrote only `receipt-page`. The rest is the hash. In the rendered Deployment, you find the same long name under `volumes`. Kustomize keeps both equal. So always use the short name in your files.

### 🔎 Going deeper (optional, skip on first read): labels for everything

Sometimes you want one label on all objects, such as `team: payments`. An old field for this is `commonLabels`. **Be careful with it.** It writes the label also into the `selector`. The selector of an existing Deployment cannot be changed. So the next sync fails.

The newer way leaves the selectors alone:

```yaml
labels:
  - pairs:
      team: payments
    includeSelectors: false
```

Two more tools that you may see one day:

* `components`: an optional building block that several overlays can use, for example "add a rule for maintenance".
* `replacements`: copies a value from one object into another one. It replaces the old field `vars`.

Also old: `patchesStrategicMerge`. Write `patches` with `path` instead. `kustomize edit fix` can change old files for you. Render before and after, and compare. Nothing may be different.

### 🔎 Going deeper (optional, skip on first read): reference for all kinds of objects

These blocks are a dictionary, not a text. Look something up when you need it.

**Deployment**

```text
FIELD: Deployment.spec.selector.matchLabels & .spec.template.spec.containers[*].command/.args
TYPE: Map of Strings (`matchLabels`) / Array of Strings (`command`, `args`)
MEANING: `matchLabels` defines which Pods this Deployment owns (immutable after creation!); `command` overrides image `ENTRYPOINT` and `args` overrides image `CMD`.
EXPECTED VALUES: `matchLabels` must match `template.metadata.labels`. If image only has `CMD ["./main"]` (no `ENTRYPOINT`), `args` alone replaces `./main`!
EXAMPLE:
  selector:
    matchLabels:
      app: mart-banking
  ...
  command: ["./main"]
  args: ["--consumer", "NewUserSyncConsumer"]
WHY IT EXISTS: Prevents controllers from adopting unrelated Pods (`selector`) and lets one binary image run multiple worker modes (`command` + `args`).
OPERATIONAL USE: Always set `command: ["./main"]` alongside `args:` for Go consumer deployments, and never modify `matchLabels` on an existing Deployment.
OUTPUT INTERPRETATION: `field is immutable` on ArgoCD sync = someone tried changing `matchLabels` (e.g. via `commonLabels`); `exec: "--consumer": executable file not found` = missing `command: ["./main"]`.
TROUBLESHOOTING: Changing `matchLabels` requires deleting and recreating the Deployment (or using `labels: includeSelectors: false` in Kustomize).
RELATED FIELDS: Deployment.spec.template.metadata.labels, Deployment.spec.strategy.rollingUpdate
```

```text
FIELD: Deployment.spec.template.spec.containers[*].readinessProbe vs .livenessProbe
TYPE: Probe Object (`httpGet` / `tcpSocket` / `exec`, `periodSeconds`, `failureThreshold`)
MEANING: `readinessProbe` decides whether the Pod receives Service traffic (added/removed from `EndpointSlices`); `livenessProbe` decides whether kubelet kills and restarts the container.
EXPECTED VALUES: `periodSeconds: 5–10`, `timeoutSeconds: 1–3`, `failureThreshold: 3`.
EXAMPLE:
  readinessProbe:
    httpGet:
      path: /health
      port: 8080
    periodSeconds: 5
WHY IT EXISTS: Protects customers from requests hitting warming-up or dependency-broken Pods (`readiness`), and recovers deadlocked processes (`liveness`).
OPERATIONAL USE: Keep `livenessProbe` checking only process health (`/livez`), reserving DB/NATS dependency checks for `readinessProbe` (`/health`).
OUTPUT INTERPRETATION: Failing `readinessProbe` produces `0/1 Running` + `Endpoints: <none>`; failing `livenessProbe` produces climbing `RESTARTS` and `Exit Code 143/137`.
TROUBLESHOOTING: Making `livenessProbe` fail whenever NATS/Postgres blips triggers cluster-wide restart storms (as happened with `sales-profit` consumer!).
RELATED FIELDS: startupProbe, terminationGracePeriodSeconds, EndpointSlice
```

**Service**

```text
FIELD: Service.spec.ports[*].port, .targetPort, .nodePort & .spec.type
TYPE: Integer (`port`, `targetPort`, `nodePort`) / String (`type`)
MEANING: `port` is the virtual Service port callers connect to (`80`); `targetPort` is the container port inside the Pod (`8080`); `nodePort` (`30000–32767`) opens a cluster-wide node port; `type` is `ClusterIP`, `NodePort`, or `LoadBalancer`.
EXPECTED VALUES: `type: ClusterIP` (internal/APISIX default) or `NodePort` (`30000–32767`, must be unique cluster-wide!).
EXAMPLE:
  type: ClusterIP
  ports:
    - name: http
      port: 80
      targetPort: 8080
WHY IT EXISTS: Decouples stable client ports (`http://mart-banking:80`) from internal container listening ports (`8080`) and ephemeral Pod IPs.
OPERATIONAL USE: Check `k describe svc <name> -n mart-app | grep -E 'TargetPort|Endpoints'` on every 502/503 outage.
OUTPUT INTERPRETATION: `Endpoints: <none>` = selector mismatch or `0/1` unready Pods; `Connection refused` directly to Service = `targetPort` mismatch.
TROUBLESHOOTING: Converting `NodePort` to `ClusterIP` in an overlay MUST remove `nodePort` from **every** item in `ports[]`, or API Server rejects with `Forbidden`.
RELATED FIELDS: Service.spec.selector, Service.spec.externalTrafficPolicy, EndpointSlice
```

**Ways from outside: HTTPRoute, Ingress, ApisixRoute**

```text
FIELD: HTTPRoute.spec.parentRefs & .spec.rules (Gateway API v1.0 and newer, installed separately as CRDs) vs Ingress & ApisixRoute
TYPE: Arrays of Objects (`parentRefs`, `hostnames`, `rules` -> `matches`, `backendRefs`)
MEANING: Gateway API (`HTTPRoute` under `gateway.networking.k8s.io/v1`) is the upstream successor to `Ingress` (`networking.k8s.io/v1`), separating cluster `Gateway` infrastructure from per-service routing rules (`HTTPRoute`), analogous to `ApisixRoute`.
EXPECTED VALUES: `parentRefs` points to a `Gateway` name/namespace; `rules[*].matches` defines paths/headers; `backendRefs` points to Service name and `port` (NOT `targetPort`).
EXAMPLE:
  apiVersion: gateway.networking.k8s.io/v1
  kind: HTTPRoute
  spec:
    parentRefs:
    - name: main-gateway
      namespace: apisix
    hostnames: ["paloma.example"]
    rules:
    - matches:
      - path: { type: PathPrefix, value: /banking }
      backendRefs:
      - name: mart-banking
        port: 80
WHY IT EXISTS: Replaces vendor-specific Ingress annotations (`nginx.ingress.kubernetes.io/*`) with portable, role-oriented routing APIs; in Paloma today, `ApisixRoute` (`apisix.apache.org/v2`) plays this role for APISIX.
OPERATIONAL USE: Inspect `status.parents[*].conditions` (`Accepted`, `ResolvedRefs`) on `HTTPRoute` (or `Events` on `ApisixRoute`/`Ingress`) when external HTTP returns 404/503.
OUTPUT INTERPRETATION: `ResolvedRefs: False` = backend Service missing or wrong port; `Accepted: False` = host/Gateway attachment rejected.
TROUBLESHOOTING: Always verify whether a controller (`apisix-ingress-controller` or Gateway controller) is actually running—an `Ingress`/`HTTPRoute` YAML object alone routes nothing without a controller!
RELATED FIELDS: GatewayClass, Gateway, Ingress.spec.ingressClassName, ApisixRoute.spec.http
```

**ConfigMap**

```text
FIELD: ConfigMap.data & .immutable (v1)
TYPE: Map of String->String (`data`) / Boolean (`immutable`, GA K8s v1.21+)
MEANING: Stores non-sensitive configuration key-value pairs or whole config files mounted as env vars (`envFrom`) or files (`volumes`); `immutable: true` locks contents permanently.
EXPECTED VALUES: Plain UTF-8 strings (`data`); `immutable: true` or `false` (default `false`).
EXAMPLE:
  apiVersion: v1
  kind: ConfigMap
  metadata:
    name: banking-config
  immutable: true
  data:
    APP_ENV: "production"
WHY IT EXISTS: Separates configuration from container images, and `immutable: true` protects clusters from accidental edits while cutting API Server watch load.
OPERATIONAL USE: Remember: env-var ConfigMaps **do NOT update** inside running Pods on change (restart Pod or use `configMapGenerator` hash); volume-mounted ConfigMaps update after ~60s kubelet sync (unless `subPath` was used!).
OUTPUT INTERPRETATION: Missing ConfigMap produces `CreateContainerConfigError` in Pod status.
TROUBLESHOOTING: Never store passwords or `<consul-token>` inside a ConfigMap; if `immutable: true` must change, create a new ConfigMap name (which Kustomize `configMapGenerator` does automatically).
RELATED FIELDS: Pod.spec.containers[*].envFrom, Pod.spec.volumes[*].configMap, Kustomize configMapGenerator
```

**Secret**

```text
FIELD: Secret.type, .data (base64) vs .stringData, & .immutable (v1)
TYPE: String (`type`), Map (`data`/`stringData`), Boolean (`immutable`)
MEANING: Holds sensitive credentials (`gitlab-regcred`, DB passwords, TLS keys). Values in `data` MUST be base64-encoded; `stringData` is write-only convenience plaintext converted to `data` by the API Server.
EXPECTED VALUES: `Opaque` (default), `kubernetes.io/dockerconfigjson` (`imagePullSecrets`), `kubernetes.io/tls` (`tls.crt` + `tls.key`).
EXAMPLE:
  apiVersion: v1
  kind: Secret
  metadata:
    name: banking-consul
  type: Opaque
  stringData:
    CONSUL_TOKEN: "<consul-token>"
WHY IT EXISTS: Isolates credentials from Pod specs and enables Kubernetes RBAC restrictions (`can-i get secrets`) + etcd Encryption at Rest.
OPERATIONAL USE: Always remember **base64 is encoding, NOT encryption!** Never commit plaintext Secrets into `~/manifests`—use External Secrets Operator, Sealed Secrets, or Consul/Vault instead.
OUTPUT INTERPRETATION: Missing `gitlab-regcred` causes `ImagePullBackOff` (`unauthorized`); missing env Secret causes `CreateContainerConfigError`.
TROUBLESHOOTING: Ensure base64 strings have no trailing newline (`echo -n val | base64 -w0`); inspect RBAC with `k auth can-i get secrets --as=...`.
RELATED FIELDS: Pod.spec.imagePullSecrets, Kustomize secretGenerator, RBAC Role
```

**HorizontalPodAutoscaler** (automatic number of copies, Lesson 0012)

```text
FIELD: HorizontalPodAutoscaler.spec.scaleTargetRef, .minReplicas/.maxReplicas, & .metrics
TYPE: Object (`scaleTargetRef`), Integers (`minReplicas`/`maxReplicas`), Array (`metrics`)
MEANING: Automatically scales a Deployment/StatefulSet's `.spec.replicas` up and down between `minReplicas` and `maxReplicas` based on observed CPU, memory, or custom metrics (`autoscaling/v2`).
EXPECTED VALUES: `apiVersion: autoscaling/v2` (replaced removed `v2beta1`/`v2beta2` in K8s v1.25–1.26!); `averageUtilization: 70` (percentage of container `requests.cpu`!).
EXAMPLE:
  apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  spec:
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: mart-banking
    minReplicas: 2
    maxReplicas: 4
    metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
WHY IT EXISTS: Absorbs traffic spikes automatically without manually editing `replicas` at 3 a.m.
OPERATIONAL USE: Requires **Metrics Server** AND container `.resources.requests` set; pair with ArgoCD `ignoreDifferences` on `/spec/replicas` so ArgoCD doesn't fight the HPA!
OUTPUT INTERPRETATION: `TARGETS: <unknown>/70%` in `k get hpa` means Metrics Server is unreachable OR the Deployment lacks `resources.requests.cpu`.
TROUBLESHOOTING: With required `podAntiAffinity` across 4 eligible worker nodes (`knode-02..05`), setting `maxReplicas: 6` leaves Pods 5 and 6 stuck `Pending` forever!
RELATED FIELDS: Deployment.spec.replicas, container.resources.requests, ArgoCD ignoreDifferences
```

**Kustomization**

```text
FIELD: Kustomization.resources, .images, .patches, .configMapGenerator, .components, .replacements
TYPE: Arrays of Strings/Objects (`kustomize.config.k8s.io/v1beta1`)
MEANING: `resources` lists base files/folders to load; `images` swaps image names/tags; `patches` applies Strategic Merge or JSON6902 diffs; `generators` create hashed ConfigMaps/Secrets; `components` include reusable optional features; `replacements` copy values between fields.
EXPECTED VALUES: Every file in `base/` must appear in `resources:`; overlays reference `../../base`; use `patches:` (not deprecated `patchesStrategicMerge:`).
EXAMPLE:
  apiVersion: kustomize.config.k8s.io/v1beta1
  kind: Kustomization
  resources:
  - ../../base
  images:
  - name: git.paloma.example:5050/mart/banking
    newTag: latest-e2b1dff5
  patches:
  - path: resources-patch.yaml
WHY IT EXISTS: Composes environment-specific manifests cleanly without duplicating base YAML or introducing brittle text-templating syntax.
OPERATIONAL USE: Always inspect the final result with `k kustomize overlays/<env>`—unlisted files in `base/` are silently ignored!
OUTPUT INTERPRETATION: Deprecation warnings mentioning `patchesStrategicMerge` or `commonLabels` mean upgrade to `patches:` and `labels: includeSelectors: false` (`kustomize edit fix`).
TROUBLESHOOTING: If a patch "does nothing", verify `metadata.name`, `kind`, `namespace`, and container `name:` match `base/` identically.
RELATED FIELDS: ArgoCD Application.spec.source.path, kubectl diff -k
```

**Image Updater**

```text
FIELD: ImageUpdater CR (`images[].allowTags`, `updateStrategy`) & Legacy App Annotations
TYPE: CRD Spec (`argocd-image-updater.argoproj.io/v1alpha1`) / String Annotations (`argocd-image-updater.argoproj.io/image-list`)
MEANING: Instructs ArgoCD Image Updater which container registry tags are eligible for an environment (`allowTags`), how to rank them (`newest-build` vs `semver`), and where to commit the `newTag` (`write-back-method: git`).
EXPECTED VALUES: `allowTags: regexp:^latest-[0-9a-f]+$` (prod) vs `regexp:^develop-[0-9a-f]+$` (lab); `updateStrategy: newest-build` (for commit-SHA tags!).
EXAMPLE:
  # Old annotation style. The current version reads it only if an ImageUpdater object selects the app with useAnnotations: true:
  argocd-image-updater.argoproj.io/image-list: banking=git.paloma.example:5050/mart/banking
  argocd-image-updater.argoproj.io/banking.allow-tags: regexp:^latest-[0-9a-f]+$
  argocd-image-updater.argoproj.io/banking.update-strategy: newest-build
  argocd-image-updater.argoproj.io/write-back-method: git:secret:argocd/git-creds
WHY IT EXISTS: Automates continuous image tag promotion into `~/manifests` while preserving full Git commit history and environment boundaries.
OPERATIONAL USE: Inspect `k get imageupdaters -A` and `k logs deploy/argocd-image-updater-controller -n argocd` whenever a new CI build fails to deploy.
OUTPUT INTERPRETATION: `no available image found` = no tag in registry matches `allowTags` regex yet; `Access denied` = registry pull secret/PAT lacks `read_registry`.
TROUBLESHOOTING: Never allow both `latest-*` and `develop-*` in the lab `allowTags` regex—`newest-build` will deploy production code into dev whenever `main` builds more recently!
RELATED FIELDS: Kustomization.images[].newTag, Application.spec.source.targetRevision
```

---

## 8. What Can You Change?

"Blast radius" means: how much breaks if this value is wrong?

| Setting | Where | Blast radius |
| :--- | :--- | :--- |
| `replicas` | Overlay | **Low.** But if each Pod needs its own node, more copies than nodes stay `Pending`. |
| `requests`, `limits` | Overlay | **Medium.** Memory limit too small: `OOMKilled`. Requests too large: `Pending`. |
| Probes | Base | **High.** A wrong path breaks all environments at once. |
| `selector.matchLabels` | Base | **High.** Cannot be changed. The Deployment must be deleted and created again. |
| Name of a container | Base | **High.** All patches for it miss their target. |
| `targetPort` | Base | **High.** No visitor gets through. |
| `images.newTag` | Overlay | Belongs to the Image Updater. It overwrites your change. |
| `$patch: delete` | Overlay | **Medium.** ArgoCD with `prune` really deletes the object. |
| `allowTags` | Image Updater | **Critical.** Wrong builds are installed. |

---

## 9. Troubleshooting

### Story 1: "I pushed a new worker, but it does not exist"

**What you see.** The file is in Git. ArgoCD says `Synced`. But there is no Pod.

**What is happening.** The file is not on the list in `base/kustomization.yaml`. For Kustomize, it does not exist. So ArgoCD is satisfied: the cluster is equal to the render.

**How to find it.**

```bash
k kustomize overlays/production | grep '^  name:'
```

If the name is missing here, the list is the problem. If the name is here, look at ArgoCD.

**The fix.** Add the file under `resources:`, render again, and push.

**How to avoid it.** After every new file, count: `k kustomize overlays/production | grep -c '^kind:'`. The number must be one higher than before.

### Story 2: "The Pod is healthy, but the gateway says 503"

**What you see.** `1/1 Running`. The program answers with `port-forward` directly to the Pod. But visitors get `503`.

**What is happening.** The Service knocks on the wrong door. The container listens on 8080, and the Service has `targetPort: 80`.

**How to find it.**

```bash
k describe svc mart-pay-beta-provider -n mart-app | grep -E 'TargetPort|Endpoints'
```

You see `TargetPort: 80/TCP`. And the Deployment says `containerPort: 8080`.

**The fix.** Correct `targetPort` in the base, render, and push.

**How to avoid it.** Give the port a name in the Deployment, and use the name in the Service. Then there is only one number.

### Story 3: "We changed the base, and only the partner broke"

**What you see.** Somebody adds a second port to the Service in the base. Production works. But the overlay `partner-production` cannot be synced any more: `spec.ports[1].nodePort: Forbidden: may not be used when type is 'ClusterIP'`.

**What is happening.** The base uses `NodePort`. The partner overlay changes it to `ClusterIP`. In a `ClusterIP` Service, no `nodePort` may be left. So a JSON patch removes it, at `/spec/ports/0/nodePort`. But `0` is only the *first* port. The new port has the number `1`. Nobody removes its `nodePort`.

**How to find it.** The error names the exact place: `ports[1]`.

**The fix.** Add a second order to the patch: `op: remove`, `path: /spec/ports/1/nodePort`. Even better: write `ClusterIP` into the base, if nobody needs the `NodePort`. Then the patch is not needed at all.

**How to avoid it.** After each change in the base, render **every** overlay. And let the pipeline do this check for you.

### If you see this, look there

| What you see | What it means, and what to do |
| :--- | :--- |
| `no resource matches strategic merge patch` | A name in the patch does not exist in the base |
| A patch "does nothing" | Is it on the list `patches`? Is the container name right? Look at the render. |
| `spec.template.spec.containers[1].image: Required value` | A wrong container name in a patch has added a second container |
| `field is immutable` | Somebody changed `matchLabels`, perhaps with `commonLabels` |
| `ComparisonError` in ArgoCD | Render on your laptop. You see the same error, but quicker. |
| `ImagePullBackOff` | The tag does not exist, or the password for the registry is missing |
| `exec: "--consumer": executable file not found` | `command` is missing above `args` |
| `CreateContainerConfigError` | A variable needs a ConfigMap or Secret that does not exist |
| `404` from the gateway | Host or path does not fit to the route |
| `401` from the gateway | The login check works. The visitor is not logged in. |

---

## 9a. AI → Human Translator

AI assistants often write one long line. **Do not type the AI commands.** Read them, and compare them with the human version.

Signs that you may meet: `;` means "and then run the next command". `&&` means "only if the one before worked". `for f in …; do …; done` repeats something for every file. `2>/dev/null` throws error messages away.

### 9a.1 Reading a Service Directory in a `for` Loop
**AI command (for reading, not typing):**
```bash
for f in service/pay-beta-provider/base/*.yaml; do echo "=== $f"; cat "$f"; done; echo; ls service/pay-beta-provider/overlays/*; echo; git show --stat HEAD; git show HEAD | head -150; echo; git branch -a --contains HEAD; git log --oneline -3 origin/develop 2>/dev/null
```
**Human version (inspect structure, then read the merged render!):**
1. Enter service folder and list base + overlays:
   ```bash
   cd ~/manifests/service/pay-beta-provider
   ```
   ```bash
   ls base overlays/*
   ```
2. Render the live production result directly:
   ```bash
   k kustomize overlays/production
   ```

### 9a.2 Rendering While Filtering Out Tokens
**AI command (for reading, not typing):**
```bash
cd /home/you/manifests; kubectl kustomize service/pay-nova/overlays/sandbox 2>&1 | grep -v -iE 'password|secret|token' ; echo ----; cat argocd/environments/lab/apps/sandbox-mart-pay-nova-provider.app.yaml
```
**Human version (2 clean steps):**
```bash
k kustomize ~/manifests/service/pay-nova/overlays/sandbox | grep -v -i token
```
```bash
cat ~/manifests/argocd/environments/lab/apps/sandbox-mart-pay-nova-provider.app.yaml
```

### 9a.3 Listing All Sandbox & Production Apps + Paths
**AI command (for reading, not typing):**
```bash
cd /home/you/manifests; echo "=== sandbox apps ==="; ls argocd/environments/sandbox/apps/ 2>&1; echo; echo "=== production apps ==="; ls argocd/environments/production/apps/ 2>&1; echo; echo "=== targetRevisions sandbox ==="; grep -rn "targetRevision\|repoURL\|path:" argocd/environments/sandbox/ 2>&1 | head -80
```
**Human version:**
```bash
ls ~/manifests/argocd/environments/*/apps/
```
```bash
grep -rn 'path:' ~/manifests/argocd/environments/sandbox/apps/
```

### 9a.4 Stash-Render-Pop One-Liner for "Byte-Identical" Check
**AI command (for reading, not typing):**
```bash
git stash -u -q && kubectl kustomize ... > before.yaml; git stash pop -q && ...
```
**Human version**: Follow Section 6.10, numbers 2 and 3 (render `/tmp/before.yaml` before editing, edit, render `/tmp/after.yaml`, run `diff`), or put your change aside with `git stash` (Lesson 0021, Section 6.9).

---

## 10. Callouts

### ⚠️ Exam Alert

* `selector.matchLabels` must fit to the labels in the template, and it can never be changed.
* `command` replaces the `ENTRYPOINT` of the image. `args` replaces its `CMD`.
* A failed readiness probe takes the Pod out of the Service. A failed liveness probe restarts the container.
* `k kustomize DIR` only prints. `k apply -k DIR` sends it to the cluster.

### 🧠 Retrieval Practice

Answer without looking.

1. Which names connect Ingress, Service, Pod and ConfigMap?
2. How does Kustomize know which container a patch means?
3. Why do new Pods start when you change `index.html` and apply?

### ⚡ Common Mistake

* Writing a new file, and forgetting the list.
* Changing `newTag` by hand. The robot overwrites it.
* Changing the base, and rendering only one overlay.
* Reading only the patch, and not the render.

### 📋 Key Concept

**The render is the truth.** Your files are only the way to it. Render, compare, push, watch — in this order, every time.

### 💡 Pro Tip

Write a comment with the reason into every patch. "Two copies" everybody can see. "Two copies, because one node may fail" helps the next person.

### 🔬 Hands-On Exercise

Use your folder `~/write-lab/receipt`, and the cluster `write` for number 5. If the cluster is gone, repeat Steps 23 to 30.

1. The team wants *three* copies in production. Change it. Show with `diff` that nothing else changes.
2. Every environment needs a variable `LOG_LEVEL` with the value `info` in the web program. In which folder do you write it?
3. In test, the value should be `debug`. Write a patch for it.
4. Render both overlays, and check the variable with one `grep`.
5. Bring it into the test namespace, and prove that the variable arrived in the container.

**Answers**:

1. First render the state *before* your change: `k kustomize overlays/production > ../before.yaml`. Write `replicas: 3` in `size-patch.yaml`. Then `k kustomize overlays/production > ../after.yaml`, and `diff ../before.yaml ../after.yaml`. Only one line is different.
2. In `base/deployment.yaml`, in the container, at the same level as `image`: `env:`, and below it an entry with `name: LOG_LEVEL` and `value: info`.
3. A new file `overlays/test/log-patch.yaml`. It looks like `size-patch.yaml`, but without `replicas` and `resources`. Under the container name, it has `env` with the value `debug`. Then add `- path: log-patch.yaml` to the list `patches`. Did you forget the list? Then you still see `info`.
4. `k kustomize overlays/test | grep -A 1 LOG_LEVEL`, and the same for production.
5. `k apply -k overlays/test`, then `k rollout status deploy/receipt -n receipt-test`, then `k exec deploy/receipt -n receipt-test -- printenv LOG_LEVEL`. If it still prints the old value or nothing, wait a few seconds. The old Pod may have answered.

---

## 11. Cheat Sheet

| Goal | Human-Way Command / File |
| :--- | :--- |
| Render overlay safely | `k kustomize service/banking/overlays/production` |
| List objects in render | `k kustomize ... \| grep -E '^kind:\|^  name:'` |
| Check rendered images | `k kustomize ... \| grep image:` |
| Verify edits locally | Render `before.yaml` → edit → render `after.yaml` → `diff` |
| Preview against live cluster | `k diff -k service/banking/overlays/production` |
| Change shared across all envs | `service/<svc>/base/` |
| Single-env field override | `overlays/<env>/` (`patches: - path: ...`) |
| Remove base object in one env | `$patch: delete` stub |
| Edit CRD lists / indexed items | JSON6902 patch (`target:` + `op: replace/remove`) |
| Auto-restart Pods on config edit | `configMapGenerator` / `secretGenerator` |
| Image tag promotion | Managed by Image Updater (`allowTags` + `newest-build`) |
| Runtime app config change | Consul KV (`production/config/<svc>.yaml`) + `k rollout restart` |
| Add a brand-new service | `base` + `overlays` + `.app.yaml` + `apps/kustomization` + `ImageUpdater` + Consul + CI |
| Check ArgoCD & Pod status | `k get app -n argocd \| grep X` → `k get po -n mart-app \| grep X` |
| Count the objects | `k kustomize DIR \| grep -c '^kind:'` |
| Check with the cluster, store nothing | `k apply -k DIR --dry-run=server` |

---

## 12. Exercises

### A. Knowledge check

1. What belongs into the base, and what belongs into an overlay? Give one example for each.
2. Why do we use a JSON patch for the host name, and a merge patch for the memory?
3. Why does a generator add a hash to the name of a ConfigMap?
4. You repair a fault in the newest version only. What can happen when you must go back one version? (Section 3.5)

### B. Predict before you run

1. You create `base/pdb.yaml`, but you forget the list. What does `k kustomize overlays/production | grep PodDisruptionBudget` print?
2. You change `app: receipt` to `app: receipts` in `matchLabels` and in the labels of the template. The Deployment is already running. What does `k apply` say?

### C. Read this file

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ledger-consumer
spec:
  selector:
    matchLabels:
      app: ledger-consumer
  template:
    metadata:
      labels:
        app: ledger-consumer
    spec:
      containers:
        - name: ledger-consumer
          image: registry.example.com/ledger:latest-a1b2c3d4
          args: ["--consumer", "LedgerSyncConsumer"]
```

The Dockerfile has `CMD ["./main"]` and no `ENTRYPOINT`. (Look at `args` in the Exam Alert if you skipped Section 6.10.)

1. What happens when the container starts?
2. Which line is missing?

### D. Troubleshooting

The pipeline has pushed the image `ledger-report:develop-88f12aa0`. But the lab never installs it. The robot from Section 3.4, the Image Updater, has a rule: it may only use tags that fit to the pattern `^latest-[0-9a-f]+$`. Its log says `no available image found`.

* Hint 1: read the pattern slowly, and then the tag. (`^` is the beginning, `$` is the end.)
* Hint 2: from which branch do the images for the lab come?

### E. Challenge

Write a third overlay, `overlays/demo`, for a presentation: the namespace is `receipt-demo`, nginx has the tag `1.27-alpine`, there is no worker, and the page shows the text `Welcome to the demo`. The page in the base must stay as it is.

Hint: a generator in an overlay can replace the one from the base. It needs one more line: `behavior: replace`.

### F. Can you do this now?

* [ ] I can name the files that a service needs.
* [ ] I can write a base and two overlays.
* [ ] I always look at the render.
* [ ] I know when to use a merge patch, and when a JSON patch.
* [ ] I can explain the way from `git push` to the new Pod.
* [ ] I know where people forget a list.

### Quiz

**Question 1.** You add `deployment-report.yaml` to `base/` and push it. ArgoCD says `Synced`, but nothing new runs. Why?
* A) ArgoCD must be refreshed.
* B) The file is not on the list `resources` in `base/kustomization.yaml`.
* C) A worker needs a Service first.
* D) The Image Updater must first write a tag.

**Question 2.** Only the lab should use another host name in an `ApisixRoute` (a CRD). What is the best way?
* A) A merge patch with only the new host
* B) A JSON patch in the overlay of the lab, which replaces exactly this place in the list
* C) Change the host name in the base
* D) `k edit` in the lab

**Question 3.** A patch should give the container more memory. The render shows *two* containers now, and one has no image. What happened?
* A) Kustomize has a fault.
* B) The container name in the patch does not fit to the base.
* C) `replicas` is 2.
* D) The image tag is missing in the overlay.

---

### Answer Key

**A1.** Into the base: what is the same everywhere, for example the port or the health check. Into the overlay: what is different, for example the number of copies.

**A2.** The memory belongs to a container, and Kubernetes finds containers in the list by their names. So a merge patch works well. For the rules of an Ingress there is no such name rule. A merge patch would replace the whole list. The JSON patch changes exactly one place.

**A3.** So that a changed content leads to a new name. The name is in the Pod template, so the template changes, and Kubernetes starts new Pods with the new content.

**A4.** The old fault comes back, because the older version never got the repair. Repair every version that still runs, or that you may go back to.

**B1.** Nothing. Kustomize does not read files that are not on the list, and it gives no warning.

**B2.** An error with `field is immutable`. The selector of a Deployment cannot be changed. You would have to delete the Deployment and create it again. That means a short break.

**C1.** It fails with something like `exec: "--consumer": executable file not found in $PATH`. `args` has replaced `CMD`, so `./main` is gone.

**C2.** `command: ["./main"]`, directly above `args`.

**D.** The pattern allows only tags that begin with `latest-`. The images for the lab come from the branch `develop`, and their tags begin with `develop-`. Correct it to `^develop-[0-9a-f]+$`. Do not allow both.

**E.** Create `overlays/demo/index.html` with the text. Copy `delete-worker.yaml` from the folder `test` into the new folder. Then write `overlays/demo/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: receipt-demo
resources:
  - ../../base
images:
  - name: nginx
    newTag: 1.27-alpine
configMapGenerator:
  - name: receipt-page
    behavior: replace
    files:
      - index.html
patches:
  - path: delete-worker.yaml
```

Check it with `k kustomize overlays/demo | grep -A 1 index.html`. You should see your new text.

**Quiz 1: B.** The render does not contain the file. So for ArgoCD, there is nothing to do.
* *Why not A?* A refresh renders the same list again.
* *Why not C?* A worker needs no Service.
* *Why not D?* The Image Updater changes only tags. It never adds files.

**Quiz 2: B.** It changes exactly one place, and only in the lab.
* *Why not A?* For a CRD, the merge patch usually replaces the whole list. The other settings of the route would be gone.
* *Why not C?* Then production has the wrong host name too.
* *Why not D?* It is not in Git. ArgoCD takes it back.

**Quiz 3: B.** Kustomize found no container with this name, and so it added one.
* *Why not A?* It did what the patch says.
* *Why not C?* `replicas` is the number of Pods, not of containers in a Pod.
* *Why not D?* A missing tag does not create a second container.

---

## Where to go next

You have finished the part about daily tools. **Lesson 0025** asks the next question: who creates the servers, networks and clusters themselves? One answer is Terraform. There, you will meet an idea again that you already know well: write down what you want, look at the difference, and then apply it.

## Further reading

* Kubernetes documentation: "Declarative Management of Kubernetes Objects Using Kustomize" (kubernetes.io/docs).
* Brendan Burns, Joe Beda, Kelsey Hightower: *Kubernetes: Up and Running*, the chapter "Organizing Your Application".
* Nigel Poulton: *The Kubernetes Book*, the chapters about Deployments and ConfigMaps.
