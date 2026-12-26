# Lesson 0039: The Future of Data Systems

> This lesson ties Lessons 0028 to 0031 together. You know the parts now: tables, copies, transactions, streams. Here you learn how to build one trustworthy system from many parts. At the end, we ask a question that no database can answer: *should* we store this at all?

## Before you start

**After this lesson you will be able to:**

- Say which copy of the data is the truth, and which copies can be built again.
- Rebuild a view next to the old one, and switch without a break.
- Explain why a request needs one number from the first click to the last table.
- Tell the difference between "late" and "wrong", and say which one is worse.
- Write a check that finds wrong data before a customer does.
- See when a program treats people unfairly, and ask the right questions about personal data.

**Read these lessons first:**

- Lesson 0028: rows, indexes and the write-ahead log.
- Lesson 0029: leader, follower and late copies.
- Lesson 0030: transactions, idempotency and consensus.
- Lesson 0031: logs, change data capture and event sourcing.

**A plan for several sittings**

| Sitting | Read | Then do |
| :--- | :--- | :--- |
| First | Sections 1 and 2, then 3.1 to 3.4 | 6.1 to 6.3: a truth and a view |
| Second | 3.5 to 3.7 | Draw the write path and the read path of an app you know |
| Third | 3.8 to 3.11 | 6.4 to 6.7: find a mistake, and repair it |
| Fourth | 3.12 and 3.13 | 6.8: lock data away for ever |
| Fifth | Sections 4, 5 and 7 to 9 | The exercises in Sections 10 and 12, then 6.9 |

The lab database can wait between two sittings. If you restarted your laptop, start it again with `docker start future-lab`, and open `psql` with step 2 of 6.1. Do 6.4 to 6.7 in one go, because each step needs the one before.

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| System of record | The place that is right if two places disagree. Also called the source of truth |
| Derived data | Data that was calculated from other data. You can lose it and build it again |
| View | Here: derived data in a shape that is good for one kind of question |
| Materialised view | A view whose result is stored, not calculated at each question (Lesson 0028) |
| Reprocessing | Going through all old data again with new code |
| Unbundling | Building "one big database" from several specialised tools |
| Write path | Work that is done when data arrives |
| Read path | Work that is done when somebody asks |
| End-to-end | From the very first step to the very last one, not only in the middle |
| Timeliness | The data is fresh |
| Integrity | The data is right: nothing lost, nothing doubled, nothing invented |
| Audit | A check: do the numbers really fit together? |
| Bias | An unfair lean in a decision, for example against one group of people |
| Feedback loop | A result that changes the world in a way that makes the result stronger |

---

## 1. What Is It?

### The problem in daily life

A family has a calendar on the kitchen wall. The father copies the dates into his phone. The daughter writes her own list. The grandmother has a paper copy from last month.

On Sunday, the phone says "dentist at 9", and the wall says "dentist at 10". Who is right?

The family needs a rule: **the wall is the truth. Everything else is a copy of the wall.** Now each difference has an answer. If the phone is lost, copy the wall again.

### In computers

A shop starts with one database. Then it needs a search engine, because the database is bad at searching text. Then a cache, for speed. Then a warehouse for reports. Then a stream for other teams. Now the same price of the same shoe lives in five places.

No single product does all jobs well. A seller may tell you that theirs does. But the ways in which people use data are too different. So the interesting question is not "which database?" It is: **how do the parts fit together?**

```text
                       ┌──► search engine     (derived)
 user ──► database ────┼──► cache             (derived)
          (truth)      ├──► warehouse         (derived)
                       └──► list for the app  (derived)
```

**In words**: every change goes to one place first, the database. The four others are made from it. An arrow always goes away from the truth, never back.

---

## 2. Why Do We Use It?

**Without a clear direction**, each app writes to every place where it needs something. After a year, nobody can draw the picture. If two places disagree, nobody knows which one is wrong. People repair it by hand, and break something else.

**With a clear direction**, three good things happen:

1. **Every difference has an answer.** The truth wins.
2. **You may lose the copies.** Build them again.
3. **You may change your mind.** A new idea needs a new view, not a dangerous change to the old one.

### When do you not need this?

One database with good indexes serves a surprising number of companies. An index and a view inside one database are derived data too, and the database looks after them for you. *Do not build for a size that you do not have.* Add a second system when the first one really cannot do a job.

---

## 3. How Does It Work?

**A friendly note about the source:** the ideas in this section follow the last chapter of the final edition of *Designing Data-Intensive Applications*, but our copy of the book ends one chapter earlier, so they were written from general knowledge.

### 3.1 Truth and derived data

| | System of record | Derived data |
| :--- | :--- | :--- |
| Each fact is there | Once | As often as useful |
| If it is lost | A disaster. You need a backup | A delay. Build it again |
| If it disagrees | It is right, by definition | It is wrong |
| Examples | The orders table, an event log | A cache, an index, a search engine, a report, a trained model |

⚠️ **It depends on the use, not on the product.** The same Postgres can be the truth in one company and a copy in another. So write it down for each store: "truth" or "derived from …".

### 3.2 Two ways to keep places in step

You want the database and the search engine to agree. Lessons 0030 and 0031 gave you two tools:

| | Distributed transaction (2PC) | Log plus derived data |
| :--- | :--- | :--- |
| Order comes from | Locks | The order in the log |
| Exactly one effect comes from | All or nothing | Trying again, with idempotent steps |
| Are you up to date at once? | Yes | No, a little later |
| One part is broken | Everybody stops | Only this part is late |

