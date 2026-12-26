# Lesson 0011: grep — The Full Book (Daily-First)

> Part of the **human-way command series** (0011–0019). Every command in this lesson follows the human rule: **at most one pipe (`|`)**, **zero `&&` or `;` chains**, **zero loops**, and about 3 switches per command. Complex commands appear only inside boxes marked **AI command (for reading, not typing)** or **Advanced (optional)**.

---

## 1. What Is It?

`grep` (Global Regular Expression Print) reads text one line at a time and prints only the lines that match a pattern you give it. Because almost every operations command—such as `k get pods`, `k logs`, `docker ps`, or `journalctl`—prints dozens or thousands of lines, `grep` is the command you will type more often than any other in DevOps (Development and Operations).

* **Category**: Text filtering and searching.
* **Problem It Solves**: `k get po -A` prints 120 Pods across every namespace, when you only care about the 3 Pods belonging to `mart-banking`.
* **Where It Is Used**: Filtering `kubectl` output, searching JSON and plain-text application logs, scanning the `~/manifests` GitOps repository, and checking Linux system files like `/etc/nginx/` or `/var/log/kern.log`.
* **Everyday Analogy**: Think of `grep` as a highlighter pen on a printed report. It does not rewrite or edit the book; it simply shows you the lines with the yellow highlight and hides all the pages you do not need to read right now.

### ASCII Architecture View

```text
  k get po -A  (prints 120 Pod lines)
       │
       ▼  (pipe sends text line-by-line into grep)
  | grep bank
       │
       ├── line matches "bank"? ── YES ──► Print to your screen (4 lines you read)
       └── line matches "bank"? ── NO  ──► Drop silently (116 lines hidden)
```

### Mermaid Flow View

```mermaid
flowchart LR
    A["Command or File Input (e.g. k get po -A)"] --> B{"Line contains pattern?"}
    B -- "Yes (Default mode)" --> C["Print line to stdout (Terminal)"]
    B -- "No (Default mode)" --> D["Discard line"]
    B -- "No (With -v invert flag)" --> C
    C --> E["Exit code 0 (At least 1 match)"]
    D --> F["Exit code 1 (Zero matches found)"]
```

**Plain-text explanation of the diagram**: Your input text enters `grep` one line at a time. `grep` tests each line against your pattern. In normal mode, matching lines are printed to standard output (`stdout`, your screen) and non-matching lines are dropped. When you add `-v` (invert match), the rule flips: non-matching lines are printed and matching lines are dropped. At the very end, `grep` tells the shell what happened using an exit code (`0` if at least one line matched, `1` if nothing matched, and `2` if an error occurred).

---

## 2. Why Do We Use It?

### Before vs. After

```text
BEFORE (No filtering):
  k get po -A
  → Scroll through 120 lines... eyes get tired... miss "0/1 Running" on line 87.

AFTER (Human-way filtering):
  k get po -A | grep bank
  → 4 lines appear immediately; you spot "0/1 Running" in 1 second.
```

### Key Benefits
1. **Works on everything**: Works on live command output (via `|`), a single log file, or an entire folder tree (`-r`).
2. **Very fast**: Searches gigabytes of logs in a couple of seconds because it reads line by line without loading the whole file into a heavy parser.
3. **Always installed**: Pre-installed on every Ubuntu/Debian server, every `knode-01..06` node, and almost every container that has `busybox`.

### When Should You Avoid It?
* **When you need math, joins, or sorting by numeric value**: `grep` searches text; it does not understand database tables or sum numbers. Do not build `grep | awk | sort | uniq` chains. Use the native query tool (`psql -c "SELECT ..."`) or read the tool's sorted output (`k top po --sort-by=memory`).
* **When you want an exact Kubernetes label match**: `grep banking` matches Pod names containing `banking` (including `mart-banking-consumer-*`). If you specifically want Pods carrying the label `app=mart-banking`, ask the Kubernetes API directly with `k get po -n mart-app -l app=mart-banking`.

---

## 3. How Does It Work? (The Mental Model)

Inside `grep`, every run is controlled by three simple questions:

1. **What to match** → Your pattern: a plain word (`bank`), a literal string with dots/brackets (`-F`), or an extended regular expression (`-E`).
2. **How to match** → Modifiers: ignore uppercase/lowercase (`-i`), match whole words only (`-w`), match the entire line (`-x`), or flip the match (`-v`).
3. **What to print** → Output shape: full matching lines (default), only the matched snippet (`-o`), line count (`-c`), file names only (`-l` or `-L`), or extra context lines around the match (`-A`, `-B`, `-C`).

```text
Input Stream (file, folder, or pipe)
   │
   ▼
[ Line N ] ──► Apply Pattern Mode (Default BRE / -E ERE / -F Fixed)
                  │
                  ├── Apply Match Rules (-i case, -w word, -v invert)
                  │
                  └── Format Output (line / -n line# / -o snippet / -c count / -A -B -C context)
```

### 3.1 Pattern Types (BRE vs. ERE vs. Fixed String)

| Pattern Mode | Flag | How `.` and `\|` Behave | Best Used For |
| :--- | :--- | :--- | :--- |
| **BRE** (Basic Regular Expression) | *(none — default)* | `.` matches any 1 character; `\|`, `+`, `?`, `(`, `)` are plain literal text. | Simple words: `grep bank` |
| **ERE** (Extended Regular Expression) | `-E` | `.` matches any 1 character; `\|` means OR, `+` means 1 or more, `{N}` means repeat N times. | Multiple words or patterns: `grep -E 'Crash\|Pending'` |
| **Fixed String** | `-F` | **Every** character is literal. `.` is a real dot, `[` is a real bracket. | IP addresses (`10.0.0.200`), URLs, `[::]:443` |
| **PCRE** (Perl-Compatible Regex) | `-P` | Supports `\d`, lookaheads. **Not available** in BusyBox/Alpine containers. | Rare laptop-only searches; avoid building habits on it. |

**Why `-E` matters in plain English**: In default mode (BRE), `grep 'TargetPort|Endpoints'` looks for a literal pipe symbol `|` inside the text and finds nothing. Adding `-E` turns `|` into "OR", so `k describe svc mart-pay-beta-provider -n mart-app | grep -E 'TargetPort|Endpoints'` shows both lines.

---

## 4. Decision Tree

