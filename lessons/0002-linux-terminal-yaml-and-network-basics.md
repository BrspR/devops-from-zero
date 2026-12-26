# Lesson 0002: The Linux Terminal, YAML and Network Basics

---

## Before you start

**After this lesson you will be able to:**

* Move around a Linux computer with the terminal, and read, write and search files.
* Say who may read, change or run a file, and fix `Permission denied`.
* Find a running program, stop it, and read its log.
* Explain port, IP address, DNS, HTTP and TLS in plain words, and test each one.
* Read and write YAML, and find the indentation mistakes that everyone makes.

**Lessons to read first:** Lesson 0001.

**What you need:** the terminal from Lesson 0001, and the folder `devops-lab`. On Windows, use the Ubuntu window from WSL.

This lesson is wide, not deep. You do not have to finish it in one day.

**How to split it:**

* **Day 1, files and permissions:** Sections 1, 2, 3.1 and 3.2, then 6.1 and 6.2.
* **Day 2, programs and logs:** 3.3 to 3.6, then 6.3 to 6.5.
* **Day 3, networks:** 3.7, then 6.6.
* **Day 4, YAML:** 3.8, then 6.7 and Section 7.
* **Later:** Sections 8 to 12. Sections 4 and 5 are for looking things up.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Linux** | The operating system that most servers use |
| **Shell** | The program inside the terminal that reads your commands. A common one is `bash` |
| **Path** | The address of a file, such as `/home/sam/notes.txt` |
| **Root** | The all-powerful user on Linux. Also the name of the top folder, `/` |
| **Permission** | A rule about who may read, change or run a file |
| **Process** | A program that is running now |
| **PID** | Process ID: the number of a running program |
| **Service (on Linux)** | A process that starts by itself and runs in the background |
| **Log** | A diary that a program writes about itself |
| **Environment variable** | A named setting that is given to a program when it starts |
| **IP address** | The number of a computer on a network |
| **Port** | A numbered door on that computer. Each door leads to one program |
| **DNS** | Domain Name System: the phone book that turns names into IP addresses |
| **HTTP** | The language that browsers and web servers speak |
| **TLS** | The lock that keeps the conversation private. HTTP + TLS = HTTPS |
| **YAML** | A way to write settings as text, using spaces to show what belongs to what |

---

## 1. What Is It?

Lesson 0001 followed a change from a laptop to users. This lesson teaches the ground under that journey.

Think of a large office building.

| In the building | On a server |
| :--- | :--- |
| Rooms and cupboards | Folders and files |
| Keys: who may open which door | Permissions |
| People at work | Processes |
| Staff who arrive every morning by themselves | Services |
| The notebook at the front desk | Logs |
| The street address | IP address |
| The room number | Port |
| The phone book | DNS |
| The language people speak at the counter | HTTP |
| A sealed envelope | TLS |
| The form you fill in to ask for something | YAML |

Almost every DevOps problem is one of these: the wrong file, the wrong key, a program that is not running, the wrong door, a
name that leads nowhere, or a badly filled form. When you know the items above, a frightening error becomes a small
question.

**Linux** is an operating system, like Windows or macOS. It is free, and it runs most of the servers behind the internet.
Containers and Kubernetes are built on it. That is why we learn it before them.

---

## 2. Why Do We Use It?

### Why the terminal, when we have a mouse?

Imagine that you must give a colleague directions by phone.

* With a mouse: "Click the third icon. No, the other one. Do you see the grey button? It may be blue on your screen."
* With the terminal: "Type `df -h`."

A command is text. You can write it down, send it, search for it, and run it again next year. A server usually has no screen
and no mouse at all. The terminal is the only way in.

### Why YAML?

Many tools need settings: which program to start, on which port, how many copies. Long ago each tool invented its own format.
Today, Kubernetes, Docker Compose, Ansible, GitHub Actions and GitLab CI all use **YAML**. You learn it once and read
hundreds of tools.

YAML is easy for people to read. It is also strict about spaces. Both facts will matter to you.

### When should you avoid it?

* **Avoid changing servers by hand** when you have a better way. Typing commands on a server is good for *looking*. For
  *changing*, prefer files in Git, so the next person can see what you did.
* **Avoid being root all day.** Root can delete everything without a question. Use normal rights, and borrow more only for
  one command.
* **Avoid clever one-line commands you cannot explain.** Two simple commands that you understand are better.

---

## 3. How Does It Work?

### 3.1 Files: one tree

On Linux, all files hang on one tree. The top is `/`, called the **root directory**.

```
/                      the top of the tree
|-- home/              personal folders
|   `-- sam/           your folder, also written ~
|       `-- devops-lab/
|-- etc/               settings of the system and its programs
|-- var/
|   `-- log/           logs
|-- usr/bin/           installed programs
`-- tmp/               temporary files, may be deleted at any time
```

**In words:** `/` holds everything. Under it, `home` keeps personal folders, `etc` keeps settings, `var/log` keeps diaries,
`usr/bin` keeps programs, and `tmp` keeps things nobody needs tomorrow.

There are two ways to write an address:

* An **absolute path** begins with `/`. Example: `/home/sam/notes.txt`. It works from any folder.
* A **relative path** begins where you stand now. Example: `notes.txt` or `../live`. Two dots mean "one folder up". One dot
  means "this folder".

Most "No such file or directory" errors are relative paths typed in the wrong folder.

👉 **Now try 6.1.**

### 3.2 Permissions: who may do what

Every file has an **owner** (one user) and a **group** (a named set of users). Then Linux asks three questions, for three
kinds of people.

