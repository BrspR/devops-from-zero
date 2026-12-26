# Lesson 0018: Data CLIs — psql / pg_dump on CNPG & NATS JetStream

> Part of the **human-way command series** (0011–0019). Real outputs here are captured directly from production (`config2`). Everything in §6.1–6.3 and §6.6–6.7 is **read-only**. Every command follows the human rule: **at most one pipe (`|`)**, **zero `&&` or `;` chains**, and **zero loops**.

---

## 1. What Is It?

Two stateful data systems sit behind almost every Paloma (`mart-*`) microservice:

| System | Plain-English Role | CLI & Where You Run It |
| :--- | :--- | :--- |
| **PostgreSQL** via **CNPG** (CloudNativePG cluster `store-pg`) | Stores permanent state: ledgers, purchases, balances, users. | `psql`, `pg_dump`, `pg_restore` — **inside** a `store-pg-*` Pod (`-c postgres`) |
| **NATS JetStream** (`nats-0..2`) | Carries asynchronous events between microservices (`events.salse.purchase.updated`). | `nats` — **inside** the `nats-box` Pod (`-n nats-system`) |

* **Category**: Relational database administration & distributed event-streaming diagnostics.
* **Problem It Solves**: When developers report *"A customer paid, yet `mart-banking` never recorded the ledger entry"*, these two CLIs let you prove whether the event reached NATS, whether the consumer acknowledged (`ack`) it, and whether the row landed in Postgres.
* **Everyday Analogy**: Postgres is the bank's permanent ledger book; NATS is the company's internal certified mail room. If a ledger entry is missing, you check the mail room first ("Was the letter delivered and signed for?") and the ledger book second ("Did the clerk write the line?").

### ASCII End-to-End Event Flow

```text
  mart-sales ──publish──► NATS stream "events" ──consumer──► mart-banking-consumer-* ──writes──► store-pg (mart_banking)
                           (replicated x3 on nats-0..2)       (explicit ack = "done")          (primary -> replica)
```

### Mermaid CNPG & JetStream Architecture View

```mermaid
flowchart LR
    APP["mart-sales Pod"] -->|"1. Publish event"| NATS["NATS JetStream Stream: events (Replicas: 3)"]
    NATS -->|"2. Deliver message"| CON["mart-banking-consumer-* Pod"]
    CON -->|"3. Write SQL row"| RW["Service: store-pg-rw"]
    RW --> P1["store-pg-1 (Primary)"]
    P1 -->|"4. Streaming replication"| P2["store-pg-2 (Replica)"]
    OPS["Ops Read-Only psql / pg_dump"] -.->|"Read from Replica!"| P2
    CON -.->|"5. Ack after DB write"| NATS
```

**Plain-text explanation of the diagram**: `mart-sales` publishes events into the 3-replica NATS JetStream stream `events`. Consumer Pods pull messages from their durable consumer, write rows into `store-pg-rw` (which always points to the current CNPG **primary**), and then send an explicit `ack` back to NATS. Meanwhile, Postgres streams WAL (Write-Ahead Log) changes to the **replica** (`store-pg-2`), which you should use for read-only `psql` queries to protect production writes.

---

## 2. Why Do We Use It?

### Key Benefits
1. **Follows the data trail end-to-end**: Proves in minutes whether data was lost at the publisher, stuck in NATS redelivery, or rejected by Postgres.
2. **Clean prod → lab snapshots**: `pg_dump -Fc` inside the Pod streams compressed backups straight to your laptop without needing local Postgres version matches.
3. **Storage & growth control**: Explains why a Postgres PVC (`\l+`, `\dt+`) or NATS JetStream disk (`nats stream info`) is filling up.

### When Should You Avoid It?
* **`WARNING:` Avoid manual `INSERT`/`UPDATE`/`DELETE` in production Postgres via `psql`!** Every manual SQL write bypasses application validation and business logic. Always inspect on a **replica** (`store-pg-2`) first.
* **`WARNING:` Never delete NATS consumers or purge subjects without checking who consumes them!** Deleting a durable consumer erases its sequence cursor; if recreated with `DeliverPolicy: All`, the consumer replays the entire stream!

---

## 3. How Does It Work? (The Mental Model)

