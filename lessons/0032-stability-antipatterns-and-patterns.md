# Lesson 0032: Stability Antipatterns and Patterns

> Part 1 of 4 about running systems for real people (0032–0035). You will build a tiny shop, let one small service become slow, and watch the whole shop freeze. Then you will repair it, one protection at a time.

## Before you start

**After this lesson you will be able to:**

- Explain why *slow* is often worse than *dead*.
- Recognise the usual ways in which one failure pulls down everything.
- Set a useful timeout, and explain the number.
- Write a retry that helps, and recognise one that destroys.
- Explain a circuit breaker with its three states.
- Explain bulkheads, load shedding and back pressure with pictures from daily life.
- Find the missing `LIMIT` that takes down a service.

**Read these lessons first:**

- Lesson 0003: Docker Compose.
- Lesson 0007: probes and restarts.
- Lesson 0012: requests, limits and autoscaling.
- Lesson 0030: a timeout means "I do not know", and idempotency keys.

**A plan for several sittings**

| Sitting | Read | Then do |
| :--- | :--- | :--- |
| First | Sections 1, 2 and 3.1 | 6.1 to 6.3: freeze the shop |
| Second | 3.2 to 3.6 | 6.4 to 6.7: protect the shop |
| Third | 3.7, 3.8, and Sections 4 to 9 | The exercises, then 6.8 |

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| Stability | The system keeps doing its most important work, even when parts are broken |
| Antipattern | A common solution or habit that causes trouble |
| Dependency | Another system that you need to do your work |
| Cascading failure | One failure causes the next, like falling dominoes |
| Worker | One "pair of hands" in a program. Each works on one request at a time |
| Pool | A limited number of prepared things, such as workers or database connections |
| Timeout | "I will wait this long, and then I stop" |
| Retry | Trying again after a failure |
| Backoff | A pause that grows with every try |
| Jitter | A bit of randomness in the pause |
| Circuit breaker | A switch that stops calls to a broken dependency |
| Bulkhead | A wall that keeps a problem in one compartment |
| Load shedding | Refusing some work, so that the rest succeeds |
| Back pressure | Telling the sender: "Slower, please" |
| Fallback | The second-best answer |

---

## 1. What Is It?

### The problem in daily life

A small bakery has four people at the counter. One customer wants a special cake. The seller phones the cake supplier. Nobody answers. The seller waits, with the phone at the ear.

The next customer also wants the special cake. A second seller phones, and waits. Then a third, and a fourth.

Now all four sellers stand there with a phone. The queue goes out to the street. Most people only want bread. There is plenty of bread. But **nobody can sell it**.

The supplier did not break the bakery. The *waiting* broke it.

### In computers

A web service has a limited number of workers. Each worker handles one request. If the worker waits for a slow dependency, it cannot do anything else. When all workers wait, the service looks dead. The CPU does nothing. The memory is fine. All charts look healthy, except one: nobody gets an answer.

### Three words

- **Fault**: something small is wrong. The supplier does not answer.
- **Error**: it becomes visible. One cake cannot be ordered.
- **Failure**: the system does not do its job. The bakery sells nothing.

You cannot prevent all faults. Cables break, disks fill up, people make mistakes. **Stability means: stop a fault before it becomes a failure.**

---

## 2. Why Do We Use It?

### The arithmetic of waiting

There is a formula from the theory of queues. It is called **Little's law**, and it is surprisingly friendly:

```text
busy workers  =  requests per second  ×  seconds per request
```

An example with 100 requests per second:

| Time per request | Busy workers |
| :--- | :--- |
| 0.05 seconds | 5 |
| 0.5 seconds | 50 |
| 5 seconds | 500 |

The number of customers did not change at all. Only one dependency became slower. Suddenly you need one hundred times more workers. You do not have them.

That is why **slow is worse than dead**. A dead service usually says "no" at once. The worker is free again after a moment. A slow service holds the worker's hand and does not let go.

### Why not add more servers?

More servers can help with more customers. They do not help with a slow dependency. Every new server also gets stuck. It even gets worse: now more servers knock at the door of the poor service that is already too slow.

### When do you not need all this?

- A small internal tool with ten users needs timeouts, and perhaps nothing else.
- Every protection is code that can be wrong. Begin with timeouts, everywhere. Add the others where a failure would really hurt.

---

## 3. How Does It Work?

### 3.1 How a crack grows

```mermaid
flowchart LR
    A["A database query becomes slow"] --> B["Stock service: all workers wait"]
    B --> C["Shop service: all workers wait for the stock"]
    C --> D["Home page is dead, although it needs no stock"]
    D --> E["Customers press reload again and again"]
    E --> C
```

**In words**: one slow query fills the stock service. This fills the shop service. Then even the home page is dead. The customers press "reload", and make it worse. That last arrow is a circle. Such circles are why some systems do not recover on their own, even after the first problem is gone.

👉 **Now try 6.1 to 6.3.** You will see this with your own eyes. Then come back.

### 3.2 The antipatterns: how systems hurt themselves

