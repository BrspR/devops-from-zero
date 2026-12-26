# Lesson 0019: kubectl — Find the Fault and Change Things Safely

---

## Before you start

**What you will be able to do after this lesson**

* Read the last words of a program that crashed.
* Step inside a running container and look around.
* Open a private tunnel from your laptop to a program in the cluster.
* Make a change, watch it, and undo it if it was wrong.

**Read these lessons first**

* Lesson 0018 (looking around with `get` and `describe`). This lesson continues there.
* Lesson 0007 (Deployments and rollouts).
* Lesson 0014 (GitOps and ArgoCD) for the rule in Section 2.

**What you need**: Docker, `kind` and `kubectl` on your laptop. You will build a practice cluster. In it, you may break everything.

On Windows, use a WSL terminal. On macOS, all commands work in the normal Terminal.

**How to read this lesson.** The first half is about *finding* a fault. The second half is about *changing* things. Here is a plan:

1. **First sitting:** Sections 1, 2, 3.1 and 3.2. Then do 6.1 to 6.3.
2. **Second sitting:** Sections 6.4 to 6.6. You go inside containers.
3. **Third sitting:** Section 3.3. Then do 6.7 and 6.8. You make a change and undo it.
4. **Fourth sitting:** Sections 6.9 and 6.10, the stories in Section 9, and the exercises.

You may skip Section 6.11, Section 9a and everything marked "🔎 Going deeper" on the first read.

As in Lesson 0018, `k` is short for `kubectl`. If needed, run `alias k=kubectl`.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Log** | The diary of a program: lines that it writes while it works. |
| **Crash loop** | A program starts, stops with an error, starts again, and so on. |
| **Shell** | The program that reads your commands, for example `sh`. |
| **Port-forward** | A private tunnel from a port on your laptop into the cluster. |
| **Ephemeral container** | A temporary helper container that you add to a running Pod. |
| **Distroless image** | An image that contains only the program, without shell and tools. |
| **Rollout** | The step-by-step change from an old version to a new one. |
| **Rollback / undo** | Going back to the version before. |
| **Patch** | A small change of one or a few fields. |
| **Dry run** | A rehearsal. Everything is checked, but nothing is changed. |
| **Drain** | Politely moving all programs away from a server. |

---

## 1. What Is It?

Think of a car mechanic. A customer brings a car that stops after ten seconds. What does a good mechanic do?

1. They read the *memory of the car*: what happened just before it stopped? This is **`k logs --previous`**.
2. They open the hood while the engine runs. This is **`k exec`**.
3. Some engines are sealed. For them, they connect a diagnostic tool from outside. This is **`k debug`**.
4. They test the repair on a private track, not on the highway. This is **`k port-forward`**.
5. Before they change a part, they compare the old one with the new one. This is **`k diff`**.
6. They always keep the old part, until the car runs. This is **`k rollout undo`**.

A bad mechanic turns the car off and on again and hopes. We all do this sometimes. But then the memory of the car is erased, and the real fault stays.

```text
     FIND THE FAULT                          CHANGE SOMETHING
┌──────────────────────────────┐       ┌──────────────────────────────────┐
│ logs          read the diary │       │ diff          compare first      │
│ exec          step inside    │       │ apply         send the new wish  │
│ debug         bring tools    │ ────► │ rollout       watch, or undo     │
│ port-forward  private tunnel │       │ scale, patch  change one value   │
│ cp            copy a file    │       │ cordon, drain empty a server     │
└──────────────────────────────┘       └──────────────────────────────────┘
```

The arrow in the middle is the message of this lesson: **first the left box, then the right one.**

---

## 2. Why Do We Use It?

**Without a method:** a Pod crashes. Somebody deletes it. A new Pod appears and crashes too. The log of the first one is gone. An hour later, nobody knows anything.

**With a method:** you run `k logs <pod> --previous`. The last line says `cannot reach database`. So the program is fine, and the database is the problem. This took thirty seconds, and nothing was destroyed.

### The rule for clusters with GitOps

In many companies, ArgoCD watches the cluster (Lesson 0014). It compares the cluster with the files in Git. If somebody changes something by hand, ArgoCD puts it back, often within seconds:

```text
you: k scale … --replicas=0  ──►  it works for a moment  ──►  ArgoCD: "Git says 2!"  ──►  2 again
```

(This happens when the switch `selfHeal` is on, and when the changed field is written in Git.)

So:

* **Lasting changes** go into Git.
* **Manual changes** are for emergencies, for practice, and for things that ArgoCD does not manage.
* **`k rollout restart` is an exception.** It adds a note with the time to the Pod template. Git does not contain this note, so ArgoCD does not see a conflict. The restart stays.

### Two habits that protect you

* Never delete a crashed Pod before you have read `k logs --previous`.
* Never repair production with `k edit` and then go home. The next sync removes your repair.

---

## 3. How Does It Work?

### 3.1 Where do these commands go?

You never connect to a container directly. Every command goes to the API server. It passes the command to the **kubelet**, the Kubernetes helper on the server where the Pod runs (Lesson 0005).

```text
k logs          ──► API server ──► kubelet ──► reads the log file on that server
k exec          ──► API server ──► kubelet ──► starts one MORE process in the container
k debug         ──► API server ──► kubelet ──► adds a helper container to the Pod
k port-forward  ──► API server ──► kubelet ──► carries data between your laptop and the Pod
```

This has a nice effect. If you may talk to the API server, you do not need a login on the servers.

### 3.2 Why "previous"?

A container that crashes is replaced by a fresh one. The fresh one has a fresh, almost empty log. The error is in the log of the container *before* it. `--previous` shows exactly this log. Kubernetes keeps only the last one.

**Now try it.** Sections 6.1 to 6.3 give you two crashing programs to investigate.

### 3.3 What happens during a rollout?

```mermaid
flowchart LR
    A["You change the image"] --> B["Deployment creates a new ReplicaSet"]
    B --> C["One new Pod starts"]
    C --> D{"Is it ready?"}
    D -->|"yes"| E["One old Pod is removed"]
    E --> C
    D -->|"no"| F["The rollout waits. Old Pods keep working"]
```

In words: Kubernetes replaces the Pods step by step. If the new version never becomes ready, it stops there, and the old Pods continue to serve your customers. The old ReplicaSet is kept with zero Pods. That is why `undo` is so fast: it gives the old ReplicaSet its Pods back.

**Now try it.** In Sections 6.7 and 6.8, you do a good rollout, then a bad one, and then you go back.

### 🔎 Going deeper (optional, skip on first read): `attach`, and why it is risky

`k attach` connects your keyboard and screen to the *main* process of the container. `k exec` starts a separate process. If you press `Ctrl+C` in an attached session, the signal can reach the main process and stop your program. To read output, use `k logs -f`. To run commands, use `k exec`.

### 🔎 Going deeper (optional, skip on first read): four ways to change an object

**`k apply` (client side, the classic way).** Your laptop compares three things: the file, the live object, and the file that you applied last time. The last file is stored in a note on the object (`last-applied-configuration`). For very large objects, this note can become too long (the limit is 262144 bytes).

**`k apply --server-side`.** The API server does the comparison. It also remembers *who* owns each field, in `.metadata.managedFields`. If two tools want to set the same field, the second one gets a `conflict` message instead of silently winning. `--force-conflicts` takes the field over. This way has no problem with large objects.

**`k replace`.** It exchanges the whole object for your file. If somebody changed the object in the meantime, it can fail with `409 Conflict`. `k replace --force` deletes the object and creates it again. This means an interruption.

**`k patch`.** It changes only some fields. There are three styles:

* *Strategic merge* (the default for built-in kinds) understands lists. It finds the right container by its name. It does not work for CRDs.
* *JSON merge* (`--type=merge`) is simpler and works for CRDs. It replaces a whole list, even if you change only one entry.
* *JSON patch* (`--type=json`) is a list of exact steps, such as "replace the value at `/spec/ports/0/nodePort`".

---

## 4. Decision Tree

```text
What do you want to do?
│
├── FIND A FAULT
│   ├── The Pod crashes again and again ........ k logs POD -n NS --previous
│   ├── The Pod runs, but behaves strangely .... k logs deploy/NAME -n NS -f --tail 100
│   ├── I want to look inside
│   │   ├── The image has a shell .............. k exec -it POD -n NS -- sh
│   │   └── It has no shell .................... k debug -it POD -n NS --image=busybox:1.36 --target=CONTAINER
│   ├── I want to open it in my browser ........ k port-forward svc/NAME 8080:80 -n NS
│   └── I need a file from it .................. k cp NS/POD:/path/file ./file
│
└── CHANGE SOMETHING
    ├── Is it managed by ArgoCD? ............... change it in Git, then: git push
    ├── What would change? ..................... k diff -f FILE
    ├── Would the cluster accept it? ........... k apply -f FILE --dry-run=server
    ├── Do it, and watch ....................... k apply -f FILE     then: k rollout status deploy/NAME
    ├── It was a mistake! ...................... k rollout undo deploy/NAME -n NS
    ├── Start all Pods again, one by one ....... k rollout restart deploy/NAME -n NS
    └── A server needs repair .................. k cordon NODE     then: k drain NODE …
```

Start at the top. If you cannot name the fault yet, stay in the upper half.

---

## 5. Tradeoffs

| Way to change something | Good | Not so good |
| :--- | :--- | :--- |
| Change the file in Git | Everybody can see who changed what, and why. It stays. | Takes a few minutes |
| `k apply -f` | Repeatable, because you have a file | ArgoCD may undo it |
| `k apply --server-side` | Also protects fields of other tools | You may have to solve conflicts |
| `k rollout restart` | Safe, without interruption if you have several Pods | Changes nothing else |
| `k scale` | Very fast | ArgoCD may undo it, if the number is in Git |
| `k patch` | One exact change | Easy to forget afterwards |
| `k edit` | You see the whole object | No record of what you did. Typing mistakes are easy. |
| `k replace --force` | Can change fields that are normally fixed | Deletes and creates again: interruption! |

---

## 6. Commands, Step by Step

### 6.1 Build the workshop

**Step 1.** Create a cluster and a folder.

```bash
kind create cluster --name fix
```

**What you should see**: at the end, `Set kubectl context to "kind-fix"`. If the cluster already exists, use it. If you choose another name, write that name wherever you see `fix` or `kind-fix`.

```bash
mkdir -p ~/fix-lab
```

```bash
cd ~/fix-lab
```

**Step 2.** Save this as `fix.yaml`. There are four programs: a healthy one, one that crashes, one that eats too much memory, and one without a shell.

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
  name: crasher
  namespace: shop
spec:
  replicas: 1
  selector:
    matchLabels:
      app: crasher
  template:
    metadata:
      labels:
        app: crasher
    spec:
      containers:
        - name: app
          image: busybox:1.36
          command: ["sh", "-c"]
          args:
            - |
              echo "starting server"
              sleep 10
              echo "ERROR cannot reach database db:5432"
              exit 1
---
apiVersion: v1
kind: Pod
metadata:
  name: greedy
  namespace: shop
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["dd", "if=/dev/zero", "of=/dev/null", "bs=200M"]
      resources:
        limits:
          memory: 32Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: sealed
  namespace: shop
spec:
  containers:
    - name: app
      image: registry.k8s.io/pause:3.10
```

**Step 3.** Check where you are (Lesson 0018!), and send the file.

```bash
k config current-context
```

```bash
k apply -f fix.yaml
```

**What you should see**: `kind-fix`, and then six lines with `created`. If the first answer is not `kind-fix`, stop, and run `k config use-context kind-fix`. Wait two minutes, so that something can go wrong.

**Step 4.** Look at your patients.

```bash
k get po -n shop
```

**What you should see** (names and numbers are different for you):

```text
NAME                       READY   STATUS             RESTARTS      AGE
crasher-6f7d9c8b5-t4x2k    0/1     CrashLoopBackOff   3 (20s ago)   2m
greedy                     0/1     CrashLoopBackOff   4 (30s ago)   2m
sealed                     1/1     Running            0             2m
web-5d9c8f7b6-abcde        1/1     Running            0             2m
web-5d9c8f7b6-fghij        1/1     Running            0             2m
```

`CrashLoopBackOff` means: the program starts, stops, and Kubernetes waits a little longer before each new try. The time grows up to five minutes.

### 6.2 Read the diary: logs

**Step 5.** Read the log of `crasher`. With `deploy/`, you do not need the long Pod name.

```bash
k logs deploy/crasher -n shop
```

**What you should see**: perhaps the whole story, or perhaps only `starting server`. It depends on the moment. If the container has just started again, the log is almost empty.

**Step 6.** Ask for the log of the run *before*.

```bash
k logs deploy/crasher -n shop --previous
```

**What you should see**:

```text
starting server
ERROR cannot reach database db:5432
```

There is the reason. The program cannot reach its database. A new start will not help.

(If you read `previous terminated container … not found`, wait for the next restart, and try again.)

**Step 7.** Now watch a healthy program live. `-f` means "follow". `--tail 20` means "begin with the last 20 lines".

```bash
k logs deploy/web -n shop -f --tail 20
```

Press `Ctrl+C` to stop watching. This stops only your view, not the program.

More switches that you will like:

* `--since 15m`: only the last 15 minutes. Good after an alarm.
* `--timestamps`: put the time in front of every line.
* `-c NAME`: choose one container, if the Pod has several.
* `-l app=web`: logs of all Pods with this label. Without `--tail`, this shows only ten lines for each Pod.

Some ready-made programs also write something useful into their log at the very first start: a login token, or a first password. So if a new tool asks you for a password that nobody gave you, look there. Then change it, because everybody who may read the log can read it, too.

There is also a command `k attach`. It connects your keyboard and screen to the *main* process of the container. Be careful: if you press `Ctrl+C` there, the program itself may stop. With `k logs -f`, `Ctrl+C` ends only your watching. So use `logs`.

### 6.3 No log at all: the exit code

**Step 8.** Try the same with `greedy`.

```bash
k logs greedy -n shop --previous
```

**What you should see**: nothing. The program could not write anything before its end. So ask Kubernetes *how* it died:

```bash
k describe po greedy -n shop | grep -A 4 'Last State'
```

**What you should see**:

```text
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
      Started:      ...
      Finished:     ...
```

`OOMKilled` means "killed because it was out of memory". The program wanted 200 MB, but its limit is 32 MB. Linux stopped it at once.

**The exit code is a clue.** You already know `0` for success. These are the others that you will meet:

| Exit code | Meaning | What to do |
| :--- | :--- | :--- |
| `0` | The program finished normally | Should it run forever? Then check its command. |
| `1` (or another small number) | The program itself reported an error | Read the log. |
| `126`, `127` | The command cannot be run / was not found | Check `command` and the image. |
| `137` | Killed by force (128 + 9) | Often out of memory. Read `Reason`. |
| `143` | Asked politely to stop (128 + 15) | Normal during an update. |

### 6.4 Step inside: exec

**Step 9.** Open a shell in a `web` Pod.

```bash
k exec -it deploy/web -n shop -- sh
```

**What you should see**: a new prompt, `/ #`. You are inside the container now.

