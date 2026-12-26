# Lesson 0013: CI/CD Pipelines From Zero

---

## Before you start

**What you will be able to do after this lesson**

* Explain what a pipeline is, and what happens between "I changed one line" and "customers use the new version".
* Run every step of a pipeline by hand on your own laptop: test, build, tag, deploy, break, roll back.
* Read a GitLab CI file line by line, and recognise the same ideas in GitHub Actions.
* Tell apart the three "C" ideas: integration, delivery and deployment.
* Choose a way to release a new version, and undo it when it goes wrong.
* Find out why a pipeline is stuck.

**Read these lessons first**

* Lesson 0001 (first steps with Git) and Lesson 0002 (terminal, YAML, networks).
* Lesson 0003 (container images and `docker build`).
* Lesson 0004 (your first app on a local `kind` cluster).
* Lessons 0005–0012 help, but you do not need to remember their details here.

**What you need on your laptop**: Docker, `kind`, `kubectl`, Git and Python 3. You installed the first three in Lessons 0003 and 0004. A free GitLab or GitHub account is optional.

On Windows, use a WSL terminal, as in the earlier lessons. On macOS, every command here works in the normal Terminal.

**How to read this lesson.** It is long, because a pipeline touches many topics. Read it in sittings:

1. **First sitting:** Sections 1, 2 and 3.1 to 3.5. Then do Stages 1 to 3 in Section 6. If this is too much for one evening, stop after 3.4.
2. **Second sitting:** Sections 3.6 to 3.9. Then do Stage 4.
3. **Third sitting:** Sections 3.10 and 3.11, then 4 and 5. Then do Stages 5 and 6.
4. **Fourth sitting:** Section 7 (the pipeline file), Section 8 (the settings) and Section 9 (the stories). Then do the exercises.

Skip every block marked "🔎 Going deeper" on your first read. The exercises do not need them.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Repository (repo)** | A folder of files whose full history is remembered by Git. |
| **Commit** | One saved change in that history. |
| **Commit SHA** | The unique ID of a commit, such as `4f9d2c7`. |
| **Merge request (MR)** | A request: "please review my change and add it to the main version". GitHub calls it a *pull request*. |
| **Build** | Turning source code into something that can run. |
| **Artifact** | A file that a build produces and that we keep, such as a container image. |
| **Pipeline** | A list of automatic steps that run after a code change. |
| **Job** | One step in a pipeline. |
| **Stage** | A group of jobs that run at the same time. |
| **Runner** | The computer (or program on a computer) that does the work of a job. |
| **CI** | Continuous Integration: everyone's changes are joined and tested often. |
| **CD** | Continuous Delivery or Continuous Deployment. Section 3.6 explains the difference. |
| **Environment** | A complete running copy of the system for one purpose, such as testing or real customers. |
| **Rollout** | Replacing the old version with the new one. |
| **Rollback** | Going back to the old version. |
| **Dependency** | A part written by others that your program needs. |
| **Lock file** | A list of the exact versions of all these parts. |

---

## 1. What Is It?

Imagine a small bakery. One baker mixes, bakes, tastes and sells the bread. It works for ten loaves a day.

Now the bakery must make a thousand loaves. One person cannot remember every step any more. So the bakery builds a production line. The dough moves past a mixer, an oven and a person who tastes a sample. If the sample tastes wrong, the line stops. No bad bread reaches the shop.

A **pipeline** is that production line for software.

* The dough is your code change.
* The machines are automatic steps.
* The tasting is testing.
* The shop is **production**, the environment that real customers use.

```
┌─────────────────────────────────────────────────────────────────────┐
│                       THE BAKERY PRODUCTION LINE                    │
│                                                                     │
│  Recipe change   ->  Mix and bake  ->  Taste a sample  ->  Shop     │
│  (code commit)       (build)           (tests)             (deploy) │
│                                                                     │
│  Bad taste? The line stops. The old bread stays on the shelf.       │
└─────────────────────────────────────────────────────────────────────┘
```

The diagram shows four stations from left to right. The important part is the last line. When a station finds a problem, the line stops, and customers keep getting the old, good version.

People call this whole idea **CI/CD**. The letters stand for *Continuous Integration* and *Continuous Delivery* (or *Deployment*). "Continuous" means "often, in small pieces", not "without a pause".

---

## 2. Why Do We Use It?

### Life without a pipeline

Paloma is the example company in this book. It is a "buy now, pay later" shop: customers buy something today and pay in parts. One of its services is `shop-api`, a small program that calculates those parts.

Suppose Paloma has no pipeline. A developer fixes a bug on a Thursday evening. Then:

1. The developer builds the program on their own laptop.
2. They forget to run the tests, because it is late.
3. They copy the program to the server by hand.
4. It crashes. The server has a different version of Python than the laptop.
5. Nobody kept the old version. There is nothing to go back to.

Nobody here was lazy or careless. Tired people forget steps. That is normal, and it happens to experts too. The problem is a process that depends on memory.

### Life with a pipeline

1. The developer sends the change to Git.
2. A machine runs the tests. It never forgets them.
3. The machine builds one container image, the same way every time.
4. The image gets a unique name, so the old one is still there.
5. The machine deploys the new image and checks that it is healthy.
6. If it is not healthy, one command brings the old image back.

### What you gain

* **Fast feedback.** You hear about a mistake in minutes, while you still remember the change.
* **Repeatable work.** The same steps run in the same order every time.
* **Small changes.** When releasing is easy, people release small pieces. A small change is easier to understand and easier to undo.
* **A record.** You can see who changed what, when, and which tests passed.

> 📋 **Key idea.** If something hurts, do it more often and in smaller pieces. One release with 100 changes is frightening. When it breaks, any of the 100 may be guilty. One release with 1 change has one suspect.

### When is a pipeline too much?

A pipeline also costs work. Somebody must write it, pay for the runner and repair it.

* For a one-day experiment that only you use, running the tests by hand is fine.
* For anything that two people change, or that customers depend on, start with a small pipeline: one test job and one build job. You can add the rest later.

---

## 3. How Does It Work?

### 3.1 The whole path in one picture

```
 You          Git server         Runner              Registry        Cluster
  │  push commit  │                 │                   │               │
  ├──────────────>│  "job waiting"  │                   │               │
  │               │<────────────────┤ asks for work     │               │
  │               │  gives the job  │                   │               │
  │               ├────────────────>│ 1. run tests      │               │
  │               │                 │ 2. build image    │               │
  │               │                 ├──────────────────>│ 3. store it   │
  │               │                 │ 4. deploy                         │
  │               │                 ├──────────────────────────────────>│
  │  green or red │<────────────────┤ 5. report result  │               │
  │<──────────────┤                 │                   │               │
```

Read the picture from top to bottom:

1. You send a commit to the **Git server**. GitLab and GitHub are Git servers with many extra tools.
2. The Git server reads the pipeline file in your repository and writes down the jobs that must run.
3. A **runner** asks "do you have work for me?" and receives a job.
4. The runner tests the code, builds an image and stores it in the **registry**. A registry is a storage server for container images (Lesson 0003).
5. The runner deploys the image and reports green (good) or red (failed).

Here is the same flow as a diagram that shows where it can stop:

```mermaid
flowchart LR
    A["Commit pushed"] --> B["Test"]
    B -->|"pass"| C["Build image"]
    B -->|"fail"| X["Stop and tell the developer"]
    C --> D["Push image to registry"]
    D --> E["Deploy to staging"]
    E -->|"healthy"| F["Deploy to production"]
    E -->|"not healthy"| X
```

In words: every box must succeed before the next one starts. Each stage looks for a reason to say *no*, like a sieve that becomes finer and finer. What comes out at the end has survived all of them. Both failure arrows lead to the same place. The pipeline stops, a person gets a message, and production does not change.

### 3.2 Everything starts with version control

**The problem.** Two people edit the same file. One saves over the other. The work is lost, and nobody knows which version is running on the server.

**The idea.** Keep all files in a system that remembers every version. That system is called **version control**. Git is the most common one.

You need four Git ideas for this lesson:

* A **commit** is one saved step, with an author, a date and a message.
* A **branch** is a separate line of work. You can experiment there without disturbing others.
* The **main branch** is the line of work that everybody agrees on. It is often named `main`.
* A **merge request** asks to join your branch into `main`. A colleague reads the change, and the pipeline tests it.

**Keep branches short.** A branch that lives for weeks drifts away from `main`. The final merge is then long and painful. Think of two teams that build one bridge from both sides of a river. If they measure for the first time on the last day, the halves will not meet.

Many teams merge small pieces at least once a day, even when the whole feature is not finished. The unfinished part sits behind a switch that is off (a *feature flag*, Section 3.10), so customers do not see it. This habit is called **trunk-based development**.

*Trunk* is another name for the main branch. It is not only for small teams. Companies with thousands of developers work in this way, because short branches touch few files, and so they rarely collide.

