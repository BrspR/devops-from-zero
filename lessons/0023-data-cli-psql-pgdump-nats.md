# Lesson 0023: psql, pg_dump and NATS — Ask the Data

---

## Before you start

**What you will be able to do after this lesson**

* Ask a database a question, and read its answer.
* Use a safety belt, so that a wrong command does no harm.
* Make a copy of a table, and prove that the copy works.
* Look into a message system, and see which messages are waiting.
* Find out where a lost order got stuck.

**Read these lessons first**

* Lesson 0003 (Docker). You will run the database in a container.
* Lesson 0008 and Lesson 0015 (storage, databases, backups) help you to understand why this matters. In Lesson 0015, Part D, you already saved and restored a small database.
* Lesson 0019 (`kubectl exec`) for the company part.

You do not need to know SQL or NATS. This lesson starts at zero with both.

**What you need**: only Docker on your laptop. You do not need a cluster.

On Windows, use a WSL terminal. On macOS, all commands work in the normal Terminal.

**How to read this lesson.** Here is a plan:

1. **First sitting (questions to a database):** Sections 1, 2 and 3.1. Then do 6.1 to 6.3.
2. **Second sitting (copies):** Section 3.2. Then do 6.4.
3. **Third sitting (messages):** Section 3.3. Then do 6.5 to 6.7.
4. **Fourth sitting:** Section 7, the stories in Section 9, and the exercises.

You may skip Sections 6.9 and 6.10, Section 9a and everything marked "🔎 Going deeper" on the first read.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Database** | A program that stores data safely and answers questions about it. |
| **PostgreSQL** (Postgres) | A popular database. |
| **Table / row / column** | Like a sheet of paper with lines: the sheet / one line / one kind of information. |
| **SQL** | The language in which you ask a database. |
| **Query** | One question in SQL. |
| **Transaction** | Several changes that belong together: all of them happen, or none. |
| **Dump** | A file with a copy of a database or a table. |
| **Primary / replica** | The main copy, which accepts changes / a second copy, which only follows. |
| **NATS** | A message system: programs leave messages for each other. |
| **JetStream** | The part of NATS that stores messages. |
| **Stream** | A box in which messages are stored in order. |
| **Subject** | The address on a message, such as `orders.new`. |
| **Consumer** | One reader of a stream, with its own bookmark. |
| **Ack** (acknowledgement) | "Thank you, I have finished with this message." |

---

## 1. What Is It?

Imagine a small bank with two rooms.

In the first room is the **big book**. Every payment is written into it. The book must never be wrong, and nothing may be lost. This is the **database**. Its name here is PostgreSQL. You talk to it with a tool called `psql`.

In the second room is the **mailroom**. The clerks leave notes for each other: "Order 12 was paid. Please send the parcel." The mailroom keeps each note until the right person has signed: "Received, and done." This is the **message system**. Its name here is **NATS**. You talk to it with a tool called `nats`.

Why two rooms? The clerk who takes the order does not want to wait until the parcel is packed. They leave a note and serve the next customer. The work goes on in the background.

Now a customer calls: "I have paid, but nothing happens!" What do you do?

1. You go to the mailroom. Was there a note? Has somebody signed it?
2. You go to the big book. Was the payment written down?

This is the whole lesson. **First follow the message, then look for the row.**

```mermaid
flowchart LR
    S["Shop program"] -->|"1. leaves a message"| N["NATS: the mailroom"]
    N -->|"2. delivers it"| B["Payment program"]
    B -->|"3. writes a row"| P["PostgreSQL: the big book"]
    B -.->|"4. signs: done"| N
```

In words: the shop program leaves a message and goes on with its work. NATS delivers the message to the payment program. This program writes a row into the database. Only then does it sign the message. If it crashes before it signs, NATS delivers the message again.

---

## 2. Why Do We Use It?

**Without these tools**, a missing payment is a riddle. The shop team says: "We sent it." The payment team says: "We never got it." Everybody is right, and the customer waits.

**With them**, you can look. Ten minutes later you know: the message arrived, it was delivered four times, and the payment program failed each time because of a missing field.

These tools also answer other daily questions:

* Which table fills the disk?
* Can I get yesterday's version of one table back?
* Why is one program always behind?

**When should you not use them?**

* **Do not change production data by hand.** The program checks many rules before it writes a row. Your own SQL command checks nothing. In an emergency, work with a second person, and write down what you did.
* **Do not run long questions on the primary.** They take power away from the customers. Use a replica.
* **Do not send test messages to real addresses.** Real programs would act on them.

---

## 3. How Does It Work?

### 3.1 A database, tables and SQL

A **server** can hold several **databases**. A database has **tables**. A table looks like this:

```text
 table "orders"

 id | customer | amount | paid
----+----------+--------+------
  1 | Ada      |    100 | yes      ← one row
  2 | Ben      |    250 | no
       ↑
     one column
```

You ask in **SQL**. It reads almost like English:

```sql
SELECT customer, amount FROM orders WHERE paid = false;
```

"Show me customer and amount, from the table `orders`, but only where `paid` is false." Each sentence ends with a semicolon `;`.

There are two groups of sentences:

* `SELECT` only looks. It cannot change a row.
* `INSERT`, `UPDATE` and `DELETE` change data.

**The safety belt.** Write `BEGIN;` before a change. Now nothing is final. Look at the result. If it is right, write `COMMIT;`. If it is wrong, write `ROLLBACK;`, and it never happened. Everything between is one **transaction**.

**Primary and replica.** In production, there is usually a second server that copies every change. Only the primary accepts changes. The replica answers questions, but it refuses every change with `cannot execute … in a read-only transaction`. That is not a fault. It protects you.

**Now try it.** Do 6.1 to 6.3.

### 3.2 A dump: a copy in a file

`pg_dump` reads a database, or one table, and writes everything into a file. `pg_restore` brings it back. You know this from Lesson 0015.

There are two common forms:

* **Plain text**: a file with SQL sentences. You can read it. You restore it with `psql`.
* **Custom** (`-Fc`): a compressed file that only `pg_restore` understands. It is smaller, and you can take out single tables. This is the usual choice.

**One trap costs many people their backup.** The custom form is *binary*: it contains all kinds of bytes, not only letters. If you ask Docker or Kubernetes for a terminal with `-t`, the terminal changes some of these bytes on the way. The file looks fine, but it is broken. So the rule is: **when you write into a file with `>`, never use `-t` or `-it`.** You will break a file on purpose in 6.4, so that you recognise it later.

**Now try it.** Do 6.4.

### 3.3 The mailroom: streams, consumers, bookmarks

A **stream** is a long shelf. Every new message gets a number and goes to the end of the shelf. Each message has an address, the **subject**. Subjects have parts with dots: `orders.new`, `orders.paid`. The sign `>` means "everything after this". So `orders.>` fits to both.

