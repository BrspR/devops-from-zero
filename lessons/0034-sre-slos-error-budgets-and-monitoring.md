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
- Explain what an SRE team does, and why it limits its operations work.
- Find a good goal for a service together with the product owner.
- Judge a piece of automation: its level, its value and its dangers.
- Keep monitoring simple, so that it still helps in five years.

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
| Fourth | 3.7, and Sections 4, 5 and 7 to 9 | Exercises A to E, without questions 5 to 9 of Exercise A |
| Fifth | 3.8 and 3.9 | Questions 5 and 6 of Exercise A |
| Sixth | 3.10 to 3.12 | Questions 7 to 9 of Exercise A, then 6.7 |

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
| Pager | The old word for the device that wakes the person on call. A "page" is such an alert |
| Opportunity cost | What you cannot do, because you spend the time on something else |
| Service class | An offer with its own goal and price, such as "fast" or "cheap" |
| Idempotent | You can do it many times, and the result is the same |
| White box, black box | Looking from inside the system, or testing it from outside |
| Time series | One number, stored again and again over time |
| Prober | A small program that behaves like a user and checks the answer |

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

In daily speech, many people say "SLA" and mean the SLO. If you are not sure, ask: "What happens if we miss it?" If the answer is "nothing is written down", it is an SLO.

---

## 2. Why Do We Use It?

### Why not 100%?

"Our goal is 100%." It sounds responsible. It is not, for three reasons.

1. **Nobody can feel it.** Your customer uses a phone. The mobile network fails more often than your shop. If you go from 99.99% to 99.999%, the customer sees no difference. (People count the nines: 99.9% is "three nines", 99.95% is "three and a half nines".)
2. **Every extra nine is expensive.** A second data centre, a second team, slower releases. As a rough rule, each nine costs many times more than the one before.
3. **100% means standing still.** Most problems begin with a change. If nothing may ever fail, you may never change anything.

There are a few exceptions. For a heart pacemaker, or for the brakes of a car, "it almost never fails" really is the goal, at any price. A web shop is not such a machine.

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
- **Be stricter inside than outside.** If the contract (SLA) says 99.5%, the inner goal (SLO) should be about 99.9%. So you notice trouble before it costs money. The space between the two is also useful on calm days. You can move to a cheaper or simpler solution that is a little slower, and no customer is disappointed.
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

Repairs of security holes are always allowed. And if the goal is stricter than 99.99%, count over three months and not over one, because a single month allows almost nothing.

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
| **Traffic** | How much is wanted? | 120 requests per second. For a music service: how many people are listening now |
| **Errors** | How much fails? | 0.2% |
| **Saturation** | How full is it? | 38 of 40 database connections are in use |

Two traps:

- **Measure the time of errors separately.** An error is often very fast. If the database is down, the service says "500" after 2 milliseconds. The average time looks wonderful, while everything is broken. The opposite also happens: a *slow* error is worse than a fast one, because the user waits and then gets nothing.
- **Saturation is the early warning.** The other three show pain that is already there. "The disk will be full in 4 hours" gives you time.

Two more details help in real life.

**There are three kinds of errors.** An *open* error is an answer with the code 500. A *hidden* error has the code 200, but the content is wrong. And an error *by rule* is an answer that is correct but too late: "everything above one second counts as failed". Load balancers count the first kind. For the second you need a test that reads the content.

**"Full" begins before 100%.** First ask which resource runs out first: memory, disk, connections? Show that one. Many systems become slow at 80%. So choose a target below the limit, and ask: could we take twice the traffic? Could we take 10% more? A good early sign is the p99 over one minute. When it climbs, the service is close to its limit.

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

Two more questions are useful when you write a new rule. Will I ever ignore this alert, because I know that it is harmless (for example, during a test)? Then the rule must learn this exception. And are other people woken for the same event? Then one alert is enough. If your answer to an alert is always the same three commands, a robot could give it. An alert needs a person who *thinks*.

**Alert on symptoms, not on causes.**

| Cause (bad for waking people) | Symptom (good) |
| :--- | :--- |
| CPU is at 90% | 5% of the payments fail |
| One Pod has restarted | The page needs 4 seconds |
| One of three database copies is gone | Customers cannot log in |

Why? The CPU can be at 90% while all customers are happy. That is even good: you use what you pay for. On the other hand, there are a thousand possible causes, and you will never think of all of them. But there are only a few symptoms. An alert for a symptom also finds the causes that nobody expected.

Causes are still useful. They belong on the dashboard, where you look *after* the alert.

There is one exception: things that will certainly hurt soon. "The disk is full in 4 hours" or "the certificate ends in 5 days" are good alerts, although nobody feels them yet. "The last reserve copy is gone" belongs here, too: the next small failure will hurt everybody.

**Alert fatigue.** If 50 alerts arrive every day, and 49 are not important, people stop reading them. Then they miss the 50th. Too many alerts are as dangerous as none. Delete alerts that nobody needs. This takes courage, and it is good work.