What belongs in the repository? Everything that is needed to build and run the program: code, tests, the `Dockerfile`, the pipeline file and the deployment YAML. Then one commit describes one complete, repeatable state.

What does **not** belong there? Passwords, tokens and private keys. Section 3.8 explains where they go. Lesson 0021 goes much further into Git.

### 3.3 Build: from code to one artifact

**The problem.** "It works on my laptop" is not enough. The server has other versions of the tools.

**The idea.** Build the program once, together with everything it needs. Then use that exact result everywhere. A container image does this well. It holds the program, the language runtime and the libraries.

The result of a build is an **artifact**. In this lesson the main artifact is a container image. Other artifacts are a test report, a `.jar` file or a compressed folder.

**Build once, deploy many times.** Do not build again for each environment. If you build one image for testing and another for production, you tested a different thing from the one you ship. Keep the image the same and change only the settings around it, such as the database address.

**Give the usual steps one name each.** How do I start this program? How do I test it? In many teams the answer is in an old text file, and half of it is wrong. Write the steps as code instead, with short, well-known names such as `start`, `test` and `package`. A tool that keeps such names is called a **build system**. Many languages bring their own, and `make` works for all of them.

A new colleague and the pipeline then use exactly the same commands, so the steps cannot get old unnoticed.

**Most of your program was written by other people.** A small shop uses ready-made parts for web pages, databases and dates. Such a part is a **library**, and for your program it is a **dependency**. Do not copy foreign code into your repository. Each library needs other libraries, and with a copy nobody notices when a repair comes out.

Write down the *name and version* and let a tool fetch it.

Two files belong to this work. The first says what you want, often a range: "version 4, any repair is fine". The second is the **lock file**. The tool writes it, and it holds the exact version of every part. Commit both. Then the pipeline installs the same parts today and in six months. Without a lock file, a build can break although nobody changed the code. Tools that you need only for testing should not go into the final image.

**What does a version number tell you?** Many projects follow **semantic versioning**: three numbers, `MAJOR.MINOR.PATCH`.

| From 1.4.2 to… | Meaning | Your work |
| :--- | :--- | :--- |
| 1.4.**3** | A repair | Usually none |
| 1.**5**.0 | Something new, and the old things still work | Usually none |
| **2**.0.0 | Something old no longer works | Read the notes, change your code |

A version below 1.0.0 promises nothing yet. And the numbers are a promise by people, so your tests must still check it.

**Update often, in small steps.** Someone who waits two years gets a mountain of changes, and perhaps an open security hole. Tools such as Renovate or Dependabot look for new versions and open a merge request for each one. The pipeline tests it, and you only decide.

### 3.4 Give every artifact its own name

**The problem.** You name every image `shop-api:latest`. Yesterday's `latest` was good. Today's `latest` is broken. You want yesterday's version back, but the name now points to the broken one.

**The idea.** Give each build a name that is never used again. The short commit SHA is perfect:

```
registry.example.com/shop/shop-api:4f9d2c7
└───────┬──────────┘ └────┬──────┘ └──┬──┘
     registry        image name      tag
```

The three parts are the storage server, the image name and the **tag**. A tag is a label on one image. This tag says "I was built from commit `4f9d2c7`". Now you can answer three questions at once: What is running? Which code is in it? What was running before?

A commit SHA is exact, but hard to remember. For a planned release, many teams give the commit a **Git tag** such as `v1.4.2` and use the same name for the image. It is easy to read, and it still leads back to one commit.

A tag that never moves is called an **immutable tag**. *Immutable* means "cannot be changed". This is a promise that your team keeps. Many registries can also enforce it with a setting.

The registry, or a signature, can also remember *which checks* an image has passed: tests, security scan, staging. Then you can make a rule: production accepts only images with all these marks.

> 🔎 **Going deeper (optional, skip on first read): tags and digests**
>
> A registry also gives every image a **digest**, such as `sha256:9b3c…`. The digest is calculated from the content. If one byte changes, the digest changes. A tag is a name that somebody can move. A digest can never point to other content.
>
> The strictest way to deploy is by digest: `shop-api@sha256:9b3c…`. Lesson 0006 explains digests, and it also explains how Kubernetes decides when to download an image again.

### 3.5 Tests: how a machine checks your work

**The problem.** A person can click through the shop after every change. That is slow and boring, so people stop doing it.

**The idea.** Write small programs that check your program. They are called **automated tests**. There are three common sizes.

**Unit tests** check one small piece alone. For `shop-api`, a unit test asks: "If I split 100 into 3 parts, do the parts still add up to 100?" No network and no database are needed. Such a test runs in milliseconds.

**Integration tests** check that several pieces work together. For example, a test starts the real web server, sends a real HTTP request and reads the answer. These tests are slower. They find mistakes that sit between the pieces.

**End-to-end tests** act like a customer. They open the shop, choose a product, pay and check the receipt. Every service must be running. They are the closest to real life. They are also the slowest, and they break most often for unimportant reasons, such as a slow network.

How many of each do you need? A common answer is the **test pyramid**:

```
                 /\
                /  \        End-to-end: few.   Slow, realistic, fragile.
               /----\
              /      \      Integration: some. Check the joins.
             /--------\
            /          \    Unit: many.        Fast, cheap, exact.
           /____________\
```

The width of each layer shows the number of tests. The bottom is wide because unit tests are cheap, and because they point directly at the broken function. The top is narrow because each end-to-end test costs minutes. Put the fast tests first in the pipeline. Then most mistakes are found in seconds.

**Code can be easy or hard to test.** A function that takes plain values and returns a plain value is easy: put something in, look at what comes out. A function that also calls a payment company is hard. The test then fails when *their* system is slow.

The usual answer is to hand such a helper in from outside. In the test you hand in a **stand-in** (a *mock*), a small fake that always gives a known answer. If a piece of code is very hard to test, that is often a sign that it does too many things at once.

**Why do we really write tests?** Not to prove that the code is right today. We write them to have the courage to change it tomorrow. In a program without tests, every change can break something in silence. So people stop touching it, and the program becomes a house where nobody dares to move a chair.

An example: somebody makes a small, harmless-looking change, and one page suddenly asks the database forty thousand times instead of once. A test that counts the questions, or a test with many users at once (a **load test**), would have shown it. Do not ask "who did this?" Ask "which check was missing?"

**How much should you test?** Tests cost time, too. Four questions help:

1. What does a mistake cost here? Payments need more tests than the colour of a button.
2. How likely is a mistake? Difficult code and code that changes often need more.
3. How much work are the tests?
4. What does it cost to have *no* tests? Remember the fear.

One trick makes programs easier to test. Keep two things apart: the part that *builds* the app, and the part that opens the port and waits for visitors. Then many tests can each build their own app at the same time, and they do not fight for one port.

If you have no tests at all, do not wait for a perfect plan. One useful test today is better than none. And write tests while the code is still fresh in your head. A year later, it is much more work.

Tools can measure the **coverage**: how much of the code runs during the tests. It shows forgotten corners. But 100 percent is not a goal. Code can run in a test without anybody checking the result.

**Test first.** Some people write the test *before* the code. They see it fail, write just enough code to make it pass, and then tidy up. This is **test-driven development** (TDD). You think about the use before the inside, so the code often becomes clearer. While you are still exploring an idea, it does not help much.

One part of it is good for everybody. **When you find a bug, first write a test that shows it.** The test fails. Then repair the bug, and the test passes. From now on, this bug cannot return unnoticed. This is called a **regression test**. Old code without tests is treated in the same way: before you change a piece, write a test for what this piece does today.

After a deployment, there is one more small test, the **smoke test**. It asks one or two very simple questions, such as "does the health page answer?" The name comes from electronics: switch it on, and see whether smoke comes out.

No set of tests proves that a program is perfect. Tests catch the mistakes that you thought of. For the rest, you need careful releases (Section 3.10) and monitoring (Lessons 0014 and 0034).

**Now try it.** Do Stages 1 to 3 in Section 6. You write a small program, test it, break it on purpose and save it in Git.

> 🔎 **Going deeper (optional, skip on first read): other checks in a pipeline**
>
> * **The compiler** is the first check in many languages. It refuses code in which the types do not fit, for example a text where a number belongs.
> * **Linting** reads code without running it and reports likely mistakes and style problems.
> * **Static analysis** goes further and looks for risky patterns, such as an SQL query that is built from user input.
> * **Dependency and image scanning** compares your libraries with public lists of known security problems. Each known problem has a **CVE** number (Common Vulnerabilities and Exposures).
> * **Flaky tests** sometimes pass and sometimes fail with the same code. Repair or remove them quickly. A team that is used to red pipelines stops looking at them.
> * **Infrastructure can be tested too.** Lesson 0027 shows this for Terraform. The same pyramid applies, but there is no true unit test for infrastructure, because the smallest check still creates something real.

