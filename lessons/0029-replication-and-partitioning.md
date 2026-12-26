# Lesson 0029: Replication and Partitioning

> Part 2 of 4 about data systems (0028–0031). In the lab you will build a real copy of a database, make it fall behind, kill the leader and lose a write on purpose. All of it happens on your laptop.

## Before you start

**After this lesson you will be able to:**

- Explain why we keep copies of data, and why copies are never perfectly equal at every moment.
- Set up a Postgres leader and a follower with Docker.
- Recognise the strange things users see when a copy is late.
- Explain what happens in a failover, and what "split brain" means.
- Calculate a quorum.
- Explain how big data is split over many machines, and what a hot spot is.
- Describe in plain words what CloudNativePG does for you in Kubernetes.

**Read these lessons first:**

- Lesson 0028: you need the write-ahead log (WAL) from section 3.5.
- Lesson 0003 (Docker): containers, networks and volumes.
- Lesson 0015 mentions StatefulSets and CloudNativePG. It helps, but it is not required.

**A plan for several sittings**

| Sitting | Read | Then do |
| :--- | :--- | :--- |
| First | Sections 1, 2, and 3.1 to 3.4 | 6.1 to 6.7: a copy, a disaster, and split brain |
| Second | 3.5 to 3.9 | 6.8 and 6.9: splitting data |
| Third | 3.10, and Sections 4, 5 and 7 to 9 | The exercises |

Do not run the clean-up in 6.10 between the first and the second sitting. If you restarted your laptop, continue with `docker start pg-replica`.

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| Replication | Keeping the same data on several machines |
| Replica | One copy of the data |
| Leader (primary) | The copy that accepts changes |
| Follower (standby, replica) | A copy that receives the changes from the leader |
| Synchronous | The leader waits until the follower has the change |
| Asynchronous | The leader does not wait |
| Replication lag | How far a follower is behind |
| Eventual consistency | "If nobody writes for a moment, all copies become equal" |
| Failover | A follower takes over because the leader is dead |
| Switchover | A planned change of the leader, when everything is healthy |
| Split brain | Two machines both believe that they are the leader |
| Quorum | Enough votes to decide, usually more than half |
| Partition (shard) | One piece of the data, when the data is split |
| Hot spot | One partition gets much more work than the others |
| Rebalancing | Moving pieces so that the machines have equal work again |

---

## 1. What Is It?

### Two different ideas

People often mix up these two words. Look at a library.

- **Replication**: the library buys three copies of the same popular book. If one is lost, two are left. Three people can read at the same time.
- **Partitioning**: the encyclopedia is too thick for one book. So it is split: A–F, G–M, N–Z. Each volume holds a **different** part.

```text
REPLICATION: the same data, several times       PARTITIONING: different data, split up

 ┌───────┐   ┌───────┐   ┌───────┐               ┌───────┐   ┌───────┐   ┌───────┐
 │ A – Z │   │ A – Z │   │ A – Z │               │ A – F │   │ G – M │   │ N – Z │
 └───────┘   └───────┘   └───────┘               └───────┘   └───────┘   └───────┘
  node 1      node 2      node 3                  node 1      node 2      node 3
```

**In words**: on the left, every machine has everything. If one dies, the data is still there. On the right, every machine has one third. If one dies, its third is gone. That is why big systems do **both**: they split the data, and then keep several copies of each piece.

A **node** is one machine, or one running copy of the database.

### A small example

A shop has one database. It dies on a Saturday. The shop is closed until somebody restores the backup.

The same shop with one leader and two followers: the leader dies. A follower takes over within a minute. Most customers notice a short pause.

The second shop has a new problem, though. For a short time, the follower may not know the very last orders. This lesson is about that problem.

---

## 2. Why Do We Use It?

### Why copies?

1. **Survive a failure.** A machine may die, and the service goes on.
2. **Read more.** Ten followers can answer ten times as many read questions.
3. **Be close to the user.** A copy in Asia answers people in Asia faster.

### Why split?

1. **The data does not fit** on one machine.
2. **Too many writes** for one machine. Copies do not help here, because every copy must do every write.

That last sentence is important. Read it once more:

> **More followers give you more reading power. They do not give you more writing power.**

### What a copy is not

⚠️ **A replica is not a backup.** If somebody runs `DELETE FROM payments` on the leader, the followers delete everything too, a moment later. They are very obedient. A backup is a picture from the past. You need both (Lesson 0015).

### When should you not use it?

- A small internal tool can live with one database and a good backup.
- Do not split data because "we will be big one day". Splitting makes joins and changes much harder. One modern machine can carry far more than most people think. First add indexes, then a bigger machine, then followers for reading. Split last.

---

## 3. How Does It Work?

### 3.1 One leader, some followers

If data never changes, you copy it once and you are done. The whole difficulty is in the **changes**.

The most common solution: one node is the boss.

```mermaid
flowchart LR
    W["App: writes"] --> L["Leader"]
    L -- "stream of changes (WAL)" --> F1["Follower 1"]
    L -- "stream of changes (WAL)" --> F2["Follower 2"]
    R["App: reads"] --> F1
    R --> F2
    R --> L
```

**In words**: all changes go to the leader. The leader sends every change to the followers, in the same order. Reads can go to any node.

Why only one boss? Because then there is only one order of events. If two people change the same row, the leader decides who was first. The followers repeat the same order and get the same result.

In Postgres, the stream of changes is the **WAL**, the diary from Lesson 0028. The follower reads the leader's diary over the network and does the same work. This is called **streaming replication**.

### 3.2 To wait, or not to wait?

A customer pays. The leader writes the payment. When does it say "OK" to the customer?

```text
SYNCHRONOUS                              ASYNCHRONOUS
customer ─► leader ─► follower           customer ─► leader ─► "OK"
                      │                                  │
"OK" ◄──── leader ◄── "I have it"                        └─► follower (a moment later)
```

**In words**: on the left, the leader first waits for the follower. When the customer sees "OK", two machines have the payment. On the right, the leader says "OK" at once, and sends the change afterwards.

