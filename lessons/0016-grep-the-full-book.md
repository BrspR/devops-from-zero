# Lesson 0016: grep — Find the One Line That Matters

---

## Before you start

**What you will be able to do after this lesson**

* Find one important line among thousands.
* Read the errors in a log file, together with the lines around them.
* Search a whole folder of files at once.
* Avoid the three traps that surprise almost every beginner.

**Read these lessons first**

* Lesson 0002 (the terminal, files and folders).
* Lesson 0004 (a first look at `kubectl get pods`) helps with the examples.

You do not need to know anything about `grep`. This lesson starts at zero.

**What you need**: a Linux or macOS terminal. You do not need a cluster. You will create small practice files.

On Windows, use a WSL terminal. macOS has its own version of `grep`. Every command in Sections 6.1 to 6.8 works there too. Only `-P` does not exist, and the lesson uses it only in optional parts.

**How to read this lesson.** Here is a plan:

1. **First sitting:** Sections 1 to 3. Then do 6.1 to 6.3.
2. **Second sitting:** Sections 6.4 to 6.6, the three traps. They are the most useful part.
3. **Third sitting:** Sections 6.7, 6.8 and 6.11, the stories in Section 9, and the exercises.

The first five switches (`-i`, `-v`, `-E`, `-n`, `-A`) are enough for most days. Section 6.10, Section 9a and everything marked "🔎 Going deeper" are for later.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Pattern** | The text that you are looking for. |
| **Match** | A line that contains the pattern. |
| **Switch** (also *flag* or *option*) | A small addition that changes how a command works, such as `-i`. |
| **Pipe** (the sign `\|`) | Sends the output of one command into the next command. |
| **stdout / stderr** | The two output channels of a program: normal output / error messages. |
| **Exit code** | A number that every command returns. `0` usually means success. |
| **Regular expression (regex)** | A pattern with special signs, such as "any digit". |
| **Recursive** | Including all subfolders. |
| **Symlink** | A file that only points to another file, like a shortcut. |

> **About the letter `k`.** From this lesson on, many examples write `k` instead of `kubectl`. It is only a short name, called an *alias*. To create it, run `alias k=kubectl`. If you prefer the long form, type `kubectl` everywhere. Both do exactly the same.

---

## 1. What Is It?

Imagine a phone book with 5,000 lines. You look for "Baker". You could read every line. Or you could ask a very fast helper: "Show me only the lines that contain *Baker*."

`grep` is that helper. You give it a word and some text. It reads the text line by line, and it prints only the lines that contain the word.

It is also like a **highlighter pen** that hides everything you did not highlight. It never changes the text itself.

The name comes from an old editor command that meant "search everywhere for a pattern and print". You do not need to remember that.

```text
 120 lines of text
       │
       ▼
   grep payment         "Does this line contain 'payment'?"
       │
       ├── yes ──► print it        (2 lines that you read)
       └── no  ──► say nothing     (118 lines that you do not read)
```

The picture shows one question that is asked for every line. Lines with the answer "yes" reach your screen. The others are skipped.

In DevOps work, almost every tool prints more than you need. That is why you will use `grep` many times a day.

---

## 2. Why Do We Use It?

**Without `grep`:** a cluster shows you 120 running programs. You scroll and scroll. On line 87, one of them says `0/1`, which means "not ready". Your eyes are tired, and you miss it.

**With `grep`:** you ask only for the lines with a problem. Three lines appear. You see the fault in one second.

**What makes it so useful:**

1. **It works with everything that is text**: a file, a folder, or the output of another command.
2. **It is fast.** It can search files with millions of lines.
3. **It is almost always there**: on Linux servers, on macOS, and even in most small containers.

**When should you use something else?**

* **To calculate or to sort.** `grep` does not understand numbers. It only compares letters and signs. Ask the original tool to sort, for example `kubectl top pods --sort-by=memory`.
* **To select Kubernetes objects exactly.** `grep payment` also finds `payment-worker`, because the word is inside that name. If you need exactly one program, use its label: `kubectl get pods -l app=payment-api` (Lesson 0018).

---

## 3. How Does It Work?

A `grep` command has up to four parts:

```text
grep   -i        error      app.log
│      │         │          │
│      │         │          └─ where to look (a file)
│      │         └─ what to look for (the pattern)
│      └─ how to look (a switch: ignore capital letters)
└─ the command
```

If you do not name a file, `grep` reads what comes through a pipe:

```text
kubectl get pods   |   grep payment
└── produces text ─┘   └── keeps only some lines
```

Think of the pipe `|` as a real pipe. The text flows out of the left command and into the right one.

### Three questions

Every switch answers one of these three questions:

| Question | Examples |
| :--- | :--- |
| **What do I look for?** | a word, or a pattern with special signs (`-E`), or plain text only (`-F`) |
| **When does a line count?** | ignore capitals (`-i`), whole words (`-w`), turn the rule around (`-v`) |
| **What do I want to see?** | the line, its number (`-n`), only a count (`-c`), the lines after it (`-A`) |

### How `grep` reports success

At the end, `grep` returns an exit code:

* `0`: I found at least one line.
* `1`: I found nothing. This is an answer, not an error.
* `2`: something went wrong, for example the file does not exist.

```mermaid
flowchart LR
    A["Text, line by line"] --> B{"Does the line contain the pattern?"}
    B -->|"yes"| C["Print the line"]
    B -->|"no"| D["Skip the line"]
    C --> E["At the end: exit code 0"]
    D --> F["If no line matched: exit code 1"]
```

In words: each line goes through the question in the middle. With `-v`, the two answers change places: `grep` prints the lines that do *not* match.

**Now try it.** Go to Section 6 and do Steps 1 to 5. They take only a few files and two commands.

> 🔎 **Going deeper (optional, skip on first read): four kinds of patterns**
>
> | Kind | Switch | What is special? |
> | :--- | :--- | :--- |
> | Basic (BRE) | none | `.` means "any one character". `\|`, `+`, `?`, `(` and `)` are normal signs. |
> | Extended (ERE) | `-E` | `\|` means OR, `+` means "one or more", `{3}` means "three times". |
> | Fixed text | `-F` | Nothing is special. A dot is a dot. |
> | Perl style (PCRE) | `-P` | More tools, such as `\d` for a digit. Not available in small containers. |
>
> This explains a common surprise. Without `-E`, the command `grep 'cat|dog'` looks for the literal text `cat|dog`, with the bar in it. It finds nothing. With `-E`, it looks for `cat` or `dog`.

---

## 4. Decision Tree

