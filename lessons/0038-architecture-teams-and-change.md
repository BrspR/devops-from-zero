# Lesson 0038: Architecture, Teams and Change

> The earlier lessons asked: "How do we run this program well?" This lesson asks: "How do we cut a system and a company into parts, so that both can still change in five years?"

## Before you start

**After this lesson you will be able to:**

- Explain what a monolith and microservices are, and what each of them costs.
- Find a good place for a cut, and recognise a bad one.
- Say why the shape of a company appears again in its software.
- Describe what a platform team does, and what it should not do.
- Move one part out of a large program step by step, with a way back.
- Notice when two services know too much about each other.

**Read these lessons first:**

- Lesson 0013: pipelines and releases.
- Lesson 0032: what can go wrong between two services.
- Lesson 0033: old and new versions side by side, and API versions.

Lesson 0031 (messages and streams) helps with section 3.10.

**A plan for several sittings**

| Sitting | Read | Then do |
| :--- | :--- | :--- |
| First | Sections 1 and 2, then 3.1 to 3.3 | 6.1: measure the price of a network call |
| Second | 3.4 to 3.6 | Questions 1 to 3 in Exercise A |
| Third | 3.7, 3.8 and 3.11, then Sections 4 and 5 | 6.2 to 6.5: move one part out |
| Fourth | 3.9 and 3.10, then Sections 7 to 11 | 6.6, and the other exercises |

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| Architecture | The decisions about a system that are hard to change later |
| Monolith | One program that contains all functions |
| Microservice | A small program with one job, which others call over the network |
| Module | A part of a program with a clear border |
| Interface | What a part shows to the outside. Everything else is its private matter |
| Coupling | How strongly two parts depend on each other |
| Conway's law | A system gets the shape of the communication in the company that builds it |
| Platform team | A team that builds tools for the other teams |
| Decision loop | See, decide, act, check, and begin again |
| Event | A message that says: "This has happened" |
| Identifier (ID) | A name or number that stands for exactly one thing |
| Strangler pattern | Replace an old system piece by piece, while it runs |

---

## 1. What Is It?

### The problem in daily life

A family opens a small restaurant. One kitchen, three people. They talk across the table, and everything works.

Ten years later, sixty people work in the *same* kitchen. Everybody needs the same stove. If the baker changes the oven, the fish is burnt. Nobody dares to move a table.

So they build separate kitchens: one for bread, one for fish, one for desserts. Now each group can work in peace. But there are new problems. Who carries the plates from one kitchen to the other? What if the bread kitchen is closed today? And where does the customer complain?

Software goes through the same stages. **Architecture** is the art of choosing the walls: how many, where, and with which doors.

### The central idea

There is no architecture that is right for everybody and for ever. Each one makes some changes easy and other changes hard. So the useful question is:

> **Which changes will we need most often? And which people must make them?**

```text
                 which people work together?
                            │
                            ▼
   needs of the ──►  how do we cut the system?  ──►  which changes are easy
   business                 ▲                        in the next years?
                            │
                 what must run, grow or fail alone?
```

**In words**: three things decide about the cut: the needs of the business, the people, and the technical needs. The result decides what is easy to change later.

---

## 2. Why Do We Use It?

### Why do people cut a program into parts?

- **It does not fit into one head.** Nobody understands a very large program completely. Large programs also have more mistakes *per page* than small ones, and not only more in total. With good walls, you need to know only the outside of the other parts.
- **Teams have different speeds.** One team wants to release ten times a day. Another needs an approval each time, because it handles money. In one common program, the slowest rule holds for everybody.
- **Parts have different needs.** One needs much memory, another a special chip, and a third came from another company and is written in another language.
- **One part can fail alone.** If the reviews of products are down, people should still be able to buy.

### Why does it matter so early?

The first decisions about a system have the largest effect. They are also the hardest to undo. And you make them on the day when you know the *least*. This is uncomfortable, and nobody can avoid it. Two things help:

1. **Bring something small into production early.** Production is the only place where you learn how a system really behaves.
2. **Prefer decisions that you can change.** Much of this lesson is about how to keep doors open.

### When do you not need this?

A team of four with one program does not need a plan for forty services. It needs a tidy program, tests, and a good release process. Come back to this lesson when people begin to wait for each other.

And some software should *not* change quickly. For a pacemaker or an aircraft, each release needs long and expensive checks. Speed pays where the market moves, and where a mistake can be repaired tomorrow.

---

## 3. How Does It Work?

### 3.1 Three ways to have parts

| Way | How the parts talk | In one sentence |
| :--- | :--- | :--- |
| **Modules** in one program | A normal function call | One building with rooms |
| **Libraries** with versions | A function call, but you choose which version you use | You buy a finished machine and decide when to replace it |
| **Services** | Over the network | Separate buildings with a road between them |

A program that contains everything is a **monolith**. This is not an insult. A monolith can be tidy inside, with clear rooms and doors. Many successful companies run one.

A **library** with a version number gives a team some freedom. The author can change the inside every day. The users see a change only when they take the new version. Usually each library also gets its own repository. (One large repository for everything is possible, too. Lesson 0036 tells how Google does it.)

With **microservices**, each part is a small program of its own. A team can own it alone, release it alone, and give it more copies alone. There are related words. **SOA** (service-oriented architecture) is an older name for larger services. In an **event-driven** system, the services do not call each other. They send messages and do not wait.

For large companies, the strongest reason for services is not the speed of the program. It is the freedom of the teams. In other words: **microservices are a technical answer to a problem of organisation.** With each new person, the number of possible conversations grows much faster than the number of people. The same is true for the connections inside a program. Walls limit both.

If you do not have this problem, you only pay the price. That is the next section.

### 3.2 What a cut costs

**The inside becomes easier to change, the outside becomes harder.** Look at one small task: give a function a better name.

| Where is the function? | What you must do |
| :--- | :--- |
| In one program | Rename it everywhere in one commit. Ten minutes |
| In a library | Publish a new main version. Each user changes when they have time |
| In a service | Offer the old and the new name together. Tell everybody. Watch the logs for months, until nobody uses the old one. Then remove it |

