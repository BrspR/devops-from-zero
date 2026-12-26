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

A, D and I are the work of the database. C is mostly your work.

"I" is the difficult one. Perfect isolation is slow, so databases offer several levels. That is the next topic.

### 3.2 What can go wrong at the same time?

Here are the classic problems. Each has a story. You will create the most important ones in the lab.

**Dirty read.** You read a value that somebody has not committed yet. Then they undo it. You used a value that never existed. Postgres never allows this.

**Non-repeatable read.** You read a balance: 100. You read it again in the same transaction: 50. Somebody changed it in between. For a long report, this means that the numbers do not fit together.

**Lost update.** Two people read "100". One adds 10 and writes 110. The other adds 20 and writes 120. The correct result is 130. The first change was overwritten silently.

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
> - **Names differ between databases.** "Repeatable Read" in MySQL is not the same as in Postgres. "Serializable" in some older products is only a snapshot. Read the documentation of *your* database.
> - **How is Serializable built?** There are three ways. *One after the other*: a single thread does all transactions. It is fast when everything is in memory and every transaction is short. Redis scripts work like this. *Two-phase locking*: readers block writers and writers block readers. It is correct, but slow under load. *Serializable snapshot isolation*: everyone works with a snapshot, and the database checks at the end if the result could be wrong. Postgres uses this one.
> - **Long transactions are harmful in Postgres.** While one stays open, VACUUM cannot remove versions that this transaction might still need. The table grows. A session in the state `idle in transaction` for hours is a common cause of a slow database.
> - **Transactions over several systems.** There is a protocol called **two-phase commit**. First everybody says "I am ready and I promise". Then the coordinator says "commit". If the coordinator dies between the two steps, the others must wait and keep their locks. This is why many teams avoid it, and use an outbox table instead (Lesson 0031).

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

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Explain atomicity with an example from daily life.
2. What is the difference between a lost update and write skew?
3. Why should you use a monotonic clock to measure how long a request took?
4. Why does etcd stop accepting writes when 2 of 3 nodes are gone?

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
