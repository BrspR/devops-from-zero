# Lesson 0016: git — Advanced Ops & GitOps Workflows

> Part of the **human-way command series** (0011–0019). You already know `git clone`, `pull`, `add`, `commit`, `push`, and `branch`—so this lesson skips the basics and teaches what actually matters for a GitOps operator: proving which commit lives in which branch, dry-running merges (`merge-tree`), backup branches, resolving conflicts (`-s ours` vs `-X ours`), `cherry-pick`, rolling back `~/manifests` safely (`revert` vs `reset`), rescuing lost work (`reflog`), `worktree`, domain moves (`url.insteadOf`), deploy keys (`GIT_SSH_COMMAND`), `log -S`/`-L`, and privacy scans. Every command follows the human rule: **at most one pipe (`|`)**, **zero `&&` or `;` chains**, and **zero loops**.

---

## 1. What Is It?

In **GitOps** (Git as the single source of truth for infrastructure), **Git is your deployment engine**: pushing a commit to `main` of `~/manifests` *is* a production change. Advanced Git for DevOps is not about writing application code—it is about merging safely, proving what is deployed in a branch, rolling back cleanly without hurting teammates or automation, and keeping SSH/remote authentication working across servers.

* **Category**: Version control, GitOps release management, and repository archaeology.
* **Problem It Solves**: Answers "Did Alex's fix actually reach `main`?", "Will merging `develop` into `main` conflict?", "How do I undo a broken prod manifest without erasing Image Updater's tag bumps?", and "Why does this server say `Repository not found` even with a deploy key?"
* **Where It Is Used**: `~/manifests` (`main` and `develop`), `~/banking`, `~/pay_connector`, `~/sales`, and scraper servers.
* **Everyday Analogy**: Think of Git as a city land registry. Basic commands are filing a single deed. Advanced Git is checking whether a deed is already in the archive (`--contains`), previewing a land merger before signing (`merge-tree`), undoing a bad transfer with a corrective entry (`revert`) rather than tearing pages out of the ledger (`reset --hard`), and recovering misplaced drafts from the shredder bin (`reflog`).

### ASCII Commit Graph View

```text
Commits form a directed graph; branch names and tags are movable labels (refs) pointing at a commit.

        A──B──C──D          main          (ArgoCD Image Updater also commits here!)
               \
                E──F──G     develop

  merge develop -> main:   creates commit M with 2 parents (D and G) — history intact, shared-branch SAFE
  rebase develop on main:  rewrites E,F,G into brand-new SHAs E',F',G' — private branch ONLY
  revert C:                creates new commit C' that reverses C — shared-branch SAFE rollback
  reset --hard B:          moves branch label backward; C and D vanish from branch (only in local reflog!)
```

### Mermaid GitOps Rollback vs. Force-Push View

```mermaid
flowchart LR
    M1["main: C1 (good)"] --> M2["C2 (bad manifest edit)"]
    M2 --> M3["C3 (Image Updater tag bump)"]
    M3 --> Q{"How to undo C2?"}
    Q -- "Safe: git revert C2" --> M4["C4 (reverses C2; C3 tag stays intact!)"]
    Q -- "DANGER: git reset --hard C1 + push --force" --> BAD["C3 tag commit LOST -> ArgoCD rolls apps backward!"]
```

**Plain-text explanation of the diagram**: On `~/manifests`, ArgoCD Image Updater continuously pushes automated tag commits (`C3`) onto `main`. If your manual commit (`C2`) breaks production, `git revert C2` adds a new commit (`C4`) that undoes only `C2` while keeping `C3` intact. Running `git reset --hard C1` and force-pushing would erase `C3` too, causing ArgoCD to silently roll back unrelated services to older images!

---

## 2. Why Do We Use It?

| Real Incident / Ops Question | Advanced Git Tool |
| :--- | :--- |
| "Is Alex's port fix already inside `develop`?" | `merge-base --is-ancestor`, `log A..B`, `branch --contains` |
| "Will merging `develop` → `main` cause conflicts?" | Backup branch + `merge-tree --write-tree` dry run |
| "Promote only one bugfix commit to `main`" | `cherry-pick -x` (with `merge-tree` dry run first) |
| "Mark a workshop branch merged, keeping our tree" | `merge -s ours` vs `merge -X ours` |
| "Undo a broken commit on `~/manifests` `main`" | `git revert` (never `reset --hard` + `--force` on shared branches!) |
| "I ran `reset --hard` too far and lost local work" | `git reflog` + `git branch rescue <sha>` |
| "Git domain moved `git.old.example` → `git.paloma.example`" | `remote set-url` (1 repo) or `url.<new>.insteadOf` (all repos) |
| "Give a server read-only access to one private repo" | SSH Deploy Key + `IdentitiesOnly=yes` |
| "Who changed this line or removed this function?" | `git log -S`, `git log -G`, `git log -L`, `git blame` |
| "Scan for leaked passwords before making a repo public" | `git grep` + checking `git log -p` history |

### When Should You Avoid Certain Commands?
* **`WARNING:` Never run `git rebase`, `git reset --hard`, or `git push --force` on any shared branch (`main`, `develop`, or any branch ArgoCD/Image Updater touches).** Rewriting history deletes or breaks commits pushed by teammates and automation.

---

## 3. How Does It Work? (The Mental Model)

