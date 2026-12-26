# Lesson 0003: Containers and Docker from Zero

---

## Before you start

**After this lesson you will be able to:**

* Explain what a container is, and which problem it solves.
* Tell an image from a container, and a tag from a digest.
* Read a Dockerfile line by line, and write your own.
* Build, run, inspect, stop and remove a container.
* Connect containers with ports, volumes and networks, and start two of them with Docker Compose.
* Fix the errors that every beginner meets.

**Lessons to read first:** Lessons 0001 and 0002. From 0002 you need *process*, *port*, *environment variable* and *YAML*.

**What you need:** Docker. Section 6.1 shows how to check it. The first downloads need an internet connection. On Windows, type all commands in the Ubuntu
window of WSL.

**How to split it:**

* **First sitting:** Sections 1 and 2, then 3.1 and 3.2, then 6.1 to 6.3. You build your first image.
* **Second sitting:** 3.3 to 3.5, then 6.4 and 6.5, and Section 7.
* **Third sitting:** 3.6 to 3.8, then 6.6 to 6.8.
* **Fourth sitting:** Sections 9, 10 and 12, and at the very end the cleaning in 6.9.
* Sections 4 and 5 are for looking things up. Skip the 🔎 blocks on the first read.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Container** | A running program in its own closed box, with everything it needs |
| **Image** | The packed, read-only template from which containers are started |
| **Docker** | A popular tool to build images and run containers |
| **Docker daemon** | The part of Docker that works in the background and does the real job |
| **Dockerfile** | A text file with the steps to build an image |
| **Layer** | One saved step of an image. Images are stacks of layers |
| **Tag** | A human name for one version of an image, such as `1.0` |
| **Digest** | A fingerprint of an image, calculated from its content |
| **Registry** | A store for images. Docker Hub is the best-known one |
| **Volume** | A storage place that lives longer than a container |
| **Bind mount** | A folder of your own computer, shown inside a container |
| **Library** | Code that somebody else wrote and your program uses |
| **Kernel** | The heart of an operating system. It controls memory, processes and devices |
| **Docker Compose** | A tool that starts several containers from one YAML file |

---

## 1. What Is It?

### The problem, in daily life

You bake a cake at home. It is wonderful. You give the recipe to a friend. The friend's cake is flat.

The recipe was right. But the oven was different, the flour was different, and you forgot to write "eggs at room
temperature". You did not know that it mattered.

Software has the same trouble. A developer says the famous sentence: **"It works on my machine."** On the server it does not
start. The server has another version of Python. A library is missing. A setting was never written down.

### The idea

Do not send the recipe. Send the whole kitchen, with the cake in the oven.

A **container** is a running program in a closed box. In the box there is the program, the exact libraries it needs, and its
settings. The box behaves the same on your laptop, on a colleague's laptop and on a server.

The name comes from shipping. Before the steel shipping container, workers loaded barrels, sacks and boxes one by one. Then
the world agreed on one box size. Cranes, ships and trucks no longer care what is inside. Software containers do the same.
The tools that move and run them do not need to know if the program inside is written in Python, Go or Java.

### Image and container: the most important pair of words

* An **image** is the packed template. It lies on the disk and does nothing. It never changes.
* A **container** is one running box made from an image.

| Picture | Image | Container |
| :--- | :--- | :--- |
| Baking | The cookie cutter | One cookie |
| Your computer | An installed app | The app, open and running |

You can start ten containers from one image, just as one cutter makes ten cookies. If you bite one cookie, the cutter and the
other nine stay as they were.

### And what is Docker?

**Docker** is a tool that builds images and runs containers. It made containers popular from 2013 on. It is not the only one.
Podman is another. Kubernetes usually runs containers with a program called containerd (Lesson 0006 explains this).

The good news: they all use the same image format. An image that you build with Docker also runs in Kubernetes.

---

## 2. Why Do We Use It?

### Before containers

Paloma, our example shop from Lesson 0001, runs several services. Imagine them all on one server, without containers.

* `mart-sales`, the service for orders, needs version 3.10 of a language.
* `mart-banking`, the service for payments, needs version 3.13.
* Somebody updates a shared library for one of them. The other one stops.
* A new server must be prepared. The notes are two years old. It takes three days.

### With containers

* Each service brings its own versions in its own box. They no longer disturb each other.
* A new server needs only a container tool. Then the same images run there.
* The image that was tested is the image that ships. This is "build once, move the same package" from Lesson 0001.
* A box starts in seconds and is easy to throw away.

### Is it a virtual machine?

People often ask this. A **virtual machine** (VM) is a whole pretend computer. It has its own operating system, with its own
kernel. A container shares the kernel of the computer it runs on.

```
   VIRTUAL MACHINES                       CONTAINERS
+--------+  +--------+            +--------+ +--------+ +--------+
| App A  |  | App B  |            | App A  | | App B  | | App C  |
| Libs   |  | Libs   |            | Libs   | | Libs   | | Libs   |
| Kernel |  | Kernel |            +--------+ +--------+ +--------+
+--------+  +--------+            |      Container tool         |
|  Hypervisor        |            |      One shared kernel      |
|  Real computer     |            |      Real computer          |
+--------------------+            +-----------------------------+
```

**In words:** on the left, each app carries a full operating system, including a kernel. A **hypervisor** is the program that
runs virtual machines. On the right, the apps carry only their libraries. One kernel serves them all. So containers are
smaller and start faster. Virtual machines are separated more strongly.

Think of houses and flats. A house has its own foundation, pipes and roof. Flats share the building, but each has its own
door and lock. Very often you use both: containers that run inside virtual machines.

### When should you avoid containers?

* One small website on a hosting service may not need them.
* Programs with a graphical window are possible, but awkward.
* If you must run programs from people you do not trust, a container alone is a weak wall. Use virtual machines, or stronger
  tools (Lesson 0011).
* If nobody in the team understands them yet, plan time to learn first.

---

## 3. How Does It Work?

### 3.1 From text to a running box