### 3.1 CNPG (CloudNativePG): Primary vs. Replica
```text
store-pg-1  (primary)  ◄── writes & reads ── Service: store-pg-rw       (apps connect here)
store-pg-2  (replica)  ◄── reads ONLY     ── Service: store-pg-ro / -r  (streaming replication)
```
* **Primary pod name is NOT permanent**: After a failover or switchover, `store-pg-2` can become primary! Always run `k get po -n mart-app -l cnpg.io/cluster=store-pg -L cnpg.io/instanceRole` before assuming which Pod is primary.
* **Always pass `-c postgres`**: CNPG Pods contain sidecars; Postgres binaries (`psql`, `pg_dump`) live in container `postgres`.
* **Local Unix socket auth**: Running `psql -U postgres` inside the Pod connects over the local socket as superuser—no password needed.

### 3.2 NATS JetStream: Streams, Consumers & Why `Limits` Streams Keep Growing
```text
Stream "events"  subjects: events, events.>   replicas: 3   retention: Limits
  │  Stores messages sequentially: seq 758,953 … 2,043,142
  │
  ├─ Consumer "banking-purchase-unconfirmed-salse"  filter: events.salse.purchase.unconfirmed
  │     delivered up to seq X, acked up to seq Y
  │     • Unprocessed (pending)  = stored in stream, NOT yet delivered to this consumer
  │     • Outstanding Acks         = delivered to consumer, NOT acked yet (in-flight!)
  │     • Redelivered              = Ack Wait expired, so NATS sent it again
  └─ 24 total consumers
```
* **Retention `Limits` trap**: Under `Limits`, NATS keeps messages until a configured age/byte/count limit expires—**even after every consumer has acked them**! If `Maximum Age`, `Maximum Bytes`, and `Maximum Messages` are all `unlimited`, the stream grows forever on disk even with `0` unprocessed messages. (Alternative retention modes `WorkQueue` or `Interest` delete messages upon ack, which is an architectural change agreed with developers.)

---

## 4. Decision Tree

```text
What data issue are you checking?
│
├── PostgreSQL (store-pg)
│   ├── Which Pod is primary right now? ──────────► k get po -n mart-app -l cnpg.io/cluster=store-pg -L cnpg.io/instanceRole
│   ├── Explore tables / run read-only SELECT ────► k exec -it store-pg-2 -n mart-app -c postgres -- psql -U postgres -d mart_banking
│   ├── Run one quick query without shell ────────► k exec store-pg-2 -n mart-app -c postgres -- psql -U postgres -d mart_banking -c 'select ...'
│   ├── Execute a local .sql file on primary ─────► k exec -i store-pg-1 -n mart-app -c postgres -- psql -U postgres -d DB < file.sql
│   ├── Dump table/DB cleanly to laptop (NO -t!) ► k exec store-pg-1 -n mart-app -c postgres -- pg_dump -U postgres -Fc -t T DB > f.dump
│   └── Check DB and table sizes on disk ─────────► Inside psql: \l+  and  \dt+
│
└── NATS JetStream (nats-box)
    ├── Overview of streams & consumers ──────────► nats stream ls   /   nats stream info events
    ├── Is any consumer falling behind? ──────────► nats consumer report events
    ├── Inspect one stuck consumer in detail ─────► nats consumer info events <consumer-name>
    ├── See subjects & latest payload JSON ───────► nats stream subjects events   /   nats stream get events --last-for <subject>
    └── Safe pub/sub test (prod safe subject!) ───► Terminal 1: nats sub 'events.test.>'   Terminal 2: nats pub events.test.x '{}'
```

---

## 5. Tradeoff Analysis

### 5.1 `pg_dump` Formats
| Dump Format | Dump Command | Restore Command | Best Use Case |
| :--- | :--- | :--- | :--- |
| Plain SQL | `pg_dump DB > x.sql` | `psql < x.sql` | Small schemas, human-readable diffs |
| Custom (`-Fc`) | `pg_dump -Fc DB > x.dump` | `pg_restore -d DB x.dump` | **Default**: compressed, selective table restore, parallel restore |
| Directory (`-Fd -j 4`) | `pg_dump -Fd -j 4 -f dir DB` | `pg_restore -j 4` | Huge DBs (lands inside Pod first—must `k cp` out) |

### 5.2 Reading from Primary vs. Replica
| Target Pod | Pros | Cons / Watch-out |
| :--- | :--- | :--- |
| **Primary** (`store-pg-1`) | Guaranteed up-to-the-millisecond data; never cancelled by WAL replay | Adds CPU/I/O load to live customer writes; easy to accidentally mutate! |
| **Replica** (`store-pg-2`) | Read-only safety net; zero impact on customer writes | Very long queries can fail with `canceling statement due to conflict with recovery` (`max_standby_streaming_delay`) |