A **consumer** is one reader with a **bookmark**. Two programs can read the same stream with two bookmarks. They do not disturb each other.

```text
 stream ORDERS:   [1] [2] [3] [4] [5] [6]

 consumer "billing":   1 and 2 signed │ 3 delivered, not signed │ 4, 5, 6 waiting
 consumer "report":    1 to 6 signed
```

In words: "billing" has finished two messages. It is working on number 3. Three more are waiting. "report" is finished with everything.

For each message, one of these things is true:

* **Unprocessed**: it waits on the shelf. The reader has not got it yet.
* **Outstanding ack**: it was delivered, but the reader has not signed yet.
* **Acknowledged**: it was signed. The reader is done.
* **Redelivered**: the reader did not sign in time (the **ack wait**, often 30 seconds). So NATS delivered it again.

Two surprises:

1. **Signed messages stay on the shelf.** With the usual setting (retention `Limits`), NATS does not throw a message away when it is signed. Another reader may still need it. It is deleted only when it is too old, or when the shelf is full. If nobody has set such a limit, the shelf grows for ever.
2. **A reader with too many unsigned messages gets nothing new.** There is a border, `max ack pending`, often 1,000. If 1,000 messages are delivered and not signed, NATS waits. This protects a slow program. But from outside, it looks as if NATS were broken.

**Now try it.** Do 6.5 to 6.7.

---

## 4. Decision Tree

```text
A customer says: "My payment is missing."
│
├── 1. Is there a message?
│   ├── No  ................ The sender has a problem. Read its log.
│   └── Yes
│       └── 2. Has the reader signed it?
│           ├── Not delivered yet ....... The reader is behind. Is it running? Is it full?
│           ├── Delivered again and again .. The reader fails. Read ITS log.
│           └── Signed
│               └── 3. Is the row in the database?
│                   ├── Yes ............. Then the display is wrong, not the data.
│                   └── No .............. The reader signed too early. This is a fault in the program.
│
You want to look into a database.
├── Is this a replica? ................... good, ask your question
└── Is this the primary? ................. only short questions, and BEGIN before a change

You want a copy of a table.
├── For another database ................. pg_dump -Fc, without -t in kubectl or docker
└── To read it yourself .................. pg_dump without -Fc
```

Follow the first tree from the top. Each question needs one command. After three questions, you know which team has the problem.

---

## 5. Tradeoffs

### 5.1 Primary or replica?

| | Primary | Replica |
| :--- | :--- | :--- |
| **How fresh is the data?** | Always current | Usually less than a second behind |
| **Can you break something?** | Yes | No, it refuses changes |
| **Does a big question disturb customers?** | Yes | No |
| **Can your question be cancelled?** | No | Yes, a long one can be (Story 2) |

### 5.2 Which form of dump?

| | Plain text | Custom (`-Fc`) | Directory (`-Fd`) |
| :--- | :--- | :--- | :--- |
| **Can you read it?** | Yes | No | No |
| **Size** | Large | Small | Small |
| **Take out one table** | Difficult | Easy | Easy |
| **Several workers at once** | No | Only for the restore | For both |
| **Restore with** | `psql` | `pg_restore` | `pg_restore` |
| **Use it for** | Small things, comparing structures | **The normal case** | Very large databases |

### 5.3 A message, or a direct call?

| | Direct call (HTTP) | Message (NATS) |
| :--- | :--- | :--- |
| **The other program is down** | The call fails at once | The message waits |
| **You need the answer now** | Good | Not suitable |
| **Finding a fault** | Easier | You need the tools of this lesson |
| **The same thing arrives twice** | Rarely | Possible. The reader must be able to live with it. |

---

## 6. Commands and Hands-On

Sections 6.1 to 6.8 run on your laptop. Sections 6.9 and 6.10 show a company. Read along there.

### 6.1 Start a database, and look around

**Step 1.** Start PostgreSQL in a container. The password is only for this practice.

```bash
docker run -d --name lab-db -e POSTGRES_PASSWORD=practice-only postgres:17
```

**What you should see**: a long ID. Wait about ten seconds, because the database needs a moment.

If Docker says that the name `lab-db` is already in use, you have one from an earlier try. Remove it with `docker rm -f lab-db`, and start again.

**Step 2.** Create a database with the name `shop`.

```bash
docker exec lab-db createdb -U postgres shop
```

**What you should see**: nothing. If you read `connection to server … failed`, wait a few seconds and try again.

**Step 3.** Open `psql` in it. `-it` gives you a keyboard. `-U` is the user, and `-d` is the database.

```bash
docker exec -it lab-db psql -U postgres -d shop
```

**What you should see**: a new prompt.

```text
shop=#
```

You are talking to the database now, not to the shell. `shop` is the name of the database. **From here to Step 14, type everything after this prompt.**

**Step 4.** Create a table. Type it line by line, or paste it.

```sql
CREATE TABLE orders (
  id int PRIMARY KEY,
  customer text,
  amount int,
  paid boolean
);
```

**What you should see**: `CREATE TABLE`. While you type, the prompt changes from `=#` to `(#` or `-#`. This means: "I am waiting for the rest." The semicolon at the end sends the sentence.

* `id int PRIMARY KEY`: a number that every row has exactly once.
* `text`, `int`, `boolean`: words, whole numbers, and yes/no.

**Step 5.** Put in three rows.

```sql
INSERT INTO orders VALUES (1, 'Ada', 100, true), (2, 'Ben', 250, false), (3, 'Cleo', 80, false);
```

**What you should see**: `INSERT 0 3`. The last number counts the new rows. In SQL, text stands between single quotes.

**Step 6.** Look at everything. The star means "all columns".

```sql
SELECT * FROM orders;
```

**What you should see**:

```text
 id | customer | amount | paid
----+----------+--------+------
  1 | Ada      |    100 | t
  2 | Ben      |    250 | f
  3 | Cleo     |     80 | f
(3 rows)
```

`t` is true, and `f` is false.

### 6.2 Ask better questions

**Step 7.** Only the unpaid orders:

```sql
SELECT customer, amount FROM orders WHERE paid = false;
```

**What you should see**: Ben and Cleo.

**Step 8.** How many are there, and how much is it together?

```sql
SELECT count(*), sum(amount) FROM orders WHERE paid = false;
```

**What you should see**: `2` and `330`.

**Step 9.** Only the largest one. `DESC` means "largest first". `LIMIT 1` means "stop after one row".

```sql
SELECT * FROM orders ORDER BY amount DESC LIMIT 1;
```

**A good habit:** always write a `LIMIT` when you do not know a table. A real one can have millions of rows.