**The burn rate as an alert.** "Errors above 1%" is a clumsy rule. Is it for one minute, or for a day? The burn rate is better: "At this speed, the budget for the month is gone in two days." A fast burn wakes somebody. A slow burn becomes a ticket for the morning.

**Three kinds of limits.** A rule compares a number with something. With what?

- **A fixed value.** "Less than 10% of the disk is free." Good when everybody agrees what "bad" is.
- **A sudden change.** "The answers are 50% slower than an hour ago." Good when no single number is right for all times.
- **The same time in the past.** "Half as many orders as last Monday at this hour." Good when each day or week has its own rhythm. A sudden *fall* in traffic is also a warning: perhaps customers cannot reach you any more.

The second and third kind need care. After a holiday or a big sale, the comparison is wrong. Many teams use them for tickets first.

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

Not everything unpleasant is toil. Meetings are not toil. Cleaning up old code is not toil, because afterwards something is better. The first and second time that you do something is not toil either. It becomes toil when you do it again and again.

Two borderline cases:

- **Starting a script by hand is still toil.** The script is fast, but you must remember it, start it and watch it.
- **"This needs human judgment" can be an excuse.** Perhaps it is true. But perhaps a better design would remove the question.

A sentence from Google puts it in a strong form: if a person has to touch the system during *normal* operation, that is a bug. And what is "normal" grows with your system. Creating one server by hand is normal with ten servers, and a bug with a thousand.

Why is it dangerous? If the number of customers doubles, toil doubles too. If nobody stops it, it fills the whole week. One day the team only fights fires. Nobody has time to build the thing that would prevent the fire. The people become tired and leave.

The well-known rule from Google: **at most half of the working time may be toil and similar operations work.** The other half belongs to improvements.

It helps to sort all work into four boxes:

| Kind of work | Example | Lasting value? |
| :--- | :--- | :--- |
| Software engineering | Writing a tool, adding metrics to a program | Yes |
| Systems engineering | Changing a configuration or an architecture once, writing documentation, advising developers | Yes |
| Toil | Restarting, copying, clicking | No |
| Overhead | Meetings, hiring, courses, team goals | Not directly, but needed |

The first two are **engineering**: something new, it needs judgment, and afterwards the system is better for good.

How low can toil go? Being on call sets a floor. If six people share the duty and each one is on call or in reserve for two weeks of six, then 33% of their time is already gone. With eight people it is 25%.

In practice, the biggest source of toil is interruptions (messages and requests that are not urgent), then on-call work, then releases. Judge the half over a few months, not over a single week. And look at each person: an average of 33% can hide one colleague with 80%. It is the job of the manager to spread the load.

A little toil is no problem. For some people it is even a calm hour with a quick success. A lot of it is poison: people learn nothing new, their career stands still, they burn out and leave. Others begin to see the team as cheap hands, and send even more such work. New colleagues who were promised engineering work feel deceived. So remove a little toil every week.

**How to begin:**

1. For two weeks, everybody writes down what they do by hand, and for how long.
2. Sort by total time per month.
3. Take the biggest one. Can you remove the reason? If not, can you automate it? If not, can the user do it themselves?

Removing the reason is better than automating. A script that restarts a broken service every night hides a mistake.

> #### 🔎 Going deeper (optional, skip on first read)
>
> - **RED and USE.** Two other lists for dashboards. RED is for services: rate, errors, duration. USE is for machines: utilisation, saturation, errors. They overlap with the golden signals.
> - **Good time or good requests?** An availability by time ("minutes that were good") is easy to explain. An availability by requests is fairer: ten bad minutes at noon hurt more than ten at night.
> - **Windows with a calendar or rolling windows.** "In this month" starts again with a full budget on the first day. "In the last 30 days" moves along. Rolling windows are closer to the memory of the users.
> - **Planned over-delivery is a risk.** If an internal service is much better than its promise, others begin to depend on it as if it could never fail. Some teams switch such a service off now and then, on purpose, to find these hidden dependencies.
> - **Low traffic.** With 20 requests per day, one failure is 5%. Burn rates make no sense there. Use longer windows, artificial test requests, or look at each failure.

### 3.8 What an SRE team does, and how it stays healthy

You now know the tools: goal, budget, alerts, toil. This part shows the team that uses them.

**Why somebody must care after the release.** Imagine that you build a house. The building takes one year, and then people live in it for fifty. Software is similar. A large part of its cost, often around half or much more, comes *after* the first release. A running system is never "finished and stable". It needs engineering during its whole life, up to the day when you switch it off in a planned way.

**What "reliable" means exactly.** Reliability is the *probability* that a system does its job, without failure, under *stated conditions*, for a *stated time*. All these parts matter. "The shop is reliable" says nothing. "With up to 500 requests per second, 99.9% of the orders work over 30 days" says a lot. Reliability is also the most basic feature. If nobody can open the shop, its beautiful search has no value.

