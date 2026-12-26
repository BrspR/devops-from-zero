# Lesson 0025: Terraform First Steps and Infrastructure as Code

> Part 1 of 3 about Terraform (0025–0027). You can do every hands-on step on your own laptop with free tools. **You do not need a cloud account or a credit card.** Cloud examples are marked **read along**: read them, do not run them.

## Before you start

**After this lesson you will be able to:**

- Explain why teams describe servers and networks in text files.
- Name the main kinds of infrastructure tools and say what each one is for.
- Write a small Terraform project with a provider, a resource, a variable and an output.
- Run `init`, `plan`, `apply` and `destroy`, and know what each one does.
- Read a plan line by line and spot a dangerous line before it hurts you.

**Read these lessons first:**

- Lesson 0002 (terminal and YAML basics): you will move between folders and edit text files.
- Lesson 0003 (containers and Docker): you will ask Terraform to start a container.
- Lesson 0021 (git) helps, but you can read it later.

**A plan for several sittings**

| Sitting | Read | Then do |
| :--- | :--- | :--- |
| First | Sections 1, 2, and 3.1 to 3.3 | 6.1 and 6.2: your first file |
| Second | 3.4 and 3.5 | 6.3 to 6.6: a web server in a container |
| Third | 6.7, and Sections 4, 5 and 7 to 9 | The exercises |
| Later | 3.6 and 3.7 (the cloud, read along) | Nothing to type |

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| Infrastructure | The things your app needs to run: servers, networks, disks, databases, DNS names |
| Infrastructure as Code (IaC) | Describing those things in text files, and letting a tool create them |
| Terraform | A popular IaC tool. You write what you want; it creates it |
| OpenTofu | A free, community-run tool that began as a copy of Terraform and works almost the same way |
| HCL | HashiCorp Configuration Language: the text format Terraform files use |
| API | Application Programming Interface: a way for one program to ask another program to do something |
| Provider | A plug-in that teaches Terraform to talk to one system, such as Docker or a cloud |
| Resource | One thing Terraform manages: a file, a container, a server |
| Variable | A value you can pass in from outside |
| Output | A value Terraform shows you at the end |
| Plan | A preview of what Terraform wants to create, change or delete |
| State | Terraform's notebook: a file that records what it created |
| Idempotent | Safe to run again: the second run changes nothing if nothing needs changing |
| Region, availability zone | An area of the world with data centres; one separate data centre inside it |
| Auto scaling group | A cloud service that keeps the right number of equal servers alive |
| Load balancer | One address in front of many servers. It spreads the requests |
| Health check | A regular question: "Are you well?" |
| Managed service | Something the cloud company runs for you, such as a database |

---

## 1. What Is It?

### The problem in daily life

Imagine you bake a very good cake one evening. You did not write anything down. A month later a friend asks for the same cake. How much sugar was it? How long in the oven?

Servers have the same problem. Someone creates a server by clicking in a web page. They pick a size, open a port and add a disk. It works. Six months later the team needs a second one. Nobody remembers all the clicks.

### The plain explanation

**Infrastructure as Code** means writing the recipe down. You describe the infrastructure in text files. A tool reads the files and creates the real things.

**Terraform** is one of these tools. It was made by a company called HashiCorp. You write a file that says "I want one container called `shop-web`". Terraform then compares your wish with reality, and does the work that is missing.

### A small example

Here is a complete Terraform resource. Do not worry about the details yet.

```hcl
resource "local_file" "welcome" {
  filename = "welcome.txt"
  content  = "Hello from Terraform"
}
```

In plain English: "There should be a file called `welcome.txt`, and it should contain this sentence."

Look at what is **not** in the example. There is no "open the file" and no "write the text". You describe the **result**, not the steps. This style is called **declarative**. You met it in Lesson 0004, when you wrote a Kubernetes file that said "I want 2 copies of this app".

The opposite style is **imperative** (also called **procedural**): you list each step in order. A shell script is imperative.

| Style | You write | Daily-life version |
| :--- | :--- | :--- |
| Imperative | The steps | "Go straight, turn left, stop at the red door" |
| Declarative | The result | "Take me to 12 Garden Street" |

Why does the difference matter? Imagine a script that says "start 10 servers". Next week you need 15. You change the number and run the script again. Now you have 25, because the script only knows the *step*. A declarative tool reads "there should be 15", sees 10, and adds 5.

This also makes the files easier to trust. With scripts, you must know which ones ran, and in which order, to know what exists now. With declarative files, the newest version of the file *is* the answer.

### The big picture

```text
 your text files            Terraform               the real world
┌────────────────┐      ┌──────────────┐        ┌──────────────────┐
│ main.tf        │ ───► │ compares the │ ─────► │ files            │
│ variables.tf   │      │ wish with    │  API   │ containers       │
│ outputs.tf     │      │ reality      │ calls  │ servers, DNS ... │
└────────────────┘      └──────┬───────┘        └──────────────────┘
                               │
                               ▼
                       terraform.tfstate
                    (its notebook: "I made these")
```

**In words**: you write files on the left. Terraform reads them in the middle. It asks the real systems on the right to create, change or delete things. It also keeps a notebook, called the **state**, so that next time it remembers what it made.

---

## 2. Why Do We Use It?

### Before and after

```text
BEFORE (clicking by hand)
  Monday:  create server 1 with 14 clicks
  Friday:  create server 2 with 13 clicks  ← one forgotten click
  Result:  two servers that look the same but behave differently

AFTER (infrastructure as code)
  Write one file. Apply it twice, with two names.
  Result:  two servers that really are the same
```

### What you gain

1. **You can repeat it.** The same file gives the same result for the test environment and the production environment. ("Production" is the one real customers use.)
2. **You can read it.** The files show what exists. A new colleague can read them on day one.
3. **You can see history.** The files live in git (Lesson 0021). Git shows who changed what, when and why. When something breaks, the first question is "what changed?", and git answers it. Often you can go back to the last good version.
4. **You can review it.** A colleague can read a change *before* it happens.
5. **You can preview it.** `terraform plan` shows what will happen. A web console rarely does that.
6. **You can rebuild it.** If something is deleted by accident, the recipe still exists.
7. **You can reuse it.** A tested piece can become a building block for the next project. Lesson 0026 calls such a block a module.
8. **You do not wait for one person.** In many teams, only one administrator knows how to change the servers. Everybody waits for them. When the steps are code, a developer can start the change alone. This is called **self-service**.
9. **You survive a holiday.** Ask: "How many people could leave before nobody can run this any more?" That number is the **bus factor**. If the answer is 1, you have a problem. Written files raise the number.
10. **You are happier.** Doing the same clicks by hand is boring. Nobody notices when you do it well, and everybody notices the one mistake. Let the computer do the repeating.

### When should you not use it?

Being honest about limits helps you choose well.

- **A one-time experiment.** If you will throw it away in ten minutes, clicking is fine.
- **A very small thing.** One hobby server, or a team of two with three things that hardly ever change, can live well with work by hand and good notes. Start with code when it begins to hurt.
- **Installing software inside a server that already exists.** Terraform is weak at this. Ansible is better (see below).
- **Releasing a new version of an app many times a day in Kubernetes.** Tools such as ArgoCD are better (Lesson 0014 explains this).

### The kinds of IaC tools

You will hear many tool names. They make more sense when you group them by the question they answer.

