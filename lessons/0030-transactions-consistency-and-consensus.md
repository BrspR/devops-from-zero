# Lesson 0030: Transactions, Consistency and Consensus

> Part 3 of 4 about data systems (0028–0031). This lesson has a reputation for being hard. We take it slowly. First you read a short story about each problem. Then you create the most important ones yourself in two terminals.

## Before you start

**After this lesson you will be able to:**

- Explain what a transaction promises, and what it does not promise.
- Produce a lost update and a write skew yourself, and repair both.
- Choose an isolation level, and know when an app must try again.
- Explain why a timeout never tells you whether something happened.
- Explain why clocks on servers cannot be trusted completely.
- Say what "linearizable" and "CAP" mean without using mathematics.
- Watch three etcd nodes agree, and watch them refuse to answer when they have no majority.
- Make a payment safe against double clicks and repeated requests.

**Read these lessons first:**

- Lesson 0028: rows, SQL, and the write-ahead log.
- Lesson 0029: leader, follower, quorum and split brain.
- Lesson 0003: Docker and Docker Compose.

**A plan for several sittings**

| Sitting | Read | Then do |
| :--- | :--- | :--- |
| First | Sections 1 and 2, then 3.1 to 3.3 | 6.1 to 6.6: two people, one row |
| Second | 3.4 to 3.6 | 6.7: pay once |
| Third | 3.7 and 3.8 | 6.8: three nodes agree |
| Fourth | Sections 4, 5 and 7 to 9 | The exercises, then 6.9 |
| Later, one per day | 3.9 to 3.18: the same ideas, one level deeper | Nothing to type. Explain each one aloud in two sentences |

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| Transaction | A group of changes that belong together: all of them, or none |
| Commit | "Make it final" |
| Rollback | "Forget it, as if it never happened" |
| ACID | Four promises of a transaction: Atomicity, Consistency, Isolation, Durability |
| Isolation | How much transactions that run at the same time can disturb each other |
| Race condition | The result depends on who is faster by accident |
| Lock | A sign on a row: "I am working on this, please wait" |
| Deadlock | Two transactions wait for each other forever |
| Snapshot | A picture of the data at one moment |
| Partial failure | Some parts work and others do not, and you cannot tell which |
| Linearizable | The system behaves as if there were only one copy, always up to date |
| Consensus | Several machines agree on one answer, and never change their mind |
| Idempotent | Doing it twice has the same result as doing it once |
| Idempotency key | A unique number for one attempt, so that a repeat can be recognised |
| Lease | A lock with an end time |
| Fencing token | A number that grows with each new lock owner, so that old owners can be refused |
| Causality | Cause and effect: the question comes before the answer |
| Total order broadcast | All nodes get the same messages in the same order. A shared log |
| Two-phase commit (2PC) | First everybody promises, then everybody commits |
| Coordinator | The leader of one distributed transaction |
| In doubt | A database promised to commit, and now nobody tells it the decision |
| Compensating transaction | A second action that repairs the first, for example a refund |

---

## 1. What Is It?

### The problem in daily life

Anna and Ben share a bank account with 100 euros. Anna buys shoes for 80. At the same second, Ben buys headphones for 70. Each shop asks: "Are there at least 80 (or 70) euros?" Each one hears "yes". Now 150 euros are gone from an account that had 100.

Nobody made a mistake. Each purchase was correct **alone**. The problem appeared because they happened **at the same time**.

### Three questions in this lesson

| Question | Name |
| :--- | :--- |
| How can several changes behave like one? | **Transactions** |
| What can I believe when machines talk over a network? | **Consistency** |
| How can several machines agree on one answer? | **Consensus** |

### The picture

```text
one database                many machines                many machines that must agree
┌──────────────┐            ┌────┐ ~~~~ ┌────┐           ┌────┐   ┌────┐   ┌────┐
│ transactions │            │ A  │  ??  │ B  │           │ A  │───│ B  │───│ C  │
│ two people,  │            └────┘ ~~~~ └────┘           └────┘   └────┘   └────┘
│ one row      │            the answer never came         "The leader is B." Agreed.
└──────────────┘
 sections 3.1–3.3            sections 3.4–3.6             sections 3.7–3.8
```

**In words**: we start with one database and two people. Then we go to machines that talk over an unreliable network. At the end, machines vote and agree.

---

## 2. Why Do We Use It?

### Life without transactions

You move 100 euros from account A to account B. That is two steps:

1. Take 100 from A.
2. Add 100 to B.

The power goes out between step 1 and step 2. The money has vanished. Every program would need its own repair plan for every such moment. Nobody can write that without mistakes.

With a transaction, you say: "These two steps are one." The database promises: both, or neither.

### Why does an operations person need this?

You will see these problems in real life, and they look like magic if you do not know them:

- "The stock is −1. That is impossible."
- "The log says ERROR: could not serialize access. Is the database broken?" (No. It is protecting you.)
- "The customer paid twice, but the first payment showed an error."
- "etcd has lost two of three nodes, and now `kubectl` does not answer."

### When do you not need it?

- One single change of one row is already safe. The database treats it as a small transaction.
- For a page counter, losing a few counts does not matter. Strict rules cost speed.

---

## 3. How Does It Work?

### 3.1 The four promises: ACID

| Letter | Name | In plain words |
| :--- | :--- | :--- |
| A | Atomicity | All or nothing. A half-finished transaction is undone |
| C | Consistency | Your rules stay true, for example "a balance is never below zero". The database helps, but **you** must define the rules |
| I | Isolation | Transactions that run at the same time do not see each other's half-finished work |
| D | Durability | After "OK", the change survives a crash. You saw this with the WAL in Lesson 0028 |

A, D and I are the work of the database. C is mostly your work. The database can check some simple rules for you, for example "each e-mail address only once" or "each order belongs to a real customer". It cannot know the others.

"I" is the difficult one. Perfect isolation is slow, so databases offer several levels. That is the next topic.

### 3.2 What can go wrong at the same time?

Here are the classic problems. Each has a story. You will create the most important ones in the lab.

**Dirty read.** You read a value that somebody has not committed yet. Then they undo it. You used a value that never existed. Or you see only the first half of somebody's change. Postgres never allows this.

**Non-repeatable read.** You read a balance: 100. You read it again in the same transaction: 50. Somebody changed it in between. For a long report, this means that the numbers do not fit together.

**Lost update.** Two people read "100". One adds 10 and writes 110. The other adds 20 and writes 120. The correct result is 130. The first change was overwritten silently. It also happens with larger things: two people open the same text, both change it, and both press "Save".

**Write skew.** A shop system has two administrators. The rule is: at least one must stay active, or nobody can manage the shop. Both want to give up their rights at the same moment. Each one looks at the list and sees "two administrators, so I may go". Both go. Now nobody has the key. They changed **different** rows, so neither overwrote the other. That is why it is hard to notice.

**Phantom.** You ask: "Is there a booking for room 5 at noon?" The answer is no. While you write your booking, somebody else adds one. A new row appeared, like a ghost, and changed the answer to your question.

### 3.3 Isolation levels: how strict should it be?

| Level | What you see | Postgres stops |
| :--- | :--- | :--- |
| **Read Committed** (the default) | Every *command* sees the newest committed data | Dirty reads |
| **Repeatable Read** | The whole *transaction* sees one snapshot, from its first query | Also non-repeatable reads, phantoms, and overwriting a row that somebody else changed |
| **Serializable** | As if all transactions ran one after the other | Everything above, and write skew |

A snapshot is like a photo of the data. With Repeatable Read, you work with the photo that you took at the beginning. Others may change the real data, but your photo stays the same.

How can the database keep old versions for your photo? Postgres does not overwrite a row. It writes a new version and keeps the old one for a while. The name is **MVCC**, Multi-Version Concurrency Control. A cleaning job called **VACUUM** removes old versions that nobody needs any more.

**The price of the strict levels.** When the database sees a conflict, it stops one of the transactions with an error (code `40001`). This is not a defect. It means: "Please try the whole transaction again." So an app that uses these levels **must** be able to repeat a transaction.

> #### 🔎 Going deeper (optional, skip on first read)
>
> - **Names differ between databases.** The same name can mean different things in two products. Section 3.10 shows examples. Read the documentation of *your* database.
> - **Long transactions are harmful in Postgres.** While one stays open, VACUUM cannot remove versions that this transaction might still need. The table grows. A session in the state `idle in transaction` for hours is a common cause of a slow database.
> - **Two questions for later.** How does a database build Serializable? There are three ways, in Section 3.11. And can one transaction cover several systems? Yes, but it has a high price. Section 3.17 explains it.

👉 **Now try 6.1 to 6.6.** The names above make much more sense after you have seen the problems.

### 3.4 The network: a question without an answer

Inside one computer, a function returns, or the whole computer crashes. Between two computers there is a third possibility: **nothing**. You ask, and no answer comes.

```text
you ──── "Please pay 50" ────►  bank

What happened? You cannot know:
 a) the question was lost                  → not paid
 b) the bank crashed before it worked      → not paid
 c) the bank paid, then crashed            → PAID
 d) the bank paid, the answer was lost     → PAID
 e) the bank is slow, it will pay soon     → will be paid
```

**In words**: five different stories look exactly the same to you. A **timeout** only says "I stopped waiting". It does not say "it did not happen".

This is the most important sentence of the lesson:

> **A timeout is not a "no". It is an "I do not know".**

### 3.5 Clocks: two servers, two times

Every server has its own clock. The clocks run a little fast or slow. A service called **NTP** (Network Time Protocol) corrects them, but it is not perfect, and sometimes it is missing. Virtual machines can have a clock that jumps by minutes, for example after a snapshot of the machine.

So this idea is dangerous: "The write with the later time wins." If the clock of server A is two minutes fast, its old value beats a newer value from server B.

There are two kinds of clocks inside a computer:

| Clock | Answers | Use it for |
| :--- | :--- | :--- |
| Time-of-day clock | "What time is it?" It can jump, also backwards | Showing a date to people |
| Monotonic clock | "How much time has passed?" It only goes forward | Measuring a duration, timeouts |

A monotonic clock is like a stopwatch that somebody started at an unknown moment. The number itself means nothing. Only the difference between two looks is useful. So never compare the monotonic clocks of two computers.

### 3.6 Pauses: asleep without knowing it

A program can stop for seconds without noticing. The computer was overloaded. The program cleaned its memory. The virtual machine was moved to another host. When it wakes up, it continues with the next line, as if nothing had happened.

Imagine this:

```text
Worker 1: gets the lock "only I may write", valid for 30 seconds
Worker 1: ......... pause of 45 seconds .........
Worker 2: the lock has expired, so it gets the lock, and writes
Worker 1: wakes up, still believes it has the lock, and writes too   ✘
```