**A change for everybody becomes work.** There is a security hole in a library that all parts use. In one program, this is one commit. With fifty services, it is fifty releases, and some of these services have not been touched for three years.

**The parts meet late.** In one program, all code is tested together every day. If it is split, two parts meet only when somebody updates a version. For independent parts, this is good. For parts that need each other every day, it is bad.

**Libraries can fight.** Your program needs library A and library B. Both need library D, but in different versions. This is called a **diamond**, because of its shape in a drawing. Another trouble is a long chain. A repair at the far end must climb up step by step, and each step needs a new release.

**The network is slow, and it breaks.** A call inside a program needs far less than a thousandth of a millisecond. Over the network, it takes thousands of times longer. The data must be packed, encrypted, sent and unpacked. And all dangers of Lesson 0032 come with it: timeouts, retries, chain reactions.

👉 **Now try 6.1.** You will measure this price.

**Searching for errors is harder.** One click travels through eight services, with logs in eight places. Each team first believes that the mistake is somewhere else. You need common logs and tracing (Lesson 0014).

**More tools.** An orchestrator such as Kubernetes, a message system, tracing, perhaps a service mesh. Somebody must operate all of them.

**The order of releases.** Service A needs a new function of service B. So B must go first. With many services, this becomes a net that nobody understands. A better rule: **every order must work.** Put the new call behind a feature flag that is off. Release both services, in any order. Then switch it on.

**Orphans.** Services are wonderful while a company grows. But companies also shrink. Then there are twice as many services as developers, and some have no owner any more.

### 3.3 Where is a good place for a cut?

A cut in the wrong place is worse than no cut. Then one small wish of a customer needs changes in seven services.

**Look at the history of your code.** It shows better than any drawing where the walls are:

- Files that *change together* belong together.
- Files that nearly always one team changes can become the property of this team.
- A part that you could sell or give away alone has a natural border.
- A part that you have *measured* as the slow one may need its own machines.

You see these signs only after some time. That is why an early cut is so often wrong. The usual advice is: **begin with one tidy program. Cut when the pain is real, and when the borders are visible.**

**Do not cut only by technology.** A classic drawing has layers: screens on top, rules in the middle, database below.

```text
     cut by technology                        cut by business function

  ┌──────────────────────┐            ┌─────────┐ ┌─────────┐ ┌─────────┐
  │       screens        │            │ search  │ │ basket  │ │ payment │
  ├──────────────────────┤            │ screen  │ │ screen  │ │ screen  │
  │        rules         │            │ rules   │ │ rules   │ │ rules   │
  ├──────────────────────┤            │ data    │ │ data    │ │ data    │
  │         data         │            └─────────┘ └─────────┘ └─────────┘
  └──────────────────────┘
```

**In words**: on the left, each layer can be exchanged. But how often do you exchange a database? A wish such as "customers can save a basket" goes through *all* layers. On the right, each part owns everything from the screen to its data. The same wish touches only one part.

A warning sign is a change that always needs five new files with the same word: `Coupon`, `CouponController`, `CouponMapper`, `CouponForm`, `CouponRow`. The layers then only repeat each other. Good layers have their own ideas: the database thinks in tables and rows, and the screen thinks in forms and buttons.

**Think of three different cuts before you choose one.** Example: a part calculates how a parcel travels.

- *Cut by steps:* number of parcels → price → day of arrival. Each step needs the one before. If one fails, everything fails.
- *Cut by partner:* one part for each delivery company. The caller asks all of them at the same time, with a timeout. If one fails, the others still answer.

The second cut contains failures much better. In both cases, keep the old interface in front, so that the callers notice nothing.

👉 6.6 shows how to read this history from your own code. The plan does it in the fourth sitting, but you can try it now.

### 3.4 Conway's law: your company appears in your software

In 1968, Melvin Conway described something that people still see every day. If two parts of a system must work together, the people who build them must talk. If these people never talk, there will be no good connection. So:

> **A system becomes a copy of the way in which the people talk to each other.**

This is **Conway's law**. Four teams that build one compiler will probably build a compiler with four stages. It is not about the official drawing of the company. It is about who *really* talks to whom. Two friends in different departments also leave a trace.

You can use this law in two directions:

- **To understand.** Two services have a strange, complicated connection? Ask how their teams get along.
- **To design.** Do you want three independent parts? Then build three teams that can work independently. The moment when you divide people into teams is already the first draft of the architecture, even if nobody calls it so.

### 3.5 Teams that can finish their work alone

You may have heard that a team should be so small that two pizzas are enough for it. Most people think that this is about the *number* of people. The more important half is this: **the team can bring its work to production without waiting for others.**

(The number matters, too. In a team of four, there are six pairs of people who must keep each other informed. In a team of ten, there are forty-five.)

Each thing that you need from another team is a waiting line. You need a database expert for one hour. The expert has other work, so you wait a week. You need the approval of a committee that meets every second Tuesday. Each line alone seems small. A hundred thin threads hold even a giant.

What does a team need, so that it can finish alone?

- **Several skills in the same team.** Not five specialists who can each do only one thing.
- **Tools that they use themselves.** A new database, a new firewall rule: a request to an API, and not a letter to a department.
- **Interfaces that stay compatible** (Lesson 0033, section 3.16). If two services must be released in the same minute, they are really one service. That is a warning sign. The provider can nearly always avoid it: add the new form, keep the old one for some weeks, then remove it.
- **Their own data.** If ten services use one database, one careless change of a table breaks nine others. So many companies give each service its own database. This costs more machines. It buys freedom.

Can several teams share one database safely? Yes, if both sides give something. The teams write their changes in a form that a program can read and check (Lesson 0033, section 3.15). Then no expert must look at each change.

This also makes the work of the database experts clearer. They care for a fast and healthy *database system*. What the tables mean is the business of the team that uses them.

### 3.6 The platform team