**How to read the command**: `-i` connects your keyboard, `-t` makes it a comfortable terminal. The two dashes `--` are a border. Everything before them is for `kubectl`. Everything after them runs in the container.

**Step 10.** Look around, one command at a time.

```bash
hostname
```

```bash
env
```

```bash
cat /etc/resolv.conf
```

```bash
wget -qO- http://web
```

```bash
exit
```

* `hostname` prints the name of the Pod.
* `env` prints the settings of the program. In a real company, they can contain passwords. Do not copy them into a chat.
* `/etc/resolv.conf` shows which DNS server the Pod asks (Lesson 0009).
* `wget` asks the Service `web`. You see the welcome page of nginx. So DNS, the Service and the program work.
* `exit` brings you back to your laptop.

**Step 11.** For a single command, you do not need a shell:

```bash
k exec deploy/web -n shop -- nginx -v
```

**What you should see**: the version of nginx.

> What you change inside a container is gone when the container is replaced. `exec` is for looking, not for repairing.

**Step 12.** Copy a file to your laptop. First find a Pod name, then copy.

```bash
k get po -n shop -l app=web
```

```bash
k cp shop/<pod-name>:/etc/nginx/nginx.conf ./nginx.conf
```

**What you should see**: a new file `nginx.conf` in your folder. The form is `namespace/pod:path`. `k cp` needs the program `tar` inside the container.

The other direction works with `exec` too. **To send a file into a command, use `-i` and the sign `<`.** For example, this sends your copy into the program `wc -l`, which counts lines:

```bash
k exec -i deploy/web -n shop -- wc -l < nginx.conf
```

**What you should see**: the number of lines. Without `-i`, the file never arrives at the program, and you see `0`. You need this when you send an SQL file to a database.

To put a file *into* a container, turn `k cp` around: first the file, then the Pod, as in `k cp ./test.txt shop/<pod-name>:/tmp/test.txt`. This is fine for a test. It is not a way to change a program: the next Pod does not have your file.

### 6.5 A sealed container: debug

**Step 13.** Try to step into `sealed`.

```bash
k exec -it sealed -n shop -- sh
```

**What you should see**: an error that ends with `exec: "sh": executable file not found in $PATH`.

This image contains only one tiny program and no shell. Many companies build their images like this on purpose. An attacker who gets inside finds no tools. But you have none either.

**Step 14.** Bring your own tools. `k debug` adds a helper container to the running Pod.

```bash
k debug -it sealed -n shop --image=busybox:1.36 --target=app
```

**What you should see**: the message `Defaulting debug container name to debugger-…`, and then a prompt. If you see no prompt, press Enter once. It sometimes hides behind the message.

**Step 15.** Look at the neighbour.

```bash
ps
```

```bash
wget -qO- http://web
```

```bash
exit
```

**What you should see**: `ps` lists the process `/pause` of the sealed container, next to your own shell. `--target=app` made this possible. Your helper shares the network of the Pod too. So you test with the same address and the same rules as the real program.

The Pod was not restarted. The helper stays in the list of the Pod until the Pod is deleted. You cannot remove it alone, and that is harmless.

Another good helper image is `nicolaka/netshoot`. It is larger and contains almost every network tool.

**Step 16.** Sometimes you do not want to touch an existing Pod. Then start a new one that disappears afterwards:

```bash
k run tmp --rm -it --image=busybox:1.36 -n shop -- sh
```

If you see no prompt, press Enter once. Type `exit` to leave. **What you should see**: `pod "tmp" deleted`.

### 6.6 A private tunnel: port-forward

**Step 17.** Open the website on your laptop.

```bash
k port-forward svc/web 8080:80 -n shop
```

**What you should see**: `Forwarding from 127.0.0.1:8080 -> 80`. The command does not return. It *is* the tunnel. Leave it open.

**Step 18.** In a second terminal:

```bash
curl -I http://localhost:8080
```

**What you should see**: `HTTP/1.1 200 OK`. You can also open this address in your browser.

**How to read `8080:80`**: the left number is the door on your laptop. The right number is the door in the cluster. Press `Ctrl+C` in the first terminal to close the tunnel.

Only you can use this tunnel. That makes it perfect for internal pages and databases. It is not made for customers. And if you forward to a Service, `kubectl` picks *one* Pod. When this Pod ends, the tunnel ends too.

---

### 6.7 Make a change: look, rehearse, act, watch

Now we change something. Professionals follow four steps: **diff, dry run, apply, watch.**

**Step 19.** In `fix.yaml`, find the Deployment `web` and change `replicas: 2` to `replicas: 3`.

**Step 20.** *Look.* What is different?

```bash
k diff -f fix.yaml
```

**What you should see**, among other lines:

```text
-  replicas: 2
+  replicas: 3
```

`-` is what the cluster has now. `+` is what it would get. If you see more than you expected, stop and think. This is the moment when mistakes are still free.

For scripts, the exit code (Lesson 0016) says the same: `0` means "no difference", and `1` means "there is a difference". A larger number is a real error.

**Step 21.** *Rehearse.* The API server checks everything, but saves nothing.

```bash
k apply -f fix.yaml --dry-run=server
```

**What you should see**: lines that end with `(server dry run)`. If there is a mistake in your YAML, you learn it here.

**Step 22.** *Act.* And then *watch*.

```bash
k apply -f fix.yaml
```

```bash
k rollout status deploy/web -n shop
```

**What you should see**: `deployment.apps/web configured`, and finally `deployment "web" successfully rolled out`.

**Look at the Deployment itself.** It tells you a lot about an update:

```bash
k describe deploy web -n shop
```

**What you should see**: near the end, two lines, `OldReplicaSets` and `NewReplicaSet`. After a finished update, all Pods belong to the new one. *During* an update, both lines have Pods. Above them stand the `Conditions`, such as `Available` and `Progressing`. If an update is stuck for too long, `Progressing` becomes `False`. The events at the bottom show each step up and down.

### 6.8 Make a mistake, and undo it

**Step 23.** Set an image that does not exist. We do this on purpose.

```bash
k set image deploy/web nginx=nginx:does-not-exist -n shop
```

```bash
k rollout status deploy/web -n shop --timeout=30s
```

**What you should see**: `Waiting for deployment "web" rollout to finish: 1 out of 3 new replicas have been updated...`, and after 30 seconds an error, `timed out waiting for the condition`.

**Step 24.** Are the customers in trouble?

```bash
k get po -n shop -l app=web
```

**What you should see**: one new Pod with `ErrImagePull` or `ImagePullBackOff`, and three old Pods that are still `1/1 Running`. The website works! Kubernetes did not remove the old Pods, because the new one never became ready.

**Step 25.** Go back.

```bash
k rollout undo deploy/web -n shop
```

```bash
k rollout status deploy/web -n shop
```

**What you should see**: `rolled back`, and then `successfully rolled out`.

**Step 26.** See the history.

```bash
k rollout history deploy/web -n shop
```

**What you should see**: a list of revision numbers. `undo` goes back exactly one step. It also works in the middle of an update: the new Pods leave in the same careful way. One step back is not always "the last good version". To choose one yourself, add `--to-revision=` and a number from this list.

Do you miss a number? `undo` used that old version again and gave it a new number at the end. So an old number can disappear. If you ask for it, you read `unable to find specified revision`. Always look at the list first.

A bare number says little. To see what is inside, for example which image, add it to the question: `k rollout history deploy/web -n shop --revision=1`. Use a number from your own list.

### 6.9 Small changes: restart, scale, patch, edit, wait

**Restart.** All Pods are replaced, one after the other. You need this when a program reads its settings only at the start.