```mermaid
flowchart LR
    A["Dockerfile and app.py"] -->|"docker build"| B["Image shop-api:1.0"]
    B -->|"docker run"| C["Container 1"]
    B -->|"docker run"| D["Container 2"]
    B -->|"docker push"| E["Registry"]
    E -->|"docker pull"| F["Image on a server"]
    F -->|"docker run"| G["Container on the server"]
```

**In words:** you write a Dockerfile next to your code. `docker build` turns both into an image. `docker run` starts
containers from the image, as many as you like. `docker push` sends the image to a registry. Another computer gets it with
`docker pull`, and runs the same thing.

### 3.2 Two halves: the client and the daemon

When you type `docker`, you use a small program, the **client**. It does not do much itself. It sends your wish to the
**daemon**, which works in the background. (A daemon is a background program. It is an old word for a helpful spirit.)

This explains the first error many people meet: `Cannot connect to the Docker daemon`. The client is fine. The helper is not
running.

👉 **Now try 6.1 to 6.3.** You check both halves, and build your first image.

### 3.3 Layers: why builds are fast

An image is a stack of thin sheets, called **layers**. Each step that changes files adds one sheet.

```
+-----------------------------------+
| Writable sheet (per container)    |  <- disappears with the container
+-----------------------------------+
| COPY app.py          (tiny)       |  \
| RUN  create a user   (tiny)       |   |  the image:
| Python 3.13          (big)        |   |  read-only, shared
| Debian Linux files   (big)        |  /
+-----------------------------------+
```

**In words:** read from the bottom to the top. The base is a small Linux. Then comes Python, then a user, then your file. The
image is these lower sheets together, and nobody can change them. When a container starts, it gets one thin sheet on top,
where it may write. When you remove the container, that top sheet is thrown away.

Two things follow from this.

**Good news: Docker reuses sheets.** You change only `app.py` and build again. Docker keeps the lower sheets and rebuilds
only the last one. This memory is the **build cache**. As soon as one step changes, all steps after it are built again. So we
put things that rarely change at the top of the Dockerfile, and our own code near the bottom.

The same is true on the way to other computers. Only the sheets that are missing there travel through the network. So a small
change is sent in a moment. But if one *big* sheet changes in every version, every release sends it again, to every server.

**A warning: a deleted file is still there.** Suppose that step 2 adds a password file, and step 3 deletes it. In the final
box you do not see it. But sheet 2 still contains it, and anyone with the image can take it out. **Never put a secret into an
image, not even for a moment.**

👉 **Now try step 4 of 6.3.** Build again without a change, and look for the word `CACHED`.

### 3.4 Tags and digests: the name of a version

A full image name has parts:

```
registry.example.com / shop / shop-api : 1.0
|                      |      |          |
|                      |      |          `-- tag: which version
|                      |      `------------- name of the image
|                      `-------------------- team or project
`------------------------------------------- registry: which store
```

**In words:** first the store, then the team, then the name, then the version after a colon. If you leave out the store, Docker
uses Docker Hub. If you leave out the tag, Docker uses `latest`.

`latest` is a trap. It sounds like "the newest". It is only a name, and the one you get when you say nothing. It can point to
one image today and another tomorrow. Two servers with "latest" may run different things.

A tag is a sticky note. Someone can move it to another image. A **digest** is a fingerprint, such as `sha256:4f3c...`. It is
calculated from the content, so it can never mean something else. Use clear tags such as `1.0` or a commit hash. Lesson 0006
says more about digests.

A store can be public or private. From a **public** one, everybody can download. A **private** one asks for a login. The
programs of your company belong in a private one.

### 3.5 Ports: a door in the box

A container has its own network. The program inside listens at port 8080 *of the box*. Your computer has a different port 8080.
You must connect them. This is called **publishing** a port:

```
-p 8090:8080
   |    |
   |    `-- the port inside the container
   `------- the port on your computer
```

**In words:** the left number is outside, the right number is inside. "Visitors who knock at 8090 on my computer go to 8080 in
the box."

Remember `localhost` from Lesson 0002. It means "me". Inside a container it means *the container*, not your laptop. If a
program in a box listens only on `127.0.0.1`, nobody outside can reach it, even with `-p`. It must listen on `0.0.0.0`.

👉 **Now try 6.4 and 6.5.** You open a door to your own container, and then ship a new version.

### 3.6 Volumes: things that must survive

The writable sheet disappears with the container. For a web service this is fine. For a database it would be a disaster.

A **volume** is a storage place that Docker keeps outside the box. You plug it into a folder of the container. The container
can be removed and replaced. The volume stays.

| Way to store | What it is | Good for |
| :--- | :--- | :--- |
| Writable sheet | Inside the container | Nothing that you want to keep |
| **Volume** | A place that Docker manages | Databases, uploaded files |
| **Bind mount** | A folder on your own computer | Settings files, and code while you develop |

👉 **Now try 6.6.** You destroy a database container, and the data survives.

### 3.7 Networks: boxes that talk

Containers on the same Docker network can call each other **by name**. Docker runs a small DNS for them. A container named
`shop-api` can be reached at `http://shop-api:8080`.

For this, create your own network. On the standard network, called `bridge`, names do not work.

Containers on the same network do not need `-p` to talk to each other. You need `-p` only for a door to the outside.

### 3.8 One box, one job

A container lives as long as its main process. That is the first program it starts. Inside the box it has PID 1. When it ends,
the container stops. This is not an error. It is the rule.

The main program must stay in the foreground. If it hides itself in the background, as on an old server, the box ends at once. It should also write its messages to the screen, and not to a file inside the box. Then `docker logs` can show them. You need no second program that watches the first one. If it ends, Docker or Kubernetes can start it again.

So give each box one job. The web server is one container. The database is another. Then each one can be started, stopped,
updated and watched alone.

Many people begin differently. They treat the box like a small server: five programs inside, a login with SSH, and updates by
hand. Then the box is hard to rebuild, and one sick program is hidden behind four healthy ones. If the box needs an update, build a
new image.