If every team builds its own monitoring, its own pipeline and its own message system, the company pays ten times. So a **platform team** builds these things once. Typical parts are: machines and scaling, storage, logs, metrics, messages, network and names, and the management of users and rights.

The most important change is in the head: **the developers are customers.** Four rules follow from this:

1. **Offer the tool, and do not do the work.** The monitoring team does not write the alerts of the payment team. It offers a place where the payment team can put its own alerts. Otherwise, each new alert is a letter in a queue. It is like a good interface in a program: the inside can change, while the promise to the outside stays the same.
2. **Get out of the daily way.** If a person of the platform team must help with each release, the platform is not finished. If your technology makes self-service impossible, this is a good reason to change the technology.
3. **Each team answers for its own part.** The platform team is measured by the availability of the *platform*. The team of an application is responsible for the application.
4. **People should want to use it.** If they use it only because they must, it is not good enough.

**A team called "DevOps team" is often a misunderstanding.** DevOps wants to bring development and operations closer together. A third team in the middle makes two borders where there was one. Often, such a team is really a platform team, and then it should have this name. Or its task is to teach others. That is useful as well, but then it should teach, and not build.

**The tools of the developers are production.** The code store, the pipeline and the test environment are the factory in which software is made. If they are down, a hundred people cannot work. So give them monitoring, backups and an owner. In many companies, there is one common test environment. It is half broken, and everybody waits for it. It is better if each team can create a fresh one by itself, and delete it afterwards.

### 3.7 How fast can a company learn?

Every change goes around in a circle:

```mermaid
flowchart LR
    A["SEE: something is needed"] --> B["DECIDE: is it worth it?"]
    B --> C["ACT: build and release"]
    C --> D["CHECK: did it help?"]
    D --> A
```

**In words**: somebody notices a need. Somebody decides. Somebody builds. Somebody looks at whether it helped. Then it begins again. This is a **decision loop**. There are official names for it, such as PDCA (plan, do, check, act) or OODA (observe, orient, decide, act).

The time for *one complete circle* is the real speed of a company. The clock starts when somebody notices the need, and not when the task lands on the developer's table. Automation has made "act" and "check" much faster. In many companies, most of the time is now lost in "decide".

**Do not turn faster than you can see.** If the direction changes before the result of the last step is known, the company swings from one side to the other. Nothing gets finished. This is called **thrashing**. Pilots know the same effect: the plane reacts late, the pilot pulls too much, then pushes too much, and the plane jumps like a dolphin. The remedy is a steady rhythm. If building is faster than checking, use the free time to make the *checking* faster.

**Busy people are not the goal.** It looks good if everybody has work for 100% of the day. But then every new task must wait, because nobody is free. You know this from Lesson 0032: at 100% load, the queue grows without end. So do not watch how busy the *people* are. Watch how long the *work* needs from the wish to the customer.

**Very efficient tools are hard to turn.** A small boat can land on every beach. A container ship carries much more, but needs a deep harbour. A perfect pipeline, tied to one cloud and five special tools, is such a ship. It is worth it for many companies. Ask around before you build it: is there a plan to leave this cloud next year?

**What kind of architect helps?** One kind draws the perfect final picture from far away, and forbids everything else. Another kind sits with the teams, knows how much memory the program needs, and asks: "Which part will be too weak first, when we grow? And how do we replace it then?" A system from good-enough parts, together with this knowledge, is better than a perfect plan that is never finished.

And remember that people, habits, tools and design hang together. Small services with a slow release process bring only pain. Change a little of each, in small steps, and not one of them alone.

### 3.8 Architecture that can change

Without care, every system slowly becomes a **big ball of mud**: everything is connected with everything. Order needs work, again and again.

One vicious circle drives this. A few central pieces are used by hundreds of others, for example the part of the code that describes a `Customer`. Because so much depends on them, nobody dares to change or split them. So people only add things: one more field, one more special case. The piece becomes bigger and more general, and still more code depends on it.

Good things are rarely invented in one step. A fork, a paper clip, a program: each new version repairs something that *annoyed* people in the last one. So do not try to design the final form. Design so that the next small step is always possible. This is called **evolutionary architecture**: small, guided changes, in several directions.

**Some styles, and what each one is good at:**

| Style | Good at | Weak point |
| :--- | :--- | :--- |
| One tidy program with modules | Simple, fast, easy to test | One release for all. Walls need discipline |
| Parts that own everything from screen to data | Changes in the business | The screens must be joined somewhere |
| Microservices | Freedom for many teams, scaling of single parts | Need a strong platform. Hard to debug |
| Small core with plug-ins | New functions from different teams | All live in the same process and the same language |
| Events and messages | New listeners without changing the sender. No waiting | The meaning of old messages can slowly change |

No style is good in every direction. Choose the direction that matters most to *you*, in the next few years. And do not copy a giant company. It solves problems that you do not have.

**Keep options open.** Imagine two houses. One is a finished work of art with round walls. The other is an ugly house with many flat walls. To which one can you add a room? A border between two modules is like a flat wall: later, you can put a door there. Six things are possible at such a border:

| Operation | Example |
| :--- | :--- |
| **Split** | One part becomes three. The old interface stays in front |
| **Replace** | Your own search is exchanged for a bought one |
| **Add** | A new part for gift cards |
| **Remove** | The part for fax orders disappears |
| **Lift up** | Every service has its own small test-group function. You build one for all |
| **Bring over** | You use a part from another system, or start your own copy of it |

Two warnings. When you replace or bring over a part, test with *your* calls. The interface may look the same and behave a little differently. And each part that you bring over is a new dependency on the plans of another team.

**Let services die.** Nature tries many variants, and most of them disappear. In a company, you can try two small services for the same purpose, and look at which one works better. This is only useful if you then really *remove* the weaker one. There are four options:

1. Keep both, and pay for both for ever.
2. Take the money from the good one, to save the weak one. This is very common, and rarely clever.
3. Give the weak one another task that fits better.
4. Delete it, and give its people better work.