```text
What do you want?
│
├── Lines with a word ........................... grep word file
│   ├── Capital letters may be different ........ grep -i word file
│   ├── Lines WITHOUT the word .................. grep -v word file
│   ├── One word OR another ..................... grep -E 'one|two' file
│   └── Only the whole word, not a part of it ... grep -w nats-1 file
│
├── The text contains dots or brackets .......... grep -F '10.0.0.19' file
│
├── Also the neighbours of the line
│   ├── 10 lines after it ....................... grep -A 10 word file
│   ├── 5 lines before it ....................... grep -B 5 word file
│   └── 3 lines on both sides ................... grep -C 3 word file
│
├── Search a whole folder
│   ├── Show file, line number and text ......... grep -rn word folder/
│   ├── Show only the names of the files ........ grep -rl word folder/
│   ├── Show the files that do NOT have it ...... grep -rL word folder/
│   └── Follow shortcuts (symlinks) too ......... grep -Rn word folder/
│
└── Only a number, or yes/no
    ├── How many lines? ......................... grep -c word file
    └── Is it there at all? ..................... grep -q word file   then   echo $?
```

Find your sentence on the left, and copy the command on the right. You can come back to this tree as often as you like. Nobody remembers all of it.

---

## 5. Tradeoffs

| You want to… | `grep` | A better tool? |
| :--- | :--- | :--- |
| Look quickly through some output | Perfect | |
| Select exactly one program in Kubernetes | Risky: it also finds longer names | `kubectl get pods -l app=<name>` |
| Find an error in a log | Perfect | |
| Combine several fields of JSON data | Difficult | `jq`, a tool for JSON (optional) |
| Add numbers or build a table | Not possible | The original tool, a database or a spreadsheet |
| Work inside a very small container | Usually available | |

**A good rule:** let `grep` make the text short, and let your eyes do the rest. If you feel that you need three pipes in a row, stop. The original tool usually has a better option.

---

## 6. Commands, Step by Step

### 6.1 Prepare your practice files

**Step 1.** Make a folder.

```bash
mkdir -p ~/grep-lab
```

```bash
cd ~/grep-lab
```

**Step 2.** Save this as `pods.txt`. It looks like the output of `kubectl get pods -A`, the list of all running programs in a cluster.

```text
NAMESPACE   NAME                             READY   STATUS             RESTARTS   AGE
shop        shop-api-6c9f7d8b5c-2xk4p        1/1     Running            0          2d
shop        shop-api-6c9f7d8b5c-m7wq9        0/1     Running            6          14m
shop        payment-api-7cdb77b766-xgv4c     1/1     Running            0          2d
shop        payment-worker-5c8b7f9d4-9mnpq   0/1     CrashLoopBackOff   12         40m
shop        report-job-28391-abcde           0/1     Completed          0          3h
queue       nats-1                           1/1     Running            0          9d
queue       nats-10                          1/1     Running            0          9d
```

The column `READY` shows "ready containers / all containers". So `1/1` is good, and `0/1` is not ready.

**Step 3.** Save this as `app.log`. It is a log file. Each line is one event, written in JSON (names and values in curly brackets).

```text
{"time":"14:01:02","level":"INFO","msg":"server started","port":8080}
{"time":"14:02:10","level":"INFO","msg":"GET /split","status":200}
{"time":"14:03:44","level":"ERROR","msg":"database not reachable","status":500}
{"time":"14:03:45","level":"WARN","msg":"trying again in 5s"}
{"time":"14:03:50","level":"INFO","msg":"database connected"}
{"time":"14:04:01","level":"INFO","msg":"GET /split","status":200}
{"time":"14:05:30","level":"error","msg":"payment refused by 10.0.0.19","status":502}
{"time":"14:05:31","level":"INFO","msg":"GET /healthz","status":200}
```

### 6.2 Your first search

**Step 4.** Show all lines with the word `payment`.

```bash
grep payment pods.txt
```

**What you should see**:

```text
shop        payment-api-7cdb77b766-xgv4c     1/1     Running            0          2d
shop        payment-worker-5c8b7f9d4-9mnpq   0/1     CrashLoopBackOff   12         40m
```

Two of eight lines are left. The heading is gone too, because it does not contain the word. That is normal.

**Step 5.** Do the same with a pipe. `cat` prints the file, and `grep` filters it.

```bash
cat pods.txt | grep payment
```

**What you should see**: the same two lines. With a file, you do not need `cat`. But this is the form that you will use with other commands, for example `kubectl get pods -A | grep payment`.

### 6.3 The five switches that you need every day

**`-i`: ignore capital letters**

```bash
grep error app.log
```

**What you should see**: only *one* line, the one at 14:05:30. The error at 14:03:44 is written `ERROR`, and for a computer that is a different word. Now try:

```bash
grep -i error app.log
```

**What you should see**: both errors. Different programs write this word in different ways. So make `-i` a habit when you search logs.

**`-v`: turn the rule around**

```bash
grep -v INFO app.log
```

**What you should see**: three lines, namely everything that is *not* `INFO`. You removed the boring part.

**`-E`: one thing or another**

```bash
grep -E 'WARN|ERROR' app.log
```

**What you should see**: two lines. `|` between the words means OR. The quotes are necessary. Without them, the shell would think that `|` is a pipe.

**`-n`: show the line number**

```bash
grep -n ERROR app.log
```

**What you should see**: the line, with `3:` in front of it. Now you can open the file at this place with `nano +3 app.log`.

**`-A`: also show the lines after**

```bash
grep -A 2 ERROR app.log
```

**What you should see**:

```text
{"time":"14:03:44","level":"ERROR","msg":"database not reachable","status":500}
{"time":"14:03:45","level":"WARN","msg":"trying again in 5s"}
{"time":"14:03:50","level":"INFO","msg":"database connected"}
```

Now you see a small story: the database was away, the program tried again, and six seconds later all was well. The line alone looked frightening. The neighbours explain it.

* `-A 2` means two lines **A**fter.
* `-B 2` means two lines **B**efore.
* `-C 2` means two lines on both sides (**C**ontext).

### 6.4 Trap 1: the quotes disappear

**Step 6.** Look for errors with the status 500. This command *looks* correct:

```bash
grep "status":500 app.log
```

**What you should see**: nothing! But the text is in the file. What happened?

Before `grep` starts, the shell reads your line. For the shell, double quotes have a special meaning. It removes them. Ask it yourself. `echo` prints what it receives:

```bash
echo grep "status":500
```

**What you should see**: `grep status:500`. The quotes are gone, so `grep` looked for the wrong text.

**The solution:** put single quotes around the whole pattern. The shell does not touch anything between them.

```bash
grep '"status":500' app.log
```

**What you should see**: the line from 14:03:44. Everybody makes this mistake at least once. The rule is: *if the pattern contains anything except letters and numbers, use single quotes.*

### 6.5 Trap 2: "Running" does not mean "healthy"

**Step 7.** You want to see all broken programs. The first idea is: hide everything that runs.

```bash
grep -v Running pods.txt
```