| Kind of tool | Question it answers | Examples | Daily-life picture |
| :--- | :--- | :--- | :--- |
| **Script** | "How do I avoid typing these commands again?" | Bash, Python | A sticky note with steps |
| **Configuration management** | "How do I install and set up software on servers I already have?" | Ansible, Puppet, Chef | A decorator who furnishes an existing house |
| **Image building** | "How do I pack an app and all it needs into one box?" | Docker, Packer | A meal kit, packed in advance |
| **Orchestration** | "How do I keep many containers running, healthy and connected?" | Kubernetes, Docker Swarm | A restaurant manager on a busy night |
| **Provisioning** | "How do I create the servers, networks and databases?" | Terraform, OpenTofu, Pulumi, CloudFormation | A builder who builds the house |

**Provisioning** means "creating the basic things from nothing". This is Terraform's main job.

A few details help you see why these groups exist. On the first read, the table is enough. You may jump to "Two ways to change a server".

**Scripts.** A script gives you complete freedom. That is its strength and its weakness. Everybody writes it in their own style, and every step needs its own check: does this folder exist already, is this program running already? And most scripts only know how to *create*. Run one a second time, and it creates everything again, or stops with an error. It has no idea what already exists, so it cannot change or delete it.

For one small job a script is perfect. For fifty servers, a pile of scripts becomes a knot that nobody dares to touch.

**Configuration management** tools fix three of these problems. Every project has the same layout, so you find your way. Most of their steps already check first, so you can run them again safely. And they work on many servers over the network, all at once or a few at a time.

They have limits too. The server must exist already, and the tool must be able to get in. For Puppet and Chef, somebody first installs a small helper program on each server. For Ansible, somebody first sets up the SSH login. So you need a little setup before the setup tool can start. They are also weak at *removing* things. If you delete a task from the file, the program that it installed stays on the server.

**Image building** tools do the work earlier. You install everything once, into an **image**, and then start as many equal copies as you like. Packer usually makes images for whole virtual servers. It starts a temporary server, runs your install steps on it, saves a copy of its disk as the image, and removes the server again. It does no more than that. Another tool, such as Terraform, must start servers from the image.

Vagrant makes practice machines for developers. Docker makes images for single applications. One rule is common to all: *install* while you build the image, but *start* the program only when the image runs.

These tools are not enemies. A typical team uses several together:

1. **Terraform** creates the servers and the network.
2. **Ansible** installs what Kubernetes needs on those servers.
3. **Docker** packs the app into an image.
4. **Kubernetes** runs the image and restarts it when it crashes.

Three combinations are very common. Each has a price.

| Combination | Good | Price |
| :--- | :--- | :--- |
| Terraform + Ansible | Easy to start, nothing extra to run | Servers are changed in place and slowly become different |
| Terraform + Packer (server images) | Every server is a fresh copy | Building and starting server images is slow |
| Terraform + Packer + Docker + Kubernetes | Fast images, healing, scaling and rollouts are built in | Many layers to learn, run and repair |

**Four words that you will hear around Ansible.** A *playbook* is a YAML file with a list of tasks, such as "install this package". The *inventory* is the list of servers, sorted into groups like `webservers`. In a cloud, where servers come and go, this list can be built from their labels.

A *role* is a reusable package of tasks with a fixed folder layout. You can write your own, or take a ready one from **Ansible Galaxy**, a public library. And a playbook can update servers in small groups: a few at a time, and stop if too many fail.

Ansible only repeats safely when each task does. "Install this package" is safe, because Ansible first looks whether it is there. "Run this command" may do something twice.

### Two ways to change a server

There is one more idea behind these tools.

- **Mutable** ("can be changed"): you log in to the server and update it. After a year of small updates, every server is a little different. This slow difference is called **configuration drift**. A server that nobody could build again is called a **snowflake**, because no two are alike.
- **Immutable** ("cannot be changed"): you never update a running server. You build a new one from a new image and remove the old one.

You already know the immutable style. When a container needs a new version, you do not repair the old container. You start a new one from a new image. Terraform often works in this style too, and that is why you will see it **replace** things.

Immutable servers have clear advantages. You know exactly which version runs where. You go back by starting the old image. And a test means something, because the thing you tested is the thing you ship. With servers that change in place, a bug may appear on only one of them, because only that one has a certain history.

There is a price. For a one-line change you must build a new image and replace every server. And a server is only fresh when it starts. While it runs, files change again. Replacing servers often keeps this small.

---

## 3. How Does It Work?

### 3.1 The five building blocks

Almost every Terraform project uses the same five blocks.

| Block | Question it answers | Example |
| :--- | :--- | :--- |
| `terraform` | Which plug-ins and versions does this project need? | "I need the `docker` provider, version 4" |
| `provider` | How do I connect to that system? | "Use the Docker on this laptop" |
| `resource` | What should exist? | "One container called `shop-web`" |
| `variable` | What may be different each time? | "The port number" |
| `output` | What do I want to see at the end? | "The web address" |

Why have variables at all? Imagine that a port number is written in three places. You change it in two and forget the third. So give each fact **one home**, and let the other places point to it. Programmers call this rule **DRY**: "Don't Repeat Yourself".

### 3.2 Providers: the translators

Terraform itself knows nothing about Docker, or files, or any cloud. It learns this from a **provider**.

Think of a translator at a meeting. You speak one language (HCL). The Docker translator speaks "Docker". The AWS translator speaks "AWS". (AWS is Amazon Web Services, a large cloud company.) You always speak the same way, whoever you talk to.

Terraform is one program on your computer. It needs no server of its own. It sends requests to the APIs that already exist, and it uses the login that you already have there.

There are providers for much more than clouds: GitLab and GitHub, databases, DNS, monitoring dashboards, Kubernetes and Helm. One project can use several at once. For example, it can create a server at one company and a DNS name at another, and connect the two.

Providers are downloaded from a **registry**, which is a public library of plug-ins. You met the same idea with container images in Lesson 0003.

You can see which provider a resource belongs to: the first word of its type is the provider's name. `docker_container` belongs to `docker`, and `aws_instance` belongs to `aws`.

A provider has a full address, for example `registry.terraform.io/hashicorp/aws`: the library, the publisher and the name. The first part may be left out for the public library. A company can also run its own private library. In your project you give each provider a short nickname. Normally it is the same word, such as `aws`. You need another nickname only when two providers have the same name.

You write these addresses in a block called `required_providers`. Always write it, also when a small test works without it. Without the block, Terraform guesses the publisher and takes the newest version. The same library also holds the manual of each provider, with all its settings.

One honest note. The *language* is the same for every provider, but the *resources* are not. A server in AWS and a server in another cloud have different settings. You cannot move from one cloud to another by changing one word.

### 3.3 The four commands

```text
 write files ─► terraform init ─► terraform plan ─► terraform apply ─► (later) terraform destroy
                 download the      preview only,      do it, after        delete everything
                 plug-ins          changes nothing    you type "yes"      in this project
```

**In words**: you run `init` once per project, and again when you add a provider or a module. You run `plan` as often as you like, because it changes nothing in the real world. `apply` does the work. `destroy` removes it all.

👉 **Now try 6.1 and 6.2.** Then come back.

### 3.4 How Terraform decides what to do

```mermaid
flowchart TD
    A["Your .tf files (the wish)"] --> D{"Compare"}
    B["State file (the notebook)"] --> D
    C["The real system (asked through the provider)"] --> D
    D -- "In the files, not in reality" --> E["Create it (+)"]
    D -- "In both, but different" --> F["Update it (~) or replace it (-/+)"]
    D -- "In the notebook, no longer in the files" --> G["Delete it (-)"]
    D -- "The same everywhere" --> H["Do nothing"]
```