**Step 10.** `psql` has its own short commands. They begin with a backslash `\` and need no semicolon. Try them one after the other.

| Type this | What it shows |
| :--- | :--- |
| `\l` | All databases on this server |
| `\dt` | All tables in this database |
| `\d orders` | The structure of one table |
| `\dt+` | The tables with their size on disk |
| `\x` | Switches to a view with one column per line. Good for wide tables. Again `\x`: back. |
| `\timing` | Shows how long each question took |
| `\q` | Leave `psql` (not now!) |

If a long list stops with `(END)` or `:`, press `q`.

### 6.3 Change something, with a safety belt

**Step 11.** Ben has paid. But we will make a famous mistake and forget the `WHERE`. First the belt:

```sql
BEGIN;
```

Now the wrong change:

```sql
UPDATE orders SET paid = true;
```

**What you should see**: `UPDATE 3`. Three? You wanted one! This number is your warning. Look at the table with `SELECT * FROM orders;`. Everybody has "paid".

**Step 12.** Say that it never happened.

```sql
ROLLBACK;
```

Look again with `SELECT * FROM orders;`. Everything is as before. Without `BEGIN`, the mistake would be final now.

**Step 13.** And now correctly.

```sql
BEGIN;
```

```sql
UPDATE orders SET paid = true WHERE id = 2;
```

**What you should see**: `UPDATE 1`. That is right.

```sql
COMMIT;
```

**Step 14.** Pretend that this server is a replica. This setting makes your session read-only.

```sql
SET default_transaction_read_only = on;
```

```sql
DELETE FROM orders WHERE id = 3;
```

**What you should see**: `ERROR: cannot execute DELETE in a read-only transaction`. This is exactly what a replica says. Remember this sentence. It means "you are at the wrong server", not "you have no permission".

Now leave `psql`.

```sql
\q
```

**Step 15.** For a single question, you do not have to go in. `-c` sends one sentence.

```bash
docker exec lab-db psql -U postgres -d shop -c 'SELECT count(*) FROM orders'
```

**What you should see**: `3`.

What if the SQL itself contains single quotes? Then put double quotes around it:

```bash
docker exec lab-db psql -U postgres -d shop -c "SELECT * FROM orders WHERE customer = 'Ada'"
```

### 6.4 Make a copy, and break one on purpose

**Step 16.** Make a folder for the files.

```bash
mkdir -p ~/data-lab
```

```bash
cd ~/data-lab
```

**Step 17.** Copy the table `orders` into a file. Here `-t orders` belongs to `pg_dump` and means "only this table".

```bash
docker exec lab-db pg_dump -U postgres -d shop -Fc -t orders > good.dump
```

**Step 18.** Now the wrong way. The first `-t` belongs to `docker exec` and asks for a terminal.

```bash
docker exec -t lab-db pg_dump -U postgres -d shop -Fc -t orders > bad.dump
```

**Step 19.** Compare the sizes.

```bash
ls -l good.dump bad.dump
```

**What you should see**: `bad.dump` is a few bytes larger. The terminal has added some. Nobody warned you.

**Step 20.** Open both with `pg_restore --list`. It only shows the content list. `-i` sends the file into the container.

```bash
docker exec -i lab-db pg_restore --list < good.dump
```

**What you should see**: some lines of comments, and then lines with `TABLE public orders` and `TABLE DATA public orders`.

```bash
docker exec -i lab-db pg_restore --list < bad.dump
```

**What you should see**: an error. Its text varies. This file is worthless. Imagine that you learn this only on the day when you need it. So test every dump with `--list`.

**Step 21.** The real proof is a restore. Bring the good copy into a new, empty database.

```bash
docker exec lab-db createdb -U postgres shop_copy
```

```bash
docker exec -i lab-db pg_restore -U postgres -d shop_copy < good.dump
```

```bash
docker exec lab-db psql -U postgres -d shop_copy -c 'SELECT * FROM orders'
```

**What you should see**: the three orders. (If you repeat this step, you read that the table already exists. That is correct. It is there from the first time.)

**Step 22.** Look at a dump of the structure only. `-s` means "schema", the structure without data. This time we want readable text, so there is no `-Fc`.

```bash
docker exec lab-db pg_dump -U postgres -d shop -s > structure.sql
```

```bash
grep -A 6 'CREATE TABLE' structure.sql
```

**What you should see**: your table as an SQL sentence. Two such files, one from the test system and one from production, can be compared with `diff`. So you find a missing column.

### 6.5 Open the mailroom

**Step 23.** Containers can talk to each other by name if they are in the same Docker network. Make one.

```bash
docker network create data-lab
```

**Step 24.** Start NATS. `-js` switches JetStream on, the shelf for messages.

```bash
docker run -d --name lab-nats --network data-lab nats:2.10 -js
```

**Step 25.** Start a box with the tool `nats`, and go in. `NATS_URL` tells the tool where the server is.

```bash
docker run -it --rm --name lab-box --network data-lab -e NATS_URL=nats://lab-nats:4222 natsio/nats-box:0.16.0
```

**What you should see**: a welcome text or a new prompt. **From here to Step 37, type everything in this box.** If you leave it with `exit`, repeat Step 25. The messages are safe. They are in the other container.

**Step 26.** Create a stream with the name `ORDERS`. It collects all messages whose subject begins with `orders.` `--defaults` answers all other questions with the usual values.

```bash
nats stream add ORDERS --subjects 'orders.>' --defaults
```

**What you should see**: `Stream ORDERS was created`, and a list of settings. If it says that the name is already in use, you have it already.

**Step 27.** The shop program sends three messages. You play the shop.

```bash
nats pub orders.new '{"id":1,"amount":100}'
```

```bash
nats pub orders.new '{"id":2,"amount":250}'
```

```bash
nats pub orders.new '{"id":3,"amount":-80}'
```

Did you see it? The third amount is negative. That will be our problem child.

**Step 28.** Look at the shelf.

```bash
nats stream info ORDERS
```

**What you should see**: a long list. Near the end is `Messages: 3`. Section 7.1 explains the most important lines.

**Step 29.** Read message number 2. The shelf does not change.

```bash
nats stream get ORDERS 2
```

**What you should see**: the subject, the time, and `{"id":2,"amount":250}`.

### 6.6 A reader with a bookmark

**Step 30.** Create a consumer with the name `billing`.

```bash
nats consumer add ORDERS billing --pull --ack explicit --deliver all --wait 20s --filter 'orders.new' --defaults
```

* `--pull`: the reader fetches the messages itself.
* `--ack explicit`: every message needs a signature.
* `--deliver all`: begin at the beginning of the shelf.
* `--wait 20s`: if there is no signature after 20 seconds, deliver it again.
* `--filter`: this reader wants only this subject.

**Step 31.** Fetch one message, and sign it. This tool signs by itself.

```bash
nats consumer next ORDERS billing
```

**What you should see**: message 1, and `Acknowledged message`.

**Step 32.** Where is the bookmark?

```bash
nats consumer info ORDERS billing
```

**What you should see**, near the end: `Outstanding Acks: 0` and `Unprocessed Messages: 2`. One is done, and two are waiting.

**Step 33.** Fetch message 2, and sign it.

```bash
nats consumer next ORDERS billing
```

**Step 34.** Now message 3, with the negative amount. The program crashes and cannot sign. You play this with `--no-ack`.

```bash
nats consumer next ORDERS billing --no-ack
```

**Step 35.** Look at the bookmark at once.

```bash
nats consumer info ORDERS billing
```

**What you should see**: `Outstanding Acks: 1`. The message was delivered, but nobody has signed.

**Step 36.** Wait 20 seconds. Then fetch again without a signature, and look again.

```bash
nats consumer next ORDERS billing --no-ack
```

```bash
nats consumer info ORDERS billing
```

**What you should see**: the *same* message 3 came again. (If the first command ends with a timeout, the 20 seconds were not over yet. Try again.) Now `Redelivered Messages` is `1`. If you repeat this, it comes again and again. A message that can never be processed is called a **poison message**. In a real system, it can keep a program busy day and night.

NATS has a remedy: a highest number of tries. `--max-deliver` sets it.

```bash
nats consumer edit ORDERS billing --max-deliver 5
```

If it asks for a confirmation, answer `y`. After five tries, NATS now stops with this message. It stays on the shelf, so somebody can look at it.

**Step 37.** One table for all readers. This is the most useful view for every day.

```bash
nats consumer report ORDERS
```

**What you should see**: a table with one line for `billing`. It shows the unsigned, the redelivered and the waiting messages.

### 6.7 Do signed messages disappear?

**Step 38.** Look at the shelf once more.

```bash
nats stream info ORDERS | grep Messages
```

**What you should see**: a few lines with this word. One of them says `Messages: 3`. All three are still there, although two are signed. Remember Section 3.3: signing moves the bookmark. It does not empty the shelf.

**Step 39.** A limit would help. `--dry-run` only shows what would change.

```bash
nats stream edit ORDERS --max-age=30d --dry-run
```

**What you should see**: the old and the new setting, `Maximum Age`. Nothing was changed. With this limit, messages older than 30 days are deleted. *Also the ones that a sleeping reader has not read yet.* So this is a decision for the whole team.

**Step 40.** Send a test message without disturbing anybody. Use an address that no real program listens to. For this you need two windows. In a second terminal, open a listener:

```bash
docker run -it --rm --network data-lab -e NATS_URL=nats://lab-nats:4222 natsio/nats-box:0.16.0 nats sub 'practice.>'
```

In the first window:

```bash
nats pub practice.hello 'is anybody there?'
```

**What you should see**: the text appears in the second window. Stop the listener with `Ctrl+C`. This message was *not* stored, because its subject does not begin with `orders.`.

### 6.8 Clean up (later)

**Keep everything for now.** The exercises in Sections 10 and 12 use both containers. After them, leave the box with `exit`, and remove the rest. This deletes the practice data.

```bash
docker rm -f lab-db lab-nats
```

```bash
docker network rm data-lab
```

```bash
rm -r ~/data-lab
```

---

### 6.9 Read along: the database of a company

> **You may skip Sections 6.9 and 6.10 on the first read.** Continue with Section 7.

At Paloma, PostgreSQL runs in Kubernetes. An operator called CloudNativePG looks after it (Lesson 0015). The commands after `--` are the ones that you know. Only the way in is different:

| On your laptop | In the cluster |
| :--- | :--- |
| `docker exec lab-db psql …` | `k exec store-pg-2 -n mart-app -c postgres -- psql …` |
| `docker exec -it lab-db psql …` | `k exec -it store-pg-2 -n mart-app -c postgres -- psql …` |
| `docker exec -i lab-db pg_restore … < file` | `k exec -i store-pg-1 -n mart-app -c postgres -- pg_restore … < file` |

**1. Always first: who is the primary at the moment?** The names do not tell you. After a failure, number 2 may be the primary.

```bash
k get cluster -n mart-app
k get po -n mart-app -l cnpg.io/cluster=store-pg -L cnpg.io/instanceRole
```

```text
NAME         READY   STATUS    RESTARTS   AGE   INSTANCEROLE
store-pg-1   1/1     Running   0          9d    primary
store-pg-2   1/1     Running   0          9d    replica
```

**2. Look around on the replica.**

```bash
k exec -it store-pg-2 -n mart-app -c postgres -- psql -U postgres -d mart_banking
```

Useful questions there:

```sql
select count(*) from ledger_transactions;
select id, purchase_order_id, step, created_at from order_steps order by id desc limit 5;
select pg_size_pretty(pg_total_relation_size('ledger_entries'));
```

The last one shows the size of a table together with its indexes, in a form for people.

**3. Is the disk full?**

```bash
k exec store-pg-1 -n mart-app -c postgres -- df -h /var/lib/postgresql/data
```

**4. Copy one table to the laptop, and into the lab.** Notice: no `-t` before the `--`.

Ask first whether customer data may be in the lab at all. Often it must be made anonymous, or you use invented data.

The third command shows which Pod is the primary *in the lab*. If it is not `store-pg-1`, use the other name in the command after it.

```bash
k exec store-pg-1 -n mart-app -c postgres -- pg_dump -U postgres -Fc -t public.ledger_transactions mart_banking > ledger.dump
ls -lh ledger.dump
k --kubeconfig ~/.kube/config3 get po -n mart-app -l cnpg.io/cluster=store-pg -L cnpg.io/instanceRole
k --kubeconfig ~/.kube/config3 exec -i store-pg-1 -n mart-app -c postgres -- pg_restore -U postgres -d mart_banking --no-owner < ledger.dump
rm ledger.dump
```

* `--no-owner`: the users of production do not exist in the lab. So leave out who owns the table.
* The last line is important. The file contains data of real customers. It must not stay on a laptop.

**5. Run a file with SQL.** This changes data, so it goes to the primary. Read the file before. `-i` sends it in.

```bash
k exec -i store-pg-1 -n mart-app -c postgres -- psql -U postgres -d postgres < init-db.sql
```

For users and databases there is a better way. Write them into the manifest of the database cluster in Git. Otherwise the operator may undo your change.

### 6.10 Read along: the mailroom of a company

At Paloma, the box with the tool is already in the cluster. It knows the address of the server.

```bash
k exec -it deploy/nats-box -n nats-system -- sh
```

Then, inside:

```bash
nats stream ls
nats consumer report events
nats consumer info events banking-purchase-unconfirmed-salse
nats stream get events --last-for events.salse.customer.upserted
nats server ls
```

* There is one large stream with the name `events`. It has more than 20 readers.
* `--last-for` shows the newest message with this subject. That is a quick way to show a developer what a message really looks like.
* (`salse` is a typing mistake for `sales`. Somebody made it years ago. Now many programs use this name, and nobody can change it easily. Choose names carefully!)

**Commands that change something:**

```bash
nats consumer edit events <consumer> --max-deliver=10 --dry-run
nats consumer pause events <consumer> 2h
nats consumer resume events <consumer>
```

`2h` means "for two hours". After that, the reader goes on by itself. `resume` ends the break earlier.

> **Two dangerous commands.** `nats consumer rm` deletes a reader *with its bookmark*. If the program creates it again with "deliver all", it reads the whole shelf from the beginning. Thousands of old payments could be processed a second time. `nats stream purge` deletes messages for ever. Never use one of them without the developers of the reader.

And never send a test message to a real subject in production. The stream `events` stores everything that begins with `events.`, and real programs act on it.

---

## 7. Output, Line by Line

### 7.1 The shelf: `nats stream info`

This comes from a large system. Your practice stream shows the same lines with smaller numbers.

```text
                Subjects: events, events.>
                Replicas: 3
               Retention: Limits
          Discard Policy: Old
        Maximum Messages: unlimited
           Maximum Bytes: unlimited
             Maximum Age: unlimited
                Messages: 487,711
                   Bytes: 312 MiB
          First Sequence: 758,953 @ 2026-08-31 12:49:20
           Last Sequence: 2,043,142 @ 2026-09-13 05:59:37
        Active Consumers: 24
