# Lesson 0001: Start Here — What DevOps Is and How Software Ships

Welcome. This is the first page of a 40-lesson book.

You do not need any DevOps experience to start. You need a laptop, some curiosity, and patience with yourself.
Every expert you will ever meet was once confused by the same words that may confuse you today.

---

## Before you start

**After this lesson you will be able to:**

* Say in your own words what DevOps is, and what problem it solves.
* Follow one small change from a laptop all the way to real users.
* Save, inspect and undo a change with a tool called Git.
* Ship a tiny web page, break it on purpose, and bring the good version back.
* Pick a path through this book that fits your goal.

**Lessons to read first:** none. This is the start.

**What you need today:** a laptop, a web browser, and a terminal (a window where you type commands). If you have never
opened a terminal, that is fine. Section 6 shows how. Lesson 0002 teaches it slowly.

**How to split it:**

* **First sitting:** Sections 1 and 2, and Section 3 up to the end of "The journey of one change". Then the lab, 6.1 to 6.6.
* **Second sitting:** the rest of Section 3 without the 🔎 blocks, then 6.7 to 6.10, and Section 7.
* **Third sitting:** Sections 8 to 12.
* Sections 4 and 5 are for looking things up. Read them when you want to choose a path.

**Do you prefer to try first?** Do 6.1 to 6.6 now. Then come back to Section 1. Both ways are fine.

### New words in this lesson

Do not memorise this table. Read it once, then come back when a word feels blurry.

| Word | Plain meaning |
| :--- | :--- |
| **Software / app** | A set of instructions that a computer follows to do something useful |
| **Code** | The text that people write to make software |
| **Server** | A computer whose job is to answer requests from other computers |
| **Service** | A program that keeps running and answers requests, such as "log this user in" |
| **Deploy** | Put a version of the software on a server and start it |
| **Release** | Let users use the new version |
| **Production ("prod")** | The place where real users use the software |
| **Development (Dev)** | The work of writing software |
| **Operations (Ops)** | The work of keeping software running |
| **Version control** | A tool that remembers every saved change to your files |
| **Git** | The most common version control tool |
| **Commit** | One saved change in Git, with a message that explains it |
| **Repository ("repo")** | A folder whose history Git remembers |
| **Pipeline** | A row of automatic steps that check a change and deliver it |
| **Rollback** | Go back to the last version that worked |
| **Outage** | A period when users cannot use the software |
| **Cloud** | Computers that you rent over the internet |
| **PaaS / IaaS** | Renting a finished platform for your code / renting plain servers and networks |

---

## 1. What Is It?

### A story first

Imagine a small bakery.

One person bakes the bread. Another person runs the shop. The baker is praised for new recipes. The shopkeeper is
praised for calm days with no complaints.

One Friday the baker sends out a new kind of bread at the busiest hour. Nobody told the shopkeeper. It has no price tag.
Some customers are allergic to an ingredient, and nobody knows which one. The shop is in trouble.

The baker says: "My bread is fine. It was good in my kitchen."
The shopkeeper says: "No more new bread on Fridays. Better, no more new bread."

Both people are good at their job. Both want the bakery to do well. The problem is the wall between them.

Software companies had the same wall.

* **Developers** write the software. They are asked to change things quickly.
* **Operations people** keep the software running. They are asked to keep things stable.

A change can break something. So one group pushes for change, and the other group is paid to fear it.

### The plain meaning

**DevOps** is a way of working where building software and running software are one shared job.

The name comes from two words: **Dev**elopment and **Op**eration**s**.

In practice it means three things:

1. **Shared responsibility.** The people who write the software also care about how it runs.
2. **Small, frequent changes.** A small change is easy to check and easy to undo.
3. **Automation.** A computer does the boring, repeated steps. It does them the same way every time.

### Where did the wall come from?

The wall had a good reason once. Operations work was physical work. People bought computers, carried them into a cold room
and connected cables. That is a different job from writing code, so it was a different team.

Then **cloud** companies appeared. The **cloud** means renting computers over the internet, by the hour. Now a new server is
one request from a program. Much of the old hardware work became software work, and the line between the two jobs became
thin. Today most developers need some operations skill, and most administrators need to read and write some code. Nobody
needs to know everything.

Delivering software also means more than copying files. The software must keep working when a disk breaks, when ten times
more customers arrive, and when somebody attacks it. All of this is part of the shared job.

People often describe DevOps with four words. The first letters spell **CAMS**:

* **Culture:** people help each other instead of blaming each other.
* **Automation:** the computer does the repeated steps.
* **Measurement:** you use numbers to see what works.
* **Sharing:** knowledge, tools and responsibility belong to everyone.

### What DevOps is not

* DevOps is **not one tool**. Docker, Kubernetes and Terraform are tools that help. You can own all of them and still
  have the wall.
* DevOps is **not only a job title**. Companies do hire "DevOps engineers". The job is real. But one person cannot be the
  whole idea.
* DevOps is **not "no operations"**. Someone still has to look after the servers. DevOps changes how that work is done.

### A related word: SRE

You will also hear **SRE**. It means **Site Reliability Engineering**.

Google began using this name in the early 2000s. The idea is to give the operations job to people who write software. When
they see a manual task that repeats, they write a program to do it.

An easy way to hold both words:

* **DevOps** is the broad idea: build and run together, in small safe steps.
* **SRE** is one detailed way to do it, with numbers for "how reliable is reliable enough".

Lessons 0034 and 0035 teach SRE. You do not need it yet.

---

## 2. Why Do We Use It?

### A release day without DevOps

Picture a company that ships a new version every three months.

* 400 changes are collected into one big release.
* On release night, a person copies files to the servers by hand, following a long document.
* Step 23 is missing from the document, because the person who knew it is on holiday.
* The site stops working. Which of the 400 changes did it? Nobody can tell.
* The team stays all night. Everyone is now more afraid of the next release.

So the next release is delayed. More changes pile up. The next night is worse. The fear feeds itself. Some well-known companies
once had to stop all new features for months, only to repair the way they release.

### The same company, working in small steps

* Each change is small. It ships on its own, perhaps the same day.
* A computer tests every change before a user can see it.
* A computer does the deploy. No step is forgotten.
* When something breaks, only one small change is new. It is easy to find and quick to undo.

| Question | Without DevOps habits | With DevOps habits |
| :--- | :--- | :--- |
| How big is a release? | Hundreds of changes | One or a few changes |
| Who does the deploy? | A person with a checklist | An automatic pipeline |
| How do you find the cause of a break? | Guess among hundreds | Look at the last small change |
| How do you undo it? | Hope and a long night | One known command |
| How do people feel? | Afraid of Friday | Mostly bored, in a good way |