**The old way.** For many years, companies had two teams. Developers wrote programs. System administrators put ready components together, and reacted when something happened. This model has good sides: it is well known, and it is easy to find people and tools for it. But it has two kinds of cost:

- **A direct cost.** The work is done by hand, so the team must grow as fast as the load. Twice as many customers need twice as many people.
- **An indirect cost.** The two teams use different words, have different ideas of risk, and are paid for different goals. Slowly they stop trusting each other. Operations adds a new check before each release, for every problem of the past. Developers learn to go around the checks. They call a new function "a small update", or hide it behind a switch.

**The SRE way.** The team that runs the system consists of engineers who write software for this work. The most important rules are these:

1. **At most half of the time for operations work.** You know this from 3.7. The team *measures* it. If the share is higher, something must give: some of the tickets, bugs, and even the pager go back to the developers until the share is below half again. Or the team gets another person, without getting another service. This is a clever feedback loop. The people who can remove the reason now feel the pain.
2. **The team grows more slowly than the system.** If the number of customers grows by ten, the team may grow a little, but not by ten. The ideal is a service that can become ten times larger with no extra daily work, only with more machines.
3. **Automatic, and not only automated.** A script that a person starts is *automated*. A system that repairs itself is *automatic*. The second one is the goal.
4. **"Hope is not a strategy."** This is an unofficial motto of SRE. "It will probably be fine" is not a plan. Ask: how do we notice it, and what do we do then?

Other companies speak of DevOps. Most ideas are the same. SRE puts reliability first, and it tries to remove the need for operations work, not only to do it well.

**Eight duties.** An SRE team is responsible for eight things about its service: availability, latency, performance, efficiency (no wasted machines), changes, monitoring, emergency response and capacity planning.

**Which duty comes first?** Think of a pyramid. The lower floors carry the upper ones:

```text
                 ┌───────────────────────┐
                 │ 7  a good product     │
               ┌─┴───────────────────────┴─┐
               │ 6  careful development    │
             ┌─┴───────────────────────────┴─┐
             │ 5  capacity planning          │
           ┌─┴───────────────────────────────┴─┐
           │ 4  testing and safe releases      │
         ┌─┴───────────────────────────────────┴─┐
         │ 3  postmortems: learn from failures   │
       ┌─┴───────────────────────────────────────┴─┐
       │ 2  incident response: react well          │
     ┌─┴───────────────────────────────────────────┴─┐
     │ 1  monitoring: know what is happening         │
     └───────────────────────────────────────────────┘
```

**In words**: at the bottom is monitoring. Without it, you do not even know that something is broken. On top of it comes a good reaction to incidents, then learning from them, then tests that stop the same mistake before the release. Only then capacity planning, development and the product itself stand safely. If a service is in a bad state, begin at the bottom and work upwards.

Lesson 0035 explains floors 2 and 3. Lesson 0036 explains floors 4 to 6. Lesson 0040 shows how such a team hires, trains and works with others.

### 3.9 Choosing and defending the goal

Section 3.2 gave you a first goal. Here you learn how to find a *good* one, and how to use it when people disagree.

#### Risk is a scale

A light switch is on or off. Risk is not like this. It is more like the volume of a radio: you can choose a level. So the goal is a minimum and, in a way, also a maximum. We want to be as reliable as the goal says, but not much more. Everything above it costs something:

- **Machines and work.** The next nine can cost a hundred times more than the last improvement.
- **Lost chances.** Engineers who work on the next nine do not build things that users want. Economists call this the *opportunity cost*.

The damage of an outage has many forms: lost income, lost trust, bad press. Most of it is hard to measure. So we use one number that everybody can count: the time, or the share of requests, that failed without a plan. Requests are often the better measure. With time, you cannot describe a service that is only half broken, and a minute at night counts as much as a minute at noon.

Planned maintenance that users know about, for example on Sunday at 5:00, can be fine. Count it separately.

#### Whose decision is it?

"Which goal?" is a question about the **product**, and not about technology. Three questions lead to it. What makes the users happy? What else could they use if they are unhappy with us? And would they use the product less if it failed more often? A product owner should answer them together with the engineers. Shared parts, such as a database platform, often have no product owner. Then the engineers have to play this role themselves.

Ask these questions to find the level:

| Question | Why it matters |
| :--- | :--- |
| What do users expect? | People forgive a new toy more than a bank |
| Does income depend on it, ours or that of our customers? | An outage of the payment service costs money every minute |
| Is it paid or free? | Payment creates expectations |
| What do competitors offer? | It shows what users find normal |
| Is it for companies or for private people? | An office tool must work on Monday at 9:00. A game must work in the evening |
| In which phase is the product? | A young product needs speed more than perfection |

**Is the next nine worth it?** You can calculate it. A shop earns 3,000,000 per year. It has 99.9% and could have 99.99%. The gain is 0.09% of the income, so 2,700 per year. If the improvement costs more than 2,700 per year, do not build it. There is also a natural limit. The users' own internet connection fails in something like 0.01% to 1% of the cases. Errors far below this level disappear in the noise. Nobody can feel them.