```text
What are you trying to find?
│
├── Lines containing a word ───────────────────────────► grep word
│   ├── Uppercase/lowercase mixed (ERROR / error) ─────► grep -i word
│   ├── Everything EXCEPT that word ───────────────────► grep -v word
│   ├── Word A OR Word B ──────────────────────────────► grep -E 'A|B'
│   └── Exact word, not part of a longer name ─────────► grep -w nats-1
│
├── Text contains dots, brackets, or stars (IP, IPv6, YAML path)?
│   └── Match literally without regex surprises ───────► grep -F 10.0.0.200
│
├── Need lines BEFORE or AFTER the match (Events, stack traces)?
│   ├── Lines AFTER the match ─────────────────────────► grep -A 15 Events:
│   ├── Lines BEFORE the match ────────────────────────► grep -B 5 panic
│   └── Lines BEFORE and AFTER ────────────────────────► grep -C 3 ERROR
│
├── Searching inside a folder (~/manifests or /etc/nginx)?
│   ├── Show file path + line number + text ───────────► grep -rn readinessProbe service/
│   ├── Show ONLY file names that contain it ──────────► grep -rl store-pg service/
│   ├── Show ONLY file names MISSING it ───────────────► grep -rL readinessProbe service/
│   └── Follow symlinks too (/etc/nginx/sites-enabled) ► grep -Rn server_name /etc/nginx/
│
└── Need a count or a yes/no check in a script?
    ├── Count how many lines match ────────────────────► grep -c Running pods.txt
    └── Yes/no check (run 2 numbered steps) ───────────► 1. grep -q pattern file
                                                         2. echo $?
```

---

## 5. Tradeoff Analysis

| Requirement | `grep` | `kubectl -l` / `--field-selector` | `jq` / `awk` *(Advanced)* |
| :--- | :--- | :--- | :--- |
| Quick visual scan of Pod names | **Best**: fast, human-friendly | Works, requires exact label key | Overkill for quick reading |
| Exact Kubernetes label filtering | Substring risk (`bank` catches consumers) | **Best**: exact API-side match | Overkill |
| Searching JSON logs for 1 field | **Great**: `grep '"status":500'` | Not applicable | Better if joining 5+ JSON fields |
| Works inside minimal BusyBox containers | **Yes**: `-E -i -v -n -c -o -w` all work | Not applicable | Usually missing from containers |
| Speed on a 2 GB log file | **Very fast** (especially with `LC_ALL=C`) | Not applicable | Noticeably slower |