### 3.6 Integration, delivery and deployment

These three terms sound alike, and many people mix them up. Look at what happens *after* the tests pass.

| Term | What is automatic? | Who decides to release? |
| :--- | :--- | :--- |
| **Continuous Integration** | Changes are merged often, and each one is built and tested. | Not covered. CI ends with a tested artifact. |
| **Continuous Delivery** | CI, plus every good build is ready to release at any time. | A person presses a button. |
| **Continuous Deployment** | CI, plus every good build goes to production. | Nobody. Passing all checks is the decision. |

An everyday picture helps:

* Integration: the parcel is packed and checked.
* Delivery: the parcel waits in the van. The driver leaves when you say "go".
* Deployment: the van leaves by itself as soon as the parcel is ready.

Continuous delivery is a good first goal. Continuous deployment needs strong tests, good monitoring and a fast rollback. Many good teams choose to keep the button, for example because a law or a customer contract asks for approval.

How do you decide? Compare two prices: the price of a mistake, and the price of waiting. For a small web shop, waiting is expensive. For a medical device, a mistake is. If you keep the button, somebody who is allowed to press it must always be reachable, also for an urgent repair at two in the morning.

> **Common confusion.** Running a CI tool is not the same as doing continuous integration. If a branch lives for six weeks before it is merged, the pieces are not integrated, even when the pipeline is green every day.

**The normal state is "it works".** In the old way, the program was broken until somebody had tested it for weeks. With continuous integration it is the other way round: it works, until a check says no. So a red `main` is urgent for the whole team. The fastest answer is to take the change back, and then to repair it without pressure.

**"At any time" is the important part of delivery.** Whether you release once a week or ten times a day is then a decision of the business, and not a limit of your technique. For this, *every* step must be automatic. One small manual step, such as "then copy this file", takes away most of the gain. That step needs the one person who knows it, at the moment when that person has time.

**Does more speed mean more danger?** Think of a car. Its brakes are the reason that it can drive fast. Tests, reviews, small changes and a quick way back are the brakes of a team. If you want to be faster, make it safer first.

### 3.7 Runners: who does the work?

The Git server does not run your jobs itself. A **runner** does. A runner is a small program that you install on a computer. It asks the Git server for work, does it, and sends back the log and the result.

There are two kinds:

* A **hosted runner** (also called a shared runner) belongs to GitLab or GitHub. You install nothing. You share it with other people and often pay by the minute after a free amount.
* A **self-hosted runner** is on your own machine. You control it, and it can reach your private network. You must also update it and protect it.

A runner can work in different ways. GitLab calls this the **executor**:

* **Docker executor**: every job starts in a new container. It begins clean, so an old file cannot disturb it.
* **Shell executor**: every job runs directly on the machine. It is easy to set up. But jobs share files, tools and Docker with each other, so one job can disturb the next.
* **Kubernetes executor**: every job starts as a Pod in a cluster.

How does GitLab choose a runner for a job? With **runner tags**. A job says "I need a runner with the tag `shop`". Only a runner with that tag takes the job. Do not mix this up with an image tag. It is the same word for a different thing. Section 9 shows what happens when no runner matches.

**Where do you write the steps?** Most teams use the YAML of their Git server, as in this lesson. When a step becomes long, put it into a script, and let the YAML only call the script. Then you can also run it on your laptop. Tools such as Dagger go further: the whole pipeline runs on a laptop and on any CI server. Some kinds of deployment also have their own special tools, for example ArgoCD for Kubernetes (Lesson 0014) and Atlantis for Terraform (Lesson 0027).

### 3.8 Secrets in pipelines

**The problem.** The pipeline must log in to the registry and to the cluster. It needs a password or a **token** (a long random string that works like a password). If you write it in the pipeline file, everybody who can read the repository can read it. Git also remembers it forever, even after you delete the line.

**The idea.** Store the secret in the settings of the Git server. The server gives it to the job as an **environment variable** while the job runs. An environment variable is a named value that a program can read, such as `REGISTRY_PASSWORD`.

GitLab offers useful switches for each variable:

* **Masked**: GitLab replaces the value with `[MASKED]` when it appears in a job log.
* **Protected**: only jobs on protected branches and protected tags receive the value.
* **File**: GitLab writes the value to a temporary file and gives you the path. This suits a kubeconfig file or a certificate.
* **Environment scope**: only jobs for one environment, such as `production`, receive the value.

Follow four habits:

1. Give each secret the smallest rights that work. A job that only downloads images needs a read-only token.
2. Use different secrets for testing and for production.
3. Never print secrets. Masking is a safety net, not a wall. It misses a value that was changed, for example by Base64 encoding.
4. If a secret appears in a log or in Git, replace it. Deleting the line is not enough. This happens to many teams. The right reaction is fast replacement, not blame.

> 🔎 **Going deeper (optional, skip on first read): stronger protection**
>
> * **Short-lived credentials.** Instead of storing a password, the job proves who it is with a signed identity token. The cloud provider or secret store checks it and answers with a credential that expires soon. The technique is called **OIDC** (OpenID Connect). Nothing permanent is stored, so nothing permanent can leak.
> * **The pipeline itself is a target.** Somebody who can change the pipeline file can make a job send its secrets away. Protect the main branch, review pipeline changes, and do not give secrets to pipelines that start from unknown forks.
> * **Pin what you use.** A job often uses images and actions from other people. If you use a moving tag, their change becomes your change. Use a fixed version, or a digest, for anything that sees your secrets.
> * **Build without the Docker socket.** Giving a job full access to Docker on a shared machine is close to giving it the whole machine. Tools such as BuildKit in rootless mode reduce this risk.

**Release from the pipeline, never from a laptop.** Then every step must be written down as code, so nobody can forget one. The tools have the same version every time. Only saved code can be released, not a file that somebody forgot to commit. And only one machine needs the right to change production, not twenty people.

**Never let a machine use a person's login.** It is quick to put your own token into the pipeline. But one day you leave the company, and the releases stop. Your token can also do far more than the pipeline needs. And the log says "you did it" for every release at night.

Give the pipeline a user of its own (a **machine user** or *robot account*) with very small rights. Even better is a login that is created for each job and expires by itself, as in the block above.

### 3.9 Environments

An **environment** is one complete running copy of the system. A common set is:

| Environment | Who uses it? | What is it for? |
| :--- | :--- | :--- |
| **Development (dev)** | Developers | Try ideas. Breaking it is fine. |
| **Staging** | The team | Rehearse the release. It should look like production. |
| **Production (prod)** | Customers | Real work with real data. |

The same image moves from one environment to the next. This move is called **promotion**. Only the settings change: another database address, more copies, another domain name.

Staging is useful only when it is similar to production. If staging has one copy of the program and production has ten, some problems appear only in production.

Teams use other names, too. Staging is sometimes called **QA** (quality assurance) or **UAT** (user acceptance test), after the people who test there. It is usually smaller than production to save money, but it is built in the same way.

**Why else would you want several environments?**

* **Teams.** In a large company, each product may have its own dev, staging and production. Then a mistake of one team does not hurt the others.
* **Distance.** Light needs time. A question from Europe to Australia and back takes about a quarter of a second, and a web page asks many questions one after the other. So companies with customers everywhere run a production near each group.
* **Law.** Some rules say where personal data may be stored, or how payment cards must be protected. A small, strict environment only for the payment part is much cheaper than strict rules for everything.
* **Disaster.** A whole data centre can lose power. A second one in another place can take over (Lesson 0015).

**How far apart should they be?** There are steps, from light to strong:

```text
namespace → own servers → own network → own cloud account → own data centre → another part of the world
cheap, little protection ───────────────────────────────────► expensive, strong protection
```

In words: on the left, dev and production share the machines and are separated only by names and rights. On the right, they share nothing. A mistake can travel less and less far, but you have more and more to build and pay for. For many small companies, a separate cluster and a separate network for production are a good middle.

**An environment can also live for one hour.** Inside a cluster, a namespace costs almost nothing. So a pipeline can make a new one for each merge request, start the whole system there, test it, and delete it again. Ten people can work at the same time, and nobody waits for the one test system.

⚠️ A second region sounds easy, and it is not. If the program runs in Asia and its database in Europe, every query is slow. If both places have a database, somebody must keep them equal. That can change the whole design. Lesson 0029 explains the choices.

**Settings can break production, too.** Between environments, only the settings differ: sizes, addresses, passwords, switches. In a growing company these become thousands. Google once looked at the causes of its outages. Changes of settings caused almost as many as changes of code. So treat them like code: keep them in Git, review them, test them in staging first.

A few settings must change within seconds, for example the address of a service or a feature flag. They belong in a store that programs can watch, such as Consul. Everything else is safer in Git.

**Now try it.** Do Stage 4 in Section 6. You build one image with a name of its own, the kind of image that travels through all environments.