**What you should see**: the heading, `payment-worker` and `report-job`. But look at `pods.txt` again. The second `shop-api` line says `0/1` and has six restarts. It is broken too! It is missing here, because its line contains the word `Running`.

In Kubernetes, `Running` means "the process has started". It does not mean "it can work" (Lesson 0007).

**Step 8.** Ask a better question: which lines have zero ready containers, or a bad state?

```bash
grep -E '0/|Crash|Pending|Error' pods.txt
```

**What you should see**:

```text
shop        shop-api-6c9f7d8b5c-m7wq9        0/1     Running            6          14m
shop        payment-worker-5c8b7f9d4-9mnpq   0/1     CrashLoopBackOff   12         40m
shop        report-job-28391-abcde           0/1     Completed          0          3h
```

Now the hidden one is here. `report-job` is fine: `Completed` means that a job has finished its work.

One limit remains. A Pod with two containers may show `1/2`. This pattern does not find it. And a healthy Pod with `10/10` appears by accident, because `10/` contains `0/`. So look at the `READY` column with your eyes too.

### 6.6 Trap 3: a part of a longer name

**Step 9.** Look for `nats-1`.

```bash
grep nats-1 pods.txt
```

```bash
grep -w nats-1 pods.txt
```

**What you should see**: the first command prints two lines, `nats-1` and `nats-10`. The second one prints only `nats-1`. `-w` stands for "whole word".

Be careful with names that contain a dash. For `grep`, a dash is the end of a word. So `grep -w shop` still finds `shop-api`.

**Step 10.** There is a second trap of this kind: the dot. In a pattern, **a dot means "any one character"**. Try it with a text that is not an IP address at all:

```bash
echo '10a0b0c19' | grep 10.0.0.19
```

**What you should see**: the line `10a0b0c19`. `grep` found it, because each dot fits to any character.

Now with `-F`. It stands for "fixed text": every character means only itself.

```bash
echo '10a0b0c19' | grep -F 10.0.0.19
```

**What you should see**: nothing. This is right. And the real address is still found:

```bash
grep -F 10.0.0.19 app.log
```

**What you should see**: the line with `payment refused by 10.0.0.19`. So use `-F` when you look for an IP address, or for a text with brackets or a star.

### 6.7 Only the interesting part, or only a number

**Step 11.** Print only the part that matches, not the whole line. `[0-9]*` means "any number of digits".

```bash
grep -o '"status":[0-9]*' app.log
```

**What you should see**:

```text
"status":200
"status":500
"status":200
"status":502
"status":200
```

Long lines became short. In real logs, a line can have a thousand characters, so this helps a lot.

**Step 12.** Count lines.

```bash
grep -c INFO app.log
```

**What you should see**: `5`. This is the number of *lines*. If a word appears twice in one line, it still counts once.

**Step 13.** Ask a yes/no question. `-q` means quiet: print nothing. The answer is in the exit code.

```bash
grep -q nats pods.txt
```

```bash
echo $?
```

**What you should see**: `0`, which means "found". Try it with the word `mysql`, and you get `1`, "not found". Scripts and pipelines use this (Lesson 0013).

Be careful there. Many scripts begin with the line `set -e`, which means "stop at the first command that does not return `0`". For such a script, a `grep` that finds nothing looks like a failure, and the script stops. Nothing is broken. `grep` only said "no".

### 6.8 Search a whole folder

**Step 14.** Create three small files in three folders.

```bash
mkdir -p site/shop site/payment site/worker
```

Save this as `site/shop/deployment.yaml`:

```yaml
kind: Deployment
metadata:
  name: shop-api
spec:
  replicas: 2
  readinessProbe: /healthz
```

Save the same text as `site/payment/deployment.yaml`, but with the name `payment-api`. Save it a third time as `site/worker/deployment.yaml`, with the name `payment-worker` and **without** the last line. (These files are simplified for the practice. Kubernetes would not accept them.)

**Step 15.** Where does `readinessProbe` appear?

```bash
grep -rn readinessProbe site/
```

**What you should see** (the order may be different):

```text
site/shop/deployment.yaml:6:  readinessProbe: /healthz
site/payment/deployment.yaml:6:  readinessProbe: /healthz
```

**How to read it**: file name, line number, text, separated by colons. `-r` means recursive: look into all subfolders.

One detail: `-r` does not follow a *symlink*, a file that only points to another place. If a folder is full of such shortcuts, `-r` finds nothing. The capital `-R` follows them. On web servers, the folder `/etc/nginx/sites-enabled/` is a famous example.

**Step 16.** Which files have it, and which do not?

```bash
grep -rl readinessProbe site/
```

```bash
grep -rL readinessProbe site/
```

**What you should see**: the small `-l` lists the two files that contain the word. The capital `-L` lists the file that does **not** contain it, `site/worker/deployment.yaml`. This is a wonderful way to find something that somebody forgot.

### 6.9 Follow a live log

A log can grow while you watch it. `kubectl logs -f` shows new lines as they arrive. When you add `grep`, the lines may come late, because `grep` collects some text before it prints. `--line-buffered` tells it to print each line at once.

```bash
kubectl logs deployment/shop-api -f | grep --line-buffered -i error
```

This command needs a running cluster. Press `Ctrl+C` to stop it.

---

### 6.10 Read along: `grep` at Paloma

> **You may skip this section on the first read.** Continue with 6.11.

These examples come from the daily work at Paloma, the example company in this book. They need its cluster, so read them only. Each one uses switches that you already know. `-n mart-app` after `k` means "in the namespace `mart-app`". After `grep`, `-n` means "line number". The same letter can mean different things in different commands.

**1. Which Pods belong to the payment service `mart-banking`?**

```bash
k get po -A | grep bank
```

**What you should see**: lines like these. Check the column with `1/1`.

```text
mart-app   mart-banking-7cdb77b766-xgv4c                      1/1   Running   0             2d
mart-app   mart-banking-consumer-heading-sync-6b9d8c-2xk4m    1/1   Running   0             2d
mart-app   mart-banking-consumer-user-sync-5c8b7f-9mnpq       1/1   Running   0             2d
```

**2. Which Pods run on the node `knode-06`? Who has this IP address?** `-o wide` adds the columns for address and node.

```bash
k get po -A -o wide | grep knode-06
k get po -A -o wide | grep -F 10.0.0.200
```

`-F` means "take the text literally". Without it, each dot means "any character".

**3. Are there errors in the last 500 log lines?**

```bash
k logs deploy/mart-banking -n mart-app --tail 500 | grep -i error
```

**4. Why did the program crash?** Programs in the language Go print `panic:` when they crash. The lines after it name the file and the line in the code.

```bash
k logs deploy/mart-banking -n mart-app --tail 500 | grep -A 10 panic
```

**5. Does a Service find its Pods?**

