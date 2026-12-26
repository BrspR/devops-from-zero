# Lesson 0020: Docker and Docker Swarm — Look After Real Servers

---

## Before you start

**What you will be able to do after this lesson**

* Turn one laptop into a tiny Docker Swarm cluster.
* Run a program with several copies, update it without stopping it, and go back if the update is bad.
* Find out why a service shows `0/1`.
* Free disk space on a Docker server without deleting a database.

**Read these lessons first**

* Lesson 0003 (Docker from zero). You need images, containers, tags, ports, volumes and the idea of a Compose file.
* Lesson 0007 (Pods and Deployments) helps, because we compare Swarm with Kubernetes.
* Lesson 0016 (`grep`), because we use it a few times.

You do not need to know anything about Swarm.

**What you need**: Docker on your laptop. Check it with `docker version`. You do not need a server or a Kubernetes cluster.

On Windows, use a WSL terminal with Docker Desktop. On macOS, use Docker Desktop. All steps in Sections 6.1 to 6.8 work there too.

**How to read this lesson.** Here is a plan:

1. **First sitting:** Sections 1, 2 and 3.1 to 3.3. Then do 6.1 to 6.3. You start your first service.
2. **Second sitting:** Section 3.4. Then do 6.4 to 6.6. You update a service, break it, and go back.
3. **Third sitting:** Section 5, Sections 6.7 and 6.8, the stories in Section 9, and the exercises.

You may skip Sections 6.9 to 6.11, Section 9a and everything marked "🔎 Going deeper" on the first read.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Orchestrator** | A program that starts, watches and replaces containers for you. Swarm and Kubernetes are two of them. |
| **Docker Swarm** | The orchestrator that is already built into Docker. |
| **Node** | One computer that belongs to the Swarm. |
| **Manager / worker** | A node that makes decisions / a node that only runs containers. |
| **Service** | A wish: "keep three copies of this image running". |
| **Task** | One copy of a service. Each task runs one container. |
| **Replica** | Another word for "copy". |
| **Stack** | A group of services that belong together, described in one file. |
| **Overlay network** | A network that connects containers, even when they run on different computers. |
| **Secret** | A password or key that Swarm gives to a container as a small file. |
| **Prune** | "Cut away": delete things that nobody uses. |
| **Serverless** | You give only your code to a provider. It runs when something happens, and you never see the server. |

---

## 1. What Is It?

In Lesson 0003, you started containers yourself with `docker run`. That is like cooking for yourself. You stand in the kitchen, and if something burns, you see it.

Now imagine a small restaurant. You cannot stand next to every pan. You need a **head chef**. You say: "I always want two people at the salad station." If one of them goes home sick, the head chef calls somebody else. You do not have to be there.

**Docker Swarm is this head chef.** You do not say "start this container". You say "I want two copies of this program, always". Swarm starts them, watches them, and replaces a copy that stops.

Does this sound familiar? Kubernetes does the same (Lesson 0005). The difference is the size. Swarm is one head chef in one restaurant. Kubernetes is the head office of a large chain, with many more rules and tools.

```text
your wish                      what Swarm does                what really runs

"shop: 2 copies of web"  ──►  Service  shop_web
                                 ├── Task shop_web.1   ──►   Container shop_web.1.x7k2…
                                 └── Task shop_web.2   ──►   Container shop_web.2.p9f4…
```

Read the picture from left to right. You write down a wish. Swarm turns it into a service. The service has one task for each copy. Each task has one container. The name of the container is made of the stack (`shop`), the service (`web`), the number of the copy, and a random ending.

---

## 2. Why Do We Use It?

**Without an orchestrator:** you start a website with `docker run`. At three in the morning, the program crashes. The website stays down until somebody wakes up. To install a new version, you stop the old container, and customers see an error in between.

**With Swarm:** the crashed copy is replaced within seconds. A new version replaces the copies one after the other. If the new version does not start, you go back with one command.

**Why not always Kubernetes?** Kubernetes can do more, but it needs more knowledge, more memory and more care. Swarm is already inside Docker. One command switches it on. Many companies have one or two older servers with Swarm, next to a large Kubernetes cluster. As a DevOps person you will probably meet one.

**When is Swarm the wrong choice?**

* **Many teams, many services, GitOps, automatic scaling.** Use Kubernetes. Swarm has nothing like ArgoCD or an autoscaler inside.
* **One quick test.** Use `docker run --rm`. You do not need an orchestrator for it.
* **One small server with one program.** Docker Compose (Lesson 0003) is often enough.

### If you know Kubernetes: a small dictionary

| Docker Swarm | Kubernetes | Remember |
| :--- | :--- | :--- |
| Stack | A folder of manifests, or an ArgoCD Application | A group that belongs together |
| Service | Deployment **and** Service | Swarm does both jobs with one object |
| Task | Pod | One copy |
| `docker stack deploy` | `kubectl apply` | Send your wish |
| `docker service update --image` | `kubectl set image` | Change the version |
| `docker service ps` | `kubectl get pods` and `describe` | The copies, and why they failed |
| `docker service logs` | `kubectl logs deploy/…` | Read the diary |
| Overlay network | The Pod network (CNI) | Connects containers |
| Secret | Secret | A small file inside the container |
| Published port on every node | NodePort | You can knock at any computer |

---

## 3. How Does It Work?

### 3.1 Managers and workers

A Swarm has two kinds of computers. A **manager** keeps the list of wishes and decides which computer runs which copy. A **worker** only runs containers. In a small Swarm, one computer does both. Your laptop will be such a one-computer Swarm.

A larger Swarm has several managers. They vote, like the etcd members in Lesson 0015. So you use 1, 3 or 5 of them.

### 3.2 A service is a wish, a task is one try

The wish is called **desired state**. Swarm compares it with reality, again and again.

* You wish for two copies. Only one runs. Swarm starts another one.
* A container stops. Swarm does not repair it. It makes a **new task** with a new container.

This has one important effect: **container names and IDs change all the time.** After every update, the random ending is new. Never write a container ID into a script or a note. Look it up again when you need it.

### 3.3 One door for all copies

Each service gets one name in the network. If a container asks for `http://web`, Swarm sends the question to one of the copies. This is like a Kubernetes Service.

You can also **publish** a port, for example 8080. Then Swarm opens this port on *every* computer of the Swarm. A visitor can knock at any of them. Swarm carries the visitor to a computer that has a copy. This is called the **routing mesh**.

**Now try it.** Do 6.1 to 6.3 in Section 6. You turn on Swarm and start two copies of a small website.

### 3.4 What happens during an update?

You tell Swarm: "use this new image". Then it replaces the copies step by step.

```mermaid
flowchart TD
    A["You name a new image"] --> B{"Which order?"}
    B -->|"stop-first (the default)"| C["Stop one old copy, then start a new one"]
    B -->|"start-first"| D["Start a new copy, wait until it works, then stop an old one"]
    C --> E{"Does the new copy work?"}
    D --> E
    E -->|"yes"| F["Continue with the next copy"]
    E -->|"no"| G["Pause. The other old copies keep working"]
```

