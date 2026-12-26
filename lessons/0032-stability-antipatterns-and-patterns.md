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
| Fourth | 3.9 to 3.16: the dangers in detail | Look for two of them in a system that you know |
| Fifth | 3.17 to 3.21: the protections in detail | The extra questions in Section 12. Write the table from the Pro Tip in Section 10 |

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
| Integration point | A connection from your program to anything outside of it |
| Coupling | How strongly two parts depend on each other |
| Chain reaction | One copy dies, and the others die from the extra load |
| Fan-in | How many callers one service has |
| Deadlock | Two workers wait for each other, for ever |
| Self-denial attack | A rush that your own company started |
| Dogpile | Many do the same thing at the same moment |
| Force multiplier | A tool that makes small actions very large, also mistakes |
| Handshaking | Asking "Are you ready?" before sending work |
| Test harness | A stand-in server that behaves badly on purpose |
| Middleware | Software that connects other systems, for example a message broker |
| Governor | A brake for automation |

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

A stable system is not one where every server is running. It is one where the *users* can finish what they came for.

You cannot prevent all faults. Cables break, disks fill up, people make mistakes. **Stability means: stop a fault before it becomes a failure.**

---

## 2. Why Do We Use It?

### What an outage costs, and what stability costs

The visible cost is the lost sales. But visitors who leave may never come back, and the money that you spent on advertising to bring them is gone, too. And people talk about it, so your good name suffers.

The surprise is on the other side: a stable design often costs no more to build than a weak one. Both do the same job on a good day. You only have to know, at the right moment, which of two similar ways is the stable one. This lesson shows you these moments.

**Stability comes before everything else.** A new function is worth nothing on a day when nobody can open the shop. Do not believe proud numbers either. Companies like to say "99.999%", but a system made of many connected services often reaches much less in real life. So measure it from the side of the users (Lesson 0034), and repair the foundation before you decorate the house.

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

Two sides win. You do not waste time with waiting. And the sick dependency gets rest to recover. So a breaker is the opposite of a retry: a retry *repeats* a call, and a breaker *prevents* it.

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

### 3.9 How a crack travels through a system

The next sections go through the dangers one by one, and then through the protections. If this is your first read, do the labs first (6.1 to 6.7) and come back later.

**First, some exact words.**

- A **transaction** here means one piece of work for a user, such as "order a book". It is more than one database transaction. Transactions are the reason why the system exists.
- A **robust** system lets users finish their work, even when something is wrong. "All servers are running" is not the goal. "People can buy" is the goal.
- An **impulse** is a sudden shock: a famous person links to your shop, and 10,000 people arrive in one minute.
- **Stress** is pressure for a long time: the payment provider has been slow for hours.
- **Strain** is the change that stress causes somewhere else. The provider is slow, and suddenly *your* web servers need more memory. So the place that hurts is often not the place that is sick.
- **Longevity** means that the system can run for a long time without a restart. At least from one release to the next. Its two enemies are **memory leaks** (memory that is never given back) and **growing data**.

**A failure mode is a trigger, a path and a damage.** Something starts it. It spreads in a certain way. It ends with a certain loss. Every system has failure modes. If you do not design them, you still get some, and they are usually bad ones.

Car makers design them. The front of a car is a **crumple zone**: it breaks on purpose, so that the people inside stay safe. Do the same. Ask: "Which functions must survive?" Then let other parts fail first. A place that stops a crack is called a **crackstopper**.

**The lesson of a grounded airline.** One of the best-known stories in this field is about an airline whose check-in stopped in the whole country. All hardware was there twice. A planned database switch went well. But some hours later, everything hung. The reasons are worth knowing, because each of them can happen to you:

1. After the switch, the old connections in the connection pool were dead. They still *looked* alive.
2. The code cleaned up in two steps: close the query, then give the connection back. The first step failed with an error. So the second step never ran. Each time, one connection was lost.
3. When the pool was empty, the workers waited for a free connection, without a time limit.
4. The check-in machines called this service, also without a time limit. The call looked like a normal function in the code. Nobody saw that it could wait for ever.
5. The monitoring was green. It asked a status page, and other workers answered that page.

Redundant hardware does not help against one small software fault, because every copy has the same fault. And the crack could have been stopped at five different places: correct cleanup, a pool with a waiting limit, a timeout in the caller, separate groups of servers for different callers, or messages in place of direct calls.

**Bugs cannot all be found.** Afterwards, it is easy to write the test that finds this one. Before, nobody knew where to look. So the better question is: **"How do we stop a bug in one system from hurting all the others?"** Prevent what you can foresee. For the rest, make sure that the whole system can recover.

**Failures are not independent.** People calculate: "This is rare, and that is rare, so both together never happen." That is wrong. When the database is slow, the web servers are *more likely* to run out of memory. One failure prepares the next.

**Coupling** means how strongly two parts depend on each other. With **tight coupling**, a problem jumps over at once, for example when a worker waits on the line for an answer. **Loose coupling** works like a shock absorber, for example a queue between the two.

**Hidden links make good intentions dangerous.** In a large system, nobody knows all connections. The picture in your head is always incomplete. So a sensible action can make things worse. (In Lesson 0035, more Pods make an outage bigger.) This is one more reason for small steps that you can undo.