```

* `Subjects`: which addresses this shelf collects.
* `Replicas: 3`: three servers have a copy. If one fails, nothing is lost.
* `Retention: Limits`: signed messages stay. Only the limits below delete something.
* The three lines with `Maximum`: all of them say `unlimited`. So nothing is ever deleted. **This shelf grows until the disk is full.** That is a finding for the team!
* `Messages` and `Bytes`: how much is there now.
* `First` and `Last Sequence`: the oldest and the newest number, with the time. If the newest is from yesterday, the sender has a problem.
* `Active Consumers`: how many readers there are.

### 7.2 The bookmark: `nats consumer info`

```text
              Ack Policy: Explicit
                Ack Wait: 30.00s
         Max Ack Pending: 1,000
  Last Delivered Message: Consumer sequence: 3,823,504 Stream sequence: 1,405,891 Last delivery: 3d21h16m19s ago
        Outstanding Acks: 7 out of maximum 1,000
    Redelivered Messages: 7
    Unprocessed Messages: 290,461
```

* `Ack Wait`: after 30 seconds without a signature, the message comes again.
* `Last delivery: 3d21h`: for almost four days, nothing was delivered. This reader is asleep, or somebody has paused it.
* `Consumer sequence` counts *deliveries*. `Stream sequence` is the number of the message on the shelf. Here, there were 3.8 million deliveries, but the message has the number 1.4 million. So many messages were delivered more than once. Somebody had a poison message.
* `Outstanding Acks: 7`: seven messages are delivered and not signed.
* `Unprocessed Messages: 290,461`: so many are waiting.

### 🔎 Going deeper (optional, skip on first read): reference for four topics

These blocks are a dictionary, not a text. Look something up when you need it.

```text
FIELD: Cluster.spec.instances & .spec.postgresql.parameters (CloudNativePG CRD)
TYPE: Integer (`instances`) / Map of Strings (`parameters`)
MEANING: `instances` sets the total Postgres Pods (1 primary + N-1 streaming replicas); `parameters` tunes `postgresql.conf` settings like `max_standby_streaming_delay`.
EXPECTED VALUES: `instances: 2` or `3` for HA; `max_standby_streaming_delay: "30s"` (default).
EXAMPLE:
  spec:
    instances: 2
    postgresql:
      parameters:
        max_standby_streaming_delay: "120s"