**In words**: Terraform looks at three things. The first is your files. The second is its notebook. The third is the real system. If something is missing, it creates it. If something is different, it changes it. If you removed something from your files, it deletes the real thing. If all three agree, it does nothing.

This last point matters. **Running `apply` twice is safe.** The second run finds nothing to do. The technical name is **idempotent**.

⚠️ Notice the third arrow. **Deleting text from your file means "delete the real thing".** This surprises almost everyone once.

👉 **Now try 6.3.** You will run it twice, and then break something.

### 3.5 Order: who comes first?

A container needs its image. So the image must come first. Do you have to tell Terraform the order?

Usually not. When one resource uses a value from another resource, Terraform sees the link and works out the order:

```hcl
resource "docker_container" "web" {
  image = docker_image.nginx.image_id   # uses a value from docker_image.nginx
}
```

This link is called an **implicit dependency** ("implicit" means it is understood, not written as a rule). The order of the blocks inside your file does not matter. The names of your files do not matter either. Terraform reads every file that ends in `.tf` in the folder, as if they were one big file.

👉 **Now try 6.4 to 6.6.**

> #### 🔎 Going deeper (optional, skip on first read)
>
> Terraform builds a map of all resources and their links. The name for this map is a **dependency graph**. It then walks the graph.
>
> - Resources with no link between them are handled at the same time. The default limit is 10 at once. You can change it with `-parallelism=N`.
> - When destroying, Terraform walks the graph backwards. The container goes first, then the image.
> - Sometimes a real link exists that Terraform cannot see, because no value is shared. Then you write `depends_on = [docker_network.shop]`. Use it rarely. A normal reference is clearer.
>   You can also write it in an `output`. For example, the address of a server is only useful after the firewall rule exists.
> - `terraform graph` prints the map in a text format called DOT. It is readable for five resources and a jungle for fifty.

### 3.6 Read along: from one server to a group of servers

📖 You can skip 3.6 and 3.7 on the first read. They need a cloud account to try. But most Terraform jobs are about these ideas, so read them once before you finish the lesson.

**First, the account.** When you open a cloud account, you get an all-powerful user, often called **root**. Do not use it for daily work. One stolen password would give away everything. Create normal users with few rights instead.

The system for users and rights is called **IAM** (Identity and Access Management). A new user can do nothing. You add rights by attaching a **policy**, a text that lists what is allowed. Clouds offer ready-made policies for common jobs. A policy that allows everything is fine only in an account that you use for learning.

Programs log in with an **access key**, which is a kind of password. The secret half is shown only once. Keep it in a password manager, and never share it.

**Where do things run?** A cloud has data centres in many places.

- A **region** is one area of the world, for example Frankfurt.
- An **availability zone** (AZ) is one separate data centre, or a small group of them, inside a region. It has its own power and network.

If you use two or three zones, a fire in one building does not stop your shop. Note that some IDs, such as those of system images, are different in every region. Look them up with a `data` source instead of copying them.

**The first server.** A virtual server starts from an image. You can also give it a short script that runs at the first start. AWS calls this script **user data**. It is used for small last steps, such as starting the app. Because it runs only at the *first* start, a changed script has no effect on an old server. The server must be replaced.

The cloud also puts a **firewall** around the server. A firewall decides which network traffic may pass. In AWS it is called a **security group**. By default, nobody can come in. You open only the ports you need. The way *out* has rules, too. A load balancer that may not send anything out cannot even ask its servers if they are well. Lesson 0037 shows how a whole private network is built.

**Why one server is not enough.** If it crashes, the shop is closed. Such a thing has a name: a **single point of failure**. So we run several equal servers. That brings two new questions.

*Who looks after the servers?* An **auto scaling group** does. You give it a template ("this image, this size") and a minimum and maximum number. The group starts the servers, checks them, replaces a dead one, and adds or removes servers when the traffic changes. You can also give it a timetable, for example more servers in the daytime.

*Which address do customers use?* They need one address, not five. A **load balancer** has this address and passes each request to one of the servers.

```text
                    ┌──────────── load balancer ────────────┐
 customers ───────► │ listener: port 443                    │
                    │ rule: /cart goes to group "cart"      │
                    └───────┬───────────────┬───────────────┘
                            ▼               ▼
                     server 1 (zone a)   server 2 (zone b)     ◄── auto scaling group:
                       healthy ✔           no answer ✘             "I replace server 2"
```

**In words**: a customer reaches the load balancer. A **listener** waits on a port. A **rule** looks at the web address and chooses a group of servers, called a **target group**. If no rule matches, the balancer gives a default answer, for example "404 not found".

The balancer asks every server regularly, "are you well?" This is a **health check**. Server 2 does not answer, so it gets no more customers. The auto scaling group replaces it. New servers join the target group by themselves, so nobody keeps a list by hand.

One detail is easy to miss. The group should use the *same* health check as the balancer. Otherwise it only sees "the machine is switched on", and a frozen app stays forever.

There are two main kinds of load balancer:

- A **layer 7** balancer understands HTTP. It can choose by path or by host name.
- A **layer 4** balancer only passes connections on. It knows less, but it is very fast and works for things that are not HTTP.

The cloud keeps the balancer itself alive and gives it more power when needed. The balancer can listen on the normal web ports 80 and 443. Your app can then run as a normal user on a high port such as 8080. That is safer, because on Linux ports below 1024 normally need administrator rights.

You already know this picture from Kubernetes: a Deployment keeps the right number of Pods, a Service or Ingress spreads the traffic, and a readiness probe is the health check (Lessons 0007, 0009 and 0010). The same ideas exist at the level of whole servers.

⚠️ Everything in this section costs money by the hour. After a cloud experiment, always run `terraform destroy`.

### 3.7 Read along: let the cloud run it for you

You could install a database on one of your own servers. Then you must also make backups, install updates, replace broken disks and wake up at night. A **managed service** does most of that for you. You order "a PostgreSQL database, this size", and you get an address.

The same offer exists for Kubernetes. The best known are **EKS** (Amazon), **GKE** (Google) and **AKS** (Microsoft). The provider runs the control plane, which is the difficult part (Lesson 0005). You add worker servers and your apps.

The worker servers can be your own, or a group that the cloud also looks after, or "serverless" ones that you never see. The nice part is that your images and Kubernetes files stay almost the same. What you practise on your laptop also works there. But "the cluster exists" is not the end of the work. You still need an entrance for traffic, access rights, encrypted secrets, private networks and monitoring.

| | You run it | Managed service |
| :--- | :--- | :--- |
| Work for you | Install, update, back up, repair | Choose settings, watch the bill |
| Control | Full | Limited to what the provider offers |
| Price | Servers and your time | A higher price per hour |
| Changing the provider | Easier | Harder: you get used to its special features |

For a small team, a managed database is often the best money it spends. A managed service does not remove your duty, though. You still choose the backups, the access rights and the version.

---

## 4. Decision Tree

```text
What do you want to do?
│
├── Create servers, networks, DNS names, databases, cloud accounts
│     └──► Terraform or OpenTofu (this lesson)
│
├── Install packages and edit config files on servers that already exist
│     └──► Ansible
│
├── Pack one app with everything it needs
│     └──► Docker image (Lesson 0003)
│
├── Run many containers and restart them when they crash
│     └──► Kubernetes (Lessons 0004–0012)
│
├── Release new app versions into Kubernetes from git
│     └──► Helm / Kustomize + ArgoCD (Lesson 0014)
│
└── Try something once and throw it away
      └──► Type the command by hand. That is fine.
```

And inside Terraform, which command do you need?

