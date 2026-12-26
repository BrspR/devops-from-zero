# Lesson 0028: How Databases Store and Describe Data

> Part 1 of 4 about data systems (0028–0031). You do not need to be a programmer. You need Docker, a terminal, and some curiosity about what happens inside the box.

## Before you start

**After this lesson you will be able to:**

- Explain what makes a system reliable, scalable and maintainable.
- Read a speed report that uses p50, p95 and p99, and say why the average misleads.
- Choose between tables, documents and graphs for a piece of data.
- Explain what an index is, and prove with a real test how much it helps.
- Describe the two big families of storage engines: B-trees and LSM-trees.
- Say why a write-ahead log saves your data when the power goes out.
- Explain why ClickHouse is good at reports and Postgres is good at payments.
- Change the shape of data without breaking programs that still use the old shape.

**Read these lessons first:**

- Lesson 0003 (Docker): you will start a database in a container.
- Lesson 0023 (`psql`) helps, but every command is explained here too.

**A plan for several sittings**

| Sitting | Read | Then do |
| :--- | :--- | :--- |
| First | Section 1, then 2.4, 3.2 and 3.3 | 6.1 to 6.5: an index, and percentiles |
| Second | 2.1 to 2.3, and 3.1 | 6.6 and 6.7: documents and a graph |
| Third | 3.4 and 3.5 | 6.8: pull the plug |
| Fourth | 3.6 to 3.8, and Sections 4, 5 and 7 to 9 | The exercises, then 6.9 |
| Later, part 1 | 3.9 to 3.11: more about models | Nothing to type. The labs and exercises do not need these parts |
| Later, part 2 | 3.12 and 3.13: more about engines and reports | Nothing to type |
| Later, part 3 | 3.14 to 3.16: more about formats, and which store fits which need | Nothing to type. If you read only one extra part, read 3.16 |

The lab database can wait between two sittings. If you restarted your laptop, start it again with `docker start pg-lab`.

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| Database | A program that stores data, and finds it again quickly and safely |
| PostgreSQL (Postgres) | A popular free database that stores data in tables |
| SQL | Structured Query Language: the language for asking questions to such a database |
| Query | One question or command that you send to a database |
| Transaction | A group of changes that happens completely or not at all (Lesson 0030) |
| Load | How much work a system gets, for example requests per second |
| Latency / response time | How long someone waits for an answer |
| Percentile | "This many percent of the requests were at least this fast" |
| Data model | The shape that you choose for your data: table, document, graph |
| Index | An extra, sorted list that helps the database find rows quickly |
| Storage engine | The part of a database that reads and writes the disk |
| B-tree | An index shaped like a tree, with sorted pages |
| LSM-tree | A storage method that writes new data into new sorted files, and merges them later |
| WAL | Write-Ahead Log: a diary of changes, written before the real change |
| Schema | The agreed shape of data: which fields exist and which type they have |
| Encoding | Turning data into bytes, so that it can be saved or sent |
| Load parameter | A number that describes the work of a system, such as reads per write |
| Throughput | How much work gets done per second |
| Normalised | Each fact is stored only once |
| Declarative | You describe the result that you want, not the steps |
| Compaction | Merging old files into fewer new ones, and leaving out old values |
| Data warehouse | A separate database for reports, with the history of the whole company |
| Materialised view | The saved answer of a question |
| Compatible | Old and new versions can read each other's data |
| Schema registry | A list of all versions of a schema, with a check for new ones |
| RPC | Remote Procedure Call: calling a function on another machine |
| Object store | A service that keeps files under a name, with a web address, such as Amazon S3 or MinIO |

---

## 1. What Is It?

### The problem in daily life

You keep all your receipts in one shoebox. Adding a receipt takes one second: you drop it in. Finding the receipt for the washing machine takes twenty minutes.

Your neighbour has a folder with tabs from A to Z. Adding a receipt takes longer, because they must find the right tab. But finding one takes five seconds.

**Every database makes this kind of choice.** Fast to write, or fast to find. Small, or quick. Strict, or flexible. No choice is right for everybody.

### The plain explanation

This lesson looks at two questions:

1. **How do we describe data?** Is it a table, a document, or a network of connected things? This is the *data model*.
2. **How does the database keep it on disk?** What happens when you press "save", and how does it find one row among a million? This is the *storage engine*.

### The building blocks of a data system

Many programs are **data-intensive**. That means that the processor is rarely the problem. The problem is the amount of data, its complicated shape, or how fast it changes. The opposite is **compute-intensive**: the program mainly calculates, for example when it makes a film smaller.

Most data-intensive programs are put together from the same five blocks:

| Block | Its job |
| :--- | :--- |
| Database | Keep data, so that you can find it again |
| **Cache** | Remember the result of slow work, so that the next reader gets it quickly |
| **Search index** | Find things by words, or filter them in many ways |
| **Message system** | Hand work to another program, which does it later (Lesson 0031) |
| **Batch job** | Work through a big pile of collected data from time to time (Lesson 0031) |

The borders between these blocks are not sharp. Redis is a cache, but some teams use it as a message queue. Kafka is a message system, but it keeps messages as safely as a database.

One tool rarely does everything well. So a team connects several tools, and its own code keeps them in step. For example, when a price changes in the database, the code must also change the cache and the search index. **At that moment the team has built a new data system of its own.** Now the team must answer the hard questions: is the cache ever wrong? What do users see when one part is down?

The best design is not only a technical question. It also depends on what your people know, which old systems must stay, how much time you have, how much risk the company accepts, and what the law demands.

### Why does an operations person need this?

You may never write a database. But you will meet these situations:

- "The site is slow since this morning." Often it is one query without an index.
- "The disk is full, but the tables are small." Often it is the write-ahead log.
- "The report kills the shop." The report and the shop ask the database for opposite kinds of work.
- "After the release, old app copies crash." The shape of the data changed too early.

You will understand all four by the end.

### The big picture

```text
   your app
      │  "Give me all payments of customer 4242"
      ▼
┌───────────────────────────────────────────────┐
│ DATABASE                                       │
│  1. Understand the question        (SQL)       │
│  2. Choose the fastest way         (planner)   │
│  3. Look in memory first           (cache)     │
│  4. Read the disk if needed        (storage)   │
└───────────────────────────────────────────────┘
      │
      ▼
   disk:  table files  +  index files  +  write-ahead log
```

**In words**: the app sends a question. The database reads it, and chooses a plan. If the data is already in memory, the answer is fast. If not, it reads files from the disk. On the disk there are three kinds of files. Tables hold the data. Indexes help to find it. The log protects it.

---

## 2. Why Do We Use It?

Why not keep data in a normal text file? For ten rows, you can. For a shop, you need three qualities. These three words come up in every discussion about systems.

### 2.1 Reliability: it works, even when something breaks

Things break. We separate two words:

- A **fault** is when one part goes wrong: a disk dies, a program has a bug, a person types the wrong command.
- A **failure** is when the *whole service* stops for the user.

**Reliability means that faults do not become failures.** A car with a flat tyre and a spare wheel still arrives.

"Works" has four parts. The program does what the user expected. It survives strange input and user mistakes. It is fast enough for the normal load. And it keeps strangers out.

A system that can handle faults is called **fault-tolerant** or **resilient**. No system can handle *every* fault. So always say which faults you mean: one dead disk, one dead machine, or one dead data centre.

Usually we let faults happen and survive them, because we can never prevent all of them. Security is different. If a stranger has copied your data, no repair can undo it. There, prevention is better than any cure.

There are three groups of faults:

| Group | Example | What helps |
| :--- | :--- | :--- |
| Hardware | A disk dies, the power goes out | Copies on other machines (Lesson 0029), the write-ahead log |
| Software | A bug that hits all servers at the same time | Tests, monitoring, slow rollouts |
| People | Someone deletes the wrong table | Backups, reviews, safe practice environments |

Mistakes by people cause a large part of all outages. That is not an insult. It means that a good system must expect tired people.

**Hardware faults** are normal when you have many machines. One disk may live for many years. But if you have 10,000 disks, about one of them dies every day. The first answer is a second part inside the same machine: two power supplies, or several disks that hold the same data (**RAID**). The second answer is software that survives the loss of a *whole machine*.

This matters even more in the cloud. A rented virtual machine can disappear without a warning, because the provider cares more about flexibility than about one single machine. It has one more advantage: you can update and restart the machines one by one, and the users notice nothing.

**Software faults** are often worse. Hardware usually breaks in one place at a time. A bug is in *every* copy of the program, so all copies can fail together. Such a bug can sleep for years. It wakes up when a silent assumption stops being true, for example "this list is never empty". Other examples are a program that eats all the memory, a slow service that others depend on, and a small fault that pushes the next part over, like dominoes (Lesson 0032).

There is no single cure for software faults. Many small things help: question your assumptions, test, separate programs from each other, let a broken program stop and restart, and watch it in production. A system can also check itself all the time. For example, a message system can compare "messages in" with "messages out", and raise an alarm when the numbers do not fit.

**Mistakes by people** are often wrong settings. These habits help:

- Make the right way easy and the wrong way hard. But do not lock everything. People then find a way around it.
- Give people a safe place to try things, with realistic data and without real users.
- Test on every level: small parts, the whole system, and by hand.
- Make it quick to go back. Release slowly, so that a mistake hits only a few users first. Keep a way to calculate results again, if the old calculation was wrong.
- Watch the system with clear numbers. This is also called **telemetry**.
- Train people, and lead them well.

**Do small programs need this too?** Yes. Think of a photo app that loses the only pictures of somebody's children. Sometimes you may save effort, for example in a first test product. That is fine when you decide it openly, and not by accident.

### 2.2 Scalability: it still works with more load

"Is it scalable?" has no yes or no answer. Ask instead: **"If the load doubles, what do we do?"**

First you describe the load with numbers. Which number matters depends on the system. For a shop, it may be payments per second. For a chat, it may be the number of people in one room.

These numbers are called **load parameters**. Other examples are the number of reads for each write, or how often the cache has the answer. Sometimes the average matters. Sometimes a few extreme cases matter more.

Here is a famous example. A social network shows each user a page with the newest posts of everybody they follow. There are two ways to build it:

1. **Work when reading.** Save each post once. When somebody opens the page, collect the posts of all the people they follow. Writing is cheap, reading is expensive.
2. **Work when writing.** Every user has a ready-made list, like a mailbox. A new post is copied into the mailbox of every follower. Reading is cheap, writing is expensive.

People read far more often than they post, so the second way is usually better. But a star with 20 million followers causes 20 million copies for one post. The real solution is a mix: normal posts are copied, and the posts of stars are fetched when somebody reads. One request that causes many others is called **fan-out**. Here, the number of followers is the load parameter that decides everything.

**Remember the pattern: you can do the work at write time or at read time.** You will meet it again with indexes.

When you know your load parameters, ask two questions. If the load grows and the machines stay the same, how much slower does it get? And if the speed must stay the same, how many more machines do we need?

Then there are two directions:

- **Scale up** (vertical): a bigger machine. Simple, but there is an upper limit, and big machines are expensive.
- **Scale out** (horizontal): more machines. Almost no limit, but the machines must work together, and that is hard for data. This direction becomes more important each year. A single processor core hardly gets faster any more. New machines have *more* cores instead, so programs must learn to do work side by side.

You can add a copy of a web app at any time, because it remembers nothing. We call such a program **stateless**. A database remembers everything, so it is **stateful**. That is why databases are the hard part, and why Lesson 0029 exists.

More advice about growing:

- **Mix the two directions.** A few strong machines can be cheaper and simpler than a hundred tiny ones. Many small machines that share neither memory nor disk are called a **shared-nothing** design.
- **Automatic or by hand?** An **elastic** system adds machines by itself when the load grows. This is useful when the load is hard to predict. Adding machines by hand is simpler, and has fewer surprises.
- **Expect to think again.** A design for today's load rarely works for ten times that load.
- **There is no magic recipe.** 100,000 tiny requests per second and three giant files per minute can move the same amount of data. They still need completely different systems.
- **A scalable design is a bet.** It assumes that some actions are common and others are rare. If the bet is wrong, the work was wasted. A young product should first learn quickly what its users want. Planning for millions of users who do not exist yet makes it slow and stiff.

### 2.3 Maintainability: people can still work with it next year

Most of the cost of a system comes after the first release: repairs, updates, new wishes, a move to a new platform. An old system that nobody likes to touch is called a **legacy system**. Somebody built it with good intentions, and today everybody is afraid of it. So let us not build the next one. Three things help:

1. **It is comfortable to operate** (operability): good monitoring, clear documents, no surprises.
2. **The design is simple** (simplicity): a new colleague can understand it.
3. **Change is possible** (evolvability): new wishes do not mean starting again.

**Operability.** Good operators can often save weak software. But good software cannot run well with bad operations. Operators watch the system, repair it, and look for causes. They install updates, plan for growth, move programs to new platforms, keep the system secure, and write down what they know, so that the knowledge stays when a person leaves. A good system helps them:

- It shows what happens inside.
- It works with normal tools for automation.
- Any single machine can be switched off for repair.
- Its behaviour is easy to predict: "If I do X, then Y happens."
- It has good default settings, but an expert can change them.
- It heals itself where that makes sense, but a person can take control.

**Simplicity.** Some difficulty belongs to the problem itself. Tax rules are complicated, and no program can change that. Other difficulty was only added by the way we built the program. It is called **accidental complexity**, and we can remove it. 

Our best tool is **abstraction**: hide the details behind a small, clean surface. SQL is an example. You ask "which orders are late?", and you never think about disks, other users or crashes. A good abstraction is also used in many places. If you improve it once, everybody profits. It is hard to find a good one, so it is worth some thought.

Without such care, a system becomes what engineers call a **big ball of mud**: everything depends on everything, and each change breaks something far away. You can smell it early: the same thing has three different names, there are many special cases, and small tricks work around a problem that lives somewhere else. Such a system makes every plan late, and each change brings new bugs, because nobody sees all the hidden assumptions.

**Evolvability.** Wishes, laws and platforms change. Simple systems with clean borders are much easier to change. Programmers know good habits for a few files of code: small steps, tests, regular cleaning up. We need the same for a whole system. For example: how do we move the social network above from "work when reading" to "work when writing", while people are using it?

One more pair of words. **Functional requirements** say what a system does: "It saves an order." **Non-functional requirements** say how well it does it: secure, reliable, fast enough, legal, easy to change. The second list is often forgotten until it hurts.

### 2.4 How do we measure speed? The trouble with averages

Ten people wait for coffee. Nine wait 1 minute. One waits 41 minutes, because their order was lost. The average is 5 minutes. **Nobody waited 5 minutes.** The average describes no real person.

So we use percentiles. Sort all waiting times, from fast to slow. Then walk along the line:

```text
100 requests, sorted from fast to slow

fast │■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■│ slow
                              ▲                       ▲  ▲
                             p50                    p95  p99
                         the middle one          5 slower  1 slower
```

**In words**: p50 is the request in the middle. Half are faster and half are slower. It is also called the **median**. p95 means that 95 of 100 requests were at least this fast, and 5 were slower. p99 means that 1 of 100 was slower.

| Number | It tells you |
| :--- | :--- |
| p50 | What a typical user feels |
| p95 | What your unlucky users feel |
| p99 | What your unluckiest users feel, and often your *best customers*, because they have the most data |

**Why do slow ones matter so much?** One page often asks many services at the same time. The page is ready when the *slowest* one answers. Imagine that each service is slow once in 100 times:

- A page that asks 1 service is slow for 1% of the visitors.
- A page that asks 10 services is slow for about 10% of the visitors.
- A page that asks 100 services is slow for about 63% of the visitors.

A rare problem becomes a normal problem. Lesson 0034 uses percentiles to make promises to users.

**And slowness costs money.** Large shops have measured it: when the page needs only a tenth of a second longer, people already buy a little less. When it needs a full second longer, they are clearly less happy. So speed is not a luxury for engineers.

**Three words that people mix up:**

| Word | Meaning |
| :--- | :--- |
| Service time | How long the server really works on your request |
| Latency | How long your request waits until somebody works on it |
| Response time | What the user feels: working time, waiting time and the network together |

For a job that works through a pile of data, another number matters more: **throughput**, the amount of work per second.

**Response time is never one number.** Send the same request 100 times, and you get 100 different times. A network packet was lost, the program cleaned its memory, or a page had to come from the disk. That is why we look at the whole group of values.

**Waiting in line is a large part of p99.** A server can only do a few things at once. A few slow requests hold up all the quick ones behind them, like one full trolley in front of you at the only open checkout. This is called **head-of-line blocking**. The server thinks: "Your request took 5 ms." But the user waited 2 seconds. So **measure on the side of the client too**.

**The same trap waits in load tests.** A test program must send requests at a steady pace. If it waits for each answer before it sends the next request, the line never gets long. The test then looks much better than real life.

**How far should you go?** p99.9 (one in 1,000) can be worth the effort, because some of the best customers are in there. Going further, to one in 10,000, is often too expensive. Those last cases mostly come from bad luck that you cannot control.

⚠️ **Never calculate the average of percentiles.** Server A has a p99 of 100 ms and server B has a p99 of 900 ms. The p99 of both together is *not* 500 ms. Monitoring tools solve this by counting how many requests fall into each time range. Such a count is called a **histogram**. You can add up the histograms of many servers, and then read the percentile from the total.

---

## 3. How Does It Work?

### 3.1 Three ways to describe data

Take one customer: Lena, who has two addresses and three orders.

**A. The relational model: tables.** Data lives in tables with rows and columns. Tables point to each other with numbers.

```text
customers              addresses                      orders
┌────┬──────┐          ┌─────────────┬──────────┐     ┌─────────────┬────────┐
│ id │ name │          │ customer_id │ city     │     │ customer_id │ amount │
├────┼──────┤          ├─────────────┼──────────┤     ├─────────────┼────────┤
│ 7  │ Lena │ ◄──────  │ 7           │ Oslo     │     │ 7           │ 120    │
└────┴──────┘          │ 7           │ Bergen   │     │ 7           │ 80     │
                       └─────────────┴──────────┘     └─────────────┴────────┘
```

**In words**: Lena has the number 7. The other tables do not repeat her name. They only say "7". If Lena changes her name, you change one place. To see everything together, the database combines the tables. This is called a **join**.

**B. The document model.** Everything about Lena is in one document, often in JSON.

```json
{
  "id": 7,
  "name": "Lena",
  "addresses": [ { "city": "Oslo" }, { "city": "Bergen" } ]
}
```

**In words**: one read gives you the whole customer. That is comfortable when you always need everything together. It is less comfortable when many documents share something. If 5,000 documents contain the city name "Bergen", and the name changes, you must change 5,000 documents.

**C. The graph model.** Data is a network of points and lines. The points are called **nodes** and the lines are called **edges**.

```text
 (web) ──calls──► (cart) ──calls──► (database)
   └────calls────► (search) ─calls──► (database)
```

**In words**: some questions are about the *connections*. "If the database stops, which services suffer, directly or indirectly?" In a graph you follow the lines, as far as they go.

| Model | Think of | Fits when | Examples |
| :--- | :--- | :--- | :--- |
| Relational | A well-kept office with folders | Things are connected, and rules matter: money, orders | PostgreSQL, MySQL |
| Document | One envelope per customer | You read and write the whole thing at once, and shapes differ | MongoDB, CouchDB |
| Graph | A map with roads | The paths between things are the question | Neo4j |

These borders are soft today. Postgres can store JSON documents in a column, and you will do that in the lab.

**When is the shape checked?** This is another real difference.

- **Schema-on-write**: the database checks the shape when you save. A wrong type is refused. Tables work like this.
- **Schema-on-read**: the database saves anything. The program that reads must cope with different shapes. Documents often work like this. Suppose that one program writes `birthday` and another one expects `birth_date`. The database does not complain. The mistake appears weeks later, when somebody reads.

It is wrong to say that document databases have "no schema". The schema has only moved into the heads of the programmers.

Which of the two is better?

- **Schema-on-write** is good when all records should look alike. The schema is also a document: it tells every colleague what the data means.
- **Schema-on-read** is good when the records really are different, or when another company decides their shape and may change it tomorrow.

Section 3.9 compares the models in more detail, and 3.11 shows more about graphs. You can read them later.

👉 **Now try 6.6 and 6.7**, if you have already done 6.1 to 6.5.

### 3.2 What is an index?

A book of 600 pages has an index at the back: "bread, page 212". You do not read 600 pages. You look in a short, **sorted** list, and jump.

A database index is the same: an extra, sorted structure that says where each row is.

**Nothing is free.** An index costs you two things:

1. **Space on the disk.** It is a second structure next to the table.
2. **Slower writes.** Every new row must also be added to every index.

So the rule is not "index everything". The rule is: **index what you search for often.** The database cannot guess this for you, so you create most indexes yourself. You can add or remove one at any time. The rows stay the same. Only the speed changes.

### 3.3 Storage family 1: B-trees

Most relational databases use a **B-tree** for their indexes. Think of a phone book with a table of contents, and a table of contents for the table of contents.

```text
                    [ 1–999 | 1000–4999 | 5000–9999 ]        ← root page
                                   │
              [ 1000–1999 | 2000–3999 | 4000–4999 ]          ← middle page
                                             │
                       [ ... 4241 | 4242 | 4243 ... ]        ← leaf page
                                      │
                                      ▼
                               the row on the disk
```

**In words**: you look for customer 4242. The top page says "go to the middle part". The next page says "go to 4000–4999". The last page has 4242 and shows where the row is. Three steps are enough for a very large number of rows, because every page has room for hundreds of signposts.

The disk is divided into **pages** of a fixed size. In Postgres, a page has 8 kB. When something changes, the B-tree changes the page **in its place**. If a page is full, it is split into two.