WHY IT EXISTS: Controls Postgres high availability and prevents manual `ALTER SYSTEM` drift by reconciling configuration declaratively via the CNPG operator.
OPERATIONAL USE: Inspect `k get cluster -n mart-app -o yaml` before failover or when replica read queries cancel with `conflict with recovery`.
OUTPUT INTERPRETATION: `instances: 2` shows 1 `primary` and 1 `replica` via `-L cnpg.io/instanceRole`.
TROUBLESHOOTING: Raising `max_standby_streaming_delay` lets long replica queries finish, at the trade-off of temporary replication lag on that replica.
RELATED FIELDS: .status.currentPrimary, .status.instancesStatus
```

```text
FIELD: JetStream Stream Retention & Limits (retention, max_age, max_bytes)
TYPE: Enum (`Limits`, `Interest`, `WorkQueue`) / Duration (`30d`) / Integer Bytes
MEANING: Controls when NATS deletes stored messages from a stream.
EXPECTED VALUES: `retention: Limits` (default—keeps messages until `max_age`/`max_bytes`/`max_msgs` hit), `Interest`, or `WorkQueue`.
EXAMPLE: nats stream edit events --max-age=30d --dry-run
WHY IT EXISTS: Allows replay/audit of historical events (`Limits`) without letting JetStream disk fill to 100% forever.
OPERATIONAL USE: Checked in `nats stream info events` whenever disk usage climbs despite `0` unprocessed consumer messages.
OUTPUT INTERPRETATION: `Retention: Limits` + `Maximum Age: unlimited` explains steady, endless storage growth even when all consumers are caught up.
TROUBLESHOOTING: Never lower `max_age` aggressively without checking consumer lag—messages older than `max_age` are purged even if a paused consumer has not read them yet!
RELATED FIELDS: discard (Old / New), replicas, duplicate_window
```

```text
FIELD: JetStream Consumer ack_wait & max_ack_pending
TYPE: Duration (`30s`) / Integer (`1000`)
MEANING: `ack_wait` is how long NATS waits for an app to acknowledge a delivered message before retrying; `max_ack_pending` caps unacked in-flight messages per consumer.
EXPECTED VALUES: `ack_wait: 30s` (typical), `max_ack_pending: 1000` (default).
EXAMPLE: nats consumer info events banking-purchase-unconfirmed-salse
WHY IT EXISTS: `ack_wait` recovers from crashed handlers; `max_ack_pending` applies backpressure so slow consumers do not drown in millions of unacked messages.
OPERATIONAL USE: Checked immediately whenever `Unprocessed Messages` grows rapidly.
OUTPUT INTERPRETATION: If `Outstanding Acks` equals `Max Ack Pending` (e.g. `1,000 out of maximum 1,000`), NATS has **stopped delivering** new messages until the app acks or times out.
TROUBLESHOOTING: Setting `ack_wait` shorter than slow DB processing triggers duplicate deliveries; setting `max_deliver` to a positive number (such as `10`) stops the endless retries of a poison message.
RELATED FIELDS: max_deliver, backoff, ack_policy
```

```text
FIELD: JetStream Consumer deliver_policy & max_deliver
TYPE: Enum (`All`, `Last`, `New`, `ByStartSequence`) / Integer
MEANING: `deliver_policy` decides where a newly created consumer starts reading; `max_deliver` limits how many retry attempts a failing message receives before stopping.
EXPECTED VALUES: `Deliver Policy: All` or `New`; `max_deliver: -1` (unlimited retries!) or positive integer (`10`).
EXAMPLE: nats consumer edit events banking_user_sync_events_salse_customer_all --max-deliver=10 --dry-run
WHY IT EXISTS: Protects consumers from spinning infinitely on a single malformed "poison" message (`max_deliver`), while controlling historical replay on consumer creation (`deliver_policy`).
OPERATIONAL USE: Check `Deliver Policy` *before* deleting a consumer (`consumer rm`), and inspect `Redelivered Messages` when CPU spikes on a consumer Pod.
OUTPUT INTERPRETATION: `max_deliver: -1` with a poison message creates endless log spam and high DB load; `Deliver Policy: All` warns you that deleting the consumer will replay the entire stream!
TROUBLESHOOTING: If `Redelivered Messages` rises for the same sequence number, read the consumer Pod logs for that poison message payload (`nats stream get events <seq>`).
RELATED FIELDS: filter_subject, ack_wait, paused
```

---

## 8. What Can You Change?

"Blast radius" means: how much breaks if this value is wrong?

| Setting | Where | What it does | Blast radius |
| :--- | :--- | :--- | :--- |
| `max_age`, `max_bytes` | Stream | When old messages are deleted | **High.** Too short: a sleeping reader loses messages. Unlimited: the disk fills. |
| `max_deliver` | Consumer | How often a message is tried | **Medium.** Unlimited: poison messages never stop. Too small: a short failure is enough to give up. |
| `ack_wait` | Consumer | How long NATS waits for the signature | **Medium.** Shorter than the work takes: every message is processed twice. |
| `max_ack_pending` | Consumer | How many may be open at the same time | **Medium.** Too small: slow. Too large: a slow program drowns. |
| Number of instances | Manifest of the database cluster | How many replicas there are | **High if 1.** No replica, no quick replacement. |
| `max_standby_streaming_delay` | PostgreSQL, on the replica | How long a question may stop the replica from following | **Low.** Longer: the replica may be further behind. |

---

## 9. Troubleshooting

### Story 1: "The customer has paid, but the payment is missing"

**What you see.** The shop says "paid". The payment program does not know the order.

**What is happening.** The way has four stations: sender, stream, reader, database. One of them has a problem.

**How to find it.**

1. Is a reader behind? In the box:
   ```bash
   nats consumer report events
   ```
   One line has a growing number in the column for redelivered messages.
2. Look at this reader.
   ```bash
   nats consumer info events banking-purchase-unconfirmed-salse
   ```
   `Outstanding Acks` is not zero, and `Redelivered Messages` grows. So the message *was delivered*, but the program never signs.
3. Read the log of the reader.
   ```bash
   k logs deploy/mart-banking-consumer-purchase-unconfirmed -n mart-app --tail 200 | grep -i error
   ```
   Now you see the reason, for example `invalid uuid`.

**The fix.** The developers repair the program or the data. After that, NATS delivers the message again, and the payment appears. You do not have to write anything into the database by hand.

**How to avoid it.** Set `max_deliver`, and an alert for redelivered messages. And a program should not ask for the same message again if the data itself is wrong. It should put it aside for a person.

### Story 2: "My question was cancelled"

**What you see.** You run a long question on the replica. After some time: `canceling statement due to conflict with recovery`.

**What is happening.** The replica must follow the primary. The primary has cleaned up old rows. Your question still needs these rows. The replica waits a little, by default 30 seconds. Then it decides: following is more important than your question.

**How to find it.** The message itself is the proof. On the replica, `show max_standby_streaming_delay;` tells you how long it waits.

**The fix.** Ask in smaller parts, for example day by day. For a large dump, read from the primary at a quiet time.

**How to avoid it.** For regular large reports, talk to the database team. They can give the replica more patience. Then it is sometimes a little behind.

### Story 3: "Everything is signed, but the disk gets full"

**What you see.** No reader is behind. But the disk of NATS grows every week.

**What is happening.** Signed messages stay on the shelf, and there is no limit.

**How to find it.**

```bash
nats stream info events | grep -E 'Retention|Maximum'
```

**What you see**: `Limits`, and `unlimited` three times.

**The fix.** Ask all teams: how far back does anybody need to read? If the answer is 30 days, test the limit with `--dry-run`, as in Step 39. Then apply it.

**How to avoid it.** Give every stream a limit on the day when you create it.

### If you see this, look there

| What you see | What it means, and what to do |
| :--- | :--- |
| `cannot execute … in a read-only transaction` | You are on a replica. Find the primary. |
| `permission denied for table …` | This time it really is a missing permission. |
| `database "x" does not exist` | A typing mistake? `\l` shows all names. |
| `psql` does nothing after Enter | The semicolon is missing. Type `;` and Enter. |
| `server version mismatch` | Your `pg_dump` is older than the server. Use the one inside the container. |
| `pg_restore` cannot read the file | It was made with `-t` or `-it`. Make it again without. |
| `Outstanding Acks` is equal to the maximum | The reader is full. NATS waits. Look at the log of the reader. |
| `Redelivered` grows | A poison message, or `ack_wait` is too short |
| `stream not found` | `nats stream ls` shows the real names |

---

## 9a. AI → Human Translator

AI assistants often write one long line. **Do not type the AI commands.** Read them, and compare them with the human version.

Signs that you may meet: `;` means "and then run the next command". `2>&1` sends error messages the same way as normal output. `| tail -10` keeps only the last ten lines. `-At` tells `psql` to print bare values without a table frame.

### 9a.1 `psql -At` With String Concatenation
**AI command (for reading, not typing):**
```bash
KUBECONFIG=~/.kube/config2 timeout 25 kubectl exec -n mart-app store-pg-2 -c postgres -- psql -U postgres -At -c "select name||' = '||setting from pg_settings where name in ('max_standby_streaming_delay','max_standby_archive_delay','hot_standby_feedback')" 2>&1 | tail -10
```
**Human version (`show` inside `psql` is built for humans):**
1. Connect to replica:
   ```bash
   k exec -it store-pg-2 -n mart-app -c postgres -- psql -U postgres
   ```
2. Run native `show` commands:
   ```sql
   show max_standby_streaming_delay;
   show hot_standby_feedback;
   ```

### 9a.2 Python One-Liner Parsing `nats stream info -j`
**AI command (for reading, not typing):**
```bash
kubectl -n nats-system exec $POD -- nats stream info events -j 2>/dev/null | python3 -c "import sys,json;d=json.load(sys.stdin)['state'];print('first',d['first_seq'],'last',d['last_seq'],d['last_ts'])"
```
**Human version:**
```bash
k exec deploy/nats-box -n nats-system -- nats stream info events | grep Sequence
```

### 9a.3 Chained Delete + Verify Inside `sh -c`
**AI command (for reading, not typing):**
```bash
kubectl -n nats-system exec deploy/nats-box -- sh -c 'nats consumer rm events notification_dynamic_consumer -f 2>&1; echo ===; nats consumer ls events -n 2>&1 | grep -c . ; nats consumer info events notification_dynamic_consumer 2>&1 | head -2; nats stream info events 2>&1 | grep -E "Messages:|Active Consumers"'
```
**Human version (inside `nats-box`, inspect first and confirm deletion yourself without `-f`):**
```bash
nats consumer info events notification_dynamic_consumer
nats consumer rm events notification_dynamic_consumer
nats consumer ls events
nats stream info events
```

### 9a.4 `for` Loop + `stat` + `awk` Over Dump Files
**AI command (for reading, not typing):**
```bash
for f in pgsync-*/*.dump; do s=$(stat -c %s $f); echo "$f $s $((s%4096))"; done | awk "\$2>1000000"
```
**Human version (`-S` sorts biggest first, `-h` makes sizes readable):**
```bash
ls -lhS pgsync-*/*.dump
```

### 9a.5 Sorted Database Sizes via SQL Query
**AI command (for reading, not typing):**
```bash
kubectl --context=store-sara exec -n mart-app store-pg-1 -c postgres -- psql -U postgres -At -c "select datname, pg_size_pretty(pg_database_size(datname)) from pg_database order by pg_database_size(datname) desc;" 2>&1 | head -20
```
**Human version (`\l+` already shows a `Size` column!):**
```bash
k exec store-pg-1 -n mart-app -c postgres -- psql -U postgres -c '\l+'
```

---

## 10. Callouts

### ⚠️ Exam Alert

* A dump with `-Fc` is restored with `pg_restore`, not with `psql`.
* `UPDATE` or `DELETE` without `WHERE` changes **every** row.
* Retention `Limits` keeps signed messages. `WorkQueue` deletes them after the signature. `Interest` deletes them when all readers have signed.
* `ack_wait` is about time. `max_deliver` is about the number of tries.

### 🧠 Retrieval Practice

Answer without looking.

1. What do `BEGIN`, `COMMIT` and `ROLLBACK` do?
2. What is the difference between `Unprocessed Messages` and `Outstanding Acks`?
3. Why must there be no `-t` for `docker exec` or `kubectl exec` when you write a dump?

### ⚡ Common Mistake

* Believing that `store-pg-1` is always the primary. Check it every time.
* Running `UPDATE` without `BEGIN`, because "it is only one row".
* Keeping a dump of real customers in the download folder.
* Sending a test message to a real subject in production.

### 📋 Key Concept

**First follow the message, then look for the row.** NATS tells you whether the work was delivered. The database tells you whether it was done.

### 💡 Pro Tip

Before every `UPDATE` or `DELETE`, write the same sentence as a `SELECT` with the same `WHERE`. Look at the rows. Only then change the first word.

### 🔬 Hands-On Exercise

Use both containers. If they are gone, repeat Steps 1 to 5 and 23 to 27, and Step 30.

1. In the database: delete all unpaid orders, but look first, use the safety belt, and take it back at the end.
2. Make a dump of the whole database `shop` in the custom form, and prove that it is not broken.
3. In the mailroom: send an order number 4 with the amount 60.
4. How many messages are waiting for `billing` now? Fetch messages until number 4 is signed.
5. Create a second reader `report`. Begin at the beginning. How many messages are waiting for it, and why?

**Answers**:

1. `BEGIN;`, then `SELECT * FROM orders WHERE paid = false;`, then `DELETE FROM orders WHERE paid = false;`. Look at the table, and then `ROLLBACK;`.
2. `docker exec lab-db pg_dump -U postgres -d shop -Fc > all.dump`, and then `docker exec -i lab-db pg_restore --list < all.dump`.
3. `nats pub orders.new '{"id":4,"amount":60}'`
4. `nats consumer info ORDERS billing` shows the number. Then run `nats consumer next ORDERS billing`, until number 4 comes. Message 3 may come in between, because nobody has signed it yet.
5. Use the command from Step 30 with the name `report`. All four messages are waiting for it. A new reader has its own bookmark, and signed messages stay on the shelf.

---

## 11. Cheat Sheet

| Goal | Human-Way Command |
| :--- | :--- |
| Find CNPG primary vs replica | `k get po -n mart-app -l cnpg.io/cluster=store-pg -L cnpg.io/instanceRole` |
| Interactive `psql` on replica | `k exec -it store-pg-2 -n mart-app -c postgres -- psql -U postgres -d DB` |
| One-shot query on replica | `k exec store-pg-2 -n mart-app -c postgres -- psql -U postgres -d DB -c 'select ...'` |
| Database / table sizes | `... -c '\l+'` / `... -d DB -c '\dt+'` |
| Run `.sql` file on primary (no `-t`!) | `k exec -i store-pg-1 -n mart-app -c postgres -- psql -U postgres -d DB < f.sql` |
| Binary table dump (NO `-t`!) | `k exec store-pg-1 -n mart-app -c postgres -- pg_dump -U postgres -Fc -t T DB > t.dump` |
| Schema-only dump | `k exec store-pg-1 -n mart-app -c postgres -- pg_dump -U postgres -s DB > schema.sql` |
| Restore `-Fc` dump into lab (to the primary *there*) | `k --kubeconfig ~/.kube/config3 exec -i store-pg-1 -n mart-app -c postgres -- pg_restore -U postgres -d DB --no-owner < t.dump` |
| Check Postgres disk space | `k exec store-pg-1 -n mart-app -c postgres -- df -h /var/lib/postgresql/data` |
| Enter `nats-box` | `k exec -it deploy/nats-box -n nats-system -- sh` |
| List / inspect streams | `nats stream ls` / `nats stream info events` |
| Consumer lag overview | `nats consumer report events` |
| Detailed consumer state | `nats consumer info events NAME` |
| Latest message on a subject | `nats stream get events --last-for SUBJECT` |
| Safe pub/sub test | `nats sub 'events.test.>'` / `nats pub events.test.x '{}'` |
| Cap stream retention (dry run) | `nats stream edit events --max-age=30d --dry-run` |
| Look before you change | `BEGIN;` … look … `COMMIT;` or `ROLLBACK;` |
| Test a dump without restoring it | `pg_restore --list < f.dump` (with `exec -i`) |

---

## 12. Exercises

### A. Knowledge check

1. All readers have signed everything, but the stream still grows. Why?
2. Why does `k exec -it … pg_dump -Fc … > file.dump` make a broken file, while the same command without `-it` works?
3. Why do you look for the primary each time, instead of remembering its name?

### B. Predict before you run

1. In `psql`, you type `select count(*) from orders` and press Enter. Nothing happens. Why? What do you do?
2. You type `BEGIN;`, then `DELETE FROM orders;`, and then you close the terminal by accident. Are the orders gone?

### C. Read this output

```text
              Ack Wait: 30.00s
       Max Ack Pending: 1,000
      Outstanding Acks: 1,000 out of maximum 1,000
  Redelivered Messages: 120
  Unprocessed Messages: 48,210