**Rule of thumb**: Use `grep` to find the needle; use your eyes to read it. If you ever feel tempted to chain 3 pipes after `grep`, stop and ask the original tool directly (`kubectl -l`, `psql`, or the application's `--json` flag).

---

## 6. Command Deep Dive (Ordered by Daily Use)

### 6.0 Complete Flag Reference Table

| Switch | Plain-English Meaning | When You Use It in Paloma / Lab Ops |
| :--- | :--- | :--- |
| *(none)* | Print every line containing the pattern | `k get po -A \| grep bank` |
| `-i` | Ignore case (`ERROR` = `error` = `Error`) | Searching Go/Python app logs |
| `-v` | Invert match: print lines that do **not** match | Hide healthy noise (`grep -v Running`) |
| `-E` | Extended regex (`\|` = OR, `+`, `?`, `{N}`) | `grep -E '0/\|Crash\|Pending\|Error'` |
| `-w` | Whole word only (word characters are letters, digits, `_`) | `grep -w nats-1` (skips `nats-10`) |
| `-n` | Print the line number before each match | Open exact line later with `nano +42 file` |
| `-c` | Print only the **number of matching lines** | Count Running Pods or error lines |
| `-A N` | Print **N lines After** each matching line | `grep -A 15 Events:` or Go stack traces |
| `-B N` | Print **N lines Before** each matching line | See what happened right before a crash |
| `-C N` | Print **N lines Context** (both before and after) | Read a whole YAML block around a key |
| `-r` | Recursive search through subfolders (skips symlinks) | Search `~/manifests/service/` |
| `-R` | Recursive search **and** follow symlinks | Search `/etc/nginx/` (`sites-enabled/` uses symlinks!) |
| `-l` | Print only **file names** that match | "Which services mention `store-pg`?" |
| `-L` | Print only **file names** that do **not** match | "Which deployments have NO `readinessProbe`?" |
| `-o` | Print **only the matched portion** of the line | Pull `"status":500` out of a 1,000-char JSON log line |
| `-F` | Fixed string: disable all regex special characters | Search IPs (`10.0.0.200`), `[::]:443`, `*` |
| `-x` | Exact match: the **entire line** must equal the pattern | Match exact service name in a list file |
| `-m N` | Stop reading after **N matches** | Grab the first error in a 5 GB log file |
| `-q` | Quiet: print nothing, only set exit code (`0`/`1`) | `if grep -q ...` inside bash scripts |
| `-h` / `-H` | Hide (`-h`) or force-show (`-H`) the file name prefix | Cleaner output when searching multiple files |
| `--include='*.yaml'` | Search only files matching this glob (use with `-r`) | Skip `.md`, `.sh`, and `.git` files |
| `--exclude-dir=.git` | Skip a folder during `-r` search | Avoid noisy matches inside `.git/` history |
| `--line-buffered` | Flush each matched line immediately (no waiting for a 4 KB buffer) | Live `k logs -f` piped to `grep` |
| `--color=always` | Keep red highlight codes when piping to `less -R` | Reading long colored search results |
| `-e PAT` | Specify pattern explicitly (can repeat `-e A -e B`) | When pattern starts with `-` (`grep -e '-n'`) |
| `-s` | Suppress "No such file / permission denied" errors | Searching `/etc/` without `sudo` |
| `-a` | Treat a binary file (or file with stray NUL bytes) as text | Fix `"binary file matches"` warning |
| `zgrep` | Wrapper that decompresses `.gz` files on the fly | Search rotated logs: `zgrep error /var/log/syslog.2.gz` |

---

### 6.1 Daily #1 — Filtering `kubectl` Output (50×/Day)

1. Find all Pods related to banking across every namespace:
   ```bash
   k get po -A | grep bank
   ```
   **What you should see**:
   ```text
   mart-app   mart-banking-7cdb77b766-xgv4c                      1/1   Running   0             2d
   mart-app   mart-banking-consumer-heading-sync-6b9d8c-2xk4m    1/1   Running   0             2d
   mart-app   mart-banking-consumer-user-sync-5c8b7f-9mnpq       1/1   Running   0             2d
   ```
   **How to read it**: Check the `READY` column (`1/1` vs `0/1`). A Pod can say `Running` and still be broken (`0/1`).

2. Hide healthy `Running` lines—**and understand the `0/1 Running` trap**:
   ```bash
   k get po -A | grep -v Running
   ```
   **What you should see**: The header line plus Pods in `Pending`, `CrashLoopBackOff`, `ImagePullBackOff`, `Error`, or `Completed`.
   **Why this can fool you**: Look at this real broken Pod line:
   ```text
   mart-app   mart-banking-7cdb77b766-xgv4c   0/1   Running   6 (22s ago)   14m
   ```
   Because this line contains the word `Running`, `grep -v Running` **hides it**, even though `0/1` and `6 restarts` mean the service is failing readiness checks and returning 503! Use this command instead to catch **every** unhealthy Pod:
   ```bash
   k get po -A | grep -E '0/|Crash|Pending|Error|ImagePull'
   ```

3. Find every Pod running on a specific worker node (`knode-06`) or find which Pod owns an IP:
   ```bash
   k get po -A -o wide | grep knode-06
   ```
   ```bash
   k get po -A -o wide | grep -F 10.0.0.200
   ```
   **What you should see**: `-o wide` adds the `IP` and `NODE` columns. Using `-F` treats the dots in `10.0.0.200` as literal dots instead of regex wildcards.

---

### 6.2 Daily #2 — Finding Errors in Application Logs

1. Search the last 500 log lines of `mart-banking` ignoring uppercase/lowercase:
   ```bash
   k logs deploy/mart-banking -n mart-app --tail 500 | grep -i error
   ```
   **Why `-i` matters**: Go applications often log `"level":"ERROR"` in uppercase while database drivers log `error: connection refused` in lowercase.

2. Search for exact JSON fields (quoting rule!):
   ```bash
   k logs mart-sales-c5998ffdc-zhkbf -n mart-app | grep '"status":500'
   ```
   **Why single quotes matter**: If you type `grep "status":500` without outer single quotes, Bash strips the double quotes and hands `status:500` to `grep`, which matches nothing in JSON logs. Always wrap patterns containing double quotes in single quotes `'...'`.

3. Catch a Go panic **and** the stack trace lines after it:
   ```bash
   k logs deploy/mart-banking -n mart-app --tail 500 | grep -A 10 panic
   ```
   **What you should see**: The `panic:` line followed by the 10 lines of stack trace explaining which file and line crashed.

4. Stream live logs filtered in real time:
   ```bash
   k logs deploy/mart-banking -n mart-app -f | grep --line-buffered -i error
   ```
   **Why `--line-buffered` matters**: Normally `grep` waits until it fills a memory buffer before printing when piped. `--line-buffered` forces each matching line to appear immediately.

---

### 6.3 Daily #3 — Extracting Fields from `describe` and YAML

1. Check a Service's target port and ready endpoints in one glance (from the `mart-pay-beta-provider` incident):
   ```bash
   k describe svc mart-pay-beta-provider -n mart-app | grep -E 'TargetPort|Endpoints'
   ```
   **What you should see**:
   ```text
   TargetPort:        80/TCP
   Endpoints:         <none>
   ```
   `Endpoints: <none>` warns you immediately that no ready Pod matches this Service.

2. Jump straight to a Pod's `Events:` block at the bottom of `describe`:
   ```bash
   k describe po mart-banking-7cdb77b766-xgv4c -n mart-app | grep -A 15 Events:
   ```

3. Check which container image tag and readiness probe a Deployment actually uses:
   ```bash
   k get deploy mart-banking -n mart-app -o yaml | grep -n image:
   ```
   ```bash
   k get deploy mart-banking -n mart-app -o yaml | grep -A 8 readinessProbe
   ```

---

### 6.4 Weekly — Searching the `~/manifests` Repository

Run these step-by-step inside `~/manifests`:

1. Move into the repository:
   ```bash
   cd ~/manifests
   ```
2. Find every line mentioning `readinessProbe` with file path and line number:
   ```bash
   grep -rn readinessProbe service/
   ```
3. List only the **file names** that mention `store-pg`:
   ```bash
   grep -rl store-pg service/
   ```
4. List base Deployment files that are **missing** a `readinessProbe` (`-L` = files without a match):
   ```bash
   grep -rL readinessProbe service/*/base/deployment.yaml
   ```
   **What you should see**: Only the files that lack `readinessProbe`. (This is normal for NATS consumer deployments, which serve no HTTP port, but is a red flag on an HTTP API deployment.)
5. Search only `.yaml` files for `newTag`, or skip `.git`:
   ```bash
   grep -rn --include='*.yaml' 'newTag' service/banking/
   ```
   ```bash
   grep -rn --exclude-dir=.git 'events.salse' service/
   ```

---

### 6.5 Weekly — System Files, Nginx, and Shell History

1. Search `/etc/nginx/` following symlinks in `sites-enabled/` (capital `-R` is critical):
   ```bash
   grep -Rn 'server_name cache.go.paloma.example' /etc/nginx/
   ```
2. Check CPU core count, kernel OOM kills, or what `docker` commands you ran last week:
   ```bash
   grep -c processor /proc/cpuinfo
   ```
   ```bash
   grep -i oom /var/log/kern.log
   ```
   ```bash
   grep docker ~/.bash_history
   ```
3. Check kernel boot entries on a Linux node:
   ```bash
   sudo grep menuentry /boot/grub/grub.cfg
   ```

---

### 6.6 Monthly — Print Only the Matched Part (`-o`)

```bash
grep -o '"status":[0-9]*' banking.log
```
**What you should see**:
```text
"status":200
"status":201
"status":500
"status":200
```
`-o` strips away the rest of the long JSON log line and prints only `"status":NNN` so your eyes can scan status codes quickly.

Check client IP addresses reaching `mart-panel` through APISIX (the last quoted field in nginx access logs is `X-Forwarded-For`):
```bash
k logs deploy/mart-panel -n mart-app --tail 200 | grep -oE '"[0-9.,: ]+"$'
```

---

### 6.7 Rare but Essential Tricks

```bash
grep -F '[::]:443' nginx.conf          # Brackets are literal IPv6 text, not a regex character class
grep -e '-n' script.sh                 # Pattern starts with '-', so -e stops grep treating it as a flag
grep -x 'mart-banking' list.txt        # Exact whole-line match only
grep -m 1 -n ERROR huge.log            # Print the 1st error + line number, then exit immediately
zgrep -i 'out of memory' /var/log/syslog.2.gz   # Search compressed .gz rotated logs directly
grep -a ERROR weird.log                # Override "binary file matches" if log contains a NUL byte
grep -rs listen /etc/nginx/            # Hide "Permission denied" noise when searching without sudo
```

To check yes/no with exit code cleanly in two human steps:
1. Run `grep` quietly:
   ```bash
   grep -q store-pg pods.txt
   ```
2. Print the result (`0` = found, `1` = not found, `2` = error):
   ```bash
   echo $?
   ```

---

### 6.8 Minimal Regex Cheat Sheet (Only What You Actually Need)

| Pattern | Plain-English Meaning | Real DevOps Example |
| :--- | :--- | :--- |
| `^word` | Line **starts** with `word` | `grep '^kind:' deploy.yaml` |
| `word$` | Line **ends** with `word` | `grep 'ago)$'` |
| `.` | Any **one** character | `grep 'knode-0.'` (matches `knode-01`..`09`) |
| `.*` | Anything (0 or more characters) | `grep 'events.*updated'` |
| `[0-9]` | One digit (`0` through `9`) | `grep '"status":5[0-9][0-9]'` (any 5xx) |
| `a\|b` *(needs `-E`)* | `a` **OR** `b` | `grep -E 'Crash\|Pending'` |
| `x+` / `x?` *(needs `-E`)* | 1 or more `x` / optional `x` | `grep -E '[0-9]+ms'` |
| `{3}` *(needs `-E`)* | Repeat exactly 3 times | `grep -E '[0-9]{3}'` |
| `\.` | A real literal dot | `grep '10\.0\.0\.192'` (or simpler: `grep -F`) |

**Match all 5xx errors in one command**:
```bash
k logs deploy/mart-sales -n mart-app --tail 1000 | grep -E '"status":5[0-9]{2}'
```

---

## 7. Output Line-by-Line & Reference Blocks

### 7.1 `grep -n` Output
```text
42:          readinessProbe:
│            └─ exact text on that line
└─ line number (jump straight here with: nano +42 deployment.yaml)
```

### 7.2 `grep -rn` Across Files
```text
service/banking/base/deployment.yaml:52:          readinessProbe:
│                                    │            └─ matched line
│                                    └─ line number inside that file
└─ file path relative to where you ran grep
```

### 7.3 `grep -A / -B / -C` Group Separator (`--`)
```text
{"level":"ERROR","msg":"nats publish failed"}      ← match 1
{"level":"WARN","msg":"retrying publish"}          ← -A 1 after-context line
--                                                 ← "--" means a gap (next match is elsewhere in the file)
{"level":"error","msg":"db: connection refused"}   ← match 2
```

### 7.4 `grep -c` Output
```text
9
```
Counts **matching lines**, not total word occurrences. One line containing `"error"` three times still counts as `1`.

### 7.5 Field-Level Reference Blocks (Core `grep` Flags & Config Controls)

```text
FIELD: -R vs -r (Recursive Directory Walk)
TYPE: CLI Boolean Switch (GNU grep)
MEANING: Controls whether grep follows symbolic links inside subdirectories during a recursive search.
EXPECTED VALUES: -r (follow only symlinks named on the command line) or -R (follow all symlinks encountered).
EXAMPLE: grep -Rn 'server_name' /etc/nginx/
WHY IT EXISTS: Following symlink loops in /proc or /sys can hang a search, so -r stays safe by default while -R lets you inspect symlink-heavy trees like /etc/nginx/sites-enabled/.
OPERATIONAL USE: Use -r in Git repos (~/manifests) and -R when searching /etc/nginx/ or systemd unit directories.
OUTPUT INTERPRETATION: Prints <filepath>:<linenum>:<text> for every match inside linked files.
TROUBLESHOOTING: If "grep -r server_name /etc/nginx/" finds nothing even though the website works, sites-enabled/ holds symlinks to sites-available/—switch to -R.
RELATED FIELDS: --exclude-dir, --include, -l, -L
```

```text
FIELD: Exit Status ($?) of grep
TYPE: Integer (0, 1, or 2)
MEANING: Numeric status code returned by grep to the shell or calling script when it finishes.
EXPECTED VALUES: 0 = at least one match found; 1 = zero matches found (normal, not a crash); 2 = real error (missing file, bad permissions, invalid regex).
EXAMPLE: 1. grep -q 'store-pg-1' pods.txt   2. echo $?  (prints 0 or 1)
WHY IT EXISTS: Allows CI pipelines, health probes, and scripts to branch on presence/absence without parsing printed text.
OPERATIONAL USE: Used inside Kubernetes readiness/liveness exec probes or shell conditionals (`if grep -q ...`).
OUTPUT INTERPRETATION: Exit 1 means "pattern absent"; exit 2 means "your command failed to run properly".
TROUBLESHOOTING: In Bash scripts using `set -e`, a grep returning 1 ("not found") will abort the entire script unless handled with `if grep -q ...` or `|| true`.
RELATED FIELDS: -q (quiet), -s (suppress file errors)
```

```text
FIELD: LC_ALL=C (Locale Environment Variable for grep)
TYPE: String (POSIX/C locale environment variable)
MEANING: Forces grep to compare raw ASCII bytes instead of decoding multi-byte UTF-8 Unicode characters.
EXPECTED VALUES: "C" (fastest ASCII byte comparison) vs default "en_US.UTF-8" (full Unicode locale).
EXAMPLE: LC_ALL=C grep -F '"status":500' huge-access.log
WHY IT EXISTS: Unicode case folding and collation rules add heavy CPU overhead when scanning gigabytes of log text.
OPERATIONAL USE: Speeds up searches across multi-gigabyte nginx or application log files by 5x–10x on production nodes.
OUTPUT INTERPRETATION: Prints identical matching lines much faster for ASCII logs.
TROUBLESHOOTING: Do not combine LC_ALL=C with -i when searching non-ASCII Persian/Unicode text, because -i under LC_ALL=C only folds English A–Z/a–z.
RELATED FIELDS: GREP_COLORS, -F, -i
```

```text
FIELD: --line-buffered
TYPE: CLI Boolean Switch
MEANING: Flushes grep's output buffer after every newline instead of waiting for a 4 KB block to fill.
EXPECTED VALUES: Present or absent (default is block-buffered when stdout is a pipe or file).
EXAMPLE: k logs deploy/mart-banking -n mart-app -f | grep --line-buffered -i error
WHY IT EXISTS: Block buffering improves throughput on static files, but hides recent matches when tailing a live log stream through a pipe.
OPERATIONAL USE: Essential whenever piping `kubectl logs -f` or `tail -f` into `grep` and waiting for live errors.
OUTPUT INTERPRETATION: Matching lines appear on screen the instant the pod prints them.
TROUBLESHOOTING: If a live `k logs -f | grep ...` command appears frozen even though errors are happening, add `--line-buffered` (or check if the output is on stderr instead of stdout).
RELATED FIELDS: -f (kubectl logs follow), 2>&1
```

---

## 8. What Can You Change? (Customization)

| Knob | Where You Set It | Default | Effect & Blast Radius |
| :--- | :--- | :--- | :--- |
| Match color | `alias grep='grep --color=auto'` in `~/.bashrc` | Already enabled on Ubuntu | Cosmetic only. Never put `--color=always` in an alias—it injects invisible ANSI codes into files when redirected (`>`). |
| Color scheme | `export GREP_COLORS='ms=01;31'` | Bold red | Changes highlight color in your terminal only. |
| Byte-speed mode | `LC_ALL=C grep ...` | System UTF-8 locale | 5–10× faster on huge ASCII logs; disables Unicode case folding for `-i`. |
| Default skip `.git` | `alias grep='grep --exclude-dir=.git'` | None | Cleaner repo searches, though if you forget it is an alias you might wonder why `.git` was skipped. |
| `ripgrep` (`rg`) | `apt install ripgrep` | Not installed by default | Recursive by default and respects `.gitignore`. Great on your laptop, usually absent on servers and Pods. |

---

## 9. Troubleshooting Common Problems

### Scenario 1: "`grep` returns nothing, even though I can see the text in the logs"
1. **Symptom**: `k logs mart-sales-x -n mart-app | grep "status":500` prints zero lines.
2. **Gather**: Run `k logs mart-sales-x -n mart-app --tail 5` and read the raw line: `{"status":500,"msg":"..."}`.
3. **Hypothesis**: Bash consumed the double quotes before starting `grep`, so `grep` searched for `status:500` (without quotes).
4. **Test**: Run `echo grep "status":500`—Bash prints `grep status:500`.
5. **Fix**: Wrap the pattern in single quotes: `k logs mart-sales-x -n mart-app | grep '"status":500'`.
   *(Other causes: uppercase vs lowercase → add `-i`; local tool printing to `stderr` → add `2>&1` before `| grep`; multi-container Pod → add `-c postgres`.)*

### Scenario 2: "`grep -v Running` shows only the header, yet customers get HTTP 503"
1. **Symptom**: `k get po -n mart-app | grep -v Running` prints no broken Pods.
2. **Gather**: Run `k get po -n mart-app` without `grep` and inspect the `READY` column.
3. **Hypothesis**: A Pod is `0/1 Running`—its process is up, so `STATUS` says `Running`, causing `-v Running` to hide it, while `READY` `0/1` removes it from Service Endpoints.
4. **Test**: Run `k get po -A | grep -E '0/|Crash|Pending|Error'`—the failing `0/1` Pod appears immediately.
5. **Fix**: Inspect why readiness failed with `k describe po <pod-name> -n mart-app | grep -A 15 Events:`.

### Scenario 3: "`grep -r` over `/etc/nginx/` misses an active website block"
1. **Symptom**: `grep -r server_name /etc/nginx/` omits the live virtual host.
2. **Gather**: Run `ls -la /etc/nginx/sites-enabled/` and notice entries are symlinks (`-> ../sites-available/...`).
3. **Hypothesis**: Lowercase `-r` skips symlinks inside subdirectories.
4. **Test & Fix**: Run `grep -R server_name /etc/nginx/` (capital `-R`) or ask Nginx directly for its full merged configuration with `sudo nginx -T | grep server_name`.

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) |
| :--- | :--- |
| Zero output, exit code `1` | Missing single quotes around `"`, wrong case (`-i`), wrong container (`-c`), or text printed on `stderr` |
| `grep: Unmatched ( or \(` | Special regex characters in your text → add `-F` for fixed literal string |
| `binary file matches` | Stray NUL byte in log file → add `-a` |
| Thousands of noisy matches | Add `-w` (whole word), narrow pattern, or add `-m 20` |
| `-E 'a\|b'` returns nothing in BusyBox | Very old BusyBox builds prefer `grep -e a -e b` |
| `k logs -f \| grep ...` prints nothing | Add `--line-buffered` to `grep` |