```bash
k rollout restart deploy/web -n shop
```

**Scale.** Change the number of Pods. You can scale a Deployment, but not a single Pod.

```bash
k scale deploy/web --replicas=1 -n shop
```

⚠️ **Write the new number into the file, too.** Imagine this evening: the shop is slow, and you scale from 5 to 10 copies by hand. All is well. A week later, a colleague changes the image in the file and applies it. In the file there is still `replicas: 5`. Half of the Pods disappear, in the middle of a busy day. So a command is good for the emergency. After it, change the file, and let a colleague read the change.

**Patch.** Change one field. The text after `-p` is a small piece of the object, written as JSON.

```bash
k patch deploy web -n shop -p '{"spec":{"replicas":2}}'
```

**Edit.** Open the live object in an editor. The first line chooses `nano`, because the default editor `vi` surprises many beginners.

```bash
export KUBE_EDITOR=nano
```

```bash
k edit deploy web -n shop
```

If you save, the change happens at once. If you close without a change, `kubectl` says `Edit cancelled, no changes made`.

**Wait.** In scripts, do not guess with `sleep 30`. Wait for the fact itself.

```bash
k wait --for=condition=Available deploy/web -n shop --timeout=60s
```

**What you should see**: `deployment.apps/web condition met`.

**Create or apply?** You may also see `k create -f file.yaml`. It makes a *new* object, and it fails with `AlreadyExists` if the object is already there. `k apply` creates the object or updates it. So you can run `apply` as often as you like, and the result is the same. That is why scripts use `apply`.

**Who compares?** With a normal `k apply`, your laptop compares the file with the cluster. With `k apply --server-side`, the API server does this work. It also writes down *who* owns each field, in `.metadata.managedFields`. If two tools want to set the same field, you get a `conflict` message instead of a silent surprise. You can use both ways. The second one is newer.

**Create a draft.** Let `kubectl` write the YAML for you. `--dry-run=client` means that nothing goes to the cluster.

```bash
k create deploy test-web --image=nginx:1.27-alpine --dry-run=client -o yaml > test-web.yaml
```

**What you should see**: a new file with a complete Deployment. Nobody writes YAML from memory every time.

**Label.** `k label` adds a label to an object, and `k annotate` adds an annotation in the same way. To remove one, write its name with a minus at the end. The first command adds a label, and the second removes it:

```bash
k label deploy web -n shop team=sales
```

```bash
k label deploy web -n shop team-
```

**Quarantine a sick Pod.** One of your two Pods behaves strangely. If you delete it, all traces are gone. There is a better way: change its label. Then the ReplicaSet no longer counts it, and starts a fresh one. The Service no longer sends visitors to it. But the sick Pod still runs, and you can examine it in peace.

First find the names, and choose one Pod:

```bash
k get po -n shop -l app=web
```

```bash
k label po <pod-name> -n shop app=web-sick --overwrite
```

```bash
k get po -n shop --show-labels
```

**What you should see**: the other patients, and three Pods whose names begin with `web`. Two of them have `app=web`, and one of these is only some seconds old. Your chosen Pod has `app=web-sick`. Without `--overwrite`, `kubectl` refuses to change a label that already has a value.

Now you could use `exec`, `logs` and `debug` on it. Nobody owns this Pod any more, so nobody will clean it up. When you have finished, delete it yourself. `kubectl` does not ask "Are you sure?" before it deletes, so read the name twice:

```bash
k delete po <pod-name> -n shop
```

**If you ever must repair something inside a running container**, because the shop is on fire: do it, and write down each step. As soon as the fire is out, put the same change into the image or the files, and roll it out. Otherwise the next release silently brings the old mistake back.

### 6.10 Take a server out of service

**Step 27.** Put up a "no new guests" sign. Your practice cluster has only one server.

```bash
k cordon fix-control-plane
```

```bash
k get no
```

**What you should see**: `Ready,SchedulingDisabled`. Running Pods stay. New ones cannot come.

**Step 28.** Prove it, and then remove the sign.

```bash
k scale deploy/web --replicas=4 -n shop
```

```bash
k get po -n shop -l app=web
```

```bash
k uncordon fix-control-plane
```

**What you should see**: two new Pods are `Pending`. A few seconds after `uncordon`, they start.

The next command would be `drain`. It also sends the *running* Pods away. With only one server, they have nowhere to go. Lesson 0015 has a full exercise with three servers.

**For reading only. Do not type this one:**

```bash
k drain <node> --ignore-daemonsets --delete-emptydir-data --timeout=5m
```

* `--ignore-daemonsets`: some helpers run on every server and cannot move. Continue anyway.
* `--delete-emptydir-data`: the temporary data of these Pods will be lost. Check first that nobody needs it.
* `--timeout=5m`: stop after five minutes, instead of waiting forever.

**Step 29.** Clean up, but **not yet**. The exercises in Sections 10 and 12 use this cluster. After them, delete it:

```bash
kind delete cluster --name fix
```

---

### 6.11 Read along: the same tools at Paloma

> **You may skip this section on the first read.** Continue with Section 7.

These commands belong to the example company. Read them, and check whether you understand every part.

**1. Logs of a database Pod.** It has several containers, so you name one.

```bash
k logs store-pg-1 -n mart-app -c postgres --tail 100
```

**2. Is the disk of the database full?**

```bash
k exec store-pg-1 -n mart-app -c postgres -- df -h /var/lib/postgresql/data
```

**3. Send a file with SQL commands into the database.**

```bash
k exec -i store-pg-1 -n mart-app -c postgres -- psql -U postgres -d postgres < init-db.sql
```

The sign `<` feeds the file into the command. Here you need `-i`, but **not** `-t`. With `-t`, `kubectl` expects a real keyboard, and it warns `Unable to use a TTY - input is not a terminal`. Without `-i`, the file never arrives, and nothing happens.

**4. Open Grafana, the page with the graphs.**

```bash
k port-forward svc/grafana 3000:80 -n monitoring
```

**5. Can this Pod reach the message system?** (inside a shell from `k exec`)

```bash
nslookup store-pg-rw.mart-app.svc.cluster.local
nc -zv nats.nats-system 4222
```

**6. Look at the disk of a server through a Pod.** The disk appears in the folder `/host`.

```bash
k debug node/knode-02 -it --image=busybox:1.36
```

Afterwards, a Pod named `node-debugger-…` stays behind. Find it and delete it:

```bash
k get po -A | grep node-debugger
k delete po <node-debugger-name> -n default
```

**7. Compare a whole Kustomize folder with the cluster** (Lesson 0014).

```bash
k diff -k ~/manifests/service/banking/overlays/production
```

**8. Pause ArgoCD in an emergency.** At Paloma, one parent application manages all the others. So the team must pause the parent *first*. Otherwise it repairs the child immediately.

```bash
k patch app production-argocd-apps -n argocd --type merge -p '{"spec":{"syncPolicy":{"automated":null}}}'
k patch app production-mart-notification -n argocd --type merge -p '{"spec":{"syncPolicy":{"automated":null}}}'
```

They write down the old values, and they put them back afterwards. A forgotten pause is a trap for the next person.

**9. Before a server is drained.** The public address of the gateway belongs to one server at a time. It follows a label. So the team moves the address away first (Lesson 0010), and only then drains:

```bash
k label node <node> apisix.paloma.example/l2-
k cordon <node>
k drain <node> --ignore-daemonsets --delete-emptydir-data --timeout=5m
```

The minus sign at the end of the first line removes the label. After the work come `k uncordon <node>` and the label again. One more trap: Pods with local storage (`local-path`) cannot move. They stay `Pending` until their server comes back.