```

1. Does NATS deliver new messages to this reader at the moment? Why, or why not?
2. Where do you look next?

### D. Troubleshooting

You are in `psql` on `store-pg-2`. `DELETE FROM test_rows WHERE id = 5;` answers `ERROR: cannot execute DELETE in a read-only transaction`.

* Hint 1: is this about your rights, or about the server?
* Hint 2: which command shows the role of each database Pod?

### E. Challenge

Write the commands to copy the table `public.ledger_transactions` from production to the lab: find the primary, make the dump, check it, find the primary in the lab, restore it, delete the file.

### F. Can you do this now?

* [ ] I can ask a table a question with `SELECT` and `WHERE`.
* [ ] I use `BEGIN` before every change.
* [ ] I can make a dump and prove that it works.
* [ ] I can explain stream, consumer and ack to a friend.
* [ ] I can see which reader is behind.
* [ ] I know which NATS commands are dangerous.

### Quiz

**Question 1.** You need a compressed copy of one table on your laptop. Which command gives you a good file?
* A) `k exec -it store-pg-1 -n mart-app -c postgres -- pg_dump -U postgres -Fc -t public.orders shop > o.dump`
* B) `k exec store-pg-1 -n mart-app -c postgres -- pg_dump -U postgres -Fc -t public.orders shop > o.dump`
* C) `k exec store-pg-1 -n mart-app -c postgres -- psql -U postgres -d shop -c 'SELECT * FROM orders' > o.dump`
* D) `k cp mart-app/store-pg-1:/var/lib/postgresql/data ./data -c postgres`

**Question 2.** `Outstanding Acks` says `1,000 out of maximum 1,000`, and `Unprocessed Messages` grows. What is happening?
* A) The stream is full and throws messages away.
* B) The reader has too many unsigned messages, so NATS does not give it new ones.
* C) NATS is down.
* D) This is normal.

**Question 3.** You ran `UPDATE orders SET paid = true WHERE id = 7;` and read `UPDATE 0`. What does it mean?
* A) The command failed because of missing rights.
* B) There is no row with the id 7, so nothing was changed.
* C) The row was changed, and there were 0 errors.
* D) The table is locked.

---

### Answer Key

**A1.** A signature moves only the bookmark of the reader. With the retention `Limits`, messages are deleted only when they are too old or too many. If all limits are `unlimited`, nothing is ever deleted.

**A2.** `-t` puts a terminal between the program and your file. The terminal changes line ends, and so it adds bytes. In a text, nobody would notice. In a binary file, everything after the first change is in the wrong place.

**A3.** The roles can change after a failure or during maintenance. If you use yesterday's name, your change is refused, or your large question disturbs the customers.

**B1.** The semicolon is missing. `psql` waits for the rest of the sentence. The prompt shows it with `-#`. Type `;` and press Enter.