**Large systems do not get a discount.** They fail faster than small ones, and rare errors happen every day. With a billion requests a day, "99.999% are fine" still means 10,000 bad ones a day. Even a small service with ten million requests a day has about eleven billion chances for a strange accident in three years. So "this will never happen" is a weak argument.

**Good software is a bit suspicious.** It expects bad things from others, and even from itself. For every call, every file and every pool, ask:

- What if I cannot connect? What if connecting takes ten minutes?
- What if the connection breaks in the middle?
- What if I connect, and no answer comes? Or it comes after two minutes?
- What if 10,000 requests come at once?
- What if the disk is full while I want to log the error?

You cannot answer all questions for everything. Do it for the most important path.

**Two schools.** One says: catch every error and continue (*fault tolerance*). The other says: you will never think of everything, so crash cleanly and start again from a known good state (*let it crash*). Both agree on two things: faults will happen, and a fault must not grow into a failure.

**How many workers?** With too few, requests wait although the server has nothing to do. With too many, they fight for memory and CPU. Some languages and libraries use another way. A worker does not stand and wait for a slow answer. It does other work, and comes back when the answer is there. This is called **non-blocking**. It saves workers, but a time limit is still necessary.

**A useful tool: the thread dump.** Many languages can print what each worker (*thread*) is doing right now. For Java, `jcmd <process id> Thread.print` does this. Go, Python and .NET have similar tools. If 40 of 40 workers stand at the same line, for example "wait for a database connection", you have found the jam. Take the dump *before* you restart.

A dump tells you even more. It shows how many workers exist, which pools they belong to, and which libraries they are using. If you cannot use `jcmd`, the signal `kill -3 <process id>` asks a Java program for the same thing. In spite of the name, this signal does not kill Java.

The text goes to the standard output of the program. In a container, you find it with `kubectl logs`. If the output of the program is thrown away, the dump is lost as well, so try this once on a quiet day.

### 3.10 Integration points: every connection can hurt you

An **integration point** is any connection to something outside of your program: a database, another service, a payment provider, a file share. They are the number one cause of outages. A system always has more connections than programs, and each one will fail one day. The database, too.

Drawings of systems have two typical shapes. In a **butterfly**, one big program sits in the middle, with many callers on the left and many providers on the right. In a **spider web**, many small services call each other. Neither is wrong. But you need a list of all connections. If nobody can write this list, that is a warning sign.

**What happens on the wire.** A TCP connection begins with three small packets. The caller sends **SYN** ("may I?"). The other side answers **SYN/ACK** ("yes"). The caller confirms with **ACK** ("good, let us start"). From here, there are fast and slow ways to fail:

| What happens | What the caller feels |
| :--- | :--- |
| Nobody listens on this port | "Connection refused", after milliseconds. Unpleasant, but cheap |
| The other side is overloaded. New callers wait in its **listen queue** | The caller hangs, perhaps for minutes |
| A firewall drops the packets without a word | The caller hangs until the operating system gives up. This can take many minutes |
| Connected, but no answer comes | The caller waits. In many libraries: for ever |

This is why Section 3.3 asks for two timeouts, one for connecting and one for reading.

**The connection that both sides believe in.** A TCP connection is not a cable. It is only a note in the memory of two computers: "I am talking with you." Between them there is often a firewall or a load balancer. It has its own table of connections, and it deletes entries that were quiet for some time, for example one hour. It tells nobody.

In the morning, your program uses the old connection from its pool. The firewall throws the packets away. Your program sends them again and again.

A classic case: a site hung every morning at the same time. At night, one connection was enough for the few visitors. All others in the pool were quiet for too long. With the first morning traffic, the workers took these dead connections, and all of them hung. The cure is small regular signals that keep the connection busy (**keepalive**), or a pool that throws away connections before the firewall does.

**Look below the surface.** The program only said "waiting for the database". The database was healthy. Only a look at the packets showed the truth: questions went out, and *nothing* came back. Missing traffic is a clue, too. You often have to look one or two layers deeper than the place where the problem appears. The tool `tcpdump` records packets on a server, and the program Wireshark shows them in a readable way on your laptop. Record only where you have permission, because packets contain private data.

**HTTP has its own surprises.** A partner may:

- accept your connection and never answer;
- not read your large request, so that you cannot even finish sending;
- answer with a status code that you have never seen;
- send an HTML error page, although you expect JSON;
- say "this is JSON" and send something else.

So treat every answer as *raw text* until you have checked it: status code, content type, then the fields that you need.

**Ready-made client libraries.** A provider often gives you a library. It is ordinary code, written by ordinary people. It may hide its own connection pool, and it may wait without a limit. Look for its timeout settings. Test what it does when the provider is silent. If it is open source, read its list of known problems.

Be extra careful when the library calls *you*. You give it a function, and it runs this function whenever a message arrives. This is a **callback**. You do not see which worker of the library runs it, or which locks this worker already holds. If your function is slow or waits for a lock, it blocks the library from inside, and soon your sending workers wait, too. So keep a callback tiny: put the message into a queue of your own, and return at once.

### 3.11 Chain reactions and cascading failures, in detail

There are two ways to get more power. **Vertical scaling** means a bigger machine. **Horizontal scaling** means more machines of the same kind. Most web services scale horizontally. That gives reserve: one machine may die.

But the others must take over its work:

| Servers before | One dies. Each survivor gets |
| :--- | :--- |
| 2 | 100% more |
| 4 | 33% more |
| 8 | about 14% more |