| | Synchronous | Asynchronous |
| :--- | :--- | :--- |
| The leader dies one second later | The payment is safe | The payment may be lost |
| Speed of a write | Slower: it includes a trip over the network | Fast |
| The follower dies | **Writes stop** and wait | Nothing happens |

Look at the last row. With one synchronous follower, you now need *two* healthy machines to accept a payment. So people often use a compromise: two or more followers, and the leader waits for **any one** of them. The others may be late.

Many systems run asynchronously, because it is fast and simple. That is a legitimate choice, if everyone knows that the last moments can be lost.

### 3.3 Lag: the follower is late

With asynchronous copies there is always a small delay, called **replication lag**. Normally it is a few milliseconds. It can grow to minutes, when the follower is weak, the network is slow, or somebody changes ten million rows at once.

What does a user see? Three strange things. All three have names.

**Strange thing 1: "My comment is gone!"**

You write a comment (it goes to the leader). The page reloads (it reads from a follower that is late). Your comment is missing. You write it again. Now it is there twice.

The guarantee that you want is called **read your own writes**. Common solutions:

- After a user changed something, read *their* data from the leader for a minute.
- Decide by page. In a shop, "My payments" always reads from the leader, because the customer has perhaps paid a second ago. The product catalogue can read from a follower.

**Strange thing 2: "It was there a second ago!"**

You load a page and see 5 comments (follower 1, up to date). You reload and see 4 (follower 2, late). Time seems to run backwards.

The guarantee that you want is called **monotonic reads**: once you have seen something, you will not see an older state. A common solution: each user always reads from the *same* follower.

**Strange thing 3: "She answered before he asked!"**

Tom asks: "Is the shop open?" Mia answers: "Yes, until six." A third person sees the answer first and the question later. This can happen when the question and the answer travel through different partitions.

The guarantee is called **consistent prefix reads**: whoever sees the answer also sees what came before. The solution: keep things that belong together in the same partition.

**Eventual consistency** is the weak promise behind all of this: "Stop writing, wait a while, and all copies will be equal." It does not say how long "a while" is.

### 3.4 Failover: the leader dies

```text
1. Notice    "The leader has not answered for 30 seconds."
2. Choose    "Follower 2 has the newest data. It becomes the leader."
3. Redirect  "Apps, please write to the new leader."
4. Clean up  "The old leader comes back. It must become a follower."
```

Each step has its own trap.

| Step | What can go wrong |
| :--- | :--- |
| Notice | Too impatient: the leader was only slow, and you caused a failover for nothing. Too patient: the shop is closed for longer |
| Choose | An asynchronous follower does not have the last writes. They are lost |
| Redirect | Some apps still talk to the old leader |
| Clean up | The old leader wakes up and **still believes that it is the boss** |

The last trap is the worst one. It is called **split brain**. Two nodes accept writes. The same order number is given to two different customers. Afterwards nobody can say which data is right.

The protection is called **fencing**: make sure that the old leader *cannot* write any more, before the new one starts. For example, switch it off, or cut its network connection.

A **switchover** is the friendly version. Everything is healthy, and you want to update a machine. The leader stops accepting writes, waits until the follower has everything, and hands over. Nothing is lost.

👉 **You can go to the lab now: 6.1 to 6.7.** Come back here afterwards.

### 3.5 Votes: why three is better than two

Imagine two nodes, and the cable between them breaks. Each one thinks: "The other one is dead. I must take over." That is split brain.

Now imagine three nodes. The cable to one of them breaks. The two others can still talk. They are two of three, so they are the majority, and they decide. The single one knows: "I am alone. I am not the majority. I must be quiet."

**A quorum is more than half.**

| Nodes | Needed for a majority | Nodes that may die |
| :--- | :--- | :--- |
| 1 | 1 | 0 |
| 2 | 2 | **0** |
| 3 | 2 | 1 |
| 4 | 3 | **1** |
| 5 | 3 | 2 |

Look at 2 and 4. An even number costs more and does not help more. That is why you see 3 or 5 nodes everywhere: in etcd (Lesson 0005) and in many databases. How the nodes agree is the topic of Lesson 0030.

### 3.6 Several leaders, or none

There are two other designs. You should recognise them.

**Several leaders (multi-leader).** For example, one leader in Europe and one in America. Everybody writes to the near one. The leaders exchange their changes later.

- *Good*: fast for everybody. If one region is cut off, the other goes on.
- *Bad*: **conflicts**. Two people change the same title at the same moment, one on each side. Who wins? A simple rule is "the last one wins". But clocks are never exactly equal, and the other person's work disappears silently.

You may know this design from shared notes. Two people edit the same shopping list on two phones in a lift, without a network. Each phone accepts the change at once. Later the phones must agree on one list.

**No leader (leaderless).** The client sends every write to several nodes, and reads from several nodes. Cassandra and ScyllaDB work like this.

```text
n = 3 copies.  Write to w = 2.  Read from r = 2.

 write "blue":   node 1 ✔    node 2 ✔    node 3 ✘ (asleep)
 read:                       node 2: blue (new)    node 3: green (old)
                             ─────────────────────────────────────────
                             take the one with the newer version: blue
```

**In words**: two nodes got the new value. We read from two nodes. Two and two are four, but there are only three nodes. So **at least one node is in both groups**, and it has the new value.

The rule is: **w + r > n**. The groups for writing and reading must overlap.

The old node 3 is repaired in two ways. When a reader notices the old value, it writes the new one back (**read repair**). A background job also compares the nodes now and then (**anti-entropy**).

> #### 🔎 Going deeper (optional, skip on first read)
>
> - **Quorums are not magic.** The rule w + r > n does not protect you from everything. Two writes at the same time can end in a different order on different nodes. A write that reached only one node "failed", but it is not taken back there. A read may see it.
> - **Sloppy quorum and hinted handoff.** If the right nodes cannot be reached, some systems let other nodes accept the write for a while. They deliver it later. This is good for availability, but w + r > n does not promise fresh data any more.
> - **What travels from leader to follower?** There are several ways. *Statements*: send the SQL. This is risky, because `now()` or `random()` give different results on each side. *Physical WAL*: send the byte changes. It is exact, but leader and follower need the same major version. *Logical*: send "row 7 now has these values". This works between different versions, so it is useful for upgrades and for sending changes to other systems (Lesson 0031).
> - **Starting a new follower without stopping the leader.** Take a snapshot, and remember the diary position at which it was taken. Copy it to the new machine. Then ask the leader for everything after that position. You will do exactly this in the lab.