### 3.10 Deployment strategies: how to replace the old version

**The problem.** The new version is ready. Customers are using the old one right now. How do you change it without closing the shop?

Imagine you must replace the ten cash desks in a supermarket.

**1. Recreate.** Close all desks, change them, open again. It is easy, but the shop is closed for a while. It is acceptable for internal tools, and it is needed when two versions cannot run together. It can also be the wise choice for a difficult move of data. Ten announced minutes at night may be far cheaper and safer than weeks of work to do the same without a stop.

**2. Rolling update.** Change one or two desks at a time. Customers use the other desks. This is what a Kubernetes Deployment does by default. During the change, both versions serve customers at the same moment.

```
Start      [old] [old] [old]
Step 1     [old] [old] [old] [NEW starting...]
Step 2     [old] [old]       [NEW ready]
Step 3     [old]             [NEW ready] [NEW ready]
End                          [NEW ready] [NEW ready] [NEW ready]
```

Each row is a moment in time. An old copy leaves only after a new copy is ready. Kubernetes knows that a copy is ready because of the **readiness probe**, a small health question that you define (Lesson 0007).

There are two forms. The picture shows the first: add a new copy, then remove an old one. For a short time you need room for one extra copy. The second form removes an old copy first and then starts the new one in its place. You need no extra room, but you have one copy less for a while. It is used when space is limited, or when each copy has its own fixed identity, as many databases do.

**3. Blue-green.** Build ten new desks next to the old ones. Test them while nobody uses them. Then move the sign so that all customers go to the new desks. So customers never see a mix of old and new. The old group is "blue", and the new group is "green". Going back is very fast: move the sign back. The price is that you need double the computers for a while.

```
                 before                        after
Customers ──> [ BLUE  v1 ]          Customers ─┐ [ BLUE  v1 ] (kept for rollback)
              [ GREEN v2 ] (testing)           └>[ GREEN v2 ]
```

On the left, customers use blue while the team tests green. On the right, the traffic has moved to green, and blue waits in case you need it.

**4. Canary.** Change one desk of ten. Watch it. Compare it with one of the old ones: errors, speed, memory. The old one is called the *control*. If you see no difference, change more desks. If not, only a few customers saw the problem. The name comes from coal mines. Miners carried a canary bird because it reacted to bad gas before people did.

**5. Feature flags.** This is a different trick. The new code is deployed, but it is switched off. A setting, the **feature flag**, turns it on. The setting lives outside the program, for example in a ready-made flag service such as Unleash. So nobody needs a new release to change it.

Many teams start with their own employees, then 1% of customers, then 10%, then all. So *deploying* (putting code on the servers) and *releasing* (letting customers use it) become two separate decisions. The price is extra `if` statements in the code. Remove each flag when the feature is finished.

Flags and canaries work well together. Deploy the canary with every new feature switched off. Then it should behave exactly like the control. If you see any difference now, something is wrong, and you can go back before a customer has used the new feature.

Flags have two more uses. If a new feature causes trouble at three in the morning, you switch *it* off and leave everything else running. This takes seconds and needs no deployment. Under heavy load you can also switch off extras to keep the main thing alive. And you can show version A to half of the visitors and version B to the others, and count which one works better. This is an **A/B test**.

**How do you change something very large in small steps?** Suppose that you want to exchange the whole payment library. A branch that lives for three months would be painful. There is another way:

1. Put a thin layer between your code and the old library.
2. Move all your code to this layer, a few places in each merge request.
3. Behind the layer, build the new library. Switch over with a flag, step by step.
4. Remove the old library, and the layer if you no longer need it.

At every moment the program works and can be released. This is called **branch by abstraction**, although it needs no branch at all.

> 🔎 **Going deeper (optional, skip on first read): testing in production**
>
> Tests before the release find faults that somebody could imagine. But no staging is a perfect copy of the real world, and a very large company cannot even build one. So, to be honest, each release is also a test in production. Some teams do this on purpose. They release early, but to very few people, and watch closely.
>
> This is not "release and hope". It needs *more* order, not less: automatic tests, a quick rollback, a canary or a flag, and good metrics, so that you know what "normal" looks like (Lesson 0014 and Lesson 0034).
>
> Ask what a mistake would cost. A wrong colour for 1% of the visitors for ten minutes is cheap. For logins and encryption, for payments, for changes to stored data, and for anything that can hurt people, it is not. Test these as well as you can *before* the release.

```mermaid
flowchart TD
    N["New version is ready"] --> Q1{"Can old and new run together?"}
    Q1 -->|"No"| R["Recreate: short planned stop"]
    Q1 -->|"Yes"| Q2{"Do you want to test on few customers first?"}
    Q2 -->|"Yes"| C["Canary or feature flag"]
    Q2 -->|"No"| Q3{"Do you need an instant switch back?"}
    Q3 -->|"Yes, and double capacity is fine"| B["Blue-green"]
    Q3 -->|"No"| U["Rolling update"]
```

In words: first ask if two versions can live side by side. If not, a short stop is honest and safe. If they can, choose canary for low risk, blue-green for a fast switch, and a rolling update for everything else. A rolling update is a good default for a beginner.

> 🔎 **Going deeper (optional, skip on first read): databases make it harder**
>
> With every strategy except *recreate*, two versions run together for a while. They usually share one database. If version 2 renames a column, version 1 breaks at once.
>
> The usual answer is three small releases, called **expand and contract**:
>
> 1. *Expand*: add the new column. Keep the old one. Both versions work.
> 2. *Move*: release code that writes to both columns, and copy the old data.
> 3. *Contract*: when nothing uses the old column any more, remove it.
>
> This also keeps rollback possible, because the old code still finds its old column. Lesson 0033 explains this in detail.

### 3.11 Rollback: the way home

**Rollback** means running the previous version again. With immutable tags this is easy: the old image still exists under its old name.

Three things make a rollback possible:

1. The old image is still in the registry. A cleanup job must not delete it.
2. The old configuration is still known. Keep it in Git.
3. The database still fits the old code. If the new version removed a column, the old code cannot run any more.

**Roll back or fix forward?** *Fix forward* means repairing the bug and releasing again. During a problem, roll back first. It is faster, and it is known to work. Then look for the cause without pressure.

Practise a rollback on a calm day. A rollback that nobody has tried is only a hope.

**Now try it.** Stages 5 and 6 in Section 6 let you deploy, fail and roll back on your own laptop.

---

## 4. Decision Tree

```
A change is ready. What should happen now?
│
├── Is the code in Git, with a merge request?
│   └── No  -> Do that first. Nothing else works without it.
│
├── Did all tests pass?
│   ├── No, a test found a real bug   -> Fix the code. Push again.
│   └── No, the test is flaky         -> Repair the test. Do not press "retry" for weeks.
│
├── Was an image with a unique tag pushed?
│   └── No  -> Fix the build job. Never deploy "latest".
│
├── Did it work in staging?
│   └── No  -> Stop. Production stays on the old version.
│
└── How risky is it for customers?
    ├── Low (a text, a small fix)          -> Rolling update.
    ├── Medium (new logic)                 -> Canary, or a feature flag.
    ├── High, and old + new cannot mix     -> Planned stop (recreate), with a tested way back.
    └── Something broke after the release  -> Roll back now. Investigate later.
```

Read the tree from top to bottom, and stop at the first "No". The order matters: a careful release strategy cannot repair a missing test.

---

## 5. Tradeoffs

### 5.1 Deployment strategies

| Strategy | Good because | Costs you | Rollback speed |
| :--- | :--- | :--- | :--- |
| **Recreate** | Easy. Versions never mix. | Customers see a stop. | Slow: another stop. |
| **Rolling update** | No stop. No extra tools. Default in Kubernetes. | Two versions run together. | Medium: another rolling update. |
| **Blue-green** | You test the real thing before the switch. | Double capacity for a while. | Fast: switch the traffic back. |
| **Canary** | A mistake touches few customers. | Needs traffic control and good metrics. | Fast: remove the canary. |
| **Feature flag** | Deploy and release are separate. | More code paths. Flags must be cleaned up. | Very fast: turn the flag off. |

### 5.2 Where should the runner live?

| | Hosted runner | Self-hosted runner |
| :--- | :--- | :--- |
| **Start** | Works in minutes | You install and update it |
| **Private network** | Usually cannot reach it | Can reach it |
| **Cleanliness** | A fresh machine or container for each job | Depends on the executor |
| **Cost** | Minutes, after a free amount | A machine and your time |
| **Good for** | Open projects, first pipelines | Company networks, special hardware |

### 5.3 Who changes the cluster: push or pull?

| | Push: the pipeline runs `kubectl` | Pull: a tool in the cluster reads Git |
| :--- | :--- | :--- |
| **Idea** | The runner logs in to the cluster | The cluster fetches its own instructions |
| **Easy to understand** | Yes | Needs one more tool |
| **Cluster password outside the cluster** | Yes, in the Git server | No |
| **Notices manual changes** | No | Yes |