👉 **Now try 6.1 to 6.5.** This is the heart of the lesson.

### 3.4 Storage family 2: LSM-trees

**LSM** stands for Log-Structured Merge. The idea is different: **never change old data. Always write new files.**

Think of a busy kitchen. The cook throws orders on a small, tidy board. When the board is full, someone copies it onto a clean sheet, in sorted order, and hangs it on the wall. Now and then someone takes several sheets and merges them into one. Old and cancelled orders are left out.

```text
 write ──► memory table (sorted)  ──full──►  file 3 (sorted)  ─┐
              │                              file 2 (sorted)   ├─ merge ─► one bigger file
              └─► also into a log            file 1 (sorted)  ─┘
```

**In words**: a new value goes into memory first, and into a log for safety. When the memory table is full, it is written to the disk as a new sorted file. The file never changes again. In the background, files are merged. This merging is called **compaction**.

To find a value, the database looks in memory first, then in the newest file, then in older ones.

And how do you delete, if old files never change? You write a small note: "this one is deleted". The note is called a **tombstone**. The data really disappears later, during a merge. So after a big delete, the disk does not become empty at once. Many people are surprised by this.

| | B-tree | LSM-tree |
| :--- | :--- | :--- |
| Writing | Finds the page and changes it | Adds to memory, writes files in one go |
| Good at | Reading, and steady speed | Very many writes, small files |
| Weak at | Many random writes | Reading old or missing values; merging uses the disk in the background |
| Used by | PostgreSQL, MySQL (InnoDB) | Cassandra, RocksDB, ScyllaDB |

ClickHouse has its own engine, called MergeTree. It is related to the LSM idea: it writes sorted parts and merges them in the background.

> #### 🔎 Going deeper (optional, skip on first read)
>
> - **Write amplification.** You save 100 bytes, but the database writes much more: the log, the page, and later the merges. The factor between them is called write amplification. It matters for speed and for the life of SSD disks.
> - **Bloom filter.** Looking for a value that does not exist is expensive in an LSM-tree, because every file must be checked. A Bloom filter is a small structure in memory that can say "definitely not in this file". So most files are skipped.
> - **When merging falls behind.** If new files arrive faster than they are merged, there are more and more files. Reads get slower and the disk fills. Watch the number of files (or "parts" in ClickHouse) in your monitoring.
> - **Rows are not overwritten.** The *index* changes its pages in place. For the *rows*, Postgres is more careful: an update writes a new version of the row and keeps the old one for a while. A cleaner called `VACUUM` removes old versions later. Lesson 0030 explains why this is useful.
> - **The heap.** In Postgres, the rows live in a separate file called the heap, in no special order. Every index points into it. In MySQL InnoDB, the rows live inside the primary key tree. That is called a clustered index.
> - **Several columns in one index.** An index on `(customer_id, created_at)` is sorted by customer first. It helps for "customer 7" and for "customer 7 in March". It does not help much for "everything in March". A phone book is sorted by last name, so it does not help you to find everyone called Anna.

### 3.5 The write-ahead log

Imagine that you move money between two pages of a paper book. You write −100 on page 5. Then the lights go out, before you write +100 on page 9. Where is the money?

A careful bookkeeper has a diary. **First** they write into the diary: "I will take 100 from page 5 and add it to page 9". Then they change the pages. If the lights go out, they read the diary and finish the job.

This diary is the **WAL**, the write-ahead log.

```mermaid
sequenceDiagram
    participant A as "App"
    participant D as "Database"
    participant W as "WAL on disk"
    participant T as "Table files"
    A->>D: "Save payment 501"
    D->>W: "1. Write the change to the diary"
    W-->>D: "2. Safely on disk"
    D-->>A: "3. OK, saved"
    D->>T: "4. Later: change the table file"
```

**In words**: the app asks to save. The database writes the change into the diary, and waits until it is really on the disk. Only then does it say "OK". The table file is changed later, in peace. If the machine crashes after step 3, the database reads the diary at the next start and repeats what is missing.

The diary is written from top to bottom, without jumping around. That is fast for a disk.

The WAL has two more jobs. You will meet both:

- **Copies**: a second server can read the diary and make the same changes (Lesson 0029).
- **Backups**: a base backup plus all diary pages lets you go back to any minute (Lesson 0015).

👉 **Now try 6.8.** You will kill the database, and see the diary save your data.

### 3.6 Two kinds of work: shop and report

| | The shop (**OLTP**) | The report (**OLAP**) |
| :--- | :--- | :--- |
| Full name | Online Transaction Processing | Online Analytical Processing |
| Typical question | "Show order 501" | "Sum of all sales per month, for three years" |
| Rows per question | A few | Millions |
| Columns per question | Most of them | Two or three |
| Asked by | Customers, all the time | Analysts and dashboards, now and then |
| Good storage | **By row** | **By column** |

Here is why the storage matters. The same table can be laid out in two ways:

```text
BY ROW (Postgres)                      BY COLUMN (ClickHouse)
[501, 4242, 120, paid]                 id:       501, 502, 503, ...
[502, 17,   80,  paid]                 customer: 4242, 17, 99, ...
[503, 99,   45,  late]                 amount:   120, 80, 45, ...
                                       status:   paid, paid, late, ...

"Show order 501": one place            "Sum of amount": read one line only
```

**In words**: on the left, everything about one order is together. One read gives the whole order. On the right, all amounts are together. To add up the amounts, the database reads only that line and skips the rest.

Imagine a table with 100 columns of equal size. A report needs 2 of them. A column store reads about 2% of the data. A row store reads everything.

Columns also compress very well. "paid, paid, paid, paid" becomes "paid × 4". That is why logs and metrics often live in a column store. ClickHouse is one of them, and the monitoring tool SigNoz uses it (Lesson 0014).

The other side of the coin: a column store is slow when you add, change or read single rows. Insert in large groups. Do not run your shop on it.

Many companies therefore keep two systems. The shop uses Postgres. A copy of the data goes to a column store for reports. This second system is called a **data warehouse**.

### 3.7 Describing data when it travels

Data does not only sit on a disk. It is also sent from one program to another. Then it must become a row of bytes. This is called **encoding** (or serialisation). The way back is **decoding**. (In Lesson 0030 you will meet the word "serialisable". It means something completely different there.)

| Format | A human can read it | Size | Shape is written down | Typical use |
| :--- | :--- | :--- | :--- | :--- |
| JSON | Yes | Large | Only if you add it yourself | Web APIs, logs, configuration |
| CSV | Yes | Medium | No | Tables for Excel |
| Protobuf | No | **Small** | **Yes**, in a `.proto` file | Services that talk to each other (gRPC) |
| Avro | No | Small | Yes | Event streams, data pipelines |

**Protobuf** is short for Protocol Buffers. **gRPC** is a way for services to call each other. It uses Protobuf.

Why is Protobuf smaller? Compare:

```text
JSON:      {"customer_id":4242,"amount":250}        33 bytes
Protobuf:  08 92 21 10 fa 01                          6 bytes
```

**In words**: JSON writes the field names every time. Protobuf writes only a small number for each field. Both sides have the `.proto` file, which says "field 1 is `customer_id`". For a few thousand records, the difference does not matter. For terabytes inside your own company, it matters a lot.

### 3.8 When the shape changes

You add a field `currency` to a payment. You release a new version of the app. During a rolling update (Lesson 0007), **old and new copies run at the same time**. So:

- New code reads data written by old code. There is no `currency` in it. If the new code can handle that, we call it **backward compatible**.
- Old code reads data written by new code. There is an unknown field in it. If the old code ignores it calmly, we call it **forward compatible**.

You need both during a rollout. With an app on a phone it takes even longer: some people install the update months later, or never.

Most accidents happen because people think only of the first. It is the easier one: when you write the new code, you know what the old data looks like. The second must be prepared early, because old code cannot know what you will invent next year. It must have learned from the beginning to skip unknown things.

| Change | Safe? | Why |
| :--- | :--- | :--- |
| Add an optional field | ✅ | Old code ignores it, new code uses a default when it is missing |
| Add a **required** field | ❌ | Old data does not have it |
| Remove an optional field | ⚠️ | Only when nobody reads it any more |
| Rename a field in JSON | ❌ | For everyone else, one field vanished and a new one appeared |
| Rename a field in Protobuf, same number | ✅ on the wire | Only the number is sent. (Code and JSON output still change) |
| Use an old Protobuf number again for something else | ❌ **Never** | Old data would be read with the wrong meaning |

> 🔎 **From here to 3.16, everything goes deeper.** On the first read, skip it and continue with Section 4. The labs and exercises do not need it.

### 3.9 More about tables and documents

**Models are layers.** The programmer thinks in customers and orders. The program stores them as tables or documents. The database turns these into bytes. The hardware turns bytes into electric signals. Each layer hides the one below it, so different people can work on different layers. But each model makes some things easy and other things awkward. That is why the choice matters so much.

**The mismatch.** Most programs work with **objects**: one customer object that contains its addresses. Tables want the same data in several flat pieces. Somebody must translate between the two. This is called the **object-relational mismatch**, or impedance mismatch. A helper library called an **ORM** (object-relational mapper) writes most of the translation. It cannot hide the difference completely.

**Look at the relationships.** This is the best way to choose:

| Relationship | Example | Fits well |
| :--- | :--- | :--- |
| One-to-many | One customer has several addresses. It looks like a tree | A document |
| Many-to-one | Many customers live in one city | Tables, with a join |
| Many-to-many | Customers write reviews of shops, and shops have many customers | Tables; if there are very many such links, a graph |

**Number or text?** You can write "Bergen" into every customer, or you can write the number 12 and keep one list of cities. The number means nothing to people, so it never has to change. The name lives in one place. So it is always spelled the same, it is quick to correct, it can be translated, and two cities with the same name do not get mixed up.

The list can also know more than the word does. If it says that Bergen lies in Norway, a search for customers in Norway finds them too. 

This is the main idea of **normalisation**: store each fact once. The opposite, **denormalisation**, copies the fact on purpose, to make reading faster. Then somebody must keep all copies equal.

A table row that points to another table contains a **foreign key**. A document that points to another document contains a **document reference**. Both are a number that is looked up when somebody reads.

**When the database cannot join.** Many document databases are weak at joins. Then your own code must ask several times and put the answers together. This is slower, and it moves the difficulty into your program. (Only a short list that seldom changes, such as the countries, is easy: keep it in the memory of the program.)

Also expect this: **data becomes more connected over time.** Today a school is only a word in a CV. Next year the school has its own page and logo, and the word must become a link.

**Everything in one place (locality).** A document lies on the disk in one piece. That is fast when you need the whole document. It is wasteful when you need one small field of a large document. Many changes also write the whole document again. So keep documents small, and do not nest them too deeply.

You can link to a whole document, but not to a piece inside it. You can only say "the second address in document 7". Tables can do something similar: some databases can store the orders of a customer directly next to the customer.

