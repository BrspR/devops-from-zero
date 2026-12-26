# Lesson 0031: Batch and Stream Processing

> Part 4 of 4 about data systems (0028–0031). Until now, data was resting in a database. In this lesson the data moves. You will build a small message system on your laptop, break it, and repair it.

## Before you start

**After this lesson you will be able to:**

- Explain the difference between batch and stream processing.
- Rebuild the idea of MapReduce with four small Linux commands.
- Explain the difference between a message queue and a log.
- Create a stream and a consumer in NATS JetStream.
- Choose between ack, nak and term.
- Find a poison message, stop it, and put it aside.
- Explain why "exactly once" is a promise you should question.
- Watch changes flow out of a Postgres database.
- Explain event time, processing time and windows.

**Read these lessons first:**

- Lesson 0002: pipes, `sort` and files.
- Lesson 0003: Docker networks and containers.
- Lesson 0023: the `nats` command. We repeat the parts we need.
- Lesson 0030: idempotency. It is the most important idea for this lesson.

**A plan for several sittings**

| Sitting | Read | Then do |
| :--- | :--- | :--- |
| First | Sections 1 and 2, then 3.1 and 3.2 | 6.1: MapReduce with four commands |
| Second | 3.3 to 3.5 | 6.2 to 6.5: a message broker, and two readers |
| Third | 3.6 and 3.7 | 6.6 and 6.7: a crash and a poison message |
| Fourth | 3.8 and 3.9 | 6.8 and 6.9: changes from a database, and windows |
| Fifth | Sections 4, 5 and 7 to 9 | The exercises, then 6.10 |
| Later, one or two per day | 3.10 to 3.20: the same ideas, one level deeper | Nothing to type. Draw a small picture for each one |

The lab can wait between two sittings. If you restarted your laptop, continue with `docker start nats-lab`, and open the toolboxes again with step 3 of 6.2. For 6.9, continue with `docker start pg-cdc`.

⚠️ The stream in this lab forgets messages after one day, on purpose. If you do 6.6 a day later, the orders are gone. Then delete the stream with `nats stream rm ORDERS -f` in a toolbox, and repeat 6.4 and 6.5. It takes a few minutes.

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| Batch processing | Collect data first, then work on all of it at once |
| Stream processing | Work on each piece of data soon after it arrives |
| Event | A small record: "this happened, at this time" |
| Producer | A program that sends messages |
| Consumer | A program that receives messages |
| Broker | The post office between them |
| Ack | Acknowledgement: "I have finished this message" |
| Nak | Negative acknowledgement: "Not now, please bring it again" |
| Term | Terminate: "Never bring this message again" |
| Redelivery | The broker brings the same message again |
| Poison message | A message that fails every time |
| Dead letter | A message that was put aside, for a person to look at |
| Lag | How many messages are still waiting |
| CDC | Change Data Capture: turning changes in a database into messages |
| Window | A slice of time, for example "each minute" |
| Shuffle | Moving data so that equal keys arrive at the same machine |
| Join | Bringing two piles of data together by a common key |
| Workflow | A chain of jobs. Each one uses the result of the one before |
| Dataflow engine | A tool that plans a whole chain of steps as one job (Spark, Flink) |
| Checkpoint | A saved state, from which a program can continue after a crash |
| Webhook | "Call this web address when something happens" |
| Consumer group | Several copies of one service that share the messages |
| Event sourcing | The list of events is the truth, the state is calculated from it |
| CQRS | Writing and reading use different shapes of the data |
| Watermark | A mark in a stream: "nothing older than this will come" |

---

## 1. What Is It?

### The problem in daily life

Think of washing dishes.

- **Batch**: you collect the dishes all day, and wash them in the evening. It is efficient. But at noon you may have no clean cup.
- **Stream**: you wash each cup right after you use it. There is always a clean cup. But you walk to the sink forty times.

Neither is better. A restaurant uses both.

### In computers

| | Batch | Stream |
| :--- | :--- | :--- |
| The input | Has an end ("all orders of yesterday") | Never ends |
| When does it run? | At a fixed time, for example 02:00 | All the time |
| How fresh is the result? | Hours old | Seconds old |
| After an error | Run the whole job again | More difficult: that is why we have acks |
| Example | Monthly invoices, a backup | Sending a mail after an order |

You know both already. A CronJob in Kubernetes is batch (Lesson 0007). A service that listens to NATS is a stream consumer.

### The picture

```text
BATCH                                   STREAM

[ all orders of yesterday ]             order ─► order ─► order ─► ...
          │                                       │
          ▼                                       ▼
   ┌─────────────┐                         ┌─────────────┐
   │ job, 02:00  │                         │ consumer    │  always running
   └─────────────┘                         └─────────────┘
          │                                       │
          ▼                                       ▼
   one big report                          many small results
```

**In words**: on the left, a job takes one big pile, works, and stops. On the right, the consumer never stops. It takes one message after the other.

---

## 2. Why Do We Use It?

### Why messages at all?

Imagine an order service that calls others directly: payment, mail, stock, statistics. The mail service is slow today. So the order is slow. The statistics service is down. So the order fails. A customer cannot buy shoes because the statistics are broken. That is silly.

With messages, the order service writes one sentence: "Order 17 was placed." Then it is finished. Everyone who is interested reads it, at their own speed.

| Direct call | Message |
| :--- | :--- |
| "Do this, I am waiting" | "This happened" |
| Both must be alive at the same time | The receiver may sleep, and read later |
| The sender must know every receiver | New receivers can join, and the sender does not change |
| You get an answer at once | You do **not** get an answer |

There is a second gain, and it grows with the company. If ten services call each other directly, there can be dozens of connections, and each one has its own address, format and login. With a message system, each service needs only one connection: the one to the post office.

Messages also help on a wild day. If ten times more orders arrive, the letters wait in the pile. The mail service works through them at its own speed, and does not fall over.

The last line of the table is the price. If you need the answer now ("Is the card valid?"), use a direct call.

### Why batch, if streams are faster?

- A batch job is easier to think about. The input is fixed, so you can run it again and get the same result.
- One big job is cheaper than a million small ones.
- Many questions do not need a fresh answer. Nobody needs the monthly invoice every second.

### When do you not need this?

If one database table and a small job every minute solve your problem, that is a good solution. A message system is one more thing to operate, to watch and to repair at night.

---

## 3. How Does It Work?

### 3.1 The Unix idea: small tools, connected

You know this from Lesson 0016:

```bash
grep 'ERROR' app.log | sort
```

Three ideas hide in this line:

1. Each tool does one thing.
2. The input is never changed. You can run it again and again.
3. All tools speak the same language: lines of text.

Batch systems for thousands of machines use the same three ideas.

### 3.2 MapReduce in plain words

You have a mountain of paper votes, and one hundred helpers. How do you count?

1. **Map**: every helper takes one box of votes, and writes the name of the candidate on a sticker for each vote.
2. **Shuffle**: all stickers with the same name go to the same table.
3. **Reduce**: at each table, one person counts.

Nobody had to see the whole mountain. If one helper falls ill, another one takes the same box again. The box was not changed, so nothing is lost.

That is **MapReduce**. Google described it in 2004, and the open-source project Hadoop made it popular.

MapReduce writes everything to disk between the steps. This is safe, but slow. Newer tools, such as **Spark** and **Flink**, plan the whole chain at once and keep more in memory. They are called **dataflow engines**. The idea is still the same: divide the work, bring equal things together, summarise.

👉 **Now try 6.1.** It needs no Docker.

### 3.3 Two kinds of post office: queue and log

Here is the most important difference in this lesson.

**A queue** is a pile of letters. A worker takes a letter, does the work, and the letter is **gone**. Many workers share the pile. RabbitMQ is well known for this.

**A log** is a diary. New lines are written at the end. Nothing is removed when somebody reads. Every reader has a **bookmark**: "I have read up to line 41". (You know a tiny version: `tail -f app.log` reads a file and waits for the next line.) Kafka is well known for this.

A broker holds many logs or queues, so each one needs a name. In Kafka, a named log is called a **topic**. In NATS, each message carries a **subject**, for example `orders.placed`. It is like the address on a letter.

```text
QUEUE                              LOG
 [m3][m4][m5]                       line: 1   2   3   4   5   6   7
   │                                      m1  m2  m3  m4  m5  m6  m7
   ├─► worker A takes m3                           ▲           ▲
   └─► worker B takes m4                           │           │
 m3 and m4 are gone after the ack        bookmark of "mail"  bookmark of "stats"
```

