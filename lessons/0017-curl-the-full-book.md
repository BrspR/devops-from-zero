# Lesson 0017: curl — Ask a Server a Question

---

## Before you start

**What you will be able to do after this lesson**

* Ask any web server a question from the terminal, and read its answer.
* Say *where* a website is broken: name, network, certificate, gateway or program.
* Measure what makes a website slow.
* Send data to an API, and download files safely.

**Read these lessons first**

* Lesson 0002 (ports, DNS, HTTP and TLS in plain words).
* Lesson 0009 (Services) helps with the examples from a cluster.
* Lesson 0016 (`grep`), because we use it once or twice.

**What you need**: a terminal with `curl` and Python 3. Check them with `curl --version` and `python3 --version`. You will start your own small web server, so you cannot break anything.

On Windows, use a WSL terminal for the server *and* for `curl`. On macOS, everything works in the normal Terminal. Your version of `curl` may print a few lines differently.

**How to read this lesson.** Here is a plan:

1. **First sitting:** Sections 1 to 3. Then do 6.1 to 6.3.
2. **Second sitting:** Sections 6.4 to 6.6.
3. **Third sitting:** Sections 6.7 and 6.8, and Section 7.2. Then read the stories in Section 9, and do the exercises.

Sections 6.9 and 6.10 show how a company uses the same commands. You may skip them on the first read, together with Section 9a and everything marked "🔎 Going deeper".

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **URL** | A full web address, such as `https://shop.example.com/buy`. |
| **Request / response** | The question that you send / the answer that you get. |
| **Client / server** | The program that asks / the program that answers. |
| **Status code** | A three-digit number in the answer. 200 means "fine", 404 means "not found". |
| **Header** | A line with information *about* the question or answer, like the text on an envelope. |
| **Body** | The content itself, like the letter inside the envelope. |
| **Method** | What you want to do: `GET` reads, `POST` sends something new, `DELETE` removes. |
| **Certificate** | A digital identity card of a website. |
| **CA** (Certificate Authority) | An office that signs these identity cards. |
| **Token** | A long secret text that proves who you are. |
| **Redirect** | An answer that says "please go to this other address". |
| **SNI** | The name of the website that your computer says at the beginning of a secure connection. |
| **VIP** (virtual IP) | An IP address that does not belong to one fixed machine. |

---

## 1. What Is It?

A customer says: "The shop does not answer the phone." What do you do? You call the shop yourself, and you listen carefully. Is the number wrong? Does it ring? Does somebody pick up? Does that person say "sorry, we are closed"?

`curl` lets you do this with websites. It sends one question to a server and shows you exactly what comes back.

It is a web browser without pictures. A browser hides the technical details, because most people do not need them. `curl` shows them, because *you* do.

### The way of a request

When you open a website of a larger company, your question passes several stations:

```text
you ──► DNS ──► TCP ──► TLS ──► WAF ──► gateway ──► Service ──► program
        name    connect lock    guard   reception   switchboard  the worker
```

In words, from left to right:

1. **DNS** is the phone book. It turns the name into a number, the IP address.
2. **TCP** makes the connection. This is the ringing of the phone.
3. **TLS** checks the identity card of the server and locks the conversation.
4. **WAF** (Web Application Firewall) is a guard who stops dangerous requests.
5. The **gateway** is the reception. It sends each question to the right department. At Paloma, the example company in this book, the gateway is a program called APISIX.
6. The **Service** is a stable internal address in Kubernetes.
7. The **program** in a Pod does the real work.

If something is broken, the question stops at one of these stations. **Finding this station is the main use of `curl`.**

```mermaid
sequenceDiagram
    participant You as "You (curl)"
    participant DNS as "DNS (phone book)"
    participant GW as "Gateway"
    participant App as "Program in a Pod"
    You->>DNS: "1. What is the address of shop.example.com?"
    DNS-->>You: "2. The IP address"
    You->>GW: "3. Connect, then check the certificate"
    You->>GW: "4. GET /buy"
    GW->>App: "5. Here is a question for you"
    App-->>GW: "6. The answer"
    GW-->>You: "7. Status code, headers and body"
```

The diagram shows the same trip as a conversation. Read it from top to bottom. Notice that you never talk to the program directly. The gateway does that for you.

---

## 2. Why Do We Use It?

**Without `curl`:** you open the browser. A white page appears, and a small wheel turns. You know that something is wrong. You do not know what.

**With `curl`:** you ask three short questions.

1. Does the website answer at all? `curl -I` shows the status code.
2. Which station is slow? `curl -w` shows the time of every step.
3. Does the program itself work? You ask it directly, without the gateway.

**The benefits:**

* You see status codes, headers and certificates, which browsers hide.
* You can test one station after the other. The first one that fails is where you look.
* Scripts and pipelines can use it (Lesson 0013).

**When should you use something else?**

* **Modern websites that are built with JavaScript.** `curl` downloads the page, but it does not run the program inside it. You may see an almost empty page, although the website works. Use a browser and its developer tools (key F12).
* **Tests with thousands of visitors.** Use a tool that is made for it, such as `k6` or `hey`.
* **Small containers without `curl`.** Many have `wget` instead (Section 6.10).

---

## 3. How Does It Work?

### A question and an answer

Everything in HTTP is one question and one answer. Both are text, and both have the same form:

```text
QUESTION                         ANSWER
GET /private HTTP/1.1            HTTP/1.0 401 Unauthorized        ← what / result
Host: localhost:8000             Content-Type: application/json   ← headers
                                                                  ← empty line
                                 {"error": "please log in"}       ← body
```

### Status codes

The first digit tells you almost everything:

| Code | Meaning | Who should act? |
| :--- | :--- | :--- |
| **2xx** | It worked. | Nobody |
| **3xx** | Go to another address. | The client follows |
| **4xx** | Your question has a problem: wrong address (404), not logged in (401), not allowed (403). | The person who asks |
| **5xx** | The server has a problem: it crashed (500), or nobody behind it is ready (503). | The team of the server |

So a `401` can be *good* news. It proves that the server is alive and checks its visitors.

### Two output channels

Every program can write to two places:

* **stdout**: the result. For `curl`, this is the body.
* **stderr**: messages about the work, such as errors and the details of `-v`.

On your screen, both look the same. But a pipe carries only stdout. Keep this in mind. It explains a surprise in Section 6.7.

**Now try it.** Go to Section 6 and do Steps 1 to 5. You start a tiny shop and ask it your first question.

---

## 4. Decision Tree

```text
What do you want to know?
│
├── Is the website up? ............................ curl -I URL
│   └── It says 405 "Method Not Allowed"? ......... curl -i URL
│
├── Only the status code and the time? ............ curl -s -o /dev/null -w '%{http_code} %{time_total}\n' URL
│
├── Why does it fail? ............................. curl -v URL
│
├── Where does a redirect lead? ................... curl -IL URL
│
├── Test a new server before DNS knows it? ........ curl -I --resolve NAME:443:IP https://NAME
│
├── The certificate is from our own office (CA)? .. curl --cacert ca.crt URL
│
├── Send data to an API? .......................... curl -H 'Content-Type: application/json' -d @body.json URL
│
├── Download a file? .............................. curl -fL -o FILE URL
│
└── Inside a container without curl? .............. wget -S -O- http://NAME:PORT/health
```