👉 **Now try 6.7 and 6.8.** Two boxes talk to each other, and then an image travels to a store.

### 🔎 Going deeper (optional, skip on first read)

**What is the box made of?** A container is not a real thing in Linux. It is a normal process with special treatment from the
kernel:

* **Namespaces** limit what the process can *see*. It gets its own list of processes, its own network and its own files.
* **Cgroups** (control groups) limit what it can *use*, such as memory and processor time.
* A **layered file system**, often OverlayFS, shows the stack of sheets as one normal folder tree.

On a Linux computer you can prove it. Start a container and run `ps aux` outside. You will find its process in the list, like
any other.

**Why do normal programs need the kernel at all?** Programs run in a part called **user space**. They may not touch the disk,
the network card or the memory of others. They must ask the kernel, which runs in its own protected part, **kernel space**.
So one crashed program does not crash the whole computer. It also shows the weak point of containers: all of them ask the
*same* kernel.

On macOS and Windows there is no Linux kernel. Docker Desktop starts a small hidden Linux virtual machine, and your containers
run there. This also explains why it needs memory even when you do nothing.

**Who agreed on the format?** The **Open Container Initiative** (OCI) writes the common rules for images and for running them.
That is why Docker, Podman and containerd understand the same images.

**Processor types.** An image is built for a type of processor. Many servers use `amd64`. Many new laptops use `arm64`. The
error `exec format error` usually means that the image was built for the other type. Section 9 mentions it again.

---

## 4. Decision Tree

### Where should this data live?

```
Would you be sad if the data disappeared with the container?
|
+-- No  --> Leave it in the container. Nothing to do.
|
+-- Yes --> Who writes it?
            |
            +-- The program (database, uploads)  --> Use a VOLUME.
            |
            +-- You, with an editor (settings)   --> Use a BIND MOUNT,
            |                                        read-only if possible.
            |
            +-- It is a password or key          --> Give it at start time.
                                                     Never put it in the image.
```

### Docker, Compose or Kubernetes?

```
How many containers, on how many computers?
|
+-- One container, one computer        --> docker run
|
+-- Several containers, one computer   --> Docker Compose
|
+-- Many containers, several computers --> An orchestrator:
                                           Kubernetes (Lesson 0004)
                                           or Docker Swarm (Lesson 0020)
```

**In words:** pick the smallest tool that fits. Compose on one good server serves many real companies well. Move on when one
computer is not enough, or when the service must survive the loss of a computer.

---

## 5. Tradeoffs

| Choice | What you gain | What you pay |
| :--- | :--- | :--- |
| **Container** instead of installing on the server | Same behaviour everywhere, easy to replace | One more tool to learn and to update |
| **Container** instead of a VM | Small and quick to start | A weaker wall between apps |
| **Small base image** (`slim`, `alpine`) | Fast to move, fewer parts to attack | Handy tools are missing when you look for a problem |
| **Full base image** | Everything is there | Big, slow to move, more security updates |
| **Fixed tag** (`1.0`) | You know what runs | You must change the number for each version |
| **`latest`** | Nothing to think about today | Surprises later |
| **Bind mount** | See your edit at once | Depends on the folders of one computer |
| **Volume** | Independent of your folders | You cannot see it easily in a file manager |

About `alpine`: this very small Linux uses another basic library than most systems. Most programs do not care. Some do, and
then you look for a strange error. `slim` images are a calm first choice.

---

## 6. Commands and Hands-On

### 6.1 Check Docker

* **Linux:** install Docker Engine. The official page "Install Docker Engine" has steps for each Linux.
* **macOS and Windows:** install Docker Desktop. On Windows, turn on its WSL connection. Docker Desktop is free for learning.
  Larger companies need a paid plan.

**Step 1.** Ask both halves for their version.

```bash
docker version
```

**What you should see:** two blocks, `Client:` and `Server:`. If only the client answers, the daemon is not running. Start
Docker Desktop, or on Linux run `sudo systemctl start docker`.

> **On Linux you may see `permission denied while trying to connect to the Docker daemon socket`.** You can put `sudo` in front
> of each command. Many people add their user to the group `docker` instead: `sudo usermod -aG docker sam`, with your own user
> name, and then log out and in. Know what this means: a member of this group can get full control of the computer.

**Step 2.** Run the smallest container in the world.

```bash
docker run hello-world
```

**What you should see:** a few lines about downloading, and then a text that begins with `Hello from Docker!`. Docker did not
find the image on your computer, so it fetched it from Docker Hub, started a container, printed the text, and stopped.

### 6.2 Write the app

We build `shop-api`, a tiny shop service. We use it again in Lesson 0004. It needs only Python, and Python will be *inside* the
box.

**Step 1.** Make a folder, and go in.

```bash
mkdir -p ~/devops-lab/0003
```

```bash
cd ~/devops-lab/0003
```

**Step 2.** Create the file `app.py`. This one is long, so you may paste it.

```bash
nano app.py
```

```python
import os
import signal
import socket
import sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

PORT = int(os.environ.get("PORT", "8080"))
GREETING = os.environ.get("GREETING", "Hello from shop-api")
VERSION = "1.0"


class Shop(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/":
            self.answer(200, f"{GREETING} | version {VERSION} | host {socket.gethostname()}\n")
        elif self.path == "/healthz":
            self.answer(200, "ok\n")
        else:
            self.answer(404, "no such page\n")

    def answer(self, code, text):
        self.send_response(code)
        self.send_header("Content-Type", "text/plain")
        self.end_headers()
        self.wfile.write(text.encode())


def stop(signum, frame):
    print("got a stop signal, closing the shop", flush=True)
    sys.exit(0)


signal.signal(signal.SIGTERM, stop)
print(f"shop-api {VERSION} listens on port {PORT}", flush=True)
ThreadingHTTPServer(("0.0.0.0", PORT), Shop).serve_forever()
```

You do not need to know Python. Only four things matter:

* `PORT` and `GREETING` come from **environment variables**. If they are missing, the program uses normal values.
* The page `/` shows a greeting, the version and the name of the computer. Inside a container, that name is the container's ID.
* The page `/healthz` answers `ok`. It is a common name for "are you well?". Kubernetes will ask this question later.
* `SIGTERM` is the polite stop signal from Lesson 0002. The program hears it and leaves at once. The address `0.0.0.0` lets
  visitors from outside the box in.

### 6.3 Write the Dockerfile

**Step 1.** Create a file with exactly this name, without an ending.

```bash
nano Dockerfile
```

```dockerfile
FROM python:3.13-slim
WORKDIR /app
RUN useradd --uid 10001 shop
COPY app.py .
ENV PORT=8080
EXPOSE 8080
USER 10001
CMD ["python3", "app.py"]
```

Section 7 explains each line. For now, read it as a recipe: begin with a small Linux that has Python, make a folder, make a
normal user, add our file, and say how to start.

**Step 2.** Build the image.

```bash
docker build -t shop-api:1.0 .
```

* `-t shop-api:1.0` gives it a name and a tag.
* The dot at the end means "use the files in this folder". This folder is called the **build context**. Forgetting the dot is a
  classic mistake.

**What you should see:** the steps go by, one for each line that does something. Near the end there is a line with
`naming to docker.io/library/shop-api:1.0`. The first build downloads Python, so it takes longer.

**Step 3.** Look at your images.

```bash
docker images
```

**What you should see:** a list with `shop-api` and the tag `1.0`. Newer Docker versions write `shop-api:1.0` in one column, and
older ones use two columns.

**Step 4.** Build again, without a change.

```bash
docker build -t shop-api:1.0 .
```

**What you should see:** the word `CACHED` on several steps, and it is finished almost at once. Docker reused the sheets.

### 6.4 Run it

**Step 1.** Start a container.

```bash
docker run -d --name shop -p 8090:8080 shop-api:1.0
```

| Part | Meaning |
| :--- | :--- |
| `run` | Create a container and start it |
| `-d` | "Detached": run in the background, and give me my terminal back |
| `--name shop` | Call it `shop`. Without this, Docker invents a funny name |
| `-p 8090:8080` | Outside 8090, inside 8080 |
| `shop-api:1.0` | The image. It must come last, after the switches |

**What you should see:** one long line of letters and numbers. That is the container's ID.

> **If it fails the first time:**
>
> * `The container name "/shop" is already in use` — you ran this step before. Remove the old one with `docker rm -f shop`, and try again.
> * `port is already allocated` — something else uses port 8090. Use another left number, such as `-p 8095:8080`, and use 8095 in the next steps too.
>   Docker may have created the container already, so remove it first with `docker rm -f shop`.

**Step 2.** List the running containers.

```bash
docker ps
```

**What you should see:** one line with the name `shop`, a status such as `Up 5 seconds`, and `0.0.0.0:8090->8080/tcp`.

**Step 3.** Talk to it.

```bash
curl http://localhost:8090
```

**What you should see:** something like this. The host is the short ID of the container. If you see `Connection reset` or `Empty reply`, the
program is still starting. Wait two seconds, and try again.

```
Hello from shop-api | version 1.0 | host 7c1d0f2ab934
```

Your own service now runs in a box. Take a moment to enjoy that.

**Step 4.** Read its log.

```bash
docker logs shop
```

**What you should see:** `shop-api 1.0 listens on port 8080`, and one line for your request. Add `-f` to follow the log live, and
leave with Ctrl + C.

**Step 5.** Look inside the box.

```bash
docker exec -it shop sh
```

`exec` runs one more program in a running container. `-it` connects your keyboard. `sh` is a small shell. Your prompt changes.
Try `whoami`, `ls` and `pwd`. You should see the user `shop`, the file `app.py` and the folder `/app`. Leave with `exit`.

**Step 6.** Start a second container from the same image, with another greeting.

```bash
docker run -d --name shop2 -p 8091:8080 -e GREETING="Welcome to Paloma" shop-api:1.0
```

`-e` gives an environment variable to the program.

```bash
curl http://localhost:8091
```

**What you should see:** the new greeting, and a different host. Same image, different settings, two boxes.

**Step 7.** Stop and remove both.

```bash
docker stop shop shop2
```

```bash
docker ps -a
```

**What you should see:** `-a` means "all". The containers are still in the list, with the status `Exited (0)`. Stopped is not
removed.

```bash
docker rm shop shop2
```

> **What does `docker stop` do?** It sends the polite `TERM`, waits for a short time (10 seconds by default on Linux), and then
> sends `KILL`. Our app listens to `TERM`, so it stops at once. If one of your containers always needs ten seconds to stop, its
> program ignores the signal.

### 6.5 Change the code, build a new version

**Step 1.** Open `app.py`, and change `VERSION = "1.0"` to `VERSION = "2.0"`.

**Step 2.** Build with a **new** tag.

```bash
docker build -t shop-api:2.0 .
```

**Step 3.** Run it.

```bash
docker run -d --name shop -p 8090:8080 shop-api:2.0
```

```bash
curl http://localhost:8090
```

**What you should see:** `version 2.0`.

**Step 4.** Roll back. Remove the container, and start the old image. It is still there.

```bash
docker rm -f shop
```

`-f` means force: stop it at once, and remove it.

```bash
docker run -d --name shop -p 8090:8080 shop-api:1.0
```

This is a rollback with containers. You did not repair the box. You replaced it. This idea is called **immutable
infrastructure**: do not change what runs, put a new version in its place.

There was a short gap between the two commands, when nobody answered. Lesson 0004 closes it.

**Step 5.** Remove it again.

```bash
docker rm -f shop
```

> **For later:** your `app.py` now says `2.0`. Your image `shop-api:1.0` is still the old one, and that is good. If you ever need to build `1.0` again, first change
> `VERSION` back to `"1.0"`. Otherwise the image with the tag `1.0` says that it is `2.0`.

### 6.6 Keep data with a volume

We use PostgreSQL, a well-known database.

**Step 1.** Create a volume.