The last line is the important one. A transaction over many systems *spreads* a fault. A log *holds it in*. The search engine can be down for an hour. The orders continue. Later, it reads the missing part. For many different systems together, the log is usually the better choice. The price is that you must live with "a little later".

### 3.3 One order for everything has limits

A log gives one order. That is its strength. But one order for the whole company is hard:

- One machine must see all messages. At some size, it is too slow, and you split the log. Then there is no order between the pieces.
- In several regions, each region usually has its own leader. Two leaders mean two orders.
- Each microservice has its own data. Two services have no common order.
- Phones work without a network. Their changes arrive in some other order.

**A small story shows why this hurts.** A team plans a surprise party. First, somebody removes the birthday child from the chat group. Then they write: "Party on Friday!" The list of members lives in one system, the messages in another. If the second system is faster, the birthday child reads it too. The order mattered, and nobody kept it.

There is no perfect answer yet. Three things help:

- Put things that depend on each other into the same partition, with the same key.
- Write down what the user *saw* when they decided: "sent while the member list was at version 12".
- If things arrive in the wrong order, have a rule for repairing the result.

### 3.4 Old data, new code

In a normal database you change a table step by step, and you hope. With derived data, there is a calmer way. It is called **reprocessing**:

1. Leave the old view alone. It goes on working.
2. Build a second view from the truth, with the new code.
3. Let a few users read the new view. Compare.
4. Move more and more users.
5. When nobody reads the old view, delete it.

At each step you can go back. That makes people brave, and brave teams improve things.

Some railways did the same with the width of their tracks. You cannot close a railway for a year. So they added a third rail. For some time, old and new trains used the same line. Later, the old rail was taken away.

**A detour in history.** Some years ago, stream tools were not exact. So companies ran two systems: a quick stream for the last minutes, and a slow, exact batch job for the rest. This is called the **lambda architecture**. The idea to keep all raw events was very good. But the same logic had to be written twice, and the two results had to be mixed. Today, one engine can do both: it reads the old events first, and then goes on with the new ones, with the same code.

👉 **Now try 6.1 to 6.3.**

### 3.5 A database turned inside out

What happens when you type `CREATE INDEX` in a database?

1. It takes a picture of the table (a snapshot).
2. It builds the index from it.
3. It adds the changes that came in the meantime.
4. From then on, it keeps the index up to date.

You have seen these steps twice before! A new follower starts like this (Lesson 0029). A search engine with change data capture starts like this too (Lesson 0031). So look at your company from far away. *All stores together are like one huge database.* The search engine is one index of it. The cache is another. The streams between them do the work that a database does inside.

There are two ways to make this huge database feel like one:

- **One question for all** (*federation*). A tool sits on top. You ask it in SQL, and it collects the answer from many stores. This helps with **reading**.
- **One road for all changes** (*unbundling*). Every change travels through logs to all stores. This helps with **writing**, and it is the harder half.

Unbundling follows the Unix idea from Lesson 0031: small tools that do one thing well, connected by a common pipe. Here, the log is the pipe. It keeps the parts apart in two ways:

- **For machines**: a slow or broken part only hurts itself.
- **For people**: each team can improve its own part, and speak with the others only through the log.

⚠️ This is not a race against normal databases. If *one* product does everything you need, take it. It is quicker and much easier to run. Unbundling helps when no single product is enough.

*What is still missing?* A tool as easy as the Unix shell. Imagine that you could connect a database and a search engine with one `|` sign, and everything would stay in step for ever. We are not there yet.

### 3.6 An application like a spreadsheet

In a spreadsheet, you write into one cell, and every formula that uses it changes at once. You never press "please calculate the sums again". Data systems from many vendors should feel like this, but usually they do not.

Think of your code as **formulas between data**:

- The formula for an index is easy: "take this column, and sort it". The database knows it.
- The formula for a search index is longer: split the text into words, find the word stems, repair typing errors.
- The formula for a machine learning model is "learn from all these examples".
- The formula for a page is "put these fields into this design".

When the input changes, the formula runs again. Databases are good at keeping data, but bad at running your own code with tests, versions and deployments. Kubernetes is good at running code. So most systems separate them: **the code keeps nothing, and the state lives elsewhere.** What is still often missing is the *reaction*: the code should run when the data changes, not only when somebody asks.

**Ask, or listen?** At each order, a shop needs the price for posting a parcel.

- *Ask*: call the postage service at each order. If it is slow, every order is slow.
- *Listen*: subscribe to a stream of postage prices, and keep the newest list in your own memory. The order needs no network call. It even works while the postage service is down.

The best network call is the one you do not need. But remember the question of time (Lesson 0031). If you calculate the order again next year, you need the *old* price. So save the price together with the order.

### 3.7 The write path and the read path

Data makes a journey in two parts:

```text
   write path (done early)              read path (done when asked)
 change ──► log ──► index, cache  ║  ◄── question ◄── user
                                  ║
                        the border: ready results wait here
```

**In words**: from the left, new data is prepared and stored. From the right, a person asks. In the middle, they meet.

You can move the border:

| Where is the border? | Work when writing | Work when reading |
| :--- | :--- | :--- |
| No index: look through all texts for each question | Almost nothing | Huge |
| An index | Some | Some |
| Every possible answer is ready | Endless | Almost nothing |
| A cache for the most common questions | Some | Little, for common questions |

So an index, a cache and a view are not three different subjects. They are three places for the same border.

