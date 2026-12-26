# Lesson 0033: Designing for Deployment, Versions and Capacity

> Part 2 of 4 about running systems for real people (0032–0035). Lesson 0013 taught you how a *pipeline* ships a new version. This lesson asks a different question: how must the *program* be built, so that shipping it does not hurt anybody?

## Before you start

**After this lesson you will be able to:**

- Stop a program without losing the work it is doing.
- Explain what a health check should test, and what it should not test.
- Keep configuration out of the program, and catch a wrong value at the start.
- Change a database table while old and new programs are running.
- Change an API without breaking the people who use it.
- Find the limit of a service with a load test, and calculate how many copies you need.
- Say which questions a running program must be able to answer about itself.

**Read these lessons first:**

- Lesson 0013: pipelines, rolling update, blue-green, canary and rollback. We build on section 3.10 there.
- Lesson 0007: probes and the way Kubernetes stops a Pod.
- Lesson 0028: percentiles and the safe column rename.
- Lesson 0032: workers, timeouts and Little's law.

**A plan for several sittings**

| Sitting | Read | Then do |
| :--- | :--- | :--- |
| First | Sections 1 and 2, then 3.1 to 3.3 | 6.1 to 6.4: health, a polite goodbye, configuration |
| Second | 3.4 and 3.5 | 6.5: change a table with two app versions alive |
| Third | 3.6 | 6.6: find the limit |
| Fourth | 3.7, 3.8, and Sections 4, 5 and 7 to 9 | The exercises, then 6.7 |

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| Release | Giving a new version to the users |
| Graceful shutdown | Finish the open work, then stop |
| Health check | A question to a program: "Are you all right?" |
| Configuration | Values that differ between environments, such as an address or a password |
| Feature flag | A switch that turns a function on or off without a new release |
| Migration | A change of the shape of a database |
| Expand and contract | First add the new, then move, then remove the old |
| Breaking change | A change that makes existing users fail |
| Contract | What two programs have promised each other |
| Capacity | How much work a system can do while it is still good |
| Throughput | How much work is finished per second |
| Load test | Artificial customers, to find the limit before the real ones do |
| Headroom | Free capacity that you keep for bad days |
| Control plane | The tools that manage the programs which do the real work |
| Transparency | You can see from outside how a program is doing |

---

## 1. What Is It?

### The problem in daily life

A restaurant wants a new kitchen. It has three options:

1. Close for a month. Safe and simple, but the guests go somewhere else.
2. Change everything during dinner. Nobody closes the door, but soup lands on the guests.
3. **Design the change.** Build the new stove next to the old one. Move one dish after the other. Remove the old stove at the end. The guests notice nothing.

Software teams release every week, or many times a day. Option 1 is not possible. Option 2 is what happens when nobody thinks about it. This lesson is about option 3.

### The central idea

During every rolling update, **the old and the new version run at the same time**. For seconds, or for hours. They use the same database. They receive requests from the same customers. They read each other's messages.

So the question is never "Does the new version work?" The question is: "Do the old and the new version work **together**?"

### What this lesson covers

```text
          start                     run                        stop
   ┌───────────────┐      ┌────────────────────┐      ┌─────────────────┐
   │ configuration │ ───► │ health, versions,  │ ───► │ polite goodbye  │
   │ checked       │      │ capacity, insight  │      │ (graceful)      │
   └───────────────┘      └────────────────────┘      └─────────────────┘
```

**In words**: a good program checks its settings when it starts. While it runs, it says whether it is healthy, it understands old and new partners, and it knows its limit. When it must stop, it finishes its work first.

---

## 2. Why Do We Use It?

### A small calculation

Your team releases 20 times per month. Each release causes 5 seconds in which some requests fail. The shop gets 100 requests per second, and 1 in 10 fails during that time.

```text
20 releases × 5 seconds × 100 requests × 0.1  =  1,000 failed requests per month
```

A thousand people see an error, although "nothing was broken". Then somebody says: "Let us release less often." That is the wrong lesson. Fewer releases are bigger releases, and bigger releases are more dangerous. The right answer is: make each release invisible.

### "Planned downtime" is still downtime

"We are closed on Sunday from 2 to 4 for maintenance." The team feels good, because it was planned. The customer who wants to pay on Sunday at 3 does not care whether it was planned.

### When do you not need this?

- An internal tool for five colleagues may be closed for a minute. Tell them, and do it.
- A batch job at night has no users at that moment.
- If a change is very hard to do without a break, one honest maintenance window can be better than three weeks of dangerous work. That is a decision for the business, with numbers.

---

## 3. How Does It Work?

### 3.1 Health checks: ask the right question

You know the probes from Lesson 0007. Now we look from the side of the program. It should offer **two** different answers, because Kubernetes reacts differently:

| Question | Typical path | When the answer is "no" |
| :--- | :--- | :--- |
| "Are you alive, or are you stuck?" | `/livez` | Kubernetes **restarts** the container |
| "Can you take customers now?" | `/readyz` | Kubernetes sends **no traffic**, but does not restart |

What belongs in them?

- **Alive**: almost nothing. If the program can answer at all, it is alive. Never ask the database here (Lesson 0032).
- **Ready**: "I have started, my cache is loaded, and I am not shutting down."

Should `/readyz` check the database? This is a real question with two sides. If *all* copies share one database and it fails, then all copies become "not ready" together. The customers then see an ugly connection error, not your friendly message. So many teams check only what belongs to *this one copy*, and handle a broken database in the code, with a fallback.

### 3.2 A polite goodbye

Kubernetes stops Pods all the time: for a new version, for a smaller number of copies, for a node repair. A program must be able to stop at any moment.