```bash
docker volume create shop-data
```

**Step 2.** Start a database that uses it.

```bash
docker run -d --name shop-db -e POSTGRES_PASSWORD=learning-only -v shop-data:/var/lib/postgresql/data postgres:17
```

`-v shop-data:/var/lib/postgresql/data` plugs the volume (left) into the folder where this version of PostgreSQL keeps its
data (right). The path depends on the image. For example, PostgreSQL 18 images use `/var/lib/postgresql`. Read the image's
page when you change versions.

The password is only for this toy on your laptop. Never write a real one on the command line, because the shell remembers it.

**Step 3.** Wait a few seconds. Then create a table, and add an order.

```bash
docker exec shop-db psql -U postgres -c "CREATE TABLE orders (id int, item text);"
```

```bash
docker exec shop-db psql -U postgres -c "INSERT INTO orders VALUES (1, 'phone');"
```

**What you should see:** `CREATE TABLE`, and then `INSERT 0 1`. If you get a connection error, the database is still waking up.
Try again. If it says that `orders` already exists, you did this step before. Go on.

**Step 4.** Destroy the container. Yes, really.

```bash
docker rm -f shop-db
```

**Step 5.** Start a new one with the same volume. Use the command from step 2 again. Then wait a few seconds. The database must wake up.

**Step 6.** Ask for the orders.

```bash
docker exec shop-db psql -U postgres -c "SELECT * FROM orders;"
```

**What you should see:**

```
 id | item
----+-------
  1 | phone
(1 row)
```

The box is new, and the data is still there.

**Step 7.** Remove the container. The volume stays for now.

```bash
docker rm -f shop-db
```

### 6.7 Two containers with Compose

Real systems have several parts. We put a front door before our shop. It is **nginx**, a well-known web server. At Paloma,
a tool called APISIX has this job (Lesson 0010).

**Step 1.** Write the settings for nginx.

```bash
nano nginx.conf
```

```nginx
server {
  listen 80;
  location / {
    proxy_pass http://shop-api:8080;
  }
}
```

In words: listen at port 80, and pass every request to `shop-api`, port 8080. A program that does this is a **reverse proxy**.

**Step 2.** Write the Compose file.

```bash
nano compose.yaml
```

```yaml
services:
  shop-api:
    build: .
    environment:
      GREETING: "Hello from behind the door"
  web:
    image: nginx:alpine
    ports:
      - "8090:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - shop-api
```

| Line | Meaning |
| :--- | :--- |
| `services:` | The list of containers. Each key below is one, and is also its **name on the network** |
| `build: .` | Build the image from the Dockerfile in this folder |
| `environment:` | Environment variables, like `-e` |
| `image: nginx:alpine` | Use a ready image |
| `ports: "8090:80"` | Outside 8090, inside 80. Keep the quotes |
| `./nginx.conf:...:ro` | A bind mount: our file appears inside the box. `ro` means read-only |
| `depends_on:` | Start `shop-api` first. It waits for the start, not until the service is ready |

`shop-api` has no `ports`. Nobody outside can reach it directly. Only the front door is open.

**Step 3.** Start everything. If a container from 6.4 or 6.5 still uses port 8090, remove it first with `docker rm -f shop`.

```bash
docker compose up -d --build
```

**What you should see:** a network and two containers, each with `Created` or `Started`. Compose made a private network for you.

**Step 4.** Test it.

```bash
curl http://localhost:8090
```

**What you should see:** `Hello from behind the door | version 2.0 | host ...`. Your request went to nginx, and nginx found
`shop-api` by its name. If you see `502 Bad Gateway` right after the start, the shop is not ready yet. Try again after a few seconds.

**Step 5.** Break the back. Watch the front.

```bash
docker compose stop shop-api
```

```bash
curl -i http://localhost:8090
```

**What you should see:** after a moment, `HTTP/1.1 502 Bad Gateway`. In Lesson 0002 you learned that a 502 means "the front door
works, the service behind it does not answer". Now you have made one yourself.

**Step 6.** Repair it.

```bash
docker compose up -d
```

Wait a few seconds, and check.

```bash
curl http://localhost:8090
```

**What you should see:** the greeting is back. If you still see `502`, you were too fast. Try again.

**Step 7.** Look at the state and the logs.

```bash
docker compose ps
```

```bash
docker compose logs web
```

**Step 8.** Remove containers and network.

```bash
docker compose down
```

⚠️ `docker compose down -v` also deletes the volumes that belong to the file. With a database, that means the data.

### 6.8 Send an image to a registry

A registry is itself a program in a container. So you can run one on your laptop.

**Step 1.** Start a registry.

```bash
docker run -d --name registry -p 5001:5000 registry:3
```

**Step 2.** Give your image a second name, which begins with the address of the store.

```bash
docker tag shop-api:1.0 localhost:5001/shop-api:1.0
```

**What you should see:** nothing. No copy was made. The same image now has two names.

**Step 3.** Push it.

```bash
docker push localhost:5001/shop-api:1.0
```

**What you should see:** the layers go up, and then a line with `digest: sha256:...`. That is the fingerprint. If the connection is refused, the registry
is still starting. Try again after a few seconds.

**Step 4.** Ask the store what it has.

```bash
curl http://localhost:5001/v2/_catalog
```

**What you should see:** `{"repositories":["shop-api"]}`

In a company you log in first with `docker login registry.example.com`, and a pipeline does the push (Lesson 0013).

**Step 5.** Remove the registry.

```bash
docker rm -f registry
```

### 6.9 Clean up (at the very end)

The exercises in Sections 10 and 12 use the files and images from this lab. Do them first, and clean up after them.

Think of the sticky note from 3.4. You build `shop-api:1.0` again, and the note moves to the new image. The old image is still on
your disk, but now it has no name. In a long list it often appears as `<none>`.

Docker keeps old images, stopped containers and build cache. After some weeks this can fill a disk.

**Step 1.** See how much space is used. This only looks.

```bash
docker system df
```

