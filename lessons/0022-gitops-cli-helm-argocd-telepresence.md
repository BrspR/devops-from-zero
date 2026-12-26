# Lesson 0022: ArgoCD, Helm and Telepresence — Three Tools from the Terminal

---

## Before you start

**What you will be able to do after this lesson**

* See whether your change in Git has really reached the cluster, and why not.
* Preview a Helm upgrade before you do it, and go back when it fails.
* Avoid the famous Helm trap in which old settings silently disappear.
* Explain what Telepresence does, and why nobody uses it in production.

**Read these lessons first**

* Lesson 0014 (Kustomize, Helm, GitOps). There you wrote a tiny Helm chart and watched ArgoCD repair a cluster. This lesson makes your hands quicker.
* Lessons 0018 and 0019 (`kubectl`).
* Lesson 0021 (Git) helps.

We repeat the most important ideas in Section 1. If something is still unclear, go back to Lesson 0014 for a moment. That is normal.

**What you need**: Docker, `kind`, `kubectl` and `helm` on your laptop, an internet connection, and about 4 GB of free memory. You do not need Telepresence. That part is for reading.

On Windows, use a WSL terminal. On macOS, all commands work in the normal Terminal. As before, `k` is short for `kubectl`. If needed, run `alias k=kubectl`.

**How to read this lesson.** Here is a plan:

1. **First sitting (Helm):** Sections 1, 2 and 3.1. Then do 6.1 to 6.3.
2. **Second sitting (when Helm fails):** Do 6.4 and 6.5.
3. **Third sitting (ArgoCD):** Section 3.2. Then do 6.6 and 6.7.
4. **Fourth sitting:** Section 3.3, the stories in Section 9, and the exercises.

You may skip Sections 6.9 and 6.10, Section 9a and everything marked "🔎 Going deeper" on the first read.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **CLI** (command line interface) | A program that you use by typing commands. |
| **Chart** | A Helm package: templates plus default settings. |
| **Values** | The settings that you choose for a chart. |
| **Release** | One installed chart, with its own name. |
| **Revision** | One numbered version of a release: 1, 2, 3 … |
| **Render** | Fill the templates with values, so that normal YAML comes out. |
| **Application** | One entry in ArgoCD's work list: "this folder in Git belongs into this namespace". |
| **Sync** | Make the cluster equal to Git. |
| **Drift** | The cluster is no longer equal to Git, because somebody changed it by hand. |
| **Owner** (of an object) | The one tool that may change this object. |
| **Intercept** | Redirect the visitors of a service to your laptop. |

---

## 1. What Is It?

Imagine that you run a building with many flats. You have three helpers.

* **ArgoCD is the caretaker with a plan.** The plan hangs on the wall. The caretaker walks through the building all day and compares. If somebody moves a door, the caretaker moves it back. If you want a new door, you change the plan.
* **Helm is furniture in a box.** The box contains all parts and instructions. You add a small order slip: "white, three shelves". Helm builds it. It keeps every order slip, so that you can go back to the last one.
* **Telepresence is call forwarding.** Somebody calls the office, but the phone rings at your home. So you can test your unfinished program with real calls from the test cluster.

All three are programs in your terminal, and all three change what happens in a cluster. But each one has a different job:

| Tool | Job | Where is the truth? |
| :--- | :--- | :--- |
| **ArgoCD** | Install and watch *your own* programs | In Git |
| **Helm** | Install *other people's* programs | In your values file |
| **Telepresence** | Try a program on your laptop, connected to the test cluster | Nowhere. It is only for a short time. |

```mermaid
flowchart LR
    GIT["Git: your manifests"] --> ARGO["ArgoCD"]
    ARGO -->|"sync"| APPS["Your programs"]
    VAL["Your values file + a chart"] --> HELM["Helm"]
    HELM -->|"install, upgrade"| INFRA["Programs of others: gateway, monitoring"]
    LAPTOP["Your laptop"] <-->|"Telepresence, test cluster only"| APPS
```

In words: there are two normal ways into the cluster. Your own programs come from Git through ArgoCD. Programs of other people come from a chart through Helm. Telepresence is a side door for developers. It is open only in the test cluster.

---

## 2. Why Do We Use It?

**Without these tools**, a change looks like this: somebody runs `kubectl apply` on a laptop. A week later, somebody else runs it with an older file. Nobody knows which version is right.

**With ArgoCD**, every change is a commit in Git. The answer to "what is running?" is a file that everybody can read.

**With Helm**, you do not have to write 40 YAML files to install a monitoring system. You choose a few settings.

**With Telepresence**, a developer does not have to build an image for every small test.

**When should you avoid them?**

* **Never let two tools own the same object.** Suppose Helm installs a Service, and ArgoCD manages it too. Then each one undoes the work of the other. Choose one owner for each object.
* **Never use Telepresence in production.** An intercept sends *real customers* to a laptop. The laptop goes to sleep, and the shop is down.
* **Do not use Helm for one tiny program of your own.** Kustomize (Lesson 0014) is easier to read.

---

## 3. How Does It Work?

### 3.1 Helm: box, slip, receipt

```text
chart (templates + default values)  +  your values file
                 │
                 │   helm install / helm upgrade
                 ▼
        normal YAML  ──►  cluster
                 │
                 └──►  a receipt: "release shop-web, revision 3"
```

In words: Helm takes the templates of the chart. It fills them, first with the default values, and then with yours. Yours win. The result is normal YAML, and Helm sends it to the cluster. Then Helm writes a **receipt**. It contains the YAML and your values. Each upgrade gets a new number. Helm stores the receipts as Secrets in the same namespace.

The receipts make two things possible: `helm history` shows them, and `helm rollback` goes back to one of them.

**The famous trap.** There are two ways to give a value: in a file with `-f`, or directly in the command with `--set`. Now read this slowly:

> `helm upgrade` with `-f my-values.yaml` starts again from the **defaults of the chart plus this file**. Everything that somebody once gave with `--set`, and did not write into the file, is gone. There is no warning.

You will see it happen in 6.3. The remedy is a simple rule: **every setting belongs into the file, and the file belongs into Git.**

There is a switch, `--reuse-values`, which keeps the old values and puts your file on top. It sounds helpful. But it hides settings that nobody can see in Git. Use it only if you know exactly why.

**Now try it.** Do 6.1 to 6.3.

### 3.2 ArgoCD: two questions about every application

ArgoCD keeps a list. Each entry is an object with the kind `Application`. It says: "The folder `service/sales` in this repository belongs into the namespace `mart-app`."

For each entry, ArgoCD answers two *different* questions:

| | Question | Good answer | Bad answers |
| :--- | :--- | :--- | :--- |
| **Sync status** | Is the cluster equal to Git? | `Synced` | `OutOfSync`: there is a difference. `Unknown`: "I cannot even read Git." |
| **Health status** | Do the programs work? | `Healthy` | `Progressing`: still starting. `Degraded`: something is broken. `Missing`: it is not there. |

Look at the combination `Synced` and `Degraded`. It surprises everybody the first time. ArgoCD says: "I did exactly what you wrote. But what you wrote does not work." The caretaker built the door according to the plan, and the plan has the door in the wrong place. So do not look for the fault in ArgoCD. Look at the Pods.

ArgoCD can act by itself. The block `automated` in the application switches this on:

* `automated`: sync by yourself when there is a **new commit** in Git.
* `selfHeal: true`: also sync when somebody changes the **cluster** by hand.
* `prune: true`: also delete objects that were removed from Git.

An important detail: `selfHeal: false` alone does not make ArgoCD quiet. The next commit still starts a sync. If ArgoCD must really keep its hands off, take the whole block `automated` away for a while.

ArgoCD looks into Git about every three minutes. You can also tell it to look now.

**Now try it.** Do 6.6 and 6.7.

> 🔎 **Going deeper (optional, skip on first read): an application that manages applications**
>
> The entries of ArgoCD's list are YAML files too. So you can keep *them* in Git, and let one parent application manage them. This is called **app of apps**. At Paloma, the parent has the name `production-argocd-apps`.
>
> This explains a puzzle. You change an application by hand, for example you switch off `automated`. A few seconds later, your change is gone. The parent has healed its child. You must pause the parent first, and then the child.

### 3.3 Telepresence: call forwarding

Telepresence has two halves. One is a program on your laptop. The other one is a program in the cluster, the **traffic manager**.

1. `telepresence connect` builds a tunnel. Your laptop can now use the names of the cluster, such as `http://mart-banking.mart-app`, as if it were inside.
2. `telepresence intercept` goes further. It puts a small helper container, the **traffic agent**, next to the program in the cluster. The agent catches the visitors and sends them through the tunnel to *your laptop*. There, your own version of the program answers.
3. `telepresence leave` stops the forwarding, and `telepresence quit` closes the tunnel.

Both halves must have nearly the same version. And there must be only *one* traffic manager in the cluster. Story 3 shows what happens otherwise.

You know `kubectl port-forward` from Lesson 0019. It works in the other direction. With `port-forward`, *you* can visit the cluster. With an intercept, *the cluster* visits you.

---

## 4. Decision Tree

```text
What do you want to know or do?
│
├── "Has my Git commit arrived?" ................ k get app -n argocd
│   ├── OutOfSync or Unknown .................... k describe app NAME -n argocd | grep -A 15 Conditions:
│   ├── Synced, but Degraded .................... Not ArgoCD's fault. Look at the Pods.
│   └── Everything is fine, but still old ....... Which image tag is in Git? Which branch?
│
├── "I want to change a program installed by Helm"
│   ├── What is set today? ...................... helm get values NAME -n NS
│   ├── What would change? ...................... helm template … > new.yaml, and compare
│   ├── Do it ................................... helm upgrade … --version V -f FILE
│   └── It went wrong ........................... helm history NAME, then helm rollback NAME N
│
└── "I want to try my program with the test cluster"
    ├── I only want to visit the cluster ........ kubectl port-forward
    └── The cluster must visit me ............... telepresence, TEST CLUSTER ONLY
```

Begin with the question in quotation marks that sounds like yours. The first step is always one that only looks.

---

## 5. Tradeoffs

### 5.1 Who installs what?

| | ArgoCD + Kustomize | Helm by hand | ArgoCD + a Helm chart |
| :--- | :--- | :--- | :--- |
| **Good for** | Your own programs | Learning, small clusters | Programs of others, in a team |
| **The truth is** | In Git | In your file, if you are careful | In Git |
| **Somebody changes it by hand** | ArgoCD repairs it | Nobody notices until the next upgrade | ArgoCD repairs it |
| **Go back** | `git revert` | `helm rollback` | `git revert` |
| **"Who changed this?"** | Git knows | Hard to say | Git knows |

Paloma uses the first way for its 14 services, and the second one for the gateway, the message system and the monitoring. The third way would be a good next step.

### 5.2 `-f` or `--set`?

| | `-f values.yaml` | `--set key=value` |
| :--- | :--- | :--- |
| **Can others see it?** | Yes, if the file is in Git | Only if they look into the cluster |
| **Survives the next upgrade?** | Yes | Only if you write it again |
| **Good for** | Everything that should stay | A quick experiment on your laptop |

### 5.3 Test a program: build an image, or Telepresence?

Building an image and deploying it takes some minutes, but it tests the *real* image. Telepresence is quick, but it tests the program on *your* laptop, with your settings. Use it to find a fault. Before you finish, always test the real image too.

---

## 6. Commands and Hands-On

Sections 6.1 to 6.8 run on your laptop. Sections 6.9 and 6.10 show a company. Read along there.

### 6.1 Install something with Helm

**Step 1.** Create a practice cluster.

```bash
kind create cluster --name ops
```

**What you should see**: at the end, `Set kubectl context to "kind-ops"`. If the cluster already exists, use it.

**Step 2.** Make sure that you are there.

```bash
k config current-context
```

**What you should see**: `kind-ops`. If not, run `k config use-context kind-ops`.

**Step 3.** Make a folder.

```bash
mkdir -p ~/gitops-lab
```

```bash
cd ~/gitops-lab
```

**Step 4.** Let Helm write a complete example chart. It contains a web server.

```bash
helm create web
```

**What you should see**: `Creating web`, and a new folder `web`. If it says that some files already exist, you did this step before. Continue.

**Step 5.** Look at the defaults.

```bash
cat web/values.yaml
```

**What you should see**: a long file. Only three places matter today: `replicaCount: 1`, the block `image` with `repository: nginx`, and `service` with `type: ClusterIP`.

**Step 6.** Write your own order slip. Save this as `my-values.yaml`.

```yaml
replicaCount: 2
```

**Step 7.** Install. The command has five parts: the name of the release (`shop-web`), the chart (`./web`), the namespace, the switch that creates this namespace, and your file.

```bash
helm install shop-web ./web -n shop --create-namespace -f my-values.yaml
```

**What you should see**: `STATUS: deployed` and `REVISION: 1`. Below it are some notes of the chart. Ignore them.

If you read `cannot re-use a name that is still in use`, the release exists already. Remove it with `helm uninstall shop-web -n shop`, and repeat the step.

**Step 8.** Are the Pods there?

```bash
k get po -n shop
```

**What you should see**: two Pods with `shop-web` in their names. After the image is downloaded, both show `1/1 Running`.

### 6.2 Look at a release (changes nothing)

