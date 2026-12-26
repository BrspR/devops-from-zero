# Lesson 0011: Configuration, Secrets, RBAC & Workload Security

> This lesson fits Kubernetes v1.24 and newer. Where a version matters, the text says so. Tools that do not belong to Kubernetes itself are marked as **extra tools**.

---

## Before you start

You can already run apps, store data and connect Pods. Now we lock the doors. You will learn how an app gets its settings and passwords, who may use the cluster, and what a container may do on its computer.

**After this lesson you will be able to:**

* Give an app its settings without building a new image.
* Say why a Secret is not encrypted, and what really protects it.
* Predict if a changed setting reaches a running Pod, or if the Pod needs a restart.
* Tell the errors `401` and `403` apart.
* Write a Role and a RoleBinding, and test them without any risk.
* Make a Pod pass the strictest security level.
* Find out why a Deployment has no Pods at all.

**Lessons to read first:** Lesson 0003 (images, environment variables), Lesson 0004 (Pods, Deployments, namespaces) and Section 3 of Lesson 0005 (the way of a request).

**How to split it:**

* **First sitting:** Sections 1, 2, 3.1 and 3.2, then 6.1 to 6.4. You work with settings and passwords.
* **Second sitting:** 3.3 to 3.5, then 6.5. You give small rights to a robot.
* **Third sitting:** 3.6 and 3.7, then 6.6 and 6.7. You make a Pod safe.
* **Fourth sitting:** Sections 4, 5, 7.1 to 7.3, 8 and 9, then the exercises, and 6.8 at the very end.
* **Skip on the first read:** all 🔎 blocks, and 6.9 to 6.11, which are "read along".

**For practice** you need the `kind` cluster from Lesson 0004 and the image `shop-api:1.0` from Lesson 0003.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **ConfigMap** | An object that holds normal settings |
| **Secret** | An object that holds confidential values, such as passwords |
| **Base64** | A way to write any data with normal letters. It hides nothing |
| **Encryption at rest** | Data is locked while it lies on a disk |
| **Authentication** (AuthN) | "Who are you?" |
| **Authorization** (AuthZ) | "May you do this?" |
| **Admission** | "Does this object follow the house rules?" |
| **RBAC** | Role-Based Access Control: rights are given through roles |
| **Role / ClusterRole** | A list of allowed actions |
| **RoleBinding / ClusterRoleBinding** | Gives such a list to somebody |
| **Subject** | The somebody: a user, a group or a ServiceAccount |
| **ServiceAccount** (SA) | The identity of a program in the cluster |
| **Token** | A long text that proves an identity, like a day ticket |
| **Least privilege** | Give only the rights that are really needed |
| **securityContext** | The part of a Pod that limits what its programs may do |
| **PSS** and **PSA** | Pod Security Standards (three levels of strictness) and Pod Security Admission (the guard who checks them) |
| **Threat modeling** (optional) | Thinking about possible attacks before you build |
| **Supply chain** (optional) | Everything that you bring in to make your program: libraries, base images, build servers |

---

## 1. What Is It?

### The picture to keep in your head

Think of an office building.

* On the wall hangs a **notice board**: opening hours, the Wi-Fi name. Everybody may read it. This is a **ConfigMap**.
* The code for the safe is in a **closed envelope**. This is a **Secret**.
* At the entrance, somebody checks your **ID card**. This is **authentication**.
* A list says which rooms you may enter. This is a **Role**. A note says "Noor gets this list on floor 3". This is a **RoleBinding**.
* A sign at the door says: no open fire, no crowbars. This is **Pod Security**. It is about what you *bring in*, and not about who you are.

One lock is not enough. A guard at the entrance does not help if every visitor may walk into the server room.

### The definition

This lesson answers four questions:

| Question | Answer in Kubernetes |
| :--- | :--- |
| How does an app get its settings and passwords? | ConfigMap, Secret |
| Who is calling the API server? | Certificate, token (authentication) |
| What may this caller do? | RBAC (authorization) |
| What may a running container do on the node? | `securityContext`, Pod Security |

### Where do you meet it at Paloma?

Everywhere. Paloma is our example company, a "buy now, pay later" shop (Lesson 0001). `mart-sales` (the service for orders) reads its settings at the start. ArgoCD (the tool that brings changes into the cluster, Lesson 0014) has its own ServiceAccount. Every developer has an account with limited rights.

---

## 2. Why Do We Use It?

### Without it, and with it

**Without:** the password is inside the image. Everybody who can download the image has it. All developers share one administrator file. One of them loses a laptop, and the finder owns the company. The containers run as root. A small bug in one app opens the whole server.

**With:** the image contains no password. Each person has their own account. A laptop is lost? Remove one RoleBinding, and the access ends within seconds. The containers run as a normal user. A bug in one app stays in this app.

### What you gain

1. **One image for all places.** The same image runs in test and in production. Only the settings differ. (This idea is part of a well-known list of rules for apps, the *12-Factor App*.)
2. **Small damage.** A stolen token opens one small door, and not the whole house. The size of the possible damage is called the **blast radius**.
3. **Several walls.** If one protection fails, the next one still stands. This is called **defense in depth**.
4. **Fewer accidents.** Most harm is not done by thieves. A tired colleague types a delete command in the wrong window. If this person has no right to delete there, nothing happens.

### When is strict too strict?

* **Some system Pods need special rights.** The network plugin must change the network of the node. So the namespace `kube-system` stays without limits. Do not put your own apps there.
* **Do not switch on the strictest level for a busy namespace in one step.** Let Kubernetes *warn* first. Repair the apps. Then *enforce*. You will practise this order in 6.6.
* **Never switch RBAC off** because something is `Forbidden`. Find the missing right instead.

---

## 3. How Does It Work?

### 3.1 Settings live outside the image

You want a friendlier greeting in the test shop. Should you build a new image for one sentence? No. Lesson 0003 showed the better way: the program reads a value from outside. In Kubernetes, the outside place is an object.

* A **ConfigMap** holds normal settings: a port, the name of a database server, or a whole file such as `nginx.conf`.
* A **Secret** holds confidential values: passwords, tokens, private keys, or the login for an image registry.

Both are lists of names and values. A Secret also has a **type**, a label that says what is inside. `Opaque` is the normal type and means "any values". `kubernetes.io/tls` holds a certificate with its key, and `kubernetes.io/dockerconfigjson` holds the login for an image registry. For the special types, Kubernetes checks that the needed names are there.

The values need not be text. A Secret stores every value as Base64, so it can also hold a file such as a key store. A ConfigMap has the extra field `binaryData` for this.

> ⚠️ **Base64 is not encryption.** If you look at a Secret, you see something like `cHJhY3RpY2Utb25seQ==`. That looks secret. But it is the same text in another alphabet. Anybody can turn it back in one second. You will do it yourself in 6.4.

Why is there a separate object at all, if it hides nothing? Because you can protect it separately. You can allow people to read ConfigMaps but not Secrets. Nodes keep Secrets in memory, and not on the disk. And the API server can encrypt them in the database (3.7).

### 3.2 How a setting enters a Pod

There are two main ways.

**Way 1: environment variables.** The value becomes a variable such as `GREETING`. With `env` you pick one key. With `envFrom` you take all keys at once.

**Way 2: files.** The ConfigMap appears as a folder. Each key is a file. If you change the ConfigMap, the kubelet prepares a complete new set of files, and then swaps the whole set at once. So the program never sees half of a change. For Secrets, this folder is in memory (`tmpfs`), so the password does not reach the disk of the node.

(You can also use a variable in the start command, in `args`. It behaves like way 1.)

**Now the surprise that everybody meets once.** You change the ConfigMap. What does the running Pod see?

| Way | Does the running Pod see the new value? | Why |
| :--- | :--- | :--- |
| `env` and `envFrom` | **No** | A program gets its variables once, at the start |
| A folder (`volumeMounts`) | **Yes**, after about a minute | The kubelet refreshes the files. The app must also read them again. Some do it on their own, others wait for a signal such as `SIGHUP` |
| A single file (`volumeMounts` with `subPath`) | **No** | This file is a fixed copy. The kubelet does not refresh it |

`subPath` means "put only this one file into an existing folder". It is useful, but you pay with a restart after each change.

Why not always mount the folder? Because a mounted folder hides everything that the image had in the same place. If the program needs its other files there, use `subPath`, or mount your folder in a new place and tell the program where to look.

**How do you change a ConfigMap?** Change the file in Git and apply it. If you made it with `kubectl create --from-file`, add `--dry-run=client -o yaml` to the same command, and pass the result with a pipe to `kubectl apply -f -`. `kubectl edit` also works, but then nobody finds the change in a file.

`--from-file` takes more than one file. Repeat it for each file, or name a folder: `--from-file=./settings`. Then each file in the folder becomes one key.

**Three more things to know:**

* `immutable: true` locks a ConfigMap or Secret for ever. For a change, you create a new one, such as `shop-config-v2`. This protects you from accidental edits. It also saves work for the API server, because the kubelets do not need to watch the object.
* `imagePullSecrets` names a Secret with the login for a private registry. The kubelet needs it to download the image (Lesson 0006).
* A ConfigMap or a Secret may hold at most 1 MiB. A name inside it may use letters, digits, `-`, `_` and `.`. Because the name can become a file, choose one that makes sense as a file, such as `nginx.conf`.

👉 **Now try 6.1 to 6.4.**

### 3.3 Three gates on the way in

Every request to the cluster goes through the API server. You met its steps in Lesson 0005. For security, three gates matter:

```mermaid
flowchart LR
    U["You, or a program"] --> A{"Gate 1: Who are you?"}
    A -->|"unknown"| E1["401 Unauthorized"]
    A -->|"known"| B{"Gate 2: May you do this?"}
    B -->|"no"| E2["403 Forbidden"]
    B -->|"yes"| C{"Gate 3: Does the object follow the rules?"}
    C -->|"no"| E3["403 Forbidden, with the broken rule"]
    C -->|"yes"| D["Saved in etcd"]
```

**In words:** first the API server wants to know who you are. Then it checks if you may do this action. Then it looks at the object itself. Only after that, the object is saved.

The two error numbers tell you which gate stopped you:

* **`401 Unauthorized`** — gate 1. "I do not know you." The certificate or token is wrong or too old.
* **`403 Forbidden`** — gate 2 or 3. "I know you, but no." Read the text after it. If it says `cannot list resource`, a right is missing (gate 2). If it says `violates PodSecurity`, your object breaks a rule (gate 3).

The name "Unauthorized" for 401 is confusing, because it is really about *authentication*. It comes from the history of the web.

### 3.4 Gate 1: who are you?

**People.** Here is something strange: Kubernetes has no object "User". It has no list of people. It trusts a proof from outside:

* A **client certificate**. This is a file that the cluster has signed. The name in it is the user name. It is like a printed ID card: easy to make, and hard to cancel. Kubernetes has **no list of cancelled certificates**. A stolen one works until it expires.
* A **login service** of the company (the technical name is OIDC, OpenID Connect). You log in as with your mail. If somebody leaves the company, you close one account. This is the better way for a team.

A robot outside the cluster, such as a pipeline, also needs a proof of its own. Do not lend it the login of a person.

**Programs.** A program in a Pod uses a **ServiceAccount**. This one *is* a real object, and it lives in a namespace. Its full name is `system:serviceaccount:NAMESPACE:NAME`.

The proof of a ServiceAccount is a **token**. Before v1.24, Kubernetes created a token that never expired for each ServiceAccount, and stored it as a Secret. That was dangerous. Today, the kubelet asks for a short-lived token and puts it into the Pod as a file (since **v1.22**). It is renewed regularly, and it becomes invalid when the Pod is deleted. The permanent Secret is not created any more (since **v1.24**).

Every Pod gets such a token, even if it never talks to Kubernetes. A web shop does not need it. So switch it off with `automountServiceAccountToken: false`. What is not there cannot be stolen.

> **A true story from Paloma.** The login service signs its own tokens for customers. By mistake, test and production used the same signing key. So a token from the test system also opened doors in production. Remember: **every environment needs its own keys.**