**The border can move into the phone.** A web page is often a copy of the state at the moment when you opened it. It gets old, and you must reload. But an app can keep its data on the device. It works in the tunnel, and later it catches up.

The server can *push* each change to it, through a connection that stays open. If the connection was lost, the app says: "I have read up to number 41." You know this bookmark already. The phone is one more consumer of the log.

Chat and games do this today. Many other apps could. But most databases and libraries still only know "ask once, answer once".

> **🔎 Going deeper (optional, skip on first read)**
>
> **Questions are events too.** You can also write *reads* into a log. Then you can see later what the customer saw before they decided. "It said two days for delivery when I bought it." This costs more storage, but it is good evidence.
>
> **Questions that need many partitions.** "How many different customers saw this offer?" The lists live on many machines. A stream engine can send the question to all partitions and put the answers together. The same way works for judging a payment: is the address risky, is the card risky, is the device risky? Each part has its own partition.

### 3.8 One number, from end to end

A customer in a train presses "Pay". The payment works. But the answer gets lost in a tunnel. The page says "Something went wrong". The customer presses "Pay" again.

Now count the protections. **Every one of them fails:**

- TCP removes doubled packets. But only inside *one* connection. The second click is a new connection.
- The database transaction is all or nothing. But there are now two transactions, and both are correct.
- The stream engine works "exactly once". But it received two different messages.

Each protection works in its own small part. Only the browser knows that both clicks mean the same wish. So the protection must begin *there*. The page creates a number when the form is opened. The number travels with the request, through every service, to the last table. There, a unique rule refuses the second one. (You did this in Lesson 0030, Section 6.7.)

This is an old and strong idea. It is called the **end-to-end argument**: *some things can only be done completely at the two ends. Help in the middle is good for speed, but it is not enough.* It is true for other things too:

- **Damaged data.** The network checks each packet. But a bug in a server can still damage a file. Only a checksum from the sender to the last disk finds everything.
- **Secrets.** Wi-Fi encryption protects the air. TLS protects the way to the server. Only encryption from person to person protects against a curious server.

So a safe database does not make your app safe. You still have to think about the whole way.

### 3.9 Rules without a big transaction

**Only one person may have a name.** Send all requests into a log. Choose the partition by the *name*. So all requests for `sara` land in the same partition, one after the other. One program reads them. The first gets "yes", all others get "no". For more speed, add partitions. This works for every rule of the kind "only one may win": a seat, a user name, the last piece in stock.

**A transfer between two accounts.** Anna sends 20 to Ben, and the two accounts live in different partitions. No distributed transaction is needed:

1. The app writes *one* message: "request r-77: 20 from Anna to Ben". One message is always all or nothing.
2. A program reads it and writes two messages: "r-77: Anna −20" and "r-77: Ben +20".
3. The next programs change the accounts. They remember the number r-77, and ignore repeats.

What if step 2 crashes in the middle? It starts again, reads the same message, and writes the same two messages again. The number stops the double effect. So nothing is lost and nothing is doubled. The only cost: for a short time, the money has left Anna and has not reached Ben.

Must you check first that Anna has enough money? Add one more step before step 1, in the partition of Anna. It decides, and only then writes the message.

👉 **Now try 6.4.**

### 3.10 Late is annoying, wrong is terrible

"Consistency" mixes two different things. It helps to separate them:

| | Timeliness | Integrity |
| :--- | :--- | :--- |
| The question | Is it fresh? | Is it right? |
| A break looks like this | The purchase from today is not in the list yet | The sum is not the sum of the lines |
| Does waiting help? | Yes | No, never |
| In short | Late for a while | Wrong for ever |

A credit card list that misses yesterday is normal. A credit card list that adds up wrongly is a scandal. **So if you must choose, protect integrity.**

And here is good news. Classic transactions give both together. The log way gives up freshness, but it can keep integrity very well. You know the four ingredients:

- One action is one message, so it is all or nothing.
- Everything else is calculated from it, with code that always gives the same result.
- The number of the request goes from end to end.
- Messages never change. So after a bug, you can calculate everything again.

**And many rules are softer than they look.** An airline sells more seats than it has, on purpose. A shop finds a broken lamp in the box, although the computer said "one left". A bank lets you go below zero, and takes a fee. In all these cases, there is already a way to say sorry: a voucher, a refund, a later flight. If the apology is cheap enough, do not wait for a strict check. Write first, check a moment later, and repair the few bad cases.

Such systems need much less coordination. They stay fast, even across continents. But too many apologies are bad too. You look for the best point between two costs: *waiting* and *saying sorry*. Keep the strict way for the few steps that cannot be taken back.

### 3.11 Trust, but check

We always assume something. The disk keeps what we wrote. The processor adds correctly. The database keeps its promises. Most of the time, this is true. But with many machines and many years, "almost never" happens:

- Disks and memory can change a bit without telling anyone.
- Famous databases had bugs in their unique rules and in their strict isolation levels.
- And *your* code has more bugs than the database. Most apps are tested much less.

So do not only trust. **Look.** Big storage services read all their files again and again, and compare them with other copies. They do not ask *whether* something is damaged. They expect it, and want to find it early. You can do the same on a small scale:

- **Restore your backup regularly.** A backup that nobody has ever restored is a hope.
- **Compare the derived data with the truth.** Do the lines add up to the balance? Are there as many orders in the search engine as in the database?
- **Do it all the time**, not only once a year. If a mistake is found after an hour, the repair is small. Such checks also let you change things faster, as tests do for code.