> ⚠️ **Two dangerous commands**
>
> * `k replace --force -f file.yaml` deletes the object and creates it again. Everything behind it is interrupted.
> * `k delete po NAME --grace-period=0 --force` removes the Pod from the list without waiting for the server. The program may still be running there! With a database, two copies could then write at the same time and damage the data. Use it only if you *know* that the server is off.

### 🔎 Going deeper (optional, skip on first read): all commands and switches in one table

| Command / Flag | Plain-English Meaning | When You Use It |
| :--- | :--- | :--- |
| `logs <pod>` | Print container `stdout` + `stderr` | Always your first debug command |
| `-f` | Follow (stream new lines live; `Ctrl+C` stops) | Watching live errors |
| `--tail N` | Print only the last `N` lines | Avoid dumping 50 MB of old logs |
| `--since 10m` | Only logs from the last 10 minutes | "What happened right when the alert fired?" |
| `--previous` (`-p`) | Logs from the **previous** crashed container run | `CrashLoopBackOff` investigation |
| `-c <container>` | Pick container inside multi-container Pod | `-c postgres` in `store-pg-1` |
| `-l app=X` | Combine logs from all Pods matching label | Seeing both replicas of `mart-banking` |
| `deploy/X` | Let `kubectl` pick one Pod of the Deployment | Avoids copying stale Pod hashes |
| `--timestamps` | Prepend RFC3339 timestamps to every log line | Apps that forget to print timestamps |
| `exec -it X -- sh` | Interactive shell inside container | Exploring env, filesystem, internal DNS |
| `exec X -- cmd` | Run one command inside container and exit | `-- env`, `-- df -h` |
| `exec -i X -- cmd < file` | Feed local file as `stdin` (no `-t`!) | `psql < init-db.sql` |
| `debug -it X --image=...` | Attach ephemeral debug container to Pod (v1.25+ GA) | Troubleshooting distroless Pods without restart |
| `port-forward svc/X L:R` | Forward `127.0.0.1:L` on laptop to Service port `R` | Grafana, NATS exporter, Postgres |
| `cp ns/pod:/src ./dst` | Copy files between container and laptop | Exporting dumps or configs |
| `run tmp --rm -it --image=...` | Throwaway diagnostic Pod deleted on exit | `nicolaka/netshoot`, `curlimages/curl` |
| `rollout status/restart/undo` | Monitor, restart, or roll back Deployments | Deploys and emergencies |
| `scale --replicas=N` | Change Pod count on Deployment/StatefulSet | Stopping a broken consumer |
| `edit` | Open live object YAML in `$KUBE_EDITOR` (`nano`) | Inspecting/emergency hotfix |
| `patch --type=... -p '{...}'` | Partial field update (`strategic`, `merge`, `json`) | One-field surgical updates |
| `diff -f / -k` | Preview exact diff against live cluster | **Always run before `apply`!** |
| `apply --server-side` | Apply declaratively with server-side field ownership | Large CRDs, modern safe apply |
| `--dry-run=client` / `server` | Test YAML generation or server validation without saving | Generating YAML (`client`) or testing RBAC/webhooks (`server`) |
| `wait --for=condition=...` | Block until condition (`Ready`, `Available`) or `delete` | Safe scripting instead of `sleep 30` |
| `auth can-i --as=...` | Test RBAC permissions as a specific user or ServiceAccount | Verifying least privilege safely |
| `cordon` / `uncordon` / `drain` | Mark node unschedulable / safely evict Pods | Kernel reboots & disk maintenance |

### 🔎 Going deeper (optional, skip on first read): `kubectl` in scripts

A script runs when nobody is watching. Four rules make it safe:

1. **It can run twice.** Use `k apply`, not `k create`. The second `create` fails with `AlreadyExists`. A script that gives the same result every time is called *idempotent*.
2. **It waits for facts.** Use `k wait` or `k rollout status`, not `sleep`.
3. **It checks first.** Use `k diff` or `--dry-run=server`. Note the exit codes of `k diff`: `0` means "no difference", `1` means "there are differences", and a larger number means a real error. A script with `set -e` would stop at `1`, so it must handle this case.
4. **It cleans up, even after a failure.** If a script pauses ArgoCD, it must turn it on again, also when a step in the middle fails.

---

## 7. Config and Output, Line by Line

### 7.1 The interesting lines of `fix.yaml`

* `crasher`: `command` and `args` start a small shell script. It writes one line, sleeps ten seconds, writes an error and ends with `exit 1`. The sign `|` in YAML means "the next lines are one text with several lines".
* `greedy`: `dd … bs=200M` wants 200 MB of memory at once. `limits: memory: 32Mi` allows only 32.
* `sealed`: the image `pause` contains one tiny program that does nothing but wait. Kubernetes itself uses it in every Pod (Lesson 0006).

### 7.2 `k rollout status`

```text
Waiting for deployment "web" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 1 old replicas are pending termination...
deployment "web" successfully rolled out
```

* Line 1: one of three Pods has the new version. If it stops here for more than a minute, the new Pod has a problem. Look at it with `describe`.
* Line 2: all new Pods are ready. The last old one is leaving.
* Line 3: finished.

### 7.3 `Last State` in `k describe po`

```text
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
      Started:      Thu, 01 Oct 2026 10:00:01
      Finished:     Thu, 01 Oct 2026 10:00:31
    Restart Count:  6
```

* `State` is now: it waits for the next try.
* `Last State` is the death before: out of memory.
* `Started` and `Finished`: it lived for 30 seconds. A program that dies at once often has a wrong setting. One that dies after hours often loses memory slowly.
* `Restart Count: 6`: this is not an accident any more.

### 7.4 `k diff`

```text
-        image: registry.example.com/mart/banking:latest-e2b1dff5
+        image: registry.example.com/mart/banking:latest-9a1c0b77
```

`-` is in the cluster now, `+` comes after `apply`. No output means that both are the same.

### 🔎 Going deeper (optional, skip on first read): reference for four fields

```text
FIELD: .metadata.managedFields
TYPE: Array of Objects (ManagedFieldsEntry)
MEANING: Records which field manager (e.g., `kubectl-client-side-apply`, `argocd-controller`, `kube-controller-manager`) owns each specific YAML field in the live object.
EXPECTED VALUES: Maintained automatically by the API Server (Server-Side Apply); hidden by default in `k get -o yaml` on newer kubectl unless `--show-managed-fields` is passed.
EXAMPLE:
  managedFields:
  - manager: argocd-controller
    operation: Apply
    apiVersion: apps/v1
    fieldsType: FieldsV1
    fieldsV1: {"f:spec":{"f:replicas":{}}}
WHY IT EXISTS: Prevents silent overwrites when multiple controllers (such as HPA changing `replicas` while ArgoCD manages `image`) touch the same object.
OPERATIONAL USE: Inspect with `k get deploy mart-banking -n mart-app -o yaml --show-managed-fields` when debugging Server-Side Apply conflicts.
OUTPUT INTERPRETATION: Shows exact manager name (`operation: Apply` vs `Update`) and JSON field tree (`f:spec`) that manager owns.
TROUBLESHOOTING: Seeing `Apply failed with 1 conflict: conflict with "kubectl-edit" using apps/v1: .spec.replicas` means that somebody changed this field with `kubectl edit`, and now you apply a file that sets it too. Decide who is right: revert the manual edit, or repeat your own command with `--force-conflicts`. (ArgoCD with `ServerSideApply=true` always uses this switch, so it does not stop here.)
RELATED FIELDS: .metadata.resourceVersion, --server-side, --field-manager
```