Every question in Git reduces to **commits (immutable snapshots)** and **refs (pointers like `refs/heads/main`, `HEAD`, tags)**:
* Asking *"Is fix `5659574` in branch `origin/develop`?"* really asks: *"Is `5659574` an ancestor reachable by walking backwards from `origin/develop`'s tip?"* (`git merge-base --is-ancestor`).
* Asking *"What is in `develop` that `main` does not have yet?"* asks for the commit range `origin/main..origin/develop`.
* Conflict resolution compares **3 versions** of each file: the **common ancestor** (base), **ours** (the branch you checked out), and **theirs** (the branch being merged in).

---

## 4. Decision Tree

```text
What GitOps task are you facing?
│
├── Undo a broken commit on ~/manifests (main)?
│   ├── Already pushed to origin? ─────────────────► git revert <sha>   (or -m 1 for merge commits)
│   └── Still local (never pushed)? ───────────────► git reset --soft HEAD~1
│
├── Merge or promote code between branches?
│   ├── Whole branch (e.g. develop -> main) ───────► Backup branch → merge-tree dry run → merge in feature branch
│   ├── Single bugfix commit only ─────────────────► git cherry-pick -x <sha>
│   ├── Record branch merged, take ZERO changes ───► git merge -s ours <branch>
│   └── Merge normally, auto-win conflicts on ours ► git merge -X ours <branch>
│
├── Accidentally lost commits via reset --hard? ───► git reflog → git branch rescue <sha>
├── Prove if commit X is already in branch Y? ─────► git branch -a --contains <sha>
└── Git server domain/URL changed globally? ───────► git config --global url."git@new:".insteadOf "git@old:"
```

---

## 5. Tradeoff Analysis

| Operation | Brings Non-Conflicting Changes? | Conflict Behavior | Rewrites Commit SHAs? | Safe on Shared `main`/`develop`? | Real Estate Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `git merge` | **All** | You resolve manually | No (new merge commit) | **Yes** | `develop` → `main` in `pay_connector` |
| `git merge -X ours` | **All** | Auto-picks **ours** on conflicts only | No | **Yes** | `AP-Workshop5` |
| `git merge -s ours` | **None** (`HEAD` kept 100%) | N/A (ignores their tree) | No | **Yes** | `AP-Workshop1/2/4` |
| `git cherry-pick -x` | **One commit** | You resolve manually | Creates new SHA copy | **Yes** | Picking Alex's single fix |
| `git rebase` | All | You resolve per commit | **Yes (rewrites SHAs!)** | **NO (private only!)** | Replaying a personal feature branch |

---

## 6. Command Deep Dive

### 6.1 Proving Which Commit Is in Which Branch (Read-Only)

1. Always refresh remote refs first:
   ```bash
   git fetch origin
   ```
2. List every local and remote branch containing commit `5659574`:
   ```bash
   git branch -a --contains 5659574
   ```
3. Check mathematically if `5659574` is an ancestor of `origin/develop` (2 steps: `0` = yes, `1` = no):
   1. Run the check:
      ```bash
      git merge-base --is-ancestor 5659574 origin/develop
      ```
   2. Read the exit code:
      ```bash
      echo $?
      ```
4. Compare both directions between `main` and `develop`:
   ```bash
   git log --oneline origin/develop..origin/main
   ```
   ```bash
   git log --oneline origin/main..origin/develop
   ```
   *(Remember: `A..B` means "commits reachable from `B` that are **not** in `A`".)*
5. Read any file directly from an old commit without touching your working folder:
   ```bash
   git show 042e23c:service/pay-beta-provider/base/service.yaml
   ```

---

### 6.2 Safe Large Merge (`develop` → `main` Playbook)

Run each step cleanly in order and verify output before the next:

1. Fetch remote state:
   ```bash
   git fetch origin
   ```
2. Create a dated backup branch pointing at `origin/develop` (free undo bookmark):
   ```bash
   git branch develop-backup-sep26 origin/develop
   ```
3. Dry-run the merge **in memory** with `merge-tree` (Git >= 2.38; modifies nothing on disk! Exit `0` = clean, `1` = prints conflicted filenames):
   ```bash
   git merge-tree --write-tree --name-only origin/main origin/develop
   ```
4. Create a temporary merge branch off `origin/main` (never merge straight onto `main` locally—push and open a Merge Request):
   ```bash
   git switch -c merge-develop-into-main origin/main
   ```
5. Perform the merge:
   ```bash
   git merge origin/develop
   ```
6. Inspect state:
   ```bash
   git status
   ```

**If conflicts occur**:
1. List only conflicted (`Unmerged`) files:
   ```bash
   git diff --name-only --diff-filter=U
   ```
2. Either pick one side completely (`--ours` = current branch, `--theirs` = incoming branch), or edit conflict markers in `nano`:
   ```bash
   git checkout --ours internal/config/config.go
   ```
   ```bash
   git checkout --theirs internal/handler/purchase.go
   ```
3. Stage resolved files and finish (or abort anytime before committing with `git merge --abort`):
   ```bash
   git add internal/config/config.go internal/handler/purchase.go
   ```
   ```bash
   git merge --continue
   ```

---

### 6.3 `-s ours` vs. `-X ours` (Classic Exam Trap)