Event logs make this easy. "The balance is 70, because of these three lines" can be checked. A table that says only "70" cannot explain itself.

👉 **Now try 6.5 to 6.7.**

> **🔎 Going deeper (optional, skip on first read)**
>
> **What if somebody changes the log on purpose?** You can make this visible. Put a fingerprint (a hash, Lesson 0021) of each page onto the next page. If somebody changes page 1, its fingerprint does not fit any more. To hide it, they would have to change every later page too. Git works like this.
>
> For very long logs, there is a tree of fingerprints, called a **Merkle tree**. It can prove quickly that one line belongs to a big list. The public lists of web certificates (Certificate Transparency) use it. Blockchains use the same tools, and add agreement between parties who do not trust each other. For most companies, that last part is far more than they need. But the idea of a log that can be *proved* is useful.

### 3.12 Programs that judge people

So far, data was numbers. But behind many rows there is a person. A person who builds a system also has a part in what it does.

**When the computer says no.** Programs help to decide who gets a loan, a flat, a job, or insurance. For the company, a "no" is cheap: one risky customer less. For the person, many small "no"s from many companies can close every door. They did nothing wrong, and there is nobody they can ask.

**A program is not neutral.** It learns from the past. If people were unfair in the past, the program learns to be unfair, and it does it quickly and politely. Removing the column "origin" does not help. The postcode may say nearly the same. A model can only repeat yesterday. If tomorrow should be better, people must decide so.

**Who is responsible?** If a clerk makes a mistake, you can complain. If a program does, people shrug. So ask before you build:

- Can we explain a decision to the person concerned?
- Can they correct wrong data about themselves?
- Is the result *true for this person*, or only true for "people like them"?
- Who looks at the cases in which the program is wrong?

**Circles that grow.** Somebody loses a job, and pays one bill late. The score goes down. Employers look at the score, so there is no new job. So the next bill is late too. The program made its own prediction come true. This is a **feedback loop**. A page that only shows you what you already like is another one: opinions grow harder on every side. Do not look only at the program. Look at the whole circle, with the people in it.

### 3.13 Data about people

There are two very different cases:

- *You* type your address, because you want a parcel. The system works for you.
- The system writes down where you click, how long you stop, and where you walk. Now somebody else is the customer, for example an advertiser. **You are what is being sold.**

**A small test.** Take a sentence such as "we collect data to improve the experience". Replace "data" by "surveillance". Does it still sound fine? Sometimes it does. Sometimes you will be surprised.

**"But they agreed!"** Did they? Few people read the long text, and few could understand it. Often there is no real choice either, because friends, schools and shops are all there. And data tells about others who were never asked: your address book is full of them.

**Privacy does not mean having secrets.** It means that *you decide* who learns what. You tell your doctor more than your neighbour. When a company collects everything, this decision moves from the person to the company. Settings that only hide things from other users do not change that.

**Data is also a danger for its owner.** People call data "the new oil". It may be better to think of dangerous chemicals. It can leak. It can be stolen. It is sold when the company goes bankrupt. A later government may ask for it. You cannot know who will hold it in twenty years. *What you never stored, nobody can steal.*

**We have seen this before.** The first factories brought wealth, but also black rivers and children at machines. It took decades until there were rules. They cost money, and still nobody wants to go back. Data may be the pollution of our time. People will ask later what we did about it.

**What you can do as an engineer:**

1. **Collect only what you need**, for a purpose that you can name.
2. **Do not use it for something else later** without asking.
3. **Delete it when the purpose is over.** Set the end date on the first day. "Keep everything for ever" is not neutral.
4. **Let people see, correct and remove** what you know about them.
5. **Protect the rest**: few people with access, encryption, and no real customer data in test systems.
6. **Say something** when a plan feels wrong. You often understand it before anybody else does.

Many countries have laws about this. In Europe, it is the **GDPR**. It contains points 1 to 4 in legal words. This lesson is not legal advice. Ask the person in your company who knows the law.

But what about a log that never forgets, and a person who has the right to be forgotten? One common way: encrypt the personal part with a separate key for each person. To forget the person, destroy the key. Everything that is still in old logs and backups becomes noise.

👉 **Now try 6.8.**

---

## 4. Decision Tree

```text
I need the same data in a second system
│
├── Can an index or a view in my database do it? ── yes ─► stop here, use that
└── no
    ├── Must both be up to date in the same moment?
    │     ├── yes, really ───────────► keep both in one database, one transaction
    │     └── a little later is fine ► log or CDC from the truth to the copy
    └── Is it clear which one is the truth?
          └── no ────────────────────► decide this first, and write it down

A rule must hold ("only one", "never below zero")
│
├── Can a mistake be repaired cheaply? ── yes ─► write first, check later, say sorry
└── no ────────────────────────────────────────► check before, one partition per key

I want to store something about people
│
├── Can I name the purpose in one sentence? ── no ─► do not store it
└── yes ───────────────────────────────────────────► store it, with an end date
```

---

## 5. Tradeoffs

| Choice | You win | You pay |
| :--- | :--- | :--- |
| One database for everything | Simple, fresh, one place to look | Not good at every job |
| Several systems with a log | The right tool for each job, faults stay small | More to operate, copies are late |
| Rebuilding a view beside the old one | You can go back at any time | Double storage for some time |
| Much work when writing | Quick answers | Work for answers that nobody asks for |
| Much work when reading | Flexible questions | Slow answers |
| Listening instead of asking | Fast, works while others are down | Your copy can be old |
| Saying sorry instead of checking | Speed, less waiting | Some angry customers |
| Checking the data all the time | Mistakes are found early | Some computer time |
| Storing less about people | Less danger, less cost | Some questions stay unanswered |