| Letter | On a file | On a folder |
| :--- | :--- | :--- |
| `r` (read) | See the contents | List the names inside |
| `w` (write) | Change the contents | Add or delete files inside |
| `x` (execute) | Run it as a program | Enter the folder |

The three kinds of people are: the **owner**, the **group**, and **everyone else**.

A listing shows this in ten characters:

```
-  rw-  r--  r--
|   |    |    |
|   |    |    `-- everyone else: read only
|   |    `------- group: read only
|   `------------ owner: read and write
`---------------- "-" is a file, "d" is a folder
```

**In words:** ignore the first character for a moment. Then read three letters at a time. A letter means yes. A dash means
no.

You will often see permissions as three numbers, such as `644`. Each letter has a value: `r` is 4, `w` is 2, `x` is 1. Add
them for each kind of person.

* `644` = owner 4+2, group 4, others 4 = `rw-r--r--`. Normal for a file.
* `600` = owner 4+2, nobody else = `rw-------`. Right for secrets, such as keys.
* `755` = owner 4+2+1, others 4+1 = `rwxr-xr-x`. Normal for programs and folders.

`777` means that everyone may change it. People use it to "fix" an error. It removes the lock from the door because the key
was missing. Find the right key.

👉 **Now try 6.2.**

### 3.3 Processes: programs that are running

A program on the disk is like a recipe. A **process** is the cooking. You can cook the same recipe three times at once, and
then you have three processes.

Each process has:

* a number, the **PID**;
* a user, whose permissions it has;
* a **parent**, the process that started it;
* an **exit code** when it ends. `0` means "all went well". Any other number means "something was wrong".

You talk to a process with **signals**. Two matter for now:

* `TERM` (number 15): "Please finish and leave." The program can save its work first.
* `KILL` (number 9): "You are gone." The program gets no chance to save.

Always ask politely first. Kubernetes does the same: it sends `TERM`, waits, and only then uses `KILL`. (Lesson 0007
explains this.)

👉 **Now try 6.3.**

### 3.4 Services: programs that look after themselves

If you start a web server in your terminal and close the window, the server usually stops. A real server must run all night.

A **service** is a process that the system starts and watches for you. On most Linux systems the watcher is called
**systemd**. It can start a program when the computer boots, and start it again after a crash.

You talk to systemd with the command `systemctl`.

Good services also follow two safety rules:

* **They run as their own user, not as root.** If an attacker breaks into the program, they get only the small rights of that
  user. There is one catch: a program that waits for visitors listens at a **port**, a numbered door (Section 3.7). The doors
  below 1024 normally need root. So programs often use a higher number, such as 8080. A special program in front of them, a
  *load balancer* (Lesson 0009), listens at the well-known door and passes the visitors on.
* **They use the whole machine.** Some programs use only one processor core. Then the watcher starts one process for each core.

Keep this idea: *something watches, and repairs what falls over*. Kubernetes is the same idea for a whole group of servers.

### 3.5 Logs: the diary

Programs write what they do. A line usually has a time, a level and a message:

```
2026-03-03T10:24:11Z ERROR mart-banking: cannot connect to database: connection refused
```

Read it as a sentence: *when*, *how serious*, *who*, *what happened*. Common levels, from quiet to loud, are `DEBUG`,
`INFO`, `WARN` and `ERROR`.

Logs live in different places. Older programs write files under `/var/log`. Programs started by systemd write to the
**journal**, which you read with `journalctl`. Containers print to the screen, and Docker or Kubernetes keeps the text.

👉 **Now try 6.4.** On macOS there is no systemd, so read that part.

### 3.6 Environment variables: settings from outside

The same program may run on your laptop and in production. The code is equal. The settings are different: another database,
another port.

It would be bad to write these into the code. So we give them to the program at the moment it starts:

```
PORT=8080
DATABASE_HOST=localhost
```

These are **environment variables**. The program reads them like a note pinned to the door. Docker and Kubernetes use them
everywhere.

Two facts save hours:

* A process gets its variables **when it starts**. If you change one later, you must restart the process.
* They are visible to people who can inspect the process. Lesson 0011 shows better places for passwords.

👉 **Now try 6.5.**

### 3.7 Networks: how two computers talk

Let us follow what happens when you type `https://shop.example.com` in a browser. Do not worry about details yet. There are
five questions.

```mermaid
flowchart TD
    A["You type shop.example.com"] --> B["1. DNS: which IP address has this name?"]
    B --> C["2. IP: find the way to that computer"]
    C --> D["3. Port 443: knock on the right door"]
    D --> E["4. TLS: check the identity and lock the talk"]
    E --> F["5. HTTP: please give me this page"]
    F --> G["Answer: 200 OK and the page"]
```

**In words:** first the name becomes a number. The number leads to a computer. The port leads to a program on that computer.
TLS makes the talk private. Only then does the browser ask for the page. If a step fails, no later step happens. So you can
test them in this order, and the first failure shows you where to look.

**IP address.** A number for a computer on a network, such as `192.0.2.10`. This older and still common form is **IPv4**: four numbers from
0 to 255. A newer, longer form is **IPv6**, such as `2001:db8::10`.

Some addresses are special:

| Address | Meaning |
| :--- | :--- |
| `127.0.0.1` (name: `localhost`) | "Myself". Never leaves this computer |
| `10.x.x.x`, `192.168.x.x`, `172.16.x.x` to `172.31.x.x` | **Private** addresses, used inside homes and companies |
| `0.0.0.0` | When a program listens here, it means "on all my addresses" |

The difference between `127.0.0.1` and `0.0.0.0` is worth remembering now. A program that listens on `127.0.0.1` can be
reached only from the same computer. This catches everyone the first time they use containers.

**Port.** A computer has one address but runs many programs. The port is a number from 1 to 65535 that says which program you
want. The address is the building. The port is the room.