**Waiting without a limit.** Many libraries wait very long by default, or for ever. This one is behind a great many outages.

**Chain reaction.** Four servers share the load. One dies. Now three do the work of four, so each has 33% more. The second one dies sooner. Then the third. It happens *inside* one layer. A cascading failure jumps *between* layers.

**Retry storm.** Everyone tries again at the same time. See 3.4.

**Unbounded results.** `SELECT * FROM orders` works for two years. Then the table has ten million rows. The program loads all of them into memory, and dies. In the test environment there were fifty rows, so nobody noticed.

**Self-made rush.** Marketing sends a mail to everybody: "Only today at 12:00!" At 12:00, everybody clicks. The attack came from your own company.

**All at the same moment.** A thousand servers start a cron job at 00:00. Or a popular entry in the cache expires, and a hundred requests ask the database for the same thing. This is called a **thundering herd**, or **dogpile**.

**Unequal sizes.** The shop runs on 50 Pods, the payment service on 3. On a normal day only 1 of 100 visitors pays. On a special day everybody pays. The front can crush the back.

**Automation with great power.** A script removes broken servers. Because of a network problem, it believes that *all* servers are broken. It works perfectly, and removes everything. Automation needs a brake: "never more than 10% at once".

**The blind restart.** The liveness probe (Lesson 0007) checks the database. The database is slow for a moment. Kubernetes restarts all Pods. Now all Pods start together, with cold caches, and ask the slow database at the same time.

### 3.3 Timeouts

A timeout is a promise to yourself: "I will wait this long, and not longer." Every call that leaves your program needs one.

**How long?** Look at the normal times. In Lesson 0028 you met percentiles. If 99 of 100 answers arrive within 200 ms, a timeout of 500 ms or 1 second is reasonable. A timeout of 60 seconds is almost the same as none.

**Timeouts must shrink on the way down.** If the customer's browser waits 10 seconds, the shop must give up earlier, and the stock service earlier still:

```text
browser 10 s  >  gateway 8 s  >  shop 5 s  >  stock 2 s  >  database 1 s
```

**In words**: each layer has less time than the one above it. If it were the other way round, the lower layers would work on answers that nobody is waiting for any more.

There are often two separate timeouts: one for making the connection (short), and one for waiting for the answer.

And remember Lesson 0030: after a timeout, you do not know whether the work was done.

👉 **Now try 6.4.**

### 3.4 Retries: medicine and poison

A retry helps with short, random problems. A packet was lost, a Pod was replaced. The second try works.

A retry is poison when the dependency is **overloaded**. It already has too much work, and you send even more. And it multiplies through the layers:

```text
the user clicks once
  the shop tries 3 times
    the order service tries 3 times, for each
      the database is asked 3 × 3 = 9 times
        with one more layer that retries: 27 times
```

**In words**: three polite tries in each layer become a stampede at the bottom.

Rules for a good retry:

1. **Only if repeating is safe.** Reading is safe. Creating something needs an idempotency key.
2. **Only if it can help.** "Not found" (404) or "Your input is wrong" (400) will not change. "Too many requests" (429) and "Unavailable" (503) might.
3. **A few times.** Two or three, then stop.
4. **With backoff.** Wait 1 second, then 2, then 4.
5. **With jitter.** If a thousand clients failed at the same moment, they would all return after exactly 1 second. So each one waits a *random* time between 0 and the limit.
6. **In one layer only.** Not in all of them.
7. **With a budget.** For example: retries may be at most 10% of all requests. When everything fails, the retrying stops by itself.

### 3.5 Circuit breaker

In your home, there is a box with circuit breakers. If a machine has a short circuit, the breaker cuts the electricity. The machine is off, but the house does not burn.

A software circuit breaker has three states:

```mermaid
stateDiagram-v2
    state "CLOSED: normal, calls go through" as Closed
    state "OPEN: answer at once, do not call" as Open
    state "HALF-OPEN: let one test call through" as Half
    [*] --> Closed
    Closed --> Open: too many failures
    Open --> Half: after a pause
    Half --> Closed: the test call works
    Half --> Open: the test call fails
```

**In words**: *closed* is the normal state, as with electricity: the current flows. After too many failures the breaker *opens*. Now calls are refused at once. After a pause, it lets one test call through (*half-open*). If this works, it closes. If not, it stays open for another pause.

Two sides win. You do not waste time with waiting. And the sick dependency gets rest to recover.

An open breaker is important news. It must be visible in your monitoring.

### 3.6 Bulkheads

You know the picture of the ship from Lesson 0026. Walls divide it into compartments. A hole fills one compartment, and the ship still floats.

In software, you divide your limited things:

- At most 10 of the 50 workers may be busy with the stock service. The other 40 are always free for the rest.
- A separate connection pool for the big reports.
- Separate Pods for customers and for the internal admin page.
- Memory limits in Kubernetes: one hungry container cannot eat the whole node.

The price: some capacity is empty, while another compartment is full.

👉 **Now try 6.5 to 6.7.** You will build the bulkhead first, and then the breaker.

### 3.7 Saying no: fail fast, load shedding, back pressure