```bash
k describe svc mart-pay-beta-provider -n mart-app | grep -E 'TargetPort|Endpoints'
```

**What you should see**:

```text
TargetPort:        80/TCP
Endpoints:         <none>
```

`Endpoints: <none>` (or an empty value) is the important part. No ready Pod belongs to this Service, so nobody can answer (Lesson 0009).

**6. What happened to a Pod?** `kubectl describe` prints a long page. The most useful part is at the end, under `Events:`.

```bash
k describe po mart-banking-7cdb77b766-xgv4c -n mart-app | grep -A 15 Events:
```

**7. Which image is running, and how is it checked?**

```bash
k get deploy mart-banking -n mart-app -o yaml | grep -n image:
k get deploy mart-banking -n mart-app -o yaml | grep -A 8 readinessProbe
```

**8. Search the repository with all Kubernetes files.**

```bash
cd ~/manifests
grep -rn readinessProbe service/
grep -rl store-pg service/
grep -rL readinessProbe service/*/base/deployment.yaml
grep -rn --include='*.yaml' newTag service/banking/
grep -rn --exclude-dir=.git 'events.salse' service/
```

* The third command lists Deployments without a readiness probe. For a program without a web port, this is normal. For a web service, it is a warning.
* The `*` in the path means "any folder name".
* `--include='*.yaml'` searches only files with this ending.
* `--exclude-dir=.git` skips the folder in which Git stores its history.
* `events.salse` is the name of a message channel. The spelling mistake is part of the real name. That happens in real companies.

**9. Search the files of a Linux server.**

```bash
grep -Rn 'server_name cache.go.paloma.example' /etc/nginx/
grep -c processor /proc/cpuinfo
grep -i oom /var/log/kern.log
grep docker ~/.bash_history
sudo grep menuentry /boot/grub/grub.cfg
```

* The capital `-R` also follows symlinks. The web server nginx uses many of them.
* The second command counts the processor cores.
* The third one looks for "out of memory" events of the Linux kernel. Not every system has this file.
* The fourth one searches the commands that you typed in the past. This is a small treasure.
* The last one lists the entries of the start menu.

**10. Which addresses do visitors have?** The last quoted field in this log is the address of the visitor.

```bash
k logs deploy/mart-panel -n mart-app --tail 200 | grep -oE '"[0-9.,: ]+"$'
```

Read the pattern slowly: a quote, then one or more digits, dots, commas, colons or spaces, then a quote, and then the end of the line (`$`).

### 6.11 A small table of special signs

You need only a few. Test them with `app.log`.

| Pattern | Plain-English Meaning | Real DevOps Example |
| :--- | :--- | :--- |
| `^word` | Line **starts** with `word` | `grep '^kind:' deploy.yaml` |
| `word$` | Line **ends** with `word` | `grep 'ago)$'` |
| `.` | Any **one** character | `grep 'knode-0.'` (matches `knode-01`..`09`) |
| `.*` | Anything (0 or more characters) | `grep 'events.*updated'` |
| `[0-9]` | One digit (`0` through `9`) | `grep '"status":5[0-9][0-9]'` (any 5xx) |
| `a\|b` *(needs `-E`)* | `a` **OR** `b` | `grep -E 'Crash\|Pending'` |
| `x+` / `x?` *(needs `-E`)* | 1 or more `x` / optional `x` | `grep -E '[0-9]+ms'` |
| `{3}` *(needs `-E`)* | Repeat exactly 3 times | `grep -E '[0-9]{3}'` |
| `\.` | A real literal dot | `grep '10\.0\.0\.192'` (or simpler: `grep -F`) |

Try this one. It finds all errors from 500 to 599: a five, and then exactly two more digits.

```bash
grep -E '"status":5[0-9]{2}' app.log
```

**What you should see**: the two lines with 500 and 502.

### 🔎 Going deeper (optional, skip on first read): all switches in one table

| Switch | Plain-English Meaning | When You Use It in Paloma / Lab Ops |
| :--- | :--- | :--- |
| *(none)* | Print every line containing the pattern | `k get po -A \| grep bank` |
| `-i` | Ignore case (`ERROR` = `error` = `Error`) | Searching Go/Python app logs |
| `-v` | Invert match: print lines that do **not** match | Hide healthy noise (`grep -v Running`) |
| `-E` | Extended regex (`\|` = OR, `+`, `?`, `{N}`) | `grep -E '0/\|Crash\|Pending\|Error'` |
| `-w` | Whole word only (word characters are letters, digits, `_`) | `grep -w nats-1` (skips `nats-10`) |
| `-n` | Print the line number before each match | Open exact line later with `nano +42 file` |
| `-c` | Print only the **number of matching lines** | Count Running Pods or error lines |
| `-A N` | Print **N lines After** each matching line | `grep -A 15 Events:` or Go stack traces |
| `-B N` | Print **N lines Before** each matching line | See what happened right before a crash |
| `-C N` | Print **N lines Context** (both before and after) | Read a whole YAML block around a key |
| `-r` | Recursive search through subfolders (skips symlinks) | Search `~/manifests/service/` |
| `-R` | Recursive search **and** follow symlinks | Search `/etc/nginx/` (`sites-enabled/` uses symlinks!) |
| `-l` | Print only **file names** that match | "Which services mention `store-pg`?" |
| `-L` | Print only **file names** that do **not** match | "Which deployments have NO `readinessProbe`?" |
| `-o` | Print **only the matched portion** of the line | Pull `"status":500` out of a 1,000-char JSON log line |
| `-F` | Fixed string: disable all regex special characters | Search IPs (`10.0.0.200`), `[::]:443`, `*` |
| `-x` | Exact match: the **entire line** must equal the pattern | Match exact service name in a list file |
| `-m N` | Stop reading after **N matches** | Grab the first error in a 5 GB log file |
| `-q` | Quiet: print nothing, only set exit code (`0`/`1`) | `if grep -q ...` inside bash scripts |
| `-h` / `-H` | Hide (`-h`) or force-show (`-H`) the file name prefix | Cleaner output when searching multiple files |
| `--include='*.yaml'` | Search only files matching this glob (use with `-r`) | Skip `.md`, `.sh`, and `.git` files |
| `--exclude-dir=.git` | Skip a folder during `-r` search | Avoid noisy matches inside `.git/` history |
| `--line-buffered` | Flush each matched line immediately (no waiting for a 4 KB buffer) | Live `k logs -f` piped to `grep` |
| `--color=always` | Keep red highlight codes when piping to `less -R` | Reading long colored search results |
| `-e PAT` | Specify pattern explicitly (can repeat `-e A -e B`) | When pattern starts with `-` (`grep -e '-n'`) |
| `-s` | Suppress "No such file / permission denied" errors | Searching `/etc/` without `sudo` |
| `-a` | Treat a binary file (or file with stray NUL bytes) as text | Fix `"binary file matches"` warning |
| `zgrep` | Wrapper that decompresses `.gz` files on the fly | Search rotated logs: `zgrep error /var/log/syslog.2.gz` |