This surprises many people: **shipping more often can be safer than shipping rarely**. It is safer because each step is
smaller. Think about stairs. Many small steps are easier than one jump from the roof.

### How do you know it is working? Four numbers

A long-running research programme called **DORA** (DevOps Research and Assessment) studies software teams. It is known for
four measurements. You can remember them as two questions.

**How fast do we ship?**

1. **Deployment frequency** — how often do we put changes in production?
2. **Lead time for changes** — how long from "the change is saved" to "users have it"?

**How safely do we ship?**

3. **Change failure rate** — out of all deploys, how many cause a problem that needs a fix?
4. **Recovery time** — when a deploy breaks something, how long until users are fine again?

A team that improves only the first two is fast and careless. A team that watches only the last two may become afraid to
move. You need both pairs. The research keeps finding that good teams do well on all of them together.
The distance is large. The best teams are not a little faster than the weakest. They are many times faster, and they also
break less.

These four are the classic set. Newer reports add to them and group them in other ways. The two questions stay useful.

### When should you avoid the heavy tools?

The habits help everyone, even one person with one website. The heavy tools do not.

Do **not** start with a large Kubernetes cluster when:

* You have one small app and a few users. One server, or a hosting service, is enough.
* Nobody on the team has time to look after the tools.
* You want the tool because it is famous, and cannot name the problem it solves.

Every tool you add must also be learned, updated and repaired. Add a tool when the pain it removes is bigger than the
pain it brings.

---

## 3. How Does It Work?

### Meet our example company: Paloma

This book uses one example company from start to finish. Its name is **Paloma**.

Paloma is a "buy now, pay later" online shop. Inside the company, the shop is simply called **Mart**. A customer buys a phone today and
pays for it in parts over a few months.

That is why many names in this book start with `mart-`.

Paloma's software is not one big program. It is several small programs that talk to each other. Each one is a **service**.
Each service has one main job.

| Name in the book | What it does, in plain words |
| :--- | :--- |
| `mart-panel` | The web pages people see and click |
| `mart-auth` | Checks who you are when you log in |
| `mart-sales` | Handles shops, products and orders |
| `mart-banking` | Records payments |
| `mart-profit` | Works out fees and shares of a sale |
| `mart-pay-connector` | Talks to partner companies outside Paloma |
| `mart-notify` | Sends messages to customers |

Some exercises use other made-up names, such as `mart-checkout` or `shop-api`. They are only for practice.

You will also meet names of places and tools. A short list, so they do not scare you later:

| Name | What it is | Where it is taught |
| :--- | :--- | :--- |
| `knode-01` to `knode-06` | Six servers that work as one team (a **cluster**) | Lesson 0005 |
| `mart-app` | A labelled area inside the cluster where Paloma's services live | Lesson 0004 |
| `mart-lab` | A small practice cluster at Paloma | Lesson 0011 |
| `store-pg` | Paloma's database, using a program called PostgreSQL | Lessons 0015 and 0023 |
| **NATS** | A message carrier between services | Lesson 0023 |
| **APISIX** | The front door that sends web requests to the right service | Lesson 0010 |
| **ArgoCD** | A tool that keeps the cluster equal to what is written in Git | Lesson 0014 |

> **Important:** you cannot reach Paloma's servers, and you do not need to. Everything you must practise can be done on
> your own laptop. Steps that need a company cluster are there to **read along**.

### The journey of one change

Let us follow one small change. A developer at Paloma notices a mistake. A page says "Pay in 40 parts". It should say
"Pay in 4 parts".

How does the fix travel from one laptop to every customer?

```
  LAPTOP            SHARED CODE         AUTOMATIC CHECKS        STORE OF BUILDS
+-----------+      +-------------+      +----------------+      +--------------+
| 1. Edit   |      | 3. Review   |      | 4. Test        |      | 6. Keep the  |
| 2. Commit | ---> |   (a second | ---> | 5. Build a     | ---> |    package   |
|   (save)  |      |    person)  |      |    package     |      |  (registry)  |
+-----------+      +-------------+      +----------------+      +------+-------+
      ^                                                                |
      |                                                                v
+-----+-----------+      +----------------+      +-------------------------------+
| 10. Learn, fix, |      | 9. Watch       |      | 7. Deploy to the servers      |
|     or go back  | <--- |   (monitoring) | <--- | 8. Users get the new version  |
+-----------------+      +----------------+      +-------------------------------+
```

**How to read this picture:** start at the top left, and follow the arrows. The path goes right, then down, then back left,
and returns to the laptop. It is a loop, not a line. What you learn at the end becomes the next change.

Now the same journey, one step at a time.

**Step 1 — Edit.** The developer opens the code on a laptop and changes `40` to `4`. They look at the page on their own
machine. It looks right.

**Step 2 — Commit.** They save the change with **Git**. Git stores what changed, who changed it, when, and a short message
that says why. This saved change is a **commit**. You will make your first one in Section 6.

**Step 3 — Review.** The commit is **pushed** (uploaded) to a shared place where the whole team keeps the code. GitHub and
GitLab are two well-known ones. The developer asks for the change to be accepted. This request is called a **pull
request** on GitHub and a **merge request** on GitLab. A second person reads it. Two pairs of eyes catch more mistakes.

**Step 4 — Test.** A computer notices the new change by itself. It runs **automated tests**. These are small programs that
check the software still does what it should. Doing this for every change is called **Continuous Integration**, or **CI**.

**Step 5 — Build.** The computer packs the service with everything it needs to run. In this book the package is a
**container image**. Think of a sealed lunch box: the food, the spoon and the sauce are all inside. (Lesson 0003 explains
this.)

**Step 6 — Store.** The package gets a label, such as `mart-panel:a1b2c3d`. It goes to a store called a **registry**. The
label says exactly which code is inside.

**Step 7 — Deploy.** The servers are told: "please run version `a1b2c3d` now". At Paloma this is a one-line change in a
file that is also kept in Git. A tool called ArgoCD sees the new line and updates the cluster. (Lesson 0014 explains
this.) Doing the steps from tests to "ready to ship" automatically is called **Continuous Delivery**, or **CD**.

**Step 8 — Users get it.** The servers start the new version beside the old one. When the new one says "I am ready", it
begins to receive customers. Then the old one is stopped. Users do not notice. This is called a **rolling update**. You
will do one yourself in Lesson 0004.

