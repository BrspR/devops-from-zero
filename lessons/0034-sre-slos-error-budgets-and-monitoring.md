# Lesson 0034: SRE, SLOs, Error Budgets and Monitoring

> Part 3 of 4 about running systems for real people (0032–0035). You will run a small shop, measure how good it is, break it on purpose, and watch an alert wake up. All of it happens on your laptop.

## Before you start

**After this lesson you will be able to:**

- Say in one sentence what a Site Reliability Engineer does.
- Tell SLI, SLO and SLA apart.
- Calculate an error budget, in minutes and in requests.
- Use the budget to decide: release something new, or repair first?
- Recognise toil, and say what to do about it.
- Name the four golden signals.
- Read a counter and a histogram, and write a few useful Prometheus queries.
- Write an alert that wakes people only when customers suffer.

**Read these lessons first:**

- Lesson 0014, section 3.5: metrics, logs, traces, Prometheus and Alertmanager.
- Lesson 0028, section 2.4: percentiles.
- Lesson 0033: capacity and load tests.
- Lesson 0003: Docker Compose, for the lab.

**A plan for several sittings**

| Sitting | Read | Then do |
| :--- | :--- | :--- |
| First | Sections 1 and 2, then 3.1 to 3.3 | Exercise B in Section 12: a little arithmetic on paper |
| Second | 3.4 and 3.5 | 6.1 to 6.4: measure the shop |
| Third | 3.6 | 6.5 and 6.6: alerts |
| Fourth | 3.7, and Sections 4, 5 and 7 to 9 | The other exercises, then 6.7 |

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| SRE | Site Reliability Engineering: running systems with the methods of software engineers |
| Reliable | It does what the users need, when they need it |
| Availability | The share of requests (or of time) that works |
| SLI | Service Level Indicator: a **measurement** of how good we are |
| SLO | Service Level Objective: the **goal** for this measurement |
| SLA | Service Level Agreement: a **contract** with consequences |
| Error budget | How much may go wrong before we miss the goal |
| Burn rate | How fast we are using up the budget |
| Toil | Repeated work by hand that a machine could do |
| Metric | A number that is measured again and again |
| Counter | A metric that only goes up, such as the number of requests |
| Gauge | A metric that goes up and down, such as the temperature |
| Histogram | A metric that sorts measurements into groups, such as "faster than 0.3 s" |
| Scrape | Prometheus visits a program and reads its numbers |
| PromQL | The language for asking questions to Prometheus |
| Symptom | What the user feels |
| Cause | Why it happens |

---

## 1. What Is It?

### The problem in daily life

Two people run a bus line.

The first one says: "Our buses must never be late!" So the drivers are afraid. Nobody dares to try a new route. And the buses are still late sometimes, because there is snow, and there are traffic jams.

The second one says: "95 of 100 buses should arrive within 5 minutes of the plan." Every month they count. In a good month, 97 of 100 were fine. There is some room, so they try a new route. In a bad month it was 92. They stop the experiments and repair the old buses.

The second person has a **number**. With a number you can make calm decisions. Without one, you have only fear or hope.

### In computers

**Site Reliability Engineering** (SRE) began at Google. The idea: let people who can program run the systems, and let them use numbers and software, not heroism and night shifts.

How does this fit to DevOps? DevOps is a way of working together: development and operations share one goal (Lesson 0001). SRE is one concrete way to do this, with clear rules and numbers.

### The three words that everyone mixes up

| Word | Question | Bus line | Web shop |
| :--- | :--- | :--- | :--- |
| **SLI** | How good are we *now*? | "Last month, 97% were on time" | "In 30 days, 99.93% of requests worked" |
| **SLO** | How good do we *want* to be? | "95% on time" | "99.9% should work" |
| **SLA** | What happens if we *miss* it? | "Then you get your money back" | "Below 99.5%, the customer pays 10% less" |

A picture to remember: the SLI is the **thermometer**. The SLO is the **temperature you want** in the room. The SLA is the **contract with your tenant**.

---

## 2. Why Do We Use It?

### Why not 100%?

"Our goal is 100%." It sounds responsible. It is not, for three reasons.

1. **Nobody can feel it.** Your customer uses a phone. The mobile network fails more often than your shop. If you go from 99.99% to 99.999%, the customer sees no difference.
2. **Every extra nine is expensive.** A second data centre, a second team, slower releases. As a rough rule, each nine costs many times more than the one before.
3. **100% means standing still.** Most problems begin with a change. If nothing may ever fail, you may never change anything.

So the right question is not "How do we avoid every error?" It is: **"How reliable is reliable enough for our users?"**

### Peace between two teams

Developers want to release new things. Operations people want calm. This is an old conflict, and both are right. Without numbers, the louder person wins.

An SLO ends this argument. As long as we are better than the goal, release. When we are worse, repair. Nobody has to shout. The number decides, and both teams agreed on it before.

### When do you not need this?

- For a product with ten test users, talk to these ten people.
- An SLO that nobody uses for a decision is decoration. Begin with **one** service and **one or two** goals.

---

## 3. How Does It Work?

### 3.1 Choosing a good SLI

Begin with the user, not with the machine. What does a person want when they click "Pay"?

| The user thinks | The measurement | Name |
| :--- | :--- | :--- |
| "Does it work?" | Share of requests without an error of ours | Availability |
| "Is it quick?" | Share of requests that are faster than 300 ms | Latency |
| "Is it right?" | Share of payments with the correct amount | Correctness |
| "Is it up to date?" | Share of reports that are younger than one hour | Freshness |
| "Is my data still there?" | Share of saved things that we can still read | Durability |

Notice that all of them have the same form:

```text
          good events
SLI  =  ───────────────  × 100%
          all events
```

**In words**: count the good ones, divide by all. The result is between 0% and 100%. This form is easy to understand, and it works for almost everything.

CPU usage is **not** a good SLI. No customer has ever called to say: "Your CPU is at 90%."

Two details need a decision, and you should write it down:

- **What counts as an error?** An answer with 500 is our mistake. An answer with 404, because somebody typed a wrong address, usually is not.
- **Where do we measure?** Inside the service it is easy, but you do not see requests that never arrived. At the gateway you see more. In the browser of the user you see everything, but it is harder to collect.

### 3.2 Choosing the goal

A complete SLO has four parts:

> **99.9%** of the **payment requests** are answered **without an error of ours and within 1 second**, measured over **30 days**.

The four parts are: how much, of what, what "good" means, and over which time.

Some advice:

- **Do not take today's value as the goal without thinking.** Perhaps you are better than anybody needs, and it costs you your weekends. Perhaps you are worse than the users can accept.
- **Few goals.** If you have thirty SLOs, you have none.
- **Different goals for different things.** Paying must work almost always. The page "You may also like" may fail more often.
- **Be stricter inside than outside.** If the contract (SLA) says 99.5%, the inner goal (SLO) should be about 99.9%. So you notice trouble before it costs money.
- **Begin loosely.** It is easy to make a goal stricter later. The other way round is embarrassing.

**Chains are weaker than their links.** Your service needs three others, and each works 99.9% of the time. If one of them fails, you fail:

```text
0.999 × 0.999 × 0.999  =  0.997   →  99.7%
```

**In words**: with three hard dependencies, you cannot promise 99.9% yourself. You need a fallback (Lesson 0032), or a smaller promise.

### 3.3 The error budget

If the goal is 99.9%, then 0.1% **may** fail. This is not a shame. It is a **budget**, like money that you may spend.

**In time**, for 30 days (43,200 minutes):

| SLO | May fail | In 30 days |
| :--- | :--- | :--- |
| 99% | 1% | 7 hours 12 minutes |
| 99.5% | 0.5% | 3 hours 36 minutes |
| 99.9% | 0.1% | 43 minutes |
| 99.95% | 0.05% | 22 minutes |
| 99.99% | 0.01% | 4 minutes 19 seconds |
| 99.999% | 0.001% | 26 seconds |

Look at the last line. A person needs more than 26 seconds to find their glasses. A goal of "five nines" means that machines must repair everything without people.

**In requests**, the same idea. The shop gets 10 million requests in 30 days, and the goal is 99.9%:

```text
budget           10,000,000 × 0.001            =  10,000 failed requests
bad release      2% of requests fail, for 1 hour
                 about 14,000 requests per hour × 0.02  =  280 failed
used             280 ÷ 10,000                  =  2.8% of the budget
```

**In words**: this release was not nice, but it was no drama. You still have 97% of your budget. Without the number, there would have been a long, angry meeting.

**What do you do with the budget?** Agree on a simple policy *before* you need it:

| Budget left | What we do |
| :--- | :--- |
| More than half | Release normally. Try things |
| Less than half | Smaller releases, a longer canary phase |
| Nothing left | No new functions. Only repairs, until we are back inside the goal |

This policy needs a signature from the boss of development and the boss of operations. Otherwise it disappears on the first hard day.

**And if the budget is never used?** Then you are too careful, or your goal is too low. You could release faster, or save money.

**Burn rate** is the speed. Burn rate 1 means: at this speed, the budget lasts exactly 30 days. Burn rate 10 means: it is gone in 3 days.

```text
burn rate  =  share of errors now  ÷  allowed share of errors
           =  2%  ÷  0.1%  =  20      →  the budget is gone in 30 ÷ 20 = 1.5 days
```

You will need this number for good alerts in 3.6.

👉 **Now try Exercise B in Section 12.** You need only paper, and the answers are in the answer key.

### 3.4 The four golden signals

If you can measure only four things about a service, measure these:

| Signal | Question | Example |
| :--- | :--- | :--- |
| **Latency** | How long does it take? | 95% within 200 ms |
| **Traffic** | How much is wanted? | 120 requests per second |
| **Errors** | How much fails? | 0.2% |
| **Saturation** | How full is it? | 38 of 40 database connections are in use |

Two traps:

- **Measure the time of errors separately.** An error is often very fast. If the database is down, the service says "500" after 2 milliseconds. The average time looks wonderful, while everything is broken.
- **Saturation is the early warning.** The other three show pain that is already there. "The disk will be full in 4 hours" gives you time.

### 3.5 How the numbers come to Prometheus

You know from Lesson 0014 that Prometheus **visits** the programs and reads a text page. This is called a **scrape**. Now we look at the kinds of numbers on this page.

```text
http_requests_total{code="200"} 890                    ← counter
http_requests_total{code="500"} 50
http_requests_in_progress 3                            ← gauge
http_request_duration_seconds_bucket{le="0.1"} 886     ← histogram
http_request_duration_seconds_bucket{le="1"} 902
http_request_duration_seconds_bucket{le="+Inf"} 940
```

**Counter.** It only goes up, like the kilometre counter in a car. "940 since the start" is not interesting. "How many *per second*?" is. The function `rate()` calculates this from two readings.

**Gauge.** It goes up and down. You read it directly, like a thermometer.

**Histogram.** It answers the question "How many were faster than ...?" `le` means "less than or equal". In the example, 886 requests needed 0.1 seconds or less, and 902 needed 1 second or less. The second number **includes** the first. `+Inf` (infinite) includes everything.