### 🔎 Going deeper (optional, skip on first read): rare but useful

* `grep -F '[::]:443' nginx.conf`: the brackets are plain text here. Without `-F`, brackets mean "one of these characters".
* `grep -e '-n' script.sh`: the pattern begins with a dash. `-e` says "the next thing is the pattern, not a switch".
* `grep -x 'mart-banking' list.txt`: the whole line must be exactly this.
* `grep -m 1 -n ERROR huge.log`: stop after the first match. This saves time with huge files.
* `zgrep -i 'out of memory' /var/log/syslog.2.gz`: search in a compressed file without unpacking it.
* `grep -a ERROR weird.log`: treat the file as text, even if it contains strange bytes.
* `grep -rs listen /etc/nginx/`: do not print "permission denied" messages.

---

## 7. Reading the Output, Line by Line

**With `-n`** there is a number in front:

```text
42:          readinessProbe:
│            └─ the text of this line
└─ the line number (open it with: nano +42 deployment.yaml)
```

**With `-rn`** the file name comes first:

```text
service/banking/base/deployment.yaml:52:          readinessProbe:
│                                    │            └─ the text
│                                    └─ the line number
└─ the file, seen from the folder where you are
```

**With `-A`, `-B` or `-C`** you may see two dashes. This is the output of `grep -n -A 1 -i error app.log`:

```text
3:{"time":"14:03:44","level":"ERROR","msg":"database not reachable","status":500}
4-{"time":"14:03:45","level":"WARN","msg":"trying again in 5s"}
--
7:{"time":"14:05:30","level":"error","msg":"payment refused by 10.0.0.19","status":502}
8-{"time":"14:05:31","level":"INFO","msg":"GET /healthz","status":200}
```

* `3:` with a colon is a real match.
* `4-` with a dash is only a neighbour.
* `--` means "some lines are missing here". The next group comes from another place in the file.

**With `-c`** you see only a number. It counts lines, not words.

### 🔎 Going deeper (optional, skip on first read): reference for four special topics

```text
FIELD: -R vs -r (Recursive Directory Walk)
TYPE: CLI Boolean Switch (GNU grep)
MEANING: Controls whether grep follows symbolic links inside subdirectories during a recursive search.
EXPECTED VALUES: -r (follow only symlinks named on the command line) or -R (follow all symlinks encountered).
EXAMPLE: grep -Rn 'server_name' /etc/nginx/
WHY IT EXISTS: Following symlink loops in /proc or /sys can hang a search, so -r stays safe by default while -R lets you inspect symlink-heavy trees like /etc/nginx/sites-enabled/.
OPERATIONAL USE: Use -r in Git repos (~/manifests) and -R when searching /etc/nginx/ or systemd unit directories.
OUTPUT INTERPRETATION: Prints <filepath>:<linenum>:<text> for every match inside linked files.
TROUBLESHOOTING: If "grep -r server_name /etc/nginx/sites-enabled/" finds nothing even though the website works, this folder holds only symlinks to sites-available/—switch to -R.
RELATED FIELDS: --exclude-dir, --include, -l, -L
```

```text
FIELD: Exit Status ($?) of grep
TYPE: Integer (0, 1, or 2)
MEANING: Numeric status code returned by grep to the shell or calling script when it finishes.
EXPECTED VALUES: 0 = at least one match found; 1 = zero matches found (normal, not a crash); 2 = real error (missing file, bad permissions, invalid regex).
EXAMPLE: 1. grep -q 'store-pg-1' pods.txt   2. echo $?  (prints 0 or 1)
WHY IT EXISTS: Allows CI pipelines, health probes, and scripts to branch on presence/absence without parsing printed text.
OPERATIONAL USE: Used inside Kubernetes readiness/liveness exec probes or shell conditionals (`if grep -q ...`).
OUTPUT INTERPRETATION: Exit 1 means "pattern absent"; exit 2 means "your command failed to run properly".
TROUBLESHOOTING: In Bash scripts using `set -e`, a grep returning 1 ("not found") will abort the entire script unless handled with `if grep -q ...` or `|| true`.
RELATED FIELDS: -q (quiet), -s (suppress file errors)
```

```text
FIELD: LC_ALL=C (Locale Environment Variable for grep)
TYPE: String (POSIX/C locale environment variable)
MEANING: Forces grep to compare raw ASCII bytes instead of decoding multi-byte UTF-8 Unicode characters.
EXPECTED VALUES: "C" (fastest ASCII byte comparison) vs default "en_US.UTF-8" (full Unicode locale).
EXAMPLE: LC_ALL=C grep -F '"status":500' huge-access.log
WHY IT EXISTS: Unicode case folding and collation rules add heavy CPU overhead when scanning gigabytes of log text.
OPERATIONAL USE: Speeds up searches across multi-gigabyte nginx or application log files by 5x–10x on production nodes.
OUTPUT INTERPRETATION: Prints identical matching lines much faster for ASCII logs.
TROUBLESHOOTING: Do not combine LC_ALL=C with -i when searching non-ASCII Persian/Unicode text, because -i under LC_ALL=C only folds English A–Z/a–z.
RELATED FIELDS: GREP_COLORS, -F, -i
```

```text
FIELD: --line-buffered
TYPE: CLI Boolean Switch
MEANING: Flushes grep's output buffer after every newline instead of waiting for a 4 KB block to fill.
EXPECTED VALUES: Present or absent (default is block-buffered when stdout is a pipe or file).
EXAMPLE: k logs deploy/mart-banking -n mart-app -f | grep --line-buffered -i error
WHY IT EXISTS: Block buffering improves throughput on static files, but hides recent matches when tailing a live log stream through a pipe.
OPERATIONAL USE: Essential whenever piping `kubectl logs -f` or `tail -f` into `grep` and waiting for live errors.
OUTPUT INTERPRETATION: Matching lines appear on screen the instant the pod prints them.
TROUBLESHOOTING: If a live `k logs -f | grep ...` command appears frozen even though errors are happening, add `--line-buffered` (or check if the output is on stderr instead of stdout).
RELATED FIELDS: -f (kubectl logs follow), 2>&1
```

---

## 8. What Can You Change?