```text
FIELD: .spec.ephemeralContainers
TYPE: Array of Objects (EphemeralContainer)
MEANING: Lists temporary troubleshooting containers injected into a running Pod via `kubectl debug` without recreating the Pod.
EXPECTED VALUES: Optional array; added via the `/ephemeralcontainers` subresource only (cannot be defined in initial Deployment YAML).
EXAMPLE:
  ephemeralContainers:
  - name: debugger-x9k2p
    image: nicolaka/netshoot
    targetContainerName: mart-banking
    stdin: true
    tty: true
WHY IT EXISTS: Production images should be minimal/distroless without shells or `curl`, so operators need a safe way to attach tools to live broken Pods.
OPERATIONAL USE: Created automatically by `k debug -it <pod> --image=nicolaka/netshoot --target=<app>`.
OUTPUT INTERPRETATION: Visible in `k describe po <pod>` under `Ephemeral Containers:`; stays attached until the Pod itself terminates.
TROUBLESHOOTING: If `k debug` hangs at `Pulling image`, check registry mirrors on the node (Lesson 0006) or use a cached image (`busybox` / internal mirror).
RELATED FIELDS: .spec.containers, .status.ephemeralContainerStatuses
```

```text
FIELD: .status.containerStatuses[*].lastState.terminated.exitCode
TYPE: Integer
MEANING: The Linux process exit code returned by the container the last time it stopped or was killed.
EXPECTED VALUES: 0 (clean exit), 1–127 (application error), 137 (128+9 SIGKILL, typically OOMKilled), 143 (128+15 SIGTERM, graceful stop).
EXAMPLE: exitCode: 137
WHY IT EXISTS: Distinguishes an application code panic/config error (Exit 1) from kernel Out-Of-Memory termination (Exit 137) or normal shutdown (Exit 143).
OPERATIONAL USE: Checked in `k describe po` right after seeing `CrashLoopBackOff` or rising `RESTARTS`.
OUTPUT INTERPRETATION: `Reason: OOMKilled` + `Exit Code: 137` means raise memory `limits`; `Error` + `Exit Code: 1` means read `k logs --previous`.
TROUBLESHOOTING: Never assume Exit 137 is always OOM—a container whose liveness probe failed and ignored SIGTERM for `terminationGracePeriodSeconds` also gets SIGKILL (137), so always read `Reason:` too!
RELATED FIELDS: .spec.containers[*].resources.limits.memory, .spec.terminationGracePeriodSeconds
```

```text
FIELD: .spec.terminationGracePeriodSeconds
TYPE: Integer (seconds)
MEANING: Maximum time Kubernetes waits between sending SIGTERM (graceful shutdown) and sending SIGKILL (force kill) when deleting or replacing a Pod.
EXPECTED VALUES: Non-negative integer; defaults to `30` seconds if omitted.
EXAMPLE: terminationGracePeriodSeconds: 30
WHY IT EXISTS: Gives web servers and NATS consumers time to finish in-flight HTTP requests or ack messages before being killed.
OPERATIONAL USE: Raise on slow-draining payment/database workers; inspect when Pods take ~30s to terminate during rollouts.
OUTPUT INTERPRETATION: If a Pod always takes exactly 30s to disappear, the app is ignoring `SIGTERM` and waiting out the grace timer before getting `SIGKILL`.
TROUBLESHOOTING: Setting `--grace-period=0 --force` on `k delete pod` bypasses this wait and removes the API entry immediately—risky for StatefulSets (`store-pg`, `nats`).
RELATED FIELDS: .spec.containers[*].lifecycle.preStop, .metadata.finalizers
```

---

## 8. What Can You Change?

| What | Where | Default | What to know |
| :--- | :--- | :--- | :--- |
| Editor for `k edit` | `export KUBE_EDITOR=nano` in `~/.bashrc` | `vi` | Only for you. |
| Time to say goodbye | `terminationGracePeriodSeconds` in the Pod | 30 seconds | A payment program may need longer to finish its work. |
| Number of old versions | `revisionHistoryLimit` in the Deployment | 10 | Older versions cannot be reached with `undo`. |
| Longest rollout time | `progressDeadlineSeconds` in the Deployment | 600 seconds | After it, the rollout is marked as failed. It is *not* undone automatically. |
| Time limit for `drain` | `--timeout=5m` | Waits forever | Always set it. |
| Logs of many Pods with `-l` and `-f` | `--max-log-requests` | 5 | Increase it for more than five Pods. |
| Size of a log file | `containerLogMaxSize` of the kubelet | 10 MiB | Older lines disappear. For a longer memory, collect the logs in another system. |

---

## 9. Troubleshooting

### Story 1: After an update, the program crashes again and again

**What you see.** `mart-banking` is `0/1 CrashLoopBackOff`. The number of restarts grows.

**What is happening.** Something in the new version, or in its settings, is wrong.

**How to find it.** Read the last words first:

```bash
k logs <pod> -n mart-app --previous
```

They say `consul: ACL not found`. Consul is the program that stores the settings. It does not accept the token. So check which setting the Pod uses. Search only for the name of the key, never for the token:

```bash
k exec deploy/mart-banking -n mart-app -- env | grep CONSUL_KEY
```

**The fix.** First stop the pain with `k rollout undo deploy/mart-banking -n mart-app`. Then correct the setting in Git. If ArgoCD manages the program, revert the commit in Git too. Otherwise the bad version comes back.

**How to avoid it.** Test new settings in the lab first. And give every program a readiness probe, so a bad version never gets visitors.

### Story 2: "I stopped it, and it came back!"

**What you see.** You scaled a broken worker to `0`. A moment later, it runs again.

**What is happening.** Nobody is playing tricks on you. ArgoCD compared the cluster with Git. Git says `1`. So it made `1` again.

**The fix.**

* *For ever*: change the number in Git, or remove the program there (Lesson 0024).
* *For an hour*: pause ArgoCD in the right order, as in Section 6.11. Put it back afterwards.

**How to avoid it.** Before you change something by hand, ask: "Who manages this?" For example, `k get app -n argocd` lists the applications of ArgoCD.

### Story 3: A Pod is `Terminating` and does not go away

**What you see.** You deleted a Pod 20 minutes ago. It is still in the list.

**How to find it.** Ask three questions:

1. Does its server still answer? `k get po <pod> -n <ns> -o wide` shows the server, and `k get no` shows its state.
2. Does the program ignore the request to stop? Then it gets 30 seconds (by default), and then it is stopped by force.
3. Is there a "finalizer", an unfinished cleanup task? `k get po <pod> -n <ns> -o yaml | grep -A 5 finalizers`

**The fix.** If the server is only disconnected, bring it back. If you are *sure* that it is switched off, you may use `--grace-period=0 --force`. Read the warning in Section 6.11 first. If there is a finalizer, find the program that should do the cleanup. Do not remove the entry blindly.

**How to avoid it.** Write programs that listen to the stop signal (`SIGTERM`), and set up an alarm for servers that do not answer.

### If you see this, look there

| What you see | What it means, and what to do |
| :--- | :--- |
| `137` with `OOMKilled` | More memory needed than allowed. Raise the limit, or find the leak. |
| `137` *without* `OOMKilled` | Killed by force. Perhaps it ignored the stop signal. |
| `1` | An error of the program. `k logs --previous` |
| `143` | A polite stop. Normal in an update. Otherwise, check the liveness probe. |
| `exec: "bash": executable file not found` | This image has no `bash`. Try `sh`, then `k debug`. |
| `container not found` during `exec` | It is restarting right now, or the name after `-c` is wrong. |
| `cannot exec into a container in a completed pod` | It has finished its work. Read its log instead. |
| Your change disappears | ArgoCD. Change it in Git. |
| `drain` repeats `violate the pod's disruption budget` | A rule protects the last copies (Lesson 0012). Look with `k get pdb -A`. |
| `port-forward`: `address already in use` | Choose another number on the left: `8081:80`. |