```text
Did you add a provider or module, or is this a new folder? ──► terraform init
Do you want to see what would happen?                      ──► terraform plan
Are you happy with the plan?                               ──► terraform apply
Is the layout of the file messy?                           ──► terraform fmt
Does the file have a typing error?                         ──► terraform validate
Is the lab finished?                                       ──► terraform destroy
```

---

## 5. Tradeoffs

| Question | By hand (web page) | Shell script | Ansible | Terraform |
| :--- | :--- | :--- | :--- | :--- |
| Fast for one small thing | **Best** | Good | Slower | Slower |
| Same result every time | No | Only with careful work | Mostly | **Yes** |
| Shows a preview | Rarely | No | Partly (`--check`) | **Yes (`plan`)** |
| Knows what it created before | No | No | No | **Yes (state)** |
| Deletes what you removed from the file | No | No | No | **Yes** |
| Good at setting up software inside a server | Slow | Fair | **Best** | Weak |
| Extra thing to look after | None | Script | List of servers | **State file** |

Read the last row again. The state file gives Terraform its power, and it is also the main thing that can go wrong. Lesson 0026 is about that file.

### How to choose an infrastructure tool

There is no best tool. There is only a tool that fits your needs. These questions help you compare:

| Question | One side | Other side |
| :--- | :--- | :--- |
| What is its main job? | Creates servers and networks | Sets up software on servers. Many tools can do a little of both, but use each for its strength. If you use images, little setup work is left |
| Which language? | A small special language, such as HCL. Easy to learn, short, and everybody's code looks alike | A normal programming language, for example with **Pulumi**. More power, better editors and tests, but every author writes differently |
| Does it need its own central server? | Yes: one place to see and enforce everything. But you must run, update and protect that server | No: less to look after |
| Does it need a helper program (an **agent**) on every server? | Yes: it can keep working in the background. But who installs, updates and protects it? | No: it uses what is already there, such as SSH or the cloud API |
| Can you work without the paid version? | Yes: you are safe if the price or the owner changes | No: you depend on that company |
| How big is its community? | Large: answers, ready-made modules, people to hire | Small: you solve problems alone |
| Does it work with one cloud or with many? | One, for example **CloudFormation** for AWS: it fits this cloud well, but its code is closed and useless elsewhere | Many: you learn one language for all of them |
| How old is it? | Old: its weak points are known | New: you discover them yourself, perhaps at night |

Think about the last thing at every step: each extra part is one more thing that can fail at three in the morning. By default, Terraform, OpenTofu and Ansible need no central server and no agent. That is one reason why they are popular.

**A word about Terraform and OpenTofu.** Until 2023, Terraform had a fully open-source licence. Then HashiCorp changed the licence for new versions. A group of companies and developers took the last open version and continued it as **OpenTofu**. For a beginner the two are nearly the same. The command is `tofu` instead of `terraform`. Everything in this lesson works with both. Lesson 0027 compares them.

---

## 6. Hands-on: Your First Two Projects

You need two tools: Docker (from Lesson 0003) and Terraform **or** OpenTofu.

- Terraform install page: `https://developer.hashicorp.com/terraform/install`
- OpenTofu install page: `https://opentofu.org/docs/intro/install/`

Follow the steps for your system there. If you chose OpenTofu, type `tofu` wherever this lesson says `terraform`.

The outputs below are examples. Your version numbers and IDs will be different. That is normal.

### 6.1 Check that Terraform works

1. Ask for the version:
   ```bash
   terraform version
   ```
   **What you should see**: one line with a version, and a line with your system type.
   ```text
   Terraform v1.17.3
   on linux_amd64
   ```
   **If you see `command not found`**: the program is not installed, or your terminal was open during the install. Close the terminal, open a new one and try again.

### 6.2 Project 1: create a file

We start with a file, because you can look at it with your own eyes. The ideas are the same for a server.

1. Create a folder for the project:
   ```bash
   mkdir -p ~/tf-lab/01-file
   ```
   `-p` also creates the parent folder `tf-lab` if it is missing.
2. Go into it:
   ```bash
   cd ~/tf-lab/01-file
   ```
3. Create a file called `main.tf`:
   ```bash
   nano main.tf
   ```
   Type this text, save it and close the editor:
   ```hcl
   terraform {
     required_providers {
       local = {
         source  = "hashicorp/local"
         version = "~> 2.5"
       }
     }
   }

   resource "local_file" "welcome" {
     filename        = "${path.module}/welcome.txt"
     content         = "Hello from Terraform\n"
     file_permission = "0644"
   }
   ```

   **Line by line:**

   | Line | Meaning |
   | :--- | :--- |
   | `terraform {` | Settings for Terraform itself |
   | `required_providers {` | The list of plug-ins this project needs |
   | `local = {` | The short name we use for this plug-in |
   | `source = "hashicorp/local"` | Where to find it: publisher `hashicorp`, plug-in `local`. This plug-in works with files on your own computer |
   | `version = "~> 2.5"` | Use 2.5 or newer, but stay below 3.0 |
   | `resource "local_file" "welcome" {` | I want one thing. Its **type** is `local_file`. Its **name** inside this project is `welcome` |
   | `filename = "${path.module}/welcome.txt"` | Where the file goes. `path.module` means "the folder this `.tf` file is in" |
   | `content = "Hello from Terraform\n"` | What is inside. `\n` means "end of line" |
   | `file_permission = "0644"` | Linux permissions: the owner can write, everyone can read |

   Two names can confuse you here. `welcome.txt` is the real file name. `welcome` is only the nickname that Terraform uses. The full nickname, `local_file.welcome`, is called the resource **address**.

4. Prepare the project:
   ```bash
   terraform init
   ```
   This downloads the `local` plug-in. It needs an internet connection.
   **What you should see** (shortened):
   ```text
   Initializing provider plugins...
   - Finding hashicorp/local versions matching "~> 2.5"...
   - Installing hashicorp/local v2.9.1...
   - Installed hashicorp/local v2.9.1 (signed by HashiCorp)

   Terraform has been successfully initialized!
   ```
5. Look at what appeared, including hidden files:
   ```bash
   ls -a
   ```
   **What you should see**: two new names.
   - `.terraform/` is a folder with the downloaded plug-in. You can always delete it and run `init` again. Do not put it in git.
   - `.terraform.lock.hcl` is a small text file with the exact plug-in version. **Do** put it in git, so that your colleagues get the same version.

6. Ask for a preview:
   ```bash
   terraform plan
   ```
   **What you should see** (shortened):
   ```text
   Terraform will perform the following actions:

     # local_file.welcome will be created
     + resource "local_file" "welcome" {
         + content              = <<-EOT
               Hello from Terraform
           EOT
         + content_md5          = (known after apply)
         + directory_permission = "0777"
         + file_permission      = "0644"
         + filename             = "./welcome.txt"
         + id                   = (known after apply)
       }

   Plan: 1 to add, 0 to change, 0 to destroy.
   ```
   **How to read it**: every `+` means "this will be new". The last line is the summary. Nothing has happened yet. Run `ls` and you will see that `welcome.txt` does not exist.

7. Do it for real:
   ```bash
   terraform apply
   ```
   Terraform shows the same plan again and asks a question. Type `yes` in full and press Enter. Any other answer cancels.
   **What you should see at the end**:
   ```text
   local_file.welcome: Creating...
   local_file.welcome: Creation complete after 0s [id=...]

   Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
   ```
8. Check the real world:
   ```bash
   cat welcome.txt
   ```
   **What you should see**: `Hello from Terraform`.

🎉 You have created infrastructure from code. It is a small thing, and the steps are the same for a big thing.