**In words**: worker 1 did nothing wrong. It could not know that 45 seconds had passed.

The solution is a **fencing token**: a number that grows with every lock. Worker 1 has number 7, worker 2 has number 8. The storage remembers the highest number it has seen. When worker 1 wakes up and comes with 7 after 8, the storage says no.

👉 **Now try 6.7.** It shows how to live with "I do not know".

### 3.7 Linearizable: as if there were only one copy

In Lesson 0029 you saw a follower that was late. Anna sees the new value. She tells Ben. Ben looks, and sees the old value. That is confusing.

A system is **linearizable** if this cannot happen: **once anyone has seen the new value, everyone who looks afterwards sees it too.** From outside, it looks as if there were only one copy.

Where do you need it?

- For a lock or an election: "Who is the leader?" Two different answers mean split brain.
- For things that exist once: a user name, a seat in a cinema.

Where do you not need it? For likes, lists, statistics, and most of what people read.

**CAP in plain words.** The network between your nodes is broken. A question arrives at a node that cannot reach the others. It has two options:

- **Stay correct**: "Sorry, I cannot answer now." This is called **CP**. etcd behaves like this.
- **Stay reachable**: "Here is my newest value. It may be old." This is called **AP**. Many leaderless databases can behave like this.

The letters mean Consistency (here: linearizable), Availability and Partition tolerance. A **network partition** is a broken connection that splits the nodes into groups. You cannot choose to have no broken networks. So the only real choice is what to do *when* it happens.

⚠️ The "C" in CAP and the "C" in ACID are different things. ACID means "my rules are true". CAP means "everybody sees the newest value".

### 3.8 Consensus: how machines agree

**Consensus** means: several nodes decide on one value. All of them decide the same. The decision is final. And it still works when a minority is dead.

The best-known method is called **Raft**. etcd uses it. Here is the idea:

```mermaid
flowchart TD
    A["All nodes are followers and listen for the leader's heartbeat"] --> B{"Heartbeat missing?"}
    B -- "No" --> A
    B -- "Yes" --> C["One node becomes a candidate, raises the term number, asks for votes"]
    C --> D{"Votes from more than half?"}
    D -- "Yes" --> E["It is the leader for this term"]
    D -- "No" --> A
    E --> F["Every write goes to the leader, and counts only when more than half have it"]
```

**In words**: the leader sends a sign of life again and again. When it stops, one follower stands for election. Every node has one vote per round. Whoever gets more than half becomes the leader. From then on, a write is valid only when more than half of the nodes have stored it.

Two details make this safe:

1. **Rounds have numbers.** Raft calls them **terms**. An old leader that wakes up has an old number. The others tell it: "We are already at round 8." It steps down. This is fencing, built in.
2. **Any two majorities overlap.** Three of five and three of five always share at least one node. So a new leader always knows about every valid write. A node that is missing valid writes does not get enough votes.

The price: every write needs a trip to the majority. Without a majority there are **no writes at all**. This is on purpose.

**You already use this.** Kubernetes stores everything in etcd. When etcd has no majority, you cannot create or change anything. The containers that already run keep running (Lesson 0005).

You should never write a consensus method yourself. Use etcd, ZooKeeper, Consul, or a database that has it inside.

👉 **Now try 6.8.**

> 🔎 **From here to 3.18, everything goes deeper.** On the first read, skip it and continue with Section 4. The labs do not need it. Only question 5 of the Knowledge Check in Section 12 comes from here (3.17).

### 3.9 More about transactions

**Why do transactions exist?** They are not a law of nature. People invented them to make programs easier. Without them, every program must think about half-finished work, crashes and other users at every step. With them, there are two results: *done*, or *nothing happened*. After "nothing happened", you can try again without fear.

Some people say: "Large systems cannot have transactions." Others say: "Serious data always needs them." Both are exaggerated. Transactions have a price and a use, like everything else.

**The words are slippery.**

- **"ACID" on a product page tells you little.** Above all, the "I" is different in each product. Ask which isolation level it has, and which one is the default.
- **BASE** (Basically Available, Soft state, Eventual consistency) is sometimes used as the opposite. It mostly means "not ACID".
- **Atomicity is about failures**, not about people working at the same time. A better name would be "abortability": you can throw away an unfinished transaction completely.
- **"Transaction" in "OLTP"** (Lesson 0028) only means many small, quick reads and writes. It does not promise ACID.
- A command that changes *one* thing safely is sometimes sold as a "lightweight transaction". It is useful. But a real transaction groups *several* changes.

**No storage is perfectly safe.** "Durable" lowers the risk, but it never becomes zero:

- One disk: the data may be fine, but nobody can reach it while the machine is broken.
- Several copies in memory: one power cut, or one bug that hits all nodes, and everything is gone.
- Disks and SSDs also have bugs. Data can go bad slowly, without anybody noticing. Then the copies and the newest backups may be bad too. An SSD that lies in a drawer without power can even forget its data after some time.

So use everything together: write to disk, copy to other machines, **and** keep backups, including some old ones.

**Do I need transactions over several rows?** Yes, more often than you think. An order and its order lines refer to each other. The number "in stock" must fit the list of deliveries. An index must fit its table. Without a transaction, somebody can see a new delivery and still the old stock.

A single row or document is almost always safe. The database makes sure that nobody sees half of it. Many databases also offer "add 1", or "write only if the value is still X" (**compare-and-set**). But be careful with a command that saves many values in one call. In some databases it is only a shortcut: a few values are saved, the others fail, and nothing is undone.

**How does the database know what belongs together?** In Postgres, everything on one connection between `BEGIN` and `COMMIT` is one transaction. If the connection breaks just after you sent `COMMIT`, you do not know the result. (Section 7.3 shows what to do.)

**Trying again needs rules too:**

1. Perhaps it worked, and only the answer was lost. So use an idempotency key (6.7).
2. If the database is overloaded, trying again at once makes it worse. Wait longer each time, and stop after a few tries (Lesson 0032).
3. Repeat only problems that can go away: a deadlock, a short network problem, a failover. A broken rule, such as "this name already exists", stays broken.
4. A mail that was sent is not taken back by a rollback.
5. If your own program crashes during the retry, the input is lost.

Many popular frameworks do not repeat anything by themselves. The user sees an error page and must type everything again.

**Be suspicious.** Mistakes with "at the same time" are hard to find, because they need bad luck with the timing. Tests almost never show them. They have cost companies real money, also with well-known "ACID" databases, because the default level was weak.

### 3.10 More about the weaker levels

**One more problem: the dirty write.** Two people book the same holiday flat at the same moment. Each booking changes two tables: the calendar, and the invoice. If the writes mix, the calendar says "Ben", but the bill goes to Anna. All normal levels prevent this. The second writer must wait until the first one has finished.

**How does Read Committed work?** A writer locks the row until the end of the transaction. A reader does not wait. It gets the old value until the new one is committed. If readers also had to wait, one slow change could stop half of the website. (There is an even weaker level, **Read Uncommitted**. It allows dirty reads. Postgres accepts the name, but gives you Read Committed.)

**Why is a snapshot important for a backup?** A backup of a large database takes hours. Money is moved from account 1 to account 2 in this time. The backup copied account 1 *after* the change, and account 2 *before* it. In this backup, the money is missing for ever. With a snapshot, the backup shows one single moment. The same is true for long reports, and for checks that look for errors in the data.

**How does a snapshot work inside?** Each transaction gets a number. Each version of a row carries two marks: "created by number …" and "deleted by number …". A change means: mark the old version as deleted, and create a new one. A reader follows this rule:

- I see a version if its creator had **finished** before I started. (These numbers are not endless: Postgres has about four billion of them, and then begins again. VACUUM also makes sure that very old rows survive this. So never switch it off.)
- I do not see it if its deleter had also finished before I started.
- Everything that began later, was still running, or was undone, is invisible to me.

So **readers never block writers, and writers never block readers.** This is the big strength of snapshots.

Indexes must play along. In Postgres, an index points to all versions, and the invisible ones are left out. Some other databases never change a page of the tree. They write a new page and a new root. Each root is then a complete snapshot.

**The names are a mess.** The SQL standard is older than the snapshot idea. So Postgres calls its snapshot level "Repeatable Read". An older well-known database calls it "Serializable". In another one, "Repeatable Read" means the strictest level. So never trust the name. Read what the level *does*.

**Four ways against the lost update:**

| Way | Remember |
| :--- | :--- |
| One command: `x = x + 1` | The best way, if it is possible. Many programming tools hide it, and quietly read, calculate and write instead |
| Lock it yourself: `FOR UPDATE` | Good when the program must check rules in between. Easy to forget in one place |
| Let the database notice it | Postgres does this at Repeatable Read, and gives an error. MySQL does not. You cannot forget it |
| Write only if nothing changed (compare-and-set) | For example with a version number in the row. Check how many rows were changed: 0 means "try again". Also read whether your database really compares with the *newest* value |

These ways need *one* newest copy of the data. With several leaders, or none, they do not work. There you need the merging from Lesson 0029. Operations whose order does not matter, such as "add 1", are the easiest to merge.

**Write skew has a pattern.** Once you know it, you see it everywhere:

1. I ask a question. ("Is somebody else on duty?" "Is the room free?" "Is there enough money?")
2. My program decides, based on the answer.
3. I write something. **This changes the answer to the question in step 1.**

Even an online game has it: two players move two different figures to the same field. Each one looked, and the field was free.

If two people do this together, both decisions are based on an old answer. Locking helps only if step 1 finds rows to lock. If the question is "is there *no* booking?", there is no row, so there is nothing to lock. What then?

- For a unique name, use a `UNIQUE` rule.
- For bookings that may not overlap, Postgres has a special rule, the **exclusion constraint**. It says: "no two rows for the same room with overlapping times." The database then refuses the second booking. Few other databases have this.
- For a rule over several rows ("at least one must stay"), most databases have no ready-made check. Use Serializable.
- As a last way out, make rows that exist only for locking. For example, one row for each room and each hour of the next year. This is called **materialising the conflict**. It works, but it is ugly, and it is easy to do wrong.

### 3.11 More about Serializable: three ways to build it

Weak levels are hard to think about. You look at a piece of code, and you cannot see whether it is safe. Serializable ends this: *if each transaction is correct alone, then all of them together are correct.* So why does not everybody use it? Because of the price. There are three ways, with three prices.

**Way 1: really one after the other.** One single thread does one transaction, then the next. There is nothing to protect against. For a long time this seemed far too slow. Two things changed: memory became cheap, so the data can stay in memory, and people noticed that most transactions are tiny.