---

## 9a. AI → Human Translator

Real commands captured from session transcripts. Learn how to **read** these long AI commands, then type the clean **Human** steps instead.

### 9a.1 Checking Panel Admin Hits & 404/405 Errors
**AI command (for reading, not typing):**
```bash
export KUBECONFIG=~/.kube/config3
echo "=== panel nginx access log: any /admin/ hits? ==="
kubectl -n mart-app logs deploy/mart-panel --tail=4000 2>&1 | grep -iE "admin/login-with-password|/admin/" | tail -15
echo
echo "=== what status does panel give a POST? (last 405s) ==="
kubectl -n mart-app logs deploy/mart-panel --tail=4000 2>&1 | grep -E '" (405|404) ' | tail -8
```
**Piece-by-piece breakdown**: ① Point terminal at `mart-lab` (`config3`). ② Print banner header. ③ Fetch last 4,000 log lines of `mart-panel`, merge `stderr`, filter case-insensitively for `/admin/`, trim to last 15 lines. ④ Repeat for HTTP `404` or `405` status codes, trim to last 8 lines.
**Human version (2 clean commands):**
1. Check `/admin/` hits in the last 300 lines:
   ```bash
   export KUBECONFIG=~/.kube/config3
   ```
   ```bash
   k logs deploy/mart-panel -n mart-app --tail 300 | grep /admin/
   ```