Five questions, five commands.

**Step 9.** Which releases exist?

```bash
helm list -A
```

**Step 10.** Which settings did *we* choose?

```bash
helm get values shop-web -n shop
```

**What you should see**:

```text
USER-SUPPLIED VALUES:
replicaCount: 2
```

Only your own values. If you add `--all`, you see the defaults too. That is a long list.

**Step 11.** What was sent to the cluster?

```bash
helm get manifest shop-web -n shop | grep replicas
```

**What you should see**: `  replicas: 2`. Without `grep`, you see the complete YAML.

**Step 12.** Which receipts exist?

```bash
helm history shop-web -n shop
```

**What you should see**: one line, revision `1`, `deployed`.

**Step 13.** How is it?

```bash
helm status shop-web -n shop
```

One warning about the word `deployed`. It means: "Helm has sent the YAML." It does not mean that the program works. For that, you look at the Pods.

### 6.3 Preview an upgrade, and discover the trap

**Step 14.** First play a hurried colleague. They change something quickly, and they tell nobody.

```bash
helm upgrade shop-web ./web -n shop -f my-values.yaml --set service.type=NodePort
```

**What you should see**: `REVISION: 2`. The Service now has the type `NodePort`, which opens a port on the server.

**Step 15.** Next week. You want three copies. Change `my-values.yaml`:

```yaml
replicaCount: 3
```

**Step 16.** Do not upgrade yet. First write down what is running now.

```bash
helm get manifest shop-web -n shop > live.yaml
```

**Step 17.** Then render what the upgrade *would* send. `--skip-tests` leaves out a small test Pod that Helm normally does not list in the manifest.

```bash
helm template shop-web ./web -n shop -f my-values.yaml --skip-tests > new.yaml
```

**Step 18.** Compare the two.

```bash
diff live.yaml new.yaml
```

**What you should see**: something like this. (The line numbers may differ, and an empty line may appear too.)

```text
36c36
<   type: NodePort
---
>   type: ClusterIP
58c58
<   replicas: 2
---
>   replicas: 3
```

**How to read it**: `<` is the file on the left, the running state. `>` is the new one. You wanted to change the number of copies. But the *type of the Service* would change back too! This is the trap from Section 3.1. The setting of your colleague is not in the file. Without this look, you would have closed their port, and nobody would know why.

**Step 19.** Repair the file. Now it contains the whole truth.

```yaml
replicaCount: 3
service:
  type: NodePort
```

**Step 20.** Render again, and compare again.

```bash
helm template shop-web ./web -n shop -f my-values.yaml --skip-tests > new.yaml
```

```bash
diff live.yaml new.yaml
```

**What you should see**: only the number of copies is different. This is what you wanted. Now upgrade.

**Step 21.**

```bash
helm upgrade shop-web ./web -n shop -f my-values.yaml
```

**What you should see**: `REVISION: 3`. If your number is higher, you repeated a step. That is fine, but remember *your* number for Step 24.

Remember this rhythm: **write down, render, compare, upgrade.** It costs one minute.

### 6.4 A bad upgrade, and the way back

**Step 22.** Ask for an image that does not exist. `--wait` tells Helm to wait until the Pods are ready. `--timeout 60s` is the longest time that it waits.

```bash
helm upgrade shop-web ./web -n shop -f my-values.yaml --set image.tag=broken1 --wait --timeout 60s
```

**What you should see**: nothing for a minute, and then an error that begins with `UPGRADE FAILED`. The rest of the text depends on your version. It says that the time is over.

Without `--wait`, Helm would have said `deployed`, although no new Pod can start. So use `--wait` when it matters.

**Step 23.** Look at the receipts.

```bash
helm history shop-web -n shop
```

**What you should see**:

```text
REVISION  STATUS      CHART      DESCRIPTION
1         superseded  web-0.1.0  Install complete
2         superseded  web-0.1.0  Upgrade complete
3         deployed    web-0.1.0  Upgrade complete
4         failed      web-0.1.0  Upgrade "shop-web" failed: …
```

(There are more columns on your screen.) `superseded` means "a newer one has replaced it". The last good revision is number 3.

**Step 24.** Go back to it.

```bash
helm rollback shop-web 3 -n shop
```

(If your last good revision has another number, use that one.)

**What you should see**: `Rollback was a success! Happy Helming!`

**Step 25.** Look again.

```bash
helm history shop-web -n shop
```

**What you should see**: a new line, revision `5`, with `Rollback to 3`. Helm does not delete history. Like `git revert`, it adds a new entry.

### 6.5 What happens to changes by hand?

**Step 26.** Change something without Helm.

```bash
k scale deploy/shop-web --replicas=5 -n shop
```

**Step 27.** Ask Helm.

```bash
helm get values shop-web -n shop
```

**What you should see**: still `replicaCount: 3`. Helm did not notice. It is not a caretaker. It does not walk through the building.

**Step 28.** Upgrade with your normal file.

```bash
helm upgrade shop-web ./web -n shop -f my-values.yaml
```

```bash
k get deploy -n shop
```

**What you should see**: three copies are wanted again. The change by hand is gone. In real life, this happens days or weeks later, when nobody thinks of it any more.

Helm 4 can be more careful. It may stop with the word `conflict`, because another tool (`kubectl`) has changed the same field. In that case, set the number back with `k scale deploy/shop-web --replicas=3 -n shop`, and run the upgrade again.

So: if Helm owns an object, change it through the values file.

### 6.6 Install ArgoCD and give it work

**Step 29.** Make a namespace for ArgoCD.

```bash
k create namespace argocd
```

**Step 30.** Install it. The file comes from the ArgoCD project.