Find your question on the left. Every command appears in Section 6, with an explanation.

---

## 5. Tradeoffs

| What you need | `curl` | `wget` | Browser tools (F12) | `nc -zv` |
| :--- | :--- | :--- | :--- | :--- |
| Status code and headers | **Yes** | Yes (`-S`) | Yes | No |
| Details of the certificate | **Best** (`-v`) | Few | Yes | No |
| Time of every step | **Best** (`-w`) | No | Yes | No |
| Runs JavaScript | No | No | **Yes** | No |
| Exists in small containers | Often not | **Often yes** | No | Often yes |
| "Is this port open?" | Possible | Possible | No | **Best** |
| Download a whole website | No | **Yes** (`-r`) | No | No |

`nc` (netcat) only checks whether a door opens. It does not talk to the person behind it.

---

## 6. Commands, Step by Step

### 6.1 Start your own web server

**Step 1.** Make a folder.

```bash
mkdir -p ~/curl-lab
```

```bash
cd ~/curl-lab
```

**Step 2.** Save this as `shop.py`. It is a tiny shop that also knows how to misbehave. You do not need to understand Python. Section 7.1 explains the important lines.

```python
import json
import time
from http.server import BaseHTTPRequestHandler, HTTPServer

class Shop(BaseHTTPRequestHandler):
    def reply(self, code, data, extra=None):
        body = (json.dumps(data) + "\n").encode()
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        if extra:
            self.send_header(*extra)
        self.end_headers()
        if self.command != "HEAD":
            self.wfile.write(body)

    def do_GET(self):
        if self.path == "/":
            self.reply(200, {"shop": "open"})
        elif self.path == "/old":
            self.reply(301, {"moved": "/"}, ("Location", "/"))
        elif self.path == "/private":
            if self.headers.get("Authorization") == "Bearer practice":
                self.reply(200, {"secret": "cake recipe"})
            else:
                self.reply(401, {"error": "please log in"})
        elif self.path == "/slow":
            time.sleep(2)
            self.reply(200, {"shop": "open, but slow"})
        elif self.path == "/broken":
            self.reply(500, {"error": "database not reachable"})
        else:
            self.reply(404, {"error": "no such page"})

    do_HEAD = do_GET

    def do_POST(self):
        size = int(self.headers.get("Content-Length", 0))
        text = self.rfile.read(size).decode()
        self.reply(201, {"received": text})

HTTPServer(("127.0.0.1", 8000), Shop).serve_forever()
```

**Step 3.** Start it.

```bash
python3 shop.py
```

**What you should see**: nothing. The server waits. Leave this terminal open, and open a **second terminal** for all the next steps. If you read `Address already in use`, another program has port 8000. Perhaps your own shop from an earlier try is still running in another window. If not, change `8000` in the last line to `8010`, and use this number everywhere.

If `curl` later says `Couldn't connect to server`, the shop is not running. Look at the first terminal.

### 6.2 The first question

**Step 4.** Ask for the main page.

```bash
curl http://localhost:8000/
```

**What you should see**:

```text
{"shop": "open"}
```

This is the body, and only the body. `localhost` means "my own computer". `8000` is the port, the number of the door.

**Step 5.** Now ask only for the headers. `-I` (a capital i) means "do not send me the content".

```bash
curl -I http://localhost:8000/
```

**What you should see** (versions and dates are different for you):

```text
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.14.4
Date: Tue, 22 Dec 2026 21:13:26 GMT
Content-Type: application/json
Content-Length: 17
```

**How to read it**:

* `200 OK`: it worked. Look here first, always.
* `Server`: which program answered you.
* `Content-Type`: the kind of content. JSON is text with names and values.
* `Content-Length`: how many bytes the body has.

### 6.3 Different answers

**Step 6.** Knock on a locked door. The small `-i` shows headers *and* body.

```bash
curl -i http://localhost:8000/private
```

**What you should see**: `401 Unauthorized`, and the body `{"error": "please log in"}`.

**Step 7.** Show your token. `-H` adds a header to your question.

```bash
curl -H 'Authorization: Bearer practice' http://localhost:8000/private
```

**What you should see**: `{"secret": "cake recipe"}`. Many real APIs work like this. `Bearer` means "the person who carries this token".

> A real token is a secret, like a password. The terminal remembers the commands that you type. So never use a production token on a shared computer, and never paste one into a chat.

**Step 8.** Follow a redirect.

```bash
curl -i http://localhost:8000/old
```

**What you should see**: `301 Moved Permanently` and the header `Location: /`. The server says where to go, but `curl` does not go there by itself. `-L` tells it to follow:

```bash
curl -IL http://localhost:8000/old
```

**What you should see**: two groups of headers. The first says `301`, the second says `200 OK`. You see every stop of the trip.

### 6.4 How long does it take?

**Step 9.** Ask the slow page, and print only a small report.

```bash
curl -s -o /dev/null -w '%{http_code} %{time_total}\n' http://localhost:8000/slow
```

**What you should see**, after two seconds:

```text
200 2.001344
```

The command looks long, but it has only three parts:

* `-s` (silent): do not show a progress bar.
* `-o /dev/null`: write the body into a "black hole". We do not need it.
* `-w '…'`: at the end, write this report. `%{http_code}` becomes the status code, `%{time_total}` becomes the seconds, and `\n` is a new line.

**Step 10.** You do not want to type this every day. Save the following line as `timing.txt`:

```text
dns=%{time_namelookup} tcp=%{time_connect} tls=%{time_appconnect} first=%{time_starttransfer} total=%{time_total} code=%{http_code}\n
```

**Step 11.** Use the file. `@` means "read it from this file".

```bash
curl -s -o /dev/null -w @timing.txt http://localhost:8000/slow
```

**What you should see**:

```text
dns=0.000014 tcp=0.000108 tls=0.000000 first=2.001169 total=2.001301 code=200
```

**How to read it.** It is like a stopwatch that never goes back to zero. Each number is the time *since the start*.

* `tcp=0.0001`: the connection was ready almost at once.
* `tls=0`: there was no lock, because the address begins with `http`, not `https`.
* `first=2.00`: the first byte of the answer came after two seconds.

So the network was fast, and the *program* needed two seconds. That is exactly what we built. To get the time of one step, subtract the number before it. Section 7.3 shows this with a real website.

### 6.5 When things go wrong

These errors look unfriendly. But each number tells you something precise. Meet them now, so that they feel familiar later.

**Step 12.** Wrong name:

```bash
curl http://shop.invalid/
```

**What you should see**: `curl: (6) Could not resolve host: shop.invalid`. The phone book does not know this name. This is a DNS problem, or a typing mistake.

**Step 13.** Nobody behind the door:

```bash
curl http://localhost:8001/
```

**What you should see**: `curl: (7) Failed to connect to localhost port 8001`. The computer exists, but no program listens on this port.