In words: there are two orders. With `stop-first`, an old copy goes first, and then the new one comes. This needs no extra memory. But if you have only *one* copy, there is a short break. With `start-first`, the new copy starts before the old one goes. There is no break, but for a moment you need memory for both. In both cases, Swarm looks at the new copy. If it fails, the update pauses.

**Two traps to remember:**

1. **The same name is not a new version.** Suppose you build a new image, and you call it `shop-web:latest` again. For an image that exists only on your computer, Swarm compares the text. `shop-web:latest` is the same text as before, so it does nothing. The old version keeps running.

   The remedy: give every build its own tag, for example the short commit SHA (Lesson 0013). The switch `--force` also replaces the copies, but then you still do not know which version runs, and you cannot go back.
2. **A changed file inside a container is lost.** A new task starts from the image. Everything that you repaired by hand inside the old container is gone. Repair the image or the Compose file instead.

**Now try it.** In 6.4 to 6.6, you do a good update, then a bad one, and then you go back.

> 🔎 **Going deeper (optional, skip on first read): `latest` with a registry**
>
> If the image comes from a registry, `docker service update --image app:latest app` asks the registry for the current **digest**, the exact fingerprint of the content. If `latest` now points to other content, the digest is different, and Swarm does replace the copies.
>
> Swarm cannot do this for an image that was only built locally. It prints a warning: `image … could not be accessed on a registry to record its digest`. In a Swarm with several computers, this is a real problem: each computer may have a different image with the same name, or none at all. So a Swarm with several nodes needs a registry.

> 🔎 **Going deeper (optional, skip on first read): why there is no Docker on Kubernetes servers**
>
> Docker itself uses a smaller program called **containerd** to run containers. Modern Kubernetes talks to containerd directly, through a standard called **CRI** (container runtime interface). So on a Kubernetes node, the command `docker` usually does not exist. You use `crictl` instead. Lesson 0006 explains this, and Section 6.11 shows the commands.

---

## 4. Decision Tree

```text
You are on a Docker or Swarm server. What do you need?
│
├── To see something (changes nothing)
│   ├── What is running? ................... docker service ls   (without Swarm: docker ps)
│   ├── Why is a service 0/1? .............. docker service ps NAME --no-trunc
│   ├── What does the program say? ......... docker service logs --tail 50 NAME
│   └── How is it configured? .............. docker service inspect --pretty NAME
│
├── To look inside a container
│   └── First find the ID .................. docker ps | grep NAME
│       then ............................... docker exec -it ID sh
│
├── To change something
│   ├── Only a new version of the image .... docker service update --image NEW NAME
│   ├── Something in the Compose file ...... docker stack deploy -c FILE STACK
│   └── The new version is bad ............. docker service rollback NAME
│
└── The disk is full
    ├── First look ......................... docker system df
    └── Then delete ........................ builder cache first, unused images second,
                                             volumes NEVER without checking
```

Start on the left. The first branch is always safe. If you are not sure, stay there and read more before you change anything.

---

## 5. Tradeoffs

### 5.1 Four ways to run containers

| | `docker run` | Compose | Swarm | Kubernetes |
| :--- | :--- | :--- | :--- | :--- |
| **Good for** | A quick test | One server, a few programs | One to a few servers | Many servers and teams |
| **Restarts a crashed copy** | Only with `--restart` | Only with `restart:` | Yes | Yes |
| **Update without a break** | No | No | Yes | Yes |
| **Go back with one command** | No | No | Yes | Yes |
| **Effort to learn** | Very small | Small | Medium | Large |
| **People who can help you** | Many | Many | Fewer every year | Many |

### 5.2 Two ways to change a service

| | `docker service update --image` | `docker stack deploy -c FILE` |
| :--- | :--- | :--- |
| **Changes** | One service, one thing | Everything in the file |
| **Good for** | Only the version is new | Ports, settings or volumes changed |
| **Danger** | The file still names the old version. The next `stack deploy` brings it back! | A mistake in one line can change a service that you did not want to touch |

**Recommendation:** write the new tag into the file, and use `stack deploy`. Then the file always tells the truth. This is the same idea as GitOps (Lesson 0014).

### 5.3 Not only containers: four ways to run many copies

One copy of a program is risky. The machine can die, the program can crash, or too many visitors can arrive. So you want several copies, and somebody who looks after them.

The job has many parts. Somebody must choose a server for each copy, bring out new versions, and go back if one is bad. Somebody must add copies when many visitors come, replace broken ones, and share the visitors among them. The copies also need their settings, their passwords, the right disk, and a way to find other programs. All this together is called **orchestration**.

This job was there long before containers. Today there are four common ways to do it:

1. **Fixed servers.** You have a list of servers. A tool such as Ansible installs the program on each one, and updates them in place, a few at a time.
2. **Virtual machines.** You build an image of a whole server and start many copies of it. A new version means new servers (Lesson 0025, Section 3.6).
3. **Containers.** Swarm and Kubernetes. A new version means new containers. Several containers share one server, so less of its power is wasted.
4. **Serverless.** You hand over only your code. The provider runs it when something happens: a web request, a new file, a message. There are still servers, but you never see them.

| | Fixed servers | Virtual machines | Containers | Serverless |
| :--- | :--- | :--- | :--- | :--- |
| **A new version takes** | Up to an hour | Several minutes | A few minutes | Often under a minute |
| **Go back** | Hard, the old state is gone | Easy, old image | Easy, old image | Easy, old version |
| **Replaces a broken copy** | You do it | Automatic | Automatic | Automatic |
| **You look after** | Servers and programs | Images and servers | The cluster **and** containers | Only your code |
| **The same on a laptop** | Rarely | Rarely | Yes | With helper tools |
| **Looking inside at a fault** | Easy | Easy | More layers | Hard |

**More about serverless.** The classic form is called **FaaS**, "functions as a service". A *function* is one small piece of code with one job. You pay only while it runs. If nobody comes, you pay nothing for running it. That is attractive for rare or very uneven work. It also has a nice side effect: if you make the code twice as fast, the bill for its running time falls by about half.

It has limits too, because the provider shares its machines among many customers:

* **Time and size.** A function may run only for some minutes. The package with your code, and the data that goes in and out, may not be too large.
* **No memory of its own.** What it writes to its disk can be gone at the next call. Long connections, for example to a database, need extra help.
* **Little control.** You cannot choose the machine, so you have little influence on its speed. You cannot log in to search for a fault.
* **A slow first visitor.** After a pause, the code must be loaded first. This is called a **cold start**.
* **Moving away is work.** Each provider wants functions to be written in its own way.

Some providers also run containers or databases in a serverless way. You get fewer limits, but often a part of the savings disappears.

When you compare such tools, ask two different questions. **What can it do?** And **how well does it do it for us**: how fast, how easy to repair, how easy to learn? A tool can win the first question and still be wrong for a small team.

---

## 6. Commands and Hands-On

Sections 6.1 to 6.8 run on your laptop. Sections 6.9 to 6.11 show a company. Read along there.