```bash
k apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

**Step 31.** Wait until it works. This can take some minutes.

```bash
k -n argocd rollout status deployment/argocd-repo-server --timeout=300s
```

**What you should see**: `successfully rolled out`. If the time is over, your connection is slow. Run the command again.

**Step 32.** Save this as `guestbook.yaml`. You know it from Lesson 0014. This time, the block `automated` is there from the beginning.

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
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

**Step 33.** Send it.

```bash
k apply -f guestbook.yaml
```

If you read `no matches for kind "Application"`, the installation is not finished. Repeat Steps 30 and 31.

**Step 34.** Wait half a minute, and ask. `app` is the short name for `applications`.

```bash
k get app -n argocd
```

**What you should see**:

```text
NAME        SYNC STATUS   HEALTH STATUS
guestbook   Synced        Healthy
```

At first, you may see `Progressing`. The image is still being downloaded.

### 6.7 Find out why ArgoCD is not happy

**Step 35.** Make a typing mistake on purpose. This command changes the folder in Git to one that does not exist.

```bash
k -n argocd patch app guestbook --type merge -p '{"spec":{"source":{"path":"guestbok"}}}'
```

**Step 36.** Look at the list after a few seconds.

```bash
k get app -n argocd
```

**What you should see**: `Unknown`, and probably still `Healthy`. ArgoCD cannot compare any more. But the old programs are still running. Your customers notice nothing. If you still see `Synced`, you were faster than ArgoCD. Look again after half a minute.

**Step 37.** Ask for the reason. It is in the part `Conditions`.

```bash
k describe app guestbook -n argocd | grep -A 15 Conditions:
```

**What you should see**: a message with `ComparisonError`, and in it something like `guestbok: app path does not exist`. **This is the most useful ArgoCD command of the lesson.** The list tells you *that* something is wrong. The conditions tell you *why*.

**Step 38.** Correct it.

```bash
k apply -f guestbook.yaml
```

**Step 39.** Do not wait three minutes. Tell ArgoCD to read Git again *now*. An *annotation* is a note on an object. ArgoCD sees this special note, and then it removes it.

```bash
k annotate app guestbook -n argocd argocd.argoproj.io/refresh=hard --overwrite
```

**What you should see**: after a few seconds, `k get app -n argocd` says `Synced` and `Healthy` again.

**Step 40.** In a real cluster, the list is long. Show only the ones that are *not* fine.

```bash
k get app -n argocd | grep -v 'Synced.*Healthy'
```

**What you should see**: only the heading. In the pattern, `.*` means "anything in between". No other line means: all is well. This is a good first command every morning.

### 6.8 Clean up (later)

**Keep the cluster for now.** The exercises in Sections 10 and 12 use it. After them:

```bash
kind delete cluster --name ops
```

---

### 6.9 Read along: ArgoCD and Helm at Paloma

> **You may skip Sections 6.9 and 6.10 on the first read.** Continue with Section 7.

**1. A service in the morning.**

```bash
k get app -n argocd | grep banking
k describe app production-mart-banking -n argocd | grep -A 15 Conditions:
k get app production-mart-banking -n argocd -o yaml | grep -A 3 images
```

The third command shows which image is really running.

**2. The robot that writes tags.** The Image Updater looks into the registry and commits new tags into Git (Lesson 0014). If a new image does not arrive, ask it:

```bash
k get imageupdaters -A
k logs deploy/argocd-image-updater-controller -n argocd --tail 100 | grep banking
```

**3. The web page of ArgoCD.** The first password for the user `admin` is in a Secret. `base64` is only a way to write data, not a protection. So the second command can turn it back.

```bash
k get secret argocd-initial-admin-secret -n argocd -o yaml | grep password
echo '<the value>' | base64 -d
k port-forward svc/argocd-server 8443:443 -n argocd
```

Then open `https://localhost:8443`. Change this password, and delete the Secret afterwards.

**4. The own CLI of ArgoCD.** There is also a program with the name `argocd`. Most of its answers you can get with `kubectl` too. One command is special: `argocd app diff` shows line by line what is different between Git and the cluster.

```bash
argocd login localhost:8443 --insecure --username admin
argocd app list
argocd app get production-mart-banking
argocd app diff production-mart-banking
argocd app history production-mart-banking
argocd app sync production-mart-banking
```

The last command changes the cluster. The others only look. (`--insecure` accepts a certificate that your laptop does not know. Use it only for your own tunnel.)

**5. An upgrade of the gateway.** It is the same rhythm as in 6.3. Only the chart comes from the internet.

```bash
helm search repo apisix --versions
helm get manifest apisix -n apisix > /tmp/apisix-live.yaml
helm template apisix apisix/apisix --version 2.14.1 -n apisix -f apisix-values.yaml > /tmp/apisix-new.yaml
diff /tmp/apisix-live.yaml /tmp/apisix-new.yaml
helm upgrade apisix apisix/apisix --version 2.14.1 -n apisix -f apisix-values.yaml
helm history apisix -n apisix
```

**`--version` is important.** Without it, Helm takes the *newest* chart. You wanted to change one small setting, and you also get a new major version of the gateway.

**6. A blocked release.** Somebody closed the laptop in the middle of an upgrade. Now every upgrade says `another operation (install/upgrade/rollback) is in progress`. Story 2 shows the way out.

> **Careful with `helm uninstall`.** It deletes the programs of the release. But it usually leaves the disks (PVCs) and the new kinds of objects (CRDs). Look at `k get pvc -n <namespace>` afterwards, and think before you delete those too. The data is on them.

### 6.10 Read along: a day with Telepresence

A developer wants to find a fault in `mart-sales`. The fault appears only together with the other services. They work in the **lab cluster**.

**1. Choose the lab, and check the versions.**

```bash
export KUBECONFIG=~/.kube/config3
k config view --minify | grep server
telepresence version
```

The second command is not optional. It proves that this is not production.

**2. Open the tunnel.** Name both namespaces: the one with your programs, and the one with the traffic manager.

```bash
telepresence connect --namespace mart-app --manager-namespace ambassador
telepresence status
curl -s http://mart-banking.mart-app/health
```

The last command proves it. The laptop knows the name of a Service in the cluster.

**3. Forward the calls.**

```bash
telepresence list
telepresence intercept mart-sales --port 8080:http
```

`8080` is the port on the laptop. `http` is the name of the port at the Service. The developer has started their own version of the program on port 8080. Now every call to `mart-sales` in the lab arrives there.

**4. Stop.** This is the step that people forget.

```bash
telepresence leave mart-sales
telepresence quit
```

If you forget it, the lab still sends its visitors to a laptop that is perhaps asleep. All colleagues wonder why the lab is broken.

### 🔎 Going deeper (optional, skip on first read): more switches

* `helm diff upgrade …` shows the difference in one step. It needs the plugin `helm-diff`.
* `helm upgrade --install` upgrades a release, or installs it if it does not exist yet. Pipelines use this.
* `helm upgrade --atomic` goes back by itself if the upgrade fails. (Helm 4 has a new name for it: `--rollback-on-failure`.)
* `helm list -n <ns> -a` also shows releases in a strange state, such as `pending-upgrade`. (This is Helm 3. In Helm 4, leave out `-a`: the list shows all states by itself.)
* `argocd app set NAME --sync-policy none` switches the automatic sync off.
* `telepresence uninstall NAME` removes a traffic agent that was left behind.

---

## 7. Output, Line by Line

### 7.1 The list of applications

```text
NAME                          SYNC STATUS   HEALTH STATUS
production-mart-banking       Synced        Healthy
production-mart-sales         OutOfSync     Healthy
production-mart-notification  Synced        Degraded
production-argocd-apps        Unknown       Healthy
```

