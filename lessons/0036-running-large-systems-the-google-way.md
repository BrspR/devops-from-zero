# Lesson 0036: Running Large Systems the Google Way

> One laptop, one server, one cluster: you know these. This lesson shows what changes when there are thousands of machines in many buildings. You will write tiny simulations on your laptop, and see with your own eyes why a "clever" load balancer can send most of the traffic to a broken server.

## Before you start

**After this lesson you will be able to:**

- Describe the way of a request through a very large system.
- Explain what makes a release boring, and why that is good.
- Say why DNS alone cannot share the load well, and what helps.
- Choose a fair way to share requests between copies, and know the trap of the "least loaded" copy.
- Protect a shared service with quotas, levels of importance and clients that hold back.
- Say where machines need an agreement, and how many copies you need for it.
- Plan jobs, pipelines, backups, tests and capacity so that they survive a bad day.

**Read these lessons first:**

- Lesson 0013: pipelines and tests.
- Lesson 0015: backups and etcd.
- Lessons 0029 and 0030: copies, split brain and majorities.
- Lesson 0032: timeouts, retries, load shedding. This is the most important one.
- Lessons 0034 and 0035: SLOs, monitoring, incidents.

This is a lesson for reading in small pieces. You do not need to run a system of this size. Most ideas also help with three servers.

**A plan for several sittings**

| Sitting | Read | Then do |
| :--- | :--- | :--- |
| First | Sections 1, 2, 3.1 and 3.2 | Write down the way of a release in a project that you know |
| Second | 3.3 to 3.5 | Questions 1 and 2 of Exercise A, then 6.1 and 6.2: share the work |
| Third | 3.6 and 3.7 | 6.3: clients that hold back |
| Fourth | 3.8 to 3.10 | Questions 6 and 7 of Exercise A |
| Fifth | 3.11 and 3.12 | 6.4: lose data and bring it back |
| Sixth | 3.13 and Sections 4 to 9 | 6.5, the exercises, then 6.6 |

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| Borg | The cluster manager of Google. Kubernetes learned from it |
| Rack | A cupboard full of machines, with shared power and network |
| Hermetic build | A build that depends only on listed things, and so always gives the same result |
| Push on green | Each version whose tests all pass is released by itself |
| Canary | The first small group that gets a new version |
| Accidental complexity | Difficulty that we made ourselves, and that the problem does not need |
| Anycast | Many servers share one address, and the network finds the nearest |
| Consistent hashing | A way to choose a machine, so that few choices change when a machine disappears |
| Direct server return | The answer goes to the user without passing the load balancer again |
| Lame duck | "I still answer, but please send me nothing new" |
| Subsetting | Each client talks to a small group of backends only |
| Round robin | One after the other, in a circle |
| Sinkhole | A broken copy that attracts traffic because it fails so fast |
| Quota | An agreed amount for each customer |
| Adaptive throttling | The client itself stops sending when it hears "no" too often |
| Criticality | How important a request is |
| Query of death | One request that crashes each program that reads it |
| Paxos | A famous method for agreement between machines, older than Raft |
| Replicated state machine | Copies that do the same steps in the same order, and so stay equal |
| Lease | A lock that ends by itself after some time |
| Failure domain | Everything that can fail through one event |
| Snapshot | "This is the state now", saved as one piece |
| Data integrity | Data is right, and users can reach it |
| Soft delete | Marked as deleted, but not yet gone |
| Validator | A program that checks data for contradictions |
| Race | Two things run, and the result depends on who is faster |
| Regression test | A test that makes sure that an old bug stays away |
| Flaky test | A test that sometimes fails without a reason |
| Fuzzing | Testing with random input |
| N + 2 | As many copies as you need, plus two |
| Intent | What you want to reach, without saying how |

---

## 1. What Is It?

### The problem in daily life

You cook for your family. You know each pot, and if something burns, you smell it.

Now you cook for 100,000 people each day. You cannot look into each pot. Each minute, some stove is broken, some cook is ill, and a truck stands in a traffic jam. A bigger pot does not help. You need another *way of working*: several kitchens, clear rules, controls, reserves, and a plan for the day on which a whole kitchen burns down.

### The plain explanation

This lesson is about that other way of working. Google wrote down how its **site reliability engineers** (SREs, Lesson 0034) keep very large services alive. The most interesting thing is not the size. It is that they had to change their methods, because the old ones did not grow with the system: more users, but not more night shifts.

### How it fits to the other lessons

Lesson 0034 showed a pyramid of reliability. The lower floors are monitoring, incidents and postmortems. This lesson explains the floors above: testing, capacity, and building systems that survive. Lesson 0040 explains the people: teams, training, and launches.

---

## 2. Why Do We Use It?

You may ask: "We have five servers. Why should I read about Google?" There are three good reasons.

1. **The same faults exist in small systems.** A home-made failover between two servers, a nightly job that becomes longer each month, a backup that nobody has tested: small companies suffer from these most.
2. **Your tools come from this world.** Kubernetes, etcd, CronJobs, canary releases and load balancers are built on these ideas. If you know the *why*, the settings make sense.
3. **You learn what you do *not* need yet.** Subsetting is useless with four copies. Knowing the limit protects you from building too much.

### A small calculation

Suppose that one machine fails once in three years. That sounds rare. How often does something fail if you have 3,000 of them?

```text
3,000 machines ÷ (3 years × 365 days) = about 2.7 failures per day
```

**In words**: with one machine, a failure is an event. With 3,000, it happens before lunch. So nobody may be woken up for it. The system must repair it by itself.

---

## 3. How Does It Work?

### 3.1 The big picture: from one machine to many buildings

Think of a very large hotel. A guest does not ask for "the room that was cleaned by Anna". They ask for *a* room. The reception finds one. If a room has a broken shower, the guest gets another one.

A large computing company treats its machines in the same way. Two words help to keep this clear:

- A **machine** is hardware (or a virtual machine).
- A **server** is a *program* that answers requests.

In daily speech, people use "server" for both. In this lesson, we keep them apart, because no program has "its own" machine. A cluster manager places the programs. At Google, this system is called **Borg**. Kubernetes was built later by people who knew Borg, so you already know the main ideas: jobs with many copies, health checks, restarts, requests for CPU and memory.

#### The building

```text
machine → rack → row → cluster → data centre building → campus
```

**In words**: machines stand in a **rack** (a cupboard with shelves). Many racks form a row, and rows form a cluster. One building holds one or more clusters, and several buildings stand on one campus. Each level is also a level of **failure**. A machine can die alone. A rack dies when its power supply or its network switch dies. A building can lose its power, and a campus can be flooded.

This matters when you calculate risks. "Two machines will not fail at the same time" is true only if they share nothing. Two copies in one rack share a switch. When it breaks, both are gone in the same second.

With thousands of machines, something is broken at each moment. That is normal. The software must hide it, so that neither the users nor the service teams notice a dead disk.

#### The network

Inside one building, a very fast network connects each machine with each other machine at nearly the same speed. The machines are also as equal as possible. So it does not matter much where the cluster manager places a program.

Between the buildings, the lines are longer and more expensive. A central program (with reserve copies) calculates the best ways through the network, so simple and cheap switches are enough. It also controls who may use how much of these lines. **Bandwidth is a resource like CPU.** Somebody has to share it out, or one large copy job will slow down everybody.

#### Storage in layers

At the bottom are ordinary disks. Above them is a cluster file system. It makes one huge, shared disk out of thousands, and it cares for copies and encryption. Databases stand on top of it. There are several, because needs differ: one for huge simple tables that may be a little out of date, one with real transactions across the whole world, one for large files such as videos. (Lesson 0028 compares kinds of databases.)

#### One way of talking

All services speak with each other in the same way, by remote procedure calls (Lesson 0028). A **remote procedure call** (RPC) looks like calling a function, but the function runs in another program. This has a practical advantage: if a program grows too big, you can move one of its functions into a service of its own. The program that asks is the *frontend*, and the one that answers is the *backend*. Most services are both: a backend for the one above, and a frontend for the one below.

#### The life of a request

Somebody types an address into the browser and presses Enter:

```mermaid
flowchart LR
    U["User"] -->|"1. Where is the shop?"| DNS["DNS: name server"]
    U -->|"2. Request"| P["Proxy at the edge"]
    P -->|"3."| F["Shop frontend"]
    F -->|"4."| B["Search backend"]
    B -->|"5."| D[("Database")]
```

**In words**: first the browser asks DNS for an address, and gets one near the user. The request goes to a proxy at the edge of the network. The proxy looks for a healthy copy of the shop with free capacity. The shop asks the search service, and the search service asks the database. The answer goes the same way back. Two kinds of balancing happen on the way: between buildings (3.4) and between copies (3.5). Each arrow can fail, and each needs a timeout (Lesson 0032).

### 3.2 Shipping changes safely: release engineering

Roughly 70% of all outages at Google begin with a change to a running system. So the way to more reliability is not "fewer changes". It is **better ways to change**: go step by step, notice problems quickly, and go back safely. Machines do this better than tired people. When no person has to press the buttons, the toil becomes smaller *and* the releases become safer.

Lesson 0013 taught you the pipeline. Here is what large companies add.

**Release engineering** is a skill of its own: everything between the source code and the installed program. The central idea is that a release is a product from a factory and not a piece of handmade art. Everybody can build it again and gets the same result. If the process changes, it changes on purpose.

Four principles carry it:

1. **Self-service.** Each team releases on its own, as often as it wants. The release engineers do not press buttons for others. They build good tools, choose good default settings, and write good documentation. So each team does not have to invent the same things again.
2. **High speed.** Some teams build every hour, and then choose one version from the ones that passed all tests. Others follow *push on green*: each version whose tests are all green goes out by itself. Small releases contain few changes, so the search for a mistake is short.
3. **Hermetic builds.** *Hermetic* means closed, like a jar. The result depends only on the source code and on the listed tools with their exact versions. It does not depend on what is installed on the build machine. If two people build the same version on two machines, they get the same program. Even the compiler has a version in git.
4. **Rules that the system enforces.** Who may approve a change? Who may start a release, or change the build itself? The tool checks this, and not a poster on the wall. Nearly each change needs a review by a second person.

**One big library of code.** At Google, most teams share one code repository. When you change a shared part, the tests of *everybody who uses it* run. And if you find a mistake in the code of another team, you can send them a proposal to repair it. Other companies use many repositories. Both work, but in both you need an answer to the question "who breaks when I change this?"

#### The way of a release

1. All work goes to the main line of the code. Tests run after each change.
2. For a release, a branch is cut at one exact point: the last version whose tests were all green. Nobody continues to develop on this branch.
3. A bug is repaired on the main line first. Then this one repair is copied to the branch. This is a **cherry-pick** (Lesson 0021). So you know exactly what is inside: the old version plus this repair, and no unknown extra. The rebuild uses the *same old* tools, so that nothing else changes.
4. The tests run **again on the branch**. This mixture of code has never existed before. They should be the same tests as on the main line, so that no surprise waits at the end. Then the *finished package* is tested once more as a whole, in an environment of its own.
5. The finished package gets a name, a fingerprint and a signature, so nobody can exchange it secretly. A movable label such as `canary` or `production` says which version runs where.
6. The system writes a log of each step. Each release also has a list of all its changes. When something breaks, this list is the fastest way to a suspect.

**How fast should it go out?** That depends on the risk:

| Kind of service | Example of a rollout |
| :--- | :--- |
| Internal, easy to undo | Every hour, everywhere |
| For users, many clusters | One cluster first, then double the number until all have it |
| A base for everything, such as storage | Over several days, region by region |

A **canary** is the first small group. (Lesson 0013, section 3.10 explains the name.) A common plan is 0.1% of the servers on the first day, then 1%, 10% and 100%. A canary is not really a test. It is more like letting a few customers taste the soup. It finds only problems that happen to show up.

Choose the stages in different regions. People there sleep at other times and use the service in another way, so you find other problems. Somebody or something reliable must watch each stage. If it looks strange, **go back first, and search for the reason afterwards**.

Change one thing at a time. If a release contains a hundred changes and the site becomes slower, you do not know which one it was.

#### Configuration is also a release

Wrong settings are a common reason for outages. Settings look harmless, and so people send them around all tests. Always keep them in git with a review. Then choose how they travel:

| Way | Good | Bad |
| :--- | :--- | :--- |
| The server reads the newest settings from the main line | Simple | The running settings and the checked-in settings can differ |
| Settings and program in one package | One version, easy to go back | Each new setting needs a new release |
| Settings in a package of their own | You can release each one alone, and the packages have versions | You must know which pairs fit together |
| Settings in an external store, read while running | Quick, no restart | A wrong value is everywhere at once. Test and roll out this, too |