**Cutting a document into tables** is called **shredding**. If your data really is one tree that you always load as a whole, shredding only makes the code complicated.

**Changing the shape.** With documents, new code writes the new shape, and reading code must handle both shapes. With tables, you run a **migration**: `ALTER TABLE` adds a column. Adding a column is usually very quick, because the old rows stay as they are on the disk. The database shows an empty value for them. Filling it for millions of old rows is the slow part, because each row must be written again. You can also leave the old rows empty and fill the value when somebody reads it.

> #### 🔎 Going deeper (optional, skip on first read): why did tables win?
>
> - Around 1970, there were databases that stored data as **trees**. They had the same trouble as documents today: connections between trees were awkward.
> - Another design, the **network model**, let each record point to many others. To find a record, the programmer had to follow the pointers by hand, along a so-called **access path**. A new question often meant rewriting the program.
> - The relational model put all data openly into tables. A part of the database called the **query optimizer** finds the best path by itself. (It is the *planner* from the picture in Section 1.) Add an index, and old questions become faster without any change in the program. Building an optimizer is hard, but it has to be built only once.
> - Later came object databases and XML databases. Each one was called the future, and none replaced tables.
> - **NoSQL** became popular around 2009. Today people read it as "not only SQL". The reasons were: very large data, very many writes, free software, special questions, and the wish for flexible shapes.
> - The result is not one winner. Large companies use several kinds of databases next to each other. This is called **polyglot persistence**. And the kinds grow together: tables learned JSON, and document databases learned joins.
> - Some data needs its own special tools. Examples are the search for similar DNA, the data of large physics experiments, and the search in text.

### 3.10 Say what you want, not how to get it

There are two ways to order food.

- "Go to the kitchen, open the second drawer, take the knife, cut the bread..." This is **imperative**: a list of steps.
- "One cheese sandwich, please." This is **declarative**: you describe the result.

SQL is declarative. You write *which* rows you want. (Each product speaks its own small dialect of SQL. The common questions look the same everywhere, but special functions differ. So do not expect that a program for MySQL runs on Postgres without changes.) The query optimizer decides which index to use, and what comes first. This has three advantages:

1. The question is shorter and easier to read.
2. The database can become faster in the next version, and your question stays the same.
3. The database may split the work over many processors or machines, because you did not demand a fixed order of steps.

The other side of this freedom: SQL promises **no order of the rows**, unless you write `ORDER BY`. The rows may come in the same order for a year, and in another one after a clean-up.

You have met this idea before. A Kubernetes manifest says "three copies", and Kubernetes finds the way. The style rules of a web page (CSS) work like this too: "the chosen menu item is blue". When another item is chosen, the first one loses its colour by itself. Nobody has to write the step "take the blue away". That is a fourth advantage: a description stays true, and a list of steps is done only once.

There is a way between the two, called **MapReduce** (Lesson 0031). You write two small functions, and the system decides where and how often to run them. This only works if the functions are **pure**: they use only their input, and they change nothing else. Then the system can run them anywhere, and repeat them after a crash. But two functions are harder to write than one question. So many NoSQL systems later added a declarative language of their own. It often looks like SQL in new clothes.

### 3.11 More about graphs

In a **property graph**, both nodes and edges carry information:

- A **node** has a number, some properties (`name: Lena`), and lines that go in and out.
- An **edge** has a number, a start, an end, a **label** such as `LIVES_IN`, and its own properties.

Every node may be connected to every other node. So one graph can hold people, cities, events and companies together. New kinds of things can be added at any time. No schema says what may be connected with what. This is good for untidy facts: one country has states, another has regions, and for one person you know the city, for another only the country. You can follow the lines forwards and backwards.

You do not always need a special product for this. A graph also fits into two normal tables: one for the points and one for the lines. Each line stores where it starts and where it ends. Put an index on both columns, and you can follow the lines quickly in both directions.

**Cypher** is a language for such graphs. It draws the pattern that you are looking for:

```text
(person) -[:LIVES_IN]-> () -[:WITHIN*0..]-> (place {name: 'Europe'})
```

**In words**: find a person who lives somewhere. From there, follow `WITHIN` lines, zero or more times, until you reach Europe. The street is in a city, the city is in a country, the country is in Europe. You do not know in advance how many steps you need. The database decides where to begin. It may start with all people, or it may start with Europe and walk backwards, whichever is shorter.

The unknown number of steps is the hard part in normal SQL, because there you must write down each join. SQL can do it with `WITH RECURSIVE`, as in the lab, but the text becomes much longer.

> #### 🔎 Going deeper (optional, skip on first read): triples and rules
>
> - A **triple store** writes everything as short sentences with three parts: subject, predicate, object. For example `(Lena, lives in, Oslo)` or `(Lena, age, 33)`. If the object is another thing, the sentence is an edge. If the object is a plain value, it is a property. So this is a graph in other words.
> - **RDF** is a standard for such sentences, made for sharing data between websites. This dream was called the **semantic web**: pages that computers can read as well as people. It never became big, but triples are still a useful way to store connected data. In RDF, names are written as long web-like addresses. So your word "within" cannot be confused with another company's "within". **SPARQL** is the language for asking questions about RDF.
> - **Datalog** is older, and many later languages took ideas from it. You define small **rules** that create new facts: "A is inside C, if A is inside B and B is inside C." Rules can use other rules, and also themselves. So you build a complicated question from small, reusable pieces. This is too much for a quick question, and very strong for complicated data.
> - Graph databases are not the old network model again. You can jump directly to any node, there is no fixed plan of what may connect to what, and you can ask in a declarative language.

### 3.12 More about storage engines

**The simplest database in the world** is a text file. To save, you write a line at the end. To read, you look for the last line with your key. Writing is as fast as it can be. Reading gets slower with every new line, because you must look at all of them. Such a file, where you only add at the end, is called a **log**. This word does not only mean "messages of a program". The WAL is a log, and Lesson 0031 uses logs too.

Every storage engine is an answer to the question: how do we find things in there again?

**Answer 1: a hash index.** Keep a list in memory that says for each key: "the newest value starts at byte 6,400". Reading needs one jump. This is excellent when a few keys change very often, for example counters. It has two limits. All keys must fit into memory. And you cannot ask for a range, such as "all keys from A to C", because the list has no order.

What happens after a restart? The list was only in memory, so it is gone. The database could read all files again, but that takes long. So it saves a copy of the list to the disk from time to time.

**Answer 2: sorted files.** This is the LSM-tree from section 3.4. Here is why sorting helps so much:

1. **Merging is easy.** Read two sorted files side by side and always take the smaller key. This works even when the files are larger than the memory. If a key is in both files, the newer file wins.
2. **A small index is enough.** You are looking for "handle". You know where "hand" and "happy" begin. So you jump to "hand", and read a little further. Memory needs only one key for every few kilobytes.
3. **Blocks can be compressed** before they are written.

The sorted file is called an **SSTable** (Sorted String Table). The sorted list in memory is the **memtable**. If the power goes out, the memtable is gone, so each write also goes into a small log. When the memtable has become a file on the disk, that log can be thrown away. Range questions work, because the keys are in order.

**Why is "only add, never change" so fast and so safe?** Disks are much faster when they write one long piece than when they jump around. This is true for SSDs too. A crash cannot leave a value that is half old and half new, because old files are never touched.

Readers never meet a file that is just changing. Even during a merge, they go on using the old files. When the new file is complete, the database switches over and deletes the old ones. Often only one worker writes, and many can read at the same time. Merging also leaves no holes in the files. A **checksum**, a short control number for each record, shows whether a record was written only halfway.

**Answer 3: a B-tree** changes pages in place. Sometimes one change touches several pages, for example when a full page is split and the page above must learn about it. A crash in the middle would leave a broken tree. That is why the B-tree needs the WAL. It must also protect its pages with very short locks, called **latches**, when several workers use the tree at the same time.

**Which one is better?** Here is a fair comparison:

| | B-tree | LSM-tree |
| :--- | :--- | :--- |
| Usual strength | Reads | Writes, because it writes long pieces |
| Speed of the slowest requests | Steadier | Merging can disturb a request at a bad moment. You see it in p99 |
| Where is a key? | In exactly one place. This makes locks for transactions easier | Perhaps in several files |
| Data is written several times | Into the log and into the page | Into the log, and again at each merge |

These are only tendencies. The honest answer is: **test with your own kind of work.**

**Primary and secondary indexes.** The primary key names exactly one row. A **secondary index** is any other index, for example on `customer_id`. There, one value can belong to many rows. Secondary indexes are important for joins.

**Where is the row itself?** An index can point to a row that lives elsewhere, in the heap. Then the row exists once, however many indexes there are. If the row grows and must move to a new place, the database updates the indexes, or it leaves a note at the old place: "moved to there".

Or the index contains the whole row (a **clustered index**). That saves one jump. In MySQL, the other indexes then store the primary key instead of a place on the disk. So a long primary key makes every index larger. In between is the **covering index**: it carries a few extra columns, so that some questions never need the row at all. Every copied column makes reads faster, and costs space and slower writes.

> #### 🔎 Going deeper (optional, skip on first read): special indexes and memory
>
> - **Copy instead of overwrite.** Some B-trees write a changed page to a new place, and then change the pointer to it. A reader who still uses the old page is not disturbed.
> - **Other B-tree tricks.** Pages in the middle store only a short form of each key, so that more signposts fit. Neighbouring pages point to each other, so that a range can be read without going up again. The database tries to keep neighbours close together on the disk.
> - **Two dimensions at once.** "All restaurants inside this rectangle on the map" needs latitude *and* longitude. A normal index can only narrow down one of them. A **spatial index**, such as an R-tree, handles both together. (Another trick mixes the two numbers into one, so that a normal index can be used.) The same idea works for colours, or for date and temperature.
> - **Full-text search.** A search engine such as Elasticsearch keeps, for each word, the list of all documents that contain it. This is called an **inverted index**. It also finds words with a typing mistake. It counts how many letters must change. This number is called the **edit distance**.
> - **Databases in memory.** Memory became cheap, and many data sets are small. So some databases keep everything in memory. Memcached forgets everything after a restart, which is fine for a cache. Others save a log, write a picture of the data to the disk from time to time, or keep a copy on another machine.
>
>   Why are they faster? Not because they avoid *reading* the disk. A normal database also finds most pages in memory. They are faster because they do not have to translate their data into a form that fits on a disk. They can also offer special structures easily. Redis, for example, has sets and queues.
>
>   After a restart, the data must be loaded again. And look at the settings: Redis usually writes to the disk a moment *later*, so a crash can cost you the last second. Some of these databases can also move records that nobody has used for a long time to the disk, so that the data may be larger than the memory.

### 3.13 More about reports: the data warehouse

A large company has many shop-like systems: the website, the checkout, the stock, the staff. Nobody wants an analyst to run a heavy question on them in the middle of the day. So the data is copied into a **data warehouse**. The three steps have a name, **ETL**:

1. **Extract**: take the data out of the source systems, once a day or all the time.
2. **Transform**: clean it, and bring it into a shape that is good for questions.
3. **Load**: put it into the warehouse.