### 6.3 Run it again, and then break it

1. Apply again without changing anything:
   ```bash
   terraform apply
   ```
   **What you should see**: `No changes. Your infrastructure matches the configuration.` This is idempotence.
2. Now pretend that a colleague deletes the file by hand:
   ```bash
   rm welcome.txt
   ```
3. Ask Terraform what it thinks:
   ```bash
   terraform plan
   ```
   **What you should see**: `Plan: 1 to add, 0 to change, 0 to destroy.` Terraform looked in its notebook, checked reality, and saw that the file was missing.
4. Repair it:
   ```bash
   terraform apply
   ```
   Type `yes`. The file is back.

Reality moved away from the code, and Terraform noticed. This difference is called **drift**. Lesson 0026 returns to it.

### 6.4 Project 2: run a web server with Docker

Now something more useful: a container that shows a web page.

1. Make sure Docker is running:
   ```bash
   docker ps
   ```
   **What you should see**: a header line, maybe with some containers below it. If you see an error, start Docker first.
2. Create a second folder:
   ```bash
   mkdir ~/tf-lab/02-web
   ```
3. Go into it:
   ```bash
   cd ~/tf-lab/02-web
   ```
4. Create `variables.tf` with `nano variables.tf`:
   ```hcl
   variable "container_name" {
     description = "Name of the web container"
     type        = string
     default     = "shop-web"
   }

   variable "host_port" {
     description = "Port on your laptop that opens the web page"
     type        = number
     default     = 8088

     validation {
       condition     = var.host_port >= 1024 && var.host_port <= 65535
       error_message = "Choose a port between 1024 and 65535."
     }
   }
   ```

   **Line by line:**

   | Line | Meaning |
   | :--- | :--- |
   | `variable "container_name" {` | Create an input with this name |
   | `description = ...` | A note for humans |
   | `type = string` | The value must be text |
   | `default = "shop-web"` | Used when nobody gives another value |
   | `type = number` | The value must be a number |
   | `validation {` | A rule that Terraform checks before it does anything |
   | `condition = ...` | The rule. `var.host_port` reads the value. `&&` means "and" |
   | `error_message = ...` | What the user sees when the rule is broken |

5. Create `main.tf` with `nano main.tf`:
   ```hcl
   terraform {
     required_providers {
       docker = {
         source  = "kreuzwerker/docker"
         version = "~> 4.0"
       }
     }
   }

   provider "docker" {}

   resource "docker_image" "nginx" {
     name         = "nginx:1.28-alpine"
     keep_locally = true
   }

   resource "docker_container" "web" {
     name    = var.container_name
     image   = docker_image.nginx.image_id
     restart = "no"

     ports {
       internal = 80
       external = var.host_port
     }
   }
   ```

   **Line by line:**

   | Line | Meaning |
   | :--- | :--- |
   | `source = "kreuzwerker/docker"` | The Docker plug-in. It is made by the community, not by HashiCorp |
   | `version = "~> 4.0"` | Any 4.x version |
   | `provider "docker" {}` | Connect to Docker with the normal settings. Empty braces mean "use the defaults" |
   | `resource "docker_image" "nginx" {` | I want this image on my laptop. nginx is a popular web server |
   | `name = "nginx:1.28-alpine"` | Image name and tag. `alpine` is a small Linux |
   | `keep_locally = true` | When we destroy the project, keep the downloaded image |
   | `resource "docker_container" "web" {` | I want one container. Its nickname is `web` |
   | `name = var.container_name` | Take the name from the variable |
   | `image = docker_image.nginx.image_id` | Use the image from the block above. This creates the order: image first |
   | `restart = "no"` | Docker should not restart it automatically |
   | `ports {` | A block inside a block: the port settings |
   | `internal = 80` | nginx listens on port 80 inside the container |
   | `external = var.host_port` | This port on your laptop leads to it |

6. Create `outputs.tf` with `nano outputs.tf`:
   ```hcl
   output "url" {
     description = "Open this address in your browser"
     value       = "http://localhost:${var.host_port}"
   }
   ```
   `value` is what Terraform shows at the end. `${...}` puts a value inside a text.

7. Clean up the layout of your files:
   ```bash
   terraform fmt
   ```
   **What you should see**: the names of files it tidied, or nothing if they were already tidy. It only changes spaces.
8. Download the Docker plug-in:
   ```bash
   terraform init
   ```
   **What you should see**: `Terraform has been successfully initialized!`
9. Check for typing errors:
   ```bash
   terraform validate
   ```
   **What you should see**: `Success! The configuration is valid.`
10. Preview:
    ```bash
    terraform plan
    ```
    **What you should see**: a longer list, because a container has many settings. Look only at the last lines:
    ```text
    Plan: 2 to add, 0 to change, 0 to destroy.

    Changes to Outputs:
      + url = "http://localhost:8088"
    ```
    Two things will be added: the image and the container.
11. Apply it and type `yes`:
    ```bash
    terraform apply
    ```
    **What you should see at the end**:
    ```text
    Apply complete! Resources: 2 added, 0 changed, 0 destroyed.

    Outputs:

    url = "http://localhost:8088"
    ```
12. Visit the page:
    ```bash
    curl -I http://localhost:8088
    ```
    **What you should see**: a first line with `200 OK`. You can also open the address in your browser and see "Welcome to nginx!".
    **If you were too fast** and see `connection reset` or `empty reply`: nginx is still starting. Wait a few seconds and try again.

### 6.5 Change something: three kinds of change

Now you will see the most important symbols in a plan. We only use `terraform plan` here. **Only look. Do not apply any of these changes.** The next steps expect the container as it is.

**Change A: a gentle change.** In `main.tf`, change `restart = "no"` to `restart = "unless-stopped"`. Then run:

```bash
terraform plan
```

**What you should see** (shortened):

```text
  # docker_container.web will be updated in-place
  ~ resource "docker_container" "web" {
        name    = "shop-web"
      ~ restart = "no" -> "unless-stopped"
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

`~` means "change it while it keeps running". The arrow shows old value, then new value. Now change the line back to `restart = "no"`.

**Change B: a change that replaces.** Use a different port, this time from the command line:

```bash
terraform plan -var host_port=8099
```

**What you should see** (shortened):

```text
  # docker_container.web must be replaced
-/+ resource "docker_container" "web" {
      ~ id   = "3f1c..." -> (known after apply)
        name = "shop-web"

      ~ ports {
          ~ external = 8088 -> 8099 # forces replacement
            internal = 80
        }
    }

Plan: 1 to add, 0 to change, 1 to destroy.
```

`-/+` means "delete the old one, then create a new one". Docker cannot change the port of an existing container, so Terraform must make a new one. For a web page this costs a second. **For a database this could cost all your data.** Always look for the words `forces replacement`. Only look. Do not apply this one.

**Change C: a change that is refused.** Try a bad port:

```bash
terraform plan -var host_port=80
```

**What you should see**: an error with your own message, `Choose a port between 1024 and 65535.` Nothing was touched. Your validation rule protected you.

### 6.6 Clean up

⚠️ `destroy` deletes everything this project manages. In a lab that is what we want. In a real project, stop and read the plan slowly.
There is no undo. The code can create the things again, but it cannot bring back the data that was in them.

1. In `~/tf-lab/02-web`, run:
   ```bash
   terraform destroy
   ```
   **What you should see**: a plan full of `-` signs, then `Plan: 0 to add, 0 to change, 2 to destroy.` Type `yes`.
2. Check that the container is gone:
   ```bash
   docker ps -a | grep shop-web
   ```
   **What you should see**: no output.
3. Go back to the first project:
   ```bash
   cd ~/tf-lab/01-file
   ```
4. Destroy it too:
   ```bash
   terraform destroy
   ```

### 6.7 Read along: the same idea in a cloud

📖 **Do not run this.** It needs a paid account. Read it and notice how much you already understand.

```hcl
provider "aws" {
  region = "eu-central-1"
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }
}