```bash
git merge -s ours AP-Workshop1
```
```bash
git merge -X ours AP-Workshop5
```
* **`-s ours`** (merge **Strategy**): Keeps your current branch's files **100% unchanged**. Even brand-new files from `AP-Workshop1` are ignored; Git only records a merge commit so history shows the branch was handled.
* **`-X ours`** (strategy **Option**): Performs a normal merge—new files and non-conflicting edits from `AP-Workshop5` **do** arrive—and only lines that conflict automatically choose `ours` (`HEAD`).

---

### 6.4 Promoting One Commit Only (`cherry-pick`, Dry-Run First)

1. Inspect what commit `3877c14` touched:
   ```bash
   git show --stat 3877c14
   ```
2. Dry-run the cherry-pick in memory (`--merge-base 3877c14^` simulates exact cherry-pick diff):
   ```bash
   git merge-tree --write-tree --merge-base 3877c14^ origin/main 3877c14
   ```
3. Create a branch from `origin/main` and cherry-pick with `-x` (adds `(cherry picked from commit ...)` to the commit message for auditability):
   ```bash
   git switch -c pick-blue-fix origin/main
   ```
   ```bash
   git cherry-pick -x 3877c14
   ```

---

### 6.5 Safe Production Rollbacks on `~/manifests` (`revert`)

1. Find the bad commit SHA:
   ```bash
   git log --oneline -5
   ```
2. Create a new commit that cleanly reverses only that commit:
   ```bash
   git revert 4fdb58e
   ```
   *(If the bad commit was a **merge commit**, tell Git which parent is the mainline branch with `-m 1`: `git revert -m 1 <merge-sha>`.)*
3. Push so ArgoCD syncs the reverted state:
   ```bash
   git push
   ```
* **Watch-out**: Never `git revert` an Image Updater tag bump thinking it pins the version—Image Updater will simply commit the newest tag again on its next poll! To pin a version, update `allowTags` or pause Image Updater (Lesson 0019).

---

### 6.6 Rescuing Lost Commits (`reflog`)

If a local `git reset --hard` wiped unpushed commits, `reflog` tracks every place your local `HEAD` pointed (kept ~90 days by default until `git gc`):
1. Read recent `HEAD` movements with timestamps:
   ```bash
   git reflog --date=iso -15
   ```
2. Attach a rescue branch to the lost commit (`HEAD@{3}` or its SHA):
   ```bash
   git branch rescue HEAD@{3}
   ```
3. Switch onto it and verify your files are back:
   ```bash
   git switch rescue
   ```

---

### 6.7 Stashing to Prove Before/After Renders (`stash -u`)

When editing `~/manifests` and proving your change did not break another overlay (like the `blue-production` byte-identical rule):
1. Temporarily set aside your uncommitted edits (including new untracked files with `-u`):
   ```bash
   git stash -u
   ```
2. Render the clean "before" state:
   ```bash
   k kustomize service/banking/overlays/production > /tmp/prod-before.yaml
   ```
3. Bring your edits back:
   ```bash
   git stash pop
   ```
4. Render "after" and compare:
   ```bash
   k kustomize service/banking/overlays/production > /tmp/prod-after.yaml
   ```
   ```bash
   diff /tmp/prod-before.yaml /tmp/prod-after.yaml
   ```

---

### 6.8 Working on Two Branches at Once (`worktree`)

Instead of stashing or making a second `git clone` to inspect `main` while working on another branch:
1. Create a linked working folder at `../perm-front-dev`:
   ```bash
   git worktree add ../perm-front-dev -b migrate-to-the-dev origin/main
   ```
2. Work inside `../perm-front-dev`, list worktrees (`git worktree list`), and remove cleanly when finished:
   ```bash
   git worktree remove ../perm-front-dev
   ```

---

### 6.9 Remote URLs & Domain Moves (`paloma` → `paloma`)

1. Change the remote URL for **one** repository (`<name>` is required—usually `origin`!):
   ```bash
   git remote -v
   ```
   ```bash
   git remote set-url origin git@git.paloma.example:mart/manifests.git
   ```
2. Rewrite an old domain **globally across every repo, Go module, and submodule** on your machine:
   ```bash
   git config --global url."git@git.paloma.example:".insteadOf "git@git.old.example:"
   ```
   ```bash
   git config --global --get-regexp url
   ```
   *(Later, remove the rewrite rule with `git config --global --unset url."git@git.paloma.example:".insteadOf`.)*

---

### 6.10 SSH Deploy Keys & `GIT_SSH_COMMAND`

A **deploy key** is an SSH key attached to **one single repository** (usually read-only), instead of your personal user account—ideal for production/scraper servers.

