# Lesson 0021: git — From Zero to Safe Teamwork

---

## Before you start

**What you will be able to do after this lesson**

* Save your work in small steps, and go back when something goes wrong.
* Try an idea in a branch without disturbing anybody.
* Work with other people (and robots) on the same files.
* Undo a mistake, also when everybody has already received it.
* Find commits that seem to be lost.

**Read these lessons first**

* Lesson 0001. There you made your first commit.
* Lesson 0002 (terminal, files and folders).
* Lesson 0014 (GitOps) helps to understand why Git is so important for operations. You can read this lesson without it.

This lesson begins with Git from zero. If you have forgotten Lesson 0001, that is no problem.

**What you need**: a terminal with Git. Check the version with `git --version`. Only Step 53 and the exercises with `git merge-tree` need version 2.38 or newer. With an older version, skip those. Everything else works. You do not need an account anywhere and no internet. You will play a whole team on your own laptop.

On Windows, use a WSL terminal. On macOS, all commands work in the normal Terminal.

**How to read this lesson.** Here is a plan:

1. **First sitting (Git from zero):** Sections 1, 2, 3.1 and 3.2. Then do 6.1 and 6.2.
2. **Second sitting (a team):** Sections 3.3 and 3.4. Then do 6.3 and 6.4.
3. **Third sitting (undo):** Section 3.5. Then do 6.5 and 6.6.
4. **Fourth sitting (the tools of a pro):** Sections 3.6, 5.3 and 5.4. Then do 6.7 to 6.9, the stories in Section 9, and the exercises.

You may skip Section 6.10, Section 9a and everything marked "🔎 Going deeper" on the first read.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Repository** (repo) | A folder whose history Git remembers. |
| **Commit** | One saved step in this history, with a message. |
| **SHA** (also *hash*) | The unique name of a commit, for example `3f2a9c1`. |
| **Branch** | A line of work with its own name. |
| **HEAD** | "You are here": the commit that you are working on. |
| **Merge** | Bring two lines of work together. |
| **Conflict** | Two people changed the same lines, and Git asks you to decide. |
| **Remote** | A copy of the repository in another place, usually on a server. |
| **origin** | The usual name for the main remote. |
| **Push / pull** | Send your commits there / get new commits from there. |
| **Revert** | Undo a commit by adding a new, opposite commit. |
| **Review** | Another person reads your change before it is merged. |
| **Merge request** (GitLab) / **pull request** (GitHub) | A question to your team: "May I merge this?" |

---

## 1. What Is It?

Do you know files like these?

```text
report.doc
report-new.doc
report-new-final.doc
report-new-final-REALLY-final.doc
```

Everybody has made such a folder. Which file is the right one? What is different between them? Who changed it, and why? Nobody knows.

**Git solves this.** There is only one file with one name. Git keeps a **logbook** next to it. Whenever you say "save this step", Git writes a new entry: what changed, who did it, when, and why. You can read every old entry, and you can bring every old version back.

A useful picture is the logbook of a ship. The captain never tears out a page. If yesterday's entry was wrong, they write a new one: "Correction to yesterday". So everybody can trust the book. Remember this picture. It explains the most important rule of the lesson.

**Why does Git matter so much in DevOps?** With GitOps (Lesson 0014), the files in Git describe your running system. A robot (ArgoCD) reads them and changes the cluster. So a commit is not only a note. **It is an order.** If you can use Git calmly, you can change a production system calmly. And you can undo the change.

---

## 2. Why Do We Use It?

**Without Git**, three people work on the same settings file. One sends it by email. Another one changes an older copy. In the evening, somebody's work has disappeared. Nobody can say when the website broke, because nobody knows what changed.

**With Git:**

| Question | Without Git | With Git |
| :--- | :--- | :--- |
| What changed yesterday? | Ask everybody | `git log` |
| Who changed this line, and why? | Nobody knows | `git blame` |
| How do we go back? | Look for an old copy | `git revert` |
| Can two people work at the same time? | Yes, with tears | Yes, with branches |
| Is the correction already in production? | "I think so" | `git branch --contains` |

**When is Git the wrong tool?**

* **For passwords and keys.** Everybody who has the repository can read them, forever, also in old commits.
* **For very large files**, such as videos or database dumps. Git keeps every version, so the repository becomes huge.

---

## 3. How Does It Work?

### 3.1 Three places

Think of sending a parcel.

```text
   your desk                the open box              the closed parcel
  (working folder)        (staging area)               (commit)

  you edit files   ──git add──►  you choose   ──git commit──►  saved in the
                                 what goes in                  logbook forever
```

1. **The working folder** is your desk. You change files here. Git sees it, but it saves nothing.
2. **The staging area** is the open box. With `git add`, you put a change into the box.
3. **The commit** closes the box and puts a label on it, the message. Now it is in the logbook.

Why the box in the middle? You may have changed five files, but only two of them belong together. You put these two into the box, and you write one clear message.

`git status` tells you at any time what lies on the desk and what is in the box. It is the most useful command of all. It never changes anything.

### 3.2 Commits and branches

Each commit knows the one before it, its *parent*. So the commits form a chain:

```text
A ── B ── C        ← main
```

A **branch** is only a name tag that hangs on one commit. Here, the tag `main` hangs on `C`. When you make a new commit, the tag moves on.

With a second tag, you get a second line of work:

```text
A ── B ── C            ← main
           \
            D ── E     ← add-memory
```

You can try something in `add-memory`, and `main` does not notice it. If the idea is good, you **merge** it: `main` gets `D` and `E` too. If it is bad, you delete the name tag.

**HEAD** is the sign "you are here". It tells you on which branch you work at the moment.

**Now try it.** Do 6.1 and 6.2. You save your first steps and use a branch.

### 3.3 Your copy and the shared copy

In a team, there is one shared copy on a server, for example on GitLab. Git calls it a **remote**, and its usual name is `origin`. Everybody has a complete copy on their own laptop.

```text
  your laptop  ──push──►   shared copy   ◄──push──  a colleague
               ◄──pull──    (origin)     ──pull──►
```