**The chain reaction** starts when the first one died *because of the load*. Usually there is a memory leak, or a rare timing bug that appears more often under high load. All copies run the same code, so all have the same fault. The second one dies sooner than the first, the third even sooner. In one shop, all search servers leaked memory at the same speed. Every day around noon they fell, one after the other, with shorter and shorter gaps.

What helps:

- **Repair the fault.** Only this ends the problem.
- Until then, planned restarts before the busy hours can be a bridge. That is honest, as long as somebody works on the repair.
- **Autoscaling** helps if new copies start faster than old ones die.
- **Bulkheads** split one big group into two. Then you lose one half, and not all.

  The callers of the lost half still need a circuit breaker (3.5).

A copy does not have to crash to start such a chain. If all its workers hang, it takes no more work either. The load balancer gives its share to the others, and the danger is the same.

**A cascading failure** climbs *up*: the lower layer has a problem, and the layer above it falls. For this jump, something must carry the problem over. There are two typical carriers:

- **Workers that wait.** You know this one from the lab. Connection pools run empty, and everybody waits for a connection.
- **Workers that are too eager.** The caller gets an error quickly and calls again at once. And again. It uses 100% of its CPU only for calling and for writing error messages.

The second one often begins with a poor error message. If the lower service says only "error", the caller cannot know whether it is a short hiccup or a serious problem. So **tell the caller what kind of error it is**: "try again later" is something else than "never try this again".

Some clients send a second request when the first one is slow, and take the answer that comes first. This is called a **hedged** or *speculative* request. It helps against a single slow server. When the *whole* service is slow, it doubles the load.

Which services should you check first? Those with the most callers. This is called **high fan-in**. If login is slow, everything is slow.

### 3.12 Users, bots and attackers

Users are the reason for the system, and they are also its greatest load. One day, there will be more traffic than you can handle. Decide *before* that day how your system reacts (Section 3.7). Autoscaling is a help, but give it a maximum in money. A program with a bug can also be scaled to a hundred copies, and then the bill is the outage.

**What each user costs:**

- **Memory for the session.** HTTP has no memory: each request stands alone. To recognise a visitor, the browser sends a **cookie** with an id, and the server keeps a **session** for this id. The server does not notice when the visitor leaves. So the session stays in memory, often for 30 minutes after the last click. Keep it tiny. Never store a complete search result in it. And never trust plain data in a cookie, because the user can change it.
- **Better places for sessions.** Move them out of the program, for example into Redis. This takes a little longer than local memory. But it is fast, any copy can serve the user, and a restart loses nothing. Memory on another machine is often faster than your own disk.
- **Connections.** Port numbers go up to 65535. So one address can have at most about 64,000 connections to one other address and port. Large load balancers use several addresses. A closed connection also stays reserved for a short time (`TIME_WAIT`, section 3.19). So reuse connections, or you can run out of ports.

**When memory runs out, even the logging may fail.** The program is too full to write "I am full". So watch it from outside, too.

**Buyers are expensive.** A visitor who looks at two pages costs little, and much comes from a cache. A buyer needs more pages, and the shop has to ask the payment, the tax, the address and the delivery service. More buyers are good news for the company and hard work for the system.

So test with two to five times more buyers than usual. A test with *only* buyers is a good stability test. But do not plan the number of servers with it, or you will pay for ten times too many.

**Strange visitors.** Some do harm without wanting to:

- A broken proxy asks for the same page again and again.
- A bot ignores cookies. So *every* request creates a new session, and your memory fills up.
- A client asks and does not wait for the answer. Your server does not know this and does all the work.
- Many requests for one account update the same row, for example "last login". They wait for each other's lock, and soon all workers hang.

**Scrapers** copy your whole catalogue, page by page. A file called `robots.txt` asks bots to stay away. Polite bots obey, the others do not. What works is blocking them in the firewall, in the **WAF** (a filter against attacks, Lesson 0010) or in the **CDN** (a network of servers that keeps copies of your files close to the users), and sometimes a legal letter. Remove old blocks from time to time. It is like pest control: when you stop, they come back.

How do you recognise a scraper? It walks through a whole category in order, without a pause. Or one single address says that it is Firefox on Linux, Safari on a Mac and Edge on Windows, all within five minutes. The good bots, such as search engines, are welcome guests. You can give them simple finished pages that cost you almost nothing.

**Attackers.** A few are real experts. Most use ready-made tools and try them on everybody, also on you. The attack that matters most for stability is the **DDoS** (*distributed denial of service*): thousands of hijacked devices send requests at the same time. Protection comes from your provider or CDN, from limits for each client, and from software that you can update quickly. Let protection tools first *learn* your normal traffic for some weeks. Otherwise they block your customers on the first busy day. Lesson 0037 tells you more about attacks.

Most of these attacks do not aim at the network devices. They ask your *program* for expensive pages. The program must work, and your own answers fill your own line to the internet, which you also pay for. A limit for each sender helps twice: against attackers, and against a friendly partner whose script has gone wild.

**Crowds and randomness.** Real people do things that no test script does. So test also with random input. This is called **fuzzing**. And test one hot page with a large crowd, because crowds find rare timing bugs.

### 3.13 Workers that hang, locks and caches

**Most dead systems have not crashed.** The process is running. The port is open. But all workers wait for something that never comes. Engineers say "it hangs, it did not crash". For the customer there is no difference.