2. Check 404/405 responses:
   ```bash
   k logs deploy/mart-panel -n mart-app --tail 300 | grep -E '" 40[45] '
   ```
**What to look for**: `/admin/` already catches `admin/login-with-password`, and 300 lines is easy to read without extra `tail` pipes.

### 9a.2 Checking Consul Keys for Secrets
**AI command (for reading, not typing):**
```bash
export KUBECONFIG=/home/you/.kube/config2; timeout 30 kubectl exec -n consul consul-server-0 -- consul kv get production/config/auth.yaml 2>&1 | grep -inE "jwt|secret|token|key|master_password|issuer|expire" | head -30
```
**Piece-by-piece breakdown**: ① Set prod kubeconfig (`;`). ② Wrap `kubectl exec` in `timeout 30`. ③ Run `consul kv get`. ④ Filter 7 keywords with line numbers. ⑤ Cut to first 30 lines.
**Human version:**
1. Set prod cluster:
   ```bash
   export KUBECONFIG=~/.kube/config2
   ```
2. Read the Consul key filtered for the 3 words you care about:
   ```bash
   k exec consul-server-0 -n consul -- consul kv get production/config/auth.yaml | grep -inE 'jwt|secret|token'
   ```
**What to look for**: Line numbers and key names only (never paste real token values into notes).