The system first sends a friendly signal, **SIGTERM**: "Please finish." If the program is still there after some time, it sends **SIGKILL**, which nobody can refuse. In Kubernetes, the time between them is 30 seconds by default.

What should the program do after SIGTERM?

```text
1. Say "not ready".                     (no new customers, please)
2. Keep serving for a few seconds.      (some requests are already on their way)
3. Take no new work.
4. Finish the open work.
5. Close the connections to the database and the broker.
6. Exit.
```

Step 2 surprises most people. In Kubernetes, two things happen **at the same time**: the Pod gets the stop signal, and the Service removes it from its list. The second one needs a moment to reach every node. During this moment, new customers still arrive. A program that closes its door immediately sends them away with an error. The usual solution is a short pause before the signal, a `preStop` hook (Section 7).

⚠️ If your program ignores SIGTERM, every release cuts open requests in half. A common reason: a shell script starts the program, and the script does not pass the signal on.

### 3.3 Configuration

**Configuration** is everything that differs between your laptop, the test environment and production: addresses, passwords, sizes, switches.

Four rules prevent most trouble:

1. **One image, many configurations.** You build one image and use it everywhere. If you build a special image for production, then you never tested the one that you ship.
2. **Check at the start, and fail loudly.** A missing address should stop the program in the first second, with a clear message. A program that starts happily and fails three hours later is much worse. With a rolling update, a program that stops at once also stops the rollout. The old version keeps working.
3. **Name things by their purpose.** `STOCK_TIMEOUT_SECONDS` is better than `TIMEOUT2`. Put the unit into the name. "Is it 5 seconds or 5 milliseconds?" has caused real outages.
4. **A change of configuration is a release.** It can break as much as new code. So it needs a review, a history and a way back.

**Feature flags** are a special kind of configuration. The new code is already in production, but switched off. You switch it on for 1% of the customers, then for 10%, then for all. If something is wrong, you switch it off in a second. This separates two things that used to be one: *deploying* (the code is there) and *releasing* (the customers use it). The price: every flag doubles the number of possible states. Remove a flag when the function is stable.

👉 **Now try 6.1 to 6.4.**

### 3.4 Changing the database while everything runs

Code is easy to replace. Data is not. You cannot roll back a deleted column.

You saw the recipe in Lesson 0028, section 7.2. It is called **expand and contract**. Here is the picture with releases:

```mermaid
flowchart LR
    A["EXPAND: add the new column, allowed to be empty"] --> B["Release: write both, read old"]
    B --> C["Copy old values in small groups"]
    C --> D["Release: read new, write both"]
    D --> E["Old column may be empty now"]
    E --> F["Release: use only the new one"]
    F --> G["CONTRACT: delete the old column, days later"]
```

**In words**: first you add. This hurts nobody, because old programs ignore the new column. Then the programs move over in small steps. Only when nobody uses the old column any more, you remove it.

Look at any two neighbours in this chain. They can always live side by side. That is the whole trick: **every step must work with the step before it and with the step after it.**

Three practical dangers:

- **Locks.** `ALTER TABLE` needs a lock for a moment. If a long query is running, your command waits, and everybody else waits behind *it*. Set a `lock_timeout` first (Lesson 0030).
- **Large copies.** One `UPDATE` over ten million rows runs for a long time, holds locks on all these rows, and creates a large WAL. Followers fall behind (Lesson 0029). Copy in groups of some thousand.
- **Who runs the migration?** If every Pod tries it at the start, ten Pods do it at the same time. Use one separate Job (Lesson 0007), before the rollout.

### 3.5 Changing an API

Your service offers an API. Ten other programs use it. Some belong to other teams, and some to other companies. You cannot update them all on the same day.

**What is safe, and what breaks others?**

| Change | Effect |
| :--- | :--- |
| Add a new path | ✅ safe |
| Add an *optional* field to the request | ✅ safe |
| Add a field to the answer | ✅ usually safe, if the readers ignore what they do not know |
| Accept more than before | ✅ safe |
| Demand a new field | ❌ breaks old callers |
| Remove or rename a field in the answer | ❌ breaks old readers |
| Change the meaning or the unit | ❌ the worst one: no error, only wrong numbers |
| Refuse something that you accepted before | ❌ breaks callers, even if the documentation always forbade it |

There is a short rule behind this table: **ask for no more than before, and give no less than before.**

If you must break something, offer both versions for some time:

```text
/v1/payments   →  old shape   ─┐
                               ├─► the same code inside
/v2/payments   →  new shape   ─┘
```

**In words**: only the outer layer knows two shapes. It translates. Inside there is one logic, and not two copies of it.

Then tell the users of v1, measure who still uses it, and remove it when nobody does. Without this measurement, you will keep it for ever, or break somebody by surprise.

**On the other side**, when *you* read what others send:

- Ignore fields that you do not know.
- Do not trust that a field is there.
- Test with the answers that the partner is *allowed* to send, and not only with the ones that they send today. Tests like this are called **contract tests**.

The same rules are true for messages in a stream (Lesson 0031). There it is even stricter, because old messages stay in the log for weeks.

👉 **Now try 6.5.** Two versions of an app will share one table.

### 3.6 Capacity: where is the limit?

**Capacity** is the largest amount of work that a system can do *while it is still good*. "Good" must be a number, for example: 95 of 100 answers within 300 ms.

If you raise the load step by step, almost every system behaves like this:

```text
answer time                              throughput (finished per second)
  │                        │               │
  │                       ╱                │            ┌──────────── limit
  │                      ╱                 │          ╱
  │                    ╱                   │        ╱
  │ ___________────────                    │      ╱
  │        fine      ▲ the knee            │    ╱
  └──────────────────┴──────► load         └──────────────────► load
```