**What you should see:** a table with images, containers, volumes and build cache. The column `RECLAIMABLE` shows what could be
freed.

**Step 2.** Remove what is clearly unused: stopped containers, unused networks, images without a name, unused build cache.

```bash
docker system prune
```

⚠️ **Warning:** it asks first. Read the list before you type `y`. A stopped container that you wanted to keep is also removed.

**Step 3.** Remove the practice volume.

```bash
docker volume rm shop-data
```

⚠️ **Warning:** this deletes the data for good. Do not use `docker system prune --volumes` on a computer that matters, unless you
know every volume on it.

Keep the images `shop-api:1.0` and `shop-api:2.0`. Lesson 0004 needs them.

---

## 7. Config Line by Line: The Dockerfile

```dockerfile
FROM python:3.13-slim
WORKDIR /app
RUN useradd --uid 10001 shop
COPY app.py .
ENV PORT=8080
EXPOSE 8080
USER 10001
CMD ["python3", "app.py"]
```

**`FROM python:3.13-slim`** — Where do we begin? Nobody builds a kitchen from raw stone. We take an existing image: a small Linux
with Python 3.13. This is the **base image**. Choose official or well-known ones, because you trust everything inside.

**`WORKDIR /app`** — "From now on, work in the folder `/app`." Docker creates it if it is missing. All later lines use it.

**`RUN useradd --uid 10001 shop`** — `RUN` executes a command *while the image is built*. Here it creates a normal user. Its
result becomes a layer.

**`COPY app.py .`** — Take `app.py` from your folder, and put it in the current folder of the image (`/app`).

**`ENV PORT=8080`** — A normal value for an environment variable. You can replace it at start time with `-e PORT=9000`. Never write
a password here.

**`EXPOSE 8080`** — A note for the reader: "this program listens at 8080". It does **not** open the port. Only `-p` does. This
surprises almost everybody.

**`USER 10001`** — From here on, work as this normal user, not as root. If an attacker breaks into the program, they do not get
root's rights in the box. We use the number, because Kubernetes can check a number (Lesson 0011).

**`CMD ["python3", "app.py"]`** — What runs *when a container starts*. The brackets and quotes matter. This form starts the
program directly, so it receives the stop signal. Without brackets, a shell starts first, and the signal may get lost.

**`RUN` and `CMD` are easy to mix up.** `RUN` happens once, in the factory. `CMD` happens each time, at the customer's home.

You will also meet **`ENTRYPOINT`**. It is the fixed part of the start command, and `CMD` then gives the default arguments. For
your first images, `CMD` is enough.

### The file `.dockerignore`

`docker build .` can see the whole folder. That may include the `.git` folder, or a file with passwords. List what Docker must
ignore in a file named `.dockerignore`:

```
.git
.env
*.log
```

One name or pattern per line. `*` means "anything".

### Order matters: a small example

Most apps need libraries from the internet. Compare two orders.

```dockerfile
COPY . .
RUN pip install -r requirements.txt
```

Here, each small change in the code changes the first step. So the slow second step runs again, every time.

```dockerfile
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
```

Here, the libraries are installed again only when the list `requirements.txt` changes. A code change rebuilds only the last line.
Same result, much less waiting. (`pip` is the tool that installs Python libraries.)

### 🔎 Going deeper (optional, skip on first read): two-stage builds

Some languages, such as Go or Java, need big tools to build a program, but not to run it. A **multi-stage build** uses one image as
the workshop and another as the shop window:

```dockerfile
FROM golang:1.25 AS workshop
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /shop .

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=workshop /shop /shop
CMD ["/shop"]
```

* `AS workshop` gives the first stage a name.
* `RUN ... go build` makes one program file. `CGO_ENABLED=0` makes it independent of system libraries.
* The second `FROM` starts again from an almost empty image.
* `COPY --from=workshop` takes only the finished program.

The final image has no compiler, no source code and no shell. It is small, and there is little to attack. The price: you cannot
open a shell in it to look around. Lesson 0019 shows how to debug such a container.

---

## 8. What Can You Change?

| What | How | Good to know |
| :--- | :--- | :--- |
| Settings of the app | `-e NAME=value`, or `environment:` | Read only at the start. Create a new container after a change |
| Port outside | Left number in `-p 8090:8080` | Each outside port can be used once |
| Port inside | Right number | Must be the port where the program really listens |
| Who can knock | `-p 127.0.0.1:8090:8080` | Only your own computer. Good for laptops |
| Memory limit | `--memory 256m` | If the program needs more, Linux stops it. Exit code 137 |
| Processor limit | `--cpus 0.5` | Half of one processor. The program gets slower, but is not stopped |
| Start again after a crash | `--restart unless-stopped` | It also comes back after a reboot of the computer |
| Start command | Write it after the image name | Example: `docker run --rm shop-api:1.0 python3 --version` |
| Throw away after use | `--rm` | Good for short tests |

You cannot change most of these on a running container. You remove it and start a new one. This feels wasteful for a day. Then it
feels like freedom, because nothing important lives in the box.

---

## 9. Troubleshooting

### The calm method for containers

1. **Is it running?** `docker ps -a`. Read the column `STATUS`.
2. **What did it say?** `docker logs NAME`. Read the last lines.
3. **How was it started?** `docker inspect NAME`. This shows ports, variables and folders in detail.
4. **What is it like inside?** `docker exec -it NAME sh`, if it is running.

### Story 1: The container stops at once

You run `docker run -d --name shop -p 8090:8080 -e PORT=eighty shop-api:1.0`. You get an ID, but `docker ps` does not show the container. (If you try it and the
name `shop` is already in use, remove the old one first with `docker rm -f shop`.)

1. Look at all containers.

   ```bash
   docker ps -a
   ```

   **What you should see:** `Exited (1) 3 seconds ago`. The number in brackets is the exit code. `0` means finished without a
   problem. Anything else is a hint.

2. Read the log.

   ```bash
   docker logs shop
   ```

3. Suppose that you see `ValueError: invalid literal for int()`. Someone gave `PORT=eighty`. The program wanted a number, and
   gave up.