### 3.5 Gate 2: what may you do?

The rules are called **RBAC**. Two principles:

* **Everything is forbidden**, until a rule allows it.
* **There is no "deny" rule.** You can only add rights. To take a right away, remove the rule that gives it.

There are four objects. Think in two questions. *What* is allowed? That is a role. *Who* gets it? That is a binding.

| | In one namespace | In the whole cluster |
| :--- | :--- | :--- |
| **What** is allowed | `Role` | `ClusterRole` |
| **Who** gets it | `RoleBinding` | `ClusterRoleBinding` |

A role contains rules. Each rule is like a sentence: *"You may **get** and **list** (verbs) the **pods** (resources) of the **core group** (apiGroups)."*

* **Verbs**: `get`, `list`, `watch` only read. `create`, `update`, `patch`, `delete` change something.
* **Resources**: plural and in small letters, such as `pods` or `secrets`. Some have sub-parts: `pods/log`, `pods/exec`, `pods/portforward`. **A right for `pods` does not include them.** You can read the list of Pods, but not their logs.
* **apiGroups**: the family of the resource. `""` (empty) is the core group with Pods, Services and Secrets. Deployments belong to `"apps"`. The command `kubectl api-resources` shows the group of each one.

**A very useful combination.** A `RoleBinding` may point to a `ClusterRole`. Then the list of rights comes from the ClusterRole, but it is valid **only in the namespace of the binding**. Kubernetes brings some ready lists with it: `view` (read, but no Secrets), `edit`, `admin` and `cluster-admin` (everything). So "Noor may read everything in `mart-app`" is one RoleBinding to `view`.

**Things without a namespace.** Nodes, PersistentVolumes and namespaces themselves belong to the whole cluster. A RoleBinding can never open them. You need a `ClusterRoleBinding`.

**Avoid the star.** In a rule, `"*"` means "everything". It also covers resources that do not exist yet, such as the ones of the next operator that you install. Write down the names instead. Be extra careful with `secrets`: a person who may read them may use every password in them.

**Three verbs that you should never give away lightly**: `escalate`, `bind` and `impersonate`. With them, a person can give themselves more rights, or act as somebody else.

A binding cannot be pointed to another role later. Delete it and create a new one.

👉 **Now try 6.5.**

### 3.6 Gate 3: what may a container do?

You may create Pods. Fine. But may you create *this* Pod, which runs as root and reads the disk of the node?

A container is a normal process on the node (Lesson 0003). It shares the kernel with everybody else. So we limit it. The place for this is the `securityContext` in the Pod:

| Setting | In plain words |
| :--- | :--- |
| `runAsNonRoot: true` | Refuse to start as root |
| `allowPrivilegeEscalation: false` | Programs such as `sudo` cannot give more rights |
| `capabilities.drop: ["ALL"]` | Root's power is cut into about 40 pieces, called *capabilities*. Take all of them away |
| `seccompProfile.type: RuntimeDefault` | Dangerous questions to the kernel are blocked |
| `readOnlyRootFilesystem: true` | Nobody can change the files of the image. For temporary files, add an `emptyDir` |

Can we trust every team to write this? No, people forget. So Kubernetes has a guard, **Pod Security Admission** (PSA). It knows three levels, the **Pod Security Standards** (PSS):

| Level | Meaning | For |
| :--- | :--- | :--- |
| `privileged` | Everything is allowed | System Pods in `kube-system` |
| `baseline` | The known ways to break out of a container are blocked | A first step for normal apps |
| `restricted` | Also: not root, no extra rights, no capabilities, seccomp on | The goal for your apps |

You choose the level with a label on the **namespace**. There are three modes, and you can use all of them at the same time:

* `warn`: it is allowed, but the person gets a warning.
* `audit`: it is allowed, but it is written into the audit log.
* `enforce`: it is **refused**.

**A trap that costs people hours.** `enforce` checks only **Pods**. A Deployment is not a Pod. So the API server accepts your Deployment. Then the ReplicaSet tries to create the Pods, and is refused. You see `0/3`, and *no Pod at all*: no error, no `Pending`, nothing. The message is in the events of the **ReplicaSet**.

Pods that already run are not stopped. The rule is checked only when a Pod is created.

👉 **Now try 6.6 and 6.7.**

### 3.7 Where do your secrets sleep?

Secrets are stored in etcd, the database of the cluster. **By default, they are not encrypted there.** Whoever has a copy of the database can read all passwords. The same is true for a backup file.

You can change this on the control plane with a file called `EncryptionConfiguration`. It contains a list of methods, called *providers*. Three rules:

1. The **first** provider in the list encrypts everything **new**.
2. For **reading**, all providers in the list are tried. The provider `identity` means "not encrypted". It stands **last**, so that old entries can still be read. If it stands first by mistake, new Secrets are not encrypted, and there is no error message.
3. Existing Secrets stay as they are until somebody writes them again. And **every** control plane node needs the same file and the same key.

⚠️ If you lose the key, all Secrets are lost. Save it in another place than the backup of etcd.

**And in Git?** Lesson 0014 will bring all your files into Git. A Secret in Base64 does not belong there. Teams use an extra tool:

| Tool | Idea |
| :--- | :--- |
| **External Secrets Operator** | The passwords live in a central safe, such as Vault. The tool copies them into the cluster |
| **Sealed Secrets** | You encrypt the Secret on your laptop. Only the cluster can open it. The locked version may go into Git |
| **Secrets Store CSI Driver** | The Pod gets the value directly from the safe as a file. By default, no Secret object is created |

**Good habits, learned the hard way:**

* **Never print your whole configuration into the log.** Services at Paloma did this at every start, with the password of the database. Everybody who may read logs could read it.
* **Do not use one password for several things.** Then you can never change it without breaking something else.
* **Do not type passwords into commands or chats.** The shell remembers your commands in a history file.

### 🔎 Going deeper (optional, skip on first read): certificates of the cluster

`kubeadm` (the tool that builds a cluster, Lesson 0015) creates a small office for certificates in `/etc/kubernetes/pki/`. The technical name is **PKI**, Public Key Infrastructure.

| File | Purpose |
| :--- | :--- |
| `ca.crt`, `ca.key` | The **CA** (Certificate Authority) of the cluster, valid for ten years. It signs the certificate of the API server, and the client certificates in `admin.conf`, `super-admin.conf`, `controller-manager.conf` and `scheduler.conf` |
| `front-proxy-ca.crt` | A separate CA for extension APIs, such as the Metrics Server |
| `etcd/ca.crt` | A separate CA for the traffic of etcd |
| `sa.key`, `sa.pub` | A pair of keys, not a certificate. It signs and checks the tokens of ServiceAccounts |

* The normal certificates are valid for **one year**. They are renewed during an upgrade, or by hand.
* In a client certificate, the field **`CN`** (Common Name) becomes the **user name**. The field **`O`** (Organization) becomes the **group**. `CN=noor` means user `noor`.
* The group **`system:masters`** goes around RBAC completely. No rule can stop it. Before v1.29, the file `admin.conf` belonged to this group. A stolen copy was a disaster until it expired. Since **v1.29**, `kubeadm` puts `admin.conf` into the group `kubeadm:cluster-admins`. Its rights come from a normal ClusterRoleBinding, so you can remove them. Only `super-admin.conf` still has `system:masters`. Keep it in a safe, and use it for emergencies.
* The token of a Pod is a **JWT** (JSON Web Token). The kubelet gets it from the **TokenRequest API**. It is bound to the name and the UID of the Pod. It contains an issuer (`iss`) and an audience (`aud`). Default `kubeadm` clusters all use the same two texts. So the only thing that separates your clusters is the key in `sa.key`. Never copy it from one cluster to another.
* Old versions had a second, open port of the API server without any login. It has been removed. Today everything goes over HTTPS.
* The kubelet renews the token file after a part of its life, often about once an hour. A program must read the file again. For old programs that do not, the API server accepts the token longer, up to one year (`--service-account-extend-token-expiration`, on by default).

### 🔎 Going deeper (optional, skip on first read): more about gates 2 and 3

**Authorizers.** Production clusters use `--authorization-mode=Node,RBAC`. The **Node** authorizer is for kubelets. A kubelet may read only the Secrets of Pods on its own node. The admission plugin **NodeRestriction** also stops a stolen node from changing the labels of other nodes.

**Who has which rights?** With `kubectl auth can-i --list` you see your own rights. For a whole cluster, small extra tools draw a map or a table of all roles, for example `rback` or `rakkess`. Look at this map from time to time, and remove what nobody needs. Give rights for a short repair only for this time.

**Not only objects.** A ClusterRole can also allow addresses that are not objects, such as `/healthz`.

**Give rights to groups, not to single people.** Bind the group `shop-team` once. When somebody joins or leaves, you change the group in the login service, and no file in the cluster. Some companies go further: nobody is in the group of the admins all day. You ask for it, and you are in it for one hour.

**Begin early.** Rights are easy to set up on an empty cluster. After a year, nobody knows any more which program needs what.

**Verbs and HTTP.** Behind each verb is a normal HTTP request: `create` is a `POST`, `get` and `list` are a `GET`, `update` is a `PUT`, `patch` is a `PATCH`, and `delete` is a `DELETE`.

**The built-in roles repair themselves.** At each start, the API server puts missing rights back into roles such as `view` or `cluster-admin`. So do not change them. Make your own role. (The annotation `rbac.authorization.kubernetes.io/autoupdate: "false"` on a role switches this off.)

**Roles that are put together.** A ClusterRole can have an `aggregationRule`. It collects the rules of all ClusterRoles with a certain label. This is how a new operator can add its own objects to `view` and `edit`: it brings a small role with the label `rbac.authorization.k8s.io/aggregate-to-view: "true"`.

**Requests without a name.** A caller who shows no proof belongs to the group `system:unauthenticated`. By default, this group may see almost nothing: the version and the health of the API server. If strangers can reach your API server, you can switch such calls off with `--anonymous-auth=false`. First check that your health checks do not need them.

**Rights in Git.** Keep roles and bindings as files, like everything else. `kubectl auth reconcile -f rights.yaml` is made for them. It adds what is missing, and it can also exchange a binding that points to another role.

**The order in admission:**

1. **Mutating**: missing values are filled in, or a helper container is added.
2. **Schema check**: are all fields known and correct?
3. **Validating**: several guards say yes or no. One "no" is enough.

**Who are the guards?**

* **Pod Security Admission**, built in.
* **ValidatingAdmissionPolicy**, built in, stable since v1.30. You write your own rule in a small language called **CEL** (Common Expression Language). No extra server is needed. Section 7.4 has an example.
* **Webhooks**: the API server asks another program. Two well-known extra tools are **Kyverno** (rules in YAML, can also check signatures of images and change objects) and **OPA Gatekeeper** (rules in a language called Rego, stored in objects named `ConstraintTemplate` and `Constraint`).

**History:** Before PSA, there was **PodSecurityPolicy** (PSP). It was hard to use, and it was removed in **v1.25**. If a book or a blog tells you to create a PSP, it is too old.

### 🔎 Going deeper (optional, skip on first read): the kernel and the levels

**What `baseline` blocks:** `privileged: true`; the network, process list or shared memory of the host (`hostNetwork`, `hostPID`, `hostIPC`); `hostPath` volumes; `hostPort`; dangerous capabilities; unsafe kernel settings (*sysctls*). Since v1.34, probes that name another `host` are blocked too.

**What `restricted` adds:** the first four rows of the table in 3.6, and only safe types of volumes: `configMap`, `secret`, `emptyDir`, `persistentVolumeClaim`, `projected`, `downwardAPI`, `csi` and `ephemeral`. After dropping all capabilities, you may add back only `NET_BIND_SERVICE` (it allows ports below 1024). `readOnlyRootFilesystem` is *not* required, but it is a very good idea.

**Why the host settings are dangerous:**