That is why you need a check from outside: an artificial customer in *another* place, who logs in or searches every minute. This is called **synthetic monitoring**. Counting business events also shows it early: "successful logins per minute" falls to zero, although every server is green.

**Why tests rarely find it**: there are too many combinations of errors, and timing decides. Nobody in the team ever sends 10,000 parallel requests to the test environment. So prevention is better:

- **Use proven libraries** for pools, queues and locks. Writing your own connection pool looks like an afternoon of work, and it is not.
- **Never wait without a limit.** You cannot prove that your program has no deadlock. But you can make sure that none lasts for ever.
- **Always take locks in the same order.** A **deadlock**: worker 1 has the key to room A and wants room B. Worker 2 has B and wants A. Both wait for ever. If everybody must take A first, this cannot happen.
- **Share as little as possible.** A lock in the memory of one program protects nothing when three copies run. Data that never changes after it was created needs no lock at all. One design goes further and separates *asking* from *changing*: reading uses simple, fixed objects, and every change is sent as a command. Its name is **CQRS**, command query responsibility segregation (Lesson 0031 meets the idea again).

**A hidden lock.** A team had a fast cache in memory. Only one worker at a time could enter it, and this was fine, because each visit took a microsecond. Then somebody extended it: "If the value is missing, ask the stock service." The code still looked like a harmless `get`.

When the stock service hung, *one* worker waited inside, and all others waited at the door. Nobody would have said yes to the question "Shall the shop stop if we cannot show the stock?" But nobody had asked it. Nobody designs such a failure. Nobody designs it *out*, either. That is the real task.

You cannot see from the name of a function whether it can block. Ask, read, and test. If a library may block and has no timeout, let a separate small group of workers make the call. Your request worker waits at most one second for them, and then goes on without the result.

**Caches: good servants, with rules.** A cache keeps results, so that the work is not repeated.

- Give it a **maximum size**. Otherwise it slowly eats the memory, and the program becomes slower and slower.
- Measure the **hit rate**: how many questions does the cache answer? With 5%, the cache costs more than it gives.
- Do not cache what is cheap to make or used only once.
- A cache may be **out of date**. Decide how old a value may be, or how an entry is removed when the source changes. With ten copies of your program you can inform each one directly. With a thousand, send one message to all through a broker.
- Some languages offer **weak references**: the runtime may throw the cached object away when memory gets short. Your code must then be able to make it again.

### 3.14 Self-made rush, growth and unequal sizes

**Self-denial attack** is the technical name for a rush that you made yourself. "A small offer for 10,000 selected customers" is on every bargain website within minutes. Everybody tries, even when only 100 pieces exist. Other forms: a coupon code that works more than once, a wrong price, a partner who loads each of your pages to build a copy.

What helps is mostly talking:

- Know the plans of the marketing team. A shared calendar is enough.
- Send mails in waves, and not all at 12:00.
- Lead people first to a simple static page, served by the CDN (3.12). Check that the link does not go around the CDN.
- Add capacity *before* the event. Autoscaling needs minutes, and the rush needs seconds.
- If you can, give the event its own servers. If they fall, the normal shop still works.

⚠️ Look closely at the link in the mail. If somebody copied it from their own browser, it may contain their own **session id**. Then thousands of people arrive in the *same* session, with one common basket.

**Scaling effects.** One small program with one database works on your laptop. In production, 60 copies ask the same database. Problems like this hide wherever *many* talk to *one*.

A clear example is **point-to-point** communication, where every copy talks to every other copy:

| Copies | Connections |
| :--- | :--- |
| 2 | 1 |
| 10 | 45 |
| 100 | 4,950 |

The number grows with the *square* of the copies. For two servers this design is perfect. For a hundred it is a problem. Then use something in the middle: a message broker with **publish/subscribe** (one sends, all interested ones receive), a queue, or a network multicast (one packet for a group of receivers). Choose the simplest one that is enough for the size you really expect.

A **broadcast** (one packet to *everybody* in the network) also works, but it disturbs machines that do not care. A broker has another advantage: it can keep a message for a receiver that was away for a moment.

**Shared things** are the second trap: one lock service, one configuration service, one cluster manager. If only one caller at a time can use it, the queue grows with every copy that you add. One faulty copy that holds the lock can then stop all the others. So test shared things hard, and decide what callers do when it is slow or gone.

For example, if the lock service is down, a program can work without a lock and check at the end whether somebody else changed the same row (*optimistic locking*, Lesson 0030).

The ideal is **shared nothing**: every copy works without knowing the others. This grows almost without limit. The price: when a copy dies, nobody else knows its sessions. So real systems share a few things, on purpose. You can also reduce the sharing: small groups, in which only two copies back each other up.

Small test environments cannot show these effects. **You must think of them in the design.** Ask for each connection: "How many are on this side in production, and how many on the other?"

**Unbalanced capacities.** Count the workers on both sides. If 3,000 workers in front can call a service with 75 workers, the front can always crush the back. It is not useful to build the back forty times bigger for one day in five years. Instead, make both sides tolerant:

- The caller uses timeouts and a circuit breaker.
- The provider says "slow down" (3.7), and reserves some places for the most important callers (a bulkhead).