**Step 9 — Watch.** The team looks at simple signals. Are pages loading? Are there more errors than an hour ago? This is
**monitoring**.

**Step 10 — Learn, fix, or go back.** If all is well, the work is done. If errors rise, the team goes back to the previous
version first, and studies the problem second. Going back is a **rollback**.

Here is the same loop as a drawing with fewer words:

```mermaid
flowchart LR
    A["Edit on laptop"] --> B["Commit in Git"]
    B --> C["Review by a person"]
    C --> D["Tests run (CI)"]
    D --> E["Build the package"]
    E --> F["Store in registry"]
    F --> G["Deploy to servers"]
    G --> H["Users use it"]
    H --> I["Monitoring"]
    I -->|"healthy"| A
    I -->|"errors rise"| J["Roll back"]
    J --> A
```

**In words:** the change moves through eight boxes from left to right. Monitoring then decides what happens next. If the
change is healthy, you go back to editing and make the next change. If errors rise, you roll back first, then edit.

👉 **Now try 6.1 to 6.6.** You make this journey yourself, in a very small form. Then come back here.

### The ideas under the journey

Five ideas appear again and again in this book. If you understand these, the tools will make sense.

**1. Write it down as text.**
Instructions in someone's head disappear when that person sleeps. Text in Git does not. We write down the app, the steps to
build it, and the servers it runs on. Networks, databases, settings, tests, alarms and even the documentation can be text in
Git too. Then all of them get a history, a review and an undo. Writing servers and networks as text is called **Infrastructure as Code** (Lesson
0025).

**2. Say what you want, not every step.**
In a taxi you say "to the train station". You do not say "turn left, now brake". Many DevOps tools work like this. You
describe the result you want. The tool works out the steps, and repeats them if something drifts away. This style is called
**declarative**. (Lesson 0004 shows it.)

**3. Build once, move the same package.**
The package that passed the tests must be the same package that users get. If you rebuild it for production, you are
shipping something nobody tested.

**4. Make every change easy to undo.**
You will make mistakes. Everyone does. A team is not safe because it makes no mistakes. It is safe because a mistake is
small, seen quickly, and undone quickly. (👉 **Now try 6.7 and 6.8.** You ship a mistake and take it back.)

**5. Look at facts, not feelings.**
"It seems slow" starts a debate. "Half of the requests took longer than two seconds since 14:05" starts a repair.

### Environments: rehearse before the show

An **environment** is one complete place to run the software. Most companies have more than one.

| Environment | Who uses it | If it breaks |
| :--- | :--- | :--- |
| **Local** | You, on your laptop | Nobody else notices |
| **Development ("dev")** | The team, to try work together | A few colleagues wait |
| **Staging** | The team, as a dress rehearsal | Embarrassing, but users are fine |
| **Production ("prod")** | Real customers | Real people are hurt, and money may be lost |

A theatre does not show a play for the first time in front of a paying audience. It rehearses. Environments are the
rehearsals. Small companies may have only local and production, and that is a normal place to begin.

### Where does the software run?

In the lab of this lesson the web page runs on your own laptop. For real customers that is a bad place. A laptop is switched
off at night. It runs many other programs, and each of them can have a security hole. Your colleagues cannot repair it. So
customers get a **server**: a computer that is always on, does only this job, and is locked down.

There are two ways to get servers:

* **Your own servers** ("on premises"). You buy machines and look after the building, the power, the cooling and the repairs.
* **The cloud.** You rent, and you pay for what you use.

Why do most new projects choose the cloud? Imagine that you need ten servers on a normal day, and fifty on one sale day. If you buy, you must buy fifty, and forty of them sleep all year. If you rent, you take forty more for one day.

A new server also comes in minutes and not in weeks. The provider repairs the hardware, and offers ready services such as databases. And do not think that your own cellar is automatically safer. A large provider can pay for more guards, checks and data centres than almost any other company.

In the cloud you can rent at two levels. Think of dinner. You can order a finished meal, or you can rent a kitchen.

* **PaaS** (platform as a service) is the finished meal. You hand over your code. The platform gives you servers, a web
  address, encryption and logs. It works in minutes. But you cannot look inside, so a strange fault is hard to find. And you
  can only do what the platform allows.
* **IaaS** (infrastructure as a service) is the kitchen. You rent plain servers, disks and networks, and build the rest
  yourself. You control everything, and you also have all the work.

Not every seller offers the same. Some only rent simple servers, often at a good price. Some specialise in delivering
pictures and files quickly all over the world. The largest offer hundreds of services.

| Choose | When |
| :--- | :--- |
| **PaaS** | A new idea, a small company, a side project. Stay there as long as it fits |
| **IaaS** | Very much traffic, many teams, strict rules, or a need to look inside |
| **Your own servers** | You already have them and they work well. The load is the same every day. You move huge amounts of data. Or a law asks for it |
| **A mix** ("hybrid") | You are moving step by step, or some programs fit better in one place |

Customers never ask how you run your servers. So spend as little effort on this as your real needs allow.

> **A common worry: "What if the provider raises the price, and we cannot leave?"** This is called **lock-in**. Some teams
> therefore avoid every special service of their provider and build everything themselves. That costs months for sure, to
> save some time in a move that may never come. Usually it is better to use the good services, and to choose a provider with
> a fair history.

### 🔎 Going deeper (optional, skip on first read)

**How companies usually grow into these tools.** Few teams begin with everything. A common path looks like this:

1. One server. A person sets it up by hand.
2. The database moves to its own server. Code goes into version control. Tests start to run automatically.
3. Several servers share the traffic. They move into a private network. Someone adds monitoring and backups.
4. Extra copies of data are added, so pages load faster.
5. Separate environments appear. Deploys become automatic. Passwords and stored data are protected properly.
6. The big program is split into services. Servers are described as code.
7. The services need better ways to find each other, to trust each other, and to be observed.
8. There is so much data that separate systems analyse it, and services send each other streams of events.
9. The company works from several data centres, and a special team builds an internal platform for all developers.

Most companies are happy somewhere in the first three steps for a long time. That is not a failure. It is good judgment.
Copying the tools of a giant company, without having its problems, gives you its costs and none of its benefits. Think of medicine: take the smallest dose that helps.

Real companies do not follow this list exactly. Steps mix and change places. So the best quality of a system is that it is
easy to change.

**Continuous delivery and continuous deployment.** Both are shortened to CD, which confuses people.

* Continuous **delivery**: every good change is *ready* to go to production. A person presses the button.
* Continuous **deployment**: every good change goes to production *without* a button.

