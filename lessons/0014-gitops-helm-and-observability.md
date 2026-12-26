# Lesson 0014: Kustomize, Helm, GitOps With ArgoCD, and Observability

---

## Before you start

**What you will be able to do after this lesson**

* Describe one application for several environments without copying YAML.
* Install and upgrade ready-made software with Helm, and see in advance what will change.
* Explain GitOps, and watch a tool repair a cluster by itself.
* Read the two most important words in ArgoCD: *Synced* and *Healthy*. They do not mean the same.
* Say what metrics, logs and traces are for, and why an alert must reach a person.

**Read these lessons first**

* Lesson 0013 (CI/CD). This lesson starts where that one ends: a tested image is in the registry.
* Lesson 0004 (your first app) and Lesson 0007 (Deployments and probes).
* Lesson 0009 (Services) helps with the monitoring part.

**What you need on your laptop**: Docker, `kind` and `kubectl`. For one part you also need Helm. The free install guide is at `helm.sh/docs/intro/install`.

On Windows, use a WSL terminal, as in the earlier lessons. On macOS, all commands work in the normal Terminal.

**How to read this lesson.** It contains four topics: Kustomize, Helm, GitOps and observability. Do not read them all at once. Here is a plan:

1. **First sitting (Kustomize):** Sections 1, 2 and 3.1. Then do Part A in Section 6.
2. **Second sitting (Helm):** Section 3.2. Then do Part B.
3. **Third sitting (GitOps):** Sections 3.3 and 3.4. Then do Part C.
4. **Fourth sitting (seeing inside):** Section 3.5. Then do Part D, and read Section 7.4 and the stories in Section 9.

Blocks marked "🔎 Going deeper" and the long Part E are for a second reading. The exercises do not need them.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Manifest** | A YAML file that describes something Kubernetes should run. |
| **Kustomize** | A tool that takes a basic set of YAML files and applies small changes for each environment. |
| **Base / overlay** | The shared files / the small differences for one environment. |
| **Helm** | A package manager for Kubernetes, like an app store for clusters. |
| **Chart** | A Helm package: templates plus default settings. |
| **Release** | One installed copy of a chart. |
| **Render** | Fill in all settings and produce the final YAML. |
| **GitOps** | Git holds the wanted state, and a tool makes the cluster match it. |
| **ArgoCD** | A popular GitOps tool that runs inside the cluster. |
| **Sync** | Make the cluster match Git. |
| **Drift** | The cluster and Git are different, usually because of a manual change. |
| **Observability** | Being able to understand from the outside what happens inside a system. |
| **Metric** | A number measured again and again over time. |
| **Log** | A line of text that a program writes about an event. |
| **Trace** | The complete journey of one request through several programs. |
| **Alert** | A message to a person: "something needs you now". |

---

## 1. What Is It?

Think of a restaurant with several branches.

* There is an official **recipe book**. If a dish is not in the book, it is not on the menu.
* Each branch may make **small changes**: less spice here, bigger portions there.
* For some dishes the restaurant buys a **meal kit** from another company. It only fills in an order slip: "four portions, extra sauce".
* The **head chef** walks around all day and compares every plate with the book. If a plate is different, the chef corrects it.
* The kitchen has **thermometers, a logbook and a smoke alarm**.

Now translate this to Kubernetes:

```
┌───────────────────────────────────────────────────────────────────────┐
│  Restaurant                          Kubernetes                       │
│                                                                       │
│  Recipe book                   =     Git repository with the YAML     │
│  Standard dish + local change  =     Kustomize: base + overlay        │
│  Meal kit + order slip         =     Helm: chart + values.yaml        │
│  Head chef who checks plates   =     ArgoCD (GitOps)                  │
│  Thermometer, logbook, alarm   =     Observability                    │
└───────────────────────────────────────────────────────────────────────┘
```

Each line pairs a kitchen idea with its technical name. When a term feels strange later, come back to this picture.

So this lesson answers four questions:

1. How do I describe my own application for many environments? **Kustomize.**
2. How do I install large software that others wrote? **Helm.**
3. How does the description reach the cluster, and stay correct? **GitOps with ArgoCD.**
4. How do I know what is really happening? **Observability.**

> 🔎 **Going deeper (optional, skip on first read): what belongs to Kubernetes itself?**
>
> Kubernetes itself contains only a few of these parts:
>
> * Kustomize is built into `kubectl` (`kubectl apply -k`).
> * The `kubelet`, the agent on every node, keeps container logs in `/var/log/pods`.
> * The `kubelet` contains **cAdvisor** (Container Advisor). It measures the CPU and memory of containers.
> * **Metrics Server** is an official add-on. It feeds `kubectl top` and autoscaling.
>
> Everything else comes from other projects: Helm, ArgoCD, Prometheus, Grafana, Alertmanager, Fluent Bit, Fluentd, Loki, OpenSearch, OpenTelemetry, SigNoz and Telepresence. You install them on top.

---

## 2. Why Do We Use It?

### The day the fix disappeared

Paloma is the example company in this book, a "buy now, pay later" shop. One of its services is `mart-banking`, which records payments. This is what life looks like without the tools of this lesson:

1. On Monday, payments fail. An engineer types `kubectl edit deployment mart-banking` and gives the program more memory. It works. The change exists only in the cluster. No file knows about it.
2. On Friday, a colleague runs `kubectl apply -f banking.yaml` from a laptop. The file still has the old memory value. The fix is silently gone, and payments fail again.
3. Customers write "the checkout is slow". The team has only the logs of single Pods. Nobody can say if the slow part is the gateway, the program or the database.

Nobody did anything unusual. The tools allowed it.

### The same week with the tools

1. The engineer changes the memory in a file in Git. A colleague reviews it.
2. ArgoCD sees the new commit and changes the cluster.
3. If somebody changes the cluster by hand, ArgoCD shows it, and it can undo it.
4. A metric shows that the checkout became slow at 14:05. A trace shows which program was slow. A log line shows the exact error.

```
BEFORE                                    AFTER
kubectl edit  ──> only in the cluster     change ──> Git ──> ArgoCD ──> cluster
next apply    ──> fix is lost             manual change ──> seen, and undone
"it is slow"  ──> guessing                "it is slow" ──> metric, trace, log
```

The left side shows changes that live in one place and get lost. The right side has one direction: everything goes through Git.

### What you gain

* **Less copied YAML.** The shared part is written once.
* **A history.** Each change has an author, a date and a reason.
* **Easy installation** of large software, with a list of earlier versions.
* **Faster repair.** Metrics tell you *that* something is wrong. Traces tell you *where*. Logs tell you *why*.

### A true story about silence

For months, the clocks of Paloma's servers were two to three minutes fast. Payments were stored with a time in the future. The monitoring system had a rule for wrong clocks, and the rule worked. But the program that sends the alerts had only one receiver, with the name `"null"`. That means "throw the message away". The smoke alarm rang in an empty room.

Please remember this story. Collecting data is only half of observability. A person must hear the alarm.

### When should you not use these tools?

* **Helm for your own small services.** Templates add a new language. If your services differ only in a few values, Kustomize is easier.
* **Kustomize for huge foreign software.** Its makers usually publish a Helm chart. Use that.
* **Automatic repair during an emergency.** While you restore a database, ArgoCD would undo your manual steps. Section 9 shows how to pause it correctly.
* **A large monitoring system on a tiny cluster.** It can take the memory that your programs need.

---

## 3. How Does It Work?

### 3.1 Kustomize: one base, small differences

**The problem.** `shop-api` runs in *dev* with one copy and many log messages. In *prod* it runs with three copies and fewer messages. You could copy all YAML files and edit the copy. Next month you change a port, and you must remember to change it twice. One day you forget.

**The idea.** Write the shared part once. For each environment, write only what is different.

* The shared part is the **base**.
* The differences are an **overlay**. Think of a transparent sheet that you lay over a printed page.

```
shop/
├── base/                      shared by everybody
│   ├── kustomization.yaml     the list of files
│   ├── deployment.yaml
│   └── service.yaml
└── overlays/
    ├── dev/
    │   └── kustomization.yaml   "base, with debug logs"
    └── prod/
        ├── kustomization.yaml   "base, with 3 copies"
        └── replicas.yaml
```

The tree shows three folders with a `kustomization.yaml` in each. That file is the shopping list. It says which files to read and what to change.

**Render** means: read the base, apply the overlay, and print the final YAML. Kustomize never changes your files. It also uses no special template signs. Every file stays normal, valid YAML.

```mermaid
flowchart LR
    B["base: Deployment and Service"] --> D["overlay dev"]
    B --> P["overlay prod"]
    D --> OD["final YAML for dev: 1 copy, debug"]
    P --> OP["final YAML for prod: 3 copies, info"]
```

In words: both overlays read the same base. Each one produces its own complete result.

**What can an overlay change?** The usual tools are:

* `images`: use another image tag.
* `namespace`: put everything in another namespace (a separate room in the cluster).
* `patches`: change some fields. You write a small piece of YAML with only the fields that are different.
* `configMapGenerator`: create a ConfigMap (a set of settings, Lesson 0011) from a list of values.

**Why does the generator add strange letters to the name?** A Pod reads environment variables only when it starts. If you change a ConfigMap, running Pods keep the old values. This surprises almost everybody once.

Kustomize solves it with a trick. It calculates a short code, a **hash**, from the content and adds it to the name: `shop-config-47668c6k28`. When the content changes, the name changes. The Deployment now points to a new name, so Kubernetes starts new Pods. They read the new values.

Now is a good time for practice part A in Section 6.

**Now try it.** Part A in Section 6 lets you build this with a few small files. You do not even need a cluster.

### 🔎 Going deeper (optional, skip on first read): more Kustomize tools

**Two kinds of patches.**

* A **strategic merge patch** looks like a small piece of the object. You write the fields that you want to change. Kustomize knows how to find the right place. For example, it finds the container by its `name`.
* A **JSON 6902 patch** is a list of exact operations. Each one has `op` (`add`, `replace` or `remove`), a `path` such as `/spec/template/spec/containers/0/image`, and a `value`. Use it to remove one item from a list, or for custom resources (**CRDs**, Lesson 0005) where Kustomize does not know how to merge lists.

**Old names.** In Kustomize 5 and newer, `patchesStrategicMerge` and `patchesJson6902` are deprecated. *Deprecated* means "still works, but will disappear". Use the single list `patches:` for both kinds. `kustomize edit fix` rewrites old files.

**Components.** A component is an optional feature that several overlays can switch on. An example is a **PodDisruptionBudget**, which keeps a minimum number of copies alive during maintenance (Lesson 0012).

**Replacements.** A replacement copies a value from one object into a field of another object. It replaces the old `vars` feature.

A larger tree with these features looks like this:

```
~/manifests/
└── service/
    └── banking/
        ├── base/
        │   ├── kustomization.yaml    (lists deployment.yaml, service.yaml)
        │   ├── deployment.yaml
        │   └── service.yaml
        └── overlays/
            ├── sandbox/
            │   ├── kustomization.yaml  (base + 1 replica + develop tag + ConfigMap)
            │   └── patch-resources.yaml
            └── prod/
                ├── kustomization.yaml  (base + 3 replicas + prod tag + PDB component)
                └── patch-resources.yaml
```

```mermaid
flowchart TD
    Base["Base Manifests (Deployment and Service)"] --> OverlayLab["Overlay: sandbox (develop tag, 1 replica)"]
    Base --> OverlayProd["Overlay: prod (release tag, 3 replicas)"]
    Gen["configMapGenerator (adds content hash)"] --> OverlayProd
    Comp["Component: PDB and AntiAffinity"] --> OverlayProd
    OverlayLab --> OutLab["kubectl apply -k overlays/sandbox"]
    OverlayProd --> OutProd["kubectl apply -k overlays/prod"]
```

In words: both environments read the same `base/`. Production also uses the component and a generated ConfigMap. The result is plain Kubernetes YAML.

Kustomize has been part of `kubectl` since version 1.14.

---

### 3.2 Helm: install software that others wrote

**The problem.** You want to install a monitoring system. It needs 80 YAML objects. You do not want to write them, and you want to receive updates later.

**The idea.** The makers prepare a package. It contains the YAML with some gaps, and a list of settings that fill the gaps. You choose the settings.

| Helm word | Meal kit | What it is |
| :--- | :--- | :--- |
| **Chart** | The kit | A folder or `.tgz` file with templates and default settings |
| **Values** | The order slip | Your settings, usually in a file called `values.yaml` |
| **Release** | The cooked meal on your table | One installation of the chart in your cluster |
| **Revision** | Today's version of the meal | A numbered state of a release: 1, 2, 3… |
| **Repository** | The shop | A server that offers charts |

A **template** is YAML with gaps. The gaps are written with double curly brackets:

```yaml
spec:
  replicas: {{ .Values.replicaCount }}
```

If your values say `replicaCount: 4`, Helm writes `replicas: 4`. That is the whole trick.

Plain YAML cannot do this. It only describes data. It has no way to say "put a value from outside here", "repeat this for each name" or "only if monitoring is on". Templates add exactly these three things.