A small company often does not need a warehouse. Its data fits into one normal database, or even into a spreadsheet.

There is one more difference between the two worlds. The shop database shows the **state now**. The warehouse keeps the **history**: everything that ever happened. Reports from it help the managers to decide. Companies call this **business intelligence**.

From the outside, the two look alike, because you ask both of them in SQL. Inside, they are built very differently. Some products offer both under one name, but even they usually contain two engines.

**The star schema.** Most warehouses arrange their tables in the same way. In the middle is one huge **fact table**. Each row is one event: "this product was sold at this time". Around it are smaller **dimension tables**. They answer who, what, where, when and why.

```text
              products
                 │
  customers ── SALES ── shops        SALES = fact table, billions of rows
                 │                   the others = dimension tables, small
               dates
```

**In words**: a row in SALES holds a few numbers, such as the price, and the IDs of the customer, the product, the shop and the date. Drawn on paper, it looks like a star. Even the date can have its own table, because then it can say "this day was a public holiday". If a dimension is split again, for example products into brands and categories, the star becomes a **snowflake**. Analysts often prefer the star, because it needs fewer joins.

Store each event by itself, not only sums. Then you can still answer questions that nobody has thought of yet.

> #### 🔎 Going deeper (optional, skip on first read): why column stores are so fast
>
> - **Wide tables, narrow questions.** Fact tables often have more than 100 columns. A report uses four or five.
> - **Same order everywhere.** All column files keep the rows in the same order. So entry 23 of every file together makes row 23.
> - **Bitmaps.** A column has only a few different values, for example three countries. Then store one line of zeros and ones per country: "is row 1 Norway? is row 2 Norway?". Long runs of the same digit shrink to "500 zeros, 3 ones". This is called **run-length encoding**. A question such as "Norway or Italy" becomes one very fast operation on two bit lines. "Norway *and* paid" works too, with one line from each column, because the rows have the same order everywhere.
> - **The processor is happy too.** It can run through a small packed block of one column in a tight loop, without asking the main memory again and again. This is called **vectorised processing**.
> - **Sorting.** The rows can be sorted, for example by date and then by product. A question about last month then reads only a small part. The first sort column also compresses extremely well. The later ones do so less and less. You always sort whole rows, never one column alone. Otherwise nobody knows which values belong together.
> - **Several sort orders.** You need copies for safety anyway. Some warehouses sort each copy in a different way, and use the best copy for each question.
> - **Writing** is the weak side. The columns are sorted and packed tightly, so nobody can squeeze a row into the middle without writing all column files again. So writing uses the LSM idea: collect new rows in memory, then write them in one large piece. A question looks at both places.
> - **Results that are kept ready.** A normal **view** is only a saved question. A **materialised view** is a saved *answer*, stored on the disk. It is fast to read, but it must be updated when the data changes. A **data cube** is a grid of ready-made sums, for example by day and by product. It is very fast, but it can only answer questions about its own dimensions. So keep the raw data as well.

**Different bottlenecks.** A shop database mostly waits for the disk to *jump* to the right place, so indexes help. A warehouse mostly waits for the *flood* of data from the disk, so storing the data in little space helps.

### 3.14 More about formats, and how they grow

Inside a program, data is a web of connected objects in memory. Outside, it must be one line of bytes. So every program translates in both directions. (Encoding is not **encryption**. Encoding changes the form. Encryption hides the content.)

**Formats that belong to one programming language.** Java, Python and others can save their objects with one command. It is tempting, but avoid it for anything that lives longer than a moment:

- Other languages cannot read the data.
- ⚠️ It is dangerous. When a program decodes such data, the data may tell it to create any kind of object. An attacker can use this to run their own code.
- Old and new versions often do not understand each other.
- It is often slow and large.

**JSON, XML and CSV** can be read by people and by every language. That is worth a lot, above all between companies, because agreeing on *any* format is the hardest part. But know their weak points:

- **Numbers are vague.** In CSV and XML, nobody can see whether `42` is a number or a text. JSON does not say how exact a number is. Very large whole numbers (above about 9 quadrillion) become slightly wrong in JavaScript. So send very large IDs as text.
- **Raw bytes**, such as a picture, do not fit. People first turn them into text with **Base64**. This makes them about a third larger.
- **CSV has no schema.** And what if a value contains a comma? There are rules, but not every program follows them.
- Schemas exist for XML and JSON, but many teams do not use them.

There are also binary forms of JSON. They save only a little, because they still carry every field name.

**Binary formats with a schema.** Protobuf and **Thrift** work in the same way: each field has a number, called a **tag**. A small number also takes fewer bytes than a large one. An empty field is left out completely. From the schema, a tool generates program code for reading and writing. The rules for changes follow from the tags:

1. A new field gets a new number. Old code meets an unknown number and skips it.
2. A new field must be optional or have a default. Old data does not contain it.
3. You may remove only optional fields, and you may never use the number again.
4. You may change the name, but never the number.
5. Changing the type is risky. If a small number type becomes a large one, new code can read the old values. But old code may cut off large new values.
6. In Protobuf, a single value may become a list (`repeated`), because a list is only the same number several times. Old code then sees only the last value.