Deleting code feels like a defeat. It is not. Each deleted service is one less to repair, to update and to understand.

Two small services instead of one large one also do not remove the difficulty. They divide it. Now the caller must decide whom to ask. But each part is small enough to understand.

### 3.9 Loose groups: nobody is special

In Kubernetes, you have seen that Pods come and go. This works only if the program allows it. The rules for such a **loose cluster**:

- **No copy is special.** If a task may run only once, the copies choose a leader among themselves. If the leader dies, they choose another one (Lesson 0030).
- **There is no order for starting.** If B is not there yet, A waits and tries again. It does not crash for ever, and nobody needs a list "first B, then A".
- **You know only the name of the other *service*,** and never a single copy of it.
- **You do not have a fixed list of your own brothers.** They find each other while they run, because the list changes all the time.

This is a good test for your own service: delete any Pod. If somebody must do something by hand afterwards, the group is not loose.

### 3.10 How services talk about things

Two services can be cut apart perfectly, and still be tied together by their *data*. This is the most hidden kind of coupling.

**Which language do they speak?**

| | HTTP with JSON | gRPC with Protocol Buffers |
| :--- | :--- | :--- |
| Readable for people | Yes, `curl` is enough | No, you need special tools |
| Browsers | Work directly | Need a translator |
| Description of the format | Optional (OpenAPI) | Always, and code is generated from it |
| Size and speed | Good enough for most | Smaller and faster |

**gRPC** is a way for programs to call each other. **Protocol Buffers** is its compact data format (Lesson 0028). If you are not sure, take HTTP with JSON. The other one pays when there are very many calls between your own services.

**The word "event" has four meanings.** Ask which one your colleague means:

1. **A note**: "Order 17 was paid." Who wants more details must ask.
2. **A note with all data**, so that the listener does not need to ask, and can keep its own copy.
3. **Event sourcing**: the list of all changes *is* the truth. The current state is calculated from it (Lesson 0031).
4. **Reading and writing are separate** (CQRS). They use different structures. This is another idea, but people often use it together with events.

**Messages can become very old.** Who writes a message today talks to a program that nobody has written yet. Who reads one gets a call from the past. So use open formats such as JSON. Do not store objects that only one version of one program can open. Treat a message as *data* with fields, and ignore the fields that you do not know.

**Say where a thing comes from.** Look at this message:

```json
{"item": "0292934"}
```

Is this the item, or a number of the item? And who can tell you more about it? The receiver must already *know* which service to ask. This knowledge is hidden. If the company later buys another shop with its own numbers, everything breaks. Compare:

```json
{"itemUrl": "https://catalog.example.com/items/0292934"}
```

**In words**: this text is still a clear identifier. You can store it and pass it on. But now it also says where to ask. If a second catalog appears, nothing in the receiver must change. Even a simple file on a web server can answer. For tests, you can point to a test server.

Three notes about this:

- **"Two" is a strange number.** If there are two sources, there will be three. So build for *one* or for *many*.
- If you only pass an identifier on, do not touch it. Do not turn the text `0292934` into a number. The zero at the beginning would be lost.
- ⚠️ Never open an address that a stranger has sent to you. It could point into your own network (Lesson 0037). Accept only known hosts, or addresses that you have signed yourself.

Hidden knowledge also exists *inside* a program: one global database connection, one global setting. It is comfortable, until you need two of them.

**A service gives out its own identifiers.** You build a service for product lists. The simple idea is "each user has one list", with the user number as the key. Then somebody needs two lists. Or a partner company wants to use the service, and its users are not in your system. It is better if the service says: "Here is your new list. Its ID is `L-8841`." Who owns which list is known by the caller. Whether somebody *may* open it is checked by a separate part in front.

**There is no single truth about "the customer".** Sales says: a customer is somebody who might buy. Support says: somebody with a contract. Accounting says: somebody who owes us money. All of them are right. Large projects have tried to build *one* central customer system for everybody. It became slow, and what did not fit into it landed in secret spreadsheets. It is more practical to let each area own its part. They agree only on a common form for exchanging data.

Choose this common form with care. A shared idea lets two systems say more to each other, but it also ties them together: from now on, neither can change it alone.

**Do not let your helpers leak out.** A shop sells hundreds of thousands of songs. The team invents "price groups", so that one change gives a new price to a whole group. This is clever *inside* the product system. But then they send the price groups to twenty other systems. Now twenty teams must learn a new idea that they never needed. They only want the price. So calculate the final price inside, and send that.

**Models are choices.** Every data model shows some sides of the world, and hides others. A table with the column `author` cannot say "some experts disagree". A table with the current address cannot say where the person lived last year. So ask early: do we store only the new state, or also the *change*? Disks are cheap today. A history that you did not store cannot be bought later.

### 3.11 Replacing something old

One day, the large old program must go. The brave plan is to build everything new, and to switch on one morning. This is very dangerous. The old system continues to change while you build. So you aim at a moving target. And a completely new system is a completely unknown system. Nobody knows its limits. Lesson 0033, section 3.17, tells the story of such a morning.

The calm way is the **strangler pattern**. Its name comes from a fig plant that grows around a tree, and slowly takes its place:

```mermaid
flowchart LR
    U["Customers"] --> D["Door: decides by path"]
    D -->|"everything else"| O["Old program"]
    D -->|"/reviews"| N["New service"]
```

**In words**: you put a door in front of the old program. At first, the door sends everything to the old one. Then you build *one* small part new, and the door sends only this path to it. If it does not work, you turn the sign at the door back. Then comes the next part. You can stop after any step, and the shop has been open all the time.

👉 **Now try 6.2 to 6.5.** You will do exactly this.