**In words**: in the queue, each letter goes to one worker, and then it disappears. In the log, two readers read the same lines, each at its own speed. The reader "mail" is at line 4, and "stats" is at line 7.

| Question | Queue | Log |
| :--- | :--- | :--- |
| Can I read old messages again? | No | Yes, until they are too old |
| Can a new service start from the beginning? | No | Yes |
| Many workers share the work | Very natural | Possible, with some rules |
| Order of messages | Can be mixed up by redelivery | Kept inside one partition (Lesson 0029) |
| Cleaning up | By reading | By age or size |

**NATS JetStream** can do both. It stores messages like a log, in a **stream**. A **consumer** in NATS is a bookmark that the server keeps for you. Depending on the setting `retention`, messages stay (`limits`) or disappear after the work is done (`workq`).

⚠️ Without JetStream, plain NATS stores nothing. If nobody listens at this moment, the message is lost. This is called **at most once**.

👉 **Now try 6.2 to 6.5.**

### 3.4 Ack, nak, term, and silence

The broker cannot look into your program. It must be told what happened:

| The consumer says | Meaning | The broker does |
| :--- | :--- | :--- |
| **Ack** | Finished | Moves the bookmark |
| **Nak** | Not now, please try later | Brings it again (at once, or after a delay you choose) |
| **In progress** | I need more time | Waits longer |
| **Term** | This will never work | Never brings it again |
| *(silence)* | Crashed? Slow? Nobody knows | Waits for the time `ack wait`, then brings it again |

The last line is the timeout problem from Lesson 0030. The consumer may have finished the work, and crashed one moment before the ack. The broker brings the message again. So the work is done twice.

```mermaid
sequenceDiagram
    participant B as "Broker"
    participant C as "Consumer"
    participant M as "Mail server"
    B->>C: "message 17"
    C->>M: "send the mail"
    M-->>C: "sent"
    Note over C: "crash, before the ack"
    Note over B: "ack wait is over"
    B->>C: "message 17 again"
    C->>M: "send the mail (second time)"
```

**In words**: the broker gives message 17 to the consumer. The consumer sends the mail, and then crashes. The broker never hears "finished". After the waiting time, it gives message 17 out again. The customer receives two mails.

Could the consumer ack *first* and work *afterwards*? Then a crash between the two loses the work. So you have a choice:

| Order | Name | Risk |
| :--- | :--- | :--- |
| Ack first, then work | **At most once** | Work can be lost |
| Work first, then ack | **At least once** | Work can be done twice |

Almost everybody chooses *at least once*, and makes the work idempotent.

### 3.5 The myth of "exactly once"

Many products advertise "exactly once". Read the small print. It is usually true **inside** the product: from one topic to another topic of the same system. It is not true for the outside world. No broker can take back a mail that has left.

What you can really reach is **effectively once**: the message may arrive twice, but the *effect* happens once. The recipe has three parts:

1. The producer sends again until it gets an answer, always with the same message number.
2. The broker delivers at least once.
3. The consumer remembers which numbers it has finished, in the **same transaction** as its work.

NATS helps with part 1. If a message has a header `Nats-Msg-Id`, the stream ignores a second message with the same number. But it only remembers for a limited time, 2 minutes by default. For part 3 there is no magic. You need a table with a unique key, as in Lesson 0030.

### 3.6 Poison messages

A **poison message** fails every time. For example, a field is missing. The code will not suddenly understand it on the hundredth try.

Two kinds of failure look similar, but need opposite reactions:

| Kind | Example | Correct reaction |
| :--- | :--- | :--- |
| **Temporary** | The database does not answer for a moment | Nak with a delay. Later it works |
| **Permanent** | The number in the message is not valid | Term, and put it aside. It will never work |

Now imagine a consumer that answers every error with nak, without a delay and without a limit. One broken message goes in circles, hundreds of times per second, for weeks. Every try writes a log line. The disk with the logs fills up. **One single message can do that.** This really happens.

So every consumer needs three things:

1. A limit for tries: `max deliver`. The default in NATS is unlimited.
2. A pause between the tries, which grows (backoff, Lesson 0032).
3. A place for messages that were given up. It is called a **dead letter queue**, and a person must look at it. A dead letter queue that nobody watches is a rubbish bin.

NATS does not have a ready-made dead letter queue. When the limit is reached, the message stays in the stream, and the server sends a notice to a special subject. You build your own dead letter handling from that notice. You will see it in the lab.

👉 **Now try 6.6 and 6.7.** You will be the consumer, and refuse the work.

### 3.7 When consumers are too slow

A producer sends 100 messages per second. The consumer manages 80. Every second, 20 more are waiting. The number of waiting messages is the **lag**. There are only three possible answers:

| Answer | Example |
| :--- | :--- |
| Store them | The stream grows. This is good for a short rush, and bad for ever. Find out *before* the rush: does your broker crash when its memory is full, or does it write to the disk and become slower? |
| Slow down the producer | "Back pressure" (Lesson 0032) |
| Throw some away | Fine for temperature values, terrible for orders |

Watch the lag. A lag that goes up at noon and comes down at three is healthy. A lag that only goes up needs help.

### 3.8 Change data capture: the database tells its story

A shop has a database, a search engine and a cache. After an order, all three must change. The tempting solution is **dual write**: the app writes to all three. But what if the second write fails? Or if two apps write in a different order? Then the three do not agree, and nobody notices.

A better idea: write **only** to the database. The database already has a diary of all changes, the WAL (Lesson 0028). Read that diary, and turn each change into a message. This is **change data capture**, or CDC. (There is also a simple way: copy the whole table to the search engine every night. It works, but the search is up to a day behind.)

```text
 app ──► database ──► WAL ──► CDC tool ──► stream ──┬──► search engine
         (the truth)                                ├──► cache
                                                    └──► statistics
```

**In words**: the app writes to one place. Everything else is built from the changes, in the same order. If the search engine breaks, you can build it again from the source.

A well-known CDC tool is Debezium.

**The small brother: the outbox table.** You have a transaction that saves the order. In the same transaction, write a row into a table called `outbox`: "please send: order 17 was placed". A small program reads this table and sends the messages. Either both exist, or neither. This solves the question "I saved the order, but the message was not sent".

👉 **Now try 6.8.**

### 3.9 Which time? Which window?

A phone records a game score at 12:00 in the tunnel of a subway. It has no network. At 12:20 it sends the score. Which time counts?

- **Event time**: when it happened, 12:00.
- **Processing time**: when your system saw it, 12:20. This is simpler, and good enough if messages always arrive at once.

If you use processing time, a service that was down for an hour seems to have a huge rush afterwards. The rush never happened. So use event time for questions about the real world.

To count "per minute", you cut time into **windows**:

| Window | Picture | Question it answers |
| :--- | :--- | :--- |
| Tumbling | `[0–1)[1–2)[2–3)` | "How many per minute?" |
| Hopping | `[0–5)[1–6)[2–7)` | "In the last 5 minutes, updated every minute". It is built by adding up five small tumbling windows |
| Session | `[...]   [.....]` | "One visit, until the user is quiet for 30 minutes" |

With event time, there is one difficult question: **when is a window finished?** At 12:01, can you publish the result for 12:00? The phone in the tunnel is still missing. You must choose: wait a little and be more complete, or be fast and correct the result later. No tool can make this decision for you.

👉 **Now try 6.9.**

> #### 🔎 Going deeper (optional, skip on first read)
>
> - **Batch and stream together.** Some companies had both for the same number: a quick stream and a slow, exact batch. Maintaining the same logic twice is painful. Modern engines can run the same code on old and new data, so replaying a log replaces the second system. (More in Lesson 0039, Section 3.4.)
> - **Where to find more.** Order and partitions: 3.14. Logs that keep only the newest message per key: 3.15. Events as the truth: 3.16. What a stream program does after a crash: 3.20.

> 🔎 **From here to 3.20, everything goes deeper.** On the first read, skip it and continue with Section 4. The labs do not need it. Only question 5 of the Knowledge Check in Section 12 comes from here (3.12).

### 3.10 More about batch: small tools and big piles

**Three kinds of systems.** You judge each one differently:

| Kind | Who waits? | You measure |
| :--- | :--- | :--- |
| Online service | A person, right now | Response time, and "is it reachable?" |
| Batch | Nobody | Throughput: how long for the whole pile? |
| Stream | Nobody directly, but soon | Delay behind the present |

**Count in memory, or sort?** To count products, a small program can keep a list in memory: book 4, lamp 1. This is fast, if the list of *different* products fits into memory. The number of lines does not matter. If the list does not fit, sort first, as in 6.1. The `sort` command sorts small pieces, writes them to disk, and merges them. So it can sort a file that is larger than your memory. This is the same trick as in Lesson 0028 (LSM trees).