**Deploy and release are different.** You can deploy a new feature switched off. The code is on the server, but users
cannot see it. Later you switch it on. The switch is called a **feature flag** or **feature toggle**. Lesson 0013 and
Lesson 0033 come back to this.

### 🔎 Going deeper (optional, skip on first read): where is all this going?

Nobody knows the future. But some directions are visible.

**Fewer things to look after.** First companies bought servers. Then they shared one server between several virtual machines. Then came containers. With **serverless**, you hand over a function, and the provider starts it when somebody calls. In each step you give up some control, and lose a whole group of worries.

The direction seems to be: "Here is my program, please run it." We are not there yet. Even with serverless you still think about networks, databases and regions. And it is not a straight road. Some companies went back from the cloud to their own servers, and had good reasons.

**A platform for the team.** In a larger company, developers rarely use Kubernetes or the cloud directly. They use an **internal developer platform**: a web page or a small tool that creates everything for a new program in some minutes. The repository, the pipeline, the environments, the database with backups, the dashboards. Safe settings are already chosen.

Building this is called **platform engineering**. The difficult part is the balance. A platform with one fixed way does not fit everybody. A platform with a thousand options is as hard as the tools below it. A good answer is one easy standard way, with a door for special cases.

**Help from AI.** Programs such as ChatGPT and Claude, called **language models**, can write code, explain an error and suggest a command. How much faster this makes a team is still debated, and studies disagree. For operations work, know the weak points:

* It can invent things: an option that does not exist, or a source that nobody wrote. It sounds equally sure in both cases.
* Almost the same question can bring a different answer tomorrow.
* You often cannot see where an answer comes from: from an expert, or from a hobby project.

So treat the answer like a merge request from a stranger. Read it, understand it, and test it in a safe place. That is one more reason to learn the basics in this book. These tools are strong in another job: reading. "What changed yesterday before the errors began?" "How is this cluster set up?" They can also notice patterns in logs. But look at the rules of your company first. Logs contain private data, and not every tool may see them.

**Text that does more.** Some runbooks (written steps for a problem) can now run their own commands and show the result on the same page. And some tools read your program and work out which database and which network it needs.

**Safe from the beginning.** Many tools are still open when you install them, and you must close them yourself. This is slowly changing. Lesson 0037 is about security.

One thing will stay. Software is never finished. It is more like a garden than like a building: somebody has to look after it for as long as people use it.

---

## 4. Decision Tree

Two decisions matter at the start. The first is about you.

### Which reading path is right for me?

```
What is your main goal?
|
+-- "I am new. I want the full picture."
|       --> Path A: read 0001 to 0035 in order, then 0036-0040.
|
+-- "My job uses Kubernetes and I feel lost."
|       --> Path B: 0001-0012, then 0018 and 0019, then 0013-0015.
|
+-- "I write code. I want to ship it myself."
|       --> Path C: 0001-0004, 0013, 0014, 0021, 0024.
|
+-- "I must manage cloud servers with code."
|       --> Path D: 0001-0003, 0013, 0025-0027.
|
+-- "I look after data, or systems that must not fail."
        --> Path E: 0001-0004, 0023, 0028-0036, 0039, 0040.
```

**In words:** find the sentence that sounds most like you, and follow its arrow. If two fit, choose Path A. You can change
your path at any time.

### How much tooling does my project need?

```
Do real users depend on the project?
|
+-- No  --> Use Git. Run it on your laptop. Stop here for now.
|
+-- Yes --> Is it one small app that a hosting service can run?
            |
            +-- Yes --> Use Git + automatic tests + the hosting service.
            |
            +-- No  --> Do you have many services, or many servers?
                        |
                        +-- No  --> Containers on one or two servers can be enough.
                        |
                        +-- Yes --> An orchestrator such as Kubernetes may be worth its cost.
```

**In words:** begin at the top and answer honestly for today, not for the company you may become. An **orchestrator** is a
program that places and repairs many containers across many servers. You will meet one in Lesson 0004.

---

## 5. Tradeoffs

A **tradeoff** means: to gain one thing, you give up some of another. There is no choice without a cost. This book has a
tradeoff table in most lessons, because this thinking is what separates a senior engineer from a copier of commands.

| Choice | What you gain | What you pay |
| :--- | :--- | :--- |
| **Many small releases** | Easy to check, find and undo | You must automate tests and deploys |
| **Few big releases** | Less setup work at the beginning | Every release is risky and slow to repair |
| **Rent a hosting platform** | Very quick start, little to maintain | Less control. The bill may grow |
| **Run your own servers** | Full control | You repair everything, also at night |
| **Many small services** | Teams can work separately | More network calls, more to watch |
| **One larger app** | Simple to run and understand | Teams can get in each other's way |
| **Strict checks before a release** | Fewer bad changes reach users | Each change takes longer |

### Fast or safe?

People often think they must pick one. In practice, the same habits help both: small changes, automatic checks, quick undo.

There is one real limit. **Perfect reliability costs too much.** If you never want a failure, you must never change
anything, and then nobody gets improvements. Good teams agree on "reliable enough", and use the room that is left to
improve the product. Lesson 0034 turns this into a number.

---

## 6. Commands and Hands-On: Ship Your First Change

You will now do the whole journey in miniature. Your laptop will play both parts: the developer's machine and the server.

By the end you will have shipped a page, broken it, and rolled it back. That is the heart of this job.

### 6.1 Open a terminal

A **terminal** is a window where you type a command, press **Enter**, and read the answer.

* **Linux:** open the app named Terminal, or a similar name.
* **macOS:** press Command + Space, type `Terminal`, press Enter.
* **Windows:** install **WSL** (Windows Subsystem for Linux). It gives you a real Linux inside Windows. Microsoft's page
  "Install WSL" shows the steps. Then open the app named Ubuntu. Use that window for every lesson.

Commands in this book look like this:

```bash
pwd
```

Type the text, then press Enter. This one asks: "which folder am I in?"

**What you should see:** a path, such as `/home/sam` or `/Users/sam`. Your own name will be there.

> **If you see `command not found`:** you probably made a typing mistake, or the tool is not installed. It is the most common
> message in this whole trade. It does not mean you broke anything.

### 6.2 Check the two tools for today

**Step 1.** Ask Git for its version.

```bash
git --version
```

**What you should see:** a line such as `git version 2.50.1`. Your number may be different, and that is fine.

If it is missing, install it. On Ubuntu or WSL, use `sudo apt install git`. (`sudo` means "do this as the administrator".
It will ask for your password. Nothing appears while you type a password. That is normal.) On macOS, running `git` offers
to install it.