| Setting | What an attacker gets |
| :--- | :--- |
| `privileged: true` | Nearly everything on the node: devices and kernel |
| `hostNetwork: true` | Can listen to the traffic of the node |
| `hostPID: true` | Sees and stops processes of the node |
| `hostPath: /etc/kubernetes/pki` | The keys of the cluster |
| `hostPath` to the socket of the container runtime, such as `/var/run/docker.sock` | Can start any container, also a privileged one |

**seccomp** (Secure Computing Mode) filters *system calls*. These are the questions that a program asks the kernel. Linux knows several hundred of them, and a normal app needs only a small part. The normal profile blocks several dozen that a web app never needs, such as `reboot` or `kexec_load` (start another kernel).

**AppArmor** (Ubuntu, Debian) and **SELinux** (Red Hat family) are **Linux Security Modules**. They limit which files and sockets a process may touch, even if it is root. The field `appArmorProfile` exists since **v1.30**, and AppArmor support is stable since **v1.31**. Older versions used an annotation. For SELinux, the field is `seLinuxOptions`.

### 🔎 Going deeper (optional, skip on first read): choose a method for encryption

| Provider | Where is the key? | Remarks |
| :--- | :--- | :--- |
| `identity` | No key | Not encrypted. This is the default. Last in the list during a change |
| `aescbc` | File on the control plane | Not recommended any more: there is a known weakness |
| `aesgcm` | File on the control plane | Fast, but the key must be changed after 200,000 writes |
| `secretbox` | File on the control plane | A strong choice if you have no external key service |
| `kms` v2 | External service, such as a cloud KMS or Vault | The strongest: the main key never lies next to etcd. Stable since **v1.29** |

Inside etcd, an encrypted entry begins with a text such as `k8s:enc:secretbox:v1:key1:`.

### 🔎 Going deeper (optional, skip on first read): the image, the diary and the watchman

These tools are around Kubernetes, and not part of it.

* **Small images.** A shell, `curl` and a package manager are useful for you, and also for an attacker. Images such as *distroless* or `scratch` contain only the app (Lesson 0003).
* **Scan.** **Trivy** or **Grype** search an image for known holes. Do this in the pipeline (Lesson 0013).
* **Sign.** **Cosign** puts a signature on an image. A policy in the cluster, for example with Kyverno, then refuses images without it.
* **Audit log.** The API server can write down who did what (`--audit-policy-file`, `--audit-log-path`). Send this diary to another system. Otherwise an attacker can delete it. Big companies collect such logs in a **SIEM** (Security Information and Event Management).
* **Watchman.** **Falco** watches system calls while the containers run. It reports, for example, a shell that suddenly starts in a web container. It uses **eBPF**, small safe programs inside the kernel.
* **Checklist.** **kube-bench** compares your nodes with the well-known list of the **CIS** (Center for Internet Security).

### 🔎 Going deeper (optional, skip on first read): six questions of an attacker (STRIDE)

**STRIDE** is a checklist with six letters. For each part of your system, ask: could this happen here?

| Letter | Threat | What could go wrong? | What helps? |
| :---: | :--- | :--- | :--- |
| **S** | **Spoofing**: a false identity | Somebody acts as a user, a Pod or a node | Certificates, login with a second factor, short tokens, `NodeRestriction` |
| **T** | **Tampering**: secret changes | A changed image, changed data in etcd, changed files in a Pod | Signed images, no open port `2379` of etcd, `readOnlyRootFilesystem` |
| **R** | **Repudiation**: "It was not me!" | Somebody deletes a volume and denies it | One account per person, audit log in another system |
| **I** | **Information disclosure**: data gets out | Secrets from a backup or a log. A Pod asks the metadata service of the cloud (`169.254.169.254`) for passwords | Encryption at rest, tight rights on `secrets` and `pods/log`, NetworkPolicy, encrypted traffic between nodes |
| **D** | **Denial of service**: nothing works | One Pod eats all the memory. Too many requests for the API server | Requests, limits and quotas (Lesson 0012), and *API Priority and Fairness*, the queue system of the API server |
| **E** | **Elevation of privilege**: small rights become big rights | A privileged Pod breaks out. A user with `bind` makes themselves an administrator | Level `restricted`, seccomp, no `escalate`, `bind` or `impersonate` |

**How do you use such a list?** This work is called **threat modeling**. You do it *before* you build, and again after each big change. Draw the parts of the system, and ask three questions for each part:

1. What could go wrong here?
2. How big would the damage be?
3. What do we do against it?

Each letter is the opposite of something good. In the same order: proof of identity, unchanged data, a trace of each action, secrecy, being reachable, and limited rights.

**Three details for the table:**

* *A false node.* If a stranger can join a machine to your cluster, Kubernetes may send Pods with secrets to it. So join tokens must be short-lived.
* *A diary that nobody can change.* Some storage systems can lock a file after the first writing. The technical name is **WORM**, "write once, read many". Audit logs belong there.
* *The metadata service.* Most Pods never need `169.254.169.254`. A NetworkPolicy for outgoing traffic can close this way.

### 🔎 Going deeper (optional, skip on first read): from the first line of code to the running program

Attackers do not only knock at your front door. They also poison what you *bring in*: a library, a base image, a build server. All of this together is called the **software supply chain**. Think of a restaurant: the kitchen may be clean, but who checked the vegetables?

```
Code ──> Build ──> Scan ──> Sign ──> Registry ──> Check the signature ──> Run ──> Watch
```

**In words:** each step hands its result to the next one, and each step has its own check.

1. **Build on few, approved base images.** One team keeps two or three small images up to date. All others build on them. Then a hole is repaired once, and not in fifty places. Some companies also sell or publish hardened images with very few known holes.
2. **Scan** in the pipeline, and again later. An image that was clean in May can have known holes in June, without any change.
3. **Sign.** The pipeline signs the digest of the image with a private key. The signature lies next to the image in the registry. Cosign belongs to a project named **Sigstore**.
4. **Check at the door.** A guard in the cluster has the public key. An image without a valid signature is refused at gate 3, also for an administrator.
5. **Watch.** Some holes are unknown to everybody until the first attack. This is called a **zero-day**. No scan finds it. Then only strange behaviour gives it away, and a watchman such as Falco is your last line.

A signature proves *who* built the image, and that nobody changed it. It does not prove that the program is free of mistakes.

**How thick should the wall around a Pod be?** All containers of a node share one kernel. For your own apps, the settings in 3.6 are a good wall. If strangers may run *their* code in your cluster, this is not enough. Then use a runtime with a second wall, such as gVisor or Kata Containers. You choose it with a `RuntimeClass` (Lesson 0006).

---

## 4. Decision Tree

```text
I have a value for my app
|
+-- Is it confidential?
     |
     +-- No  --> ConfigMap
     |            +-- Must it change without a restart? --> mount it as a folder, no subPath
     |            +-- Is it read only at the start?     --> env or envFrom
     |
     +-- Yes --> Secret
                  +-- Your files are in Git?     --> Sealed Secrets, or External Secrets
                  +-- You have a central safe?   --> External Secrets, or the CSI driver
                  +-- In every case              --> tight rights, and encryption at rest

Somebody needs access to the cluster
|
+-- A program in a Pod
|     +-- Does it talk to the Kubernetes API?
|           +-- No  --> automountServiceAccountToken: false
|           +-- Yes --> its own ServiceAccount + Role + RoleBinding
|
+-- A person
      +-- For one namespace             --> RoleBinding (often to the ClusterRole "view")
      +-- For nodes and other cluster things --> ClusterRole + ClusterRoleBinding
      +-- Only for emergencies          --> admin.conf, in a safe place

I want to forbid dangerous Pods
|
+-- Root, host access, capabilities     --> Pod Security labels on the namespace
+-- My own simple rule (v1.30 or newer) --> ValidatingAdmissionPolicy
+-- Signed images, or changing objects  --> Kyverno or OPA Gatekeeper
```

**In words:** first decide what kind of question you have: a value, a person or program, or a dangerous Pod. In each part, begin with what Kubernetes already has. Add an extra tool only when the built-in one is not enough. Each extra tool needs care and updates.

---

## 5. Tradeoffs

### How should a value enter the Pod?

| Way | You win | You pay |
| :--- | :--- | :--- |
| `env`, `envFrom` | Very easy, every language can read it | A restart after each change. Values can appear in crash reports |
| Folder | New values without a restart. Whole files are possible | The app must notice the change |
| `subPath` | One file in an existing folder | A restart after each change |
| `immutable: true` | No accidents, less work for the API server | Every change needs a new name |

### How should people log in?

| Way | Can you stop it early? | Effort | Good for |
| :--- | :--- | :--- | :--- |
| Client certificate | No, it works until it expires. You can only remove its rights | Small | An emergency account |
| ServiceAccount token | Yes, delete the Pod or the account | Small | Programs and pipelines |
| Company login (OIDC) | Yes, close the account | Bigger | All people |

### Who should check the Pods?

| Tool | Built in? | Can change objects? | Checks signatures? | Cost |
| :--- | :--- | :--- | :--- | :--- |
| Pod Security Admission | Yes | No | No | Only labels |
| ValidatingAdmissionPolicy | Yes, since v1.30 | No | No | You write rules in CEL |
| Kyverno | Extra tool | Yes | Yes | More Pods to care for |
| OPA Gatekeeper | Extra tool | Partly | With another tool | More Pods, and a new language |

⚠️ A webhook tool sits in the way of every request. If it is down, and it is set to "refuse when in doubt", nobody can create Pods any more. Lesson 0005 has a story about this.

---

## 6. Commands and Hands-On

Parts 6.1 to 6.8 are practice in your own `kind` cluster. Everything happens in a namespace called `sec-lab`. On Windows, use the WSL terminal.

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

**What you should see:** `kind-shop`. If not, run `kubectl config use-context kind-shop`. (Another cluster name? Then it is `kind-YOURNAME`.)

**Step 3.** Bring the image into the cluster. If it does not exist, build it again (Lesson 0003, Section 6.3).

```bash
kind load docker-image shop-api:1.0 --name shop
```

**Step 4.** Create a namespace. If it says `AlreadyExists`, go on.

```bash
kubectl create namespace sec-lab
```

**Step 5.** Make it the normal place for your commands.

```bash
kubectl config set-context --current --namespace=sec-lab
```

**Step 6.** Make a folder for the files.

```bash
mkdir -p ~/devops-lab/0011
```

```bash
cd ~/devops-lab/0011
```

### 6.2 One setting, two ways into the Pod

**Step 1.** Write the settings.

```bash
nano config.yaml
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: shop-config
data:
  GREETING: "Hello from the ConfigMap"
```

Under `data`, each line is a name and a value.

**Step 2.** Write the app. It gets the greeting in both ways, so that we can compare them.

```bash
nano app.yaml
```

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
          image: shop-api:1.0
          envFrom:
            - configMapRef:
                name: shop-config
          volumeMounts:
            - name: settings
              mountPath: /etc/shop
      volumes:
        - name: settings
          configMap:
            name: shop-config