And test both sides. As a provider: take the largest number of calls that the front could make, double it, and aim it at your most expensive function. Slowing down and recovering afterwards is a good result. Hanging, crashing and nonsense answers are bad ones. As a caller: what do you do when the provider hangs?

In a normal test environment there is one copy on each side, so the sizes look equal. If your environments are created by a program, you can build a larger one for a single day, with the real ratio, such as ten in front and one behind.

Two more traps. Autoscaling can move the problem down: more copies of your service send more questions to the database, which does not grow. And a partner outside may allow only a fixed number of calls per minute. That limit is a small capacity, too, so count it like your own.

### 3.15 Everybody at once, and automation with great power

**More about the dogpile.** You met it in 3.2. It has more causes than cron jobs:

- After a power cut, all machines start together.
- After a release, all copies load their data at once. A system needs far more from its database while it *starts* than on a normal day.
- A configuration tool sends a change to all servers in the same second.
- One slow lock is finally released, and all who waited run to the next door together.

A peak like this forces you to pay for capacity that you need for one minute. It is cheaper to spread it: a random delay for each server, different minutes for cron jobs, growing pauses between tries. Load tests need this, too: if each artificial user waits exactly 5 seconds, they move like soldiers.

There is one more lesson. Electricity after a power cut shows it well: only the *complete* system behaves this way. No single part would show it in a test.

**Automation is a force multiplier.** That means: a small push gives a large effect, for good and for bad. Modern automation works like a thermostat. It looks at the current state, compares it with the wanted state, and acts (you know this loop from Kubernetes, Lesson 0005). Two things can go wrong. It can *see* wrongly, or it can *want* something wrong.

- In 2016, the website Reddit was down because of such a loop. The team had switched off its autoscaler for some maintenance work. Another tool noticed this, and helpfully switched it on again. The autoscaler read data that was only half copied, believed that too many servers were running, and stopped healthy ones. When they came back, their caches were empty, and all asked the database together.
- A **service discovery** (a phone book of running services, Lesson 0009) checks who is alive. One of its nodes loses its network. It sees nobody any more. It cannot tell "all are dead" from "I am blind". If it passes this belief on, the phone book is suddenly empty for everybody.

**Brakes for automation:**

- If more than, say, 80% seems to be gone, the observer is probably wrong. Do nothing, and call a human.
- Start new machines quickly, and stop machines slowly. Starting is the safer mistake. This "different speed in two directions" is called **hysteresis**.
- For a very large change, ask a person for confirmation.
- Limit the total: never more than so many machines, never more than so much money.
- Remember what you started. A new machine needs five minutes. If the tool looks every second and forgets that help is on the way, it orders 300 machines.

Before maintenance, find out which *other* tools will notice your change and "repair" it.

### 3.16 Slow answers and answers without end

**Slow answers** occupy workers on both sides: at the caller, and at the provider. Then the slowness climbs up, layer by layer. The usual causes are:

- too many requests;
- a memory leak: the program spends its time looking for free memory (this shows as high CPU);
- workers that wait for database connections;
- a protocol with many small questions and answers over a long distance.

A service can watch itself. If the average of the last answers is slower than promised, it can refuse new work for a moment. Then the callers at least know quickly. The documentation must say that this can happen.

**Answers without end.** You know `SELECT *` without `LIMIT`. The rule is wider: **the one who asks must say how much they can take.** This is true for SQL, for APIs, for messages and for search.

One case shows how unexpected it can be. A shop used a small database table to send notes between its servers. It never had more than 1,000 rows. One day it had ten million. Each server loaded all of them at the start, ran out of memory, and crashed. Then the next one tried. More than a hundred servers fell, again and again.

- There are only three sensible sizes: **zero, one, and many**. If a query is not made for exactly one row, it can return a million.
- Tools that translate tables into objects often load all "children" silently: all lines of an order, all visits of a user. Look at the SQL that they really send.
- The world is not evenly spread. Most users have 100 followers. A few have 50 million. This shape is called a **power law**. With average test data you never see it. And it hurts your best customers first, because they have the most orders.
- **Paging** is the cure: the request says "start here, 50 pieces". The answer says roughly how many there are.
- To stop reading in the program after 1,000 rows is better than nothing. It protects the program, but the database has already done the work.

### 3.17 More about timeouts, breakers and bulkheads

More patterns do not mean a better system. The goal is a habit of thinking: "This will fail. How do we get back?"

**Timeouts: details that save you.**

- Many libraries offer two versions of a call. The short, comfortable one waits for ever. The longer one has a time limit. Always take the second. This is also true for pools and locks *inside* your program.
- Do not write the same fragile sequence fifty times: take a connection, ask, read, give it back, handle every error. Write it **once** as a shared function, with timeout and breaker. Everybody uses it.
- Yes, a large part of your code will be about errors. That is the price of real life. Nobody thanks you for an outage that did not happen.
- **Do not retry at once inside a data centre.** There, a failure is seldom a lost packet. Something on the other side is wrong, and it will still be wrong in 50 milliseconds.
- **Often "later" is the better answer.** Say to the user: "We have your order. We will confirm it by mail." Put the work into a queue, and try again calmly. E-mail has worked like this for decades: if the other server is down, the message waits. This is called **store and forward**.
- A timeout protects your *outgoing* calls. Failing fast is the same idea for *incoming* ones.

**Circuit breakers: details.**