| Port | Used by habit for |
| :--- | :--- |
| 22 | SSH, a safe remote terminal |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 5432 | PostgreSQL database |
| 8080 | Test web servers, and many apps |

**TCP and UDP.** Programs send data in two main ways. **TCP** is like a phone call: both sides say hello, and lost words are
repeated. HTTP usually uses it. **UDP** is like a postcard: quick, with no promise that it arrives. DNS often uses it.

**DNS.** People remember names. Computers need numbers. DNS translates. The most common entry is an **A record**: "this name
has this IPv4 address". Answers are remembered for some time. That time is the **TTL** (time to live). This is why a changed
name may keep pointing to the old place for a while.

**HTTP.** A conversation of one question and one answer.

The question (the **request**) has a **method** and a **path**:

* `GET /products` — "Please show me the products."
* `POST /orders` — "Please accept this new order."

The answer (the **response**) has a **status code**:

| Code | Plain meaning | Who should look |
| :--- | :--- | :--- |
| `200` | OK | Nobody |
| `301`, `302` | It is at another address | Usually nobody. The browser follows |
| `400` | I do not understand your question | The caller |
| `401` / `403` | Who are you? / I know you, but you may not | The caller, or the permissions |
| `404` | No such page here | The path is wrong |
| `500` | I broke while answering | The service |
| `502`, `503`, `504` | The front door works, but the service behind it does not answer properly | The service behind |

A short memory aid: **4xx: look at the question. 5xx: look at the server.**

**TLS.** Without a lock, anyone on the road can read the conversation. TLS gives two things. It makes the talk secret. It also
proves who you are talking to. The proof is a **certificate**: a document that says "this really is shop.example.com". A
trusted organisation signs it. It has an end date. When someone forgets to renew it, users cannot reach the site. Lesson 0037 shows how this works inside.

👉 **Now try 6.6.** Test each of these layers yourself.

### 3.8 YAML: settings as text

YAML has only three building blocks.

**Block 1: a pair.** A name (the **key**), a colon, **a space**, and a value.

```yaml
name: mart-auth
port: 8080
```

**Block 2: a group.** Keys that are moved to the right belong to the key above them. Moving to the right is called
**indentation**.

```yaml
server:
  name: mart-auth
  port: 8080
```

Read this as: "server has a name and a port."

**Block 3: a list.** Each item begins with a dash and a space.

```yaml
ports:
  - 8080
  - 9090
```

Everything else is a mix of these three. Here a list holds groups:

```yaml
services:
  - name: mart-auth
    port: 8080
  - name: mart-sales
    port: 8081
```

Read it aloud: "There are services. The first has the name mart-auth and the port 8080. The second has the name mart-sales and
the port 8081."

Look closely at `port`. It stands exactly under `name`, not under the dash. Both belong to the same item, so both begin in
the same column. This one detail causes many YAML errors.

👉 **Now try 6.7.**

### 🔎 Going deeper (optional, skip on first read)

**YAML and types.** YAML guesses what kind of value you wrote. The guess can surprise you:

| You write | Many tools read | Write this instead |
| :--- | :--- | :--- |
| `version: 1.10` | the number 1.1 | `version: "1.10"` |
| `country: no` | false | `country: "no"` |
| `enabled: "true"` | the text "true", not true | `enabled: true` |
| `code: 010` | the number 8, in some tools | `code: "010"` |

The rules differ between YAML versions and tools. A safe habit: put quotes around any text that looks like a number or like
yes, no, on, off, true or false.

**Files that hold other text.** `|` keeps the line breaks. `>` joins the lines into one:

```yaml
keep: |
  line one
  line two
join: >
  these words become
  one line
```

**Several documents in one file.** Three dashes, `---`, on their own line begin a new document. Kubernetes files use this a
lot.

**Private address ranges and slashes.** You will see addresses such as `10.0.0.0/8`. The number after the slash says how many
bits at the front are fixed. `/8` fixes the first number, so it is a very big range. `/24` fixes three numbers, which leaves
256 addresses. `/32` is exactly one address. This notation is **CIDR**. Lesson 0009 uses it.

**Why do private addresses exist at all?** An address with four numbers (**IPv4**) has room for about 4 billion machines. The
world has many more devices. So homes and companies use the same private ranges again and again inside, and share a few public
addresses towards the internet. The newer **IPv6**, such as `2001:db8::7334`, has more addresses than we can ever use. It
spreads slowly, because every device on the way must understand it.

---

## 4. Decision Tree

### "It does not work." Where do I look?

```
Can you reach the computer at all?
|
+-- Does the name turn into an address?  (getent hosts NAME)
|     +-- No  --> DNS problem. Check the spelling, then the DNS record.
|     +-- Yes --> continue
|
+-- Does the port answer?  (curl -v http://NAME:PORT)
|     +-- "Connection refused" --> The computer answers, but nothing listens
|     |                            at that door. Is the program running?
|     +-- It waits, then "timed out" --> The packets get lost.
|     |                            Wrong address, or a firewall in between.
|     +-- Connected --> continue
|
+-- Is there a certificate error?
|     +-- Yes --> TLS problem: expired, wrong name, or not trusted.
|     +-- No  --> continue
|
+-- Which HTTP status code?
      +-- 4xx --> Look at your request: path, login, permission.
      +-- 5xx --> Look at the service: is it healthy? What does its log say?
```

**In words:** go from the outside to the inside. First the name, then the door, then the lock, then the answer. A
**firewall** is a guard that blocks some traffic on purpose. "Refused" and "timed out" are very different clues. *Refused*
means that someone said no. *Timed out* means that nobody answered.

### Which way of stopping a program?