Why this strange form? A percentile cannot be calculated from other percentiles. If Pod A has a p95 of 100 ms, and Pod B has 300 ms, then the p95 of both together is **not** 200 ms. But the numbers in the groups can be added. So Prometheus adds the groups of all Pods first, and calculates the percentile afterwards.

**Four queries for everyday life:**

| Question | PromQL |
| :--- | :--- |
| How many requests per second? | `sum(rate(http_requests_total[1m]))` |
| Which share fails? | `sum(rate(http_requests_total{code=~"5.."}[1m])) / sum(rate(http_requests_total[1m]))` |
| How long do 95% need at most? | `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[1m])))` |
| Which share is faster than 0.3 s? | `sum(rate(http_request_duration_seconds_bucket{le="0.3"}[1m])) / sum(rate(http_request_duration_seconds_count[1m]))` |

Read them from the inside to the outside. `[1m]` means "look at the last minute". `rate` makes "per second" out of it. `sum` adds all Pods. `code=~"5.."` means "the code begins with 5 and has two more characters".

👉 **Now try 6.1 to 6.4.**

### 3.6 Alerts: wake people only for pain

An alert at 3 in the morning costs a person their sleep. It must be worth it. Ask four questions about each alert:

1. Do users suffer now, or very soon?
2. Must somebody act **now**, or is tomorrow at ten also fine?
3. Is there something that the person can do?
4. Is a human really needed, or could a machine do it?

If one answer is "no", it is not a night alert. It is a ticket, or a line on a dashboard.

**Alert on symptoms, not on causes.**

| Cause (bad for waking people) | Symptom (good) |
| :--- | :--- |
| CPU is at 90% | 5% of the payments fail |
| One Pod has restarted | The page needs 4 seconds |
| One of three database copies is gone | Customers cannot log in |

Why? The CPU can be at 90% while all customers are happy. That is even good: you use what you pay for. On the other hand, there are a thousand possible causes, and you will never think of all of them. But there are only a few symptoms. An alert for a symptom also finds the causes that nobody expected.

Causes are still useful. They belong on the dashboard, where you look *after* the alert.

There is one exception: things that will certainly hurt soon. "The disk is full in 4 hours" or "the certificate ends in 5 days" are good alerts, although nobody feels them yet.

**Alert fatigue.** If 50 alerts arrive every day, and 49 are not important, people stop reading them. Then they miss the 50th. Too many alerts are as dangerous as none. Delete alerts that nobody needs. This takes courage, and it is good work.

**The burn rate as an alert.** "Errors above 1%" is a clumsy rule. Is it for one minute, or for a day? The burn rate is better: "At this speed, the budget for the month is gone in two days." A fast burn wakes somebody. A slow burn becomes a ticket for the morning.

👉 **Now try 6.5 and 6.6.**

### 3.7 Toil: the work that eats your week

**Toil** is work with most of these signs:

- You do it by hand.
- You do it again and again.
- A machine could do it.
- It is a reaction to something, not a plan.
- Afterwards, nothing is better than before.
- It grows with the number of customers.

Examples: restarting a stuck service each Monday. Creating accounts by copy and paste. Renewing certificates by hand. Clicking away the same alert.

Not everything unpleasant is toil. Meetings are not toil. Cleaning up old code is not toil, because afterwards something is better.

Why is it dangerous? If the number of customers doubles, toil doubles too. One day the team only fights fires. Nobody has time to build the thing that would prevent the fire. The people become tired and leave.

The well-known rule from Google: **at most half of the working time may be toil and similar operations work.** The other half belongs to improvements.

**How to begin:**

1. For two weeks, everybody writes down what they do by hand, and for how long.
2. Sort by total time per month.
3. Take the biggest one. Can you remove the reason? If not, can you automate it? If not, can the user do it themselves?

Removing the reason is better than automating. A script that restarts a broken service every night hides a mistake.

> #### 🔎 Going deeper (optional, skip on first read)
>
> - **RED and USE.** Two other lists for dashboards. RED is for services: rate, errors, duration. USE is for machines: utilisation, saturation, errors. They overlap with the golden signals.
> - **White box and black box.** Metrics from inside a program are *white box*. A test from outside, such as "open the login page each minute from another country", is *black box*. You need both. Only the second one notices that DNS is broken.
> - **Good time or good requests?** An availability by time ("minutes that were good") is easy to explain. An availability by requests is fairer: ten bad minutes at noon hurt more than ten at night.
> - **Windows with a calendar or rolling windows.** "In this month" starts again with a full budget on the first day. "In the last 30 days" moves along. Rolling windows are closer to the memory of the users.
> - **Planned over-delivery is a risk.** If an internal service is much better than its promise, others begin to depend on it as if it could never fail. Some teams switch such a service off now and then, on purpose, to find these hidden dependencies.
> - **Low traffic.** With 20 requests per day, one failure is 5%. Burn rates make no sense there. Use longer windows, artificial test requests, or look at each failure.

---

## 4. Decision Tree

```text
I want to measure something
│
├── Would a user feel it? ─── yes ──► candidate for an SLI
└── Only the machine feels it ──────► dashboard

Should I wake somebody?
│
├── Do users suffer now, or certainly soon?
│     ├── No ───────────────────────► no alert, or a ticket
│     └── Yes
│          ├── Can it wait until the morning? ─── yes ──► ticket
│          └── No
│               ├── Can a machine repair it? ─── yes ──► automate it, tell people later
│               └── No ─────────────────────────────────► wake somebody, with a runbook

May we release today?
│
├── Budget left ────────────────────► yes
└── Budget used up ─────────────────► only repairs and security updates
```

A **runbook** is a short text for the person who is woken up: what does this alert mean, and what do I check first? Lesson 0035 shows one.