**Fail fast.** If you already know that it cannot work, say so at once. Check the input first, and only then start the expensive work.

**Load shedding.** A lift has a sign: "at most 8 people". The ninth person must wait. Without this rule, nobody would arrive.

A service can handle 1,000 requests per second, and receives 1,500. It has two options:

- Serve 1,000 well, and refuse 500 quickly.
- Accept all 1,500, become slower and slower, and finally serve almost nobody.

The polite refusal has the HTTP code **503** or **429**, if possible with the header `Retry-After`, which says when to come back.

Refuse in a sensible order. Payments are more important than suggestions such as "You may also like".

**Back pressure.** Shedding throws work away. Back pressure asks the sender to slow down. Think of a kitchen: when there is no more space for plates, the waiter must wait before taking new orders.

A queue with a **fixed maximum length** creates back pressure on its own. An endless queue hides the problem, until the memory is full. It also makes everybody wait: with 10,000 people in front of you, your answer comes far too late.

Back pressure works well inside your own system. You cannot ask the whole internet to be slower. At the outer edge, you need load shedding.

### 3.8 Steady state, crashing, and second-best answers

**Steady state.** A system should run for months, without a person who cleans up. Everything that grows needs something that removes it: logs are rotated, old rows are archived, caches have a maximum size, streams have a maximum age (Lesson 0031).

**Let it crash.** Sometimes the cleanest repair is a fresh start. It is fine if a small process dies, *if* it starts quickly, if others take over the work, and if something watches it. Kubernetes gives you this. But it needs a pause between restarts. That is the reason for `CrashLoopBackOff` (Lesson 0007).

**Graceful degradation.** When the stock service is down, the product page can still show the picture, the text and the price. In place of the number it says "Please ask for availability". A page with a gap is far better than an error page. Decide **with the business people** what the second-best answer is. It is not a question for engineers alone.

> #### 🔎 Going deeper (optional, skip on first read)
>
> - **Metastable failures.** Some systems have two stable states: healthy and broken. A short push brings them into the broken state, and there the retries and cold caches keep them. Removing the push is not enough. You must reduce the load strongly, wait for recovery, and then let traffic back in slowly.
> - **Deadline propagation.** Instead of separate timeouts, some systems hand a deadline down with the request: "the user waits until 12:00:05". Every service checks if there is still time. gRPC supports deadlines.
> - **Adaptive limits.** A fixed limit for parallel requests is often wrong after the next release. Some libraries measure the response time and adjust the limit, similar to how TCP finds its speed.
> - **Newest first under overload.** With a long queue, the newest request has the best chance that somebody is still waiting for the answer. Some systems change from "first come, first served" to "newest first" when they are overloaded.
> - **Request coalescing.** If a hundred requests need the same missing cache entry, let one ask the database, and let ninety-nine wait for its result. This solves the dogpile.
> - **Service mesh and gateways.** Tools such as Envoy can do timeouts, retries and breakers outside of your code. This is comfortable. But take care that the mesh *and* the code do not both retry.

---

## 4. Decision Tree

```text
My program calls another system
│
├── ALWAYS: set a timeout.
│
├── May I repeat the call?
│   ├── It reads, or it has an idempotency key ─► 2–3 tries, backoff, jitter
│   └── It creates or pays, without a key ──────► do not repeat automatically
│
├── Can I give a useful answer without it?
│   ├── Yes ──► fallback + circuit breaker
│   └── No ───► fail fast with a clear message
│
└── Do other features share the same workers?
    └── Yes ──► bulkhead: limit the calls to this dependency

Too many requests arrive
│
├── From my own services ──────► back pressure: short queues with a maximum
├── From one noisy client ─────► rate limit for each client (429)
└── From everywhere ───────────► load shedding (503), and more capacity (Lesson 0012)
```

---

## 5. Tradeoffs

| Pattern | It protects against | It costs |
| :--- | :--- | :--- |
| Timeout | Waiting for ever | Too short: you stop healthy calls. Too long: no protection |
| Retry | Short, random errors | More load at the worst moment; double work |
| Circuit breaker | Hopeless calls | One more state to understand. Can open by mistake |
| Bulkhead | One feature eating everything | Unused capacity; one more number to choose |
| Load shedding | Total collapse | Some people get an error on purpose |
| Back pressure | Overflow inside the system | The slowness moves to the front |
| Fallback | Empty pages | Code that rarely runs is rarely tested |
| Bigger queue | A short rush | Longer waiting, hidden problems |

**A warning about fallbacks.** A fallback that runs twice a year often does not work when you need it. Test it regularly (Lesson 0035).

---

## 6. Hands-on

You need Docker with Compose, and nothing else. On Windows, use the WSL terminal, as in Lesson 0002.

You build a shop with two services:

- `stock` knows how many pieces are there. We can make it slow with one call.
- `shop` has a home page and a product page. Only the product page needs `stock`. The shop has exactly **four workers**.

You do not need to know Python. Section 7 explains the important lines.

### 6.1 Create the files

1. Create a folder:
   ```bash
   mkdir -p ~/stability-lab
   ```