**Why do small Unix tools fit together so well?** Five habits, and all five are good for big systems too:

- **Small and early.** Each tool does one thing. `sort` does not count, because `uniq` can do that. Try a first version after days, not after years. Throw clumsy parts away and build them again.

- **One shape for everything.** Each tool reads bytes and writes bytes, mostly lines of text. So any tool can follow any other, even if the authors never met. The weak side: "column 3" is only a number. Nobody tells you what it means. Formats with named fields (Lesson 0028) repair this.

  The web has such a common shape too: with a link, any page can point to any other page in the world. Most apps are not so friendly. Try to send your shopping history from a shop into a spreadsheet.
- **The tool does not know where its data comes from.** It reads the standard input and writes to the standard output. *You* connect the pipes. So the work and the wiring are separate, and your own small program can join in. (One input and one output are easy. Several at once are not.)
- **The input is never changed.** Try as often as you like.
- **You can look inside.** Stop the chain after any step and look at the result. Or save it to a file, and continue from there.

The limit is one machine. For more, you need the next section.

### 3.11 One job on a thousand machines

**First: a shared disk without a special device.** A **distributed filesystem** makes one large disk out of the normal disks of many computers. Each file is cut into blocks, and each block is stored on several machines. One server remembers where the blocks are. HDFS from the Hadoop project is the classic one. The other way is one expensive storage machine that all others share. Normal disks are much cheaper, and you can add more at any time.

Today, many teams use **object storage** (like S3 or MinIO) for this.

Instead of full copies, some systems store clever extra pieces, from which a lost block can be calculated. This is called **erasure coding**. It needs less space.

**Then: how the job runs.**

1. The input has many blocks. For each block, there is one **map task**. If possible, it runs on a machine that already has the block. *It is cheaper to move the program than the data.* (With object storage, this advantage is gone. The data lives in one place, and the computers in another.)
2. The map task takes out a key and a value from each line, for example "book, 1". One line can also give several pairs, or none.
3. It decides with a hash of the key which reduce task gets the line. (You choose how many reduce tasks there are.) Then it sorts, and writes to its local disk.
4. Each reduce task collects its parts from all map tasks, and merges them. This moving around is the **shuffle**. In spite of the name, nothing is random.
5. Now all lines with "book" are neighbours, and one function call can count them.

You only write two small functions. They never see the network. The key works like an address on a letter: everything with the same key arrives at the same table.

**Often one job is not enough.** "Count the products" is one job. "And now the top ten" is a second one, because it must sort again. Real reports are chains of many jobs, called a **workflow**. A job may only start when the one before it is completely finished. Tools such as **Airflow** take care of this.

**What if a machine dies in the middle?** The framework starts only this task again, on another machine. Half results are thrown away. This is safe for one reason: the input never changes, and the task touches nothing else. If your *code* has the mistake, the task fails again and again. After a few tries, the whole job stops with an error.

There is a nice story behind this. The method was made for data centres where batch jobs use the *leftover* machines. If an important service needs the place, the batch task is thrown out. So tasks did not die because of bad hardware, but on purpose. Kubernetes can do the same today, with priorities and **preemption** (Lesson 0012).

**Where does the result go?** Often it is not a report for people. It is a search index, or a table "customers who bought this also bought…". How does it reach the website?

- *Bad*: every task writes line by line into the live database. This is slow. A thousand tasks can knock the database down. And after a crash, half of the result is already visible.
- *Good*: the job builds complete new files. The server loads them in the background, and then switches from old to new in one moment. If the new ones are wrong, switch back. These files never change again, so the server that reads them can be very simple.

Is it not wasteful to build a complete search index every night, if only a few texts have changed? Yes. But it is easy to understand: all texts go in, one index comes out. If it takes too long, change the index step by step instead. That is stream processing (3.15).

**The biggest gift: you can make mistakes.** If your code has a bug, repair the code and run the job again. The input is still there. In a normal database this does not work: rolling back the code does not repair the wrong data that it wrote. This is called **human fault tolerance**. It lets a team move faster, because few mistakes are final. And the same files can feed other jobs too, for example a job that compares today's result with yesterday's and warns you if it looks strange.

> **🔎 Going deeper (optional, skip on first read)**
>
> **Data warehouse or data lake?** A warehouse wants clean tables first, and then very fast SQL. A lake (many files in a shared store) takes everything raw: logs, pictures, exports. You decide later what it means. Raw is quick to collect, and many teams can read it in their own way. And different tools can work on the same files, without copying them first. But the reader has the work of understanding it. Many companies do both: raw files first, then a job that cleans them, then the warehouse.
>
> **Short query or long job?** A warehouse query takes seconds. If a machine dies, start the query again. A job over many hours cannot do this, so it saves its steps to disk.

### 3.12 Bringing two big piles together

You have a pile of sales ("customer 7081 bought a lamp") and a table of customers ("customer 7081 lives in Rome"). Which products sell well in which town? You need both. This is a **join**.

For *one* customer, a database with an index is much better. It jumps directly to the right row. A batch job has no index. It reads everything from the first line to the last. That is wasteful for one customer, and right for all customers together.

**The slow way**: for each sale, ask the customer database. A billion sales are a billion questions over the network. You would also overload the database. And its answers change while you work, so a second run gives another result. So **take a copy of the customer table first**, for example from last night's backup, and put it next to the sales.

Now there are three ways to join. Databases use the same three inside:

| Way | How | When |
| :--- | :--- | :--- |
| **Sort-merge join** | Send both piles through the shuffle with the customer number as key. The customer and all of their sales arrive at the same table, the customer first. So a worker only has to remember one customer at a time | Always works. But sorting and moving is a lot of work |
| **Broadcast hash join** | Each worker loads the whole *small* table into memory (or keeps it with an index on its own disk), and reads its part of the big pile | One side is small. Very fast, nothing is moved |
| **Partitioned hash join** | Both piles are already cut by the same rule into the same number of pieces. So worker 5 only needs piece 5 of the customers and piece 5 of the sales | Both are large, but prepared |

If both sides are also sorted already, a worker can read them side by side, like closing a zip. For all fast ways, you must know how the files are cut and sorted. So big installations keep a catalogue with this knowledge.

**Grouping is the same trick.** "All clicks of one visit in the right order" means: use the number of the visit as the key, and everything lands at one table.

**When one key is much too popular.** One free gift was added to ten million orders. All of these lines go to one poor worker, and everybody waits for this worker. It also shows that you cannot calculate the time of a job as "size divided by speed". The job is as slow as its slowest piece. Two solutions:

- *For a join*: spread the lines of the gift over many workers, and give each of them a copy of the gift's record.
- *For counting*: count in two steps. First each worker counts a part, then one adds the parts.

### 3.13 After MapReduce

**Why was it slow?** Between two jobs, everything goes to the shared disk, with several copies. The next job may not start until the slowest task has finished. And it sorts even when nobody needs sorted data.

(For a result that other teams use too, writing to the shared disk is still right. It gets a known place, and nobody has to know who made it.)

**Dataflow engines** (Spark, Flink) see the whole chain as one job. The plan of all steps and arrows is often called a **DAG**, a graph without circles. MapReduce is like writing every step into a file. A dataflow engine is like a Unix pipe:

- Sorting happens only where it is needed.
- Data between two steps stays in memory or on the local disk.
- A step can begin as soon as the first lines arrive. (Not for sorting: the smallest line could be the very last one.)

**But what if a machine dies, and its half results are gone?** The engine remembers the *recipe*: this part came from that input, with these steps. So it cooks the part again. Or it saves its state from time to time (a **checkpoint**) and continues from there.

The recipe must give the same result each time. This is called **deterministic**. Random numbers, the current time, or a question to another service break this rule. So does a list that has no fixed order. Then the second try does not match the first, and later steps have mixed both. The engine must throw their work away too. (For random numbers there is a trick: always start with the same first number, the **seed**.) And if cooking takes much longer than saving, save it.

**Say what you want, not how.** Today, you rarely write map and reduce by hand. You write SQL, or something similar with "join", "filter" and "group". A planner then chooses the best of the three joins, reads only the needed columns, and orders the steps.

You can also type such commands one by one, look at the result, and try the next idea. If you need something special, for example working on pictures, you can still add your own code. So big data tools and big databases have become more and more alike.