* `git push` sends your new commits to the shared copy.
* `git fetch` gets the news, but does not touch your files.
* `git pull` gets the news **and** brings it into your branch. It is `fetch` plus `merge`.

Your laptop also remembers where the shared copy was when you last asked. It calls this `origin/main`. So `main` is *your* tag, and `origin/main` is your last knowledge of *their* tag.

What if both sides have new commits? Then Git refuses your push: `rejected (fetch first)`. This is not an error. It is polite: "Somebody was here before you. Look at their work first." You pull, and then you push again.

### 3.4 What is a conflict?

Two people change *different* lines of a file: Git puts both changes together without a question.

Two people change the *same* line: Git cannot know who is right. It stops and shows you both versions. This is a **conflict**. It sounds like a fight, but it is only a question. You choose, you save, and you continue.

To decide, Git looks at three versions of the file: the last common one, yours and theirs.

**Now try it.** In 6.3 and 6.4, you play two people, and you solve a real conflict.

### 3.5 Two ways to undo

This is the most important part of the lesson. Remember the logbook.

* **`git revert`** writes a new page: "Correction to page 7". Nothing disappears.
* **`git reset`** moves your name tag back, as if the last pages did not exist. That is tearing out pages.

Tearing out a page is fine **while nobody else has seen it**. After you have pushed, others have copies. Then their logbooks and yours tell different stories.

```mermaid
flowchart LR
    M1["1: good"] --> M2["2: your mistake"]
    M2 --> M3["3: work of somebody else"]
    M3 --> Q{"How do you undo 2?"}
    Q -->|"git revert"| R["4: the opposite of 2. Work 3 is still there"]
    Q -->|"git reset and push --force"| BAD["Back to 1. Work 3 is lost too!"]
```

In words: your mistake is commit 2. After it, somebody else has added commit 3. With `revert`, you add commit 4, which takes back only your mistake. With `reset` and a forced push, the shared copy jumps back to commit 1. The work of the other person disappears.

> **The golden rule: on a shared branch, only add. Never rewrite.**
>
> `commit`, `merge`, `revert` and `cherry-pick` add something. `reset`, `rebase` and `push --force` rewrite. Use the second group only for commits that are still private.

In GitOps, this rule is even stricter. A robot, the ArgoCD Image Updater, also writes commits into the shared branch: "use the new image". If you force your version, you delete its commits, and ArgoCD puts *old* programs back into production.

The robot has one more habit that you should know. It always wants the *newest* image. So if you revert its commit, it writes the same new tag again a few minutes later. To go back for longer, first repair the program, or tell the robot not to use this image.

And a detail for later: a *merge commit* has two parents, one from each branch. If you want to revert it, Git must know which side is the main one. `-m 1` means "the first parent". This is usually the branch into which you merged: `git revert -m 1 <SHA>`.

**Now try it.** In 6.5 and 6.6, you undo a shared mistake, and you rescue a lost commit.

### 3.6 Is this commit in that branch?

Many questions in daily work are really this one question. "Is the correction already in production?" means: "Can I reach this commit if I start at the tag `main` and walk back, parent by parent?"

Two short forms help:

* `main..develop` means: "commits that are in `develop`, but **not** in `main`". Read it as "what is new, when I go from `main` to `develop`?"
* `HEAD~1` means: "one commit before the current one". `HEAD~2` is two before.

And sometimes you want only *one* commit from another branch. **Cherry-pick** copies it. The name fits: you take one cherry, not the whole tree. The copy has the same content, but a new SHA.

**Now try it.** Do 6.7 to 6.9.

---

## 4. Decision Tree

```text
What do you want?
│
├── To know where I am ............................ git status
│
├── To undo something
│   ├── A change that I have not committed ........ git restore FILE   (the change is lost!)
│   ├── My last commit, NOT pushed yet ............ git reset --soft HEAD~1
│   ├── A commit that is already pushed ........... git revert SHA
│   └── I deleted commits by accident ............. git reflog, then git branch rescue SHA
│
├── To bring work together
│   ├── A whole branch ............................ git merge BRANCH
│   ├── Only one commit ........................... git cherry-pick -x SHA
│   └── First see if it will cause conflicts ...... git merge-tree --write-tree A B
│
├── My push was rejected .......................... git pull --rebase, then git push
│
└── To ask the history
    ├── In which branches is this commit? ......... git branch -a --contains SHA
    ├── What is in B, but not in A? ............... git log --oneline A..B
    └── Who changed this text? .................... git log -S 'text' --oneline
```

The branch "undo" is the one that you will need most often. Ask yourself one question first: **have I already pushed it?**

---

## 5. Tradeoffs

### 5.1 Ways to bring work together

| | What arrives | Changes old commits? | Safe on a shared branch? |
| :--- | :--- | :--- | :--- |
| `git merge` | Everything from the other branch | No | Yes |
| `git cherry-pick -x` | One commit, as a copy | No | Yes |
| `git rebase` | Everything, but your own commits are written again | **Yes** | **No.** Only for your private commits |

### 5.2 `revert` or `reset`?

| | `git revert` | `git reset` |
| :--- | :--- | :--- |
| **What it does** | Adds an opposite commit | Moves your branch back |
| **History** | Complete | Shorter |
| **After a push** | Correct | Dangerous |
| **Before a push** | Works too | Clean and quick |

### 5.3 Small commits or large ones?

Small commits with clear messages are better. "Raise memory of mart-sales to 512Mi" can be reverted alone. "Various changes" cannot. The price is a little more typing.

**One commit does one thing, and so does one merge request.** Suppose that you add a new feature, repair a bug and rename some files on the way. Make three merge requests. Each one is easy to read, and each one can be taken back alone. There is another gain: if you cannot describe the change in one sentence, your plan is not clear yet.

**What does a good message look like?** The first line is a short title, about 50 characters. Then comes an empty line, and then a few sentences: *what* changes and *why*. The *how* is in the change itself, so you do not need to repeat it.

```text
Raise memory of shop-api to 512Mi

The Pod was killed three times on Monday evening (OOMKilled).
The highest use in the last 30 days was 410Mi.
Ticket: SHOP-218
```