4. Remove the container, correct the variable, and start again.

**What it teaches:** a container that "does not start" has usually started, failed, and left a message. The log is still there.

### Story 2: It runs, but the browser cannot reach it

`docker ps` says `Up`. `curl http://localhost:8090` fails.

Check these three, in this order:

1. **Is the port published?** In `docker ps`, look for `0.0.0.0:8090->8080/tcp`. If you see only `8080/tcp`, you forgot `-p`.
   `EXPOSE` is not enough.
2. **Is the inside number right?** The log says `listens on port 8080`. So the right number must be 8080. A typical message for a
   wrong number is `Connection reset by peer` or `Empty reply from server`.
3. **Does the program listen for outsiders?** If it listens on `127.0.0.1` inside the box, only the box can reach it. Set it to
   `0.0.0.0`.

**What it teaches:** walk along the road: your computer, the published door, the program. One of the three is missing.

### Story 3: "I changed the code and nothing happened"

You edited `app.py`. The page still shows the old version.

1. The image is a photo. It does not change when you edit the file. Did you run `docker build` again?
2. A running container keeps its old image. Did you remove it and start a new one?
3. Did you use the same tag for two different builds? Then "1.0" means two things, and nobody can tell them apart. Use a new tag
   for each build.

**What it teaches:** edit → build → replace. Miss one step, and you look at the past.

### If you see this, look there

| Message | Meaning | What to do |
| :--- | :--- | :--- |
| `Cannot connect to the Docker daemon` | The helper is not running | Start Docker |
| `port is already allocated` | Another container or program uses this outside port | Choose another left number, or stop the other one |
| `The container name "/shop" is already in use` | An old container still has the name | `docker rm shop` |
| `pull access denied ... repository does not exist` | The name is wrong, or the store is private | Check the spelling, then `docker login` |
| `manifest unknown`, or `not found` | The image exists, but not this tag | Check the tag |
| `toomanyrequests` | You reached the download limit of the registry | Wait, log in, or use a company mirror (Lesson 0006) |
| `COPY failed`, or `"/app.py": not found` | The file is not in the build context | Right folder? Is it in `.dockerignore`? |
| `exec format error` | The image was built for another processor type | Build with `--platform linux/amd64` for such servers |
| `no space left on device` | The disk is full | `docker system df`, then clean up |
| `Exited (137)` | The program was killed. Often it used too much memory | `docker inspect NAME`, and look for `OOMKilled` |

---

## 10. Callouts

### ⚠️ Exam Alert

* An **image** is read-only. A **container** adds a thin writable layer, which is lost with `docker rm`.
* `EXPOSE` documents. `-p` publishes.
* `latest` is only the default tag. It does not promise the newest version.
* `RUN` works at build time. `CMD` works at start time.
* Deleting a file in a later layer does not remove it from the image.

### 🧠 Retrieval Practice

1. What is the difference between an image and a container?
2. In `-p 9000:80`, which number is outside?
3. Why do we copy `requirements.txt` before the rest of the code?
4. What happens to data in a container without a volume, when you remove the container?
5. How can one container find another by name?

### ⚡ Common Mistake

**Repairing a running container by hand.** You open a shell with `docker exec`, edit a file, and it works. The next deploy starts a
new container, and your repair is gone. Nobody knows why the old problem is back.

Looking inside is good. Changing must happen in the Dockerfile or the settings.

### 📋 Key Concept

**Containers are cattle, not pets.** This is a well-known saying in operations. A pet has a name, and you nurse it when it is ill.
From a herd, you replace an animal. Whatever we feel about farming, the idea is useful: any container may disappear at any time, and
nothing is lost. If that thought makes you nervous, ask which data must move to a volume.

### 💡 Pro Tip

**Use the commit hash as the tag.** `shop-api:3f2a9c1` tells you exactly which code is inside. When a customer reports an error, you
go from the running container to the line of code in one minute.

### 🔬 Hands-On Exercise

1. Add a page `/version` to `app.py`. Copy the two lines for `/healthz`, and change the path and the text.
2. Build it as `shop-api:2.1`.
3. Run it on port 8095, with a memory limit of 128 MB.
4. Test `/version` with `curl`.
5. Look at the memory it really uses with `docker stats --no-stream`.
6. Remove the container.

---

## 11. Cheat Sheet

| I want to... | Command |
| :--- | :--- |
| Build an image | `docker build -t name:tag .` |
| List images | `docker images` |
| Start in the background | `docker run -d --name n -p 8090:8080 image:tag` |
| Start for one test, then delete | `docker run --rm image:tag` |
| List running containers | `docker ps` |
| List all containers | `docker ps -a` |
| Read the log, live | `docker logs -f n` |
| Open a shell inside | `docker exec -it n sh` |
| See all details | `docker inspect n` |
| See processor and memory use | `docker stats` |
| Stop politely | `docker stop n` |
| Remove | `docker rm n` |
| Create or list volumes | `docker volume create v`, `docker volume ls` |
| Create a network | `docker network create net` |
| Send to a registry | `docker push store/name:tag` |
| Fetch from a registry | `docker pull store/name:tag` |
| Start a Compose project | `docker compose up -d` |
| Stop and remove it | `docker compose down` |
| See disk use | `docker system df` |

---

## 12. Exercises

### A. Knowledge check

1. Explain "it works on my machine" and how containers help, in three sentences.
2. Name two differences between a container and a virtual machine.
3. Why is it dangerous to copy a password into an image, and delete it in the next step?
4. What is the difference between a volume and a bind mount?

### B. Predict the output

1. You run `docker run -d --name a -p 8090:8080 shop-api:1.0`, and then the same command with `--name b`. What happens?
2. You run `docker run --rm shop-api:1.0 python3 --version`. Does the shop start?
3. You change `ENV PORT=8080` in the Dockerfile, and build again. Which steps can come from the cache?

### C. Read the Dockerfile