resource "aws_instance" "shop_api" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"

  tags = {
    Name = "shop-api"
  }
}

output "shop_api_ip" {
  value = aws_instance.shop_api.private_ip
}
```

| Line | Meaning |
| :--- | :--- |
| `provider "aws"` | Talk to AWS |
| `region = "eu-central-1"` | Use the data centres in Frankfurt |
| `data "aws_ami" "ubuntu"` | A **data source**: it *reads* something that already exists. It creates nothing. Here it looks up an operating system image |
| `most_recent = true` | If many match, take the newest |
| `owners = [...]` | Only accept images published by this account. This number is the public account of Canonical, the maker of Ubuntu |
| `filter { ... }` | Only images whose name matches this pattern |
| `resource "aws_instance" "shop_api"` | One virtual server |
| `ami = data.aws_ami.ubuntu.id` | Use the image that was found above |
| `instance_type = "t3.micro"` | A small size of server |
| `tags = {...}` | Labels, so that humans can find it |
| `output "shop_api_ip"` | Show its private address at the end |

There is no password in this file. Terraform finds the cloud login in environment variables or in a login tool. **Never type a cloud key into a `.tf` file.** Lesson 0027 explains how to handle secrets.

---

## 7. Reading a Plan Line by Line

This is the most valuable skill in the lesson. Here is a plan with a bit of everything:

```text
docker_image.nginx: Refreshing state... [id=sha256:9d2f...]        ← 1
docker_container.web: Refreshing state... [id=3f1c...]

Terraform used the selected providers to generate the following
execution plan. Resource actions are indicated with the following
symbols:                                                           ← 2
  ~ update in-place
-/+ destroy and then create replacement
  - destroy

Terraform will perform the following actions:

  # docker_container.web must be replaced                          ← 3
-/+ resource "docker_container" "web" {
      ~ id      = "3f1c..." -> (known after apply)                 ← 4
        name    = "shop-web"                                       ← 5
      ~ image   = "sha256:9d2f..." -> "sha256:77ab..." # forces replacement  ← 6
        # (18 unchanged attributes hidden)                         ← 7
    }

  # docker_network.old will be destroyed                           ← 8
  # (because docker_network.old is not in configuration)
  - resource "docker_network" "old" {
      - name = "old-net" -> null
    }

Plan: 1 to add, 0 to change, 2 to destroy.                         ← 9
```

| Mark | What it tells you |
| :--- | :--- |
| 1 | Terraform is asking the real system: "Is this still as I remember it?" |
| 2 | A legend that explains the symbols used in this plan |
| 3 | A comment line with the resource address and the decision, in words. **Read all of these first** |
| 4 | Old value, then new value. `(known after apply)` means "Docker will decide this, so I cannot tell you yet" |
| 5 | No symbol: this value stays the same |
| 6 | **`# forces replacement`** is the reason for the delete. It is always on the guilty line |
| 7 | Terraform hides lines that do not change |
| 8 | Something will be deleted, and the reason: it is no longer in your files. `-> null` means "to nothing" |
| 9 | The summary. A replacement counts once as "add" and once as "destroy". That is why destroy is 2 here |

### The symbols

| Symbol | Meaning | How careful? |
| :--- | :--- | :--- |
| `+` | Create | Calm |
| `~` | Change in place | Read it |
| `-` | Destroy | **Stop. Do you want this?** |
| `-/+` | Destroy first, then create | **Stop. There will be a gap** |
| `+/-` | Create first, then destroy | Safer, still read it |
| `<=` | Read a data source | Calm |

### A 20-second routine for every plan

1. Look at the last line. Is "to destroy" zero?
2. If it is not zero, find every line that starts with `#` and says `destroyed` or `replaced`.
3. For each `replaced`, find `# forces replacement`. Ask: "Does this thing hold data?"
4. Ask: "Is this what I expected from my change?" If you changed one line and the plan touches nine things, stop and find out why.

---

## 8. What Can You Change?

### Ways to give a value to a variable

You can set the same variable in several places. If you do, the lower rows in this table win over the higher rows.

| Way | Example | Good for |
| :--- | :--- | :--- |
| Default in the file | `default = 8088` | A normal value |
| Environment variable | `export TF_VAR_host_port=8090` | Automation, and secrets |
| File `terraform.tfvars` | `host_port = 8091` | The values of one environment. It loads automatically |
| File `*.auto.tfvars` | `host_port = 8092` | Several value files that load automatically |
| Command line | `-var host_port=8093` or `-var-file=dev.tfvars` | Quick tests |

If there is no default and no value, Terraform stops and asks you to type one.

### Types you will use

| Type | Example |
| :--- | :--- |
| `string` | `"shop-web"` |
| `number` | `8088` |
| `bool` | `true` or `false` |
| `list(string)` | `["cart", "search"]` |
| `map(string)` | `{ team = "payments", env = "dev" }` |
| `object({...})` | `{ name = "cart", port = 8081 }` with a fixed shape |
| `set(string)` | Like a list, but without order and without doubles (Lesson 0027) |
| `tuple([string, number])` | A list with a fixed length, where each place has its own type |
| `any` | Anything. This is also the result when you write no type. Better: always write one, so that mistakes are found early |

### Pieces of the language

Everything that gives a value is called an **expression**. You have already used three kinds: a plain value (`8088`), a reference (`var.host_port`) and a value inside a text (`"port ${var.host_port}"`).

For a text with several lines there is a special form, called a **heredoc**:

```hcl
content = <<-EOT
  first line
  second line
EOT
```

`<<-EOT` means "the text starts here". `EOT` alone on a line means "it ends here". The small `-` lets you indent the lines for beauty.

Terraform also has many built-in **functions**, for example `upper("abc")`. You can try them without any danger. Type `terraform console`, then type an expression and press Enter. It shows the result and changes nothing. Leave with `exit`.

Nobody knows all resources and settings by heart. People with ten years of experience have the provider's documentation open all day. Looking things up is part of the job.

(You may also meet files that end in `.tf.json`. That is Terraform code written as JSON, usually made by a program.)

### Version rules

| Rule | Accepts |
| :--- | :--- |
| `"4.7.0"` | Only this version |
| `">= 4.0"` | 4.0 and everything newer, also 5.0. Risky |
| `"~> 4.0"` | Any 4.x, but not 5.0. A good default |
| `"~> 4.7.0"` | Only 4.7.x |

The first number of a version changes when old files may stop working. That is why we stop before the next first number.

The same is true for Terraform itself. Its makers promise that code written for one 1.x version keeps working with later 1.x versions.

Still, decide yourself *when* you upgrade. The same code should give the same result today and in one year. Three things need a version rule: Terraform itself, every provider and every module. You write the first one like this:

```hcl
terraform {
  required_version = ">= 1.9.0, < 2.0.0"
}
```

Then an upgrade is a small change in git that a colleague can see, and you try it in dev first.

Two helpers for teams:

- A **version manager** such as `tfenv` or `tenv` installs several Terraform versions next to each other. A small file called `.terraform-version` in the folder says which one to use.
- The lock file `.terraform.lock.hcl` also holds a **checksum** of each plug-in. That is a fingerprint. If somebody swaps the plug-in for a bad one, the fingerprint is wrong and `init` stops. The file may only know the fingerprints for your own type of computer. If colleagues use another system, `terraform providers lock` can add theirs.