> **🔎 Going deeper (optional, skip on first read)**
>
> **Graphs.** Some questions follow lines between points: friends of friends, or links between web pages. A famous one is **PageRank**: a page is important if important pages link to it. You start with a guess, and improve it round by round, until the numbers hardly change.
>
> With MapReduce, each round reads *everything* again, even if only a small corner has changed. The **Pregel** model is better. Each point remembers its own state, and sends messages to its neighbours. In the next round, only points with new messages have to work. After some rounds, everything is saved, in case of a crash.
>
> The points must talk a lot over the network, because friends rarely live on the same machine. So here is a surprising rule: **if the graph fits on one computer, one computer is often faster than a whole cluster.** This is worth remembering for other data too.

### 3.14 More about brokers

**Do you need a broker at all?** There are simpler ways:

- **Ask again and again** (polling): a consumer looks into a table every minute. For one minute, this is fine. For one second, most questions come back with "nothing new", and you pay for each of them. Then it is better to be *told*.
- **Send directly**, without anything in the middle. A **webhook** is a common example: "Call this web address when a payment arrives." Metrics are often sent by UDP in the same spirit. This is quick. But if the receiver is offline, messages can get lost. A counter is then too low, and nobody notices. And if the sender crashes, its list of retries is gone.

A broker takes this worry away from both sides. Programs may come, go and crash. The broker keeps the messages. The sender only waits until the *broker* says "I have it". It does not wait for the receiver. Check one thing in the settings: does the broker keep messages only in memory, or also on disk? If only in memory, they are gone after a crash of the broker.

What if the sender needs an answer later? Then it puts a return address into the message: "please answer to the stream `answers-7`". This is called **request and reply**.

**Is a broker a database?** Nearly. Look at the differences:

| | Database | Classic queue |
| :--- | :--- | :--- |
| How long is data kept? | Until you delete it | Until it is processed |
| How much is stored? | A lot | Should be little. Long queues become slow |
| How do you choose data? | Any question | By subject or topic |
| Does it tell you about news? | Usually not. You ask again | Yes. That is its job |

A log (3.3) takes the best of both: it keeps data like a database, and it tells you about news like a queue.

**Sharing and broadcasting.** Two different wishes are often mixed up:

- **Share the work**: each message goes to *one* of the workers.
- **Tell everybody**: each message goes to *every* interested service.

Usually you want both. The three copies of the mail service share the messages. The statistics service gets all of them too. In Kafka, the three copies form a **consumer group**. In NATS, they use the same consumer name.

**Sharing can destroy the order.** Worker 2 takes message 3 and crashes. Meanwhile, worker 1 has already finished message 4. Now message 3 comes again, *after* 4. If message 3 says "create" and message 4 says "change", you have a problem. No setting makes this disappear, as long as workers share freely.

Kafka solves it in another way. A topic is cut into partitions, and Kafka gives whole partitions to workers, not single messages. Inside a partition, the order is safe. So if all messages of one order must stay in sequence, use the order number as the key.

It is also quick: the broker keeps one bookmark for each partition, and not one ack for each message. Partitions can live on different machines. If a worker dies, another one takes over its partitions and begins at the last saved bookmark. So the last few messages may come twice.

But there are two costs:

- You cannot have more busy workers than partitions. Six partitions and ten workers: four sit idle.
- One slow message stops its whole partition. This is called **head-of-line blocking**. NATS avoids it with one ack for each message. The price: messages can overtake each other.

So the rule is: *slow, independent jobs* → a queue. *Many quick messages where order matters* → a log.

**Old messages fall off.** A log on a disk is like a ring: when it is full, or too old, the oldest part is deleted. A large disk usually holds days or weeks. That is enough time for a person to repair a slow consumer, if an alert tells them. A reader that is too slow misses the deleted messages. But it only hurts itself, not the others.

**Going back in time.** The bookmark belongs to the reader. So you can start a second copy of a program with yesterday's bookmark, let it write to another place, and compare. This makes repairs and experiments safe, like batch.

### 3.15 More about change data capture

**Why dual write goes wrong, even without any crash.** Two people change the same price at the same moment, one to 10 and one to 12:

```text
 time ─────────────────────────────►
 database:       gets 10, then 12      → ends with 12
 search engine:  gets 12, then 10      → ends with 10
```

**In words**: the two writes travel on different roads, and overtake each other. Now the database says 12, and the search says 10. No error appears anywhere. It stays wrong until somebody changes the price again.

The real reason is that *nobody is the leader for both*. CDC repairs exactly this. The database becomes the leader, and the search engine becomes a follower (Lesson 0029). There is one order, and everybody uses it.

Things to know before you use it:

- **Reading the diary is better than triggers.** A **trigger** is a small program inside the database that runs after each change. It can fill a table with changes. But it slows down every write, and it breaks easily.
- **Some databases do this work for you.** You subscribe to a table or to a question, and the database sends you each change. Then you need no extra tool that reads the diary.
- **The followers are a little late.** The database does not wait for them. All the surprises of late copies (Lesson 0029) apply here too.
- **A change of the table is a change for all readers.** If you rename a column, the consumers must understand it.
- **A new reader needs a start.** The diary does not go back to the beginning. So first take a complete copy (a **snapshot**), and write down the position in the diary at that moment. Then continue from exactly there.
- **Or use log compaction.** The log keeps the newest message for each key, and removes the older ones. A deleted row gets a small mark: "this is gone". (It is called a **tombstone**.) A new reader begins at line 1 and gets the complete current table. The size depends on the number of keys, not on the number of changes.

### 3.16 More about event sourcing

An accountant never uses an eraser. If a booking was wrong, a second booking corrects it. The balance is only the sum of all lines. **Event sourcing** does the same in software: the list of events is the truth, and the current state is calculated from it. You need no special product. A table to which you only add rows is enough, or a log.

Even in a normal database, both views belong together. *The state is all changes added up. The changes are the history of the state.* You could say: the log is the truth, and the tables are a cache of its newest values.

**The difference to CDC:**

| | CDC | Event sourcing |
| :--- | :--- | :--- |
| Who knows about it? | The app knows nothing | The app is built around it |
| What does a message say? | "Row 7 now looks like this" | "The customer cancelled seat 7" |
| May old messages be removed? | Yes, the newest per key is enough | No. You need all of them |

**Command and event.** "Please book seat 7" is a **command**. It can be refused. So you check it first. When it is accepted, it becomes an **event**: "Seat 7 was booked." An event is a fact. No reader can say no to it any more. If the customer cancels tomorrow, this is a *new* event. The old one stays true.

If the check takes time, use two events: "Seat 7 was requested", and a little later "Seat 7 was confirmed".

**What you win:**

- You see *what happened*, not only the result. "The guest booked breakfast, and cancelled it an hour later" is interesting for the hotel. In a normal table it is lost.
- After a bug, you can calculate everything again.
- **Many views from one story.** A list for the customer, a search index, a report. Each has the shape that its reader needs. The same name may even stand in ten views. This is no danger, because all ten are calculated from the same log. For a new feature, build a new view next to the old one. When it works, switch, and delete the old one. This separation of writing and reading is called **CQRS**.
- One action is one line in the log. You need fewer transactions over several tables. And if one program with one thread reads each partition, nobody can disturb it. It needs no locks.

**What you pay:**

- The view is a little late. The customer books a seat, and the page still shows it as free. You need a trick, as in Lesson 0029 ("read your own writes"). Or you save the event and the view in the same database, in one transaction.
- Reading ten years of events takes time. So you also save the state from time to time.
- The calculation must give the same result every time.
- **Deleting is hard.** The law may say: remove this person. A new event "please forget" is not enough, because the old lines are still there. You must really rewrite history. And copies live on in backups and on disks. One common way is to encrypt the data of each person with an own key, and to throw away the key.

### 3.17 What can you do with a stream?

Three things: **save** it somewhere (a cache, a search index), **show** it to a person (an alert, a live chart), or **make a new stream** from it. Here are common jobs of the third kind:

- **Look for a pattern.** "Three wrong passwords, and then a payment from another country." This is called **complex event processing**. It turns a database upside down. In a database, the data rests and questions come by. Here, the *question* rests and the data flows by.
- **Search for news.** "Tell me when somebody nearby sells a red bicycle." Again, the questions are stored, and each new advert is compared with them.
- **Count and compare.** Requests per second, the average of five minutes, "more than last Monday?".
- **Keep a view fresh.** A table with the current stock, changed by each event. For this, "the last five minutes" is not enough. You need all events since the beginning, or a compacted log.

Some tools *estimate* to save memory. For example, they can count different visitors with an error of about one percent. This is a choice, and not a weakness of streams. A stream can be exact.

### 3.18 More about time

