# Lesson 0012: curl — The Full Book (Daily-First)

> Part of the **human-way command series** (0011–0019). Every command in this lesson follows the human rule: **at most one pipe (`|`)**, **zero `&&` or `;` chains**, **zero loops**, and about 3 switches per command. Every real `paloma.example` output here was captured with `curl 8.18`.

---

## 1. What Is It?

`curl` (Client URL) sends one network request to a URL and prints exactly what the server sent back. Think of it as a web browser with no screen: it shows you the raw HTTP status code, response headers, TLS (Transport Layer Security) certificate details, and body—the exact clues you need when someone reports "the site is broken."

* **Category**: HTTP(S) client, network layer probe, and file downloader.
* **Problem It Solves**: When `paloma.example` fails, is the fault in DNS (Domain Name System), TCP (Transmission Control Protocol), TLS, the WAF (Web Application Firewall), APISIX (the API gateway), the Kubernetes Service, or the application Pod? Testing with `curl` from different places isolates the broken layer in minutes.
* **Where It Is Used**: Edge and TLS checks against `paloma.example`, testing API routes (`/banking/v1/...`), measuring TTFB (Time To First Byte), verifying Cilium LoadBalancer VIPs (`192.0.2.219`) with `--resolve`, and downloading releases.
* **Everyday Analogy**: Calling a shop's phone number yourself instead of trusting a customer who says "they do not answer." You hear the phone lookup, the ringing (TCP), the receptionist checking your ID (TLS/WAF), the call transfer (APISIX), and finally the employee answering (the Pod).

### ASCII Layer-by-Layer Path

```text
you ──curl──► DNS ──► TCP ──► TLS ──► WAF ──► APISIX ──► Service ──► Pod
               │       │       │       │        │          │          │
             where it stops tells you WHICH layer failed
```

### Mermaid Request Sequence View

```mermaid
sequenceDiagram
    participant Laptop as "Your Laptop (curl)"
    participant DNS as "DNS Resolver"
    participant Edge as "WAF & APISIX (192.0.2.219)"
    participant Auth as "mart-auth (forward-auth)"
    participant Pod as "mart-banking Pod (:8080)"

    Laptop->>DNS: "1. Resolve paloma.example -> 203.0.113.99 (time_namelookup)"
    Laptop->>Edge: "2. TCP connect :443 (time_connect)"
    Laptop->>Edge: "3. TLSv1.3 handshake + SNI paloma.example (time_appconnect)"
    Laptop->>Edge: "4. GET /banking/v1/x"
    Edge->>Auth: "5. Forward-auth check (no token? -> 401 JSON)"
    Edge->>Pod: "6. Proxy to Service -> Endpoint Pod"
    Pod-->>Laptop: "7. First byte (time_starttransfer) + full body (time_total)"
```

**Plain-text explanation of the diagram**: A single `curl https://paloma.example/banking/v1/x` walks through seven steps in order. First DNS turns `paloma.example` into an IP (`time_namelookup`). Next your laptop opens a TCP connection (`time_connect`) and completes the TLS handshake using SNI (Server Name Indication) (`time_appconnect`). Then APISIX receives the HTTP request, asks `mart-auth` if the token is valid (returning `401` in Persian JSON if missing), and forwards allowed requests through the Kubernetes Service to a Pod. When the first byte arrives back (`time_starttransfer`), you can measure whether the backend itself is slow.

---

## 2. Why Do We Use It?

### Before vs. After

```text
BEFORE (Browser guessing):
  "paloma.example is slow or broken" → open browser → white spinner → zero clue which layer broke.

AFTER (Human-way curl isolation):
  1. curl -I https://paloma.example                        → HTTP/2 200, server: APISIX (edge is fine)
  2. curl -s https://paloma.example/banking/v1/x           → 401 JSON (forward-auth works; token needed)
  3. k exec <pod> -n mart-app -- wget -qO- http://mart-banking/health → ok (Pod is fine)
```

### Key Benefits
1. **Reveals what browsers hide**: Shows exact HTTP status codes, `server:` headers, `last-modified` timestamps, TLS expiry dates, and per-layer timings.
2. **Lets you test layer by layer**: Hit the Pod IP directly, then the Service name, then the NodePort, then the Cilium VIP (`--resolve`), then the public domain—the first layer that fails is your bug.
3. **Safe for scripts and CI**: With `-f` (`--fail`), `curl` exits non-zero on HTTP 4xx/5xx instead of silently saving an HTML error page as a binary file.

### When Should You Avoid It?
* **JavaScript-rendered web apps (Flutter Web, SPAs)**: `curl` does not execute JavaScript—it only downloads the empty HTML shell. Use a real browser + DevTools (`Network` tab), as you did for `www.paloma.example`.
* **Load and stress testing**: Running `curl` in a loop measures laptop process startup more than server capacity. Use `hey` or `k6`.
* **Inside minimal Alpine / Distroless Pods**: Most production Pods do not include `curl`. Inside those Pods, use BusyBox `wget` (see §6.9) or spin up a temporary `curlimages/curl` Pod.

---

## 3. How Does It Work? (The Mental Model)