**Who wins when a setting appears twice?** Helm reads the settings in this order. The later one wins:

1. The defaults inside the chart.
2. Your file, given with `-f my-values.yaml`.
3. A second file, if you give one.
4. `--set name=value` on the command line.

An everyday comparison: the kit says "medium spicy", your order slip says "mild", and at the last second you call out "hot!". The last word counts.

**What happens during an upgrade?**

```
Chart templates ──┐
Your values file ─┼──> Helm renders final YAML ──> sends it to the cluster
--set options ────┘                                        │
                                                           ▼
                                        saves revision N, so you can go back
```

Helm mixes the templates and the settings on your laptop. It sends the finished YAML to Kubernetes. Then it stores a record of this revision inside the cluster, as a Secret. That record makes `helm history` and `helm rollback` possible.

> ⚠️ **A trap for everyone: Helm may not tell you about a wrong setting.** Suppose you write `replicaCuont: 4`, with a typing mistake. The chart never asks for `replicaCuont`. Most charts do not check this. Helm says "deployed", and nothing changes.
>
> Paloma met a harder version. It wanted to change the setting `real_ip_header` of its gateway, APISIX. In chart version `2.14.1`, this value was fixed inside the template. No setting could change it. A later version, `2.17.0`, added one (`apisix.nginx.http.realIpHeader`).
>
> The protection is easy: always look at the rendered YAML before you trust a change. The command is `helm template`.

Now is a good time for practice part B in Section 6.

**Now try it.** In Part B in Section 6, you write a tiny chart and install it.

### 🔎 Going deeper (optional, skip on first read): more about Helm

* **Where are revisions stored?** In Secrets named `sh.helm.release.v1.<release>.v<number>`, in the namespace of the release.
* **Built-in objects.** Templates can read `.Values` (all settings), `.Release` (name, namespace, revision, and whether this is an install or an upgrade) and `.Chart` (name and versions).
* **Subcharts.** A chart can contain other charts. They are listed under `dependencies:` in `Chart.yaml`. `helm dependency update` downloads them into `charts/`. The values of the parent chart win over the defaults of the subchart.
* **OCI registries.** Charts can also live in a container registry. OCI (Open Container Initiative) is the common standard for images. The address then starts with `oci://`.
* **Hooks.** A hook is a Job or Pod with an annotation such as `helm.sh/hook: pre-upgrade`. Helm runs it at a certain moment, for example a database change before the new Pods start.
* **Tests.** A Pod with `helm.sh/hook: test` runs when you type `helm test <release>`. Exit code `0` means passed.
* **`--set-string`** is like `--set`, but it always keeps the value as text.
* **Helm 4.** Helm 4 appeared in late 2025. Charts for Helm 3 keep working. Some options have new names, so check `helm <command> --help` when an example does not match your version.

```mermaid
flowchart LR
    C["Chart Templates and Chart.yaml"] --> Engine["Helm Template Engine"]
    V1["Default values.yaml"] --> Engine
    V2["Override -f prod-values.yaml"] --> Engine
    V3["CLI --set flags (Highest Priority)"] --> Engine
    Engine -->|"Renders Plain YAML"| Hook["Pre-Upgrade Hook Job"]
    Hook -->|"Exits 0"| Apply["Apply to Kubernetes API"]
    Apply --> Secret["Store Revision Secret vN"]
```

In words: the chart, the default values, your file and your `--set` options all go into the template engine. The hook runs first. After it succeeds, the YAML goes to the cluster, and the revision is saved.

---

### 3.3 From the pipeline to the cluster

Lesson 0013 ended with a pipeline that ran `kubectl` itself. That is the *push* way. It has two weak points:

* The pipeline needs a password for the cluster. That password is stored outside the cluster.
* The pipeline works only at the moment of a deployment. If somebody changes the cluster an hour later, nobody notices.

GitOps uses a different ending. The pipeline never touches the cluster. It only changes a line in Git.

```
[Code change] ──> [CI: test, build, scan] ──> [Registry: banking:develop-3f2a9c1]
                                                        │
                                                        ▼
                              [The new tag is written into the manifests repository]
                                                        │
                                                        ▼
                              [ArgoCD, inside the cluster, reads Git and applies it]
```

Read it from left to right, and then down. The first line is Lesson 0013. The second and third lines are new. Notice that there are often **two** repositories: one with the program code, and one with the YAML files. The second one is called the *manifests repository*.

Why two? A small project can keep both in one place. In a larger one, building and running are two different jobs. A new number of copies should not start a new build. And not everybody who writes code may change production.

On this way, each merged change soon reaches production, perhaps before the whole feature is ready. So new code is often switched *off* by a feature flag (Lesson 0013). Then developers can add their work to the main branch every day, and need no long separate branch. Turning it on is then a small, reviewed change of a setting. If it causes trouble, you turn only this one feature off. The other repairs in the same version stay.

Who writes the new tag into Git? Either the last job of the pipeline, or a helper called **ArgoCD Image Updater**. It watches the registry and makes the commit.

Secrets need extra care here. A Kubernetes Secret in YAML is only encoded, not encrypted. Everybody can read it. Do not put one into Git. Use a tool such as External Secrets Operator (it fetches secrets from a safe), Sealed Secrets or SOPS (both store them encrypted). Lesson 0011 explains them.

---

### 3.4 GitOps and ArgoCD

**The problem.** You want the cluster to match the files in Git today, tomorrow and after every accident.

**The idea.** Put a tireless worker into the cluster. It repeats three steps forever:

1. **Read** the wanted state from Git.
2. **Compare** it with the real state of the cluster.
3. **Repair** the difference, or report it.

So the files are the truth, and the cluster is only their mirror. This also protects you from a cluster that nobody can build again. Such clusters grow slowly: a file from a blog here, a quick command there. After two years, it is as fragile as a server that ten people repaired by hand.

Files in Git also help people who work at the same time. Two colleagues change the same line? Git shows the conflict, and they talk. With commands typed straight into the cluster, the second one wins, and the first one never hears about it.

You know this pattern from Lesson 0005. Kubernetes controllers do the same with Pods. A thermostat does it with room temperature. ArgoCD does it with Git.

**When may you call it GitOps?** Four things must be true. The files describe the *result*, and not the steps. They live in Git, with their whole history. A tool fetches them by itself. And the tool keeps comparing, all day long. Many pipelines miss the last point. They work when somebody pushes a commit, and then they sleep. If a person changes the cluster by hand, such a pipeline does not notice it.

```
        ┌───────────── Git repository ──────────────┐
        │     wanted: 3 copies, image ...:3f2a9c1   │
        └─────────────────────┬─────────────────────┘
                              │ 1. read (about every 3 minutes)
                              ▼
                        ┌───────────┐
                        │  ArgoCD   │  2. compare
                        └─────┬─────┘
                              │ 3. repair
                              ▼
        ┌──────────────── Cluster ──────────────────┐
        │     real: 3 copies, image ...:8a1c4d2     │
        └───────────────────────────────────────────┘
```

In this picture the image tags are different. ArgoCD calls this state **OutOfSync**. After the repair, both sides say `3f2a9c1`, and the state is **Synced**.

**An `Application` is one line in ArgoCD's work list.** It is a YAML object that says: "take *this folder* of *this repository* on *this branch*, and put it into *that namespace* of *that cluster*." Section 7 shows one line by line.

#### Three switches

By default, ArgoCD only shows a difference. A person starts the sync. Three switches make it automatic:

| Switch | It reacts to… | It does… |
| :--- | :--- | :--- |
| `automated` | A new commit in **Git** | Syncs by itself |
| `selfHeal: true` | A manual change in the **cluster** | Puts the Git state back |
| `prune: true` | A file that was **removed** from Git | Deletes the object in the cluster |

People often confuse the first two. `automated` looks at Git. `selfHeal` looks at the cluster. So if you turn off only `selfHeal`, the next commit still changes the cluster. To really pause ArgoCD, remove the whole `automated` block.

#### Synced, Healthy, and really working

ArgoCD shows two states for each application. They answer two different questions.

* **Sync status**: *Does the cluster have the same YAML as Git?* Values: `Synced`, `OutOfSync`, or `Unknown`. `Unknown` means that ArgoCD could not even read or render Git.
* **Health status**: *Are the things running?* Values: `Healthy`, `Progressing` (still starting), `Degraded` (failing), `Suspended` (paused) and `Missing` (not there yet).

An example makes the difference clear. You write the image name `nginxx` instead of `nginx` and commit it. ArgoCD copies your YAML into the cluster exactly. The state is **Synced**. But the image does not exist, so the Pod cannot start. The state is **Degraded**. ArgoCD did its job. The instruction was wrong.

There is a third question that ArgoCD cannot answer: *Can customers buy something?* Suppose a program starts and answers its health check, but its key for the bank has expired. Every payment fails. ArgoCD shows `Synced` and `Healthy`. You need observability to see this problem.

> 📋 **Synced** = the plate matches the recipe. **Healthy** = the plate is on the table. **Working** = the guest is happy. You must check all three.

Now is a good time for practice part C in Section 6.

**Now try it.** In Part C in Section 6, you change something by hand and watch ArgoCD change it back.

### 🔎 Going deeper (optional, skip on first read): inside ArgoCD

```
          git.paloma.example (mart/manifests, branch develop / main)
                   ▲
                   │ git fetch (every ~180s, or instant webhook)
┌──────────────────┴────────────────────────────────────────────────────┐
│ namespace: argocd                                                     │
│                                                                       │
│  argocd-repo-server ──> clones Git, runs kustomize / helm template    │
│         │               (produces DESIRED YAML, cached in Redis)      │
│         ▼                                                             │
│  argocd-application-controller (StatefulSet)                          │
│    • Compares DESIRED YAML vs. LIVE cluster state ──> Sync Status     │
│    • Evaluates pod/deployment readiness          ──> Health Status    │
│    • automated: applies Git commits automatically                     │
│    • selfHeal:  reverts live kubectl edits back to Git                │
│    • prune:     deletes live objects removed from Git                 │
│                                                                       │
│  argocd-server ──> Web UI + gRPC/REST API (used by argocd CLI)        │
│  argocd-image-updater-controller ──> watches registry, commits tags   │
└───────────────────────────────┬───────────────────────────────────────┘
                                │ applies changes to K8s API Server
                                ▼
                  mart-app, apisix, minio, signoz ...
```

The big box is the `argocd` namespace. It contains these programs:

* **`argocd-repo-server`** downloads Git and renders Kustomize or Helm. The result is the *desired* YAML. Redis, a fast memory store, keeps it for a while.
* **`argocd-application-controller`** compares the desired YAML with the live objects and applies the difference.
* **`argocd-server`** provides the web page and the interface for the `argocd` command.
* **`argocd-image-updater-controller`** is an optional extra. It watches the registry and commits new tags.

```mermaid
sequenceDiagram
    participant Reg as "Container Registry"
    participant IU as "Image Updater"
    participant Git as "Git Repo (mart/manifests)"
    participant Repo as "argocd-repo-server"
    participant Ctrl as "argocd-application-controller"
    participant K8s as "Kubernetes API Server"

    Reg->>IU: "New tag develop-3f2a9c1 pushed"
    IU->>Git: "Commits newTag into kustomization.yaml"
    Ctrl->>Repo: "Request rendered manifests for develop"
    Repo->>Git: "git fetch latest commit"
    Repo-->>Ctrl: "Returns Desired YAML"
    Ctrl->>K8s: "Reads Live objects and compares"
    Ctrl-->>Ctrl: "Detects OutOfSync"
    Ctrl->>K8s: "Applies new Deployment spec (if automated)"
    K8s-->>Ctrl: "Pods become Ready -> Synced and Healthy"
```

In words: the Image Updater does not touch Pods. It only writes to Git. The repo-server renders the new commit. The controller sees the difference, applies it, and waits until the Pods are ready.

**More object types**

* **`ApplicationSet`** is a stamp for Applications. You give it a list of services, folders or clusters, and it creates one Application for each.
* **`AppProject`** is a fence. It says which repositories, clusters, namespaces and cluster-wide objects the Applications inside it may use.
* **App of Apps**: one parent Application points to a folder that contains other Application files. Be careful when you pause a child. If the parent has `selfHeal: true`, it turns the child's `automated` block on again. Pause the parent first.

**Order during a sync**

* **Sync waves** put objects in order. The annotation is `argocd.argoproj.io/sync-wave`. Lower numbers go first and must be healthy before the next wave. For example: `"-1"` for a namespace, `"0"` for a database, `"1"` for the program.
* **Resource hooks** run Jobs at a certain moment: `PreSync`, `Sync`, `PostSync` or `SyncFail`.

**How often does ArgoCD read Git?** About every three minutes by default. The exact default depends on the version, and you can change it. A *webhook* (a message from GitLab to ArgoCD) makes it immediate.

---

### 3.5 Observability: seeing inside the running system

**The problem.** A car has many hidden parts. You notice a problem early because there is a dashboard. Without one, the first sign is smoke. Software is the same, except that it makes no noise at all.

**The idea.** Collect three kinds of signals. Each answers a different question.