> #### 🔎 Going deeper (optional, skip on first read)
>
> - **The data is the hard part of a cut.** Moving a path at the door is easy. But the old program and the new service may both need the same table. Often the new service first *reads* through the old one, then gets its own copy, and at the end becomes the owner. Lesson 0033, sections 3.4 and 3.15, shows the steps.
> - **A join becomes a call.** In one database, "orders with customer names" is one query. After the cut, it is two services. If this happens often, the cut may be in the wrong place, or one side should keep a small copy of the names.
> - **Transactions across services** are difficult (Lesson 0030). One usual way is a chain of small steps, where each step has an "undo".
> - **One door or many?** A single door for all teams can become a new place where everybody waits. With the Gateway API (Lesson 0010), each team can own its own routes behind a common entrance.
> - **How small is small?** Some people say: a service should fit into one head. That is a better measure than the number of lines.

---

## 4. Decision Tree

```text
"Should we cut this program into services?"
│
├── Do teams wait for each other, again and again?
│     └── No ──► Do not cut. Tidy the inside: modules with clear doors
│
├── Yes. Do you know where the border is? (history of the code, one owner)
│     └── No ──► First build the border inside the program. Wait and watch
│
├── Yes. Can this team release, watch and repair a service alone?
│     └── No ──► First build pipeline, monitoring and on-call
│
└── Yes ──► Move ONE part out, with a door in front and a way back
              │
              ├── It helps ───────► the next part, or stop here
              └── It does not ────► go back, and learn why


"Two services must always be released together."
└── They are one service. Join them, or make the interface compatible


"We need this from another team every week."
└── Can it become self-service? ─► a task for the platform team
```

---

## 5. Tradeoffs

| Choice | You win | You pay |
| :--- | :--- | :--- |
| Monolith | Simple to run, to test and to search for errors | One release for all, and everybody shares the same problems |
| Microservices | Teams are free, parts scale and fail alone | Network, many tools, long goodbyes for old interfaces |
| One database for all | Easy queries over everything | One change can break everybody |
| A database for each service | Freedom | More machines, no simple joins |
| Platform team | Built once, good quality | Can become a new waiting line |
| Everything new at once | No old burden, in theory | Very high risk, late learning |
| Piece by piece | Small risk, always a way back | For some time, you run old and new |
| Special tools, very efficient | Fast today | Hard to turn tomorrow |

---

## 6. Hands-on

You need Docker with Compose, and `curl`. On Windows, use the WSL terminal.

### 6.1 The price of a network call

1. Create a folder:
   ```bash
   mkdir -p ~/split-lab/door
   ```
2. Go there:
   ```bash
   cd ~/split-lab
   ```
3. Create a small program that measures:
   ```bash
   nano measure.py
   ```
   ```python
   import threading, time, urllib.request
   from http.server import BaseHTTPRequestHandler, HTTPServer

   def price(product):
       return "250"

   class Service(BaseHTTPRequestHandler):
       def do_GET(self):
           self.send_response(200)
           self.end_headers()
           self.wfile.write(price("lamp").encode())

       def log_message(self, *args):
           pass

   server = HTTPServer(("127.0.0.1", 9100), Service)
   threading.Thread(target=server.serve_forever, daemon=True).start()

   start = time.perf_counter()
   for i in range(1000):
       price("lamp")
   inside = time.perf_counter() - start

   start = time.perf_counter()
   for i in range(1000):
       urllib.request.urlopen("http://127.0.0.1:9100/price").read()
   network = time.perf_counter() - start

   print(f"1000 calls inside the program: {inside * 1000:.2f} ms")
   print(f"1000 calls over HTTP:          {network * 1000:.2f} ms")
   ```
   The program asks for a price 1,000 times: first with a normal function call, then with an HTTP request to itself.
4. Start it in a container:
   ```bash
   docker run --rm -v ./measure.py:/measure.py:ro python:3.13-alpine python /measure.py
   ```
   Your numbers will be different. On one laptop, they were:
   ```text
   1000 calls inside the program: 0.04 ms
   1000 calls over HTTP:          171.07 ms
   ```

**What you should see:** the HTTP calls take thousands of times longer. And this is the *best* case: no real network, no encryption, no other load. A page that makes three calls will not notice it. A page that makes 500 calls will.

If Docker says that the path is not absolute, write the full path in front of `measure.py`, for example `/home/you/split-lab/measure.py`.

### 6.2 The old program with a door in front

1. Create a program that can play each role. Its answers come from the configuration:
   ```bash
   nano shop.py
   ```
   ```python
   import json, os
   from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

   NAME = os.environ["NAME"]
   ANSWERS = json.loads(os.environ["ANSWERS"])

   class App(BaseHTTPRequestHandler):
       def do_GET(self):
           text = ANSWERS.get(self.path)
           self.send_response(200 if text else 404)
           self.end_headers()
           self.wfile.write(f"{text or 'unknown path'} (from {NAME})\n".encode())

       def log_message(self, *args):
           pass

   ThreadingHTTPServer(("", 8080), App).serve_forever()
   ```
2. Create the rules for the door:
   ```bash
   nano door/default.conf
   ```
   ```nginx
   server {
       listen 80;

       location / {
           proxy_pass http://old-shop:8080;
       }
   }
   ```
3. Create the Compose file:
   ```bash
   nano compose.yaml
   ```
   ```yaml
   services:
     old-shop:
       image: python:3.13-alpine
       command: ["python", "-u", "/app/shop.py"]
       init: true
       volumes:
         - ./shop.py:/app/shop.py:ro
       environment:
         NAME: old-shop
         ANSWERS: '{"/products": "lamp, chair", "/reviews": "5 stars"}'

     reviews:
       image: python:3.13-alpine
       command: ["python", "-u", "/app/shop.py"]
       init: true
       volumes:
         - ./shop.py:/app/shop.py:ro
       environment:
         NAME: new-reviews
         ANSWERS: '{"/reviews": "4.8 stars from 312 people"}'

     door:
       image: nginx:alpine
       depends_on:
         - old-shop
         - reviews
       ports:
         - "127.0.0.1:8088:80"
       volumes:
         - ./door:/etc/nginx/conf.d:ro
   ```
4. Start everything:
   ```bash
   docker compose up -d
   ```
5. Ask for the products:
   ```bash
   curl http://localhost:8088/products
   ```
   ```text
   lamp, chair (from old-shop)
   ```