- **Count how close together the errors are.** Five errors in five hours are nothing. Five in ten seconds are a signal. A simple way is the **leaky bucket**: each error adds a drop, and time removes drops. If the bucket overflows, the breaker opens.
- Use different limits for different errors. A timeout is expensive, so open sooner. "Connection refused" is cheap.
- When the breaker is open, give a *special* error, so that everybody can see the reason. Or give a fallback: the last good value, a general answer in place of a personal one, or a second provider.
- Write every change of state into the log, show the current state, and draw a chart of the changes. It is often the first sign of trouble somewhere else. People in operations need a way to open or close it by hand.
- All calls to the partner go through the breaker. So it is also a good place to count them and to measure their time.
- Each process has its own breaker. It seems clever to share the state between all copies. But then your safety device needs the network, and it can fail in the same way as the thing that it protects from.

**Bulkheads exist in every size:**

```text
groups of workers in one program → CPU cores → processes → servers → zones → regions
```

**In words**: you can build walls at any level, from a few workers up to a whole region of a cloud.

- Check that your walls are real. Two virtual machines may run on the *same* physical machine. If it dies, both are gone.
- **CPU cores can be walls, too.** A program that goes wild can use all cores of a machine, and every neighbour stands still. If you bind it to two cores, or give it a CPU limit in Kubernetes, it can waste only its own share.
- **A shared service connects its callers invisibly.** Two shops use one stock service. Shop A has a rush, and shop B becomes slow. Nobody in shop B can see why. Even planning maintenance is hard, because the pause must suit both. If both are important, give each one its own group of servers.
- Where to cut? By caller, by function, or by place. Ask the business: "What must keep working when this part is gone?" In the airline story, separate servers for the check-in would have kept the airports open.
- In a cloud, walls can be temporary: create a group for one noisy customer, and remove it later.
- Keep a few workers for administration. When all others hang, you still want to be able to ask the program what is wrong.

### 3.18 Steady state, failing fast and crashing, in detail

**Steady state means: hands off.** Every time a person works on a server by hand, a mistake can happen. A well-known example: a disk of a mirrored pair was replaced. A helpful engineer typed the command that copies one disk to the other, in the wrong direction. The empty disk was copied over the good one. So a system should run at least from one release to the next without anybody logging in. If people log in every day, find out what they do there, and automate it.

Think of a bath with an open tap. Everything that flows in must be able to flow out, at least as fast. There are three usual baths:

**1. Data in the database.** Growing disk activity and slower answers *with the same number of users* are the signs. Deleting is harder than it sounds. Other tables point to the old rows, and the program may not expect that they are gone. So the program itself should delete or archive, because it knows the rules. Plan this before the launch. "We will do that in six months" almost never happens.

**2. Log files.** They fill the disk. On Linux, a part of a disk is often reserved for the administrator, so programs get errors already at about 95%.

And then strange things happen. In one system, the error handler wanted to log an error. The disk was full, so this caused a new error, which it wanted to log, too. Soon it used all CPUs and all memory.

Rotate logs by *size*, delete old ones, and send them to a central place (Lesson 0014). If a law asks you to keep them for years, keep them there, protected against changes, and not on the server.

**3. Memory.** For every cache, ask two questions. Can the number of keys grow without end? Can the values change? If yes, you need a maximum size and a way to remove entries. Usually it is enough to empty it at regular times. Another method removes the entry that was not used for the longest time. It is called **LRU**, *least recently used*.

**Fail fast, in detail.** The only thing worse than a slow answer is a slow *error*. You wait in the queue for an hour, and then you hear that you have the wrong form.

- Check the input first. It costs nothing.
- Then check what you will need: Is the breaker of the payment service closed? Is a database connection free? A cook puts all ingredients on the table before lighting the stove.
- A photo printer once wasted paper every day, because pictures or fonts were missing in the middle of the work. The new program checked everything first, and the waste went to zero. One thing was not checked: free disk space. This was exactly the thing that failed a year later.
- A load balancer without a healthy server should refuse at once, and not let people wait and hope.
- **Say whose mistake it is.** "Your input is wrong" (4xx) and "we have a problem" (5xx) are different. If you mix them up, one user with a typing error can open the breaker of the caller, and lock out everybody.

**Let it crash, in detail.** After many hours, the memory of a program is full of small leftovers. The cleanest moment in its life is directly after the start. So sometimes a restart is safer than a complicated repair. Four conditions must be true:

1. **A small unit.** Only this part crashes. The others are protected from it.
2. **A quick start.** Milliseconds or seconds. A large program that needs ten minutes is not a candidate.
3. **A supervisor.** Something else watches and starts it again. It must also notice when this happens too often. Then the restart only hides a deeper problem.
4. **An automatic way back.** The new copy gets work again without a human, through health checks, or through the callers' breakers.

**What exactly should crash?** Choose the smallest thing that starts quickly. A small Go program in a container: throw the whole container away. A Node.js program on a virtual machine: restart only the program, because a new machine needs minutes. An old, heavy application that starts for five minutes: do not use this pattern. And watch how many copies are starting at the same time. If all of them are starting, nobody is working.

Some languages, such as Erlang and Elixir, are built on this idea. Their programs consist of thousands of tiny **actors**, each with a supervisor, and each supervisor has a supervisor above it. If one cannot solve it, it gives up itself, and the next higher level restarts a larger part.