**Messages arrive in the wrong order.** A user first clicks "search", then "buy". Two servers report it, and the second report is faster. Your program sees "buy" before "search". Only the event time can tell you the truth. It also makes a second run give the same result.

**When a message comes too late for its window**, you have two choices:

1. Ignore it. But count how many you ignore, and raise an alert if there are many.
2. Correct the result, and publish it again. Then all readers must accept corrections.

Some systems send a special mark: "from now on, nothing older than 12:01 will come". This is a **watermark**. When it passes, the window can be closed. But if phones make the time stamps, even this mark can be wrong.

**Whose clock?** The clock of a phone can be wrong by hours, sometimes on purpose. A nice trick is to send three times:

1. When it happened, by the clock of the phone.
2. When the phone sent it, by the clock of the phone.
3. When the server received it, by the clock of the server.

Numbers 2 and 3 are nearly the same moment. So their difference shows how wrong the phone's clock is. Correct number 1 by this amount.

**One more window**: a **sliding** window contains all events that are at most, for example, five minutes apart. It has no fixed borders. An event at 14:28 and one at 14:31 belong together, even if a border at 14:30 lies between them.

### 3.19 Bringing two streams together

In batch, both piles are complete. In a stream, the partner may come later, or never. So the program must **remember** things. (The sort-merge join from 3.12 does not work here. You cannot sort something that never ends.) There are three cases:

| Case | Example | What must be remembered? |
| :--- | :--- | :--- |
| Stream and stream | An order, and the payment for it | All orders and payments of the last day |
| Stream and table | A sale, plus the town of the customer | A local copy of the customer table |
| Table and table | The lessons of a school, and who is in which class | Both tables. The result is a ready timetable for each pupil |

**First case.** You must choose how long to wait. The payment can come after a second, or tomorrow, or never. Because of a slow network, it can even arrive *before* the order. So keep both sides, and look in both directions. "Never" is interesting too: somebody ordered and did not pay.

**Second case.** Do not ask the database for each sale (Section 3.12 tells you why). Keep a copy inside the program, and use CDC to keep it fresh.

**Third case.** If a lesson is moved, change the timetable of every pupil in this class. If a pupil changes to another class, take the old lessons out and put the new ones in. The timetable is a finished answer, kept fresh all the time.

**A difficult question remains: which version?** Somebody moves to another town at 12:00. Is the order from 11:59 joined with the old address or the new one? Two streams have no common order. So a second run may give another result. If this matters, for example for tax rates, give each version its own number, and write this number into the order. The price: you must keep all old versions.

### 3.20 A stream program crashes. What now?

A batch job throws away its half results and starts again. A stream never ends, so "start again" would mean years. There are four building blocks. Often, you use several of them.

1. **Very small batches.** Cut the stream into pieces of about one second, and treat each as a little batch job. Spark became known for this. Smaller pieces cost more management. Larger pieces mean a longer wait for the result.
2. **Checkpoints.** From time to time, save the state and the bookmark together. After a crash, go back to the last one. Flink works like this.
3. **All or nothing.** The output, the state and the bookmark are saved in one transaction. Inside one product, this can be fast. Kafka offers it today for the way "from Kafka to Kafka".
4. **Idempotent writes.** "Set the price to 10" may run twice without harm. "Add 1" may not. But you can repair this: write the line number of the message next to the result. If the number is already there, skip it.

Numbers 1 and 2 only help *inside* the system. If the program has already sent a mail, no checkpoint can call it back. For the outside world, you need number 3 or 4.

Number 4 is cheap, but it has conditions. The messages must come again in the same order. The calculation must give the same result. And nobody else may write the same value. If a second copy takes over, stop the first one for sure, with a fencing number (Lesson 0030).

**Where does the memory live?** Counters and local tables must survive a crash too:

- In a far database: safe, but slow for each message.
- Locally, with a copy sent away regularly. This is the usual way. The copy can be a file, or a compacted log.
- Nowhere. If the window is only five minutes, read these five minutes again.

---

## 4. Decision Tree

```text
Service A needs something from service B
│
├── A needs the answer to continue ───────────► direct call (HTTP or gRPC), with a timeout
└── A only reports that something happened ───► a message
        │
        ├── May it be lost? (a live score) ───► plain NATS, no storage
        └── It must not be lost ──────────────► a stream (JetStream, Kafka)
                │
                ├── Several services read it ─► log, retention "limits"
                └── One job list for workers ─► retention "workq"

My consumer has an error
│
├── Would it work in one minute? ─── yes ─────► nak with a delay
├── Will it never work? ─── yes ──────────────► save it as a dead letter, then term
└── I am not sure ────────────────────────────► nak with a delay, and a limit for tries

How fresh must the result be?
│
├── Tomorrow is fine ─────────────────────────► batch job (CronJob)
└── Within seconds ───────────────────────────► stream
```

---

## 5. Tradeoffs

| Choice | You win | You pay |
| :--- | :--- | :--- |
| Messages instead of direct calls | Services are independent | Following one request is harder. You need a request number in every message |
| Log instead of queue | You can read again | Disk space; you must decide the maximum age |
| At least once | Nothing is lost | Every consumer must handle repeats |
| Many consumers in parallel | More speed | The order is no longer guaranteed |
| Long `ack wait` | Slow work is not repeated by mistake | After a crash, it takes longer until somebody else continues |
| Small `max deliver` | Poison is stopped quickly | A longer database outage can turn good messages into dead letters |
| CDC | One truth, right order | One more system, and a replication slot to watch |
| Stream instead of batch | Fresh results | Harder to test, runs day and night |

---

## 6. Hands-on

You need Docker. Parts 6.2 to 6.7 need **two terminals**: T1 for working, T2 for watching. The outputs are examples. On Windows, use the WSL terminal, as in Lesson 0002.

**If a name already exists** from an earlier try, remove the old container with `docker rm -f` and its name, for example `docker rm -f nats-lab`. This also deletes its messages, so begin again with 6.2, step 2.

### 6.1 MapReduce with four Linux commands

1. Create a folder and a small log file:
   ```bash
   mkdir -p ~/data-lab/batch
   ```
   ```bash
   cd ~/data-lab/batch
   ```
   ```bash
   nano orders.txt
   ```
   Put this into the file, save and close:
   ```text
   09:01 berlin book
   09:02 paris lamp
   09:02 berlin pen
   09:04 rome book
   09:07 paris book
   09:09 berlin book
   ```
2. **Map**: keep only the interesting part, the product.
   ```bash
   cut -d ' ' -f 3 orders.txt > mapped.txt
   ```
   `cut` cuts a column. `-d ' '` says that a space separates the columns. `-f 3` takes column three.
3. **Shuffle**: bring equal things together.
   ```bash
   sort mapped.txt > shuffled.txt
   ```
4. **Reduce**: count each group.
   ```bash
   uniq -c shuffled.txt > reduced.txt
   ```
   `uniq -c` counts equal lines that are next to each other. That is why we had to sort first.
5. Read the result:
   ```bash
   cat reduced.txt
   ```
   **What you should see**:
   ```text
         4 book
         1 lamp
         1 pen
   ```

You wrote a file after every step, as MapReduce does. If step 4 fails, you do not need to repeat step 2. And `orders.txt` was never changed.

### 6.2 Start a message broker

1. Create a network, so that containers find each other by name:
   ```bash
   docker network create stream-lab
   ```
2. Start NATS with JetStream:
   ```bash
   docker run -d --name nats-lab --network stream-lab nats:2.15 -js -m 8222
   ```
   `-js` switches on JetStream. `-m 8222` switches on the page for monitoring.
3. In T1 **and** in T2, open a toolbox that contains the `nats` command:
   ```bash
   docker run --rm -it --network stream-lab -e NATS_URL=nats://nats-lab:4222 natsio/nats-box:0.20.2
   ```
   **What you should see**: a new prompt. You are inside a small container. `NATS_URL` tells the tool where the server is.
4. In T1, test the connection:
   ```bash
   nats account info
   ```
   **What you should see**: information about the connection, and a part about JetStream.
   **If you see `no servers available for connection`**: the server is still starting, or it stopped. Look with `docker ps` in a normal terminal, and try again.

### 6.3 Plain NATS forgets

1. In T1, send a message. Nobody is listening:
   ```bash
   nats pub news.today "hello?"
   ```
2. In T2, start to listen:
   ```bash
   nats sub 'news.>'
   ```
   `>` means "everything that begins like this".
   **What you should see**: nothing. The first message is gone for ever.
3. In T1, send another one:
   ```bash
   nats pub news.today "hello again"
   ```
   **What you should see** in T2: `hello again`.