| What | How | What to know |
| :--- | :--- | :--- |
| Colours for matches | `alias grep='grep --color=auto'` in the file `~/.bashrc` | Ubuntu already does this. Do not use `--color=always` in an alias. It writes invisible signs into files. |
| Another colour | `export GREP_COLORS='ms=01;31'` | Only the look changes. |
| Skip `.git` everywhere | `alias grep='grep --exclude-dir=.git'` | Practical, but you may forget it and wonder why results are missing. |
| More speed for huge files | `LC_ALL=C` in front of `grep` | Compares raw bytes. How much it helps depends on the pattern and the file. Do not use it with `-i` for text that is not English. |
| Another tool: `ripgrep` (`rg`) | Install it on your laptop | Searches folders very fast and skips files that Git ignores. Servers usually do not have it, so learn `grep` first. |

`~/.bashrc` is a file that the shell reads when it starts. An alias in this file is there every day.

---

## 9. Troubleshooting

### Story 1: "I can see the text, but grep finds nothing"

**What you see.** This command prints nothing, although the log contains `"status":500`:

```bash
k logs mart-sales-x -n mart-app | grep "status":500
```

**How to find the reason.** Use `echo` in front of the second part, as in Section 6.4. The shell removed the quotes.

**The fix.** Use single quotes: `grep '"status":500'`.

**Other possible reasons**, if the quotes are correct:

* Capital letters are different. Add `-i`.
* The Pod has several containers. Choose one with `-c <name>`.
* A local program writes its messages to the error channel (stderr). A pipe carries only normal output. Add `2>&1` before the pipe. It means "send errors the same way as normal output".

### Story 2: "Nothing is broken, but customers see errors"

**What you see.** `k get po -n mart-app | grep -v Running` shows only the heading. But the website answers with error 503.

**The reason.** This is trap 2. A Pod says `0/1 Running`. It has started, but it is not ready, so it gets no visitors.

**The fix.** Search for the numbers, not for the word:

```bash
k get po -A | grep -E '0/|Crash|Pending|Error'
```

Then ask for the reason:

```bash
k describe po <pod-name> -n mart-app | grep -A 15 Events:
```

### Story 3: "The website works, but grep cannot find its settings"

**What you see.** `grep -r server_name /etc/nginx/sites-enabled/` prints nothing for a website that is clearly online.

**How to find the reason.** Look at the folder:

```bash
ls -la /etc/nginx/sites-enabled/
```

You see arrows: `shop -> ../sites-available/shop`. These are symlinks. The small `-r` does not follow them. (If you name a symlink directly in the command, it does.)

**The fix.** Use the capital letter: `grep -R server_name /etc/nginx/`. Or ask nginx for its complete settings: `sudo nginx -T | grep server_name`.

### If you see this, look there

| What you see | What to try |
| :--- | :--- |
| No output, exit code `1` | Single quotes, `-i`, the right container, or `2>&1` |
| `Unmatched ( or \(` | Your text has a bracket. Use `-F`. |
| `binary file matches` | The file contains strange bytes. Use `-a`. |
| Hundreds of lines | Use a longer word, `-w`, or `-m 20` |
| `-E 'a\|b'` does not work in an old, small container | `grep -e a -e b` |
| `logs -f` with `grep` seems frozen | `--line-buffered` |
| The command waits forever and prints nothing | You forgot the file name. `grep` waits for your keyboard. Press `Ctrl+C`. |

---

## 9a. AI → Human Translator

AI assistants often write very long commands. They work, but they are hard to read and hard to check. Never run a command that you do not understand. This section shows how to take such a command apart, and how a person would do the same.

You do not need a cluster. Read the long command, cover the explanation with your hand, and guess what each piece does.

Some signs that you will meet:

* `;` and `&&` put several commands into one line.
* `2>&1` joins error messages with normal output. `2>/dev/null` throws them away.
* `head` and `tail` keep only the first or the last lines.

### 9a.1 Checking Panel Admin Hits & 404/405 Errors
**AI command (for reading, not typing):**
```bash
export KUBECONFIG=~/.kube/config3
echo "=== panel nginx access log: any /admin/ hits? ==="
kubectl -n mart-app logs deploy/mart-panel --tail=4000 2>&1 | grep -iE "admin/login-with-password|/admin/" | tail -15
echo
echo "=== what status does panel give a POST? (last 405s) ==="
kubectl -n mart-app logs deploy/mart-panel --tail=4000 2>&1 | grep -E '" (405|404) ' | tail -8
```
**What each piece does:**

1. `export KUBECONFIG=…` chooses the lab cluster for the next commands.
2. `echo "=== … ==="` only prints a heading, so that the output is easier to read.
3. `kubectl logs … --tail=4000` fetches the last 4,000 lines of the log. `2>&1` adds error messages to them.
4. `grep -iE` keeps the lines with `/admin/`, in capital or small letters. `tail -15` keeps only the last 15 of them.
5. The second half does the same for the status codes `404` and `405`, and keeps the last 8 lines.

**Human version (2 clean commands):**
1. Check `/admin/` hits in the last 300 lines:
   ```bash
   export KUBECONFIG=~/.kube/config3
   ```
   ```bash
   k logs deploy/mart-panel -n mart-app --tail 300 | grep /admin/
   ```
2. Check 404/405 responses:
   ```bash
   k logs deploy/mart-panel -n mart-app --tail 300 | grep -E '" 40[45] '
   ```
**What to look for**: `/admin/` already catches `admin/login-with-password`, and 300 lines is easy to read without extra `tail` pipes.

### 9a.2 Checking Consul Keys for Secrets
**AI command (for reading, not typing):**
```bash
export KUBECONFIG=/home/you/.kube/config2; timeout 30 kubectl exec -n consul consul-server-0 -- consul kv get production/config/auth.yaml 2>&1 | grep -inE "jwt|secret|token|key|master_password|issuer|expire" | head -30
```
**What each piece does:**

1. `export KUBECONFIG=…` chooses the production cluster. The `;` starts the next command.
2. `timeout 30` stops the command after 30 seconds, if there is no answer.
3. `kubectl exec … consul kv get` runs a command inside a Pod. It reads one settings file from Consul, a server that stores settings.
4. `grep -inE` looks for seven words, in capital or small letters, and shows line numbers.
5. `head -30` keeps only the first 30 lines.

**Human version:**
1. Set prod cluster:
   ```bash
   export KUBECONFIG=~/.kube/config2
   ```
2. Print only the *names* of the settings, not their values:
   ```bash
   k exec consul-server-0 -n consul -- consul kv get production/config/auth.yaml | grep -oE '^ *[a-z_]*(jwt|secret|token)[a-z_]*:'
   ```
**What to look for**: names such as `jwt_secret:`, and nothing after the colon. This is important. The AI version prints the *whole* lines, so the passwords appear on your screen, and perhaps in a screenshot or a chat. `-o` prints only the part that matches, and the pattern ends at the colon. You learn whether the setting exists, and nobody sees its value.

### 9a.3 Chained Code Search in `~/banking`
**AI command (for reading, not typing):**
```bash
cd ~/banking; grep -rn '"commission:' --include=*.go . | grep -v _test | head; grep -rnE '\[:50\]|, 50\)|truncate' --include=*.go internal pkg utils 2>/dev/null | grep -v _test | head
```
**What each piece does:**