### 3.7 Splitting data: how do we choose the pieces?

Every row has a **partition key**, for example the customer number. The key decides which partition the row goes to. There are two main ways.

**By range**: 1–1000 here, 1001–2000 there. Like the volumes of an encyclopedia.

- *Good*: neighbours stay together. "All orders of March" is one place.
- *Bad*: if the key is the time, **all new rows go to the last partition**. One machine sweats, the others sleep.

**By hash**: a hash function turns the key into a number that looks random. The same key always gives the same number. That number chooses the partition.

- *Good*: the rows are spread evenly.
- *Bad*: neighbours are torn apart. "All orders of March" must ask every partition.

```text
key: customer 4242 ──► hash ──► 2847391 ──► partition 3
key: customer 4243 ──► hash ──► 90215   ──► partition 0      (a neighbour, but far away)
```

**In words**: two customers with neighbouring numbers land in different partitions. That is the purpose of the hash.

**Hot spots.** Even a good hash does not help if *one key* is extremely popular. All orders of one giant shop have the same shop number, so they all go to the same partition. The database cannot repair this alone. A common trick: add a small number to the hot key, such as `shop9-0` to `shop9-9`. Now there are ten keys. The price: a reader must ask all ten and add up the answers.

### 3.8 Adding a machine: rebalancing

You have 3 machines and buy a fourth. Some data must move. How much?

The first formula that people think of is: *hash modulo number of machines*. (Modulo is the rest after a division: 7 modulo 3 is 1.) **This is a trap.** When 3 becomes 4, almost every rest changes. About three quarters of all data must move, and only one quarter would be necessary. You will measure this in the lab.

The usual solution: make **many more partitions than machines** from the start, for example 1,000 partitions on 3 machines. A key never changes its partition. Only whole partitions move to another machine.

```text
before:  machine A: p1 p2 p3 p4   machine B: p5 p6 p7 p8   machine C: p9 p10 p11 p12
after:   machine A: p1 p2 p3      machine B: p5 p6 p7      machine C: p9 p10 p11
         machine D: p4 p8 p12     ← the new one took one from each
```

**In words**: the new machine takes a few partitions from each old one. All the others stay where they are.

Moving data uses the network and the disks. If it starts by itself at a bad moment, it can make a slow system slower. So many teams let the system *suggest* a move and let a person say yes.

### 3.9 Finding the right partition

A client wants customer 4242. Which machine should it ask? There are three ways:

1. **Ask any machine.** If it does not have the data, it passes the question on.
2. **Ask a router** in front of the machines. The router knows the map.
3. **The client knows the map** and goes straight to the right machine.

In all three cases, somebody must keep the map up to date. Some systems use an extra service for this, such as ZooKeeper or etcd.

And what if you search by something else, for example by e-mail, while the data is split by customer number? Then nobody knows where to look. The question goes to **all** partitions, and the answers are collected. This is called **scatter and gather**. It works, but the slowest partition decides the speed (remember p99 from Lesson 0028).

👉 **Now try 6.8 and 6.9.**

### 3.10 In Kubernetes: what CloudNativePG does for you

**CloudNativePG** (CNPG) is an **operator** for Postgres. An operator is a program inside Kubernetes that does the work of a specialist, day and night (Lesson 0005). Here is how the words of this lesson fit:

| This lesson | In CloudNativePG |
| :--- | :--- |
| Leader and followers | `instances: 3` gives one primary and two replicas |
| "Where is the leader?" | The Service `NAME-rw` always points to the primary |
| Reading from followers | The Service `NAME-ro` points to the replicas |
| Failover | The operator notices a dead primary and promotes the replica with the newest data |
| Switchover | `kubectl cnpg promote CLUSTER POD`, before you repair a node |
| Old leader comes back | It is brought back in line and joins as a replica |
| Sync or async | Asynchronous by default. Synchronous is a setting |
| Splitting (sharding) | **Not included.** Each cluster has one leader |

Your app does not need to know which Pod is the leader. It connects to `NAME-rw`. During a failover the connection breaks for a moment. **So your app must be able to connect again.** Test that.

---

## 4. Decision Tree

```text
What hurts?
│
├── "If this machine dies, we are closed" ───► replication, with failover
├── "Too many reads" ────────────────────────► first indexes, then followers for reading
├── "Too many writes, one machine is full"
│     ├── Is the query or index bad? ────────► repair that first
│     ├── Is a bigger machine possible? ─────► often the cheapest answer
│     └── Still too much ────────────────────► partitioning
├── "Somebody deleted the wrong rows" ───────► a BACKUP. Copies do not help
└── "Old data makes the table huge" ─────────► partition by time, drop old months

Synchronous or asynchronous?
│
├── May we lose the last second in a disaster?
│     ├── Yes (comments, statistics) ────────► asynchronous
│     └── No (payments) ─────────────────────► synchronous, with at least 2 followers
└── Are the copies on different continents? ─► asynchronous, or every write is slow

Can this read go to a follower?
│
├── The user must see their own last change ─► leader
├── It decides about money or stock ─────────► leader
└── Lists, search, reports ──────────────────► follower
```

---

## 5. Tradeoffs

| Design | Strong side | Weak side | You meet it in |
| :--- | :--- | :--- | :--- |
| Single leader | Simple, no conflicts | Writes depend on one node; failover needed | PostgreSQL, MySQL, MongoDB |
| Multi-leader | Writes in every region | Conflicts must be solved | Calendars, some multi-region setups |
| Leaderless | Goes on when nodes are missing, no failover | Harder to reason about, stale reads | Cassandra, ScyllaDB |

| Splitting | Good for | Bad for |
| :--- | :--- | :--- |
| By range | "From … to …" questions, deleting old months | New data all in one place |
| By hash | Even spread | Range questions |