**Step 14.** Too slow. `-m 1` means "wait one second at most".

```bash
curl -m 1 http://localhost:8000/slow
```

**What you should see**: `curl: (28) Operation timed out`. With a real server, 28 often means that a firewall swallowed your question. Use `-m 10` in daily work, so you do not wait forever.

The window of the server now shows a long error that ends with `BrokenPipeError`. That is normal. The server wanted to answer, but you had already gone. It keeps running.

**Step 15.** The server has a problem:

```bash
curl -i http://localhost:8000/broken
```

**What you should see**: `500 Internal Server Error` and `{"error": "database not reachable"}`. Read the body! It often names the reason.

### 6.6 Send data, and download safely

**Step 16.** Order a cake. `-d` sends data. With `-d`, `curl` uses the method `POST` automatically.

```bash
curl -H 'Content-Type: application/json' -d '{"item":"cake"}' http://localhost:8000/buy
```

**What you should see**: `{"received": "{\"item\":\"cake\"}"}`. The server got your order. (`\"` is how JSON writes a quote inside a text.)

**Step 17.** Longer data belongs in a file. Save this as `body.json`:

```json
{"item":"bread","count":2}
```

```bash
curl -H 'Content-Type: application/json' -d @body.json http://localhost:8000/buy
```

**What you should see**: the same kind of answer, with `bread`.

**Step 18.** Download a file that does not exist. First the wrong way:

```bash
curl -s -o cake.tgz http://localhost:8000/missing.tgz
```

```bash
cat cake.tgz
```

**What you should see**: no error. But the "file" contains `{"error": "no such page"}`. `curl` was happy, because it received an answer. Delete the file and do it the right way:

```bash
rm cake.tgz
```

```bash
curl -fL -o cake.tgz http://localhost:8000/missing.tgz
```

**What you should see**: `curl: (22) The requested URL returned error: 404`, and no file. `-f` (fail) says "treat 4xx and 5xx as errors". `-L` follows redirects, which many download pages use. **For downloads, always write `-fL`.**

### 6.7 Watch the whole conversation

**Step 19.** `-v` (verbose) shows every step.

```bash
curl -v http://localhost:8000/
```

**What you should see** (shortened):

```text
* Host localhost:8000 was resolved.
* IPv4: 127.0.0.1
*   Trying 127.0.0.1:8000...
* Established connection to localhost (127.0.0.1 port 8000) from 127.0.0.1 port 45864
> GET / HTTP/1.1
> Host: localhost:8000
> User-Agent: curl/8.18.0
> Accept: */*
< HTTP/1.0 200 OK
< Content-Type: application/json
< Content-Length: 17
{"shop": "open"}
```

You may first see a failed try with `[::1]`. That is the IPv6 address of your own computer. (IPv6 is a newer kind of address.) Our server listens only on IPv4, so `curl` tries again and succeeds.

**How to read it**: look at the first sign of each line.

* `*` is a note from `curl` about its work.
* `>` is something that **you sent**. The arrow points away from you.
* `<` is something that **you received**.

**Step 20.** Try to filter this with `grep`:

```bash
curl -v -o /dev/null http://localhost:8000/ | grep Host
```

**What you should see**: everything, not only the lines with `Host`. The filter seems broken. The reason is in Section 3: `-v` writes to stderr, and the pipe carries only stdout. `2>&1` sends stderr the same way as stdout:

```bash
curl -v -o /dev/null http://localhost:8000/ 2>&1 | grep Host
```

**What you should see**: two lines, `* Host localhost:8000 was resolved.` and `> Host: localhost:8000`.

### 6.8 Pretend that DNS already knows a name

You have built a new server. Before you tell the whole world about it, you want to test it with its real name. `--resolve` puts one private entry into the phone book of this one command.

**Step 21.**

```bash
curl -I --resolve shop.example:8000:127.0.0.1 http://shop.example:8000/
```

**What you should see**: `200 OK`. The name `shop.example` does not exist in DNS. You told `curl`: "for this name and this port, use this address".

The form is always `name:port:address`.

**Why not write the IP address into the URL?** For a secure website, this does not work well. The reason is the identity card, the certificate. If you call `https://192.0.2.219`, `curl` expects a certificate for "192.0.2.219". But the certificate says `paloma.example`. It is like meeting the right person who shows a card with another name. `--resolve` keeps the right name and changes only the address.

**Step 22.** Keep the shop running if you want to do the exercises now. They use it. When you are done, go to the first terminal and press `Ctrl+C` to stop the server. A long `KeyboardInterrupt` message appears. That is normal. In that window, you can also see a list of all your questions. This is an access log.

---

### 6.9 Read along: a real website at Paloma

> **You may skip Sections 6.9 and 6.10 on the first read.** Continue with Section 7.

`paloma.example` is the website of the example company. Here you see how the same commands look in real life. The name is made up: addresses that end in `.example` never exist on the internet. If you type these commands yourself, you get `Could not resolve host`. That is correct, so only read along here. To try a command, use `https://example.com`.

**1. Is it up?**

```bash
curl -I https://paloma.example
```

```text
HTTP/2 200
content-type: text/html; charset=utf-8
content-length: 7612
last-modified: Wed, 30 Sep 2026 10:59:18 GMT
etag: "6abceb86-1dbc"
server: APISIX/3.16.0
access-control-allow-origin: *
```

* `HTTP/2 200`: all stations up to the web page work.
* `server: APISIX/3.16.0`: the answer really came through the gateway of the company.
* `last-modified`: when this version of the page was built. This helps after a new release: is the new version online?

**2. And without the lock?**

```bash
curl -I http://paloma.example
```

The answer is `HTTP/1.1 403 Forbidden`. The guard (WAF) does not accept unlocked connections. This is a decision, not a failure. Many other websites send a redirect to `https` instead.

**3. Does the API work?** You ask without a token:

```bash
curl -s https://paloma.example/banking/v1/x
```

```json
{"success":false,"code":401,"message":"you are not logged in","error":"you are not logged in"}
```

The message is clear. The gateway asked the login service `mart-auth`, and it said no. So the gateway and the login service both work.

**4. Which station is the problem?** DNS says one address. The team knows the internal address of the gateway, a VIP. They ask it directly:

```bash
curl -I --resolve paloma.example:443:192.0.2.219 https://paloma.example
```

If this works, and the normal question does not, the cluster is healthy. The fault is outside: DNS, the firewall, or the internet provider.

**5. Plain HTTP directly to a node.** First find the port, then ask with a `Host` header:

```bash
k get svc apisix-gateway -n apisix
curl -I -H 'Host: paloma.example' http://192.0.2.215:<nodeport>
```

This trick works only without `https`. The name in the certificate check comes from the URL, not from this header.

**6. Certificates from the company's own CA.**

```bash
curl --cacert ca.crt https://consul-server.consul.svc.cluster.local:8501/v1/status/leader
curl -k https://192.0.2.215:6443/version
```

`--cacert` says "I also trust the office that made this file". This is the clean way. `-k` says "do not check the identity card at all". The conversation is still encrypted, but you do not know with whom you talk. Use `-k` for one quick test, never in a script.