- One slow transaction stops everybody. So each one must be short. Long reports do not wait in this line. They read from a snapshot at the side.
- You cannot send "read this", think, and then send "write that". The database would only wait for the network. So you send the whole program at once. This is called a **stored procedure**. It runs inside the database. It is fast, but harder to test, to release and to watch. And bad code there hurts everybody, because all apps share the database.
- Many databases also have their own, rather old language for it. (Newer ones use a normal language. Redis uses Lua.) Some databases copy data by running the same procedure on each copy. Then it must give the same result everywhere. So it may not ask for "now" or a random number.
- One thread means one processor core. To grow, split the data, and give each piece its own thread. This works very well if each transaction needs only one piece. A transaction over several pieces is many times slower.

A rule from this that is good for *every* database: **never wait for a person inside a transaction.** People go for a coffee. Read, commit, let the person think, and start a new transaction for the answer. On a website this means: a transaction begins and ends inside one request.

**Way 2: two-phase locking (2PL).** For thirty years it was the only way. Whoever reads takes a **shared lock**: others may read too. Whoever writes needs an **exclusive lock**: nobody else may read or write. All locks stay until the end of the transaction. (First you collect locks, then you release them. These are the two phases.)

- It is correct, but readers now block writers, and writers block readers.
- One slow transaction can stop a long queue behind it. The average may look fine, but p99 is bad.
- Deadlocks happen often, and the work of the stopped transaction must be done again.

How can you lock a booking that does not exist yet? The lock is put on the *question*: "room 5, Monday from nine to eleven". This is a **predicate lock**. It is exact, but slow to check. So databases lock a larger area that is easy to find in an index, for example "room 5, any time". This is an **index-range lock**. It locks a bit too much, but it is quick. Without a matching index, the whole table may be locked. That is one more reason for good indexes.

⚠️ Do not mix up two similar names. Two-phase **locking** (2PL) is about people who work at the same time. Two-phase **commit** (2PC, Section 3.17) is about "all or nothing" on several machines.

**Way 3: serializable snapshot isolation (SSI).** This is the youngest way. Postgres uses it.

- Everybody works with a snapshot, and nobody waits.
- The database notes who has read what. These notes do not block. They work like a thin thread across a door: if somebody breaks it, you know.
- At the commit, the database asks: "Did somebody change what this transaction has read?" If so, its decision may be based on an old answer. It gets an error and must try again. Why does it wait until the commit? Because a transaction that only reads does no harm, and may finish in peace.
- The notes can be exact or rough. Exact notes cost work. Rough notes sometimes stop a transaction that was harmless.
- It is not limited to one processor core, and it can even be built over several machines.

The first two ways are **pessimistic**: "Something may go wrong, so wait." The third one is **optimistic**: "It will probably be fine. We check at the end."

| | Good when | Bad when |
| :--- | :--- | :--- |
| Pessimistic | Many people want the *same* rows | Some transactions are slow |
| Optimistic | People mostly touch *different* rows, and the machine has free power | Many conflicts. All the repeats make a busy machine even busier |

With SSI, keep transactions that write short. A long one has more time to meet a conflict. Long transactions that only read are much less of a problem.

### 3.12 More about the network

**One computer is honest. Many computers are not.** On one computer, the same command gives the same result. If the hardware is broken, the machine usually stops completely. This was built on purpose: no answer is better than a wrong one. With several machines, one part can be broken while the rest works. This is a **partial failure**. It comes and goes, and you may never learn what happened.

There are two ways to deal with it:

- A **supercomputer** that calculates the weather saves its state now and then. If one part breaks, everything stops, somebody repairs it, and the work continues from the last saved state.
- An internet service can never stop for repairs. It uses many cheap machines. With thousands of machines, *something is always broken*. So the software must go on without the broken parts. A nice side effect: you can restart one machine after another for updates, and nobody notices. And if a rented machine is slow, throw it away and take a new one. A small system with three machines has faults less often, but it has them too. So it also needs a plan.

**You can build something reliable from unreliable parts.** The internet itself loses, doubles and mixes up small packets. TCP repairs this: it sends again, and it sorts (Lesson 0002). A QR code is another example: you can read it even if one corner is dirty, because it carries a little extra information (an **error-correcting code**). But there is a limit. TCP cannot make a slow network fast.

**Networks really do break.** This also happens inside one well-managed data centre, perhaps several times each month. Buying everything twice helps less than you hope, because many faults are human mistakes in the settings. There are strange faults too: a network card that can send, but not receive. So "I can reach you" does not mean "you can reach me".

You do not always have to hide a network fault. An honest error page can be enough. But you must **know** what your software does. Untested reactions can be terrible: a cluster that stays stuck even after the network is back, or one that deletes data. So break the network on purpose, in a test (Lesson 0035).

**How do I notice that a machine is dead?** Sometimes you get a quick hint:

| Hint | What it means |
| :--- | :--- |
| "Connection refused" | The machine lives, but the program does not listen |
| A small helper on the machine reports the crash | The others need not wait for a timeout |
| "Destination unreachable" from a router | The router knows no way. But it can be wrong too |
| The network switch says "no signal on this cable" | The machine is off or unplugged. You can only ask if the switch is yours |

You cannot count on hints. Even if TCP says that the data has arrived, the program may have crashed before it read it. **Only an answer from the program itself is proof.**

### 3.13 More about waiting, clocks and pauses

**How long should a timeout be?** If you knew the longest possible trip and the longest possible work time, you could calculate it: there, work, and back. But no normal network and no normal server promises such a limit. So there is no correct number.

- *Too long*: everybody waits for a dead machine.
- *Too short*: a slow machine is called dead. Its work goes to the others, who are busy too. Then they become slow, and are called dead as well.

Why does a message sometimes take so long? Mostly because of **queues**, like cars in a traffic jam: in the switch, in the operating system, in the virtual machine, and at the sender, because TCP slows itself down. If a packet is lost, TCP waits and sends it again, and you see only the delay. Queues grow very fast when a system is nearly full. In a cloud, a **noisy neighbour** can fill the line that you share.

So measure first. Look at the answer times over days, on many machines. Then choose. Some systems do this all the time and adjust the timeout themselves.

*Side note:* a video call does not want lost packets sent again. The word is already over. So it uses **UDP**, which does not repeat.

**Could the network promise a fixed time?** The old telephone network did. Each call had its own reserved place on the line, for the whole call. No queue, no surprise. But the place was also reserved when nobody spoke. The internet shares the line instead. Nobody gets a promise, but the line is always well used, and so it is cheap. The same trade exists for processors: reserved is predictable and expensive, shared is cheap and sometimes slow. (Requests and limits in Kubernetes are about this choice, see Lesson 0012.)

**Why are clocks wrong?**

- The crystal in a computer runs a bit fast or slow, also depending on the temperature. It can be off by many seconds each day if nobody corrects it.
- A small error is repaired gently: the clock runs a little faster or slower until it is right again. This is called **slewing**, and nothing jumps. But if the clock is very wrong, it is set hard. Then time jumps, sometimes backwards.
- A firewall blocks NTP, and nobody notices for months.
- NTP is only as good as the network. Over the internet, some tens of milliseconds of error are normal.
- Some days have an extra second, the **leap second**. It has crashed large systems. Many time servers now spread it over a whole day.
- On a phone, the user may set any time at all.

A broken clock is dangerous because **everything seems to work**. A dead network card is found in a minute. A wrong clock quietly destroys data. So watch the difference between the clocks of your machines, and take a machine out if it is too far off.

**A trap with "the later time wins".** Even with clocks that differ by only a few milliseconds:

```text
machine A (clock a bit fast):  writes price = 80                     at 15.210
machine B (clock a bit slow):  reads price = 80, writes price = 75   at 15.206
machine C gets both and says:  15.210 is later, so 80 wins.   ✘ the price 75 is lost
```

**In words**: the price 75 was set *after* the price 80. But its time is smaller, so it is thrown away, and nobody gets an error. A machine with a slow clock cannot change such a value at all, until its clock has caught up. Two writes can also get exactly the same time. Then something else must decide, for example a random number, and that is only luck.

Could better clocks solve this? The clocks would have to be much more exact than the time that a message needs. But NTP itself uses messages over the same network. So a message can even seem to arrive before it was sent.

For the order of events, a **logical clock** is safer: a counter that only says "before" or "after", not what time it is (Section 3.16).

**A time is really a range.** Your computer says 10:00:00.123456. But if the error can be 50 milliseconds, the last digits mean nothing. An honest clock would say: "between 10:00:00.07 and 10:00:00.17". 

Google has built such a clock for its database Spanner, with special hardware (GPS receivers and atomic clocks) in each data centre. Stock exchanges also pay for very exact clocks. It is possible, but it costs money and constant care.

If two ranges do not overlap, the order is certain. So the database waits for a few milliseconds before each commit, until the range has passed. This is how it gives snapshots over the whole world. (The other way would be one counter for all transactions. But then every machine in the world would have to ask this counter.)

**A lock with an end time** is called a **lease**. "You are the leader for 30 seconds. Ask again before the time is over." If the leader dies, the lease ends by itself. Kubernetes uses this too. But look at this program:

1. Is my lease still valid? Yes.
2. *(pause of 40 seconds)*
3. Write the data.

The program checked, and still it was wrong. (There is a second danger. Another machine may have written the end time, with its own clock. If you compare it with your clock, two clocks must agree.) What can cause such a pause?

- The language cleans up its memory (**garbage collection**). This can stop the program, sometimes for seconds.
- The virtual machine is frozen, or moved to another host.
- Another virtual machine uses the processor (**steal time**), or your container has reached its CPU limit.
- The disk is slow. Often it is even a disk on the other side of a network.
- The memory is swapped to the disk. If there is far too little memory, the machine does almost nothing but swap. Many servers have swap switched off for this reason: better one killed program than a machine that crawls.
- Somebody closes the laptop, or presses Ctrl+Z.

So assume that your program can fall asleep between *any* two lines. In a car or a plane this is forbidden. There, special **real-time** systems guarantee an answer in time. They are very expensive, and not especially fast. (On the web, "real time" means something much weaker: "the page updates by itself".) For servers, we live with pauses. You can make them hurt less: send no new requests to a machine that is about to clean up, or restart the machines one after the other from time to time.

### 3.14 What can a machine know for sure?

**The everyday problem.** You are in a video call. You talk for two minutes, and nobody reacts. Did they all go away? Is their sound broken? Or is it *your* microphone? From your chair you cannot know. The others can: if five people cannot hear you, the problem is on your side.

Machines have the same problem. A machine knows only what arrives over the network. Inside one computer, threads (parts of a program that run at the same time) can share memory and use locks. Between computers there is only the message, and it may not arrive.

**Step 1: a machine cannot be sure about itself.** Three stories:

1. It hears everybody, but nobody hears it. The others declare it dead. It is healthy, and can do nothing about it.
2. It notices that nobody answers, so it guesses that the network is broken. It still counts as dead.
3. It slept for a minute (Section 3.13). It wakes up and goes on talking, and does not know that it was "buried" long ago.

**Step 2: so the majority decides what is true.** If more than half say that you are dead, you are dead, and you must step down. There can never be two majorities at the same time. So there are never two truths.

**Step 3: the one who is asked must check.** Remember the fencing token from Section 3.6, the number that grows with each new lock owner. The *storage* checks this number, not the worker. The worker cannot check itself, because it does not know that it slept.

Can your storage not check numbers? Then look for a trick, for example put the number into the file name. In general, a service should protect itself from its clients. The people who write the clients have other worries than you.

**Step 4: slow, or lying?** So far, our machines are *unreliable but honest*. They may be late, or have old information, but they never lie. A machine that sends wrong messages has a **Byzantine fault**. (The name comes from an old puzzle: generals must agree on a plan, but some of them are traitors.)

Who must survive liars?

- A plane or a rocket. Radiation can change bits in the memory.
- Systems in which strangers work together, for example a blockchain.

In your own data centre it is almost never worth the price. To survive one liar, you need four machines, because more than two thirds must be honest. A fencing token does not help here: a liar can invent a number. And if all machines run the same software, a bug or an attacker hits all of them anyway. So use logins, permissions, encryption and firewalls instead.

Three small protections against "honest mistakes" are cheap and good:

- A **checksum**, a control number that is calculated from the data. TCP has one, but now and then a damaged packet slips through. For important data, add your own.
- Checks on every input from outside. Is this number possible? Is this text far too long?
- More than one time server, so that a wrong one is outvoted.

**Step 5: write down what you assume.** Every method works only under some conditions. A bridge is built for a certain weight. In the same way, people who invent methods for many machines first write down what may go wrong. This list is called a **system model**. It answers two questions.

*How bad can delays be?*

| Name | Meaning | Realistic? |
| :--- | :--- | :--- |
| Synchronous | Delays and pauses always have a known limit | No |
| Partly synchronous | Usually yes, but sometimes there is no limit | **Yes. This is our world** |
| Asynchronous | No clock and no timeout at all | Very strict. Few methods work |

*What happens to a broken machine?*

| Name | Meaning |
| :--- | :--- |
| Crash-stop | A dead machine never returns |
| Crash-recovery | It may come back. The disk still has its data, the memory is empty. **This is the usual one** |
| Byzantine | It may do anything |

**Step 6: two kinds of promises.** A lift makes two promises. "The door never opens between two floors" is one. "It will come when you press the button" is the other. If the lift comes late, you wait. If the first promise breaks *once*, it is a disaster.

- **Safety**: "Something bad never happens." Example: two workers never get the same number. It must hold *always*, even if all machines crash.
- **Liveness**: "Something good happens in the end." Example: you will get an answer. It may take time, and it may need conditions, such as "if a majority is alive".

"In the end, all copies are equal" (eventual consistency) is only a promise of the second kind.

This explains etcd very well. Without a majority it gives no answer: liveness is on hold. But it never gives a *wrong* answer: safety holds.

**Step 7: theory and reality.** A method can be proved correct, and the real world still breaks an assumption. For example, "the disk keeps its data" may be false. If a machine forgets what it has confirmed, a majority is no longer a majority. So we need both: proofs *and* tests. And real code needs an emergency exit: stop, and call a person.

A last trap is the machine that **limps**. It is not dead. It is only a thousand times slower, for example because of a bad network driver. It answers the health check, and slows everybody down. This is often worse than a clean crash.

**The best advice of all:** if one machine is enough for your problem, use one machine. Many of these troubles then disappear. But one machine can never survive its own death, and it cannot be near to everybody in the world.

### 3.15 More about "as if there were one copy"

**The everyday problem.** Two friends wait at a bus stop. Both open the same bus app. The first phone says: "Bus 12 is cancelled." A second later, the second phone says: "Bus 12 arrives in 2 minutes." Should they wait, or walk? Each phone shows something that was true at some moment. Together, they are confusing.

Copies that are "equal in the end" (eventual consistency) do this. You write a value, read it at once, and may get the old one. A variable in a program never does this. The app works well for months. The mistakes only show up when the network breaks, or when many people come at once. Stronger promises are easier to use, but they cost speed.

**Step 1: the exact rule for "fresh".** Section 3.7 gave the idea of *linearizable*. Here is the full rule. While a write is still running, a reader may see the old or the new value. But as soon as *one* reader has seen the new value, *all* later readers must see it. The value flips once, and never back.

This can be tested. Write down the start and the end of every request. Then check whether one single order fits to all answers. Special test tools do this with databases, while they break the network on purpose.

**Step 2: do not mix up two promises.** Isolation and fresh copies answer different questions:

| | Question | What can go wrong? |
| :--- | :--- | :--- |
| Isolation (3.3) | What happens when several transactions run at the same time? | Write skew |
| Consistency of copies (3.7) | What do I see when the copies are late? | The follower shows an old value |

So two words that sound similar are different:

- **Serializable** is about *transactions with several rows*. The result is as if they ran one after the other. It does not say in which order.
- **Linearizable** is about *one value*, and about being fresh. It does not stop a write skew.

A database can have both. This is called **strict serializable**. Two of the three methods from 3.11 usually give you both: running one after the other, and two-phase locking. The third one, SSI, is serializable, but a transaction may read a slightly old picture. So it is not linearizable.

**Step 3: ask whether you need it.** For locks and leaders: yes. For stock, seats and names, ask the business first. Perhaps you may say sorry afterwards: "We sold one too many. Here is a voucher." A shop needs this way anyway, because a box can also get wet in the cellar.

A second action that repairs the first is called a **compensating transaction**. It is often cheaper than a strict system. You can also keep the possible damage small, for example with a highest amount per day.

**Step 4: a hidden trap with two roads.**

1. A program saves an invoice as a file.
2. Then it sends a message: "Mail invoice 7 to the customer."
3. The worker is quick. It looks for invoice 7. But the storage has not copied it everywhere yet.
4. The worker finds nothing, or an old version. The message was faster than the data.

Without the message, nobody would have noticed that the storage is late. The second road makes it visible, like the friend at the bus stop who reads the news aloud. If the storage is linearizable, this cannot happen. If not, send the version number in the message, or try again later.

Why not put the whole invoice into the message? Message systems are made for small messages. So a large file goes to the storage, and the message carries only its address.

**Step 5: which design can do it?**

| Design | Linearizable? |
| :--- | :--- |
| One leader | Possible, if you read from the leader or from a synchronous follower |
| Consensus (etcd, ZooKeeper) | Yes. This is what it is made for |
| Several leaders | No |
| No leader, with w + r > n | Do not count on it |

Two rows need a reason:

- *One leader* fails if an old leader still believes that it is the leader, or if a failover loses writes.
- *No leader*: while a write is still running, one reader can see the new value, and a later reader still gets the old one from other nodes. And "set this only if it is still empty" cannot be built this way at all. It needs consensus.

*A detail about etcd:* its normal reads are linearizable today. You can ask for a faster "serializable" read, which may be a little old. (In etcd, this word is used in its own way.)

**Step 6: read CAP correctly.** People often say: "Consistency, Availability, Partition tolerance: choose two." This is misleading. A broken network is not something you choose. While the network works, you can have both others. A better sentence is: **when the network is broken, choose between fresh and reachable.**

CAP speaks about only one kind of promise and one kind of fault. It says nothing about slow networks or dead machines. Also, "highly available" on a product page rarely means the "A" in CAP. Know the word, but do not design a system with it.

**Step 7: the real price is speed, every day.** Most databases do not give up linearizability because of broken networks. They give it up because it is slow *all the time*: somebody must be asked before each answer. It is even proved that it cannot be faster than the uncertainty of the network allows.

Even the processor in your laptop makes this choice. Each core has its own small memory, and another core may see a change a little later.

### 3.16 The order of things

**The everyday problem.** In a group chat, you read "Yes, at eight!", and only then "Shall we eat together?". The answer came before the question. Every message is correct, but the *order* is wrong, and so the talk makes no sense.

Many problems in Lessons 0029 and 0030 are really this one: **what came first?** The leader exists to put writes in order. Serializable is about an order of transactions. Clocks are an attempt to find an order.

**Step 1: which order matters?** Cause and effect. The word for this is **causality**. The question comes before the answer. A row is created before it is changed. A good snapshot respects this: if it contains the answer, it also contains the question.

**Step 2: two kinds of order.**

- **Total order**: you can compare *any* two things. Think of the pages of a book: page 20 comes before page 31. A linearizable system has one single time line like this.
- **Partial order**: some things can be compared, others not. Think of the history in Git. On one branch, the order is clear. Two branches that grow side by side have no order between them, until somebody merges them.

Cause and effect is a partial order. Things that happen without knowing about each other (concurrent things) have no order.

**Step 3: a middle way.** Strict order is slow, and "no promise at all" is confusing. Between them stands **causal consistency**: everybody sees causes before effects, and the rest may come in any order. This is the strongest promise that still works with a broken network and does not get slow.

Many systems that seem to need linearizability only need this. (A linearizable system gives it to you for free.) To do it, a node must know what the writer had already seen (Section 3.13 of Lesson 0029). If an earlier change is still missing, it must wait.

**Step 4: numbers instead of time.** It is too much work to write down everything that somebody has read. Numbers are smaller. With one leader it is easy: the leader counts 1, 2, 3. Without a leader, people try this:

- One node uses odd numbers, the other uses even numbers.
- Everybody uses the clock.
- Node A gets the numbers 1 to 500, node B gets 501 to 1,000.

All three give unique numbers. But **a higher number does not mean "later"**. A busy node counts faster than a quiet one. A clock can be wrong. Node B begins at 501, even if it works first. So these numbers do not respect cause and effect.

**Step 5: a small trick repairs this.** It is called a **Lamport timestamp**, after its inventor:

1. Each node counts its own operations. A stamp is the pair (count, node name). If two counts are equal, the node name decides.
2. **Everybody remembers the highest count that they have ever seen, and sends it along with each message.**
3. Whoever receives a higher count jumps to it at once.

Try it with the chat. Anna's phone is at 7 and sends the question with the number 7. Ben's phone was at 2. It receives 7 and jumps. So Ben's answer gets the number 8, and it stands after the question everywhere.

An effect always gets a higher number than its cause. (A version vector from Lesson 0029 can also tell you that two things were *concurrent*. A Lamport timestamp cannot. But it is smaller.)