There is a famous rule called the **CAP theorem**. In short: when the network between your nodes is broken, you must choose. Either some nodes refuse to answer (you stay correct), or they answer with possibly old data (you stay reachable). You cannot have both *in that moment*. When the network works, the rule does not force you to choose. Lesson 0030 explains what "correct" means here.

---

## 6. Hands-on: Build It and Break It

You need Docker and two terminals. The outputs are examples.

### 6.1 Start the leader

1. Create a network, so that the two databases can find each other by name:
   ```bash
   docker network create pg-net
   ```
2. Start the leader:
   ```bash
   docker run -d --name pg-primary --network pg-net -e POSTGRES_PASSWORD=practice-only postgres:17
   ```
3. Wait some seconds. Then create a user that is allowed to copy:
   ```bash
   docker exec pg-primary psql -U postgres -c "CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD 'practice-only'"
   ```
   **What you should see**: `CREATE ROLE`. If you see a connection error, the database is still starting. Wait ten seconds and try again.
4. Postgres has a guest list, the file `pg_hba.conf`. It says who may connect, and from where. Add one line to it:
   ```bash
   echo 'host replication replicator all scram-sha-256' | docker exec -i pg-primary tee -a /var/lib/postgresql/data/pg_hba.conf
   ```
   `tee -a` adds the text to the end of the file. The line means: over the network (`host`), for copying (`replication`), the user `replicator`, from any address (`all`), with a password (`scram-sha-256`).
   **What you should see**: the same line on your screen.
5. Ask Postgres to read the list again:
   ```bash
   docker exec pg-primary psql -U postgres -c "SELECT pg_reload_conf()"
   ```
   **What you should see**: `t`, which means true.

### 6.2 Create the follower

1. Create a disk for it:
   ```bash
   docker volume create pg-replica-data
   ```
2. Copy the whole leader, while it is running:
   ```bash
   docker run --rm --network pg-net --user postgres -e PGPASSWORD=practice-only -v pg-replica-data:/var/lib/postgresql/data postgres:17 pg_basebackup -h pg-primary -U replicator -D /var/lib/postgresql/data -R -C -S replica1 -P
   ```
   This is a long command. Piece by piece:

   | Part | Meaning |
   | :--- | :--- |
   | `--rm` | A helper container. It disappears when it is done |
   | `--user postgres` | Files get the right owner |
   | `-v pg-replica-data:...` | Write to the new disk |
   | `pg_basebackup` | The Postgres tool that copies a running database |
   | `-h pg-primary -U replicator` | From the leader, with the copy user |
   | `-D ...` | Put the files here |
   | `-R` | Also write down: "You are a follower, and this is your leader" |
   | `-C -S replica1` | Create a bookmark called `replica1` on the leader |
   | `-P` | Show progress |

   **What you should see**: a line that ends with `(100%), 1/1 tablespace`.

   The bookmark is a **replication slot**. The leader keeps all diary pages that this follower has not read yet. Remember the danger from Lesson 0028: if the follower never comes back, the diary grows until the disk is full.
3. Start the follower with this disk:
   ```bash
   docker run -d --name pg-replica --network pg-net -v pg-replica-data:/var/lib/postgresql/data postgres:17
   ```

**If something goes wrong.** This is the hardest step of the lab. Do not worry if it needs a second try.

| What you see | What to do |
| :--- | :--- |
| `directory ... exists but is not empty` | An earlier try left files. Run `docker volume rm pg-replica-data`, and begin again with step 1 |
| `replication slot "replica1" already exists` | The bookmark survived an earlier try. Run the long command again **without** `-C` |
| `no pg_hba.conf entry for replication connection` | Step 4 or 5 in 6.1 is missing |
| `pg-replica` stops at once, and `docker logs pg-replica` asks for a superuser password | The disk is empty, so the copy did not happen. Remove the container with `docker rm pg-replica`, and repeat step 2 |
| `volume is in use` | Remove the container first, with `docker rm -f pg-replica` |

### 6.3 Check that the copy works

1. Ask the leader who is listening:
   ```bash
   docker exec pg-primary psql -U postgres -c "SELECT application_name, state, sync_state, replay_lag FROM pg_stat_replication"
   ```
   **What you should see**:
   ```text
    application_name |   state   | sync_state | replay_lag
   ------------------+-----------+------------+------------
    walreceiver      | streaming | async      |
   (1 row)
   ```
   **How to read it**: one follower is connected. `streaming` means that it gets changes live. `async` means that the leader does not wait. An empty lag means that there is nothing to catch up.
   **If you see 0 rows**: the follower may still be starting. Wait ten seconds and ask again. If there are still 0 rows, run `docker logs --tail 20 pg-replica`. A message about `pg_hba.conf` means that step 4 in 6.1 is missing.
2. Open a session on the leader in terminal 1:
   ```bash
   docker exec -it pg-primary psql -U postgres
   ```
3. Open a session on the follower in terminal 2:
   ```bash
   docker exec -it pg-replica psql -U postgres
   ```
4. Ask both: "Are you a follower?"
   ```sql
   SELECT pg_is_in_recovery();
   ```
   **What you should see**: `f` (false) on the leader and `t` (true) on the follower. A follower is always "in recovery", because it keeps replaying the diary. **Always run this first when you do not know where you are.**
5. On the leader:
   ```sql
   CREATE TABLE comments (id int PRIMARY KEY, body text);
   ```
   ```sql
   INSERT INTO comments VALUES (1, 'first');
   ```
6. On the follower:
   ```sql
   SELECT * FROM comments;
   ```
   **What you should see**: the row is there. You copied nothing by hand.
7. Try to write on the follower:
   ```sql
   INSERT INTO comments VALUES (2, 'wrong place');
   ```
   **What you should see**: `ERROR: cannot execute INSERT in a read-only transaction`. In real life, this error means: "Your app is connected to a follower."

### 6.4 Make the follower late

1. On the follower, stop replaying the diary:
   ```sql
   SELECT pg_wal_replay_pause();
   ```
   The follower still receives the pages, but it does not apply them.
2. On the leader, write a comment:
   ```sql
   INSERT INTO comments VALUES (2, 'my new comment');
   ```
   **What you should see**: `INSERT 0 1`. The user sees "Saved".