### 6.1 Switch Swarm on

**Step 1.** Check that Docker works.

```bash
docker ps
```

**What you should see**: a table heading, perhaps with some containers. If you read `Cannot connect to the Docker daemon`, start Docker first (Lesson 0003).

**Step 2.** Turn your laptop into a Swarm with one node.

```bash
docker swarm init
```

**What you should see**: `Swarm initialized: current node (…) is now a manager.` After it comes a long command with a token. Other computers could use it to join. You do not need it.

*If it fails*:

* `could not choose an IP address to advertise`: your laptop has several network addresses. Use `docker swarm init --advertise-addr 127.0.0.1`.
* `This node is already part of a swarm`: you did this step before. Continue.

**Step 3.** Look at your cluster.

```bash
docker node ls
```

**What you should see**: one line with the name of your computer, `Ready`, `Active` and `Leader`. Your normal containers still work as before.

### 6.2 Build two versions of a small website

**Step 4.** Make a folder.

```bash
mkdir -p ~/swarm-lab
```

```bash
cd ~/swarm-lab
```

**Step 5.** Save this as `Dockerfile`.

```dockerfile
FROM nginx:1.27-alpine
ARG VERSION=unknown
RUN echo "Hello from the shop, version $VERSION" > /usr/share/nginx/html/index.html
```

* `FROM`: start with the small web server nginx.
* `ARG`: accept a value during the build. Here it is the version.
* `RUN echo …`: write one sentence into the page that nginx shows.

**Step 6.** Build version 1.

```bash
docker build --build-arg VERSION=1 -t shop-web:1 .
```

**Step 7.** Build version 2.

```bash
docker build --build-arg VERSION=2 -t shop-web:2 .
```

**What you should see**: each build ends with a line that names your image, `shop-web:1` and `shop-web:2`. In real life, the tag would be the commit SHA. Here, short numbers are easier to read.

### 6.3 Your first stack

**Step 8.** Save this as `stack.yaml`.

```yaml
services:
  web:
    image: shop-web:1
    ports:
      - "8080:80"
    healthcheck:
      test: ["CMD", "wget", "-q", "-O", "/dev/null", "http://127.0.0.1/"]
      interval: 5s
      timeout: 2s
      retries: 3
    deploy:
      replicas: 2
      update_config:
        order: start-first
        failure_action: pause
      resources:
        limits:
          memory: 64M
```

You know most of it from Lesson 0003. Section 7.1 explains the new part, `deploy`, line by line.

**Step 9.** Send your wish to Swarm. `-c` names the file. `shop` is the name of the stack.

```bash
docker stack deploy -c stack.yaml shop
```

If you read `unsupported Compose file version`, your Docker is older. Write `version: "3.8"` as the first line of the file, and try again.

**What you should see**: `Creating network shop_default` and `Creating service shop_web`. A newer Docker also talks about `--detach`. You can ignore this. You may also see a warning that the image could not be accessed on a registry. That is correct: the image exists only on your laptop. For one computer, this is fine.

**Step 10.** Ask whether the wish came true.

```bash
docker service ls
```

**What you should see**:

```text
ID             NAME       MODE         REPLICAS   IMAGE        PORTS
k3x9q2v7m1aa   shop_web   replicated   2/2        shop-web:1   *:8080->80/tcp
```

**How to read it**: `REPLICAS 2/2` means "two are running, two are wanted". The left number is reality. The right number is your wish. During the first seconds you may see `0/2`, because the health check needs a moment. Ask again.

**Step 11.** Visit the website.

```bash
curl http://localhost:8080
```

**What you should see**: `Hello from the shop, version 1`. If you see an error or nothing at all, wait ten seconds and try again. If that does not help, use `http://127.0.0.1:8080` instead of `localhost`, here and in all later steps.

If port 8080 is already in use on your laptop, write `"8081:80"` in the file, and do Step 9 again.

**Step 12.** See the two copies.

```bash
docker service ps shop_web
```

**What you should see**: two lines, `shop_web.1` and `shop_web.2`, both with `Running`.

**Step 13.** Now be the bad luck. First find a container.

```bash
docker ps | grep shop_web
```

The first column is the container ID. Use one of *your* IDs in the next command. `-f` stops and removes the container at once.

```bash
docker rm -f 5bb0c92f8278
```

**Step 14.** Look again.

```bash
docker service ps shop_web
```

**What you should see**: after a few seconds, there are three lines. One old task says `Shutdown` and `Failed`. A new one runs in its place. You did not start it. The head chef called somebody else.

### 6.4 A good update

**Step 15.** Open `stack.yaml`, and change `shop-web:1` to `shop-web:2`. Then deploy again.

```bash
docker stack deploy -c stack.yaml shop
```

**What you should see**: `Updating service shop_web`.

**Step 16.** Watch the copies. `watch` repeats a command every two seconds. Stop it with `Ctrl+C`. (On macOS, `watch` is usually not installed. Repeat the command by hand.)

```bash
watch docker service ps shop_web
```

**What you should see**: new tasks appear with `shop-web:2`, and the old ones change to `Shutdown`.

**Step 17.** Ask the website.

```bash
curl http://localhost:8080
```

**What you should see**: `version 2`.

### 6.5 A bad update, and the way back

**Step 18.** Ask for a version that does not exist. We do this on purpose.

```bash
docker service update --image shop-web:3 shop_web
```

**What you should see**: Docker shows its progress, and the same line about `No such image` comes back several times. Perhaps it ends with `update paused`. If it does not end, press `Ctrl+C`. This stops only the display.

**Step 19.** Are your customers in trouble?

```bash
curl http://localhost:8080
```

**What you should see**: still `version 2`. With `start-first`, Swarm does not remove an old copy before a new one works.

**Step 20.** Find the reason. `--no-trunc` means "do not cut the text".

```bash
docker service ps shop_web --no-trunc
```

**What you should see**: some tasks with `Rejected` and, in the column `ERROR`, the text `"No such image: shop-web:3"`. **This is the most important command of the whole lesson.** `docker service ls` tells you *that* something is wrong. This one tells you *why*.

**Step 21.** Go back to the last version.

```bash
docker service rollback shop_web
```

**What you should see**: `rollback: … completed` or `Service shop_web converged`. "Converged" means: reality is the same as the wish again.

**Step 22.** Check it.

```bash
docker service ls
```

**What you should see**: `2/2` and `shop-web:2`.

### 6.6 Logs, scaling, and a look inside

**Step 23.** Read the diary of all copies together.

```bash
docker service logs --tail 20 shop_web
```

**What you should see**: lines that begin with the name of the task, for example `shop_web.1.x7k2…`. Behind it are the visits to the website. You also see the health check, which asks every five seconds.

**Step 24.** You need a third copy.

```bash
docker service scale shop_web=3
```

**What you should see**: after some seconds, `docker service ls` shows `3/3`. But your file still says `2`. The next `stack deploy` will bring it back to two. For a lasting change, change the file.