#### The shape of a failure

Two services both lose 0.1% of their requests. One loses one request in every thousand, all the time. The other works perfectly, and then stands still for 43 minutes. The number is the same, but for the business it can be very different. With a few constant errors, a contact list may miss a photo here and there. In a full outage, nobody can work. Ask which shape is worse *for you*.

Sometimes the full stop is the **better** choice. Suppose that a mistake shows private data to the wrong people. Then stop the service at once, and accept the outage.

Requests also differ in value. A failed registration of a new customer is worse than a failed background check for new mail. And the idea of "good requests" works without any users, too. For a nightly job, count the records that were processed correctly.

#### Know what does not matter

A goal also gives freedom. If you know that users of the advertising reports accept an answer after two seconds, you do not need servers in five countries. You can use fewer and cheaper places. So write down the numbers that are *not* important as well.

#### Shared systems: offer classes

Think of a post office. One customer wants a letter to arrive tomorrow. Another sends ten thousand catalogues, and next week is fine. If the post office treated all of them like the first one, it would be far too expensive.

A shared database has the same problem. An online shop wants an *empty* queue, so that its request is answered at once. A nightly analysis wants a queue that is *never* empty, so that the machines always have work. One goal cannot satisfy both. The answer is **explicit service classes**: for example "low latency" with much spare capacity, and "high throughput" with little, at different prices. The software is often the same, only the settings differ.

Users then choose the cheapest class that is good enough for them. One product can also mix the classes. A setting such as "who may see my photos" goes into the strong, expensive one. A list of suggestions goes into the cheap one.

One part has special needs: the front door. The program that receives requests from outside must be extremely reliable. A request that is lost there is lost for every service behind it.

#### Which measurements, for which kind of system?

| Kind of system | Usual SLIs |
| :--- | :--- |
| A page or API for users | Availability, latency, throughput |
| A storage system | Latency, availability, durability (is the data still there?) |
| Data processing, such as nightly jobs | Throughput, time from start to end |
| All of them | Correctness. It often belongs to the data and not to the running team, but somebody must watch it |

A few rules make the numbers clean:

- **Sometimes you can only measure a substitute.** You want the time that the *user* waits. You can measure only the time inside your server. That is all right, but write down that it is a substitute.
- **Use one template for all SLIs**: averaged over 1 minute, over which region, which requests are included, measured where, how fresh. Then nobody has to ask again.
- **Several targets can describe the shape**: 90% of the requests under 100 ms, 99% under 500 ms. Different groups may have different goals: 1 second for interactive requests, 10 seconds for big exports.
- **You cannot set a goal for what users decide.** "We want 500 requests per second" is not an SLO. But traffic influences latency, so state the conditions: "up to 500 requests per second".
- **Keep the calculation simple**, and avoid absolute words. "Always" and "without limit" cannot be promised.
- **Choose only goals that win discussions.** If you can never use an SLO to say "this work comes first", you do not need it. And some good things do not fit into a number, for example the joy of using a beautiful page.
- **Begin with the wish, and then look for the measurement.** If you begin with what is easy to measure, you get goals that nobody needs.

Set goals for a quarter (three months), and look at them every week or every day. A bad goal does damage. If it is too strict, people do heroic work for nothing. If it is too loose, the product is bad.

#### The control loop

An SLO is part of a loop, like the thermostat of a heating system:

1. Measure the SLI.
2. Compare it with the SLO. Do we need to act?
3. If yes, find out *what* must happen.
4. Do it, and begin again.

For example: the latency has grown each week, and it will pass the goal in a month. A look at the servers shows that the CPU is full. We add servers. Without the SLO, you would not know *if* and *when* to act.

#### Say your goal openly

If you publish no goal, the users invent one. Some trust the service far too much and build everything on it. Others do not trust it, although it is good. A published SLO prevents both.

It also helps people to choose. Suppose that a storage service promises: "We never lose a file, and we are cheap, but sometimes we are not reachable for an hour." For an archive this is perfect. For a photo website it is not.

But people build on what they *see*, and not only on what you promise. If the service is much better than its goal for a year, they forget the goal. Three things help against this: switch the service off for a short, planned time; slow down some requests on purpose; or build it so that it is not faster on empty days.

With **contracts** (SLAs), be more careful. Business and legal people write them. The engineers say how likely it is that we can keep each promise. Promise little: it is very hard to take back a public promise. And no contract does not mean no damage. A free service that is down still loses its reputation, and its income from advertising.

#### Peace, with numbers

Without a budget, developers and SREs argue about four things: How much protection against rare errors do we write? How much do we test? How often do we release? How long, and how big, is a canary? (*Canary*: the new version first gets a small part of the traffic, Lesson 0013.)

Each side also sees only half of the picture. The developers know how much work a change needs. The SREs know how the running system is doing. If nobody has data, the result shows only who is better at arguing.

For each of the four questions, both extremes are bad. With too little care, the service breaks. With too much, the product arrives too late, or nobody wants it.