**In words**: on the left, more load changes almost nothing. Then comes a point, called **the knee**. After it, the answer time goes up steeply. On the right, the number of finished requests grows with the load, and then stays flat. More customers no longer mean more finished work. They only wait longer.

Why is there a knee? One part of the system is fully busy. It is called the **bottleneck**. In every system there is exactly one narrowest point at a time. If you make any *other* part faster, nothing improves.

You can estimate the limit with Little's law from Lesson 0032:

```text
limit  =  workers ÷ seconds per request  =  4 ÷ 0.05  =  80 requests per second
```

**How many copies do I need?** Do not plan with 100% of the limit. Keep headroom:

```text
expected peak                       400 requests per second
one Pod manages                      80 (measured, not guessed)
plan with 60% of that                48
400 ÷ 48 = 8.3                  →    9 Pods
+ 1, because a Pod may be missing    10 Pods
```

**Different kinds of load tests:**

| Test | Question |
| :--- | :--- |
| Load test | Are we still good at the expected peak? |
| Stress test | Where does it break, and *how* does it break? |
| Spike test | What happens when everybody comes in the same minute? |
| Soak test | Is it still healthy after 24 hours? (This finds memory that is never given back) |

**A test that is too friendly lies.** Real customers have slow phones, press reload, and leave in the middle. Search engines and bots do not behave at all. Real databases have millions of rows. If your test only follows the happy path with ten products, it tells you the capacity of a dream.

👉 **Now try 6.6.** You will find the 80 with a real measurement.

### 3.7 Transparency: what must a program tell?

At three in the morning, you cannot ask the developer. You must ask the program. A good program answers these questions:

| Question | How |
| :--- | :--- |
| Which version are you? | A path such as `/version`, and one line in the log at the start |
| Which settings do you use? | Print them at the start, **without passwords** |
| Are you healthy? | `/livez` and `/readyz` |
| How much work do you have, how fast, how many errors? | Metrics (Lesson 0034) |
| What happened to request 4711? | Logs with a request number in each line |
| How full are your pools and queues? | Metrics. These are the numbers that show trouble *before* the customers do |

⚠️ Printing the whole configuration at the start is a very common way to leak passwords into the log system. Hide secrets, or print only their names.

### 3.8 The control plane

You know the *control plane* of Kubernetes. The word has a wider meaning. The **data plane** does the work for the customers. The **control plane** is everything that manages it: the deployment tool, the configuration service, the monitoring, the certificates, the autoscaler.

Three thoughts about it:

- **Every tool has a price.** You must operate, update and understand it. A team of three does not need the platform of a company with a thousand engineers. Begin with logs, metrics and automatic deployment. Add the next tool when you feel the pain that it solves.
- **It must not take the shop down with it.** If the deployment tool is broken, the shop should still sell. Check this: does a running service need the configuration service only at the start, or for each request?
- **It is powerful, so it needs brakes.** One wrong line can reach all servers in a second. So: limits ("never more than 25% at once"), a preview, and a pause between groups.

> #### 🔎 Going deeper (optional, skip on first read)
>
> - **Universal scalability.** Doubling the workers often gives less than double the throughput. One reason is waiting for something shared, such as a lock. Another is the cost of keeping everybody informed. At some point, more workers make the system *slower*.
> - **Open and closed load tests.** In a closed test, 50 artificial users each wait for their answer before they click again. When the system becomes slow, they send less, so the test protects the system. Real customers do not do this: new ones arrive all the time. An open test sends a fixed number per second, whatever happens. Use the open kind to find the limit.
> - **Session affinity makes releases hard.** If a user's data lives in the memory of one Pod, that Pod cannot stop without logging the user out. Keep sessions in a shared store, or in a signed token.
> - **Long connections.** WebSockets and gRPC streams can live for hours. A graceful shutdown cannot wait that long. Tell the clients to reconnect, with a random delay.
> - **Loose coupling between teams.** If two services must always be released together, they are one service with a network cable in the middle. Expand and contract also helps here: it lets each team release on its own day.

---

## 4. Decision Tree

```text
I want to change something in a running system
│
├── Only code, no change of the shape of data
│     └── rolling update or canary (Lesson 0013)
│
├── The shape of a table
│     ├── Add something optional ───► migration first, then the code
│     ├── Remove something ─────────► code first (nobody uses it), migration later
│     └── Rename or change a type ──► expand and contract, several releases
│
├── An API
│     ├── Only additions ───────────► the same version
│     └── Something breaks ─────────► new version next to the old one, measure, remove later
│
└── A risky function
      └── feature flag: deploy it switched off, then switch it on slowly

The service is too slow under load
│
├── Which part is at 100%? (CPU, workers, connections, database)
│     └── Only this part is worth improving
└── Still unknown? ─► measure first. Do not add servers on a guess
```

---

## 5. Tradeoffs

| Choice | You win | You pay |
| :--- | :--- | :--- |
| Expand and contract | No downtime, always a way back | Several releases, and some ugly code for a while |
| One maintenance window | Simple, one step | Users are locked out; if it goes wrong, the pressure is high |
| Two API versions | Users move when they can | You maintain and test both |
| Feature flags | Switch off in a second | Many combinations; old flags become traps |
| Strict check at the start | Errors appear early | A small mistake in an unimportant setting stops the program |
| Long time for the goodbye | No request is cut | Releases take longer |
| Much headroom | Calm on bad days | You pay for idle machines |
| Little headroom | Cheap | One lost Pod can start a chain reaction |

---

## 6. Hands-on

You need Docker with Compose. On Windows, use the WSL terminal. For 6.3 you need two terminals, T1 and T2, both in the folder of the lab.