Every `curl` call separates **two output streams**—understanding this saves huge frustration when piping to `grep`:

1. **Standard Output (`stdout`)**: The HTTP response **body** (HTML, JSON, or downloaded file). When you use `-i` or `-I`, response headers also print to `stdout`.
2. **Standard Error (`stderr`)**: The progress bar, error messages (`curl: (28) Operation timed out`), and the entire `-v` verbose trace (`*`, `>`, `<`).

Because `-v` prints to `stderr`, `curl -v https://paloma.example | grep expire` will **not** filter the certificate expiry line unless you merge `stderr` into `stdout` with `2>&1` (shown in §10).

```text
curl -v -o /dev/null https://paloma.example
  │
  ├── stdout (Response body)  ──► /dev/null (thrown away)
  └── stderr (*, >, < trace)  ──► Your screen (or 2>&1 | grep expire)
```

---

## 4. Decision Tree

```text
What do you want to check?
│
├── Is the site up? Which server & status code? ───────────► curl -I URL          (HEAD request, headers only)
│   └── Server returns 405 Method Not Allowed on HEAD? ────► curl -si URL | head  (GET request + headers)
│
├── Just the HTTP code and total/layer speed? ─────────────► curl -s -o /dev/null -w '%{http_code} %{time_total}\n' URL
│
├── Why is it failing (DNS, TCP, TLS cert, redirects)? ────► curl -v -o /dev/null URL
│
├── Follow 301 / 302 redirects to final page? ─────────────► curl -IL URL
│
├── Test a domain against a NEW IP before changing DNS? ───► curl -I --resolve paloma.example:443:192.0.2.219 https://paloma.example
│
├── Self-signed or internal cluster CA certificate?
│   ├── Quick one-off test only (NEVER in scripts!) ───────► curl -k URL
│   └── Proper trusted cluster CA verification ────────────► curl --cacert ca.crt URL
│
├── Call an API endpoint (POST JSON, Bearer token)? ───────► curl -X POST -H 'Content-Type: application/json' -d @body.json URL
│
├── Download a binary or release safely? ──────────────────► curl -fL -o /tmp/tool URL
│
└── Inside a Pod that has no curl installed? ──────────────► wget -S -O- http://svc:80/health
```

---

## 5. Tradeoff Analysis

| Capability | `curl` | `wget` (BusyBox / GNU) | Browser DevTools | `nc -zv` |
| :--- | :--- | :--- | :--- | :--- |
| Show HTTP status & headers | **Yes** (`-I`, `-i`) | Yes (`-S`) | Yes | No |
| Deep TLS chain & SNI trace | **Best** (`-v`) | Minimal | Yes | No |
| Per-layer timing (`-w`) | **Best** (DNS/TCP/TLS/TTFB) | No | Yes (Waterfall) | No |
| Executes JavaScript SPAs | No | No | **Yes** | No |
| Pre-installed in BusyBox Pods | Usually **No** | **Yes** | No | **Yes** |
| Quick raw TCP port check | Works, noisy | Works | No | **Best** (`nc -zvw3`) |
| Recursive website download | No | **Yes** (`-r`) | No | No |

---

## 6. Command Deep Dive (Ordered by Daily Use)

### 6.0 Complete Flag Reference Table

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

---

### 6.1 Daily #1 — Is the Site Up? (`-I`)

```bash
curl -I https://paloma.example
```
**What you should see (real output)**:
```text
HTTP/2 200
content-type: text/html; charset=utf-8
content-length: 7612
last-modified: Wed, 30 Sep 2026 10:59:18 GMT
etag: "6abceb86-1dbc"
server: APISIX/3.16.0
access-control-allow-origin: *
```
**How to read every key line**:
* `HTTP/2 200`: DNS, TCP, TLS, WAF, and APISIX all succeeded.
* `server: APISIX/3.16.0`: Confirms traffic arrived at APISIX (not a cached error page from an upstream ISP).
* `last-modified`: Shows when the frontend build was published—useful when verifying whether a new frontend tag went live.

Now test plain HTTP:
```bash
curl -I http://paloma.example
```
```text
HTTP/1.1 403 Forbidden
Connection: close
X-Frame-Options: SAMEORIGIN
```
Plain HTTP is blocked at the WAF/edge with `403` rather than redirected—that is an intentional security policy, not an outage.

---

### 6.2 Daily #2 — Status Code and Layer Timing (`-w`)

1. Print just the HTTP status code and total seconds:
   ```bash
   curl -s -o /dev/null -w '%{http_code} %{time_total}\n' https://paloma.example
   ```
   **What you should see**:
   ```text
   200 0.548305
   ```
   `-o /dev/null` discards the HTML body; `-w` formats the transfer summary at the end.

2. Print the 5-stage layer breakdown to pinpoint *where* slowness lives:
   ```bash
   curl -s -o /dev/null -w '%{time_namelookup} %{time_connect} %{time_appconnect} %{time_starttransfer} %{time_total}\n' https://paloma.example
   ```
   **What you should see (real output)**:
   ```text
   0.279102 0.338093 0.432346 0.548153 0.548305
   ```
   *(All timestamps are cumulative from `0.000` when `curl` started!)*