---

## 9a. AI → Human Translator

AI assistants like to do everything in one line. That is fast, but you see the result only at the end. A person goes step by step and reads each answer. Compare both.

Some signs that you will meet: `$(…)` runs a command and puts its answer into the line. `M=…` stores something under the name `M`. `sh -c '…'` runs several commands in one go. `<<<` feeds a short text into a command.

### 9a.1 Capturing a Pod Name into `$M` and Running `sh -c`
**AI command (for reading, not typing):**
```bash
export KUBECONFIG=~/.kube/config2; M=$(kubectl -n minio get pod -l app=minio -o name); kubectl -n minio exec $M -- sh -c 'df -h /export; du -sh /export/* 2>/dev/null; ls /export' 2>&1
```
**What each piece does:**

1. Set prod kubeconfig (`;`).
2. Capture `pod/<name>` into `$M` via subshell `$(...)` (`;`).
3. Run 3 disk commands inside `$M` via `sh -c`.

**Human version (2 clean steps):**
1. Open a shell directly on the Deployment (`deploy/minio` avoids copying Pod names!):
   ```bash
   export KUBECONFIG=~/.kube/config2
   ```
   ```bash
   k exec -it deploy/minio -n minio -- sh
   ```
2. Run each command inside and read each output:
   ```bash
   df -h /export
   du -sh /export/*
   ls /export
   ```

### 9a.2 Shell Function Wrapping `psql` Over `<<<`
**AI command (for reading, not typing):**
```bash
q(){ timeout 180 kubectl -n mart-app exec -i store-pg-2 -c postgres -- psql -U postgres -d "$1" -At -F $'\t' -v ON_ERROR_STOP=1; }
q mart_sales <<<"SET default_transaction_read_only=on; SELECT column_name FROM information_schema.columns WHERE table_name='sellers' ORDER BY ordinal_position;" | tr '\n' ' '
```
**What each piece does:**

1. Define a Bash function `q()`.
2. Feed SQL via herestring `<<<` querying `information_schema.columns` on replica `store-pg-2` and flatten newlines with `tr`.

**Human version:**
1. Open interactive `psql` on the read-only replica `store-pg-2`:
   ```bash
   k exec -it store-pg-2 -n mart-app -c postgres -- psql -U postgres -d mart_sales
   ```
2. At the `mart_sales=#` prompt, print columns/indexes neatly:
   ```sql
   \d sellers
   ```

### 9a.3 Chaining 3 NATS Commands in `sh -c`
**AI command (for reading, not typing):**
```bash
kubectl -n nats-system exec deploy/nats-box -- sh -c 'nats stream info events 2>&1; echo ====; nats consumer report events 2>&1; echo ====; nats stream subjects events 2>&1 | head -60'
```
**Piece-by-piece breakdown**: Executes 3 `nats` commands separated by `====` headers inside `nats-box` and slices to 60 lines.
**Human version:**
1. Enter `nats-box`:
   ```bash
   k exec -it deploy/nats-box -n nats-system -- sh
   ```
2. Type them one by one so each stays readable:
   ```bash
   nats stream info events
   nats consumer report events
   nats stream subjects events
   ```

### 9a.4 Restart + Rollout Status + Get Pods `&&` Chain
**AI command (for reading, not typing):**
```bash
kubectl -n mart-app rollout restart deploy/mart-banking && kubectl -n mart-app rollout status deploy/mart-banking --timeout=180s && kubectl -n mart-app get pods -l app=mart-banking -o wide
```
**Piece-by-piece breakdown**: Restarts Deployment (`&&`), waits for rollout (`&&`), lists Pods wide.
**Human version (3 separate commands):**
1. Restart:
   ```bash
   k rollout restart deploy/mart-banking -n mart-app
   ```
2. Watch status:
   ```bash
   k rollout status deploy/mart-banking -n mart-app
   ```
3. Confirm new Pods and nodes:
   ```bash
   k get po -n mart-app -o wide | grep banking
   ```

### 9a.5 Inline `KUBECONFIG` for Cleanup
**AI command (for reading, not typing):**
```bash
KUBECONFIG=~/.kube/config3 kubectl -n mart-app delete pod node-debugger-mart-lab-wxf84
```
**Human version (check the exact name first, then delete):**
1. Find the debug Pod name safely:
   ```bash
   k --kubeconfig ~/.kube/config3 get po -A | grep node-debugger
   ```
2. Delete that exact Pod:
   ```bash
   k --kubeconfig ~/.kube/config3 delete pod node-debugger-mart-lab-wxf84 -n mart-app
   ```

---

## 10. Callouts

### ⚠️ Exam Alert (CKA, CKAD)

* `k run X --image=nginx --dry-run=client -o yaml > pod.yaml` writes a correct Pod file for you in a second.
* If a Pod has several containers, `k logs` without `-c` picks one and prints `Defaulted container … out of: …`. Older versions stop with an error that lists the names. In both cases, use `-c <name>`.
* `k drain` almost always needs `--ignore-daemonsets`.
* `k rollout undo` goes back one step, not to "the last good version". Use `k rollout history` and `--to-revision=N`.
* `k debug` does not restart the Pod.

### 🧠 Retrieval Practice

1. Why do you read `--previous` before you delete a crashed Pod?
2. Which four steps belong to a careful change?
3. A worker comes back after you scaled it to zero. Why?

### ⚡ Common Mistake

* Deleting the Pod first, and losing the only evidence.
* Using `-it` when you feed a file with `<`. Use only `-i`.
* Trying to scale a Pod. Scale its Deployment.
* Repairing something inside a container with `exec`. It is gone after the next restart.

### 📋 Key Concept

**Read before you change. And make lasting changes in Git.**

### 💡 Pro Tip

`deploy/<name>` works with `logs`, `exec`, `port-forward` and `rollout`. You never have to copy a long Pod name. But remember that `kubectl` picks only *one* Pod of the Deployment.

### 🔬 Hands-On Exercise

Use the cluster `fix`. Heal your patients with the four careful steps:

1. In `fix.yaml`, make `crasher` healthy. Replace its last two lines (`echo "ERROR …"` and `exit 1`) with `sleep 3600`.
2. For `greedy`, change `bs=200M` to `bs=1M`.
3. Run `k diff -f fix.yaml`, and read what it says.
4. Run `k apply -f fix.yaml`.

**What you should see**: `crasher` is `configured`. But `greedy` causes an error: `pod updates may not change fields other than …`. Already `k diff` complains about it, because it asks the API server for a rehearsal. The command of an existing Pod is fixed. A Deployment would have replaced the Pod for you. A bare Pod cannot do that. So delete it, and apply again:

```bash
k delete po greedy -n shop
```

```bash
k apply -f fix.yaml
```

```bash
k get po -n shop
```

Now every Pod runs. This is one more reason to use Deployments instead of bare Pods.

(`greedy` now copies nothing into nothing as fast as it can, and warms up your laptop. Delete the cluster when you have finished.)

---

## 11. Cheat Sheet