### 9a.3 Chained Code Search in `~/banking`
**AI command (for reading, not typing):**
```bash
cd ~/banking; grep -rn '"commission:' --include=*.go . | grep -v _test | head; grep -rnE '\[:50\]|, 50\)|truncate' --include=*.go internal pkg utils 2>/dev/null | grep -v _test | head
```
**Piece-by-piece breakdown**: ① `cd` into repo (`;`). ② Search `.go` files for `"commission:`, pipe to `grep -v _test`, pipe to `head` (`;`). ③ Run a second multi-pipe search across `internal pkg utils`.
**Human version:**
1. Move into the repo:
   ```bash
   cd ~/banking
   ```
2. Search for commission keys:
   ```bash
   grep -rn --include='*.go' '"commission:' .
   ```
3. Search for truncation logic in `internal` and `pkg`:
   ```bash
   grep -rnE --include='*.go' 'truncate|\[:50\]' internal pkg
   ```
**What to look for**: Your eyes skip `_test.go` filenames instantly without needing a second pipe.

### 9a.4 Extracting Repository Names from Nexus API JSON
**AI command (for reading, not typing):**
```bash
curl -s -m10 https://cache.ubuntu.paloma.example/service/rest/v1/repositories | grep -oE "\"(name|format|type|url)\" *: *\"[^\"]*\"" | paste - - - - | head -30
```
**Piece-by-piece breakdown**: ① Fetch Nexus repository JSON with 10s timeout. ② Extract 4 key-value fields with `-oE`. ③ Glue every 4 output lines into 1 row with `paste - - - -`. ④ Cut to 30 lines.
**Human version:**
```bash
curl -s https://cache.ubuntu.paloma.example/service/rest/v1/repositories | grep -o '"name" : "[^"]*"'
```
**What to look for**: The list of Nexus repository names (`ubuntu-apt`, `docker-proxy`, etc.). If you need the full structured JSON, open the URL in a browser or use `jq` inside an optional step.

### 9a.5 Splitting Node Labels into One Line Each
**AI command (for reading, not typing):**
```bash
kubectl get nodes --show-labels 2>&1 | tr ',' '\n' | grep -vE 'beta.kubernetes|kubernetes.io/(arch|os)=' | head -80
```
**Piece-by-piece breakdown**: ① Dump all node labels comma-separated. ② Replace `,` with newline via `tr`. ③ Filter out noisy default labels. ④ Cut at 80 lines.
**Human version:**
1. See node names quickly:
   ```bash
   k get no --show-labels | grep knode-02
   ```
2. Read the labels neatly one per line (`describe` already formats them vertically!):
   ```bash
   k describe no knode-02 | grep -A 12 Labels:
   ```

### 9a.6 Mapping JavaScript Functions in a Single HTML File
**AI command (for reading, not typing):**
```bash
grep -nE "^\s*(function |var [A-Za-z_]+ = function|const [A-Za-z_]+ = function|// ={3,}|// --)" builder.html | sed -n '1,120p'
```
**Piece-by-piece breakdown**: ① Complex regex matching 5 styles of JS declarations/comments. ② Pipe into `sed -n '1,120p'` to slice lines 1–120.
**Human version:**
```bash
grep -n function builder.html
```
**What to look for**: Line numbers of function definitions so you can jump there in your editor.

---

### Advanced (optional) — Counting Unique Status Codes
Normally, `grep -o '"status":[0-9]*' banking.log` prints a short list you can scan with your eyes. Only when you have **10,000+ lines** and need exact totals per HTTP status code, an extra `sort` and `uniq -c` helps:
```bash
k logs deploy/mart-banking -n mart-app --tail 10000 | grep -o '"status":[0-9]*' | sort | uniq -c
```
Why the plain human version is usually enough: during a live incident, seeing the 5 recent `"status":500` lines with `-A 3` context tells you *why* it failed faster than counting how many 200s occurred.

---

## 10. Key Callouts & Exam Alerts

### ⚠️ Exam Alert (LPIC-1 / LPIC-2 + CKA)
* `grep -r` does **not** follow symbolic links encountered inside subfolders; `grep -R` **does** follow them. LPIC exams test this distinction frequently.
* `egrep` (now `grep -E`) and `fgrep` (now `grep -F`) are deprecated and print warnings on modern Linux distributions. Know what they mean, but type `-E` and `-F`.
* In default BRE mode, `\|`, `\+`, and `\?` are GNU extensions and fail on minimal/POSIX `grep`. Always pass `-E` when writing portable commands or scripts.
* Exit code `1` from `grep` means "zero lines matched"—it is **not** a crash. Scripts using `set -e` will exit unless you catch it (`if grep -q ...`).

### 🧠 Retrieval Practice
1. Why can `k get po -A | grep -v Running` trick you into thinking all Pods are healthy during an outage?
2. You want the 15 lines **below** `Events:` in `k describe po`. Which switch do you use, and why not `-B`?
3. What is the difference between `grep -l` and `grep -L`, and which one finds deployments missing a `readinessProbe`?