| Variable | Stage Finished | Real Value | Step Duration | What High Numbers Mean |
| :--- | :--- | :--- | :--- | :--- |
| `time_namelookup` | DNS resolved | `0.28 s` | `0.28 s` | Slow DNS server (`0.28 s` is quite high!) |
| `time_connect` | TCP handshake | `0.34 s` | `+0.06 s` | Network latency, packet loss, or distant host |
| `time_appconnect` | TLS handshake | `0.43 s` | `+0.09 s` | Heavy TLS negotiation or gateway CPU load |
| `time_starttransfer` | First response byte (TTFB) | `0.55 s` | `+0.12 s` | **Backend slowness** (APISIX → Pod → Postgres) |
| `time_total` | Full body downloaded | `0.55 s` | `~0.00 s` | Large response payload or slow download bandwidth |

---

### 6.3 Daily #3 — Calling an API Route and Reading Status + Body

1. Call a protected route without a token:
   ```bash
   curl -s https://paloma.example/banking/v1/x
   ```
   **What you should see**:
   ```json
   {"success":false,"code":401,"message":"you are not logged in","error":"you are not logged in"}
   ```
   Receiving `401` JSON in Persian proves APISIX routed `/banking/*` to `mart-forward-auth`, which called `mart-auth /auth/check` and properly rejected an unauthenticated call. The route is healthy!

2. Include a Bearer token, or show headers + body together (`-i`):
   ```bash
   curl -s https://paloma.example/banking/v1/x -H 'Authorization: Bearer <token>'
   ```
   ```bash
   curl -si https://paloma.example/banking/v1/x
   ```

---

### 6.4 Daily #4 — Full Layer Trace (`-v`)

```bash
curl -v -o /dev/null https://paloma.example
```
See §7.1 for the complete line-by-line guide. The first 15 lines answer: which IP answered? IPv4 or IPv6? TLS 1.3? Which wildcard cert? Which CA issuer? When does it expire?

---

### 6.5 Weekly — Bypass DNS & Test Directly Against VIP or NodePort

1. Send `https://paloma.example` directly to Cilium VIP `192.0.2.219` while keeping real SNI and `Host: paloma.example`:
   ```bash
   curl -I --resolve paloma.example:443:192.0.2.219 https://paloma.example
   ```
   **Why this works**: `--resolve` tells `curl`'s internal DNS cache "for `paloma.example:443`, connect to `192.0.2.219`", so TLS certificate validation and APISIX host matching behave identically to production traffic.

2. Test plain HTTP directly through an APISIX NodePort (2 separate steps):
   1. Find the NodePort number in the `PORT(S)` column (`80:3xxxx/TCP`):
      ```bash
      k get svc apisix-gateway -n apisix
      ```
   2. Send HTTP with a `Host:` header directly to node `.215`:
      ```bash
      curl -I -H 'Host: paloma.example' http://192.0.2.215:<nodeport>
      ```
   *(Remember: `Host:` only works for plain HTTP routing; for HTTPS, you must use `--resolve` so TLS SNI matches too.)*

---

### 6.6 Weekly — Redirect Chains, Internal CAs, and IPv4 Only

```bash
curl -IL http://paloma.example/account/settlement_request_list/   # Print headers for every 301/302 redirect hop
curl -k https://192.0.2.215:6443/version                      # Test only: prove TLS cert trust is the blocker
curl --cacert ca.crt https://consul-server.consul.svc.cluster.local:8501/v1/status/leader  # Verify with internal CA
curl -4 -I https://registry.k8s.io/v2/                           # Force IPv4 when broken IPv6 hangs connections
```

---

### 6.7 Weekly — Sending `POST`, `PUT`, and `DELETE` Requests

1. Send a short JSON `POST`:
   ```bash
   curl -X POST https://dev.paloma.example/auth/v1/login -H 'Content-Type: application/json' -d '{"mobile":"09120000000"}'
   ```
   *(Note: `-d` already implies `POST`, so `-X POST` is optional, but writing it makes the command obvious to read.)*

2. Send a larger JSON payload cleanly from a file (`body.json`):
   ```bash
   curl -X POST https://dev.paloma.example/banking/v1/test -H 'Content-Type: application/json' -d @body.json
   ```

3. Call authenticated Nexus endpoints:
   ```bash
   curl -u admin:<password> https://cache.ubuntu.paloma.example/service/rest/v1/repositories
   curl -X DELETE -u admin:<password> https://nexus.example/service/rest/v1/components/<id>
   ```

---

### 6.8 Monthly — Safe File Downloads

1. Download a release binary safely (`-f` fails on 404 HTML, `-L` follows GitHub redirects, `-o` chooses destination):
   ```bash
   curl -fL -o /tmp/tp228 https://github.com/telepresenceio/telepresence/releases/download/v2.28.0/telepresence-linux-amd64
   ```
2. Keep remote filename (`-O`) or resume a dropped big download (`-C -`):
   ```bash
   curl -fLO https://github.com/akinomyoga/ble.sh/releases/download/nightly/ble-nightly.tar.xz
   curl -C - -LO https://storage.flutter-io.cn/flutter_linux_3.38.9-stable.tar.xz
   ```