1. `cd` into repo (`;`).
2. Search `.go` files for `"commission:`, pipe to `grep -v _test`, pipe to `head` (`;`).
3. Run a second multi-pipe search across `internal pkg utils`.

**Human version:**
1. Move into the repo:
   ```bash
   cd ~/banking
   ```
2. Search for commission keys:
   ```bash
   grep -rn --include='*.go' '"commission:' .
   ```
3. Search for truncation logic in `internal` and `pkg`:
   ```bash
   grep -rnE --include='*.go' 'truncate|\[:50\]' internal pkg
   ```
**What to look for**: Your eyes skip `_test.go` filenames instantly without needing a second pipe.

### 9a.4 Extracting Repository Names from Nexus API JSON
**AI command (for reading, not typing):**
```bash
curl -s -m10 https://cache.ubuntu.paloma.example/service/rest/v1/repositories | grep -oE "\"(name|format|type|url)\" *: *\"[^\"]*\"" | paste - - - - | head -30
```
**What each piece does:**

1. Fetch Nexus repository JSON with 10s timeout.
2. Extract 4 key-value fields with `-oE`.
3. Glue every 4 output lines into 1 row with `paste - - - -`.
4. Cut to 30 lines.

**Human version:**
```bash
curl -s https://cache.ubuntu.paloma.example/service/rest/v1/repositories | grep -o '"name" : "[^"]*"'
```
**What to look for**: The list of Nexus repository names (`ubuntu-apt`, `docker-proxy`, etc.). If you need the full structured JSON, open the URL in a browser or use `jq` inside an optional step.

### 9a.5 Splitting Node Labels into One Line Each
**AI command (for reading, not typing):**
```bash
kubectl get nodes --show-labels 2>&1 | tr ',' '\n' | grep -vE 'beta.kubernetes|kubernetes.io/(arch|os)=' | head -80
```
**What each piece does:**

1. Dump all node labels comma-separated.
2. Replace `,` with newline via `tr`.
3. Filter out noisy default labels.
4. Cut at 80 lines.

**Human version:**
1. See node names quickly:
   ```bash
   k get no --show-labels | grep knode-02
   ```
2. Read the labels neatly one per line (`describe` already formats them vertically!):
   ```bash
   k describe no knode-02 | grep -A 12 Labels:
   ```

### 9a.6 Mapping JavaScript Functions in a Single HTML File
**AI command (for reading, not typing):**
```bash
grep -nE "^\s*(function |var [A-Za-z_]+ = function|const [A-Za-z_]+ = function|// ={3,}|// --)" builder.html | sed -n '1,120p'
```
**What each piece does:**

1. Complex regex matching 5 styles of JS declarations/comments.
2. Pipe into `sed -n '1,120p'` to slice lines 1–120.

**Human version:**
```bash
grep -n function builder.html
```
**What to look for**: Line numbers of function definitions so you can jump there in your editor.

---

---

### Advanced (optional) — Counting Unique Status Codes
Normally, `grep -o '"status":[0-9]*' banking.log` prints a short list you can scan with your eyes. Only when you have **10,000+ lines** and need exact totals per HTTP status code, an extra `sort` and `uniq -c` helps:
```bash
k logs deploy/mart-banking -n mart-app --tail 10000 | grep -o '"status":[0-9]*' | sort | uniq -c
```
Why the plain human version is usually enough: during a live incident, seeing the 5 recent `"status":500` lines with `-A 3` context tells you *why* it failed faster than counting how many 200s occurred.

---

---

## 10. Callouts

### ⚠️ Exam Alert (LPIC-1, LPIC-2, CKA)

* `-r` does not follow symlinks that it finds inside the folder. `-R` does. Exams like this difference.
* `egrep` and `fgrep` are old names. Write `grep -E` and `grep -F`.
* Without `-E`, the signs `\|`, `\+` and `\?` work only in GNU `grep`, the version on most Linux systems. `-E` works everywhere.
* Exit code `1` means "nothing found". A script with `set -e` ("stop at the first problem") stops here, although nothing is wrong.

### 🧠 Retrieval Practice

1. Why does `grep -v Running` not show every broken Pod?
2. You want 15 lines *after* `Events:`. Which switch do you use?
3. What is the difference between `-l` and `-L`?

### ⚡ Common Mistake

* Forgetting the single quotes: `grep "status":500` instead of `grep '"status":500'`.
* Searching for a short word such as `bank`, and forgetting that it is also a part of longer names.
* Believing that `-c` counts words. It counts lines.

### 📋 Key Concept

**grep finds. Your eyes read.** One pipe is almost always enough.

### 💡 Pro Tip

`k describe po <name> | grep -A 15 Events:` is one of the most useful commands in Kubernetes. It turns a long page into the few lines that usually contain the answer.

### 🔬 Hands-On Exercise

Use the files from Section 6. Try to write each command yourself before you look back.

1. Show all lines in `app.log` that contain a status, but only the status part.
2. Show the two lines before the error at 14:05:30.
3. Count the Pods in the namespace `queue`. (Tip: which lines begin with `queue`? `^` means "the beginning of the line".)
4. Find the files in `site/` that contain `replicas: 2`.

**Answers**: (1) `grep -o '"status":[0-9]*' app.log` (2) `grep -B 2 502 app.log` (3) `grep -c '^queue' pods.txt` prints `2` (4) `grep -rl 'replicas: 2' site/` prints all three files

If you have a cluster, save its list with `k get po -A > ~/pods.txt`, and repeat Section 6.5 with real data.

---

## 11. Cheat Sheet

| Goal | Human-Way Command |
| :--- | :--- |
| Find Pods of a service | `k get po -A \| grep bank` |
| Catch broken / unready Pods | `k get po -A \| grep -E '0/\|Crash\|Pending\|Error'` |
| Pods running on one node | `k get po -A -o wide \| grep knode-02` |
| Case-insensitive errors in logs | `k logs deploy/X -n mart-app --tail 500 \| grep -i error` |
| HTTP 5xx in JSON logs | `k logs deploy/X -n mart-app --tail 1000 \| grep -E '"status":5[0-9]{2}'` |
| Go panic + stack trace | `k logs deploy/X -n mart-app --tail 500 \| grep -A 20 panic` |
| Pod Events block | `k describe po X -n Y \| grep -A 15 Events:` |
| Service TargetPort & Endpoints | `k describe svc X -n Y \| grep -E 'TargetPort\|Endpoints'` |
| Container image in Deployment | `k get deploy X -n Y -o yaml \| grep image:` |
| Recursive search with line numbers | `grep -rn word service/` |
| Files containing a word | `grep -rl word dir/` |
| Files **missing** a word | `grep -rL word dir/` |
| Print only matched snippet | `grep -o '"status":[0-9]*' file` |
| Literal IP or brackets (no regex) | `grep -F 10.0.0.200` |
| Exact whole word | `grep -w nats-1` |
| Stop after 1st match | `grep -m 1 -n ERROR file` |
| Check yes/no (2 steps) | `1. grep -q X file` → `2. echo $?` |
| Compressed `.gz` log search | `zgrep error /var/log/syslog.2.gz` |
| Search through symlinks | `grep -Rn server_name /etc/nginx/` |
| Recall past commands | `grep docker ~/.bash_history` |