**Step 6: but numbers are not enough.** Two people want the user name `sara` at the same moment, on two nodes. *Afterwards*, you can compare the stamps: the lower one wins. But the node must answer *now*. It does not know whether another node is giving `sara` a lower number in this moment. It would have to ask all nodes, and one dead node would stop everything.

So you need more than an order. You need to know that **the order up to here is final**.

**Step 7: the shared list.** Imagine one notebook on the wall. Everybody writes only at the end, and nobody can squeeze a line in between. Then the order is final as soon as a line is written. For machines this is called **total order broadcast**. (Broadcast means: send to all.) It has two rules:

1. If one node gets a message, all nodes get it. Nothing is lost.
2. All nodes get all messages in the same order. Nobody can add something in the past.

The messages have numbers without gaps. A node that has 4 and receives 6 knows: "5 is still missing, I must wait." With Lamport timestamps you cannot know this, because their numbers may jump.

You already know this thing under another name: **it is a log**, like the write-ahead log.

**Step 8: what you can build with it.**

- **Copies of a database**: start equal, do the same steps in the same order, and you stay equal.
- **Fencing tokens**: the line number in the log.
- **Unique names**: write "I want `sara`" into the log. Wait until you see your own line. Is it the first line for `sara`? Then the name is yours. If not, it is taken.

A shared log says *in which order*, but not *when*. A node may be a little behind. For a fresh read, there is a trick: write a small line into the log yourself, and answer only when you see it arrive.

Each partition usually has its own log. So there is an order inside a partition, but none between two partitions.

**The surprise at the end.** Three things look different: a counter that everybody shares and that never fails, a log with one order, and consensus (3.8). They are **the same problem in three costumes**. If you can solve one of them, you can solve all three. That is why etcd can do all of this.

More things belong to this family: who gets the lock, who gets the user name, and "commit or roll back?" on several machines. Each time, all nodes must decide once, and nobody may change the answer later.

### 3.17 One transaction over several machines

**The everyday problem.** Four friends plan a trip. The organiser asks each one: "Have you got the days off, and may I count on you?" Whoever says yes has promised, and must keep the days free. If all say yes, the organiser pays for the tickets. From then on, nobody can step back. And if the organiser disappears after the question? Then everybody keeps the days free, and waits.

This is the whole section. Now with databases.

**Step 1: why is it easy on one machine?** A transaction has one clear moment. The line "commit" reaches the disk. Before it: nothing happened. After it: done.

**Step 2: why is it hard on two?** You cannot send "commit" to both and hope. The first one says yes. The second one finds a broken rule, or crashes, or never gets the message. Now one half is done. And a commit cannot be taken back, because others have already seen the data.

**Step 3: ask first, then decide.** This is called **two-phase commit (2PC)**. There is a **coordinator**, a leader for this one transaction. It is the organiser of the trip.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant A as Database A
    participant B as Database B
    C->>A: Phase 1: can you commit?
    C->>B: Phase 1: can you commit?
    A-->>C: yes, I promise
    B-->>C: yes, I promise
    Note over C: writes "commit" to its own disk. No way back
    C->>A: Phase 2: commit
    C->>B: Phase 2: commit
```

**In words**:

1. The coordinator asks everybody.
2. Whoever says "yes" has written everything to disk, has checked all rules, and gives up the right to say no.
3. If all say yes, the coordinator writes its decision to disk. From this moment the decision is final.
4. It repeats "commit" until everybody has done it, even if that takes days.
5. If one says no, or does not answer in phase 1, everybody rolls back.

(This is not two-phase *locking* from Section 3.11. Only the names are similar.)

**Step 4: the weak point is the coordinator.** Database A said "yes", and then the coordinator dies. What can A do?

- It may not commit, because B perhaps said no.
- It may not undo, because B has perhaps committed.
- A timeout does not help. A can only wait.

Such a transaction is called **in doubt**. Meanwhile, it **keeps its locks**. Everybody else who needs these rows waits too, sometimes until half of the application stands still. A restart of the database does not help, because a promise must survive a restart.

If the coordinator comes back, it reads its own notes. Does it find "commit"? Then it sends "commit" again. Does it find no decision? Then everybody rolls back. This is why it writes the decision down *before* it tells anyone.

If the notes of the coordinator are lost, a person must look at each database and decide by hand, usually at night and in a hurry. Some products have an emergency button for this. It has a harmless name ("heuristic decision"), but it may break "all or nothing".

There is also a *three*-phase commit. It does not get stuck, but it only works if delays have a known limit. In real networks they do not.

**Step 5: two kinds of use, two reputations.**

- **Inside one database product** that has many nodes. All nodes run the same software, so it can be done well. Modern distributed databases do this, and they make the coordinator itself safe with copies and consensus.
- **Between different products**, for example a database and a message system. There is an old standard for this, called **XA**. It has a bad name, for these reasons:
  - It is slow, because of many extra disk writes and network trips.
  - The coordinator often lives inside the app. So the app server suddenly has important data on its disk, and you cannot delete it any more like a normal Pod.
  - It cannot see a deadlock between two products.
  - Many cloud services do not offer it at all.

And there is a general problem: *everybody* must be alive for a commit. So one broken part breaks the transaction for all. This makes faults larger, not smaller.

**Step 6: what do people do instead?** The benefit is real: "mark the message as read" and "save the result" can happen together, so each message has its effect exactly once. Lesson 0031 shows a cheaper way to reach the same goal, with an outbox and idempotent steps. Most teams choose that.

### 3.18 More about consensus

**The everyday problem.** A sports club needs a chairperson. The rules say: one vote for each member, and more than half must agree. If the chairperson moves away, the club votes again. The club goes on, even if some members are ill. But if most members stay at home, the meeting may not decide anything. Nobody likes that evening. But it is better than two groups with two chairpersons.

Section 3.8 shows how etcd does this. Here are the ideas behind it.

**Step 1: what does "agree" mean exactly?** Four rules:

1. **Agreement**: no two nodes decide differently.
2. **Integrity**: nobody decides twice, and nobody changes a decision.
3. **Validity**: the result was really proposed by somebody. ("Always answer nothing" is not allowed.)
4. **Termination**: every living node gets an answer in the end.

The first three are easy with a boss: one node decides everything. Rule 4 is the hard one. If the boss is dead, the others must still reach a decision.

The first three rules are safety (3.14). They hold *always*, even when most nodes are dead. Then the system stops, but it never decides something wrong. Rule 4 is liveness. It needs a living majority: 2 of 3 nodes, or 3 of 5.

**Step 2: a chicken and an egg.** You need a leader to agree. But you must agree to get a leader. The way out: nobody promises "there is only one leader". The promise is smaller: "in each *term* there is only one leader". A term is a number that goes up with each election. If two leaders meet, the one with the higher term wins.

**Step 3: two votes.** One vote chooses the leader. The second vote is for each decision: the leader asks, and a majority must say yes. Any two majorities share at least one node. If there was a new election, that node knows about it and says no. This is how an old leader learns that its time is over.

Compare this with the trip in 3.17. Two-phase commit is only a weak kind of consensus, because without the coordinator it can stand still for ever:

| | Two-phase commit | Consensus (Raft) |
| :--- | :--- | :--- |
| Who must say yes? | Everybody | A majority |
| Who leads? | One fixed coordinator | An elected leader, replaced after a crash |
| One node is dead | Nothing goes on | Work goes on |

**Step 4: what does it cost?**

- **Time.** Each decision waits for other nodes. Many databases use asynchronous copies instead (Lesson 0029), and accept that a crash may lose the last few writes.
- **Machines.** You need at least three nodes to survive one loss, and five to survive two.
- **Care.** Adding or removing a node changes what "majority" means. Do it one node at a time.
- **A calm network.** A dead leader is noticed by a timeout. If the network is shaky, the nodes start elections again and again, and do little real work. This is why etcd needs a fast disk and a calm network. One bad cable can be worse than a dead node.

**Step 5: three ways to handle a dead leader.**

1. Wait until it comes back. This is safe, but the system may stand still for a long time.
2. A person chooses a new one. This works well, but only as fast as the person wakes up.
3. A program chooses. For this you need real consensus. A home-made script for failover works on good days and does harm on bad ones.

Even a database with one leader needs consensus. Not for every write, but for the question "who is the leader?".

**Step 6: borrow it, do not build it.** etcd, ZooKeeper and Consul are called **coordination services**. They look like small databases. But they are made for small facts that change slowly, such as "the leader for the orders is `db-2`". "Slowly" means minutes or hours, not a thousand times each second. And everything should fit into memory.

A typical job is to share out work: which node takes care of which part of the data? If a node dies, the others see it, and one of them takes over its part. The usual tools in the box are:

- An atomic "set this only if it is still empty": that is a lock. With an end time, it is a lease.
- A number that always grows, for fencing.
- Heartbeats: if a client is silent for too long, its locks are removed.
- **Watch**: "tell me when this changes", so nobody has to ask every second.

Kubernetes is built on exactly this box. *Do not put your business data there.* These stores are small, and each write is a vote.

**Step 7: few vote, many use the result.** Thousands of clients can use such a service, but only three or five nodes vote. In this way, the many "outsource" the hard part to the few. (Some products add extra nodes that only listen and answer simple reads. They do not vote, so they do not slow down the decisions.)

A **membership service** is the same idea: the nodes agree on *who is alive*. The answer may be wrong now and then. But everybody has the *same* answer, and that is worth a lot.

**Step 8: when do you not need it?**

- *For finding services*: not really. For "where is the shop?", a slightly old answer is fine, and always getting an answer is more important. DNS works like this. For "who is the leader?", you do need it.
- *Databases with several leaders, or without a leader*, have no shared agreement. The price is that they have conflicts to repair. Sometimes this is a good deal.

> **🔎 Going deeper (optional, skip on first read)**
>
> **"Consensus is impossible."** You may read this sentence. It comes from a famous proof, called FLP after its three authors. It is true for programs that may use no clock and no timeout. Real programs use timeouts, or a little luck (random numbers). Then it works in practice.
>
> **Names you may meet**: Raft (etcd, Consul), Paxos (the oldest famous one), Zab (ZooKeeper), Viewstamped Replication. They differ in details. All of them decide a whole *list* of values in order, not only one. So they are the ordered log of Section 3.16. Do not write one yourself. Even experts get it wrong.

---

## 4. Decision Tree

```text
Two users can change the same thing at the same time
│
├── I add or subtract a number ─────────────► one command: SET x = x + 10
├── Something may exist only once ──────────► a UNIQUE rule in the database
├── I read, think, then write the same row ─► SELECT ... FOR UPDATE
└── My rule covers SEVERAL rows ────────────► SERIALIZABLE, and repeat on error 40001