### ⚡ Common Mistake
* Typing `grep "status":500` without outer single quotes—Bash eats the `"` characters and searches for `status:500`. Always write `grep '"status":500'`.
* Searching `grep bank` when you only want `mart-banking`, accidentally catching all 5 `mart-banking-consumer-*` deployments. Use `-w`, a fuller name, or `k get po -l app=mart-banking`.
* Thinking `grep -c` counts every word match—it counts **lines** that match at least once.

### 📋 Key Concept
* **grep finds; your eyes read.** One `| grep` turns 500 lines into 5. If you find yourself building a multi-pipe tower, step back and query the source directly (`kubectl -l`, `psql`, or `--json`).

### 💡 Pro Tip
* Combine `grep -n` with `nano +42 file` to jump straight to line 42 when editing YAML manifests.
* Prefix `LC_ALL=C` before `grep` when scanning multi-gigabyte ASCII logs for a massive speed boost.
* `k describe po <name> -n mart-app | grep -A 15 Events:` is the fastest single-line diagnostic check in Kubernetes.

### 🔬 Hands-On Exercise
Run these 6 numbered steps in order on your terminal:
1. Save a snapshot of all Pods so you can test safely offline:
   ```bash
   k get po -A > ~/pods.txt
   ```
   **What you should see**: Command returns silently; `~/pods.txt` now contains your cluster's Pod list.
2. Find every unhealthy or non-ready Pod:
   ```bash
   grep -E '0/|Crash|Pending|Error' ~/pods.txt
   ```
   **What you should see**: Only Pods not yet `1/1 Running` (empty output means every Pod is healthy!).
3. Count how many lines say `Running`:
   ```bash
   grep -c Running ~/pods.txt
   ```
   **What you should see**: A single integer count of matching lines.
4. Find which manifest files mention NATS `events.salse` subjects:
   ```bash
   grep -rl 'events.salse' ~/manifests/service/
   ```
   **What you should see**: Paths to files referencing those NATS subjects.
5. Find which base Deployments lack a `readinessProbe`:
   ```bash
   grep -rL readinessProbe ~/manifests/service/*/base/deployment.yaml
   ```
   **What you should see**: File paths of Deployments without `readinessProbe` (expected for NATS consumers; investigate if an HTTP API appears!).
6. Check recent HTTP 5xx responses in `mart-sales`:
   ```bash
   k logs deploy/mart-sales -n mart-app --tail 2000 | grep -E '"status":5[0-9]{2}'
   ```
   **What you should see**: Any JSON log line containing `"status":500`..`"status":599`.

---

## 11. Cheat Sheet

| Goal | Human-Way Command |
| :--- | :--- |
| Find Pods of a service | `k get po -A \| grep bank` |
| Catch broken / unready Pods | `k get po -A \| grep -E '0/\|Crash\|Pending\|Error'` |
| Pods running on one node | `k get po -A -o wide \| grep knode-02` |
| Case-insensitive errors in logs | `k logs deploy/X -n mart-app --tail 500 \| grep -i error` |
| HTTP 5xx in JSON logs | `k logs deploy/X -n mart-app --tail 1000 \| grep -E '"status":5[0-9]{2}'` |
| Go panic + stack trace | `k logs deploy/X -n mart-app --tail 500 \| grep -A 20 panic` |
| Pod Events block | `k describe po X -n Y \| grep -A 15 Events:` |
| Service TargetPort & Endpoints | `k describe svc X -n Y \| grep -E 'TargetPort\|Endpoints'` |
| Container image in Deployment | `k get deploy X -n Y -o yaml \| grep image:` |
| Recursive search with line numbers | `grep -rn word service/` |
| Files containing a word | `grep -rl word dir/` |
| Files **missing** a word | `grep -rL word dir/` |
| Print only matched snippet | `grep -o '"status":[0-9]*' file` |
| Literal IP or brackets (no regex) | `grep -F 10.0.0.200` |
| Exact whole word | `grep -w nats-1` |
| Stop after 1st match | `grep -m 1 -n ERROR file` |
| Check yes/no (2 steps) | `1. grep -q X file` → `2. echo $?` |
| Compressed `.gz` log search | `zgrep error /var/log/syslog.2.gz` |
| Search through symlinks | `grep -Rn server_name /etc/nginx/` |
| Recall past commands | `grep docker ~/.bash_history` |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check
1. Explain **why** `grep -F` is safer than plain `grep` when searching for an IP address like `10.0.0.200` or an IPv6 socket `[::]:443`.
2. Why does `grep -r` fail to read virtual host configs inside `/etc/nginx/sites-enabled/`, and what single flag fixes it?
3. What does exit code `1` from `grep` mean, and why is it dangerous in a Bash script that starts with `set -e`?

### B. Command Practice (Predict Before Running!)
Predict what each command will output **before** checking the Answer Key:
1. You have a file `pods.txt` containing:
   ```text
   mart-app   mart-banking-7cdb77b766-xgv4c   0/1   Running   6   14m
   nats-system   nats-1   1/1   Running   0   9d
   nats-system   nats-10  1/1   Running   0   9d
   ```
   What prints if you run:
   - Command 1: `grep -v Running pods.txt`
   - Command 2: `grep -w nats-1 pods.txt`
2. You run `grep -c error app.log` on a file with 2 lines, where line 1 contains `"error": "error"` twice and line 2 contains `"ok"`. What number is printed?

### C. Output Reading
Read this real `grep` output:
```text
service/banking/base/deployment.yaml:52:          readinessProbe:
--
service/sales/base/deployment.yaml:48:          readinessProbe:
```
1. What flags produced the file path, the numbers `52` and `48`, and the `--` separator?
2. How would you open `service/banking/base/deployment.yaml` directly at that line in `nano`?

### D. Troubleshooting Scenario
**Symptom**: You run `k logs deploy/mart-sales -n mart-app --tail 1000 | grep "status":500` during an outage and get **zero output**, yet a teammate pastes a line from the same Pod showing `{"level":"error","status":500,"path":"/v1/buy"}`.
* **Hint 1**: Look closely at what Bash does to `"` before `grep` even starts.
* **Hint 2**: How can you verify what argument `grep` actually received using `echo`?