In two years, somebody asks `git blame` why this number is there. Your message is the answer, and that somebody may be you.

**Nobody works tidily from the start.** Your first commits may be called "try", "again" and "now really". That is normal. Tidy them up *before* you share them. The command `git commit --amend` adds your newest change to the last commit and lets you write a better message. On GitLab and GitHub, the option "squash" melts all commits of a merge request into one. After the push, do not amend a commit any more, because it changes the commit.

**What stays out of the repository?** Write a `.gitignore` file at the very beginning. It names files that Git must not look at: passwords and keys, Terraform state, results of a build, downloaded libraries. It is easy on the first day. Later, a secret is already in the history, and then you must replace the secret.

### 5.4 How careful should a team be?

**Let another person look.** Whoever wrote a change sees what they *meant*, and not what is there. A second person sees the mistake, and also learns how this part works. There are three ways:

| Way | Good for |
| :--- | :--- |
| A merge request with comments | Nearly everything |
| Two people at one keyboard (**pair programming**) | Difficult parts, and learning |
| A meeting that goes through the code line by line | The few parts where a mistake is terrible |

Agree on what the reader looks for: Is it correct? Is it safe? Can I understand it? Leave spaces and commas to a machine. A program that corrects the layout ends many useless discussions. Such quick checks can already run on your laptop before each commit. Git calls this a **pre-commit hook**. The pipeline must repeat them, because a hook on a laptop can be skipped.

**Protect the main branch.** On GitLab and GitHub you can set: nobody pushes directly to `main`; every change needs a merge request, an approval by somebody else and a green pipeline. With GitOps, this rule is the door to your production.

> 🔎 **Going deeper (optional, skip on first read): who really wrote this commit?**
>
> The name in a commit is only a text. You set it yourself with `git config user.name`, and Git does not check it. So anybody could write a commit in your name. A **signed commit** closes this gap. You sign it with your private key, and the server shows a mark such as "Verified" if the signature fits your public key. Lesson 0037 explains how a signature works. Some teams demand signed commits on `main`.

---

## 6. Commands, Step by Step

### 6.1 Git from zero: save your steps

**Step 1.** Tell Git who you are, if you have never done it on this computer. Any name and email are fine.

```bash
git config --global user.name "Sam Learner"
```

```bash
git config --global user.email "sam@example.com"
```

**Step 2.** Choose an easy editor. Sometimes Git opens one for a message.

```bash
git config --global core.editor nano
```

**Step 3.** Make a folder, and go in.

```bash
mkdir -p ~/git-lab/me
```

```bash
cd ~/git-lab/me
```

**Step 4.** Turn the folder into a repository. The first branch gets the name `main`.

```bash
git init -b main
```

**What you should see**: `Initialized empty Git repository in …`.

If you read `Reinitialized existing Git repository`, you have done this lesson before. To start fresh, delete the whole folder `~/git-lab` and begin again with Step 3.

**Step 5.** Save this as `shop.yaml`. The empty lines and comments are important for later steps.

```yaml
# Settings of the shop
name: shop
image: shop-web:1

# How many copies?
replicas: 2

# Who repairs it?
team: sales
```

**Step 6.** Ask Git what it sees.

```bash
git status
```

**What you should see**: `Untracked files:` and then `shop.yaml`. The file is on the desk. Git does not follow it yet.

**Step 7.** Put it into the box.

```bash
git add shop.yaml
```

**Step 8.** Close the box, with a label.

```bash
git commit -m "Add shop settings"
```

**What you should see**: a line like `[main (root-commit) 3f2a9c1] Add shop settings`. The seven characters are the short SHA. Yours are different.

**Step 9.** Change `replicas: 2` to `replicas: 3` in the file. Then look at the difference.

```bash
git diff
```

**What you should see**, near the end:

```diff
 # How many copies?
-replicas: 2
+replicas: 3
```

**How to read it**: a line with `-` is the old one. A line with `+` is the new one. Lines without a sign did not change.

**Step 10.** Save this step too. `-a` puts all *known* files into the box. So you do not need `git add` here.

```bash
git commit -a -m "Run three copies"
```

**Step 11.** Read the logbook. The newest entry is at the top.

```bash
git log --oneline
```

**What you should see**:

```text
8b41e07 (HEAD -> main) Run three copies
3f2a9c1 Add shop settings
```

`HEAD -> main` means: "you are here, on the branch `main`".

**Step 12.** Make a mess on purpose. Write some nonsense into `shop.yaml` and save it. Do not commit. Now throw the mess away.

```bash
git restore shop.yaml
```

**What you should see**: nothing. Open the file: it is clean again. Be careful with this command in real life. Work that was never committed cannot come back.

### 6.2 A branch: try something safely

**Step 13.** Make a new branch, and go to it. `-c` means "create".

```bash
git switch -c add-memory
```

**What you should see**: `Switched to a new branch 'add-memory'`.

**Step 14.** Add this at the end of `shop.yaml`:

```yaml

# How much memory?
memory: 64M
```

Save it as a commit.

```bash
git commit -a -m "Limit the memory"
```

**Step 15.** Go back to `main`, and look at the file.

```bash
git switch main
```

```bash
cat shop.yaml
```

**What you should see**: the memory lines are gone! Do not worry. They are safe in the other branch. Git has changed the files on your desk, so that they fit to the branch.

**Step 16.** The idea was good. Bring it into `main`.

```bash
git merge add-memory
```

**What you should see**: `Fast-forward`. This means: there was nothing new in `main`, so Git only had to move the name tag forward.

**Step 17.** The branch has done its work. Remove its name tag. The commits stay, because `main` has them now.

```bash
git branch -d add-memory
```

### 6.3 A team on one laptop

Now you need a shared copy and a second person. The second "person" is a robot that updates image versions. You will play both.

**Step 18.** Make the shared copy. In a company, this is on GitLab or GitHub. For Git, a folder works in the same way. `--bare` means "only the history, no desk", because nobody edits files there.

```bash
git init --bare -b main ~/git-lab/central.git
```