```dockerfile
FROM node:22-slim
WORKDIR /app
COPY . .
RUN npm ci
ENV DB_PASSWORD=summer
EXPOSE 3000
CMD node server.js
```

`npm ci` installs the libraries of a JavaScript app. Find at least three things that you would improve.

### D. Troubleshooting scenario

A colleague starts `mart-notify`, the service that sends messages to customers:

```bash
docker run -d --name notify -p 8095:80 mart-notify:1.4
```

`docker ps` says `Up 2 minutes`. The log says `listening on 0.0.0.0:3000`. `curl http://localhost:8095` fails.

1. What is wrong?
2. Which command repairs it?
3. Would `EXPOSE 80` in the Dockerfile help?

### E. Practical challenge

Add a third service to `compose.yaml`: a PostgreSQL database named `db`, with a named volume. Do not publish its port. Then prove two
things: that the container `web` can find the name `db`, and that a table survives `docker compose down` followed by
`docker compose up -d`.

### F. Competency checklist

- [ ] Explain image, container, layer, tag and registry to a friend.
- [ ] Write a Dockerfile with a normal user, and explain each line.
- [ ] Build, run, test, stop and remove a container.
- [ ] Publish a port, and say which side is which.
- [ ] Keep data in a volume.
- [ ] Start two services with Compose, and let them talk by name.
- [ ] Find out why a container stopped.

---

### Quiz

**Question 1.** You remove a container and start a new one from the same image. Your uploaded files are gone. Why?

* **A)** The image was damaged.
* **B)** The files were in the writable layer of the old container, and it was removed.
* **C)** The registry deleted them.
* **D)** `EXPOSE` was missing.

**Question 2.** Two services run in the same Compose project. How should `web` call `shop-api`, which listens at 8080?

* **A)** `http://localhost:8080`
* **B)** `http://shop-api:8080`
* **C)** `http://127.0.0.1:8090`
* **D)** It cannot. Containers are always separated.

**Question 3.** Your build takes four minutes, even when you change only one line of your code. What helps most?

* **A)** Copy the list of libraries and install them *before* you copy the rest of the code.
* **B)** Use the tag `latest`.
* **C)** Put all commands in `CMD`.
* **D)** Run `docker system prune` before each build.

---

### Answer key

#### Quiz

**Question 1: B.** Each container has its own thin writable layer. `docker rm` throws it away.

* *A is wrong* because an image is read-only. A container cannot damage it.
* *C is wrong* because the registry holds images, not the files of a running container.
* *D is wrong* because `EXPOSE` is about ports, not storage.

**Question 2: B.** Compose creates a network. The name of the service works as a DNS name there.

* *A is wrong* because inside `web`, `localhost` is `web` itself.
* *C is wrong* for the same reason. In addition, 8090 is a door of your laptop, not of the container network.
* *D is wrong* because containers on the same network can talk to each other.

**Question 3: A.** The slow step then comes from the cache, until the list of libraries changes.

* *B is wrong* because a tag is only a name. It makes nothing faster.
* *C is wrong* because the work then happens at every start, which is worse.
* *D is wrong* because it deletes the build cache. The build becomes slower.

#### Exercise A

1. A program often depends on versions and settings that nobody wrote down. On another computer they are different, so it fails. A
   container carries them with it, so it behaves the same in both places.
2. For example: a container shares the kernel, a VM has its own. A container starts faster and is smaller. A VM is separated more
   strongly.
3. The layer with the password stays in the image. Everyone who can pull the image can read it.
4. Docker manages a volume. A bind mount is a folder that you choose on your own computer.

#### Exercise B

1. The second one fails with `port is already allocated`. Only one can have the outside port 8090. Note that the container `b` was
   created, so remove it with `docker rm b`.
2. No. The text after the image name replaces `CMD`. You see the Python version, the container ends, and `--rm` deletes it.
3. `WORKDIR`, `RUN useradd` and `COPY app.py` come before the change, so they can be reused. `ENV` and everything after it is built
   again.

#### Exercise C

1. **A password in the image.** Remove `ENV DB_PASSWORD`, and give the value at start time.
2. **Slow builds.** Copy `package.json` and `package-lock.json` first, run `npm ci`, and then copy the rest.
3. **It runs as root.** Add a `USER` line. The official Node image already has a user named `node`.
4. **`CMD` without brackets.** `CMD ["node", "server.js"]` lets the program receive the stop signal.
5. **`COPY . .` without `.dockerignore`.** It may copy `.git`, `.env` and local libraries.

#### Exercise D

1. The program listens at 3000 inside. The command sends visitors to port 80 inside, where nobody listens.
2. First `docker rm -f notify`. Then `docker run -d --name notify -p 8095:3000 mart-notify:1.4`.
3. No. `EXPOSE` is only a note. The program would still listen at 3000.

#### Exercise E

Add this to the file. `volumes:` at the bottom stands at the left edge.

```yaml
  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: learning-only
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

* The name: `docker compose exec web getent hosts db` prints an address and `db`.
* The data: create a table with `docker compose exec db psql -U postgres -c "CREATE TABLE t (id int);"`. Run
  `docker compose down`, and then `docker compose up -d`. After a few seconds, `docker compose exec db psql -U postgres -c "\dt"`
  still lists the table `t`. (`\dt` means "list the tables".) With `down -v` it would be gone.

---

## Where to go next

Continue with **Lesson 0004: Your First Kubernetes App**. You will take the same `shop-api` image, and let a cluster start it, repair it
and update it without a gap.

Later, Lesson 0006 looks deeper into images and registries, and Lesson 0020 covers Docker and Docker Swarm on real servers.

## Further reading

* **Kubernetes: Up and Running**, 2nd edition — Chapter 2, "Creating and Running Containers". Some tool versions there are old. The
  ideas about layers, image size and security are still right.
* **Fundamentals of DevOps and Software Delivery** (Yevgeniy Brikman) — Part 3, "How to Manage Your Apps by Using Orchestration
  Tools". It compares servers, virtual machines, containers and serverless.
* The official Docker documentation, pages "Get started" and "Dockerfile reference".