3. On the follower, read:
   ```sql
   SELECT * FROM comments;
   ```
   **What you should see**: only `first`. This is strange thing 1: "My comment is gone!" Nothing is broken. The copy is late.
4. Let it catch up:
   ```sql
   SELECT pg_wal_replay_resume();
   ```
5. Read again on the follower. **What you should see**: both rows. This is eventual consistency.

### 6.5 Feel the price of waiting

1. On the leader, switch to synchronous:
   ```sql
   ALTER SYSTEM SET synchronous_standby_names = '*';
   ```
   ```sql
   SELECT pg_reload_conf();
   ```
   `'*'` means: wait for any one follower.
2. In terminal 2, leave `psql` with `\q`. Then stop the follower:
   ```bash
   docker stop pg-replica
   ```
3. On the leader, write:
   ```sql
   INSERT INTO comments VALUES (3, 'am I safe?');
   ```
   **What you should see**: nothing. The command hangs. The leader waits for a follower that does not exist.
4. Press `Ctrl+C`.
   **What you should see**:
   ```text
   WARNING:  canceling wait for synchronous replication due to user request
   DETAIL:  The transaction has already committed locally, but might not have been replicated to the standby.
   INSERT 0 1
   ```
   Read this slowly. The row **is saved** on the leader. Only the waiting was cancelled. An app that gives up waiting and tries again may save the payment twice. Lesson 0030 returns to this.
5. Switch back to asynchronous:
   ```sql
   ALTER SYSTEM RESET synchronous_standby_names;
   ```
   ```sql
   SELECT pg_reload_conf();
   ```
6. In terminal 2, start the follower again:
   ```bash
   docker start pg-replica
   ```

### 6.6 Kill the leader and lose a write

Now we play a real disaster.

1. First check that everything is equal. In terminal 2:
   ```bash
   docker exec pg-replica psql -U postgres -c "SELECT * FROM comments"
   ```
   **What you should see**: three rows. If you see a message about `starting up`, or only two rows, you were too fast. Wait ten seconds and ask again. Go on only when you see three.
2. Cut the network cable of the follower:
   ```bash
   docker network disconnect pg-net pg-replica
   ```
3. On the leader (terminal 1), save something important:
   ```sql
   INSERT INTO comments VALUES (4, 'paid 500');
   ```
   **What you should see**: `INSERT 0 1`. The customer got a receipt.
4. Leave with `\q`. Now the machine of the leader dies:
   ```bash
   docker kill pg-primary
   ```
5. The follower takes over:
   ```bash
   docker exec pg-replica psql -U postgres -c "SELECT pg_promote()"
   ```
   **What you should see**: `t`.
6. Check its role:
   ```bash
   docker exec pg-replica psql -U postgres -c "SELECT pg_is_in_recovery()"
   ```
   **What you should see**: `f`. It is a leader now, and accepts writes.
7. Look for the important row:
   ```bash
   docker exec pg-replica psql -U postgres -c "SELECT * FROM comments"
   ```
   **What you should see**: three rows. **`paid 500` is missing.** The customer has a receipt, and the shop knows nothing. This is the honest price of asynchronous replication.

### 6.7 Meet split brain

1. The old leader comes back, without knowing what happened:
   ```bash
   docker start pg-primary
   ```
2. Ask it whether it is a follower:
   ```bash
   docker exec pg-primary psql -U postgres -c "SELECT pg_is_in_recovery()"
   ```
   **What you should see**: `f`. It also believes that it is the leader. If you see `starting up`, wait a few seconds and ask again. It is still recovering from its sudden death.
3. Write to both:
   ```bash
   docker exec pg-primary psql -U postgres -c "INSERT INTO comments VALUES (5, 'order from Anna')"
   ```
   ```bash
   docker exec pg-replica psql -U postgres -c "INSERT INTO comments VALUES (5, 'order from Ben')"
   ```
   **What you should see**: both say `INSERT 0 1`. Order number 5 now exists twice, with different content. Nobody can repair this automatically.

This is why nobody should build failover from a few shell scripts. Tools such as CloudNativePG or Patroni make sure that there is only one leader. They also bring the old leader back as a follower.

### 6.8 Splitting data

We use the new leader, `pg-replica`, as a normal database.

1. Open it:
   ```bash
   docker exec -it pg-replica psql -U postgres
   ```
2. Create a table that is split into four pieces by hash:
   ```sql
   CREATE TABLE events (customer_id int NOT NULL, info text) PARTITION BY HASH (customer_id);
   ```
   ```sql
   CREATE TABLE events_p0 PARTITION OF events FOR VALUES WITH (MODULUS 4, REMAINDER 0);
   ```
   ```sql
   CREATE TABLE events_p1 PARTITION OF events FOR VALUES WITH (MODULUS 4, REMAINDER 1);
   ```
   ```sql
   CREATE TABLE events_p2 PARTITION OF events FOR VALUES WITH (MODULUS 4, REMAINDER 2);
   ```
   ```sql
   CREATE TABLE events_p3 PARTITION OF events FOR VALUES WITH (MODULUS 4, REMAINDER 3);
   ```
   **In words**: Postgres calculates a hash of `customer_id`, divides it by 4 and looks at the rest. The rest decides the piece.
   In this lab all four pieces are on one machine. The thinking is the same with four machines.
3. Fill it with many customers:
   ```sql
   INSERT INTO events SELECT (random() * 9999)::int, 'click' FROM generate_series(1, 100000);
   ```
4. Count the rows per piece:
   ```sql
   SELECT tableoid::regclass AS piece, count(*) FROM events GROUP BY 1 ORDER BY 1;
   ```
   `tableoid::regclass` shows the name of the piece in which a row lives.
   **What you should see**: about 25,000 rows in each piece. A fair split.
5. Now one customer becomes famous:
   ```sql
   INSERT INTO events SELECT 42, 'click' FROM generate_series(1, 100000);
   ```
6. Count again with the command from step 4.
   **What you should see**: one piece has about 125,000 rows, and the others still have about 25,000. This is a **hot spot**. The hash is fine. The key is the problem.