6. Ask for the reviews:
   ```bash
   curl http://localhost:8088/reviews
   ```
   ```text
   5 stars (from old-shop)
   ```

**What you should see:** both answers come from the old program. The new service already runs, but no customer uses it. This is a safe moment to test it.

If you see `502 Bad Gateway` in the first second, the old program is still starting. Try again.

### 6.3 Move one path

1. Open the rules of the door:
   ```bash
   nano door/default.conf
   ```
   Add three lines *above* `location /`:
   ```nginx
   server {
       listen 80;

       location /reviews {
           proxy_pass http://reviews:8080;
       }

       location / {
           proxy_pass http://old-shop:8080;
       }
   }
   ```
2. Check the file before you use it:
   ```bash
   docker compose exec door nginx -t
   ```
   Near the end, you should see `test is successful`. If not, look for a missing `;` or `}`.
3. Let the door read the new rules. It does not stop for this:
   ```bash
   docker compose exec door nginx -s reload
   ```
4. Ask again:
   ```bash
   curl http://localhost:8088/reviews
   ```
   ```text
   4.8 stars from 312 people (from new-reviews)
   ```
5. And the products:
   ```bash
   curl http://localhost:8088/products
   ```
   ```text
   lamp, chair (from old-shop)
   ```

**What you should see:** one part is new, the rest is old. The address for the customer has not changed.

### 6.4 The new part fails

1. Stop the new service:
   ```bash
   docker compose stop reviews
   ```
2. Ask for the reviews. Wait some seconds:
   ```bash
   curl http://localhost:8088/reviews
   ```
   You get an error page from nginx, usually `502 Bad Gateway`.
3. Ask for the products:
   ```bash
   curl http://localhost:8088/products
   ```
   ```text
   lamp, chair (from old-shop)
   ```

**What you should see:** the reviews are gone, but people can still see the products. This is what a cut can buy. In a real shop, the page should handle this error, and show the product without reviews (Lesson 0032: fallback).

### 6.5 The way back

1. Open the rules again, and delete the three lines for `/reviews`:
   ```bash
   nano door/default.conf
   ```
2. Reload the door:
   ```bash
   docker compose exec door nginx -s reload
   ```
3. Ask for the reviews:
   ```bash
   curl http://localhost:8088/reviews
   ```
   ```text
   5 stars (from old-shop)
   ```

**What you should see:** the old part answers again. The way back took one small change, *because the old part was still there*. So remove old code only after some quiet weeks.

### 6.6 What does the history say?

For this, take any Git repository of your own with some history, for example the one from Lesson 0021.

1. Go into the repository, and list the last commits with their files:
   ```bash
   git log --oneline --name-only -20
   ```
   Which files appear in the same commit again and again? They belong together.
2. Choose one folder, and ask who changes it (`src/` is an example):
   ```bash
   git shortlog -sn HEAD -- src/
   ```
   You see a number of commits for each person.

**What you should see:** if nearly all commits in a folder come from one team, and few of them touch other folders, you have found a possible border. If each commit touches six folders, the border is somewhere else.

### 6.7 Clean up, at the very end

1. Go to the folder of the lab:
   ```bash
   cd ~/split-lab
   ```
2. Stop and remove the containers of this lab:
   ```bash
   docker compose down
   ```
3. ⚠️ The next command deletes the whole folder with your files. Do it only if you do not need them any more:
   ```bash
   rm -r ~/split-lab
   ```

---

## 7. Config Line by Line

### 7.1 The rules of the door

| Line | Meaning | If it is wrong |
| :--- | :--- | :--- |
| `listen 80;` | The door listens on port 80 *inside* its container | The published port leads to nothing |
| `location /reviews { … }` | Rule for all paths that begin with `/reviews` | A typing mistake sends the customers to the old part, without any error |
| `proxy_pass http://reviews:8080;` | Pass the request on. `reviews` is the name of the service in Compose | An unknown name: nginx refuses to load the rules, `host not found in upstream` |
| `location / { … }` | Rule for everything else | Without it, all other paths get a 404 from nginx |

nginx takes the *longest* rule that fits. So `/reviews` wins against `/`, whatever the order in the file is.

⚠️ `location /reviews` also fits `/reviews-archive`. If you do not want this, use two rules: `location = /reviews` (exactly this path) and `location /reviews/` (everything below it).

### 7.2 The Compose file

| Line | Meaning |
| :--- | :--- |
| `command: ["python", "-u", "/app/shop.py"]` | Start our program. `-u` means: write output at once |
| `init: true` | A small helper starts first, and passes the stop signal on. So the container stops quickly |
| `./shop.py:/app/shop.py:ro` | Show our file inside the container, read-only |
| `NAME`, `ANSWERS` | Configuration from outside. The same program plays two roles |
| `depends_on` | Start the two programs before the door. It does not wait until they are *ready* |
| `127.0.0.1:8088:80` | Only your own computer can reach the door, on port 8088 |
| `./door:/etc/nginx/conf.d:ro` | We mount the *folder*, and not the single file. Some editors replace a file when they save it. A single mounted file would then stay old inside the container |

### 7.3 The same door in Kubernetes

Read along. In a cluster, you do not write nginx rules. You describe the paths:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shop
spec:
  parentRefs:
    - name: shop-gateway          # the common entrance
  hostnames: ["shop.example.com"]
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /reviews       # the new part
      backendRefs:
        - name: reviews
          port: 80
    - backendRefs:                # everything else
        - name: old-shop
          port: 80