The error budget changes this. The number comes from the monitoring system, and not from one of the two teams. So nobody has to win the argument, and both sides look at the same fact:

- You can spend it on everything, so spend it on speed. Gradual releases and automatic rollbacks *save* budget, and so you can release more often. Developers begin to ask for more tests themselves, because a broken release uses up *their* budget.
- **All** failures count, including a broken network or a supplier. Then there is less room for releases this month. That is fair: everybody shares the responsibility for the result.
- The rule needs somebody with the power to stop releases. Otherwise it is only a wish.
- If the budget is empty all the time and nobody can release anything, you may lower the goal. But do it openly, together with the product owner, and with a reason.

👉 **Now try questions 5 and 6 in Exercise A, Section 12.**

### 3.10 Automation: its value, its levels, its dangers

In 3.7 you learned: remove the reason, and if you cannot, automate. Now we look at automation itself.

A bicycle makes you faster than walking. A motorcycle makes you faster than a bicycle. Both also take you faster into a wall. **Automation multiplies your force. Without thought, it multiplies your mistakes too.**

#### What automation gives you

- **Consistency.** Nobody does the same job by hand a hundred times in exactly the same way.
- **A platform.** A mistake in a script is repaired *once*, for everybody and for ever. The script can run at night, more often than any person. And it can count what it does and how long that takes. The person who writes it learns the process very well, and the next script is easier.
- **Faster repair.** Failures that happen often are repaired in seconds. The later a problem is found, the more expensive it is, and in production it is the most expensive.
- **Faster action.** Machines react in milliseconds. If your goal allows only a few seconds of outage, a person cannot be part of the reaction at all. Moving a database to its reserve copy by hand in less than 30 seconds is not possible. A person who only presses "Continue" makes nothing safer, only slower.
- **Time.** The author saves time, but so does *everyone* who can now run the task without knowing it in detail. Do not calculate only "ten hours of writing for one hour of saving".

Small teams profit too, and not only giant companies. And there is a snowball effect: the time that you save with the first script pays for the second one.

#### Five levels

Take one task: the main database stops, and the reserve copy must take over.

| Level | What it looks like |
| :--- | :--- |
| 1. No automation | A person does all the steps by hand |
| 2. A private script | One person has a script in their own home folder |
| 3. A shared script | The team keeps a general script that works for several databases |
| 4. Built into the product | The database brings its own command for the switch |
| 5. No action needed | The database notices the problem and switches without anybody |

**In words**: at each level, less knowledge lives in one person's head and more lives in the system. The most valuable step is to level 5. Kubernetes works like this. When a Pod dies, nobody starts a script. A controller sees the difference and creates a new Pod (Lesson 0005). The machines are one big pool behind an API, and repair is a normal property of the system, not an extra tool.

Why not stay at level 3? Because scripts that live *outside* the product rot. The product changes, and the script does not. This is worst for things that you seldom do: the script for the yearly restore was last tested a year ago.

#### Automation that ages badly, and how to avoid it

A team wrote scripts that prepared new data centres. The story has a typical path, and every step has a lesson:

1. **First, small scripts for quick wins.** They saved much time. But each script guessed a little about the state of the machines. "If the first disk is unused, this machine must be new and empty" is a dangerous guess. One day it is wrong, and a machine with data is wiped. A safety signal must say *exactly* what you want to know.
2. **Then tests for live systems.** The team wrote small checks, one per setting, in a chain: does the name exist, does the server answer, is the right version running? When something failed, the chain showed the first broken link.
3. **Then a repair for each check.** If a check failed, a small program repaired exactly this point. Such a repair must be **idempotent** (you can run it many times, and the result is the same). And the check must be trustworthy. A check that sometimes fails without a reason starts a repair on a healthy system. If a repair has failed several times, the program must stop and call a person. And each time something slipped through, the team added a new check for it.
4. **Then the scripts moved to a separate team.** This was a mistake. The people who wrote the automation did not suffer when it was slow or wrong, and the people who suffered could not change it. **The team that owns a service must also own its automation.**
5. **At last, small services with an API.** Instead of a script with full administrator rights on each machine, a small program on the machine offers a few fixed actions, such as "install this version". It checks who is asking and writes each action to a log. This is far safer than a root shell.

Measure automation with three numbers: how **accurate** it is, how **fast** it is, and which **share** of the real process it covers.

#### Dangers