---

### 6.9 Inside a Pod — `wget` and Cluster-Layer Isolation

Most `mart-*` images are Alpine or Distroless and have **no `curl`**, so use BusyBox `wget`:
```bash
k exec -it mart-pay-connector-5ddffb9cd9-sz7xh -n mart-app -- wget -S -O- http://mart-pay-beta-provider:80/health
```
* `-S` prints HTTP response headers; `-O-` writes the body to `stdout`. (Use `wget -qO- URL` for quiet body-only output.)

When you need real `curl` inside the `mart-app` namespace:
1. Launch a throwaway `curl` Pod:
   ```bash
   k run tmp-curl --rm -it --image=curlimages/curl -n mart-app -- sh
   ```
2. Test layer by layer inside that shell (short Service name → full cluster DNS → direct Pod IP):
   ```bash
   curl -s http://mart-banking/health
   curl -s http://mart-banking.mart-app.svc.cluster.local/health
   curl -s http://198.51.100.153:8080/health
   ```
   **What you should see**: The first layer that fails isolates whether the bug is CoreDNS (`svc` vs `svc.cluster.local`), Kubernetes Service/Endpoints (`svc` vs Pod IP), or the Pod itself.

---

### 6.10 Rare but Essential Flags

```bash
curl -s -D - -o /dev/null https://paloma.example        # Print headers to stdout, discard body
curl -sI --compressed https://paloma.example            # Request & inspect gzip/br encoding
curl -A 'Mozilla/5.0' -I https://site              # Check if WAF blocks default curl User-Agent
curl -x http://127.0.0.1:8080 -I https://site      # Route through a local HTTP proxy
curl --noproxy '*' -I http://10.0.0.5              # Bypass http_proxy env var for internal calls
curl -T backup.tar.gz -u admin:<password> https://nexus/repository/raw/backup.tar.gz
curl -F 'file=@doc.pdf' https://dev.paloma.example/documents/v1/upload
curl --http1.1 -I https://paloma.example                # Rule out HTTP/2 issues behind APISIX
```

---

## 7. Output Line-by-Line & Reference Blocks

### 7.1 Reading `curl -v -o /dev/null https://paloma.example` (Real Trace)

```text
* Host paloma.example:443 was resolved.
* IPv6: (none)                                  ← No AAAA DNS record → no broken IPv6 surprise
* IPv4: 203.0.113.99                            ← DNS answer. Wrong IP here = DNS issue
*   Trying 203.0.113.99:443...                  ← TCP connect. Hangs here = firewall / dead host / VIP down
* ALPN: curl offers h2,http/1.1                 ← Client offers HTTP/2 or HTTP/1.1
* TLSv1.3 (OUT), TLS handshake, Client hello (1): ← TCP succeeded; TLS starts (SNI = paloma.example sent here)
* SSL Trust Anchors:
*   CAfile: /etc/ssl/certs/ca-certificates.crt  ← System trusted Certificate Authorities
* TLSv1.3 (IN), TLS handshake, Server hello (2):
* TLSv1.3 (IN), TLS handshake, Certificate (11): ← Server sends its certificate chain
* TLSv1.3 (IN), TLS handshake, CERT verify (15):
* TLSv1.3 (IN), TLS handshake, Finished (20):
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / x25519 / RSASSA-PSS
* ALPN: server accepted h2                      ← HTTP/2 negotiated
* Server certificate:
*   subject: CN=*.paloma.example                     ← Wildcard certificate installed on gateway
*   start date: Sep 29 05:39:41 2026 GMT
*   expire date: Apr 16 05:39:40 2027 GMT       ← Put renewal date in calendar!
*   issuer: C=PL; O=Asseco Data Systems S.A.; CN=Certum DV TLS G2 R39 CA
*   Certificate level 0 … level 1 … level 2     ← 3 certs (leaf + intermediate + root) = complete chain
*   subjectAltName: "paloma.example" matches cert's "paloma.example"
* SSL certificate verified via OpenSSL.         ← Certificate trust passed
* Established connection to paloma.example (203.0.113.99 port 443) from 192.168.1.20 port 38982
* using HTTP/2
> GET / HTTP/2                                  ← ">" = Request lines YOU sent
> Host: paloma.example
> User-Agent: curl/8.18.0
> Accept: */*
< HTTP/2 200                                    ← "<" = Response headers SERVER returned
< server: APISIX/3.16.0
```

**Symbol legend**: `*` = `curl` diagnostic notes · `>` = request sent · `<` = response headers received · `{ }` = raw TLS byte counts (ignore).

### 7.2 Field-Level Reference Blocks (`curl` Options & Config)