---

## 5. Tradeoffs

| Choice | You win | You pay |
| :--- | :--- | :--- |
| High SLO | Trust | Money, slower releases, more night work |
| Low SLO | Speed, low costs | Some users are unhappy |
| Many SLIs | You see more | Nobody looks at them any more |
| Measure in the service | Easy and exact | You do not see what never arrived |
| Measure in the browser | The real experience | More noise. Slow phones are not your fault, but they are in the data |
| Sensitive alerts | Early warning | False alarms and tired people |
| Slow alerts | Quiet nights | You notice real trouble later |
| Many groups in the histogram | More exact percentiles | More data in Prometheus |

---

## 6. Hands-on

You need Docker with Compose. On Windows, use the WSL terminal.

You will start three containers: a shop, artificial customers who buy all the time, and Prometheus. Our goal for this shop: **99% of the requests work**. So the error budget is 1%. This is a loose goal, but it gives friendly numbers for a lab.

### 6.1 Create the files

1. Create a folder:
   ```bash
   mkdir -p ~/slo-lab
   ```
2. Go there:
   ```bash
   cd ~/slo-lab
   ```
3. Create the shop. You do not need to understand every line. It counts its own requests and shows the numbers under `/metrics`:
   ```bash
   nano app.py
   ```
   ```python
   import random, threading, time
   from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

   BUCKETS = [0.05, 0.1, 0.3, 1, 3]
   mode = "good"
   lock = threading.Lock()
   requests = {"200": 0, "500": 0}
   buckets = [0] * len(BUCKETS)
   total_seconds = 0.0
   in_progress = 0

   def metrics():
       lines = ["# TYPE http_requests_total counter"]
       for code, n in requests.items():
           lines.append(f'http_requests_total{{code="{code}"}} {n}')
       count = sum(requests.values())
       lines.append("# TYPE http_request_duration_seconds histogram")
       for limit, n in zip(BUCKETS, buckets):
           lines.append(f'http_request_duration_seconds_bucket{{le="{limit}"}} {n}')
       lines.append(f'http_request_duration_seconds_bucket{{le="+Inf"}} {count}')
       lines.append(f"http_request_duration_seconds_sum {total_seconds:.3f}")
       lines.append(f"http_request_duration_seconds_count {count}")
       lines.append("# TYPE http_requests_in_progress gauge")
       lines.append(f"http_requests_in_progress {in_progress}")
       return "\n".join(lines) + "\n"

   def buy():
       global in_progress, total_seconds
       with lock:
           in_progress += 1
       start = time.monotonic()
       time.sleep(random.uniform(0.02, 0.08))
       if mode == "slow" and random.random() < 0.2:
           time.sleep(random.uniform(0.5, 2))
       code = "500" if mode == "errors" and random.random() < 0.2 else "200"
       seconds = time.monotonic() - start
       with lock:
           in_progress -= 1
           requests[code] += 1
           total_seconds += seconds
           for i, limit in enumerate(BUCKETS):
               if seconds <= limit:
                   buckets[i] += 1
       return int(code), "bought\n" if code == "200" else "error\n"

   class App(BaseHTTPRequestHandler):
       def do_GET(self):
           global mode
           code, text = 404, "unknown path\n"
           if self.path == "/buy":
               code, text = buy()
           elif self.path == "/metrics":
               with lock:
                   code, text = 200, metrics()
           elif self.path in ("/mode/good", "/mode/errors", "/mode/slow"):
               mode = self.path.split("/")[2]
               code, text = 200, "mode is now " + mode + "\n"
           self.send_response(code)
           self.send_header("Content-Type", "text/plain; version=0.0.4")
           self.end_headers()
           self.wfile.write(text.encode())

       def log_message(self, *args):
           pass

   ThreadingHTTPServer(("", 8080), App).serve_forever()
   ```
   With `/mode/errors`, about 20% of the requests fail. With `/mode/slow`, about 20% become slow. `/mode/good` repairs everything.
4. Create the customers. They buy 20 times per second:
   ```bash
   nano customers.py
   ```
   ```python
   import threading, time, urllib.request

   def buy():
       try:
           urllib.request.urlopen("http://shop:8080/buy", timeout=5).read()
       except OSError:
           pass

   while True:
       threading.Thread(target=buy).start()
       time.sleep(0.05)
   ```
5. Tell Prometheus what to visit:
   ```bash
   nano prometheus.yml
   ```
   ```yaml
   global:
     scrape_interval: 5s
     evaluation_interval: 5s
   rule_files:
     - rules.yml
   scrape_configs:
     - job_name: shop
       static_configs:
         - targets: ["shop:8080"]
   ```
6. Create the rules. Section 7.1 explains them line by line:
   ```bash
   nano rules.yml
   ```
   ```yaml
   groups:
     - name: shop
       rules:
         - record: shop:error_ratio:rate1m
           expr: |
             sum(rate(http_requests_total{code=~"5.."}[1m]))
             / sum(rate(http_requests_total[1m]))
         - alert: ShopBurnsBudgetFast
           expr: shop:error_ratio:rate1m > 10 * 0.01
           for: 30s
           labels:
             severity: page
           annotations:
             summary: "Customers see errors. The budget burns more than 10 times too fast."
             runbook: "Look at the last release first."
   ```