```
Is it in the terminal window in front of you?
+-- Yes --> Ctrl + C
+-- No  --> Is it a service (systemd)?
            +-- Yes --> sudo systemctl stop NAME
            +-- No  --> kill PID       (polite)
                        wait a few seconds
                        kill -9 PID    (only if it did not leave)
```

---

## 5. Tradeoffs

| Choice | What you gain | What you pay |
| :--- | :--- | :--- |
| **Terminal** instead of a graphical tool | Works on every server. Easy to repeat and share | You must learn the words |
| **`sudo` for one command** instead of a root shell | A mistake stays small. The system records who did it | You type your password now and then |
| **Strict permissions** (`600`) instead of open ones (`777`) | Secrets stay secret | You must think about who needs access |
| **`TERM`** instead of `KILL` | The program can save its work | You wait a little |
| **YAML** instead of JSON | Easier to read, and comments are allowed | Spaces matter, and values are guessed |
| **HTTPS** instead of HTTP | Private and proven | Certificates must be renewed in time |
| **Environment variables** instead of settings in the code | One program for all environments | A restart is needed after a change |

**JSON** is another text format for data. It uses `{ }`, `[ ]` and quotes instead of spaces. Kubernetes understands both.

---

## 6. Commands and Hands-On

### 6.1 Move around and handle files

**Step 1.** Make a folder for today, and go in.

```bash
mkdir -p ~/devops-lab/0002
```

```bash
cd ~/devops-lab/0002
```

**Step 2.** Create a small log file to play with.

```bash
nano app.log
```

Type these five lines, then save (Ctrl + O, Enter) and leave (Ctrl + X):

```
10:00:01 INFO  mart-sales order 1001 created
10:00:03 INFO  mart-banking payment for order 1001 accepted
10:00:09 ERROR mart-banking payment for order 1002 failed: timeout
10:00:12 INFO  mart-sales order 1003 created
10:00:15 WARN  mart-auth slow answer: 1200 ms
```

**Step 3.** List the folder.

```bash
ls -l
```

**What you should see:** one line about your file. The size, date and name will differ.

```
total 4
-rw-rw-r-- 1 sam sam 263 Mar  3 10:30 app.log
```

Read it from left to right: permissions, number of links (skip it), owner, group, size in bytes, last change, name.

`-l` is a **switch** (also called a flag or option). It changes how a command works. Here it means "long list".

**Step 4.** Read the file in four ways. Try each one.

| Command | What it does |
| :--- | :--- |
| `cat app.log` | Prints the whole file |
| `less app.log` | Opens a long file page by page. Leave with `q` |
| `head -n 2 app.log` | Prints the first 2 lines |
| `tail -n 2 app.log` | Prints the last 2 lines |

**Step 5.** Search in the file.

```bash
grep ERROR app.log
```

**What you should see:** only the line with `ERROR`.

`grep` prints the lines that contain a word. It is the command you will use most in this book. Lesson 0016 is all about it.

**Step 6.** Send the output of one command into another.

```bash
ls -l /etc/ | grep host
```

**What you should see:** a few files with `host` in the name, such as `hosts` and `hostname`. On macOS you see `hosts`, but
perhaps not `hostname`.

The sign `|` is a **pipe**. It takes what the left command prints and gives it to the right command. Here `ls` lists a long
folder, and `grep` keeps the lines you care about.

**Step 7.** Write output into a file.

```bash
grep ERROR app.log > errors.txt
```

`>` sends the output to a file instead of the screen.

⚠️ **Warning:** `>` replaces the whole file without asking. `>>` adds to the end instead. When in doubt, use `>>`.

**Step 8.** Copy, rename and delete.

| Command | What it does |
| :--- | :--- |
| `cp errors.txt copy.txt` | Copies |
| `mv copy.txt old.txt` | Moves, or renames |
| `rm old.txt` | Deletes |

⚠️ **Warning:** `rm` does not use a recycle bin. The file is gone. `rm -r` deletes a folder and everything in it. Before you
use it, run `pwd` and `ls`, and read the path twice.

**Two helpers that save time:** press **Tab** to complete a file name. Press the **up arrow** to bring back your last
command.

### 6.2 Permissions

**Step 1.** Write a tiny program.

```bash
nano hello.sh
```

```bash
#!/bin/bash
echo "Hello from $USER"
```

The first line says which program must read this file. `echo` prints text. `$USER` is replaced by your user name.

**Step 2.** Try to run it.

```bash
./hello.sh
```

**What you should see:** `Permission denied`. This is expected. The file has no `x`. (`./` means "in this folder".)

**Step 3.** Give the owner the right to execute it. `chmod` means "change mode". `u` is the owner (user).

```bash
chmod u+x hello.sh
```

**Step 4.** Run it again.

```bash
./hello.sh
```

**What you should see:** `Hello from sam`, with your own name.

**Step 5.** Make a file that only you can read.

```bash
chmod 600 errors.txt
```

```bash
ls -l errors.txt
```

**What you should see:** a line that begins with `-rw-------`.

**About `sudo`.** Some files belong to root. `sudo` runs one command with root's rights. Ask yourself first: "Do I understand
this command?" If the answer is no, do not put `sudo` in front of it.

### 6.3 Processes

**Step 1.** Start a program that does nothing for ten minutes. The `&` puts it in the background, so you keep your terminal.

```bash
sleep 600 &
```

**What you should see:** something like `[1] 24817`. The second number is the PID.

**Step 2.** Find it in the list of all processes.

```bash
ps aux | grep sleep
```

**What you should see:** two lines. One is `sleep 600`. The other is your own `grep sleep`, which also contains the word.
Everyone wonders about that second line once.

The first column is the user. The second is the PID.