| Signal | Everyday picture | Question | Example |
| :--- | :--- | :--- | :--- |
| **Metrics** | The dashboard of a car | *Is something wrong?* | "4% of requests fail" |
| **Traces** | The tracking page of a parcel | *Where is it stuck?* | "2.8 of 3 seconds were in the database" |
| **Logs** | A diary | *What exactly happened, and why?* | "password for user `store` was rejected" |

A typical repair uses them in this order. A metric wakes you up. A trace shows you the right program. The logs of that program show the reason.

#### Metrics

A metric is a number with a name and a time. "Memory of Pod X at 14:05: 210 MiB." Many such numbers form a line in a chart.

The most common system for this is **Prometheus**. It works in an unusual way: programs do not send numbers to it. Prometheus visits each program every 15–30 seconds and reads a simple text page, usually at `/metrics`. This visit is called a **scrape**. A part of such a page looks like this:

```
http_requests_total{method="GET",code="200"} 10452
http_requests_total{method="GET",code="500"} 37
```

* `http_requests_total` is the name. This one counts requests.
* The part in curly brackets contains **labels**. They split the number: here by method and by answer code.
* The last number is the current value: 10,452 good answers and 37 errors since the program started.

**Grafana** draws charts from these numbers. **Alertmanager** sends messages when a number breaks a rule.

Do you remember `kubectl top` from Lesson 0012? It uses **Metrics Server**, which is much smaller. It knows only the CPU and memory of *this moment*. It has no history and no alerts. You usually want both systems.

#### Alerts

An **alert rule** is a sentence such as: "If more than 2% of requests fail for 5 minutes, tell the team." Good alerts follow three habits:

1. **Alert on what customers feel.** Errors and slowness matter. High CPU alone often does not.
2. **Wait a little.** The `for: 5m` part ignores a short peak.
3. **Send it to a real place** that people read, and test it once. Remember the `"null"` receiver from Section 2.

Lesson 0034 explains how to choose good limits.

#### Logs

A program in a container should write its log to the screen, not to a private file. The technical names of the "screen" are **stdout** (standard output) and **stderr** (standard error). Kubernetes catches these lines and stores them on the node. `kubectl logs` reads them.

There is one catch. When the Pod is deleted, its logs disappear too. For real systems, a small collector runs on every node. It reads all log files and sends them to a central store. Then you can search all programs in one place, even after a Pod is gone.

Four habits make logs useful:

* **Write structured logs.** A line such as `{"level":"error","order":"A17","msg":"card rejected"}` is easy for a machine to search. The format is called JSON.
* **Never log secrets.** No passwords, no tokens, no card numbers. Logs are copied to many places and kept for a long time.
* **Give each line a level.** The level says how serious it is. From small to large: `trace` (each step), `debug` (details for a search), `info` (normal events, such as "order paid"), `warn` (strange, but it still works), `error` (one thing failed), `fatal` (the program cannot go on). In production, most teams keep only `info` and above. To search for a fault, you can lower the limit to `debug` for a short time.
* **Give each line its context.** The time, the part of the program, the request, the order number. Then each line tells a small story by itself. Many logging libraries let each part of a program have its own name and its own level. So you can make one noisy part quiet, and one suspicious part talkative.

When a program fails, its log often shows a **stack trace**. This is a list of the functions that were running, one inside the other, with the file and the line. Look for the first line that belongs to *your* code. The fault is often there.

Logs have a second life after the repair. Security people use them as a trail: who did what, and when?

#### Traces

One click on "Pay" may pass through four programs. Each writes its own log. How do you find the four lines that belong together?

The first program creates a random ID, the **trace ID**, and puts it on a note that travels with the request. The note is an HTTP header called `traceparent`. Each program passes it on, like a baton in a relay race. Each one also reports how long it worked. One such report is a **span**. All spans with the same trace ID form the trace:

```
trace 7f3a…   total 3.0 s
├─ gateway        ██████████████████████████████  3.0 s
│  └─ auth        ██                              0.1 s
│  └─ banking       ████████████████████████████  2.8 s
│     └─ database    ██████████████████████████   2.7 s   <- here
```

Each bar is one piece of work. Longer means slower. The database bar is almost as long as the whole request, so you know where to look.

**OpenTelemetry** (short: OTel) is the common standard for creating and sending traces, metrics and logs. Paloma shows them in **SigNoz**, which stores its data in a database called **ClickHouse**. Other teams use Grafana Tempo or Jaeger.

> 🔎 **Going deeper (optional, skip on first read): a trace ID in every log line**
>
> Add the trace ID (or a *correlation ID*, which is the same idea with another name) to each log line. Then you can jump from a slow trace directly to the matching log lines of all services.

> 🔎 **Going deeper (optional, skip on first read): questions that nobody has thought of**
>
> A dashboard answers questions that you knew before. "How many errors?" "How much memory?" In a large system with many services, most hard faults are new. Nobody has a chart for them. **Observability** means more than having charts. It means that you can ask your running system *new* questions, without changing the code first.
>
> For this, programs write one wide **event** for each request: a record with many fields, such as the path, the version, the server, the customer number, the time in the database. In a metric, a label with millions of values is a mistake. In an event store it is allowed, and it is the whole point.
>
> The search then goes step by step. Some requests are slow. What do they have in common? They all have the same path. And within this path? They all belong to one customer. Open one of these requests as a trace: 95% of the time is one database query. Each answer gives you the next question.

**Now try it.** Part D in Section 6 shows you real metrics of your own cluster.

### 🔎 Going deeper (optional, skip on first read): the monitoring machinery

**Where do the numbers come from?** Three sources answer three different questions:

1. **cAdvisor**, inside the kubelet: how much CPU, memory and disk does each *container* use?
2. **node-exporter**, one Pod on each node: how is the *Linux machine*? Disk space, network errors, load, and even the clock (`node_time_seconds`).
3. **kube-state-metrics**, one Deployment: what does *Kubernetes* think? How many Pods are waiting? How many copies are missing?

**How does Prometheus find new programs?** Often with the **Prometheus Operator**. It adds a new object type, `ServiceMonitor`. You create one next to your program: "please scrape the port named `http` of this Service". A `PodMonitor` does the same for Pods without a Service. Nobody has to edit one huge configuration file.

**Recording rules** calculate a heavy query in advance, so that charts open quickly. The query language is **PromQL** (Prometheus Query Language).

**Alertmanager** does more than send messages. It groups similar alerts, removes duplicates, and can be silent during planned work.

**Label values must stay few.** Each combination of labels is a separate line of numbers. If you use the customer number as a label, you create millions of lines, and Prometheus runs out of memory. This is called *high cardinality*.

**The log path.** The container runtime writes to `/var/log/pods/<namespace>_<pod>_<uid>/`. The kubelet starts a new file when one becomes too big, and deletes old ones (`containerLogMaxSize`, `containerLogMaxFiles`). This is called **log rotation**. On an ordinary Linux server, the tool `logrotate` does it: it renames the old file, compresses it, and deletes the oldest one. A collector such as **Fluent Bit** (small) or **Fluentd** (more plugins) reads the files and adds the Pod name and labels. The store can be:

* **Loki**: indexes only the labels. Cheap, but slow for a free text search over a long time.
* **OpenSearch or Elasticsearch**: indexes every word. Fast search, but it needs much more memory and disk.
* **ClickHouse** (used by SigNoz): stores columns. Good for logs and traces together.

**The complete signal path**

```
  App Pods (OTel SDK) ──OTLP gRPC 4317 / HTTP 4318──> OTel Collector ──> ClickHouse ──> SigNoz UI
  (injects traceparent header)                      (receive->process->export)   (TTL drops old rows)

  Node Exporter / cAdvisor / kube-state-metrics ──> Prometheus ──> Alertmanager ──> Webhook / Chat
                                                    (scrape)       (route/group)   ("null" = silent drop!)
```

```mermaid
flowchart LR
    Client["User Request"] -->|"HTTP"| Gateway["APISIX (creates traceparent)"]
    Gateway -->|"Injects traceparent header"| Auth["mart-auth Pod"]
    Auth -->|"Propagates traceparent"| Bank["mart-banking Pod"]
    Auth -->|"OTLP 4317"| Col["OTel Collector"]
    Bank -->|"OTLP 4317"| Col
    Col -->|"Batch Export"| CH["ClickHouse DB (with TTL)"]
    CH --> UI["SigNoz UI (Traces and Logs)"]
```

In words: programs send spans with **OTLP** (OpenTelemetry Protocol) to the **OTel Collector**. Port `4317` is for gRPC (a fast protocol between programs), and port `4318` is for HTTP. The collector limits its own memory, adds labels such as the environment, groups the data and writes it to ClickHouse. A **TTL** (time to live) deletes old rows, so that the disk does not fill up. The format of the `traceparent` header is a standard of the **W3C**, the web standards group.

### 🔎 Going deeper (optional, skip on first read): Telepresence

Sometimes a developer wants to test a program on the laptop, but it needs the database and the other services in the cluster. **Telepresence** builds a bridge.

* `telepresence connect` creates a virtual network card on the laptop (`tel0`). Cluster addresses now work from the laptop.
* `telepresence intercept` goes further. A small helper container in the Pod (`traffic-agent`) redirects requests to the laptop.
* A program in the cluster, the `traffic-manager`, organises this.

So you can debug with your normal editor, without building an image for each try. Use it only in a test environment. Everybody who uses that service would otherwise reach your laptop. Lesson 0022 contains the commands.

---

## 4. Decision Tree

```
What do you need?
│
├── To describe software for Kubernetes
│   ├── Others wrote it (monitoring, gateway)?   -> Helm chart + your values file in Git
│   └── Your own team wrote it?                  -> Kustomize: base + overlays
│
├── To change something that is already running
│   ├── ArgoCD manages it
│   │   ├── A normal change       -> Edit Git, merge, let ArgoCD sync
│   │   └── An emergency, now     -> 1. Save the "automated" settings
│   │                                2. Remove the automated block (check the parent app too)
│   │                                3. Repair by hand
│   │                                4. Write the same change into Git
│   │                                5. Put the automated block back
│   ├── Helm manages it
│   │   ├── Your values file is complete        -> helm upgrade -f values.yaml
│   │   └── Somebody used --set in the past     -> helm get values first, save them in Git
│   └── Nobody manages it         -> kubectl apply, and write it down
│
├── To test code against services in a dev cluster  -> Telepresence (name the port)
│
└── To find a problem
    ├── "Is something wrong? Since when?"  -> Metrics
    ├── "Which program is slow?"           -> Traces
    └── "What is the exact error?"         -> Logs
```

Start on the left with your situation, and follow one branch. How do you know who manages an object? Look at its labels and annotations with `kubectl describe`. ArgoCD and Helm both leave their names there.

---

## 5. Tradeoffs

### 5.1 Helm or Kustomize?

| | Helm | Kustomize |
| :--- | :--- | :--- |
| **How it works** | Templates with gaps + values | Plain YAML + small changes |
| **What you must learn** | A template language | Almost nothing new |
| **Ready-made packages** | Thousands | Few |
| **History and rollback** | Built in | None. Git provides it. |
| **Hooks and tests** | Yes | No |
| **Typical trouble** | A wrong setting is ignored silently. Big templates are hard to read. | A patch that does not find its target. |
| **Safety** | A chart can run its own Jobs. Read the rendered YAML first. | You see everything. Still, never store plain secrets. |
| **Paloma uses it for** | APISIX, SigNoz | Its own `mart-*` services |

Many teams use both. ArgoCD can render both.

### 5.2 Automatic or manual sync?

| | Automatic, with `prune` and `selfHeal` | Manual |
| :--- | :--- | :--- |
| **After a merge** | Live in minutes | Waits for a person |
| **Manual changes in the cluster** | Undone | Stay, and are shown as a difference |
| **Risk** | A mistake in Git spreads fast. With a wrong folder path, `prune` deletes live objects. | Somebody forgets to sync, and the difference grows. |
| **Who can deploy?** | Everyone who may merge. Protect the branch! | Two people: one merges, one syncs. |
| **Good for** | Dev, and stable programs without data | Sensitive production systems |

### 5.3 Which monitoring parts do you need?

| Part | Gives you | Costs | Choose it when |
| :--- | :--- | :--- | :--- |
| **Metrics Server** | CPU and memory now, autoscaling | Very little | Always |
| **Prometheus + Grafana + Alertmanager** | History, charts, alerts | Memory and disk | As soon as somebody depends on your system |
| **Fluent Bit + Loki** | Central logs | Little | You want cheap log storage |
| **OpenSearch** | Fast full-text search | Much memory and disk | You search text all day |
| **OpenTelemetry + SigNoz (ClickHouse)** | Traces, logs and metrics together | Disk and care. Set a TTL! | Several services work on one request |

---

## 6. Commands and Hands-On

Parts A, B, C and D run on your laptop. Part E shows commands from a real company cluster. **Read along** there; do not type them.

Every command does one thing and has at most one pipe. The pipe sign `|` sends the output of one command into the next, for example into `grep`, which shows only matching lines (Lesson 0016).