4. Stop T2 with `Ctrl+C`.

### 6.4 A stream remembers

1. In T1, create a stream:
   ```bash
   nats stream add ORDERS --subjects 'orders.>' --storage file --retention limits --max-age 24h --defaults
   ```
   | Part | Meaning |
   | :--- | :--- |
   | `ORDERS` | The name of the stream |
   | `--subjects 'orders.>'` | Store everything whose subject begins with `orders.` |
   | `--storage file` | On disk, not only in memory |
   | `--retention limits` | Keep messages until a limit is reached |
   | `--max-age 24h` | The limit: one day |
   | `--defaults` | Do not ask me about the rest |

2. Send three orders. Nobody is listening:
   ```bash
   nats pub orders.new "order {{.Count}}" --count 3
   ```
   `{{.Count}}` is replaced by 1, 2 and 3.
3. Look at the stream:
   ```bash
   nats stream info ORDERS
   ```
   **What you should see**: `Messages: 3`, near the end.
4. Create a consumer, a bookmark with the name `mailer`:
   ```bash
   nats consumer add ORDERS mailer --pull --ack explicit --deliver all --max-deliver 3 --wait 20s --defaults
   ```
   | Part | Meaning |
   | :--- | :--- |
   | `--pull` | The consumer asks for messages when it is ready |
   | `--ack explicit` | Every message needs its own ack |
   | `--deliver all` | Begin with the oldest message |
   | `--max-deliver 3` | At most three tries |
   | `--wait 20s` | Without an answer for 20 seconds, bring the message again |

5. Take one message. This command acks automatically:
   ```bash
   nats consumer next ORDERS mailer
   ```
   **What you should see**:
   ```text
   [10:15:02] subj: orders.new / tries: 1 / cons seq: 1 / str seq: 1 / pending: 2

   order 1

   Acknowledged message
   ```
   `tries: 1` means that this is the first try. `str seq: 1` is the line number in the diary. `pending: 2` is the lag.

### 6.5 Two readers, one diary

1. In T1, create a second bookmark:
   ```bash
   nats consumer add ORDERS stats --pull --ack explicit --deliver all --defaults
   ```
2. Read with it:
   ```bash
   nats consumer next ORDERS stats
   ```
   **What you should see**: `order 1` again. The work of `mailer` did not take anything away from `stats`.
3. Compare the two:
   ```bash
   nats consumer report ORDERS
   ```
   **What you should see**: a table with both consumers, and their own numbers.

### 6.6 Crash, and poison

1. In T2, listen to the notices of the server:
   ```bash
   nats sub '$JS.EVENT.ADVISORY.CONSUMER.MAX_DELIVERIES.>'
   ```
   The single quotes are important. Without them, the shell would replace `$JS` with nothing.
2. In T1, take a message and do **not** answer. This is a crash:
   ```bash
   nats consumer next ORDERS mailer --no-ack
   ```
   **What you should see**: `order 2`, with `tries: 1`.
3. Wait until the 20 seconds of silence are over. This command does it for you:
   ```bash
   sleep 25
   ```
4. Ask again. This time, refuse:
   ```bash
   nats consumer next ORDERS mailer --nak
   ```
   **What you should see**: `order 2` again, now with `tries: 2`. It came back because of the silence.
   **If you see `order 3`**, you were too fast. Do not refuse it again, because then `order 3` uses up its own tries. Start this part with a new bookmark: delete the old one with `nats consumer rm ORDERS mailer -f`, repeat steps 4 and 5 of 6.4, and come back to step 2.
5. Refuse once more:
   ```bash
   nats consumer next ORDERS mailer --nak
   ```
   **What you should see**: `order 2`, `tries: 3`. This was the last permitted try.
6. Ask again:
   ```bash
   nats consumer next ORDERS mailer
   ```
   **What you should see** in T1: `order 3`. The broken message does not block the others any more.
   **What you should see** in T2: a notice in JSON. It contains the stream, the consumer, and `"stream_seq":2`. If it is not there yet, ask for one more message in T1. The command may end with a timeout, which is fine.
7. The message was given up, but it is not lost. Take its number and read it:
   ```bash
   nats stream get ORDERS 2
   ```
   **What you should see**: the complete message `order 2`. This is your dead letter.

### 6.7 Term, and duplicate protection

1. In T1, send a broken order, and refuse it for ever:
   ```bash
   nats pub orders.new "this is not an order"
   ```
   ```bash
   nats consumer next ORDERS mailer --term
   ```
   **What you should see**: `Terminated message`. No second try, no circle.
2. Now send the same message twice, with the same number. Do both within two minutes:
   ```bash
   nats pub orders.new "order 99" -H Nats-Msg-Id:order-99
   ```
   ```bash
   nats pub orders.new "order 99" -H Nats-Msg-Id:order-99
   ```
3. Look at the stream:
   ```bash
   nats stream info ORDERS
   ```
   **What you should see**: `Messages: 5`. You had three orders and one broken message. Only one `order 99` was added.
4. Wait more than two minutes, and send it again. Now the number is 6. The memory for duplicates has a time limit, called the *duplicate window*.

### 6.8 Watch a database tell its story

1. Open a normal terminal. Start Postgres with a more detailed WAL:
   ```bash
   docker run -d --name pg-cdc -e POSTGRES_PASSWORD=practice-only postgres:17 -c wal_level=logical
   ```
   `wal_level=logical` means: write enough into the diary that others can understand each row.
2. Open `psql`:
   ```bash
   docker exec -it pg-cdc psql -U postgres
   ```
   If you see a connection error, the database is still starting. Wait a few seconds and try again.
3. Create a table and a bookmark. In Postgres, the bookmark is called a **replication slot**:
   ```sql
   CREATE TABLE orders (id int PRIMARY KEY, item text, event_time timestamptz);
   ```
   ```sql
   SELECT pg_create_logical_replication_slot('demo', 'test_decoding');
   ```
   `test_decoding` is a small translator that comes with Postgres. It turns the WAL into readable text.
4. Change some data:
   ```sql
   INSERT INTO orders VALUES (1, 'book', '2026-01-10 12:00:10+00');
   ```
   ```sql
   UPDATE orders SET item = 'lamp' WHERE id = 1;
   ```
5. Read the story:
   ```sql
   SELECT data FROM pg_logical_slot_get_changes('demo', NULL, NULL);
   ```
   **What you should see**, similar to this:
   ```text
    BEGIN 748
    table public.orders: INSERT: id[integer]:1 item[text]:'book' event_time[...]:'2026-01-10 12:00:10+00'
    COMMIT 748
    BEGIN 749
    table public.orders: UPDATE: id[integer]:1 item[text]:'lamp' event_time[...]:'2026-01-10 12:00:10+00'
    COMMIT 749
   ```
   Look closely. The table only knows "lamp". The diary also knows that it was "book" before.
6. Run the same `SELECT` again. **What you should see**: nothing. The bookmark has moved.
7. ⚠️ Delete the bookmark. A slot that nobody reads keeps the WAL for ever, and fills the disk:
   ```sql
   SELECT pg_drop_replication_slot('demo');
   ```

### 6.9 Windows with event time

1. Still in `psql`, add orders. The last line arrives late: it happened at 12:00, but you insert it at the end.
   ```sql
   INSERT INTO orders VALUES
     (2, 'pen',  '2026-01-10 12:00:40+00'),
     (3, 'book', '2026-01-10 12:01:05+00'),
     (4, 'lamp', '2026-01-10 12:02:30+00'),
     (5, 'book', '2026-01-10 12:00:55+00');
   ```
2. Count per minute, by event time:
   ```sql
   SELECT date_trunc('minute', event_time) AS minute, count(*) FROM orders GROUP BY 1 ORDER BY 1;
   ```
   `date_trunc` cuts off the seconds. So all orders of one minute land in the same window.
   **What you should see**: 3 orders for 12:00, 1 for 12:01 and 1 for 12:02. (The hour may look different, depending on the time zone.)

The late order was counted in the right window. A stream program that had closed the window at 12:01 would have reported 2.

### 6.10 Clean up, at the very end

**Do the exercise in Section 10 first.** It uses the broker. You can close the toolboxes at any time, and open them again with step 3 of 6.2. The streams stay in `nats-lab`.

⚠️ When you have finished, this deletes the practice containers and their data. Type `exit` in both toolboxes and `\q` in `psql`. Then:

1. ```bash
   docker rm -f -v nats-lab pg-cdc
   ```
2. ```bash
   docker network rm stream-lab
   ```

---

## 7. Configuration and Output Line by Line