**Step 3.** Ask it to leave. Use your own number.

```bash
kill 24817
```

`kill` sounds violent, but it sends the polite signal, `TERM`.

**Step 4.** Look again.

```bash
ps aux | grep sleep
```

**What you should see:** only the `grep` line. You may also see a line with `Terminated`. That is Bash telling you that the
program ended.

**Step 5.** See the exit code of the last command.

```bash
ls /not-a-folder
```

```bash
echo $?
```

**What you should see:** an error, and then a number that is not `0` (often `2`). `$?` means "the exit code of the command before". Pipelines and Kubernetes use this number
to decide if something failed.

**To see what uses your computer right now:** run `top`, and leave it with `q`.

### 6.4 Services and logs (Linux and WSL)

On macOS this part is **read along**, because macOS does not use systemd. On WSL it works in current versions of Ubuntu.

**Step 1.** Look at a service. `cron` runs jobs at fixed times, and most Ubuntu systems have it.

```bash
systemctl status cron
```

**What you should see:** something like this. Press `q` if you do not get your prompt back.

```
● cron.service - Regular background program processing daemon
     Loaded: loaded (/usr/lib/systemd/system/cron.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-03-03 08:01:07 UTC; 2h ago
   Main PID: 1182 (cron)
```

* `Loaded ... enabled` — it starts by itself when the computer boots.
* `Active: active (running)` — it is running now.
* `Main PID` — the process number.

These two facts are separate. A service can be *enabled* but stopped, or *running* but not enabled. In the second case
everything is fine, until the next restart.

**Step 2.** Read its log.

```bash
journalctl -u cron -n 20
```

`-u` chooses the **unit** (the service). `-n 20` shows the last 20 lines. If you get a hint about permissions, put `sudo` in
front.

**Other commands to know** (do not run them on a system that others use):

| Command | What it does |
| :--- | :--- |
| `sudo systemctl start NAME` | Starts it now |
| `sudo systemctl stop NAME` | Stops it now |
| `sudo systemctl restart NAME` | Stops and starts it. Users may notice |
| `sudo systemctl enable NAME` | Starts it at every boot |
| `journalctl -u NAME -f` | Follows the log live. Leave with Ctrl + C |

### 6.5 Environment variables

**Step 1.** Create a variable, and print it.

```bash
export GREETING="Hello from the shop"
```

```bash
echo $GREETING
```

**What you should see:** `Hello from the shop`. There are no spaces around `=`. That is a rule of the shell.

**Step 2.** Find it in the list of all variables.

```bash
env | grep GREETING
```

**What you should see:** `GREETING=Hello from the shop`

**Step 3.** Close the terminal, open a new one, and run `echo $GREETING` again.

**What you should see:** an empty line. The variable belonged to the old shell, and it left with it.

### 6.6 Networks

**Step 1.** Go back to the lab folder and start the small web server from Lesson 0001.

```bash
cd ~/devops-lab/0002
```

```bash
python3 -m http.server 8080
```

Leave it running, and open a second terminal.

If you see `Address already in use`, the server from Lesson 0001 may still run in another window. Stop it there with Ctrl + C, and try again.

**Step 2.** Ask it for a page. `curl` is a browser without pictures. `-i` also shows the headers.

```bash
curl -i http://localhost:8080/app.log
```

**What you should see:** something like this, and then your five log lines.

```
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.12.3
Content-type: application/octet-stream
Content-Length: 263
```

The first line has the status code. The next lines are **headers**: short facts about the answer.

**Step 3.** Ask for a page that does not exist.

```bash
curl -i http://localhost:8080/nothing
```

**What you should see:** `HTTP/1.0 404 File not found`. The server is healthy. Your question was wrong.

**Step 4.** Knock on a door where nobody lives.

```bash
curl http://localhost:8099
```

**What you should see:** a message with `Failed to connect to localhost port 8099`. Different versions of `curl` add
different words, such as `Connection refused`.

You have now seen two different failures. In step 3 a server answered "no such page". In step 4 there was no server at all.

**Step 5.** List the open doors on your computer (Linux and WSL).

```bash
ss -tln
```

`t` means TCP, `l` means listening, `n` means show numbers. **What you should see:** a table. Look for `0.0.0.0:8080` in the
column `Local Address:Port`. On macOS, use `lsof -i :8080` instead.

**Step 6.** Turn a name into an address.

```bash
getent hosts example.com
```

**What you should see:** one or more lines with an address and the name. On macOS, use `nslookup example.com`. Your address
may be different from your neighbour's, and that is fine.

**Step 7.** Look at a site that uses TLS. `-I` asks for the headers only.

```bash
curl -I https://example.com
```

**What you should see:** a first line such as `HTTP/2 200`. DNS, port, TLS and HTTP all worked.

**Step 8.** Stop your server with Ctrl + C in the first window.

### 6.7 YAML

**Step 1.** Install a checker. On Ubuntu or WSL:

```bash
sudo apt install yamllint
```

On macOS with Homebrew: `brew install yamllint`.

**Step 2.** Write a file. (You should still be in the folder `~/devops-lab/0002`. Check it with `pwd`.)

```bash
nano shop.yaml
```

```yaml
---
shop:
  name: paloma-demo
  open: true
services:
  - name: mart-auth
    port: 8080
  - name: mart-sales
    port: 8081
```

Use the space bar, never the Tab key. Two spaces per level is the usual style.

**Step 3.** Check it.

```bash
yamllint shop.yaml
```

**What you should see:** nothing. Silence means that the file is fine.

**Step 4.** Break it on purpose. Open the file and remove one space before the last `port`. Save, and check again.