* `mart-banking`: all is well.
* `mart-sales`: there is a difference between Git and the cluster. Perhaps the sync has not started yet. Perhaps it failed. The old version works. Look at `Conditions`.
* `mart-notification`: Git and cluster are equal, but the program has a problem. Look at its Pods: `k get po -n mart-app | grep notification`.
* `production-argocd-apps`: ArgoCD cannot read or render the source. Is the branch gone? Is the password for Git too old? Is there a mistake in the YAML?

### 7.2 The receipts of Helm

```text
REVISION  UPDATED                   STATUS      CHART          APP VERSION  DESCRIPTION
5         Mon Sep 21 10:02:11 2026  superseded  apisix-2.14.1  3.16.0       Upgrade complete
6         Thu Sep 24 18:40:03 2026  superseded  apisix-2.14.1  3.16.0       Upgrade complete
7         Wed Sep 30 09:12:55 2026  deployed    apisix-2.14.1  3.16.0       Upgrade complete
```

* `REVISION`: the number that you need for `helm rollback`.
* `CHART`: the version of the *package*. `APP VERSION`: the version of the *program* in it. These are two different numbers.
* `STATUS`: `deployed` is the current one. `superseded` was replaced. `failed` did not work. `pending-upgrade` was never finished.

By default, Helm keeps the last ten revisions.

### 7.3 The versions of Telepresence

```text
Client          : v2.28.0
Root Daemon     : v2.28.0
User Daemon     : v2.28.0
Traffic Manager : v2.28.0
```

The first three are on your laptop. (A *daemon* is a program that works in the background.) The last one is in the cluster. You see it only while you are connected. All four should be the same.

### 🔎 Going deeper (optional, skip on first read): reference for five topics

These blocks are a dictionary, not a text. Look something up when you need it.

```text
FIELD: Application.spec.syncPolicy.automated (prune, selfHeal)
TYPE: Object (Boolean subfields `prune` and `selfHeal`)
MEANING: Controls whether ArgoCD automatically syncs new Git commits (`automated`), deletes cluster resources removed from Git (`prune`), and reverts manual `kubectl` drift (`selfHeal`).
EXPECTED VALUES: `automated` block present (`{prune: true, selfHeal: true}`) or omitted/null (manual sync only).
EXAMPLE:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
WHY IT EXISTS: Enforces Git as the single source of truth so clusters cannot drift silently or keep orphaned objects.
OPERATIONAL USE: Keep both `true` on `mart-*` apps; temporarily patch `automated: null` (on `production-argocd-apps` first, then target app) during emergencies or DB restores (`pg-sync-prod-to-dev.sh`).
OUTPUT INTERPRETATION: Setting `selfHeal: false` alone still allows `automated` to sync whenever Image Updater pushes a new Git commit!
TROUBLESHOOTING: If `prune: true` runs with a typo in `spec.source.path`, ArgoCD can delete live workloads—always review Application path changes carefully.
RELATED FIELDS: Application.spec.syncPolicy.syncOptions, Application.spec.ignoreDifferences
```

```text
FIELD: Application.spec.ignoreDifferences
TYPE: Array of Objects (ResourceIgnoreDifferences)
MEANING: Tells ArgoCD to ignore specific live fields mutated automatically by cluster controllers or webhooks when calculating `Synced` vs `OutOfSync`.
EXPECTED VALUES: List matching `group`, `kind`, and `jsonPointers` (e.g., `/spec/replicas` for HPA, `/webhooks/0/clientConfig/caBundle` for Cert-Manager).
EXAMPLE:
  ignoreDifferences:
  - group: apps
    kind: Deployment
    jsonPointers:
    - /spec/replicas
WHY IT EXISTS: Without `ignoreDifferences`, an HPA scaling replicas from 2 to 4 causes ArgoCD to mark the app `OutOfSync` and fight the HPA back to 2.
OPERATIONAL USE: Inspect whenever an Application stays permanently `OutOfSync` right after syncing cleanly.
OUTPUT INTERPRETATION: Matching fields stop triggering `OutOfSync` and are skipped by `selfHeal` (when paired with `RespectIgnoreDifferences=true` syncOption).
TROUBLESHOOTING: If an app flips `OutOfSync` seconds after every sync, run `argocd app diff <app>` to spot which controller-owned field changed and add it here.
RELATED FIELDS: Application.spec.syncPolicy.syncOptions (`ServerSideApply=true`, `RespectIgnoreDifferences=true`)
```

```text
FIELD: Helm Release Secret (sh.helm.release.v1.<name>.v<rev>) & --reuse-values vs -f
TYPE: Kubernetes Secret (`type: helm.sh/release.v1`) / CLI Precedence Rule
MEANING: Helm stores every release revision's templates and supplied values inside a gzipped base64 Secret in the release namespace; `-f` vs `--reuse-values` decides how the next upgrade merges values.
EXPECTED VALUES: Passing `-f values.yaml` alone merges chart defaults + `values.yaml`. Passing `--reuse-values` preserves prior release values.
EXAMPLE: helm upgrade apisix apisix/apisix --version 2.14.1 -n apisix -f apisix-values.yaml
WHY IT EXISTS: Enables `helm history` and `helm rollback` without needing an external Helm database.
OPERATIONAL USE: Always store the full values file in Git (`~/manifests/apisix-values.yaml`) and pass `-f` so upgrades never depend on forgotten `--set` history.
OUTPUT INTERPRETATION: If an upgrade unexpectedly resets a setting like `replicaCount`, check `helm get values <rel> -n <ns>` before upgrading—someone used `--set` earlier without saving it to the file!
TROUBLESHOOTING: If a release is stuck in `pending-upgrade` (failed/interrupted Ctrl+C), run `helm list -a` (Helm 4: `helm list`) and `helm rollback <rel> <last-deployed-rev>` to unlock it.
RELATED FIELDS: --version, --atomic, --wait
```

```text
FIELD: Helm Hook Annotation ("helm.sh/hook")
TYPE: String Annotation inside Chart Templates
MEANING: Tells Helm to run a resource (usually a `Job` for DB migration or `helm test`) at a specific lifecycle moment instead of normal upgrade order.
EXPECTED VALUES: Comma-separated hooks such as `pre-install`, `post-install`, `pre-upgrade`, `post-upgrade`, `test`, paired with `helm.sh/hook-delete-policy`.
EXAMPLE:
  annotations:
    "helm.sh/hook": pre-upgrade
    "helm.sh/hook-delete-policy": before-hook-creation
WHY IT EXISTS: Lets charts run schema migrations or secret generators before starting new application Pods.
OPERATIONAL USE: Inspected with `helm get hooks <rel> -n <ns>` when an upgrade hangs waiting for a pre/post hook Job.
OUTPUT INTERPRETATION: Note that `helm template` renders hooks by default, whereas ArgoCD translates Helm hooks into ArgoCD hook phases (such as `PreSync` and `PostSync`); `helm.sh/hook-weight` becomes the sync wave.
TROUBLESHOOTING: If `helm upgrade` fails with `Job already exists`, check `helm.sh/hook-delete-policy` or delete the leftover finished hook Job.
RELATED FIELDS: helm.sh/hook-weight, helm.sh/hook-delete-policy
```