**7. Only IPv4.** Sometimes the newer kind of address, IPv6, is broken, and the command hangs. `-4` avoids it:

```bash
curl -4 -I https://registry.k8s.io/v2/
```

**8. Log in with user and password, or delete something.**

```bash
curl -u admin https://nexus.example/service/rest/v1/repositories
curl -X DELETE -u admin https://nexus.example/service/rest/v1/components/<id>
```

If you write only the user name, `curl` asks for the password. Then it does not appear in your history. **`-X DELETE` really deletes.** Read such a command twice.

### 6.10 Read along: questions from inside a cluster

Sometimes the website is broken from outside, and you want to know whether the program works *inside* the cluster. Many small containers have no `curl`, but they have `wget`:

```bash
k exec -it <pod-name> -n mart-app -- wget -S -O- http://mart-pay-beta-provider:80/health
```

`k exec` runs a command inside a running container (Lesson 0019). `-S` shows the headers. `-O-` prints the body instead of saving it.

Or you start a small Pod that contains only `curl`. It is removed when you leave it, because of `--rm`:

```bash
k run tmp-curl --rm -it --image=curlimages/curl -n mart-app -- sh
```

Inside, ask three questions, from the outside to the inside:

```bash
curl -s http://mart-banking.mart-app.svc.cluster.local/health
curl -s http://mart-banking/health
curl -s http://198.51.100.153:8080/health
```

* The first uses the full internal name.
* The second uses the short name of the Service.
* The third goes directly to the address of one Pod.

If the third works and the second does not, the program is healthy, and the Service is wrong. You can do this on your laptop too, with the kind cluster and the program from Lesson 0013.

### 🔎 Going deeper (optional, skip on first read): all switches in one table

This is a dictionary, not a text. Look things up when you need them.

| Switch | Plain-English Meaning | When You Use It in Paloma / Lab Ops |
| :--- | :--- | :--- |
| `-I` | Send a `HEAD` request and print **only response headers** | Quick check: is `paloma.example` up, which server answered? |
| `-i` | Include response headers **above** the body | See HTTP status + Persian JSON error together |
| `-s` | Silent: hide progress meter and error messages | Clean output in terminals or pipes |
| `-S` | Show error messages even when `-s` is enabled | Always pair as `-sS` so failures are visible |
| `-o FILE` | Write response body to `FILE` (`/dev/null` discards it) | Timing checks (`-o /dev/null`) or saving downloads |
| `-O` | Save file using its remote filename | Downloading `.tgz` or `.tar.xz` releases |
| `-w FMT` | Print timing/status variables after transfer finishes | `%{http_code}`, `%{time_starttransfer}`, `%{time_total}` |
| `-v` | Verbose: print DNS, TCP, TLS cert, `>` sent, `<` received | Finding which layer broke |
| `-L` | Follow HTTP `301`/`302`/`308` redirects automatically | `http://` → `https://`, GitHub releases CDN |
| `-f` | Fail with exit code `22` on HTTP `>= 400` (do not save error HTML) | Downloads and CI health checks |
| `-k` | Skip TLS certificate verification (still encrypted, **unsafe in scripts**) | Proving "certificate trust is the issue" in a one-off test |
| `--cacert FILE` | Trust a specific private CA certificate file | Consul `:8501`, CNPG TLS endpoints |
| `--resolve H:P:IP` | Force host `H` on port `P` to connect to `IP` (keeps SNI + `Host:`) | Testing Cilium VIP `192.0.2.219` before DNS switch |
| `--connect-to H:P:H2:P2` | Redirect connection for `H:P` to another hostname/port `H2:P2` | Testing via a specific worker node |
| `-H 'Key: Value'` | Add or override an HTTP request header | `Authorization: Bearer ...`, `Content-Type`, `Host` |
| `-X METHOD` | Set HTTP method (`GET`, `POST`, `PUT`, `DELETE`, `PATCH`) | REST API testing and deletes |
| `-d DATA` | Send request body (automatically changes method to `POST`) | Sending small JSON payloads |
| `-d @file.json` | Read request body from a local file | Clean human way for long JSON bodies |
| `--data-raw DATA` | Like `-d`, but treats `@` as literal text instead of a filename | Bodies starting with `@` |
| `-u user:pass` | HTTP Basic Authentication | Nexus (`cache.ubuntu.paloma.example`), private registries |
| `-b` / `-c` | Send (`-b`) or save (`-c`) HTTP cookies | Session-based login debugging |
| `-m SEC` / `--max-time` | Abort entire transfer after `SEC` seconds | Stop commands hanging on dead/blocked hosts |
| `--connect-timeout SEC` | Abort only the TCP connect phase after `SEC` seconds | Fast detection of unreachable IPs |
| `--retry N` | Retry transient timeouts or 5xx errors `N` times | Flaky external mirrors |
| `-4` / `-6` | Force IPv4 or IPv6 only | Bypassing broken IPv6 routes |
| `-x URL` | Route request through an HTTP/SOCKS proxy | Testing via local tunnel/proxy |
| `--noproxy '*'` | Ignore `http_proxy` / `https_proxy` environment variables | Internal cluster calls blocked by laptop proxy env |
| `-T FILE` | Upload a file with HTTP `PUT` | Uploading artifacts to Nexus raw repositories |
| `-F 'file=@doc.pdf'` | Send `multipart/form-data` upload (like a browser file form) | Testing document upload APIs |
| `-D FILE` | Dump response headers to `FILE` (`-` prints to stdout) | Saving headers alongside a downloaded file |
| `-r 0-99` | Request only bytes 0–99 (HTTP Range) | Testing `Accept-Ranges` / partial download support |
| `-C -` | Resume an interrupted download from byte offset | Large SDK tarballs (Flutter, Go) |
| `--compressed` | Request gzip/brotli compression and decode it automatically | Comparing compressed vs raw size |
| `-A 'agent'` | Spoof the `User-Agent` header | Checking if a WAF blocks default `curl/8.x` |
| `--http1.1` / `--http2` | Force HTTP/1.1 or HTTP/2 | Isolating HTTP/2 framing bugs behind APISIX |

### 🔎 Going deeper (optional, skip on first read): rare but useful

```bash
curl -s -D - -o /dev/null https://example.com       # headers of a normal GET, without the body
curl -sI --compressed https://example.com           # does the server compress its answer?
curl -A 'Mozilla/5.0' -I https://example.com        # introduce yourself as a browser
curl -x http://127.0.0.1:8080 -I https://example.com  # go through a proxy (a middleman)
curl --noproxy '*' -I http://10.0.0.5               # ignore the proxy settings of this computer
curl -T backup.tar.gz -u admin https://nexus.example/repository/raw/backup.tar.gz  # upload a file
curl -F 'file=@doc.pdf' https://shop.example.com/upload  # upload like a form in a browser
curl --http1.1 -I https://example.com               # use the older version of HTTP
curl -C - -fLO https://example.com/big.tar.xz       # continue a broken download
```

---

## 7. Config and Output, Line by Line