### E. Practical Challenge
Using only human-way commands (no loops, max 1 pipe per command), audit `~/manifests/service/` in 3 separate steps to answer:
1. Which base Deployment files do **not** define `livenessProbe`?
2. Which files under `service/banking/` reference `CONSUL_KEY` and on what line numbers?
3. Which active Nginx site config in `/etc/nginx/` listens on `443` (including symlinked sites)?

### F. Competency Checklist
Before moving to Lesson 0012, confirm you can do all of the following without looking up flags:
- [ ] Filter `k get po -A` to catch `0/1 Running` Pods as well as `CrashLoopBackOff`/`Pending`.
- [ ] Explain why single quotes are required around JSON patterns like `'"status":500'`.
- [ ] Use `-A`, `-B`, and `-C` to read stack traces and `k describe` `Events:`.
- [ ] Use `-rn`, `-rl`, and `-rL` across `~/manifests` and `-R` across `/etc/nginx/`.
- [ ] Use `-F` for IPs/brackets and `-w` for exact names (`nats-1` vs `nats-10`).
- [ ] Read a multi-pipe AI command in §9a and rewrite it into 1–3 simple human steps.

---

### Multiple-Choice Assessment

#### Question 1
`k get po -n mart-app | grep -v Running` prints only the header, yet customers receive HTTP 503 from `mart-banking`. What should you run next?
* A) `k get po -n mart-app | grep -c Running`
* B) `k get po -n mart-app | grep -E '0/|Crash|Pending|Error'`
* C) `k get po -n mart-app | grep -w Running`
* D) `k get po -n mart-app | grep -i running`

#### Question 2
You run `k logs mart-sales-x -n mart-app | grep "status":500` and get zero lines, even though `"status":500` is in the logs. Why?
* A) `grep` cannot parse JSON text
* B) The shell removed the double quotes before `grep` ran, so `grep` searched for `status:500`
* C) You forgot `-E`
* D) Container logs are sent to `stderr` so `| grep` cannot read them

#### Question 3
In `~/manifests`, you want the list of base Deployment files that have **no** `livenessProbe`. Which is the human-way command?
* A) `grep -rn livenessProbe service/`
* B) `grep -rL livenessProbe service/*/base/deployment.yaml`
* C) `grep -rc livenessProbe service/ | grep ':0$'`
* D) `for f in service/*/base/deployment.yaml; do grep -q livenessProbe $f || echo $f; done`

---

## Answer Key

### Section A — Knowledge Check
1. In regex mode (default), `.` means "any single character" and `[::]` is parsed as a malformed character class, causing either wrong matches (`10.0.0x192`) or syntax errors (`Unmatched [`). `-F` disables regex and matches literal characters only.
2. `/etc/nginx/sites-enabled/` contains symbolic links pointing to `../sites-available/`. Lowercase `-r` does not follow directory/file symlinks found during traversal; capital `-R` follows all symlinks.
3. Exit code `1` means "no lines matched" (while `0` = match found, `2` = real error). A script with `set -e` treats any non-zero exit code as a fatal failure and exits immediately unless guarded (`if grep -q ...`).

### Section B — Command Practice
1. - Command 1 (`grep -v Running pods.txt`): prints **nothing**! Every Pod line contains `Running` (even the broken `0/1 Running` Pod).
   - Command 2 (`grep -w nats-1 pods.txt`): `-w` checks word boundaries (word characters are letters, digits, `_`; `-` is not a word character). In `nats-10`, the character after `1` is `0` (a word character), so `nats-1` does not end at a word boundary inside `nats-10`. Therefore, `grep -w nats-1` prints **only `nats-1`** (not `nats-10`).
2. Prints `1` (because `-c` counts **matching lines**, not how many times `"error"` appeared inside line 1).

### Section C — Output Reading
1. `-rn` (recursive + line number) plus context (`-A`, `-B`, or `-C`), or multiple files with `-n` and context; `--` is printed by `-A/-B/-C` to separate non-adjacent match groups.
2. `nano +52 service/banking/base/deployment.yaml`

### Section D — Troubleshooting Scenario
* **Hypothesis**: Bash interpreted `"status"` as a double-quoted word and stripped the quotes, passing `status:500` to `grep`.
* **Verification**: Run `echo grep "status":500` → output is `grep status:500`.
* **Fix**: Run `k logs deploy/mart-sales -n mart-app --tail 1000 | grep '"status":500'`.

### Section E — Practical Challenge
1. `grep -rL livenessProbe ~/manifests/service/*/base/deployment.yaml`
2. `grep -rn CONSUL_KEY ~/manifests/service/banking/`
3. `grep -Rn '443' /etc/nginx/`

### Multiple-Choice Assessment Answers
* **Question 1 — Correct: B**
  * **Why B is right**: A Pod with `0/1 Running` is failing its readiness probe even though `STATUS` says `Running`. `-E '0/|Crash|Pending|Error'` catches unready Pods as well as crashing/pending ones.
  * **Why A is wrong**: Counting `Running` lines tells you nothing about whether Pods are `0/1` or `1/1`.
  * **Why C is wrong**: `-w Running` still forces you to manually scan dozens of healthy `1/1 Running` lines.
  * **Why D is wrong**: Case-insensitivity does not help find `0/1` unready Pods.
* **Question 2 — Correct: B**
  * **Why B is right**: Bash strips unescaped/unquoted `"` characters, turning `"status":500` into `status:500`. Wrapping the pattern in single quotes (`'"status":500'`) preserves the double quotes for `grep`.
  * **Why A is wrong**: `grep` searches any plain text, including JSON.
  * **Why C is wrong**: There are no ERE operators (`|`, `+`, `{}`) in `"status":500`, so `-E` would not fix quote stripping.
  * **Why D is wrong**: `kubectl logs` merges container `stdout` and `stderr` onto your terminal's `stdout`, so `| grep` already sees both.
* **Question 3 — Correct: B**
  * **Why B is right**: `-L` prints only files that have **no** match—solving the question in one short, readable command.
  * **Why A is wrong**: `-rn` prints files that **do** have `livenessProbe`, forcing you to compare lists manually.
  * **Why C is wrong**: Requires two tools (`grep | grep`) and scans consumer deployments that intentionally have no probes.
  * **Why D is wrong**: Uses a shell `for` loop (the AI way) where a single built-in `-L` switch already exists.