**What you should see:** a line with a position and the words `syntax error`. The position looks like `9:4`. It means
line 9, column 4.

**Step 5.** Put the space back, and check once more.

> **Good to know:** the reported line is where the checker *noticed* the problem. The mistake is often one line higher. Look
> at both.

---

## 7. Config Line by Line

### A YAML file, explained

This small file describes a service. It is not for a real tool yet. Kubernetes files in Lesson 0004 have the same shape.

```yaml
# Settings for the login service
name: mart-auth
replicas: 2
version: "1.10"
settings:
  PORT: "8080"
  LOG_LEVEL: info
ports:
  - name: http
    number: 8080
  - name: metrics
    number: 9090
```

| Line | What it means |
| :--- | :--- |
| `# Settings for ...` | A **comment**. Tools ignore it. People are thankful for it |
| `name: mart-auth` | A key and a text value. Quotes are not needed here |
| `replicas: 2` | A number. "Replicas" means copies |
| `version: "1.10"` | Text, because of the quotes. Without them, many tools would read 1.1 |
| `settings:` | A key without a value on this line. The group below belongs to it |
| `  PORT: "8080"` | Two spaces: part of `settings`. The quotes make it text. Environment variables are always text |
| `  LOG_LEVEL: info` | The same level, so also part of `settings` |
| `ports:` | Back at the left edge: a new key at the top level. A list follows |
| `  - name: http` | The dash begins the first item. The item has a `name` |
| `    number: 8080` | Under `name`, so it belongs to the same item |
| `  - name: metrics` | A new dash: the second item |
| `    number: 9090` | Belongs to the second item |

### The six YAML mistakes everyone makes

**Mistake 1: a Tab instead of spaces.**

The message is `found character '\t' that cannot start any token`. `\t` is the computer's way to write "Tab". Delete the empty
space and type real spaces. Most code editors can do this for you.

**Mistake 2: no space after the colon.**

```yaml
port:8080
```

YAML reads this as one long word, `port:8080`, not as a key and a value. The message may be `could not find expected ':'`.
Write `port: 8080`.

**Mistake 3: brothers in different columns.**

```yaml
server:
  port: 8080
   host: shop
```

`host` has three spaces, `port` has two. Keys of the same group must begin in the same column. The message is
`mapping values are not allowed here`. "Mapping" is YAML's word for a group of keys.

**Mistake 4: no space after the dash.**

```yaml
items:
  -name: first
```

This is the nasty kind. It is *valid* YAML. But the key is now called `-name`. The checker stays silent, and the tool
complains later about a field it does not know.

**Mistake 5: correct YAML, wrong place.**

```yaml
server:
  port: 8080
host: shop
```

Also valid. But `host` now belongs to the top level, not to `server`. A checker cannot know what you wanted. Read the file
aloud: "server has a port. Then, separately, there is a host." Your ear will catch it.

**Mistake 6: a colon and a space inside text.**

```yaml
message: Error: not found
```

The second `: ` confuses YAML. Put quotes around the text: `message: "Error: not found"`.

### 🔎 Going deeper (optional, skip on first read): reading `curl -v`

`-v` means "verbose": tell me everything. This is a shortened example.

```
* Host example.com:443 was resolved.
*   Trying 192.0.2.10:443...
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384
* Server certificate:
*   subject: CN=example.com
*   expire date: Feb 22 23:53:08 2027 GMT
> GET / HTTP/2
> Host: example.com
< HTTP/2 200
```

* `was resolved` — DNS worked. The name became an address.
* `Trying ...:443` — it knocks on port 443.
* `SSL connection using TLSv1.3` — the lock is closed. SSL is the old name of TLS.
* `subject` and `expire date` — for whom the certificate is, and until when.
* Lines with `>` — what you sent. Lines with `<` — what came back.

You can see the five steps from Section 3.7, in order. Lesson 0017 reads real output in full.

---

## 8. What Can You Change?

| What | Where | Effect | If it is wrong |
| :--- | :--- | :--- | :--- |
| **File permission** | `chmod` | Who may read, change or run the file | Too strict: `Permission denied`. Too open: secrets leak |
| **File owner** | `sudo chown user:group file` | Whose file it is | A program can no longer read its own settings |
| **Names on your own computer** | `/etc/hosts` | A private phone book, asked before DNS on most systems | You reach the wrong server, and only you see it |
| **Port of a program** | Its settings, or a variable such as `PORT` | Which door it uses | `Address already in use`, or clients knock at the old door |
| **Address it listens on** | Its settings: `127.0.0.1` or `0.0.0.0` | Who can reach it | Too narrow: nobody outside can connect. Too wide: strangers can |
| **Start at boot** | `systemctl enable` | It survives a restart | Missing after a reboot at night |
| **Variables that stay** | `~/.bashrc` | Every new terminal gets them | A typing mistake appears in every new terminal |

Ports below 1024 are special. On most Linux systems a normal user may not listen on them. That is one reason why test servers
use 8080 and not 80.

---

## 9. Troubleshooting

### Story 1: `Permission denied`

You want to read a settings file, and Linux says no.

1. Ask who you are.

   ```bash
   whoami
   ```

2. Ask who owns the file, and what is allowed.

   ```bash
   ls -l /etc/shadow
   ```

   **What you should see:** something like `-rw-r----- 1 root shadow ...`. The owner is `root`. Others have `---`: nothing.

3. Now decide. Is it *right* that you cannot read it? For this file, yes: it holds protected password data. The system works.

If the file is your own, change the owner or the permission as narrowly as you can. Do not reach for `chmod 777`.

**What it teaches:** an error can be the correct answer.

### Story 2: "It works on my machine, but my colleague cannot open it"