```text
FIELD: --resolve <host>:<port>:<address>
TYPE: String (colon-separated hostname, TCP port, and target IP)
MEANING: Overrides DNS resolution inside curl for a single host:port pair without changing the URL, Host header, or TLS SNI.
EXPECTED VALUES: Any valid "<domain>:<port>:<IPv4-or-IPv6>" (e.g. "paloma.example:443:192.0.2.219").
EXAMPLE: curl -I --resolve paloma.example:443:192.0.2.219 https://paloma.example
WHY IT EXISTS: Simply curling https://192.0.2.219 sends the IP as SNI and Host, causing TLS certificate mismatch and wrong virtual-host routing.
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

## 8. What Can You Change? (Customization)

| Knob | Where You Set It | Effect & Blast Radius |
| :--- | :--- | :--- |
| `~/.curlrc` | Home directory file (one switch per line) | Applies to **every** `curl` you run, including local scripts. Keep it minimal or empty. |
| `http_proxy` / `https_proxy` / `no_proxy` | Shell environment | `curl` obeys them silently. If internal IPs work in browser but fail in `curl`, check `env \| grep -i proxy` or use `--noproxy '*'`. |
| `CURL_CA_BUNDLE` | Shell environment variable | Overrides trusted CA file. A wrong path breaks all HTTPS calls. |
| `/etc/ssl/certs` + `update-ca-certificates` | System CA store | Permanently trusts your internal CA (Consul/harbor) so you never need `-k`. |
| `-w @timing.txt` | Local format file | Reusable timing template (`curl -s -o /dev/null -w @~/timing.txt URL`) without long one-liners. |

---

## 9. Troubleshooting Common Problems

### Scenario 1: HTTP `503` `the shop service is not available` on `dev.paloma.example`
1. **Symptom**: `curl -s https://dev.paloma.example/sales/...` prints `{"code":503,"message":"the shop service is not available"}`.
2. **Gather**: Notice the body is **JSON in Persian** with `"success":false`—not APISIX's generic HTML 503 page. That proves APISIX reached `mart-sales`, and `mart-sales` failed calling an upstream microservice.
3. **Hypothesis**: `mart-sales` cannot reach `mart-pay-beta-provider` inside the cluster.
4. **Test**: Run a check from inside a Pod:
   ```bash
   k exec -it mart-pay-connector-5ddffb9cd9-sz7xh -n mart-app -- wget -S -O- http://mart-pay-beta-provider:80/health
   ```
   Output: `Connection refused`!
5. **Fix**: Check Service port mapping (`k describe svc mart-pay-beta-provider -n mart-app | grep -E 'TargetPort|Endpoints'`). Here `targetPort` was `80` while the Pod listened on `8080`. Fix `targetPort: 8080` in `~/manifests`.

### Scenario 2: Works by IP (`--resolve`), Times Out by Public Domain
1. **Gather**:
   - Step 1: `curl -I --resolve paloma.example:443:192.0.2.219 https://paloma.example` → returns `HTTP/2 200`.
   - Step 2: `curl -I https://paloma.example` → hangs and times out (`curl: (28)`).
2. **Hypothesis**: Cilium VIP and APISIX inside the cluster are completely healthy; the failure is outside (public DNS, WAF, or ISP routing).
3. **Test & Fix**: Run `dig paloma.example` and `curl -v -o /dev/null https://paloma.example` to see which public IP resolved and whether TCP `:443` timed out at the WAF.

### Scenario 3: Downloaded `.tar.gz` Archive Fails with `tar: not in gzip format`
1. **Symptom**: You ran `curl -o app.tgz https://example.com/release.tgz`, then `tar xzf app.tgz` errors out.
2. **Gather**: Run `file app.tgz` → says `HTML document, ASCII text`. Run `head app.tgz` → shows a `404 Not Found` or `302 Found` page.
3. **Fix**: Always download releases with `-fL`: `curl -fL -o app.tgz URL` (`-f` aborts on 4xx/5xx, `-L` follows redirects).

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) |
| :--- | :--- |
| `curl: (6) Could not resolve host` | DNS: `dig <domain>`, `/etc/resolv.conf`, or CoreDNS inside cluster |
| `curl: (7) Failed to connect ... Connection refused` | Host reachable, nothing listening on port (`ss -tlnp`, wrong `targetPort`) |
| `curl: (28) Operation timed out` | Firewall, routing, Cilium L2 VIP not announced, or broken IPv6 (try `-4`) |
| `curl: (35) SSL connect error` | TLS version mismatch, missing SNI, or proxy interception |
| `curl: (60) SSL certificate problem` | Incomplete intermediate cert chain, expired cert, or internal CA needing `--cacert` |
| `curl: (22) The requested URL returned error: 404` | You used `-f` and the URL path/rewrite is wrong |
| `curl: (52) Empty reply from server` | App crashed mid-request, or you sent plain HTTP to a gRPC port (`50051`) |
| `curl: (56) Recv failure: Connection reset by peer` | WAF/IPS dropped the packet, or Pod killed during response |
| HTTP `200` with almost empty HTML | JavaScript SPA/Flutter app — `curl` cannot render JS; inspect `/version.json` & browser DevTools |

---

## 9a. AI → Human Translator

Real commands from session logs. Learn to **read** the AI command, then type the **Human** commands.