7. Ask with the partition key:
   ```sql
   EXPLAIN SELECT * FROM events WHERE customer_id = 7;
   ```
   **What you should see**: a scan on only **one** piece.
8. Ask without it:
   ```sql
   EXPLAIN SELECT * FROM events WHERE info = 'buy';
   ```
   **What you should see**: `Append` (or `Parallel Append`), with scans on **all four** pieces. This is scatter and gather.

### 6.9 Measure the modulo trap

1. We have 120,000 keys. How many must move when we go from 3 machines to 4, with the simple formula?
   ```sql
   SELECT count(*) AS must_move FROM generate_series(1, 120000) AS k WHERE k % 3 <> k % 4;
   ```
   `%` is modulo. `<>` means "not equal".
   **What you should see**: `90000`. That is 75%. Only 25% would be needed to fill the new machine.
2. Leave with `\q`.

### 6.10 Clean up

⚠️ This deletes both practice databases.

```bash
docker rm -f -v pg-primary pg-replica
```
```bash
docker volume rm pg-replica-data
```
```bash
docker network rm pg-net
```

---

## 7. Configuration and Output Line by Line

### 7.1 A CloudNativePG cluster (read along)

📖 This needs a Kubernetes cluster with the CloudNativePG operator. Read it first. Lesson 0015 shows more.

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: shop-pg
spec:
  instances: 3
  storage:
    size: 20Gi
  postgresql:
    synchronous:
      method: any
      number: 1
  affinity:
    enablePodAntiAffinity: true
    topologyKey: kubernetes.io/hostname
```

| Line | Meaning |
| :--- | :--- |
| `kind: Cluster` | Not a Kubernetes cluster. Here it means "a group of Postgres copies" |
| `name: shop-pg` | The Services will be called `shop-pg-rw`, `shop-pg-ro` and `shop-pg-r` |
| `instances: 3` | One leader and two followers |
| `size: 20Gi` | A disk of 20 GiB **for each** copy, so 60 GiB in total |
| `synchronous:` | Optional. Without this block, copies are asynchronous |
| `method: any` and `number: 1` | Wait for any one of the followers |
| `enablePodAntiAffinity: true` | Try not to put two copies on the same machine |
| `topologyKey: kubernetes.io/hostname` | "Same machine" is decided by the host name (Lesson 0012) |

Three copies on *one* machine would die together. That is why the last two lines matter.

### 7.2 Reading the lag

```text
 application_name |   state   | sent_lsn  | replay_lsn | replay_lag
------------------+-----------+-----------+------------+-----------------
 shop-pg-2        | streaming | 0/5A00028 | 0/5A00028  |
 shop-pg-3        | catchup   | 0/4C10000 | 0/3F00000  | 00:04:12.52