- **No API, no automation.** If a product can only be used by clicking, you cannot automate it. Check this *before* you buy.
- **The nice picture leaks.** A high-level tool says "update the service", and you do not see the hundred steps below. If it stops in the middle, half of the servers are new and half are old. You need to understand enough to see this state.
- **People lose practice.** The better the automation, the less often a person does the work. When the automation then fails, nobody can take over. Practise the manual way from time to time. And let the automation show what it is doing and why, so that people can follow it.
- **The neighbours must play along.** If the database now switches to its reserve copy every week, each program that uses it must expect a lost connection, and connect again. Before, it could pretend that the database never stops. This work belongs to the price of the automation.
- **"Nothing" can be read as "everything".** At Google, an automation got an empty list of machines to erase. It understood the empty list as "all of them". So give each powerful tool limits: never more than a few machines at once, stop if the list is empty or strangely long, ask when something is unusual. Lesson 0032 shows a similar case.
- **The quick patch that hides the problem.** A script that answers the same alert every night is a good first aid. But then the pressure is gone, and nobody repairs the real reason. Write the ticket for the real repair on the same day, and let the team leader protect the time for it. The opposite mistake exists as well: some teams refuse the quick script, because they fear that they will never do the real repair. That shows that they do not trust themselves.

**Build it in early.** It is hard to teach an old system to run itself. Small parts, clear interfaces and few side effects make it possible from the first day. And accept that things fail. A system that recovers fast is better than one that tries to avoid each possible failure.

👉 **Now try question 7 in Exercise A, Section 12.**

### 3.11 Monitoring in more depth

#### Why we monitor

Alerts are only one reason. There are more:

- **Long-term trends.** How fast does the database grow? When do we need more servers?
- **Comparison.** Is the new version faster than the old one? Did the bigger cache help?
- **Alerts.** Something is broken now, or soon.
- **Dashboards.** Answers to the everyday questions about the service. A good one begins with the four golden signals. It can also show who is on call and what was released last.
- **Looking back.** The latency jumped at 14:05. What else happened at 14:05?
- **Business and security** also profit from the same data.

And there are only three useful **outputs**:

| Output | Meaning |
| :--- | :--- |
| Alert (page) | A person must act **now** |
| Ticket | A person must act, but within some days |
| Log, dashboard | Nobody has to read it. It is there for the moment when you look for something |

A person should never have to read a message in order to find out *whether* action is needed. Software makes this decision. The human hears only about the cases that need them. For the same reason, nobody should have to stare at a screen and wait for trouble.

#### Five places to measure

People often think only of CPU and memory. But there are five levels, and each has its own readers:

| Level | Example | Who asks |
| :--- | :--- | :--- |
| Availability | Does the shop answer, tested from several places outside? | Everybody |
| Business | Orders per minute, new customers | Managers, product people |
| Application | Latency, errors, traffic; also the loading time and script errors in the *browser* of real visitors | Developers, on call |
| Server | CPU, memory, disk, network | Operations |
| Team | How often do we deploy, how long does a build take (Lesson 0001) | The team itself |

The business numbers are a good check for all others. If orders fall to zero while every technical chart is green, something is broken that nobody measures.

The browser numbers are the **real-user monitoring** from Lesson 0033, often written RUM. The server may answer in 100 ms, and the page may still need five seconds on an old phone.

You do not need all this on the first day. Begin with logs, one test from outside and the four golden signals. These bring the most. Add the rest when you miss it.

#### Inside and outside

**White-box** monitoring uses numbers from inside the system: metrics, logs. **Black-box** monitoring tests from outside, as a user would do. You met both in Lesson 0033, section 3.12. Here you see what each one is good for:

| | White box | Black box |
| :--- | :--- | :--- |
| Shows | What will probably break soon, and failures that a retry has hidden | What is really broken now |
| Cannot show | Requests that never arrived, for example because DNS is broken | What will happen tomorrow |
| Use it for | Most alerts, all analysis | A few alerts about real pain |

The words *symptom* and *cause* depend on where you stand. A slow database is a **symptom** for the database team. For the web team it is a **cause**. So measure a connection from both sides. If the web server says "the database needs 800 ms", and the database says "I needed 5 ms", then the network in between is slow.

The higher you measure in the chain, the easier it is to see symptoms. The gateway sees at once if customers get errors, whatever the reason is.

#### Averages lie, and so do long pauses

Each summary hides something. You already know that an average hides slow customers. Four more points:

- **An average over a minute hides a second.** 200 requests in one second and then silence for 59 seconds look like about 3 per second. An average over many servers hides in the same way: "50% CPU" can mean that half of them are full and the others sleep.
- **The slowest 1% can be normal for the user.** One page often calls many small services. If a page needs 100 answers and each has a chance of 1% to be slow, then more than half of all pages contain a slow answer (1 − 0.99¹⁰⁰ ≈ 63%). The p99 of one service becomes the everyday experience of the page.
- **Users prefer steady to fast.** Most people like a page that always needs 400 ms more than one that needs 100 ms today and 3 seconds tomorrow.
- **Do not assume a "normal" curve.** Many people think of a bell: most values in the middle, equally few on both sides. Answer times do not look like this. They cannot be below zero, and they have a long tail. A tool that says "restart everything that is far from the average" would then act far too often, or never.

For a histogram, let the borders grow by a factor of about three: 0.01, 0.03, 0.1, 0.3, 1, 3. So a few groups cover a wide range.