```

**In words**: requests for `shop.example.com` come through the entrance `shop-gateway`. Paths under `/reviews` go to the Service `reviews`. Everything else goes to `old-shop`. With the field `weight`, you could even send only 5% of the visitors to the new part (Lesson 0010).

---

## 8. What Can You Change?

| Change | Effect | Be careful |
| :--- | :--- | :--- |
| Move another path, for example `/products` | The old program becomes smaller | One path at a time, with some quiet days in between |
| Send a few percent to the new part | You find mistakes with few customers | Old and new must show the same data |
| Give a service its own database | The team is free | Reports that join both need a new way |
| Join two services again | Fewer releases, no network between them | This is not a defeat. It repairs a wrong cut |
| Make a task self-service | A waiting line disappears | Put limits into the tool, so that mistakes stay small |
| Delete an unused service | Less to update and to protect | First look in the logs: does really nobody call it? |

---

## 9. Troubleshooting: Three Stories

### Story 1: "Every small wish needs four teams"

**What happened.** A company with 30 developers has 45 services. Marketing wants a second line for the address. The change needs the services `form`, `customer`, `order` and `print`, and a meeting to find a date.

**Looking for the reason.** The history shows: these four services changed together in most months. Two years ago, the team had cut the program by *technical steps*.

**Repair.** They join `form`, `customer` and `order` into one service with one owner. The interface to `print` stays, and gets the new line as an *optional* field. So `print` can follow later.

**So that it does not come back.** Before each new service, one question: "Which wish of a customer can we fulfil with this service *alone*?"

### Story 2: "The platform that nobody loved"

**What happened.** A platform team builds a new system for releases. After half a year, only two of twelve teams use it. The management wants to force the others.

**Looking for the reason.** Somebody visits the teams. They say: "For each new service we must write a ticket and wait for four days. Our own script takes ten minutes."

**Repair.** The platform team stops building new functions for a month. It makes one thing self-service: a new service, with pipeline and monitoring, from a template in five minutes. Three teams move in the next month, without any order from above.

**So that it does not come back.** The team now measures the waiting time of its customers, and asks them regularly.

### Story 3: "Why does the invoice service know our colours?"

**What happened.** The product team changes how it stores colours. The next night, no invoices are printed.

**Looking for the reason.** The product system sent its *internal* objects to all other systems, because this was easy. The invoice service read the complete object, and stopped at the new colour format. It only needed name and price.

**Repair.** The product team brings the old field back on the same day. Then it defines a small message for the outside: ID, name, price. The invoice service learns to ignore unknown fields.

**So that it does not come back.** Rule: what others receive is a promise. It is designed. It is not a copy of the inside. A contract test (Lesson 0033, section 3.16) checks it before each release.

### If you see X, look at Y

| What you see | Where to look |
| :--- | :--- |
| Two services are always released together | They are one service, or their interface is not compatible |
| Nobody wants to touch one certain file | Too many things depend on it. Build a small, clear interface around it |
| A service without an owner | Give it one, join it, or delete it |
| Everybody waits for one team | Can its work become self-service? |
| Projects start, and never finish | Thrashing. Is the direction changing faster than the results come in? |
| `502` from the door after a restart of a service | nginx remembers old addresses. Reload it |

---

## 10. Key Callouts

### ⚠️ Exam Alert

- A monolith is one program with all functions. It is not automatically bad, and microservices are not automatically good.
- Conway's law speaks about the *real* communication, and not about the official drawing.
- A platform team offers self-service. It does not do the daily work of the other teams.
- An interface between services needs a long goodbye: old and new side by side, measure, then remove.
- Services should depend on the *name* of another service, and never on a single copy.

### 🧠 Retrieval Practice

1. Why is an early cut often in the wrong place?
2. What does a team need, so that it can finish work alone?
3. Why is a full address better than a bare number in a message between services?

### ⚡ Common Mistake

Cutting a program because a famous company did it. That company had thousands of developers who were in each other's way. If you are five people, you get the price without the gain: slow calls, many tools, and errors that nobody can find. First name your problem in one sentence. Then ask whether a cut solves it.

### 📋 Key Concept

**The best cut is the one that lets most changes stay on one side of the wall.** Look at the wishes of the last half year. How many of them needed more than one part? This number says more about your architecture than any drawing.

### 💡 Pro Tip

Write down important decisions in a small file next to the code: the date, the decision, the reasons, and what you knew at that time. Many teams call it an ADR (architecture decision record). In two years, somebody will ask "Why is it like this?" Then the answer is not "Nobody knows".

### 🔬 Hands-On Exercise

Move the second path.

1. In `compose.yaml`, copy the block of `reviews`. Name the copy `products`, set `NAME: new-products`, and give it an answer for `/products`.
2. Start it:
   ```bash
   docker compose up -d
   ```
3. Add a rule for `/products` to `door/default.conf`.
4. Check the rules, and reload the door, as in 6.3.
5. Ask for `/products`. The answer should come from `new-products`.
6. Now stop `old-shop`. Which paths still work? If the rules for both new parts are active, both do. The old tree is not needed any more.

---

## 11. Cheat Sheet

| Topic | Rule |
| :--- | :--- |
| First choice | One tidy program. Cut later, with a reason |
| Good border | Changes together, one owner, could be sold alone |
| Bad border | Each wish of a customer needs several parts |
| Teams | Small, with all skills and tools to finish alone |
| Platform | Developers are customers. Self-service, with limits |
| Releases | Every order must work. New calls behind a flag |
| Speed | Measure the whole circle from need to result |
| Data | Own IDs, full addresses, no internal ideas to the outside |
| Old system | Door in front, one path at a time, keep the way back |
| End of life | Deleting a service is good work |

| Goal | Command |
| :--- | :--- |
| Check the rules of nginx | `docker compose exec door nginx -t` |
| Load the new rules without a stop | `docker compose exec door nginx -s reload` |
| Which files change together? | `git log --oneline --name-only -20` |
| Who changes this folder? | `git shortlog -sn HEAD -- src/` |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Name three good reasons to cut a program into services, and three costs.
2. Three teams share one database. What can go wrong, and what are two ways out?
3. A company creates a "DevOps team" between development and operations. Why can this make things worse?
4. Explain thrashing in your own words.
5. What does the strangler pattern do, and why is it safer than a big switch?

### B. Command Practice (predict before running)

1. In the lab, the rule for `/reviews` is active. What answers to `curl http://localhost:8088/reviews-old`: the old program or the new service? What does the answer say?
2. You write `proxy_pass http://review:8080;` (without the "s") and run `nginx -t`. What happens?