```

* `envFrom` — take every key of `shop-config` as an environment variable.
* `volumes` — a volume with the name `settings`. Its content comes from the ConfigMap.
* `volumeMounts` — show this volume in the container, in the folder `/etc/shop`.

**Step 3.** Send both. The ConfigMap goes first.

```bash
kubectl apply -f config.yaml
```

```bash
kubectl apply -f app.yaml
```

**Step 4.** Wait until the Pod is ready.

```bash
kubectl rollout status deployment/shop-api
```

**What you should see:** `successfully rolled out`. If it hangs, press Ctrl + C and look with `kubectl get pods`. `CreateContainerConfigError` means that the ConfigMap is missing or has another name. `ErrImageNeverPull` or `ImagePullBackOff` means that step 3 of 6.1 is missing.

**Step 5.** Look at the variable inside the container.

```bash
kubectl exec deployment/shop-api -- printenv GREETING
```

`exec` runs a command in the container. Everything after `--` belongs to this command.

**What you should see:** `Hello from the ConfigMap`

**Step 6.** Look at the file.

```bash
kubectl exec deployment/shop-api -- cat /etc/shop/GREETING
```

**What you should see:** the same text. The key became the name of a file.

### 6.3 Change the setting, and be surprised

**Step 1.** In `config.yaml`, change the text to `"Hello again"`.

**Step 2.** Send it.

```bash
kubectl apply -f config.yaml
```

**Step 3.** Read the file again. Wait a minute first, because the kubelet does not refresh it at once.

```bash
kubectl exec deployment/shop-api -- cat /etc/shop/GREETING
```

**What you should see:** `Hello again`. If you still see the old text, you were too fast. Wait another half minute and repeat.

**Step 4.** Read the variable.

```bash
kubectl exec deployment/shop-api -- printenv GREETING
```

**What you should see:** `Hello from the ConfigMap`. The old one! The program received its variables at the start, and nobody can change them from outside.

**Step 5.** Restart the Pods in a gentle way.

```bash
kubectl rollout restart deployment/shop-api
```

```bash
kubectl rollout status deployment/shop-api
```

**Step 6.** Read the variable again, as in step 4.

**What you should see:** `Hello again`. If you still see the old text, `exec` found the old Pod, which is still saying goodbye. Look with `kubectl get pods`, wait until only one Pod is left, and repeat.

You have now seen the most common surprise with settings. Next time you will not lose an hour with it.

### 6.4 A Secret is an envelope, not a safe

**Step 1.** Create a Secret with a practice password.

```bash
kubectl create secret generic shop-db --from-literal=password=practice-only
```

`generic` means "any names and values". `--from-literal` takes the value from the command line. That is fine for practice. For a real password, use `--from-file`, because your shell remembers what you type.

**Step 2.** Look at it in the careful way.

```bash
kubectl describe secret shop-db
```

**What you should see:** `password:  13 bytes`. Only the length, not the value. Use this command when somebody looks over your shoulder.

**Step 3.** Look at the whole object.

```bash
kubectl get secret shop-db -o yaml
```

**What you should see:** a line `password: cHJhY3RpY2Utb25seQ==`

**Step 4.** Turn it back.

```bash
echo cHJhY3RpY2Utb25seQ== | base64 -d
```

**What you should see:** `practice-only`. That was the whole protection. So the question is always: *who may read this object?* That is the next part.

### 6.5 A robot with small rights

Imagine a program that shows a list of Pods on a screen in the office. It needs exactly one right: to read Pods.

**Step 1.** Create an identity for it.

```bash
kubectl create serviceaccount screen
```

**Step 2.** May it read Pods? Ask before you try.

```bash
kubectl auth can-i list pods --as=system:serviceaccount:sec-lab:screen
```

`--as` means "pretend that I am …". It is allowed for you, because you are the administrator of this cluster. Nothing is changed.

**What you should see:** `no`. Everything is forbidden at first.

**Step 3.** Do it for real, to see the error once.

```bash
kubectl get pods --as=system:serviceaccount:sec-lab:screen
```

**What you should see:**

```text
Error from server (Forbidden): pods is forbidden: User "system:serviceaccount:sec-lab:screen" cannot list resource "pods" in API group "" in the namespace "sec-lab"
```

Read it slowly. It names everything that you need for the solution: **who**, which **verb**, which **resource**, which **group** and which **namespace**.

**Step 4.** Write the rights.

```bash
nano rbac.yaml
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: screen-reads-pods
subjects:
  - kind: ServiceAccount
    name: screen
    namespace: sec-lab
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
```

The first object says **what**. The second says **who** (`subjects`) gets **which list** (`roleRef`).

**Step 5.** Send it.

```bash
kubectl apply -f rbac.yaml
```

**Step 6.** Repeat step 3. **What you should see:** the list of Pods. The right works at once. No restart is needed.

**Step 7.** Now check the borders. A good test also asks for things that must *not* work.

```bash
kubectl auth can-i delete pods --as=system:serviceaccount:sec-lab:screen
```

```bash
kubectl auth can-i get secrets --as=system:serviceaccount:sec-lab:screen
```

```bash
kubectl auth can-i get pods --subresource=log --as=system:serviceaccount:sec-lab:screen
```

```bash
kubectl auth can-i list pods --namespace=default --as=system:serviceaccount:sec-lab:screen
```

**What you should see:** `no`, four times. It cannot delete, cannot read Secrets, cannot read logs (`pods/log` is a separate right), and has no rights in another namespace.

**Step 8.** See the whole list of its rights.

```bash
kubectl auth can-i --list --as=system:serviceaccount:sec-lab:screen
```

**What you should see:** a table. One line is `pods` with `[get list watch]`. The other lines are small basic rights that every known account has.

### 6.6 Switch on the guard, in two steps

**Step 1.** First ask what *would* happen. `--dry-run=server` sends the question to the API server, but nothing is saved.

```bash
kubectl label namespace sec-lab pod-security.kubernetes.io/enforce=restricted --dry-run=server
```

**What you should see**, similar to this:

```text
Warning: existing pods in namespace "sec-lab" violate the new PodSecurity enforce level "restricted:latest"
Warning: shop-api-7c9d5b7f4-abcde: allowPrivilegeEscalation != false, unrestricted capabilities, runAsNonRoot != true, seccompProfile
namespace/sec-lab labeled (server dry run)
```

The second line is a to-do list for our app. In real life, you stop here, repair the app first, and switch on `enforce` at the end. We now do it in the wrong order on purpose, because you should see the trap once.

**Step 2.** Switch it on.

```bash
kubectl label namespace sec-lab pod-security.kubernetes.io/enforce=restricted
```

**Step 3.** Is the old Pod still alive?

```bash
kubectl get pods
```

**What you should see:** yes, `Running`. The guard checks only at the door. Who is already inside, may stay.

**Step 4.** Now somebody makes a release.

```bash
kubectl rollout restart deployment/shop-api
```

**Step 5.** Look at the Pods and the ReplicaSets.

```bash
kubectl get replicasets,pods
```

**What you should see:** the old Pod still runs. The newest ReplicaSet wants 1 Pod (`DESIRED 1`) and has none (`CURRENT 0`). There is no broken Pod to look at. Many people get stuck here.

**Step 6.** Ask the newest ReplicaSet. Use its name from your own list.

```bash
kubectl describe replicaset shop-api-REPLACE-WITH-YOUR-NAME
```

**What you should see**, near the end:

```text
Warning  FailedCreate  Error creating: pods "shop-api-..." is forbidden: violates PodSecurity "restricted:latest": allowPrivilegeEscalation != false ...
```

Remember this path: **no Pods at all → describe the ReplicaSet.**

### 6.7 Repair the app

**Step 1.** Open `app.yaml`. Add the lines that are marked with `# new`. Keep the spaces exactly. You do not have to type the comments.

```yaml
    spec:
      automountServiceAccountToken: false        # new
      securityContext:                           # new: for the whole Pod
        runAsNonRoot: true                       # new
        seccompProfile:                          # new
          type: RuntimeDefault                   # new
      containers:
        - name: shop-api
          image: shop-api:1.0
          securityContext:                       # new: for this container
            allowPrivilegeEscalation: false      # new
            readOnlyRootFilesystem: true         # new
            capabilities:                        # new
              drop: ["ALL"]                      # new
          envFrom:
            - configMapRef:
                name: shop-config
          volumeMounts:
            - name: settings
              mountPath: /etc/shop
            - name: tmp                          # new
              mountPath: /tmp                    # new
      volumes:
        - name: settings
          configMap:
            name: shop-config
        - name: tmp                              # new: a place for temporary files
          emptyDir: {}                           # new
```

There are two places with the name `securityContext`. One is for the Pod, one is for the container. Some settings exist only in one of them.

**Step 2.** Send it.

```bash
kubectl apply -f app.yaml
```

**Step 3.** Wait.

```bash
kubectl rollout status deployment/shop-api
```

**What you should see:** `successfully rolled out`. If it hangs, describe the newest ReplicaSet again. The message names the line that is still missing.

Wait until `kubectl get pods` shows only one Pod. The old one may need half a minute to stop. If you are too fast, the next steps look into the old Pod, and nothing seems to have changed.

**Step 4.** Who are you in there?

```bash
kubectl exec deployment/shop-api -- id
```

**What you should see:** `uid=10001(shop)`. Not root. This works because our image has `USER 10001` (Lesson 0003).

**Step 5.** Play the attacker, and try to write into the program folder.

```bash
kubectl exec deployment/shop-api -- touch /app/evil
```

**What you should see:** `Read-only file system`

**Step 6.** Look for the token.

```bash
kubectl exec deployment/shop-api -- ls /var/run/secrets/kubernetes.io/serviceaccount
```

**What you should see:** `No such file or directory`. Nothing to steal.

Your app does the same work as before. But an attacker who breaks in now stands in an empty room without tools.

### 6.8 Clean up (at the very end)

Do the exercises in Sections 10 and 12 first. They use this lab.

This deletes the practice namespace with everything in it. Check with `kubectl config current-context` that you are still in `kind-shop`.

```bash
kubectl delete namespace sec-lab
```

Then set the normal namespace back.

```bash
kubectl config set-context --current --namespace=default
```

### 6.9 Read along: the same questions at a company

📖 *You can skip 6.9 to 6.11 on the first read.* At Paloma, each cluster has its own access file. `KUBECONFIG=~/.kube/config2` in front of a command means "use this file, for this command". `config2` is production, and `config3` is the test cluster `mart-lab`. All commands in this table only read.

| Question | Command | How to read the answer |
| :--- | :--- | :--- |
| Who am I? | `KUBECONFIG=~/.kube/config2 kubectl auth whoami` | User name and groups. If you see `system:masters`, this file cannot be limited by any rule. Treat it like the root password |
| Who has rights in the whole cluster? | `KUBECONFIG=~/.kube/config2 kubectl get clusterrolebindings -o wide` | The columns `USERS`, `GROUPS` and `SERVICEACCOUNTS` show who gets the role |
| Who has rights in one namespace? | `KUBECONFIG=~/.kube/config2 kubectl get rolebindings -n mart-app -o wide` | The same columns |
| What is in the role `view`? | `KUBECONFIG=~/.kube/config2 kubectl describe clusterrole view` | A list of resources and verbs. `secrets` is missing on purpose |
| How strict is each namespace? | `KUBECONFIG=~/.kube/config2 kubectl get namespaces -L pod-security.kubernetes.io/enforce,pod-security.kubernetes.io/warn` | `-L` adds a column for a label. An empty column means `privileged`, if nobody changed the default |
| Which settings exist? | `KUBECONFIG=~/.kube/config2 kubectl get configmaps -n mart-app` | Names and number of keys |
| Which Secrets exist? | `KUBECONFIG=~/.kube/config2 kubectl get secrets -n mart-app` | Names and types, no values |
| What kind of Secret is this? | `KUBECONFIG=~/.kube/config2 kubectl describe secret gitlab-regcred -n mart-app` | `Type: kubernetes.io/dockerconfigjson` is a login for an image registry. Only the size is shown |
| May Noor list nodes? | `KUBECONFIG=~/.kube/config2 kubectl auth can-i list nodes --as=noor` | `yes` or `no`. Nothing is executed |
| May the default account read Secrets? | `KUBECONFIG=~/.kube/config2 kubectl auth can-i get secrets -n mart-app --as=system:serviceaccount:mart-app:default` | It should be `no` |
| May Noor read logs? | `KUBECONFIG=~/.kube/config2 kubectl auth can-i get pods --subresource=log -n mart-app --as=noor` | Tests `pods/log`, and not `pods` |
| What may Noor do at all? | `KUBECONFIG=~/.kube/config2 kubectl auth can-i --list -n mart-app --as=noor` | A table with resources and verbs |
| Were Pods refused by the guard? | `KUBECONFIG=~/.kube/config2 kubectl get events -n mart-app --field-selector reason=FailedCreate` | Messages with `violates PodSecurity` |
| Is the app root? | `KUBECONFIG=~/.kube/config2 kubectl exec -n mart-app deploy/mart-sales -- id` | `uid=10001` is good, `uid=0` is root |
| Does the Pod have a token? | `KUBECONFIG=~/.kube/config2 kubectl exec -n mart-app deploy/mart-sales -- ls /var/run/secrets/kubernetes.io/serviceaccount/` | `ca.crt namespace token` means yes. If the app never uses the API, switch it off |