### 6.1 Create a small service

1. Create a folder:
   ```bash
   mkdir -p ~/deploy-lab
   ```
2. Go there:
   ```bash
   cd ~/deploy-lab
   ```
3. Create the program:
   ```bash
   nano app.py
   ```
   ```python
   import os, signal, threading, time
   from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

   VERSION = os.environ["VERSION"]
   WORK = float(os.environ["WORK_SECONDS"])
   POLITE = os.environ["POLITE"] == "yes"

   workers = threading.Semaphore(4)
   ready = True

   class App(BaseHTTPRequestHandler):
       def answer(self, code, text):
           self.send_response(code)
           self.end_headers()
           self.wfile.write((text + "\n").encode())

       def do_GET(self):
           if self.path == "/livez":
               self.answer(200, "alive")
           elif self.path == "/readyz":
               self.answer(200 if ready else 503, "ready" if ready else "not ready")
           elif self.path == "/version":
               self.answer(200, "version " + VERSION)
           elif self.path == "/slow":
               time.sleep(8)
               self.answer(200, "order saved")
           elif self.path == "/work":
               with workers:
                   time.sleep(WORK)
               self.answer(200, "done")
           else:
               self.answer(404, "unknown path")

       def log_message(self, *args):
           pass

   ThreadingHTTPServer.request_queue_size = 128
   server = ThreadingHTTPServer(("", 8080), App)
   server.daemon_threads = False

   def stop(signum, frame):
       global ready
       ready = False
       print("stop signal: no new work, finishing open work", flush=True)
       threading.Thread(target=server.shutdown).start()

   if POLITE:
       signal.signal(signal.SIGTERM, stop)

   print("started, version " + VERSION, flush=True)
   server.serve_forever()
   server.server_close()
   print("all work finished, goodbye", flush=True)
   ```
   Section 7.1 explains the important lines.
4. Create the Compose file:
   ```bash
   nano compose.yaml
   ```
   ```yaml
   services:
     app:
       image: python:3.13-alpine
       init: true
       working_dir: /app
       volumes:
         - .:/app:ro
       command: python app.py
       ports:
         - "127.0.0.1:8090:8080"
       stop_grace_period: 20s
       environment:
         VERSION: "1.0"
         WORK_SECONDS: "0.05"
         POLITE: "no"
     load:
       image: grafana/k6:2.4.0
       profiles: ["tools"]
       volumes:
         - .:/scripts:ro
   ```

| Line | Meaning |
| :--- | :--- |
| `init: true` | A small helper that passes signals on to our program |
| `ports: 127.0.0.1:8090:8080` | Port 8090 on your laptop leads to port 8080 in the container. Only your laptop can reach it |
| `stop_grace_period: 20s` | After the polite signal, wait up to 20 seconds before the hard stop. The default in Docker is 10 |
| `VERSION`, `WORK_SECONDS`, `POLITE` | Our configuration |
| `load` with `profiles: ["tools"]` | A second container for the load test. It does not start by itself |

### 6.2 Ask for the health

1. Start the service:
   ```bash
   docker compose up -d
   ```
2. Ask who it is:
   ```bash
   curl http://localhost:8090/version
   ```
   **What you should see**: `version 1.0`.
3. Ask if it is ready. `-i` also shows the status code:
   ```bash
   curl -i http://localhost:8090/readyz
   ```
   **What you should see**: a first line that ends with `200 OK`, and at the end `ready`.

**If it does not work:**

- `Connection refused` or `Connection reset`: wait three seconds and try again.
- `port is already allocated`: another program uses 8090. Change it to 8091 in `compose.yaml`, and use 8091 from now on.
- The container is not running: read `docker compose logs app`.

### 6.3 A rude and a polite goodbye

`/slow` plays a customer whose order needs 8 seconds.

1. In T2, start the order:
   ```bash
   curl http://localhost:8090/slow
   ```
2. In T1, stop the service within the next few seconds:
   ```bash
   docker compose stop app
   ```
   **What you should see** in T2: an error such as `curl: (52) Empty reply from server`. The customer does not know whether the order was saved. (This is the question without an answer from Lesson 0030.)
   If T2 already shows `order saved`, you were too slow: the 8 seconds were over. If it says `Connection refused`, you stopped the service before the order began. In both cases, run `docker compose up -d` and repeat steps 1 and 2.
3. In `compose.yaml`, change `POLITE` to `"yes"`. Start again:
   ```bash
   docker compose up -d
   ```
4. Wait three seconds, so that the service can start. In T2, start the order again:
   ```bash
   curl http://localhost:8090/slow
   ```
5. In T1, stop the service again:
   ```bash
   docker compose stop app
   ```
   **What you should see**: T1 waits for some seconds. T2 shows `order saved`. Only then does the service stop.
6. Read its last words:
   ```bash
   docker compose logs --tail 3 app
   ```
   **What you should see**:
   ```text
   app-1  | started, version 1.0
   app-1  | stop signal: no new work, finishing open work
   app-1  | all work finished, goodbye
   ```

The difference is one signal handler. Without it, every release cuts somebody off.

### 6.4 A wrong setting

1. In `compose.yaml`, change `WORK_SECONDS` to `"fast"`.
2. Start:
   ```bash
   docker compose up -d
   ```
   **What you should see**: `Started`. Do not trust this word. It only means that the container was started.
3. Look closer:
   ```bash
   docker compose ps -a
   ```
   **What you should see**: `Exited (1)`. If you still see `Up`, wait a second and ask again.
4. Ask why:
   ```bash
   docker compose logs --tail 3 app
   ```
   **What you should see**: `ValueError: could not convert string to float: 'fast'`.