(Today's version, proto3, has no `required` fields any more, because rule 2 was broken too often.)

**Avro** goes another way: it has no numbers and no names in the data at all, only the values, one after the other. So how can anybody read it? The reader needs the schema of the **writer**, that is the exact version that was used when the data was written. 

The reader also has its own schema. Avro lays both next to each other and matches the fields by **name**. A field that the reader does not know is ignored. A field that is missing gets its default value. So the rule is: **only add or remove fields that have a default value.** Two more details: a field may be empty (`null`) only if the schema says so, which prevents mistakes. And if you rename a field, the reader's schema can list the old name as an **alias**.

Where does the reader get the writer's schema?

| Situation | Answer |
| :--- | :--- |
| One large file with millions of rows | The schema stands once at the beginning of the file |
| Single records in a database or a stream | Each record begins with a small version number. A list of all versions is kept in a **schema registry** |
| Two programs with an open connection | They agree on a version when they connect |

A schema registry is useful anyway. It is documentation that is always true. And it can check, *before* the release, whether a change is compatible.

Avro is comfortable when schemas are made automatically. For example, you can copy every table of a database into files, and make the schema from the column names. With Protobuf, somebody would have to look after the tag numbers. An Avro file also carries its schema with it. So you can open it and look inside, without making program code first.

**Is a schema a chain or a help?** You keep the freedom to change, as with JSON. In addition you get small data, true documentation, a check before the release, and help from your programming tools. The price is that you need a tool to look at the data.

The idea is old, and you use it every day. The TLS certificates of a website are written in such a format, with tags, from the 1980s (**ASN.1**). And most databases speak their own binary language on the network. A small library in your program, the **driver**, translates it.

### 3.15 Three ways in which data travels

Somebody encodes, somebody decodes. Who are they?

**1. Through a database.** One program writes, and another one reads later. Perhaps it is the same program, next year. Saving is like **sending a message to your future self**. Three things follow:

- New code must read old data, because **data lives longer than code**. You replace a program in five minutes. A row from five years ago is still there in its old form.
- Old code must cope with new data during a rolling update.
- ⚠️ There is a hidden trap. Old code reads a row with a new field that it does not know. It changes something else and writes the row back. If it is careless, **the new field is gone**. Old code must keep unknown fields as they are.

A copy for a backup or a warehouse is written in one go. So use the newest shape for all of it. This is also a good moment for a column format such as **Parquet**.

**2. Through a service.** A client asks, and a server answers. A server can be a client of the next server. In a company with **microservices**, each team can release its own service at any time. So old and new versions always run side by side, and the messages between them must be compatible.

- **REST** is a style that uses the web as it is: an address for each thing, and the normal web methods (Lesson 0017). It is easy to try with a browser or `curl`, and every language and proxy understands it. That is why most public interfaces use it. A REST interface can be described in a file with the **OpenAPI** format (earlier called Swagger).
- **SOAP** is an older standard with XML and very many extra rules. You need special tools for it. It still lives in some large companies.
- **RPC** (Remote Procedure Call) tries to make a call to another machine look like a call inside your own program. gRPC is a modern example. It is fast, and good inside one company. It can also send a stream of many messages in one call.

But a call over the network is **not** like a call inside the program, and pretending otherwise causes trouble:

| Inside the program | Over the network |
| :--- | :--- |
| Works or fails, depending on you | Can also fail because of the network or the other side |
| Always ends with a result or an error | Can end with "I do not know" (Lesson 0030) |
| No need to repeat | A repeat may do the work twice |
| Always about equally fast | Sometimes a millisecond, sometimes many seconds |
| Large objects cost nothing to pass on | Everything must be encoded and sent |
| One language | Both sides may have different types of numbers and texts |

Good modern tools show these differences instead of hiding them. Many give your program a **future** (also called a promise). It is like a ticket at a bakery: "your answer will come, or a failure will come". With several tickets you can ask three services at the same time and put the answers together. Many tools also find the address of the other service for you. This is **service discovery** (Lesson 0009).

*How do versions change here?* Inside your company, you can usually update the servers first and the clients afterwards. Then new servers must understand old questions, and old clients must understand new answers. So it is usually safe to add an optional field to the question, or a new field to the answer.

With other companies it is harder, because you cannot force them to update. You may have to offer an old version for years. Often, two versions run side by side, for example `/v1/` and `/v2/` in the address, or a version in a header. Or the server remembers for each customer which version they chose. There is no single agreed way.

**3. Through messages.** The sender gives the message to a broker, which keeps it until the receiver is ready. Lesson 0031 is about this. The rule stays the same: if the format is compatible in both directions, you can release senders and receivers in any order. A program that reads a message and passes it on must also keep the fields that it does not know.

> #### 🔎 Going deeper (optional, skip on first read)
>
> The **actor model** builds a whole program from small units called **actors**. Each one has its own private data, and works on one message at a time. So it needs no locks. Actors on different machines talk in the same way as actors on one machine. This fits better than RPC, because actors always expect that a message can get lost. The rule about old and new versions applies here too. Examples are Erlang, Akka and Orleans.

### 3.16 Which data store for which need?

You start a new program. Dozens of products promise to keep your data. How do you choose?

**Do not build your own.** Some programs begin by saving their data in a file of their own format. It works on the first day. Then somebody asks a question that the format cannot answer. Then a field is missing. Then two people save at the same moment, and one change is lost. Step by step, you write a bad database. A finished product has solved all this already.

**Begin with a relational database.** It protects your data with types, rules and transactions. It answers questions that nobody has thought of yet. And it is old. For data, old is good: a database needs many years until its worst faults are found and repaired. With a very new product, *you* are the one who finds them. So a boring choice is often the best one.

**Add another store only for a need that you really have.** Each one must be learned, watched, updated and backed up.

| Your need | Fits well |
| :--- | :--- |
| The main data of the company: customers, orders, money | A relational database |
| The same answer is needed very often | A cache, such as Redis, Valkey or Memcached |
| Pictures, films, documents | An object store, with a CDN in front |
| Data of uneven shape, or search in text | A document store or a search engine |
| Sums over millions of rows, measurements over time | A column store (3.6) |
| Work that can be done later | A message queue (Lesson 0031) |
| Many programs want to hear about each event | An event log (Lesson 0031) |

**How a cache works.** The most common way is called **cache-aside**. The program asks the cache first. If the answer is there, it is a **hit**. If not, it is a **miss**: the program asks the database, and puts the answer into the cache for next time. Another way is **write-through**. Each change goes into the cache and the database together. The cache is fresher, but writing takes longer. In both cases, the difficult question is the same: when is the saved answer too old?

A shared cache on its own server helps when you have many copies of a program. They all see the same answers, and a restart of the program does not empty it. Lesson 0032 gives more rules for caches.

**Files do not belong in the database.** You could save a picture in a table. But then the database grows quickly, each backup takes longer, and the pictures push useful rows out of its memory. So keep the file somewhere else, and store only its name in the table.

That other place could be a file server. But then you must care for free space, access rights and a second server for the bad day. An **object store** does this for you. You give it a file and a name, and it gives you an address. It has no real folders, and you replace a file as a whole. Amazon S3 is the famous one, and MinIO speaks the same language.

**A CDN brings files closer to people.** A CDN (content delivery network) keeps copies on servers around the world. The visitor gets the file from a place nearby. This is faster, and your own servers have less work. A CDN also absorbs many attacks, and some can run small pieces of code. It is good for content that is the same for everybody. It is dangerous for personal pages: a wrong setting could show one customer the page of another.

Three headers (Lesson 0017) decide how this works:

- `Content-Type` says what the file is. If it is wrong, the browser may offer a download instead of showing the page.
- `Cache-Control` says how long a copy may be used, for example `max-age=3600` for one hour.
- `ETag` is a fingerprint of the content. The browser asks: "Do you still have this version?" If yes, the server answers `304`, and the file is not sent again.

Allow access to the store only through the CDN. Otherwise people can go around it, together with its protection and its limits.

**When one relational database is not enough.** First make the machine bigger. Then add read copies (Lesson 0029). Very many companies never need more. After that come two families:

- **NoSQL** databases spread data over many machines, and usually give up joins or some of the transactions.
- **NewSQL** databases try to keep SQL and transactions *and* spread the data. Examples are CockroachDB and Google Spanner.

Both families are younger, and a system of many machines has more ways to fail. Choose them when you have the need *and* people who can look after them.

**Will it still exist in ten years?** Your data will. A product from a small company may disappear, change its price or change its licence. Things that have already lived for thirty years will probably live some more. So look at the age of a product, the number of its users, and how you would get your data out again.

**The program should use a small login, too.** Do not let `shop-api` work as the administrator of the database. Give it a user that may only read and write its own tables (Lesson 0037).

---

## 4. Decision Tree

```text
What kind of data do I have?
│
├── Money, orders, users, clear rules ────────► relational (start with Postgres)
├── Whole documents, very different shapes ───► document, or a JSON column in Postgres
├── "Who is connected to whom, how far?" ─────► graph, or a recursive query in Postgres
└── I am not sure ────────────────────────────► Postgres. It is a good first choice

What kind of work is it?
│
├── Many small reads and writes ──────────────► row store (Postgres, MySQL)
├── Big sums over millions of rows ───────────► column store (ClickHouse)
└── A flood of writes, day and night ─────────► an LSM database (Cassandra, ScyllaDB)

A query is slow. Do I need an index?
│
├── It returns a few rows out of very many ───► probably yes
├── It returns half of the table ─────────────► no, an index does not help
├── The table has 200 rows ───────────────────► no
└── The table gets far more writes than reads ► be careful, every index slows writes
```

---

## 5. Tradeoffs

| You want | You pay with |
| :--- | :--- |
| Fast searches (indexes) | Slower writes, more disk |
| Data in one place only (normalised tables) | Joins |
| Everything in one document | Repeated data, harder to update |
| Very fast writes (LSM) | Background merging, slower reads of old data |
| Fast reports (columns) | Slow changes of single rows |
| No lost data after a crash (WAL and waiting for the disk) | Some speed for each write |
| Small messages (Protobuf) | You cannot read them with your eyes |
| Flexible shapes (schema-on-read) | Every reader must handle every old shape |

**Normalised** means that each fact is stored only once.

**About speed and safety.** Some databases let you switch off "wait for the disk". It becomes faster, and after a crash the last moments are gone. That may be fine for a page counter. It is not fine for payments. Know which one you have.

---

## 6. Hands-on: Look Inside a Real Database

You need Docker. The timings below are examples. Your laptop will be faster or slower. Look at the *difference*, not at the exact number.

### 6.1 Start Postgres

1. Start the container:
   ```bash
   docker run -d --name pg-lab -e POSTGRES_PASSWORD=practice-only postgres:17
   ```
   `-d` means in the background. `-e` sets a practice password. We do not open a port, so nobody outside can reach it.
   **What you should see**: a long container ID.
2. Open the Postgres command line, `psql`, inside the container:
   ```bash
   docker exec -it pg-lab psql -U postgres
   ```
   `-it` gives you an interactive screen. `-U postgres` is the user name.
   **What you should see**: a prompt that looks like `postgres=#`. From now on, you type SQL here. Every SQL command ends with a semicolon `;`. If you see `postgres-#` with a minus sign, Postgres is still waiting for that semicolon.
   **If you see an error about a connection**: the database needs a few seconds for its first start. Try again.
3. Switch on the stopwatch:
   ```sql
   \timing on
   ```
   **What you should see**: `Timing is on.` Each command now shows its time.

### 6.2 Fill a table with one million rows

1. Create a table:
   ```sql
   CREATE TABLE payments (
     id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
     customer_id int NOT NULL,
     amount      int NOT NULL,
     status      text NOT NULL,
     created_at  timestamptz NOT NULL
   );
   ```
   **Line by line**:

   | Line | Meaning |
   | :--- | :--- |
   | `id bigint GENERATED ...` | A number that the database gives to every row by itself |
   | `PRIMARY KEY` | This number is unique, and it gets an index automatically |
   | `customer_id int NOT NULL` | A whole number, and it may not be empty |
   | `status text` | Any text |
   | `created_at timestamptz` | A moment in time, with time zone |

   **What you should see**: `CREATE TABLE`.
2. Add one million invented payments:
   ```sql
   INSERT INTO payments (customer_id, amount, status, created_at)
   SELECT (random() * 99999)::int,
          (random() * 900 + 100)::int,
          'paid',
          now() - random() * interval '365 days'
   FROM generate_series(1, 1000000);
   ```
   `generate_series(1, 1000000)` counts from 1 to one million. For each number, the database makes one row with random values: a customer between 0 and 99,999, an amount between 100 and 1,000, and a moment in the last year.
   **What you should see**: `INSERT 0 1000000` after some seconds.
3. Let Postgres learn about the new data:
   ```sql
   ANALYZE payments;
   ```
   It collects statistics, such as "how many different customers are there?". It needs them to choose good plans.

### 6.3 Search without an index

1. Ask for one customer, and ask *how* the database does it:
   ```sql
   EXPLAIN ANALYZE SELECT * FROM payments WHERE customer_id = 4242;
   ```
   `EXPLAIN` shows the plan. `ANALYZE` also runs the query and measures it.
   **What you should see** (shortened):
   ```text
    Gather  (cost=1000.00..15554.33 rows=10 width=33) (actual time=2.1..38.4 rows=11 loops=1)
      Workers Planned: 2
      ->  Parallel Seq Scan on payments  (actual time=1.5..31.0 rows=4 loops=3)
            Filter: (customer_id = 4242)
            Rows Removed by Filter: 333330
    Execution Time: 38.5 ms
   ```
   **How to read it**, from the inside to the outside:
   - `Seq Scan` is a **sequential scan**: read the whole table from start to end. This is the shoebox.
   - `Parallel` and `Workers Planned: 2`: three processes shared the work, two helpers and the main one.
   - `Rows Removed by Filter: 333330`: each process looked at this many rows for nothing.
   - `rows=11`: only about ten rows were wanted.
   - `Execution Time`: the total.

   Three more details, so that they do not confuse you:
   - `cost` is an estimate in points, not in milliseconds. You can skip it today.
   - `loops=3` means that three processes ran this step. `rows=4` is the average for each of them, rounded. That is why it says 11 at the top.
   - *Heap*, which you will see in the next step, is the Postgres word for the file that holds the rows of the table.

### 6.4 Add an index and measure again

1. Create the index:
   ```sql
   CREATE INDEX payments_customer_idx ON payments (customer_id);
   ```
   ⚠️ On a busy production table, this normal form blocks writes while it works. There you use `CREATE INDEX CONCURRENTLY`, which is slower but lets people keep working.
2. Ask again:
   ```sql
   EXPLAIN ANALYZE SELECT * FROM payments WHERE customer_id = 4242;
   ```
   **What you should see** (shortened):
   ```text
    Bitmap Heap Scan on payments  (actual time=0.03..0.05 rows=11 loops=1)
      Recheck Cond: (customer_id = 4242)
      ->  Bitmap Index Scan on payments_customer_idx  (actual time=0.02..0.02 rows=11 loops=1)
            Index Cond: (customer_id = 4242)
    Execution Time: 0.08 ms
   ```
   `Index Scan` is the folder with tabs. The time fell from many milliseconds to a small part of one. That is often several hundred times faster.
   A **bitmap** scan means: first collect all addresses from the index, then visit the table pages in order.
3. See what the index costs on the disk:
   ```sql
   SELECT pg_size_pretty(pg_relation_size('payments')) AS table_size,
          pg_size_pretty(pg_relation_size('payments_customer_idx')) AS index_size;
   ```
   **What you should see**: a table of roughly 60 MB, and an index of several MB. The second one is the price.
4. Now ask a question where the index does not help:
   ```sql
   EXPLAIN SELECT * FROM payments WHERE customer_id > 10;
   ```
   **What you should see**: `Seq Scan` again. Almost all rows match. Jumping back and forth between index and table would be slower than reading everything once. **The database ignores your index on purpose.** This is a good decision, not a bug.

### 6.5 Average against percentile

1. Create invented response times. About 97 of 100 are fast, and 3 are very slow:
   ```sql
   CREATE TABLE requests AS
   SELECT CASE WHEN random() < 0.97
               THEN 40 + (random() * 60)::int
               ELSE 800 + (random() * 2000)::int
          END AS ms
   FROM generate_series(1, 10000);
   ```
   `CASE WHEN ... THEN ... ELSE ... END` means "if, then, otherwise". `ms` is short for milliseconds.
2. Compare the numbers:
   ```sql
   SELECT round(avg(ms)) AS average,
          percentile_cont(0.50) WITHIN GROUP (ORDER BY ms) AS p50,
          percentile_cont(0.95) WITHIN GROUP (ORDER BY ms) AS p95,
          percentile_cont(0.99) WITHIN GROUP (ORDER BY ms) AS p99
   FROM requests;
   ```
   **What you should see** (roughly):
   ```text
    average | p50 | p95 |  p99
   ---------+-----+-----+--------
        122 |  71 |  99 |   2130
   ```
   **How to read it**: the typical user waits 71 ms. The average says 122 ms, and almost nobody waited that long. The average does not tell you that some people waited more than two seconds. p99 does.

### 6.6 Documents inside Postgres

1. Create a table with a JSON column and two products of different shape:
   ```sql
   CREATE TABLE products (id int PRIMARY KEY, data jsonb NOT NULL);
   ```
   ```sql
   INSERT INTO products VALUES
     (1, '{"name": "T-shirt", "size": "M", "color": "blue"}'),
     (2, '{"name": "Kettle", "litres": 1.7, "color": "blue"}');
   ```
   `jsonb` stores JSON in a form that the database can search. (If you save JSON in a normal `text` column, the database sees only one long text. It cannot search inside.)
2. Search inside the documents:
   ```sql
   SELECT id, data->>'name' AS name FROM products WHERE data @> '{"color": "blue"}';
   ```
   `->>` takes one field out as text. `@>` means "contains".
   **What you should see**: both products. One has a size and the other has litres, and the table accepts both.
3. Ask for a field that one of them does not have:
   ```sql
   SELECT id, data->>'size' AS size FROM products;
   ```
   **What you should see**: `M` for the first one and an empty field for the second one. No error. The reader must decide what "empty" means. This is schema-on-read.

### 6.7 A small graph

1. Store which service calls which:
   ```sql
   CREATE TABLE calls (caller text, callee text);
   ```
   ```sql
   INSERT INTO calls VALUES ('web','cart'), ('web','search'), ('cart','database'), ('search','database'), ('cron','cart');
   ```
2. Ask: "If `database` stops, who suffers, directly or indirectly?"
   ```sql
   WITH RECURSIVE affected AS (
     SELECT caller FROM calls WHERE callee = 'database'
     UNION
     SELECT c.caller FROM calls c JOIN affected a ON c.callee = a.caller
   )
   SELECT * FROM affected;
   ```
   **What you should see**: `cart`, `search`, `web` and `cron`.
   **How it works**: the first part finds the direct callers. The second part repeats: who calls those? It stops when it finds nobody new. If you ask such questions all day, a graph database makes them shorter and more comfortable.

### 6.8 Pull the plug and watch the diary

1. Look at the current position in the diary:
   ```sql
   SELECT pg_current_wal_lsn();
   ```
   **What you should see**: something like `0/1A2B3C40`. It is a bookmark: it says how far the diary has been written. **LSN** means Log Sequence Number.
2. Save one special payment:
   ```sql
   INSERT INTO payments (customer_id, amount, status, created_at) VALUES (777777, 1, 'before-crash', now());
   ```
   **What you should see**: `INSERT 0 1`. The database has promised to keep it.
3. Look at the position again with the same command as in step 1. It has moved forward.
4. Leave `psql`:
   ```sql
   \q
   ```
5. Kill the database without any warning. This is like pulling the plug:
   ```bash
   docker kill pg-lab
   ```
6. Start it again:
   ```bash
   docker start pg-lab
   ```
7. Read what it said about the crash:
   ```bash
   docker logs --tail 15 pg-lab
   ```
   **What you should see** (shortened):
   ```text
   LOG:  database system was not properly shut down; automatic recovery in progress
   LOG:  redo starts at 0/1A2B1F88
   LOG:  redo done at 0/1A2B4D10
   LOG:  database system is ready to accept connections
   ```
   **How to read it**: "redo" means "do it again". Postgres read the diary, from the last safe point to the end, and repeated the changes.
   **If the last line is missing**, you were too fast. Wait a few seconds and run the command again.
8. Is the payment still there?
   ```bash
   docker exec pg-lab psql -U postgres -c "SELECT id, status FROM payments WHERE customer_id = 777777"
   ```
   **What you should see**: one row with `before-crash`. The promise was kept.
   **If you see `the database system is starting up`**: it is still reading its diary. Wait a few seconds and ask again.

### 6.9 Clean up, at the very end

**Do the exercises in Sections 10 and 12 first.** They use this database with its million rows. To pause, use `docker stop pg-lab`. To continue, use `docker start pg-lab`.

⚠️ When you have finished everything, this deletes the practice database with all its data:

```bash
docker rm -f -v pg-lab
```

---

## 7. Reading Real Examples Line by Line

### 7.1 A Protobuf file

```protobuf
syntax = "proto3";

message Payment {
  int64  customer_id = 1;
  int32  amount      = 2;
  string currency    = 3;
  reserved 4;
}
```

| Line | Meaning |
| :--- | :--- |
| `syntax = "proto3";` | The version of the Protobuf language |
| `message Payment {` | One kind of message, with a name |
| `int64 customer_id = 1;` | Type, name, and **field number**. The number is what travels, not the name |
| `string currency = 3;` | Added later. Old programs skip the unknown number 3 |
| `reserved 4;` | Number 4 was used in the past and was removed. Nobody may use it again |

The numbers are the real contract. You may change a name, with care. You may never change the meaning of a number.

### 7.2 A safe column rename

You want to rename `amount` to `amount_cents`, while the app keeps running. A direct rename breaks every old copy of the app in the same second. Do it in small steps:

```text
Step 1  Add the new column amount_cents. It may be empty.      old app: fine
Step 2  Release an app that writes BOTH and reads the old one. old app: fine
Step 3  Copy the old values into the new column, in small groups. Check that no row is missing.
Step 4  Release an app that reads the new one, and still writes both.
Step 5  Allow the OLD column to be empty.
Step 6  Release an app that uses only the new one.
Step 7  Later, when you are sure: delete the old column.
```

Two steps are often forgotten:

- **Step 3 must be complete before step 4.** Otherwise the app reads empty values.
- **Step 5 is needed if the old column is `NOT NULL`**, like `amount` in our lab. The app of step 6 no longer fills it. Without step 5, every new payment would fail with `null value in column "amount"`. The command is:

  ```sql
  ALTER TABLE payments ALTER COLUMN amount DROP NOT NULL;
  ```

**In words**: first you make room for both shapes, then you move, then you remove the old one. This pattern is called **expand and contract**. Lesson 0033 uses it for releases. Every step can be undone, except the last.

### 7.3 A column store table (read along)

📖 You do not need to run this. It is ClickHouse SQL for log lines.

```sql
CREATE TABLE logs (
  time     DateTime,
  service  LowCardinality(String),
  level    LowCardinality(String),
  message  String
)
ENGINE = MergeTree
PARTITION BY toDate(time)
ORDER BY (service, time)
TTL time + INTERVAL 10 DAY;
```

| Line | Meaning |
| :--- | :--- |
| `LowCardinality(String)` | A text with only a few different values. It is stored very compactly |
| `ENGINE = MergeTree` | Sorted parts that are merged in the background |
| `PARTITION BY toDate(time)` | One group of files per day. A whole day can be dropped at once |
| `ORDER BY (service, time)` | How the rows are sorted on the disk. Searching for one service is fast |
| `TTL ... 10 DAY` | **Time to live**: delete rows after 10 days, automatically, during merges |

---

## 8. What Can You Change?

| Setting or choice | Where | Effect | Take care |
| :--- | :--- | :--- | :--- |
| Which columns have an index | `CREATE INDEX` | Faster searches | Every index slows down writes |
| Order of columns in an index | `(customer_id, created_at)` | Decides which questions it helps | Put the column you always filter by first |
| `shared_buffers` | Postgres configuration | Memory for pages. A common start is a quarter of the memory | Needs a restart |
| `synchronous_commit` | Postgres configuration | `off` is faster | After a crash, the last moments can be lost |
| `max_wal_size` | Postgres configuration | How much diary may collect before the tables are brought up to date | Bigger means fewer pauses, but a longer recovery |
| Statistics | `ANALYZE` | Better plans | Normally automatic. Run it by hand after a big import |
| Keep data for how long | TTL, or dropping old partitions | Saves disk | Ask who needs the old data |

**Find indexes that nobody uses:**

```sql
SELECT indexrelname, idx_scan FROM pg_stat_user_indexes ORDER BY idx_scan;
```

`idx_scan` counts how often each index was used. A zero for many weeks is a candidate for removal. But do not remove primary keys or unique indexes. They also protect rules.

---

## 9. Troubleshooting: Three Stories

### Story 1: "The shop is slow since we have more customers"

1. **Symptom**: the page "my payments" takes four seconds. A year ago it was instant. Nobody changed the code.
2. **Gather**: take the query from the log and run it with `EXPLAIN ANALYZE`. The plan says `Seq Scan`, and `Rows Removed by Filter` is very large.
3. **Think**: the query always read the whole table. With 5,000 rows nobody noticed. With 5 million rows everybody does.
4. **Fix**: `CREATE INDEX CONCURRENTLY` on the column in the `WHERE` part.
5. **Check**: run `EXPLAIN ANALYZE` again. You want to see an index scan.
6. **Prevention**: test with a realistic amount of data. A test database with 100 rows hides this problem.

### Story 2: "The disk of the database is full"

1. **Symptom**: an alert says 95% full. The tables together use only a third of the disk.
2. **Gather**: ask Postgres for the size of the diary:
   ```sql
   SELECT pg_size_pretty(sum(size)) FROM pg_ls_waldir();
   ```
   It says 180 GB.
3. **Think**: Postgres keeps diary pages until nobody needs them. Who still needs them? There are two usual answers:
   - The archive for backups does not work, so the pages wait.
   - A copy (replica) is gone, but its bookmark is still there. This bookmark is called a **replication slot** (Lesson 0029).
4. **Fix**: repair the archive, or remove the forgotten slot. Then Postgres cleans up by itself.
5. ⚠️ **Never delete files in the `pg_wal` folder by hand.** The diary is what saves you after a crash. Without it, the database may not start again.

### Story 3: "Half of the requests fail during the release"

1. **Symptom**: during a rolling update, about half of the requests show an error. When the update is finished, everything is fine.
2. **Gather**: the errors come only from old copies of the app. The log says: `column "amount" does not exist`.
3. **Cause**: the new release renamed a column at its start. The old copies still ask for the old name.
4. **Fix now**: finish the rollout quickly, or bring the old column back.
5. **Prevention**: expand and contract (section 7.2). The rule for every release is: **the database must work with the old and the new app at the same time.**

### If you see X, look at Y

| What you see | Where to look |
| :--- | :--- |
| `Seq Scan` on a large table for a few rows | A missing index |
| The index exists but is not used | Too many matching rows, old statistics (`ANALYZE`), or a function around the column, such as `lower(email)` |
| Average is fine, but users complain | Look at p95 and p99 |
| Writes became slow after "tuning" | Count the indexes on that table |
| Deleted a lot, but the disk is still full | Postgres marks the old rows as free space and uses it for new rows. The file does not become smaller. LSM and column stores free it later, during merges |
| ClickHouse says `Too many parts` | Many tiny inserts. Insert in larger groups |

---

## 10. Key Callouts

### ⚠️ Exam Alert

These questions come up in interviews and database exams:

- An index speeds up reads and slows down writes.
- p99 = 300 ms means that 99% of the requests finished in 300 ms or less.
- WAL: the log is written **before** the data pages.
- OLTP fits row stores. OLAP fits column stores.
- Backward compatible: new code reads old data. Forward compatible: old code reads new data.

### 🧠 Retrieval Practice

1. Why can an average hide a serious problem?
2. What happens between "INSERT" and "OK" inside the database?
3. Why does a report over one column run faster in ClickHouse than in Postgres?

### ⚡ Common Mistake

Adding an index for every slow query, one after the other, until the table has fifteen of them. Each one helped a little. Together they made every write slow. Before you add an index, look whether an existing one could be extended.

### 📋 Key Concept

**A database is a set of choices about where to do the work.** An index does work at write time, to save work at read time. A log does extra work now, to save your data later. When you know where the work happens, you know where the slowness comes from.

### 💡 Pro Tip

`EXPLAIN (ANALYZE, BUFFERS)` also shows how many pages were read. `shared hit` means from memory. `read` means from outside this memory, often from the disk. If a query is slow only the first time, this explains why.

⚠️ `EXPLAIN ANALYZE` really **runs** the command. Never put it in front of a `DELETE` or `UPDATE` in production. Plain `EXPLAIN` runs nothing.

### 🔬 Hands-On Exercise

Measure the price of an index. Use the `payments` table from the lab, in `psql`, with `\timing on`.

1. Insert 200,000 more rows. Use the command from 6.2 with `generate_series(1, 200000)`. Write down the time.
2. Create three more indexes:
   ```sql
   CREATE INDEX ON payments (amount);
   ```
   ```sql
   CREATE INDEX ON payments (created_at);
   ```
   ```sql
   CREATE INDEX ON payments (status, amount);
   ```
3. Insert 200,000 rows again, and compare.
   **What you should see**: the second insert takes clearly longer. The rows are the same, but now the database has five indexes to update instead of two.

---

## 11. Cheat Sheet

| Goal | Command |
| :--- | :--- |
| Start a practice database | `docker run -d --name pg-lab -e POSTGRES_PASSWORD=practice-only postgres:17` |
| Open `psql` | `docker exec -it pg-lab psql -U postgres` |
| List tables with sizes | `\dt+` |
| Show one table and its indexes | `\d payments` |
| Show the plan, run nothing | `EXPLAIN SELECT ...;` |
| Show the plan and the real time | `EXPLAIN ANALYZE SELECT ...;` |
| Create an index on a busy table | `CREATE INDEX CONCURRENTLY name ON table (column);` |
| Update the statistics | `ANALYZE table;` |
| Size of a table with its indexes | `SELECT pg_size_pretty(pg_total_relation_size('payments'));` |
| Position in the diary | `SELECT pg_current_wal_lsn();` |
| Leave `psql` | `\q` |

| Idea | One sentence |
| :--- | :--- |
| Fault / failure | One part breaks / the whole service stops |
| p50, p95, p99 | Typical, unlucky, unluckiest user |
| B-tree | Sorted pages, changed in place, good for reading |
| LSM-tree | New sorted files, merged later, good for writing |
| WAL | Diary first, tables later |
| Row / column store | One order fast / one sum fast |
| Expand and contract | Add the new, move, then remove the old |
| Work at write time or read time | An index, a cache or a ready-made list moves work from reading to writing |
| Declarative | Say what you want, and let the system find the way |
| Star schema | One big table of events, small tables around it |
| Unknown fields | Old code must keep them when it writes data back |
| Data lives longer than code | Old rows stay in their old shape for years |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Explain the difference between a fault and a failure. Give your own example.
2. Why does an index not help when a query returns 80% of the rows?
3. What is a tombstone in an LSM database, and why does it exist?
4. A colleague says: "JSON has no schema, so we never have schema problems." What do you answer?

### B. Command Practice (predict before running)

1. You run `EXPLAIN SELECT * FROM payments WHERE id = 500;` in the lab. You never created an index on `id`. Will you see a sequential scan?
2. You run `EXPLAIN DELETE FROM payments;`. How many rows are deleted?
3. You run `SELECT data->>'weight' FROM products;`. No product has a weight. What do you see?

### C. Output Reading

```text
 Seq Scan on orders  (cost=0.00..97331.00 rows=1 width=64) (actual time=812.4..1650.9 rows=1 loops=1)
   Filter: (tracking_code = 'AB-993-1'::text)
   Rows Removed by Filter: 4999999
 Execution Time: 1651.0 ms
```

1. How many rows did the database read, and how many did it need?
2. What would you do?
3. Is this query still a problem if it runs once a month?

### D. Troubleshooting Scenario

The dashboard says: average response time 90 ms, everything green. The support team gets angry calls. The callers are all large customers.

- **Hint 1**: What does the average hide?
- **Hint 2**: What do large customers have more of?

### E. Practical Challenge

Use the lab database.

1. Make this query fast: `SELECT * FROM payments WHERE customer_id = 4242 AND created_at > now() - interval '30 days';`
2. Compare an index on `(customer_id)` with one on `(customer_id, created_at)`.
3. Find out with `EXPLAIN ANALYZE` which one is used, and with `pg_relation_size` what it costs.
4. Decide: is the second index worth it here? Give a reason.

### F. Competency Checklist

- [ ] I can explain reliability, scalability and maintainability with everyday examples.
- [ ] I can read p50, p95 and p99.
- [ ] I can choose between tables, documents and graphs.
- [ ] I can read a simple `EXPLAIN ANALYZE` and spot a missing index.
- [ ] I can explain B-tree, LSM-tree and WAL without technical words.
- [ ] I can say why reports and shops should not share one database under heavy load.
- [ ] I can plan a column rename without breaking the old version of the app.

### Multiple-Choice Assessment

#### Question 1
A service has p50 = 50 ms and p99 = 4 s. What is true?
- A) Every user waits about 2 seconds.
- B) Half of the requests take 50 ms or less, and about 1 in 100 takes 4 seconds or more.
- C) 99% of the requests take 4 seconds.
- D) The service is fast for everybody.

