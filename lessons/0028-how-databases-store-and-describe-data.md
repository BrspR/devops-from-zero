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
| First | Sections 1 and 2, then 3.2 and 3.3 | 6.1 to 6.5: an index, and percentiles |
| Second | 3.1 | 6.6 and 6.7: documents and a graph |
| Third | 3.4 and 3.5 | 6.8: pull the plug |
| Fourth | 3.6 to 3.8, and Sections 4, 5 and 7 to 9 | The exercises, then 6.9 |

The lab database can wait between two sittings. If you restarted your laptop, start it again with `docker start pg-lab`.

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| Database | A program that stores data, and finds it again quickly and safely |
| PostgreSQL (Postgres) | A popular free database that stores data in tables |
| SQL | Structured Query Language: the language for asking questions to such a database |
| Query | One question or command that you send to a database |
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

There are three groups of faults:

| Group | Example | What helps |
| :--- | :--- | :--- |
| Hardware | A disk dies, the power goes out | Copies on other machines (Lesson 0029), the write-ahead log |
| Software | A bug that hits all servers at the same time | Tests, monitoring, slow rollouts |
| People | Someone deletes the wrong table | Backups, reviews, safe practice environments |

Mistakes by people cause a large part of all outages. That is not an insult. It means that a good system must expect tired people.

### 2.2 Scalability: it still works with more load

"Is it scalable?" has no yes or no answer. Ask instead: **"If the load doubles, what do we do?"**

First you describe the load with numbers. Which number matters depends on the system. For a shop, it may be payments per second. For a chat, it may be the number of people in one room.

Then there are two directions:

- **Scale up** (vertical): a bigger machine. Simple, but there is an upper limit, and big machines are expensive.
- **Scale out** (horizontal): more machines. Almost no limit, but the machines must work together, and that is hard for data.

You can add a copy of a web app at any time, because it remembers nothing. We call such a program **stateless**. A database remembers everything, so it is **stateful**. That is why databases are the hard part, and why Lesson 0029 exists.

### 2.3 Maintainability: people can still work with it next year

Most of the cost of a system comes after the first release. Three things help:

1. **It is comfortable to operate**: good monitoring, clear documents, no surprises.
2. **The design is simple**: a new colleague can understand it.
3. **Change is possible**: new wishes do not mean starting again.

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
- **Schema-on-read**: the database saves anything. The program that reads must cope with different shapes. Documents often work like this.

It is wrong to say that document databases have "no schema". The schema has only moved into the heads of the programmers.

👉 **Now try 6.6 and 6.7**, if you have already done 6.1 to 6.5.

### 3.2 What is an index?

A book of 600 pages has an index at the back: "bread, page 212". You do not read 600 pages. You look in a short, **sorted** list, and jump.

A database index is the same: an extra, sorted structure that says where each row is.

**Nothing is free.** An index costs you two things:

1. **Space on the disk.** It is a second structure next to the table.
2. **Slower writes.** Every new row must also be added to every index.

So the rule is not "index everything". The rule is: **index what you search for often.**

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

Data does not only sit on a disk. It is also sent from one program to another. Then it must become a row of bytes. This is called **encoding** (or serialisation). The way back is **decoding**.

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

**In words**: JSON writes the field names every time. Protobuf writes only a small number for each field. Both sides have the `.proto` file, which says "field 1 is `customer_id`".

### 3.8 When the shape changes

You add a field `currency` to a payment. You release a new version of the app. During a rolling update (Lesson 0007), **old and new copies run at the same time**. So:

- New code reads data written by old code. There is no `currency` in it. If the new code can handle that, we call it **backward compatible**.
- Old code reads data written by new code. There is an unknown field in it. If the old code ignores it calmly, we call it **forward compatible**.

You need both during a rollout. Most accidents happen because people think only of the first.

| Change | Safe? | Why |
| :--- | :--- | :--- |
| Add an optional field | ✅ | Old code ignores it, new code uses a default when it is missing |
| Add a **required** field | ❌ | Old data does not have it |
| Remove an optional field | ⚠️ | Only when nobody reads it any more |
| Rename a field in JSON | ❌ | For everyone else, one field vanished and a new one appeared |
| Rename a field in Protobuf, same number | ✅ on the wire | Only the number is sent. (Code and JSON output still change) |
| Use an old Protobuf number again for something else | ❌ **Never** | Old data would be read with the wrong meaning |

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
   `jsonb` stores JSON in a form that the database can search.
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