A request ended with a timeout. May I repeat it?
│
├── It only reads ──────────────────────────► yes
├── It sets a fixed value ("address = X") ──► usually yes
├── It has an idempotency key ──────────────► yes, with the SAME key
└── It creates or pays something, no key ───► NO. First ask: "Did it happen?"

Do I need consensus (etcd)?
│
├── "Who is the leader?", locks, cluster settings ─► yes
├── Large amounts of customer data ────────────────► no, use a database
└── A cache ───────────────────────────────────────► no
```

---

## 5. Tradeoffs

| You want | You pay with |
| :--- | :--- |
| Strict isolation (Serializable) | Some transactions must be repeated |
| Locks (`FOR UPDATE`) | Others wait, and deadlocks are possible |
| Loose isolation (Read Committed) | You must think about lost updates yourself |
| Linearizable reads | Slower answers; no answer without a majority |
| Reads from any copy | Sometimes an old value |
| Consensus | A network trip for each write, and at least 3 nodes |
| Idempotency keys | An extra table, and some extra code |

### Which fix for which problem?

| Problem | `x = x + 1` | `FOR UPDATE` | `UNIQUE` | Repeatable Read | Serializable |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Lost update on one row | ✅ | ✅ | – | ✅ (error, repeat) | ✅ (error, repeat) |
| Report with numbers that do not fit | – | – | – | ✅ | ✅ |
| Write skew | – | ✅ if you lock **all** rows that matter | – | ❌ | ✅ (error, repeat) |
| Same user name twice | – | ❌ (there is no row to lock yet) | ✅ | ❌ | ✅ |

---

## 6. Hands-on

You need Docker and **two terminals side by side**. We call them T1 and T2. The outputs are examples. On Windows, use the WSL terminal, as in Lesson 0002.

**If you get lost**, type `ROLLBACK;` in both terminals and begin the current part again. Nothing can break. If a table `already exists` from an earlier try, remove it with `DROP TABLE` and its name.

### 6.1 Prepare

1. Start a database:
   ```bash
   docker run -d --name pg-tx -e POSTGRES_PASSWORD=practice-only postgres:17
   ```
   If the name is already in use, you have this database from an earlier try. `docker start pg-tx` continues with the old data. `docker rm -f -v pg-tx` deletes it, and you can start again.
2. In **both** terminals, open `psql`:
   ```bash
   docker exec -it pg-tx psql -U postgres
   ```
   If it fails, wait a few seconds and try again.
3. In T1, create two accounts:
   ```sql
   CREATE TABLE accounts (owner text PRIMARY KEY, balance int NOT NULL CHECK (balance >= 0));
   ```
   ```sql
   INSERT INTO accounts VALUES ('anna', 100), ('ben', 100);
   ```
   `CHECK (balance >= 0)` is a rule. The database refuses any change that breaks it.

### 6.2 All or nothing

1. In T1, start a transaction and take money from Anna:
   ```sql
   BEGIN;
   ```
   ```sql
   UPDATE accounts SET balance = balance - 30 WHERE owner = 'anna';
   ```
   **What you should see**: the prompt changes to `postgres=*#`. The star means: "You are inside a transaction."
2. In T2, look:
   ```sql
   SELECT * FROM accounts;
   ```
   **What you should see**: Anna still has 100. T2 cannot see half-finished work. There is no dirty read.
3. In T1, change your mind:
   ```sql
   ROLLBACK;
   ```
4. In T1, look again with `SELECT * FROM accounts;`. **What you should see**: 100 and 100. It never happened.

### 6.3 Create a lost update

Both terminals want to add money to Anna's account, as a badly written app would do it: read, calculate, write.

1. T1:
   ```sql
   BEGIN;
   ```
   ```sql
   SELECT balance FROM accounts WHERE owner = 'anna';
   ```
   It says 100. T1 calculates 100 + 10 = 110.
2. T2:
   ```sql
   BEGIN;
   ```
   ```sql
   SELECT balance FROM accounts WHERE owner = 'anna';
   ```
   It also says 100. T2 calculates 100 + 20 = 120.
3. T1 writes its result and finishes:
   ```sql
   UPDATE accounts SET balance = 110 WHERE owner = 'anna';
   ```
   ```sql
   COMMIT;
   ```
4. T2 writes its result and finishes:
   ```sql
   UPDATE accounts SET balance = 120 WHERE owner = 'anna';
   ```
   ```sql
   COMMIT;
   ```
5. Look:
   ```sql
   SELECT * FROM accounts;
   ```
   **What you should see**: 120. The correct number is 130. Ten euros vanished. No error, no warning, no log line.

### 6.4 Repair it in three ways

First set the balance back to 100 in T1:

```sql
UPDATE accounts SET balance = 100 WHERE owner = 'anna';
```

**Way 1: let the database calculate.** Never send a finished result. Send the change:

```sql
UPDATE accounts SET balance = balance + 10 WHERE owner = 'anna';
```

This is one command. If two people send it at the same time, the second one waits and then uses the new value. This is the best way, whenever it is possible.

**Way 2: lock the row while you think.** Do this in both terminals:

1. T1: `BEGIN;` and then:
   ```sql
   SELECT balance FROM accounts WHERE owner = 'anna' FOR UPDATE;
   ```
   `FOR UPDATE` means: "I am going to change this row. Others must wait."
2. T2: `BEGIN;` and then the same `SELECT ... FOR UPDATE`.
   **What you should see**: nothing. T2 waits.
3. T1 changes the row, and finishes:
   ```sql
   UPDATE accounts SET balance = 150 WHERE owner = 'anna';
   ```
   ```sql
   COMMIT;
   ```
   **What you should see**: T2 wakes up at once, and shows 150. It waited, so it did not get the old number. Now it can calculate safely.
4. T2: `COMMIT;`

**Way 3: a stricter level.**

1. T1 and T2, both:
   ```sql
   BEGIN ISOLATION LEVEL REPEATABLE READ;
   ```
   ```sql
   SELECT balance FROM accounts WHERE owner = 'anna';
   ```
2. T1:
   ```sql
   UPDATE accounts SET balance = 200 WHERE owner = 'anna';
   ```
   ```sql
   COMMIT;
   ```
3. T2:
   ```sql
   UPDATE accounts SET balance = 300 WHERE owner = 'anna';
   ```
   **What you should see**:
   ```text
   ERROR:  could not serialize access due to concurrent update
   ```
   T2 wanted to write something that was based on an old photo. The database refused. The prompt is now `postgres=!#`. The exclamation mark means: "This transaction is broken."
4. T2: `ROLLBACK;`. A real app would now start again from the first step, read 200 and calculate again.

### 6.5 Create a write skew

The rule is: at least one administrator must stay active.

1. T1:
   ```sql
   CREATE TABLE admins (person text PRIMARY KEY, active boolean NOT NULL);
   ```
   ```sql
   INSERT INTO admins VALUES ('sam', true), ('noor', true);
   ```
2. T1 and T2, both. Each one checks the rule first:
   ```sql
   BEGIN ISOLATION LEVEL REPEATABLE READ;
   ```
   ```sql
   SELECT count(*) FROM admins WHERE active;
   ```
   Both see 2. Both think: "Good, one may go."
3. T1 takes the rights from Sam:
   ```sql
   UPDATE admins SET active = false WHERE person = 'sam';
   ```
   ```sql
   COMMIT;
   ```
4. T2 takes the rights from Noor:
   ```sql
   UPDATE admins SET active = false WHERE person = 'noor';
   ```
   ```sql
   COMMIT;
   ```
5. Check with `SELECT * FROM admins;`.
   **What you should see**: both are `f`. No administrator is left, and nobody got an error. They changed different rows, so Repeatable Read saw no conflict.
6. Reset, and try again with the strictest level:
   ```sql
   UPDATE admins SET active = true;
   ```
   Repeat steps 2 to 4, but start both with `BEGIN ISOLATION LEVEL SERIALIZABLE;`.
   **What you should see**: T1 succeeds. T2 gets this error, at its update or at its commit:
   ```text
   ERROR:  could not serialize access due to read/write dependencies among transactions
   HINT:  The transaction might succeed if retried.
   ```
   If the prompt shows `!`, type `ROLLBACK;`. One administrator stays. The rule is safe.

### 6.6 Create a deadlock

1. T1: `BEGIN;` and then:
   ```sql
   UPDATE accounts SET balance = balance - 1 WHERE owner = 'anna';
   ```
2. T2: `BEGIN;` and then:
   ```sql
   UPDATE accounts SET balance = balance - 1 WHERE owner = 'ben';
   ```
3. T1 now wants Ben's row, and waits for T2:
   ```sql
   UPDATE accounts SET balance = balance + 1 WHERE owner = 'ben';
   ```
4. T2 now wants Anna's row, and waits for T1:
   ```sql
   UPDATE accounts SET balance = balance + 1 WHERE owner = 'anna';
   ```
   **What you should see**, after about one second, in one of the terminals:
   ```text
   ERROR:  deadlock detected
   ```
   Postgres noticed the circle and stopped one of them. The other one continues.
5. Type `ROLLBACK;` in both.

The cure: **always touch rows in the same order**, for example sorted by name. Then there is no circle.

### 6.7 Pay once, even if the request comes twice

1. T1:
   ```sql
   CREATE TABLE payments (idem_key text PRIMARY KEY, owner text NOT NULL, amount int NOT NULL);
   ```
   `idem_key` is the idempotency key. `PRIMARY KEY` means that each key can exist only once.
2. The app creates a random key **before** its first try, for example `pay-7f3a`. Then it sends:
   ```sql
   INSERT INTO payments VALUES ('pay-7f3a', 'anna', 50) ON CONFLICT (idem_key) DO NOTHING;
   ```
   **What you should see**: `INSERT 0 1`. One row was added.
3. Now imagine a timeout. The app does not know whether it worked. It sends **exactly the same thing** again. Run the same command again.
   **What you should see**: `INSERT 0 0`. Zero rows were added. The database recognised the repeat.
4. Count with `SELECT * FROM payments;`. **What you should see**: one payment.

In a real app, the insert of the key and the change of the balance must be in **one transaction**. Otherwise a crash between them leaves a key without a payment.

### 6.8 Watch three nodes agree

This part uses a new, small cluster. Open a third terminal for it, or leave `psql` with `\q` in T1.

1. Create a folder and go there:
   ```bash
   mkdir -p ~/data-lab/etcd
   ```
   ```bash
   cd ~/data-lab/etcd
   ```