### Part A — Kustomize practice (no cluster needed)

**Step A1.** Create the folders.

```bash
mkdir -p ~/shop/base ~/shop/overlays/dev ~/shop/overlays/prod
```

```bash
cd ~/shop
```

**What you should see**: nothing. That is good.

**Step A2.** Save this as `base/deployment.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-api
spec:
  replicas: 1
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
          image: shop-api
          ports:
            - name: http
              containerPort: 8080
          envFrom:
            - configMapRef:
                name: shop-config
```

Two lines are special. `image: shop-api` has no tag, because the overlay adds it. `configMapRef` reads settings from a ConfigMap that does not exist yet. The overlay creates it.

**Step A3.** Save this as `base/service.yaml`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: shop-api
spec:
  selector:
    app: shop-api
  ports:
    - name: http
      port: 80
      targetPort: http
```

**Step A4.** Save this as `base/kustomization.yaml`. It is the shopping list of the base.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
```

**Step A5.** Save this as `overlays/dev/kustomization.yaml`.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: shop-dev
resources:
  - ../../base
images:
  - name: shop-api
    newTag: 4f9d2c7
configMapGenerator:
  - name: shop-config
    literals:
      - LOG_LEVEL=debug
```

* `namespace`: write this namespace into every object.
* `resources: ../../base`: go up two folders and read the base.
* `images`: find the image with the name `shop-api`, and give it this tag.
* `configMapGenerator`: create a ConfigMap with one setting, `LOG_LEVEL=debug`.

**Step A6.** Render the result. This command only prints text. It does not contact any cluster.

```bash
kubectl kustomize overlays/dev
```

**What you should see** (the middle part is shortened here):

```yaml
apiVersion: v1
data:
  LOG_LEVEL: debug
kind: ConfigMap
metadata:
  name: shop-config-47668c6k28
  namespace: shop-dev
---
...
    spec:
      containers:
      - envFrom:
        - configMapRef:
            name: shop-config-47668c6k28
        image: shop-api:4f9d2c7
```

**How to read it**: the ConfigMap has a hash in its name. The Deployment uses exactly the same name. You did not write the hash anywhere. Kustomize connected the two. The tag was added too.

**Step A7.** Now the production overlay. Save this as `overlays/prod/kustomization.yaml`.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: shop-prod
resources:
  - ../../base
images:
  - name: shop-api
    newTag: 4f9d2c7
configMapGenerator:
  - name: shop-config
    literals:
      - LOG_LEVEL=info
patches:
  - path: replicas.yaml
```

And save the patch as `overlays/prod/replicas.yaml`. It contains only what is needed to find the object, plus the one new value.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-api
spec:
  replicas: 3
```

**Step A8.** Render production, and look only at the number of copies.

```bash
kubectl kustomize overlays/prod | grep replicas
```

**What you should see**: `  replicas: 3`. The base still says `1`. Open it and check.

**Step A9.** Change `LOG_LEVEL=info` to `LOG_LEVEL=warn` in the production overlay. Then look at the ConfigMap name.

```bash
kubectl kustomize overlays/prod | grep "name: shop-config"
```

**What you should see**: two lines with the same new name. Its hash is different from the one you had before the change. In a real cluster, this new name would start new Pods.

**Step A10.** Make a mistake on purpose. In `replicas.yaml`, change the name to `shop-apy` and render again.

**What you should see**: an error that contains this text:

```
no matches for Id Deployment.v1.apps/shop-apy.[noNs]
```

It means: "I have a patch for something called `shop-apy`, but no such object exists." This is the most common Kustomize error. Correct the name, and continue.

To install such a result into a cluster, you would use `kubectl apply -k overlays/dev`. The `-k` stands for Kustomize. Two things must be true first. The namespace must exist, because Kustomize only writes its name into the objects: `kubectl create namespace shop-dev`. And the cluster must have the image `shop-api:4f9d2c7` (Lesson 0013). So for today, reading the result is enough.

### Part B — Helm practice (with a small cluster)

You will write a very small chart yourself. After that, big charts look less mysterious.

**Step B1.** Create the folder and the cluster.

```bash
mkdir -p ~/hello-chart/templates
```

```bash
cd ~
```

```bash
kind create cluster --name tools
```

```bash
helm version
```

**What you should see**: `kind` reports a ready cluster, and `helm` prints its version. If `kind` says that the cluster already exists, use it. If the shell says `helm: command not found`, install Helm first (see "Before you start").

**Step B2.** Save this as `~/hello-chart/Chart.yaml`. It is the label on the box.

```yaml
apiVersion: v2
name: hello-chart
description: My first chart
type: application
version: 0.1.0
appVersion: "1.27"
```

`version` is the version of the *chart*. `appVersion` is the version of the *program* inside it. They grow independently.

**Step B3.** Save this as `~/hello-chart/values.yaml`. These are the default settings.

```yaml
replicaCount: 1
image:
  repository: nginx
  tag: "1.27-alpine"
```

**Step B4.** Save this as `~/hello-chart/templates/deployment.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-web
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}-web
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}-web
    spec:
      containers:
        - name: web
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

* `.Release.Name` is the name you choose during installation.
* `.Values.image.tag` follows the structure of `values.yaml`: first `image`, then `tag`.

**Step B5.** Check the chart, and render it. Neither command changes the cluster.

```bash
helm lint hello-chart
```

```bash
helm template demo hello-chart
```

**What you should see**: `lint` ends with `1 chart(s) linted, 0 chart(s) failed`. It may suggest adding an icon. You can ignore that. `template` prints normal YAML with `name: demo-web` and `replicas: 1`. All curly brackets are gone.

**Step B6.** Install it, and look at the list of releases.

```bash
helm install demo hello-chart
```

```bash
helm list
```

**What you should see**: `STATUS: deployed` and `REVISION: 1`. The list shows `demo` with the chart `hello-chart-0.1.0` and the app version `1.27`.

**Step B7.** Write your own order slip. Save this as `~/my-values.yaml`:

```yaml
replicaCount: 3
```

First look at the effect. Then upgrade.

```bash
helm template demo hello-chart -f my-values.yaml | grep replicas
```

```bash
helm upgrade demo hello-chart -f my-values.yaml
```

```bash
kubectl get pods
```

**What you should see**: `replicas: 3`, then `REVISION: 2`, and after a moment three Pods whose names start with `demo-web`.

**Step B8.** Try the silent trap. Render with a wrong name.

```bash
helm template demo hello-chart --set replicaCuont=5 | grep replicas
```

**What you should see**: `replicas: 1`. There is no error and no warning. Helm ignored the unknown setting. Now you know why you should always look at the rendered result.

**Step B9.** Look at the history, and go back.

```bash
helm history demo
```

```bash
helm rollback demo 1
```

```bash
helm history demo
```

**What you should see**: first two revisions, then three. The third one is described as `Rollback to 1`. A rollback does not delete history. It adds a new revision with the old content.

**Step B10.** Clean up the release. This deletes everything that the release created.

```bash
helm uninstall demo
```

Keep the cluster for Part C.

### Part C — Watch GitOps repair a cluster

You will install ArgoCD into the practice cluster and give it a public example application. You need internet access and about 4 GB of free memory. If you skipped Part B, create the cluster first with `kind create cluster --name tools`.

**Step C1.** Check that you are in the practice cluster.

```bash
kubectl config current-context
```

**What you should see**: `kind-tools`. If not, stop, and run `kubectl config use-context kind-tools`.

**Step C2.** Install ArgoCD. The file comes from the ArgoCD project.

```bash
kubectl create namespace argocd
```

```bash
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

```bash
kubectl -n argocd rollout status deployment/argocd-repo-server --timeout=300s
```

**What you should see**: a long list of created objects, and after some minutes `successfully rolled out`. If the last command ends with a timeout, your internet connection is slow. Run it again. If the namespace `argocd` already exists, continue with the next command. `--server-side` lets the API server do the merge (Lesson 0005). Some objects in this file are too big for the older method.

**Step C3.** Save this as `~/guestbook.yaml`. It is one line in ArgoCD's work list.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: guestbook
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/argoproj/argocd-example-apps.git
    targetRevision: HEAD
    path: guestbook
  destination:
    server: https://kubernetes.default.svc
    namespace: guestbook
  syncPolicy:
    syncOptions:
      - CreateNamespace=true
```

* `source` says where the recipe is: which repository, which version (`HEAD` means the newest commit) and which folder.
* `destination` says where the plate goes. `https://kubernetes.default.svc` means "the cluster in which ArgoCD itself runs".
* There is no `automated` block. So ArgoCD will only watch.

**Step C4.** Apply it, wait half a minute, and look.

```bash
kubectl apply -f guestbook.yaml
```

```bash
kubectl -n argocd get applications
```

**What you should see**:

```
NAME        SYNC STATUS   HEALTH STATUS
guestbook   OutOfSync     Missing
```

**How to read it**: Git describes things that the cluster does not have. ArgoCD has noticed, and it waits for you.

**Step C5.** Allow ArgoCD to act by itself. `patch` changes only the fields that you write.

```bash
kubectl -n argocd patch application guestbook --type merge -p '{"spec":{"syncPolicy":{"automated":{"prune":true,"selfHeal":true}}}}'
```

Wait a minute, and run `kubectl -n argocd get applications` again. **What you should see**: `Synced`, and after the image is downloaded also `Healthy`.

**Step C6.** Now fight with ArgoCD. Ask for five copies by hand.

```bash
kubectl -n guestbook scale deployment guestbook-ui --replicas=5
```

```bash
kubectl -n guestbook get deployment guestbook-ui
```

Repeat the second command after a few seconds. **What you should see**: perhaps five for a moment, and then one again. Git says one. The head chef has corrected your plate. This is `selfHeal`.

**Step C7.** Take away the automatic part, and scale again.

```bash
kubectl -n argocd patch application guestbook --type merge -p '{"spec":{"syncPolicy":{"automated":null}}}'
```

```bash
kubectl -n guestbook scale deployment guestbook-ui --replicas=5
```

```bash
kubectl -n argocd get applications
```

**What you should see**: the five copies stay, and ArgoCD shows `OutOfSync`. It sees the drift, but it does not act. You have now learned the correct way to pause it.

### Part D — Look at real metrics

The API server of your practice cluster has a metrics page, like every good program. Use the cluster `tools` from Part B or C, or any other `kind` cluster.

```bash
kubectl get --raw /metrics | grep -m 5 apiserver_request_total
```

`--raw` asks for a plain address of the API server. `-m 5` stops after five matching lines.

**What you should see**: two lines that start with `#`. They explain the metric and its type, `counter`. A counter only goes up. After that come lines with labels in curly brackets and a number at the end. Prometheus would read exactly this page.

**Clean up.** This deletes the practice cluster with ArgoCD and everything else in it.

```bash
kind delete cluster --name tools
```

---

### Part E — Read along: how Paloma does it

> **You may skip Part E on the first read.** Continue with Section 7. These are commands from the daily work of a company, and you cannot try them on your laptop. Lesson 0022 teaches them slowly.

If you read it now, look only for ideas that you know. You do not need to remember any command.

Two things to know:

* Paloma has two clusters. *Prod* serves customers. *Lab* is for development. `KUBECONFIG=<file>` in front of a command chooses the access file for exactly this one command. Here `config2` is prod, and `config3` is lab.
* Commands that only look come first. Commands that change something are marked.

#### Useful options in one table

| Command | What it does | When you use it |
| :--- | :--- | :--- |
| `argocd app list` | Shows Sync and Health of every application | Every morning, and after a merge |
| `argocd app get <app> --refresh` | Reads Git now, without waiting. `--hard-refresh` also empties the cache. | After pushing a fix |
| `argocd app diff <app>` | Shows the difference between Git and the cluster | Before a sync |
| `helm list -n <ns>` | Shows installed releases with chart version and status | "Which version do we run?" |
| `helm template <rel> <chart> -f <file>` | Renders YAML without touching the cluster | Before each upgrade |
| `helm upgrade -f <file> --wait --timeout 20m` | Upgrades, and waits up to 20 minutes for the Pods | Slow, careful rollouts |
| `kubectl kustomize <dir>` | Prints the final YAML | Before a commit |
| `kubectl apply -k <dir>` | Renders and applies | Without ArgoCD |

#### E1 — Look around (these commands change nothing)

**1. Which cluster is this?** Ask this at the start of every session.

```bash
KUBECONFIG=~/.kube/config3 kubectl config view --minify | grep server
```

**What you should see**: one line with the address of the API server. Compare it with your notes. Do not trust the context name. At Paloma, both files use the same name, `kubernetes-admin@kubernetes`.

**2. How are the applications?**

```bash
argocd app list
argocd app get sandbox-mart-auth
argocd app history sandbox-mart-auth
```

**What you should see**:

* `app list` prints a table with the columns `STATUS` (sync) and `HEALTH`.
* `app get` shows lines such as `Sync Status: Synced to develop (3f2a9c1)` and `Health Status: Healthy`.
* `app history` lists earlier deployments with an ID, a date and a commit.

If the status is `Unknown`, read the reason in the `Conditions` part of `kubectl -n argocd describe app sandbox-mart-auth`.