1. Generate an Ed25519 key dedicated to that server:
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/scraper_deploy_ed25519 -C scraper-deploy
   ```
2. Print the `.pub` key and paste it into GitHub/GitLab → Repo Settings → Deploy Keys:
   ```bash
   cat ~/.ssh/scraper_deploy_ed25519.pub
   ```
3. Test authentication (`-o IdentitiesOnly=yes` stops `ssh` from offering your personal key first!):
   ```bash
   ssh -T -i ~/.ssh/scraper_deploy_ed25519 -o IdentitiesOnly=yes git@github.com
   ```
4. Pull using that key once, or save it permanently inside that repository's `.git/config`:
   ```bash
   GIT_SSH_COMMAND='ssh -i ~/.ssh/scraper_deploy_ed25519 -o IdentitiesOnly=yes' git pull origin main
   ```
   ```bash
   git config core.sshCommand 'ssh -i ~/.ssh/scraper_deploy_ed25519 -o IdentitiesOnly=yes'
   ```

---

### 6.11 Code Archaeology & Pre-Public Secret Scans

1. Find when a string was added/removed (`-S`), regex changed in diffs (`-G`), or line history (`-L`):
   ```bash
   git log -S 'ReferenceType string' --oneline
   ```
   ```bash
   git log -G 'targetPort: 80[0-9]+' --oneline -- service/
   ```
   ```bash
   git log -L '/ReferenceType string/,+1:pkg/db/models/ledger.go'
   ```
   ```bash
   git blame -L 40,60 service/banking/base/deployment.yaml
   ```
   ```bash
   git log --follow --oneline -- service/banking/base/deployment.yaml
   ```
2. Scan tracked files **and** commit history before opening/sharing a repository:
   ```bash
   git grep -n -i 'password'
   ```
   ```bash
   git log -p | grep -i -m 5 password
   ```
   **Important**: Deleting a secret in a *new* commit leaves the old secret visible in Git history forever—always **rotate** any leaked credential immediately!

---

## 7. Output Line-by-Line & Reference Blocks

### 7.1 `git merge-tree --write-tree --name-only origin/main origin/develop` (Conflict Case)
```text
3f1c9e2a7b...                          ← Resulting tree object hash (ignore if exit 1)
internal/config/config.go              ← Files that WOULD conflict
internal/handler/purchase.go

Auto-merging internal/config/config.go
CONFLICT (content): Merge conflict in internal/config/config.go
```
Exit `0` prints only the tree ID (clean merge); exit `1` warns you which files conflict before touching your branch.

### 7.2 ArgoCD Image Updater Commit (`~/manifests` `main`)
```text
7276765 build: automatic update of production-mart-sales
```
Run `git show 7276765`:
```diff
-  newTag: latest-1b2c3d4e
+  newTag: latest-9f8e7d6c
```
Only `newTag:` inside `overlays/<env>/kustomization.yaml` should change—that commit *is* the automated deploy trigger.

### 7.3 Conflict Markers (`zdiff3` vs default)
```text
<<<<<<< HEAD                     ← ours (the branch you checked out)
	natsURL := "nats://nats.nats-system:4222"
=======
	natsURL := cfg.NATS.URL