**Step 19.** Tell your repository where the shared copy is.

```bash
git remote add origin ~/git-lab/central.git
```

**Step 20.** Send your commits. `-u` remembers this connection. Next time, `git push` is enough.

```bash
git push -u origin main
```

**What you should see**: `* [new branch] main -> main`.

**Step 21.** The robot gets its own copy of the repository.

```bash
git clone ~/git-lab/central.git ~/git-lab/robot
```

**What you should see**: `Cloning into …` and `done.`

**Step 22.** Open a **second terminal** for the robot, and go into its folder.

```bash
cd ~/git-lab/robot
```

From now on, look carefully: is a step for *you* (first terminal, folder `me`) or for *the robot* (second terminal, folder `robot`)?

**Step 23 (robot).** Change `shop-web:1` to `shop-web:2` in the robot's `shop.yaml`. Then commit and push.

```bash
git commit -a -m "Automatic update of the image"
```

```bash
git push
```

**Step 24 (you).** You do not know about this yet. Change `replicas: 3` to `replicas: 4` in your file. Commit.

```bash
git commit -a -m "Run four copies"
```

Now try to push.

```bash
git push
```

**What you should see**:

```text
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to …
```

You did nothing wrong. The robot was faster. **Do not use `--force` now.** It would delete the robot's work.

**Step 25 (you).** Get the news, and put your own commit on top of it.

```bash
git pull --rebase
```

**What you should see**: `Successfully rebased and updated refs/heads/main.` "Rebase" means: Git takes your commit away, gets the new ones, and puts yours on top again. Your commit gets a new SHA. That is allowed, because nobody else had seen it.

**Step 26 (you).** Push again.

```bash
git push
```

**What you should see**: this time it works. In `shop.yaml`, you now have the new image *and* four copies. You changed different lines, so Git had no question.

### 6.4 Your first conflict

**Step 27 (robot).** Get the news. Then change `replicas: 4` to `replicas: 5`.

```bash
git pull
```

After the change in the editor:

```bash
git commit -a -m "Run five copies"
```

```bash
git push
```

**Step 28 (you).** You did not hear about it. Change `replicas: 4` to `replicas: 6`, and commit.

```bash
git commit -a -m "Run six copies"
```

**Step 29 (you).** Get the news. This time we use a normal merge. `--no-rebase` says so.

```bash
git pull --no-rebase
```

**What you should see**:

```text
CONFLICT (content): Merge conflict in shop.yaml
Automatic merge failed; fix conflicts and then commit the result.
```

Take a breath. Nothing is broken.

**Step 30 (you).** Open `shop.yaml`.

```text
# How many copies?
<<<<<<< HEAD
replicas: 6
=======
replicas: 5
>>>>>>> 7c0de55…
```

**How to read it**:

* Between `<<<<<<< HEAD` and `=======` is **your** version.
* Between `=======` and `>>>>>>>` is **their** version.
* Everything outside of these signs is fine.

**Step 31 (you).** Decide. In real life, you would talk to your colleague now. Let us say that five is right. Delete the three lines with signs and the line with `6`. This is what stays:

```yaml
# How many copies?
replicas: 5
```

**Step 32 (you).** Tell Git that you have solved it, and finish.

```bash
git add shop.yaml
```

```bash
git commit -m "Merge, and agree on five copies"
```

```bash
git push
```

You have solved your first conflict. If you ever get lost in the middle of one, `git merge --abort` brings you back to the moment before the merge.

### 6.5 Undo a mistake that everybody has

**Step 33 (you).** Make a bad change. Write `image: shop-web:broken` in `shop.yaml`. Commit and push it.

```bash
git commit -a -m "Use the new image"
```

```bash
git push
```

**Step 34 (robot).** The robot goes on working. Get the news, and change `memory: 64M` to `memory: 128M`.

```bash
git pull
```

```bash
git commit -a -m "Give it more memory"
```

```bash
git push
```

**Step 35 (you).** Customers complain. Get the news, and look at the logbook.

```bash
git pull
```

```bash
git log --oneline -3
```

**What you should see** (your SHAs are different):

```text
a91f3d2 (HEAD -> main, origin/main) Give it more memory
4fdb58e Use the new image
0c7be19 Merge, and agree on five copies
```

Your mistake is the *second* line. After it came the good work of the robot.

**Step 36 (you).** Undo only your mistake. Use *your* SHA from the second line. `--no-edit` accepts the message that Git suggests.

```bash
git revert --no-edit 4fdb58e
```

**What you should see**: a new commit with the message `Revert "Use the new image"`.

**Step 37 (you).** Check the file, and push.

```bash
cat shop.yaml
```

```bash
git push
```

**What you should see**: the image is `shop-web:2` again, and the memory is still `128M`. The robot's work survived. In a GitOps team, ArgoCD would now repair the cluster by itself.

### 6.6 Undo something private, and find lost work

**Step 38 (you).** Add the line `# Phone: 555` at the end of `shop.yaml`, and commit it with a bad message. Do not push.

```bash
git commit -a -m "asdf"
```

**Step 39 (you).** Open the parcel again. The commit goes away, but your change stays in the box.

```bash
git reset --soft HEAD~1
```

```bash
git status
```

**What you should see**: `Changes to be committed: modified: shop.yaml`. Now commit it with a good message.

```bash
git commit -m "Add a phone number for emergencies"
```

**Step 40 (you).** Now the frightening one. `--hard` throws away the commit *and* the change in the files.

```bash
git reset --hard HEAD~1
```

**What you should see**: `HEAD is now at …`. The phone number is gone from the file and from `git log`.

**Step 41 (you).** Is it lost? Git has a secret diary. It notes every move of HEAD on your laptop.

```bash
git reflog -5
```

**What you should see**:

```text
e2d1c70 (HEAD -> main, origin/main) HEAD@{0}: reset: moving to HEAD~1
b7734aa HEAD@{1}: commit: Add a phone number for emergencies
…
```

The second line is your lost commit. It still exists. It only has no name tag any more.

**Step 42 (you).** Give it a name tag, with *your* SHA.