```text
FIELD: Telepresence --manager-namespace & traffic-agent Sidecar
TYPE: CLI Flag / Mutating Webhook Injection
MEANING: Directs `telepresence connect` to the exact namespace hosting the `traffic-manager` pod, which coordinates `traffic-agent` sidecar injection during `intercept`.
EXPECTED VALUES: Usually `ambassador` or `telepresence` (must match where Helm installed `traffic-manager`).
EXAMPLE: telepresence connect --namespace mart-app --manager-namespace ambassador
WHY IT EXISTS: If two `traffic-manager` releases exist or `traffic-manager` is not in the default `ambassador` namespace, connecting fails or injects conflicting webhooks.
OPERATIONAL USE: Always pass both `--namespace` and `--manager-namespace` explicitly when connecting to `mart-lab`.
OUTPUT INTERPRETATION: `telepresence version` shows `Traffic Manager: v2.28.0` only after a successful connection.
TROUBLESHOOTING: `workload "<svc>.default" not found` means `--namespace mart-app` was omitted; version mismatch or stuck intercepts mean check `helm list -A | grep traffic`.
RELATED FIELDS: MutatingWebhookConfiguration (agent-injector), telepresence uninstall
```

---

## 8. What Can You Change?

"Blast radius" means: how much breaks if this value is wrong?

| Setting | Where | What it does | Blast radius |
| :--- | :--- | :--- | :--- |
| `automated.prune` | Application | Deletes objects that are no longer in Git | **High.** A wrong `path` can delete running programs. |
| `automated.selfHeal` | Application | Undoes changes by hand | **Medium.** Off: differences stay. |
| `targetRevision` | Application | Which branch ArgoCD reads | **Critical.** The wrong branch brings test code into production. |
| `ignoreDifferences` | Application | Fields that ArgoCD should not compare, for example the number of copies when an autoscaler changes it | **Low** |
| `allowTags` | Image Updater | Which image tags it may use | **Critical.** Too loose, and wrong builds are installed. |
| `--version` | `helm upgrade` | Which chart version | **High if missing.** You get the newest one. |
| `--wait --timeout` | `helm upgrade` | Wait until the Pods work | **None.** It makes problems visible. |
| `--manager-namespace` | `telepresence connect` | Which traffic manager to use | **Low** |

---

## 9. Troubleshooting

### Story 1: "I pushed my change, but nothing happened"

**What you see.** You merged a change ten minutes ago. The old version is still running.

**What is happening.** There are several stations between Git and the Pod. One of them is stuck.

**How to find it.** Ask from the beginning.

1. What does ArgoCD say?
   ```bash
   k get app -n argocd | grep banking
   ```
2. If it is `OutOfSync` or `Unknown`, ask why.
   ```bash
   k describe app production-mart-banking -n argocd | grep -A 15 Conditions:
   ```

Typical answers:

* `authentication required` or `repository not found`: ArgoCD cannot open the repository. Its password is too old, or the address of the Git server has changed.
* `unable to resolve 'develop' to a commit SHA`: somebody deleted the branch.
* A long YAML error: there is a mistake in your files.
* No error, and `Synced`: ArgoCD did its work. Then your change is probably in another branch (Lesson 0021, Story 3), or the image tag in Git is still the old one.

**The fix.** Repair the first stuck station. Then tell ArgoCD to read Git again, as in Step 39.

**How to avoid it.** Render your change before you push it: `kubectl kustomize <folder>`. Most YAML errors appear there. And protect important branches against deletion.

### Story 2: "Another operation is in progress"

**What you see.** Every `helm upgrade` answers `another operation (install/upgrade/rollback) is in progress`. But nobody is working.

**What is happening.** An earlier upgrade was interrupted. Somebody pressed `Ctrl+C`, or the VPN stopped. Helm had already written the receipt with `pending-upgrade`, and it never came back to finish it. So the door stays locked.

**How to find it.** In Helm 3, `-a` also shows such releases. In Helm 4, leave out `-a`, because the list shows all states by itself. (`helm version` tells you which one you have.)

```bash
helm list -n apisix -a
```

**The fix.** First make sure that really nobody is working on it. Ask in the team chat. Then find the last good revision, and go back to it.

```bash
helm history apisix -n apisix
```

```bash
helm rollback apisix 7 -n apisix
```

**How to avoid it.** Do not interrupt an upgrade. Give it a `--timeout`, so that it ends by itself. And do not start it over a shaky connection.

### Story 3: Telepresence connects, but the intercept fails

**What you see.** `telepresence connect` works. `telepresence intercept` fails for every service.

**What is happening.** There are two traffic managers in the cluster. One came with an old installation, the other one with a new one. Both want to put their own agent into the Pods.

**How to find it.**

```bash
k get deploy -A | grep traffic-manager
```

There should be exactly one line. Here you see two, with different versions.

**The fix.** Remove the old installation (`helm list -A | grep traffic` shows its name). Install the same version on your laptop as in the cluster. Connect with `--manager-namespace`.

**How to avoid it.** One person installs such tools for everybody. The version is written down in Git.

### If you see this, look there

| What you see | Where to look |
| :--- | :--- |
| `Synced` and `Degraded` | At the Pods, not at ArgoCD |
| `OutOfSync` comes back after every sync | Another program changes the same field. `argocd app diff`, then `ignoreDifferences`. |
| `Unknown` for many applications at once | Is the branch gone? Can ArgoCD log in to Git? |
| My change to an Application disappears | A parent application manages it (app of apps) |
| `field is immutable` | A label of the Deployment changed that cannot be changed. The object must be deleted and created again. Plan a break. |
| `invalid ownership metadata` or `already exists` | Somebody created this object by hand, without Helm |
| `telepresence connect` hangs | Wrong cluster, no VPN, or the wrong `--manager-namespace` |
| `workload "mart-sales.default" not found` | `--namespace mart-app` is missing |

---

## 9a. AI → Human Translator

AI assistants often write one long line. **Do not type the AI commands.** Read them, and compare them with the human version.

Signs that you may meet: `;` means "and then run the next command". `&&` means "only if the one before worked". `2>/dev/null` throws error messages away. `for f in …; do …; done` repeats something for every file.