The program refused to start with a wrong value. That is good. In Kubernetes, the rollout would stop here, and the old version would keep working.

5. Change the value back to `"0.05"`, and start again:
   ```bash
   docker compose up -d
   ```

### 6.5 Two versions, one table

Now we change a table while an "old app" and a "new app" both use it. You play both apps by typing their SQL.

1. Start a database:
   ```bash
   docker run -d --name pg-expand -e POSTGRES_PASSWORD=practice-only postgres:17
   ```
2. Open it. If you see a connection error, wait a few seconds and try again:
   ```bash
   docker exec -it pg-expand psql -U postgres
   ```
3. Create the old table with 3,000 payments. The amount is in euros:
   ```sql
   CREATE TABLE payments (id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY, amount int NOT NULL);
   ```
   ```sql
   INSERT INTO payments (amount) SELECT n FROM generate_series(1, 3000) AS n;
   ```
4. **The wrong way, first.** Rename directly:
   ```sql
   ALTER TABLE payments RENAME COLUMN amount TO amount_cents;
   ```
   The old app is still running, and saves a payment:
   ```sql
   INSERT INTO payments (amount) VALUES (50);
   ```
   **What you should see**: `ERROR: column "amount" of relation "payments" does not exist`. Every old copy fails until it is replaced. Undo it:
   ```sql
   ALTER TABLE payments RENAME COLUMN amount_cents TO amount;
   ```
5. **Expand.** Protect the others from a long wait, and add the new column. It may be empty:
   ```sql
   SET lock_timeout = '3s';
   ```
   ```sql
   ALTER TABLE payments ADD COLUMN amount_cents int;
   ```
6. The old app saves a payment:
   ```sql
   INSERT INTO payments (amount) VALUES (50);
   ```
   **What you should see**: `INSERT 0 1`. It did not notice anything.
7. The new app is released. It writes **both**:
   ```sql
   INSERT INTO payments (amount, amount_cents) VALUES (70, 7000);
   ```
8. When all old copies are gone, fill the old rows, in groups of 1,000:
   ```sql
   UPDATE payments SET amount_cents = amount * 100
   WHERE id IN (SELECT id FROM payments WHERE amount_cents IS NULL LIMIT 1000);
   ```
   Repeat the same command until it says `UPDATE 0`.
   **What you should see**: `UPDATE 1000` three times, then `UPDATE 1`, then `UPDATE 0`. The single one is the payment from step 6.
9. Check before you go on. Do both columns agree everywhere?
   ```sql
   SELECT count(*) FROM payments WHERE amount_cents IS DISTINCT FROM amount * 100;
   ```
   `IS DISTINCT FROM` means "is different", and it also notices empty values.
   **What you should see**: `0`.
10. The app of the next release reads the new column. Before the release after that, which stops writing the old column, the old one must be allowed to be empty:
    ```sql
    ALTER TABLE payments ALTER COLUMN amount DROP NOT NULL;
    ```
11. The newest app writes only the new column:
    ```sql
    INSERT INTO payments (amount_cents) VALUES (9900);
    ```
    **What you should see**: `INSERT 0 1`. Without step 10, this would be an error.
12. **Contract.** Days later, when no old copy is left and nobody wants to go back. ⚠️ This deletes data for ever:
    ```sql
    ALTER TABLE payments DROP COLUMN amount;
    ```
13. Leave with `\q`.

### 6.6 Find the limit

The path `/work` has 4 workers, and each request needs 0.05 seconds. The theory from 3.6 says: 80 per second. Let us see.

1. Create the test. It is written for **k6**, a free tool for load tests:
   ```bash
   nano load.js
   ```
   ```javascript
   import http from 'k6/http';

   export const options = {
     scenarios: {
       customers: {
         executor: 'constant-arrival-rate',
         rate: Number(__ENV.RATE),
         timeUnit: '1s',
         duration: '10s',
         preAllocatedVUs: 200,
         maxVUs: 800,
       },
     },
     thresholds: {
       http_req_duration: ['p(95)<300'],
       http_req_failed: ['rate<0.01'],
     },
   };

   export default function () {
     http.get('http://app:8080/work');
   }
   ```
   | Line | Meaning |
   | :--- | :--- |
   | `constant-arrival-rate` | New customers arrive at a fixed speed, also when the service becomes slow |
   | `rate` and `timeUnit` | So many per second. We pass the number from outside |
   | `duration` | For 10 seconds |
   | `maxVUs` | At most 800 artificial customers at the same time. VU means *virtual user* |
   | `p(95)<300` | Our definition of "good": 95 of 100 answers within 300 ms |
   | `rate<0.01` | Fewer than 1% errors |

2. Begin with 40 per second:
   ```bash
   docker compose run --rm load run -e RATE=40 /scripts/load.js
   ```
   **What you should see**: a long report. Look for the part `THRESHOLDS`, and for the line `http_req_duration`. The p95 is a little more than 50 ms. There is a green check mark.
   If all requests fail, the service is not running, or it still has the wrong setting from 6.4. Check `compose.yaml`, run `docker compose up -d`, and try again.
3. Try 70:
   ```bash
   docker compose run --rm load run -e RATE=70 /scripts/load.js
   ```
   **What you should see**: almost the same time. The service is busier, but the customers do not feel it.
4. Try 120:
   ```bash
   docker compose run --rm load run -e RATE=120 /scripts/load.js
   ```
   **What you should see**: a red cross. The p95 is now **several seconds**.

A measurement on one laptop gave these numbers. Yours will be similar, but not equal:

| Customers per second | Half of the answers within | 95% within | Finished per second |
| :--- | :--- | :--- | :--- |
| 40 | 0.05 s | 0.05 s | 40 |
| 70 | 0.05 s | 0.05 s | 70 |
| 120 | 2.6 s | 4.9 s | **79** |

**How to read it**: from 70 to 120, the customers increased by 70%. The answer time became almost a hundred times longer. And the service still finishes only about 80 per second. This is the knee, and the theory was right.

### 6.7 Clean up, at the very end

⚠️ Do the exercises in Sections 10 and 12 first. They use this lab. Then remove the containers:

```bash
docker compose down
```

```bash
docker rm -f -v pg-expand
```

---

## 7. Configuration Line by Line

### 7.1 The important lines of `app.py`

| Line | Meaning |
| :--- | :--- |
| `os.environ["VERSION"]` | Read a setting. If it is missing, the program stops at once with an error |
| `float(os.environ["WORK_SECONDS"])` | Must be a number. Here `"fast"` failed in 6.4 |
| `threading.Semaphore(4)` | Four workers, as in Lesson 0032 |
| `200 if ready else 503` | Healthy, or "please send nobody to me" |
| `server.daemon_threads = False` | Do not throw away open requests when the program ends |
| `signal.signal(signal.SIGTERM, stop)` | "When the polite stop signal comes, run the function `stop`" |
| `server.shutdown` | Take no new requests |
| `server.server_close()` | Wait here until all open requests are finished |

### 7.2 The same ideas in Kubernetes

📖 *Read along. You can skip this part on the first read. Lesson 0007 shows the complete file.*

```yaml
spec:
  strategy:
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: shop-api
          image: shop-api:2.0
          readinessProbe:
            httpGet: { path: /readyz, port: 8080 }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /livez, port: 8080 }
            periodSeconds: 10
            failureThreshold: 3
          lifecycle:
            preStop:
              exec:
                command: ["sleep", "5"]
```

| Line | Meaning |
| :--- | :--- |
| `maxUnavailable: 0` | Never have fewer healthy copies than wanted |
| `maxSurge: 1` | One extra copy is allowed during the change |
| `terminationGracePeriodSeconds: 45` | The time for the whole goodbye, including the 5 seconds of `preStop` |
| `readinessProbe` | Traffic only after a "yes" |
| `livenessProbe` with `failureThreshold: 3` | Restart only after three "no" answers in a row |
| `preStop: sleep 5` | Wait 5 seconds **before** the stop signal. In this time, the Service forgets the Pod, and late customers are still served |

Our small app closes its door immediately after the signal. So in Kubernetes it needs this pause. The image must contain the command `sleep`. Very small images do not have it. Newer Kubernetes versions offer a built-in `sleep` action for this case.

**The calculation for the grace period**: pause (5) + longest normal request (for example 30) + some reserve (10) = 45.

### 7.3 A release in phases

📖 *Read along.*

| Phase | What happens | Way back |
| :--- | :--- | :--- |
| 1. Prepare | Expand migration as one Job. Copy new static files | Nothing uses it yet |
| 2. Roll out | New Pods, group by group | Roll back the image. The database fits both |
| 3. Watch | Compare errors and times with before | Roll back |
| 4. Switch on | Feature flag: 1%, 10%, 100% | Switch off |
| 5. Tidy up | Days later: contract migration, remove the flag | ⚠️ None. So wait until you are sure |

Phase 5 is the one that is forgotten. Then the ugly code for two worlds stays for years. Write a ticket for it on the day you begin with phase 1.

---

## 8. What Can You Change?

| Setting | Effect | Advice |
| :--- | :--- | :--- |
| `stop_grace_period`, `terminationGracePeriodSeconds` | Time for the goodbye | Longer than your longest normal request |
| `preStop` pause | Time for the network to forget the Pod | 5 to 15 seconds |
| `lock_timeout` for migrations | Gives up instead of blocking everybody | A few seconds, and then try again |
| Size of the groups in a copy | Load on the database | Start with 1,000. Pause between groups when followers fall behind |
| Number of workers | More work at the same time | Only helps if the workers are the bottleneck. More workers can also overload the database |
| Threshold in the load test | Your definition of "good" | Agree on it with the business people (Lesson 0034) |
| `maxUnavailable`, `maxSurge` | Speed and safety of a rollout | Lesson 0007 explains both |

---

## 9. Troubleshooting: Three Stories

### Story 1: "A few errors at every release"

1. **Symptom**: during each rollout there are 20 to 50 errors with the code 502. Afterwards all is fine.
2. **Gather**: the errors begin exactly when an *old* Pod is stopped, and not when a new one starts.
3. **Think**: open requests are cut, or late requests arrive at a closed door.
4. **Check**: does the program react to SIGTERM? Look at the log of a stopping Pod. There is no goodbye line. The image starts with `CMD sh start.sh`, and the script starts the program as its child. The signal reaches only the script.
5. **Fix**: write `exec` in front of the program in the script, so that it takes the place of the script. Add a signal handler and a `preStop` pause.
6. **Verify**: send requests during a rollout, and count the errors. The goal is zero.

### Story 2: "The rollback made it worse"

1. **Symptom**: version 8 has a mistake. The team rolls back to version 7. Now *everything* fails.
2. **Gather**: version 7 says `column "phone" does not exist`.
3. **Cause**: the migration of version 8 deleted the column `phone`. The code went back. The database did not.
4. **Quick fix**: go forward. Repair the mistake in version 8 and release 8.1. The deleted data can only come from a backup.
5. **Prevention**: never delete in the same release that stops using something. First the release, then days of waiting, then the deletion.

### Story 3: "The load test was green, and the sale was red"