**Step 25.** Look inside one copy. First the ID, and then the shell.

```bash
docker ps | grep shop_web
```

```bash
docker exec -it 7d1e44aa90c3 sh
```

Inside, look at the page:

```bash
cat /usr/share/nginx/html/index.html
```

Leave the container with `exit`. `sh` exists in almost every image. `bash` often does not.

**Step 26.** Read the whole configuration of the service, in a form for people.

```bash
docker service inspect --pretty shop_web
```

**What you should see**: name, number of copies, update rules, image, limits and ports. This is useful on a server that somebody else has built.

### 6.7 A password as a secret

A password does not belong into an image, and not into the Compose file. Swarm can keep it for you. It stores the password in encrypted form and gives it only to the services that need it.

**Step 27.** Write a practice password into a file.

```bash
echo "practice-only" > db_password.txt
```

**Step 28.** Give it to Swarm.

```bash
docker secret create db_password db_password.txt
```

**What you should see**: a long ID. If Docker says that this secret already exists, you did this step before. Go on with Step 29.

**Step 29.** Delete the file. Swarm has its own copy now.

```bash
rm db_password.txt
```

**Step 30.** Let your service use the secret.

```bash
docker service update --secret-add db_password shop_web
```

**What you should see**: the copies are replaced, one after the other. Inside a container, the password is now the file `/run/secrets/db_password`.

**Step 31.** Prove it. Find a new container ID, and read the file.

```bash
docker ps | grep shop_web
```

```bash
docker exec 9ac0135be2f7 cat /run/secrets/db_password
```

**What you should see**: `practice-only`. So everybody who may use `docker exec` on this server can read the secrets of the containers. Protect the access to Docker well.

You cannot read a secret with `docker secret inspect`. You also cannot change one. For a new password, you create a second secret, such as `db_password_v2`, and tell the service to use it.

### 6.8 Clean the disk without losing data

**Step 32.** First look. This command changes nothing.

```bash
docker system df
```

**What you should see** (your numbers are different):

```text
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          41        6         18.2GB    15.9GB (87%)
Containers      9         6         310MB     12MB (3%)
Local Volumes   12        5         6.1GB     1.4GB (22%)
Build Cache     220       0         9.8GB     9.8GB
```

**How to read it**: `RECLAIMABLE` is the space that you could get back. Here, old images and the build cache are the big ones. The **build cache** holds pieces of earlier builds, so that the next build is faster.

**Step 33.** Delete the build cache. It is the safest thing to delete. The next build only takes longer.

```bash
docker builder prune
```

Docker asks whether you are sure. Answer `y`.

**What you should see**: `Total:` or `Total reclaimed space:` with a size.

There are two stronger commands. Read about them before you use them:

* `docker image prune -a` deletes every image that no container uses. That includes *your old versions*. If you built them on this server and never sent them to a registry, you cannot go back to them any more.
* `docker volume prune` deletes volumes that no container uses at the moment. Since Docker 23, it deletes only volumes *without a name*. With `--all`, it deletes the ones with a name too. Older versions always delete both. **A volume with a name can hold a real database.** If its container is only stopped or removed for a moment, the volume counts as "unused". Look at `docker volume ls` first, and ask yourself what each one contains. If you do not know, do not delete it.

**Step 34.** Clean up the practice, but **not yet**. The exercises in Sections 10 and 12 use the stack `shop`. After them, run these commands.

Remove the stack:

```bash
docker stack rm shop
```

Remove the secret:

```bash
docker secret rm db_password
```

Switch Swarm off. `--force` is needed because this node is the last manager. This forgets all services and secrets of this Swarm. On your laptop, that is what you want.

```bash
docker swarm leave --force
```

---

### 6.9 Read along: a deployment on a company server

> **You may skip Sections 6.9 to 6.11 on the first read.** Continue with Section 7.

Paloma has an older server, `prod-store-1`. It runs a Swarm stack with the name `store`: a web program (`store_app`) and an nginx in front of it (`store_webserver`).

**1. Change something in the Compose file.** First make a copy of the file with the date in its name. This is a cheap safety net.

```bash
cd /opt/shopapp
cp docker-compose.yml docker-compose.yml.bak.2026-10-02
nano docker-compose.yml
docker stack deploy -c docker-compose.yml --with-registry-auth store
docker service ls
```

* `--with-registry-auth` sends your registry login to all nodes. Without it, a node cannot download a private image, and the service stays at `0/1`.
* The last command checks the result. All services should be complete, for example `1/1`.

**2. Build and deploy a program that lives on the same server.**

```bash
git pull origin main
git log --oneline -1
docker build -t shop-backend:3f9a2c1 ./back-end
docker service update --image shop-backend:3f9a2c1 shop_backend
docker service ps shop_backend
```

* `git log --oneline -1` shows the newest commit. Its first seven characters become the tag.
* The new image has a new name, so Swarm really replaces the copy. And the old image is still there, if you need to go back.
* Do not forget to write the new tag into the Compose file too.

**3. A special trap with websites made with Next.js.** Some settings are baked into the website *while the image is built*. Their names begin with `NEXT_PUBLIC_`.

```bash
docker build -t shop-frontend:3f9a2c1 --build-arg NEXT_PUBLIC_API_BASE_URL=https://api.shop.example ./front-end
```

If you change such a setting only in the Compose file, nothing happens. You must build a new image.

**4. Test the nginx configuration before you restart nginx.**

```bash
docker ps | grep webserver
docker exec <id> nginx -t
docker service update --force store_webserver
```

The second command must say `syntax is ok` and `test is successful`. Only then restart. A broken file does not hurt a running nginx. It hurts at the next start, perhaps weeks later, in the middle of the night. `--force` replaces the container although nothing in the wish has changed.

### 6.10 Read along: is it the DNS of the server?

A `docker build` fails while it installs packages. Perhaps the containers cannot find names on the internet. Start a throwaway container with another DNS server:

```bash
docker run -it --rm --dns 8.8.8.8 alpine sh
```

If `ping -c 1 example.com` works in there, but not in a container without `--dns`, then the DNS settings of the server are the problem.

### 6.11 Read along: a Kubernetes server has no `docker`

On the Kubernetes servers `knode-01` to `knode-06`, you use `crictl`. You need it rarely: when the API server does not answer, or when an image does not arrive on one server.

```bash
sudo crictl ps | grep banking
sudo crictl logs --tail 50 <container-id>
sudo crictl images | grep banking
```

The commands look like the Docker commands that you know. The first one lists containers, the second one shows a log, and the third one lists the images that this server has already downloaded.

### 🔎 Going deeper (optional, skip on first read): all commands in one table