### 7.1 Reading `nats consumer info`

📖 *Read along. You can skip Section 7 on the first read. You can also run `nats consumer info ORDERS mailer` in the lab.* These are the lines that matter. Your own numbers can differ a little, for example if you repeated a step:

```text
Configuration:
                    Name: mailer
               Pull Mode: true
          Deliver Policy: All
              Ack Policy: Explicit
                Ack Wait: 20.00s
      Maximum Deliveries: 3
         Max Ack Pending: 1,000

State:
  Last Delivered Message: Consumer sequence: 6 Stream sequence: 4
    Acknowledgment Floor: Consumer sequence: 6 Stream sequence: 4
        Outstanding Acks: 0 out of maximum 1,000
    Redelivered Messages: 0
    Unprocessed Messages: 1
```

| Line | Meaning | When should you worry? |
| :--- | :--- | :--- |
| `Ack Wait` | How long the server waits for an answer | If it is shorter than your slowest work |
| `Maximum Deliveries` | The limit for tries | If it is missing or −1 |
| `Max Ack Pending` | How many messages may be open at once | If the open number reaches it: then nothing more is delivered |
| `Last Delivered Message` | The newest message that was given out | – |
| `Acknowledgment Floor` | Everything up to here is finished | If it stands still while others move |
| `Outstanding Acks` | Given out, but not answered | If it stays high |
| `Redelivered Messages` | Messages that needed another try | If it grows |
| `Unprocessed Messages` | The lag | If it only goes up |

**A trap.** The *consumer* sequence can be much larger than the *stream* sequence. The consumer number counts deliveries. The stream number counts messages. If a consumer has delivered ten million times, and the stream has a thousand messages, something is going in circles.

### 7.2 A careful consumer, in words

```text
for each message:
    try to read the content
        not readable              → save as dead letter, TERM
    begin a database transaction
        insert the message number into "done"
            already there         → rollback, ACK        (a repeat)
        do the work
    commit
        worked                    → ACK
        temporary error           → rollback, NAK with a delay
        permanent error           → rollback, save as dead letter, TERM
```

Every line has a reason:

- The number and the work are in **one** transaction. So there is never a number without work.
- The ack comes **after** the commit. If the program crashes in between, the message comes again, and the table `done` recognises it.
- The dead letter is saved **before** the term. The other way round, a crash would lose it.
- For work outside the database, such as sending a mail, a tiny risk remains. Give the mail service an idempotency key if it accepts one.

---

## 8. What Can You Change?

| Setting | Effect | Suggestion |
| :--- | :--- | :--- |
| `max-age`, `max-bytes` of a stream | How long, and how much is stored | Always set at least one. "Unlimited" ends with a full disk |
| `max-deliver` | The limit for tries | Always set it. 5 to 10 is a common start |
| `backoff` | Growing pauses after a missing ack | Cover a typical outage, for example up to some minutes |
| Delay in the nak | Pause after a refusal | The code decides this. A plain nak has no pause |
| `ack wait` | Patience with silence | Longer than your slowest normal work |
| `max-pending` | How much one consumer may hold open | Lower it for slow, heavy work |
| `dupe-window` | Memory for duplicates | It costs memory. It does not replace the check in the consumer |
| `replicas` | Copies of the stream | 3 in production. It needs three NATS servers |

You can change most settings of a consumer with `nats consumer edit`. Try first with `--dry-run`, as in Lesson 0023.

---

## 9. Troubleshooting: Three Stories

### Story 1: One message fills a disk

1. **Symptom**: an alert says that the disk for logs is 85% full. Last week it was 40%.
2. **Gather**: which service writes the most? It is a consumer called `invoice`. It writes the same line again and again: `invalid customer number`.
   ```bash
   nats consumer info ORDERS invoice
   ```
   The stream sequence stands still. The consumer sequence jumps by hundreds each second.
3. **Cause**: one message has a customer number that is not valid. The code answers every error with a nak. There is no limit and no delay.
4. **Quick fix**: read the message with `nats stream get`, and save it. Then set a limit with `nats consumer edit ORDERS invoice --max-deliver 5`. The circle ends.
5. **Real fix**: in the code, a permanent error leads to a dead letter and a term.
6. **Prevention**: an alert for redeliveries, and a rule for the team: no consumer without `max-deliver`.

### Story 2: Customers receive two mails, but only on Mondays

1. **Symptom**: double mails, only at busy times.
2. **Gather**: `Ack Wait` is 30 seconds. On Mondays, the mail server is slow, and one mail takes 40 seconds.
3. **Cause**: after 30 seconds, NATS thinks that the consumer is dead. It gives the message to a second consumer. The first one is only slow, and still finishes.
4. **Fix**: raise `ack wait`, or send "in progress" while working. And remember finished numbers, because a repeat is always possible.

### Story 3: The database disk is full, but the tables are small

1. **Symptom**: the tables need 5 GB. The disk shows 200 GB.
2. **Gather**: the folder `pg_wal` is huge. Ask for the bookmarks:
   ```sql
   SELECT slot_name, active, restart_lsn FROM pg_replication_slots;
   ```
   One slot has the value `f` (false) in `active`.
3. **Cause**: a test with a CDC tool ended weeks ago. The tool is gone, but its slot is still there. You know this trap from Lesson 0029 (Section 9, Story 2). There the lost reader was a follower, here it is a CDC tool.
4. **Fix**: ask who owns the slot. When you are sure that nobody needs it, remove it with `pg_drop_replication_slot`. ⚠️ If the tool is still in use, it must then read all data from the beginning.
5. **Prevention**: an alert for slots that are not active, and the setting `max_slot_wal_keep_size` as an upper limit.

### If you see X, look at Y

| What you see | Where to look |
| :--- | :--- |
| Lag only goes up | Is the consumer running? Is one step slow? Do you need more consumers? |
| Lag is there, but nothing is delivered | `Outstanding Acks` has reached the maximum |
| Messages disappear | `max-age` or `max-bytes` of the stream; or plain NATS without a stream |
| `no responders available for request` | No stream listens to this subject, or JetStream is off |
| Messages in the wrong order | Several consumers in parallel, or redelivery |
| A window shows a strange peak after an outage | You use processing time instead of event time |

---

## 10. Key Callouts

### ⚠️ Exam Alert

- Plain NATS is *at most once*. JetStream with acks is *at least once*.
- `Nak` means "again". `Term` means "never again".
- A log keeps messages after reading. A queue deletes them.
- Order in Kafka is only guaranteed inside one partition.
- `uniq` needs sorted input. It only compares neighbours.

### 🧠 Retrieval Practice

1. A consumer finished its work, and crashed before the ack. What happens next?
2. Which three things must every consumer have against poison?
3. Why is writing to the database and to the search engine from the app dangerous?

### ⚡ Common Mistake

Answering every error with a nak. It feels safe, because nothing is lost. But it treats "the database is having a short break" and "this text is nonsense" in the same way. Ask in the code: *Will it work later?* Only then use a nak.

### 📋 Key Concept

**At least once, plus an idempotent consumer, is effectively once.** Do not look for a product that saves you from thinking about repeats. Design for them.

### 💡 Pro Tip

Put three things into every message from the first day: a unique number, the time when it happened, and a version of the format. They cost a few bytes. Adding them later, with a hundred million old messages in the stream, is much harder.

### 🔬 Hands-On Exercise

Build a small dead letter stream. You need the broker, the stream `ORDERS` and the consumer `mailer` from the lab. In a toolbox:

1. Create a second stream:
   ```bash
   nats stream add DEAD --subjects 'dead.>' --storage file --max-age 720h --defaults
   ```
2. Take messages with `nats consumer next ORDERS mailer` until the command ends with a timeout. Now nothing old is waiting. Then send a broken order:
   ```bash
   nats pub orders.new "this is not an order"
   ```
   Look at it, without an answer:
   ```bash
   nats consumer next ORDERS mailer --no-ack
   ```
3. Send its content to `dead.mailer`, with a reason in the header:
   ```bash
   nats pub dead.mailer "this is not an order" -H Reason:unreadable
   ```
4. Wait until the message comes back:
   ```bash
   sleep 25
   ```
   Then terminate it:
   ```bash
   nats consumer next ORDERS mailer --term
   ```
   If it says that no message is there, you were too fast. Wait ten seconds and try again.
5. Read the dead letter with `nats stream get DEAD 1`. **What you should see**: the content and the reason.

You did by hand what a good consumer does in code: first save, then term.

---

## 11. Cheat Sheet