**3. What would a sync change, and what are the current switches?**

```bash
argocd app diff sandbox-mart-auth
KUBECONFIG=~/.kube/config3 kubectl -n argocd get application sandbox-mart-auth -o yaml | grep -A 4 automated
```

**What you should see**: `diff` prints nothing when Git and the cluster are the same. The second command shows `prune` and `selfHeal`. `-A 4` prints four more lines after each match. Look at each application separately. At Paloma, `sandbox-mart-sales` has `selfHeal: false`, and the others do not.

> **Advanced (optional): all applications in one table**
>
> ```bash
> KUBECONFIG=~/.kube/config3 kubectl -n argocd get applications -o custom-columns=NAME:.metadata.name,REV:.spec.source.targetRevision,AUTO:.spec.syncPolicy.automated
> ```
>
> `custom-columns` builds your own table: a title, a colon, and the field to show.

**4. What did Helm install?**

```bash
KUBECONFIG=~/.kube/config2 helm list -n apisix
KUBECONFIG=~/.kube/config2 helm history apisix -n apisix
KUBECONFIG=~/.kube/config2 helm get values apisix -n apisix
KUBECONFIG=~/.kube/config2 helm get manifest apisix -n apisix > live-apisix.yaml
```

**What you should see**:

* `list` shows the release `apisix`, its revision, the chart `apisix-2.14.1` and the app version `3.16.0`.
* `get values` shows only the settings that somebody changed. Add `--all` to see the defaults too.
* `get manifest` prints the complete YAML that Helm applied. The `>` sign saves it in a file. You need this file in E3.

**5. What does an overlay produce?**

```bash
kubectl kustomize ~/manifests/service/banking/overlays/sandbox | grep -A 5 "image:"
```

**What you should see**: the final image name with its tag, and the five lines after it.

#### E2 — Check the connections (these commands change nothing)

**1. Is ArgoCD logged in, and does the branch exist?**

```bash
argocd context
argocd account get-user-info
git ls-remote https://git.paloma.example/mart/manifests.git refs/heads/develop
```

**What you should see**: `Logged In: true`, and one line with a commit ID and `refs/heads/develop`. If `git ls-remote` prints nothing, the branch does not exist. Then every application that follows it becomes `Unknown`.

**2. Is the monitoring alive?**

```bash
KUBECONFIG=~/.kube/config2 kubectl top nodes
KUBECONFIG=~/.kube/config2 kubectl -n signoz get pods
KUBECONFIG=~/.kube/config2 kubectl -n monitoring get servicemonitors
```

**What you should see**: CPU and memory for each node, all SigNoz Pods as `1/1 Running`, and a list of things that Prometheus should scrape.

> **Advanced (optional): how big is the ClickHouse database?**
>
> ```bash
> KUBECONFIG=~/.kube/config2 kubectl -n signoz exec -it chi-signoz-clickhouse-cluster-0-0-0 -- clickhouse-client -q "SELECT database, formatReadableSize(sum(bytes_on_disk)) FROM system.parts WHERE active GROUP BY database"
> ```
>
> You get one line for each database, for example `signoz_logs  38.12 GiB`. Compare it with the value from the day before. If it only grows, the TTL is missing or too long.

**3. Telepresence, in the lab only**

```bash
telepresence version
telepresence connect --namespace mart-app
telepresence list
telepresence intercept mart-auth --port 8080:http
```

**What you should see**: the client and the Traffic Manager should show the same version. `list` says `ready to intercept`, and after the last command `intercepted`. Always name the port. Paloma's services have two (`http` and `grpc`), and Telepresence cannot guess which one you mean.

Leave cleanly when you finish:

```bash
telepresence leave mart-auth
telepresence quit
```

#### E3 — Change something (careful)

> [!CAUTION]
> * `argocd app sync --prune` **deletes** live objects that are not in Git. Run `argocd app diff` first.
> * `helm uninstall` deletes everything that belongs to the release.
> * In production, do this only in an agreed time window, and tell your team.

**1. Sync an application**

```bash
argocd app sync sandbox-mart-auth --dry-run
argocd app sync sandbox-mart-auth
argocd app wait sandbox-mart-auth --health --timeout 300
```

**What you should see**: `--dry-run` only shows the plan. The real sync ends with `Phase: Succeeded`. `wait` returns when the application is healthy, or after 300 seconds.

**2. Pause an application, and start it again**

You did this in Part C. First save the current settings (E1, number 3). Then remove the block:

```bash
KUBECONFIG=~/.kube/config3 kubectl -n argocd patch application sandbox-mart-auth --type merge -p '{"spec":{"syncPolicy":{"automated":null}}}'
```

**What you should see**: `application.argoproj.io/sandbox-mart-auth patched`. `argocd app get` now shows a manual sync policy.

After the work, put back **exactly the values that you saved**:

```bash
KUBECONFIG=~/.kube/config3 kubectl -n argocd patch application sandbox-mart-auth --type merge -p '{"spec":{"syncPolicy":{"automated":{"prune":true,"selfHeal":true}}}}'
```

**3. Prepare a Helm upgrade**

```bash
helm template apisix ~/.cache/helm/repository/apisix-2.14.1.tgz -n apisix -f apisix-values.step3.yaml > new-apisix.yaml
diff -u live-apisix.yaml new-apisix.yaml
```

**What you should see**: `diff -u` compares the running YAML with the new one. Lines with `-` disappear, and lines with `+` are new. If it prints **nothing**, the chart ignored your change. The second command uses a chart file that is already on the disk, so it also works without internet.

**4. Upgrade, and check the Pods**

```bash
KUBECONFIG=~/.kube/config2 helm upgrade apisix apisix/apisix --version 2.14.1 -n apisix -f apisix-values.step3.yaml --wait --timeout 20m
KUBECONFIG=~/.kube/config2 kubectl -n apisix rollout status deploy/apisix --timeout=20m
```

**What you should see**: `Release "apisix" has been upgraded. Happy Helming!`, and then `successfully rolled out`.

Two notes about this command:

* `--version` pins the chart version. Without it, you get the newest chart, perhaps with surprises.
* Use `-f` with a file from Git. Avoid `--reuse-values`. That option keeps old `--set` values that nobody remembers, and it skips new defaults of a newer chart. Since Helm 3.14 there is also `--reset-then-reuse-values`. It takes the new defaults and then adds the old changes. A complete file in Git is still better.

**5. Go back**

```bash
KUBECONFIG=~/.kube/config2 helm rollback apisix 15 -n apisix
argocd app rollback sandbox-mart-auth 11
```

**What you should see**: Helm says `Rollback was a success! Happy Helming!` and creates a new revision. ArgoCD **refuses** a rollback while `automated` is on. That makes sense: it would return to the Git state immediately. For such applications, undo the commit in Git with `git revert <commit>` (Lesson 0021).

**6. Apply an overlay without ArgoCD**

```bash
KUBECONFIG=~/.kube/config3 kubectl apply -k ~/manifests/service/banking/overlays/sandbox --dry-run=server
KUBECONFIG=~/.kube/config3 kubectl apply -k ~/manifests/service/banking/overlays/sandbox
```

**What you should see**: the first command lets the API server check everything, but saves nothing. The second one really applies it, and prints `created` or `configured` for each object.

#### E4 — Check logs and metrics

**1. Why does ArgoCD not sync?** Read the log of the responsible part.

```bash
KUBECONFIG=~/.kube/config3 kubectl -n argocd logs deploy/argocd-repo-server --tail=100
KUBECONFIG=~/.kube/config3 kubectl -n argocd logs statefulset/argocd-application-controller --tail=100
KUBECONFIG=~/.kube/config3 kubectl -n argocd logs deploy/argocd-image-updater-controller --tail=100
```

* The first one tells you about Git and rendering problems.
* The second one tells you about comparing and applying.
* The third one tells you about new image tags. A good round ends with `errors=0`. The text `HTTP Basic: Access denied` means that the login for the registry is wrong. GitLab wants a **PAT** (personal access token) with the right `read_registry` here, not a normal password.

> **Advanced (optional): three useful PromQL queries**
>
> You type these into the web page of Prometheus or Grafana.
>
> **Is a server clock wrong?**
>
> ```promql
> node_time_seconds - timestamp(node_time_seconds)
> ```
>
> The answer should be close to `0` seconds. In the story from Section 2 it was about `171`. The metric `node_timex_sync_status` is `0` when the system says "my clock is not synchronised".
>
> **Is a container slowed down by its CPU limit?**
>
> ```promql
> rate(container_cpu_cfs_throttled_periods_total[5m]) / rate(container_cpu_cfs_periods_total[5m])
> ```
>
> `rate(...[5m])` means "how fast did this counter grow in the last 5 minutes?" A result below `0.05` (5%) is usually fine. A high value means that the CPU limit is too tight, even if the average CPU looks normal (Lesson 0012).
>
> **Did a container restart recently?**
>
> ```promql
> increase(kube_pod_container_status_restarts_total[15m]) > 0
> ```
>
> An empty answer is good news.

### 🔎 Going deeper (optional, skip on first read): low-level checks

**1. Is the Telepresence bridge there?**

```bash
ip -brief addr | grep tel
ip route | grep tel0
```

**What you should see**: a network card with the name `tel0`, and routes that send cluster addresses into it. After `telepresence quit`, both are gone.

**2. Can the Image Updater see the tags in the registry?** GitLab's registry needs two steps. First ask for a short-lived token:

```bash
curl -s -u "<registry-user>:<pat-token>" "https://git.paloma.example/jwt/auth?service=container_registry&scope=repository:mart/banking:pull"
```

**What you should see**: an answer that contains `"token":"<long text>"`. Copy the long text, and use it here:

```bash
curl -s -H "Authorization: Bearer <long text>" https://git.paloma.example:5050/v2/mart/banking/tags/list
```

**What you should see**: a list of tags. If you skip the first step and send your PAT directly, you get `401 Unauthorized`, even with a correct PAT. That is normal for this registry. Lesson 0017 explains `curl`.

---

## 7. Configuration, Line by Line

You already wrote a `kustomization.yaml` (Part A), a chart (Part B) and an `Application` (Part C). Here are bigger examples from real use.

### 7.1 A Helm chart that contains another chart

```yaml
# Chart.yaml
apiVersion: v2
name: mart-gateway-addon
description: Paloma API gateway wrapper chart
type: application
version: 1.4.0
appVersion: "3.16.0"
dependencies:
  - name: apisix
    version: "2.14.1"
    repository: "https://charts.apiseven.com"
    condition: apisix.enabled
```

```yaml
# values.yaml
apisix:
  enabled: true
  replicaCount: 4
  image:
    repository: git.paloma.example:5050/mirror/apisix
    tag: "3.16.0-debian"
```

* `apiVersion: v2` is the chart format since Helm 3. The old format was `v1`.
* `name` and `description` are for people.
* `type: application` means that you can install it. The other type, `library`, contains only helpers for other charts.
* `version: 1.4.0` is the version of this chart.
* `appVersion: "3.16.0"` is the version of the program. It is only information. It does not change the image. The quotes keep YAML from reading it as a number.
* `dependencies` lists the charts inside this chart. `helm dependency update` downloads them.
* `condition: apisix.enabled` means: use the subchart only if this value is `true`.
* In `values.yaml`, all settings for the subchart stand under its name, `apisix:`.
* `image.repository` points to Paloma's own copy of the image, because foreign registries are not always reachable from its network.

### 7.2 A larger Kustomize overlay (second reading)

You know `namespace`, `resources`, `images`, `configMapGenerator` and `patches` from Part A. The other fields are for later. You do not need them for the exercises.

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: mart-app

resources:
  - ../../base

components:
  - ../../components/pdb-strict

configMapGenerator:
  - name: banking-config
    literals:
      - LOG_LEVEL=info
      - OTEL_ENV=prod

images:
  - name: git.paloma.example:5050/mart/banking
    newTag: latest-8a1c4d2

patches:
  - path: patch-replicas.yaml
  - target:
      kind: Deployment
      name: mart-banking
    patch: |-
      - op: replace
        path: /spec/template/spec/containers/0/resources/limits/memory
        value: 512Mi

replacements:
  - source:
      kind: ConfigMap
      name: banking-config
      fieldPath: metadata.name
    targets:
      - select:
          kind: Deployment
          name: mart-banking
        fieldPaths:
          - spec.template.spec.containers.[name=banking].envFrom.0.configMapRef.name
