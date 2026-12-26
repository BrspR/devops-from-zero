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
| Second | 3.3 to 3.7 | 6.2 to 6.7: a message broker, a crash and a poison message |
| Third | 3.8 and 3.9 | 6.8 and 6.9: changes from a database, and windows |
| Fourth | Sections 4, 5 and 7 to 9 | The exercises, then 6.10 |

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

The last line is the price. If you need the answer now ("Is the card valid?"), use a direct call.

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

**A log** is a diary. New lines are written at the end. Nothing is removed when somebody reads. Every reader has a **bookmark**: "I have read up to line 41". Kafka is well known for this.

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
| Store them | The stream grows. This is good for a short rush, and bad for ever |
| Slow down the producer | "Back pressure" (Lesson 0032) |
| Throw some away | Fine for temperature values, terrible for orders |

Watch the lag. A lag that goes up at noon and comes down at three is healthy. A lag that only goes up needs help.

### 3.8 Change data capture: the database tells its story

A shop has a database, a search engine and a cache. After an order, all three must change. The tempting solution is **dual write**: the app writes to all three. But what if the second write fails? Or if two apps write in a different order? Then the three do not agree, and nobody notices.

A better idea: write **only** to the database. The database already has a diary of all changes, the WAL (Lesson 0028). Read that diary, and turn each change into a message. This is **change data capture**, or CDC.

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
- **Processing time**: when your system saw it, 12:20.

If you use processing time, a service that was down for an hour seems to have a huge rush afterwards. The rush never happened. So use event time for questions about the real world.

To count "per minute", you cut time into **windows**:

| Window | Picture | Question it answers |
| :--- | :--- | :--- |
| Tumbling | `[0–1)[1–2)[2–3)` | "How many per minute?" |
| Hopping | `[0–5)[1–6)[2–7)` | "In the last 5 minutes, updated every minute" |
| Session | `[...]   [.....]` | "One visit, until the user is quiet for 30 minutes" |

With event time, there is one difficult question: **when is a window finished?** At 12:01, can you publish the result for 12:00? The phone in the tunnel is still missing. You must choose: wait a little and be more complete, or be fast and correct the result later. No tool can make this decision for you.

👉 **Now try 6.9.**

> #### 🔎 Going deeper (optional, skip on first read)
>
> - **Partitions and order.** In Kafka, a topic is divided into partitions. The order is only kept inside one partition. If all messages of one order must stay in sequence, use the order number as the key.
> - **Head-of-line blocking.** In a log with a plain bookmark, one slow message blocks everything behind it. NATS avoids this with one ack per message. The price is that messages can overtake each other.
> - **Log compaction.** Some logs can keep only the newest message for each key. Then the log is like a table: a new reader starts at the beginning and gets the current state of everything.
> - **Event sourcing.** Some teams store only events ("item added", "item removed") as their truth. The current state is calculated. You gain a full history. You pay with more complicated reading, and with the question of how to delete personal data.
> - **Batch and stream together.** Some companies had both for the same number: a quick stream and a slow, exact batch. Maintaining the same logic twice is painful. Modern engines can run the same code on old and new data, so replaying a log replaces the second system.
> - **State in stream processors.** A program that counts per minute has numbers in its memory. After a crash they are gone. So these engines save their state regularly (checkpoints), and continue from there.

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
3. **Cause**: a test with a CDC tool ended weeks ago. The tool is gone, but its slot is still there. Postgres keeps the WAL for a reader who will never come back.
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

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Give one task from your daily life that is batch, and one that is a stream.
2. What are map, shuffle and reduce in the example with the votes?
3. Why can a new service read old orders from a log, but not from a queue?
4. What is the difference between event time and processing time?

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

### Section B
1. All five, plus any older orders that are still in the stream. The stream stored them.
2. None. `new` begins with messages that arrive after the consumer was created.
3. `uniq` only compares neighbours. `book` appears in several groups, with a small number each time.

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