---

## 12. Exercises

### A. Knowledge check

1. Why is `grep -F 10.0.0.200` safer than `grep 10.0.0.200`?
2. Why does `grep -r` not see the files in `/etc/nginx/sites-enabled/`? Which switch helps?
3. What does exit code `1` mean? Why can it be a problem in a script with `set -e`?

### B. Predict the output

1. The file `pods.txt` contains only these lines:
   ```text
   mart-app      mart-banking-7cdb77b766-xgv4c   0/1   Running   6   14m
   nats-system   nats-1                          1/1   Running   0   9d
   nats-system   nats-10                         1/1   Running   0   9d
   ```
   What do these commands print?
   - `grep -v Running pods.txt`
   - `grep -w nats-1 pods.txt`
2. A file has two lines. The first contains `"error": "error"`. The second contains `"ok"`. What does `grep -c error` print?

### C. Read this output

```text
service/banking/base/deployment.yaml:52:          readinessProbe:
service/banking/base/deployment.yaml-53-            httpGet:
--
service/sales/base/deployment.yaml:48:          readinessProbe:
service/sales/base/deployment.yaml-49-            httpGet:
```

1. Which switches produced the file names, the numbers, and the extra lines with `httpGet`?
2. How do you open the first file at this line?

### D. Troubleshooting

During an outage you run `k logs deploy/mart-sales -n mart-app --tail 1000 | grep "status":500`. It prints nothing. A colleague shows you a line from the same Pod: `{"level":"error","status":500,"path":"/v1/buy"}`.

* Hint: what does the shell do with double quotes? How can `echo` help?

### E. Challenge

Use at most one pipe for each task, and no loops. The files are in the folder `site/` from Section 6.8.

1. Which files have no `readinessProbe`?
2. Which files contain `payment`, and on which lines?
3. How would you search the same folder if it contained symlinks?

### F. Can you do this now?

* [ ] I can filter a file, and the output of another command.
* [ ] I know why JSON patterns need single quotes.
* [ ] I can find Pods that are `0/1 Running`.
* [ ] I can show lines before and after a match.
* [ ] I can search a folder with `-rn`, `-rl` and `-rL`.
* [ ] I can split a long AI command into small steps.

### Quiz

**Question 1.** `k get po -n mart-app | grep -v Running` shows only the heading, but customers get error 503. What do you run next?
* A) `k get po -n mart-app | grep -c Running`
* B) `k get po -n mart-app | grep -E '0/|Crash|Pending|Error'`
* C) `k get po -n mart-app | grep -w Running`
* D) `k get po -n mart-app | grep -i running`

**Question 2.** `k logs mart-sales-x -n mart-app | grep "status":500` finds nothing, although the text is there. Why?
* A) `grep` cannot read JSON.
* B) The shell removed the double quotes.
* C) `-E` is missing.
* D) Logs go to stderr, so the pipe is empty.

**Question 3.** You want a list of base Deployments **without** a `livenessProbe`. Which command is best?
* A) `grep -rn livenessProbe service/`
* B) `grep -rL livenessProbe service/*/base/deployment.yaml`
* C) `grep -rc livenessProbe service/ | grep ':0$'`
* D) `for f in service/*/base/deployment.yaml; do grep -q livenessProbe $f || echo $f; done`

---

### Answer Key

**A1.** In a normal pattern, a dot means "any one character". So the pattern would also match `10a0b0c192`. With `-F`, a dot is only a dot. The same is true for brackets: in `[::]:443`, a normal pattern reads `[::]` as "one colon", and it finds the wrong thing or nothing.

**A2.** The folder contains symlinks, and `-r` does not follow them. Use `-R`.

**A3.** It means "no line matched". That is a normal answer. But `set -e` tells a script to stop at every exit code that is not zero. In a script, write `if grep -q …`, because a condition may be "false" without stopping the script.

**B1.** The first command prints nothing. All three lines contain `Running`, even the broken one. The second prints only the line with `nats-1`. In `nats-10`, another digit follows, so the word does not end there.

**B2.** `1`. The switch counts lines.

**C1.** `-r` gives the file names, and `-n` the numbers. The extra line comes from `-A 1`, "one line after". You recognise such neighbour lines by the dash: `-53-`. A real match has colons: `:52:`. The `--` stands between two groups.

**C2.** `nano +52 service/banking/base/deployment.yaml`

**D.** The shell removed the double quotes, and `grep` looked for `status:500`. Check it with `echo grep "status":500`. The correct command ends with `grep '"status":500'`.

**E.**
1. `grep -rL readinessProbe site/` prints `site/worker/deployment.yaml`.
2. `grep -rn payment site/` prints two lines, both with the number 3: `payment-api` and `payment-worker`. (The name of a folder does not count. `grep` looks only into the files.)
3. With the capital letter: `grep -Rn payment site/`.

**Quiz 1: B.** The broken Pod says `0/1 Running`. This pattern looks for `0/`.
* *Why not A?* A number does not tell you which Pod is not ready.
* *Why not C?* It shows all lines with `Running`, and you must search with your eyes again.
* *Why not D?* Capital letters are not the problem.

**Quiz 2: B.** Single quotes around the pattern protect the double quotes.
* *Why not A?* JSON is text, and `grep` reads every text.
* *Why not C?* The pattern has no special signs, so `-E` changes nothing.
* *Why not D?* `kubectl logs` prints the lines of both channels of the container as normal output.

**Quiz 3: B.** `-L` lists exactly the files that do not contain the word.
* *Why not A?* It shows the files that *do* have it. You would have to compare two lists.
* *Why not C?* It needs a second `grep`, and it also shows files that are not Deployments.
* *Why not D?* It works, but it is a loop. One switch does the same.

---

## Where to go next

**Lesson 0017** teaches `curl`. With `grep`, you search text that you already have. With `curl`, you ask a server a question and read its answer.

## Further reading

* The manual on your own computer: `man grep`. Press `/` to search in it, and `q` to leave.
* Brendan Burns, Joe Beda, Kelsey Hightower, *Kubernetes: Up and Running* (2nd ed.), Chapter 4, "Common kubectl Commands", for the commands whose output you will filter.