| Goal | Command |
| :--- | :--- |
| All streams | `nats stream ls` |
| Details of a stream | `nats stream info ORDERS` |
| One message by number | `nats stream get ORDERS 2` |
| All consumers with lag | `nats consumer report ORDERS` |
| Details of a consumer | `nats consumer info ORDERS mailer` |
| Take and ack | `nats consumer next ORDERS mailer` |
| Take and refuse | `nats consumer next ORDERS mailer --nak` |
| Give up a message | `nats consumer next ORDERS mailer --term` |
| Send with a number | `nats pub SUBJECT "text" -H Nats-Msg-Id:abc` |
| Postgres slots | `SELECT * FROM pg_replication_slots;` |

⚠️ `nats consumer next` on a **real** consumer takes messages away from the real program. In production, only look: use `info`, `report` and `stream get`.

| Idea | One sentence |
| :--- | :--- |
| Batch | A pile with an end |
| Stream | A river without an end |
| Queue | Reading deletes |
| Log | Reading moves a bookmark |
| Dead letter | Put aside for a person |
| CDC | The database's diary as messages |
| Outbox | Save the data and the wish to send in one transaction |
| Event time | When it happened, not when you saw it |
| Batch join | Copy the small table to every worker; else sort both |
| Popular key | Spread it, or count in two steps |
| Batch output | Build new files, then switch in one moment |
| Command and event | A wish that can be refused; a fact that cannot |
| New reader of CDC | A snapshot plus its position, then the changes |
| Stream crash | Checkpoint inside, idempotent writes outside |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Give one task from your daily life that is batch, and one that is a stream.
2. What are map, shuffle and reduce in the example with the votes?
3. Why can a new service read old orders from a log, but not from a queue?
4. What is the difference between event time and processing time?
5. (Section 3.12) You join a billion clicks with a table of 200 countries. Which way of joining is best, and why?

### B. Command Practice (predict before running)

1. You send five messages to `orders.new`, and nobody is listening. Then you create a new consumer with `--deliver all`. How many messages does it get?
2. The same, but with `--deliver new`. How many?
3. You run `uniq -c mapped.txt` in 6.1, without sorting first. What is wrong with the result?

### C. Output Reading

The *consumer sequence* counts deliveries. The *stream sequence* counts messages (see "A trap" in 7.1).

```text
           Ack Wait: 30.00s
 Maximum Deliveries: unlimited
Last Delivered Message: Consumer sequence: 9,204,118 Stream sequence: 1,530
   Outstanding Acks: 1 out of maximum 1,000
Unprocessed Messages: 0
```

1. How many messages does the stream have, roughly?
2. How often did the server deliver?
3. What is happening, and what do you check next?

### D. Troubleshooting Scenario

The payment provider is down for 20 minutes. Afterwards, 300 good orders are missing in the payment system. The consumer has `max-deliver 5`, and answers every error with a nak without a delay.

- **Hint 1**: How long do five tries take without a delay?
- **Hint 2**: Where are the messages now?

### E. Practical Challenge

Design the message flow for a small shop on paper. After an order, three things must happen: a mail, a change of the stock, and a line in the statistics.

1. Which subject and which stream do you use?
2. How many consumers, and with which settings?
3. For each consumer: what happens if a message arrives twice?
4. How do you make sure that an order in the database always leads to a message?

### F. Competency Checklist

- [ ] I can explain batch and stream with my own example.
- [ ] I can explain a queue and a log with a drawing.
- [ ] I have created a stream and a consumer.
- [ ] I know when to use ack, nak and term.
- [ ] I can find a message that goes in circles.
- [ ] I can explain why "exactly once" needs the help of my own code.
- [ ] I have seen changes come out of the WAL.
- [ ] I can explain why the last window is never quite certain.

### Multiple-Choice Assessment

#### Question 1
A consumer receives a message with a date that can never be read. What should it do?
- A) Nak at once
- B) Say nothing
- C) Save it as a dead letter, then term
- D) Stop the whole program

#### Question 2
Which sentence about "at least once" is true?
- A) A message can be lost, but never doubled.
- B) A message can be doubled, so the consumer must handle repeats.
- C) Each message arrives exactly once.
- D) It works only with Kafka.

#### Question 3
Your app writes an order to the database, and then sends a message. Between the two, it crashes. What prevents this problem?
- A) Sending the message first
- B) A faster broker
- C) An outbox table in the same transaction, or CDC
- D) A bigger `ack wait`

#### Question 4
A consumer needs up to 60 seconds for a message. `Ack Wait` is 30 seconds. What happens?
- A) The message is deleted.
- B) The message is delivered again while the first one is still working.
- C) The server waits longer automatically.
- D) The consumer is removed.

---

## Answer Key

### Section A
1. For example: laundry once a week (batch), answering the doorbell (stream).
2. Map: a sticker with the name for each vote. Shuffle: equal names go to one table. Reduce: counting at each table.
3. A log keeps messages after reading. Every reader has its own bookmark, and can begin at line 1. In a queue, finished messages are deleted.
4. Event time is when it happened. Processing time is when your system worked on it. They differ when something was offline, slow, or read again.
5. The broadcast hash join. The table with the countries fits into the memory of every worker. So the billion clicks do not have to be moved or sorted.

### Section B
1. All five, plus any older orders that are still in the stream. The stream stored them.
2. None. `new` begins with messages that arrive after the consumer was created.
3. `uniq` only compares neighbours. `book` appears twice: once with 1, and once with 3. Nobody adds the two numbers.

### Section C
1. About 1,530. That is the stream sequence.
2. More than 9 million times.
3. Few messages, but millions of deliveries: at least one poison message goes in circles. There is no limit for tries. Check the log of the consumer for the error, read the message with `nats stream get`, set a limit, and repair the reaction in the code.

### Section D
Without a delay, five tries are over in less than a second. So every order that arrived during the outage was given up quickly. The messages are **still in the stream**, as long as `max-age` has not passed.

*Repair now*: find the numbers in the notices (`MAX_DELIVERIES`), read the messages, and send them again. The consumer must be idempotent, because some may have been paid.
*For the future*: a nak with a growing delay, so that the tries together cover more than a usual outage. And an alert when a message is given up. A circuit breaker (Lesson 0032) also helps: when the provider is down, stop taking messages at all.

### Section E
One possible solution:

1. The subject is `orders.placed`, in a stream `ORDERS` with a maximum age of some days.
2. Three consumers: `mailer`, `stock` and `stats`. Each has its own bookmark, a limit for tries, and a delay.
3. `mailer`: remember the order number. A double mail is annoying but not terrible. `stock`: the number goes into the same transaction as the change of the stock. This one is important. `stats`: count unique order numbers, not messages.
4. An outbox table: the order and the row "please send" are saved in one transaction. A small program sends, and marks the row as done. It may send twice after a crash, and that is fine, because all three can handle repeats.

### Multiple-Choice Answers

**Question 1: C**
- **Why C is right**: the error is permanent. Put it aside for a person, and never try again.
- **Why A is wrong**: it comes back at once, and fails again, without end.
- **Why B is wrong**: silence also leads to redelivery, only more slowly.
- **Why D is wrong**: one bad message must not stop all good ones. After a restart, it would come again.

**Question 2: B**
- **Why B is right**: when an ack is lost, the broker delivers again.
- **Why A is wrong**: that describes "at most once".
- **Why C is wrong**: that would be "exactly once".
- **Why D is wrong**: JetStream, RabbitMQ and many others work this way.

**Question 3: C**
- **Why C is right**: the order and the wish to send are saved together. Nothing falls between them.
- **Why A is wrong**: then a message can exist for an order that was never saved.
- **Why B is wrong**: speed makes the gap smaller, but does not close it.
- **Why D is wrong**: `ack wait` is about consumers, not about the sender.

**Question 4: B**
- **Why B is right**: after 30 seconds without a word, the server assumes a crash.
- **Why A is wrong**: a missing ack never deletes a message.
- **Why C is wrong**: the server only waits longer if the consumer reports "in progress".
- **Why D is wrong**: the consumer stays. Only the message is given out again.

---

## Where to go next

You have finished the part about data systems. Go to **Lesson 0032: Stability Antipatterns and Patterns**. There you learn how one slow part can pull down a whole company, and how to stop it.

## Further reading

- Martin Kleppmann, *Designing Data-Intensive Applications*, 1st edition (2017), Chapter 10 "Batch Processing" and Chapter 11 "Stream Processing".
- NATS documentation, "JetStream": `https://docs.nats.io/nats-concepts/jetstream`
- PostgreSQL documentation, "Logical Decoding": `https://www.postgresql.org/docs/current/logicaldecoding.html`