### 9a.1 Checking GitLab Pipeline Status via API
**AI command (for reading, not typing):**
```bash
curl -s --max-time 25 "https://git.paloma.example/api/v4/projects/29/pipelines?per_page=40" | jq -r '.[] | "\(.iid)\t\(.id)\t\(.status)\t\(.ref)\t\(.sha[0:7])\t\(.created_at)"'
```
**Piece-by-piece breakdown**: ① GET 40 pipeline objects as JSON with 25s timeout. ② Pipe to `jq -r` to loop through array and format 6 tab-separated fields.
**Human version:**
```bash
curl -s "https://git.paloma.example/api/v4/projects/29/pipelines?per_page=5" | grep -o '"status":"[a-z]*"'
```
**What to look for**: The latest 5 pipeline statuses (`success`, `failed`, `running`)—or simply open GitLab → CI/CD → Pipelines in your browser.

### 9a.2 Checking Frontend Version & Cache Headers
**AI command (for reading, not typing):**
```bash
echo "=== paloma version.json ==="; curl -s --max-time 20 https://paloma.example/version.json; echo; echo "=== paloma app_version.js ==="; curl -s --max-time 20 https://paloma.example/app_version.js; echo; echo "=== headers ==="; curl -s -o /dev/null -D - --max-time 20 https://paloma.example/ | head -20
```
**Piece-by-piece breakdown**: ① Print section titles (`;`). ② Fetch `/version.json`. ③ Fetch `/app_version.js`. ④ Fetch response headers with `-D -` and slice first 20 lines.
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
**Piece-by-piece breakdown**: ① `for` loop over 2 URLs. ② `printf` pads URL. ③ Silent HEAD following redirects with 12s timeout printing HTTP code.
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
**Piece-by-piece breakdown**: ① `cd` (`&&`). ② Download archive (`&&`). ③ Check file size (`&&`). ④ Extract `.tar.xz` (`&&`). ⑤ List folder (`&&`). ⑥ Rename folder.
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
**Piece-by-piece breakdown**: ① Check `pgrep` for port-forward process (`&&`/`||`). ② Wrap `curl` in `timeout 8` printing only status code.
**Human version:**
```bash
curl -s -m 5 http://127.0.0.1:7777/metrics | head
```
**What to look for**: If Prometheus metrics print, the tunnel works. If `Connection refused`, check the terminal running `k port-forward`.

---

## 10. Key Callouts & Exam Alerts

### ⚠️ Exam Alert (LPIC-2 Web / CKA)
* `-I` sends an HTTP **HEAD** request, not GET. Some APIs return `405 Method Not Allowed` or `404` for HEAD while returning `200` for GET—test those with `curl -si URL | head`.
* Passing `-d` automatically changes the HTTP method to `POST`. Adding `-G` with `-d` sends the data as a `GET` query string (`?key=val`).
* `-k` (`--insecure`) disables **certificate verification**, not TLS encryption. Traffic is still encrypted, but anyone on the network could spoof the server (MITM).
* Without `-L`, a `301 Redirect` returns exit code `0`. Without `-f`, even an HTTP `500` error returns exit code `0`.

### 🧠 Retrieval Practice
1. Which `-w` timing variable reveals slow backend processing, and which reveals slow DNS resolution?
2. You want to test a new Cilium VIP (`192.0.2.219`) with the real `*.paloma.example` TLS certificate before changing public DNS. Which switch do you use, and why not `-H 'Host: paloma.example'`?
3. Why does `curl -v https://paloma.example | grep expire` print nothing unless you add `2>&1`?

### ⚡ Common Mistake
* Running `curl -H 'Host: paloma.example' https://192.0.2.219` and expecting HTTPS to validate—TLS SNI is still sent as the IP address, failing verification. Always use `--resolve`.
* Downloading binaries without `-f` and accidentally saving a `404 Not Found` HTML page into `/usr/local/bin/kubectl`.
* Leaving `-k` inside CI scripts or cron jobs—silently disables certificate security forever.
* Testing only from your laptop; always compare with **one layer deeper** inside the cluster (`Pod IP` → `Service` → `VIP` → `Domain`).

### 📋 Key Concept
* **curl proves which layer failed.** Read where the `-v` trace stops, then test the same endpoint at Pod IP, Service, NodePort, VIP, and public domain. The first layer that breaks is where you investigate.

### 💡 Pro Tip
* Save a reusable format file `~/timing.txt` once:
  ```text
  dns=%{time_namelookup} tcp=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total} code=%{http_code}\n
  ```
  Then run `curl -s -o /dev/null -w @~/timing.txt https://paloma.example`—short to type, complete breakdown.

### 🔬 Hands-On Exercise
Run these 6 numbered steps against `paloma.example` and `mart-app`:
1. Inspect edge headers:
   ```bash
   curl -I https://paloma.example
   ```
   **What you should see**: `HTTP/2 200` and `server: APISIX/3.16.0`.
2. Measure status code and total response time:
   ```bash
   curl -s -o /dev/null -w '%{http_code} %{time_total}\n' https://paloma.example
   ```
   **What you should see**: `200` followed by seconds (e.g., `0.548305`).