---

## 6. Hands-on

You need Docker, and one terminal. All outputs are examples. On Windows, use the WSL terminal, as in Lesson 0002.

You will build a tiny bank. The **truth** is a list of movements. The **view** is the balance.

### 6.1 Prepare

1. Start Postgres:
   ```bash
   docker run -d --name future-lab -e POSTGRES_PASSWORD=practice-only postgres:17
   ```
   If Docker says that the name is already in use, you have an old container from an earlier try. Remove it with `docker rm -f -v future-lab`, and start again.
2. Open `psql`:
   ```bash
   docker exec -it future-lab psql -U postgres
   ```
   **What you should see**: the prompt `postgres=#`. If you see a connection error, the database is still starting. Wait a few seconds and try again.

### 6.2 The truth

1. Create the list of movements:
   ```sql
   CREATE TABLE events (
     id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
     request_id text NOT NULL UNIQUE,
     account    text NOT NULL,
     amount     int  NOT NULL
   );
   ```
   Section 7 explains each line.
2. Add three movements:
   ```sql
   INSERT INTO events (request_id, account, amount)
   VALUES ('r-1', 'anna', 100), ('r-2', 'ben', 50), ('r-3', 'anna', -30);
   ```
   **What you should see**: `INSERT 0 3`. The last number says that three rows were added.

### 6.3 A view, and what "late" means

1. Calculate the balances, and store the result:
   ```sql
   CREATE TABLE balances_v1 AS
   SELECT account, sum(amount) AS balance FROM events GROUP BY account;
   ```
2. The app should not know the name `balances_v1`. Give it a neutral door:
   ```sql
   CREATE VIEW balances AS SELECT account, balance FROM balances_v1;
   ```
   (In SQL, a `VIEW` is a saved question. It stores nothing itself.)
3. Read as the app does:
   ```sql
   SELECT * FROM balances ORDER BY account;
   ```
   **What you should see**:
   ```text
    account | balance
   ---------+---------
    anna    |      70
    ben     |      50
   ```
4. A new movement arrives:
   ```sql
   INSERT INTO events (request_id, account, amount) VALUES ('r-4', 'ben', 25);
   ```
5. Read again:
   ```sql
   SELECT * FROM balances ORDER BY account;
   ```
   **What you should see**: Ben still has 50. The truth already knows about 25 more. The view is **late**. It is not broken: it was right a moment ago, and it can catch up.

### 6.4 The same request twice

The customer pressed the button again. The same request comes with the same number:

```sql
INSERT INTO events (request_id, account, amount)
VALUES ('r-4', 'ben', 25) ON CONFLICT (request_id) DO NOTHING;
```

**What you should see**: `INSERT 0 0`. Zero rows. The number protected Ben from the second click.

### 6.5 Make a real mistake

Now a program brings the view up to date. But it has a bug: it does not remember what it has already done. It runs twice.

1. The first time:
   ```sql
   UPDATE balances_v1 SET balance = balance + 25 WHERE account = 'ben';
   ```
2. The second time:
   ```sql
   UPDATE balances_v1 SET balance = balance + 25 WHERE account = 'ben';
   ```
3. Read as the app does:
   ```sql
   SELECT * FROM balances ORDER BY account;
   ```
   **What you should see**: Ben has 100. That is **wrong**, and no waiting will repair it. Notice also: there was no error message at all.

### 6.6 The check that finds it

Compare the view with the truth:

```sql
SELECT b.account, b.balance, sum(e.amount) AS correct
FROM balances_v1 b
JOIN events e ON e.account = b.account
GROUP BY b.account, b.balance
HAVING b.balance <> sum(e.amount);
```

**What you should see**:

```text
 account | balance | correct
---------+---------+---------
 ben     |     100 |      75
```

Anna is not in the list, because her numbers fit. (An account that is missing in the view would not appear here. To find it, also compare the number of accounts.) In a real company, this question runs every few minutes, and a result with rows raises an alert.

### 6.7 Build the new view beside the old one

1. Build version 2 from the truth. It also counts the movements:
   ```sql
   CREATE TABLE balances_v2 AS
   SELECT account, sum(amount) AS balance, count(*) AS movements
   FROM events GROUP BY account;
   ```
   The app still reads version 1. Nothing has changed for it.
2. Look at the new one:
   ```sql
   SELECT * FROM balances_v2 ORDER BY account;
   ```
   **What you should see**: Anna with 70 and 2 movements, Ben with 75 and 2 movements.
3. Switch in one moment:
   ```sql
   CREATE OR REPLACE VIEW balances AS SELECT account, balance FROM balances_v2;
   ```
4. Read as the app does:
   ```sql
   SELECT * FROM balances ORDER BY account;
   ```
   **What you should see**: Ben has 75. The app did not change one line.
   To go back, you would run the same command with `balances_v1`. The old table is still there.
5. Leave with `\q`.

You repaired wrong data without a repair by hand. You only needed the truth and a formula.

### 6.8 Forget somebody, even in the backup

You need the program `openssl`. Most Linux systems have it. Work in a normal terminal.

1. Create a folder:
   ```bash
   mkdir -p ~/data-lab/forget
   ```
   ```bash
   cd ~/data-lab/forget
   ```