| Command / Switch | Plain-English Meaning | When You Use It |
| :--- | :--- | :--- |
| `docker service ls` | List all Swarm services and `RUNNING/DESIRED` replicas (`1/1`) | First command on any Swarm host |
| `docker service ps S --no-trunc` | Show task attempts **without cutting off** the `ERROR` message | Diagnosing `0/1` services |
| `docker service logs --tail N -f S` | Stream logs for all tasks of service `S` | Reading errors without hunting container IDs |
| `docker service update --image I S` | Roll service `S` onto image `I` | Deploying a new build |
| `docker service update --force S` | Force new tasks even when image tag didn't change | Restarting `:latest` or reloading mounted configs |
| `docker service rollback S` | Revert service `S` to its previous working spec | Emergency rollback |
| `docker service inspect --pretty S` | Print human-readable service configuration | Checking env vars, mounts, ports, update order |
| `docker stack deploy -c F --with-registry-auth N` | Create or update all services in stack `N` from Compose file `F` | Applying `docker-compose.yml` changes |
| `docker stack ps N` | List tasks across an entire stack | Checking overall stack health |
| `docker ps \| grep X` | Find current container ID for running service `X` | Getting `<id>` for `docker exec` |
| `docker exec -it ID sh` | Open interactive shell inside container | Inspecting app settings or static files |
| `docker exec ID cmd` | Run one command inside container and exit | `env`, `ls`, `nginx -t` |
| `docker logs --tail N -f ID` | Stream logs of a single container | Non-Swarm hosts |
| `docker inspect ID` | Dump full low-level container JSON (`Mounts`, `State`, `NetworkSettings`) | Debugging volume mounts or exit codes |
| `docker build -t T --build-arg K=V DIR` | Build image `T` passing build-time variables | Next.js / Go builds |
| `docker system df` | Show disk usage split by Images, Containers, Volumes, Build Cache | Disk-full troubleshooting |
| `docker image prune -a` | Delete all images not used by a running/stopped container | Reclaiming GB of old image layers |
| `docker builder prune` | Delete Docker BuildKit cache | Often the single biggest disk hog |
| `docker cp ID:/src ./dst` | Copy files between container and host | Grabbing dumps or inspecting container files |
| `docker network ls` / `inspect` | Inspect Swarm overlay or bridge networks | Fixing container-to-container DNS/routing |

More commands for low-level questions:

* `docker inspect <id> | grep -A 15 Mounts` shows which folders of the server are visible inside a container.
* `docker image inspect nginx:1.27 | grep -i created` shows when an image was built.
* `sudo crictl inspect <container-id> | grep -i image` shows the exact image of a container on a Kubernetes server.
* `sudo crictl rmi --prune` deletes unused images on a Kubernetes server. The kubelet normally does this by itself when the disk becomes full.

For a much longer reference, see the file `docker-swarm-command-handbook.md` in this folder.

---

## 7. Config and Output, Line by Line

### 7.1 The new part of `stack.yaml`

```yaml
    healthcheck:
      test: ["CMD", "wget", "-q", "-O", "/dev/null", "http://127.0.0.1/"]
      interval: 5s
      timeout: 2s
      retries: 3
    deploy:
      replicas: 2
      update_config:
        order: start-first
        failure_action: pause
      resources:
        limits:
          memory: 64M
```

* `healthcheck`: how can Docker find out whether the program works?
  * `test`: run this command inside the container. Here, `wget` asks for the page and throws the answer away. Only success or failure counts.
  * `interval`, `timeout`, `retries`: ask every 5 seconds, wait at most 2 seconds, and say "unhealthy" after 3 failures in a row.
* `deploy`: this part is for Swarm.
  * `replicas: 2`: two copies, always.
  * `order: start-first`: during an update, the new copy starts before the old one stops.
  * `failure_action: pause`: if a new copy fails, stop the update and wait for a person. With `rollback`, Swarm goes back by itself.
  * `memory: 64M`: a copy that wants more than 64 megabytes is stopped. So one hungry program cannot take the whole server down.

Without a health check, "the process has started" already counts as success. With one, Swarm waits until the page really answers. This is the same idea as a readiness probe in Kubernetes (Lesson 0007).

### 7.2 `docker service ps`: a service in trouble

```text
NAME                    IMAGE        NODE          DESIRED STATE  CURRENT STATE          ERROR
store_webserver.1       nginx:1.27   prod-store-1  Running        Starting 3 seconds ago
 \_ store_webserver.1   nginx:1.27   prod-store-1  Shutdown       Failed 10 seconds ago  "task: non-zero exit (1)"
 \_ store_webserver.1   nginx:1.27   prod-store-1  Shutdown       Failed 40 seconds ago  "task: non-zero exit (1)"
```

* The first line is the newest try. It is starting at the moment.
* The lines with `\_` are earlier tries of the *same* copy. There are two of them.
* `DESIRED STATE` is what Swarm wants for this task. `CURRENT STATE` is what really happened.
* `non-zero exit (1)`: the program started and ended with an error. (Remember: exit code `0` means success, every other number means a problem.)

What does the whole picture say? The program crashes about every 30 seconds, and Swarm tries again each time. The image is fine, because the program did start. So the next command is `docker service logs --tail 50 store_webserver`.

### 7.3 The name of a container

```text
shop_web.1.psuixkyx0y59n11dd67d2wdlx
│    │   │ │
│    │   │ └ the ID of the task (new after every replacement)
│    │   └ the number of the copy
│    └ the service
└ the stack
```

### 🔎 Going deeper (optional, skip on first read): reference for four topics

These blocks are a dictionary, not a text. Look something up when you need it.

```text
FIELD: deploy.update_config.order (docker-compose.yml)
TYPE: String
MEANING: Controls whether Swarm stops an old task before starting its replacement, or starts the replacement first during a rolling update.
EXPECTED VALUES: "stop-first" (default) or "start-first".
EXAMPLE:
  deploy:
    update_config:
      parallelism: 1
      order: start-first
WHY IT EXISTS: Lets single-replica stateless web services achieve zero-downtime updates when extra RAM is available.
OPERATIONAL USE: Set to `start-first` on HTTP backends that do not hold exclusive file locks or fixed host ports; keep `stop-first` on databases or tight-RAM hosts.
OUTPUT INTERPRETATION: Under `start-first`, `docker service ps` briefly shows two `Running` tasks before the old one transitions to `Shutdown`.
TROUBLESHOOTING: If `start-first` stalls at `Pending`, check if the service binds an exclusive host port (`mode: host`) or if the node lacks enough reserved memory for two simultaneous containers.
RELATED FIELDS: deploy.update_config.failure_action, deploy.update_config.parallelism
```