2. Go there:
   ```bash
   cd ~/stability-lab
   ```
3. Create the stock service:
   ```bash
   nano stock.py
   ```
   Put this into the file, save and close:
   ```python
   import time
   from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

   delay = 0

   class Stock(BaseHTTPRequestHandler):
       def do_GET(self):
           global delay
           if self.path == "/slow":
               delay = 20
           elif self.path == "/fast":
               delay = 0
           else:
               time.sleep(delay)
           self.send_response(200)
           self.end_headers()
           self.wfile.write(b"12 pieces\n")

   ThreadingHTTPServer(("", 8000), Stock).serve_forever()
   ```
   A call to `/slow` makes all later answers take 20 seconds. A call to `/fast` repairs it.
4. Create the shop:
   ```bash
   nano shop.py
   ```
   ```python
   import os, threading, time, urllib.request
   from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

   TIMEOUT = float(os.environ["STOCK_TIMEOUT"])
   SLOTS = int(os.environ["STOCK_SLOTS"])
   BREAKER_AFTER = int(os.environ["BREAKER_AFTER"])

   workers = threading.Semaphore(4)
   slots = threading.Semaphore(SLOTS)
   failures = 0
   open_until = 0

   def ask_stock():
       global failures, open_until
       if time.monotonic() < open_until:
           return "unknown (breaker is open)"
       if not slots.acquire(blocking=False):
           return "unknown (compartment is full)"
       try:
           with urllib.request.urlopen("http://stock:8000/", timeout=TIMEOUT) as answer:
               failures = 0
               return answer.read().decode().strip()
       except OSError:
           failures += 1
           if BREAKER_AFTER and failures >= BREAKER_AFTER:
               open_until = time.monotonic() + 15
           return "unknown (timeout)"
       finally:
           slots.release()

   class Shop(BaseHTTPRequestHandler):
       def do_GET(self):
           with workers:
               text = "home page"
               if self.path == "/product":
                   text = "product page, stock: " + ask_stock()
               self.send_response(200)
               self.end_headers()
               self.wfile.write((text + "\n").encode())

   ThreadingHTTPServer(("", 8080), Shop).serve_forever()
   ```
5. Create our crowd of customers. Eight people open the product page at the same time. A moment later, one person opens the home page:
   ```bash
   nano load.py
   ```
   ```python
   import threading, time, urllib.request

   def visit(path):
       start = time.monotonic()
       with urllib.request.urlopen("http://localhost:8080" + path) as answer:
           text = answer.read().decode().strip()
       print(f"{time.monotonic() - start:5.1f}s  {text}", flush=True)

   for _ in range(8):
       threading.Thread(target=visit, args=["/product"]).start()
   time.sleep(0.3)
   visit("/")
   ```
6. Create the Compose file:
   ```bash
   nano compose.yaml
   ```
   ```yaml
   services:
     stock:
       image: python:3.13-alpine
       init: true
       working_dir: /app
       volumes:
         - .:/app:ro
       command: python stock.py
     shop:
       image: python:3.13-alpine
       init: true
       working_dir: /app
       volumes:
         - .:/app:ro
       command: python shop.py
       environment:
         STOCK_TIMEOUT: "60"
         STOCK_SLOTS: "4"
         BREAKER_AFTER: "0"
   ```

What the Compose file says:

| Line | Meaning |
| :--- | :--- |
| `image` | A small image that contains Python |
| `init: true` | A tiny helper that passes on the stop signal, so that the containers stop quickly |
| `volumes: .:/app:ro` | Show this folder inside the container as `/app`, read-only |
| `working_dir` | Start in that folder |
| `command` | Run this program |
| `STOCK_TIMEOUT: "60"` | Wait up to 60 seconds for the stock |
| `STOCK_SLOTS: "4"` | All four workers may wait for the stock |
| `BREAKER_AFTER: "0"` | No circuit breaker |

The last three lines are our protections. At the moment they are practically off.

### 6.2 A healthy day

1. Start both services:
   ```bash
   docker compose up -d
   ```
2. Send the customers:
   ```bash
   docker compose exec shop python load.py
   ```
   **What you should see**: nine lines, all with about `0.0s`. The product pages end with `12 pieces`.

**If it does not work:**

- `Connection refused`: the shop is still starting. Wait three seconds and try again.
- `service "shop" is not running`: there is a typing mistake in a file. Read the message with `docker compose logs shop`. In Python, the spaces at the beginning of a line matter.
- After a change in a `.py` file, restart with `docker compose restart`.

### 6.3 One slow service freezes everything

1. Make the stock service slow:
   ```bash
   docker compose exec shop wget -qO- http://stock:8000/slow
   ```
   **What you should see**: `12 pieces`. This call itself is quick. Only the next ones are slow.