**How often should you measure?** It depends on the number. For the free space of a disk, once in a few minutes is enough. For a goal of 99.9%, one or two tests per minute from outside are enough as well. For CPU, one value per minute hides short peaks, but one per second costs much storage.

A good compromise: count inside the server each second how many seconds were "20% busy", "40% busy" and so on, and collect these counts once per minute. You see the peaks, and you pay little.

#### Keep it simple

Monitoring grows. One day there are thousands of rules, and nobody dares to touch them. Some advice against this:

- **Rules that catch real trouble must be simple, predictable and reliable.** Everybody in the team should be able to explain the way from "a customer has a problem" to "my phone rings".
- **Avoid magic.** Be careful with systems that learn limits on their own or find causes automatically. When they are wrong, nobody understands why. One useful exception is a rule that notices a sudden, unexpected change in the number of user requests. Forecasts for next year may also be more clever, because nobody is woken up by them.
- **Avoid rules that depend on other rules**, such as "if the database is slow, do not alert for the web server". The systems change faster than such rules. They work only for very stable facts, for example "this data centre is switched off for maintenance".
- **"It looks a bit strange" is not a reason for an alert.**
- **Remove what nobody uses**: rules that never fired, numbers that are on no dashboard and in no alert.
- **Do not build one giant tool for everything.** Metrics, logs, profiling and crash reports are separate systems with links between them.

And give it time. Monitoring is real engineering work, and not something for the last afternoon of a project. Teams at Google with about ten people usually have one person who mainly works on monitoring.

### 3.12 Rules that stay healthy for years

Google built its own monitoring system long ago, called Borgmon. Prometheus uses the same ideas, and you have worked with it in this lesson. So we can explain the ideas with Prometheus.

#### From checks to time series

Old monitoring ran a small check script for each server and sent an alert if the script failed. With ten servers this is fine. With ten thousand it is not: one broken server is normal there, and nobody should wake up for it. The new idea: collect **numbers** from everything, store them over time, and let **rules** decide about the sum. The details stay, so you can still look at a single server afterwards.

What makes this cheap:

- **One simple text format** for all programs, as you saw under `/metrics`. Adding a new number is one line in the code. The other side of this freedom: if somebody renames a number, a rule may silently stop working.
- **Finding the targets automatically.** Nobody writes a list of servers. Prometheus asks Kubernetes which Pods exist (service discovery). It spreads its visits over time, so that not all happen in the same second.
- **A failed visit is also information.** Prometheus stores the value `up` for each target: 1 if the visit worked, 0 if not. This makes a good alert.
- **New data in memory, old data in cheaper storage.** Fresh data is needed often and fast.

#### A series and its labels

Each line of numbers over time is a **time series**, and its labels are its name: `http_requests_total{job="shop", pod="shop-1", code="500"}`. If you ask with fewer labels, you get more series: `http_requests_total{job="shop"}` returns all Pods and all codes.

Who writes the labels? The program itself adds things that only it knows, such as the code. Prometheus adds where the number comes from, such as job, Pod and cluster.

Labels answer three kinds of questions: what is it (code, path), where does it come from (job, Pod), and where in the system does it live (cluster, zone)? Group things that fail together, for example by zone. Then a dashboard shows at one glance that only zone B is broken.

#### Calculating in steps

Recording rules (7.1) calculate new series from old ones. A common chain has three steps:

```text
each Pod:     requests per second     errors per second
                      │                       │
cluster:            sum                     sum
                      └──────────┬────────────┘
                         errors ÷ requests
```

**In words**: first the speed for each Pod, then the sum over all Pods, then the ratio. The order is important:

- **First `rate`, then `sum`.** A counter begins at zero again when its Pod restarts. `rate()` notices this for a single counter and corrects it. If you add the counters first, the total falls suddenly, and the correction can no longer see why. So never calculate the rate of a sum.
- **Prefer counters to gauges.** Between two visits, a gauge can jump up and down and nobody sees it. A counter forgets nothing.
- **Give the window enough points.** If one visit fails, the calculation should still work. That is the reason for "at least four times the scrape interval" in Section 8.
- **Name calculated series clearly**: level, metric, operation. `shop:error_ratio:rate1m` says: for the whole shop, the share of errors, as a rate over one minute.

The results are stored. So when you search for a fault later, you can also look at the intermediate steps.

#### Good alert rules

- **Add a minimum number.** One error among two requests is 50%. Nobody should wake up for that. Combine both conditions:

  ```yaml
  expr: |
    shop:error_ratio:rate10m > 0.01
    and
    sum(rate(http_requests_total{code=~"5.."}[10m])) > 1
  ```

  This rule needs an error share above 1% **and** more than one error per second.
- **Use `for`**, so that a short hiccup does not count.
- **Let Alertmanager do the sorting**: it groups alerts that belong together, removes doubles, keeps small alerts quiet while a big one is active, and sends each to the right team (Lesson 0014).

#### Look from outside, too