### 7.1 The important lines of `shop.py`

| Lines | What they do |
| :--- | :--- |
| `def reply(…)` | Builds an answer: the code, the headers, an empty line, the body. |
| `if self.command != "HEAD"` | With `curl -I`, send the headers but no body. |
| `do_GET` | Looks at the path (`/`, `/old`, …) and chooses the answer. |
| `time.sleep(2)` | Sleeps for two seconds, to play a slow program. |
| `do_POST` | Reads the data that you send, and sends it back. |
| `("127.0.0.1", 8000)` | Listens only on your own computer, on port 8000. Nobody else can reach it. |

### 7.2 A secure connection with `curl -v`

This is a real trace of `curl -v -o /dev/null https://paloma.example`. It is shortened, and the public address is replaced by an example address.

```text
* Host paloma.example:443 was resolved.
* IPv4: 203.0.113.10                            ← DNS answered. Is this the right address?
*   Trying 203.0.113.10:443...                  ← TCP starts. If it hangs here: firewall or dead server
* ALPN: curl offers h2,http/1.1                 ← "I speak HTTP/2 and HTTP/1.1"
* TLSv1.3 (OUT), TLS handshake, Client hello (1):  ← TCP worked. TLS starts, with the name (SNI)
* TLSv1.3 (IN), TLS handshake, Server hello (2):
* TLSv1.3 (IN), TLS handshake, Certificate (11):   ← the server shows its identity card
* TLSv1.3 (IN), TLS handshake, Finished (20):
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / x25519 / RSASSA-PSS
* ALPN: server accepted h2                      ← both will speak HTTP/2
* Server certificate:
*   subject: CN=*.paloma.example                     ← for whom the card is made (* = any subdomain)
*   start date: Sep 29 05:39:41 2026 GMT
*   expire date: Apr 16 05:39:40 2027 GMT       ← put this date into your calendar!
*   issuer: C=PL; O=Asseco Data Systems S.A.; CN=Certum DV TLS G2 R39 CA   ← who signed it
*   subjectAltName: "paloma.example" matches cert's "paloma.example"
* SSL certificate verified via OpenSSL.         ← the card is real
* using HTTP/2
> GET / HTTP/2                                  ← your question
> Host: paloma.example
> User-Agent: curl/8.18.0
> Accept: */*
< HTTP/2 200                                    ← the answer
< server: APISIX/3.16.0
```

You do not need every line. Ask only: **where does it stop?**

* It stops after `Trying`: the network.
* It stops during `TLS handshake`: the lock or the certificate.
* You see lines with `<`: the network is fine. Read the status code.

### 7.3 The stopwatch with real numbers

This command was measured with `paloma.example`:

```bash
curl -s -o /dev/null -w '%{time_namelookup} %{time_connect} %{time_appconnect} %{time_starttransfer} %{time_total}\n' https://paloma.example
```

```text
0.279102 0.338093 0.432346 0.548153 0.548305
```

| Variable | What is finished now | Since the start | This step alone | If this step is slow |
| :--- | :--- | :--- | :--- | :--- |
| `time_namelookup` | DNS | 0.28 s | 0.28 s | Slow phone book (this one is rather slow) |
| `time_connect` | TCP | 0.34 s | 0.06 s | Long distance, or a bad network |
| `time_appconnect` | TLS | 0.43 s | 0.09 s | A busy gateway |
| `time_starttransfer` | First byte | 0.55 s | 0.12 s | A slow program or a slow database |
| `time_total` | Everything | 0.55 s | almost 0 | A very large answer |

The time until the first byte has a name: **TTFB** (time to first byte).

### 🔎 Going deeper (optional, skip on first read): reference for four topics

```text
FIELD: --resolve <host>:<port>:<address>
TYPE: String (colon-separated hostname, TCP port, and target IP)
MEANING: Overrides DNS resolution inside curl for a single host:port pair without changing the URL, Host header, or TLS SNI.
EXPECTED VALUES: Any valid "<domain>:<port>:<IPv4-or-IPv6>" (e.g. "paloma.example:443:192.0.2.219").
EXAMPLE: curl -I --resolve paloma.example:443:192.0.2.219 https://paloma.example
WHY IT EXISTS: Calling https://192.0.2.219 sends no server name (SNI), and the IP as Host, causing TLS certificate mismatch and wrong virtual-host routing.
OPERATIONAL USE: Verifying a new Cilium VIP, testing behind/bypassing a WAF, or checking a staging node before changing public DNS.
OUTPUT INTERPRETATION: Shows the exact TLS certificate and HTTP route response served by that specific IP for that hostname.
TROUBLESHOOTING: If `--resolve` works (200) while `curl https://paloma.example` times out, the cluster/APISIX is healthy and the fault is in public DNS, WAF, or external routing.
RELATED FIELDS: --connect-to, -H 'Host: ...', -k
```

```text
FIELD: -w / --write-out (%{time_starttransfer} & Timing Variables)
TYPE: Format String (accepts %{variable} placeholders)
MEANING: Prints precise cumulative timestamps (in seconds) measured at each phase of the HTTP transfer after completion.
EXPECTED VALUES: %{http_code}, %{time_namelookup}, %{time_connect}, %{time_appconnect}, %{time_starttransfer}, %{time_total}.
EXAMPLE: curl -s -o /dev/null -w '%{http_code} %{time_starttransfer} %{time_total}\n' https://paloma.example
WHY IT EXISTS: Gives exact per-layer latency numbers without guessing whether DNS, TLS, network, or the backend caused slowness.
OPERATIONAL USE: Diagnosing slow API responses ("high TTFB") and verifying performance improvements after fixes.
OUTPUT INTERPRETATION: Every time_* value is cumulative from start (0.0s). Subtract the previous stage to get each layer's own duration; `time_starttransfer - time_appconnect` is backend processing time.
TROUBLESHOOTING: If `time_starttransfer` is 4.8s while `time_appconnect` is 0.11s, DNS/TCP/TLS are fast and the delay is inside APISIX, the Pod, or Postgres.
RELATED FIELDS: -o /dev/null, -s, -w @file
```

```text
FIELD: -f / --fail
TYPE: CLI Boolean Switch
MEANING: Forces curl to fail silently (no body saved/printed, exit code 22) when the server returns HTTP 400 or higher.
EXPECTED VALUES: Present or absent (default is off: curl exits 0 even on HTTP 404 or 500!).
EXAMPLE: curl -fL -o /tmp/telepresence https://github.com/.../telepresence-linux-amd64
WHY IT EXISTS: Without -f, downloading a broken URL saves an HTML 404 page into your binary file and reports exit 0 ("success") to scripts.
OPERATIONAL USE: Always combine `-fL` when downloading tools or running CI health checks.
OUTPUT INTERPRETATION: Prints `curl: (22) The requested URL returned error: 404` and leaves no corrupted file behind (or exits 22 cleanly).
TROUBLESHOOTING: If `tar` complains `not in gzip format` after downloading a `.tar.gz`, you probably omitted `-f` and downloaded an HTML 404/login page.
RELATED FIELDS: -L, -sS, --retry
```

```text
FIELD: ~/.curlrc (User Default Configuration File)
TYPE: Plain-text config file (one flag per line)
MEANING: Default flags automatically prepended to every curl command executed by your user account.
EXPECTED VALUES: Short/long flags like `-sS` or `--connect-timeout 5`. Avoid putting `-k` or proxy overrides here.
EXAMPLE: --connect-timeout 5
WHY IT EXISTS: Saves typing repetitive safety flags such as timeouts across interactive troubleshooting sessions.
OPERATIONAL USE: Keep `~/.curlrc` empty or limited to safe timeouts; remember scripts running as your user also inherit it!
OUTPUT INTERPRETATION: Flags inside `~/.curlrc` apply silently unless overridden on the command line or disabled with `-q` as the first argument.
TROUBLESHOOTING: If `curl` behaves strangely compared to a colleague's terminal (e.g. ignores cert errors or times out after 2s), check `cat ~/.curlrc` and `env | grep -i proxy`.
RELATED FIELDS: http_proxy, https_proxy, no_proxy, CURL_CA_BUNDLE
```

---

## 8. What Can You Change?

| What | Where | What to know |
| :--- | :--- | :--- |
| Your own defaults | The file `~/.curlrc`, one switch per line | It works for **every** `curl` that you run, even inside scripts. Keep it short. `connect-timeout = 5` is a good candidate. Never put `-k` there. |
| Proxy (a middleman for your traffic) | The variables `http_proxy`, `https_proxy`, `no_proxy` | `curl` obeys them silently. If an internal address works in the browser but not in `curl`, look with `env \| grep -i proxy`. |
| Trusted CA for one terminal | The variable `CURL_CA_BUNDLE` | A wrong path breaks every `https` call. |
| Trusted CA for the whole computer | The folder `/usr/local/share/ca-certificates/` and `sudo update-ca-certificates` (Ubuntu) | The clean way to trust the CA of your company. Then you do not need `-k`. |
| Report format | Your file `timing.txt` | `curl -s -o /dev/null -w @timing.txt URL` |

---

## 9. Troubleshooting

### Story 1: The shop says "service not available"

**What you see.** On the test website, `curl -s https://dev.paloma.example/sales/...` prints this:

```json
{"code":503,"message":"the shop service is not available"}
```

The text means "the shop service is not available".

**What is happening.** Look at the *form* of the answer. It is JSON in the style of the company, not the standard error page of the gateway. So the gateway works, and it reached a program of the company. This program could not reach the *next* one.

**How to find it.** Ask the next program from inside the cluster:

```bash
k exec -it <pod-name> -n mart-app -- wget -S -O- http://mart-pay-beta-provider:80/health
```

The answer is `Connection refused`. The address exists, but nobody listens. So look at the Service:

```bash
k describe svc mart-pay-beta-provider -n mart-app | grep -E 'TargetPort|Endpoints'
```

**The fix.** The Service sent visitors to port 80, but the program listened on 8080. Correct `targetPort: 8080` in the manifest in Git, and let ArgoCD apply it (Lesson 0014).

**How to avoid it.** Give the port a name in the Deployment, and use the name in the Service. Then the numbers cannot differ.

### Story 2: It works with the address, but not with the name

**What you see.**

```bash
curl -I --resolve paloma.example:443:192.0.2.219 https://paloma.example
```

```bash
curl -I -m 10 https://paloma.example
```

The first command answers `200`. The second one ends with `curl: (28)`.

**What is happening.** The gateway and the program are healthy. The problem is on the way to them.

**How to find it.** Which address does DNS give? Where does the conversation stop?

```bash
dig +short paloma.example
```

```bash
curl -v -m 10 -o /dev/null https://paloma.example
```

**The fix.** If the address is wrong, correct DNS. If the address is right and `Trying` hangs, talk to the team of the firewall or the network. Show them both results. They will thank you, because you already know what is *not* broken.

### Story 3: The downloaded file is broken

**What you see.** After a download, `tar xzf app.tgz` says `gzip: stdin: not in gzip format`.

**How to find it.** Ask what kind of file it is:

```bash
file app.tgz
```

```bash
head app.tgz
```

You see `HTML document` and the text `404 Not Found`. You saved an error page, as in Step 18.

**The fix.** Delete it, check the address, and use `curl -fL -o app.tgz URL`.

### If you see this, look there

| What you see | What it means, and where to look |
| :--- | :--- |
| `curl: (6) Could not resolve host` | DNS, or a typing mistake. Try `dig NAME`. |
| `curl: (7)` with `Connection refused` | The computer is there, but no program listens on this port. |
| `curl: (28) Operation timed out` | Firewall, network, or a program that hangs. Try `-4`. |
| `curl: (35)` | The two sides could not agree on a lock (TLS). Perhaps a proxy is between you. |
| `curl: (60) SSL certificate problem` | The certificate is expired, incomplete, or from an unknown CA (`--cacert`). |
| `curl: (22) … error: 404` | You used `-f`, and the page does not exist. |
| `curl: (52) Empty reply from server` | The program crashed, or it does not speak HTTP on this port. |
| `curl: (56) … Connection reset by peer` | Something cut the connection: a guard, or a restart. |
| `200`, but the page is almost empty | A JavaScript website. Use a browser. |

---

## 9a. AI → Human Translator

These are real commands from AI assistants. Read each one like a puzzle. Then compare it with the human version. The addresses belong to the company, so you cannot run most of them.

Three signs to know: `;` starts the next command in any case. `&&` starts it only if the last one worked. `||` starts it only if the last one failed.

### 9a.1 Checking GitLab Pipeline Status via API
**AI command (for reading, not typing):**
```bash
curl -s --max-time 25 "https://git.paloma.example/api/v4/projects/29/pipelines?per_page=40" | jq -r '.[] | "\(.iid)\t\(.id)\t\(.status)\t\(.ref)\t\(.sha[0:7])\t\(.created_at)"'
```
**What each piece does:**

1. `curl -s --max-time 25` asks GitLab for the last 40 pipelines. It waits 25 seconds at most. The answer is JSON, a text format for data.
2. `jq` is a small program that reads JSON and prints the parts that you want. Here, it takes each pipeline and prints six values in one line: numbers, status, branch, commit and time. `\t` is the space between them.

**Human version:**
```bash
curl -s "https://git.paloma.example/api/v4/projects/29/pipelines?per_page=5" | grep -o '"status":"[a-z]*"'
```
**What to look for**: The latest 5 pipeline statuses (`success`, `failed`, `running`)—or open GitLab → CI/CD → Pipelines in your browser.

### 9a.2 Checking Frontend Version & Cache Headers
**AI command (for reading, not typing):**
```bash
echo "=== paloma version.json ==="; curl -s --max-time 20 https://paloma.example/version.json; echo; echo "=== paloma app_version.js ==="; curl -s --max-time 20 https://paloma.example/app_version.js; echo; echo "=== headers ==="; curl -s -o /dev/null -D - --max-time 20 https://paloma.example/ | head -20
```
**What each piece does:**