**Fail in a sensible way.** One day, a file will arrive empty, cut in half, or full of nonsense. A program that accepts it can switch off a whole company in a minute. So check two things: is the *form* right, and does the *meaning* make sense? A list of addresses without your own main address is surely wrong. A file that is suddenly 80% smaller is suspicious. So is a block list with a rule that matches *everything*.

Google once marked the whole internet as dangerous for a short time, because of a single wrong character in such a list.

In such a case, **keep working with the old settings and raise an alert**. A person can then decide. Do the same for data that arrives late: warn long before the old data expires.

**Start early.** Decide on the release process at the beginning of a project, when it is cheap. Even if you cannot automate it yet, write it down. And measure your speed: how long does a change need from the merge until the users have it?

### 3.3 Simplicity: the price of every line

Look into a kitchen drawer. There are tools that nobody has used for years. Nobody throws them away: "perhaps we will need this one day". So it takes longer each day to find the knife.

Software collects things in the same way. A system that never changes would be stable, but useless. The work is therefore a **balance between speed and stability**. Simplicity helps both sides.

**Boring is good.** A detective story should surprise you. A production system should not. "It did exactly what we expected" is the best sentence that you can say about a release.

**Two kinds of complexity.** *Essential* complexity belongs to the problem. Taxes are complicated, so a tax program is, too. *Accidental* complexity comes from us: three ways to do the same thing, a clever trick, an old workaround. Ask for each complicated thing: does the *problem* need this, or do *we* do this to ourselves? SREs push back when new accidental complexity comes in. And when they take over an old system, they remove it bit by bit.

**Delete dead code.** Do not comment it out "in case we need it", and do not hide it behind a flag that is always off. Git remembers everything. A forgotten switch in old code can wake up one day and cause a disaster. This has happened to real companies.

**Each line is a responsibility.** Somebody must read it, test it and repair it. Being able to *remove* a thousand lines is a good day's work. Watch how programs grow: they become bigger and slower with small steps that nobody notices.

**Small interfaces.** An API with five functions is easier to understand, to test and to improve than one with fifty. It is also a good sign: whoever can offer something in five functions has understood the problem. A designer is finished not when nothing can be added, but when nothing more can be taken away. Saying "no" to a new function also protects the thing that you want to do really well.

**Small parts with a clear purpose.** You want to repair one part without touching the others. If a box in your drawing is called "misc" or "utils", it has no purpose, and one day everything depends on it. (Lesson 0038 says more about how to cut a system into parts.)

**Is sloppy code ever fine?** Yes, for a quick experiment that has an end date and never goes to production. The danger is the experiment that stays.

**Does this care make developers slow?** No. A reliable process finds a mistake on the same day, while the author still remembers the change. That is faster than searching for it three months later.

And remember this when you plan something new: **a complicated system that works has almost always grown out of a simple system that worked.** It is very hard to build the complicated one at once.

👉 **Now try questions 1 and 2 of Exercise A, Section 12.**

### 3.4 Bringing each user to a good data centre

A pizza company has one kitchen in the capital. Even if this kitchen were endlessly large, people at the other end of the country would eat cold pizza. And if it burns down, nobody eats at all.

One giant computer has the same two problems. **Distance** costs time: light in a glass fibre needs about 5 milliseconds for each 1,000 kilometres, in one direction. And it would be a **single point of failure**, one thing whose failure stops everything. So there are many data centres, and we must decide where each request goes.

#### What is "the best place"?

It depends on the request.

- A **search** should be quick. Send it to the nearest place, measured in network time.
- A **video upload** takes a while anyway. It should arrive completely. Send it over a line with much free space, even if the way is longer.
- Sometimes a place that is a little farther away is better, because its cache is already warm, or because the near line is full.

Between buildings, distance is the most important thing. *Inside* a building all machines are equally near. There, only one thing counts: a fair share of the work.

This decision is made at several levels. The first is DNS. The second is a load balancer in front of the machines. The third is the choice of one copy for each call, which is the subject of 3.5.

#### Level 1: DNS

Before a browser can send a request, it asks DNS for an address (Lesson 0009). That is a good moment to steer it. The simplest way is to return several addresses, and let the browser choose. This is easy, but you have no control: each address gets about the same share, and the browser does not know which one is near.

A better name server gives different answers to different people. **Anycast** helps: many name servers in the whole world have the same address, and the network brings the question to the nearest one. This server can answer with addresses near itself. Or it uses a map of all networks and their places. Such a map must be kept up to date, and that is real work.

But there is a middleman. Your computer does not ask the name server of the shop. It asks a **resolver**, usually from the internet provider, and the resolver asks on. This causes three problems:

1. **You see the resolver, and not the user.** The user may live far away from it. An extension of DNS called *EDNS client subnet* lets the resolver say roughly where the user is. The big public resolvers support it, at least in part.
2. **You do not know how many people stand behind one question.** The resolver keeps the answer and gives it to all its users. So one answer can move one person, or a million. Good systems estimate the size and the place of the users behind each resolver.
3. **You cannot call an answer back.** It lives until its TTL is over (*time to live*, Lesson 0009). So a short TTL is important, but some resolvers ignore it. When a building fails, some users will still try its old address for a while.

And "the nearest" is not enough. The building also needs free capacity, working power and a healthy network. So the name server must hear from the monitoring how each building is doing.

DNS alone is therefore not sufficient. The answer also has little space, much too little for the addresses of a thousand machines. It is a good first level, and a second one must follow.

#### Level 2: one address for many machines

You know a **virtual IP address** (VIP) from Lessons 0009 and 0010: one address for the outside, with many machines behind it. The users never notice when you add, repair or update a machine. A **network load balancer** receives each packet and passes it on. Two questions are interesting.

**Which machine gets the packet?** "The one with the least work" sounds best. But all packets of one connection must go to the same machine. So the balancer needs a table with all connections. This table can become too large, for example during an attack. The alternative needs no memory: calculate a number from the packet (a *hash* of the addresses and ports) and divide it by the number of machines. The remainder of the division chooses the machine.

This has a trap that you know from Lesson 0029. If one of ten machines dies, you now divide by nine, and almost *every* connection lands on another machine and breaks. **Consistent hashing** avoids this. Imagine all machines on a big ring. Each connection has a place on the ring too, and goes to the next machine on its right. If a machine disappears, only *its* connections move. Good balancers combine both: normally the table, and the ring when the table gets too full.

**How does the packet get there?**

| Way | Idea | Price |
| :--- | :--- | :--- |
| NAT | Change the destination address (Lesson 0009) | The balancer needs an entry for each connection, and all answers go back through it |
| Change only the hardware address (MAC) | The machine sees the original addresses and answers the user **directly**. That saves much, because questions are small and answers are large | All machines must be in one local network. That does not work for thousands |
| Put the packet into another packet | Like a letter in a second envelope. The machine can be anywhere, and it can answer directly | The packet grows by some bytes. If it becomes too large for the line (its *MTU*, Lesson 0009), it must be cut into pieces. So allow larger packets inside your network |

The second and third way are called **direct server return**. Google uses the third one. Cilium and similar tools can do it in Kubernetes, too.

### 3.5 Sharing the work inside a data centre

A supermarket has ten cash desks. At desk 3, the queue goes back to the milk. At desk 8, the cashier reads a magazine. The shop has enough desks. It only shares the customers badly.

The same happens with copies of a program. **The fullest copy sets the limit.** When it is at 100%, you cannot send more traffic to the building, even if the others are half empty. So bad sharing means paying for 80 CPUs and using 50.

One basic rule first: run at least three copies. With two copies, you lose half of your power when one dies.

In this section, a **client** is a program that sends requests, for example the shop frontend. A **backend** is one copy of the service that answers. Each client decides on its own which backend gets the next request.

#### Which backends are able to work?

**A limit on open requests.** Each client counts how many requests to each backend are still without an answer. At a limit, for example 100, it sends no more to this one. That is a simple protection, but a crude one. The backend can be in trouble long before the limit. And with requests that take minutes, such as long polling (the server keeps the question open until there is news), a healthy backend may reach it.

**The third state.** A backend is not only "healthy" or "dead". There is something in between, which Google calls a **lame duck**: "I still answer, but please send me nothing new." A backend enters this state before it stops. It tells all its clients, finishes the open requests, and then exits. So a release causes no errors.

You know this polite goodbye from Lesson 0033, section 3.2. In Kubernetes, a failing readiness probe has a similar effect. The state is also useful at the *start*: the program warms up first, and then takes traffic.

#### How many backends should one client know?

Every open connection costs a little memory and CPU on both sides, also for regular health checks. With 1,000 clients and 1,000 backends, everybody to everybody makes a million connections. So each client talks to a small group only, often 20 to 100 backends. This is called **subsetting**. Take larger groups if you have only a few clients, or if single clients send big waves of requests.

Which group? If each client chooses at random, some backends get many clients and others very few. You will measure this in 6.2. A better way is like dealing cards:

1. Shuffle the list of all backends.
2. Give the first cards to client 1, the next ones to client 2, and so on, until all cards are dealt. This is one round.
3. Shuffle again for the next round, and continue.

**In words**: within a round, each backend is given out exactly once. So in the end all backends have nearly the same number of clients. Shuffling matters: during a release, neighbours on the list restart one after the other, and nobody should have only neighbours. A *new* shuffle in each round matters as well. If a backend dies, its work is then spread over many others, and not over the same few.

A good method also changes few connections when backends restart, come or go, because opening new ones costs time.

#### Which one gets the next request?

**1. Round robin.** One after the other, in a circle. It is simple, and better than pure chance. But the busiest backend may still use twice as much CPU as the calmest one. The reasons:

- Some clients send much more than others.
- Requests are not equal. "All mails of the last day" is nothing for one user and heavy work for another. The most expensive request can cost a thousand times more than the cheapest. One heavy request also slows down all others on the same copy. A limit per request helps: "at most 100 mails, then ask for the next page". (Be careful with pages: if the list changes while somebody reads it, entries can appear twice or be missed.)
- Machines are not equal. One CPU is faster than another. Large companies therefore count in a standard unit of computing power, and not in "cores".
- Neighbours disturb. Another program on the same machine fills the shared memory cache or the network. This can cost up to 20%.
- A freshly started copy is slow. Some languages, such as Java, need minutes to reach full speed. Let such a copy warm up as a lame duck.

**2. Least loaded.** The client sends the request to the backend with the fewest open requests. This avoids busy ones. But there are three problems:

- A client sees only its *own* open requests, and not those of the other clients.
- Many open requests do not always mean much work. Often they only wait for a database.
- **The sinkhole.** A broken backend answers "error" after one millisecond. It never has open requests, so it looks like the best one of all, and attracts more and more traffic. Water flows into the hole in the same way. The cure: count recent errors as if they were open requests.

**3. Weighted round robin.** Each backend writes into its answers how busy it is and how many errors it has. The clients give it points, and backends with more free power get more requests. In practice, this worked best at Google, because the one who knows the load reports it.

👉 **Now try 6.1 and 6.2.**

### 3.6 When there is too much: handling overload

Even with perfect sharing, one day more people come than you can serve. Then you have three choices, in this order: send the work to another place, give a cheaper answer, or refuse. Lesson 0032 explained cheaper answers, load shedding and retries. This section adds what you need when many teams share one service.

#### Measure capacity in the right unit

"This service can handle 500 requests per second." Until when? One new function makes each request twice as expensive, and the sentence is wrong. Requests are too different, and they change. **Measure capacity in resources**: "we have 500 CPU cores". The cost of a request is then the CPU time that it needs.

CPU alone is often a good enough signal. If memory gets short in a language with automatic memory cleaning, the cleaning costs more CPU, so you see it there. In other systems, give the programs enough memory so that the CPU is always the first limit.

#### Quotas: only the one who takes too much gets errors

A shared house has one hot water tank. One person showers for an hour, and all others have cold water. It would be fair if only *this* person ran out.

A shared service does the same with **quotas**: each customer team gets an agreed amount of CPU time. If the service is full, only the teams above their quota get errors. The sum of all quotas may be more than 100%, because not all teams reach their maximum at the same time. This is the same bet that you know from limits in Kubernetes (Lesson 0012).

#### The client holds itself back

Saying "no" is cheaper than doing the work, but it is not free. If a million requests per second must be refused, the backend is busy with refusing. So the *client* should stop sending. A clever, simple method is called **adaptive throttling**. Each client counts two numbers over the last two minutes:

- **requests**: how many did my program want to send?
- **accepts**: how many did the backend accept?

On a normal day, both are equal. If `requests` grows larger than *K* times `accepts`, the client begins to drop a part of the new requests itself, before they reach the network:

```text
                         requests − K × accepts
chance to drop  =  max(0, ───────────────────────)
                             requests + 1
```

**In words**: the more often the backend says no, the more often the client does not even ask. With K = 2, the backend refuses about one request for each one that it accepts. With K = 1.1, it refuses only about one of ten, so it is protected better.

But a small K has a price: the clients learn later that the backend is healthy again, because few questions reach it. The method needs no central service. It works badly for a client that sends only a request now and then, because this client knows too little.

#### Not everything is equally important

When a ship has trouble, the order is known: first the people, then the cargo. Give each request a level of importance in the same way. Google uses four **criticality** levels:

| Level | Meaning | Example |
| :--- | :--- | :--- |
| Highest | Users see serious damage if it fails | Pay |
| Normal | Users see damage. The default. You must have enough capacity for these two levels | Show the order |
| Can wait | A part may fail. It is tried again in minutes or hours | A nightly job |
| Can be dropped | May often fail | Suggestions while typing |

The rules are simple. The service refuses a level only when it already refuses everything below it. Quotas and the throttling of the client are counted for each level separately, too. The level is set **once**, near the user, and is then passed on automatically to all further services. So a database deep in the system knows that this small query belongs to a payment. And importance is not the same as speed: suggestions while typing must be fast, but nobody misses them.

#### Each copy protects itself

A copy should watch its own load and begin to refuse before it falls: first the lowest level, and later higher ones. A good signal is the number of threads that are running or *want* to run. If it stays above the number of CPUs for some time, there is too much work. A short peak does not count, because the value is smoothed.

The goal: a copy that is built for a certain rate still delivers this rate when two times, or even ten times, as much arrives. Many people believe that an overloaded copy should refuse *everything*. No. It should take as much as it can do, and refuse only the rest.

It is often kinder to refuse always the *same* small group of clients for a while. Then most users have no trouble at all, and not everybody a little. (Some services also answer noisy clients very slowly on purpose. This is called *tarpitting*.)

#### Retry, or not?

A copy says "I am overloaded". What should the client do?

- **Only a few copies are full**: try again at once. The next copy probably has room. Inside one building this costs almost no time.
- **Most copies are full**: do not try again. Give the error back. More requests make it worse.

The backend does not treat a second try in a special way. It refuses quickly, and by pure chance the next try lands on another copy. So the retry itself moves work to the copies that have room.

How does the client know which case it is? Lesson 0032, section 3.4 showed you retry budgets. At Google the numbers are: at most three tries per request, and at most 10% retries per client. Without the second rule, the load can become nearly three times as large. With it, it grows only to 1.1 times.

There is one more trick. Each request carries a counter: "this is my second try". If a backend sees many requests with high counters, the others must be full, too. Then it answers *"overloaded, do not try again"*. And only the layer directly above repeats, never several layers. This layer then passes on "do not try again", or it gives a cheaper answer.

#### Connections cost, too

Even clients that send nothing keep connections open and check their health. With very many sleepy clients, the checks can cost more than the work. Check less often, or close the connections.

A related problem is a big batch job that starts 5,000 workers in the same second. All of them open connections. Put a small **proxy** between the job and the service. If it is too much, only the proxy suffers, like a fuse in your house. The normal customers notice nothing.

👉 **Now try 6.3.**

### 3.7 Cascading failures: what else you need to know

One domino falls, and pushes the next one. A **cascading failure** grows by itself: one lost copy gives more work to the others, so the next one falls sooner. The same happens with whole buildings. One cluster falls, the load balancer sends its users to the next one, and this one falls as well. Because machines do this, it can take only a few minutes.

You know this from Lesson 0032: sections 3.4 (retries), 3.10, 3.11 and 3.16 explain how it begins, and what protects you. This section adds the view of a very large system.

#### What runs out, and what you see

| What is missing | What happens next |
| :--- | :--- |
| **CPU** | All requests become slower. So more of them are open at the same time, and they need more memory. Queues grow. Health checks do not get an answer in time. Or a guard inside the program (a *watchdog*) believes that it is stuck, and stops it. Callers give up, but the work is still done for nobody |
| **Memory** | The program is killed. Or it spends its time on cleaning memory, which needs CPU, which makes everything slower, which needs more memory. Caches shrink, so more questions reach the database |
| **Threads** | Requests wait. Health checks fail |
| **File descriptors** (the numbers for open files and connections) | No new connections are possible |

These shortages feed each other. So **the place that you see first is often not the beginning**. The database is full, because the cache is small, because the frontend needs memory for open requests, because its memory cleaning is badly set. During the outage, nobody will find this whole chain. Retries are a typical example: in the graph, they look like a result of the trouble, but often they are its cause. That is one more reason to help first and to search later.

#### Why it does not end when the crowd goes home

A service can handle 2,000 requests per second. At 2,200 it collapses. The traffic falls to 1,800, and it is still down. Why? Only a few copies are alive. Each new copy gets a flood in its first second, and dies. If 10% of the copies are healthy, they can carry 200 requests per second, and not 1,800. **So the load must fall far below the old limit before the service can stand up.**

Load balancers can make it worse, without bad intentions. They avoid copies that had errors, and so the remaining ones get even more.

#### How to protect yourself, in this order

1. **Test until it breaks.** This is the most important point. You cannot guess which resource runs out first.
2. **Prepare cheaper answers.** For example, search only a part of the data, or use an older copy that lies nearby.
3. **Let each copy refuse** when it is full, early and cheaply.
4. **Refuse at a higher place**, too: at the proxy for single noisy addresses, at the load balancer for everybody. Be careful: a fixed limit does not know how healthy the service is at the moment. So it may let too much in on a bad day, and refuse people on a good day although there is room.
5. **Plan capacity.** If one cluster breaks at 800 requests per second, and the peak is 2,900, you need four clusters, plus two in reserve: six. But capacity only makes a cascade less *probable*. When half of your buildings are gone, no plan is large enough.

**Short queues.** Lesson 0032, section 3.19 showed you how to calculate the *longest* queue that users can accept. For steady traffic, large services are stricter: they keep the queue at half the number of workers or less, so that the service says no early. Only services with short, wild waves need longer queues.

**The cheaper mode needs care.** Think about three questions: Which signal switches it on? What exactly do we leave out? In which layer? The mode is used seldom, and code that seldom runs is often broken. So keep it plain, run a few copies in this mode regularly, send an alert when many copies enter it, and have a switch to turn it off quickly.

#### Time limits, continued

Lesson 0032 explained timeouts, and that the remaining time should travel with the request. Five more points:

- **Not too short either.** Some honest requests need longer, for example a big report. If the limit is below their normal time, they fail *every* time.
- **Check before each step** of the work: is there still time? If the customer has already gone, stop.
- **Take a little off** for the way over the network when you pass the remaining time on. And set an upper limit for calls that are not important.
- **Pass cancellations on.** If the work is no longer needed, tell all services below. This happens with *hedged* requests, where you ask two copies and take the first answer. It also works upwards: if one part has failed for good, say so at once, and stop the other parts of the same request.
- **One exception**: if a long repair job is nearly out of time, let it save its progress first. Then the next try can continue from there.

**Two groups of answer times.** This one surprises most people. A frontend has 500 workers and gets 600 requests per second. Normally each needs 0.1 seconds, so 60 workers are busy. Now 3% of the requests hang, and the timeout is 60 seconds:

```text
hanging:   18 per second × 60 seconds   =  1,080 workers needed
healthy:  582 per second × 0.1 seconds  =     58 workers needed
```

**In words**: the small group alone needs twice as many workers as exist. So more than half of *all* requests fail, and not 3%. The average time does not show you this. Look at the spread of the times (Lesson 0034).

And protect yourself: short timeouts, an immediate error when a backend is known to be gone, and a limit like "no customer may use more than 25% of the workers".

#### Cold starts

A copy that has just started is slow. It must open connections, and its cache is empty. This happens after a restart, after maintenance, and in a new building.

Ask about each cache: is it for **speed** or for **capacity**? If the service survives with an empty cache and is only slower, it is a speed cache. If the database would collapse without the cache, then the cache is a part of your capacity, and losing it is an outage. Many caches begin as the first kind and silently become the second.

One help is to keep the cache in a program of its own, such as Redis. Then it survives the restart of your service. The price is one more call. Also raise the load slowly after a start, and keep all buildings a little busy, so that their caches stay warm.

#### Calls should go down, and not sideways

A frontend calls a backend, and the backend calls the database. That is a clear direction. Problems begin when backends call *each other*, for example to pass on a user who belongs to a colleague. If all workers of A wait for B, and all workers of B wait for A, nothing moves any more. And such calls often increase exactly when the system is in trouble. Better: the backend answers "wrong place, ask number 7", and the frontend asks number 7 itself.

#### What starts it?

- A few copies die, for example from a **query of death**: one special request that crashes each program that reads it.
- A release restarts too many copies at once, or the new version needs more CPU. Release at calm hours, or leave enough reserve.
- Natural growth, and nobody added capacity.
- Maintenance: a building is empty, and the others carry its load.
- The *kind* of request changes: larger pictures, a new customer, another mixture.
- **Borrowed CPU disappears.** Your copies often use more CPU than they have reserved, because the machine has some free. This works until the neighbour needs it. Test with your reserved amount, and not with the luck of the day.

#### Testing, all the way

- Raise the load until the service breaks, and *further*. A good service then answers some requests with errors, and still does its full amount of work. A bad one collapses. Check also that the answers are still *correct*. Some mistakes appear only when many requests run at the same time.
- Raise it slowly, and in another test suddenly. Caches make a difference.
- Then lower it. Does the service come back alone? How far must the load fall?
- Test each part alone, since each has its own limit.
- If you are experienced, test a small part of production: remove copies, or make a backend unreachable. Keep free capacity ready, in case your protection does not work.
- Know your biggest customers. Do they wait longer and longer between tries? What do they do when you are gone for an hour?
- Test the *unimportant* services. Switch off the suggestions. Then do something nastier: let them accept requests and never answer. The payment must still work.

#### First aid during a cascade

You may use this list in an incident (Lesson 0035):

1. **Add resources**, if you have some free. In a death spiral, this alone is not enough.
2. **Stop the health checks from killing** copies that are only slow. If half of the copies are starting and the other half is being killed, nothing can recover.
3. **Restart carefully**, a few at a time, and only if you know why. Otherwise you make the caches empty as well.
4. **Drop traffic, and be brave.** First repair the trigger, or it all begins again. Often the trigger is a recent change, so look at what was changed last, and undo it.

   If you can choose, drop unimportant traffic first, such as pages that are loaded in advance. If that is not enough, let only 1% of the traffic in, until most copies are healthy, and raise it slowly, for example 1%, 10%, 30%, 50%, 100%. If you have several clusters, you can also sacrifice one: send all traffic there, so that the others can recover. Users will be angry, but it ends the outage.
5. **Switch to the cheaper mode.**
6. **Stop batch work**: reports, copies, index updates.
7. **Block the bad request**, if one special kind causes the crashes.

And one last warning. Retries, automatic restarts, moving traffic away and caches all make a *normal* day better. Each of them can also make a *bad* day much worse. When you add one, ask both questions.

### 3.8 Agreement between machines, in practice

Lessons 0029 and 0030 explained split brain, majorities and consensus. In one sentence: several machines agree on one answer, and the answer stays true as long as more than half of them live. Here you learn *where* this is needed, what it costs, and how to place the copies.

#### Many problems are this one problem

Look at these questions:

- Who is the leader?
- Who belongs to our group at the moment?
- Who holds the lock?
- Has this message been saved safely?
- What is the newest value of this setting?

They look different, but each is a question of agreement. Home-made solutions for them work for years, and then fail on the worst day. Three typical examples:

- **A pair of servers that watch each other.** Each sends a sign of life. If it is missing, the other one switches the partner off and takes over. Then the network becomes *slow*. Both think that the other is dead. Now either both are leaders, or both have switched each other off. A time limit cannot tell "dead" from "slow".
- **A person decides.** If the two copies lose contact, the system stops and calls somebody. No data is damaged. But such faults usually come together with a large network problem, when everybody is busy. And if the network is so bad that machines cannot agree, a person cannot see much more.
- **Gossip.** Each machine tells its neighbours whom it knows, like news in a village. When the network splits, each half hears only its own gossip, and each half chooses a leader.

Broken networks are seldom cleanly cut. They are slow, or lose some packets, or work in one direction only. So the rule is: **for everything that must be agreed, use a proven and well-tested system**, such as etcd, ZooKeeper or Consul.