```bash
git branch rescue b7734aa
```

**Step 43 (you).** Bring it back into `main`.

```bash
git merge rescue
```

**What you should see**: `Fast-forward`, and the phone number is in the file again. Remember this moment. **What was committed once is hard to lose.** Git keeps such commits for some weeks. What was never committed cannot be saved. So commit early and often.

### 6.7 Ask the history

**Step 44 (you).** Get the news without changing your files. Do this before you ask questions about the shared copy.

```bash
git fetch origin
```

**Step 45 (you).** What have you committed, but not pushed?

```bash
git log --oneline origin/main..main
```

**What you should see**: one line, the phone number. Turn it around with `main..origin/main`, and you see what *they* have and you do not. That should be empty now.

**Step 46 (you).** In which branches is a certain commit? Use the SHA of the phone number.

```bash
git branch -a --contains b7734aa
```

**What you should see**: `main` (with a star, because you are there) and `rescue`. But not `remotes/origin/main`, because you have not pushed yet. In a company, this command answers the question "Is the correction already in production?"

**Step 47 (you).** Read an old version of a file, without changing anything on your desk. The form is `commit:file`.

```bash
git show HEAD~3:shop.yaml
```

**What you should see**: the file as it was three commits ago, with the word `broken` in it. Your file on the desk has not changed.

**Step 48 (you).** When did a certain text come or go?

```bash
git log -S 'broken' --oneline
```

**What you should see**: two commits. One brought the word `broken` in, and the revert took it out.

**Step 49 (you).** Who changed each line last?

```bash
git blame shop.yaml
```

**What you should see**: in front of each line, the SHA, the name and the date. The name of the command is unfriendly. Use it to find the *reason* for a line, not to find somebody guilty.

### 6.8 Take only one commit

**Step 50 (you).** Send your work first. Then make a branch `develop` with two commits.

```bash
git push
```

```bash
git switch -c develop
```

Create a file `discount.txt` with the text `10 percent`. Then:

```bash
git add discount.txt
```

```bash
git commit -m "Add a discount"
```

Create a file `experiment.txt` with any text. Then:

```bash
git add experiment.txt
```

```bash
git commit -m "Try something strange"
```

**Step 51 (you).** The discount must go live today. The experiment must not. Look at the two SHAs.

```bash
git log --oneline main..develop
```

**Step 52 (you).** Go to `main`, and pick only the discount. `-x` writes the original SHA into the message. So everybody can see later where it came from.

```bash
git switch main
```

```bash
git cherry-pick -x 6a1f0b3
```

(Use *your* SHA of "Add a discount".)

**What you should see**: a new commit. `ls` shows `discount.txt`, but not `experiment.txt`.

**Step 53 (you).** Tomorrow, you want to merge all of `develop`. Will there be conflicts? Ask before you do it. This rehearsal happens only inside Git. Your files do not change.

```bash
git merge-tree --write-tree --name-only main develop
```

**What you should see**: one long ID and nothing else. That means "no conflicts". With a conflict, you would see the names of the files under the ID. Section 7.2 shows an example.

### 6.9 Two useful helpers

**A drawer for unfinished work.** You are in the middle of a change, and somebody needs help with something else. `stash` puts your unfinished work into a drawer. `-u` includes new files too.

**Step 54 (you).** Change something in `shop.yaml`. Do not commit. Put it into the drawer:

```bash
git stash -u
```

```bash
git status
```

**What you should see**: `nothing to commit, working tree clean`. Your desk is empty. Now take it out again:

```bash
git stash pop
```

**What you should see**: your change is back. (Throw it away with `git restore shop.yaml`.)

**A second desk.** With `worktree`, the same repository gets a second folder with another branch. So you can look at two branches side by side.

**Step 55 (you).**

```bash
git worktree add ../me-hotfix -b hotfix main
```

**What you should see**: a new folder `~/git-lab/me-hotfix` with all files. When you have finished, remove it:

```bash
git worktree remove ../me-hotfix
```

**Step 56.** Clean up, but **not yet**. The exercises in Section 10 use this team. After them, delete the practice folder. Check the path twice. This command does not ask, and it deletes everything in the folder.

```bash
rm -rf ~/git-lab
```

---

### 6.10 Read along: Git in a company

> **You may skip this section on the first read.** Continue with Section 7.

At Paloma, the repository `~/manifests` describes the clusters. The branch `main` is production. The branch `develop` is the lab. The ArgoCD Image Updater writes commits into both.

**1. Is the correction `5659574` already in production?**

```bash
git fetch origin
git branch -a --contains 5659574
```

If you see only `remotes/origin/develop`, the correction is in the lab, but not in production.

There is a second way, which scripts like. It answers with an exit code: `0` means yes, `1` means no.

```bash
git merge-base --is-ancestor 5659574 origin/main
echo $?
```

**2. A large merge from one branch into another.** Go slowly, and check after every step.

```bash
git fetch origin
git branch develop-backup-sep26 origin/develop
git merge-tree --write-tree --name-only origin/main origin/develop
git switch -c merge-develop-into-main origin/main
git merge origin/develop
git status
```

* Line 2 makes a second name tag with a date. It costs nothing. If something goes wrong, the old state has a name.
* Line 3 is the rehearsal.
* Line 4 makes a new branch. Nobody merges directly into `main`. At the end, you push this branch and open a merge request.

If there are conflicts, this command lists the files:

```bash
git diff --name-only --diff-filter=U
```

For a file in which one side is completely right, you can choose this side. During a merge, `--ours` is the branch on which you stand, and `--theirs` is the one that comes in.

```bash
git checkout --ours internal/config/config.go
git checkout --theirs internal/handler/purchase.go
git add internal/config/config.go internal/handler/purchase.go
git merge --continue
```

**3. Undo a bad change in production.**

```bash
git log --oneline -5
git revert 4fdb58e
git push
```

If the bad commit is itself a *merge*, it has two parents. Then you must say which side was the main one: `git revert -m 1 <sha>`. `1` is the branch into which the other one was merged.