2. Write a file with invented personal data:
   ```bash
   nano anna.txt
   ```
   Put in one line, for example `Anna, 5 Example Street`, save and close.
3. Create a key for this one person:
   ```bash
   openssl rand -hex -out anna.key 32
   ```
4. Encrypt the file with the key:
   ```bash
   openssl enc -aes-256-cbc -pbkdf2 -in anna.txt -out anna.enc -pass file:anna.key
   ```
5. Imagine that `anna.enc` is now in twenty backups. While the key exists, you can read it:
   ```bash
   openssl enc -d -aes-256-cbc -pbkdf2 -in anna.enc -pass file:anna.key
   ```
   **What you should see**: the line with the address.
6. ⚠️ Now forget Anna. This cannot be undone. That is the purpose:
   ```bash
   rm anna.key anna.txt
   ```
7. Try to read the file with another key:
   ```bash
   openssl rand -hex -out other.key 32
   ```
   ```bash
   openssl enc -d -aes-256-cbc -pbkdf2 -in anna.enc -pass file:other.key
   ```
   **What you should see**: normally `bad decrypt`, and perhaps some strange signs. Rarely, there are only strange signs and no error.

The twenty backups did not change. But nobody can read them any more. *In real life, the hard part is the keys*: they must be kept safe, and they must not lie in the same backup.

### 6.9 Clean up, at the very end

**Do the exercises in Sections 10 and 12 first.** They use the database.

⚠️ This deletes the practice database:

```bash
docker rm -f -v future-lab
```

---

## 7. Configuration and Code Line by Line

### 7.1 The table with the truth

| Line | Meaning |
| :--- | :--- |
| `id bigint GENERATED ALWAYS AS IDENTITY` | The database gives each row a growing number. There can be gaps. That is normal |
| `request_id text NOT NULL UNIQUE` | The number from the first click. It must exist, and it can only exist once |
| `account text NOT NULL` | Whose movement is it? In a big system, this is also the partition key |
| `amount int NOT NULL` | Plus or minus. Real systems store cents, or another small unit, so that nothing is rounded |

Look at what is *not* there: a column "balance". A balance can be calculated. If you stored it here too, the truth could disagree with itself.

### 7.2 A page that describes your data

Every team can write this small table. It answers most questions at night:

```text
Store             Kind      Made from            How late?    How to rebuild
----------------  --------  -------------------  -----------  -------------------------
orders database   truth     users' actions       -            restore from backup (tested in May)
search engine     derived   orders, by CDC       seconds      new index, then switch
cache             derived   orders               5 minutes    delete it, it fills itself
warehouse         derived   nightly copy         1 day        run the night job again
```

| Column | Why it helps |
| :--- | :--- |
| Kind | Tells you who is right |
| Made from | Tells you where to look if it is wrong |
| How late? | A promise. If it is broken, that is an alert |
| How to rebuild | If this is empty, you have found a second truth that nobody knew about |

---

## 8. What Can You Change?

| Setting | Small or early | Large or late |
| :--- | :--- | :--- |
| How long the log is kept | Cheap. But a new view cannot see the past | Every view can be rebuilt. Personal data needs a plan |
| How often you check | Mistakes live longer | Mistakes are found early, with a bit more load |
| Where the border lies (3.7) | Prepare little: flexible | Prepare much: quick |
| How strict a rule is | Check later, apologise sometimes | Check first, wait each time |
| How long personal data is kept | Less danger | More questions can be answered, more can go wrong |

---

## 9. Troubleshooting: Three Stories

### Story 1: The price that would not change

1. **Symptom**: a shoe costs 80 on its own page, but 95 in the search. For three weeks.
2. **Gather**: the database says 80. The search engine says 95. Its log shows no error.
3. **Cause**: the app wrote to both places by itself. Two changes at the same second arrived in a different order (Lesson 0031, Section 3.15).
4. **Quick fix**: the database is the truth. Send this one shoe to the search engine again.
5. **Real fix**: the app writes only to the database. The search engine is filled by CDC.
6. **Prevention**: a job compares a few hundred prices every hour, and raises an alert.

### Story 2: Everything was "exactly once", and still a customer paid twice

1. **Symptom**: two payments of 49.90, four seconds apart.
2. **Gather**: the database has two correct transactions. The stream has two different messages.
3. **Cause**: the browser sent the form again after a network error. Each time, the *server* created a new number.
4. **Fix**: give the money back. Then create the number in the page, when the form is opened, and hand it through to the last table.
5. **Prevention**: a test that sends the same request twice, and expects one payment.

### Story 3: The forgotten copy

1. **Symptom**: a customer asked to be deleted in spring. In autumn, they get an advert by mail.
2. **Gather**: the main database is clean. But a report from last year was exported into a file. A marketing tool reads that file.
3. **Cause**: nobody had a list of the derived copies. So nobody could delete them.
4. **Fix**: delete the person from the file and from the tool. Tell the person honestly what happened. Inform the person who is responsible for data protection.
5. **Prevention**: the page from 7.2, an end date for each export, and deletion that travels through the same log as every other change.

### If you see X, look at Y

| What you see | Where to look |
| :--- | :--- |
| Two systems disagree | Which one is the truth? Who else writes to the copy? |
| The difference disappears after a minute | It was only late. Look at the lag |
| The difference stays | It is wrong. Compare with the truth, rebuild |
| Nobody dares to delete a table | Is it a truth, or derived? Section 7.2 |
| A view cannot be rebuilt | The log is too short, or somebody changed the view by hand |