### 6.10 Read along: let kubectl write the YAML

You do not need to remember the format of a Role. With `--dry-run=client -o yaml`, `kubectl` prints the file and sends nothing. You read it, save it in Git, and ArgoCD applies it.

| What you want | Command |
| :--- | :--- |
| A Role for database objects | `kubectl create role cnpg-reader -n mart-app --verb=get,list,watch --resource=clusters.postgresql.cnpg.io --dry-run=client -o yaml` |
| Noor may read one namespace | `kubectl create rolebinding noor-view -n mart-app --clusterrole=view --user=noor --dry-run=client -o yaml` |
| A ClusterRole for nodes | `kubectl create clusterrole node-reader --verb=get,list,watch --resource=nodes --dry-run=client -o yaml` |
| Noor may read nodes | `kubectl create clusterrolebinding noor-node-reader --clusterrole=node-reader --user=noor --dry-run=client -o yaml` |

(The first command needs a cluster that knows this database type. CNPG is an operator for Postgres, see Lesson 0015.)

**A ticket for ten minutes.** A pipeline needs access for a short time? Do not give it a certificate. Create a token that expires. You can try this in `sec-lab` with the account `screen`:

```bash
kubectl create token screen --duration=10m
```

**What you should see:** a very long text. It is not stored anywhere, and after ten minutes it is worthless. Do not paste it into a chat.

### 6.11 🔎 Going deeper (optional, read along): on the control plane node

These commands run on a control plane server, and need `sudo`. They only read.

**When do the certificates expire?**

```bash
sudo kubeadm certs check-expiration
```

```text
CERTIFICATE   EXPIRES                  RESIDUAL TIME   CERTIFICATE AUTHORITY   EXTERNALLY MANAGED
admin.conf    Mar 02, 2027 09:14 UTC   160d            ca                      no
apiserver     Mar 02, 2027 09:14 UTC   160d            ca                      no
```

`RESIDUAL TIME` is the time that is left. Below 30 days, plan the renewal: `sudo kubeadm certs renew all`, and then restart the static Pods of the control plane (Lesson 0015).

**Does this one expire within 30 days?** (2,592,000 seconds)

```bash
sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -checkend 2592000
```

**What you should see:** `Certificate will not expire`

**For which names is the certificate of the API server valid?** Save it to a file, and then read it.

```bash
openssl s_client -connect 192.0.2.215:6443 </dev/null > /tmp/apiserver-full.txt
```

```bash
openssl x509 -in /tmp/apiserver-full.txt -noout -subject -dates -ext subjectAltName
```

```text
subject=CN = kube-apiserver
notBefore=Mar  2 09:14:00 2026 GMT
notAfter=Mar  2 09:14:00 2027 GMT
X509v3 Subject Alternative Name:
    DNS:kubernetes, DNS:kubernetes.default, IP Address:10.96.0.1, IP Address:192.0.2.215
```

The last lines are the **SANs** (Subject Alternative Names). If you connect with a name or address that is not in this list, `kubectl` says `x509: certificate is valid for ..., not ...`.

**Is encryption at rest switched on?**

```bash
sudo grep -- --encryption-provider-config /etc/kubernetes/manifests/kube-apiserver.yaml
```

If nothing is printed, the Secrets in etcd are not encrypted.

**Proof from etcd itself.** This is long, because etcd wants three certificates. It prints only the first 120 characters.

> **AI command (for reading, not typing)**
>
> ```bash
> kubectl -n kube-system exec etcd-knode-01 -- etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt --key=/etc/kubernetes/pki/etcd/healthcheck-client.key get /registry/secrets/mart-app/gitlab-regcred | head -c 120
> ```
>
> Encrypted: it begins with `k8s:enc:secretbox:v1:key1:`, followed by unreadable signs. Not encrypted: you can read names and values. Then stop, and do not print more of it.

> **Advanced (optional)**
>
> `kubectl describe pod NAME` already shows the ServiceAccount of one Pod. For a table of all Pods:
>
> ```bash
> KUBECONFIG=~/.kube/config2 kubectl get pods -n mart-app -o custom-columns=POD:.metadata.name,SA:.spec.serviceAccountName
> ```
>
> **AI command (for reading, not typing).** It takes the client certificate out of an access file, and shows whose it is and when it expires:
>
> ```bash
> kubectl config view --raw --minify --kubeconfig ~/.kube/config2 -o jsonpath='{.users[0].user.client-certificate-data}' | base64 -d | openssl x509 -noout -subject -issuer -enddate
> ```

---

## 7. Config Line by Line

### 7.1 A ConfigMap, a Secret, and a Pod that uses both

📖 *This is an example to read. The names belong to Paloma. `mart-sales` is the service for orders.*

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: sales-config-v1
  namespace: mart-app
immutable: true
data:
  LOG_LEVEL: "info"
  app.yaml: |
    port: 8080
    timeoutSeconds: 10
---
apiVersion: v1
kind: Secret
metadata:
  name: sales-db-secret
  namespace: mart-app
type: Opaque
stringData:
  DB_PASSWORD: "<db-password>"
---
apiVersion: v1
kind: Pod
metadata:
  name: mart-sales-demo
  namespace: mart-app
spec:
  imagePullSecrets:
  - name: gitlab-regcred
  containers:
  - name: sales
    image: git.paloma.example:5050/mart/sales:v1.2.0
    envFrom:
    - configMapRef:
        name: sales-config-v1
    env:
    - name: DB_PASS
      valueFrom:
        secretKeyRef:
          name: sales-db-secret
          key: DB_PASSWORD
    volumeMounts:
    - name: cfg-vol
      mountPath: /etc/sales/config
      readOnly: true
  volumes:
  - name: cfg-vol
    configMap:
      name: sales-config-v1
```

| Line | In plain words |
| :--- | :--- |
| `immutable: true` | Nobody can change this ConfigMap any more. For a change, create `sales-config-v2` and use the new name in the Pod |
| `LOG_LEVEL: "info"` | A single value |
| `app.yaml: \|` | A whole file as one value. The sign `\|` means "the following lines belong together" |
| `type: Opaque` | A Secret without a special form |
| `stringData` | You write normal text, and the API server turns it into Base64. ⚠️ Do not save a real password like this in Git |
| `imagePullSecrets` | The login for the private image registry |
| `envFrom` | All keys of the ConfigMap become variables |
| `env` with `secretKeyRef` | One key of the Secret becomes the variable `DB_PASS` |
| `volumeMounts` and `volumes` | The ConfigMap also appears as files in `/etc/sales/config` |
| `readOnly: true` | The app cannot write into this folder |

There is a small trap in this example. `app.yaml` is not a good name for an environment variable, because of the dot. Some versions of Kubernetes skip such a key with a warning, and newer ones may accept it. It is cleaner to use two ConfigMaps: one for variables, one for files.

### 7.2 A ServiceAccount, a Role and a RoleBinding

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ci-deployer
  namespace: mart-app
automountServiceAccountToken: false
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: cnpg-reader
  namespace: mart-app
rules:
- apiGroups: ["postgresql.cnpg.io"]
  resources: ["clusters", "backups", "scheduledbackups"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["secrets"]
  resourceNames: ["store-pg-app"]
  verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: noor-cnpg-reader
  namespace: mart-app
subjects:
- kind: User
  name: noor
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: cnpg-reader
  apiGroup: rbac.authorization.k8s.io
```

| Line | In plain words |
| :--- | :--- |
| `automountServiceAccountToken: false` | Pods with this account get no token, unless the Pod itself asks for one |
| `apiGroups: ["postgresql.cnpg.io"]` | A group that does not come from Kubernetes, but from an operator |
| first rule | Read three kinds of database objects |
| `apiGroups: [""]` | The core group. The two quotes with nothing between them are correct |
| `resourceNames: ["store-pg-app"]` | Only this one Secret, and not all of them |
| `subjects` | Who gets the rights. `kind: User` is a name from a certificate or a login service |
| `roleRef` | Which list. It cannot be changed later |

**About `resourceNames`:** it works well with `get`, `update`, `patch` and `delete`. It cannot limit `create`, because the name is not known yet. With `list`, people can only ask for exactly this name. So do not add `list` to such a rule.

### 7.3 A strict Pod, and the labels of its namespace

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: mart-app
  labels:
    pod-security.kubernetes.io/enforce: baseline
    pod-security.kubernetes.io/enforce-version: v1.30
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/warn-version: v1.30
    pod-security.kubernetes.io/audit: restricted
---
apiVersion: v1
kind: Pod
metadata:
  name: hardened-demo
  namespace: mart-app
spec:
  serviceAccountName: ci-deployer
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
    appArmorProfile:
      type: RuntimeDefault
  containers:
  - name: app
    image: git.paloma.example:5050/mart/sales:v1.2.0
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
    volumeMounts:
    - name: tmp
      mountPath: /tmp
  volumes:
  - name: tmp
    emptyDir: {}
```

| Line | In plain words |
| :--- | :--- |
| `enforce: baseline` | The most dangerous things are refused today |
| `warn: restricted`, `audit: restricted` | For everything else, there is a warning and a note in the log. This is the plan for the next step |
| `enforce-version: v1.30` | Use the rules of this version. Without it, an upgrade of the cluster can make the rules stricter overnight |
| `runAsUser`, `runAsGroup` | The numbers of the user and the group in the container |
| `fsGroup: 10001` | Files in volumes belong to this group, so the app can write there |
| `appArmorProfile` | An additional protection on Ubuntu and Debian nodes. The node must support AppArmor. Leave it out in `kind` on macOS or Windows |
| `drop: ["ALL"]` | No special powers of root |
| `emptyDir` at `/tmp` | One place where the app may write |

### 🔎 7.4 Going deeper (optional, skip on first read): encryption, and your own rule

**The file for encryption at rest.** It is *not* sent with `kubectl apply`. It lies on the disk of every control plane node, for example in `/etc/kubernetes/enc/encryption-config.yaml`. Only root may read it (`chmod 600`). The API server gets its path with `--encryption-provider-config`. Never put it into Git.

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources:
  - secrets
  providers:
  - secretbox:
      keys:
      - name: key1
        secret: <base64-32-byte-key>
  - identity: {}
```

`secretbox` is first, so it encrypts all new entries. `identity` is last, so old entries can still be read. After switching it on, every Secret must be written once again. Only then is it encrypted.

**Your own rule with ValidatingAdmissionPolicy.** "Images may come only from our own registry":

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: require-paloma-registry
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
    - apiGroups: [""]
      apiVersions: ["v1"]
      operations: ["CREATE", "UPDATE"]
      resources: ["pods"]
  validations:
  - expression: "object.spec.containers.all(c, c.image.startsWith('git.paloma.example:5050/'))"
    message: "All container images must come from Paloma private registry git.paloma.example:5050."
```

* `matchConstraints` — for which objects the rule is used. Here: new and changed Pods.
* `expression` — the test. In words: "for all containers `c`, the image begins with our registry".
* `message` — what the person reads if it fails.
* `failurePolicy: Fail` — if the rule itself cannot be checked, refuse.

Two things are missing for real use. First, the rule looks only at normal containers. A complete rule also checks `initContainers` and `ephemeralContainers`. Second, a policy alone does nothing. It needs a **binding** that switches it on for certain namespaces:

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: require-paloma-registry-in-mart-app
spec:
  policyName: require-paloma-registry
  validationActions: ["Deny"]
  matchResources:
    namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: mart-app
```

Begin with `["Warn"]` instead of `["Deny"]`, as with Pod Security.

### 🔎 Going deeper (optional, use it like a dictionary): the fields in detail