One warning: it does not help to revert a commit of the **Image Updater**. It looks for the newest image again, and it writes the same commit once more. Stop the updater first, or change its rule (`allowTags`). Lesson 0024 explains this.

**4. Prove that a change touches only one environment.** You edit something in `~/manifests`, and production must stay exactly as it is. Render before and after, and compare (Lesson 0014).

```bash
git stash -u
k kustomize service/banking/overlays/production > /tmp/prod-before.yaml
git stash pop
k kustomize service/banking/overlays/production > /tmp/prod-after.yaml
diff /tmp/prod-before.yaml /tmp/prod-after.yaml
```

If `diff` prints nothing, both files are the same.

**5. The Git server has a new name.** For one repository:

```bash
git remote -v
git remote set-url origin git@git.new.example:mart/manifests.git
```

For all repositories on this computer at once:

```bash
git config --global url."git@git.new.example:".insteadOf "git@git.old.example:"
```

This rule says: "whenever you read the old address, use the new one".

**6. A key for one server and one repository.** A server needs to read one private repository. Do not give it your personal key. Make a **deploy key**: a key that opens only this one repository, usually only for reading.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/shop_deploy_ed25519 -C shop-deploy
cat ~/.ssh/shop_deploy_ed25519.pub
```

The second command shows the *public* half. You paste it into GitLab or GitHub under "Deploy keys". The other half never leaves the server. Then tell this repository to use the key:

```bash
git config core.sshCommand 'ssh -i ~/.ssh/shop_deploy_ed25519 -o IdentitiesOnly=yes'
```

`IdentitiesOnly=yes` means "show only this key". Story 2 explains why this is important.

**7. Look for passwords before you share a repository.**

```bash
git grep -n -i 'password'
git log -p | grep -i -m 5 password
```

The first command searches the files of today. The second one searches the whole history. If you find a real password in an old commit, deleting it in a new commit does not help. Everybody can still read the old one. **Change the password.** That is the only sure way.

### 🔎 Going deeper (optional, skip on first read): `-s ours` and `-X ours`

These two look almost the same, and they do very different things.

* `git merge -X ours other` is a normal merge. New files arrive. Changes without a conflict arrive. Only where both sides changed the same lines, **your** version wins, without a question.
* `git merge -s ours other` takes **nothing** from the other branch. Your files stay exactly as they are. Git only writes into the logbook: "this branch counts as merged".

When does somebody need the second one? For example, an old branch is no longer useful, but it should not appear again and again as "not merged". Be careful with it. Later, Git believes that all these changes are already there.

### 🔎 Going deeper (optional, skip on first read): more ways to search the history

* `git log -G 'targetPort: 80[0-9]+' --oneline -- service/` finds commits whose changed lines fit a pattern.
* `git log -L '/^replicas/,+1:shop.yaml'` shows the history of only these lines.
* `git blame -L 40,60 file` looks only at the lines 40 to 60.
* `git log --follow --oneline -- file` follows a file even if somebody renamed it.
* `git merge-tree --write-tree --merge-base SHA^ main SHA` rehearses a cherry-pick. `SHA^` means "the parent of this commit".

---

## 7. Output, Line by Line

### 7.1 The commit of a robot

This is a real type of commit from a GitOps repository. The Image Updater wrote it.

```diff
commit 7276765
Author: ArgoCD Image Updater
    build: automatic update of production-mart-sales

diff --git a/service/sales/overlays/production/kustomization.yaml b/service/sales/overlays/production/kustomization.yaml
-  newTag: latest-1b2c3d4e
+  newTag: latest-9f8e7d6c
```

* `commit` and `Author`: which entry it is, and who wrote it. Here it is a program, not a person.
* `diff --git a/… b/…`: the file that changed. The path tells you a lot: the service `sales`, and the environment `production`.
* The last two lines: one image tag was replaced by another one. That is the whole deployment. A few seconds or minutes later, ArgoCD starts the new version.

### 7.2 The rehearsal finds a conflict

```text
3f1c9e2a7b...
internal/config/config.go
internal/handler/purchase.go