### 9a.1 Listing Every App's Source Path with `custom-columns`
**AI command (for reading, not typing):**
```bash
kubectl -n argocd get applications -o custom-columns=NAME:.metadata.name,PATH:.spec.source.path,REV:.spec.source.targetRevision,SYNC:.status.sync.status,HEALTH:.status.health.status --no-headers
```
**Human version (2 simple steps):**
1. Check cluster sync/health table:
   ```bash
   k get app -n argocd
   ```
2. Check paths directly in Git where they live:
   ```bash
   grep -rn 'path:\|targetRevision' ~/manifests/argocd/environments/production/apps/
   ```

### 9a.2 Searching Everything Named `migrat*` Across the Cluster
**AI command (for reading, not typing):**
```bash
kubectl get all,cronjob,job,pvc,cm,secret,svc,ingress,apisixroute -A 2>/dev/null | grep -i migrat
kubectl get ns | grep -i migrat; kubectl -n argocd get applications | grep -i migrat
```
**Human version (3 separate commands):**
```bash
k get all -A | grep -i migrat
```
```bash
k get job,cj -A | grep -i migrat
```
```bash
k get app -n argocd | grep -i migrat
```

### 9a.3 Searching Inside a Helm `.tgz` Chart Using a Loop
**AI command (for reading, not typing):**
```bash
CHART=~/.cache/helm/repository/apisix-2.14.1.tgz
for f in $(tar -tzf $CHART | grep -iE 'charts/apisix-ingress-controller/templates/.*secret'); do echo "----- $f"; tar -xzOf $CHART "$f"; done 2>/dev/null | grep -nE 'genPrivateKey|lookup|genCA'
```
**Human version (unpack once into `/tmp`, then `grep -rn` normally):**
1. Make scratch folder:
   ```bash
   mkdir -p /tmp/apisix-chart
   ```
2. Unpack chart archive:
   ```bash
   tar -xzf ~/.cache/helm/repository/apisix-2.14.1.tgz -C /tmp/apisix-chart
   ```
3. Search templates cleanly:
   ```bash
   grep -rn 'genCA\|lookup' /tmp/apisix-chart/apisix/charts/apisix-ingress-controller/templates/
   ```

### 9a.4 Helm Upgrade With Output Piped to `tail -5`
**AI command (for reading, not typing):**
```bash
cd ~/manifests && KUBECONFIG=~/.kube/config2 helm -n signoz upgrade k8s-infra ~/.cache/helm/repository/k8s-infra-0.16.0.tgz --reuse-values -f k8s-infra-values.yaml --wait --timeout 10m 2>&1 | tail -5
```
**Human version (never pipe `helm upgrade` through `tail`—if it fails, `tail` hides the error!):**
1. Enter manifests folder and set prod kubeconfig:
   ```bash
   cd ~/manifests
   ```
   ```bash
   export KUBECONFIG=~/.kube/config2
   ```
2. Run upgrade directly so you read the full output:
   ```bash
   helm upgrade k8s-infra ~/.cache/helm/repository/k8s-infra-0.16.0.tgz -n signoz -f k8s-infra-values.yaml --wait --timeout 10m
   ```
3. Verify revision history:
   ```bash
   helm history k8s-infra -n signoz
   ```

(The AI command has `--reuse-values`, and the human version does not. The switch keeps the settings of earlier upgrades, also those that are not in the file. But remember the warning in Section 3.1: nobody sees such settings in Git. So first make sure that your values file contains every setting. `helm get values k8s-infra -n signoz` shows what is set now. Then you do not need this switch.)

---

## 10. Callouts

### ⚠️ Exam Alert

* `helm get values NAME` shows only your own values. `--all` shows the defaults too.
* `helm upgrade -f FILE` starts from the chart defaults plus the file. Earlier `--set` values are lost.
* `helm rollback` creates a **new** revision. The numbers never go down.
* `Synced` is about Git. `Healthy` is about the programs. They are independent.

### 🧠 Retrieval Practice

Answer without looking.

1. What is the difference between `OutOfSync` / `Healthy` and `Synced` / `Degraded`?
2. Name the four steps of a careful Helm upgrade.
3. Why is `selfHeal: false` not enough to keep ArgoCD quiet?

### ⚡ Common Mistake

* Repairing a Helm program with `kubectl patch`, and forgetting the values file. The next upgrade undoes the repair.
* Leaving out `--version`, and getting a new major version by surprise.
* Going home without `telepresence leave`. The next morning, the lab talks to a sleeping laptop.

### 📋 Key Concept

**One owner per object, and the truth is in Git.** Before you change something, ask: "Who owns this?" Then change it there.

### 💡 Pro Tip

`k get app -n argocd | grep -v 'Synced.*Healthy'` shows only the problems. It is the shortest morning report that you can get.

### 🔬 Hands-On Exercise

Use the cluster `ops`. If you deleted it, repeat Steps 1 to 7 and 29 to 34.

1. A colleague ran `k scale deploy/shop-web --replicas=1 -n shop`. Do this now. How many copies does Helm *want*? Which command tells you?
2. You want four copies, for ever. Do it with the full rhythm: write down, render, compare, upgrade.
3. Prove that a new receipt exists.
4. In the namespace `guestbook`, scale the Deployment `guestbook-ui` to 3. Look after a few seconds. What happened, and why is it different from step 1?

**Answers**: (1) `helm get values shop-web -n shop` shows `3`. (2) Set `replicaCount: 4` in `my-values.yaml`, and repeat Steps 16 to 18 and 21. If Helm reports a `conflict`, read the note at Step 28. (3) `helm history shop-web -n shop` (4) The number goes back to 1. ArgoCD has `selfHeal`, so it repairs the drift. Helm has no such thing. It acts only when you call it.

---

## 11. Cheat Sheet

| Goal | Human-Way Command |
| :--- | :--- |
| All ArgoCD apps | `k get app -n argocd` |
| Unhealthy / unsynced apps | `k get app -n argocd \| grep -v 'Synced.*Healthy'` |
| Why an app is `OutOfSync` | `k describe app X -n argocd \| grep -A 15 Conditions:` |
| Force instant Git refresh | `k annotate app X -n argocd argocd.argoproj.io/refresh=hard --overwrite` |
| Check Image Updaters | `k get imageupdaters -A` |
| Compare Git vs live (Argo CLI) | `argocd app diff X` |
| List all Helm releases | `helm list -A` |
| View live user Helm values | `helm get values R -n NS` |
| View Helm revision history | `helm history R -n NS` |
| Render chart locally before upgrade | `helm template R CHART --version V -n NS -f values.yaml` |
| Upgrade with pinned version + file | `helm upgrade R CHART --version V -n NS -f values.yaml` |
| Roll back Helm release | `helm rollback R N -n NS` |
| Recover `pending-upgrade` lock | `helm list -n NS -a` (Helm 4: without `-a`) → `helm rollback R <good-rev> -n NS` |
| Check Telepresence versions | `telepresence version` |
| Connect to lab cluster | `telepresence connect --namespace mart-app --manager-namespace ambassador` |
| Intercept a dev Service | `telepresence intercept SVC --port 8080:http` |
| Stop intercept / disconnect | `telepresence leave SVC` → `telepresence quit` |