This lesson uses *push*, because every step is visible. Lesson 0014 explains *pull*, which is called **GitOps**.

---

## 6. Hands-on: be the pipeline yourself

Before a machine does the work, do it once by hand. Then the pipeline file in Section 7 will contain nothing new.

You will create a tiny `shop-api`, test it, build it, deploy it, break it and roll it back. It takes about 45 minutes. Mistakes on the way are fine, because everything happens on your laptop.

### Stage 1 — Create the program

**Step 1.** Make a folder and go into it.

```bash
mkdir -p ~/shop-api
```

```bash
cd ~/shop-api
```

**What you should see**: nothing. No message means that it worked.

**Step 2.** Open your editor and save this as `pricing.py`. (With `nano`: type `nano pricing.py`, paste the text, then press `Ctrl+O`, `Enter` and `Ctrl+X`.)

```python
def split_price(total, parts):
    """Split a whole-number price into equal parts that still add up to the total."""
    base = total // parts
    rest = total % parts
    return [base + 1] * rest + [base] * (parts - rest)
```

You do not need to know Python. `//` divides and drops the remainder. `%` gives the remainder. So 100 in 3 parts becomes 34, 33 and 33. No coin is lost.

**Step 3.** Save this as `app.py`. It is a small web server that uses the function.

```python
import json
import os
import signal
import sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

from pricing import split_price

VERSION = os.environ.get("APP_VERSION", "dev")


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        parts = self.path.strip("/").split("/")
        if self.path == "/healthz":
            self.reply(200, {"status": "ok", "version": VERSION})
        elif len(parts) == 3 and parts[0] == "split":
            self.reply(200, {"payments": split_price(int(parts[1]), int(parts[2]))})
        else:
            self.reply(404, {"error": "not found"})

    def reply(self, code, data):
        body = json.dumps(data).encode()
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.end_headers()
        self.wfile.write(body)


if __name__ == "__main__":
    signal.signal(signal.SIGTERM, lambda *args: sys.exit(0))
    ThreadingHTTPServer(("0.0.0.0", 8080), Handler).serve_forever()
```

You need to know only three things about it:

* `/healthz` answers "ok" and the version. Kubernetes will use this address to check the health.
* `/split/100/3` splits a price.
* `SIGTERM` is the polite "please stop" signal. The program stops at once when it receives it.

### Stage 2 — Test it

**Step 4.** Save the unit test as `test_pricing.py`.

```python
import unittest

from pricing import split_price


class SplitPriceTest(unittest.TestCase):
    def test_even_split(self):
        self.assertEqual(split_price(100, 4), [25, 25, 25, 25])

    def test_uneven_split_loses_no_money(self):
        self.assertEqual(sum(split_price(100, 3)), 100)
```

`assertEqual(a, b)` means "a must be the same as b, or the test fails".

**Step 5.** Save the integration test as `test_app.py`. It starts the real web server and asks it a real question.

```python
import json
import threading
import unittest
from http.server import ThreadingHTTPServer
from urllib.request import urlopen

from app import Handler


class AppTest(unittest.TestCase):
    def setUp(self):
        self.server = ThreadingHTTPServer(("127.0.0.1", 0), Handler)
        threading.Thread(target=self.server.serve_forever, daemon=True).start()

    def tearDown(self):
        self.server.shutdown()
        self.server.server_close()

    def test_split_over_http(self):
        url = f"http://127.0.0.1:{self.server.server_port}/split/100/3"
        with urlopen(url) as answer:
            self.assertEqual(json.load(answer), {"payments": [34, 33, 33]})
```

**Step 6.** Run the unit tests. `-v` means *verbose*: show each test by name.

```bash
python3 -m unittest -v test_pricing.py
```

**What you should see**:

```
test_even_split (test_pricing.SplitPriceTest.test_even_split) ... ok
test_uneven_split_loses_no_money (test_pricing.SplitPriceTest.test_uneven_split_loses_no_money) ... ok

----------------------------------------------------------------------
Ran 2 tests in 0.000s

OK
```

**How to read it**: one line for each test, then a summary. `OK` at the end is what you want.

**Step 7.** Run the integration test.

```bash
python3 -m unittest -v test_app.py
```

**What you should see**: one test, a log line from the web server with `"GET /split/100/3 HTTP/1.1" 200`, and `OK`. The number 200 is the HTTP code for "success".

**Step 8.** Now break the program on purpose. In `pricing.py`, change the last line to this:

```python
    return [base] * parts
```

Run the unit tests from Step 6 again. **What you should see** (shortened):

```
test_uneven_split_loses_no_money (...) ... FAIL
AssertionError: 99 != 100
FAILED (failures=1)
```

The test tells you what is wrong: the parts add up to 99, not 100. The shop would lose one coin on every such sale. That bug is easy to miss by eye.

**Step 9.** Ask the shell for the **exit code** of the last command. Every command returns a number when it ends. Zero means success. Any other number means failure.

```bash
python3 -m unittest test_pricing.py
```

```bash
echo $?
```

**What you should see**: the failure report again, then `1`.

> 📋 **This number is the secret of all pipelines.** A runner does not understand your test report. It looks only at the exit code. `0` means "continue". Anything else means "stop, and turn red".

**Step 10.** Repair `pricing.py`: put the original last line back. Run Step 6 again until you see `OK`.

### Stage 3 — Save the change in Git

One file is still missing: the `Dockerfile`, the recipe for the image. It belongs into the same commit. Then this one commit contains everything that is needed to build the image again.

**Step 11.** Save this as `Dockerfile`.

```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY pricing.py app.py ./
ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION
USER 1000
CMD ["python", "app.py"]
```

* `FROM`: start from a small image that already contains Python.
* `WORKDIR`: use the folder `/app` inside the image.
* `COPY`: copy only the two files that the program needs. The tests stay outside.
* `ARG`: accept a value during the build. The default is `dev`.
* `ENV`: keep that value in the image, so the program can show its version.
* `USER 1000`: do not run as the all-powerful `root` user (Lesson 0011).
* `CMD`: the command that starts the program.

**Step 12.** Turn the folder into a repository. `-b main` names the first branch `main`.

```bash
git init -b main
```

**What you should see**: `Initialized empty Git repository in …`. If you repeat this lesson and the folder is already a repository, Git says `Reinitialized existing Git repository`. That is harmless.

Choose the files for the commit:

```bash
git add pricing.py app.py test_pricing.py test_app.py Dockerfile
```

**What you should see**: nothing. Now save them:

```bash
git commit -m "Add price splitting service"
```

**What you should see**: a line like `[main (root-commit) 4f9d2c7] Add price splitting service`. If Git says "Please tell me who you are", it shows two commands. Run them with your name and email, and then commit again. Everybody meets this message once.

**Step 13.** Show the short SHA of your commit.

```bash
git rev-parse --short HEAD
```

**What you should see**: seven characters, for example `4f9d2c7`. `HEAD` means "the commit that I am on now". **Write down your own value.** In the next steps, type it wherever you see `4f9d2c7`.

### Stage 4 — Build one image with a unique tag

**Step 14.** Build the image. Use your own SHA twice. The dot at the end means "use the files in this folder".

```bash
docker build --build-arg APP_VERSION=4f9d2c7 -t shop-api:4f9d2c7 .
```

**What you should see**: several numbered steps and, near the end, a line that names `shop-api:4f9d2c7`. The first build is slower, because Docker downloads the Python image.

**Step 15.** Start the image. `-d` runs it in the background, `--rm` removes the container when it stops, and `-p 8080:8080` opens port 8080 on your laptop.

```bash
docker run -d --rm --name shop-test -p 8080:8080 shop-api:4f9d2c7
```

**What you should see**: a long container ID. If Docker says that the name `shop-test` is already in use, an old copy is still running. Remove it with `docker rm -f shop-test`, and try again.

Now ask for its health:

```bash
curl http://localhost:8080/healthz
```

**What you should see** (if the connection is refused, wait two seconds and ask again):

```
{"status": "ok", "version": "4f9d2c7"}
```

The running program tells you which commit it came from. That was a **smoke test**: one very simple question, directly after a start. Now stop the container:

```bash
docker stop shop-test
```

If port 8080 is already in use, write `-p 8081:8080` and ask `localhost:8081` instead.

### Stage 5 — Deploy it

A real pipeline would now push the image to a registry. Your local cluster can take the image directly from Docker, so you can skip the registry today.

**Step 16.** Create a cluster with the name `shop`.

```bash
kind create cluster --name shop
```

**What you should see**: `kind` prints progress lines with check marks. It then says that `kubectl` now points to `kind-shop`. If it says `node(s) already exist for a cluster with the name "shop"`, you made it earlier. You can use it.