7. Create the Compose file:
   ```bash
   nano compose.yaml
   ```
   ```yaml
   services:
     shop:
       image: python:3.13-alpine
       init: true
       working_dir: /app
       volumes:
         - .:/app:ro
       command: python app.py
       ports:
         - "127.0.0.1:8091:8080"
     customers:
       image: python:3.13-alpine
       init: true
       working_dir: /app
       volumes:
         - .:/app:ro
       command: python customers.py
     prometheus:
       image: prom/prometheus:v3.17.0
       volumes:
         - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
         - ./rules.yml:/etc/prometheus/rules.yml:ro
       ports:
         - "127.0.0.1:9090:9090"
   ```
   You know all of these lines from Lessons 0032 and 0033. The two small lines under `prometheus` put our files where Prometheus expects them.

### 6.2 Start and check

1. Start everything:
   ```bash
   docker compose up -d
   ```
2. Look at the raw numbers of the shop:
   ```bash
   curl http://localhost:8091/metrics
   ```
   **What you should see**: a short text page, similar to the one in 3.5. Run the command again. The counters have grown.
3. Open `http://localhost:9090/targets` in your browser. This page shows whom Prometheus visits.
   **What you should see**: one target, `shop`, with the state `UP`.

**If it does not work:**

- The target is `DOWN`: read `docker compose logs shop`. Usually it is a typing mistake in `app.py`.
- The page of Prometheus does not open: read `docker compose logs prometheus`. YAML does not forgive wrong spaces. You can check the rules with:
  ```bash
  docker compose run --rm --entrypoint promtool prometheus check rules /etc/prometheus/rules.yml
  ```
- `port is already allocated`: change `9090` on the left side to `9095`, and use that number in the browser.

### 6.3 Ask questions

Open `http://localhost:9090`. Wait one or two minutes, so that there is enough data. Type each query into the field, and click **Execute**. The tab **Graph** shows a curve.

1. How much traffic?
   ```promql
   sum(rate(http_requests_total[1m]))
   ```
   **What you should see**: a number a little below 20.
2. How many errors?
   ```promql
   shop:error_ratio:rate1m
   ```
   This is the short name from our rules file.
   **What you should see**: `0`.
3. How slow are the slowest 5%?
   ```promql
   histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[1m])))
   ```
   **What you should see**: a number between 0.09 and 0.1 seconds.

A small honest detail: the real value is lower, about 0.08. Prometheus knows only that these requests are "between 0.05 and 0.1". It guesses the position inside the group. **A percentile from a histogram is an estimate.** Put a group border where your goal is. Then this one question has an exact answer.

### 6.4 Make it slow, and compare two numbers

1. In a terminal, make the shop slow:
   ```bash
   curl http://localhost:8091/mode/slow
   ```
2. Wait two minutes. Ask for the average time:
   ```promql
   sum(rate(http_request_duration_seconds_sum[1m])) / sum(rate(http_request_duration_seconds_count[1m]))
   ```
   **What you should see**: about 0.3 seconds. That does not sound terrible.
3. Ask for the share of requests that are faster than 0.3 seconds:
   ```promql
   sum(rate(http_request_duration_seconds_bucket{le="0.3"}[1m])) / sum(rate(http_request_duration_seconds_count[1m]))
   ```
   **What you should see**: about 0.8. So one in five customers waits too long.
4. Run the p95 query from 6.3 again.
   **What you should see**: about 2 seconds.

The average hides the pain. The share of good requests shows it.

5. Repair the shop:
   ```bash
   curl http://localhost:8091/mode/good
   ```

### 6.5 Watch an alert wake up

1. Open `http://localhost:9090/alerts`.
   **What you should see**: `ShopBurnsBudgetFast`, and it is **inactive**.
2. Break the shop:
   ```bash
   curl http://localhost:8091/mode/errors
   ```
3. Look at the alert page for about two minutes. Reload it now and then. If it is still inactive, wait a little longer: the rule looks at a whole minute.
   **What you should see**: first **pending**, and then **firing**.
   - *Inactive*: the condition is not true.
   - *Pending*: it is true, but not yet for 30 seconds. Perhaps it was only a hiccup.
   - *Firing*: it was true for 30 seconds without a break. Now somebody would be woken.
4. Ask for the burn rate. Our budget is 1%, so we divide by 0.01:
   ```promql
   shop:error_ratio:rate1m / 0.01
   ```
   **What you should see**: about 20. At this speed, a budget for 30 days is gone in one and a half days.
5. Repair it:
   ```bash
   curl http://localhost:8091/mode/good
   ```
   **What you should see** after about a minute: the alert is inactive again.

In this lab nobody gets a message, because we did not connect an Alertmanager. In real life, always test the **whole** way, up to the ringing phone. Lesson 0014 told the true story of an alert that fired for months, and nobody received it.

### 6.6 An alert that does not see everything

1. Make the shop slow again:
   ```bash
   curl http://localhost:8091/mode/slow
   ```
2. Watch the alert page for two minutes. (If the alert from 6.5 is still firing, wait until it is inactive. The old errors need a minute to leave the window.)
   **What you should see**: nothing. The alert stays inactive, although one in five customers is angry.

Our rule only knows errors. "Slow" needs its own SLI and its own rule. You will write it in the exercise in Section 10.

3. Repair it:
   ```bash
   curl http://localhost:8091/mode/good
   ```

### 6.7 Clean up, at the very end

⚠️ Do the exercises in Sections 10 and 12 first. They use this lab. To pause, use `docker compose stop`. To continue, use `docker compose start`. When you have finished everything:

```bash
docker compose down -v
```

`-v` also removes the stored numbers of Prometheus. Your files stay in the folder.

---

## 7. Configuration Line by Line

### 7.1 The rules file