---

## 6. Command Deep Dive

### 6.1 Step 1 Always — Verify Primary vs. Replica

1. Check CNPG Cluster summary:
   ```bash
   k get cluster -n mart-app
   ```
2. Check which Pod is currently `primary` and which is `replica`:
   ```bash
   k get po -n mart-app -l cnpg.io/cluster=store-pg -L cnpg.io/instanceRole
   ```
   **What you should see**:
   ```text
   NAME         READY   STATUS    RESTARTS   AGE   INSTANCEROLE
   store-pg-1   1/1     Running   0          9d    primary
   store-pg-2   1/1     Running   0          9d    replica
   ```

---

### 6.2 `psql` — Interactive Exploration (Replica)

1. Open an interactive `psql` prompt on the **replica**:
   ```bash
   k exec -it store-pg-2 -n mart-app -c postgres -- psql -U postgres -d mart_banking
   ```
2. Essential `psql` backslash meta-commands inside the `mart_banking=#` prompt:

| Meta-Command | What It Shows |
| :--- | :--- |
| `\l` / `\l+` | List all databases (`+` adds disk sizes and tablespaces) |
| `\c mart_sales` | Switch connection to another database |
| `\dt` / `\dt+` | List tables in current schema (`+` adds disk sizes) |
| `\d ledger_transactions` | Show columns, types, indexes, and foreign keys |
| `\du` | List Postgres roles/users |
| `\dn` | List schemas (`public`, etc.) |
| `\x` | Toggle expanded vertical mode (one column per row—great for wide tables!) |
| `\timing` | Print query execution time in milliseconds |
| `\q` | Exit `psql` |

3. Common read-only SQL diagnostics:
   ```sql
   select count(*) from ledger_transactions;
   select id, purchase_order_id, step, created_at from order_steps order by id desc limit 5;
   select datname, pg_size_pretty(pg_database_size(datname)) from pg_database;
   select pg_size_pretty(pg_total_relation_size('ledger_entries'));
   ```

---

### 6.3 `psql` — One-Shot Commands (No TTY Needed)

```bash
k exec store-pg-2 -n mart-app -c postgres -- psql -U postgres -c '\l+'
k exec store-pg-2 -n mart-app -c postgres -- psql -U postgres -d mart_banking -c '\dt+'
k exec store-pg-2 -n mart-app -c postgres -- psql -U postgres -d mart_banking -c 'select count(*) from ledger_transactions'
k exec store-pg-1 -n mart-app -c postgres -- df -h /var/lib/postgresql/data
```
* **Quoting rule**: Use outer `'...'` for shell safety; if your SQL needs single quotes inside (`WHERE mobile = '0912...'`), use double quotes outside: `-c "select * from users where mobile = '0912...'"`.

---

### 6.4 Running `.sql` Files & Changing Roles (`WARNING:` Primary Only!)

```bash
k exec -i store-pg-1 -n mart-app -c postgres -- psql -U postgres -d postgres < ~/mart-snapshot-deploy/init-db.sql
k exec store-pg-1 -n mart-app -c postgres -- psql -U postgres -c 'ALTER DATABASE mart_balance_snapshot OWNER TO alex;'
```
* Pass **`-i` without `-t`** when redirecting a file (`< file.sql`).
* **CNPG declarative note**: If roles or databases are managed inside `store-pg-cluster.yaml`, the CNPG operator can reconcile them back—update the Cluster manifest in Git for permanent changes.

---

### 6.5 `pg_dump` & `pg_restore` (**Never Use `-t` with Binary Streams!**)

1. Dump one table from prod in custom compressed format (`-Fc`) directly to your laptop:
   ```bash
   k exec store-pg-1 -n mart-app -c postgres -- pg_dump -U postgres -Fc -t public.ledger_transactions mart_banking > ledger_transactions.dump
   ```
2. Verify the file size locally:
   ```bash
   ls -lh ledger_transactions.dump
   ```
   **Critical warning**: Do **not** pass `-t` or `-it` to `k exec` here! A TTY converts `\n` into `\r\n` and **corrupts binary `.dump` files**. Notice `-t public.ledger_transactions` comes *after* `--`, so it is `pg_dump`'s table flag, not `kubectl`'s TTY flag!