The supervisor only looks after the worker. It is never the one who *uses* the worker's results, because these are two different jobs. Kubernetes gives you a simple form: it always restarts, with longer pauses. It does not judge whether that makes sense. You have to look.

### 3.19 Who controls the flow? Handshaking, shedding, back pressure and governor

**Handshaking.** Before two people carry a table, one asks: "Ready?" In low-level protocols this is normal: the receiver tells the sender when it can take more. HTTP hardly has it. There is the code 503, but many callers treat everything that is not 200 as the same kind of error.

The best simple version: each copy has a health page. If it is too busy, the page says 503, and the load balancer sends the next customers to another copy. If you design your own protocol between services, build the question "Are you ready?" into it. If the other side cannot shake hands, the circuit breaker is your replacement: you try, and remember how it went.

Careful in Kubernetes: if *all* copies say "too busy" at the same moment, nobody is left to serve (Lesson 0033, section 3.1). So combine it with load shedding inside the program.

**Load shedding, in detail.** You cannot build faster than the world can click. Your program normally breaks *before* the network queue is full, because too many workers fight for memory and connections. So let the program watch itself: "My answers are slower than promised, so I refuse new work for a moment." If that is too complicated, a fixed maximum of parallel requests is already good.

**What do you do when a queue is full?** There are only four options:

| Option | Good for |
| :--- | :--- |
| Throw the new item away, silently | Almost never. The sender believes that all is well |
| Throw the oldest item away | Data that ages quickly, such as positions or prices |
| Refuse the new item | Requests from outside |
| Let the sender wait | Inside your own system. This is back pressure |

TCP does the last one, too. The receiver tells the sender with every packet how much space is left. If it says "zero", the sender must wait.

**The danger of back pressure**: waiting senders are blocked workers. So do not let the workers that serve customers wait themselves. Give the call to a second group. If it takes too long, answer with 503. Or put the work into a queue, and answer with **202 Accepted**: "I have it, and I will do it later." Also tell the difference: is the receiver only busy, or is it broken? And show it in your monitoring, because back pressure that lasts is a sign that capacity is missing.

**Where should the limit sit?** The simple way is a fixed number in each caller, for example "at most 100 calls at once from each copy". It is a little unfair: one copy waits, while another has free places. It is better, but more work, to put the limit at the receiver. It measures its own answer times and decides how much it can take. And do not blame the receiver too quickly. Perhaps its size is right, and one single caller has gone wild.

**Governor.** A steam engine that turns too fast breaks into pieces. So engineers added a **governor**: a device that slows it down. Software automation needs the same, because it makes mistakes at full speed. When people notice, it is already over.

A good governor:

- remembers what was done in the last minutes ("I have already stopped 5 of 100 servers");
- slows down only the *dangerous* direction: stopping, deleting, blocking;
- has a safe range where it is fast, and becomes slower and slower outside of it;
- calls a human, and shows what is going on.

What is dangerous depends on the point of view. Stopping servers is dangerous for the customers. Starting servers is dangerous for the bill. So there are limits on both sides. The division of work is: machines for repeated and fast tasks, people for judging the whole situation.

**Where do the queues hide?** Every system that fails begins with a queue that grows somewhere. Some are easy to see, others are hidden in the operating system:

- the **listen queue**: connections that wait until the program accepts them;
- the buffers for sending and receiving on each connection;
- the network card, which can send only one packet after the other;
- the pools for workers and database connections.

**Why it goes wrong so suddenly.** Under load, each answer takes longer. So each request holds its connection longer. So fewer connections are free, exactly when the most people arrive. The callers lose patience and send the same request again. More load makes the system weaker, and this makes the load heavier.

One detail surprises many people. A closed connection does not disappear at once. The side that closed it keeps it for about a minute, in the state **TIME_WAIT**. Why? A late packet of the old connection could still arrive, and must not be mixed into a new one with the same numbers. So a program that opens and closes thousands of short connections can run out of port numbers, although it looks idle. The best cure is to keep connections open and use them again (a pool).

**The caller's clock is different from yours.** The time that a caller feels is *waiting plus working*. Many services measure only the working part. They report "20 milliseconds, all is well", while the callers wait two seconds in the queue in front. Measure at the caller or at the load balancer, too.

**Refuse early, and refuse at the edge.** One click at the front can become a tree of twenty calls inside. If you refuse it at the tenth call, nine services have worked for nothing. So the best place to refuse is the load balancer or the gateway at the entrance. A service can help: if a partner that it really needs is too slow, it says "I cannot take more" as well. In this way, the message travels backwards to the entrance.

**Keep queues short.** A long queue feels safe, but the people at its end get their answer when they have already left. A rule of thumb for the length: the longest acceptable waiting time, divided by the time for one request, times the number of workers, plus some reserve. If 10 workers need 0.1 seconds each, and nobody should wait longer than 1 second, then about 100 places are enough, plus reserve.

Think also about who calls you. Inside a company, the number of callers is limited, and waiting callers send nothing new. The internet never stops sending.

In an emergency, a program can also empty the queue at once: accept each waiting connection, and answer immediately with 503.

### 3.20 A nasty test partner, and decoupling with messages

**Why the normal test environment is not enough.** In an integration test environment, all systems are connected. This has two weak points. First, which versions do you install there? The more teams use it, the more it becomes a second production, with the same rules and the same waiting. Second, all partners there are *healthy*. You never see what your program does when a partner behaves in a way that no document describes.