2. Create `compose.yaml` with `nano compose.yaml`:
   ```yaml
   services:
     etcd1:
       image: quay.io/coreos/etcd:v3.6.18
       environment:
         ETCD_NAME: etcd1
         ETCD_LISTEN_CLIENT_URLS: http://0.0.0.0:2379
         ETCD_ADVERTISE_CLIENT_URLS: http://etcd1:2379
         ETCD_LISTEN_PEER_URLS: http://0.0.0.0:2380
         ETCD_INITIAL_ADVERTISE_PEER_URLS: http://etcd1:2380
         ETCD_INITIAL_CLUSTER: etcd1=http://etcd1:2380,etcd2=http://etcd2:2380,etcd3=http://etcd3:2380
     etcd2:
       image: quay.io/coreos/etcd:v3.6.18
       environment:
         ETCD_NAME: etcd2
         ETCD_LISTEN_CLIENT_URLS: http://0.0.0.0:2379
         ETCD_ADVERTISE_CLIENT_URLS: http://etcd2:2379
         ETCD_LISTEN_PEER_URLS: http://0.0.0.0:2380
         ETCD_INITIAL_ADVERTISE_PEER_URLS: http://etcd2:2380
         ETCD_INITIAL_CLUSTER: etcd1=http://etcd1:2380,etcd2=http://etcd2:2380,etcd3=http://etcd3:2380
     etcd3:
       image: quay.io/coreos/etcd:v3.6.18
       environment:
         ETCD_NAME: etcd3
         ETCD_LISTEN_CLIENT_URLS: http://0.0.0.0:2379
         ETCD_ADVERTISE_CLIENT_URLS: http://etcd3:2379
         ETCD_LISTEN_PEER_URLS: http://0.0.0.0:2380
         ETCD_INITIAL_ADVERTISE_PEER_URLS: http://etcd3:2380
         ETCD_INITIAL_CLUSTER: etcd1=http://etcd1:2380,etcd2=http://etcd2:2380,etcd3=http://etcd3:2380
   ```
   The three blocks are the same, except for the number. Here is one of them, line by line:

   | Line | Meaning |
   | :--- | :--- |
   | `image` | The etcd program |
   | `ETCD_NAME` | The name of this node |
   | `ETCD_LISTEN_CLIENT_URLS` | Port 2379: here clients ask questions |
   | `ETCD_ADVERTISE_CLIENT_URLS` | The address that this node tells to clients |
   | `ETCD_LISTEN_PEER_URLS` | Port 2380: here the nodes talk to each other |
   | `ETCD_INITIAL_ADVERTISE_PEER_URLS` | The address that this node tells to the other nodes |
   | `ETCD_INITIAL_CLUSTER` | The full list of members. It must be the same everywhere |

3. Start all three:
   ```bash
   docker compose up -d
   ```
   **If a node stops at once**: read `docker compose logs etcd1`. The most common reason is a typing mistake in `ETCD_INITIAL_CLUSTER`. After you repair it, run `docker compose down -v`, and then start again. The old, half-finished cluster must go first.
4. Ask who the leader is:
   ```bash
   docker compose exec etcd1 etcdctl endpoint status --cluster -w table
   ```
   **What you should see**: a table with three lines. Look at the column `IS LEADER`. Exactly one line says `true`. Also look at `RAFT TERM`. All three show the same round number. The table is wide, so make the window wide too.
   If you see an error, the nodes have not chosen a leader yet. Wait a few seconds and try again.
5. Write a value on node 1 and read it on node 2:
   ```bash
   docker compose exec etcd1 etcdctl put color blue
   ```
   ```bash
   docker compose exec etcd2 etcdctl get color
   ```
   **What you should see**: `OK`, and then `color` and `blue`.
6. Stop one node:
   ```bash
   docker compose stop etcd3
   ```
7. Write again:
   ```bash
   docker compose exec etcd1 etcdctl put color green
   ```
   **What you should see**: `OK`. Two of three is still a majority. If etcd3 was the leader, there may be a short pause for the election.
8. Stop a second node:
   ```bash
   docker compose stop etcd2
   ```
9. Try to write, and then to read:
   ```bash
   docker compose exec etcd1 etcdctl put color red
   ```
   ```bash
   docker compose exec etcd1 etcdctl get color
   ```
   **What you should see**: both fail after some seconds with `context deadline exceeded` or a message about a missing leader. The node is alive and has the data. But it is alone, and it refuses to guess. This is "CP" from section 3.7.
10. Ask in another way: "Give me what *you* have, even if it is old."
    ```bash
    docker compose exec etcd1 etcdctl get color --consistency=s
    ```
    **What you should see**: `green`. The `s` stands for serializable. In etcd, that means "read only from this node". You now chose an answer that may be old over no answer at all.
11. Start the others again:
    ```bash
    docker compose start etcd2 etcd3
    ```
    After some seconds, writing works again. Nobody had to repair anything.
12. Remove the three nodes. The exercises do not need them:
    ```bash
    docker compose down -v
    ```

### 6.9 Clean up the database, at the very end

**Do the exercises in Sections 10 and 12 first.** They use the database `pg-tx`. To pause, use `docker stop pg-tx`. To continue, use `docker start pg-tx`.

⚠️ When you have finished everything, this deletes the practice data. Type `\q` in both terminals, then:

```bash
docker rm -f -v pg-tx
```

---

## 7. Configuration and Code Line by Line

### 7.1 A safe payment, step by step

This is how a careful app handles a payment. It is SQL with comments.

```sql
BEGIN;

INSERT INTO payments (idem_key, owner, amount)
VALUES ('pay-7f3a', 'anna', 50)
ON CONFLICT (idem_key) DO NOTHING;

-- The app checks: was one row added?
--   No:  this is a repeat. ROLLBACK, and answer: this payment is already done.
--   Yes: go on.

UPDATE accounts SET balance = balance - 50 WHERE owner = 'anna';

COMMIT;
```

| Part | Why it is there |
| :--- | :--- |
| `BEGIN` and `COMMIT` | The key and the balance change together, or not at all |
| `ON CONFLICT ... DO NOTHING` | A repeat does not cause a second row |
| The check in the app | Only the first request may change the balance |
| `balance - 50` | The database calculates, so there is no lost update |
| `CHECK (balance >= 0)` from 6.1 | If there is not enough money, everything is undone, also the key |

### 7.2 What the client must do

```text
1. Create a key.                          key = pay-7f3a
2. SAVE the key, before sending.          (so that a restart does not forget it)
3. Send the request with the key.
4. Answer "OK"        → done.
   Answer "refused"   → done, tell the user.
   Timeout / no answer → wait a little, go to 3 with the SAME key.
5. After some tries: stop. Say "We are checking your payment", not "Failed".
```

Two mistakes are very common:

- A **new key** for every try. Then the key is useless.
- The same key for a **different amount**. The server should compare the content, and refuse if it does not fit.

### 7.3 "Unclear commit"

There is one more moment that surprises people. Your app sends `COMMIT`. Then the connection breaks. Is it committed?

You do not know. This is the timeout from section 3.4 again, inside the database this time. Do not run the transaction again blindly. **First look for the key.** If the row with `pay-7f3a` exists, it worked. If not, try again with the same key. In fact you can always repeat safely, because the key protects you.

---

## 8. What Can You Change?

| Setting | Effect | Take care |
| :--- | :--- | :--- |
| `BEGIN ISOLATION LEVEL ...` | The level for one transaction | The app must repeat on error 40001 |
| `default_transaction_isolation` | The level for everything | Test all apps first |
| `lock_timeout` | Give up waiting for a lock after some time | Very useful for changes to tables in production |
| `statement_timeout` | Stop commands that take too long | A backup or report may need more |
| `idle_in_transaction_session_timeout` | End sessions that forgot to finish | Protects against growing tables |
| `deadlock_timeout` | How long to wait before looking for a circle. The default is 1 second | Rarely changed |
| Number of etcd nodes | 3 or 5 | Always odd. 7 is rarely useful, because writes get slower |

**A useful habit** before you change a table in production:

```sql
SET lock_timeout = '3s';
```

If the change cannot get its lock within 3 seconds, it gives up. Without this, your waiting command blocks everybody who comes after it, and the shop stands still.

---

## 9. Troubleshooting: Three Stories

### Story 1: "The site hangs, but the database has no load"

1. **Symptom**: pages load forever. CPU is at 5%.
2. **Gather**: who is waiting for whom?
   ```sql
   SELECT pid, state, wait_event_type, pg_blocking_pids(pid) AS blocked_by, left(query, 60) AS query
   FROM pg_stat_activity WHERE state <> 'idle';
   ```
   `pid` is the number of a session. `blocked_by` shows who is in its way.
   You see twenty sessions that are blocked by session 4711. Its state is `idle in transaction`.
3. **Cause**: a colleague opened `psql`, typed `BEGIN;` and an `UPDATE`, and went to lunch.
4. **Fix**: ask the colleague to type `COMMIT` or `ROLLBACK`. If nobody answers, end that session. ⚠️ Its unfinished work is undone:
   ```sql
   SELECT pg_terminate_backend(4711);
   ```
5. **Prevention**: set `idle_in_transaction_session_timeout`.

### Story 2: "could not serialize access" appears in the log every day

1. **Symptom**: a new service writes 200 such errors per day. Somebody asks to restore a backup.
2. **Think**: nothing is broken. The service uses Serializable, and the database refuses risky combinations.
3. **Gather**: does the service try again after error `40001`? In the code there is no repeat. The users see an error page.
4. **Fix**: repeat the *whole* transaction, up to three times or so, with a short random pause (Lesson 0032).
5. **If there are thousands of errors**: make transactions shorter. Never wait for a user or for another service inside a transaction.

### Story 3: "The job ran twice"

1. **Symptom**: every customer received the monthly invoice twice.
2. **Gather**: two workers share a lock with 60 seconds of life. The log of worker 1 has a hole of 90 seconds. Its machine was overloaded.
3. **Cause**: a pause (section 3.6). The lock expired, worker 2 started, and then worker 1 woke up and continued.
4. **Fix**: not a longer lock. That only makes it rarer. Give every invoice a key such as `customer-42/2026-11`, with a UNIQUE rule. The second try is then refused by the database.
5. **Remember**: a lock with a time limit makes double work *rare*. A unique key makes it *harmless*.

### If you see X, look at Y

| What you see | Where to look |
| :--- | :--- |
| `current transaction is aborted, commands ignored` | An earlier command failed. Type `ROLLBACK;` and look for the first error |
| `deadlock detected` | Two places in the code touch the same rows in a different order |
| `duplicate key value violates unique constraint` | Often good news: the rule stopped a double entry |
| etcd: `context deadline exceeded` | No majority, or a very slow disk |
| Times in logs go backwards | Clock problems. Check NTP with `chronyc tracking` or `timedatectl` |
| Numbers in one report do not fit together | Run the report in one Repeatable Read transaction |

---

## 10. Key Callouts

### ⚠️ Exam Alert