3. Dump schema-only (useful to compare prod vs lab tables):
   ```bash
   k exec store-pg-1 -n mart-app -c postgres -- pg_dump -U postgres -s mart_banking > banking-schema.sql
   ```
4. Inspect contents of a dump without restoring (`-l`), or restore cleanly into `mart-lab` (`config3`):
   ```bash
   k --kubeconfig ~/.kube/config3 exec -i store-pg-1 -n mart-app -c postgres -- pg_restore -U postgres -d mart_banking --no-owner < ledger_transactions.dump
   ```
   * `--no-owner` skips prod role ownership errors when restoring into dev/lab.

---

### 6.6 NATS JetStream — Overview & Consumer Health

1. Open an interactive shell inside `nats-box` (`nats-box` already carries the NATS server context):
   ```bash
   k exec -it deploy/nats-box -n nats-system -- sh
   ```
2. Run overview commands one at a time inside `nats-box`:
   ```bash
   nats stream ls
   nats stream info events
   nats consumer ls events
   nats consumer report events
   nats account info
   nats server ls
   ```
   * **`nats consumer report events`** prints a single summary table of every consumer (`Unprocessed`, `Ack Pending`, `Redelivered`)—your #1 daily view for spotting stuck consumers.

---

### 6.7 NATS JetStream — Inspecting One Consumer & Reading Messages

Inside `nats-box`:
```bash
nats consumer info events banking-purchase-unconfirmed-salse
nats stream subjects events
nats stream subjects events 'events.salse.*'
nats stream get events --last-for events.salse.customer.upserted
nats stream view events --subject events.salse.purchase.updated
```
* **`nats stream get --last-for <subject>`** prints the newest stored message (headers + full JSON body)—perfect for showing developers the exact payload shape.
* **`nats stream view`** pages interactively through stored messages (`Ctrl+C` to stop).

---

### 6.8 NATS — Safe Pub/Sub Testing (Never Use Real Subjects on Prod!)

1. Terminal 1 (inside `nats-box`), subscribe only to the safe test prefix:
   ```bash
   nats sub 'events.test.>'
   ```
2. Terminal 2, publish a harmless test message:
   ```bash
   k exec -it deploy/nats-box -n nats-system -- nats pub events.test.engineer '{"test": true}'
   ```
**`WARNING:` Because stream `events` captures `events.>`, publishing on a real subject like `events.purchase.pay_status_checked` in production will store and deliver fake data to live microservices!** Only ever publish test events on `events.test.*`.

---

### 6.9 NATS — Modifying Streams & Consumers (`--dry-run` First, `WARNING:` Destructive)

```bash
nats consumer edit events banking_user_sync_events_salse_customer_all --max-deliver=10 --dry-run
nats consumer pause events notification_dynamic_consumer 2039-12-31
nats consumer resume events notification_dynamic_consumer
nats stream edit events --max-age=30d --dry-run
```
**`WARNING:` Destructive NATS commands (`consumer rm` and `stream purge`)**:
```bash
nats consumer rm events notification_dynamic_consumer
nats stream purge events --subject events.salse.pay_status_checked
```
* **`consumer rm`** deletes the consumer's cursor (`Acknowledgment Floor`). If the app recreates it with `DeliverPolicy: All`, it will re-read **every stored message in the stream from the beginning**!
* **`stream purge --subject ...`** permanently deletes stored messages matching that subject. Always agree retention (`--max-age`) or purges with developers first.

---

## 7. Output Line-by-Line & Field-Level Reference Blocks

### 7.1 `nats stream info events` (Real Production Output)
```text
Information for Stream events created 2026-07-24 21:26:08
                Subjects: events, events.>          ← Captures everything under events.*
                Replicas: 3                         ← Replicated across nats-0, nats-1, nats-2
               Retention: Limits                    ← Acked messages are NOT deleted!
          Discard Policy: Old                       ← Drops oldest messages if a limit is hit
        Duplicate Window: 2m0s                      ← Deduplicates matching Nats-Msg-Id within 2 min
Limits:
        Maximum Messages: unlimited
           Maximum Bytes: unlimited
             Maximum Age: unlimited                 ← Nothing expires → disk grows forever!
Cluster Information:
                  Leader: nats-1 (40m24s)
                 Replica: nats-0, current, seen 800ms ago  ← "current" = healthy; "outdated" = lagging
State:
                Messages: 487,711
                   Bytes: 312 MiB
          First Sequence: 758,953 @ 2026-08-31 12:49:20
           Last Sequence: 2,043,142 @ 2026-09-13 05:59:37
        Deleted Messages: 796,479                   ← Holes left by purge/delete
        Active Consumers: 24
      Number of Subjects: 65
```