```text
FIELD: .immutable (ConfigMap and Secret)
TYPE: Boolean
MEANING: Prevents any future updates to the data or binaryData/stringData fields of the ConfigMap or Secret.
EXPECTED VALUES: true or false. Optional; defaults to false.
EXAMPLE: immutable: true
WHY IT EXISTS: Protects production apps from accidental live edits and lowers kube-apiserver memory/watch load because kubelets stop polling immutable objects.
OPERATIONAL USE: Enable on versioned configs (e.g., sales-config-v1); create a v2 object when values change.
OUTPUT INTERPRETATION: kubectl describe shows "Immutable: true". Attempting kubectl patch returns "field is immutable".
TROUBLESHOOTING: If a rollout fails because you tried to edit an immutable ConfigMap, create a new named ConfigMap and update the Pod reference.
RELATED FIELDS: .data, .binaryData, .stringData
```

```text
FIELD: .type (Secret)
TYPE: String
MEANING: Declares the structure and purpose of the Secret so Kubernetes and tools know how to validate and use it.
EXPECTED VALUES: Opaque (default), kubernetes.io/tls, kubernetes.io/dockerconfigjson, kubernetes.io/basic-auth, kubernetes.io/ssh-auth.
EXAMPLE: type: kubernetes.io/tls
WHY IT EXISTS: Enforces required keys (for example, tls.crt and tls.key for TLS Secrets) and allows kubelet to recognize registry credentials.
OPERATIONAL USE: Set kubernetes.io/dockerconfigjson for imagePullSecrets and kubernetes.io/tls for Ingress/Gateway certificates.
OUTPUT INTERPRETATION: Shown in the TYPE column of "kubectl get secrets".
TROUBLESHOOTING: ImagePullBackOff with "unauthorized" often happens when an imagePullSecret was mistakenly created as Opaque instead of kubernetes.io/dockerconfigjson.
RELATED FIELDS: .data, .spec.imagePullSecrets
```

```text
FIELD: .spec.containers[*].envFrom and .spec.containers[*].volumeMounts[*].subPath
TYPE: Array of EnvFromSource / String
MEANING: envFrom imports every key from a ConfigMap or Secret as environment variables; subPath mounts a single key as a file instead of a directory.
EXPECTED VALUES: envFrom uses configMapRef or secretRef; subPath is a relative filename string (e.g., "app.yaml").
EXAMPLE: subPath: app.yaml
WHY IT EXISTS: envFrom avoids repeating 20 env entries; subPath lets you place one config file inside an existing folder (like /etc/nginx) without hiding other files in that folder.
OPERATIONAL USE: Use normal volumeMounts (no subPath) whenever an app supports live config reloading; use envFrom or subPath when a restart on change is acceptable.
OUTPUT INTERPRETATION: Inspecting a running Pod with "kubectl exec ... -- ls -la /etc/sales/config" shows "..data" symlinks for normal mounts, and a plain file (never updated) when subPath is used.
TROUBLESHOOTING: "I updated the ConfigMap 10 minutes ago, why does the container still have the old file?" -> Check if subPath or envFrom is used; restart the Pod (or remove subPath).
RELATED FIELDS: .spec.volumes[*].configMap, .spec.volumes[*].secret, .spec.containers[*].env
```

```text
FIELD: .rules[*].apiGroups (Role / ClusterRole)
TYPE: Array of strings
MEANING: Lists the Kubernetes API groups that contain the target resources.
EXPECTED VALUES: "" for the core group (pods, secrets, services, nodes), "apps" (deployments), "networking.k8s.io" (ingresses), or CRD group names like "postgresql.cnpg.io". "*" matches all groups (avoid in prod).
EXAMPLE: apiGroups: ["", "apps"]
WHY IT EXISTS: Multiple API groups can have resources with similar names; specifying the group prevents ambiguity and restricts scope.
OPERATIONAL USE: Run "kubectl api-resources" to check the exact APIGROUP column before writing a Role.
OUTPUT INTERPRETATION: An empty string "" in YAML means the core v1 API group.
TROUBLESHOOTING: "User cannot list deployments in API group apps" means "apps" is missing from apiGroups (putting "" only does not cover Deployments).
RELATED FIELDS: .rules[*].resources, .rules[*].verbs
```

```text
FIELD: .rules[*].resources and .rules[*].resourceNames (Role / ClusterRole)
TYPE: Array of strings
MEANING: resources names the plural API objects (or subresources like pods/log); resourceNames narrows the rule to specific named objects.
EXPECTED VALUES: Lowercase plural names from "kubectl api-resources" (e.g., "pods", "pods/log", "secrets"). resourceNames is optional; empty means all objects of that type.
EXAMPLE: resources: ["secrets"], resourceNames: ["store-pg-app"]
WHY IT EXISTS: Enables least privilege down to subresources (read logs without exec) and single objects (read one Secret without reading all Secrets).
OPERATIONAL USE: Use pods/log instead of pods/*; use resourceNames with "get" or "update" for single Secrets or ConfigMaps.
OUTPUT INTERPRETATION: In "kubectl auth can-i --list", resourceNames appears in the "Resource Names" column.
TROUBLESHOOTING: Granting "pods" does NOT allow "kubectl logs" or "kubectl exec"—you must add "pods/log" or "pods/exec" explicitly. Also note: "create" cannot be limited by resourceNames, because the name is not known yet. With "list", only a question for exactly this name is allowed; a normal list is refused.
RELATED FIELDS: .rules[*].apiGroups, .rules[*].verbs
```

```text
FIELD: .rules[*].verbs (Role / ClusterRole)
TYPE: Array of strings
MEANING: The exact HTTP/API actions permitted on the matching resources.
EXPECTED VALUES: "get", "list", "watch", "create", "update", "patch", "delete", "deletecollection". Special escalation verbs: "bind", "escalate", "impersonate".
EXAMPLE: verbs: ["get", "list", "watch"]
WHY IT EXISTS: Separates read-only viewers from writers and deleters.
OPERATIONAL USE: Use ["get", "list", "watch"] for read-only roles; avoid "*" and never grant "bind", "escalate", or "impersonate" to normal users.
OUTPUT INTERPRETATION: Shown under the Verbs column in "kubectl describe role <name>".
TROUBLESHOOTING: "cannot watch resource" in an operator log means "watch" was left out even though "get" and "list" are present.
RELATED FIELDS: .rules[*].resources, .rules[*].apiGroups
```

```text
FIELD: .subjects[*] and .roleRef (RoleBinding / ClusterRoleBinding)
TYPE: Array of Subject objects / RoleRef object
MEANING: subjects lists who receives permissions (User, Group, or ServiceAccount); roleRef points to the single Role or ClusterRole being granted.
EXPECTED VALUES: Subject kinds: User, Group (require apiGroup: rbac.authorization.k8s.io), ServiceAccount (requires namespace, no apiGroup). roleRef.kind is Role or ClusterRole; roleRef is immutable.
EXAMPLE: roleRef: { kind: ClusterRole, name: view, apiGroup: rbac.authorization.k8s.io }
WHY IT EXISTS: Separates permission definitions (Role) from who holds them (Binding) so one ClusterRole like "view" can be reused safely per namespace.
OPERATIONAL USE: Use RoleBinding -> ClusterRole "view" to give an engineer read-only access inside one namespace without giving cluster-wide access.
OUTPUT INTERPRETATION: "kubectl get rolebindings -o wide" prints subjects under USERS, GROUPS, SERVICEACCOUNTS.
TROUBLESHOOTING: Trying to change roleRef.name with "kubectl apply" fails with "cannot change roleRef"—delete and recreate the binding instead. A typo in User name fails silently with 403 Forbidden.
RELATED FIELDS: metadata.namespace, ServiceAccount
```

```text
FIELD: .automountServiceAccountToken (ServiceAccount and Pod.spec)
TYPE: Boolean
MEANING: Controls whether the kubelet automatically mounts a projected API bearer token at /var/run/secrets/kubernetes.io/serviceaccount/token.
EXPECTED VALUES: true (default) or false. If set on both ServiceAccount and Pod, the Pod's setting wins.
EXAMPLE: automountServiceAccountToken: false
WHY IT EXISTS: Most application Pods (web APIs, workers) never talk to the Kubernetes API. Not mounting a token removes a prime target if the container is compromised.
OPERATIONAL USE: Set false on every application ServiceAccount and Pod by default; enable only for controllers or deployers that need API calls.
OUTPUT INTERPRETATION: Inside the Pod, "ls /var/run/secrets/kubernetes.io/serviceaccount/" returns "No such file or directory" when disabled.
TROUBLESHOOTING: If an app crashes with "open /var/run/secrets/kubernetes.io/serviceaccount/token: no such file", that Pod actually calls the K8s API—re-enable token mounting and bind a minimal Role.
RELATED FIELDS: .spec.serviceAccountName
```

```text
FIELD: .spec.securityContext.runAsNonRoot, .runAsUser, .runAsGroup, .fsGroup
TYPE: Boolean / Integer (UID/GID)
MEANING: Forces containers to run as a non-zero Linux user ID and sets group ownership on mounted volumes.
EXPECTED VALUES: runAsNonRoot: true (required by PSS restricted); UIDs/GIDs typically 1000–65534 (e.g., 10001).
EXAMPLE: runAsNonRoot: true, runAsUser: 10001, fsGroup: 10001
WHY IT EXISTS: Stops processes running as UID 0 (root). Even if an attacker exploits the app, they cannot write root-owned system files.
OPERATIONAL USE: Set at Pod level so it applies to all containers (including initContainers), unless a specific container overrides it.
OUTPUT INTERPRETATION: "kubectl exec ... -- id" prints uid=10001 gid=10001 groups=10001.
TROUBLESHOOTING: "CreateContainerConfigError: container has runAsNonRoot and image will run as root" -> The container image lacks a non-root USER instruction; set runAsUser: 10001 explicitly.
RELATED FIELDS: .spec.containers[*].securityContext.allowPrivilegeEscalation
```

```text
FIELD: .spec.containers[*].securityContext.allowPrivilegeEscalation and .capabilities.drop
TYPE: Boolean / Array of capability strings
MEANING: allowPrivilegeEscalation: false sets Linux no_new_privs so setuid binaries cannot gain privileges; capabilities.drop removes Linux kernel root capabilities.
EXPECTED VALUES: allowPrivilegeEscalation: false (required by PSS restricted); capabilities.drop: ["ALL"] (required by PSS restricted; only NET_BIND_SERVICE may be added back).
EXAMPLE: allowPrivilegeEscalation: false, capabilities: { drop: ["ALL"] }
WHY IT EXISTS: Prevents privilege escalation tricks inside the container and strips powerful kernel rights (like CAP_NET_RAW or CAP_SYS_ADMIN).
OPERATIONAL USE: Standard baseline/restricted hardening on every application container.
OUTPUT INTERPRETATION: PSA restricted check passes; inside the container, "cat /proc/1/status | grep CapEff" shows 0000000000000000.
TROUBLESHOOTING: If a container fails to bind port 80 as non-root, either listen on port 8080 (preferred) or add capabilities.add: ["NET_BIND_SERVICE"] after dropping ALL.
RELATED FIELDS: .spec.containers[*].securityContext.privileged, .spec.securityContext.seccompProfile
```

```text
FIELD: .spec.containers[*].securityContext.readOnlyRootFilesystem
TYPE: Boolean
MEANING: Mounts the container's root image layer as read-only so no process inside can modify binaries or drop scripts there.
EXPECTED VALUES: true or false (defaults to false). Not mandatory in PSS restricted, but strongly recommended.
EXAMPLE: readOnlyRootFilesystem: true
WHY IT EXISTS: Blocks attackers from downloading tools or tampering with application code on disk during runtime (STRIDE: Tampering).
OPERATIONAL USE: Pair with emptyDir volumes for /tmp, /var/cache, or log sockets that legitimately need writes.
OUTPUT INTERPRETATION: "touch /test" inside the container fails with "Read-only file system".
TROUBLESHOOTING: App crashes on boot with "Permission denied" or "Read-only file system" writing to /tmp or /app/cache -> Add an emptyDir volumeMount for that specific path.
RELATED FIELDS: .spec.volumes[*].emptyDir
```