**Step 2.** Ask Python for its version. We use it only as a tiny web server. You do not need to know Python.

```bash
python3 --version
```

**What you should see:** a line such as `Python 3.12.3`. On Ubuntu, if it is missing, use `sudo apt install python3`.

### 6.3 Make two folders

One folder is "the developer's laptop". The other is "the server".

**Step 1.** Go to your home folder.

```bash
cd ~
```

`cd` means "change directory". A **directory** is another word for folder. `~` means "my home folder".

**What you should see:** nothing. In a terminal, silence usually means success.

**Step 2.** Create the folder for code.

```bash
mkdir -p devops-lab/0001/code
```

`mkdir` means "make directory". `-p` also creates the folders above it if they do not exist.

**Step 3.** Create the folder that plays the server.

```bash
mkdir -p devops-lab/0001/live
```

**Step 4.** Go into the code folder.

```bash
cd ~/devops-lab/0001/code
```

**Step 5.** Check where you are.

```bash
pwd
```

**What you should see:** a path that ends with `/devops-lab/0001/code`.

### 6.4 Write the first version

**Step 1.** Open a new file in a small text editor called `nano`.

```bash
nano index.html
```

**Step 2.** Type these two lines.

```html
<h1>Paloma demo shop</h1>
<p>Pay for your order in 4 parts.</p>
```

This is **HTML**, the language of web pages. `<h1>` is a big heading. `<p>` is a paragraph.

**Step 3.** Save and leave. Press **Ctrl + O**, then **Enter** to save. Press **Ctrl + X** to leave.

**Step 4.** Print the file to check it.

```bash
cat index.html
```

**What you should see:** the two lines you typed.

### 6.5 Save it in Git

**Step 1.** Tell Git who you are. You do this only once per computer. Use any name and email you like.

```bash
git config --global user.name "Sam Learner"
```

```bash
git config --global user.email "sam@example.com"
```

**What you should see:** nothing.

**Step 2.** Ask Git to remember the history of this folder.

```bash
git init -b main
```

`init` means "begin". `-b main` names the first line of history `main`. Such a line of history is called a **branch**.

**What you should see:** `Initialized empty Git repository in ...`

**Step 3.** Ask Git what it sees.

```bash
git status
```

**What you should see:** a part named `Untracked files:` with `index.html` below it. **Untracked** means "I can see this
file, but nobody asked me to remember it yet".

**Step 4.** Choose the file for the next save.

```bash
git add index.html
```

**Step 5.** Save it, with a message.

```bash
git commit -m "Add first shop page"
```

**What you should see:** something like this. Your code of letters and numbers will be different.

```
[main (root-commit) 3f2a9c1] Add first shop page
 1 file changed, 2 insertions(+)
 create mode 100644 index.html
```

`3f2a9c1` is the short name of this commit. Git makes it from the content. It is called the **commit hash**. Nobody expects
you to remember one.

> **Why two steps, `add` and then `commit`?** Think of a parcel. `git add` puts an item in the box. `git commit` closes the
> box and writes the label. You can add three files, leave out a fourth, and then close the box.

### 6.6 Deploy it

**Step 1.** Copy the page to the "server".

```bash
cp index.html ../live/index.html
```

`cp` means copy. `..` means "the folder above this one".

You have done a **deploy**. Real deploys have more steps, but the idea is the same: put a known version in the place where
it runs.

**Step 2.** Start the server.

```bash
python3 -m http.server 8080 --directory ../live
```

This starts a tiny web server. `8080` is the **port**, a numbered door on your computer (Lesson 0002 explains ports).
`--directory ../live` says which folder to show.

**What you should see:** `Serving HTTP on 0.0.0.0 port 8080 ...`

If you see `Address already in use`, another program uses this door. Take `8088` instead of `8080`, here and in the browser.

The terminal now looks frozen. It is not. The server is running and holds this window. Leave it open.

**Step 3.** Open your browser and visit this address:

```
http://localhost:8080
```

`localhost` means "this same computer".

**What you should see:** a page with the heading "Paloma demo shop" and "Pay for your order in 4 parts."

Look at the terminal again. There is a new line with `"GET / HTTP/1.1" 200`. The server wrote it when your browser asked
for the page. Such a line is a **log line**. `200` means "OK". Congratulations, you are already reading logs.

### 6.7 Ship a bad change

**Step 1.** Open a **second** terminal window. Go to the code folder.

```bash
cd ~/devops-lab/0001/code
```

**Step 2.** Edit the page.

```bash
nano index.html
```

Change `4 parts` to `40 parts`. Save with Ctrl + O and Enter. Leave with Ctrl + X.

**Step 3.** Ask Git what is different.

```bash
git diff
```

**What you should see:** a line in red that begins with `-` (the old text), and a line in green that begins with `+` (the
new text). If nothing appears, the file is not saved yet. Go back to step 2. Section 7 explains this output line by line. If the screen shows `(END)`, press `q` to leave.

**Step 4.** Save the change. The `-a` switch means: include every changed file that Git already tracks. A brand-new file still
needs `git add` first.

```bash
git commit -a -m "Change number of payment parts"
```

**Step 5.** Deploy it.

```bash
cp index.html ../live/index.html
```

**Step 6.** Reload the page in your browser.

**What you should see:** "Pay for your order in 40 parts."

Oh no. Customers can now see this. Congratulations again: you have caused your first **incident**, and it was free.

### 6.8 Roll it back

Do not panic, and do not start to edit in a hurry. First look, then go back to the version that worked.

**Step 1.** Look at the history.

```bash
git log --oneline
```

**What you should see:** two lines, with the newest on top. If there is only one line, the save from 6.7, step 4 is missing. Do it first. Otherwise the next step
would undo your first page.

```
8d41e07 (HEAD -> main) Change number of payment parts
3f2a9c1 Add first shop page
```

`HEAD` means "you are here".

**Step 2.** Undo the last commit.

```bash
git revert --no-edit HEAD
```

`revert` makes a **new** commit that does the opposite of the bad one. It does not erase history. `--no-edit` accepts the
standard message.

**What you should see:** a line that contains `Revert "Change number of payment parts"`.

**Step 3.** Check the file.

```bash
cat index.html
```

**What you should see:** `4 parts` is back.

**Step 4.** Deploy the good version.

```bash
cp index.html ../live/index.html
```

**Step 5.** Reload the browser.

**What you should see:** "Pay for your order in 4 parts."