2. Send the customers again, and be patient. It takes about 40 seconds:
   ```bash
   docker compose exec shop python load.py
   ```
   **What you should see**, similar to this:
   ```text
    20.0s  product page, stock: 12 pieces
    20.0s  product page, stock: 12 pieces
    20.0s  product page, stock: 12 pieces
    20.0s  product page, stock: 12 pieces
    40.0s  product page, stock: 12 pieces
    39.7s  home page
    40.0s  product page, stock: 12 pieces
    40.0s  product page, stock: 12 pieces
    40.0s  product page, stock: 12 pieces
   ```

Look at the **home page**. It needed 40 seconds, and it does not even use the stock. All four workers were on the phone. This is the bakery.

The order of your lines can be different. The home page may also be lucky, and get a worker after 20 seconds.

This is a good place to stop for today. Your files stay as they are. If you run `docker compose down`, start again with 6.2, and make the stock slow again with step 1.

### 6.4 Protection 1: a timeout

1. In `compose.yaml`, change `STOCK_TIMEOUT` to `"1"`.
2. Apply the change:
   ```bash
   docker compose up -d
   ```
   Only `shop` is created again. `stock` keeps running, and is still slow. The new shop needs a moment. If the next step says `Connection refused`, wait three seconds and try again. This is also true for 6.5 and 6.6.
3. Send the customers:
   ```bash
   docker compose exec shop python load.py
   ```
   **What you should see**: the first product pages end after 1 second, the others after 2 seconds. They say `unknown (timeout)`. The home page needs between 0.7 and 2 seconds.

This is far better: 2 seconds, not 40. But the home page still waits for no good reason.

### 6.5 Protection 2: a bulkhead

1. Change `STOCK_SLOTS` to `"2"`. Now at most two of the four workers may wait for the stock.
2. Apply the change:
   ```bash
   docker compose up -d
   ```
3. Send the customers:
   ```bash
   docker compose exec shop python load.py
   ```
   **What you should see**, shortened:
   ```text
     0.0s  product page, stock: unknown (compartment is full)
     0.0s  home page
     1.0s  product page, stock: unknown (timeout)
     1.0s  product page, stock: unknown (timeout)
   ```
   The first line appears six times.

The home page is fast again. Two workers are always free. The product page is not perfect, but it appears. That is graceful degradation.

### 6.6 Protection 3: a circuit breaker

1. Change `BREAKER_AFTER` to `"2"`: after two failures in a row, open the breaker for 15 seconds.
2. Apply the change:
   ```bash
   docker compose up -d
   ```
3. Send the customers:
   ```bash
   docker compose exec shop python load.py
   ```
4. Send them again, directly afterwards. Run the same command once more.
   **What you should see** the second time: every line says `0.0s`, and the product pages say `unknown (breaker is open)`.

Nobody waits any more. And the poor stock service is left alone. If you see `timeout` again, more than 15 seconds have passed. Run it twice, quickly.

### 6.7 Recovery

1. Repair the stock service:
   ```bash
   docker compose exec shop wget -qO- http://stock:8000/fast
   ```
   **What you should see**: `12 pieces`.
2. Wait 20 seconds, and send the customers again:
   ```bash
   docker compose exec shop python load.py
   ```
   **What you should see**: `12 pieces` is back. If you still see `breaker is open`, the pause of 15 seconds is not over. Wait a little and try again. Some lines may say `compartment is full`, because eight people want two places at the same moment.

Nobody had to restart anything. The breaker tried again after its pause, and closed on its own.

### 6.8 Clean up, at the very end

⚠️ Do the exercises in Sections 10 and 12 first. They use this lab. Then remove the containers:

```bash
docker compose down
```

Your files stay in `~/stability-lab`. Keep them. They need almost no space.

---

## 7. The Code Line by Line

### 7.1 The important lines of `shop.py`

| Line | Meaning |
| :--- | :--- |
| `os.environ["STOCK_TIMEOUT"]` | Read a setting from the environment. We can change it without changing the code |
| `workers = threading.Semaphore(4)` | A **semaphore** is a box with 4 tickets. No ticket, no work |
| `slots = threading.Semaphore(SLOTS)` | A second box, only for calls to the stock. This is the bulkhead |
| `time.monotonic() < open_until` | "Is the breaker still open?" It uses the clock that never jumps (Lesson 0030) |
| `slots.acquire(blocking=False)` | "Is a ticket free? If not, tell me **at once**." It does not wait. This is failing fast |
| `timeout=TIMEOUT` | The most important word in the whole file |
| `failures = 0` | One success, and the counter starts again |
| `except OSError` | A timeout, a refused connection, or a similar network error |
| `open_until = time.monotonic() + 15` | Open the breaker for 15 seconds |
| `finally: slots.release()` | Give the ticket back, **whatever happened**. If you forget this, the box is empty after some errors, and nothing works any more |
| `with workers:` | Take a worker, and give it back at the end |

Our breaker is a small teaching model. After the pause it lets more than one test call through. For real projects, use a tested library for your language.

### 7.2 A good retry, in words

📖 *Read along. You can skip 7.2 and 7.3 on the first read.*

```text
for try number 0, 1, 2:
    send the request, with a timeout and the same idempotency key
    success                         → finished
    error that will not change (4xx) → stop, report it     (429 is an exception)
    wait a random time between 0 and (1 second × 2^try)
after the last try → stop, report it, use the fallback
```