---

## 10. Key Callouts

### ⚠️ Exam Alert

- Derived data can be lost and built again. The system of record cannot.
- "Exactly once" inside one tool does not protect against a second click.
- Waiting repairs timeliness. Waiting never repairs integrity.
- A cache, an index and a materialised view are all derived data.

### 🧠 Retrieval Practice

1. Which five steps change a view without a break?
2. Why must the request number be created in the browser, and not in the server?
3. What is the difference between "late" and "wrong"? Give one example of each.

### ⚡ Common Mistake

Repairing a derived copy by hand. It works today. Tomorrow, the copy is rebuilt from the truth, and your repair is gone. Always ask: *is the truth wrong, or the formula?* Repair that one.

### 📋 Key Concept

**Tools change every few years. The questions stay.** What is the truth? What is derived from it, and how late may it be? What happens if a step runs twice? What if it never runs? If you ask these four questions, you can judge any new product, even one that does not exist yet.

### 💡 Pro Tip

Before you add a new store, fill in its line in the table of Section 7.2. If you cannot answer "how to rebuild", you are not finished with the design.

### 🔬 Hands-On Exercise

Repair the buggy program from 6.5. It should remember how far it has read.

1. Open `psql` again (6.1, step 2), and create a bookmark. Version 2 already contains everything up to now:
   ```sql
   CREATE TABLE progress AS SELECT max(id) AS last_id FROM events;
   ```
2. A new movement arrives:
   ```sql
   INSERT INTO events (request_id, account, amount) VALUES ('r-5', 'anna', 10);
   ```
3. Begin a transaction:
   ```sql
   BEGIN;
   ```
4. Add only movements *after* the bookmark:
   ```sql
   UPDATE balances_v2 b
   SET balance = b.balance + n.total, movements = b.movements + n.number
   FROM (
     SELECT account, sum(amount) AS total, count(*) AS number
     FROM events, progress WHERE events.id > progress.last_id
     GROUP BY account
   ) n
   WHERE n.account = b.account;
   ```
   **What you should see**: `UPDATE 1`.
5. Move the bookmark, in the same transaction:
   ```sql
   UPDATE progress SET last_id = (SELECT max(id) FROM events);
   ```
   ```sql
   COMMIT;
   ```
6. Run steps 3 to 5 once more. **What you should see** in step 4: `UPDATE 0`. The second run does no harm.

Why does it work? The result and the bookmark are saved together. *Honest limits*: this works for one program at a time, and while nobody adds movements in the middle. A new account would also need an `INSERT`.

---

## 11. Cheat Sheet

| Goal | How |
| :--- | :--- |
| Refuse a repeat | `UNIQUE` on the request number, `ON CONFLICT DO NOTHING` |
| Build a view | `CREATE TABLE v2 AS SELECT ... GROUP BY ...;` |
| Switch in one moment | `CREATE OR REPLACE VIEW name AS SELECT ... FROM v2;` |
| Find wrong data | Join the view with the truth, `HAVING b.balance <> sum(e.amount)` |
| Forget a person in all copies | One key per person, destroy the key |

| Idea | One sentence |
| :--- | :--- |
| System of record | It wins when two places disagree |
| Derived data | Can be built again from the truth |
| Log instead of a big transaction | A fault stays small |
| Reprocessing | New view beside the old one, then switch |
| Write path and read path | An index, a cache and a view move the border between them |
| End-to-end | Only the two ends can protect the whole way |
| Timeliness | Late: wait |
| Integrity | Wrong: repair |
| Apology | Cheap mistakes may be repaired afterwards |
| Audit | Trust, but check all the time |
| Personal data | Collect little, say why, delete early |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Is a trained model for product recommendations truth or derived data? Why?
2. Why does a log hold a fault in, while a distributed transaction spreads it?
3. Name the four steps that a database does for a new index. Where else have you seen them?
4. Why does it not help to remove the column "origin" from the data of a model?

### B. Command Practice (predict before running)

1. You run the `INSERT` from 6.4 ten times. How many rows does it add?
2. In 6.6, you use `balances_v2` instead of `balances_v1`, right after 6.7. How many rows do you see?
3. You run `DROP TABLE events;` and then want to build `balances_v3`. What happens? (⚠️ Try this one last. It deletes the truth of your lab.)

### C. Output Reading

A check runs every five minutes. It compares the number of orders:

```text
time    database   search engine   difference
10:00     50,210          50,180           30
10:05     50,300          50,268           32
10:10     50,395          48,900        1,495
10:15     50,480          48,985        1,495
```

1. What do you think about 10:00 and 10:05?
2. What happened between 10:05 and 10:10? Is it a problem of timeliness or of integrity?
3. What do you do?

### D. Troubleshooting Scenario

A colleague writes: "The cache showed a wrong price, so I corrected it in the cache. Now it is right." An hour later, the wrong price is back.

- **Hint 1**: Is a cache truth or derived data?
- **Hint 2**: Where could the wrong price come from?

### E. Practical Challenge

Design a ticket shop for a concert, on paper. There are 500 seats with numbers.

1. What is the truth? Which derived data do you need?
2. How do you make sure that nobody gets the same seat twice?
3. For which rule could you apologise instead of checking?
4. Which personal data do you store, why, and until when?

### F. Competency Checklist

- [ ] I can say for each store in my company: truth, or derived.
- [ ] I have rebuilt a view beside the old one and switched.
- [ ] I can explain the end-to-end argument with the payment in the train.
- [ ] I can explain the difference between timeliness and integrity.
- [ ] I have written a check that compares a view with the truth.
- [ ] I can name three questions to ask before storing data about people.