The cluster from Lesson 0004 has the same name. If you want to use a cluster with another name, write that name wherever you see `--name shop` or `kind-shop`.

Now load your image into the cluster. Without this step, the cluster would look for `shop-api` on the internet and would not find it.

```bash
kind load docker-image shop-api:4f9d2c7 --name shop
```

**What you should see**: a line that says that the image is not yet present and is being loaded.

**Step 17.** Check which cluster `kubectl` will talk to. Make this a habit before every change.

```bash
kubectl config current-context
```

**What you should see**: `kind-shop`. If you see something else, stop. Run `kubectl config use-context kind-shop`, and check again.

**Step 18.** Save this as `deploy.yaml`. Put your own SHA in the `image` line.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-api
spec:
  replicas: 3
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
          image: shop-api:4f9d2c7
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /healthz
              port: 8080
```

You know most of these lines from Lesson 0004:

* `replicas: 3` asks for three copies.
* `selector` and `labels` must match. This is how the Deployment finds its own Pods.
* `image` names the exact build. There is no `latest`.
* `readinessProbe` tells Kubernetes to ask `/healthz`. A copy counts as ready only after a good answer.

**Step 19.** Deploy it.

```bash
kubectl apply -f deploy.yaml
```

**What you should see**: `deployment.apps/shop-api created`. Now wait for the result:

```bash
kubectl rollout status deployment/shop-api --timeout=120s
```

**What you should see**: some waiting lines, and finally:

```
deployment "shop-api" successfully rolled out
```

`rollout status` is important for pipelines. `kubectl apply` returns at once and only means "the cluster accepted the order". `rollout status` waits until the new copies are healthy. If that does not happen in time, it returns a non-zero exit code, and the pipeline turns red.

### Stage 6 — Release a bad version, and roll back

**Step 20.** Ask for an image that does not exist. This imitates a typing mistake in a release.

```bash
kubectl set image deployment/shop-api shop-api=shop-api:broken1
```

**What you should see**: `deployment.apps/shop-api image updated`. Kubernetes does not check here whether the image exists. Now wait for it:

```bash
kubectl rollout status deployment/shop-api --timeout=60s
```

**What you should see**: after a minute, `error: timed out waiting for the condition`. A pipeline would turn red here.

**Step 21.** Look at the Pods.

```bash
kubectl get pods
```

**What you should see**: something like this. Your names will be different.

```
NAME                        READY   STATUS             RESTARTS   AGE
shop-api-6c9f7d8b5c-2xk4p   1/1     Running            0          6m
shop-api-6c9f7d8b5c-m7wq9   1/1     Running            0          6m
shop-api-6c9f7d8b5c-t5r8z   1/1     Running            0          6m
shop-api-7f5b6d4c9d-h3n2v   0/1     ImagePullBackOff   0          70s
```

**How to read it**: one new copy cannot start, because its image cannot be found. The three old copies are still `Running`. Customers notice nothing. The rolling update and the readiness probe protected them.

**Step 22.** Roll back.

```bash
kubectl rollout undo deployment/shop-api
```

**What you should see**: `deployment.apps/shop-api rolled back`. Then check:

```bash
kubectl rollout status deployment/shop-api
```

**What you should see**: `successfully rolled out`. You have finished your first rollback.

One warning about `rollout undo`: it changes the cluster, but not your files. `deploy.yaml` still says what it said before. In real teams you also correct the file in Git. Otherwise the next deployment brings the mistake back. Lesson 0014 solves this with GitOps.

### Stage 7 — Clean up (later)

The exercise in Section 10 needs this cluster. **Keep it until you have done that exercise.** If you must stop now, you can delete it and create it again later with Steps 16 to 19.

This command deletes the whole practice cluster and everything in it. Check the name before you press Enter.

```bash
kind delete cluster --name shop
```

**What you should see**: `Deleting cluster "shop" ...`. Keep the `~/shop-api` folder. You need it for the exercises.

**Look back.** You did five things: test, build, tag, deploy, check. A pipeline does the same five things, but it never gets tired.

---

## 7. A pipeline file, line by line

### 7.1 GitLab CI

GitLab looks for a file named `.gitlab-ci.yml` in the main folder of the repository. If the file exists, GitLab starts a pipeline after each push. The dot at the beginning of the name is required.

Here is a complete file for `shop-api`. Do not learn it by heart. We will walk through each part.

```yaml
stages:
  - test
  - build
  - scan
  - deploy

variables:
  IMAGE: "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"

workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

unit-tests:
  stage: test
  image: python:3.13-slim
  timeout: 5 minutes
  script:
    - python -m unittest -v test_pricing.py

integration-tests:
  stage: test
  image: python:3.13-slim
  timeout: 10 minutes
  script:
    - python -m unittest -v test_app.py

build-image:
  stage: build
  image: docker:27
  services:
    - docker:27-dind
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
  script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login "$CI_REGISTRY" -u "$CI_REGISTRY_USER" --password-stdin
    - docker build --build-arg APP_VERSION="$CI_COMMIT_SHORT_SHA" -t "$IMAGE" .
    - docker push "$IMAGE"
    - echo "$IMAGE" > image.txt
  artifacts:
    paths:
      - image.txt
    expire_in: 1 week

scan-image:
  stage: scan
  image:
    name: aquasec/trivy:0.58.0
    entrypoint: [""]
  variables:
    TRIVY_USERNAME: "$CI_REGISTRY_USER"
    TRIVY_PASSWORD: "$CI_REGISTRY_PASSWORD"
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
  script:
    - trivy image --severity CRITICAL --exit-code 1 "$IMAGE"

.deploy:
  stage: deploy
  image: alpine/k8s:1.32.3
  script:
    - kubectl set image deployment/shop-api shop-api="$IMAGE"
    - kubectl rollout status deployment/shop-api --timeout=180s

deploy-staging:
  extends: .deploy
  environment:
    name: staging
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

deploy-production:
  extends: .deploy
  environment:
    name: production
  resource_group: production
  needs:
    - deploy-staging
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
```

**`stages`**

* This is the order of the production line. All jobs in one stage can run at the same time.
* The next stage starts only when the stage before it succeeds.

**`variables` and the names with `$`**

* `$NAME` means "put the value of NAME here".
* GitLab fills in every variable that starts with `CI_`. For example, `$CI_COMMIT_SHORT_SHA` is the short commit SHA. `$CI_REGISTRY_IMAGE` is the address of your project in the GitLab registry.
* So `IMAGE` becomes something like `registry.example.com/shop/shop-api:4f9d2c7`. Every job uses the same name.

**`workflow: rules`**

* `rules` answers the question "should this run?" The first line that matches wins.
* Here a pipeline starts for a merge request, and for a commit on the default branch (`main`).
* Without this block, GitLab may start two pipelines for the same change.

**`unit-tests` and `integration-tests`**

* These names are free. You choose them. A name directly at the left margin that is not a GitLab keyword is a job.
* `stage: test` puts both jobs in the first stage. They run side by side.
* `image: python:3.13-slim` is the container in which the job runs. The Docker executor starts it, copies your code into it and deletes it afterwards.
* `timeout: 5 minutes` stops a job that hangs. Without it, a stuck job may wait for an hour.
* `script` is the list of commands. If one of them ends with a non-zero exit code, the job fails. You saw this in Step 9.

**`build-image`**

* `image: docker:27` contains the `docker` command.
* `services: docker:27-dind` starts a second container next to the job. *dind* means "Docker in Docker". It is the engine that does the building.
* `DOCKER_TLS_CERTDIR` makes the two containers talk over an encrypted connection.
* `rules` lets this job run only on the default branch. A merge request is tested but not published.
* The first script line logs in to the registry. The `|` sends the password straight into `docker login`. With `--password-stdin` the password does not appear in the list of running commands.
* The next two lines build and push. You did the same in Step 14.
* The last line writes the image name into a small file.
* `artifacts` keeps that file after the job ends. Later jobs receive it, and people can download it. `expire_in` deletes it after a week, so the disk does not fill up.

**`scan-image`**

* Trivy is a free scanner. It looks for known security problems inside the image.
* `entrypoint: [""]` switches off the normal start command of the image, so that GitLab can run your script.
* `--severity CRITICAL` reports only the worst problems. `--exit-code 1` makes the job fail when it finds one.
* The version is pinned. Look up a current version when you copy this file, and update it from time to time.

**`.deploy`, with a dot**

* A name that starts with a dot is a hidden job. GitLab does not run it. It is a template.
* `extends: .deploy` copies the template into a real job. This avoids repeating the same lines.
* The image must contain `kubectl` and a shell. Choose a version close to your cluster version.
* The two commands are the ones from Stage 5 and Stage 6.
* `kubectl set image` can only change a Deployment that exists. So somebody must run `kubectl apply -f deploy.yaml` once in each environment. After that, the pipeline only changes the image. Without this first step, the pipeline fails with `NotFound`.
* How does `kubectl` find the cluster? Create a CI/CD variable named `KUBECONFIG`, with the type *File*, for each environment. GitLab gives the job the path of that file. Mark it as protected.

**`environment`**

* This tells GitLab where the job deploys. GitLab then shows a history for each environment and offers a button to run an older deployment again. That button is your rollback.
* Variables with the scope `production` are given only to jobs with this environment.

**`deploy-production`**

* `when: manual` shows a play button. A person decides. So this file does continuous *delivery*. Remove the line, and it becomes continuous *deployment*.
* `needs: deploy-staging` says that staging must succeed first.
* `resource_group: production` allows only one production deployment at a time. Two people cannot deploy over each other.

### 7.2 The same idea in GitHub Actions

GitHub uses the same ideas with other words. The file lives in `.github/workflows/`, for example `.github/workflows/ci.yml`.

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read
  packages: write

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - run: python3 -m unittest -v test_pricing.py
      - run: python3 -m unittest -v test_app.py

  build:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
      - run: docker build --build-arg APP_VERSION="${{ github.sha }}" -t "ghcr.io/${{ github.repository }}:${{ github.sha }}" .
      - run: docker push "ghcr.io/${{ github.repository }}:${{ github.sha }}"
```