`2^try` means "two to the power of the try number": 1, 2, 4. So the waiting times are at most 1, 2 and 4 seconds. Because of the random choice, a thousand clients arrive spread out, and not as one wave. A maximum, for example 30 seconds, keeps the pause from growing without end.

### 7.3 Limits in front of a service

nginx can protect a service from one noisy client:

```nginx
limit_req_zone $binary_remote_addr zone=perclient:10m rate=5r/s;

server {
    location /api/ {
        limit_req zone=perclient burst=10 nodelay;
        limit_req_status 429;
        proxy_read_timeout 5s;
        proxy_pass http://shop-api;
    }
}
```

| Line | Meaning |
| :--- | :--- |
| `$binary_remote_addr` | Count separately for each client address |
| `zone=perclient:10m` | Keep the counters in 10 MB of shared memory |
| `rate=5r/s` | 5 requests per second for each client |
| `burst=10` | A short rush of 10 more is accepted |
| `nodelay` | Handle the rush immediately, do not slow it down |
| `limit_req_status 429` | Say "too many requests". Without this line, nginx answers 503 |
| `proxy_read_timeout 5s` | Wait at most 5 seconds between two pieces of the answer. The default is 60 |

⚠️ If all customers seem to come from the same address, for example because of a proxy in front, they share one counter. Then you lock out everybody. Check first which address really arrives (Lesson 0009).

---

## 8. What Can You Change?

| Where | Setting | Suggestion |
| :--- | :--- | :--- |
| HTTP client in the code | Connect and read timeout | Set both. Look at p99, and add some room |
| Database connection pool | Maximum size, and *waiting time* for a connection | The waiting time is often forgotten |
| Postgres | `statement_timeout` for each app user | Stops queries that run away |
| SQL | `LIMIT` | On every list, always |
| Kubernetes | Memory limit | Works like a bulkhead for the node |
| Kubernetes | Readiness probe | Takes an unhealthy Pod out of traffic |
| Kubernetes | Liveness probe | Only checks the process itself. Never a dependency |
| CronJobs | The minute | Not everything at `0 0 * * *`. Choose 17, 23, 41 |
| Cache | Expiry time plus a random part | Prevents everything from expiring together |

**How many connections?** More is not always better. 50 Pods with a pool of 20 are 1,000 connections. Postgres has a limit of 100 by default. When you scale the Pods up, calculate the database connections again.

---

## 9. Troubleshooting: Three Stories

### Story 1: Everything is slow, the CPU is asleep

1. **Symptom**: `shop-api` answers after 30 seconds, or not at all. CPU is at 3%.
2. **Think**: low CPU and high waiting time means that the workers *wait* for something.
3. **Gather**: which dependency? In the logs, the calls to `address-check` take exactly 30.0 seconds. A round number like this is very often a timeout.
4. **Cause**: `address-check` is an external service, and it is down. The timeout is 30 seconds. All workers are stuck.
5. **Quick fix**: switch off the address check with a setting, if there is one. The order works without it.
6. **Real fix**: a timeout of 1 second, a bulkhead and a fallback ("address not checked").

### Story 2: The service dies again as soon as it starts

1. **Symptom**: after a short database outage, `shop-api` does not recover. Each Pod starts, lives 20 seconds, and dies. The database is healthy again.
2. **Gather**: the number of requests is five times higher than normal.
3. **Cause**: the browser, the gateway and the service all retry. Each new Pod meets the whole crowd alone, with empty caches.
4. **Fix**: reduce the load at the gateway, for example to 20% of the normal traffic. Let all Pods start and become ready. Then open slowly: 40%, 70%, 100%.
5. **Prevention**: retries in one layer only, with jitter and a budget. Load shedding in the service itself.

### Story 3: Out of memory, every Monday at nine

1. **Symptom**: a Pod is `OOMKilled` every Monday morning.
2. **Gather**: at nine, somebody from the sales team opens the page "All orders".
3. **Cause**: `SELECT * FROM orders` without a `LIMIT`. Two years ago there were 500 rows. Now there are 4 million.
4. **Fix**: pages with 50 rows each. An export of everything runs as a batch job (Lesson 0031).
5. **Prevention**: a review rule: "Every list has a maximum." Test with realistic amounts of data.

### If you see X, look at Y

| What you see | Where to look |
| :--- | :--- |
| Low CPU, slow answers | Waiting: a dependency, a lock, or an empty connection pool |
| Times such as exactly 30.0 s or 60.0 s | A timeout that is too long |
| Traffic rises *after* an error | Retries |
| All Pods restart together | Liveness probe that checks a dependency |
| Peaks exactly at the full hour | Cron jobs, or caches that expire together |
| One server dies, then the next, then the next | Chain reaction: not enough reserve |

---

## 10. Key Callouts

### ⚠️ Exam Alert

- Circuit breaker: **closed** = calls go through. **Open** = calls are blocked. Many people mix this up.
- 429 = *you* send too much. 503 = *the service* cannot do it now.
- Liveness failure → restart. Readiness failure → no traffic. A dependency check never belongs in a liveness probe.
- Three layers with three tries each = up to 27 calls.