Auto-merging internal/config/config.go
CONFLICT (content): Merge conflict in internal/config/config.go
…
```

* The first line is the ID of the practice result. You can ignore it.
* Then come the files with a conflict, one per line.
* After the empty line, Git explains the details.

Nothing has been merged. But now you know that two files need a talk with your colleagues, *before* you begin.

### 🔎 Going deeper (optional, skip on first read): reference for five settings

These blocks are a dictionary, not a text. Look something up when you need it.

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

## 8. What Can You Change?

"Blast radius" means: how much breaks if this value is wrong?

| Setting | Command | What it does | Blast radius |
| :--- | :--- | :--- | :--- |
| Editor | `git config --global core.editor nano` | Which editor opens for messages | **None** |
| How to pull | `git config --global pull.rebase true` | Your private commits always go on top | **Low** |
| Careful pull | `git config --global pull.ff only` | Pull works only if you have no own new commits. Otherwise it stops and asks. | **Low** |
| Better conflict view | `git config --global merge.conflictStyle zdiff3` | Shows also the last common version | **None** |
| Remember solutions | `git config --global rerere.enabled true` | Solves the same conflict in the same way next time | **Low.** Check the result. |
| Key for one repository | `git config core.sshCommand '…'` | Which SSH key this repository uses | **Low** |
| New address for all | `git config --global url.NEW.insteadOf OLD` | Rewrites addresses everywhere | **Medium.** A mistake breaks every repository on this computer. |
| Protected branch | In GitLab or GitHub | Nobody can force-push to `main` | **High if missing!** |

With `--global`, a setting is for all repositories on this computer. Without it, only for the current one.

The last line is the best protection of all. Ask the owner of your repository whether `main` is protected.

---

## 9. Troubleshooting

### Story 1: "My push was rejected, and a colleague says: use --force"

**What you see.** `! [rejected] main -> main (fetch first)`.

**What is happening.** Somebody pushed before you. In a GitOps repository, it was probably the Image Updater, which writes many commits a day.

**How to find it.**

1. Get the news.
   ```bash
   git fetch origin
   ```
2. See what is new there.
   ```bash
   git log --oneline main..origin/main
   ```

**The fix.** `git pull --rebase`, and then `git push`. Your commit goes on top of theirs.

**How to avoid it.** Pull before you start to work, and push small steps soon. And never force. In this example, `--force` would delete the robot's commits. ArgoCD would then put older versions of other services back into production.

### Story 2: "Repository not found", but the key is there

**What you see.** On a server, `git pull` says `ERROR: Repository not found`. You have added the deploy key, and the repository exists.

**What is happening.** The server has several SSH keys. SSH shows them one after the other, like a person with a bunch of keys. GitHub accepts the *first* key that it knows. That is the key of some other account, which has no access to this repository. For safety, GitHub does not say "no access". It says "not found".

**How to find it.** Test with only this one key:

```bash
ssh -T -i ~/.ssh/shop_deploy_ed25519 -o IdentitiesOnly=yes git@github.com
```

The answer greets you with the name behind the key. For a deploy key, that is the name of the repository.

**The fix.** Tell the repository to use only this key, as in Section 6.10, number 6.

**How to avoid it.** Always use `IdentitiesOnly=yes` together with a deploy key.

### Story 3: "The correction is ready. Why is production still broken?"

**What you see.** A developer says: "I merged it this morning." Customers still see the problem.

**What is happening.** The correction was merged, but into `develop`. Production reads `main`.

**How to find it.**

```bash
git branch -a --contains 5659574
```

**What you see**: only `remotes/origin/develop`.

**The fix.** Bring this one commit to `main`: make a branch from `main`, use `git cherry-pick -x`, and open a merge request.

**How to avoid it.** In the message to your team, never write only "it is merged". Write *where*.

### If you see this, look there

| What you see | What it means, and what to do |
| :--- | :--- |
| `rejected (fetch first)` | Somebody was faster. `git pull --rebase`, then push. |
| `Need to specify how to reconcile divergent branches` | Both sides have new commits. Say what you want: `git pull --rebase` or `git pull --no-rebase`. |
| `CONFLICT (content)` | Both changed the same lines. See 6.4. |
| `CONFLICT (modify/delete)` | One side changed a file, the other one deleted it. `git add FILE` keeps it, `git rm FILE` deletes it. |
| `HEAD detached at …` | You are looking at an old commit, without a branch. Before you work here, run `git switch -c my-branch`. |
| `Permission denied (publickey)` | The server does not know your key. Check it with `ssh -vT git@<host>`. |
| `refusing to merge unrelated histories` | The two repositories have no common commit. Probably a wrong address. Check `git remote -v`. |
| `not a git repository` | You are in the wrong folder. |
| The terminal shows a strange page and a `:` | This is a reader for long texts. Press `q` to leave it. |

---

## 9a. AI → Human Translator

AI assistants often write one long line. It may be correct, but you cannot check it step by step. **Do not type the AI commands.** Read them, and compare them with the human version.

New signs that you will meet: `;` means "and then run the next command". `&&` means "only if the one before worked". `||` means "only if the one before failed". `2>&1` sends error messages the same way as normal output.

### 9a.1 Checking Whether a Fix Exists in `develop`
**AI command (for reading, not typing):**
```bash
git cat-file -t 042e23c 2>&1; git log --oneline -1 042e23c 2>&1; git show 042e23c:service/pay-beta-provider/base/service.yaml 2>&1 | grep -i targetPort; git merge-base --is-ancestor 5659574 042e23c && echo "fix IS in develop" || echo "fix NOT in develop"; git log --oneline 042e23c..5659574 2>&1
```
**What each piece does:**

1. Verify object type (`;`).
2. Print commit subject (`;`).
3. Inspect `targetPort` at that commit (`;`).
4. Check ancestry with `&&`/`||` (`;`).
5. Print missing commits.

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
**Human version**: See Section 6.10, number 4: five separate numbered commands so you verify each step succeeds before moving to the next.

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

## 10. Callouts

### ⚠️ Exam Alert

* `A..B` means: commits in `B` that are not in `A`. The order matters.
* To revert a merge commit, you need `-m 1`.
* `git fetch` never changes your files. `git pull` can.
* `git reset --soft` keeps your changes in the box. `--hard` throws them away.

### 🧠 Retrieval Practice

Answer without looking.

1. Name the three places through which a change travels.
2. A bad commit is already pushed. Which command do you use, and why not `reset`?
3. Your last commit has disappeared after `reset --hard`. Where do you look?

### ⚡ Common Mistake

* Using `git push --force` to "solve" a rejected push.
* Deleting a password in a new commit, and believing that it is gone. It is still in the history.
* Working for three days without a commit. Nothing can save this work if the laptop breaks.

### 📋 Key Concept

**On a shared branch, only add. Never rewrite.** In GitOps, the robots are part of your team too.

### 💡 Pro Tip

Before you run a command that frightens you, make a name tag: `git branch before-the-merge`. It costs nothing. If something goes wrong, you know the way back.

### 🔬 Hands-On Exercise

Use your two folders `me` and `robot`. Try it without looking back.

1. The robot gets the news (`git pull`), changes `team: sales` to `team: payments`, commits and pushes.
2. You change the same line to `team: support`, and commit. Your push is rejected.
3. Before you pull: which commit is new on the other side? (`git fetch` first.)
4. Will there be a conflict? Find out without changing your files.
5. Pull with `--no-rebase`. Solve the conflict: the right answer is `payments`. Commit and push.
6. Now you hear that the change was wrong after all. Undo the robot's commit "in public".

**Answers**: (3) `git log --oneline main..origin/main` (4) `git merge-tree --write-tree --name-only main origin/main`. You see the name `shop.yaml`. (5) as in Steps 30 to 32 (6) `git revert --no-edit <SHA of the robot's commit>`, and then `git push`. The file says `sales` again.

---

## 11. Cheat Sheet