* `on` says when to start: for a pull request, and for a push to `main`.
* `permissions` gives the automatic token only the rights it needs: read the code, write packages (images).
* `jobs` contains two jobs. In GitHub, jobs run at the same time unless `needs` gives an order.
* `runs-on` chooses the runner. `ubuntu-latest` is a fresh virtual machine from GitHub.
* `steps` are the small actions inside a job. `run` is a command. `uses` calls a ready-made action from somebody else.
* `actions/checkout` downloads your code. GitLab does this for you automatically. GitHub does not.
* `${{ ... }}` inserts a value. `github.sha` is the full commit SHA. `secrets.GITHUB_TOKEN` is a temporary token that GitHub creates for each job.
* `ghcr.io` is the GitHub registry. Image names must be written in small letters, so this example works only if your account and repository names have no capital letters.

| Idea | GitLab CI | GitHub Actions |
| :--- | :--- | :--- |
| File | `.gitlab-ci.yml` | `.github/workflows/*.yml` |
| Whole run | Pipeline | Workflow run |
| Order | `stages`, `needs` | `needs` |
| Commands | `script` | `steps` with `run` |
| Where it runs | `image` and runner `tags` | `runs-on` |
| Conditions | `rules` | `on`, `if` |
| Reuse | `extends`, `include`, components | `uses`, reusable workflows |
| Commit ID | `$CI_COMMIT_SHORT_SHA` | `${{ github.sha }}` |
| Secrets | CI/CD variables | Secrets |

Other tools, such as Jenkins, use other words again. The bakery line stays the same.

---

## 8. What Can You Change?

| Setting | Where | Good start | What goes wrong if you choose badly |
| :--- | :--- | :--- | :--- |
| Job `timeout` | The job | 2–3 times the normal duration | Too long: stuck jobs block the runner. Too short: good jobs are killed. |
| `rules` | The job | Tests always, deploy only from `main` | Too open: an unfinished branch reaches customers. |
| Image tag | `variables` | Commit SHA | `latest`: no safe rollback. |
| `expire_in` | `artifacts` | 1 week | Never deleting fills the disk. |
| Registry cleanup | Registry settings | Keep at least the last 5–10 versions | Too strict: the image you need for a rollback is gone. |
| `when: manual` | Production job | On, at first | Off without good tests: bad code goes live by itself. |
| `--timeout` of `rollout status` | Deploy script | A little longer than a normal rollout | Too short: the pipeline is red although the rollout is fine. |
| Scan severity | Scan job | `CRITICAL` first, then stricter | Starting with everything: hundreds of findings, and people ignore them all. |

---

## 9. Troubleshooting

### Story 1: The pipeline that waits forever

**What you see.** You push a new branch. The job stays *pending* (waiting). There is no error and no log.

**What is happening.** No runner has picked up the job. The log is empty because nothing has started.

This happened at Paloma. Every job had this line:

```yaml
  tags:
    - $CI_RUNNER_TAG_NAME
```

The variable `CI_RUNNER_TAG_NAME` was *protected*. GitLab gave it only to protected branches. On an ordinary branch the value was empty. So the job asked for a runner with an empty name, and no runner answered.

**How to find it.**

1. Open the job page in GitLab. Read the yellow box. It often says that no matching runner is available.
2. Compare the tags of the job with the tags of the runners (Settings, CI/CD, Runners).
3. If the tag comes from a variable, check whether that variable is protected, and whether your branch is.

**The fix.** Protect the branch, or remove the "protected" switch from this variable. A runner name is not a secret, so the second choice is often fine.

**How to avoid it.** Do not store ordinary settings as protected variables. Keep that switch for real secrets.

### Story 2: The build that runs but never finishes

**What you see.** The job started. The last log line is about downloading a package. After an hour, GitLab stops the job.

**What is happening.** The runner cannot reach the download server. Many tools wait and try again for a long time, instead of failing. In some countries and company networks, foreign servers are blocked, so this is common.

**How to find it.**

1. Read the last log line. Which address is it waiting for?
2. Log in to the runner machine, or start a test job, and ask that address directly. `-m 10` means "give up after 10 seconds":
   ```bash
   curl -I -m 10 https://pypi.org
   ```
   A line such as `HTTP/2 200` means that the server is reachable. `Connection timed out` means that it is not.

**The fix.** Use a **mirror**. A mirror is a nearby copy of a download server. For Go programs, the variable `GOPROXY` names the mirror. For Python packages, `PIP_INDEX_URL` does it. Paloma runs its own mirrors for this reason (Lesson 0006).

**How to avoid it.** Give every job a short `timeout`. A clear failure after 10 minutes is better than silence for an hour.

### Story 3: Green pipeline, unhappy customers

**What you see.** Every job is green. But customers still see the old version, or they see errors.

**What is happening.** Often one of these:

* The last command was `kubectl apply`. It only means "order accepted". The new copies never became ready.
* The image tag is `latest`. The YAML did not change, so Kubernetes saw nothing to do.
* The health check is too weak. It says "ok" although the database password is wrong.

**How to find it.**

1. Ask which image the cluster should run:
   ```bash
   kubectl describe deployment shop-api | grep Image
   ```
   **What you should see**: `Image: shop-api:4f9d2c7`. Compare the tag with your commit.
2. Ask whether the rollout finished:
   ```bash
   kubectl rollout status deployment/shop-api --timeout=30s
   ```
3. Ask the program itself: open `/healthz` and read the version.

**The fix.** Roll back first if customers are suffering. Then add `rollout status` to the pipeline, use a unique tag, and add a smoke test that checks something real.

### If you see this, look there

| What you see | Likely cause | First thing to check |
| :--- | :--- | :--- |
| Job is *pending* | No matching runner, or all are busy | Job page, runner tags |
| No pipeline at all | Wrong file name, YAML mistake, or `rules` match nothing | Build, Pipeline editor in GitLab: it checks the syntax |
| `command not found` | The tool is not in the job's `image` | The `image:` line |
| Exit code `137` | Usually out of memory: the job was killed | Memory limit of the runner |
| `denied` at `docker push` | Wrong login, or missing right to write | The registry variables. Is one protected? |
| `no space left on device` | Old images and caches fill the runner | Free disk space on the runner |
| Test passes at home, fails in CI | Other tool version, time zone or a leftover file | Run the test in the same image with `docker run` |
| Job sometimes fails | Flaky test or unstable network | Which step fails? Is it always the same one? |

---

## 10. Callouts

### ⚠️ Exam Alert

* Kubernetes exams test `kubectl set image`, `kubectl rollout status`, `kubectl rollout history` and `kubectl rollout undo`. You used three of them in this lesson.
* A Kubernetes Deployment knows two strategies: `RollingUpdate` (the default) and `Recreate`. Blue-green and canary are not values of this field. You build them with labels and Services, or with an extra tool.

### 🧠 Retrieval Practice

Close the lesson, and answer from memory. Looking it up later is fine. The effort of remembering is what builds the knowledge.

1. How does a runner know whether a step succeeded?
2. What is the difference between continuous delivery and continuous deployment?
3. Why is `latest` a poor name for an image that you deploy?

### ⚡ Common Mistake

Building the image again for production. Then production runs something that was never tested. Build once, and move the same image from environment to environment.

### 📋 Key Concept

A pipeline does not make software good. It makes the *process* reliable: the same steps, in the same order, with a clear stop when something is wrong.

### 💡 Pro Tip

Order the jobs by speed. Put the check that fails most often and runs fastest first. Developers will thank you, because they get an answer before they have switched to another task.