| Line | Meaning |
| :--- | :--- |
| `groups`, `name: shop` | A group of rules that belong together |
| `record: shop:error_ratio:rate1m` | Calculate this again and again, and save it under a short name |
| `expr: \|` | The query. The sign `\|` allows several lines in YAML |
| `code=~"5.."` | Only errors of the server |
| `alert: ShopBurnsBudgetFast` | The name of the alert. It should say what is wrong |
| `> 10 * 0.01` | 10 times the budget of 1% |
| `for: 30s` | Must be true for 30 seconds without a break |
| `severity: page` | A label. Alertmanager uses it to decide: wake somebody, or write a ticket |
| `summary` | One sentence for a tired person. It names the effect on the customer |
| `runbook` | What to do first |

⚠️ **A trap for almost everybody.** If there was never an error, many programs do not show the line for `code="500"` at all. Then the query has no result, and an alert on it is silent for the wrong reason. Our shop begins with `500: 0`, so the line always exists. When you write a program, do the same.

### 7.2 A stronger version for real life

📖 *Read along. You can skip this part on the first read.*

Short windows are nervous. Long windows are slow. A good rule uses **both**: the long window proves that it is serious, and the short window proves that it is still happening.

Google's SRE Workbook suggests these values as a start, for an SLO over 30 days:

| Burn rate | Long window | Short window | Budget used by then | Reaction |
| :--- | :--- | :--- | :--- | :--- |
| 14.4 | 1 hour | 5 minutes | 2% | Wake somebody |
| 6 | 6 hours | 30 minutes | 5% | Wake somebody |
| 1 | 3 days | 6 hours | 10% | Ticket |

The first line, written as a rule for an SLO of 99.9%:

```yaml
- alert: PaymentBurnsBudgetFast
  expr: |
    payment:error_ratio:rate1h > 14.4 * 0.001
    and
    payment:error_ratio:rate5m > 14.4 * 0.001
  labels:
    severity: page
```

**In words**: in the last hour *and* in the last 5 minutes, the share of errors was more than 14.4 times the allowed 0.1%, so more than 1.44%. After the repair, the 5-minute value falls quickly, and the alert ends soon.

Where does 14.4 come from? If you want to use at most 2% of a 30-day budget in one hour: 0.02 × 720 hours = 14.4.

### 7.3 An SLO on one page

📖 *Read along. A document like this fits on one page, and everybody can understand it.*

```text
Service:       payment (saves the payments of the customers)
Owner:         team payment
SLI:           requests to POST /payments with an answer below 500
               and within 1 second, divided by all requests.
               Measured at the gateway.
SLO:           99.9% over a moving window of 30 days
Budget:        0.1%. With 10 million requests: 10,000
Not counted:   answers 400 to 499, and our own test requests
If it is gone: no new functions until the value is above 99.9% again.
               Security updates are always allowed.
Next review:   every three months, together with the product owner
```

---

## 8. What Can You Change?

| Setting | Effect | Advice |
| :--- | :--- | :--- |
| The SLO itself | Everything else depends on it | Discuss it every three months, not every week |
| `scrape_interval` | How often Prometheus looks | 15 to 60 seconds is usual. We use 5 for the lab |
| Window in `rate(...[1m])` | Smooth or nervous curve | At least four times the scrape interval |
| Borders of the histogram groups | Where percentiles are exact | One border exactly at your goal |
| `for` | Patience of the alert | Longer means fewer false alarms and later news |
| Labels on metrics | More detail | Never a customer number or a request number. Each new value costs memory (Lesson 0014) |
| Storage time in Prometheus | How far you can look back | The default is 15 days. For an SLO over 30 days you need more, or recording rules in a long-term store |

---

## 9. Troubleshooting: Three Stories

### Story 1: "All dashboards are green, and the phone does not stop ringing"

1. **Symptom**: customers say that they cannot pay. The monitoring shows 0% errors.
2. **Gather**: look at the *traffic*, and not only at the errors. Normally there are 50 payments per minute. Now there are none.
3. **Cause**: a certificate at the gateway has expired. No request reaches the service. No requests, no errors.
4. **Fix**: renew the certificate.
5. **Prevention**: measure at the gateway or from outside. Add an alert for "far less traffic than usual at this hour". Add an alert for certificates that end soon.

### Story 2: "Forty alerts per night"

1. **Symptom**: the person on call is exhausted. Last week a real outage was noticed an hour late.
2. **Gather**: write down all alerts of one month. For each: did somebody do something? For 36 of 40, the answer is no.
3. **Cause**: the alerts were copied from the internet: CPU, memory, restarts of single Pods.
4. **Fix**: delete or change them. Four alerts for symptoms stay. The rest moves to a dashboard or becomes a ticket.
5. **Prevention**: a rule for the team: every alert has a runbook, and every alert without a reaction is discussed in the weekly meeting.

### Story 3: "We reached our SLO, and the customers are still angry"

1. **Symptom**: 99.95% of requests work. The goal is 99.9%. But the complaints grow.
2. **Gather**: what do the angry customers have in common? All of them have very long order lists. For them, the page needs 20 seconds and then shows an empty list, with the code 200.
3. **Cause**: the SLI counts only the code. "200, but empty and late" counts as good. And 5% of the customers have *all* the failures.
4. **Fix**: a better SLI, with time and with content. And a separate look at important groups of customers.
5. **Remember**: the SLO is a tool, and not the truth. If the number and the customers disagree, the customers are right.

### If you see X, look at Y

| What you see | Where to look |
| :--- | :--- |
| A query gives no result | Name of the metric, label, or no data yet. Begin with the name alone, and add the rest step by step |
| `rate()` shows nothing for a new metric | It needs at least two readings in the window |
| A percentile stays exactly at one value | It is at the border of the largest group. Add larger groups |
| The result is `NaN` | A division by zero: there was no traffic |
| The alert stays *pending* | The condition is interrupted before the time in `for` is over |
| The alert is *firing*, but nobody knows | The receiver in Alertmanager (Lesson 0014) |