The customers are fine again. Notice what you did **not** do. You did not delete the evidence. The history still shows the
bad change, and the moment you undid it. Later, the team can read it and ask: "which check would have caught this?"

### 6.9 Clean up

**Step 1.** Go to the first terminal, where the server runs. Press **Ctrl + C**.

**What you should see:** `Keyboard interrupt received, exiting.`

Ctrl + C means "please stop the program in this window". You will use it often.

**Step 2.** Keep the folder `devops-lab`. You will use it in the next lessons.

### 6.10 What did we just practise?

| In this mini-lab | In a real company |
| :--- | :--- |
| `nano index.html` | A developer edits the code |
| `git commit` | The same command |
| You looked at the page yourself | Automated tests and a reviewer look |
| `cp ... ../live/` | A pipeline and a tool such as ArgoCD deploy |
| Reloading the browser | Monitoring looks, all day long |
| `git revert` and copy again | A rollback |

The tools in later lessons are bigger. The journey is the same.

---

## 7. Output Line by Line: Reading a `git diff`

You will read differences between two versions almost every day. Let us read one slowly. This is what `git diff` prints
after the edit in 6.7. The codes will be different for you.

```diff
diff --git a/index.html b/index.html
index 5b1c2aa..e09f3d7 100644
--- a/index.html
+++ b/index.html
@@ -1,2 +1,2 @@
 <h1>Paloma demo shop</h1>
-<p>Pay for your order in 4 parts.</p>
+<p>Pay for your order in 40 parts.</p>
```

| Line | What it means |
| :--- | :--- |
| `diff --git a/index.html b/index.html` | "I compare two versions of `index.html`." `a` is the old one, `b` is the new one |
| `index 5b1c2aa..e09f3d7 100644` | Internal names of the two contents, and the file type. You can skip this line |
| `--- a/index.html` | Lines that begin with `-` come from the old version |
| `+++ b/index.html` | Lines that begin with `+` come from the new version |
| `@@ -1,2 +1,2 @@` | Where we are. Old version: begin at line 1, show 2 lines. New version: the same |
| ` <h1>Paloma demo shop</h1>` | Begins with a space: this line did not change. It is shown to help you find the place |
| `-<p>... in 4 parts.</p>` | This line was removed |
| `+<p>... in 40 parts.</p>` | This line was added |

Git has no sign for "changed". A changed line is shown as one removed line and one added line.

**A habit worth more than any tool:** read your own diff before every commit. The `40` was visible right there, for the
price of ten seconds.

### Reading a `git log` entry

```bash
git log
```

This prints the full history. One entry looks like this:

```
commit 8d41e07c5b0f6f2a4f0f3f1f7f5d9b6a1c2e3d44
Author: Sam Learner <sam@example.com>
Date:   Tue Mar 3 10:24:11 2026 +0100

    Change number of payment parts
```

* **commit** — the full hash. The short form `8d41e07` is its first letters and numbers.
* **Author** — who made the change. It is there so you can ask a question, not so you can blame someone.
* **Date** — when it was made, with the time zone.
* **The message** — why. "Change number of payment parts" is weak, because it does not say *why*. "Try 40 parts, asked for by
  the sales team" gives a reason. It would help a tired colleague much more.

Press `q` to leave the list.

---

## 8. What Can You Change?

### In the mini-lab

| What | How | What happens if it is wrong |
| :--- | :--- | :--- |
| The port | Replace `8080` with another number, such as `8090` | `Address already in use` means another program has this door. Choose another number |
| The folder shown | Change the text after `--directory` | You see the wrong files, or an error page |
| The first branch name | The word after `-b` in `git init` | Nothing breaks. `main` is the common choice today |
| Your name in Git | `git config --global user.name` | Old commits keep the old name. New commits use the new one |

### Your lab for the rest of the book

You do **not** need to install everything today. Install each tool when its lesson asks for it. An unused tool only gives
you something to worry about.

| Tool | What it is for | First needed in | How to check it |
| :--- | :--- | :--- | :--- |
| **Git** | Remember changes | 0001 | `git --version` |
| **curl** | Ask a web server a question from the terminal | 0002 | `curl --version` |
| **Docker** | Build and run containers | 0003 | `docker version` |
| **kubectl** | Talk to Kubernetes | 0004 | `kubectl version --client` |
| **kind** | A small Kubernetes cluster inside Docker | 0004 | `kind version` |
| **Helm** | Install packaged apps in Kubernetes | 0014 | `helm version` |
| **Terraform** (or **OpenTofu**) | Describe servers as text | 0025 | `terraform version` |

All of these can be used for free on your own laptop for learning. A laptop with 8 GB of memory can do the exercises if you
close other heavy programs. With 16 GB it is more comfortable.

### How the 40 lessons fit together

| Part | Lessons | What you gain |
| :--- | :--- | :--- |
| **1. First steps** | 0001 DevOps, 0002 Linux and networks, 0003 containers, 0004 first Kubernetes app | You can run an app four different ways and explain the difference |
| **2. Kubernetes in depth** | 0005 architecture, 0006 images, 0007 workloads, 0008 storage, 0009 services, 0010 ingress, 0011 security, 0012 scheduling | You understand what happens inside a cluster, and why |
| **3. Delivery and care** | 0013 CI/CD, 0014 Helm, GitOps and observability, 0015 cluster life and disaster recovery | You can ship changes safely and recover from trouble |
| **4. Daily commands** | 0016 grep, 0017 curl, 0018-0019 kubectl, 0020 Docker and Swarm, 0021 Git, 0022 GitOps tools, 0023 data tools, 0024 writing manifests | Your hands become quick and calm |
| **5. Infrastructure as code** | 0025 first steps, 0026 state and modules, 0027 teamwork | You can describe servers as text |
| **6. Data** | 0028 how databases store data, 0029 copies and splits, 0030 transactions, 0031 batches and streams | You know what can go wrong with data, and what protects it |
| **7. Reliability** | 0032 stability, 0033 deployment and capacity, 0034 SRE, 0035 incidents | You can design for bad days and handle them kindly |
| **8. Going further** | 0036 very large systems, 0037 security, 0038 architecture and teams, 0039 the future of data systems, 0040 SRE teams and launches | You see the big picture: scale, safety, people and change |

Parts 2 and 6 are the hardest. If one of those lessons feels too heavy, read only the easy parts and move on. You can
return with fresh eyes.

Lessons 0001 to 0035 are the **main road**. Part 8 is for later. Its lessons are long, so read them in small pieces and in any
order. Two of them also fit earlier: 0037 after Lesson 0011, and 0039 directly after Lesson 0031.