3. Verify APISIX forward-auth rejects an unauthenticated request:
   ```bash
   curl -s https://paloma.example/banking/v1/x
   ```
   **What you should see**: JSON with `"code":401` in Persian.
4. Read the TLS certificate expiration date (`2>&1` merges `stderr` trace so `| grep` sees it):
   ```bash
   curl -v -o /dev/null https://paloma.example 2>&1 | grep expire
   ```
   **What you should see**: `*   expire date: Apr 16 05:39:40 2027 GMT`.
5. Test directly against the Cilium VIP bypassing public DNS:
   ```bash
   curl -I --resolve paloma.example:443:192.0.2.219 https://paloma.example
   ```
   **What you should see**: `HTTP/2 200` (if run from inside a host/VPN able to reach `192.0.2.219`).
6. Test `mart-banking` health directly inside the cluster:
   ```bash
   k run tmp-curl --rm -it --image=curlimages/curl -n mart-app -- curl -s http://mart-banking/health
   ```
   **What you should see**: Healthy JSON/200 response, then the temporary Pod deletes itself (`--rm`).

---

## 11. Cheat Sheet

| Goal | Human-Way Command |
| :--- | :--- |
| Quick up/headers check | `curl -I URL` |
| Headers + body together | `curl -si URL` |
| HTTP code + total time | `curl -s -o /dev/null -w '%{http_code} %{time_total}\n' URL` |
| Full layer timing breakdown | `curl -s -o /dev/null -w @~/timing.txt URL` |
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

## 12. Exercises, Assessment & Progress

### A. Knowledge Check
1. Explain **why** `curl -H 'Host: paloma.example' https://192.0.2.219` fails TLS validation while `curl --resolve paloma.example:443:192.0.2.219 https://paloma.example` succeeds.
2. Why does `curl -s https://example.com/missing.tgz -o file.tgz` exit with code `0` even on a `404 Not Found`, and what flag prevents this?
3. What is the difference between `curl`'s `stdout` and `stderr`, and how does that affect `curl -v`?

### B. Command Practice (Predict Before Running!)
Predict the outcome **before** looking at the Answer Key:
1. You run `curl -s -o /dev/null -w '%{time_namelookup} %{time_connect} %{time_appconnect} %{time_starttransfer} %{time_total}\n' https://paloma.example` and get:
   `0.015 0.045 0.110 4.820 4.825`
   - How many seconds did the **TLS handshake alone** take?
   - How many seconds did the **backend** take to generate the first byte?
2. You run `curl -I https://dev.paloma.example/auth/v1/login` on a login endpoint that only allows `POST`, and get `405 Method Not Allowed`. Does that mean the service is down? What should you run next?

### C. Output Reading
Read this partial `curl -v` output:
```text
* Host dev.paloma.example:443 was resolved.
* IPv4: 192.0.2.219
*   Trying 192.0.2.219:443...
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
* TLSv1.3 (IN), TLS handshake, Certificate (11):
* SSL certificate problem: unable to get local issuer certificate
```
1. Did DNS and TCP succeed? How do you know?
2. What exact TLS problem occurred on the server's certificate?

### D. Troubleshooting Scenario
**Symptom**: From inside the `mart-pay-connector` Pod, `wget -S -O- http://mart-pay-beta-provider:80/health` fails with `Connection refused`, whereas `wget -S -O- http://198.51.100.153:8080/health` (directly to the Pod IP) returns `HTTP/1.1 200 OK`.
* **Hint 1**: Compare DNS failure vs `Connection refused`—did `mart-pay-beta-provider` resolve to a ClusterIP?
* **Hint 2**: Look at the two port numbers (`80` vs `8080`). Which Kubernetes command shows you the Service's `Port`, `TargetPort`, and `Endpoints`?

### E. Practical Challenge
Perform a 3-step layer-isolation check on `https://paloma.example` using human-way commands (no chains, no loops):
1. Check public headers and identify the gateway `server:` header.
2. Print only `http_code`, `time_namelookup`, `time_starttransfer`, and `time_total`.
3. Extract the certificate expiration date from `-v`.

### F. Competency Checklist
Before moving to Lesson 0013, confirm you can:
- [ ] Read a `curl -v` trace and identify the exact layer (DNS, TCP, TLS, WAF, APISIX, App) where a failure occurred.
- [ ] Explain every timing variable in `-w` and compute step durations by subtracting cumulative numbers.
- [ ] Use `--resolve` to test HTTPS virtual hosts directly against a VIP before changing DNS.
- [ ] Always include `-fL` when downloading files with `curl`.
- [ ] Use `wget -S -O-` inside minimal BusyBox Pods and `tmp-curl` when full `curl` is needed.

---

### Multiple-Choice Assessment

#### Question 1
`curl -s -o /dev/null -w '%{time_namelookup} %{time_connect} %{time_appconnect} %{time_starttransfer} %{time_total}\n' https://paloma.example` outputs `0.02 0.05 0.11 4.80 4.81`. Where is the bottleneck?
* A) DNS resolution
* B) TLS handshake
* C) Backend processing (APISIX → Pod → Postgres) taking ~4.69s before the first byte
* D) Downloading a huge HTML body