```

| Part | Meaning |
| :--- | :--- |
| `shop-pg-2`, `streaming`, same positions | Healthy and up to date |
| `shop-pg-3`, `catchup` | It was away and is working through old pages |
| `sent_lsn` and `replay_lsn` | How far the leader has sent, and how far the follower has applied |
| `replay_lag` | About four minutes behind. Do not send users there now |

A follower that is *missing* from this list is worse than a late one. So your alarm should also watch the **number** of rows, not only the lag.

---

## 8. What Can You Change?

| Setting | Effect | Take care |
| :--- | :--- | :--- |
| Number of followers | More reading power, more safety | Each one costs a full disk |
| `synchronous_standby_names` | Wait for followers | With only one follower, its death stops all writes |
| `synchronous_commit` | *How much* to wait: received, written or applied | `remote_apply` also makes the change visible on the follower before "OK" |
| `max_slot_wal_keep_size` | Limit for the diary pages that a slot may hold back | A follower that is away for too long must be copied again |
| `hot_standby_feedback` | The follower tells the leader which old rows it still reads | Fewer cancelled queries on the follower, more leftover rows on the leader |
| Failover waiting time | Shorter means a faster rescue | Too short means false alarms |
| Partition key | Decides everything about splitting | Very hard to change later |

**How to choose a partition key.** Ask three questions:

1. Is it in almost every query? If not, you will ask all partitions all the time.
2. Does it have many different values? "Country" is bad. "Customer number" is good.
3. Is one value extremely common? Then you will get a hot spot.

---

## 9. Troubleshooting: Three Stories

### Story 1: "Customers pay twice"

1. **Symptom**: some customers see "not paid" directly after they have paid. They click again.
2. **Gather**: the payment is written to the leader. The status page reads from a follower. During the evening rush, the lag is three seconds.
3. **Cause**: there is no "read your own writes".
4. **Fix**: read the payment status from the leader. Leave lists and search on the followers.
5. **Second layer**: make the payment itself safe against double clicks. Lesson 0030 and Lesson 0032 explain how, with an **idempotency key**: a unique number per payment attempt.
6. **Prevention**: an alarm on the lag, and a list of the reads that must go to the leader.

### Story 2: "The disk of the leader fills up, and the follower is gone"

1. **Symptom**: the folder `pg_wal` on the leader grows by gigabytes per hour.
2. **Gather**:
   ```sql
   SELECT slot_name, active, wal_status FROM pg_replication_slots;
   ```
   It shows `replica1 | f | extended`. `f` means that nobody is using it.
3. **Cause**: a follower was removed three days ago, but its bookmark is still there. The leader faithfully keeps every page for it.
4. **Fix**: if the follower will not come back, remove the bookmark:
   ```sql
   SELECT pg_drop_replication_slot('replica1');
   ```
   ⚠️ If the follower does come back later, it must be copied from the start.
5. **Prevention**: set `max_slot_wal_keep_size`, and add an alarm for slots that are not active.

### Story 3: "After the failover, everything is slow"

1. **Symptom**: the failover worked, but the shop is slow for twenty minutes.
2. **Gather**: compare the new leader with the old one. The new one is a smaller machine. Its memory was also "cold": the popular pages were not in memory yet, so everything came from the disk.
3. **Cause**: the follower was chosen as a cheap spare. Nobody had asked: "Can it carry the full load?"
4. **Fix**: wait until the memory is warm, or switch over to a bigger node.
5. **Prevention**: followers that may become the leader need the same size. Practise a switchover during a quiet hour. A failover that was never tested is only a hope (Lesson 0035).

### If you see X, look at Y

| What you see | Where to look |
| :--- | :--- |
| `cannot execute ... in a read-only transaction` | You are on a follower. Use the `-rw` address |
| `canceling statement due to conflict with recovery` | A long query on a follower blocked the replay. Repeat it, use a separate follower for reports, or look at `max_standby_streaming_delay` |
| Writes hang, reads work | Synchronous mode, and no follower answers |
| `requested WAL segment has already been removed` | The follower was away for too long. Copy it again |
| One partition is much bigger | A hot key, or a bad partition key |
| The app does not recover after a failover | It keeps old connections, or it uses a Pod address instead of the Service name |

---

## 10. Key Callouts

### ⚠️ Exam Alert

- Majority = half of the nodes, rounded down, plus 1. For 5 nodes it is 3.
- 4 nodes tolerate only one failure, the same as 3 nodes.
- Leaderless rule for fresh reads: `w + r > n`.
- Followers scale reads, not writes. Partitions scale writes.
- Asynchronous failover can lose confirmed writes.
- A replica is not a backup.

### 🧠 Retrieval Practice

1. What are the three strange things that a user can see because of lag?
2. Why is split brain worse than ten minutes of downtime?
3. Why do we make 1,000 partitions for 3 machines?

### ⚡ Common Mistake

Sending *all* reads to followers "because it scales". Then users do not see their own changes. The bug appears only under load, and never on a laptop with one database. Decide for each read whether it may be a little old.

### 📋 Key Concept

**Every copy is a small delay, and every split is a small wall.** Copies give safety, and you must live with "maybe a moment old". Pieces give size, and you must live with "not everything in one place". Choose the price that hurts you least.

### 💡 Pro Tip

Ask your team: "The leader's machine disappears now. How many seconds of data do we lose? How long are we closed?" The first number is called **RPO** (Recovery Point Objective). The second is called **RTO** (Recovery Time Objective). If nobody knows the numbers, plan a test.

### 🔬 Hands-On Exercise

Do a **planned switchover** by hand and lose nothing. Clean up first with 6.10. Then repeat 6.1, 6.2 and steps 1 to 4 of 6.3. In step 1 of 6.3, you must see `streaming`. Otherwise the follower would miss the last pages. Now:

1. On the leader, create the table `comments` and add two rows.
2. Stop the leader *politely*:
   ```bash
   docker stop -t 60 pg-primary
   ```
   `docker stop` asks the program to finish. `-t 60` gives it up to 60 seconds. When Postgres shuts down politely, it sends the last diary pages to its follower first.
3. Promote the follower:
   ```bash
   docker exec pg-replica psql -U postgres -c "SELECT pg_promote()"
   ```
4. Count the rows on the new leader.
   **What you should see**: both rows. Nothing is lost.
5. Compare with 6.6. What was different? (The network worked, and the leader had time to say goodbye.)
6. Clean up with 6.10. Do not start the old leader again. You know what would happen.

---

## 11. Cheat Sheet

| Goal | Command |
| :--- | :--- |
| Am I on a follower? | `SELECT pg_is_in_recovery();` → `t` = follower, `f` = leader |
| Who copies from me? | `SELECT application_name, state, sync_state, replay_lag FROM pg_stat_replication;` (on the leader) |
| How old is this follower's data? | `SELECT now() - pg_last_xact_replay_timestamp();` (on the follower) |
| Bookmarks | `SELECT slot_name, active, wal_status FROM pg_replication_slots;` |
| Copy a running database | `pg_basebackup -h LEADER -U replicator -D DIR -R -P` |
| Make a follower the leader | `SELECT pg_promote();` |
| CNPG overview | `kubectl cnpg status shop-pg` |
| CNPG planned change of leader | `kubectl cnpg promote shop-pg shop-pg-2` |
| Rows per partition | `SELECT tableoid::regclass, count(*) FROM events GROUP BY 1;` |

A note on row 3: if nobody writes for ten minutes, it shows ten minutes, even though the follower is perfectly up to date.

| Idea | One sentence |
| :--- | :--- |
| Replication | Same data, several places |
| Partitioning | Different data, several places |
| Sync / async | Wait for the copy / do not wait |
| Read your own writes | After my change, I see my change |
| Monotonic reads | Time does not run backwards for me |
| Fencing | Stop the old leader before the new one starts |
| Quorum | More than half |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Explain replication and partitioning with an example from a kitchen or a school.
2. Why does a second follower make synchronous replication more comfortable?
3. Why can two nodes not hold a safe election?
4. Your partition key is the date. Why is that a problem for writing, and an advantage for deleting old data?

### B. Command Practice (predict before running)

1. On a follower you run `CREATE TABLE test (id int);`. What happens?
2. On the leader you run `DROP TABLE comments;` by accident. Can you get it from the follower?
3. A leaderless database has n = 5, w = 3. What is the smallest r that gives overlapping groups?

### C. Output Reading

```text
 slot_name | active | wal_status
-----------+--------+------------
 replica1  | t      | reserved
 replica2  | f      | extended

 application_name |   state   | sync_state |  replay_lag
------------------+-----------+------------+--------------
 replica1         | streaming | async      | 00:00:00.004