**B2.** No. You never wrote `COMMIT`. When the connection ends, PostgreSQL takes the open transaction back.

**C1.** No. The number of unsigned messages has reached the maximum. NATS waits until the reader signs some of them, or until the ack wait is over. Then it tries the old ones again.

**C2.** Look at the reader: `k logs deploy/<consumer> -n mart-app --tail 200 | grep -i error`. It gets messages, but it does not finish them.

**D.** It is about the server. `store-pg-2` is a replica at the moment, and a replica only reads. For missing rights, you would read `permission denied`. `k get po -n mart-app -l cnpg.io/cluster=store-pg -L cnpg.io/instanceRole` shows the roles. And before you go to the primary, ask yourself whether this should be done by hand at all.

**E.**
1. `k get po -n mart-app -l cnpg.io/cluster=store-pg -L cnpg.io/instanceRole`
2. `k exec store-pg-1 -n mart-app -c postgres -- pg_dump -U postgres -Fc -t public.ledger_transactions mart_banking > ledger.dump`
3. `ls -lh ledger.dump`, and better also `pg_restore --list`
4. `k --kubeconfig ~/.kube/config3 get po -n mart-app -l cnpg.io/cluster=store-pg -L cnpg.io/instanceRole` shows the primary in the lab. If it is not `store-pg-1`, change the name in the next step.
5. `k --kubeconfig ~/.kube/config3 exec -i store-pg-1 -n mart-app -c postgres -- pg_restore -U postgres -d mart_banking --no-owner < ledger.dump`
6. `rm ledger.dump`