1. **Symptom**: the test promised 1,000 requests per second. On the day of the sale, the shop fell at 300.
2. **Gather**: compare the test with reality. The test database had 500 products, and all requests asked for the same three. Everything came from the cache. The real customers looked at 40,000 products, searched, and filled baskets.
3. **Cause**: the test measured the cache, and not the shop.
4. **Fix**: use a realistic amount of data and a realistic mix of requests. Take the mix from the real logs of a normal day.
5. **Also**: test beyond the expected peak. You want to know *how* it breaks: politely with 503 (Lesson 0032), or with a total silence.

### If you see X, look at Y

| What you see | Where to look |
| :--- | :--- |
| Exit code 137 at every release | The program ignores SIGTERM and is killed after the grace period |
| Exit code 143 | Ended by SIGTERM. Usually normal |
| New Pods start, but the rollout does not continue | Readiness probe, or a wrong setting. Read the log of the new Pod |
| A migration hangs | It waits for a lock. Look for a long transaction (Lesson 0030) |
| Only some requests fail during a rollout | Old and new versions do not fit together |
| More Pods, but not more throughput | The bottleneck is somewhere else, often the database |

---

## 10. Key Callouts

### ⚠️ Exam Alert

- SIGTERM can be handled by the program. SIGKILL cannot.
- The grace period in Kubernetes is 30 seconds by default, and it **includes** the time of the `preStop` hook.
- Readiness "no" → no traffic. Liveness "no" → restart.
- Adding an optional field is safe. Demanding a new field is a breaking change.
- After the knee, more load does not give more throughput, only longer waiting.

### 🧠 Retrieval Practice

1. Why must an old and a new version work together, even if the rollout takes only one minute?
2. Why is it useful to wait some seconds before a Pod stops?
3. What is a bottleneck, and why does it matter which part you improve?

### ⚡ Common Mistake

Putting the migration and the code that depends on it into one step: "At the start, the new version renames the column." In the same second, all old copies break. And you cannot go back. Split it. It feels slow, and it is the fastest safe way.

### 📋 Key Concept

**Every step must fit to its neighbours.** If each release works with the one before and the one after, then you can stop, wait or go back at any time. This one rule covers database tables, APIs, messages and configuration.

### 💡 Pro Tip

Before each release, ask: "How do we go back, and how long does it take?" If the answer is "We cannot", you have found the riskiest part of the plan. Split it, or do it at a quiet hour with everybody awake.

### 🔬 Hands-On Exercise

Double the capacity, and test your theory.

1. In `app.py`, change `Semaphore(4)` to `Semaphore(8)`.
2. Calculate the new limit first. Write it down.
3. Restart the service, so that it reads the changed file:
   ```bash
   docker compose restart app
   ```
4. Run the test with a rate of 120:
   ```bash
   docker compose run --rm load run -e RATE=120 /scripts/load.js
   ```
   **What you should see**: a green check mark. The p95 is again a little over 50 ms.
5. Now find the new knee. Try 150 and 200.
   **What you should see**: 150 is fine, 200 is not. The limit is about 160.

In real life, this is rarely so easy. Eight workers also ask the database twice as often.

---

## 11. Cheat Sheet

| Topic | Rule |
| :--- | :--- |
| Start | Check the configuration, print the version, hide the secrets |
| Health | Alive: almost nothing. Ready: only what belongs to this copy |
| Stop | Not ready → pause → no new work → finish → close → exit |
| Table | Expand → write both → copy → read new → allow empty → write new only → contract |
| API | Ask for no more, give no less |
| Capacity | Limit = workers ÷ seconds per request. Plan with about 60% |
| Test | Realistic data, realistic mix, past the limit |

| Goal | Command |
| :--- | :--- |
| Stop politely, see the last words | `docker compose stop app`, then `docker compose logs --tail 5 app` |
| Watch a rollout | `kubectl rollout status deployment/shop-api` |
| Go back | `kubectl rollout undo deployment/shop-api` |
| Give up on a lock quickly | `SET lock_timeout = '3s';` |
| Load test | `docker compose run --rm load run -e RATE=40 /scripts/load.js` |

With Argo CD (Lesson 0014), you go back with a change in git, and not with `rollout undo`.

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. What is the difference between deploying and releasing?
2. Why should a program stop immediately when a setting is wrong?
3. Name the order of a graceful shutdown.
4. What is the difference between a load test and a soak test?

### B. Command Practice (predict before running)

1. You set `POLITE` to `"yes"` and `stop_grace_period` to `3s`. A customer calls `/slow`, and you stop the service one second later. What does the customer see?
2. In 6.5, step 8, you forget to repeat the `UPDATE`. What does the check in step 9 show?
3. The service has 4 workers. You change `WORK_SECONDS` to `"0.1"`. What is the new limit?

### C. Output Reading

This is a shortened report of a load test:

```text
  THRESHOLDS
    http_req_duration
    ✗ 'p(95)<300' p(95)=3.0s
    http_req_failed
    ✓ 'rate<0.01' rate=0.00%

    http_reqs......: 2000   151.9/s
```

The test sent 200 requests per second, for 10 seconds.

1. Did the service make errors?
2. Is it good enough?
3. What is its limit, roughly?

### D. Troubleshooting Scenario

`shop-api` 3.0 is rolling out. Half of the Pods are new. Suddenly the *old* Pods write errors: `unknown payment type "gift-card"`. The new version saves payments with this new type.

- **Hint 1**: Who writes, and who reads?
- **Hint 2**: Which release was missing in between?

### E. Practical Challenge

`shop-api` must answer 600 requests per second at the peak. You measured that one Pod has 5 workers, and a request takes 0.1 seconds.