1. `echo "=== … ==="` prints a heading. `echo` alone prints an empty line. Each `;` starts the next command.
2. The first `curl` fetches the file `version.json`, which says which version is online.
3. The second one fetches `app_version.js`, for the same reason.
4. The third one throws the page away (`-o /dev/null`) and prints only the headers (`-D -`). `head -20` keeps the first 20 lines.

**Human version (3 separate commands):**
1. Check `version.json`:
   ```bash
   curl -s https://paloma.example/version.json
   ```
2. Check `app_version.js`:
   ```bash
   curl -s https://paloma.example/app_version.js
   ```
3. Check response headers (`server:`, `last-modified:`):
   ```bash
   curl -I https://paloma.example
   ```

### 9a.3 Testing Two Download Mirrors in a Loop
**AI command (for reading, not typing):**
```bash
for u in "https://app.getambassador.io/download/tel2/linux/amd64/2.8.5/telepresence" "https://github.com/telepresenceio/telepresence/releases/download/v2.8.5/telepresence-linux-amd64"; do printf "%-95s " "${u:0:95}"; curl -sI -L -m 12 -o /dev/null -w '%{http_code}\n' "$u" || echo TIMEOUT; done
```
**What each piece does:**

1. `for` loop over 2 URLs.
2. `printf` pads URL.
3. Silent HEAD following redirects with 12s timeout printing HTTP code.

**Human version (2 separate commands):**
1. Test first URL:
   ```bash
   curl -IL -m 12 https://app.getambassador.io/download/tel2/linux/amd64/2.8.5/telepresence
   ```
2. Test GitHub release URL:
   ```bash
   curl -IL -m 12 https://github.com/telepresenceio/telepresence/releases/download/v2.8.5/telepresence-linux-amd64
   ```
**What to look for**: `-m 12` prevents hanging forever on a blocked host; `HTTP/2 200` at the bottom means reachable.

### 9a.4 Download-Extract-Move Chain (`ble.sh`)
**AI command (for reading, not typing):**
```bash
cd ~/.local/share && curl -sSL -m 180 -o ble-nightly.tar.xz https://github.com/akinomyoga/ble.sh/releases/download/nightly/ble-nightly.tar.xz && ls -lh ble-nightly.tar.xz && tar xJf ble-nightly.tar.xz && ls -d ble-nightly* && mv ble-nightly ~/.local/share/blesh-nightly
```
**What each piece does:**

1. `cd` (`&&`).
2. Download archive (`&&`).
3. Check file size (`&&`).
4. Extract `.tar.xz` (`&&`).
5. List folder (`&&`).
6. Rename folder.

**Human version (4 numbered steps so you verify each step):**
1. Enter target folder:
   ```bash
   cd ~/.local/share
   ```
2. Download safely (`-fL` prevents saving an HTML error page):
   ```bash
   curl -fLO https://github.com/akinomyoga/ble.sh/releases/download/nightly/ble-nightly.tar.xz
   ```
3. Unpack it:
   ```bash
   tar xJf ble-nightly.tar.xz
   ```
4. Move into place:
   ```bash
   mv ble-nightly blesh-nightly
   ```

### 9a.5 Checking `port-forward` Health
**AI command (for reading, not typing):**
```bash
pgrep -af "port-forward svc/nats-exporter" >/dev/null && echo "pf alive" || echo "PORT-FORWARD DEAD"
timeout 8 curl -s -o /dev/null -w "exporter: %{http_code}\n" http://127.0.0.1:7777/metrics 2>&1 || echo "exporter unreachable"
```
**What each piece does:**

1. Check `pgrep` for port-forward process (`&&`/`||`).
2. Wrap `curl` in `timeout 8` printing only status code.

**Human version:**
```bash
curl -s -m 5 http://127.0.0.1:7777/metrics | head
```
**What to look for**: If Prometheus metrics print, the tunnel works. If `Connection refused`, check the terminal running `k port-forward`.

---

## 10. Callouts

### ⚠️ Exam Alert (LPIC-2, CKA)

* `-I` uses the method `HEAD`, not `GET`. Some programs answer `405` or `404` to `HEAD`, although the page is fine. Then use `curl -i`.
* `-d` changes the method to `POST`. With `-G`, the data goes into the address instead: `?key=value`.
* `-k` switches off the *identity check*, not the encryption.
* Without `-f`, `curl` returns exit code `0` even for `404` and `500`. Without `-L`, a redirect also counts as success.

### 🧠 Retrieval Practice

1. Which time in the report shows a slow program? Which one shows a slow DNS server?
2. Why does `curl -v URL | grep expire` need `2>&1`?
3. You receive `401`. Is the server broken?

### ⚡ Common Mistake

* `curl -H 'Host: paloma.example' https://192.0.2.219`. The header does not help with the certificate. Use `--resolve`.
* Downloading a program without `-f`, and installing an error page.
* Leaving `-k` in a script. Nobody will notice when somebody listens in.
* Testing only from your laptop. Always ask also from one station deeper.

### 📋 Key Concept

**`curl` tells you which station failed.** Ask at the domain, at the gateway, at the Service and at the Pod. The place between "works" and "does not work" is where the fault lives.

### 💡 Pro Tip

Copy your format file to your home folder: `cp timing.txt ~/timing.txt`. Then a full report is always one short command away: `curl -s -o /dev/null -w @$HOME/timing.txt URL`.

### 🔬 Hands-On Exercise

If you stopped `shop.py`, start it again with `python3 shop.py`. Then write these commands without looking back.

1. Show only the headers of `/broken`.
2. Get the cake recipe.
3. Measure the total time of `/` and of `/slow`.
4. Follow the redirect of `/old` to the end, and show the *body* of the last page.
5. If you have internet access: find the day on which the certificate of a website you like expires.

**Answers**: (1) `curl -I http://localhost:8000/broken` (2) see Step 7 (3) see Step 9 (4) `curl -L http://localhost:8000/old` (5) `curl -v -o /dev/null https://example.com 2>&1 | grep expire`

---

## 11. Cheat Sheet

| Goal | Human-Way Command |
| :--- | :--- |
| Quick up/headers check | `curl -I URL` |
| Headers + body together | `curl -si URL` |
| HTTP code + total time | `curl -s -o /dev/null -w '%{http_code} %{time_total}\n' URL` |
| Full layer timing breakdown | `curl -s -o /dev/null -w @$HOME/timing.txt URL` |
| Debug DNS/TCP/TLS/headers | `curl -v -o /dev/null URL` |
| Check TLS cert expiry date | `curl -v -o /dev/null URL 2>&1 \| grep expire` |
| Follow redirect hops | `curl -IL URL` |
| Pin host to specific IP (SNI-safe) | `curl -I --resolve host:443:IP https://host` |
| Skip TLS check (test only!) | `curl -k URL` |
| Trust private CA file | `curl --cacert ca.crt URL` |
| POST JSON from file | `curl -X POST -H 'Content-Type: application/json' -d @body.json URL` |
| Send Bearer token | `curl -H 'Authorization: Bearer <token>' URL` |
| HTTP Basic Auth | `curl -u user:<password> URL` |
| Safe download (fail on 4xx/5xx) | `curl -fLO URL` or `curl -fL -o file URL` |
| Resume interrupted download | `curl -C - -LO URL` |
| Force IPv4 only | `curl -4 -I URL` |
| Abort if slower than 10s | `curl -m 10 URL` |
| Inside BusyBox Pod (no curl) | `wget -S -O- http://svc:80/health` |
| Throwaway curl Pod in cluster | `k run tmp-curl --rm -it --image=curlimages/curl -n mart-app -- sh` |