```

* `namespace`, `resources`, `configMapGenerator` and `images` are the same as in your practice.
* `components` switches on an optional feature. Here it adds a rule that keeps enough copies alive during maintenance.
* The `images` part is the place where ArgoCD Image Updater writes a new tag. In `latest-8a1c4d2`, the word `latest` is only a prefix for builds from the main branch. The SHA makes the tag unique.
* The first patch reads a file, like yours.
* The second patch is a JSON 6902 patch. `target` chooses the object. `op: replace` changes a value. `path` is the way to the field. `containers/0` means "the first container", because computers often count from zero.
* `replacements` copies the name of the ConfigMap into the Deployment. `[name=banking]` finds a container by its name, and `envFrom.0` is the first entry of a list. For a ConfigMap name, Kustomize already does this by itself. The example only shows how the feature is written.

### 7.3 ArgoCD: Application, AppProject and ApplicationSet (second reading)

The first block is an `Application`, as in Part C. The other two kinds are for teams with many applications. You can skip them for now.

```yaml
# Application: one service in the lab
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: sandbox-mart-auth
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: mart-lab-project
  source:
    repoURL: https://git.paloma.example/mart/manifests.git
    targetRevision: develop
    path: service/auth/overlays/sandbox
  destination:
    server: https://kubernetes.default.svc
    namespace: mart-app
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - PruneLast=true
      - CreateNamespace=false
```

* `finalizers` is a small line with a big effect. With it, deleting this Application also deletes everything it installed. Without it, the installed objects stay.
* `project` names the fence that applies.
* `targetRevision: develop` is the Git branch. It can also be a tag or a commit.
* `path` is the overlay folder. ArgoCD sees the `kustomization.yaml` and renders it.
* `automated`, `prune` and `selfHeal` are the three switches from Section 3.4.
* `PruneLast=true` deletes old objects only after everything else has succeeded.
* `CreateNamespace=false` means that somebody else creates the namespace.

```yaml
# AppProject: the fence around the lab applications
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: mart-lab-project
  namespace: argocd
spec:
  description: Restricts lab apps to mart/manifests and mart-app namespace
  sourceRepos:
    - https://git.paloma.example/mart/manifests.git
  destinations:
    - namespace: mart-app
      server: https://kubernetes.default.svc
  clusterResourceWhitelist:
    - group: ""
      kind: Namespace
```

* `sourceRepos`: only this repository is allowed.
* `destinations`: only this namespace in this cluster is allowed.
* `clusterResourceWhitelist`: of all cluster-wide objects, only a Namespace may be created. The empty `group: ""` is the name of the core API group.

```yaml
# ApplicationSet: a stamp that creates one Application for each service
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: mart-lab-services
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - service: auth
          - service: banking
          - service: sales
  template:
    metadata:
      name: "sandbox-mart-{{service}}"
    spec:
      project: mart-lab-project
      source:
        repoURL: https://git.paloma.example/mart/manifests.git
        targetRevision: develop
        path: "service/{{service}}/overlays/sandbox"
      destination:
        server: https://kubernetes.default.svc
        namespace: mart-app
```

* `generators` produces the list. Here it has three entries.
* `template` is the form that is filled in for each entry. `{{service}}` becomes `auth`, `banking` and `sales`.
* The result is three Applications. To add a fourth service, you add one line.
* These curly brackets look like Helm, but ArgoCD fills them in. Newer examples often set `goTemplate: true` and write `{{.service}}`.

### 7.4 A ServiceMonitor for Prometheus

How does Prometheus learn about a new program? Many clusters use the **Prometheus Operator**, a helper that configures Prometheus. A **`ServiceMonitor`** is a small object that tells this helper: "visit this Service, and read its numbers". It lives in the cluster next to your program.

Prometheus calls everything that it visits a **target**. "0 targets" means that it found nothing to visit.

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: mart-banking-metrics
  namespace: mart-app
  labels:
    release: prometheus-stack
spec:
  selector:
    matchLabels:
      app: mart-banking
  namespaceSelector:
    matchNames:
      - mart-app
  endpoints:
    - port: http
      path: /metrics
      interval: 15s
```

* `labels: release: prometheus-stack` is the entry ticket. Many Prometheus installations accept only ServiceMonitors with a certain label.
* `selector` looks for **Services** with this label. It does not look for Pods.
* `namespaceSelector` says in which namespaces to look.
* `port: http` is the **name** of the port in the Service. A number does not work here.
* `path` and `interval`: read `/metrics` every 15 seconds.

Prometheus finds nothing if one of these three things is wrong: the entry ticket, the label of the Service, or the name of the port.

> 🔎 **Going deeper (optional, skip on first read): two rules for operators**
>
> * In the OTel Collector, put `memory_limiter` first and `batch` last in the list of processors.
> * In Alertmanager, connect `route.receiver` to a real webhook, mailbox or chat. Never leave `"null"` as the only receiver.

### 🔎 Going deeper (optional, skip on first read): field reference

This is a dictionary, not a text. Come back when you meet one of these fields at work. Each block has the same ten lines: type, meaning, allowed values, an example, the reason it exists, daily use, how to read it in outputs, typical trouble and related fields.

#### Helm `Chart.yaml` and `values.yaml`

```
FIELD:           Chart.yaml -> .version
TYPE:            String (SemVer 2.0)
MEANING:         The version number of the Helm Chart packaging itself (templates + defaults).
EXPECTED VALUES: Any valid SemVer string like "1.4.0" or "2.14.1". Required field.
EXAMPLE:         version: 1.4.0
WHY IT EXISTS:   Separates chart template/bugfix changes from application code releases.
OPERATIONAL USE: Passed to "helm upgrade --version 2.14.1" to pin exact chart templates.
OUTPUT INTERPRETATION: Shown in the CHART column of "helm list" (e.g., apisix-2.14.1).
TROUBLESHOOTING: If chart packaging fails lint, check that version follows MAJOR.MINOR.PATCH.
RELATED FIELDS:  .appVersion, .dependencies[*].version

FIELD:           Chart.yaml -> .appVersion
TYPE:            String (quoted recommended)
MEANING:         The version of the actual application software running inside the Pods.
EXPECTED VALUES: Optional string (e.g., "3.16.0" or "v1.2.3"). Quote numbers like "3.16" so YAML does not parse them as floats.
EXAMPLE:         appVersion: "3.16.0"
WHY IT EXISTS:   Informational metadata telling operators what software version the chart deploys.
OPERATIONAL USE: Displayed in "helm list" under APP VERSION; sometimes referenced via {{ .Chart.AppVersion }}.
OUTPUT INTERPRETATION: Does NOT automatically change container image tags unless a template explicitly uses .Chart.AppVersion.
TROUBLESHOOTING: Seeing old appVersion in "helm list" when you changed values.yaml image.tag is normal; appVersion comes from Chart.yaml.
RELATED FIELDS:  .version, values.yaml -> image.tag

FIELD:           Chart.yaml -> .dependencies[*]
TYPE:            Array of dependency objects ({name, version, repository, condition})
MEANING:         Declares subcharts that Helm should bundle into charts/ and render alongside this chart.
EXPECTED VALUES: Optional list; version supports SemVer ranges ("^2.14.0") or exact pins ("2.14.1").
EXAMPLE:         dependencies: [{name: apisix, version: "2.14.1", repository: "https://charts.apiseven.com"}]
WHY IT EXISTS:   Lets teams reuse existing charts (like Redis or APISIX) inside a higher-level umbrella chart.
OPERATIONAL USE: Run "helm dependency update" after editing this list to refresh Chart.lock and charts/*.tgz.
OUTPUT INTERPRETATION: Subchart values live under a top-level key matching the subchart's name (e.g., apisix:).
TROUBLESHOOTING: "found in Chart.yaml, but missing in charts/ directory" means you forgot to run "helm dependency update".
RELATED FIELDS:  values.yaml -> <subchart-name>

FIELD:           values.yaml -> .replicaCount (and .image.tag)
TYPE:            Integer / String (chart-defined schema)
MEANING:         User-facing knobs consumed by Go templates inside templates/ via {{ .Values.replicaCount }}.
EXPECTED VALUES: Defined per chart (check chart's values.yaml or values.schema.json). Optional if chart provides defaults.
EXAMPLE:         replicaCount: 4
WHY IT EXISTS:   Allows one chart to serve dev (1 replica) and prod (4 replicas) without editing templates.
OPERATIONAL USE: Overridden via "-f prod-values.yaml" in Git or "--set replicaCount=4".
OUTPUT INTERPRETATION: Inspect with "helm get values <rel>" (overrides) or "--all" (merged).
TROUBLESHOOTING: If changing a value does nothing, run "helm template" — the chart probably uses a different key path or hardcodes the setting.
RELATED FIELDS:  Chart.yaml -> .dependencies[*].condition
```

#### Kustomize `kustomization.yaml`

```
FIELD:           kustomization.yaml -> .patches
TYPE:            Array of objects ({path} or {target, patch})
MEANING:         Applies Strategic Merge patches or JSON 6902 patches on top of base resources.
EXPECTED VALUES: Optional list. Replaces deprecated patchesStrategicMerge and patchesJson6902 in Kustomize v5+.
EXAMPLE:         patches: [{path: patch-replicas.yaml}]
WHY IT EXISTS:   Lets overlays tweak only environment differences (CPU, replicas) without duplicating base YAML.
OPERATIONAL USE: Used in overlays/sandbox and overlays/prod inside ~/manifests.
OUTPUT INTERPRETATION: Run "kubectl kustomize <dir>" to verify the patch actually matched your target resource.
TROUBLESHOOTING: "no matches for Id" means target kind/name/group in your patch does not match any resource in resources:.
RELATED FIELDS:  .resources, .components

FIELD:           kustomization.yaml -> .configMapGenerator / .secretGenerator
TYPE:            Array of generator objects
MEANING:         Builds ConfigMap or Secret resources from files/literals and appends a content hash to their name.
EXPECTED VALUES: Optional list; requires name: and literals:/envs:/files:.
EXAMPLE:         configMapGenerator: [{name: banking-config, literals: ["LOG_LEVEL=info"]}]
WHY IT EXISTS:   Automatically updates Pod references and triggers a rolling restart whenever config data changes.
OPERATIONAL USE: Ensures Pods never run with stale environment variables after a config commit.
OUTPUT INTERPRETATION: Deployed name looks like "banking-config-7f9c2b8d4m".
TROUBLESHOOTING: If a Deployment does not restart, check that it references "banking-config" cleanly so Kustomize can rewrite the name.
RELATED FIELDS:  .generatorOptions.disableNameSuffixHash

FIELD:           kustomization.yaml -> .components
TYPE:            Array of file paths or URLs
MEANING:         Includes reusable, optional Kustomize feature bundles (resources + patches) into an overlay.
EXPECTED VALUES: Optional list pointing to folders whose kustomization.yaml has kind: Component.
EXAMPLE:         components: ["../../components/pdb-strict"]
WHY IT EXISTS:   Avoids copy-pasting shared features (like PDBs or sidecars) across 14 service overlays.
OPERATIONAL USE: Prod overlays include pdb-strict and monitoring components; sandbox overlays skip them.
OUTPUT INTERPRETATION: Rendered objects appear in "kubectl kustomize" output just like base resources.
TROUBLESHOOTING: Error "kind must be Component" means the referenced folder used kind: Kustomization instead of Component.
RELATED FIELDS:  .resources, .patches

FIELD:           kustomization.yaml -> .replacements
TYPE:            Array of {source, targets} objects
MEANING:         Copies a field value from one resource into one or more target resource fields.
EXPECTED VALUES: Optional list (replaces deprecated vars).
EXAMPLE:         replacements: [{source: {kind: ConfigMap, name: banking-config, fieldPath: metadata.name}, targets: [...]}]
WHY IT EXISTS:   Passes dynamic values (like hashed names or Service hosts) between objects without templates.
OPERATIONAL USE: Wires generated names or shared domain names into env vars, Ingress hosts, or annotations.
OUTPUT INTERPRETATION: Target field shows the copied value in "kubectl kustomize" output.
TROUBLESHOOTING: Empty or error means source fieldPath did not exist or target selector matched zero resources.
RELATED FIELDS:  .configMapGenerator, .patches
```

#### ArgoCD `Application`, `ApplicationSet` and `AppProject`