### C. Output Reading

You want to find a border. Somebody shows you this list of commits (shortened by hand):

```text
a1f  add gift cards            basket/  payment/  mail/
b2c  new colour of the button  basket/
c3d  change the tax            basket/  payment/
d4e  new sender of mails       mail/
e5f  gift cards, part 2        basket/  payment/
```

Which two folders belong together? Which one could most easily become its own service?

### D. Troubleshooting Scenario

After a cut, a page that lists 200 products became very slow. For each product, the page now calls the service `price` once. What has happened? Name two repairs.

### E. Practical Challenge

Think of a place where you wait for other people, at work or in a club. Draw the way of one request, from the wish to the result. Write next to each step whether it is *work* or *waiting*. Which waiting could disappear with self-service? Which one is there for a good reason?

### F. Competency Checklist

- [ ] I can explain the costs of a service to somebody who is excited about microservices.
- [ ] I can find signs for a border in the history of the code.
- [ ] I have moved a path from an old to a new service, and back.
- [ ] I can say what a platform team should measure.
- [ ] I can recognise an internal idea that leaks into other systems.
- [ ] I can explain Conway's law with an example from my own life.

### Multiple-Choice Assessment

#### Question 1

A team of five has one program. Releases are easy, and nobody waits. A new colleague suggests twelve microservices. What is the best answer?

- A) Yes, because microservices are more modern.
- B) Not now. We do not have the problem that they solve.
- C) Yes, but with one common database.
- D) Never, because monoliths are always better.

#### Question 2

Two services must always be released in the same minute. What does this mean?

- A) The pipeline is too slow.
- B) You need a release manager.
- C) They are too tightly coupled.
- D) They need more copies.

#### Question 3

What is the best sign that a platform is good?

- A) All teams are forced to use it.
- B) It has the most functions.
- C) Teams choose it, although they could do something else.
- D) The platform team helps with every release.

#### Question 4

A service gets the message `{"customer": "00718"}` and only passes it on to the next service. What should it do with the value?

- A) Turn it into the number 718, to save space.
- B) Leave it exactly as it is.
- C) Look up the customer, and add the address.
- D) Refuse it, because it begins with zeros.

---

## Answer Key

### Section A
1. Reasons, for example: teams release independently; parts need different machines; one part can fail alone. Costs, for example: network calls are slow and can fail; an old interface must live on for a long time; errors are harder to find; more tools.
2. A change of a table for one team breaks the others. Ways out: a database for each service, or changes in a machine-readable form that are checked automatically, with expand and contract.
3. There was one border, and now there are two. The new team can become another waiting line. The two worlds still do not talk directly.
4. The direction changes before the result of the last step is visible. Many things begin, and few are finished.
5. A door in front sends single paths to new services, one after the other. After each step, you learn something and can go back. With a big switch, you find all mistakes on the same morning.

### Section B
1. The new service, because the path begins with `/reviews`. It does not know this path, so it answers `unknown path (from new-reviews)` with the code 404.
2. nginx tries to look up the name `review`, and does not find it. The test fails with `host not found in upstream`. The running door keeps its old rules. This is why you test before the reload.

### Section C
`basket` and `payment` changed together three times out of five. They belong together. `mail` changed alone once, and together with others only once. It is the best candidate for its own service.

### Section D
200 calls over the network, one after the other. Inside the program, this cost nothing. Repairs: a call that returns the prices for a *list* of products; or the page keeps a small copy of the prices that is updated by events. If this happens in many places, the cut may be wrong.

### Section E
There is no single right answer. A good one shows that most of the time is waiting, and it separates useless waiting (nobody was free) from useful control (a second person checks a payment).

### Multiple-Choice Answers

**Question 1: B**
- **Why B is right**: services solve the problem that teams are in each other's way. This team does not have it.
- **Why A is wrong**: "modern" is no reason. The price is real.
- **Why C is wrong**: a common database ties the services together again. You pay twice.
- **Why D is wrong**: for large companies with many teams, services can be the better choice.

**Question 2: C**
- **Why C is right**: a compatible interface allows every order of releases. If this is not possible, the two are really one.
- **Why A is wrong**: a faster pipeline does not remove the dependency.
- **Why B is wrong**: a manager organises the pain and does not remove it.
- **Why D is wrong**: the number of copies has nothing to do with it.

**Question 3: C**
- **Why C is right**: a free choice shows that the platform saves the teams real work.
- **Why A is wrong**: force hides whether it is good.
- **Why B is wrong**: many functions can also mean that it is hard to use.
- **Why D is wrong**: if they must help each time, self-service is missing.

**Question 4: B**
- **Why B is right**: for this service, the value is only a sign that it hands on. It must arrive unchanged.
- **Why A is wrong**: `00718` and `718` can be two different customers.
- **Why C is wrong**: this creates a new dependency that nobody asked for.
- **Why D is wrong**: the service does not know the rules for this ID, and should not invent any.

---

## Where to go next

Look back at a system that you know, and draw it twice: once with its programs, and once with its people. Compare the two drawings.

If you have not read them yet: **Lesson 0036** is about running very large systems, and **Lesson 0037** about secure networks, programs and data.

## Further reading

- Michael T. Nygard, *Release It!*, 2nd edition (2018), Chapter 1 "Living in Production", Chapter 10 "Control Plane", Chapter 15 (Conway's law and a big launch) and Chapter 16 "Adaptation".
- *Fundamentals of DevOps and Software Delivery* (free online, gruntwork.io), Part 6 about splitting code and environments, and Part 7 about how services talk.
- Melvin Conway, "How Do Committees Invent?" (1968), the original text of Conway's law: `https://www.melconway.com/Home/Committees_Paper.html`
- Neal Ford, Rebecca Parsons, Patrick Kua, *Building Evolutionary Architectures*.
- Martin Fowler, "What do you mean by 'Event-Driven'?" and "StranglerFigApplication": `https://martinfowler.com/`