You started an app. `curl http://localhost:8080` works. Your colleague tries your IP address and gets `Connection refused`.

1. Look at the open doors.

   ```bash
   ss -tln
   ```

2. Find port 8080. If you see `127.0.0.1:8080`, the app listens only to your own computer.
3. Start the app so that it listens on `0.0.0.0`. The setting is often called `HOST`, `BIND` or `ADDRESS`.
4. If you see `0.0.0.0:8080` and your colleague waits until a **timeout**, a firewall is the next suspect.

**What it teaches:** `localhost` means "me". Inside a container it means "the container". You will meet this again in Lesson
0003.

⚠️ Opening a door also lets strangers knock. Do it only on a network you trust, and close it afterwards.

### Story 3: The settings file that "changed nothing"

A colleague adds a longer timeout for `mart-banking`, the service that records payments. The deploy works. The timeout is
still the old one.

```yaml
database:
  host: db
timeout: 30
```

There is no error, because the YAML is valid. But the service looks for `timeout` *inside* `database`. It never finds it, and
quietly uses its normal value.

1. Read the file aloud. "database has a host. Separately, there is a timeout."
2. Move `timeout` two spaces to the right, under `host`.
3. Restart the service, because most programs read their settings only at the start.
4. Check the log. Many programs print their settings when they start.

**What it teaches:** a tool can accept a file and still ignore a part of it. "No error" is not the same as "it worked". Always
check the result.

### If you see this, look there

| What you see | What it means | Next step |
| :--- | :--- | :--- |
| `command not found` | Not installed, or misspelled | Check the spelling |
| `No such file or directory` | Wrong path | `pwd`, then `ls` |
| `Permission denied` | Your user may not do this | `ls -l`, `whoami` |
| `No space left on device` | The disk is full | `df -h` shows how full each disk is |
| `Could not resolve host` | DNS gave no answer | Spelling, network, DNS record |
| `Connection refused` | Nobody listens at that port | Is the program running? On which port? |
| `Connection timed out` | No answer at all | Address, network, firewall |
| `certificate has expired` | TLS end date has passed. Or your clock is wrong | `date`, then renew the certificate |
| `mapping values are not allowed here` | YAML indentation, or a colon in text | This line and the line above |

---

## 10. Callouts

### ⚠️ Exam Alert

* `644` is `rw-r--r--`, `755` is `rwxr-xr-x`, `600` is `rw-------`.
* `kill` sends signal 15 (`TERM`). `kill -9` sends `KILL`, which a program cannot catch.
* Exit code `0` means success.
* **Refused** means that the host answered and nothing listens. **Timed out** means that no answer came back.
* YAML does not allow Tabs for indentation.

### 🧠 Retrieval Practice

1. What do the three groups of letters in `rwxr-x---` mean?
2. Put these in order: HTTP, DNS, TLS, port.
3. What is the difference between `127.0.0.1` and `0.0.0.0` for a program that listens?
4. Which three building blocks does YAML have?
5. You change an environment variable. Why does the running program not notice?

### ⚡ Common Mistake

**Trusting your eyes with spaces.** A Tab and four spaces look the same on the screen. Turn on "show whitespace" in your
editor, and set it to insert spaces when you press Tab. This five-minute change saves days over a career.

### 📋 Key Concept

**Troubleshoot in layers.** Name, address, door, lock, answer. Test them from the outside to the inside, and stop at the first
one that fails. This works for a home router, for Docker, and for a Kubernetes cluster with a hundred services.

### 💡 Pro Tip

**Every command has a manual.** `man ls` opens the full one (leave with `q`). `ls --help` prints a short one. You do not need to
remember switches. You need to know how to look them up. Experts do it all day.

### 🔬 Hands-On Exercise

1. Start `python3 -m http.server 8080` in one terminal.
2. In a second terminal, find its PID with `ps aux | grep http.server`.
3. Stop it with `kill` and the PID, not with Ctrl + C.
4. Run `curl http://localhost:8080`. Say first what you expect.
5. Explain the result in one sentence with the words *process* and *port*.

---

## 11. Cheat Sheet

| I want to... | Command |
| :--- | :--- |
| List files with details | `ls -l` |
| Also list hidden files | `ls -la` |
| Read a long file | `less file` |
| See the last lines, and follow them | `tail -f file` |
| Find a word in a file | `grep word file` |
| Change permissions | `chmod 600 file` |
| Run as administrator | `sudo command` |
| List processes | `ps aux` |
| Stop a process politely | `kill PID` |
| Check a service | `systemctl status NAME` |
| Read a service's log | `journalctl -u NAME -n 50` |
| See disk space | `df -h` |
| See memory | `free -h` (Linux) |
| List open ports | `ss -tln` |
| Turn a name into an address | `getent hosts NAME` |
| Ask a web server | `curl -i URL` |
| See every step of a request | `curl -v URL` |
| Check a YAML file | `yamllint file.yaml` |

**YAML in four lines:** use spaces, not Tabs. Put a space after `:` and after `-`. Keep brothers in the same column. Quote
text that looks like a number or like yes and no.

---

## 12. Exercises

### A. Knowledge check

1. What is the difference between a program and a process?
2. Why do we give settings to a program through environment variables, and not inside the code?
3. Explain DNS to someone who has only ever used a phone book.
4. What two things does TLS give you?

### B. Predict the output

1. A file shows `-rw-r-----`. The owner is `sam`, the group is `shop`. User `kim` is not in that group. What happens when
   `kim` runs `cat` on it?
2. You run `grep ERROR app.log > app.txt` twice. How often does the error line appear in `app.txt`?
3. No program listens on port 9000 of your laptop. You run `curl http://localhost:9000`. Refused or timed out?

### C. Read the YAML