---

## 12. Exercises

### A. Knowledge check

1. An application is `Synced` and `Degraded`. Why does another sync not help? Where do you look?
2. Why is it better to keep all settings in a file in Git than to use `--set`?
3. What causes `another operation (install/upgrade/rollback) is in progress`? How do you get out?

### B. Predict before you run

1. You must restore a database in the lab. You set `selfHeal: false` for `mart-auth`, but you leave `automated` on. Then you scale it to `0`. Four minutes later, the Image Updater commits a new tag. What happens?
2. Months ago, somebody ran the upgrade of APISIX with `--set replicaCount=4`. The file `apisix-values.yaml` does not contain it. The default of the chart is `1`. You run `helm upgrade … -f apisix-values.yaml`. How many copies run then?

### C. Read this output

```text
NAME                          SYNC STATUS   HEALTH STATUS
production-mart-banking       Synced        Healthy
production-mart-sales         OutOfSync     Healthy
production-mart-notification  Synced        Degraded
```

1. Which program has a problem at the moment? Which command do you run next?
2. For which one is Git different from the cluster? Which command tells you why?

### D. Troubleshooting

In the lab, `telepresence connect` works, but `telepresence intercept mart-sales --port 8080:http` fails. `k get deploy -A | grep traffic-manager` shows two lines: one in the namespace `ambassador` with version 2.20.2, and one in `telepresence` with 2.28.0.

* Hint 1: how many should there be?
* Hint 2: which version is on your laptop?

### E. Challenge

You must upgrade APISIX (chart `apisix/apisix`, version `2.14.1`, namespace `apisix`) with the file `apisix-values.yaml`. Write the commands: save the running state, render the new one, compare, upgrade, check.

### F. Can you do this now?

* [ ] I can explain the two status columns of ArgoCD.
* [ ] I can find the reason in `Conditions`.
* [ ] I can preview a Helm upgrade and find a lost `--set` value.
* [ ] I can roll back a release.
* [ ] I know who owns an object before I change it.
* [ ] I can explain why Telepresence belongs only in the lab.

### Quiz

**Question 1.** `production-mart-sales` shows `Synced` and `Degraded`. What do you do next?
* A) Tell ArgoCD to read Git again
* B) `k get po -n mart-app | grep sales`, and then look at the sick Pod
* C) `helm rollback production-mart-sales 1 -n mart-app`
* D) `k delete app production-mart-sales -n argocd`

**Question 2.** Somebody changed the Service of the gateway with `k patch`. It worked for a week. Then a colleague ran `helm upgrade` with the values file, and the change was gone. Why?
* A) ArgoCD undid it with `selfHeal`.
* B) Helm wrote the Service again from the chart and the file, and the change was not in the file.
* C) The network program of the cluster changed it back.
* D) The `patch` command had a mistake.

**Question 3.** You want to change one small setting of a Helm release. You forget `--version`. What can happen?
* A) Nothing. Helm always keeps the installed version.
* B) Helm takes the newest chart that it knows. You get more changes than you wanted.
* C) Helm refuses to work without `--version`.
* D) Helm rolls back to revision 1.

---

### Answer Key

**A1.** `Synced` means that the cluster is already equal to Git. A new sync sends the same YAML again. The program itself has a problem. Look at the Pods: `k get po -n mart-app`, then `k describe po` and `k logs --previous`.

**A2.** Everybody can read a file in Git, discuss a change and undo it. A `--set` value lives only in the receipt inside the cluster. The next person who uses the file loses it, without a warning.

**A3.** An upgrade was interrupted, and its receipt still says `pending-upgrade`. Make sure that nobody is working on it. Find the last good revision with `helm history`, and use `helm rollback`.

**B1.** `mart-auth` starts again, in the middle of your restore. `selfHeal: false` only stops the repair of changes in the cluster. A new commit still starts a sync, because `automated` is on. Take the whole block `automated` away first.

**B2.** One. The upgrade starts from the defaults of the chart plus the file. The `4` is in neither of them.

**C1.** `production-mart-notification`. Next: `k get po -n mart-app | grep notification`, and then `k describe po` for the sick one.

**C2.** `production-mart-sales`. `k describe app production-mart-sales -n argocd | grep -A 15 Conditions:`

**D.** There should be only one traffic manager. The two disturb each other. Find the old installation with `helm list -A | grep traffic`, and remove it with `helm uninstall`. Then install the client version that fits to the remaining manager, and connect with `--manager-namespace telepresence`.

**E.**
1. `helm get manifest apisix -n apisix > /tmp/apisix-live.yaml`
2. `helm template apisix apisix/apisix --version 2.14.1 -n apisix -f apisix-values.yaml > /tmp/apisix-new.yaml`
3. `diff /tmp/apisix-live.yaml /tmp/apisix-new.yaml`
4. `helm upgrade apisix apisix/apisix --version 2.14.1 -n apisix -f apisix-values.yaml`
5. `helm history apisix -n apisix`, and `k get po -n apisix`

**Quiz 1: B.** Git is already in the cluster. The fault is in the program.
* *Why not A?* Git was read correctly. That is what `Synced` says.
* *Why not C?* This service was not installed with Helm, so there is no such release.
* *Why not D?* This can delete the running service, and it does not repair anything.

**Quiz 2: B.** Helm owns this Service. It writes what the chart and the file say.
* *Why not A?* This gateway is managed by Helm, not by ArgoCD.
* *Why not C?* The network program reads the Service. It does not rewrite it.
* *Why not D?* It worked for a week, so the command was right.

**Quiz 3: B.** That is why you always write the version.
* *Why not A?* Helm does not look at the installed chart version when it chooses the chart.
* *Why not C?* It works without a word. That makes it dangerous.
* *Why not D?* Only `helm rollback` goes back.

---

## Where to go next

**Lesson 0023** goes to the data. You learn to ask a PostgreSQL database a question, to make a safe copy, and to look into the mailbox system NATS.

## Further reading

* Helm documentation, the chapters "Using Helm" and "Charts" (helm.sh/docs).
* ArgoCD documentation, the chapters "Core Concepts" and "Automated Sync Policy" (argo-cd.readthedocs.io).
* Brendan Burns, Joe Beda, Kelsey Hightower: *Kubernetes: Up and Running*, the chapter "Organizing Your Application", about keeping the state of a system in files.