>>>>>>> origin/develop           ← theirs (incoming branch)
```

### 7.4 Field-Level Reference Blocks (Git Config, Refs & Hooks)

```text
FIELD: merge.conflictStyle (git config)
TYPE: String
MEANING: Controls how Git displays 3-way merge conflict blocks inside files.
EXPECTED VALUES: "merge" (default: shows ours and theirs only) or "zdiff3" (also shows the common ancestor between `|||||||` and `=======`, trimming shared prefix/suffix lines).
EXAMPLE: git config --global merge.conflictStyle zdiff3
WHY IT EXISTS: Seeing only ours vs theirs hides *what the code looked like before either side edited it*, making it hard to tell who deleted vs added a line.
OPERATIONAL USE: Set once globally on your ops laptop before resolving multi-person `develop` → `main` merges.
OUTPUT INTERPRETATION: Conflict blocks show three sections: `<<<<<<< ours`, `||||||| base`, and `>>>>>>> theirs`.
TROUBLESHOOTING: Remember to delete all four marker lines (`<<<<<<<`, `|||||||`, `=======`, `>>>>>>>`) before `git add` + `git merge --continue`.
RELATED FIELDS: rerere.enabled, --ours, --theirs
```

```text
FIELD: url.<newBase>.insteadOf (git config)
TYPE: Map / String rule in ~/.gitconfig
MEANING: Transparently rewrites any Git remote URL starting with `<oldPrefix>` to `<newBase>` across all Git operations and Go/submodule fetches.
EXPECTED VALUES: Any valid SSH or HTTPS URL prefix pair.
EXAMPLE: git config --global url."git@git.paloma.example:".insteadOf "git@git.old.example:"
WHY IT EXISTS: During infrastructure or domain migrations (like `paloma` → `paloma`), updating dozens of clones, CI scripts, and nested submodules individually is error-prone.
OPERATIONAL USE: Set globally during domain migrations, then audit with `git config --global --get-regexp url`.
OUTPUT INTERPRETATION: Running `git fetch` against a repo whose `.git/config` still says `git.old.example` quietly connects to `git.paloma.example`.
TROUBLESHOOTING: If a tool fails trying to connect to the old host, run `git remote -v` and `git config --global --get-regexp url` to check for typos or trailing colons/slashes.
RELATED FIELDS: git remote set-url, core.sshCommand
```

```text
FIELD: core.sshCommand (git config)
TYPE: String (shell command invoked by Git for SSH remotes)
MEANING: Overrides the SSH client command and flags Git uses when talking to `origin` in a specific repository.
EXPECTED VALUES: Usually `'ssh -i <private-key-path> -o IdentitiesOnly=yes'`.
EXAMPLE: git config core.sshCommand 'ssh -i ~/.ssh/scraper_deploy_ed25519 -o IdentitiesOnly=yes'
WHY IT EXISTS: Eliminates typing `GIT_SSH_COMMAND=...` before every `git pull` on servers using per-repo deploy keys.
OPERATIONAL USE: Configured once inside `/home/you/shop_scraper/.git/config` on Swarm/scraper servers.
OUTPUT INTERPRETATION: `git pull` authenticates exclusively with the configured deploy key without failing on personal keys loaded in `ssh-agent`.
TROUBLESHOOTING: If `git pull` says `Repository not found` even though the deploy key is installed on GitHub/GitLab, verify `-o IdentitiesOnly=yes` is present.
RELATED FIELDS: GIT_SSH_COMMAND, ~/.ssh/config
```

```text
FIELD: .git/HEAD & refs/heads/* (Git Symbolic Reference)
TYPE: File / Reference Pointer
MEANING: `HEAD` points to your active branch ref (`ref: refs/heads/main`) or directly to a raw commit SHA (`detached HEAD`).
EXPECTED VALUES: Symbolic branch reference during normal work; 40-character SHA when checking out a tag/commit directly.
EXAMPLE: cat .git/HEAD  →  ref: refs/heads/main
WHY IT EXISTS: Git branches are lightweight 41-byte pointers to commits, making branching, rescue (`git branch rescue HEAD@{3}`), and `reflog` instant.
OPERATIONAL USE: Inspected via `git status` or `git reflog` when recovering lost commits or fixing detached HEAD states.
OUTPUT INTERPRETATION: `HEAD detached at <sha>` means new commits will not belong to any branch unless you run `git switch -c <branch>` first.
TROUBLESHOOTING: If you committed while detached and switched away, recover that commit immediately from `git reflog`.
RELATED FIELDS: .git/logs/HEAD (reflog), git switch -c
```

```text
FIELD: .git/hooks/pre-commit & .git/hooks/pre-push (Client-Side Git Hooks)
TYPE: Executable Shell Scripts (local, not committed unless managed via core.hooksPath)
MEANING: Scripts Git runs automatically before creating a commit (`pre-commit`) or pushing (`pre-push`) to block bad YAML, secrets, or unrendered manifests.
EXPECTED VALUES: Executable file (`chmod +x`) exiting `0` (allow) or non-zero (abort commit/push).
EXAMPLE: A pre-commit hook running `git diff --cached | grep -i CONSUL_TOKEN` or `k kustomize` validation before committing to `~/manifests`.
WHY IT EXISTS: Catches accidental plaintext secrets, broken YAML syntax, or missing `kustomization.yaml` entries on your laptop *before* they reach `main` and break ArgoCD.
OPERATIONAL USE: Set `git config core.hooksPath <dir>` if sharing repo-level hooks cleanly across workstations.
OUTPUT INTERPRETATION: Non-zero exit blocks the commit and prints the hook's warning; `--no-verify` bypasses client hooks in emergencies.
TROUBLESHOOTING: If a hook is ignored, verify it has execute permission (`chmod +x .git/hooks/pre-commit`) and check `git config core.hooksPath`.
RELATED FIELDS: core.hooksPath, git grep
```

---

## 8. What Can You Change? (Customization)

| Setting | Command | Why & Blast Radius |
| :--- | :--- | :--- |
| Default editor | `git config --global core.editor nano` | Opens `revert` / merge commit messages in `nano` instead of `vi`. |
| Safe pull default | `git config --global pull.ff only` | Refuses surprise merge commits on `git pull`; forces explicit `pull --rebase` or `merge`. |
| Remember conflict fixes | `git config --global rerere.enabled true` | Auto-replays earlier conflict resolutions on repeated merges. |
| 3-way conflict markers | `git config --global merge.conflictStyle zdiff3` | Shows common ancestor inside conflicts so you see *why* two branches diverged. |
| Per-repo deploy key | `git config core.sshCommand '...'` | Persistent deploy key per repo without environment variables. |
| Global URL rewrite | `url.<new>.insteadOf <old>` | Rewrites legacy domain URLs across all repos on the laptop/server. |

---

## 9. Troubleshooting Common Problems

### Scenario 1: `rejected (fetch first)` When Pushing to `~/manifests` `main`
1. **Symptom**: `git push` fails because remote `main` moved ahead while you edited locally.
2. **Hypothesis**: ArgoCD Image Updater pushed an automated tag commit (`build: automatic update...`) after your last `git pull`.
3. **Fix**: Rebase your unpushed local commit cleanly on top of the updater commit (safe because your commit is **not** pushed yet!):
   1. `git pull --rebase`
   2. `git push`
   *(Never run `git push --force`—that erases Image Updater's tag commit!)*

### Scenario 2: `ERROR: Repository not found` Even With the Deploy Key Installed
1. **Symptom**: `git pull` on a scraper server fails, though the `.pub` deploy key is added on GitHub/GitLab.
2. **Hypothesis**: `ssh` offered your personal SSH key (or `ssh-agent` key) first; GitHub matched that key to an account lacking access to that repo and immediately returned `Repository not found`.
3. **Test**: `ssh -T -i ~/.ssh/scraper_deploy_ed25519 -o IdentitiesOnly=yes git@github.com`.
4. **Fix**: Save `git config core.sshCommand 'ssh -i ~/.ssh/scraper_deploy_ed25519 -o IdentitiesOnly=yes'`.

### Scenario 3: "My Fix Is in `develop`, Why Didn't Production Deploy It?"
1. **Gather**: Run `git branch -a --contains <sha>` → prints only `origin/develop` (not `origin/main`).
2. **Cause**: Production ArgoCD Applications track `targetRevision: main`; only lab/sandbox tracks `develop`.
3. **Fix**: Merge or `cherry-pick -x <sha>` into `main` via MR.

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) |
| :--- | :--- |
| `fatal: refusing to merge unrelated histories` | Wrong repo/remote; check `git remote -v` |
| `HEAD detached at <sha>` | You checked out a tag/SHA directly → `git switch -c my-branch` before committing |
| `Your branch and 'origin/main' have diverged` | Remote moved ahead → `git pull --rebase` for local-only commits |
| `Permission denied (publickey)` | Wrong key/username → `ssh -vT git@<host>` |
| `CONFLICT (modify/delete)` | One branch edited a file the other deleted → `git add` (keep) or `git rm` (delete) |

---

## 9a. AI → Human Translator

### 9a.1 Checking Whether a Fix Exists in `develop`
**AI command (for reading, not typing):**
```bash
git cat-file -t 042e23c 2>&1; git log --oneline -1 042e23c 2>&1; git show 042e23c:service/pay-beta-provider/base/service.yaml 2>&1 | grep -i targetPort; git merge-base --is-ancestor 5659574 042e23c && echo "fix IS in develop" || echo "fix NOT in develop"; git log --oneline 042e23c..5659574 2>&1
```
**Piece-by-piece breakdown**: ① Verify object type (`;`). ② Print commit subject (`;`). ③ Inspect `targetPort` at that commit (`;`). ④ Check ancestry with `&&`/`||` (`;`). ⑤ Print missing commits.
**Human version (2 clean commands):**
1. See every branch containing commit `5659574`:
   ```bash
   git branch -a --contains 5659574
   ```
2. Read the file on `origin/develop` directly:
   ```bash
   git show origin/develop:service/pay-beta-provider/base/service.yaml | grep targetPort
   ```

### 9a.2 One-Line Stash + Kustomize Render + Pop Chain
**AI command (for reading, not typing):**
```bash
git stash -u -q && kubectl kustomize service/banking/overlays/production > /tmp/prod-before.yaml 2>&1; echo "before-exit=$?"; git stash pop -q && echo "restored"; git status --short
```
**Human version**: Follow §6.7—five separate numbered commands so you verify each step succeeds before moving to the next.

### 9a.3 Branch + Status + Recent Log + Stash Chain
**AI command (for reading, not typing):**
```bash
cd ~/manifests && git branch --show-current && git status --short && git log --oneline -3 && git stash list | head
```
**Human version (`git status` already prints the current branch name!):**
1. Enter `~/manifests`:
   ```bash
   cd ~/manifests
   ```
2. Check branch and modified files:
   ```bash
   git status
   ```
3. View last 3 commits:
   ```bash
   git log --oneline -3
   ```

### 9a.4 Reflog + Formatted Commit Search
**AI command (for reading, not typing):**
```bash
git reflog --date=iso -8 | cat; git log --all --format='%h %ci %s' --since=2026-09-19 | grep -iE "cancel|merge branch" | head
```
**Human version (2 commands):**
1. Read recent reflog:
   ```bash
   git reflog -8
   ```
2. Search commits since Sept 19:
   ```bash
   git log --all --oneline --since=2026-09-19 | grep -i cancel
   ```

---

## 10. Key Callouts & Exam Alerts

### ⚠️ Exam Alert
* **`-s ours` ≠ `-X ours`**: `-s ours` is a merge **strategy** that ignores 100% of the other branch's changes (even new files). `-X ours` is a **strategy option** that merges normally and picks `ours` only on conflicting lines.
* `A..B` = commits in `B` that are **not** in `A`. `A...B` = commits in either `A` or `B`, **not** in both (symmetric difference).
* Reverting a merge commit requires `-m 1` (`git revert -m 1 <merge-sha>`) so Git knows which parent is the mainline.

### 🧠 Retrieval Practice
1. Which single command lists every local and remote branch that contains commit `5659574`?
2. Why is `git revert` the safe rollback on `~/manifests` `main`, while `git reset --hard` + `git push --force` is destructive?
3. What does `-o IdentitiesOnly=yes` fix when pulling with a server deploy key?

### ⚡ Common Mistake
* Merging a huge `develop` branch directly on `main` without a backup branch or `merge-tree` dry run.
* Running `git push --force` on `~/manifests` `main`—erases Image Updater's tag commits and silently rolls production services back!
* Deleting a leaked password in a new commit and assuming it is safe—the old commit in Git history still exposes it. Always rotate the secret.

### 📋 Key Concept
* **On shared branches (`main`, `develop`), only add history—never rewrite it.** `merge`, `revert`, and `cherry-pick` add commits safely; `rebase`, `reset --hard`, and `push --force` rewrite history. In GitOps, ArgoCD and Image Updater are teammates sharing `main` with you.

### 💡 Pro Tip
* `git merge-tree --write-tree` previews scary merges in 1 second with zero changes to your working tree.
* `git show <sha>:<path>` lets you read any historical version of a manifest without checking out an old commit.

### 🔬 Hands-On Exercise (In `~/manifests`, 100% Read-Only)
1. Refresh remote branch state:
   ```bash
   cd ~/manifests
   ```
   ```bash
   git fetch origin
   ```
2. Check commits on `origin/main` that your current local branch does not have yet:
   ```bash
   git log --oneline HEAD..origin/main
   ```
3. View recent Image Updater automated deploy commits:
   ```bash
   git log --oneline -20 | grep automatic
   ```
4. Inspect one automated commit (replace SHA with one from step 3):
   ```bash
   git show 7276765
   ```
5. Inspect the commit history of banking's production overlay and the delete patch:
   ```bash
   git log --oneline -- service/banking/overlays/production/
   ```
   ```bash
   git log --oneline -- service/banking/overlays/production/delete-consumer-sales-profit.yaml
   ```

---

## 11. Cheat Sheet

| Goal | Human-Way Command |
| :--- | :--- |
| Which branches contain commit X? | `git branch -a --contains X` |
| Is X an ancestor of Y? (2 steps) | `1. git merge-base --is-ancestor X Y` → `2. echo $?` |
| Commits in B not yet in A | `git log --oneline A..B` |
| Read file at specific commit | `git show SHA:path/to/file` |
| Backup branch before merge | `git branch backup-name origin/develop` |
| In-memory merge dry run | `git merge-tree --write-tree --name-only A B` |
| List conflicted files | `git diff --name-only --diff-filter=U` |
| Pick one side during conflict | `git checkout --ours FILE` / `--theirs FILE` |
| Abort a merge / cherry-pick | `git merge --abort` / `git cherry-pick --abort` |
| Promote 1 commit with audit note | `git cherry-pick -x SHA` |
| Safe rollback on pushed branch | `git revert SHA` (`-m 1` for merge commits) |
| Recover lost local commits | `git reflog -15` → `git branch rescue SHA` |
| Second checkout simultaneously | `git worktree add ../dir -b BR origin/main` |
| Change remote URL (1 repo) | `git remote set-url origin NEW_URL` |
| Rewrite domain globally | `git config --global url.NEW.insteadOf OLD` |
| Use dedicated deploy key | `GIT_SSH_COMMAND='ssh -i KEY -o IdentitiesOnly=yes' git pull` |
| Find commit adding/removing string | `git log -S 'text' --oneline` |
| Find history of line range | `git log -L '/regex/,+1:file'` |
| Scan tracked files for secrets | `git grep -n -i password` |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check
1. Explain **why** running `git revert <bad-sha>` is safe on `~/manifests` `main` while `git reset --hard` + `git push --force` breaks production deployments.
2. What is the difference between `git log origin/main..origin/develop` and `git log origin/develop..origin/main`?
3. Why does deleting a leaked token in a new commit **not** make a public Git repository safe?

### B. Command Practice (Predict Before Running!)
Predict the outcome **before** checking the Answer Key:
1. Branch `feature` adds a brand-new file `metrics.yaml` and edits line 10 of `service.yaml` (which `main` also edited differently). You stand on `main` and run:
   - Command 1: `git merge -s ours feature` → Does `metrics.yaml` appear in `main`?
   - Command 2: `git merge -X ours feature` → Does `metrics.yaml` appear in `main`, and which version of `service.yaml` line 10 wins?
2. You run `git merge-tree --write-tree --name-only origin/main origin/develop` and it exits `1` printing `service/banking/base/service.yaml`. Did it modify your working directory or create a merge commit?

### C. Output Reading
Read this real `git show` output on `~/manifests`:
```diff
commit 7276765
Author: ArgoCD Image Updater
    build: automatic update of production-mart-sales

diff --git a/service/sales/overlays/production/kustomization.yaml b/service/sales/overlays/production/kustomization.yaml
-  newTag: latest-1b2c3d4e
+  newTag: latest-9f8e7d6c
```
1. Who created this commit, and what happens if you run `git revert 7276765` while Image Updater is still enabled?
2. If `latest-9f8e7d6c` broke production, how do you stop Image Updater from automatically pushing `latest-9f8e7d6c` again?

### D. Troubleshooting Scenario
**Symptom**: You push a fix to `~/manifests` `main` and get `! [rejected] main -> main (fetch first)`. Meanwhile, a colleague suggests `git push --force` to overwrite remote `main`.
* **Hint 1**: Who else pushes commits directly to `~/manifests` `main`?
* **Hint 2**: Your local commit is **not pushed yet**. Which safe pull command puts your commit neatly on top of the remote commit?

### E. Practical Challenge
Before opening a Merge Request from `origin/develop` to `origin/main` in `~/pay_connector`, write the 4 numbered human-way steps to:
1. Update remotes (`fetch`).
2. Bookmark `origin/develop` with a dated backup branch.
3. Dry-run the merge in memory without changing files (`merge-tree`).
4. Start the merge on a dedicated branch off `origin/main` (not directly on `main`).

### F. Competency Checklist
Before moving to Lesson 0017, verify you can:
- [ ] Prove whether a commit exists in `main` or `develop` using `git branch -a --contains` and `merge-base --is-ancestor`.
- [ ] Dry-run merges with `git merge-tree --write-tree` and explain `-s ours` vs `-X ours`.
- [ ] Roll back shared GitOps branches using `git revert` (and `-m 1` for merge commits) instead of `reset --hard` + `--force`.
- [ ] Recover lost local commits with `git reflog` + `git branch rescue`.
- [ ] Configure global URL rewrites (`insteadOf`) and repository-specific deploy keys (`IdentitiesOnly=yes`).

---

### Multiple-Choice Assessment

#### Question 1
You want `AP-Workshop5`'s new `src/` folder brought into `main`, but wherever lines conflict, `main` must win automatically. Which command does this?
* A) `git merge -s ours AP-Workshop5`
* B) `git merge -X ours AP-Workshop5`
* C) `git rebase AP-Workshop5`
* D) `git cherry-pick AP-Workshop5`

#### Question 2
A commit you pushed to `~/manifests` `main` broke production. ArgoCD Image Updater has already pushed 3 tag commits after yours. What is the correct rollback?
* A) `git reset --hard <before-bad-commit>` followed by `git push --force`
* B) `git revert <bad-sha>` followed by `git push`
* C) Delete the ArgoCD Application
* D) Run `k rollout undo` on every Deployment

#### Question 3
`git pull` on a scraper server fails with `ERROR: Repository not found`, even though the server's deploy key is added to the private repository on GitHub. What is the most likely cause?
* A) GitHub is experiencing an outage
* B) `ssh` offered your personal/default SSH key first, and GitHub matched it to an account without access to that repo
* C) Deploy keys cannot access private repositories
* D) You must switch the remote from SSH to HTTPS

---

## Answer Key

### Section A — Knowledge Check
1. `git revert` creates a new commit that reverses only the targeted commit, leaving all subsequent commits (like Image Updater tag updates) intact. `reset --hard` + `push --force` rewrites history and deletes every commit pushed since the reset point.
2. `origin/main..origin/develop` lists commits in `develop` not yet in `main` (what a `develop -> main` merge would bring in). `origin/develop..origin/main` lists commits in `main` not yet in `develop`.
3. Every old commit remains readable inside Git history (`git log -p`). Anyone who clones or fetches history can still read the secret—so you must **rotate** the secret immediately.

### Section B — Command Practice
1. - Command 1 (`-s ours`): **No**, `metrics.yaml` does **not** appear; `main`'s tree is kept 100% unchanged.
   - Command 2 (`-X ours`): **Yes**, `metrics.yaml` **does** arrive (non-conflicting addition), and line 10 of `service.yaml` automatically keeps `main`'s (`ours`) version.
2. **Neither!** `git merge-tree --write-tree` runs completely in memory inside Git's object database and never touches your working tree or current branch.

### Section C — Output Reading
1. Created by **ArgoCD Image Updater**. Reverting `7276765` only temporarily puts `latest-1b2c3d4e` back—on the next Image Updater poll, it will detect `latest-9f8e7d6c` is still the newest matching tag and commit it again!
2. Tighten `allowTags` / `ignoreTags` on the `ImageUpdater` CR (or pause the updater) before reverting or setting the desired `newTag` in `kustomization.yaml`.

### Section D — Troubleshooting Scenario
* **Why rejected**: ArgoCD Image Updater pushed a tag commit to `main` while you were editing.
* **Safe fix**: Run `git pull --rebase` (which safely places your unpushed local commit on top of the Image Updater commit), then `git push`.

### Section E — Practical Challenge
1. `git fetch origin`
2. `git branch develop-backup-sep26 origin/develop`
3. `git merge-tree --write-tree --name-only origin/main origin/develop`
4. `git switch -c merge-develop-into-main origin/main` (then `git merge origin/develop`).

### Multiple-Choice Assessment Answers
* **Question 1 — Correct: B**
  * **Why B is right**: `-X ours` performs a normal merge (bringing in the new `src/` folder) while resolving conflicting hunks in favor of `main` (`HEAD`).
  * **Why A is wrong**: `-s ours` discards 100% of `AP-Workshop5`'s changes, so `src/` never arrives.
  * **Why C is wrong**: Rewrites `main`'s history onto `AP-Workshop5`, which is backwards and unsafe on shared branches.
  * **Why D is wrong**: `cherry-pick` applies only the single tip commit of `AP-Workshop5`, not the entire branch's commits.
* **Question 2 — Correct: B**
  * **Why B is right**: `git revert` appends a corrective commit undoing only your bad change while preserving all 3 Image Updater commits; ArgoCD then syncs safely.
  * **Why A is wrong**: Force-pushing deletes those 3 Image Updater tag commits, unexpectedly rolling other services back to older tags.
  * **Why C is wrong**: With `prune: true` and cascade finalizers, deleting an ArgoCD Application can wipe live cluster resources!
  * **Why D is wrong**: ArgoCD `selfHeal` reverts `rollout undo` back to Git's broken manifest within minutes.
* **Question 3 — Correct: B**
  * **Why B is right**: SSH tries keys in order; if a personal/agent key authenticates first to an account lacking repo access, GitHub returns `Repository not found`. Fix with `-i KEY -o IdentitiesOnly=yes` (or `git config core.sshCommand`).
  * **Why A is wrong**: A GitHub outage produces a timeout or TLS/5xx error, not `Repository not found`.
  * **Why C is wrong**: Read-only access to private repositories is the primary purpose of deploy keys.
  * **Why D is wrong**: SSH works properly once `IdentitiesOnly=yes` enforces the deploy key.