1. What is the limit of one Pod?
2. How many Pods do you plan, with 60% and one spare Pod?
3. Each worker holds one database connection. How many connections do you need? The database allows 200. What do you propose?
4. The longest normal request takes 20 seconds. Choose `terminationGracePeriodSeconds`.

### F. Competency Checklist

- [ ] I have seen a request that was cut, and one that was saved by a graceful shutdown.
- [ ] I can say what belongs in a liveness and in a readiness check.
- [ ] I can change a column in steps, and explain each step.
- [ ] I can tell a safe API change from a breaking one.
- [ ] I have found the limit of a service with a load test.
- [ ] I can calculate the number of Pods with headroom.
- [ ] I ask "How do we go back?" before each release.

### Multiple-Choice Assessment

#### Question 1
You want to remove a column that nobody needs any more. What is the right order?
- A) Delete the column, then release code that does not use it
- B) Release code that does not use it, wait, then delete the column
- C) Do both at the same time
- D) Rename the column to `old`

#### Question 2
Which change of an API can break existing users?
- A) A new optional field in the request
- B) A new path
- C) A field `price` that now contains cents, and no longer euros
- D) A new field in the answer

#### Question 3
A service is at its limit of 80 requests per second. 120 arrive every second. What happens?
- A) It finishes 120, only a little more slowly
- B) It finishes about 80, and the waiting time grows and grows
- C) It finishes nothing
- D) It starts more workers by itself

#### Question 4
Why is there a pause in the `preStop` hook?
- A) So that the program can load its cache
- B) So that the Service can stop sending new requests before the program closes its door
- C) So that the database can make a backup
- D) So that the logs become shorter

---

## Answer Key

### Section A
1. Deploying brings the code to production. Releasing lets the customers use it. A feature flag separates the two.
2. The mistake is visible at once, while somebody is still watching. In a rolling update, the old version keeps working. Otherwise the error appears hours later, in a place that has nothing to do with the cause.
3. Say "not ready", keep serving for a moment, take no new work, finish the open work, close connections, exit.
4. A load test asks if the peak is fine. A soak test runs for many hours, and finds slow problems, such as memory that is never given back.

### Section B
1. An error such as `Empty reply`. The program wanted to be polite, but after 3 seconds Docker stopped it hard. The time for the goodbye must be longer than the longest request.
2. About 2,001 rows. The first group of 1,000 is done, and the rest is still empty.
3. 4 ÷ 0.1 = 40 requests per second.

### Section C
1. No. All answers were correct.
2. No. 95% of the answers needed up to 3.0 seconds. The goal was 300 ms. "No errors" does not mean "good".
3. About 150 per second. It received 200 per second and finished about 152. The rest had to wait. So the 2,000 requests needed about 13 seconds, and not 10.

### Section D
The new version writes something that the old version cannot read. During a rollout, both use the same data. This is missing *forward compatibility* (Lesson 0028).

*Now*: stop the rollout. If there is a feature flag for gift cards, switch it off. Payments of this type are already in the table, so a rollback alone does not help: the old Pods would still meet them. Finishing the rollout quickly may be the better way, if the new version is otherwise healthy.
*The right way*: first a release that can **read** the new type, but does not write it. When all Pods have it, switch on the **writing** with a flag or in the next release.

### Section E
1. 5 ÷ 0.1 = 50 per second.
2. 60% of 50 is 30. 600 ÷ 30 = 20 Pods, plus 1 = 21 Pods.
3. 21 × 5 = 105 connections. This fits into 200. But think of a rollout with extra Pods, and of other services that use the same database. Agree on a fixed share for each service.
4. For example 5 (pause) + 20 (longest request) + 10 (reserve) = 35 seconds.

### Multiple-Choice Answers

**Question 1: B**
- **Why B is right**: when the column disappears, nobody uses it. And during the waiting time, you can still go back.
- **Why A is wrong**: the running code still asks for the column and fails.
- **Why C is wrong**: during the rollout, old copies are still running.
- **Why D is wrong**: for the old code, a renamed column is a missing column.

**Question 2: C**
- **Why C is right**: the name is the same, but the meaning changed. Nobody gets an error. Everybody calculates wrong prices.
- **Why A is wrong**: old callers leave it out, and that is allowed.
- **Why B is wrong**: nobody uses the new path yet.
- **Why D is wrong**: careful readers ignore unknown fields.

**Question 3: B**
- **Why B is right**: the workers are all busy. Each second, 40 more requests wait.
- **Why A is wrong**: the limit is the limit. You saw 79 in the lab, not 120.
- **Why C is wrong**: it still works at full speed. (But without a limit for the queue, most answers come too late.)
- **Why D is wrong**: a program does this only if somebody built it. An autoscaler can add Pods, but that needs time (Lesson 0012).

**Question 4: B**
- **Why B is right**: the stop signal and the removal from the Service begin at the same time. The pause gives the removal a head start.
- **Why A is wrong**: a cache is loaded at the start, not at the end.
- **Why C is wrong**: a backup has nothing to do with this.
- **Why D is wrong**: the pause does not change the logs.

---

## Where to go next

Go to **Lesson 0034: SRE, SLOs, Error Budgets and Monitoring**. You have used the word "good" many times in this lesson. Next, you will learn how to define it, measure it, and make decisions with it.

## Further reading

- Michael T. Nygard, *Release It!*, 2nd edition (2018), Chapters 8 "Processes on Machines", 10 "Control Plane", 13 "Design for Deployment", 14 "Handling Versions", 15 (a story about a launch) and 16 "Adaptation".
- Kubernetes documentation, "Pod Termination": `https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/`
- Grafana k6 documentation, "Thresholds": `https://grafana.com/docs/k6/latest/using-k6/thresholds/`