A **prober** is a small program that behaves like a user. It opens the page each minute, and it also checks the *content*, not only the code. It sees what the white box can never see: requests that do not arrive. Put one probe in front of the load balancer and one behind it. If only the first fails, the problem is the load balancer or the way to it. For Prometheus, the *blackbox exporter* does this job.

#### When there are many servers

One Prometheus for the whole world would be too slow, and if it stops, you are blind. So large systems use levels. A Prometheus in each cluster knows all details. A higher one, usually two of them in different places, collects only the sums. Detail is dropped on the way up.

#### Treat monitoring like code

- Keep the **rules** apart from the **list of targets**. Then the same rule works in test and production, and for ten services.
- A shared library, for example for HTTP servers, should bring its own ready metrics and rules.
- **Test the rules.** `promtool test rules` feeds invented numbers into a rule and checks if the alert would fire. Run it in your pipeline.
- The work for monitoring must grow more slowly than the number of services. If each new service needs a week of rule writing, improve the templates.

#### Who watches the watchman?

If Prometheus itself stops, no alert comes. This looks exactly like a quiet night. Two things help:

- Watch the monitoring with its own numbers: do the visits work, and how long do the rules need?
- Let one test alert fire *all the time*, and send it to a service outside your cluster. This service calls you when the test alert **stops** coming. People call this a *dead man's switch*. The name comes from trains: the train stops when the driver lets go of the handle.

#### The long view

An alert is not only about tonight. Three habits keep a team healthy:

- **A page should be about something new.** If the same page comes a second time, the job is to remove the cause. An alert that is rare today may ring daily next year, when the system is twice as big.
- **Sometimes you may lower the goal for a while.** A team drowned in alerts and had no time for the real repair. It lowered its latency goal, turned off the e-mail alerts, and used the quiet weeks to repair the storage system below. Afterwards the service was better than ever. Heroic night work can hold a high number for some weeks, but never for years.
- **Count and report.** Tell the managers each quarter how many pages came per shift. Then they see early if a team is in trouble. And do not send alerts by e-mail: nobody reads them, and they hide the important ones. Things below the alert line belong on a dashboard that somebody looks at each day.

👉 **Now try questions 8 and 9 in Exercise A, Section 12.**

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
| Could a machine answer it? | Does somebody else get the same alert? |

| Remember | |
| :--- | :--- |
| Order of repair for a sick service | Monitoring → incident response → postmortems → tests → capacity |
| Levels of automation | By hand → private script → shared script → built in → not needed |
| Limits for powerful tools | Never all at once, stop at an empty list, idempotent steps, a log |
| Order in PromQL | First `rate`, then `sum`, then the ratio |
| Three outputs of monitoring | Page now, ticket for later, log for looking back |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Explain SLI, SLO and SLA with an example from your daily life.
2. Why should the internal goal be stricter than the contract?
3. Name three signs of toil.
4. Why can fast error answers make a dashboard lie?
5. A shop earns 2,000,000 per year. An improvement from 99.9% to 99.95% costs 5,000 per year. Is it worth it, if you look only at the income?
6. Both teams argue every week about the number of releases. How does an error budget help, and who needs which power?
7. A script restarts a stuck service. A colleague runs it by hand each Monday. Which level of automation is this, is it still toil, and what would be the best next step?
8. Why must you calculate `sum(rate(...))` and not the rate of a sum?
9. An alert fires when more than 1% of the requests fail. At night there are three requests per hour. What will happen, and what do you add to the rule?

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
5. The gain is 0.05% of 2,000,000, so 1,000 per year. The cost is 5,000. If you look only at the income, it is not worth it. Trust and contracts may change the answer.
6. The number decides instead of the louder person: budget left means release, budget gone means repair. Somebody must have the power to stop releases when the budget is empty. Otherwise the rule is only a wish.
7. It is level 2 or 3, a private or shared script. It is still toil, because a person must remember it, start it and watch it. The best next step is to find out why the service gets stuck, and to repair that. Until then, let the system restart it automatically, for example with a liveness probe (Lesson 0007).
8. A counter begins at zero again after a restart. `rate` can correct this for each single counter. In a sum of counters, the restart is no longer visible, and the result is wrong.
9. One failed request is already 33%, so somebody is woken for a single error. Add a minimum number of errors with `and`, or use a longer window.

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

Go to **Lesson 0035: Incidents, On-Call, Postmortems and Chaos**. The alert has fired. What happens now?

## Further reading

- Beyer, Jones, Petoff, Murphy (editors), *Site Reliability Engineering* (2016), Chapter 1 "Introduction", Chapter 3 "Embracing Risk", Chapter 4 "Service Level Objectives", Chapter 5 "Eliminating Toil", Chapter 6 "Monitoring Distributed Systems", Chapter 7 "The Evolution of Automation at Google" and Chapter 10 "Practical Alerting". Free to read at `https://sre.google/books/`.
- *The Site Reliability Workbook*, Chapter 5 "Alerting on SLOs": `https://sre.google/workbook/alerting-on-slos/`
- Prometheus documentation, "Alerting rules": `https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/`