---

## 12. Exercises

### A. Knowledge check

1. Why does `curl -H 'Host: paloma.example' https://192.0.2.219` fail, while `curl --resolve paloma.example:443:192.0.2.219 https://paloma.example` works?
2. `curl -s https://example.com/missing.tgz -o file.tgz` returns exit code `0`, although the file does not exist. Why? Which switch helps?
3. What is the difference between stdout and stderr? What does it mean for `curl -v`?

### B. Predict before you run

1. You measure a website and get these five numbers, in the order DNS, TCP, TLS, first byte, total: `0.015 0.045 0.110 4.820 4.825`.
   - How long did TLS alone take?
   - How long did you wait for the program?
2. `curl -I https://dev.paloma.example/auth/v1/login` answers `405 Method Not Allowed`. The page accepts only `POST`. Is the service down? What do you try next?

### C. Read this output

```text
* Host dev.paloma.example:443 was resolved.
* IPv4: 192.0.2.219
*   Trying 192.0.2.219:443...
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
* TLSv1.3 (IN), TLS handshake, Certificate (11):
* SSL certificate problem: unable to get local issuer certificate
```

1. Did DNS and TCP work? How do you know?
2. What is wrong with the certificate?

### D. Troubleshooting

Inside a Pod, `wget -S -O- http://mart-pay-beta-provider:80/health` says `Connection refused`. But `wget -S -O- http://198.51.100.153:8080/health`, directly to the Pod, says `200 OK`.

* Hint 1: did DNS find the name?
* Hint 2: compare the two port numbers. Which command shows the ports of a Service?

### E. Challenge

Use your `shop.py`, or any website you like. No chains and no loops.

1. Which program answers? (Look at the `server` header. Some websites hide it.)
2. Print only the code, the DNS time, the time to first byte and the total time.
3. Prove with one command that `/private` works with a token, and with another one that it does not work without a token.

### F. Can you do this now?

* [ ] I can read status codes and explain 2xx, 3xx, 4xx and 5xx.
* [ ] I can find the failing station in the output of `curl -v`.
* [ ] I can calculate the time of one step.
* [ ] I can test a server with `--resolve` before DNS knows it.
* [ ] I always download with `-fL`.
* [ ] I know what to use when a container has no `curl`.

### Quiz

**Question 1.** The five times are `0.02 0.05 0.11 4.80 4.81` (DNS, TCP, TLS, first byte, total). What is slow?
* A) DNS
* B) TLS
* C) The program behind the gateway
* D) The download of a large page

**Question 2.** You have a new gateway address, `192.0.2.219`. You want to test `https://paloma.example` with the real certificate before you change DNS. Which command is right?
* A) `curl -I https://192.0.2.219`
* B) `curl -I -H 'Host: paloma.example' https://192.0.2.219`
* C) `curl -I --resolve paloma.example:443:192.0.2.219 https://paloma.example`
* D) `curl -Ik https://192.0.2.219`

**Question 3.** The Service on port 80 says `Connection refused`. The Pod itself on port 8080 says `200 OK`. What is wrong?
* A) DNS in the cluster is broken.
* B) The container has crashed.
* C) The Service sends visitors to the wrong port.
* D) A network policy blocks the Pod.

---

### Answer Key

**A1.** With `https`, `curl` takes the name for the certificate check from the URL. In the first command, that is an IP address, and the certificate does not fit. The `Host` header is sent only later, after this check. `--resolve` keeps `paloma.example` in the URL and changes only the address.

**A2.** For `curl`, every answer is a success, even "404 not found". With `-f`, codes of 400 and higher become errors, and `curl` returns `22`.

**A3.** stdout carries the result, stderr carries messages. A pipe takes only stdout. The details of `-v` go to stderr, so you need `2>&1` before `| grep`.

**B1.** TLS: `0.110 − 0.045 = 0.065` seconds. The program: `4.820 − 0.110 = 4.71` seconds.

**B2.** No. A program that answers "this method is not allowed" is alive. `-I` sent `HEAD`. Send a real `POST`: `curl -i -H 'Content-Type: application/json' -d @body.json URL`.

**C1.** Yes. `was resolved` shows that DNS worked. The TLS handshake can start only after the TCP connection is there.

**C2.** `curl` does not know the office that signed the certificate. Either the server forgot to send the middle part of the chain (the intermediate certificate), or the certificate comes from a private CA. In the second case, use `--cacert`.

**D.** DNS worked, because `Connection refused` comes from a real address. The program works too. So the Service between them is wrong. Look at it with `k describe svc mart-pay-beta-provider -n mart-app | grep -E 'TargetPort|Endpoints'`. The `TargetPort` should be 8080.

**E.**
1. `curl -I http://localhost:8000/`
2. `curl -s -o /dev/null -w '%{http_code} %{time_namelookup} %{time_starttransfer} %{time_total}\n' http://localhost:8000/`
3. `curl -i -H 'Authorization: Bearer practice' http://localhost:8000/private` gives `200`. `curl -i http://localhost:8000/private` gives `401`.

**Quiz 1: C.** TLS was ready at 0.11 seconds, and the first byte came at 4.80. In between, you waited 4.69 seconds for the program.
* *Why not A?* DNS needed only 0.02 seconds.
* *Why not B?* TLS needed `0.11 − 0.05 = 0.06` seconds.
* *Why not D?* The download needed `4.81 − 4.80 = 0.01` seconds.

**Quiz 2: C.** The name stays the same for the certificate and for the gateway. Only the address changes.
* *Why not A?* The certificate does not contain this IP address.
* *Why not B?* The header comes too late for the certificate check.
* *Why not D?* `-k` switches off the check that you wanted to test. And the gateway does not hear the right name.

**Quiz 3: C.** The program answers on 8080. The way through the Service leads to a door where nobody listens. The reason is almost always a wrong `targetPort`.
* *Why not A?* A DNS problem says `bad address` or `Could not resolve host`.
* *Why not B?* The program just answered `200 OK`.
* *Why not D?* The direct way to the Pod works, so nothing blocks it.

---

## Where to go next

**Lesson 0018** shows how to look around in a Kubernetes cluster with `kubectl`: which programs run, where they run, and why one of them does not.

## Further reading

* Everything about `curl`, written by its makers, free online: *Everything curl* (everything.curl.dev).
* Brendan Burns, Joe Beda, Kelsey Hightower, *Kubernetes: Up and Running* (2nd ed.), Chapter 7, "Service Discovery", for names, Services and endpoints inside a cluster.