---

## 10. Key Callouts

### ⚠️ Exam Alert

- SLI = measurement. SLO = goal. SLA = contract with consequences.
- Error budget = 100% − SLO. For 99.9% in 30 days, it is about 43 minutes.
- Four golden signals: latency, traffic, errors, saturation.
- `rate()` is for counters. Never use it on a gauge.
- The groups of a histogram include all smaller groups.
- Never average percentiles.

### 🧠 Retrieval Practice

1. Why is 100% the wrong goal for almost every service?
2. Your budget is used up on day 12. What does the policy in 3.3 say?
3. Why is "CPU at 90%" a poor reason to wake somebody?

### ⚡ Common Mistake

Choosing metrics because they are easy to get. CPU, memory and disk are already there, so they fill the first dashboard. Then something breaks, and nobody can say whether customers are affected. Begin at the other end: write down what the customer wants, and then find a number for it.

### 📋 Key Concept

**An error budget turns "Is it safe?" into "Can we afford it?"** Risk becomes something that you can plan and spend. That is calmer and more honest than the promise that nothing will ever fail.

### 💡 Pro Tip

Look at your SLO together with the people from the product team, once a month, for 15 minutes. Three questions are enough: Did we reach it? What used most of the budget? What do we change? This small meeting does more than any tool.

### 🔬 Hands-On Exercise

Write the missing alert for slow requests. The goal: 99% of the requests are faster than 0.3 seconds.

1. Open `rules.yml`, and add this below the last line. Keep the same distance from the left edge as the other rules:
   ```yaml
         - record: shop:slow_ratio:rate1m
           expr: |
             1 - (
               sum(rate(http_request_duration_seconds_bucket{le="0.3"}[1m]))
               / sum(rate(http_request_duration_seconds_count[1m]))
             )
         - alert: ShopIsSlow
           expr: shop:slow_ratio:rate1m > 10 * 0.01
           for: 30s
           labels:
             severity: page
           annotations:
             summary: "More than 10% of the customers wait longer than 0.3 seconds."
   ```
   The query says: 100% minus the share of fast requests is the share of slow ones.
2. Restart Prometheus, so that it reads the file:
   ```bash
   docker compose restart prometheus
   ```
3. Open `http://localhost:9090/alerts`. **What you should see**: two alerts. If you see only one or none, check the file with the `promtool` command from 6.2.
4. Make the shop slow:
   ```bash
   curl http://localhost:8091/mode/slow
   ```
5. Wait two minutes. **What you should see**: `ShopIsSlow` is firing, and the other one is inactive.
6. Repair the shop with `/mode/good`.

---

## 11. Cheat Sheet

| Formula | Meaning |
| :--- | :--- |
| good ÷ all | SLI |
| 100% − SLO | Error budget |
| 43,200 min × budget | Allowed minutes in 30 days |
| errors now ÷ budget | Burn rate |
| 30 days ÷ burn rate | When is the budget gone? |
| a × b × c | Availability of a chain |

| Goal | PromQL |
| :--- | :--- |
| Per second | `sum(rate(X_total[5m]))` |
| Share of errors | `sum(rate(X_total{code=~"5.."}[5m])) / sum(rate(X_total[5m]))` |
| p95 | `histogram_quantile(0.95, sum by (le) (rate(X_bucket[5m])))` |
| Full in 4 hours? | `predict_linear(node_filesystem_avail_bytes[6h], 4*3600) < 0` |
| Is the target there? | `up` |

`predict_linear` draws a straight line through the last 6 hours, and asks where it will be in 4 hours. This metric comes from the *node exporter*, a helper that measures servers. Our lab does not have it, so there the query has no result.

| Check for an alert | |
| :--- | :--- |
| Do users suffer? | Must it be now? |
| Can the person do something? | Is there a runbook? |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Explain SLI, SLO and SLA with an example from your daily life.
2. Why should the internal goal be stricter than the contract?
3. Name three signs of toil.
4. Why can fast error answers make a dashboard lie?

### B. Calculate (on paper)

1. The SLO is 99.5% over 30 days. How many minutes may the service be down?
2. A service gets 2 million requests in 30 days. The SLO is 99.9%. How many may fail? A bad release caused 500 failures. Which part of the budget is used?
3. The SLO is 99.9%. At the moment, 0.5% of the requests fail. What is the burn rate? When is a full budget gone?
4. Your service needs two others. Each has 99.5%. What can you promise at best, without a fallback?

### C. Output Reading

```text
http_requests_total{code="200"} 99400
http_requests_total{code="500"} 600
http_request_duration_seconds_bucket{le="0.1"} 90000
http_request_duration_seconds_bucket{le="0.3"} 97000
http_request_duration_seconds_bucket{le="1"} 99900
http_request_duration_seconds_bucket{le="+Inf"} 100000
```

1. What is the availability?
2. Which share was faster than 0.3 seconds?
3. Between which two borders is the p95?
4. The SLO is 99.5% availability. Was it reached?

### D. Troubleshooting Scenario

A colleague wrote this rule. It wakes the team ten times per night, always for one minute, and nobody can ever find a problem.

```yaml
- alert: HighCpu
  expr: node_cpu_percent > 80
  labels:
    severity: page
```

- **Hint 1**: Who suffers?
- **Hint 2**: What runs at night?
- **Hint 3**: Which line is missing?

### E. Practical Challenge

Write an SLO page, as in 7.3, for one of these: a login service, a nightly invoice job, or the school or company website that you use most.

1. Choose one SLI, and write it as "good ÷ all".
2. Choose a goal, and give a reason.
3. Calculate the budget in requests or minutes.
4. Write down one alert that wakes people, and one that only makes a ticket.