Use it as a *service* that your program asks. Do not build a library into each program, because then each team must know how to run it with the right number of copies. At Google, this service is called Chubby. It is a small, very reliable store for locks and tiny important data, for example "the leader is copy 4, at this address".

#### 🔎 Going deeper (optional, skip on first read): how it works inside, with Paxos

Lesson 0030 showed Raft. The older method is called **Paxos**. Other names that you may meet are Zab (in ZooKeeper) and Mencius. A round of Paxos looks like this:

1. One machine proposes: "I want to decide something, with number 12."
2. The others answer: "Agreed, I will not accept a number below 12 any more", unless they have already seen a higher number. They write this promise to disk first, so that they still keep it after a restart.
3. If more than half have agreed, the machine sends the value. If more than half accept it, it is decided for ever.

**In words**: numbers bring order, and the majority brings safety. Two majorities always share one machine, and this machine would notice a contradiction. The method never gives a wrong answer. But nobody can promise *when* it finishes: if two machines always outbid each other with higher numbers, nothing is ever decided. This is called *duelling proposers*. Therefore practical systems choose one steady leader, and wait for a random time before they try again.

#### What people build on top

An agreement about *one* value is not very useful. An agreement about a *list* of steps is. If all copies begin in the same state and do the same steps in the same order, they stay equal. This is called a **replicated state machine**. On this base you get:

- **Databases and configuration stores.** They give the same answer everywhere, without trusting the clocks. (Systems that decide by time stamps have a weak base, because clocks differ, as Lesson 0030 showed. Google's Spanner knows how wrong its clocks can be at most, and waits for that time.)
- **A leader for an ordinary program.** You write a plain program, start three copies, and the lock service makes sure that only one works. The agreement is needed only at the election, so its speed hardly matters.
- **Barriers.** "Nobody begins with part two before part one is complete." MapReduce needs this (Lesson 0031).
- **Locks**, but always as a **lease**, which is a lock that ends by itself after some time. Otherwise a crashed program holds the lock for ever. Locks made by hand are difficult. If a database with transactions can do the work, let it do the work.
- **Queues.** A worker does not *remove* a task. It borrows it for some minutes. If the worker dies, the task becomes free again. The queue itself must have several copies, because everything stops without it. If all receivers get all messages in the same order, this is called *atomic broadcast*, and it is again the same problem of agreement.

#### 🔎 Going deeper (optional, skip on first read): what it costs

Each decision needs a trip to a majority and a write to the disk there. Inside one building, a trip takes about a millisecond or less. Between Europe and America it is about a tenth of a second. If a disk write needs 10 milliseconds, one after the other gives only 100 decisions per second. People often conclude that such systems are too slow for real work. That is not true. Many of Google's most important systems use them, with some tricks:

- **Pack many changes into one decision** (*batching*), and start the next decision before the last one has finished (*pipelining*).
- **Use one log on the disk** for the agreement and for the data together.
- **Keep connections open.** If thousands of clients are far away, put a proxy into each region that holds the connections.
- **Read cleverly.** There are four ways: ask the leader; make a full decision for the read; ask any copy and accept an old value; or give some copies a **read lease** for a part of the data. As long as the lease runs, they may answer alone, and each change must wait for all of them.

The leader itself is a limit. All changes go through it, it sends the most data, and if its machine is slow, everything is slow. Users who live far from it wait longer. Some systems let the leadership rotate. No method is the best for all cases. It depends on how much is read and written, how large it is, and how far away the copies are. A method that saves one step (*Fast Paxos*) can even be slower, if the client has a bad connection to all copies.

#### How many copies, and where?

To survive *f* failures you need 2*f* + 1 copies. (If machines may *lie*, 3*f* + 1.) So three copies survive one failure. But most missing copies are missing because of **planned maintenance**. If one of three is being updated and a second one dies, everything stops. That is why important systems use **five**. If one of the five is missing, stay calm. If two are missing, add new ones now, because the next loss stops everything.

Do not take six. With six you need four for a majority, so you still survive only two failures. You have paid more, and you have one more machine that can break.

An extra copy can still be useful if very many people *read*. But each one gives the leader more to send. And if you have thousands of small groups, one more copy for each group means thousands more copies. And think about *where* the extra copy stands. If two of the copies are in one building, both are gone together.

A **failure domain** is everything that can fail through one event: a machine, a rack, a room, a building, a whole region. Place the copies in different ones. The farther apart, the more you survive, and the longer each decision takes. Do not exaggerate. If all your users live in one city, it does not help much that your lock service survives the end of this city.

More points for the plan:

- **Copies are not backups.** They copy each mistake faithfully. A wrong command or a bug deletes the data on all five. You need separate backups (Lesson 0015, and 3.11 below).
- **If the majority is lost**, you must choose: wait for the machines to come back, or force the rest to go on alone. If you force it, decisions that only the lost machines knew may be gone. (In Raft, the leader knows all decisions. So if the leader is among the survivors, nothing is lost.)
- **Slow copies matter.** If all are well, a slow one does not hurt, because the majority does not wait for it. As soon as one fast copy fails, everybody waits for the slow one. Copies that have missed something must be able to catch up.
- **"Ask the nearest copy" can fall like dominoes.** A big wave from one region kills the nearest copy, then the second nearest, and so on.
- **Spread the leaders.** A system with a thousand small groups has a thousand leaders. By chance or by an "intelligent" rule, all of them may end up in the fastest building. Then this building needs a huge line, and if it fails, the traffic of all leaders jumps to another line that may be too small.

#### What to watch

An agreement service carries many others, so watch it closely:

- How many members are healthy? Does one of them stay behind?
- **Is there a leader?** Without one, nothing works. How often does it change? Many changes point to a bad network.
- Does the number of decisions grow? If it stands still, the service is stuck, even if all programs are running. Compare also how many proposals are made and how many are accepted.
- Each new leader gets a higher number. This number may only grow. If it ever goes down, you have found a serious bug.
- How long does a decision take, and how much of this time do the network and the disk need?

> #### 🔎 Going deeper (optional, skip on first read)
>
> **Copies on two continents.** Ideally all copies are equally far from each other. Between continents this is impossible. A common plan for five copies is two in the middle of America, one on its east coast, and two in Europe. The one on the coast is a bridge: together with it, each side has a majority without waiting for the far one.
>
> If exactly this copy fails, every decision becomes much slower. A costly answer is nine copies in three groups. A group votes when two of its three members agree, and two of three groups decide.

👉 **Now try question 6 of Exercise A, Section 12.**

### 3.9 A clock that must not fail: distributed cron

You know cron from Lesson 0002 or from daily work: "run this command each night at 2:00". In Kubernetes, it is the CronJob. It looks like the simplest thing in the world. But what happens if the machine with cron is dead at 2:00?

Normal cron lives on **one** machine. It starts a job and forgets it. It does not know if the job succeeded, and it does not repeat what it missed. (A relative called *anacron* does this for daily jobs, on laptops that are often switched off.)

#### Missed or doubled: which is worse?

Think of two jobs. "Delete old temporary files" may be skipped, and it may run twice. Nobody notices. "Pay the salaries" must not be skipped, and running it twice is a disaster.

A cron service does not know what its jobs do. When something is unclear, it must choose. The advice: **rather skip than run twice.** You can start a missed job by hand. You cannot take back 10,000 newsletters. This also means that the *owner* of a job must watch if it ran. The simplest way is an alert: "The last successful run is older than 25 hours."

#### How to build it for a whole data centre

1. **Separate the clock from the work.** One cron service serves the whole data centre. The cron service only decides *when*. The cluster manager starts the job on any machine. Each job states how much CPU and memory it needs, because it no longer has a machine of its own.
2. **Keep reserves warm.** If the cron program had to be started on a new machine first, some minutes would be lost. So several copies run all the time, in rooms with different power supplies. One is the leader. The others know everything and can take over in less than a minute.
3. **Remember what you have begun.** Before the leader starts a job, it tells the other copies: "I am starting job *report*, the run for 02:00." It waits until the majority has noted this (3.8). After the start it tells them again. When it loses its role, it must stop at once. Otherwise two leaders start jobs.
4. **Plan for the crash in the middle.** The leader has said "I am starting", and then it dies. Did the job start or not? Perhaps only a part of the start has worked. There are two ways out. Either starting it a second time does no harm, or the new leader can find out what has happened.

   For the second way, each run gets a **name in advance, which contains the planned time**, for example `report-2026-12-23-0200`. The new leader looks: does a job with this name exist? If yes, all is well. If not, it starts it. Without the time in the name, yesterday's run could be mistaken for today's.
5. **Depend on little.** Base services such as cron should still work when half of the building does not. The amount of data is tiny, so the service keeps it itself, on the local disks of its copies. A new copy asks a neighbour for the current state.

   The full list of changes would grow for ever. So the service saves a **snapshot** ("this is the state now") from time to time, and throws the older changes away. Only the snapshots are also copied to an outside store. If all copies die together, it loses the last few minutes, and that is acceptable.

Kubernetes CronJobs follow the same ideas. The controller names each Job after the planned time. `concurrencyPolicy: Forbid` prevents two runs at once, and `startingDeadlineSeconds` says how late a run may still start (Lesson 0007). The documentation also says that a job may, in rare cases, run twice or not at all. So **make your jobs harmless to repeat** (idempotent), whenever you can.

**Midnight is a bad time.** Everybody chooses 00:00. Then thirty teams start thousands of workers in the same second. Google added a sign to its cron format: `?` means "any value, please choose for me". The system then spreads the jobs over the hour. You can do the same by hand: take 02:17, and not 02:00. Some jobs really need a fixed time, for example because a partner waits for a file at 6:00. So a few peaks always remain.

### 3.10 Data pipelines

A bakery works in steps: mix, wait, form, bake. Each step takes what the step before has prepared. A **data pipeline** is the same: a program reads data, changes it, and writes it for the next program. Lesson 0031 explained batch and stream processing. Here we look at what happens to pipelines after three years.

The number of programs in the chain is the *depth*. Some pipelines have one step, others have dozens.

#### Why the nightly job becomes a problem

A **periodic pipeline** starts at fixed times, for example each night. On the first day, everything is well adjusted: the number of workers, the size of the pieces, the time. Then the company grows, and the job slowly becomes fragile:

- **Uneven pieces.** You split the work by customer. Most need a minute, but the largest one needs five hours. The next step waits for all, so the whole job takes five hours. Adding workers does not help.
- **Kill and restart makes it worse.** One piece hangs. Somebody stops the job and starts it again. If the job did not save its progress, all work of the last hours is lost.
- **Too late to know.** Many batch jobs report their numbers only at the end. If they die in the middle, you know nothing. Report *while* working.
- **The cheap place.** Batch jobs often run on machines that are free at the moment. That is cheap. But when the cluster is full, they start late, or they are thrown out in the middle. If the result must be there at 6:00, pay for reserved machines.
- **Too often.** The job needs 20 minutes, and somebody wants fresher numbers: "Run it every 15 minutes!" Now the runs overlap, wait for each other, or kill each other, and nothing is ever finished.
- **Wrong repeating.** A program that never tries again loses pieces of work, and nobody notices. A program that tries again at once and for ever makes each small problem larger (Lesson 0032).
- **The herd.** Ten thousand workers begin in the same second and crush the database. An inexperienced person sees that the job is late, and adds *more* workers.
- **The accidental meeting.** Three pipelines run every 3, 4 and 5 hours. Usually they do not disturb each other. Every 60 hours, all three run together, and something breaks. It looks like a mystery, until you draw all three into one graph.

So ask some questions at the *beginning*: How will the data grow? Which changes are probable? How fresh must the result be? **If the work never really ends, do not build a periodic job. Build a continuous one.** Decide this early. Otherwise the wish comes at the worst moment, when a large new customer has just arrived.

#### A continuous pipeline that does not get confused

The following design comes from a system at Google called Workflow. Many modern tools and queues work in a similar way.

```mermaid
flowchart LR
    M["Task master: list of all tasks"] -->|"lends task 17 for 5 minutes"| W1["Worker A"]
    M -->|"lends task 18"| W2["Worker B"]
    W1 --> S[("Storage: the real data")]
    W2 --> S
    W1 -->|"17 is done"| M
```

**In words**: a master keeps the list of tasks. It does not keep the data, only notes about where the data lies. It has the list in memory, because that is fast, and also writes each change to a disk, so that a crash does not lose it.

Workers have no memory of their own. They borrow a task, do it, write the result, and report it. (Programmers may know this shape as *model, view, controller*: the master is the model, the workers are the views, and a third part adjusts the number of workers.) A worker can die at any moment, and its task goes back to the list.

A long chain of work is cut into **stages**. When a task of the first stage is done, it creates a new task for the second stage, and so on.

How can the result be right, although workers die, sleep and wake up again? Four rules protect it:

1. **A lease for each task.** Only the worker that holds the valid lease may report "done". One that slept too long is refused.
2. **A unique name for each output file.** The sleeper cannot overwrite the file of the worker who took over.
3. **A new number for each change** of the task *or of the settings*. If the settings change in the middle, old results are refused. Some work is lost, but the results are never mixed.
4. **A token that names the master.** Worker and master check in each message that they belong together. So a wrong address or a wrong load balancer cannot connect a worker with a foreign list.

You have met the ideas behind them already: leases and fencing tokens in Lesson 0030, and idempotency in Lesson 0031.

**If the whole building fails**: a second pipeline runs in another place. The first one notes each task that it begins in a small, worldwide store, and it gives a sign of life there. When the sign is missing, the second one takes over the open tasks.

👉 **Now try question 7 of Exercise A, Section 12.**

### 3.11 Data that must not be lost

A photo album burns. It does not matter to the owner that the shelf survived. Users feel the same about their data.

#### What users mean by "safe"

For a user, there is no difference between "deleted", "damaged" and "I have not been able to open it for a week". So data is safe when it is **right and reachable**. An e-mail provider once needed more than a week to bring back the mail of its users. The data was not lost, but many users had already left. A practical first limit for you: nobody should wait longer than 24 hours.

Compare two numbers. If a service works 99.99% of the time, users are happy. If 99.99% of the *bytes* in your database are right, it is a disaster: in 2 gigabytes, up to 200 kilobytes are rubbish, and the database perhaps does not start. So data needs stricter goals than availability.

Each service also has to balance several wishes: always reachable, quick, large, easy to change, and private. If a user asks you to delete something, it must really disappear within a reasonable time. So "we keep everything for ever" is no solution.

The secret is not that nothing ever breaks. It is to **notice damage early and to repair it fast**.

#### How data gets lost

Three questions describe each loss:

| Question | Possible answers |
| :--- | :--- |
| What caused it? | The user, an administrator, a bug in the app, a fault in the platform, broken hardware, a disaster at the site |
| How wide? | Many people, or only a few |
| How fast? | A big bang, or a slow leak over weeks |

**In words**: six causes, two sizes and two speeds make 24 combinations. No single protection helps against all of them. A daily copy in the same building does not survive a fire. A copy in another building does not help if the bug has been damaging your data for three months. At Google, the most common reason was a **bug in software that deleted data or broke the links between data**. The most difficult cases were slow leaks that somebody noticed weeks later.

Modern apps make this harder. The picture lies in one store, its title in another, and a copy in a cache. If each store has its own backup from another hour, the parts do not fit together after a restore.

You already know from Lesson 0015 that copies (replicas) are not backups. A wrong delete reaches all copies within a second. So we use **defence in depth**, which means several different layers, one behind the other.

#### Layer 1: do not really delete

- **A trash can** for the user. It protects against "Oops!"
- **Soft delete**: the program only *marks* the data as deleted. Normal users no longer see it, but support staff can bring it back. This protects against mistakes of developers, and against attackers who take over an account and delete everything.
- **Delayed delete** in the storage system itself, for the case that the program really says "delete".

After some time the data must really disappear, because users have a right to that. Usual waiting times are 15 to 60 days. Most stolen accounts and mistakes are noticed within 60 days.

The most dangerous person is a developer who writes a big cleaning job without knowing the old code well. So build the soft delete into the shared interface. Then nobody can forget it. A *version history*, as in documents, helps with damaged content. But look what it does with deletion: often the history disappears together with the document.

#### Layer 2: backups that serve the restore

Nobody wants backups. People want **restores**. Backups are like taxes, and the restore is the fire brigade that you pay with them. So do not ask "How do we make copies?" Begin at the end: what do we want to survive, how fast must we be back, and how much of the newest data may be missing? (These are RTO and RPO, Lesson 0015.) Give the restore a goal, like any SLO, and prove with exercises that you can reach it.

An **archive** is something else. It keeps old records for the law, for years. It may take a week to read it. Do not call it a backup.

One kind of copy is not enough, so use levels:

| Level | Where | How long kept | Restore takes | Helps against |
| :--- | :--- | :--- | :--- | :--- |
| Near | Snapshots, next to the database | Hours to a few days | Minutes | Most bugs and wrong commands |
| Middle | Another storage system in the same place | One to two weeks | Hours | Faults of the database storage, bugs found late |
| Far | Another place, and another technology | One to three months | Days | Fire, and faults that destroy a whole kind of storage |

The deeper you go, the slower and older the copies become, and the more they protect you from. **Use different technology** for the levels. If a bug in one kind of storage destroys your data, it also destroys all copies on the same kind. That is the reason why some companies still use tape. An export into another file format helps in a similar way. But try the way back, too, because the translation can have bugs of its own.

Keep copies of the backups themselves too, in different places (if this is too expensive, store Monday's backup in one place, Tuesday's in another, and so on), and use a common method that many others test every day.

Full backups cost power. Make them at calm hours, and between them save only what has changed (*incremental*). How far should you go back? Bugs are sometimes found after months. But with an old backup, the tables may look different today, and you must merge old and new data by hand. After a slow leak, each customer may even need a different day, because the damage did not reach all of them at once.

Many services choose between 30 and 90 days. The middle level should at least reach back over your last few releases, to a time before the newest bug.

**When the data is huge**, "copy everything" is impossible. One disk needs weeks or years to read it. Then: check and copy the parts that no longer change *once* (last year's orders, for example). Save only new data each day. Split the work, so that many machines copy at the same time. And do not build a chain of a thousand small backups, because a restore needs *all* of them, one after the other.

#### Layer 3: notice damage early

Bad data does not sit still. Other programs read it, calculate with it, and write new bad data. So run **checks beside the application** which read the data regularly: Does each order have a customer? Does each photo in the list have a file? Even if your database promises to be correct: trust it, and check. (Lesson 0039, section 3.11 says more about this.)

- Check only rules whose violation is a disaster. If the check complains about harmless things, people switch it off.
- Run the most important checks each day. Run the expensive ones less often, or split them, so that each day a part is done.
- Give them a speed limit, so that they do not slow down the users.
- For each alarm, the person on call needs a runbook and a tool to look into the details. Save the findings at once, because the traces may be gone in an hour.
- Let one team build the framework, and let each product team write its own rules.
- If a kind of damage is well understood, the check may repair it by itself, and report it. Then "files are disappearing!" becomes a quiet ticket for Monday.

These checks cost time to build. Begin before the first damage, and not after it. They also give courage. Developers who know that mistakes are found within a day dare to change things.

#### Only a tested restore counts

A light bulb does not break when you press the switch. It was broken before, and you notice it in the dark. It is the same with restores. So **test the whole way, from the backup to the running app, automatically and all the time**. Send an alert if the test has *not* reported success. Check these points:

- Is the backup complete, or perhaps empty?
- Do we have enough machines for the restore?
- Does it finish in the promised time? Can we see how far it is?
- Do we depend on something that is closed on Sunday?

**A story with a good end.** A bug in a storage system once deleted the mail of a small group of users, on all copies at once. The mail came back from tapes. Tape was another technology, so the bug could not reach it. And the team could say at once how long the repair would take, because it had practised exactly this. Many teams helped, also some that had nothing to do with mail. That worked because one plan told everybody what to do.

**A story with many lessons.** A music service had a job that removed files of users who had deleted them. It was rewritten to be faster. A month later, a user reported that some songs did not play. An engineer found that the links to the files were gone. The new job had removed hundreds of thousands of songs that nobody had deleted.

The team stopped the job at once. But it could not stay off for long, because other users had a right to real deletion. So the bug had to be found quickly, too. A quick program counted the damage.

Then two groups worked at the same time: one looked for the bug, the other one brought the backups back. The tapes were in another place, so trucks had to drive. Because the restore needed thousands of tapes, scripts did the work and not people. While most files were still on their way, the team already tried the last steps with a few of them.

Some tapes were bad or missing, but there were extra copies for this case. A part of the songs had never been saved, because the bug was faster than the backup. The shop could deliver many of these again, and for the rest, the apps of the users uploaded their files once more. It took about a week.

And the bug? The job had several steps with a pause between them. The second step *assumed* that the first had finished. When the data grew, the first step needed longer than the pause. Such a **race** (two things run, and the result depends on who is faster) first hits one file in a million, and later many.

What to take from it:

- The team could do this because it had practised a large restore some weeks before.
- Never rely on "three hours are surely enough". Let step 2 *check* that step 1 is complete.
- Set an alert on the **total** number of deletions, for example ten times more than on a busy day.

#### The attitude

1. **Stay a beginner.** Never say "this cannot happen here".
2. **Trust, but check.**
3. **Practise**, automatically, because people forget it.
4. **Use several layers.** Each one fails one day.
5. **Look again when the product changes.** A search index can be built again, so it needs no backup. Then somebody adds comments by users to the same store. Now it is precious, and nobody has noticed.
6. **Get faster.** When your restores work, shorten the time until you notice a loss. After that, work on losses that never happen at all.

👉 **Now try 6.4.**

### 3.12 Testing for reliability

"If you have not tried it, assume that it is broken." This hard sentence is a good start.

Two sources tell you how much you may trust a system. The **past**: monitoring shows how it behaved. The **future**: you try to predict how it will behave after a change. A prediction is good only if nothing has changed, or if you can describe each change.

Each test takes away a piece of the "we do not know". The more your tests cover, the more you may change before you have to stop and watch. How much testing you need depends on your goal: a service with 99.99% needs more than one with 99%.

A passed test does not *prove* that a system is reliable. But a failed one proves that it is not. And there is a nice calculation. A bug that a test finds before the release has a repair time of zero, because no user ever saw it. The later you find a bug, the more it costs, and in production it costs the most.

Lesson 0013 explained unit, integration and end-to-end tests. Here are more kinds.

#### Tests before the release

| Test | Question |
| :--- | :--- |
| Smoke test | Does the most important path work at all? If not, stop here and save the time for the rest |
| Performance test | Does it still need as much time and memory as before? Programs become slow in tiny steps |
| Regression test | Are the old bugs still gone? It is a museum of all bugs that you had. Each new bug gets a place in it |

**Where do you begin if there are no tests at all?** Make a list, and sort by importance. Begin with code that moves money, with interfaces that others use, and with one smoke test for each release. After that, each reported bug becomes a test, because a fault that users saw shows you exactly where a test was missing. Requests from the log that got a strange answer are good material for this.

"We need more tests" is a wish and not a plan. Write down a goal with a date: "by May, tests cover 80% of the payment code". Do not try to test everything equally. A small script that you use once does not need the same care as the payment.

**Keep the main line green.** If the build or a test is broken, repair it *before* anything else. The reasons: later repairs are harder, a broken line slows down everybody, you can no longer release at a fixed rhythm, and in an emergency you cannot release quickly.

**Speed matters.** Engineers should have the result before they begin with something else. Good build tools know which part depends on which, and run only the tests that a change can influence. Long tests run in the background, before the review ends.

**Flaky tests are poison.** A *flaky* test fails sometimes, without a reason. Suppose that you have 10,000 tests, and each fails falsely in one of 10,000 runs. Then about 63% of all good changes are stopped. Repair or remove such tests quickly, or people will ignore all of them.

#### Tests in production

Production is different from every test system. During a release, it even contains two versions at the same time. So some tests must run there.

- **Configuration test**: is the running configuration the same as the file in git?
- **Stress test**: where is the limit? (Lesson 0033, section 3.6)
- **Canary**: a small part of the traffic gets the new version (3.2). Compare its errors with those of the old version.
- **Probes**: a program asks regularly with *known bad* requests, which must be refused, and with *known good* ones, which must work. The first group matters more than you think: "everybody gets in, without a password" also looks like 100% success. Some good requests cannot be repeated in production, for example a real payment. Keep those for the tests before the release.

**Old and new together.** A frontend and a backend change at different times. So four combinations can meet: old with old, old with new, new with old, new with new. Test all four. If a probe shows that one pair does not work, the rollout should stop by itself.

**Fake neighbours.** For tests you often replace another service with a fake. The team that owns the real service should also keep the fake. Otherwise the fake shows how the service worked last year.

**How dangerous is a bug that slips through a canary?** Ask what it does. *First kind*: the request itself fails. The number of errors grows with the traffic, and you see it quickly. *Second kind*: it damages data that others read later. *Third kind*: it depends on the damaged data of earlier requests. The second and third grow faster than the traffic, and they are hard to repeat on your laptop. If you see an unexplained curve that grows faster and faster, stop the rollout first.

#### Configuration needs tests, too

At Google, most failures that slip through begin with a configuration change. There are two kinds of files. Some change seldom and exist mainly for emergencies: "switch off feature X". Others change each day. Treat the second kind like a program: review, tests, canary. Otherwise the reliability of your site will be the reliability of this file.

- Keep the files close to the code, with the same reviews.
- Prefer plain data such as YAML, with a **schema** (a list of allowed fields and values) that a machine checks. Some systems use a full programming language for settings. Then nobody can know how long loading will take, or if it ever ends. Set a time limit.
- Sometimes you must push a fix *now*, before all tests have finished. Have such an emergency path ("break the glass"). It should make noise: a ticket is written, and the tests still run and report afterwards.
- Expect that a file arrives half-written. Suppose a list of users ends in the middle, and a tool deletes everybody who is not on the list. Use a mark at the end or a checksum. And let the tool that *notices* a strange difference report it, but not "repair" it by deleting.

Give features and operations separate error budgets if they often fight about one. Then each side sees its own effect.

#### Test your own tools

The scripts of the operations team can do more damage than any app. They need tests as well.

- A tool that goes around the normal interface, for example directly into the database files, needs a barrier. For example, it checks at the start if this copy is marked as "out of service", and refuses to work on all others. The mark is removed only when the normal health check is happy again.
- Automation can disturb automation. One tool removes machines, the other one adds them. A cluster tool may even move the machine on which it runs itself. Ask: "Does it work if somebody else is changing things right now?"
- Tools for disasters are easier to trust if they work offline: build a complete, correct state from a snapshot, and let the service start from it with its normal checks.
- After setting up something large, use a chain of small checks that shows the first broken link (Lesson 0034, section 3.10).

**Tests with chance.** *Fuzzing* sends random input. Chaos tests stop random machines (Lesson 0035). Such tests are hard to repeat. So write down the random starting number (the *seed*) and the list of actions. If the same list fails 8 times in 100, you know how rare the bug is, and after the repair you can prove that it is gone. Then make a normal test out of it.

### 3.13 Planning capacity by saying what you want

#### The basic rules

How many machines will you need next year? Demand grows in two ways. **Organic** growth comes by itself: more people use the product. **Inorganic** growth comes from decisions: a launch, a campaign, a new country. You need a forecast for both. It must look further ahead than the delivery time. If machines take four months to arrive, a forecast for two months is worthless. And compare your old forecasts with what really happened, until they fit.

Then translate requests into machines with regular load tests (Lesson 0033). Plan for the peak, plus reserve. **N + 2** means: the N copies that you need at the peak, plus one that is being updated, plus one that may fail. If your copies or clusters have different sizes, calculate with the *two largest* ones missing. In a small region you may accept N + 1. Then in rare cases some users go to another region and wait a bit longer, but you save much money.

How busy your machines are depends on three things: how much the users ask for, how many machines you have, and how much work one machine can do. The team that runs the service can influence all three. That is why capacity planning belongs to it, and not to a distant purchasing department.

Three more points:

- **Adding capacity is itself a risky change**, more than moving some traffic. You change load balancers, networks and settings. Do it quickly, only when it is needed, and check that the new place gives *right* answers before users get there.
- **Slower software is lost capacity.** If a release makes each request 10% more expensive, you have lost 10% of your machines on that day.
- **Watch the use of machines.** Unused machines are paid for as well.

#### The old way: a plan in a spreadsheet

Four times a year, people collect wishes, calculate in a big table, get it approved, and buy. Two weeks later, a project is late, the traffic grows faster, or a building is finished only in autumn. Now the whole table is wrong, and somebody begins again. The plans for the later quarters are built on it, so they are wrong as well. Such plans are fragile, slow, and never exact. Fitting hundreds of services into dozens of buildings is a puzzle that no person can solve well by hand.

The worst thing is what the table does *not* say. It says: "50 CPU cores in building Berlin-2." Why 50? Why there? Nobody remembers. If Berlin-2 is full, nobody can say if Hamburg would do.

#### The new way: write the wish

You know this idea from Kubernetes and Terraform: describe the *goal*, and let a program find the way. The same works for capacity. It is called **intent-based planning**. Look at how the wish can become better, step by step:

| Level | The wish | What the program may decide |
| :--- | :--- | :--- |
| 1 | "50 cores in Berlin-2" | Nothing |
| 2 | "50 cores in any two buildings in Germany" | The place |
| 3 | "Serve the demand of each region, with N + 2" | The place and the amount |
| 4 | "Run this service with 99.999%" | Everything, also how much reserve is needed |

**In words**: the higher the level, the more reasons are written down, and the more freedom the program has. Level 3 already gives the greatest part of the gain.

What must the program know?

- **Dependencies.** The shop needs the search service, and that needs a database, at most 30 milliseconds away. If the shop moves, the others must move as well. The list has several levels.
- **Performance numbers.** "For each request, the shop asks the search service three times. One core of search can serve 100 of these." You get them from load tests and from monitoring.
- **Demand**, **supply** and **prices.**
- **Priorities.** If there are not enough machines, who gets less? Someone decides this anyway. It is better to decide it openly and before.

The program calculates a plan, and a list of the wishes that it could *not* fulfil. If something changes, you press the button again. No meeting is needed. You will build a tiny one in 6.5.

At Google, this tool was built by the SREs themselves. Lesson 0040 tells you how an operations team can build such software.

👉 **Now try 6.5.**

---

## 4. Decision Tree

```text
I have a problem in a system with several copies
│
├── Some copies are full, others sleep
│   ├── fewer than about 20 copies ──► every client knows all copies
│   ├── requests cost very different amounts ──► weighted, by reported load
│   └── "least loaded" ──► only if errors count as load
│
├── Everything is full
│   ├── one customer takes too much ──► quotas
│   ├── refusing costs too much ──► clients hold back (3.6)
│   └── unimportant work is in the way ──► levels of importance
│
├── Machines must agree on something (leader, lock, setting)
│   ├── use etcd, Consul or ZooKeeper. Do not build it yourself
│   └── 3 copies, or 5 if you must update without fear
│
├── Work must be done regularly
│   ├── it ends, and small delays do not matter ──► periodic job
│   └── it never really ends ──► continuous pipeline
│
├── Data could be lost
│   ├── by a person or a bug ──► soft delete, then backups
│   ├── by hardware or fire ──► copies and backups in another place
│   └── slowly, without anybody noticing ──► validators
│
└── I must change something
    └── small, tested, first for a few (canary), with a way back
```

**In words**: first look for the line that describes your problem. Then go to the right. Each answer names the idea that you should read again.

---

## 5. Tradeoffs

| Idea | What you win | What it costs |
| :--- | :--- | :--- |
| Many data centres | Short ways, survives a disaster | Copies must agree over long distances |
| Short TTL in DNS | You can move users faster | More questions to the name server |
| Subsetting | Fewer connections | Less even sharing if it is done badly |
| Weighted round robin | Even use of all copies | Each backend must report its load |
| Low K in throttling | The backend is protected better | Clients notice the recovery later |
| Five copies in place of three | You survive a failure during maintenance | More machines, and more traffic for the leader |
| Strict checks of the data | You find more | More false alarms, and rules that forbid good changes |
| Long waiting time before the real deletion | You can undo more mistakes | More disk, and users wait longer for their right to deletion |
| Push on green | Very small, quick releases | Your tests must be really good |
| Planning by intent | The plan can be calculated again at any time | Somebody must keep the data about each service up to date |

**One question for all of them**: "Do we have this problem *now*, or do we find it interesting?" Simplicity (3.3) is also a feature.

---

## 6. Hands-on

You need a terminal and Python 3. On Ubuntu and in WSL, Python is usually there. No cluster is needed, and no Docker. Test it:

```bash
python3 --version
```

**What you should see**: a line such as `Python 3.12.3`. Any version from 3.9 on is fine. If the command is not found, install the package `python3`, as in Lesson 0002.

You do not have to know Python. You create small files, start them, and read the results. Section 7 explains the important lines.

1. Create a folder:
   ```bash
   mkdir -p ~/large-lab
   ```
2. Go there:
   ```bash
   cd ~/large-lab
   ```

**The most common first mistake**: a copied file loses its spaces at the beginning of the lines. Python then says `IndentationError`. Copy the block again, completely.

### 6.1 The trap of the least loaded copy

A service has ten copies. Copy 10 is broken: it answers "error" after one millisecond. The healthy ones need 20 to 80 milliseconds. Which way of sharing is the best?

1. Create the file:
   ```bash
   nano balance.py
   ```
   Put this into the file, save and close:
   ```python
   import heapq, random, sys

   policy = sys.argv[1]
   random.seed(1)
   names = [f"copy-{n}" for n in range(1, 11)]
   open_now = {n: 0 for n in names}
   recent_errors = {n: 0 for n in names}
   got = {n: 0 for n in names}
   errors = 0
   running = []          # (end time, copy, was it an error?)
   next_one = 0

   for i in range(20000):
       now = i * 0.001                     # 1,000 requests per second
       while running and running[0][0] <= now:
           _, name, failed = heapq.heappop(running)
           open_now[name] -= 1
           recent_errors[name] = recent_errors[name] * 0.9 + (10 if failed else 0)
       if policy == "roundrobin":
           name = names[next_one % 10]
           next_one += 1
       elif policy == "leastloaded":
           name = min(names, key=lambda n: (open_now[n], random.random()))
       else:                               # "careful": errors count as open requests
           name = min(names, key=lambda n: (open_now[n] + recent_errors[n], random.random()))
       failed = name == "copy-10"          # this copy is broken
       seconds = 0.001 if failed else random.uniform(0.02, 0.08)
       heapq.heappush(running, (now + seconds, name, failed))
       open_now[name] += 1
       got[name] += 1
       errors += failed

   for n in names:
       print(f"{n:8} {got[n]:6}  {'#' * (got[n] // 400)}")
   print(f"failed requests: {errors / 200:.1f}%")
   ```
2. Before you start it: which rule will do best? Write down your guess.
3. First, one after the other:
   ```bash
   python3 balance.py roundrobin
   ```
   **What you should see**: each copy gets 2,000 requests. At the end: `failed requests: 10.0%`. That is fair, and not good.
4. Now the copy with the fewest open requests:
   ```bash
   python3 balance.py leastloaded
   ```
   **What you should see**, shortened:
   ```text
   copy-8      488  #
   copy-9      483  #
   copy-10   15550  ######################################
   failed requests: 77.8%
   ```
   This is the **sinkhole**. The broken copy is always "free", so it gets three of four requests.
5. Now errors count as if they were open requests:
   ```bash
   python3 balance.py careful
   ```
   **What you should see**: `copy-10` gets 1 request, all others about 2,200, and `failed requests: 0.0%`.

Your numbers should be the same or very similar, because the program starts with a fixed random number.

### 6.2 Random groups and dealt groups

There are 100 clients and 100 backends. Each client may know ten backends.

1. Create the file:
   ```bash
   nano subsets.py
   ```
   ```python
   import random

   random.seed(3)
   CLIENTS, BACKENDS, SIZE = 100, 100, 10
   backends = list(range(BACKENDS))

   def show(title, groups):
       count = [0] * BACKENDS
       for group in groups:
           for b in group:
               count[b] += 1
       print(f"{title:8} fewest clients: {min(count):2}   most clients: {max(count):2}")

   show("random", [random.sample(backends, SIZE) for _ in range(CLIENTS)])

   dealt = []
   while len(dealt) < CLIENTS:
       random.shuffle(backends)                      # a new shuffle for each round
       for start in range(0, BACKENDS, SIZE):
           dealt.append(backends[start:start + SIZE])
   show("dealt", dealt)
   ```
2. Start it:
   ```bash
   python3 subsets.py
   ```
   **What you should see**:
   ```text
   random   fewest clients:  4   most clients: 17
   dealt    fewest clients: 10   most clients: 10
   ```

**How to read it**: with random groups, one backend has 17 clients and another one only 4. The first one works four times as much. With dealt cards, all have ten.

Try it with larger groups: in the line `CLIENTS, BACKENDS, SIZE = 100, 100, 10`, change the last number to 50, and start it again. The random groups become better, but they are still not even.

### 6.3 Clients that hold back

A backend has power for 100 answers per second. A refusal is cheaper than an answer, but it still costs 0.3 of an answer. On a normal second, 80 requests come. From second 6 to second 20, it is 300.

1. Create the file:
   ```bash
   nano throttle.py
   ```
   ```python
   import random, sys

   K = float(sys.argv[1])        # 0 means: the clients do not hold back
   random.seed(1)
   POWER = 100                   # units of work per second
   COST_OK, COST_NO = 1.0, 0.3   # an answer costs 1 unit, a refusal 0.3
   history = []                  # (requests, accepts) of the last seconds
   print("second  wanted  arrived  answered")

   for second in range(1, 31):
       wanted = 300 if 6 <= second <= 20 else 80
       reqs = sum(r for r, _ in history[-10:])
       accs = sum(a for _, a in history[-10:])
       drop = max(0, (reqs - K * accs) / (reqs + 1)) if K else 0
       arrived = sum(random.random() >= drop for _ in range(wanted))
       if arrived * COST_OK <= POWER:
           answered = arrived
       else:                     # refusing the rest also costs power
           answered = max(0, int((POWER - arrived * COST_NO) / (COST_OK - COST_NO)))
       history.append((wanted, answered))
       if second % 5 == 0:
           print(f"{second:6}  {wanted:6}  {arrived:7}  {answered:8}")
   ```
2. Without any holding back:
   ```bash
   python3 throttle.py 0
   ```
   **What you should see**:
   ```text
   second  wanted  arrived  answered
        5      80       80        80
       10     300      300        14
       15     300      300        14
       20     300      300        14
       25      80       80        80
       30      80       80        80
   ```
   The backend could answer 100. It answers 14, because it spends nearly all its power on saying "no".
3. Now the clients hold back, with K = 2:
   ```bash
   python3 throttle.py 2
   ```
   **What you should see**: in the seconds 10, 15 and 20, between about 70 and 95 requests are answered. After the rush, the numbers climb back to 80.
4. Now with K = 1.1:
   ```bash
   python3 throttle.py 1.1
   ```
   **What you should see**: during the rush, 78 to 96 answers. But in second 30, long after the rush, only 21 of 80 requests arrive!

**Why?** With a K so near to 1, each request that the client drops itself also looks like a missing accept. The client continues to believe that the backend is sick. A strict rule protects well, but it finds the way back badly. In a real system with other numbers the effect may be weaker. The lesson stays: **always test the way back, too**.

### 6.4 Lose data, notice it, bring it back

You build a tiny shop database with SQLite. SQLite is a database in one file, and Python brings it along.

1. Create the file:
   ```bash
   nano shopdata.py
   ```
   ```python
   import os, sqlite3, sys

   db = sqlite3.connect("shop.db")

   def create():
       db.executescript("""
           DROP TABLE IF EXISTS customers; DROP TABLE IF EXISTS orders;
           CREATE TABLE customers (id INTEGER PRIMARY KEY, name TEXT, deleted INTEGER DEFAULT 0);
           CREATE TABLE orders (id INTEGER PRIMARY KEY, customer INTEGER, amount INTEGER);
       """)
       db.executemany("INSERT INTO customers (id, name) VALUES (?, ?)",
                      [(n, f"customer {n}") for n in range(1, 101)])
       db.executemany("INSERT INTO orders (customer, amount) VALUES (?, ?)",
                      [(n % 100 + 1, 10 + n) for n in range(300)])

   def backup():
       with sqlite3.connect("backup.db") as copy:
           db.backup(copy)

   def soft_delete():
       db.execute("UPDATE customers SET deleted = 1 WHERE id = 7")

   def buggy_cleanup():
       db.execute("DELETE FROM customers WHERE id % 10 = 0")   # far too many!

   def check():
       bad = db.execute("""SELECT COUNT(*) FROM orders o LEFT JOIN customers c
                           ON c.id = o.customer WHERE c.id IS NULL""").fetchone()[0]
       print("orders without a customer:", bad)
       sys.exit(1 if bad else 0)

   def restore():
       if not os.path.exists("backup.db"):
           sys.exit("there is no backup")
       db.execute("ATTACH 'backup.db' AS b")
       n = db.execute("""INSERT INTO customers SELECT * FROM b.customers
                         WHERE id NOT IN (SELECT id FROM customers)""").rowcount
       print("customers brought back:", n)

   {"create": create, "backup": backup, "soft-delete": soft_delete,
    "buggy-cleanup": buggy_cleanup, "check": check, "restore": restore}[sys.argv[1]]()
   db.commit()
   ```
2. Create 100 customers and 300 orders:
   ```bash
   python3 shopdata.py create
   ```
   No output means success.
3. Make a backup:
   ```bash
   python3 shopdata.py backup
   ```
4. Run the validator. It looks for orders whose customer does not exist:
   ```bash
   python3 shopdata.py check
   ```
   **What you should see**: `orders without a customer: 0`
5. A customer closes the account. Our program only *marks* it:
   ```bash
   python3 shopdata.py soft-delete
   ```
   Run the check again (step 4). It still says 0. Nothing is broken, and you could undo it.
6. ⚠️ Now a cleaning job with a bug. It really deletes, and it deletes far too many:
   ```bash
   python3 shopdata.py buggy-cleanup
   ```
   No error, no output. In real life, nobody would notice anything now.
7. Run the validator again:
   ```bash
   python3 shopdata.py check
   ```
   **What you should see**: `orders without a customer: 30`. The check has found it, before a customer did.
8. Bring the missing customers back:
   ```bash
   python3 shopdata.py restore
   ```
   **What you should see**: `customers brought back: 10`
9. Check once more, as in step 7. It says 0 again.

Look at step 8. The restore does not replace the whole database. It adds only the missing customers. All orders that were made after the backup are still there. This is the "merging" from 3.11.

If something goes wrong, begin again with step 2. It throws away the old tables.

### 6.5 A tiny capacity planner

You write down the wish: "Serve the demand of each region, with N + 2, as cheaply as possible." The program finds the buildings.

1. Create the file:
   ```bash
   nano plan.py
   ```
   ```python
   import math

   demand = {"north": 900, "south": 400}            # requests per second at the peak
   per_copy = 100                                   # one copy can serve this much
   reserve = 2                                      # N + 2
   buildings = {                                    # region, free places, price per copy
       "north-1": ("north", 6, 10),
       "north-2": ("north", 12, 14),
       "south-1": ("south", 3, 9),
       "south-2": ("south", 2, 12),
   }

   for region, load in demand.items():
       need = math.ceil(load / per_copy) + reserve
       print(f"{region}: {load} per second, so {need} copies")
       left = need
       for name, (where, free, price) in sorted(buildings.items(), key=lambda b: b[1][2]):
           if where == region and left > 0:
               use = min(free, left)
               left -= use
               print(f"   {name}: {use} copies, price {use * price}")
       if left:
           print(f"   NOT POSSIBLE: {left} copies are missing")
   ```
2. Start it:
   ```bash
   python3 plan.py
   ```
   **What you should see**:
   ```text
   north: 900 per second, so 11 copies
      north-1: 6 copies, price 60
      north-2: 5 copies, price 70
   south: 400 per second, so 6 copies
      south-1: 3 copies, price 27
      south-2: 2 copies, price 24
      NOT POSSIBLE: 1 copies are missing
   ```

**How to read it**: the north needs 9 copies for 900 requests, plus 2. The cheaper building is filled first. In the south, one place is missing, and the program says so openly.

3. Now the north grows. Change `"north": 900` to `"north": 1200`, and start it again. You have a new plan in one second, and nobody had to correct a spreadsheet.

### 6.6 Clean up, at the very end

⚠️ Do the exercises in Sections 10 and 12 first. They use these files. Then go to your home folder:

```bash
cd ~
```

The next command deletes the lab folder with everything in it. There is no trash can. Check the name before you press Enter:

```bash
rm -r ~/large-lab
```

---

## 7. The Code Line by Line

### 7.1 `balance.py`

| Line | Meaning |
| :--- | :--- |
| `random.seed(1)` | Start the "chance" at a fixed point. So each run gives the same result, and you can repeat it (3.12) |
| `open_now` | How many requests of each copy are still without an answer? |
| `now = i * 0.001` | Our simulated clock. Each millisecond, one request arrives |
| `while running and running[0][0] <= now` | Take all requests that are finished by now, and count them down |
| `recent_errors[name] * 0.9 + ...` | A memory for errors. Each error adds 10. With each finished request, the old value becomes 10% smaller |
| `next_one % 10` | The rest after dividing by ten: 0 to 9, and again from the beginning. That is round robin |
| `min(names, key=...)` | Take the copy with the smallest value. `random.random()` decides between equal ones |
| `seconds = 0.001 if failed` | The broken copy fails very fast. That is the whole trap |

### 7.2 `throttle.py`

| Line | Meaning |
| :--- | :--- |
| `COST_OK, COST_NO` | An answer costs 1 unit, a refusal 0.3 |
| `history[-10:]` | Only the last ten seconds count. In real life, two minutes are usual |
| `drop = max(0, ...)` | The formula from 3.6. It is never below zero |
| `random.random() >= drop` | Throw the dice for each request: send it, or drop it at home? |
| `answered = ...` | First the refusals are paid, and the rest of the power goes into answers |

### 7.3 `shopdata.py`

| Line | Meaning |
| :--- | :--- |
| `deleted INTEGER DEFAULT 0` | The column for the soft delete. 0 means "still there" |
| `db.backup(copy)` | SQLite copies the whole database correctly, also while somebody uses it |
| `UPDATE ... SET deleted = 1` | Mark, and do not remove |
| `LEFT JOIN ... WHERE c.id IS NULL` | Show orders, together with their customer, and keep only those where no customer was found |
| `sys.exit(1 if bad else 0)` | Tell the caller if it was good (0) or bad (1). So an automatic job can send an alert |
| `WHERE id NOT IN (...)` | Bring back only what is missing |

### 7.4 The same ideas in Kubernetes

📖 *Read along. You can skip this on the first read.*

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: shop-data-check
spec:
  schedule: "17 2 * * *"
  timeZone: "Europe/Berlin"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 3600
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: check
              image: registry.example.com/shop-tools:1.4.2
              command: ["python3", "shopdata.py", "check"]
```

| Line | Meaning |
| :--- | :--- |
| `schedule: "17 2 * * *"` | Each night at 02:17, and not at the full hour, when everybody comes |
| `timeZone` | Which clock counts |
| `concurrencyPolicy: Forbid` | Never two runs at once. Rather skip than double |
| `startingDeadlineSeconds: 3600` | If the start was missed, it may still begin up to an hour later |
| `backoffLimit: 2` | At most two more tries |
| `restartPolicy: Never` | A failed try gets a new Pod, so that you can read the logs of the old one |
| `image: ...:1.4.2` | An exact version, and not `latest` |

And do not forget the alert: "The last success is older than 25 hours."

---

## 8. What Can You Change?

| Where | Setting | Effect |
| :--- | :--- | :--- |
| DNS | TTL | Shorter: users move faster. Some resolvers ignore it |
| Kubernetes | `readinessProbe` and `preStop` | The polite goodbye (lame duck, Lesson 0033) |
| Kubernetes | `topologySpreadConstraints` | Copies in different failure domains (Lesson 0012) |
| Kubernetes | PriorityClass | What may be thrown out first when the cluster is full (Lesson 0012) |
| Load balancer (Envoy, nginx, HAProxy) | The rule: round robin, least requests, hash | Look for a setting that takes out copies with many errors. In Envoy it is called *outlier detection* |
| etcd, Consul | 3 or 5 members | Never an even number |
| Queue | Time of the lease or lock | Too short: work is done twice. Too long: a dead worker blocks the task |
| Database app | Days until the real deletion | Between 15 and 60 is usual. Ask about the law |
| Backup job | How long to keep, and how often to test | Ask first: how old can a bug be? |

---

## 9. Troubleshooting: Three Stories

### Story 1: One broken copy, and most requests fail

1. **Symptom**: 1 of 12 copies of `shop-api` is broken. But 60% of all requests fail.
2. **Think**: if the traffic were shared evenly, it would be about 8%.
3. **Gather**: requests per copy. Copy 7 gets twelve times as many as each other one. Its answers take 1 ms.
4. **Cause**: the load balancer uses "least requests". Copy 7 lost its database password and fails at once: a sinkhole.
5. **Quick fix**: take copy 7 out of the traffic.
6. **Real fix**: a readiness probe that notices this *local* fault, and a load balancer that counts errors.

A readiness probe must not fail on *all* copies because the shared database is slow (Lesson 0032). Here, only one copy had the wrong password.

### Story 2: The nightly report is not there in the morning

1. **Symptom**: the report used to be ready at 04:00. Now it is sometimes ready at 11:00, and sometimes not at all.
2. **Gather**: the job runs in 40 pieces. 39 end after 20 minutes. One needs six hours: the largest customer.
3. **What somebody did**: "It hangs!" They stopped it at 08:00 and started it again, several times. Each time, hours of work were lost.
4. **Fix**: split the work by order number and not by customer. Save the progress after each piece.
5. **Prevention**: measure the slowest piece, not only the whole job. Set an alert when it grows.

### Story 3: Backups are green, but the restore fails

1. **Symptom**: a bug deleted addresses of customers. The team wants to restore them. The backup from yesterday is 0.4 KB in size.
2. **Gather**: the backup job reports "success" each night. Its password expired three months ago. The dump program wrote an error into the file, and the script did not check it.
3. **Rescue**: an older snapshot of the disk still existed. Two weeks of changes were merged by hand.
4. **Cause**: they tested the *backup*, but never the *restore*.
5. **Prevention**: each night, a job restores the newest backup into an empty database, counts the rows, and reports "restore worked". An alert comes when this message is missing.

### If you see X, look at Y

| What you see | Where to look |
| :--- | :--- |
| A few copies at 100% CPU, others at 20% | The sharing rule, very different requests, or random subsets |
| Users still arrive at a building that you closed | DNS answers that are still cached |
| Errors for a few seconds in each release | Copies exit without the lame duck state |
| The service falls again and again after each restart | Too much traffic for the few healthy copies: let 1% in |
| etcd or Consul is running, but nothing can be written | No majority, no leader |
| Leader changes every few minutes | Slow disk, or a bad network between the copies |
| Something strange happens every 60 hours | Two or three jobs with different rhythms meet |
| A job is late and the database is slow | Too many workers. Do *not* add more |
| Everything was fine in the canary, then data is wrong | A bug that damages data and not requests. Stop, then run the validators |

---

## 10. Key Callouts

### ⚠️ Exam Alert

- To survive *f* failures you need 2*f* + 1 members. Three survive one. Five survive two. Six also survive only two.
- Replication is not a backup. RAID is not a backup either.
- A CronJob does not promise "exactly once". Make the job harmless to repeat.
- Readiness false = no new traffic. That is close to the lame duck idea.

### 🧠 Retrieval Practice

1. Why does the broken copy get the most traffic with "least loaded"?
2. Why does DNS see the resolver, and not the user?
3. What are the three layers of protection for data?

### ⚡ Common Mistake

"The job is late, so I give it more workers." If the pieces are uneven, the new workers have nothing to do. If the database is the narrow point, they make it slower. Look first *what* the job waits for.

### 📋 Key Concept

**With enough machines, rare things happen every day.** So a good system does not try to have no failures. It makes sure that a single failure is boring.

### 💡 Pro Tip

Take your most important database and answer one question in writing: "When did we last *restore* it, and how long did it take?" If nobody knows the answer, you have found the most useful task of the month.

### 🔬 Hands-On Exercise

What happens if the broken copy is not fast, but slow?

1. In `balance.py`, find this line:
   ```python
   seconds = 0.001 if failed else random.uniform(0.02, 0.08)
   ```
   Change `0.001` to `1.0`. The broken copy now needs one second before it says "error".
2. Which rule will be good now? Write down your guess.
3. Start it:
   ```bash
   python3 balance.py leastloaded
   ```
   **What you should see**: only a small part of the requests fails, about 0.7%. The slow copy has many open requests, so it looks busy, and it is avoided.
4. Change the value back to `0.001`.

So "least loaded" is good against *slow* copies, and dangerous with copies that *fail fast*.

---

## 11. Cheat Sheet

| Topic | One sentence |
| :--- | :--- |
| Release | Small, repeatable, first for a few, with a way back |
| Configuration | It is a release. Review it, test it, roll it out slowly |
| Simplicity | Delete what nobody uses. Git remembers it |
| DNS | A good first level, but never the only one |
| Network load balancer | One address for many machines. Consistent hashing keeps connections |
| Lame duck | Say goodbye before you go |
| Balancing | Best: the backend tells how busy it is |
| Overload | Send it elsewhere, answer cheaper, or refuse |
| Capacity | Count in CPU, and not in requests |
| Cascade | Let the traffic fall to 1%, then raise it slowly |
| Agreement | Use a proven service. Three or five members |
| Cron | Rather skip than double. Not at midnight |
| Pipeline | If the work never ends, do not start it once a day |
| Data | Trash, backups, checks. And test the restore |
| Tests | What you have not tried is broken |
| Capacity plan | Write the wish and the reason, and let a program calculate |

| Formula | Meaning |
| :--- | :--- |
| 2*f* + 1 | Members that you need to survive *f* failures |
| *n* ÷ 2, rounded down, + 1 | The majority of *n* members |
| max(0, (requests − K × accepts) ÷ (requests + 1)) | The chance that a client drops its own request |
| peak ÷ power of one copy, rounded up, + 2 | N + 2 |
| requests per second × seconds | Workers that are busy (Lesson 0032) |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. What is the difference between essential and accidental complexity? Give an example of each.
2. Why should you delete old code and not comment it out?
3. What does "hermetic" mean for a build, and why is it useful in an emergency?
4. Name the three ways to handle too much load, in the right order.
5. After a cascade, the traffic is lower than on a normal day, and the service still does not stand up. Why? What do you do?
6. Two servers watch each other and take over if the other one is silent. What can go wrong?
7. A cron leader dies in the middle of a start. How does the new leader find out if the job has begun?
8. Why must backups lie on another kind of storage?
9. Name two kinds of tests that run in production.
10. What is better in the wish "N + 2 in each region" than in "50 cores in Berlin-2"?

### B. Command Practice (predict before running)

1. In `subsets.py`, you change `SIZE` to 100, so each client knows all backends. What will both lines show?
2. In `plan.py`, you set `reserve = 1`. Is the south possible now?
3. You run `python3 shopdata.py buggy-cleanup` and then `python3 shopdata.py backup`. After that, you run `restore`. How many customers come back?

### C. Output Reading

This is the state of a group of five members of an agreement service:

```text
MEMBER   HEALTHY  ROLE      LAST DECISION
node-a   yes      follower  88120
node-b   yes      leader    88121
node-c   no       -         87002
node-d   yes      follower  88121
node-e   no       -         87950
```

1. Does the service still work?
2. How many more members may fail?
3. Somebody wants to update `node-d` now. What do you say?

### D. Troubleshooting Scenario

At 00:00, the database of a company is slow for ten minutes, each night. At 00:00 on the first day of the month, it stops completely. The team has 60 CronJobs. Nobody has changed anything for weeks.

- **Hint 1**: Look at the `schedule` of all jobs.
- **Hint 2**: What else runs only on the first day of the month?

### E. Practical Challenge

Give the capacity planner a new wish: the largest building of a region may fail, and the rest must still carry the demand.

1. For the north, which building is the largest?
2. How many copies are possible without it? Is this enough for 900 requests per second?
3. Write down in plain words what the program would have to check. You do not have to write the code.

### F. Competency Checklist

- [ ] I can describe the way of a request from the browser to the database.
- [ ] I can explain why a canary finds only some bugs.
- [ ] I have seen a sinkhole, and I know the cure.
- [ ] I can explain why requests per second are a bad unit for capacity.
- [ ] I know what to do first in a cascade, and why restarts alone do not help.
- [ ] I can say how many members an agreement service needs.
- [ ] I can name the three layers that protect data.
- [ ] I have brought back lost data, at least in a lab.
- [ ] I can write a capacity wish that contains its reason.

### Multiple-Choice Assessment

#### Question 1
A group has six members. How many may fail, so that it can still decide?
- A) One
- B) Two
- C) Three
- D) Four

#### Question 2
A nightly job copies the database to a second server, which always has the same content one second later. A bug deletes a table. What helps?
- A) The second server
- B) A larger second server
- C) A backup from before the bug
- D) A faster network

#### Question 3
A backend refuses 90% of all requests, and is still at 100% CPU. What helps most?
- A) Longer queues
- B) Clients that send less when they hear "no"
- C) More retries
- D) A longer timeout

#### Question 4
Which sentence about canary releases is true?
- A) They prove that a version has no bugs.
- B) They replace tests.
- C) They limit how many users are hit by a bug.
- D) They are useful only for large companies.

#### Question 5
A pipeline runs every hour and needs 50 minutes. Users want fresher data. What is the best plan?
- A) Start it every 30 minutes
- B) Start it every hour with twice as many workers, without looking further
- C) Change to continuous processing
- D) Stop each run after 30 minutes

---

## Answer Key

### Section A
1. Essential complexity belongs to the problem: tax rules. Accidental complexity is made by us: three programs that calculate the same tax in three ways.
2. Commented code confuses readers and becomes wrong with time. Git keeps the old version anyway.
3. The result depends only on listed things with exact versions. In an emergency, you can build the old version plus one repair, and nothing else changes.
4. Send the work to another place, give a cheaper answer, refuse.
5. Only a few copies are healthy, and each new one is flooded at once. Repair the trigger, let only about 1% of the traffic in, wait until most copies are healthy, and then raise it slowly.
6. If the network is only slow, each believes that the other is dead. Then you have two leaders, or both switch each other off. A time limit cannot tell dead from slow.
7. The name of the job contains the planned time and was decided before the start. The new leader looks if a job with this name exists.
8. A fault in one kind of storage can hit all copies on it, together with the original.
9. For example: canary, probes, configuration tests, stress tests.
10. It contains the reason. So a program can choose the place, and calculate again when something changes.

### Section B
1. Both show 100 and 100. Everybody knows everybody, so there is no difference.
2. Yes. The south needs 4 + 1 = 5 copies, and there are 3 + 2 = 5 places.
3. None: `customers brought back: 0`. The backup was made *after* the damage and has the same hole. That is why you must keep older backups, too.

### Section C
1. Yes. Three of five are healthy, and three is the majority.
2. None. With one more failure, only two are left, and nothing can be decided.
3. "Please wait." During the update, `node-d` would be missing, and the service would stop. First repair `node-c` or `node-e`.

### Section D
Most of the 60 jobs begin at `0 0 * * *`, so they hit the database in the same second. On the first day of the month, the monthly jobs come on top.

*Now*: stop the least important jobs, so that the important ones finish.
*Then*: spread the start times over the night, for example 01:13, 01:47, 02:22. Limit how many run against the database at once.
*For the future*: draw all rhythms in one graph, and add an alert for jobs that take longer each week.

"Nobody has changed anything" can be true. The *data* has grown.

### Section E
1. `north-2`, with 12 places.
2. Only the 6 in `north-1`. They carry 600 requests per second. This is not enough.
3. For each region: take away the largest building, add the places of the others, and compare with the number of copies that the demand needs. If it is too small, report which building needs more places, and how many. There is one more step: the copies in the remaining buildings must be *running* before the failure, or start fast enough.

### Multiple-Choice Answers

**Question 1: B**
- **Why B is right**: the majority of six is four. So two may be missing.
- **Why A is wrong**: with five members left, there is still a majority.
- **Why C is wrong**: three of six is only half. The other half could decide something else.
- **Why D is wrong**: two members could never form a majority.

**Question 2: C**
- **Why C is right**: only an older state still contains the table.
- **Why A is wrong**: the second server deletes the table a second later.
- **Why B and D are wrong**: size and speed do not matter. The mistake is copied faithfully.

**Question 3: B**
- **Why B is right**: refusing costs power as well. Only fewer arriving requests help.
- **Why A is wrong**: longer queues only make everybody wait longer.
- **Why C is wrong**: retries bring even more requests.
- **Why D is wrong**: a longer timeout keeps more requests open.

**Question 4: C**
- **Why C is right**: if only 1% of the users get the new version, only they see the bug.
- **Why A is wrong**: it finds only problems that show up in this small group and in this short time.
- **Why B is wrong**: the users of the canary are real. Cheap tests should find most bugs before.
- **Why D is wrong**: with three copies, you can update one first and watch it.

**Question 5: C**
- **Why C is right**: the work never really ends, so a periodic job is the wrong shape.
- **Why A is wrong**: the runs would overlap and slow each other down.
- **Why B is wrong**: perhaps one large piece or the database is the limit. Then it does not help, and the growth will catch you again soon.
- **Why D is wrong**: no run would ever finish.

---

## Where to go next

- Lesson 0037 is about the security of networks, applications and data.
- Lesson 0040 is about the people behind such systems: teams, training, launches and working together.
- If something here was too fast, read Lesson 0032 again. Sections 3.6 and 3.7 build on it.

## Further reading

- *Site Reliability Engineering* (edited by Betsy Beyer, Chris Jones, Jennifer Petoff and Niall Richard Murphy, O'Reilly). Google offers it free to read online.
  - Chapter 2: the production environment. Chapter 8: release engineering. Chapter 9: simplicity.
  - Chapters 17 and 18: testing, and software engineering in SRE.
  - Chapters 19 to 22: load balancing, overload and cascading failures.
  - Chapters 23 to 26: consensus, cron, pipelines and data integrity.