```
FIELD:           Application -> .metadata.finalizers
TYPE:            Array of strings
MEANING:         Controls cascading deletion when the ArgoCD Application object itself is deleted.
EXPECTED VALUES: Optional. Standard value: ["resources-finalizer.argocd.argoproj.io"].
EXAMPLE:         finalizers: ["resources-finalizer.argocd.argoproj.io"]
WHY IT EXISTS:   Prevents orphaned workloads—or accidentally wiping production workloads—when removing an Application.
OPERATIONAL USE: Remove the finalizer BEFORE deleting an Application if you want to unmanage it while keeping Pods running.
OUTPUT INTERPRETATION: With the finalizer, "kubectl delete app <name>" deletes every Deployment/Service it owns!
TROUBLESHOOTING: Application stuck in "Terminating" means ArgoCD cannot delete a child resource (check permissions or stuck PVC).
RELATED FIELDS:  .spec.syncPolicy.automated.prune

FIELD:           Application -> .spec.source.targetRevision
TYPE:            String
MEANING:         Git branch, tag, or commit SHA (or Helm chart version) that ArgoCD renders.
EXPECTED VALUES: Branch ("develop", "main"), tag ("v1.2.0"), SHA, or "HEAD". Optional for Git (if omitted: HEAD), but always write it.
EXAMPLE:         targetRevision: develop
WHY IT EXISTS:   Separates lab tracking ("develop") from production tracking ("main").
OPERATIONAL USE: Pin to a commit SHA or release tag for strict prod control; track "develop" in lab.
OUTPUT INTERPRETATION: Shown in "argocd app get" next to Sync Status (e.g., "Synced to develop (3f2a9c1)").
TROUBLESHOOTING: "Unknown: unable to resolve 'develop' to a commit SHA" means someone deleted the branch in GitLab!
RELATED FIELDS:  .spec.source.repoURL, .spec.source.path

FIELD:           Application -> .spec.source.path
TYPE:            String
MEANING:         Folder inside the Git repository containing raw YAML, a Kustomize kustomization.yaml, or a Helm Chart.yaml.
EXPECTED VALUES: Relative directory path inside repoURL (e.g., "service/auth/overlays/sandbox").
EXAMPLE:         path: service/auth/overlays/sandbox
WHY IT EXISTS:   Lets one monorepo (~/manifests) hold dozens of services and environments cleanly.
OPERATIONAL USE: ArgoCD auto-detects kustomization.yaml or Chart.yaml inside this directory.
OUTPUT INTERPRETATION: Displayed under Path in "argocd app get".
TROUBLESHOOTING: With prune: true, a path to the wrong folder is dangerous: ArgoCD deletes the objects that are missing there. Only a completely empty result is refused, unless allowEmpty: true is set.
RELATED FIELDS:  .spec.source.targetRevision, .spec.syncPolicy.automated.prune

FIELD:           Application -> .spec.syncPolicy.automated.prune
TYPE:            Boolean
MEANING:         Tells ArgoCD whether to delete live cluster objects that no longer exist in Git.
EXPECTED VALUES: true or false (default: false).
EXAMPLE:         prune: true
WHY IT EXISTS:   Stops deleted manifests from lingering as zombie objects in the cluster.
OPERATIONAL USE: Safe when paired with PruneLast=true and good code review; dangerous if the path points to the wrong folder.
OUTPUT INTERPRETATION: Listed in "argocd app get" under Sync Policy as "Automated (Prune)".
TROUBLESHOOTING: If a resource vanishes unexpectedly, check recent Git commits removing files or changing .spec.source.path.
RELATED FIELDS:  .spec.syncPolicy.automated.selfHeal, .spec.syncPolicy.syncOptions

FIELD:           Application -> .spec.syncPolicy.automated.selfHeal
TYPE:            Boolean
MEANING:         Forces ArgoCD to automatically re-apply Git state if someone edits live cluster objects manually.
EXPECTED VALUES: true or false (default: false).
EXAMPLE:         selfHeal: true
WHY IT EXISTS:   Stops configuration drift from "kubectl edit" or manual "kubectl scale" commands.
OPERATIONAL USE: Must be disabled (by removing the whole automated block) before manual maintenance like pg-sync!
OUTPUT INTERPRETATION: When active, manual edits revert within ~5 seconds without any new Git commit.
TROUBLESHOOTING: "Why did my replicas jump back from 0 to 2?" -> selfHeal=true or automated saw a new Image Updater commit.
RELATED FIELDS:  .spec.syncPolicy.automated

FIELD:           ApplicationSet -> .spec.generators & .spec.template
TYPE:            Array of generator objects / Application spec template
MEANING:         Generates multiple ArgoCD Application resources dynamically from a list, Git folders, or clusters.
EXPECTED VALUES: One or more generators (list, git, clusters, matrix) + an Application template with {{variables}}.
EXAMPLE:         generators: [{list: {elements: [{service: auth}]}}]
WHY IT EXISTS:   Eliminates copy-pasting 15 nearly identical Application YAML files.
OPERATIONAL USE: Standard way to manage multi-service microservices or multi-cluster fleet add-ons.
OUTPUT INTERPRETATION: Creates child Application objects owned by the ApplicationSet (visible in "argocd app list").
TROUBLESHOOTING: If child apps disappear suddenly, check ApplicationSet controller logs—a generator that returns fewer entries (for example after a folder was renamed) removes the matching apps. A generator that fails removes nothing. preserveResourcesOnDeletion keeps the running objects even if the Application is deleted.
RELATED FIELDS:  Application -> .spec.source.path

FIELD:           AppProject -> .spec.sourceRepos & .spec.destinations
TYPE:            Arrays of strings / {server, namespace} objects
MEANING:         Security allow-lists restricting which Git repos and cluster/namespaces Applications in this project can touch.
EXPECTED VALUES: Exact URLs/namespaces or "*" wildcard (avoid "*" in prod!).
EXAMPLE:         sourceRepos: ["https://git.paloma.example/mart/manifests.git"]
WHY IT EXISTS:   Prevents a dev team's Application from reading an untrusted Git repo or deploying into kube-system.
OPERATIONAL USE: Create separate AppProjects for lab, prod-apps, and platform-infra.
OUTPUT INTERPRETATION: Violations fail sync with "application repo ... is not permitted in project ...".
TROUBLESHOOTING: When adding a new namespace or Helm repo, add it to the AppProject first or ArgoCD refuses to sync.
RELATED FIELDS:  Application -> .spec.project, AppProject -> .spec.clusterResourceWhitelist
```

#### Prometheus `ServiceMonitor`

```
FIELD:           ServiceMonitor -> .spec.selector
TYPE:            LabelSelector object (matchLabels / matchExpressions)
MEANING:         Matches the Kubernetes Service labels (NOT Pod labels directly!) that Prometheus should discover.
EXPECTED VALUES: Must match labels on the target Service's metadata.labels. Required.
EXAMPLE:         selector: {matchLabels: {app: mart-banking}}
WHY IT EXISTS:   Decouples monitoring configuration from static IP addresses as Pods scale and restart.
OPERATIONAL USE: Always verify the target Service actually carries these labels ("kubectl get svc --show-labels").
OUTPUT INTERPRETATION: Appears in Prometheus UI under Status -> Targets once matched.
TROUBLESHOOTING: Target missing in Prometheus? 90% of the time either Service labels, port name, or Prometheus's serviceMonitorSelector label (e.g., release: prometheus-stack) does not match!
RELATED FIELDS:  .spec.endpoints[*].port, .spec.namespaceSelector

FIELD:           ServiceMonitor -> .spec.endpoints[*].port
TYPE:            String (named port!)
MEANING:         The NAME of the port on the Kubernetes Service (not the numeric port number!).
EXPECTED VALUES: String matching spec.ports[*].name on the Service (e.g., "http" or "metrics").
EXAMPLE:         port: http
WHY IT EXISTS:   Allows Services to remap container port numbers without breaking scrape configs.
OPERATIONAL USE: Pair with path: /metrics and interval: 15s (or 30s to save storage).
OUTPUT INTERPRETATION: Scrapes every EndpointSlice IP backing that Service on the resolved port.
TROUBLESHOOTING: Using a number like "8080" instead of the port name "http" silently results in zero scraped targets!
RELATED FIELDS:  Service -> .spec.ports[*].name, PodMonitor -> .spec.podMetricsEndpoints

FIELD:           ServiceMonitor -> .spec.namespaceSelector
TYPE:            Object ({matchNames: [...]} or {any: true})
MEANING:         Specifies which namespaces Prometheus should search for Services matching .spec.selector.
EXPECTED VALUES: List of namespace names or any: true; if omitted, searches only the ServiceMonitor's own namespace.
EXAMPLE:         namespaceSelector: {matchNames: ["mart-app"]}
WHY IT EXISTS:   Allows a central ServiceMonitor in monitoring/ to scrape Services in mart-app/, or vice versa.
OPERATIONAL USE: Keep ServiceMonitors in each app namespace with explicit matchNames for clean team ownership.
OUTPUT INTERPRETATION: Missing namespace in matchNames yields 0 targets even when labels match.
TROUBLESHOOTING: Ensure Prometheus's RBAC ClusterRole permits listing Services/Endpoints in the target namespace.
RELATED FIELDS:  .spec.selector
```

---

## 8. What Can You Change?

"Blast radius" means: how much breaks if this value is wrong?

| Setting | Where | Usual default | Blast radius |
| :--- | :--- | :--- | :--- |
| `selfHeal` | Application, `spec.syncPolicy.automated` | `false` | **High.** `true` undoes emergency repairs. `false` lets differences stay. |
| `prune` | Application, `spec.syncPolicy.automated` | `false` | **High.** With a wrong `path`, live objects are deleted. |
| `targetRevision` | Application, `spec.source` | none | **Critical.** If the branch is deleted, all applications on it become `Unknown`. |
| How often Git is read | `argocd-cm`, `timeout.reconciliation` | About 3 minutes | **Low.** Changes arrive faster or slower. |
| `allowTags` of Image Updater | Its configuration | none | **Critical.** A loose pattern can bring the wrong builds into a cluster (Story 3). |
| `-f` or `--reuse-values` | Helm command | `-f` | **High.** `--reuse-values` keeps settings that Git does not know. |
| `memory_limiter.limit_mib` | OTel Collector | none | **Medium.** If it is higher than the Pod limit, the Pod is killed for using too much memory. |
| ClickHouse TTL | SigNoz settings | Depends on the version | **High.** Too long fills the disk. Too short loses the history of an incident. |
| `route.receiver` | Alertmanager | Often `"null"` | **Critical.** Alerts disappear silently. |
| Size and number of log files | Kubelet, `containerLogMaxSize` and `containerLogMaxFiles` | `10Mi` and `5` | **Medium.** Too big fills the disk of the node. |

---

## 9. Troubleshooting

### Story 1: The programs that would not stay off

**What you see.** You want to load a database backup in the lab. No program may write during that time, so you scale all of them to zero. Seconds later, they are running again and write into the half-finished database.

**What is happening.** ArgoCD manages these programs. Git says "two copies". `selfHeal` puts them back.

**The second surprise.** You turn off `selfHeal`. The programs stay off for about four minutes. Then they come back again. This time the reason is different: Image Updater made a commit in Git. The `automated` block reacts to new commits, and the sync restores the number of copies.

**How to find it.**

```bash
KUBECONFIG=~/.kube/config3 kubectl -n argocd get app sandbox-mart-auth -o yaml | grep -A 4 automated
```

If you see an `automated:` block, ArgoCD will act, in one way or another.

**The fix.**

1. Save the `automated` block of each application. They are not all the same.
2. Remove the whole block.
3. Do the database work.
4. Put back exactly the saved blocks.

**How to avoid it.** If a script does this work, let it restore the blocks even when it fails in the middle. In a shell script, the word for this is `trap`.

### Story 2: Everything is `Unknown`

**What you see.** All 15 lab applications show `Unknown` at the same moment. The programs still work. But no new version arrives.

**What is happening.** When everything fails at once, look for something that everything shares. Here all applications follow the same Git branch, `develop`. Somebody merged a merge request and left the box "Delete source branch" checked. The branch is gone.

**How to find it.**

```bash
KUBECONFIG=~/.kube/config3 kubectl -n argocd describe app sandbox-mart-auth | grep -A 6 Conditions
git ls-remote https://git.paloma.example/mart/manifests.git refs/heads/develop
```

The first command shows `unable to resolve 'develop' to a commit SHA`. The second one prints nothing.

**The fix.** Create the branch again from a good commit. In this case `main` was good:

```bash
git push origin origin/main:refs/heads/develop
argocd app get sandbox-mart-auth --refresh
```

The first command says: "take what `main` contains, and put it on the server as `develop`". It writes to the shared repository, so agree on it with your team.

**How to avoid it.** Protect the branch in the GitLab settings. A protected branch cannot be deleted by accident.

### Story 3: The dev cluster runs production code

**What you see.** A developer merges a fix into `develop`. It never appears in the dev environment. But a change that was meant for production does appear there.

**What is happening.** Image Updater looks for new image tags. The rule for allowed tags was this pattern:

```
^(latest|develop|sandbox)-[0-9a-f]+$
```

It means "`latest` or `develop` or `sandbox`, then a dash and a commit ID". The updater takes the *newest* image that fits. Builds from `main` get the prefix `latest`, and they happen more often. So they almost always win.

**How to find it.**

```bash
KUBECONFIG=~/.kube/config3 kubectl -n mart-app describe deploy mart-banking | grep Image
KUBECONFIG=~/.kube/config3 kubectl -n argocd logs deploy/argocd-image-updater-controller --tail=200 | grep -i "setting new image"
```

The first command shows a tag that starts with `latest-` instead of `develop-`. That is the proof.

**The fix.** Allow only one kind: `^develop-[0-9a-f]+$`. A service without such an image logs `no available image found` and keeps its old version. That is safe and expected.

**How to avoid it.** "Allowed" is not the same as "preferred". Write patterns that match only what you want.

### If you see this, look there