### 🧠 Retrieval Practice

1. Why is a slow dependency worse than a dead one?
2. What does jitter prevent that backoff alone does not prevent?
3. Which protection brought the *home page* back to 0.0 seconds, and why?

### ⚡ Common Mistake

"It is slow, so I raise the timeout." After that, every worker waits even longer, and the service freezes earlier. If a dependency is overloaded, a **shorter** timeout usually helps more.

### 📋 Key Concept

**Every call to another system will fail one day.** Not perhaps. So the question is never "Does it fail?" but "What do my users see when it does?"

### 💡 Pro Tip

Make a small table for each service: *dependency, timeout, retries, fallback, "What does the user see?"* Empty cells are your to-do list. It is one of the most useful documents that a team can have.

### 🔬 Hands-On Exercise

Find out what happens with a dependency that is **dead**, not slow.

1. In `compose.yaml`, set the protections back to `"60"`, `"4"` and `"0"`. Then apply:
   ```bash
   docker compose up -d
   ```
2. Stop the stock service:
   ```bash
   docker compose stop stock
   ```
3. Before you go on: will the home page be slow? Write down your guess.
4. Send the customers:
   ```bash
   docker compose exec shop python load.py
   ```
   **What you should see**: normally, quick answers with `unknown (timeout)`, although the timeout is 60 seconds. (Our small program prints "timeout" for every network error.) A stopped container is an *error*, not a *silence*. The name `stock` cannot be found, so the call fails quickly. How quickly depends on the DNS settings of your computer. Compare this with 6.3.
5. Start the stock service again:
   ```bash
   docker compose start stock
   ```

---

## 11. Cheat Sheet

| Pattern | One sentence | First step |
| :--- | :--- | :--- |
| Timeout | Never wait for ever | Find every call without one |
| Retry | Few, growing pause, random | Only where repeating is safe |
| Circuit breaker | Stop hopeless calls | Use a library |
| Bulkhead | Walls between compartments | Limit calls per dependency |
| Fail fast | Say no early | Check the input first |
| Load shedding | Serve some well, not all badly | A limit for parallel requests |
| Back pressure | Ask the sender to slow down | A maximum length for each queue |
| Steady state | Everything that grows must be cleaned | Max age, `LIMIT`, rotation |
| Fallback | Second-best answer | Ask the business people |

| Formula | Meaning |
| :--- | :--- |
| workers = requests/s × seconds | How many hands do I need? |
| tries × tries × tries, once per layer | How bad can retries become? |
| random between 0 and base × 2^try | Waiting time with jitter |
| Pods × pool size | How many database connections? |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Explain the difference between fault, error and failure with the bakery.
2. What is the difference between load shedding and back pressure?
3. Why must a liveness probe not check the database?
4. Name three things that grow for ever if nobody cleans them.

### B. Command Practice (predict before running)

1. A service gets 200 requests per second. Each takes 0.1 seconds. How many workers are busy? How many, if it takes 2 seconds?
2. In the lab, you set `STOCK_TIMEOUT` to 1, `STOCK_SLOTS` to 4 and `BREAKER_AFTER` to 0. The stock is slow. Is the home page as fast as with 2 slots?
3. A client waits 1, 2, 4 and 8 seconds between its tries. How long does it wait in total?

### C. Output Reading

This is a log of `shop-api`:

```text
12:00:01 stock call ok 45ms
12:00:02 stock call ok 51ms
12:00:03 stock call timeout 1000ms
12:00:04 stock call timeout 1000ms
12:00:05 breaker stock: closed -> open
12:00:05 stock call skipped
12:00:20 breaker stock: open -> half-open
12:00:21 stock call timeout 1000ms
12:00:21 breaker stock: half-open -> open
```

1. After how many failures does the breaker open?
2. How long is the pause?
3. Is the stock service healthy at 12:00:21?

### D. Troubleshooting Scenario

`shop-api` has 10 Pods. Each has a pool of 20 database connections. The database allows 220. For a big sale, somebody raises the Pods to 25. Five minutes later, the shop shows errors: `too many clients already`. It is worse than before.

- **Hint 1**: Multiply.
- **Hint 2**: Is the number of Pods the right thing to increase?

### E. Practical Challenge

Add a **retry** to the lab, and see its dark side. The one changed line becomes five lines, and you may copy them from the answer key.

1. In `shop.py`, call `ask_stock()` up to three times, as long as the answer begins with `unknown`.
2. Set the protections to `"1"`, `"4"` and `"0"`. Apply them with `docker compose up -d`, and then run `docker compose restart shop`.
3. Make the stock slow (6.3, step 1), and send the customers.
4. Compare the time of the home page with 6.4. Explain the difference.

### F. Competency Checklist

- [ ] I have seen a whole service freeze because of one slow dependency.
- [ ] I can calculate busy workers with Little's law.
- [ ] I can explain why timeouts must shrink on the way down.
- [ ] I can name the rules for a good retry.
- [ ] I can draw the three states of a circuit breaker.
- [ ] I can explain bulkhead, load shedding and back pressure without technical words.
- [ ] I check every list for a `LIMIT`.