### 7.2 `nats consumer info events notification_dynamic_consumer` (Real Prod Output)
```text
Configuration:
               Pull Mode: true                      ← App explicitly pulls batches (vs push)
          Filter Subject: events.>                  ← Receives EVERY event in the stream
          Deliver Policy: All                       ← New consumer starts from First Sequence
              Ack Policy: Explicit                  ← App must send Ack for every message
                Ack Wait: 30.00s                    ← If not acked in 30s → redelivered
         Max Ack Pending: 1,000                     ← Max 1,000 in-flight; delivery PAUSES when full!
   Paused Until Deadline: 2039-12-31 20:30:00       ← Intentionally paused by hand
State:
  Last Delivered Message: Consumer sequence: 3,823,504 Stream sequence: 1,405,891 Last delivery: 3d21h16m19s ago
    Acknowledgment Floor: Consumer sequence: 1,327,219 Stream sequence: 1,329,732
        Outstanding Acks: 7 out of maximum 1,000    ← Delivered, NOT acked yet (stuck in-flight)
    Redelivered Messages: 7                         ← Currently retrying those 7 messages
    Unprocessed Messages: 290,461                   ← Waiting in stream, not delivered yet
```
* **Consumer sequence >> Stream sequence** (`3.8M` vs `1.4M`) proves heavy redeliveries occurred over this consumer's lifetime.

### 7.3 `\dt+` in `psql`
```text
                          List of relations
 Schema |        Name         | Type  |  Owner   |  Size   |
--------+---------------------+-------+----------+---------+
 public | ledger_entries      | table | banking  | 1840 MB |
 public | ledger_transactions | table | banking  | 920 MB  |
```

### 7.4 Field-Level Reference Blocks (CNPG & NATS JetStream)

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
TROUBLESHOOTING: Setting `ack_wait` shorter than slow DB processing triggers duplicate deliveries; raising `max_deliver` caps infinite poison-message retries.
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

## 8. What Can You Change? (Customization)

| Knob | Where | Effect & Blast Radius |
| :--- | :--- | :--- |
| Stream `max_age` / `max_bytes` | `nats stream edit` (or IaC) | Caps JetStream disk growth; messages older than `max_age` vanish even for offline consumers. |
| Consumer `max_deliver` + `backoff` | `nats consumer edit` | Stops infinite poison-message retry storms. |
| Consumer `ack_wait` | Consumer config | Too short + slow handler = duplicate processing. |
| Consumer `max_ack_pending` | Consumer config | When full, NATS pauses delivery to that consumer. |
| PG `max_standby_streaming_delay` | CNPG `postgresql.parameters` | Delays replication conflict cancellation on replica reads (trade-off: replica lag). |
| CNPG `instances` | `store-pg-cluster.yaml` | Controls number of Postgres replicas. |
| PG Backups | `pg-backup/` + CNPG config | Nightly backups with 15-day retention. |

---

## 9. Troubleshooting Common Problems

### Scenario 1: "Banking Never Recorded Purchase X"
1. Inside `nats-box`, run `nats consumer report events` → see `Unprocessed > 0` or `Redelivered` climbing on `banking-purchase-unconfirmed-salse`.
2. Run `nats consumer info events banking-purchase-unconfirmed-salse` → confirm `Outstanding Acks` stuck or `Last delivery` stale.
3. Check the consumer Pod logs (`k logs deploy/mart-banking-consumer-purchase-unconfirmed -n mart-app --tail 200 | grep -i error`) to find the SQL/handler error.
4. Confirm in Postgres replica (`psql -d mart_banking -c "select ..."`).
5. Fix the bug or bad data—NATS automatically redelivers once the consumer recovers (or republish if `max_deliver` was exhausted).

### Scenario 2: Long Query on Replica Fails with `canceling statement due to conflict with recovery`
* **Cause**: Streaming replication needed to overwrite/vacuum rows your slow `SELECT` was still reading.
* **Fix**: Run heavy analytics off-peak on the primary, split the query into smaller batches, or raise `max_standby_streaming_delay` in CNPG `Cluster` spec.