---

## 9. Troubleshooting

Troubleshooting is a skill. You can learn it, and you are not expected to be born with it.

The calm method is always the same:

1. **Read the whole message.** The useful part is often in the last line.
2. **Ask what changed.** Most problems begin right after a change.
3. **Make one guess** and check it. Test one thing at a time.
4. **Undo first if users are hurt.** Study the cause after that.

### Story 1: "I changed the file, but the page is still old"

You edited `index.html`, saved it, and reloaded the browser. The old text is still there.

**What went wrong for almost everyone once:** you changed the code, but you did not deploy it. The server shows the folder
`live`. You edited the folder `code`.

**How to check:**

1. Print the file on the "server".

   ```bash
   cat ~/devops-lab/0001/live/index.html
   ```

2. If the old text is there, copy the new file again (step 5 in Section 6.7).
3. If the new text is there, the browser is showing a saved copy. Such a copy is a **cache**. Reload with **Ctrl + Shift + R**
   (Command + Shift + R on a Mac).

**What it teaches:** always ask "which version is running *right now*?" In real companies this same question solves a
surprising number of incidents.

### Story 2: `Address already in use`

You start the web server and get a long error that ends with `OSError: [Errno 98] Address already in use`. On macOS the
number is different, but the words are the same.

**What it means:** two programs cannot listen at the same numbered door. Something already uses port 8080. Often it is your
own server from an hour ago, in a forgotten window.

**How to fix it:**

1. Look for the old terminal window and press Ctrl + C there.
2. If you cannot find it, use another door. First go to the `code` folder, because the next command counts from there:

   ```bash
   cd ~/devops-lab/0001/code
   ```

3. Start the server on port 8090:

   ```bash
   python3 -m http.server 8090 --directory ../live
   ```

4. Visit `http://localhost:8090`.

**What it teaches:** the last line of a long error is usually the one to read first.

### Story 3: "Everything is broken and I am afraid to touch it"

You typed several Git commands. Now nothing looks right.

**First, breathe.** Work that you have committed is very hard to lose. This is the reason to commit often.

1. Ask Git where you are. This changes nothing.

   ```bash
   git status
   ```

2. Read the hints. Git often prints the next command for you, in brackets.
3. If you want to throw away an edit that you have **not** committed, and return to the last commit:

   ```bash
   git restore index.html
   ```

   ⚠️ **Warning:** this deletes your uncommitted edits to that file. There is no undo for it.

4. Look at the history with `git log --oneline`, and check that your commits are there.

**What it teaches:** small, frequent commits are save points, like in a game. Lesson 0021 shows more ways to recover.

### If you see this, look there

| What you see | What it usually means | What to do |
| :--- | :--- | :--- |
| `command not found` | Typing mistake, or the tool is not installed | Check the spelling, then install it |
| `No such file or directory` | You are in another folder than you think | `pwd`, then `ls` to list the files |
| `fatal: not a git repository` | This folder has no Git history | `cd` into the right folder |
| `nothing to commit, working tree clean` | Git has already saved everything | Nothing. This is good news |
| `Please tell me who you are` | Git does not know your name | Do step 1 of Section 6.5 |
| Browser says it cannot connect | The server is not running | Start it again and leave its window open |

---

## 10. Callouts

These six boxes appear in every lesson. Each one has a purpose.

### ⚠️ Exam Alert

Interviews and exams like these points:

* DevOps is a **way of working**. It is not one tool, and not only a team name.
* **CI** checks every change automatically. **CD** gets every good change ready to ship, or ships it.
* The four DORA measurements are deployment frequency, lead time, change failure rate and recovery time.
* **Deploy** is not the same as **release**.

### 🧠 Retrieval Practice

Close this page. Answer from memory. Trying to remember is what makes knowledge stick, even when you get it wrong.

1. What was the wall between Dev and Ops made of?
2. Name five steps between "I edited a file" and "a customer sees it".
3. Why can many small releases be safer than one big one?
4. What does `git revert` do to the history?

### ⚡ Common Mistake

**Learning tools without the problem they solve.** Someone copies 200 lines of configuration from the internet. It works.
A month later it breaks, and they cannot say what a single line does.

Before each new tool, finish this sentence: "Without this, the pain is ...". If you cannot finish it, read Section 2 of that
lesson again.

### 📋 Key Concept

**A change is a journey, and you are responsible for the whole of it.** The work is not finished when the code is saved. It
is finished when users have it, it works, and you can see that it works.

### 💡 Pro Tip

**Keep a "what broke" diary.** Make one text file. Each time something fails, write four lines:

```
What I saw:
What I guessed:
What it really was:
How I will notice it faster next time:
```

After a few months this file is worth more than any course. It is also the best preparation for a job interview.

### 🔬 Hands-On Exercise

Do the loop once more, without looking at Section 6:

1. Add a third line to `index.html`: `<p>Free delivery this week.</p>`
2. Read the diff.
3. Commit with a message that says *why*.
4. Deploy it, start the server, and look at it in the browser.
5. Roll it back.

If you need to look, look. Then try again tomorrow.

---

## 11. Cheat Sheet

| I want to... | Command |
| :--- | :--- |
| Know where I am | `pwd` |
| Go home | `cd ~` |
| Make a folder | `mkdir -p name` |
| Edit a file | `nano file` (Ctrl + O saves, Ctrl + X leaves) |
| Print a file | `cat file` |
| Start remembering a folder | `git init -b main` |
| See what Git sees | `git status` |
| See unsaved differences | `git diff` |
| Put a file in the next commit | `git add file` |
| Save a commit | `git commit -m "why I changed it"` |
| Read the history | `git log --oneline` |
| Undo the last commit safely | `git revert --no-edit HEAD` |
| Stop the program in this window | Ctrl + C |
| Leave a long list | `q` |

**The journey in one line:** edit → commit → review → test → build → store → deploy → watch → learn.

### How to study this book

* **One lesson at a time.** One lesson in a week is good progress. This is not a race.
* **Type the commands.** Do not paste them. Your fingers learn too, and your typing mistakes teach you to read errors.
* **Say what you expect before you press Enter.** Then compare. The surprise is where the learning is.
* **Skip the 🔎 boxes on the first read.** They will still be there.
* **Being confused is part of the work.** Mark the place, continue for one more section, then come back.
* **After each lesson, explain one idea to someone**, or to a rubber duck on your desk. If you get stuck, you have found
  what to read again.