| Goal | Human-Way Command |
| :--- | :--- |
| Stream live logs | `k logs deploy/X -n Y -f --tail 100` |
| Read crashed container log | `k logs X -n Y --previous` |
| Logs from last 15 minutes | `k logs deploy/X -n Y --since 15m` |
| CNPG Postgres logs | `k logs store-pg-1 -n mart-app -c postgres --tail 100` |
| Interactive shell in Pod | `k exec -it X -n Y -- sh` |
| Ephemeral debug container (no `sh`!) | `k debug -it X -n Y --image=nicolaka/netshoot --target=C` |
| Node host filesystem debug | `k debug node/knode-02 -it --image=busybox` |
| Feed SQL file via stdin (no `-t`!) | `k exec -i X -n Y -c postgres -- psql -U postgres < f.sql` |
| Forward local port to Service | `k port-forward svc/X 8080:80 -n Y` |
| Copy file out of container | `k cp ns/pod:/path ./file -c container` |
| Restart Deployment | `k rollout restart deploy/X -n Y` |
| Watch rollout finish | `k rollout status deploy/X -n Y` |
| Roll back Deployment | `k rollout undo deploy/X -n Y` |
| Wait until condition met | `k wait --for=condition=Available deploy/X -n Y --timeout=120s` |
| Generate YAML skeleton safely | `k run X --image=nginx --dry-run=client -o yaml > x.yaml` |
| Preview live cluster diff | `k diff -k DIR` |
| Apply with Server-Side Apply | `k apply --server-side -f file.yaml` |
| Inspect field ownership | `k get deploy X -n Y -o yaml --show-managed-fields` |
| Patch one JSON field | `k patch svc X -n Y -p '{"spec":{"externalTrafficPolicy":"Local"}}'` |
| Node maintenance off / on | `k cordon N` → `k drain N --ignore-daemonsets --delete-emptydir-data` → `k uncordon N` |

---

## 12. Exercises

### A. Knowledge check

1. What is the difference between `k apply` and `k apply --server-side`? Where does Kubernetes note who owns a field?
2. Why is `k attach` more dangerous than `k logs -f`?
3. In a script, why are `k apply` and `k wait` better than `k create` and `sleep 30`?

### B. Predict before you run

1. `k exec store-pg-1 -n mart-app -c postgres -- psql -U postgres -d postgres < init-db.sql`. Look carefully: there is no `-i`. What happens to the SQL file?
2. The file and the cluster differ only in the image. Which exit code does `k diff -f deploy.yaml` return?

### C. Read this output

```text
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
    Restart Count:  5
```

1. What happened to the program?
2. Which YAML field set the border? What is the lasting way to change it in a company with GitOps?

### D. Troubleshooting

After a commit, `mart-banking` is in `CrashLoopBackOff` in the lab. `k logs <pod> -n mart-app` shows one line: `starting server...`.

* Hint 1: which run of the container do you see here?
* Hint 2: which switch shows the run before?

### E. Challenge

In your practice cluster, without looking back:

1. Let `kubectl` write a file `scratch.yaml` with a Deployment `scratch-web` (image `nginx:1.27-alpine`).
2. Let the API server check it, without creating anything.
3. Apply it with `--server-side`.
4. Wait until it is available. Then delete it.

### F. Can you do this now?

* [ ] I read `--previous` before I delete anything.
* [ ] I know what the exit codes 1, 137 and 143 mean.
* [ ] I can step into a container, and I know what to do if it has no shell.
* [ ] I can open a tunnel to a Service.
* [ ] I change things in four steps: diff, dry run, apply, watch.
* [ ] I can undo a bad rollout.
* [ ] I know why ArgoCD undoes manual changes.

### Quiz

**Question 1.** `mart-banking` is in `CrashLoopBackOff`. `k logs <pod>` shows only `starting server...`. What do you run next?
* A) `k delete pod <pod> -n mart-app`
* B) `k logs <pod> -n mart-app --previous`
* C) `k rollout restart deploy/mart-banking -n mart-app`
* D) `k exec -it <pod> -n mart-app -- sh`

**Question 2.** The worker `mart-banking-consumer-sales-profit` must stop for ever in production. ArgoCD manages it. What really works?
* A) `k scale deploy mart-banking-consumer-sales-profit --replicas=0 -n mart-app`
* B) `k delete deploy mart-banking-consumer-sales-profit -n mart-app`
* C) Remove it in the production overlay in Git (for example with `$patch: delete`), and push
* D) `k edit deploy …` and set `replicas: 0`

**Question 3.** You want to load `init-db.sql` from your laptop into the database Pod. Which command works?
* A) `k exec store-pg-1 -n mart-app -c postgres -- psql -U postgres -d postgres < init-db.sql`
* B) `k exec -i store-pg-1 -n mart-app -c postgres -- psql -U postgres -d postgres < init-db.sql`
* C) `k exec -it store-pg-1 -n mart-app -c postgres -- psql -U postgres -d postgres < init-db.sql`
* D) `k port-forward pod/store-pg-1 5432:5432 -n mart-app`, and nothing else

---

### Answer Key

**A1.** The classic way compares on your laptop, and it keeps a copy of your last file in a note on the object. With `--server-side`, the API server compares. It notes the owner of every field in `.metadata.managedFields`, and it reports a conflict if two tools want the same field.

**A2.** `attach` connects you to the main process. `Ctrl+C` can stop the whole program. `k logs -f` only reads.

**A3.** `k create` fails if the object exists already, so the script cannot run twice. `sleep 30` is a guess: too short on a slow day, too long on a fast one. `k wait` continues at the right moment, or it reports an error after the time limit.

**B1.** Nothing. Without `-i`, the file does not reach the container. `psql` gets an empty input and ends without an error. This is unpleasant, because it looks like success.

**B2.** `1`, because there is a difference. `0` would mean "no difference". A larger number would be a real error.

**C1.** It used more memory than allowed. Linux killed it with signal 9, and 128 + 9 = 137.

**C2.** `resources.limits.memory` of the container. Change it in Git, check it with `k diff -k`, and push. ArgoCD applies it. But ask first *why* it needs so much. A higher limit only delays a memory leak.

**D.** You see the log of the newest container, which has just started. The error is in the one before: `k logs <pod> -n mart-app --previous`.

**E.**
1. `k create deploy scratch-web --image=nginx:1.27-alpine --dry-run=client -o yaml > scratch.yaml`
2. `k apply -f scratch.yaml --dry-run=server`
3. `k apply --server-side -f scratch.yaml`
4. `k wait --for=condition=Available deploy/scratch-web --timeout=60s`, and then `k delete -f scratch.yaml`

**Quiz 1: B.** The error is in the log of the run before.
* *Why not A?* You would delete the evidence. The new Pod crashes for the same reason.
* *Why not C?* The new Pods have the same fault.
* *Why not D?* The container stops again and throws you out. And the error is already written in the log.

**Quiz 2: C.** Git is the source of truth. If the program is gone there, ArgoCD removes it from the cluster (when `prune` is on), and it stays away.
* *Why not A and D?* If the number is in Git and `selfHeal` is on, ArgoCD sets it back.
* *Why not B?* ArgoCD creates it again.

**Quiz 3: B.** `-i` sends the file into the container.
* *Why not A?* Without `-i`, nothing arrives.
* *Why not C?* `-t` asks for a real keyboard, but the input is a file. `kubectl` complains, and the data can be damaged.
* *Why not D?* This only opens a tunnel. You would still need the program `psql` on your laptop.

---

## Where to go next

**Lesson 0020** returns to Docker. You learn its daily commands and Docker Swarm, a smaller relative of Kubernetes that many companies still use.

## Further reading

* Brendan Burns, Joe Beda, Kelsey Hightower, *Kubernetes: Up and Running* (2nd ed.), Chapter 4, "Common kubectl Commands", and Chapter 10, "Deployments". The book is from 2019, so `k debug` with helper containers is not in it.
* The official Kubernetes documentation, page "Debug Running Pods".