```text
FIELD: .spec.securityContext.seccompProfile and .appArmorProfile (field since v1.30, stable since v1.31)
TYPE: Object { type: String, localhostProfile?: String }
MEANING: Enables Linux kernel syscall filtering (seccomp) and mandatory file/network path confinement (AppArmor).
EXPECTED VALUES: type: RuntimeDefault (recommended and required for seccomp under PSS restricted), Localhost, or Unconfined.
EXAMPLE: seccompProfile: { type: RuntimeDefault }
WHY IT EXISTS: Cuts the Linux kernel attack surface by blocking ~40+ dangerous system calls that normal apps never need.
OPERATIONAL USE: Set RuntimeDefault at the Pod level on every workload. Use AppArmor RuntimeDefault on Ubuntu worker nodes (field since v1.30, stable since v1.31).
OUTPUT INTERPRETATION: "kubectl get pod <p> -o yaml | grep -A2 seccompProfile" shows RuntimeDefault.
TROUBLESHOOTING: Clusters older than v1.30 do not know the appArmorProfile field (they used an annotation). On a node without AppArmor, a Pod that asks for it cannot start—verify node OS support first.
RELATED FIELDS: .spec.containers[*].securityContext.privileged
```

```text
FIELD: .spec.hostNetwork, .spec.hostPID, .spec.hostIPC, .spec.containers[*].securityContext.privileged
TYPE: Boolean
MEANING: Shares the worker node's network stack, process tree, or shared memory with the Pod, or gives full root hardware/kernel access (privileged).
EXPECTED VALUES: false (default). Forbidden by both PSS baseline and PSS restricted.
EXAMPLE: hostNetwork: false
WHY IT EXISTS: Needed only by low-level node agents (Cilium CNI, kube-proxy, node-exporter).
OPERATIONAL USE: Audit cluster-wide to ensure zero normal application Pods set any of these to true.
OUTPUT INTERPRETATION: A Pod with hostPID: true sees all host processes when running "ps aux".
TROUBLESHOOTING: Any Pod setting any of these to true is immediately rejected in namespaces with enforce: baseline or enforce: restricted.
RELATED FIELDS: Namespace PSA labels, .spec.volumes[*].hostPath
```

```text
FIELD: metadata.labels["pod-security.kubernetes.io/<mode>"] (Namespace)
TYPE: String (Label on Namespace)
MEANING: Configures the built-in Pod Security Admission controller for that namespace.
EXPECTED VALUES: <mode> is enforce, warn, or audit. Value is privileged, baseline, or restricted. Optional <mode>-version label pins K8s version (e.g., "v1.30" or "latest").
EXAMPLE: pod-security.kubernetes.io/enforce: restricted
WHY IT EXISTS: Replaces the deprecated PodSecurityPolicy (removed in v1.25) with simple, built-in namespace-level Pod security checks.
OPERATIONAL USE: Roll out safely by setting enforce=baseline alongside warn=restricted and audit=restricted first.
OUTPUT INTERPRETATION: Missing labels default to privileged (unless changed in AdmissionConfiguration on the API server).
TROUBLESHOOTING: Deployment shows 0/3 ready with zero Pods -> Run "kubectl describe rs <rs-name>" to see the FailedCreate PodSecurity error.
RELATED FIELDS: Pod .spec.securityContext
```

```text
FIELD: .resources[*].providers (EncryptionConfiguration)
TYPE: Array of provider objects
MEANING: Ordered list of encryption providers used by kube-apiserver before storing resources in etcd.
EXPECTED VALUES: secretbox, kms (v2 GA in v1.29), aesgcm, aescbc, identity.
EXAMPLE: - secretbox: { keys: [...] } followed by - identity: {}
WHY IT EXISTS: Protects Secrets at rest in etcd backups and stolen control-plane disks.
OPERATIONAL USE: Put the active encryption provider FIRST and identity: {} LAST; after enabling, rewrite existing Secrets so they become encrypted on disk.
OUTPUT INTERPRETATION: In etcdctl get, encrypted Secrets begin with "k8s:enc:secretbox:v1:key1:".
TROUBLESHOOTING: Putting identity: {} first silently disables encryption for all new writes! Losing the key makes all encrypted Secrets permanently unreadable.
RELATED FIELDS: kube-apiserver flag --encryption-provider-config
```

---

## 8. What Can You Change?

| Setting | Where | Normal value | What can go wrong |
| :--- | :--- | :--- | :--- |
| Rights of a person or program | `Role`, `RoleBinding` in Git | None | Little. You can add or remove it at any time |
| `cluster-admin` | `ClusterRoleBinding` | Only the administrators | ⚠️ Very much. Whoever is in this list owns the cluster and all Secrets |
| Token in the Pod | `automountServiceAccountToken` | `true` | Little. Only Pods that talk to the API need it |
| Life of a token | `kubectl create token --duration`, or a projected volume | Renewed regularly | Too short: long jobs stop in the middle |
| Pod Security level | Label on the namespace | `privileged` | Much with `enforce`: new Pods are refused. Running ones stay |
| Version of the rules | Label `enforce-version` | `latest` | An upgrade can make the rules stricter |
| Encryption at rest | File and flag on **every** control plane node | Not encrypted | ⚠️ Very much. A lost key means lost Secrets |
| Certificates | `sudo kubeadm certs renew all` | One year | Much. The control plane must be restarted afterwards |

---

## 9. Troubleshooting

### The calm method

1. Read the **whole** error message. It nearly always names who, what and where.
2. Is it `401` or `403`? With `403`: a missing right, or a broken rule?
3. For rights, ask with `kubectl auth can-i`, and with `--as`.
4. For missing Pods, describe the ReplicaSet.
5. For old values, look *how* the value enters the Pod.

You can practise Story 2 in your own cluster: it is 6.6. Story 1 and 3 are read along.

### Story 1: Noor cannot list the nodes

**What you see.** Noor has read rights in `mart-app`. But `kubectl get nodes` says `Forbidden`, and so does the list of Postgres clusters. With the administrator file, both work.

**Gather.**

```bash
KUBECONFIG=~/.kube/config2 kubectl get rolebindings -n mart-app -o wide
```

Noor has one RoleBinding to the ClusterRole `view`.

**The idea.** There are two different gaps.

1. Nodes belong to the whole cluster. A **RoleBinding** can never give rights for them.
2. `view` knows the normal objects of Kubernetes. A Postgres cluster comes from an operator. If the operator did not add its objects to `view`, they are missing.

**Test.**

```bash
KUBECONFIG=~/.kube/config2 kubectl auth can-i list nodes --as=noor
```

```bash
KUBECONFIG=~/.kube/config2 kubectl auth can-i list clusters.postgresql.cnpg.io -n mart-app --as=noor
```

Both say `no`.

**Fix.** First ask: does Noor need this? "Forbidden" is not always a mistake. If yes, add a small ClusterRole with a ClusterRoleBinding for reading nodes, and a Role with a RoleBinding for the database objects. Do **not** hand over the administrator file.

**How to avoid it.** Write down the usual rights of each job, and give them on the first day.

### Story 2: 0 of 3, and no Pod at all

**What you see.** Somebody adds `enforce=restricted` to `mart-app`. The next release of `mart-sales` shows `READY 0/3` for the new version. There is no new Pod: not `Pending`, not `CrashLoopBackOff`. ArgoCD says that everything is applied.

**Gather.**

```bash
KUBECONFIG=~/.kube/config2 kubectl get replicasets -n mart-app
```

```bash
KUBECONFIG=~/.kube/config2 kubectl describe replicaset NAME-OF-THE-NEWEST -n mart-app
```

**The idea.** The guard checks Pods, and not Deployments. The Deployment was accepted. Its Pods were refused: `FailedCreate ... violates PodSecurity`.

**Test.** Ask for the full list of problems, without changing anything:

```bash
KUBECONFIG=~/.kube/config2 kubectl label --dry-run=server --overwrite namespace mart-app pod-security.kubernetes.io/enforce=restricted
```

**Fix.** Set `enforce` back to `baseline` and `warn` to `restricted`, so that the release can finish. Then add the missing `securityContext` lines, first in the test cluster, and then in production. Switch on `enforce=restricted` at the end.

**How to avoid it.** Always in this order: `warn`, repair, `enforce`.

### Story 3: The new setting does not arrive, and the log says too much

**What you see.** A developer changes `LOG_LEVEL` to `debug` in a ConfigMap. The running `mart-auth` (the login service) ignores it. While searching, somebody reads the log, and finds a line `initial config: {...}`. It contains the password of the database.

**Gather.**

```bash
KUBECONFIG=~/.kube/config3 kubectl describe deployment mart-auth -n mart-app
```

Look at the part `Environment`. The setting comes from `envFrom`.

**The idea.** These are two separate problems.

1. Environment variables never change in a running container (3.2).
2. The app prints its whole configuration at the start. The role `view` may not read Secrets, but it **may** read logs. So the password is open for every reader.

**Test.**

```bash
KUBECONFIG=~/.kube/config3 kubectl auth can-i get secrets -n mart-app --as=noor
```

```bash
KUBECONFIG=~/.kube/config3 kubectl auth can-i get pods --subresource=log -n mart-app --as=noor
```

The first says `no`, the second says `yes`. The wall has a hole.

**Fix.** For the setting: `kubectl rollout restart deployment/mart-auth -n mart-app`. For the leak: hide confidential fields in the code, and then **change every password that was in the log**. A password that was visible once is no longer a password. Until that is done, take the right for logs away from people who do not need it.

**How to avoid it.** Add a test to the pipeline: start the app with a known false password, and search the log for it.

### If you see this, look there

| What you see | What it means | First command |
| :--- | :--- | :--- |
| `Forbidden: User "x" cannot ...` | A right is missing, or it is the wrong namespace | `kubectl auth can-i --list --as=x -n NAMESPACE` |
| `... at the cluster scope` | A ClusterRoleBinding is needed | `kubectl get clusterrolebindings -o wide` |
| `violates PodSecurity` | The Pod breaks a rule of the namespace | Read the list in the message |
| A Deployment with `0/N` and no Pods | The ReplicaSet was refused | `kubectl describe replicaset NAME -n NAMESPACE` |
| `CreateContainerConfigError` | A ConfigMap, a Secret or a key is missing. Or `runAsNonRoot` meets an image that runs as root | `kubectl describe pod NAME` |
| The app has an old setting | `env`, `envFrom` or `subPath` | `kubectl describe pod NAME` |
| `Unauthorized` | Certificate or token wrong or expired | `kubectl auth whoami` |
| `x509: certificate has expired` | Expired, **or** the clock of a server is wrong | `sudo kubeadm certs check-expiration` and `chronyc tracking` |
| `x509: certificate is valid for A, not B` | You use an address that is not in the certificate | See 6.11 |

> **Why clocks matter for security.** At Paloma, the clocks of the servers once jumped almost three minutes ahead, several times a day. `cert-manager`, the tool that renews certificates, restarted 51 times. Certificates and tokens have a beginning and an end. If the clock is wrong, a good one looks bad. So a correct time service is part of security.

---

## 10. Callouts

### ⚠️ Exam Alert

* A `RoleBinding` **may** point to a `ClusterRole`. The rights are then valid only in the namespace of the binding.
* Nodes, PersistentVolumes, StorageClasses and namespaces need a `ClusterRoleBinding`.
* `pods` does not include `pods/log` or `pods/exec`. For `kubectl exec`, the verb is `create` on `pods/exec`.
* PodSecurityPolicy is gone since v1.25. Use the labels of Pod Security Admission.

### 🧠 Retrieval Practice

Close the lesson, and answer from memory. The answers are in the text.

1. You change a ConfigMap. In which case does the running Pod notice it, and in which two cases not? (3.2)
2. What is the difference between `401` and `403`? (3.3)
3. Why does a Deployment show `0/3` without a single Pod, after you switched on `enforce=restricted`? (3.6)
4. You switch on encryption at rest. Are your old Secrets encrypted now? (3.7)

### ⚡ Common Mistake

Something is `Forbidden`, it is late, and somebody gives the account `cluster-admin`, "only for today". It works at once, and nobody ever removes it. Read the error message instead. It names the verb and the resource. Two lines in a Role are enough.