* **The tools will change, the ideas stay.** Learn the reason behind a command. Then a new tool is only a new spelling.
* **DevOps feels hard because it has many parts**, not because one part is too hard for you. After some time the parts begin to
  connect.
* **Return after a few days.** Do the Retrieval Practice of an old lesson before you begin a new one.

---

## 12. Exercises

### A. Knowledge check

1. In one or two sentences, explain DevOps to a friend who does not work with computers.
2. What is the difference between a **commit** and a **deploy**?
3. Which two DORA measurements are about speed, and which two are about safety?
4. Why should the package that was tested be the same package that goes to production?

### B. Predict the output

Say your answer aloud before you read the key.

1. You edit `index.html`, but you do not commit. You run `git log --oneline`. Is there a new line?
2. You commit a change, but you do not copy the file to `live`. You reload the browser. What do you see?
3. You run `git revert --no-edit HEAD` once. You had 2 commits. How many do you have now?

### C. Read the output

```diff
@@ -1,3 +1,3 @@
 <h1>Paloma demo shop</h1>
-<p>Delivery in 2 days.</p>
+<p>Delivery in 2 hours.</p>
 <p>Pay for your order in 4 parts.</p>
```

1. Which line changed?
2. How many lines were not changed?
3. You are the reviewer. What would you ask the author?

### D. Troubleshooting scenario

At 10:00 Paloma deploys a new version of `mart-panel`. At 10:05 customers report blank pages. A colleague wants to read the
code for an hour to find the mistake.

1. What do you suggest doing first, and why?
2. What do you look at after the customers are fine?
3. Which of the four DORA measurements gets worse because of this event? Which one shows how well the team handled it?

### E. Practical challenge

Draw the journey of a change for something you know. It can be a school essay, a restaurant menu, or an app at your work.
Mark the step where mistakes are found today. Then mark the earliest step where they *could* be found.

### F. Competency checklist

Tick what you can do without looking. An empty box is not a failure. It is your plan for tomorrow.

- [ ] Explain DevOps without naming a tool.
- [ ] Explain why small changes are safer.
- [ ] Name the ten steps of the journey, roughly in order.
- [ ] Make a commit and read a diff.
- [ ] Roll back a bad change.
- [ ] Say what `mart-banking` and `mart-auth` do at Paloma.
- [ ] Choose a reading path.

---

### Quiz

**Question 1.** A manager says: "We bought Kubernetes, so now we do DevOps." What is the best reply?

* **A)** Yes. Kubernetes is the DevOps tool.
* **B)** Not yet. DevOps is how people build and run software together. Kubernetes can help, but it does not change habits.
* **C)** No. DevOps means that there is no operations work.
* **D)** Only if the manager also buys Docker.

**Question 2.** A team wants fewer painful releases. Which change helps most?

* **A)** Release once a year, and test for longer.
* **B)** Allow only the most senior person to deploy, by hand.
* **C)** Make each release small, test it automatically, and practise the rollback.
* **D)** Remove the tests, so that releases are quicker.

**Question 3.** A bad version is live and customers see errors. The previous version worked. What comes first?

* **A)** Find the person who wrote the bug.
* **B)** Roll back to the previous version.
* **C)** Delete the bad commit from the history.
* **D)** Restart all servers.

---

### Answer key

#### Quiz

**Question 1: B.** DevOps is a way of working. A tool can support it.

* *A is wrong* because no single tool is DevOps. A team with Kubernetes can still have the wall between Dev and Ops.
* *C is wrong* because servers still need care. DevOps shares and automates that work. It does not remove it.
* *D is wrong* for the same reason as A. Two tools are still tools.

**Question 2: C.** Small releases are easy to check and to undo. Automation makes them repeatable.

* *A is wrong* because a yearly release collects hundreds of changes. That makes the cause of a break very hard to find.
* *B is wrong* because the knowledge stays in one head, and people make mistakes in manual steps. It also stops when that
  person is ill.
* *D is wrong* because bad changes would reach users more often. The release is quicker, but the repair is not.

**Question 3: B.** Help the users first. You have a version that is known to work.

* *A is wrong* because blame does not help customers. It also teaches people to hide mistakes.
* *C is wrong* because it removes the evidence, and it does not change what runs on the servers.
* *D is wrong* because a restart starts the same bad version again.

#### Exercise A

1. One good answer: "The people who make the app and the people who keep it running work as one team. They change it in small
   steps, and let computers do the repeated work."
2. A commit saves a change in the history. A deploy puts a version in the place where it runs. You can commit without
   deploying.
3. Speed: deployment frequency and lead time. Safety: change failure rate and recovery time.
4. If you build again, something can be different: a newer library, another setting. Then users get a package that nobody
   tested.

#### Exercise B

1. No. `git log` shows only commits. Your edit is visible in `git status` and `git diff`.
2. The old page. The server reads the folder `live`, and that folder did not change.
3. Three. `revert` adds a new commit that undoes the last one. It removes nothing.

#### Exercise C

1. The delivery line. It changed from "2 days" to "2 hours".
2. Two: the heading and the payment line. They begin with a space.
3. For example: "Is '2 hours' correct? Who confirmed it?" The text is perfect HTML, so an automated test may pass. Only a
   person who knows the business can see that the promise looks strange. That is why we have both tests and reviewers.

#### Exercise D

1. Roll back first. Customers are hurt now, and the previous version is known to work. Reading code for an hour means one
   more hour of blank pages.
2. Look at what changed in the new version, and at the logs from 10:00 to the rollback. Then ask which check could have
   found it earlier, and add that check. (Lesson 0035 teaches how to do this without blame.)
3. The **change failure rate** gets worse, because one more deploy caused a problem. The **recovery time** shows how well the
   team handled it.

#### Exercise E

There is no single right answer. Good answers show a loop, not a line. They also show a mistake that is found late today and
could be found earlier. Example: a restaurant finds a wrong price when a guest complains. A second person reading the menu
before printing would find it earlier, and cheaper.

---

## Where to go next

Continue with **Lesson 0002: Linux Terminal, YAML and Network Basics**. It explains the commands you typed today, and the
words port, IP, DNS and HTTP. After it, the rest of the book is much easier to read.

## Further reading

* **Fundamentals of DevOps and Software Delivery** (Yevgeniy Brikman) — the series overview, and Part 1, "How to Deploy Your
  App". It shows the same journey with more detail, and how companies grow step by step.
* **Site Reliability Engineering** (Google) — Chapter 1, "Introduction". Read it for the story of why Dev and Ops pull in
  different directions. The rest of that book is easier after Lesson 0034.