**A test harness** is a stand-in for the partner, and it is mean on purpose. It is a small separate server. It can:

- accept a connection and then say nothing;
- close the connection in the middle;
- send one byte every 30 seconds;
- send the headers, and never the content;
- send HTML in place of JSON, or 500 MB in place of 5 KB;
- refuse every password.

A simple trick: every port has one bad habit. Port 10200 never answers, port 10201 sends rubbish, port 10202 hangs up. So one harness can serve all teams. Let it write a log, so that you know what killed your program.

Switch the bad habits on **while your program is under heavy load**. With one tester who clicks, a partner that never answers looks harmless: one worker waits. With hundreds of requests per second, you see whether all workers get stuck.

Is this the same as a **mock object**? No. A mock lives inside a unit test and replaces a piece of code. It can only do what the interface allows. The harness is a real server on the network, and it breaks the rules. Use both. And never build switches for "simulate a failure" into the real program: one day, somebody turns them on in production.

Your `stock` service with its path `/slow` was a tiny test harness.

**Decoupling with messages.** With a direct call, both programs must be awake at the same time, and the caller stands and waits. That is why direct calls pass on every shock. The software that sits between systems and connects them is called **middleware**. Think of a scale:

```text
tight  ◄──────────────────────────────────────────────────────────► loose
a function      another program     a call to another     a message,
in the same     on the same         machine: both must    read whenever the
program         machine             be awake NOW          other side has time
```

**In words**: the further right, the less one side feels the problems of the other.

A sender of messages does not wait for a reply. So a cascading failure cannot climb up this way. The price is a harder design. What do you do if the answer comes late, or twice, or never? The shop sends "please check this card" and must decide: do we pack the parcel already? This is not only a technical question. The business decides how much risk is acceptable.

You can add timeouts and breakers later. Changing from calls to messages touches every part, so decide this **early**. Learn several styles of architecture, and choose the one that fits the problem. Lesson 0031 shows messages in practice, and Lesson 0038 talks about architecture.

### 3.21 One bad Friday: how everything comes together

An online shop had its busiest weekend of the year. The day before had gone well. On Friday, all pages stopped. What the team saw was strange: many visitors, but almost no CPU load anywhere. All workers were busy, doing nothing.

The chain behind it:

```text
shop: 3,000 workers ──► order system: 450 workers ──► delivery planning: 25 workers
```

**In words**: an advertisement in the newspaper promised free home delivery until Monday. So nearly every order asked the delivery planning for a date. It normally had four servers. Two were switched off for maintenance, on exactly this weekend. A third was broken. The last one could handle 25 requests at a time. All others waited, without a timeout, up to the first page of the shop.

There had been an alarm about the CPU of the last server. But this alarm rang often for nothing, so people had learned to ignore it.

How did they save the weekend? By luck, the calls to the delivery planning had their own connection pool. The team set its size to zero, on one server first. Customers now saw "Delivery dates are not available at the moment", and could buy again. The first repaired server was then flattened by all the visitors at once. So they changed all servers together. This took minutes. Restarting everything would have taken hours.

**What to keep from this story:**

- Every link to another system needs an **off switch** that works while the program runs.
- Test the switch before you need it. Here, the new value alone changed nothing, because the pool read it only at its start. The team also had to restart this one component.
- Give each important dependency its own pool. It is a wall and a handle at the same time.
- Restart small parts, and not the whole world.
- No maintenance in your busiest season. Every business has its own calendar: the days before a feast, the end of the month, the first day of enrolment.
- False alarms are dangerous, because they teach people not to look.
- Afterwards, change the switch into something that everybody on call can use. The next step was a button for "maximum deliveries at the same time", from zero to normal.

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
| Handshaking | "Are you ready?" | A health page that can say 503 |
| Test harness | A partner that misbehaves on purpose | One small server that never answers |
| Decoupling | Messages in place of waiting | Decide early, it is hard to change |
| Governor | A brake for automation | Never stop more than 10% at once |
| Off switch | Turn one dependency off while running | One setting per dependency |

| Danger | The question to ask |
| :--- | :--- |
| Integration point | What if it hangs? |
| Chain reaction | Can the others carry the load of a dead one? |
| Blocked workers | Can any wait last for ever? |
| Self-made rush | What is marketing planning? |
| Scaling effect | How many are there on each side in production? |
| Dogpile | What happens at the same second? |
| Endless result | Did I say how much I can take? |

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

### Extra questions for 3.9 to 3.21

1. A bug crashes a server when its memory is full. You have four servers. Why does the second one die sooner than the first?
2. Your automation sees that 95% of all servers are "gone". What should it do?
3. A partner's answer never comes. Which two kinds of test could show you this, and which one could not?
4. A queue for customer orders is full. Which of the four options fits?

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

### Extra questions
1. Each of the three remaining servers gets 33% more work, so its memory fills up faster. This is a chain reaction, and only repairing the leak ends it.
2. Nothing, except calling a human. It is far more likely that the observer is blind than that 95% of the servers died together.
3. A test harness that accepts and never answers, and a chaos experiment that cuts the network (Lesson 0035). A normal integration test does not show it, because there the partner is healthy.
4. Refuse the new order with a clear message, so that the customer knows. Never drop it silently. Letting the customer wait works only for a short time.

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