### Scenario 3: NATS Stream Disk Grows Steadily Despite Zero Pending Messages
* **Gather**: `nats stream info events` shows `Retention: Limits` + `Maximum Age: unlimited`.
* **Fix**: Agree a retention window (e.g. `30d`) with developers, test with `nats stream edit events --max-age=30d --dry-run`, then apply.

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) |
| :--- | :--- |
| `psql: FATAL: database "x" does not exist` | Run `\l` — check typo (`mart_banking` vs `banking`) |
| `cannot execute INSERT in a read-only transaction` | You connected to a replica — check `-L cnpg.io/instanceRole` for primary |
| `pg_dump: aborting because of server version mismatch` | Run `pg_dump` **inside** the PG Pod (`k exec ...`) instead of your laptop |
| `.dump` file tiny or fails `pg_restore` | You used `-it` (TTY) on `k exec`! Re-run with plain `k exec` (no `-t`) |
| `nats: error: stream not found` | Check context / `nats stream ls` |
| `Unprocessed` growing + `Outstanding Acks = Max Ack Pending` | Consumer Pod stuck/slow — NATS paused delivery until it acks |
| `Redelivered` climbing endlessly on same seq | Poison message → inspect payload (`nats stream get`) & logs; set `max_deliver` |

---

## 9a. AI → Human Translator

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

## 10. Key Callouts & Exam Alerts

### ⚠️ Exam Alert
* `pg_dump` custom format (`-Fc`) **must** be restored with `pg_restore`, never `psql`.
* Inside `kubectl exec`, passing `-t` (TTY) corrupts binary `pg_dump` streams—never use `-it` when redirecting binary output (`> file.dump`).
* NATS JetStream `Limits` retention keeps acked messages until limits expire; `WorkQueue` deletes when acked; `Interest` deletes once all matching consumers ack.

### 🧠 Retrieval Practice
1. Which single `kubectl` command reveals which `store-pg` Pod is currently primary vs replica?
2. In `nats consumer info`, what is the difference between `Unprocessed Messages` and `Outstanding Acks`?
3. Why can the `events` stream keep growing on disk even while `Unprocessed Messages` is `0` for every consumer?

### ⚡ Common Mistake
* Running `k exec -it ... pg_dump ... > file.dump` → silently corrupts the dump with `\r\n` TTY translation.
* Omitting `-c postgres` on `store-pg-*` Pods → fails because you entered the wrong sidecar container.
* Publishing test messages onto real subjects (`events.purchase.*`) in prod instead of `events.test.*`.
* Assuming `store-pg-1` is always primary after a failover.

### 📋 Key Concept
* **Trace the message, then trace the row.** NATS tells you if an event was delivered and acked; Postgres tells you if the state change persisted. Most "missing data" bugs occur when a consumer crashed without acking, or acked despite a silent error.

### 💡 Pro Tip
* `nats consumer report events` is your single-screen consumer health dashboard—run it before and after every change.
* Open **one** interactive `psql` session on the replica (`store-pg-2`) while investigating rather than typing 20 slow one-shot `k exec` commands.

### 🔬 Hands-On Exercise (Production, 100% Read-Only)
1. Confirm which CNPG Pod is primary vs replica:
   ```bash
   k get po -n mart-app -l cnpg.io/cluster=store-pg -L cnpg.io/instanceRole
   ```
2. Check database sizes from the replica:
   ```bash
   k exec store-pg-2 -n mart-app -c postgres -- psql -U postgres -c '\l+'
   ```
3. Check largest tables in `mart_banking`:
   ```bash
   k exec store-pg-2 -n mart-app -c postgres -- psql -U postgres -d mart_banking -c '\dt+'
   ```
4. Inspect `events` stream health:
   ```bash
   k exec deploy/nats-box -n nats-system -- nats stream info events
   ```