### Multiple-Choice Assessment

#### Question 1
A dependency becomes ten times slower. Your service has the same number of customers. What happens to the busy workers?
- A) Nothing
- B) About ten times more are busy
- C) Fewer are busy, because less work is finished
- D) The CPU goes to 100%

#### Question 2
Many clients retry after exactly 1, 2 and 4 seconds. What is missing?
- A) A longer timeout
- B) Jitter
- C) More tries
- D) A bigger queue

#### Question 3
The circuit breaker is open. What happens to a new call?
- A) It goes to the dependency as usual.
- B) It waits until the breaker closes.
- C) It is refused at once, and the fallback is used.
- D) It is sent three times.

#### Question 4
A service can handle 1,000 requests per second, and receives 2,000. What is the best immediate reaction?
- A) Put all of them into an endless queue
- B) Serve about 1,000 and refuse the others quickly
- C) Restart all servers
- D) Double all timeouts

---

## Answer Key

### Section A
1. Fault: the supplier does not answer the phone. Error: one special cake cannot be ordered. Failure: the bakery sells nothing at all.
2. Load shedding refuses work. Back pressure makes the sender slower, so that less work arrives.
3. If the database is slow, Kubernetes would restart all healthy Pods. That does not repair the database, and the cold start of all Pods adds more load.
4. For example: log files, tables with old rows, streams without a maximum age, caches without a maximum size.

### Section B
1. 200 × 0.1 = 20 workers. 200 × 2 = 400 workers.
2. No. With 4 slots, all four workers can still wait for the stock, for up to 1 second each. The home page must wait for a free worker. With 2 slots, two workers are always free.
3. 1 + 2 + 4 + 8 = 15 seconds.

### Section C
1. After two in a row.
2. 15 seconds, from 12:00:05 to 12:00:20.
3. No. The test call failed, so the breaker opened again. This is the correct behaviour.

### Section D
Before: 10 × 20 = 200 connections, fewer than 220. After: 25 × 20 = 500. The database refuses the rest, so many Pods cannot work.

*Now*: go back to 10 Pods, or reduce the pool to 8 (25 × 8 = 200).
*Then think*: was the shop limited by its Pods, or by the database? If the database was the narrow point, more Pods only push harder.
*For the future*: calculate the connections whenever the number of Pods changes. A **connection pooler**, such as PgBouncer, can also help. It stands in front of Postgres and shares a few connections between many clients.

### Section E
Replace the line `text = "product page, stock: " + ask_stock()` with these lines. Keep them at the same distance from the left edge:

```python
for attempt in range(3):
    answer = ask_stock()
    if not answer.startswith("unknown"):
        break
text = "product page, stock: " + answer
```

Now each product page holds its worker for up to 3 seconds, not 1. Eight customers on four workers need two rounds, so about 6 seconds. The home page may wait nearly 3, or even 6 seconds. The stock service receives three times as many calls, although it is already sick. The retry did not help anybody, because the problem was not a short, random one.

### Multiple-Choice Answers

**Question 1: B**
- **Why B is right**: busy workers = requests per second × time per request. If the time is multiplied by ten, so is the number, until all workers are used up.
- **Why A is wrong**: each worker is occupied for longer.
- **Why C is wrong**: less work is finished *because* more workers are stuck.
- **Why D is wrong**: waiting does not need CPU. The CPU often goes down.

**Question 2: B**
- **Why B is right**: without a random part, all clients come back as one wave.
- **Why A is wrong**: a longer timeout does not spread the waves.
- **Why C is wrong**: more tries mean more load.
- **Why D is wrong**: a queue would hide the wave, but not prevent it.

**Question 3: C**
- **Why C is right**: that is the purpose: a quick answer, and rest for the dependency.
- **Why A is wrong**: that is the closed state.
- **Why B is wrong**: waiting is exactly what we want to avoid.
- **Why D is wrong**: that is a retry.

**Question 4: B**
- **Why B is right**: half of the people get good service. A quick "no" costs almost nothing.
- **Why A is wrong**: the queue grows by 1,000 every second. Soon all answers are too late.
- **Why C is wrong**: during the restart, nobody is served, and the caches are empty afterwards.
- **Why D is wrong**: workers would be stuck for longer.

---

## Where to go next

Go to **Lesson 0033: Designing for Deployment, Versions and Capacity**. This lesson protected you from other systems. The next one protects your users from *your own changes*.

## Further reading

- Michael T. Nygard, *Release It!*, 2nd edition (2018), Chapters 1 to 5, especially "Stability Antipatterns" and "Stability Patterns".
- Beyer, Jones, Petoff, Murphy (editors), *Site Reliability Engineering* (2016), Chapter 21 "Handling Overload" and Chapter 22 "Addressing Cascading Failures".
- nginx documentation, "Module ngx_http_limit_req_module": `https://nginx.org/en/docs/http/ngx_http_limit_req_module.html`