### Multiple-Choice Assessment

#### Question 1
The search engine and the database disagree about a price. The database is the system of record. What do you do?
- A) Take the average.
- B) Send the value from the database to the search engine again, and look for the cause.
- C) Change the database, because more customers see the search.
- D) Wait. It will always repair itself.

#### Question 2
Which protection stops a double payment after a second click?
- A) TCP
- B) A database transaction for each request
- C) A request number from the browser, with a unique rule in the last table
- D) A faster server

#### Question 3
Which situation is a break of integrity?
- A) A new order appears in the list after three seconds.
- B) The report shows the numbers of yesterday.
- C) The total does not match the sum of its lines, and stays like this.
- D) The cache is empty after a restart.

#### Question 4
A team wants to store the exact location of every user for ever, "because it might be useful one day". What is the best answer?
- A) Yes, storage is cheap.
- B) Yes, if it is written somewhere on page 40 of the terms.
- C) No. Without a named purpose and an end date, do not collect it.
- D) Yes, but only in the backup.

---

## Answer Key

### Section A
1. Derived. It was calculated from past purchases. If you lose it, you can train it again, as long as you still have the purchases.
2. A transaction needs a "yes" from everybody. One broken part stops all. With a log, the broken part reads later, and the others go on.
3. Take a snapshot, build from it, add the changes from the meantime, keep it up to date. A new follower (Lesson 0029) and a new consumer of CDC (Lesson 0031) start in the same way.
4. Other columns can say nearly the same, for example the postcode. And the examples from the past still contain the unfair decisions.

### Section B
1. None. The number `r-4` already exists.
2. None (`0 rows`). Version 2 was built fresh from the truth, so everything fits.
3. It fails, because `events` does not exist any more. You have lost the truth. The views still show the last state, but nobody can prove or rebuild it. Now you need a backup.

### Section C
1. This looks normal. The search engine is a few seconds late, and the difference stays small.
2. The search engine *lost* about 1,460 orders. The difference does not get smaller, although new orders arrive in both places. So it is not late, it is wrong: integrity.
3. Do not add the orders by hand. Look for what happened at that time, for example a deleted part of the index. Then build a new index from the database beside the old one, compare the numbers, and switch.

### Section D
A cache is derived data. It was filled again from its source, and the source is still wrong. So the colleague repaired the shadow and not the thing. Check the database. If the price is wrong there, correct it there. If it is right there, the program that fills the cache has a bug. Repair it, and then empty the cache.

### Section E
One possible solution:

1. The truth is a list of events: "seat 14 was requested", "seat 14 was sold", "seat 14 was returned". Derived: a map with free seats, the ticket as a PDF, the numbers for the organiser.
2. All requests for one seat go into the same partition, with the seat as the key. The first one wins. In one database, a unique rule on the seat number does the same. Each request also carries a number from the browser.
3. Not for the seat: two people on one chair are a bad evening. But the map with free seats may be a few seconds old. Then the shop says: "Sorry, this seat has just been sold." Two confirmation mails are also only a small harm.
4. Name and mail address, for sending the ticket and for a cancelled concert. The end date is some time after the concert. Invoices may have to be kept longer by law: ask. The date of birth is not needed.

### Multiple-Choice Answers

**Question 1: B**
- **Why B is right**: the truth wins, and the cause must be found, or it happens again.
- **Why A is wrong**: the average is a third price that nobody ever set.
- **Why C is wrong**: then the truth would follow a copy. Next time, nobody knows who is right.
- **Why D is wrong**: only late data repairs itself. Wrong data stays wrong.

**Question 2: C**
- **Why C is right**: only the browser knows that both clicks are the same wish, and the number tells it to everybody.
- **Why A is wrong**: TCP only removes repeats inside one connection.
- **Why B is wrong**: both transactions are correct on their own.
- **Why D is wrong**: a faster server makes it rarer, but networks still break.

**Question 3: C**
- **Why C is right**: the numbers contradict each other, and time does not help.
- **Why A is wrong**: this is only late.
- **Why B is wrong**: this is late too, and perhaps even planned.
- **Why D is wrong**: a cache is derived. It fills itself again.

**Question 4: C**
- **Why C is right**: data without a purpose brings danger and no benefit. In many countries it is also not allowed.
- **Why A is wrong**: storage is cheap, but a leak is not.
- **Why B is wrong**: hidden words are not a real agreement.
- **Why D is wrong**: a backup can be stolen as well, and it is harder to delete from it.

---

## Where to go next

This lesson closes the part about data systems (0028 to 0031). A good next step is to fill in the table of Section 7.2 for one system that you know. If you want to see how large companies check their data, read the part about data integrity in **Lesson 0036**. How teams and architecture shape each other is the subject of **Lesson 0038**.

## Further reading

- Martin Kleppmann, *Designing Data-Intensive Applications*, 1st edition (2017), Chapter 12 "The Future of Data Systems", and the introduction to Part III. This lesson follows the ideas of that last chapter. It was written from general knowledge, because our copy of the book does not contain the chapter. If you own the final edition, read it there too.
- J. H. Saltzer, D. P. Reed and D. D. Clark, "End-to-End Arguments in System Design", 1984. A short and famous paper.
- PostgreSQL documentation, "INSERT", the part about `ON CONFLICT`: `https://www.postgresql.org/docs/current/sql-insert.html`