| Goal | Human-Way Command |
| :--- | :--- |
| Where am I? What changed? | `git status` |
| See the changes | `git diff` |
| Put a file into the box, and save | `git add FILE`, then `git commit -m "why"` |
| Read the history | `git log --oneline -10` |
| New branch | `git switch -c NAME` |
| Go to a branch | `git switch NAME` |
| Get news without changing files | `git fetch origin` |
| Push was rejected | `git pull --rebase`, then `git push` |
| Undo a pushed commit | `git revert SHA` |
| Open the last private commit again | `git reset --soft HEAD~1` |
| Put unfinished work aside / take it back | `git stash -u` / `git stash pop` |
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

## 12. Exercises

### A. Knowledge check

1. Why does `git push --force` on a GitOps branch endanger services that you never touched?
2. What is the difference between `git log main..develop` and `git log develop..main`?
3. You find a password in a commit from last year. You delete the line and commit. Is it safe now?

### B. Predict before you run

1. You are on `main`. The branch `feature` has a new file `metrics.yaml`, and it changed line 10 of `service.yaml`. Nobody has changed anything in `main` since then. You run `git merge feature`. Will there be a conflict? What do you have afterwards?
2. You run `git merge-tree --write-tree --name-only origin/main origin/develop`. It prints an ID and one file name. Has something changed in your folder?

### C. Read this output

```diff
commit 7276765
Author: ArgoCD Image Updater
    build: automatic update of production-mart-sales

diff --git a/service/sales/overlays/production/kustomization.yaml b/service/sales/overlays/production/kustomization.yaml
-  newTag: latest-1b2c3d4e
+  newTag: latest-9f8e7d6c
```

1. Who made this commit, and what does it do in the cluster?
2. The new version is broken. You run `git revert 7276765` and push. Some minutes later, the broken version is back. Why?

### D. Troubleshooting

You push a small correction to `main` and read `! [rejected] main -> main (fetch first)`. A colleague says: "Use `--force`, I always do it."

* Hint 1: who else writes into this branch?
* Hint 2: has anybody seen your commit yet?

### E. Challenge

Write the commands for a careful merge of `origin/develop` into `origin/main`. One command per step: get the news, make a backup name tag, rehearse, make a work branch, merge.

### F. Can you do this now?

* [ ] I can explain the three places to a friend.
* [ ] I can create a branch, commit, and merge it.
* [ ] I can solve a conflict without fear.
* [ ] I know when to use `revert`, and when `reset`.
* [ ] I can rescue a commit with `reflog`.
* [ ] I can find out in which branches a commit is.

### Quiz

**Question 1.** You committed something with a wrong message. You have **not** pushed it. What is the cleanest way?
* A) `git revert HEAD`
* B) `git reset --soft HEAD~1`, and then commit again with a better message
* C) `git reset --hard HEAD~1`
* D) `git push --force`

**Question 2.** A commit that you pushed has broken production. After it, the Image Updater has pushed three more commits. What do you do?
* A) `git reset --hard` to the commit before yours, and then `git push --force`
* B) `git revert <your commit>`, and then `git push`
* C) Delete the application in ArgoCD
* D) `k rollout undo` for every Deployment

**Question 3.** On a server, `git pull` says `Repository not found`. The deploy key of this repository is on the server and on GitHub. What is the most likely reason?
* A) GitHub is broken.
* B) SSH showed another key first, and GitHub knows it as an account without access.
* C) Deploy keys do not work with private repositories.
* D) SSH cannot be used for Git.

---

### Answer Key

**A1.** Other people and robots have pushed commits into the same branch. A forced push replaces the branch with *your* version, and their commits disappear. If those commits contained new image tags, ArgoCD sees the older tags again and puts older programs into the cluster.

**A2.** The first one lists what is in `develop` and not in `main`. The second one lists what is in `main` and not in `develop`.

**A3.** No. The old commit still contains it, and everybody with a copy can read it. Change the password itself.

**B1.** No conflict. Only one side has changed something. Git moves `main` forward ("fast-forward"). Afterwards, you have the new file and the new line 10.

**B2.** No. It was only a rehearsal inside Git. The file name tells you where a real merge would have a conflict.

**C1.** The ArgoCD Image Updater, a robot. The commit changes the image tag of the service `sales` in production. ArgoCD sees it and starts the new version.

**C2.** The Image Updater looks for the newest image that fits its rule. That is still the broken one. So it writes the same tag into Git again. Stop the updater or change its rule first. Even better, build a corrected image, which is then the newest one.

**D.** Do not force. Other people and the Image Updater write into this branch. Your commit is still private, so you may put it on top of theirs: `git pull --rebase`, and then `git push`.

**E.**
1. `git fetch origin`
2. `git branch develop-backup origin/develop`
3. `git merge-tree --write-tree --name-only origin/main origin/develop`
4. `git switch -c merge-develop-into-main origin/main`
5. `git merge origin/develop`

Then push the work branch and open a merge request.

**Quiz 1: B.** The commit is private, so you may open the parcel again. Your changes stay.
* *Why not A?* It works, but then you have three entries for one small typing mistake.
* *Why not C?* It throws away your *work* too, not only the message.
* *Why not D?* It does not change the message. It only sends the commit, and it can delete the work of others.

**Quiz 2: B.** It takes back only your change. The three other commits stay.
* *Why not A?* It deletes the three commits of the Image Updater.
* *Why not C?* This can delete the running programs, and it does not repair the file in Git.
* *Why not D?* Git still contains the mistake. ArgoCD brings it back within seconds, if `selfHeal` is on.

**Quiz 3: B.** GitHub takes the first key that it knows. Use `-o IdentitiesOnly=yes`.
* *Why not A?* Then you would see a timeout or a server error.
* *Why not C?* Private repositories are exactly what they are made for.
* *Why not D?* SSH is one of the two usual ways. The other one is HTTPS.

---

## Where to go next

**Lesson 0022** uses Git together with three tools from the terminal: `helm`, `argocd` and `telepresence`. You learn to see what they will do *before* they do it.

## Further reading

* Scott Chacon, Ben Straub: *Pro Git*, free online at git-scm.com/book. The chapters "Git Basics" and "Git Branching" fit to this lesson. The chapter "Git Tools" goes further.
* `git help everyday` and `git help tutorial` work without the internet, if the manual pages are installed.