```yaml
app: shop
containers:
  - name: web
    port: 80
  - name: helper
settings:
  region: "no"
  retries: 3
```

1. How many containers are there?
2. Which port does `helper` have?
3. Why is `no` in quotes?
4. What does `settings` belong to?

### D. Troubleshooting scenario

`https://shop.example.com` does not open. You collect three facts:

* `getent hosts shop.example.com` prints an address.
* `curl -v https://shop.example.com` connects to port 443, and shows a valid certificate.
* The answer is `HTTP/2 503`.

1. Which layers are healthy?
2. Where do you look next?
3. Would you ask the DNS team for help?

### E. Practical challenge

Write a file `team.yaml` that describes three people in a list. Each person has a `name`, a `role`, and a list of `skills`.
Check it with `yamllint`. Then break it on purpose. Choose from the mistakes 1, 2, 3 and 6 in Section 7, one at a time, and read
each message. At the end, try mistake 4, and see that the tool does not complain about it. That is the dangerous kind.

### F. Competency checklist

- [ ] Move between folders and explain an absolute and a relative path.
- [ ] Read `-rwxr-xr--` aloud.
- [ ] Find and stop a process.
- [ ] Read the status and log of a service (or explain how).
- [ ] Name the five steps from a name to a web page.
- [ ] Tell "refused" from "timed out", and 4xx from 5xx.
- [ ] Write a YAML list of groups without a mistake, or find the mistake with a checker.

---

### Quiz

**Question 1.** `curl http://shop:8080` says `Connection refused`. What is most likely?

* **A)** The name `shop` does not exist in DNS.
* **B)** The computer was reached, but no program listens on port 8080.
* **C)** The page does not exist.
* **D)** The certificate has expired.

**Question 2.** A script gives `Permission denied` when you run `./deploy.sh`. It is your own file, with `-rw-r--r--`. What is
the best fix?

* **A)** `chmod 777 deploy.sh`
* **B)** `sudo ./deploy.sh`
* **C)** `chmod u+x deploy.sh`
* **D)** Restart the computer

**Question 3.** Which YAML gives the item both a name and a port?

* **A)**

  ```yaml
  - name: web
  - port: 80
  ```

* **B)**

  ```yaml
  - name: web
    port: 80
  ```

* **C)**

  ```yaml
  - name: web
  port: 80
  ```

* **D)**

  ```yaml
  -name: web
  -port: 80
  ```

---

### Answer key

#### Quiz

**Question 1: B.** Someone answered "no" at that door. So the name was found, and the computer was reached.

* *A is wrong* because the message would be `Could not resolve host`.
* *C is wrong* because a missing page gives `404`, and only a running server can send that.
* *D is wrong* because the address uses `http`, without TLS. Certificate errors also come after the connection.

**Question 2: C.** The only missing thing is the right to execute, and only you need it.

* *A is wrong* because it lets everybody change your deploy script. The error goes away, and a security hole arrives.
* *B is wrong* because the file still has no `x`, so `sudo` fails too. It would also give the script more power than it needs.
* *D is wrong* because permissions are stored with the file. A restart does not change them.

**Question 3: B.** One dash means one item. `port` is under `name`, so both belong to it.

* *A is wrong* because two dashes make two items. One has a name, the other has a port.
* *C is wrong* because `port` is not inside the item. This is a syntax error.
* *D is wrong* because there is no space after the dash. YAML sees keys called `-name` and `-port`, and no list at all.

#### Exercise A

1. A program is a file on the disk. A process is that program while it runs. One program can have many processes.
2. The same program can then run in every environment. You change the settings, not the code. Passwords also stay out of the
   code.
3. You know a name, and DNS tells you the number. Your computer can "call" only with the number.
4. Secrecy: others cannot read the talk. Identity: the certificate proves who answers.

#### Exercise B

1. `Permission denied`. For "everyone else" the last three letters are `---`.
2. Once. `>` replaces the file each time. With `>>` it would appear twice.
3. Refused. Your own computer answers at once that nothing listens there.

#### Exercise C

1. Two: `web` and `helper`. Count the dashes.
2. None. The file gives no port for it. `port: 80` belongs to `web`.
3. Without quotes, many tools read `no` as "false".
4. To the top level of the file. It begins at the left edge, so it is a neighbour of `app` and `containers`.

#### Exercise D

1. DNS, address, port and TLS are healthy. Something that speaks HTTP also answers.
2. `503` is a 5xx code. Look at the service behind the front door: is it running, and what does its log say?
3. No. The name became an address, and the connection worked. DNS did its job. Knowing this saves two teams an hour.

#### Exercise E

One possible answer:

```yaml
---
team:
  - name: Ana
    role: developer
    skills:
      - python
      - git
  - name: Ben
    role: operations
    skills:
      - linux
  - name: Chi
    role: tester
    skills:
      - writing
      - patience
```

`skills` stands under `name` and `role`, because it belongs to the same person. Its own items move two more spaces to the
right.

---

## Where to go next

Continue with **Lesson 0003: Containers and Docker from Zero**. You now know files, processes, ports and environment
variables. A container is a clever box around exactly these four things.

For more practice with single commands, look at Lesson 0016 (`grep`) and Lesson 0017 (`curl`) at any time.

## Further reading

* **Fundamentals of DevOps and Software Delivery** (Yevgeniy Brikman) — Part 7, "How to Set Up Networking", for DNS and
  private networks. Part 8, "How to Secure Communication and Storage", for TLS.
* **Site Reliability Engineering** (Google) — Chapter 12, "Effective Troubleshooting". It shows the calm method: look, guess,
  test, fix.
* The manual pages on your own computer: `man chmod`, `man ps`, `man curl`.