Before step 1, ask whether customer data may be in the lab at all. In step 5, check the name of the access file twice. It must be the lab. If the table already exists there, `pg_restore` reports it. Decide with the team whether the old one may be deleted first.

**Quiz 1: B.** No terminal, the custom form, and only one table.
* *Why not A?* `-it` damages the file.
* *Why not C?* This is only a picture of the table as text. You cannot restore it with `pg_restore`.
* *Why not D?* This copies the files of a running database. They change during the copy, so the result does not fit together.

**Quiz 2: B.** NATS protects the reader from even more work.
* *Why not A?* New messages still arrive. That is why the number of waiting ones grows.
* *Why not C?* NATS has just answered your question.
* *Why not D?* For a healthy reader, the number of unsigned messages is small.

**Quiz 3: B.** The number counts the changed rows. The sentence was correct, but no row fits.
* *Why not A?* Then you would read `permission denied`.
* *Why not C?* The number does not count errors.
* *Why not D?* If the row is locked, `psql` waits. It does not answer at once.

---

## Where to go next

**Lesson 0024** brings the last lessons together. You write all the files for one service: from an empty folder to a program that runs in the cluster.

Later, Lessons 0028 to 0031 explain what happens *inside* databases and message systems.

## Further reading

* PostgreSQL documentation, Part I "Tutorial" (postgresql.org/docs). It is short and friendly.
* NATS documentation, the chapter "JetStream" (docs.nats.io).
* Martin Kleppmann: *Designing Data-Intensive Applications*, chapter 11 "Stream Processing", for the ideas behind streams and readers. It is a demanding book. Read Lesson 0031 first.