5. View the full consumer lag summary:
   ```bash
   k exec deploy/nats-box -n nats-system -- nats consumer report events
   ```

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
| Restore `-Fc` dump into lab | `k --kubeconfig ~/.kube/config3 exec -i store-pg-1 -n mart-app -c postgres -- pg_restore -U postgres -d DB --no-owner < t.dump` |
| Check Postgres disk space | `k exec store-pg-1 -n mart-app -c postgres -- df -h /var/lib/postgresql/data` |
| Enter `nats-box` | `k exec -it deploy/nats-box -n nats-system -- sh` |
| List / inspect streams | `nats stream ls` / `nats stream info events` |
| Consumer lag overview | `nats consumer report events` |
| Detailed consumer state | `nats consumer info events NAME` |
| Latest message on a subject | `nats stream get events --last-for SUBJECT` |
| Safe pub/sub test | `nats sub 'events.test.>'` / `nats pub events.test.x '{}'` |
| Cap stream retention (dry run) | `nats stream edit events --max-age=30d --dry-run` |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check
1. Explain why a NATS JetStream stream with `Retention: Limits` and `Maximum Age: unlimited` keeps growing on disk even when every consumer has `0` unprocessed messages.
2. Why does `k exec -it ... -- pg_dump -Fc ... > file.dump` corrupt the backup file, while `k exec ...` (without `-t`) produces a valid dump?
3. Why should you verify `-L cnpg.io/instanceRole` before running `pg_dump` or DDL scripts on `store-pg-1`?

### B. Command Practice (Predict Before Running!)
Predict the outcome **before** checking the Answer Key:
1. You want to inspect `store-pg-2` table sizes and run `k exec store-pg-2 -n mart-app -- psql -U postgres -c '\dt+'` (omitting `-c postgres`). What happens?
2. Inside `psql`, you type `select count(*) from ledger_transactions` (missing the trailing `;`) and press Enter. Why does nothing execute yet?

### C. Output Reading
Read this real `nats consumer info` excerpt:
```text
        Ack Wait: 30.00s
 Max Ack Pending: 1,000
Outstanding Acks: 1,000 out of maximum 1,000
Redelivered Messages: 120
Unprocessed Messages: 48,210
```
1. Is NATS currently delivering any new messages to this consumer? Why or why not?
2. Where should you look next (`kubectl` command) to understand why messages are not being acked within `30.00s`?

### D. Troubleshooting Scenario
**Symptom**: You run `DELETE FROM test_rows WHERE id = 5;` inside `psql` on `store-pg-2` and get `ERROR: cannot execute DELETE in a read-only transaction`.
* **Hint 1**: Is this an RBAC/GRANT permissions error or a Pod role issue?
* **Hint 2**: Which command reveals which `store-pg-*` Pod is currently primary?

### E. Practical Challenge
Write the 4 separate human-way steps to safely dump `public.ledger_transactions` from `mart_banking` on prod (`config2`) and restore it into `mart-lab` (`config3`) without role ownership errors:
1. Verify which prod Pod is currently primary.
2. Stream a compressed `-Fc` dump cleanly to `./ledger.dump` (no `-t`!).
3. Verify the dump file is non-empty on your laptop.
4. Restore into `mart-lab` primary using `pg_restore --no-owner`.

### F. Competency Checklist
Before moving to Lesson 0019, verify you can:
- [ ] Identify CNPG primary vs replica dynamically using `-L cnpg.io/instanceRole`.
- [ ] Navigate `psql` comfortably using `\l+`, `\c`, `\dt+`, `\d`, `\x`, and `\timing`.
- [ ] Export and restore Postgres dumps cleanly without `-t` TTY corruption.
- [ ] Read `nats stream info` and `nats consumer info` (`Unprocessed`, `Outstanding Acks`, `Redelivered`, `Limits`).
- [ ] Test NATS safely on `events.test.>` without polluting real production subjects.

---

### Multiple-Choice Assessment

#### Question 1
You need a compressed dump of `ledger_transactions` from prod onto your laptop. Which command works cleanly without corrupting the file?
* A) `k exec -it store-pg-1 -n mart-app -c postgres -- pg_dump -U postgres -Fc -t public.ledger_transactions mart_banking > l.dump`
* B) `k exec store-pg-1 -n mart-app -c postgres -- pg_dump -U postgres -Fc -t public.ledger_transactions mart_banking > l.dump`
* C) `pg_dump -h 192.0.2.215 mart_banking > l.dump` directly from your laptop
* D) `k cp mart-app/store-pg-1:/var/lib/postgresql/data ./data -c postgres`

#### Question 2
`nats consumer info` shows `Outstanding Acks: 1,000 out of maximum 1,000` while `Unprocessed Messages` climbs rapidly. What is happening?
* A) The stream is full and dropping messages
* B) The consumer has 1,000 delivered-but-unacked messages in flight (`Max Ack Pending`), so NATS pauses delivering more until it acks
* C) NATS JetStream is down
* D) Normal steady-state operation