### 🔬 Hands-On Exercise

Make your own canary. You need the cluster `shop` with three running copies of `shop-api`. If you deleted it, repeat Steps 16 to 19.

A canary and the normal copies need labels that tell them apart. So first give the normal Deployment an extra label.

1. In `deploy.yaml`, add the line `track: stable` below `app: shop-api`, in both places: under `matchLabels` and under `labels`.
2. Kubernetes does not allow you to change `matchLabels` of an existing Deployment. So delete the old one. In this practice cluster, that is safe.
   ```bash
   kubectl delete deployment shop-api
   ```
3. Create it again, with the new label.
   ```bash
   kubectl apply -f deploy.yaml
   ```
4. Build a second image. It has another version text, so that you can recognise it.
   ```bash
   docker build --build-arg APP_VERSION=canary1 -t shop-api:canary1 .
   ```
5. Load it into the cluster.
   ```bash
   kind load docker-image shop-api:canary1 --name shop
   ```
6. Copy the file, and open the copy in your editor.
   ```bash
   cp deploy.yaml canary.yaml
   ```
   Make four changes in `canary.yaml`: the name `shop-api-canary`, `replicas: 1`, the label `track: canary` in both places, and `image: shop-api:canary1`. Keep `app: shop-api`.
7. Start the canary.
   ```bash
   kubectl apply -f canary.yaml
   ```
8. Save this as `service.yaml`. It is one common door for all four Pods, because its selector uses only the label that they share.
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
   ```bash
   kubectl apply -f service.yaml
   ```
9. Look at the Pods with their labels.
   ```bash
   kubectl get pods --show-labels
   ```
   **What you should see**: three Pods with `track=stable` and one with `track=canary`.
10. Start a small helper Pod with a shell inside the cluster.
    ```bash
    kubectl run ask -it --rm --image=busybox:1.36 -- sh
    ```
    Wait for the sign `/ #`. Then ask the Service about ten times. (The arrow-up key repeats the last command.)
    ```bash
    wget -qO- http://shop-api/healthz
    ```
    **What you should see**: usually your normal version, and sometimes `canary1`. On average, one answer in four comes from the canary. Type `exit` to leave.
11. The canary is not good enough? Remove it. The three normal copies stay.
    ```bash
    kubectl delete deployment shop-api-canary
    ```

Finished? Now clean up as in Stage 7: `kind delete cluster --name shop`.

---

## 11. Cheat Sheet

| I want to… | Do this |
| :--- | :--- |
| Run unit tests (Python) | `python3 -m unittest -v test_pricing.py` |
| See the last exit code | `echo $?` |
| Show the short commit SHA | `git rev-parse --short HEAD` |
| Build with a unique tag | `docker build -t shop-api:<sha> .` |
| Load an image into `kind` | `kind load docker-image shop-api:<sha> --name shop` |
| Check the target cluster | `kubectl config current-context` |
| Deploy a new image | `kubectl set image deployment/shop-api shop-api=shop-api:<sha>` |
| Wait for the result | `kubectl rollout status deployment/shop-api --timeout=120s` |
| See earlier versions | `kubectl rollout history deployment/shop-api` |
| Go back | `kubectl rollout undo deployment/shop-api` |

| Remember | |
| :--- | :--- |
| CI | Join and test often |
| Continuous delivery | Always ready, a person presses the button |
| Continuous deployment | Good builds go live by themselves |
| Pyramid | Many unit, some integration, few end-to-end |
| Pending job | Think "runner" |
| Trouble after a release | Roll back first, investigate later |
| Found a bug | First a test that shows it, then the repair |
| Version `2.0.0` after `1.9.4` | Something old no longer works: read the notes |
| Settings | As dangerous as code: Git, review, staging first |

---

## 12. Exercises

Try each one before you open the answers. A wrong first answer is useful: it shows you what to read again.

### A. Knowledge check (choose one)

1. A runner finishes a command with exit code `2`. What happens to the job?
   * A) It continues with a warning.
   * B) It fails.
   * C) It runs the command a second time.
   * D) Nothing. Exit codes are only for people.
2. A team merges to `main` ten times a day. Every good build waits for a person who presses "deploy". What is this?
   * A) Continuous deployment
   * B) Continuous integration only
   * C) Continuous delivery
   * D) Blue-green deployment
3. Which release method needs about double the capacity for a while?
   * A) Rolling update
   * B) Blue-green
   * C) Feature flag
   * D) Recreate

### B. Predict the output

`pricing.py` is correct. You run these two commands. What do they print at the end?

```bash
python3 -m unittest test_pricing.py
```

```bash
echo $?
```

### C. Read this YAML

```yaml
deploy-production:
  stage: deploy
  image: alpine/k8s:1.32.3
  script:
    - kubectl set image deployment/shop-api shop-api=registry.example.com/shop/shop-api:latest
```

Find at least four things that you would improve.

### D. Troubleshooting

A job on the branch `fix-typo` fails at `docker push` with `denied`. The same job works on `main`. Nobody changed the pipeline file. What do you suspect, and how do you check it?

### E. Challenge

If you have a free GitLab or GitHub account, create a **private** repository for `~/shop-api` and add only the test job. Push it, and look at the green result. Then break `pricing.py` on a branch, open a merge request, and look at the red result. If you have no account, write the file and explain each line aloud.

### F. Can you do this now?

* [ ] I can draw the path from commit to customer.
* [ ] I can explain the three kinds of tests and the pyramid.
* [ ] I can say why each image needs its own tag.
* [ ] I can explain each part of a small `.gitlab-ci.yml`.
* [ ] I can name four ways to release a version, and one weakness of each.
* [ ] I have rolled back a bad version myself.
* [ ] I know the first question to ask when a job is pending.

---

### Answer Key

**A1: B.** Any exit code except `0` means failure, and a failed command stops the job.
* *Why not A?* A warning without a stop happens only if you add `allow_failure`.
* *Why not C?* Retries happen only if you configure `retry`.
* *Why not D?* The exit code is the only thing that the runner understands.

**A2: C.** Every build is ready, and a person decides. That is continuous delivery.
* *Why not A?* In continuous deployment nobody presses a button.
* *Why not B?* They do integrate continuously, but they also have a ready release for every build.
* *Why not D?* Blue-green describes *how* the version is replaced, not *when*.

**A3: B.** The complete new group runs next to the complete old group.
* *Why not A?* A rolling update needs only a few extra copies.
* *Why not C?* A flag is a setting in the same program.
* *Why not D?* Recreate removes the old copies first, so it needs no extra capacity.

**B.** The tests end with `OK`, and `echo $?` prints `0`. If you saw `1`, look at `pricing.py`. Step 8 may still be in the file.

**C.** Good answers include:
1. The tag is `latest`. Use `$CI_COMMIT_SHORT_SHA`, or a rollback is not possible.
2. There is no `rollout status`. The job is green even if the new copies crash.
3. There are no `rules`. The job may run for every branch, including unfinished work.
4. There is no `environment`, so there is no history, no rollback button and no separate production secrets.
5. There is no `when: manual`. That may be a choice, but it should be a conscious one.
6. There is no `resource_group`, so two deployments can overlap.

**D.** Suspect a *protected* variable. Perhaps the team stores its registry password as its own protected variable. `main` is a protected branch and receives it. `fix-typo` is not protected, so the variable is empty and the login fails. Check the variable in Settings, CI/CD, Variables, and the branch in Settings, Repository, Protected branches. The best fix is usually to not push images from ordinary branches at all: add a `rules` line to the job. Making the production password available to every branch would "work", but it would be less safe.

**E.** For GitLab, this small file is enough:

```yaml
unit-tests:
  image: python:3.13-slim
  script:
    - python -m unittest -v test_pricing.py
```

* If no pipeline starts, check the file name, including the first dot.
* If the job is pending, your account may have no runner minutes, or you may have to confirm your account first.
* The red result on your branch is a success. It proves that the line stops bad code.

---

## Where to go next

**Lesson 0014** continues this story. You will learn how to describe an application for many environments without copying YAML (Kustomize and Helm), how the cluster can follow Git by itself (GitOps with ArgoCD), and how to see what is happening inside a running system (observability).

## Further reading

* Yevgeniy Brikman, *Terraform: Up and Running* (3rd ed.), Chapter 9, "How to Test Terraform Code", and Chapter 10, "How to Use Terraform as a Team".
* Yevgeniy Brikman, *Fundamentals of DevOps and Software Delivery* (Gruntwork blog series), Part 4, "How to Version, Build, and Test Your Code", and Part 5, "How to Set Up Continuous Integration and Continuous Delivery".
* Michael T. Nygard, *Release It!* (2nd ed.), Chapters 12–14: a painful release story, designing for deployment, and handling versions.
* GitLab documentation: "CI/CD YAML syntax reference". GitHub documentation: "Workflow syntax for GitHub Actions".