- The default isolation level in Postgres is Read Committed.
- Write skew is prevented only by Serializable, or by locking all rows that matter.
- Error code `40001` means: repeat the whole transaction.
- etcd needs `(n / 2) + 1` nodes, rounded down before the plus. For 3 it is 2, for 5 it is 3.
- "C" in CAP is not the "C" in ACID.
- **Serializable** is about whole transactions. **Linearizable** is about seeing the newest value. (etcd uses the word serializable for a fast local read. Same word, different meaning.)

### 🧠 Retrieval Practice

1. What five stories can hide behind one timeout?
2. Why did Repeatable Read not stop the two administrators in 6.5?
3. Why does the lonely etcd node refuse to answer, although it has the data?

### ⚡ Common Mistake

"Check first, then write", without protection: `SELECT` to see if a user name is free, then `INSERT`. Between the two, somebody else can be faster. Almost everybody writes this once. Let the database hold the rule (`UNIQUE`), and handle the error.

### 📋 Key Concept

**You cannot make the network deliver exactly once. You can make a repeat harmless.** This one idea solves more problems than any lock. It is the reason for idempotency keys. You need it again in Lessons 0031 and 0032.

### 💡 Pro Tip

When you review an app, ask one question for every request that changes something: "What happens if this arrives twice?" If the answer is a long silence, you have found next month's incident.

### 🔬 Hands-On Exercise

Prove that `CHECK` and a transaction protect each other. You need the tables `accounts` (6.1) and `payments` (6.7). In T1:

1. Type `BEGIN;`.
2. Insert a payment with the key `pay-big`, for Anna, with the amount 500.
3. Run `UPDATE accounts SET balance = balance - 500 WHERE owner = 'anna';`.
   **What you should see**: `ERROR: new row for relation "accounts" violates check constraint`.
4. Type `COMMIT;`.
   **What you should see**: `ROLLBACK`. The database does not commit a broken transaction.
5. Look at both tables. **What you should see**: no payment `pay-big`, and an unchanged balance. All or nothing.

---

## 11. Cheat Sheet

| Goal | Command |
| :--- | :--- |
| Start, finish, undo | `BEGIN;` `COMMIT;` `ROLLBACK;` |
| Stricter level | `BEGIN ISOLATION LEVEL SERIALIZABLE;` |
| Lock rows | `SELECT ... FOR UPDATE;` |
| Give up quickly | `SET lock_timeout = '3s';` |
| Add only once | `INSERT ... ON CONFLICT (key) DO NOTHING;` |
| Who blocks whom? | `SELECT pid, pg_blocking_pids(pid) FROM pg_stat_activity;` |
| Who is the etcd leader? | `etcdctl endpoint status --cluster -w table` |
| Read from this etcd node only | `etcdctl get KEY --consistency=s` |

| psql prompt | Meaning |
| :--- | :--- |
| `postgres=#` | Normal |
| `postgres=*#` | Inside a transaction. Do not forget to finish |
| `postgres=!#` | The transaction is broken. Type `ROLLBACK;` |

| Idea | One sentence |
| :--- | :--- |
| Lost update | Two people overwrite each other |
| Write skew | Two people break a rule together, in different rows |
| Timeout | "I do not know" |
| Fencing token | A growing number that stops old lock owners |
| Linearizable | Looks like one copy |
| Consensus | More than half agree, and it is final |
| Serializable or linearizable | Many rows as if one after the other; one value always fresh |
| CAP | When the network is broken: fresh or reachable? |
| Lamport timestamp | A counter that always jumps to the highest number seen |
| 2PC | Everybody must say yes. The coordinator is the weak point |
| etcd, ZooKeeper | Small, slow facts: who leads, who is alive, who has the lock |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Explain atomicity with an example from daily life.
2. What is the difference between a lost update and write skew?
3. Why should you use a monotonic clock to measure how long a request took?
4. Why does etcd stop accepting writes when 2 of 3 nodes are gone?
5. (Section 3.17) In a two-phase commit, a database has said "yes". Then the coordinator dies. Why can the database neither commit nor undo?

### B. Command Practice (predict before running)

1. T1 runs `BEGIN;` and `UPDATE accounts SET balance = 0 WHERE owner = 'anna';` without a commit. T2 runs `SELECT balance FROM accounts WHERE owner = 'anna';`. Does T2 wait? What does it see?
2. In the same situation, T2 runs an `UPDATE` on Anna's row. What happens?
3. You run the `INSERT ... ON CONFLICT DO NOTHING` from 6.7 five times. How many rows are in the table?

### C. Output Reading

```text
 pid  |        state        | blocked_by |           query
------+---------------------+------------+---------------------------------
 8101 | active              | {8100}     | UPDATE stock SET qty = qty - 1
 8102 | active              | {8101}     | UPDATE stock SET qty = qty - 1
 8100 | idle in transaction | {}         | UPDATE stock SET qty = 40 WHERE
```

1. Which session is the origin of the problem?
2. What is it doing right now?
3. What two choices do you have?

### D. Troubleshooting Scenario

A customer clicks "Pay". After 10 seconds, the app shows "Payment failed, please try again". The customer clicks again. The bank statement shows two payments.

- **Hint 1**: Was "failed" a true sentence?
- **Hint 2**: What could connect the two clicks?

### E. Practical Challenge

A cinema sells seats. Design it so that no seat is sold twice. Use the database from the lab.

1. Create a table `tickets` with a show and a seat, and one rule that makes a double sale impossible.
2. Try to sell the same seat from T1 and T2 at the same time, both inside a transaction.
3. Describe what T2 sees before and after T1 commits.

### F. Competency Checklist

- [ ] I can explain ACID in four sentences.
- [ ] I have produced a lost update and repaired it in three ways.
- [ ] I can explain why write skew is hard to see.
- [ ] I know what an app must do after error `40001`.
- [ ] I never read a timeout as "it did not happen".
- [ ] I can explain CP and AP with the etcd lab.
- [ ] I can design a request that may arrive twice without harm.

### Multiple-Choice Assessment

#### Question 1
Your request to a payment service timed out. What do you know?
- A) The payment was not made.
- B) The payment was made.
- C) Nothing certain. It may have been made, or not.
- D) The service is down.

#### Question 2
An app reads a number, adds 1 in its own code, and writes the result. Which change fixes the lost update with the least effort?
- A) A faster server
- B) `UPDATE t SET n = n + 1`
- C) Reading twice
- D) A second follower

#### Question 3
A cluster of 5 etcd nodes is split by a network problem into groups of 3 and 2. What happens?
- A) Both groups accept writes.
- B) Only the group of 3 accepts writes.
- C) Nobody accepts writes.
- D) Only the group with the oldest node accepts writes.

#### Question 4
The log shows `could not serialize access`. What is the right reaction of the app?
- A) Restore a backup.
- B) Ignore it and continue with the next command.
- C) Roll back and repeat the whole transaction, a limited number of times.
- D) Switch to a different database.

---

## Answer Key

### Section A
1. Example: exchanging a house for money at the notary. Either both sides receive what they were promised, or the contract does not happen. Nobody ends up with only half.
2. In a lost update, both change the **same** row, and one change disappears. In write skew, they change **different** rows. No change disappears, but together they break a rule.
3. The time-of-day clock can jump when it is corrected. A request could then seem to take minus two seconds. The monotonic clock only goes forward.
4. One of three is not a majority. The missing two could have decided something else. By refusing, etcd makes sure that there are never two truths.
5. If it commits, another database may have said no. If it undoes, another one may already have committed. Only the coordinator knows. So it waits, and keeps its locks.

### Section B
1. T2 does not wait. It sees the old, committed value. In Postgres, readers do not wait for writers.
2. T2 waits until T1 commits or rolls back. Two writers of one row must go one after the other.
3. One.

### Section C
1. 8100. Follow the chain: 8102 waits for 8101, and 8101 waits for 8100. Session 8100 waits for nobody.
2. Nothing. `idle in transaction` means that it started a transaction, and now waits for its user or its program. The query shown is its last one.
3. Let the owner finish it with `COMMIT` or `ROLLBACK`, or end the session with `pg_terminate_backend(8100)`, which undoes its work.

### Section D
"Failed" was not true. The app only knew that it had received no answer. The first payment went through, but the answer was lost or late. The fix is one idempotency key per *purchase*, created when the payment page opens, and used for every click and every automatic repeat. Also change the text: "We are checking your payment." Then ask the bank for the status of this key.

### Section E

```sql
CREATE TABLE tickets (show text, seat text, buyer text NOT NULL, PRIMARY KEY (show, seat));
```

The primary key over two columns means: each pair of show and seat can exist only once.

1. T1: `BEGIN;` and `INSERT INTO tickets VALUES ('fri-20', 'A7', 'anna');`
2. T2: `BEGIN;` and `INSERT INTO tickets VALUES ('fri-20', 'A7', 'ben');`. T2 **waits**. The database does not know yet whether T1 will commit.
3. T1 commits. T2 gets `duplicate key value violates unique constraint`. If T1 had rolled back, T2 would have got the seat.

### Multiple-Choice Answers

**Question 1: C**
- **Why C is right**: the question or the answer may be lost. From outside, both look the same.
- **Why A is wrong**: this belief causes double payments.
- **Why B is wrong**: the request may never have arrived.
- **Why D is wrong**: it may be healthy, and only the network or this one request is slow.

**Question 2: B**
- **Why B is right**: reading and writing become one step inside the database.
- **Why A is wrong**: the race becomes rarer, but it does not disappear.
- **Why C is wrong**: somebody can still write after your second read.
- **Why D is wrong**: followers do not change how writes collide on the leader.

**Question 3: B**
- **Why B is right**: 3 of 5 is a majority.
- **Why A is wrong**: that would be split brain. The voting rule makes it impossible.
- **Why C is wrong**: there is still a majority on one side.
- **Why D is wrong**: age does not matter, only the number of votes.

**Question 4: C**
- **Why C is right**: the error means "try again". The second try usually works. The limit protects you from endless loops.
- **Why A is wrong**: no data is damaged.
- **Why B is wrong**: the transaction is already broken. All its commands are refused.
- **Why D is wrong**: this is a protection, not a defect.

---

## Where to go next

Go to **Lesson 0031: Batch and Stream Processing**. There, services no longer ask each other directly. They send messages. You will need the idea "a repeat must be harmless" on the first page.

## Further reading

- Martin Kleppmann, *Designing Data-Intensive Applications*, 1st edition (2017), Chapter 7 "Transactions", Chapter 8 "The Trouble with Distributed Systems" and Chapter 9 "Consistency and Consensus".
- PostgreSQL documentation, "Transaction Isolation": `https://www.postgresql.org/docs/current/transaction-iso.html`
- etcd documentation, "Failure modes": `https://etcd.io/docs/v3.6/op-guide/failures/`