### Useful options

| Option | Effect |
| :--- | :--- |
| `terraform plan -out=my.tfplan` | Save the plan to a file |
| `terraform apply my.tfplan` | Do exactly that saved plan. It does not ask "yes?" again |
| `terraform apply -auto-approve` | Skip the question. Fine in a lab. Dangerous by hand in production |
| `terraform init -upgrade` | Look for newer plug-ins inside your version rule |
| `terraform output -raw url` | Print one output without quotes |

Outputs are also useful for scripts. A script can apply, read the address with `terraform output -raw url`, and ask that address with `curl`. This is a quick first test that the thing really works.

---

## 9. Troubleshooting: Three Stories

### Story 1: "Cannot connect to the Docker daemon"

1. **Symptom**: `terraform plan` stops with a message that it cannot connect to Docker.
2. **Gather**: run `docker ps`.
   - If this also fails, Docker is not running. Start it.
   - If this works, Docker runs, but Terraform looks in the wrong place.
3. **Think**: Docker listens on a special file called a **socket**. The provider looks at `/var/run/docker.sock`. Some installs, such as Docker Desktop, use another place.
4. **Test**: run `docker context ls`. The line with `*` is active. The column `DOCKER ENDPOINT` shows the real place.
5. **Fix**: tell the provider, using the endpoint you saw:
   ```hcl
   provider "docker" {
     host = "unix:///home/you/.docker/desktop/docker.sock"
   }
   ```
   If the message says `permission denied`, your user may not use Docker yet. Lesson 0003 covers that.

### Story 2: "The plan was fine, but apply failed"

1. **Symptom**: the plan says `1 to add`. Then apply says something like: `Conflict. The container name "/shop-web" is already in use`.
2. **Gather**: run `docker ps -a | grep shop-web`. A container with that name exists.
3. **Think**: you, or a colleague, started it by hand. It is not in Terraform's notebook, so the plan could not know about it.
4. **Lesson**: a plan checks your files, the notebook, and the things *in* the notebook. It does not search the whole world for name conflicts. **A good plan can still fail.**
5. **Fix**: choose one.
   - Remove the old container, if you are sure nobody needs it: `docker rm -f shop-web`.
   - Use another name: `terraform apply -var container_name=shop-web-2`.
   - Bring the existing thing under Terraform's care. This is called **import**, and Lesson 0026 shows it.

What if an apply fails in the middle? Do not panic. Terraform writes down what it finished. Fix the cause and run `apply` again. It continues with what is missing.

### Story 3: "I removed three lines and it wants to delete my container"

1. **Symptom**: you tidied `main.tf`. The plan now says `docker_container.web will be destroyed (because docker_container.web is not in configuration)`.
2. **Think**: in a declarative file, "not written" means "should not exist".
3. **Fix**: you have not applied yet, so nothing is lost. Put the lines back and plan again.
4. **Another version of this story**: you renamed `"web"` to `"frontend"`. Terraform sees one thing that disappeared and one new thing. It plans a delete and a create. Lesson 0027 shows how to rename safely with a `moved` block.

### If you see X, look at Y

| What you see | Where to look |
| :--- | :--- |
| `Could not load plugin` or `Inconsistent dependency lock file` | Run `terraform init` |
| `Failed to query available provider packages` | Internet, proxy, or a wrong `source` |
| `hashicorp/docker` not found | You forgot the `required_providers` block. Without it Terraform guesses the publisher `hashicorp` |
| `Unsupported argument` | A typing error in a setting name, or the wrong plug-in version |
| `Reference to undeclared input variable` | The variable is not in `variables.tf`, or its name is spelled differently |
| `port is already allocated` | Another program uses that port. Choose another `host_port` |

> #### 🔎 Going deeper (optional, skip on first read): no access to the registry
>
> In some countries and company networks, the HashiCorp download servers are blocked. `terraform init` then fails with a timeout or a "403 Forbidden".
>
> Terraform can download plug-ins from another server, called a **provider mirror**. You set it once in the file `~/.terraformrc`, in a block called `provider_installation` with a `network_mirror` inside. Your company may already run one, in the same way that it may run a mirror for container images (Lesson 0006 explains registry mirrors). OpenTofu uses its own registry, `registry.opentofu.org`, which may be reachable when the other one is not.

---

## 10. Key Callouts

### ⚠️ Exam Alert

For the HashiCorp Terraform Associate exam, remember these points:

- `terraform plan` does not change real infrastructure.
- `terraform fmt` fixes layout. `terraform validate` checks the grammar and the types. Neither one talks to your cloud to create something.
- `.terraform.lock.hcl` belongs in git. The `.terraform/` folder does not.
- `~> 4.0` allows 4.9 but not 5.0. `~> 4.7.0` allows 4.7.9 but not 4.8.
- A `resource` creates and manages. A `data` block only reads.

### 🧠 Retrieval Practice

Close the lesson and answer from memory. Then check.

1. What are the four main commands, in order?
2. What does `-/+` mean, and why should it make you stop?
3. Why is it safe to run `apply` twice?

### ⚡ Common Mistake

Reading only the last line of the plan, or not reading it at all. Everyone does this after a week, because most plans are boring. The one dangerous plan looks almost the same as the boring ones. Use the 20-second routine every time.

### 📋 Key Concept

**You describe the result. Terraform finds the difference and closes it.** If it is in the file, it should exist. If it is not in the file, and Terraform made it, it should go away.

### 💡 Pro Tip

Save the plan, read it, and apply that exact plan:

1. `terraform plan -out=my.tfplan`
2. `terraform show my.tfplan` lets you read it again.
3. `terraform apply my.tfplan`

If somebody else applied a change in between, Terraform refuses your old plan and says it is `stale`. That is good. Plan files can contain secrets, so do not put them in git.

### 🔬 Hands-On Exercise

In `~/tf-lab/02-web`, show your own web page.

1. Add this block inside the `docker_container` resource, below `ports`:
   ```hcl
   upload {
     file    = "/usr/share/nginx/html/index.html"
     content = "<h1>My first Terraform page</h1>\n"
   }
   ```
   `upload` puts a file into the container. `file` is the path inside the container. `content` is the text.
2. Run `terraform plan`.
   **What you should see**: two resources to add if you destroyed the lab, or one replacement if it is still running.
3. Run `terraform apply` and type `yes`.
4. Run `curl http://localhost:8088`.
   **What you should see**: `<h1>My first Terraform page</h1>`.
5. Run `terraform destroy` when you are done.

---

## 11. Cheat Sheet

| Goal | Command |
| :--- | :--- |
| Check the version | `terraform version` |
| Prepare a folder, download plug-ins | `terraform init` |
| Tidy the layout | `terraform fmt` |
| Check for typing errors | `terraform validate` |
| Preview | `terraform plan` |
| Preview with another value | `terraform plan -var host_port=8099` |
| Save a plan | `terraform plan -out=my.tfplan` |
| Do it | `terraform apply` |
| Do a saved plan | `terraform apply my.tfplan` |
| Show all outputs | `terraform output` |
| List what Terraform manages here | `terraform state list` |
| Delete everything in this project | `terraform destroy` |

| Write this | To get this |
| :--- | :--- |
| `var.host_port` | The value of a variable |
| `docker_image.nginx.image_id` | A value from another resource |
| `data.aws_ami.ubuntu.id` | A value from a data source |
| `"http://localhost:${var.host_port}"` | A value inside a text |
| `path.module` | The folder of the current `.tf` file |
| `terraform console` | A safe place to try expressions |