#### Question 2
You moved APISIX to Cilium VIP `192.0.2.219` and want to test `https://paloma.example` with the real certificate before changing public DNS. Which command tests it accurately?
* A) `curl -I https://192.0.2.219`
* B) `curl -I -H 'Host: paloma.example' https://192.0.2.219`
* C) `curl -I --resolve paloma.example:443:192.0.2.219 https://paloma.example`
* D) `curl -Ik https://192.0.2.219`

#### Question 3
Inside `mart-pay-connector`, `wget -S -O- http://mart-pay-beta-provider:80/health` gives `Connection refused`, while `wget -S -O- http://198.51.100.153:8080/health` returns `200 OK`. What is wrong?
* A) CoreDNS is broken
* B) The `mart-pay-beta-provider` container is crashed
* C) The Service's `targetPort` does not match the container port `8080` (or its selector matches wrong/no Pods)
* D) A NetworkPolicy is blocking the Pod IP

---

## Answer Key

### Section A — Knowledge Check
1. `-H 'Host: ...'` only changes the HTTP header sent *after* TLS finishes. During the TLS handshake, `curl` sends the hostname from the URL (`192.0.2.219`) in SNI and checks the certificate against that IP, failing verification. `--resolve` overrides DNS while keeping `paloma.example` in the URL for both SNI and `Host:`.
2. By default `curl` treats any valid HTTP response (including 404 or 500) as a successful transfer (exit `0`). Adding `-f` (`--fail`) makes `curl` exit `22` on HTTP `>= 400` instead of writing the HTML error body to disk.
3. Response body goes to `stdout`, whereas progress bars, errors, and `-v` diagnostic lines (`*`, `>`, `<`) go to `stderr`. Because `|` only pipes `stdout`, `curl -v ... | grep` needs `2>&1` to include `stderr`.

### Section B — Command Practice
1. - TLS handshake alone: `0.110 - 0.045 = 0.065s` (65 ms).
   - Backend TTFB: `4.820 - 0.110 = 4.710s` (4.71 seconds!).
2. No, the service is up! `-I` sends `HEAD`, and a `POST`-only endpoint often rejects `HEAD` with `405`. Run `curl -si -X POST ...` with JSON (`-H 'Content-Type: application/json' -d '{...}'`) to test the real endpoint.

### Section C — Output Reading
1. Yes—`IPv4: 192.0.2.219` proves DNS resolved, and `TLS handshake, Client hello` / `Certificate (11)` prove TCP `:443` connected and TLS started.
2. `unable to get local issuer certificate` means either the server did not send its **intermediate CA certificate** in the fullchain file, or it uses an internal CA your laptop does not trust (`--cacert`).

### Section D — Troubleshooting Scenario
* **Hypothesis**: DNS worked (`Connection refused` came from an IP, not `bad address`), and the Pod itself answers on `8080`. Therefore the Kubernetes Service mapping (`targetPort` or `Endpoints`) is misconfigured.
* **Next command**: `k describe svc mart-pay-beta-provider -n mart-app | grep -E 'TargetPort|Endpoints'`.

### Section E — Practical Challenge
1. `curl -I https://paloma.example` (look for `server: APISIX/3.16.0`).
2. `curl -s -o /dev/null -w '%{http_code} %{time_namelookup} %{time_starttransfer} %{time_total}\n' https://paloma.example`
3. `curl -v -o /dev/null https://paloma.example 2>&1 | grep expire`

### Multiple-Choice Assessment Answers
* **Question 1 — Correct: C**
  * **Why C is right**: `time_appconnect` (TLS finished) was `0.11s` and `time_starttransfer` (first byte) was `4.80s`—a `4.69s` wait on the backend after the TLS connection was ready.
  * **Why A is wrong**: DNS took only `0.02s`.
  * **Why B is wrong**: TLS took `0.11 - 0.05 = 0.06s`, very fast.
  * **Why D is wrong**: Body transfer was `4.81 - 4.80 = 0.01s`, nearly instant.
* **Question 2 — Correct: C**
  * **Why C is right**: `--resolve` routes the connection to `192.0.2.219` while keeping `paloma.example` for SNI, certificate verification, and APISIX host routing.
  * **Why A is wrong**: Connecting to `https://192.0.2.219` fails cert matching and hits no APISIX virtual host.
  * **Why B is wrong**: `-H 'Host: paloma.example'` fixes the HTTP header after TLS, not SNI during TLS—so certificate verification still fails.
  * **Why D is wrong**: `-k` disables certificate verification (defeating the test) and still misses the SNI/Host route.
* **Question 3 — Correct: C**
  * **Why C is right**: Direct Pod IP `198.51.100.153:8080` returned `200`, proving the app is healthy and reachable, while the Service on port `80` gave `Connection refused`—classic `targetPort: 80` vs container `8080` mismatch.
  * **Why A is wrong**: A DNS failure reports `bad address` or `Could not resolve host`, never `Connection refused`.
  * **Why B is wrong**: The Pod IP directly returned `200 OK`, so the app is running.
  * **Why D is wrong**: Reaching the Pod IP succeeded, proving NetworkPolicy allowed the traffic.