```

1. How many followers does the leader expect, and how many are connected?
2. What will slowly happen to the leader's disk?
3. How much data could be lost if the leader died now?

### D. Troubleshooting Scenario

After a node repair, half of the app's requests fail with `cannot execute UPDATE in a read-only transaction`. The database itself is healthy. The configuration of the app contains the address of one database Pod.

- **Hint 1**: What happened to the roles of the Pods during the repair?
- **Hint 2**: Which name always leads to the leader?

### E. Practical Challenge

Partition by time. The lab databases may be gone by now. Start a new one with the first two commands from Lesson 0028, section 6.1. Then:

1. Create a table `logs (created_on date NOT NULL, message text)` with `PARTITION BY RANGE (created_on)`.
2. Create one partition for January and one for February 2026.
3. Insert a row for each month, and prove with `tableoid::regclass` where they are.
4. Remove all January data with one command that takes no time.
5. What happens if you insert a row for March?

### F. Competency Checklist

- [ ] I can explain the difference between a copy, a piece and a backup.
- [ ] I have built a leader and a follower myself.
- [ ] I can name the three effects of lag and a remedy for each.
- [ ] I can describe the four steps of a failover and the trap in each.
- [ ] I can explain split brain and fencing to a colleague.
- [ ] I can calculate a majority and check `w + r > n`.
- [ ] I can judge whether a partition key is good.
- [ ] I can explain what `NAME-rw` and `NAME-ro` do in CloudNativePG.

### Multiple-Choice Assessment

#### Question 1
Writes are too slow because the leader is overloaded with writes. What do three more followers bring?
- A) Four times more writing power
- B) No more writing power, only more reading power
- C) Half of the write load
- D) They remove the need for backups

#### Question 2
You have one leader and exactly one synchronous follower. The follower dies. What happens?
- A) Nothing. The leader goes on as before.
- B) Writes wait until the follower is back or the setting is changed.
- C) The leader deletes the last write.
- D) Reads stop.

#### Question 3
Which cluster survives the loss of two nodes and can still form a majority?
- A) 3 nodes
- B) 4 nodes
- C) 5 nodes
- D) 2 nodes

#### Question 4
All orders are split by a hash of `shop_id`. One shop makes 60% of all orders. What happens?
- A) The hash spreads its orders evenly.
- B) One partition gets at least 60% of the work.
- C) The database refuses the orders.
- D) Rebalancing repairs it automatically.

#### Question 5
An old leader comes back after a failover. What must happen first?
- A) It must accept writes again quickly, to help.
- B) It must be stopped from accepting writes, and then join as a follower.
- C) Its data must be copied over the new leader.
- D) Nothing. The databases merge by themselves.

---

## Answer Key

### Section A
1. Example from a school: replication is when every pupil has the same worksheet. Partitioning is when group 1 does tasks 1–5 and group 2 does tasks 6–10.
2. The leader waits for any one of the two. If one follower dies, the other still answers, and writes go on.
3. If the connection breaks, each node sees only itself. One of two is not more than half, so either nobody may decide, or both decide. The first means standstill, the second means split brain.
4. All new rows have today's date, so they all go to the newest partition: a hot spot. But old data is in its own partitions, and you can drop a whole month at once.

### Section B
1. An error: `cannot execute CREATE TABLE in a read-only transaction`.
2. No. The follower repeats the `DROP` a moment later. You need a backup.
3. r = 3. The rule is w + r > n, so 3 + r > 5. With r = 2 the sum is exactly 5, and the groups might not overlap.

### Section C
1. Two bookmarks, so it expects two followers. Only `replica1` is connected.
2. The diary pages for `replica2` pile up, until the disk is full or a limit is reached.
3. About the last few milliseconds of writes, because `replica1` is asynchronous and 4 ms behind.

### Section D
During the repair, the leader role moved to another Pod. The app still talks to the old Pod, which is now a follower. Use the Service name of the cluster that always points to the leader, for example `shop-pg-rw`, and never a Pod address. Also check that the app opens new connections after an error.

### Section E

```sql
CREATE TABLE logs (created_on date NOT NULL, message text) PARTITION BY RANGE (created_on);
```
```sql
CREATE TABLE logs_2026_01 PARTITION OF logs FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
```
```sql
CREATE TABLE logs_2026_02 PARTITION OF logs FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
```
```sql
INSERT INTO logs VALUES ('2026-01-15', 'january'), ('2026-02-10', 'february');
```
```sql
SELECT tableoid::regclass, * FROM logs;
```
```sql
DROP TABLE logs_2026_01;
```

`TO` is not included. So 1 February belongs to the second partition.

A row for March fails with `no partition of relation "logs" found for row`. In real life, a scheduled job creates the next partitions in advance. Forgetting this job is a classic outage on the first day of a month.

### Multiple-Choice Answers

**Question 1: B**
- **Why B is right**: every follower must repeat every write. So the write load is the same on each node.
- **Why A is wrong**: only the leader accepts writes.
- **Why C is wrong**: nothing is shared out. The leader even has a little more work, because it sends the changes.
- **Why D is wrong**: a wrong delete is copied to every follower.

**Question 2: B**
- **Why B is right**: the leader promised to wait for a copy, and nobody can give it.
- **Why A is wrong**: that would be asynchronous replication.
- **Why C is wrong**: the write is saved on the leader. Only the "OK" is missing.
- **Why D is wrong**: reading does not need the follower's confirmation.

**Question 3: C**
- **Why C is right**: the majority of 5 is 3. After losing two, three are left.
- **Why A is wrong**: after two losses, one of three is left. That is no majority.
- **Why B is wrong**: the majority of 4 is 3, and only two are left.
- **Why D is wrong**: nobody is left.

**Question 4: B**
- **Why B is right**: the same key always gives the same hash, so all orders of that shop land in one partition. Other shops in the same partition come on top.
- **Why A is wrong**: a hash spreads *different* keys, not many rows with the same key.
- **Why C is wrong**: the database accepts them. It only gets slow.
- **Why D is wrong**: moving the partition moves the problem to another machine. You must change the key, for example by adding a small number.

**Question 5: B**
- **Why B is right**: two nodes that accept writes are a split brain. Fence the old one first, and then let it catch up as a follower.
- **Why A is wrong**: this causes exactly that split brain.
- **Why C is wrong**: this would destroy everything written since the failover.
- **Why D is wrong**: Postgres does not merge two histories. Somebody would have to decide row by row.

---

## Where to go next

Go to **Lesson 0030: Transactions, Consistency and Consensus**. You will see what happens when two people change the same thing at the same moment, and how several machines can agree on one answer.

## Further reading

- Martin Kleppmann, *Designing Data-Intensive Applications*, 1st edition (2017), Chapter 5 "Replication" and Chapter 6 "Partitioning".
- PostgreSQL documentation, "High Availability, Load Balancing, and Replication" and "Table Partitioning": `https://www.postgresql.org/docs/current/`
- CloudNativePG documentation: `https://cloudnative-pg.io/docs/`