### 📋 Key Concept

**Least privilege: the smallest identity, the smallest area, the shortest time.** Each app has its own ServiceAccount. A RoleBinding is better than a ClusterRoleBinding. A token for ten minutes is better than a certificate for a year. And plan for the day when one of the walls falls.

### 💡 Pro Tip

Ask once a month who owns your cluster:

```bash
kubectl get clusterrolebindings -o wide | grep cluster-admin
```

Each line is a full owner. Do this for test clusters too. They often contain copies of real data.

### 🔬 Hands-On Exercise

You need the lab from Section 6. The office screen should now also show logs, but still nothing else.

1. Write a new file `logs.yaml` with a Role `log-reader`. It allows `get` on `pods/log`. Add a RoleBinding for the ServiceAccount `screen`.
2. Apply it.
3. Test it. This should now say `yes`:
   ```bash
   kubectl auth can-i get pods --subresource=log --as=system:serviceaccount:sec-lab:screen
   ```
4. Test for real:
   ```bash
   kubectl logs deployment/shop-api --as=system:serviceaccount:sec-lab:screen
   ```
   **What you should see:** probably an error about `deployments`. The account may not read Deployments! Use the name of the Pod instead (`kubectl get pods`). Then you see `shop-api 1.0 listens on port 8080`.
5. Check the border: may it now run commands in the Pod?
   ```bash
   kubectl auth can-i create pods --subresource=exec --as=system:serviceaccount:sec-lab:screen
   ```
   **What you should see:** `no`

One solution for step 1:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: log-reader
rules:
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: screen-reads-logs
subjects:
  - kind: ServiceAccount
    name: screen
    namespace: sec-lab
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: log-reader
```

---

## 11. Cheat Sheet

| What you want | Command |
| :--- | :--- |
| Who am I? | `kubectl auth whoami` |
| May I, or may somebody else, do this? | `kubectl auth can-i VERB RESOURCE -n NAMESPACE --as=USER` |
| The same for a program | `kubectl auth can-i VERB RESOURCE -n NAMESPACE --as=system:serviceaccount:NAMESPACE:NAME` |
| All rights of somebody | `kubectl auth can-i --list -n NAMESPACE --as=USER` |
| All bindings and who is in them | `kubectl get rolebindings,clusterrolebindings -A -o wide` |
| Let kubectl write a Role | `kubectl create role NAME --verb=get,list --resource=pods -n NAMESPACE --dry-run=client -o yaml` |
| Let kubectl write a binding | `kubectl create rolebinding NAME --clusterrole=view --user=USER -n NAMESPACE --dry-run=client -o yaml` |
| A token for ten minutes | `kubectl create token NAME -n NAMESPACE --duration=10m` |
| Look at a Secret without its value | `kubectl describe secret NAME -n NAMESPACE` |
| Bring new variables into the Pods | `kubectl rollout restart deployment/NAME -n NAMESPACE` |
| Test a security level | `kubectl label --dry-run=server --overwrite namespace NAME pod-security.kubernetes.io/enforce=restricted` |
| When do certificates expire? (control plane) | `sudo kubeadm certs check-expiration` |
| Read a certificate | `openssl x509 -in FILE -noout -subject -issuer -dates -ext subjectAltName` |
| ⚠️ Write all Secrets again, to encrypt them. Back up etcd first | `kubectl get secrets -A -o json \| kubectl replace -f -` |

---

## 12. Exercises

### A. Knowledge check

1. Why is `automountServiceAccountToken: false` a good setting for a web shop? Why does the shop still work?
2. Explain `401` and `403`. Which two gates can answer with `403`?
3. What is different about ServiceAccount tokens today, and why is the new way safer?

### B. Predict the output

Write down your answer first.

1. A Role allows `get` on `pods`, and nothing else. What does `kubectl auth can-i get pods --subresource=exec` say for this account?
2. You run the label command for `enforce=restricted` with `--dry-run=server`, and see warnings for two running Pods. Then you run it without `--dry-run`. Are the two Pods stopped?
3. In 6.2, you add a second key `COLOR: "blue"` to the ConfigMap and apply it. You wait two minutes. What does `kubectl exec deployment/shop-api -- ls /etc/shop` show? And `printenv COLOR`?

### C. Read the YAML

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: audit-helper
  namespace: mart-banking
subjects:
- kind: ServiceAccount
  name: auditor
  namespace: mart-app
roleRef:
  kind: ClusterRole
  name: view
  apiGroup: rbac.authorization.k8s.io
```

1. Who gets rights, and where does this account live?
2. In which namespace may it read?
3. May it read Secrets there?

### D. Troubleshooting scenario

A cluster has three control plane nodes. You switch on encryption at rest, but only on the first one. You create a new Secret. Sometimes `kubectl get secret test-sec` works. Sometimes it fails with `no matching key was found`. And an older Secret is still readable in etcd.

* **Hint 1**: How many API servers answer your requests?
* **Hint 2**: When does Kubernetes encrypt: when it reads, or when it writes?

### E. Practical challenge

Write the files for a new service `mart-notify` (it sends messages to customers) in the namespace `mart-app`:

1. Its own ServiceAccount, without an automatic token.
2. A ConfigMap `notify-cfg` that reaches the Pod as a folder, so that changes arrive without a restart.
3. A Pod that passes `restricted`, with a read-only file system and a writable `/tmp`.
4. Rights for the colleague Mia: read Pods and their logs, but no Secrets and no `exec`.

### F. Competency checklist

- [ ] I can say when a changed setting reaches a running Pod.
- [ ] I can explain why Base64 protects nothing.
- [ ] I can follow a request through the three gates, and tell `401` from `403`.
- [ ] I can write a Role and a RoleBinding, and test them with `can-i` and `--as`.
- [ ] I know when I need a ClusterRoleBinding.
- [ ] I can make a Pod pass the level `restricted`.
- [ ] I can find out why a Deployment has no Pods.
- [ ] I can explain why the order of the providers matters for encryption.

---

### Answer key for exercises A–E

#### A. Knowledge check

1. A web shop answers its customers. It never calls the Kubernetes API, so it does not need the token. The normal traffic has nothing to do with it. But an attacker who breaks into the app cannot find a token to use.
2. `401`: the cluster does not know you, because your certificate or token is wrong or expired. `403`: it knows you, but the answer is no. This can come from RBAC (a right is missing) or from admission (your object breaks a rule).
3. Before, each ServiceAccount got a token that never expired, stored as a Secret. It stayed valid even when the Pod was gone. Now the kubelet asks for a short-lived token that is bound to the Pod. When the Pod is deleted, the token becomes invalid.

#### B. Predict the output

1. `no`. `pods/exec` is a separate right.
2. No. The rule is checked only when a Pod is created. But the next release, or the next replacement, will be refused until the app is repaired.
3. The folder shows `COLOR` and `GREETING`, because a folder is refreshed. `printenv COLOR` prints nothing, because the variables are from the start of the container.

#### C. Read the YAML

1. The ServiceAccount `auditor`. It lives in `mart-app`. An account from one namespace may get rights in another one.
2. Only in `mart-banking`. The role is a ClusterRole, but the RoleBinding limits it to its own namespace.
3. No. The role `view` leaves out Secrets on purpose. But it includes logs. So apps must never write passwords into their log.

#### D. Troubleshooting scenario

* **First problem.** Three API servers answer, one after the other. Only the first one has the key. It wrote the Secret in encrypted form. When one of the others gets your question, it cannot read it.
* **Second problem.** Encryption happens only when something is **written**. The old Secret has not been written since.
* **Solution.** Copy the same file with the same key to **every** control plane node, set the flag there, and check that all API servers are healthy. Back up etcd. Then write all Secrets again, with the last command in the cheat sheet. Save the key in a safe place.

#### E. Practical challenge

One possible solution:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: mart-notify-sa
  namespace: mart-app
automountServiceAccountToken: false
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: notify-cfg
  namespace: mart-app
immutable: false
data:
  settings.yaml: |
    retries: 3
---
apiVersion: v1
kind: Pod
metadata:
  name: mart-notify
  namespace: mart-app
spec:
  serviceAccountName: mart-notify-sa
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: notify
    image: git.paloma.example:5050/mart/notify:v1.0.0
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
    volumeMounts:
    - name: cfg
      mountPath: /etc/notify
      readOnly: true
    - name: tmp
      mountPath: /tmp
  volumes:
  - name: cfg
    configMap:
      name: notify-cfg
  - name: tmp
    emptyDir: {}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: mia-pod-log-reader
  namespace: mart-app
rules:
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: mia-pod-log-binding
  namespace: mart-app
subjects:
- kind: User
  name: mia
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: mia-pod-log-reader
  apiGroup: rbac.authorization.k8s.io
```

You can test the ServiceAccount, the ConfigMap and the Pod in `sec-lab`: use the image `shop-api:1.0`, and remove the lines with `namespace: mart-app`.

### Quiz with answers

**1. Noor needs to list the nodes, and nothing else. What is the smallest solution?**

* A) A RoleBinding in `mart-app` to a ClusterRole that allows `list` on nodes
* B) A ClusterRole that allows `get`, `list` and `watch` on nodes, and a ClusterRoleBinding for Noor
* C) A new certificate with the group `system:masters`
* D) A Role in `kube-system` that allows `list` on nodes

**Answer: B.** Nodes belong to the whole cluster, so only a ClusterRoleBinding can open them. The list of rights stays small.

* *A is wrong* because a RoleBinding works only inside one namespace. Nodes are in none.
* *C is wrong* because it gives everything, for ever. No rule can take it back.
* *D is wrong* because nodes do not live in `kube-system`, and a Role never reaches things without a namespace.

**2. A password is in a Secret. Who can read it?**

* A) Nobody, because it is encrypted
* B) Everybody who may `get` or `list` Secrets in this namespace, and by default everybody with a copy of etcd
* C) Only the Pod that uses it
* D) Only people with the role `view`

**Answer: B.** Base64 hides nothing, and etcd is not encrypted by default.

* *A is wrong* because Base64 is only another way of writing.
* *C is wrong* because every account with the right can read it, not only the Pod.
* *D is wrong* because `view` leaves out Secrets.

**3. You want the level `restricted` for a namespace with twenty running apps. What do you do first?**

* A) Set `enforce=restricted` and see what breaks
* B) Set `warn=restricted`, and repair the apps that appear in the warnings
* C) Give all apps `privileged: true`
* D) Delete the namespace and start again

**Answer: B.** You get the list of problems, and nobody is harmed.

* *A is wrong* because the next release of each unprepared app gets no Pods.
* *C is wrong* because this is the opposite of security, and it would be refused later.
* *D is wrong* because you lose everything and learn nothing.

**4. An app gets its database password through `env` from a Secret. You change the password in the Secret. What now?**

* A) The app has the new password after about a minute
* B) The app needs a restart
* C) The Secret cannot be changed
* D) The image must be built again

**Answer: B.** Environment variables are read once, at the start.

* *A is wrong* because this is true for a folder, and not for `env`.
* *C is wrong* unless the Secret has `immutable: true`.
* *D is wrong* because the password is not in the image. That was the point.

---

## Where to go next

Your apps now have settings, small rights and strong walls. But who decides *where* they run, and how much memory they may use? Go to **Lesson 0012: Scheduling, Resources and Autoscaling**. Lesson 0014 comes back to Secrets in Git, and Lesson 0015 to the certificates of the cluster.

## Further reading

* Kubernetes documentation: "Configure a Pod to Use a ConfigMap", "Using RBAC Authorization", "Pod Security Standards" and "Encrypting Confidential Data at Rest".
* Nigel Poulton, *The Kubernetes Book* — the chapters about ConfigMaps and Secrets, API security and RBAC, and threat modeling.
* *Kubernetes: Up and Running*, 2nd edition — Chapter 13, "ConfigMaps and Secrets", and Chapter 14, "Role-Based Access Control for Kubernetes". The book is from 2019, so its parts about PodSecurityPolicy are out of date.