**What goes in git?**

| File | In git? |
| :--- | :--- |
| `*.tf` | Yes |
| `.terraform.lock.hcl` | Yes |
| `.terraform/` | No |
| `terraform.tfstate` and its backup | **Never** (Lesson 0026 explains why) |
| `*.tfplan` | No |
| `*.tfvars` with secrets | **Never** |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Explain "declarative" to a friend who does not work with computers.
2. What does a provider do?
3. What is the difference between a `resource` and a `data` source?
4. Why does the order of blocks in `main.tf` not matter?

### B. Command Practice (predict before running)

1. You applied project 2. You run `terraform apply` again without changing anything. What do you expect to see?
2. You change only the text of an `output`. How many resources will the plan add, change or destroy?
3. You run `terraform plan` in a new folder where you never ran `init`. What happens?

### C. Output Reading

```text
  # docker_container.db must be replaced
-/+ resource "docker_container" "db" {
      ~ id   = "a81e..." -> (known after apply)
      ~ name = "orders-db" -> "orders-database" # forces replacement
        # (20 unchanged attributes hidden)
    }

Plan: 1 to add, 0 to change, 1 to destroy.
```

1. What did the author change?
2. What will happen to the running database container?
3. What question must you ask before you type `yes`?

### D. Troubleshooting Scenario

Your colleague clones the project from git and runs `terraform plan`. They see an error that says the provider plug-in is not installed. On your laptop it works.

- **Hint 1**: Which folder is not in git?
- **Hint 2**: Which command creates it?

### E. Practical Challenge

Create a third project, `~/tf-lab/03-two-pages`, that:

1. Runs two nginx containers, `cart` on port 8081 and `search` on port 8082.
2. Shows a different text on each page.
3. Prints both addresses as outputs.

You may copy the container block and change it. Lesson 0027 shows how to avoid the copying.

### F. Competency Checklist

- [ ] I can explain why infrastructure as code is better than clicking.
- [ ] I can say which tool fits: Terraform, Ansible, Docker or Kubernetes.
- [ ] I can write a provider, a resource, a variable and an output.
- [ ] I can run `init`, `plan`, `apply` and `destroy`, and explain each one.
- [ ] I can find `forces replacement` in a plan and explain the risk.
- [ ] I know which files must never go into git.

### Multiple-Choice Assessment

#### Question 1
Your plan ends with `Plan: 1 to add, 0 to change, 1 to destroy.` You changed one setting. What is the best next step?
- A) Type `yes`. One added and one destroyed means nothing changes in total.
- B) Find the line with `# forces replacement` and check whether the thing holds data.
- C) Run `terraform init` again.
- D) Delete the state file and start again.

#### Question 2
You need to install and configure a package on 20 servers that already exist. Which tool fits best?
- A) Terraform
- B) Kubernetes
- C) Ansible
- D) `terraform fmt`

#### Question 3
What does `version = "~> 4.0"` allow?
- A) Only version 4.0
- B) Any version from 4.0 up, including 5.0
- C) Any 4.x version, but not 5.0
- D) Any version below 4.0

#### Question 4
You delete a resource block from `main.tf` and run `apply`. What does Terraform do?
- A) It ignores the thing and leaves it running.
- B) It deletes the real thing, after you say yes.
- C) It shows an error.
- D) It writes the block again.

---

## Answer Key

### Section A
1. One good answer: "I say what I want, not how to do it. Like telling a taxi driver the address, instead of every turn."
2. It translates between Terraform and one system. It turns "create a container" into the right API calls for Docker.
3. A `resource` is created, changed and deleted by Terraform. A `data` source only reads something that already exists.
4. Terraform reads all `.tf` files first. Then it works out the order from the links between resources.

### Section B
1. `No changes. Your infrastructure matches the configuration.` The wish and reality are already the same.
2. Zero of each. An output is not a resource. The plan shows a section called `Changes to Outputs`.
3. An error that tells you to run `terraform init`. The plug-in is not there yet.

### Section C
1. The name of the container: `orders-db` became `orders-database`.
2. It will be deleted, and a new container will be created. There will be a gap without a database.
3. "Where is the data?" If the data is only inside the container, it will be lost. If it is in a volume (Lesson 0003), it can survive.

### Section D
The folder `.terraform/` holds the plug-ins, and it is not in git. That is correct. Your colleague runs `terraform init` once, and then the plan works. The lock file, which *is* in git, makes sure they get the same version.

### Section E
One possible `main.tf` (the `terraform` and `provider` blocks are the same as in project 2):

```hcl
resource "docker_image" "nginx" {
  name         = "nginx:1.28-alpine"
  keep_locally = true
}

resource "docker_container" "cart" {
  name  = "cart"
  image = docker_image.nginx.image_id
  ports {
    internal = 80
    external = 8081
  }
  upload {
    file    = "/usr/share/nginx/html/index.html"
    content = "cart page\n"
  }
}

resource "docker_container" "search" {
  name  = "search"
  image = docker_image.nginx.image_id
  ports {
    internal = 80
    external = 8082
  }
  upload {
    file    = "/usr/share/nginx/html/index.html"
    content = "search page\n"
  }
}

output "cart_url" {
  value = "http://localhost:8081"
}

output "search_url" {
  value = "http://localhost:8082"
}
```

Check it with `curl http://localhost:8081` and `curl http://localhost:8082`. Then run `terraform destroy`.

### Multiple-Choice Answers

**Question 1: B**
- **Why B is right**: "1 add, 1 destroy" after one change usually means a replacement. The guilty line has the words `# forces replacement`. If the thing holds data, you must know where that data lives.
- **Why A is wrong**: the old thing is deleted with everything inside it. The new one starts empty.
- **Why C is wrong**: `init` downloads plug-ins. It does not change this decision.
- **Why D is wrong**: without the state, Terraform forgets what it created. That makes things much worse.

**Question 2: C**
- **Why C is right**: Ansible is made for setting up software on existing servers.
- **Why A is wrong**: Terraform is good at creating the servers and weak at working inside them.
- **Why B is wrong**: Kubernetes runs containers. It does not install packages on your servers.
- **Why D is wrong**: `fmt` only tidies the layout of Terraform files.

**Question 3: C**
- **Why C is right**: `~>` lets the last written number grow. In `4.0`, the last number is `0`, so 4.1 and 4.9 are fine. 5.0 is not.
- **Why A is wrong**: that would be `"4.0"` or `"= 4.0"`.
- **Why B is wrong**: that would be `">= 4.0"`.
- **Why D is wrong**: that would be `"< 4.0"`.

**Question 4: B**
- **Why B is right**: the thing is in the state, but no longer in the files. So Terraform plans to delete it, and asks first.
- **Why A is wrong**: Terraform remembers it in the state file.
- **Why C is wrong**: removing a block is a normal and valid change.
- **Why D is wrong**: Terraform never writes your `.tf` files during an apply.

---

## Where to go next

Go to **Lesson 0026: Terraform State, Modules and Environments**. You will open the notebook that Terraform keeps, share it safely with a team, and stop copying blocks.

## Further reading

- Yevgeniy Brikman, *Terraform: Up & Running*, 3rd edition (2022), Chapter 1 "Why Terraform" and Chapter 2 "Getting Started with Terraform". The examples there use AWS.
- Terraform documentation: `https://developer.hashicorp.com/terraform/docs`
- OpenTofu documentation: `https://opentofu.org/docs/`