```text
FIELD: log-opts (max-size / max-file) in /etc/docker/daemon.json
TYPE: JSON Object (String values)
MEANING: Caps the maximum size and rotated file count of Docker's default `json-file` container logs on disk.
EXPECTED VALUES: `max-size` like `"50m"` or `"100m"`, `max-file` like `"3"` or `"5"`. Default without setting is **unlimited**!
EXAMPLE:
  {
    "log-driver": "json-file",
    "log-opts": {
      "max-size": "50m",
      "max-file": "3"
    }
  }
WHY IT EXISTS: Without log rotation, chatty containers write gigabytes into `/var/lib/docker/containers/*/*-json.log` until the host root disk hits 100%.
OPERATIONAL USE: Configure on every Docker/Swarm host during initial setup. The Docker daemon reads this setting only at its start, so plan a restart of Docker (`sudo systemctl restart docker`) in a quiet hour. This normally restarts the containers too.
OUTPUT INTERPRETATION: Only newly created containers pick up `daemon.json` log limits. Existing containers keep their old log config until they are created again.
TROUBLESHOOTING: If `df -h` shows `/` full while `docker system df` looks small, check large `*-json.log` files inside `/var/lib/docker/containers/`.
RELATED FIELDS: registry-mirrors, dns
```

```text
FIELD: --with-registry-auth (docker stack deploy / service update)
TYPE: CLI Boolean Switch
MEANING: Encrypts and forwards your current `~/.docker/config.json` registry credentials to Swarm manager/worker nodes so they can pull private images.
EXPECTED VALUES: Present or absent (required whenever pulling from private GitLab/Harbor registries in Swarm).
EXAMPLE: docker stack deploy -c docker-compose.yml --with-registry-auth store
WHY IT EXISTS: Swarm tasks are scheduled asynchronously across nodes, which do not automatically read your interactive `docker login` session unless credentials are stored in the Swarm Raft log.
OPERATIONAL USE: Always include on `docker stack deploy` when services pull private images.
OUTPUT INTERPRETATION: Missing this flag causes tasks to stay `0/1` with `No such image` or `pull access denied` in `docker service ps --no-trunc`.
TROUBLESHOOTING: Make sure you ran `docker login <registry>` as the same user before running `stack deploy --with-registry-auth`.
RELATED FIELDS: --resolve-image, docker login
```

```text
FIELD: crictl Namespace (k8s.io) vs ctr Default Namespace
TYPE: CLI Context / containerd Namespace
MEANING: containerd isolates images and containers into namespaces; Kubernetes stores all cluster Pod images in `k8s.io`.
EXPECTED VALUES: `crictl` targets `k8s.io` automatically; `ctr` defaults to `default` unless `-n k8s.io` is passed.
EXAMPLE: sudo crictl images | grep banking
WHY IT EXISTS: Allows multiple orchestrators (Kubernetes, BuildKit, plain containerd) to share one containerd daemon without colliding.
OPERATIONAL USE: Used directly on `knode-01..06` when debugging `ImagePullBackOff` or reading logs if `kubelet`/`kube-apiserver` is unreachable.
OUTPUT INTERPRETATION: Empty output from `sudo ctr images ls` does NOT mean images are missing—you forgot `-n k8s.io` (or should use `crictl images`).
TROUBLESHOOTING: If `crictl` prints `connect: no such file or directory`, verify `/etc/crictl.yaml` points to `unix:///run/containerd/containerd.sock`.
RELATED FIELDS: /etc/containerd/config.toml, registry mirrors
```

---

## 8. What Can You Change?

"Blast radius" means: how much breaks if this value is wrong?

| Setting | Where | Default | What it does, and the blast radius |
| :--- | :--- | :--- | :--- |
| `replicas` | `stack.yaml`, `deploy` | `1` | More copies survive more trouble, and need more memory. **Low.** |
| `update_config.order` | `stack.yaml`, `deploy` | `stop-first` | `start-first` avoids a break. It needs memory for one more copy. Do not use it for databases: two copies must not use the same files. **Medium.** |
| `update_config.failure_action` | `stack.yaml`, `deploy` | `pause` | `rollback` goes back without asking. Good with a health check. **Medium.** |
| `restart_policy` | `stack.yaml`, `deploy` | `any` | `on-failure` with `max_attempts` stops endless restarts. But then nobody starts the program again, either. **Medium.** |
| `resources.limits` | `stack.yaml`, `deploy` | No limit | Protects the server from one hungry program. Too small: the program is killed. **Medium.** |
| `log-opts` | `/etc/docker/daemon.json` | **No limit** | Without it, the logs of a talkative container can fill the whole disk. **High.** |
| `registry-mirrors` | `/etc/docker/daemon.json` | none | Where to get public images if Docker Hub is slow or blocked. **Medium.** |
| `dns` | `/etc/docker/daemon.json` | From the server | Other DNS servers for all containers. **High**, because every container uses it. |

A mistake in `daemon.json` has the largest blast radius of all. If the file is not correct JSON, Docker does not start, and *no* container runs. Check the file with `dockerd --validate` before you restart Docker.

---

## 9. Troubleshooting

### Story 1: A service stays at `0/1`

**What you see.** After a deployment, `docker service ls` shows `store_app 0/1`.

**What is happening.** Swarm tries to start the copy, and it fails every time. There are three possible reasons: the image does not arrive, the program crashes, or there is no suitable place.

**How to find it.**

1. Read the column `ERROR`.
   ```bash
   docker service ps store_app --no-trunc
   ```
2. If a program started and crashed, read its last words.
   ```bash
   docker service logs --tail 100 store_app
   ```

**The fix.**

* `No such image` or `pull access denied`: the node cannot get the image. Log in with `docker login`, and deploy again with `--with-registry-auth`. Or check the tag for a typing mistake.
* `task: non-zero exit (1)`: the program has a problem. The log names it.
* `no suitable node (insufficient resources)`: you asked for more memory or CPU than any node has free.
* `port is already allocated` or `already in use`: another program has this port. `sudo ss -tlnp | grep :80` shows which one.

**How to avoid it.** Look at `docker service ls` after *every* deployment. "The command gave no error" does not mean "the program runs".

### Story 2: The website has no colours after an update

**What you see.** The pages appear, but without colours and pictures. The browser gets a 404 for all addresses that begin with `/static/`.

**What is happening.** The program works, but its **static files** (pictures, colours, scripts) are missing. In this kind of web program (it uses a framework called Django), a command with the name `collectstatic` must collect them in one folder. Somebody forgot this step in the image.

**How to find it.**

1. Find the container.
   ```bash
   docker ps | grep store_app
   ```
2. Look for the files.
   ```bash
   docker exec <id> ls /app/static/admin/
   ```
   The folder is empty or does not exist.

**The fix.** Add `collectstatic --noinput` to the Dockerfile or to the start script. Then build a new image and deploy it.

**How to avoid it.** Do not copy the files into the running container by hand. It works, and everybody is happy, until the next update replaces the container. Then the same problem comes back, and nobody remembers why.

There is a second reason for the same picture. If the folder is a **volume**, Docker fills it from the image only once, when the volume is empty. After that, new files in a new image do not reach the volume.

### Story 3: "I updated it, but nothing changed"

**What you see.** You build the image again. You run `docker service update --image app:latest app`. Docker says at once `Service app converged`. The old version is still there.

**What is happening.** The name `app:latest` is the same as before. The image was built on this server, and there is no registry to ask. So for Swarm, nothing has changed (Section 3.4).

**How to find it.** `docker service ps app` shows no new task. The old one has been running for days.

**The fix.** Build with a new tag, for example `app:3f9a2c1`, and update to this tag. In an emergency, `--force` also replaces the copies.

**How to avoid it.** Never use the same tag twice.

### If you see this, look there

| What you see | Where to look |
| :--- | :--- |
| `0/1` in `docker service ls` | `docker service ps NAME --no-trunc`, column `ERROR` |
| `non-zero exit (137)` | The program was killed, often because it used too much memory. Check its limit. |
| `pull access denied` | `docker login`, and then `--with-registry-auth` |
| `port is already allocated` | `sudo ss -tlnp \| grep :80` |
| `no space left on device` | `docker system df`, then `docker builder prune` |
| `network … not found` | Somebody removed the network. Run `docker stack deploy` again. |
| `exec: "bash": executable file not found` | The image has no `bash`. Use `sh`. |
| `This node is not a swarm manager` | You are on a worker, or Swarm is switched off. |
| My change inside a container has gone | Containers are replaced. Change the image or the Compose file. |

---

## 9a. AI → Human Translator

AI assistants often write one long line. It may be correct, but you cannot check it step by step. Here you learn to take such lines apart. **Do not type the AI commands.** Read them, and compare them with the human version.

New signs that you will meet: `;` means "and then run the next command". `&&` means "run the next command only if this one worked". `2>/dev/null` throws error messages away. `$( … )` runs a command and puts its answer into the line.

### 9a.1 Checking Disk Usage Over SSH with `sshpass`
**AI command (for reading, not typing):**
```bash
export SSHPASS='<password>'; sshpass -e ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o ConnectTimeout=15 ubuntu@192.0.2.198 'sudo du -sh /var/opt/gitlab/* /opt/gitlab /var/log/gitlab /home /var/lib/docker 2>/dev/null | sort -rh | head -25' 2>&1 | grep -v "Warning: Permanently added"
```
**What each piece does:**

1. Export SSH password (`;`).
2. Run non-interactive SSH ignoring host key checks.
3. Measure 5 directories remotely with `du -sh`, sort largest-first, trim 25 lines.
4. Hide SSH warning.

**Human version (use SSH keys once with `ssh-copy-id`, then log in normally):**
1. SSH into the server:
   ```bash
   ssh ubuntu@192.0.2.198
   ```
2. Check largest directories cleanly:
   ```bash
   sudo du -sh /var/opt/gitlab/* | sort -h
   ```
   ```bash
   sudo du -sh /var/lib/docker
   ```

### 9a.2 `system df` + Formatted Image Sizes in One Remote String
**AI command (for reading, not typing):**
```bash
sshpass -e ssh ubuntu@192.0.2.214 'docker system df; df -h / | tail -1; docker image inspect nginx:latest postgres:17 docs-web:latest --format "{{index .RepoTags 0}} {{.Size}}"'
```
**Piece-by-piece breakdown**: Connects remotely and runs `system df`, `df -h /`, and a Go-template `image inspect` loop.
**Human version (after `ssh ubuntu@192.0.2.214`):**
1. Check Docker usage:
   ```bash
   docker system df
   ```
2. Check root filesystem:
   ```bash
   df -h /
   ```
3. List images (`docker images` already shows the size in MB or GB. The column is called `SIZE`, or `DISK USAGE` since Docker 29.):
   ```bash
   docker images
   ```

### 9a.3 Reading 4 Dockerfiles in a `for` Loop
**AI command (for reading, not typing):**
```bash
for f in /home/you/banking/docker/dockerfile /home/you/profit/docker/dockerfile /home/you/auth/docker/dockerfile /home/you/pay_connector/docker/dockerfile; do echo "=== $f"; cat "$f"; done 2>/dev/null | head -120
```
**Piece-by-piece breakdown**: Loops over 4 Dockerfiles, prints header banners, concatenates all contents, and cuts at 120 lines.
**Human version (read or diff directly):**
1. Read one Dockerfile:
   ```bash
   cat ~/banking/docker/dockerfile
   ```
2. Compare two Dockerfiles directly:
   ```bash
   diff ~/banking/docker/dockerfile ~/profit/docker/dockerfile
   ```

### 9a.4 Subshell Capture `$APP` + `sh -c` Static File Copy
**AI command (for reading, not typing):**
```bash
APP=$(docker ps -qf name=store_app)
docker exec $APP sh -c 'rm -rf /app/static/admin && cp -r /usr/local/lib/python3.12/site-packages/django/contrib/admin/static/admin /app/static/'
```
**Piece-by-piece breakdown**: Captures container ID into `$APP`, deletes static folder inside, copies Django admin static files.
**Human version (inspect safely first, and fix permanently in Dockerfile):**
1. Find the container ID:
   ```bash
   docker ps | grep store_app
   ```
2. Open a shell inside and inspect `/app/static/` before deleting anything:
   ```bash
   docker exec -it <id> sh
   ```

The AI version also *deletes* a folder with `rm -rf` inside a running container before it looks. In Story 2, you saw why the lasting repair belongs into the Dockerfile.

---

## 10. Callouts

### ⚠️ Exam Alert

* `docker service update` without a change does nothing. `--force` replaces the copies anyway.
* `docker stack deploy` ignores `build:` in the Compose file. The image must exist before.
* `docker volume prune` can delete data, above all with `--all` or in an old Docker version. `docker builder prune` deletes only things that can be built again.
* A published port is open on **every** node of the Swarm, also on nodes without a copy.

### 🧠 Retrieval Practice

Answer without looking.

1. Which command tells you *why* a service is `0/1`? Which switch keeps the text complete?
2. Why should you never write down a container ID?
3. What is the difference between `stop-first` and `start-first`?

### ⚡ Common Mistake

* Repairing a file inside a running container, and believing that the problem is solved.
* Using the tag `latest` again and again, and wondering which version is running.
* Changing a service with `docker service update`, and forgetting to change the file. The next `stack deploy` undoes the work.

### 📋 Key Concept

**Containers come and go. The image, the Compose file and the volumes stay.** Every lasting change belongs into one of these three.

### 💡 Pro Tip

Use the short commit SHA as the tag. Then `docker service ls` tells you exactly which code is running, and the way back is only one command: update to the SHA before.

### 🔬 Hands-On Exercise

Use the stack `shop` from Section 6. (If you deleted it, repeat Steps 2 and 9.)

1. Build a third version with the text `version 3`. Which command do you need?
2. In `stack.yaml`, set the new image and `replicas: 3`. Deploy the file.
3. Check that `3/3` copies run, and that the website shows version 3.
4. Break the health check on purpose. In the file, change `http://127.0.0.1/` to `http://127.0.0.1/nothing-here`, and deploy again. Wait about a minute.
5. Which command shows you what is wrong? Does the website still work?
6. Repair the file, and deploy again.

**What you should see**: in step 5, `docker service ps shop_web --no-trunc` shows a new task that failed with a text about an unhealthy container. The website still answers, because the old copies are not removed before a new one is healthy. You have just seen why a health check is worth five lines.

**Answer to step 1**: `docker build --build-arg VERSION=3 -t shop-web:3 .`

---

## 11. Cheat Sheet

| Goal | Human-Way Command |
| :--- | :--- |
| List Swarm services | `docker service ls` |
| Why service is `0/1` (full error) | `docker service ps S --no-trunc` |
| Stream service logs | `docker service logs --tail 50 -f S` |
| Watch deploy settle | `watch -n 2 docker service ls` |
| Find live container ID | `docker ps \| grep S` |
| Shell inside container | `docker exec -it ID sh` |
| Deploy new image tag | `docker service update --image I:tag S` |
| Force restart with same tag | `docker service update --force S` |
| Roll back service spec | `docker service rollback S` |
| Apply Compose file to stack | `docker stack deploy -c docker-compose.yml --with-registry-auth N` |
| Build with build-time var | `docker build -t T --build-arg K=V DIR` |
| Readable service spec | `docker service inspect --pretty S` |
| Disk cleanup, safest first | `docker builder prune` |
| Disk cleanup, but old versions are gone too | `docker image prune -a` |
| On Kubernetes node (`knode-0x`) | `sudo crictl ps \| grep X` / `sudo crictl logs ID` |
| Change the number of copies | `docker service scale S=3` |
| Create a secret from a file | `docker secret create NAME FILE` |
| Switch Swarm on / off (laptop only!) | `docker swarm init` / `docker swarm leave --force` |

---

## 12. Exercises

### A. Knowledge check

1. You build `shop-web:latest` again on your server and run `docker service update --image shop-web:latest shop_web`. Why does nothing happen? Name two ways out.
2. What is the difference between a service, a task and a container?
3. Why is `docker volume prune` more dangerous than `docker builder prune`?

### B. Predict before you run

1. Your file says `replicas: 2`. You run `docker service scale shop_web=5`. Later, a colleague changes a port in the file and runs `docker stack deploy`. How many copies run then?
2. `docker system df` shows `Build Cache 18.4GB` and `Local Volumes 12GB (4GB reclaimable)`. Which command frees 18.4 GB without any danger for a database?

### C. Read this output

```text
NAME                    IMAGE        NODE          DESIRED STATE  CURRENT STATE          ERROR
store_webserver.1       nginx:1.27   prod-store-1  Running        Starting 3 seconds ago
 \_ store_webserver.1   nginx:1.27   prod-store-1  Shutdown       Failed 10 seconds ago  "task: non-zero exit (1)"
```

1. What does the sign `\_` mean?
2. Was the image downloaded? How do you know? Which command do you run next?

### D. Troubleshooting

A stack was deployed with a new private image. Now `docker service ls` shows `store_app 0/1`.

* Hint 1: which command tells you whether the image did not arrive, or the program crashed?
* Hint 2: does every node know your registry password?

### E. Challenge

Write down the commands for a careful update of the service `shop_backend` from Git. The code is in `./back-end`. Use one command per step: get the code, find the short SHA, build, update, check. (Section 6.9 shows an example.)

### F. Can you do this now?

* [ ] I can explain stack, service and task to a friend.
* [ ] I can deploy a stack from a file, and read `REPLICAS`.
* [ ] I can find the reason for `0/1`.
* [ ] I can update a service and go back.
* [ ] I know which clean-up command is safe, and which one needs care.
* [ ] I know why a change inside a container does not last.

### Quiz

**Question 1.** You built `shop-frontend:latest` again on the server and updated the service with the same name. The old website is still there. Why?
* A) Swarm keeps web pages in its memory.
* B) The name of the image did not change, so Swarm saw nothing to do.
* C) You must run `docker stack rm` before each update.
* D) nginx must be built again too.

**Question 2.** `docker service ls` shows `store_webserver 0/1`. What do you do first?
* A) `docker ps -a | grep webserver`, and guess
* B) `docker service ps store_webserver --no-trunc`, and then `docker service logs --tail 50 store_webserver`
* C) Restart the server
* D) Run the same `docker stack deploy` again

**Question 3.** A service has one copy and uses `stop-first`. What do customers notice during an update?
* A) Nothing, because Swarm never causes a break.
* B) A short break, because the old copy stops before the new one is ready.
* C) Both versions answer at the same time for some minutes.
* D) The website stays down until somebody runs `docker service rollback`.

---

### Answer Key

**A1.** The name is the same text as before, and there is no registry that could tell Swarm about new content. So the wish has not changed. Way one, the better one: build with a new tag for every version. Way two: add `--force`.

**A2.** A service is the wish: "two copies of this image". A task is one of these copies, or more exactly one try to run it. The container is the real box that the task starts. If the box breaks, Swarm makes a new task with a new container. The service stays.

**A3.** A volume can contain a database, and nobody can build that again. The build cache contains only pieces of earlier builds. Docker can create them again at any time.

**B1.** Two. `stack deploy` sends the whole wish from the file, and the file says `2`.

**B2.** `docker builder prune`. It deletes only the build cache.

**C1.** It marks an earlier try of the same copy.

**C2.** Yes. The program started and then ended with exit code `1`. Without an image, it could not start, and you would read `No such image`. Next: `docker service logs --tail 50 store_webserver`.

**D.** Run `docker service ps store_app --no-trunc`. If you read `No such image` or `pull access denied`, the node could not get the image. Run `docker login` for the registry, and deploy again with `docker stack deploy -c docker-compose.yml --with-registry-auth store`. If you read `non-zero exit`, the image arrived, and you need the log.

**E.**
1. `git pull origin main`
2. `git log --oneline -1` (for example `3f9a2c1`)
3. `docker build -t shop-backend:3f9a2c1 ./back-end`
4. `docker service update --image shop-backend:3f9a2c1 shop_backend`
5. `docker service ps shop_backend`, and look for `Running`

And write the new tag into the Compose file.

**Quiz 1: B.** The same name means the same wish.
* *Why not A?* Swarm does not store web pages.
* *Why not C?* That would switch off the whole stack for no reason.
* *Why not D?* nginx has nothing to do with the question whether Swarm replaces a copy.

**Quiz 2: B.** The first command separates "could not start" from "started and crashed". The second one shows the message of the program.
* *Why not A?* If the image never arrived, there is no container to find. The reason is only in `docker service ps`.
* *Why not C?* A restart does not repair a wrong file. And it stops all other services for a while.
* *Why not D?* The same wish leads to the same error.

**Quiz 3: B.** With one copy, there is a moment without any copy.
* *Why not A?* Swarm avoids the break only if another copy is working at that moment.
* *Why not C?* That happens with `start-first`, or with several copies.
* *Why not D?* If the new copy starts, everything is fine again. You need `rollback` only if it fails.

---

## Where to go next

**Lesson 0021** is about Git. It begins with a short repetition from zero. Then you learn what to do when two people change the same file, and how to undo a mistake that everybody has already received.

## Further reading

* Docker documentation, the chapters "Swarm mode overview" and "Deploy services to a swarm" (docs.docker.com).
* In this folder: `docker-swarm-command-handbook.md`, a long list of Swarm commands and switches.
* Brendan Burns, Joe Beda, Kelsey Hightower: *Kubernetes: Up and Running*, the chapter "Creating and Running Containers", for a second explanation of images and containers.