| What you see | Likely cause | First command |
| :--- | :--- | :--- |
| `Unknown`: `unable to resolve '<branch>'` | Branch deleted, or Git not reachable | `git ls-remote <repo> refs/heads/<branch>` |
| `Synced` and `Degraded` | The YAML arrived, but the Pod does not run | `kubectl -n <ns> describe pod <pod>` |
| `Synced` and `Healthy`, but customers see errors | Wrong setting, or a weak health check | `kubectl -n <ns> logs deploy/<name> --tail=100` |
| Your manual change disappears in seconds | `selfHeal` | `argocd app get <app>` |
| `argocd app rollback` is refused | `automated` is on | Use `git revert` instead |
| `helm upgrade --wait` ends with `context deadline exceeded` | The rollout is slow, or broken | `kubectl -n <ns> rollout status deploy/<name>` |
| A Helm value has no effect | The chart does not read it | `helm template ... \| grep <setting>` |
| ServiceMonitor finds 0 targets | Label or port name does not match | `kubectl -n <ns> get svc --show-labels` |
| Prometheus shows an alert, but nobody gets a message | Alertmanager sends it to `"null"` | Read `route.receiver` |
| SigNoz page is empty | ClickHouse is down, or its disk is full | `kubectl -n signoz get pods` |
| Telepresence: `multiple interceptable ports` | The service has two ports | Add `--port 8080:http` |

---

## 10. Callouts

### ⚠️ Exam Alert (CKA, CKAD, GitOps certificates)

* Deleting an ArgoCD `Application` with the finalizer `resources-finalizer.argocd.argoproj.io` deletes everything it installed: Deployments, Services and even storage claims. Remove the finalizer first if you only want ArgoCD to let go.
* `helm rollback <release> 15` creates a **new** revision. From revision 16 you get 17, not 15.
* A `ServiceMonitor` selects **Services**, not Pods. Its `port` is a **name**, not a number.

### 🧠 Retrieval Practice

Answer without looking.

1. How can an application be `Synced` and `Degraded` at the same time?
2. What does `selfHeal` react to? What does `automated` react to?
3. Why does Kustomize add a hash to the name of a ConfigMap?
4. Which signal tells you *where* a request is slow?

### ⚡ Common Mistake

* **Trusting the name of the context.** Two access files can use the same name for different clusters. Look at the server address before you change something.
* **Using `--reuse-values` in a chart upgrade.** Old `--set` values stay hidden. Save them with `helm get values`, put them into the file in Git, and use `-f`.

### 📋 Key Concept

**Git is the truth, and the cluster is a mirror.** A change made only in the cluster is temporary. It disappears with the next sync, the next upgrade or the next rebuild. The same is true for Helm: the values file in Git describes the release.

### 💡 Pro Tip

If `helm upgrade --wait` ends with `context deadline exceeded`, do not roll back immediately. It means "I stopped waiting", not "it is broken". Look at `kubectl rollout status` first. Paloma once upgraded its gateway with four copies, and each had to be on a different node. This took about 14 minutes, but Helm waited only 10. The rollout was fine.

### 🔬 Hands-On Exercise

Add a third environment to `~/shop`, called `staging`. It should have two copies, the log level `info` and the namespace `shop-staging`.

1. Copy the folder `overlays/prod` to `overlays/staging`: `cp -r overlays/prod overlays/staging`.
2. Change three values.
3. Check with `kubectl kustomize overlays/staging | grep replicas`.
4. Count how many lines are different from `prod`. That small number is the reason why Kustomize exists.

---

## 11. Cheat Sheet

| I want to… | Command |
| :--- | :--- |
| See the final YAML of an overlay | `kubectl kustomize <dir>` |
| Apply an overlay | `kubectl apply -k <dir>` |
| List releases / see their history | `helm list -n <ns>` / `helm history <rel> -n <ns>` |
| See changed settings of a release | `helm get values <rel> -n <ns>` |
| Render a chart without installing it | `helm template <rel> <chart> -n <ns> -f values.yaml` |
| Upgrade | `helm upgrade <rel> <chart> -n <ns> -f values.yaml --wait --timeout 20m` |
| Go back with Helm | `helm rollback <rel> <rev> -n <ns>` |
| List / look at ArgoCD applications | `argocd app list` / `argocd app get <app> --refresh` |
| The same without the `argocd` program | `kubectl -n argocd get applications` |
| See what a sync would change | `argocd app diff <app>` |
| Sync | `argocd app sync <app>` |
| Pause | Patch `spec.syncPolicy.automated` to `null` |
| Does a branch exist? | `git ls-remote <repo> refs/heads/<branch>` |
| Which cluster am I using? | `kubectl config view --minify \| grep server` |
| Did the Pods really change? | `kubectl -n <ns> rollout status deploy/<name>` |
| Intercept with Telepresence | `telepresence intercept <svc> --port 8080:http` |
| Check server clocks (PromQL) | `node_time_seconds - timestamp(node_time_seconds)` |

---

## 12. Exercises

### A. Knowledge check

1. Why do `Synced` and `Healthy` together not guarantee that customers can buy something?
2. Why should a pipeline push `develop-<sha>` instead of overwriting `latest`?
3. Months ago, somebody ran `helm upgrade --set replicaCount=4`. Today you run `helm upgrade -f values.yaml`, and the file does not mention `replicaCount`. What happens?
4. Why should a program in a container write logs to stdout, and not to `/var/log/app.log`?

### B. Predict the output

1. You push a commit to `develop`, and immediately run `argocd app diff sandbox-mart-auth`. What do you expect? How do you make ArgoCD read Git now?
2. You run `kubectl kustomize overlays/dev | grep "name: shop-config"`. How many lines do you get, and why is there a code at the end of the name?

### C. Read this YAML

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: mart-sales-mon
  namespace: mart-app
spec:
  selector:
    matchLabels:
      app: mart-sales
  endpoints:
    - port: "8080"
      path: /metrics
```

1. Prometheus finds no targets. Why?
2. The Service has `ports: [{name: http, port: 8080}]`. You correct the port. Prometheus still finds nothing. Name two other possible reasons.

### D. Troubleshooting

You scale `mart-banking` to zero for database work. Ten seconds later, it runs again. You turn off `selfHeal` and scale to zero again. Four minutes later, it runs again.

* Hint 1: who manages this Deployment?
* Hint 2: did something new arrive in Git during those four minutes?

What is the correct order of steps?

### E. Challenge

Plan a new service, `mart-notify`, which sends messages to customers. Work on paper, or in a practice folder.

1. Draw the folder tree with a base and the overlays `sandbox` and `prod`.
2. Write the `prod` overlay: `LOG_LEVEL=warn`, image tag `v1.2.0`, three copies.
3. Write the ArgoCD `Application` for prod. It follows `main`, and a person must start each sync.

### F. Can you do this now?

* [ ] I can explain base and overlay to a friend.
* [ ] I can render an overlay and find a wrong patch name.
* [ ] I can explain chart, values, release and revision.
* [ ] I know the difference between the chart's `version` and `appVersion`.
* [ ] I check a Helm change with `helm template` before I use it.
* [ ] I can explain Synced, Healthy and "really working".
* [ ] I can pause an ArgoCD application correctly and start it again.
* [ ] I can say when I need metrics, traces and logs.
* [ ] I know where alerts from my system go, and that a person reads them.

---

### Answer Key

**A1.** `Synced` compares YAML with Git. `Healthy` checks that the Pods are ready. If the health check only asks "is the port open?", a wrong database password or an expired key does not show up. Customers get errors while both states are green.

**A2.** There are three reasons. First, the YAML does not change, because it still says `latest`. So ArgoCD has nothing to do, and Kubernetes starts no new Pods. Second, two Pods with the same tag can run different code, if one of them started before the new push and the other one after it. Third, you cannot go back, because the name now points to the new image. A tag with the commit SHA solves all three.

(For the tag `latest`, Kubernetes normally asks the registry at every start of a Pod. If somebody sets `imagePullPolicy: IfNotPresent`, a node can also keep using its old copy.)

**A3.** Helm starts from the chart defaults and adds only your file. The forgotten `4` is lost, and the number goes back to the default, often `1`. This is why every setting belongs in the file in Git.

**A4.** Kubernetes collects stdout and stderr by itself, limits the file size, and shows them with `kubectl logs`. A central collector finds them as well. A private file inside the container disappears with the container, and nobody limits its size.

**B1.** Probably nothing. ArgoCD may still use the commit that it read up to three minutes ago. Use `argocd app get sandbox-mart-auth --refresh` first.

**B2.** Two lines: the name of the ConfigMap itself, and the reference in the Deployment. The code is calculated from the content. If the content changes, the name changes, and Kubernetes starts new Pods.

**C1.** `port` must be the *name* of the port in the Service. `"8080"` is a number written as text. No port has that name. Write `port: http`.

**C2.** (a) The Service does not have the label `app: mart-sales`. Remember that the label must be on the *Service*, not only on the Pods. (b) Prometheus may accept only ServiceMonitors with a certain label, such as `release: prometheus-stack`. This one has no labels. (A harder one, for experts: Prometheus may not have the right to read Services in the namespace `mart-app`.)

**D.** First `selfHeal` undid your change. Later, Image Updater wrote a new tag into Git, and `automated` started a sync. The correct order is:

1. Save the `automated` block.
2. Remove the whole block. Check for a parent application too.
3. Scale to zero, and do the work.
4. Put the saved block back.

**E.** One possible solution:

```
service/mart-notify/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   └── service.yaml
└── overlays/
    ├── sandbox/
    │   └── kustomization.yaml
    └── prod/
        ├── kustomization.yaml
        └── patch-replicas.yaml
```

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: mart-app
resources:
  - ../../base
configMapGenerator:
  - name: notify-config
    literals:
      - LOG_LEVEL=warn
images:
  - name: git.paloma.example:5050/mart/notify
    newTag: v1.2.0
patches:
  - path: patch-replicas.yaml
```

```yaml
# Application for prod
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: production-mart-notify
  namespace: argocd
spec:
  project: production
  source:
    repoURL: https://git.paloma.example/mart/manifests.git
    targetRevision: main
    path: service/mart-notify/overlays/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: mart-app
  syncPolicy:
    syncOptions:
      - PruneLast=true
```

`patch-replicas.yaml` looks like your `replicas.yaml` from Part A. The most important line in the Application is the one that is *not* there: without `automated`, a person must start the sync. The project name `production` is an example. The project must exist.

---

### Bonus quiz

**Question 1.** Before a restore in the lab, you set `selfHeal: false` for every application and scale everything to `0`. After four minutes, `mart-banking` starts again. What happened?

* A) ArgoCD ignores `selfHeal: false`. Only the web page can turn it off.
* B) A new tag was committed to `develop`. `automated` was still on, so ArgoCD synced and restored the number of copies.
* C) The autoscaler (HPA) started it because the CPU was at `0`.
* D) `prune: true` created the Deployment again.

**Answer: B.** `selfHeal` watches the cluster. `automated` watches Git.
* *Why not A?* The YAML field works. It only covers one of the two cases.
* *Why not C?* An HPA adds copies when the load is high. When you set a Deployment to `0`, the HPA stops acting on it.
* *Why not D?* `prune` only deletes. It never starts anything.

**Question 2.** APISIX was installed with `--set replicaCount=4`. Nobody wrote this down. You upgrade with `helm upgrade apisix apisix/apisix --version 2.17.0 -n apisix -f apisix-values.yaml`. Now only one copy runs. Why?

* A) Chart `2.17.0` cannot run several copies.
* B) `-f` starts from the chart defaults plus the file. The `4` was not in the file.
* C) Helm always sets the number of copies to `1` during an upgrade.
* D) ArgoCD changed it back.

**Answer: B.** Read the live settings with `helm get values` before an upgrade, and save them in Git.
* *Why not A?* The setting exists in both versions.
* *Why not C?* Helm has no such rule. The default of the chart is `1`.
* *Why not D?* This release is managed by Helm only.

**Question 3.** Prometheus has a rule for wrong clocks. For months, the clocks jumped by 171 seconds several times a day. Nobody got a message. Where is the fault?

* A) node-exporter cannot read the clock of a virtual machine.
* B) The only receiver of Alertmanager is `"null"`.
* C) Rules run only while Grafana is open in a browser.
* D) The database of SigNoz was down.

**Answer: B.** The rule worked, and the alert reached Alertmanager. Then it was thrown away.
* *Why not A?* The stored numbers showed every jump.
* *Why not C?* Prometheus checks its rules all the time. Grafana only draws.
* *Why not D?* SigNoz is a separate system. Prometheus does not need it.

---

## Where to go next

**Lesson 0015** looks at the cluster itself: how it is created, updated and repaired, how databases live in it, and how to bring everything back after a disaster. Lesson 0022 returns to the ArgoCD, Helm and Telepresence commands, with more practice. Lesson 0024 builds a complete Kustomize folder for a real service. Lesson 0034 continues with monitoring and good alert limits.

## Further reading

* Brendan Burns, Joe Beda, Kelsey Hightower, *Kubernetes: Up and Running* (2nd ed.), Chapter 18, "Organizing Your Application": folders in Git, versions and environments.
* Yevgeniy Brikman, *Fundamentals of DevOps and Software Delivery*, Part 5 (continuous delivery and GitOps) and Part 10, "How to Monitor Your Systems".
* Documentation: `kubectl.docs.kubernetes.io` (Kustomize), `helm.sh/docs`, `argo-cd.readthedocs.io`, `prometheus.io/docs` and `opentelemetry.io/docs`.