#### Question 2
Why does the database write the WAL before it changes the table?
- A) To save disk space
- B) To make reading faster
- C) So that it can repeat the change after a crash
- D) Because the table is locked

#### Question 3
Your team wants yearly sales reports over 2 billion rows. The queries use 3 of 80 columns. What fits best?
- A) A row store with an index on every column
- B) A column store
- C) A graph database
- D) JSON files

#### Question 4
Which change to a Protobuf message is dangerous?
- A) Adding a new optional field with a new number
- B) Using the number of a removed field for a new field
- C) Adding `reserved` for a removed number
- D) Leaving a field empty

---

## Answer Key

### Section A
1. A fault is one broken part. A failure is when users cannot use the service. Example: one of three web servers crashes (fault), but the other two answer, so nobody notices (no failure).
2. The database would jump from the index to the table for almost every row. Reading the table once from start to end is faster.
3. It is a note that says "this was deleted". Old files are never changed, so the database cannot remove the value directly. The note hides it until a merge removes both.
4. The schema still exists, but nobody checks it. Every program that reads the data must know the old and the new shapes. The problems appear later, in the reader.

### Section B
1. No. `id` is the primary key, and a primary key gets an index automatically. You will see `Index Scan using payments_pkey`.
2. None. `EXPLAIN` without `ANALYZE` only shows the plan.
3. Two rows with empty values. A missing field gives `NULL`, which means "no value". It is not an error.