#### Question 3
`psql` connected to `store-pg-2` returns `cannot execute UPDATE in a read-only transaction`. Why?
* A) Your Postgres user lacks `UPDATE` privileges
* B) `store-pg-2` is currently a read-only streaming replica; writes only work on the primary
* C) The table is locked by a backup
* D) `psql` defaults to read-only mode

---

## Answer Key

### Section A — Knowledge Check
1. `Limits` retention does **not** delete messages when consumers acknowledge them—it only deletes messages when `max_age`, `max_bytes`, or `max_msgs` limits are exceeded. When all three are `unlimited`, every historical message stays on disk forever.
2. `-t` allocates a pseudo-TTY that translates binary byte `0x0a` (`\n`) into `\r\n` and echoes control characters, corrupting compressed `-Fc` archives. Omitting `-t` keeps `stdout` raw and binary-safe.
3. CNPG can fail over or switch over so `store-pg-2` becomes primary and `store-pg-1` becomes a read-only replica. Checking `-L cnpg.io/instanceRole` guarantees you target the right role.

### Section B — Command Practice
1. It fails (`psql: not found` or enters the wrong sidecar) because CNPG Pods run sidecar containers alongside `postgres`; you must pass `-c postgres`.
2. In `psql`, SQL statements wait across multiple lines until terminated by a semicolon `;` (prompt changes from `=#` to `-#`). Type `;` and press Enter (whereas backslash meta-commands like `\dt+` execute immediately without `;`).

### Section C — Output Reading
1. **No!** `Outstanding Acks` has reached `Max Ack Pending` (`1,000 / 1,000`), so NATS stops delivering new messages to this consumer until existing ones are acked or time out.
2. Check the corresponding consumer Deployment logs: `k logs deploy/<consumer-deployment> -n mart-app --tail 200 | grep -i error`.

### Section D — Troubleshooting Scenario
* **Cause**: `store-pg-2` is currently a hot-standby read-only **replica** (a permissions error would say `permission denied for table`).
* **Diagnostic command**: `k get po -n mart-app -l cnpg.io/cluster=store-pg -L cnpg.io/instanceRole` (and remember: avoid hand-writing prod tables!).

### Section E — Practical Challenge
1. `k get po -n mart-app -l cnpg.io/cluster=store-pg -L cnpg.io/instanceRole`
2. `k exec store-pg-1 -n mart-app -c postgres -- pg_dump -U postgres -Fc -t public.ledger_transactions mart_banking > ledger.dump`
3. `ls -lh ledger.dump`
4. `k --kubeconfig ~/.kube/config3 exec -i store-pg-1 -n mart-app -c postgres -- pg_restore -U postgres -d mart_banking --no-owner < ledger.dump`

### Multiple-Choice Assessment Answers
* **Question 1 — Correct: B**
  * **Why B is right**: Plain `k exec` (no `-t`) preserves raw binary output, `-Fc` compresses cleanly, and `-t` after `--` selects the table for `pg_dump`.
  * **Why A is wrong**: `-it` adds a TTY (`-t`) that corrupts the binary dump stream.
  * **Why C is wrong**: Postgres is not exposed externally on `.215`, and local `pg_dump` versions often mismatch server versions.
  * **Why D is wrong**: Copying live `/var/lib/postgresql/data` files mid-write yields an inconsistent, unusable directory.
* **Question 2 — Correct: B**
  * **Why B is right**: `Max Ack Pending` reached (`1,000/1,000`) pauses further delivery until the consumer acks or `Ack Wait` triggers redelivery.
  * **Why A is wrong**: New messages are still being accepted into the stream (which is why `Unprocessed Messages` grows).
  * **Why C is wrong**: `nats consumer info` just queried the live NATS cluster successfully.
  * **Why D is wrong**: Healthy steady-state consumers have `Outstanding Acks` near `0`.
* **Question 3 — Correct: B**
  * **Why B is right**: Streaming replicas reject writes with `read-only transaction`.
  * **Why A is wrong**: Missing SQL privileges return `permission denied for table ...`.
  * **Why C is wrong**: Table locks block/wait rather than throwing a read-only transaction error.
  * **Why D is wrong**: `psql` connects read-write whenever pointed at a primary server.