### F. Competency Checklist

- [ ] I can explain why 100% is the wrong goal.
- [ ] I can calculate an error budget in minutes and in requests.
- [ ] I can explain to a manager what we do when the budget is gone.
- [ ] I can name the four golden signals.
- [ ] I have written queries for traffic, errors and p95.
- [ ] I have seen an alert become pending and then firing.
- [ ] I can say for each alert why it is worth a person's sleep.

### Multiple-Choice Assessment

#### Question 1
Which of these is an SLO?
- A) "Last week, 99.97% of the logins worked."
- B) "99.9% of the logins should work, measured over 30 days."
- C) "If fewer than 99% work, the customer gets money back."
- D) "The login server has 8 CPUs."

#### Question 2
The budget is used up. A developer wants to release a new function. What does the policy say?
- A) Release it at night
- B) Raise the budget
- C) Wait, and work on reliability first
- D) Switch the monitoring off

#### Question 3
Pod A has a p95 of 100 ms. Pod B has a p95 of 500 ms. What is the p95 of both together?
- A) 300 ms
- B) 600 ms
- C) 500 ms
- D) You cannot know it from these two numbers

#### Question 4
Which alert is worth a call at three in the morning?
- A) One Pod of ten has restarted
- B) 8% of the payments have failed for 10 minutes
- C) The disk will be full in three weeks
- D) The CPU of one server is at 85%

---

## Answer Key

### Section A
1. For example a pizza service. SLI: 92% of last month's pizzas arrived within 40 minutes. SLO: we want 95%. SLA: if yours takes longer than 60 minutes, it is free.
2. So that you notice and repair trouble before the contract is broken and it costs money.
3. For example: by hand, again and again, a machine could do it, nothing is better afterwards, it grows with the number of customers.
4. An error is often finished after 2 milliseconds. Many of them pull the average time down. The service looks faster than ever, while it is broken.

### Section B
1. 43,200 × 0.005 = 216 minutes, so 3 hours 36 minutes.
2. 2,000,000 × 0.001 = 2,000 may fail. 500 ÷ 2,000 = 25% of the budget.
3. 0.5 ÷ 0.1 = 5. The budget is gone in 30 ÷ 5 = 6 days.
4. 0.995 × 0.995 = 0.990. About 99%, even if your own service never fails.

### Section C
1. 99,400 ÷ 100,000 = 99.4%.
2. 97,000 ÷ 100,000 = 97%.
3. 95% means request number 95,000. 90,000 are within 0.1 s, and 97,000 are within 0.3 s. So the p95 is between 0.1 and 0.3 seconds.
4. No. 99.4% is just below 99.5%. The budget was 500 failures, and there were 600.

### Section D
The rule describes a cause, and not a symptom. At night, backups and batch jobs run. A busy CPU is then normal, and nobody suffers. The line `for:` is also missing, so a single peak is enough.

*Better*: delete this alert, or show the value on a dashboard. Create an alert for what the users feel: errors and slow answers. If the CPU is ever the reason, you will see it on the dashboard within a minute.

### Section E
Your answer will be different. An example for the nightly invoice job:

1. SLI: nights in which all invoices were ready at 6:00, divided by all nights.
2. Goal: 29 of 30 nights. Accounting starts at 8:00, and can work with yesterday's data once a month.
3. Budget: one bad night in 30.
4. Wake nobody. If the job is not ready at 6:00, send a message to the team at 7:00. A ticket, if the job needs more than twice its usual time. Not every service needs an alert at night.

### Multiple-Choice Answers

**Question 1: B**
- **Why B is right**: it is a goal, with a share and a time window.
- **Why A is wrong**: this is a measurement, an SLI.
- **Why C is wrong**: it has a consequence. That makes it an SLA.
- **Why D is wrong**: this describes a machine. No user feels it.

**Question 2: C**
- **Why C is right**: both teams agreed on this before. Every new release is a risk, and there is no room left for risk.
- **Why A is wrong**: the risk is the same, only with fewer awake people.
- **Why B is wrong**: moving the goal after missing it makes the goal worthless. (It is fine to discuss it calmly at the next review.)
- **Why D is wrong**: the customers still suffer. Only you do not see it any more.

**Question 3: D**
- **Why D is right**: it depends on how many requests each Pod had, and how the times are spread. You need the groups of the histograms.
- **Why A is wrong**: percentiles must not be averaged.
- **Why B is wrong**: adding them has no meaning.
- **Why C is wrong**: this would be close only if almost all slow requests came from B, and B had enough of them. You cannot know.

**Question 4: B**
- **Why B is right**: customers suffer now, it does not stop on its own, and it costs money.
- **Why A is wrong**: nine others work. Kubernetes has already repaired it.
- **Why C is wrong**: this is a ticket for tomorrow.
- **Why D is wrong**: a cause without a symptom.

---

## Where to go next

Go to **Lesson 0035: Incidents, On-Call, Postmortems and Chaos**. The alert has fired. What happens now? It is the last lesson of the book.

## Further reading

- Beyer, Jones, Petoff, Murphy (editors), *Site Reliability Engineering* (2016), Chapter 3 "Embracing Risk", Chapter 4 "Service Level Objectives", Chapter 5 "Eliminating Toil", Chapter 6 "Monitoring Distributed Systems" and Chapter 10 "Practical Alerting". Free to read at `https://sre.google/books/`.
- *The Site Reliability Workbook*, Chapter 5 "Alerting on SLOs": `https://sre.google/workbook/alerting-on-slos/`
- Prometheus documentation, "Alerting rules": `https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/`