### Section C
1. It read 5,000,000 rows (4,999,999 removed plus 1 kept) and needed 1.
2. Create an index on `tracking_code`. If each code is used only once, a **unique** index also protects that rule.
3. Probably not. 1.6 seconds once a month hurts nobody. The index would slow down every new order. But if customers use it on a web page, it is a problem.

### Section D
The average hides the slow end. Large customers have more orders, so their queries read more rows. Look at p95 and p99, and look at the slowest queries. Then test with the data of a large customer. An alert on p99 would have shown this before the calls.

### Section E
1. The query already uses `payments_customer_idx`. It finds about ten rows and then throws away the older ones.
2. `CREATE INDEX payments_customer_time_idx ON payments (customer_id, created_at);`
3. Run `ANALYZE payments;` and then `EXPLAIN ANALYZE`. Postgres will probably choose the new index. It is clearly larger than the first one, because it stores two values, and because almost every pair is different.
4. For ten rows per customer, the gain is tiny, so the second index is not worth it. It would be worth it for customers with 100,000 payments each. If you do create the second one, you can remove the first, because the new index also helps for `customer_id` alone.

### Multiple-Choice Answers

**Question 1: B**
- **Why B is right**: this is the meaning of the two percentiles.
- **Why A is wrong**: a percentile is not an average, and the middle between two percentiles means nothing.
- **Why C is wrong**: it is the other way round. 99% take 4 seconds *or less*.
- **Why D is wrong**: one in a hundred waits at least 80 times longer than the typical user.

**Question 2: C**
- **Why C is right**: after a crash, the database reads the log and repeats what is missing in the tables.
- **Why A is wrong**: the log needs extra space.
- **Why B is wrong**: normal reads do not use the log.
- **Why D is wrong**: the WAL has nothing to do with table locks.

**Question 3: B**
- **Why B is right**: it reads only the 3 columns it needs, and compresses them well.
- **Why A is wrong**: a sum over billions of rows must read them all. Indexes do not help there, and 80 indexes would make writing very slow.
- **Why C is wrong**: graphs are for connections, not for sums.
- **Why D is wrong**: every report would read and decode everything.

**Question 4: B**
- **Why B is right**: old data and old programs still use this number with the old meaning. The value would be misunderstood without any error.
- **Why A is wrong**: this is the normal, safe way. Old programs skip it.
- **Why C is wrong**: `reserved` is the protection against the mistake in B.
- **Why D is wrong**: an empty field gets its default value. The reader must expect that.

---

## Where to go next

Go to **Lesson 0029: Replication and Partitioning**. So far everything was on one machine. Next, you will keep copies on several machines, watch one of them fall behind, and see what happens when the leader dies.

## Further reading

- Martin Kleppmann, *Designing Data-Intensive Applications*, 1st edition (2017):
  - Chapter 1 "Reliable, Scalable and Maintainable Applications"
  - Chapter 2 "Data Models and Query Languages"
  - Chapter 3 "Storage and Retrieval"
  - Chapter 4 "Encoding and Evolution"
- PostgreSQL documentation, "Using EXPLAIN" and "Reliability and the Write-Ahead Log": `https://www.postgresql.org/docs/current/`
- Yevgeniy Brikman, *Fundamentals of DevOps and Software Delivery*, Part 9 "How to Store Data"
