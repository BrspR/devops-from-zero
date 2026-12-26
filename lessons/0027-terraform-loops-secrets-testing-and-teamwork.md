# Lesson 0027: Terraform Loops, Secrets, Testing and Teamwork

> Part 3 of 3 about Terraform (0025–0027). The labs use files and Docker on your laptop. Cloud examples are marked **read along**.

## Before you start

**After this lesson you will be able to:**

- Create many similar things without copying code, and pick the right kind of loop.
- Switch a resource on or off with a condition.
- Replace a thing without a gap, and protect a thing from being deleted.
- Rename things in your code without destroying the real ones.
- Keep passwords out of your files, and explain what `sensitive` does not do.
- Test Terraform code with free tools.
- Describe how a team changes infrastructure safely, and how to bring this way of working into a company.
- Explain when to use Terraform, OpenTofu, Ansible, Helm or ArgoCD.

**Read these lessons first:**

- Lesson 0025 (first steps) and Lesson 0026 (state and modules). This lesson builds directly on them.
- Lesson 0013 (CI/CD) helps with the part about teamwork.

**A plan for several sittings**

| Sitting | Read | Then do |
| :--- | :--- | :--- |
| First | Sections 1, 2, and 3.1 to 3.3 | 6.1 to 6.3: loops |
| Second | 3.4 and 3.5 | 6.4 and 6.5: replacing, and secrets |
| Third | 3.6 to 3.9 | 6.6: a test |
| Fourth | Sections 4, 5 and 7 to 9 | The exercises |

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| `count` | "Make this many copies." The copies are numbered |
| `for_each` | "Make one copy for each item." The copies have names |
| Index | The number of an item in a list. Counting starts at 0 |
| Set | A group of values without order and without duplicates |
| Map | A group of values where each one has a name, called a key |
| Condition | A question with the answer true or false |
| Lifecycle | Rules about how a resource is created, replaced or deleted |
| Zero downtime | Users notice nothing while you change something |
| Refactoring | Tidying code without changing what it does. In Terraform even a new name can change the real world, so read the plan |
| Role | A set of rights that a person or machine can use for a limited time |
| Tag | A label on a cloud resource, such as its owner |
| Secret | A value that must stay private: a password, a token, a private key |
| Static check | A test that only reads the code and creates nothing |
| Sandbox | A separate place for trying things, far away from customers |
| Policy as code | Company rules written so that a machine can check them |
| Pull request (PR) | A request to colleagues: "Please review my change before it is merged" |

---

## 1. What Is It?

In Lesson 0025 you made one thing. In Lesson 0026 you made a reusable shape. Now you grow from "one person with a laptop" to "a team with real customers". This needs four new skills.

| Skill | Daily-life picture |
| :--- | :--- |
| **Loops** | One invitation text, printed for 30 guests, each with their own name |
| **Safe changes** | Put up the new traffic sign before you take the old one down |
| **Secrets** | The house key is not taped to the front door |
| **Teamwork** | Two builders do not change the same wall without talking |

A small example of a loop:

```hcl
resource "local_file" "page" {
  for_each = toset(["cart", "search"])
  filename = "${path.module}/${each.key}.txt"
  content  = "This is the ${each.key} page\n"
}
```

In plain English: "For each word in this group, make a file with that name." Two words, two files, one block of code.

Why does this need its own lesson? A Terraform file describes a *result*, not steps. That makes most things easier. But some things are naturally steps: "repeat this ten times", "only if", "first the new one, then remove the old one". Terraform has special words for them, and each word has a small trap.

---

## 2. Why Do We Use It?

### Before and after

```text
BEFORE
  30 services = 30 copied blocks = 900 lines
  A new setting must be added in 30 places. Place 17 is forgotten.
  The password is in main.tf, "only for now".
  Changes go from a laptop straight to production.

AFTER
  1 block + 1 list with 30 names
  A new setting is added once.
  The password comes from a safe place at run time.
  A colleague reads the plan before anything happens.
```

### What each skill protects you from

- **Loops** protect you from forgotten copies.
- **Lifecycle rules** protect you from gaps and accidental deletes.
- **Secret handling** protects your customers' data.
- **Tests and reviews** protect you from yourself on a tired Friday.

### When should you not use these things?

- Do not write a loop for two things that are not really alike. Two clear blocks are easier to read than one clever loop.
- Do not write big tests for a tiny project. `validate` and a careful look at the plan are enough at first.

---

## 3. How Does It Work?

### 3.1 `count`: numbered copies

`count = 3` makes three copies. They get the numbers 0, 1 and 2. Inside the block, `count.index` is the number of the current copy.

```text
count = 3   ─►  local_file.page[0]
                local_file.page[1]
                local_file.page[2]
```

**The hidden trap.** Think of people waiting in a line, where each person is known only by their position. The first person leaves. Now everybody has a new number.

```text
Before:  [0] cart     [1] search   [2] login
Remove "cart" from the list:
After:   [0] search   [1] login    (no [2])
```

**In words**: you wanted to remove one thing. Terraform sees that number 0 changed from `cart` to `search`, number 1 changed from `search` to `login`, and number 2 is gone. So it touches **all three**. With files this is harmless. With databases it is a disaster.

👉 **Now try 6.1.** Seeing the trap once is better than reading about it twice.

### 3.2 `for_each`: named copies

With `for_each`, every copy has a name instead of a number.

```text
for_each = {cart, search, login}   ─►  local_file.page["cart"]
                                       local_file.page["search"]
                                       local_file.page["login"]
```

If you remove `cart`, only `local_file.page["cart"]` is deleted. The others keep their names, so nothing happens to them.

Inside the block you have two values:

- `each.key`: the name of the current item.
- `each.value`: what belongs to that name.

`for_each` accepts a **map** or a **set**. A list must be turned into a set with `toset(...)`.

### 3.3 Conditions: on or off

A condition has this form:

```text
question ? value_if_yes : value_if_no
```

Together with `count` it becomes a light switch:

```hcl
resource "local_file" "debug" {
  count    = var.debug ? 1 : 0
  filename = "${path.module}/debug.txt"
  content  = "debug is on\n"
}
```

`count = 1` means "make it". `count = 0` means "do not make it".

For "either this or that", write two resources with opposite conditions. One has `var.big ? 1 : 0`, and the other has `var.big ? 0 : 1`. Exactly one of them exists.

`for_each` can be a switch too: an empty map or set means "make nothing". You can also filter a map first, so that only some items become real things. For a plain on/off switch, `count` is easier to read.

One more small word helps with optional settings: `null`. It means "behave as if I had not written this line". So `memory = var.big ? 2048 : null` sets the memory, or leaves the normal value.

👉 **Now try 6.2 and 6.3.**

### 3.4 Lifecycle: rules for change

By default, a replacement works like this: **delete the old one, then create the new one**. In between there is nothing. You can change this order.

```text
default (-/+)                         create_before_destroy (+/-)

old ████████░░░░░░░░░                 old ████████████████░░░
new ░░░░░░░░░░░░█████                 new ░░░░░░░░░███████████
            ▲                                     ▲
         a gap here                        both exist for a moment
```

**In words**: on the left, the old one ends before the new one starts, so users see an error. On the right, the new one starts first, and only then the old one is removed.

There is a second reason for the new order. Often another thing *points at* the old one, for example a group of servers points at its template. Many systems refuse to delete something that is still in use. With "new one first", Terraform makes the new one, moves the pointer, and can then delete the old one.

You can also do this by hand in two calm steps. Add the new thing and apply. Move the users over. Then remove the old thing and apply again. This takes longer, but you can stop and look between the steps.

| Rule | What it does |
| :--- | :--- |
| `create_before_destroy = true` | New one first, then remove the old one |
| `prevent_destroy = true` | Refuse any plan that would delete this thing |
| `ignore_changes = [setting]` | Do not repair this setting when somebody else changes it |
| `replace_triggered_by = [other]` | Replace this thing when that other thing changes |

👉 **Now try 6.4.**

### 3.5 Secrets: three places where they can leak

```mermaid
flowchart LR
    S["A password"] --> C["1. The code in git"]
    S --> T["2. The state file"]
    S --> P["3. Plan files and logs"]
    C --> X["Many people and machines can read it"]
    T --> X
    P --> X
```

**In words**: a password can leak through three doors. The first door is your code. You close it by never writing the password there. The second is the state. You close it with an encrypted backend and few readers. The third is saved plans and the output of your CI system. You close it with short storage and care.

👉 **Now try 6.5.**

Why is a password in git so bad? Think of a house key that is copied with every photo of the house.

- Everybody who can read the repository has it.
- Every laptop, build machine and backup that ever copied the repository has it too. Every program on those computers could read it.
- Nobody can say who looked at it.
- You cannot take it back. Deleting the line does not help, because git remembers. You must change the password.

Lesson 0037 explains where passwords and keys should live instead, for people, programs and customers.

### 3.6 How a team works

```text
branch ─► change ─► checks + plan ─► pull request ─► review ─► merge to main ─► apply
                     (automatic)      (a colleague reads
                                       code AND plan)          (one place only)
```

**In words**: you change the code on a branch. A machine checks it and prints the plan. A colleague reads both. After the merge, one trusted place runs the apply. Nobody applies to production from a laptop.

👉 **Now try 6.6.** You will write one of these automatic checks.

### 3.7 Going from one version to the next without a gap (read along)

Lesson 0025 (Section 3.6) described a group of servers behind a load balancer. How do you bring a new version to such a group?

The first surprise: changing the template does nothing to the servers that already run. The template is a recipe. A new recipe does not change yesterday's bread. Only *new* servers use it.

There is a well-known trick with the tools of this lesson:

1. The name of the group contains the name of the template. A new template gives a new name, so the whole group must be replaced.
2. `create_before_destroy` starts the new group first.
3. A setting tells Terraform to wait until enough new servers are healthy.
4. Only then is the old group removed.

If the new version never becomes healthy, the apply stops with an error, and the old group keeps serving customers. For a while both versions answer. So version 1 and version 2 must understand the same database and the same messages (Lesson 0013).

The trick has weak points. The new group starts with the *minimum* number of servers, even if ten were needed a minute ago. And you are building a careful release out of small pieces that were not made for it. Terraform itself has no built-in way to move traffic slowly from old to new.

So prefer the release method of the platform. AWS groups have **instance refresh**, which replaces servers a few at a time. If the new servers do not become healthy, it can go back to the old version by itself, when you switch this on. Kubernetes Deployments have the rolling update (Lesson 0007). You tell Terraform *that* you want it, and the platform does the steps.

One thing surprises many people. With instance refresh, `terraform apply` may be finished after a few seconds, while the cloud is still replacing servers in the background. This can take many minutes. So "Apply complete" does not mean "the new version is everywhere". Look at the group itself.

### 3.8 When is infrastructure ready for real customers?

You can start a server in five minutes. So why does a project take months? Because "it runs" and "we would bet the company on it" are two different things. The second is called **production-grade**.

As a rough feeling:

| What you build | How long it often takes |
| :--- | :--- |
| A managed service, such as a cloud database | Weeks |
| Your own group of servers without data | Several weeks |
| Your own system that stores data on many servers | Months |
| A complete platform for a company | Many months, sometimes years |

There are three reasons:

1. **The tools are young.** They change quickly, and few people know them deeply.
2. **One job hides ten others.** You want to fix a typing error. For that you must deploy. The deploy fails because of an old certificate. Renewing it needs a newer system. Three hours later you update servers, and the typing error is still there. People call this **yak shaving**.
3. **The list of needs is really long.** This is the part that beginners forget in every estimate.

It helps to know two kinds of difficulty. **Essential** difficulty belongs to the problem: customers want the shop to survive a fire. **Accidental** difficulty comes from the tools that you chose. You can only reduce the second kind.

Here is the list, as questions:

| Topic | Ask yourself |
| :--- | :--- |
| Install and configure | Is the software installed and set up by code? |
| Provision | Are servers, networks and rights created by code? |
| Deploy | Can we bring out a new version without a gap? |
| High availability | What happens if a process, a server or a data centre dies? |
| Scaling | What happens with ten times more visitors? |
| Performance | Did we measure it under load? |
| Network | Who can reach what? How do we get in ourselves? |
| Security | Is traffic encrypted? Are disks encrypted? Where are the secrets? |
| Metrics and alarms | Who notices when it is sick, and how? |
| Logs | Are they collected in one place, and are old ones removed? |
| Backups | Do they run, are they stored elsewhere, and did we try to restore one? |
| Costs | Do we pay for things that nobody uses? |
| Documentation | Can a new colleague find out how it works? |
| Tests | Does a machine check it after every change? |

You do not need every line for every system. But decide it on purpose. Write down what you did, what you skipped, and why.

### 3.9 Bringing this way of working to a team

One person can learn Terraform in some weeks. A whole team needs more than a tool. It needs a new habit.

**Talk about the problem, not about the tool.** "Terraform is declarative" convinces nobody who has other worries. Ask first what hurts most. Perhaps releases fail at night, or a new test environment takes two weeks. Then show how this one pain goes away.

Be honest about the price. People must learn new skills, and writing code becomes part of everybody's job. Some colleagues will need help with that. Every change takes a longer way: code, review, apply. And other work waits in the meantime. So the question is not only "is this useful?" It is "is this more useful than the other work on our list?" If nothing hurts, now may be the wrong time.

**Go in steps that are useful alone.** Huge projects that change everything at once often fail. They take longer than planned, and then somebody stops them. Watch out for false steps too. If only the *last* of ten steps brings a benefit, then stopping after step nine leaves you with nothing.

So choose one small, real problem of one team, and solve it completely. Even if the big plan never happens, this part was worth it. And that team will tell the others.

**Give everybody time to learn.** Here is a story that repeats in many companies:

1. One enthusiast writes beautiful code alone.
2. One night there is an outage. A colleague who never learned Terraform repairs it by hand, because that takes five minutes.
3. Now the code and reality differ. The next plan looks strange.
4. People trust the code less, so they do more by hand.
5. After a few months nobody uses the code.

Nobody did anything stupid. The team only lacked time to practise. The goal is that the way through the code feels *easier* than the way by hand, also at night.

**The golden rule.** When the code is healthy, this sentence is true: *the main branch shows exactly what runs in production*. You can check it. Choose a few folders and run `terraform plan`. "No changes" everywhere is a good sign. Many surprises mean that people work around the code.

**Apply from one branch only.** Imagine that one colleague makes a server bigger from their branch. A second colleague has an older branch that does not know about it. The second one adds a label, and that plan also wants to make the server small again. The state lock (Lesson 0026) does not help. It stops two applies at the same *moment*. It cannot see that two branches tell different stories. There is only one real world, so a shared environment needs one branch.

**Agree on a style.** Good shared code looks as if one person wrote it. Write down a few rules: where files go, which names you use, and what must be documented. `terraform fmt` settles the layout, so nobody has to argue about spaces.

**Write down the why.** Code shows *what* exists. It cannot say *why*. Each module needs a short README. Some teams write it before the code, because it forces them to think about the goal first. Use comments for reasons, and give each variable a `description`.

In a review, one question is worth more than most others: **"How did you test this?"**

**Compared with application code**, the path has the same steps (Lesson 0013). Four things are different:

| | Application code | Infrastructure code |
| :--- | :--- | :--- |
| Try it | On your laptop | In a sandbox, because a laptop has no cloud |
| Branches | Can be deployed to test environments | One branch for each shared environment |
| Before production | Tests decide | Tests **and** a human who reads the plan, again for each environment |
| When it fails | The platform keeps the old version running | Nothing goes back by itself. You repair it |

There is no canary either. You cannot delete a database for only one percent of the customers. These two facts lead to a firm rule: try every change in a test environment before production.

Remember also that a plan gets old. If the change of a colleague was applied after you made your plan, make a new plan before you apply. Prepare for errors as well. Some are temporary, and a second apply is enough. If the state could not be saved, keep the file `errored.tfstate` (Lesson 0026). If a lock is left over, remove it only when you are sure that nobody is working.

Tools can run this path for you. Atlantis and HCP Terraform (earlier called Terraform Cloud) write the plan into the pull request and run the apply after approval. A normal CI system can do it too.

When all this works, changing infrastructure becomes boring. In operations, boring is a compliment.

---

## 4. Decision Tree

```text
I need several similar things
│
├── Are they really the same, and never removed from the middle? ─► count
├── Does each one have a name or its own settings? ───────────────► for_each  (usual choice)
└── Do I need it only sometimes? ─────────────────────────────────► count = condition ? 1 : 0

The plan wants to replace something
│
├── It holds data ───────────────────► STOP. Look for another way. Check backups
├── Users would notice the gap ──────► create_before_destroy
├── I only renamed it in the code ───► moved block
└── It is a lab ─────────────────────► go on

I need a password in Terraform
│
├── Can the other system create and keep it by itself? ─► best: Terraform never sees it
├── Is there a company secret store? ───────────────────► read it from there at run time
└── Learning or a small project ────────────────────────► environment variable TF_VAR_...
```

---

## 5. Tradeoffs

### `count` or `for_each`

| | `count` | `for_each` |
| :--- | :--- | :--- |
| Address | `page[0]` | `page["cart"]` |
| Removing one from the middle | Moves all later ones | Touches only that one |
| Different settings per item | Awkward | Natural, with a map |
| On/off switch | **Good** | Possible |

### Terraform or OpenTofu

| | Terraform | OpenTofu |
| :--- | :--- | :--- |
| Made by | HashiCorp, now part of IBM | A community under the Linux Foundation |
| Licence | Business Source License: you can read and use it, but you may not build a competing product on it | MPL 2.0, an open-source licence |
| Language, providers, commands | HCL, `terraform ...` | Almost the same, `tofu ...` |
| Special points | Close connection to HashiCorp's paid cloud service | Can encrypt the state itself |

For normal use inside a company, both are allowed and both are free. Choose one per project, and stay with it. The two tools drift apart a little with every version. A state written by a new version of one may not open in the other. Read the migration guide before you switch.

### Terraform, Ansible, Helm or ArgoCD

These tools work on different floors of the same building.

```text
┌──────────────────────────────────────────────┐
│ Apps in the cluster      Helm / Kustomize     │  "Run version 1.4 of shop-api"
│ and their releases       + ArgoCD             │
├──────────────────────────────────────────────┤
│ Software on the servers  Ansible              │  "Install and set up containerd"
├──────────────────────────────────────────────┤
│ Servers, networks, DNS   Terraform / OpenTofu │  "Create 3 servers and a network"
└──────────────────────────────────────────────┘
```

**In words**: Terraform builds the ground floor. Ansible furnishes the servers. Helm and ArgoCD bring the apps in and keep them fresh.

| Question | Terraform | Ansible | ArgoCD |
| :--- | :--- | :--- | :--- |
| When does it work? | When someone runs it | When someone runs it | **All the time**, in a loop |
| Has a state file? | Yes | No | No: git is the wish, the cluster is the truth |
| Shows a preview? | Yes, very good | Partly | Yes, a diff |
| Typical speed of change | Weekly | Weekly | Many times a day |

Can Terraform install apps in Kubernetes? Yes, there are providers for Kubernetes and Helm. Many teams use them for a few basic parts, such as ArgoCD itself. For daily app releases, ArgoCD is a better fit, because it repairs drift without waiting for a person (Lesson 0014).

⚠️ **Never let two tools manage the same thing.** They will undo each other's work forever.

### Clever or clear?

With loops, conditions and functions you can write very clever code. Remember that a colleague must understand it at night. A little cleverness *inside* a module is fine when it makes the module easy to use. If you must explain a line for five minutes, write it in a longer and plainer way.

---

## 6. Hands-on

### 6.1 See the `count` trap

1. Create a folder and go there:
   ```bash
   mkdir -p ~/tf-lab/06-loops
   ```
   ```bash
   cd ~/tf-lab/06-loops
   ```
2. Create `main.tf` with `nano main.tf`:
   ```hcl
   terraform {
     required_providers {
       local = {
         source  = "hashicorp/local"
         version = "~> 2.5"
       }
     }
   }

   variable "pages" {
     type    = list(string)
     default = ["cart", "search", "login"]
   }

   resource "local_file" "page" {
     count    = length(var.pages)
     filename = "${path.module}/${var.pages[count.index]}.txt"
     content  = "This is the ${var.pages[count.index]} page\n"
   }
   ```
   **New here**: `length(var.pages)` counts the items, so it gives 3. `var.pages[count.index]` takes the item with the current number.
3. Run `terraform init`, then `terraform apply`.
   **What you should see**: `Plan: 3 to add, 0 to change, 0 to destroy.`
4. List the addresses:
   ```bash
   terraform state list
   ```
   **What you should see**:
   ```text
   local_file.page[0]
   local_file.page[1]
   local_file.page[2]
   ```
5. Remove `"cart"` from the list in `main.tf`, so that it reads `["search", "login"]`. Preview:
   ```bash
   terraform plan
   ```
   **What you should see**: `Plan: 2 to add, 0 to change, 3 to destroy.` You removed one page, and Terraform wants to touch all three. This is the trap. Do not apply.

### 6.2 Move from `count` to `for_each`

1. Put `"cart"` back in the list.
2. Change the resource block to this:
   ```hcl
   resource "local_file" "page" {
     for_each = toset(var.pages)
     filename = "${path.module}/${each.key}.txt"
     content  = "This is the ${each.key} page\n"
   }
   ```
3. Preview:
   ```bash
   terraform plan
   ```
   **What you should see**: `Plan: 3 to add, 0 to change, 3 to destroy.` The files would be the same, but the **addresses** changed from `page[0]` to `page["cart"]`. Terraform thinks that these are different things.
4. Tell Terraform that they only moved. Add this at the end of `main.tf`:
   ```hcl
   moved {
     from = local_file.page[0]
     to   = local_file.page["cart"]
   }

   moved {
     from = local_file.page[1]
     to   = local_file.page["search"]
   }

   moved {
     from = local_file.page[2]
     to   = local_file.page["login"]
   }
   ```
   `from` is the old address and `to` is the new one. It is like a note for the post office: "This person has moved."
5. Preview again:
   ```bash
   terraform plan
   ```
   **What you should see**: lines such as `local_file.page[0] has moved to local_file.page["cart"]`, and `Plan: 0 to add, 0 to change, 0 to destroy.`
6. Apply it. Only the state changes, the files do not.
7. Now remove `"cart"` from the list again, and also delete its `moved` block. Run `terraform plan`.
   **What you should see**: `Plan: 0 to add, 0 to change, 1 to destroy.` Only the cart page. This is what we wanted.
8. Clean up with `terraform destroy`.

### 6.3 A map with settings for each item

1. Create a new folder:
   ```bash
   mkdir -p ~/tf-lab/07-shop-map
   ```
   ```bash
   cd ~/tf-lab/07-shop-map
   ```
2. Create `main.tf`:
   ```hcl
   terraform {
     required_providers {
       docker = {
         source  = "kreuzwerker/docker"
         version = "~> 4.0"
       }
     }
   }

   provider "docker" {}

   variable "services" {
     type = map(object({
       port    = number
       message = optional(string, "Hello")
     }))
     default = {
       cart   = { port = 8201, message = "Your cart" }
       search = { port = 8202 }
     }
   }

   resource "docker_image" "nginx" {
     name         = "nginx:1.28-alpine"
     keep_locally = true
   }

   resource "docker_container" "service" {
     for_each = var.services

     name  = "shop-${each.key}"
     image = docker_image.nginx.image_id

     ports {
       internal = 80
       external = each.value.port
     }

     upload {
       file    = "/usr/share/nginx/html/index.html"
       content = "${each.value.message}\n"
     }
   }

   output "urls" {
     value = { for name, s in var.services : name => "http://localhost:${s.port}" }
   }
   ```
   **The new parts, one by one**:

   | Part | Meaning |
   | :--- | :--- |
   | `map(object({...}))` | A group of named items. Each item has the same fields |
   | `optional(string, "Hello")` | This field may be missing. Then use "Hello" |
   | `cart = { port = 8201, ... }` | `cart` is the key. The part in braces is the value |
   | `each.key` | `cart`, then `search` |
   | `each.value.port` | The port of the current item |
   | `{ for name, s in var.services : name => ... }` | A **for expression**. It builds a new map: for every item, the name points to a web address |

3. Run `terraform init`, then `terraform apply`.
   **What you should see at the end**:
   ```text
   urls = {
     "cart" = "http://localhost:8201"
     "search" = "http://localhost:8202"
   }
   ```
4. Check one page:
   ```bash
   curl http://localhost:8202
   ```
   **What you should see**: `Hello`, the default text.
5. Add a third service: a line `login = { port = 8203, message = "Please log in" }`. Run `terraform plan`.
   **What you should see**: `Plan: 1 to add, 0 to change, 0 to destroy.` One line of data gives one more container.
6. Clean up with `terraform destroy`.

### 6.4 Replace without a gap

1. Create a new folder:
   ```bash
   mkdir -p ~/tf-lab/08-no-gap
   ```
   ```bash
   cd ~/tf-lab/08-no-gap
   ```
2. Create `main.tf`. The first two blocks (`terraform` and `provider`) are the same as in 6.3. Then add:
   ```hcl
   variable "release" {
     type    = string
     default = "1"
   }

   resource "docker_image" "nginx" {
     name         = "nginx:1.28-alpine"
     keep_locally = true
   }

   resource "docker_container" "web" {
     name  = "shop-web-r${var.release}"
     image = docker_image.nginx.image_id
     wait  = true

     upload {
       file    = "/usr/share/nginx/html/index.html"
       content = "release ${var.release}\n"
     }

     healthcheck {
       test     = ["CMD", "wget", "-q", "-O", "/dev/null", "http://127.0.0.1"]
       interval = "2s"
       timeout  = "2s"
       retries  = 5
     }

     lifecycle {
       create_before_destroy = true
     }
   }
   ```
   **Line by line, new parts only**:

   | Part | Meaning |
   | :--- | :--- |
   | `name = "shop-web-r${var.release}"` | The release number is part of the name |
   | `healthcheck { ... }` | Docker visits the page every 2 seconds, inside the container |
   | `test = [...]` | The command for the check. `wget` fetches the page and throws it away |
   | `retries = 5` | After 5 failures in a row the container is "unhealthy" |
   | `wait = true` | Terraform waits until the container is healthy, before it goes on |
   | `create_before_destroy = true` | New one first |

3. Run `terraform init`, then `terraform apply`.
4. Release number 2:
   ```bash
   terraform apply -var release=2
   ```
   **What you should see in the plan**: the symbol `+/-` and the words `create replacement and then destroy`. During the apply, `Creating...` comes before `Destroying...`.
5. Check:
   ```bash
   docker ps | grep shop-web
   ```
   **What you should see**: only `shop-web-r2`.
6. Clean up:
   ```bash
   terraform destroy
   ```
   You do not need `-var` here. The state remembers what exists, so Terraform knows what to delete.

**Why is the release number in the name?** For a moment, both containers exist. Two containers cannot have the same name. With a fixed name, the new one fails with `Conflict. The container name is already in use`. The same is true for a fixed port on your laptop.

**Is this real zero downtime?** It is one half of it. The other half is something in front that sends visitors to the healthy container: a load balancer, or a Kubernetes Service (Lesson 0009). In real life, prefer the built-in rolling update of your platform. Kubernetes Deployments do all of this for you (Lesson 0007).

### 6.5 Pass a secret without writing it down

1. Create a new folder:
   ```bash
   mkdir -p ~/tf-lab/09-secret
   ```
   ```bash
   cd ~/tf-lab/09-secret
   ```
2. Create `main.tf`:
   ```hcl
   terraform {
     required_providers {
       local = {
         source  = "hashicorp/local"
         version = "~> 2.5"
       }
     }
   }

   variable "db_password" {
     description = "Password for the practice database"
     type        = string
     sensitive   = true
   }

   resource "local_sensitive_file" "app_config" {
     filename        = "${path.module}/app.env"
     content         = "DB_PASSWORD=${var.db_password}\n"
     file_permission = "0600"
   }
   ```
   **New here**: `sensitive = true` hides the value on the screen. There is no `default`, so nobody can forget to set it. `local_sensitive_file` is like `local_file`, but it also hides its content in plans. `0600` means that only you can read the file.
3. Type the secret without showing it. The next command waits for you. Type `practice-only` and press Enter. You will see nothing while you type:
   ```bash
   read -rs TF_VAR_db_password
   ```
   `-s` means silent. This way the password is not in your shell history either.
   (You may see another trick: a space before the command. Many shells do not save such lines. It depends on a setting, so do not rely on it.)
4. Make it available to Terraform:
   ```bash
   export TF_VAR_db_password
   ```
   Terraform reads every environment variable that starts with `TF_VAR_`.
5. Run `terraform init`, then `terraform apply`.
   **What you should see in the plan**: `content = (sensitive value)`.
6. Now look into the state:
   ```bash
   grep practice-only terraform.tfstate
   ```
   **What you should see**: a line with your password. `sensitive` protects the screen, not the state.
7. Clean up: run `terraform destroy`, and then remove the variable:
   ```bash
   unset TF_VAR_db_password
   ```
   ⚠️ The file `terraform.tfstate.backup` still contains the old value. In a lab, delete the folder.

### 6.6 Write a test

Terraform has a built-in test command (since version 1.6).

1. Create two folders:
   ```bash
   mkdir -p ~/tf-lab/10-test/tests
   ```
   ```bash
   cd ~/tf-lab/10-test
   ```
2. Create `main.tf`:
   ```hcl
   terraform {
     required_providers {
       local = {
         source  = "hashicorp/local"
         version = "~> 2.5"
       }
     }
   }

   variable "service" {
     type = string

     validation {
       condition     = can(regex("^[a-z][a-z0-9-]*$", var.service))
       error_message = "Use small letters, digits and dashes only."
     }
   }

   resource "local_file" "page" {
     filename = "${path.module}/${var.service}.txt"
     content  = "service: ${var.service}\n"
   }

   output "path" {
     value = local_file.page.filename
   }
   ```
   **New here**: `regex(...)` checks a text against a pattern (Lesson 0016 explains patterns). The pattern means: start with a small letter, then small letters, digits or dashes. `can(...)` turns "it worked" into true and "it failed" into false.
3. Create `tests/page.tftest.hcl`:
   ```hcl
   run "bad_name_is_refused" {
     command = plan

     variables {
       service = "Shop API"
     }

     expect_failures = [var.service]
   }

   run "page_is_written" {
     command = apply

     variables {
       service = "shop-api"
     }

     assert {
       condition     = endswith(output.path, "shop-api.txt")
       error_message = "The file name should contain the service name."
     }
   }
   ```
   **Line by line**:

   | Line | Meaning |
   | :--- | :--- |
   | `run "..." {` | One test. The name explains what we expect |
   | `command = plan` | Only plan. Nothing is created. Fast |
   | `command = apply` | Create the thing for real, check it, then delete it |
   | `variables { ... }` | The inputs for this test |
   | `expect_failures = [var.service]` | This test passes when the validation rule **refuses** the value |
   | `assert { ... }` | Something that must be true |
   | `endswith(a, b)` | True if text `a` ends with text `b` |

4. Run `terraform init`, then the tests:
   ```bash
   terraform test
   ```
   **What you should see**:
   ```text
   tests/page.tftest.hcl... in progress
     run "bad_name_is_refused"... pass
     run "page_is_written"... pass
   tests/page.tftest.hcl... tearing down
   tests/page.tftest.hcl... pass

   Success! 2 passed, 0 failed.
   ```
   "Tearing down" means that Terraform deletes what the test created.

---

## 7. Configuration Line by Line

### 7.1 Protecting a database (read along)

```hcl
resource "aws_db_instance" "orders" {
  identifier          = "orders-prod"
  engine              = "postgres"
  instance_class      = "db.t4g.medium"
  allocated_storage   = 50
  username            = "app"
  password_wo         = var.db_password
  password_wo_version = 1

  lifecycle {
    prevent_destroy = true
    ignore_changes  = [allocated_storage]
  }
}
```

| Line | Meaning |
| :--- | :--- |
| `aws_db_instance` | A database that AWS runs for you |
| `engine`, `instance_class` | Which database and which size |
| `allocated_storage = 50` | 50 GB of disk |
| `password_wo` | "wo" means **write-only**. Terraform sends the value to AWS and does **not** save it in the state |
| `password_wo_version = 1` | Terraform cannot compare a value that it did not save. So you raise this number when you change the password |
| `prevent_destroy = true` | Any plan that would delete this database stops with an error |
| `ignore_changes = [allocated_storage]` | The disk may grow automatically. Do not shrink it back |

Two warnings about `prevent_destroy`:

- It protects only while the block is in your code. If somebody deletes the whole `resource` block, the protection is deleted with it.
- It is a seat belt, not a backup. You still need backups (Lesson 0015).

AWS can also take one last copy when the database is deleted, called a **final snapshot**. Examples on the internet often switch it off with `skip_final_snapshot = true`, because that is easier in tests. For a real database, keep the snapshot.

### 7.2 Ways to give a secret to Terraform

| Way | Good | Not so good |
| :--- | :--- | :--- |
| Written in the code | Nothing | Everybody with the repository has it. **Never do this** |
| Environment variable `TF_VAR_x` | Works everywhere, free, easy in tests | The code does not show where the value comes from. Everybody stores it in their own way. It is easy to forget one environment |
| Encrypted file in git (for example with SOPS) | Versioned and tested together with the code | You must manage an encryption key. If the key leaks, all old versions in git can be opened too. You see little about who read what |
| Secret store (for example Vault, or the one in your cloud) | Access rights, a log of who read it, simple rotation, one way for everybody | One more system to run or pay for. A program must first prove who it is. The value is not stored with the code, so one environment can be forgotten |
| The cloud creates the secret itself | Terraform never sees it | Not every service offers it |

**Rotation** means replacing a secret with a new one from time to time.

SOPS is a small tool that makes encrypted files comfortable. It opens the file in your editor as normal text. When you save, it encrypts the values again.

There is a second kind of secret: the login that Terraform itself uses for the cloud. A provider looks for it in several places: environment variables, a login file, or an identity that belongs to the machine. Never write it in the `provider` block. Then everybody would share one login, and it would be in git.

**For a person**, the login comes from the login tool of the cloud, or from a password manager. Good tools ask for your password and give Terraform a key that works only for a few hours.

**For a machine**, such as a CI server, nobody can type a password. There are three ways:

| Way | How it works | Good to know |
| :--- | :--- | :--- |
| Stored key | You create a user for the machine and save its key in the settings of the CI system | Works everywhere. But the key lives for years, and somebody must remember to change it |
| **Role** on the machine | The CI server runs inside the cloud. The cloud gives this server a role, and hands it a fresh short-lived key again and again | No key to manage. Works only inside that cloud |
| **OIDC** (OpenID Connect) | The CI system proves who it is. The cloud trusts it and gives a key for about an hour | No key to manage. Works from outside. The usual choice today |

A **role** is like a safety vest at a building site. It belongs to no person. Whoever is allowed to wear it gets its rights for a while, and then takes it off. A rule says who may wear it.

With OIDC, write this rule carefully. Say exactly which repository and which branch may use the role. If you allow "everything from this CI company", then strangers who use the same company can come in too.

**The CI server is a rich target.** To build any infrastructure, it needs very wide rights. At the same time it runs code from every developer. Whoever controls it controls everything. So protect it in layers:

- Do not put it on the public internet. Update it, and ask everybody for a login.
- Ask a second person to approve each apply, after reading the code and the plan.
- Use two roles. The plan runs *before* anybody has reviewed the code, so its role may only read. Only the apply, from the main branch, gets a role that may change things. Otherwise an unread pull request could already change your cloud.
- Do not build one pipeline that may do everything. Let the network, the databases and the apps have their own pipelines, each with few rights.
- Protect the Git server and the pipeline files as well (Lesson 0021). Whoever can change them can make the CI server do anything.
- Use short-lived logins instead of stored keys.
- Best of all, keep the wide rights out of the CI server. Give them to a small separate worker. The CI server may only ask it: "Run plan or apply, for this repository, on the main branch." The worker refuses everything else.

Hiding the CI server from the internet has a small price. A Git service outside cannot call it any more to say "there is a new commit". So the CI server must ask by itself, for example every minute. That is a fair price for the safety.

> #### 🔎 Going deeper (optional, skip on first read): ephemeral values
>
> For a long time, every value that Terraform touched ended up in the state. Newer versions changed this.
>
> - Since Terraform 1.10, a variable can have `ephemeral = true`, and there are `ephemeral` blocks. Ephemeral means "exists for a short time". Terraform uses the value during the run, and saves it neither in the state nor in the plan.
> - You may not use such a value in a normal setting, because normal settings are saved. Terraform stops you with an error.
> - Since Terraform 1.11, providers can offer write-only settings such as `password_wo`. These accept ephemeral values.
> - Support depends on the provider. Look in its documentation for "write-only".
> - OpenTofu added similar features in version 1.11. It can also encrypt the whole state.

### 7.3 The test ladder

Many teams are afraid of changes. So they change rarely, and collect many changes into one big release. That makes things worse, because big releases break more often. Tests are the way out. No test can prove that nothing will break. But each one gives you more confidence.

Cheap tests come first. Climb only as high as you need.

| Step | Tool | Creates real things? | Finds |
| :--- | :--- | :--- | :--- |
| 1 | `terraform fmt -check` | No | Messy layout |
| 2 | `terraform validate` | No | Typing errors, wrong types |
| 3 | A **linter** such as TFLint | No | Bad habits, unused variables, wrong sizes |
| 4 | A security scanner such as Trivy or Checkov | No | Open ports, missing encryption |
| 5 | `terraform plan` + a human | No | Surprises: deletes and replacements |
| 6 | `terraform test` with `command = plan` | No | Wrong logic |
| 7 | `terraform test` with `command = apply`, or Terratest | **Yes** | Things that only fail in reality |

A linter is a program that reads code and points at suspicious places. Terratest is a library for tests in the Go language. It creates real infrastructure, checks it (for example with a web request) and deletes it.

**Why step 7 needs a real place.** You can run a web program on your laptop and test it there. You cannot run a cloud network on your laptop. Nearly everything that infrastructure code does is talking to other systems. So even the smallest real test, one module alone, creates real things. Every team needs a **sandbox** for this. One for each developer is best.

A real test always has the same three parts:

1. **Apply** a small example that uses the module.
2. **Check** it in the way that people use it: ask the web address, or connect to the database.
3. **Destroy** it, also when the check failed.

You would do the same by hand. The test only writes it down.

Rules for step 7:

- Use a separate test account, never production. It is best when the automatic tests have an account of their own, apart from the sandboxes where people try things by hand. Then a nightly clean-up cannot delete the work of a colleague.
- Give everything a random name, so that two tests can run at the same time. Give each test its own copy of the folder too, or they fight about the state.
- Ask again and again for a few minutes before you call it a failure. New infrastructure needs time to wake up.
- Give the whole test plenty of time. If the test program is stopped too early, the clean-up is stopped too, and forgotten things cost money.
- Clean the sandbox regularly. Many teams run a tool every night that deletes everything older than a day or two.

**Make modules easy to test.** A module that searches for its database by itself can only be tested together with that database. Make the address an input instead. Then a test can pass any value. Programmers call this **dependency injection**: things that you need are handed to you from outside. You can also make the input optional: if nobody gives an address, the module searches for the database itself. Then daily use stays short, and tests stay easy.

**Test several modules together** as well, for example the database and the program that uses it. This is an integration test (Lesson 0013). Use a separate state for it. While you work on it, split it into stages that you can skip. Then you can keep the database, which takes ten minutes to start, and repeat only the last part.

**Do not build the whole company from zero for each test.** Every created thing has a tiny chance to fail for no good reason. Suppose it is one in a thousand. With 600 things, almost half of all runs fail. A better way is one test environment that always exists. Apply only the *change* to it, and then check. This also tests the most important question: can we get from the old version to the new one without a gap?

Speed matters for people, too. If a test run takes a whole day, you get one try per day, and soon nobody looks at the result.

> #### 🔎 Going deeper (optional, skip on first read): rules, servers and flaky tests
>
> - **Policy as code.** Some rules belong to the whole company: "Everything has an owner tag", "No port is open to the world". A tool such as **Open Policy Agent** (OPA) reads the plan as JSON and refuses plans that break a rule. Security people write the rule once, and it works in every project.
> - **What each kind can see.** Checks that only read code are fast, stable and need no login. But they see only values that are written down, not values that are calculated. Checks of the plan see more, and need a login. Neither proves that the result *works*.
> - **Server tests.** Tools such as Goss or InSpec look at a running server: is this file there, is this program installed, does this port answer?
> - **Flaky tests.** Sometimes a test fails because the cloud had a hiccup. Repeat a step automatically only for errors that you know to be temporary. Repeating everything hides real faults.

Start with the cheapest steps today. Any test is better than none. Infrastructure code that nobody tests stops working after a while, even if nobody touches it, because everything around it changes.

---

## 8. What Can You Change?

### More loop tools

| You want | Write |
| :--- | :--- |
| All names in capital letters | `[for n in var.pages : upper(n)]` |
| Only some items | `[for n in var.pages : n if n != "login"]` |
| All IDs of a `count` resource | `docker_container.web[*].id` |
| All IDs of a `for_each` resource | `[for c in docker_container.service : c.id]` |
| Several copies of a whole module | `for_each` inside the `module` block |
| The one thing that exists, when two resources are switched by a condition | `one(concat(docker_container.big[*].id, docker_container.small[*].id))` |

The last line reads both lists, joins them, and takes the single item. It is safer than writing the condition a second time. If the condition changes one day, this line still works.

A loop or a condition can also live inside a text. It looks like this: `%{ for n in var.pages }${n} %{ endfor }`, or `%{ if var.debug }debug is on%{ endif }`. It is useful in template files. A `~` next to the bracket, as in `%{~ endfor ~}`, removes the empty lines around it.

### Repeated blocks inside a resource

Sometimes a block *inside* a resource must be repeated, for example several ports. `count` cannot do this, because it copies whole resources only. That is the job of `dynamic`:

```hcl
dynamic "ports" {
  for_each = var.port_map
  content {
    internal = ports.key
    external = ports.value
  }
}
```

**In words**: "For each item of `port_map`, write one `ports` block." Inside `content`, the word `ports` is the current item. Use `dynamic` rarely. It is harder to read than plain blocks.

### A limit you will meet

`count` and `for_each` must be known **during the plan**. This does not work:

```hcl
count = random_integer.number.result   # the number does not exist yet
```

Terraform answers with `Invalid count argument`. The plan must say how many things it will create, and here nobody knows yet. Use a variable or a fixed list. The answer of a `data` source works too, if Terraform can read it during the plan.

The error message also suggests the option `-target`, which applies only one part first. Keep that for emergencies.

### Labels on everything

Clouds let you put labels on things. They are called **tags**. Agree on a few, for example `owner = "team-cart"` and `managed_by = "terraform"`. The first one tells you whom to ask. The second one says: "Do not change this by hand." Tags also help you see which team causes which cost.

Some providers can add tags to everything at once. In the AWS provider this block is called `default_tags`. A single resource can still use its own value. A few resource types do not take part, for example the auto scaling groups of AWS. There you write the tags yourself.

### Checks that stop bad changes

| Tool | Where | When it runs |
| :--- | :--- | :--- |
| `validation` | In a `variable` | Before anything else |
| `precondition` | In a `lifecycle` block | Before the thing is created or changed |
| `postcondition` | In a `lifecycle` block | After the thing is created |
| `check` | Its own block | At the end. It warns, but does not stop |

Which one should you take? Use `validation` for a simple rule about one input, such as "at least 1 copy". (Before Terraform 1.9, it could only look at its own variable.) Use a `precondition` for something that must be true before the change, such as "this server type exists in this region". Use a `postcondition` for a promise that must be true afterwards, such as "the servers are in more than one zone". Inside a postcondition you write `self.name` for the thing's own setting.

These checks are quick but simple. They cannot wait and try again for two minutes until a web page answers. For that you need a real test (Section 7.3).

There is also a small helper for values that may be missing: `try(a, b)` gives `a`, or `b` if reading `a` causes an error.

### Emergency exits: running a script from Terraform

Sometimes no provider can do what you need. Terraform has a few emergency exits:

- A **provisioner** is a block inside a resource that runs a script when the thing is created, or just before it is deleted. `local-exec` runs it on your computer. `remote-exec` logs in to the new server and runs it there.
- `terraform_data` is a resource that creates nothing. It exists so that you can hang a provisioner on it. Older code uses `null_resource` for this. A provisioner normally runs only once, when its resource is created. With `triggers_replace` you name a value, for example a version number. When this value changes, the resource is made again, and the script runs again.
- The `external` data source runs a program and reads its answer as JSON.

Use them only when nothing else works. Terraform cannot show in the plan what a script will do. And the script may need a program that your colleague does not have.

For setting up a new server, a start-up script (Lesson 0025, Section 3.6) or a ready image is nearly always better than `remote-exec`. You do not have to open SSH. It also works for servers that the scaling group starts at night, when nobody runs Terraform. And it leaves a log on the server.

---

## 9. Troubleshooting: Three Stories

### Story 1: "I only renamed it, and the site went down"

1. **Symptom**: a developer changed `resource "docker_container" "web"` to `"frontend"`, because the name is nicer. After the apply, the site was gone for a minute.
2. **Gather**: the old plan output is in the CI log. It says `1 to add, 1 to destroy`. Nobody read it.
3. **Cause**: the name in the code is part of the address in the state. A new address means a new thing.
4. **Fix for next time**: add a `moved` block. The plan must then say `0 to add, 0 to change, 0 to destroy`.
   ```hcl
   moved {
     from = docker_container.web
     to   = docker_container.frontend
   }
   ```
5. **Prevention**: during a review, a rename without a `moved` block is a red flag. Also know that many **real** names cannot be changed in place. Changing `name = "shop-web"` replaces the container, and `moved` does not help there.

### Story 2: "My colleague's change disappeared"

1. **Symptom**: on Monday, Sam gives the test server more memory. On Tuesday, Noor adds a label. Afterwards the server is small again.
2. **Gather**: look at git. Sam applied from the branch `more-memory`. It was never merged. Noor applied from the branch `add-label`.
3. **Cause**: Noor's code did not contain Sam's change. For Terraform, the code is the whole wish. So it changed the memory back.
4. **Would a lock have helped?** No. The two applies happened on different days. A lock only stops two applies at the same moment.
5. **Fix**: merge Sam's change, then apply again.
6. **Prevention**: apply a shared environment only from **one** branch, usually `main`. And read the plan. It did show the memory line.

### Story 3: "The password is in our CI log"

1. **Symptom**: someone searches the CI logs and finds the database password.
2. **Gather**: the pipeline ran `terraform output -json`, or `terraform state pull`, to "help with debugging". Both print sensitive values.
3. **First step**: change the password now. A leaked secret stays leaked, even after you delete the log.
4. **Second step**: remove that command from the pipeline. Delete the old logs if you can.
5. **Prevention**: do not output secrets at all. Let the app read them from a secret store. Limit who can read the state and the CI logs.

### If you see X, look at Y

| What you see | Where to look |
| :--- | :--- |
| `Invalid count argument` or `Invalid for_each argument` | The value is only known after apply. Use a variable or a fixed list |
| `Instance cannot be destroyed` | `prevent_destroy` did its job. Ask why the plan wants a delete |
| `Output refers to sensitive values` | Add `sensitive = true` to the output, or do not output it |
| `for_each` complains about a list | Use `toset(...)` or a map |
| A plan that shows the same change every time | Something else changes it back, or the system stores the value in another form. Fix the cause, or use `ignore_changes` |
| `No value for required variable` in CI | The `TF_VAR_...` variable is not set in the pipeline |

---

## 10. Key Callouts

### ⚠️ Exam Alert

- `count` gives addresses like `x[0]`. `for_each` gives addresses like `x["key"]`.
- `for_each` accepts a map or a set of strings, not a list.
- You cannot use `count` and `for_each` in the same block.
- `create_before_destroy`, `prevent_destroy`, `ignore_changes` and `replace_triggered_by` belong in the `lifecycle` block.
- `sensitive = true` does not keep a value out of the state.
- `TF_VAR_name` sets the variable `name`.

### 🧠 Retrieval Practice

1. You have the list `["a","b","c"]` with `count`. You remove `"a"`. What happens to `b` and `c`?
2. Why does `create_before_destroy` fail with a fixed container name?
3. Why does a lock not help when two people apply from different branches?

### ⚡ Common Mistake

Using `count` with a list of names, because it is the first loop that everyone learns. It works for months, until somebody removes the first name. If things have names, start with `for_each`.

### 📋 Key Concept

**The main branch should describe exactly what is running in production.** No more, and no less. A simple health test: run `terraform plan` on `main` on a quiet day. `No changes` means that the team is healthy. A long list of differences means that people change things by hand.

### 💡 Pro Tip

Let CI run a plan every night and send a message when it is not empty. The option `-detailed-exitcode` helps. The exit code is 0 for "no changes", 2 for "there are changes" and 1 for "error". This is a cheap drift alarm.

### 🔬 Hands-On Exercise

See `prevent_destroy` at work.

1. In `~/tf-lab/10-test/main.tf`, add this to the `local_file` resource:
   ```hcl
   lifecycle {
     prevent_destroy = true
   }
   ```
2. Run `terraform apply -var service=shop-api` and type `yes`. You must give the value, because this variable has no default.
3. Run `terraform destroy -var service=shop-api`.
   **What you should see**: an error, `Instance cannot be destroyed`.
4. Remove the `lifecycle` block and destroy again. It works now.
5. Think about it: how could you make sure that nobody removes this block without a second pair of eyes? (Answer: a review of every pull request.)

---

## 11. Cheat Sheet

| Goal | Write |
| :--- | :--- |
| 3 numbered copies | `count = 3`, use `count.index` |
| One copy per name | `for_each = toset(var.names)`, use `each.key` |
| One copy per map item | `for_each = var.services`, use `each.key` and `each.value.port` |
| On/off switch | `count = var.enabled ? 1 : 0` |
| Build a list | `[for x in var.list : upper(x)]` |
| Build a map | `{ for k, v in var.map : k => v.port }` |
| New one first | `lifecycle { create_before_destroy = true }` |
| Refuse deletes | `lifecycle { prevent_destroy = true }` |
| Leave a setting alone | `lifecycle { ignore_changes = [setting] }` |
| Rename without a delete | `moved { from = OLD to = NEW }` on separate lines |
| Hide on the screen | `sensitive = true` |
| Set a variable from outside | `export TF_VAR_name=value` |
| Check the layout in CI | `terraform fmt -check -recursive` |
| Run the tests | `terraform test` |
| Is the code still the truth? | `terraform plan` on the main branch shows "No changes" |

**The review checklist for a Terraform pull request:**

1. Is the plan attached, and did I read it?
2. Is anything destroyed or replaced? Does it hold data?
3. Is there a secret in the code?
4. Is every rename covered by a `moved` block?
5. Do versions of providers and modules have a limit?
6. How do we go back if it goes wrong?

**About going back.** Terraform has no "undo" button. To go back, you bring the old code back with git (`git revert`, Lesson 0021) and apply it. This is a new change with its own plan. Deleted data does not return this way.

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Explain the difference between `count` and `for_each` with people in a waiting line.
2. Name the three places where a secret can leak in a Terraform project.
3. Why should a team apply production only from the main branch?
4. Which tool fits: "keep the app in the cluster always equal to git, day and night"?

### B. Command Practice (predict before running)

1. `for_each = toset(["blue", "blue", "red"])`: how many copies are made?
2. A resource has `count = 0`. What does `terraform plan` show, if the thing exists now?
3. You run `terraform plan -var service=Shop` in the `10-test` project. What happens?

### C. Output Reading

```text
  # docker_container.web has moved to docker_container.frontend
    resource "docker_container" "frontend" {
        id   = "3f1c..."
        name = "shop-web"
        # (18 unchanged attributes hidden)
    }

  # docker_container.api must be replaced
+/- resource "docker_container" "api" {
      ~ name = "shop-api-r7" -> "shop-api-r8" # forces replacement
    }

Plan: 1 to add, 0 to change, 1 to destroy.
```

1. What happens to the container `shop-web`?
2. Will there be a moment without any `shop-api` container?
3. Which block in the code produced the first part?

### D. Troubleshooting Scenario

A pipeline fails with `Error: Invalid for_each argument`. The message says that the value "depends on resource attributes that cannot be determined until apply". The code loops over IDs of networks that are created in the same project.

- **Hint 1**: What does Terraform know during the plan, and what does it not know?
- **Hint 2**: Could the loop use names that you wrote yourself?

### E. Practical Challenge

Extend `07-shop-map`. You destroyed its containers in 6.3, so first run `terraform apply` once. Then:

1. Add a field `enabled = optional(bool, true)` to each service.
2. Create containers only for services that are enabled.
3. Set `search` to `enabled = false` and check that only `search` is removed.
4. Show only the addresses of enabled services in the output.

### F. Competency Checklist

- [ ] I can choose between `count` and `for_each`, and explain the trap.
- [ ] I can rename a resource with a `moved` block.
- [ ] I can use the four lifecycle rules.
- [ ] I never write a secret in code, and I know that the state still contains secrets.
- [ ] I can write a small `terraform test`.
- [ ] I can describe the path of a change, from branch to apply.
- [ ] I can explain Terraform, OpenTofu, Ansible, Helm and ArgoCD in one sentence each.

### Multiple-Choice Assessment

#### Question 1
You manage 12 databases that have names. Now and then one is removed. Which loop do you choose?
- A) `count` with a list of names
- B) `for_each` with a map or a set of names
- C) 12 copied blocks
- D) A shell loop that runs `terraform apply` 12 times

#### Question 2
What does `sensitive = true` on a variable do?
- A) It encrypts the value in the state.
- B) It hides the value in normal plan and apply output.
- C) It deletes the value after the run.
- D) It stores the value in a secret store.

#### Question 3
You add `create_before_destroy = true` to a container with a fixed name. The next replacement fails. Why?
- A) Docker does not support Terraform.
- B) The old container still has that name when the new one is created.
- C) `lifecycle` works only in the cloud.
- D) The state is locked.

#### Question 4
Which check can find "this change would delete the database", without creating anything?
- A) `terraform fmt`
- B) `terraform validate`
- C) Reading the output of `terraform plan`
- D) `terraform init`

#### Question 5
New versions of an app should reach Kubernetes 20 times a day, and manual changes in the cluster should be repaired automatically. What fits best?
- A) Terraform on a laptop
- B) Ansible once a week
- C) ArgoCD with Helm or Kustomize
- D) Typing `kubectl edit`

---

## Answer Key

### Section A
1. With `count`, people are known by their position. When the first one leaves, everybody gets a new number. With `for_each`, people are known by their name. When one leaves, the others are not affected.
2. In the code (git), in the state, and in saved plans or logs.
3. There is only one real production. If people apply from different branches, each apply undoes the changes that are missing in that branch.
4. ArgoCD. It compares git and the cluster all the time and repairs differences.

### Section B
1. Two. A set has no duplicates, so `blue` counts once.
2. `1 to destroy`. Zero copies are wanted, and one exists.
3. The validation refuses it, because `S` is a capital letter. You see your own error message, and nothing is planned.

### Section C
1. Nothing. Only its nickname in the state changes. The real name stays `shop-web`.
2. No. `+/-` means that the new one is created before the old one is removed. The names are different (`r7`, `r8`), so both can exist for a moment.
3. A `moved` block, from `docker_container.web` to `docker_container.frontend`.

### Section D
During the plan the networks do not exist yet, so their IDs are unknown. But the *names* are known, because you wrote them. So loop over your own list of names, and read the ID *inside* the block:

```hcl
for_each = toset(["cart", "search"])
# inside the block:
network_id = docker_network.shop[each.key].id
```

This works if `docker_network.shop` uses the same names in its own `for_each`. The names are the keys, and they are known. Only the values are unknown until the apply, and that is allowed. (`network_id` stands for any setting that needs the ID.)

### Section E

```hcl
locals {
  active = { for name, s in var.services : name => s if s.enabled }
}

resource "docker_container" "service" {
  for_each = local.active
  # ... the rest stays the same
}

output "urls" {
  value = { for name, s in local.active : name => "http://localhost:${s.port}" }
}
```

In the variable type, add the line `enabled = optional(bool, true)`. With `search = { port = 8202, enabled = false }`, the plan says `1 to destroy`, and `cart` is not touched.

### Multiple-Choice Answers

**Question 1: B**
- **Why B is right**: each database keeps its own name as its address. Removing one touches only that one.
- **Why A is wrong**: removing one from the middle renumbers the others. Terraform would replace databases. That can destroy data.
- **Why C is wrong**: it works, but a new setting must be written 12 times, and one will be forgotten.
- **Why D is wrong**: every run would use the same state, so the runs would fight each other.

**Question 2: B**
- **Why B is right**: it only affects what is shown on the screen.
- **Why A is wrong**: the state contains the plain value. Encryption must come from the backend, or from OpenTofu's state encryption.
- **Why C is wrong**: the value is kept in the state. That "short life" idea is called ephemeral.
- **Why D is wrong**: Terraform does not send it anywhere by itself.

**Question 3: B**
- **Why B is right**: both exist for a moment, and a name can be used only once. Put a changing part in the name.
- **Why A is wrong**: you have used Docker with Terraform in three lessons.
- **Why C is wrong**: `lifecycle` is part of Terraform and works with every provider.
- **Why D is wrong**: a lock error looks different. It says `Error acquiring the state lock`.

**Question 4: C**
- **Why C is right**: the plan compares code, state and reality, and lists every delete.
- **Why A is wrong**: `fmt` only looks at spaces.
- **Why B is wrong**: `validate` checks the grammar. A delete is perfectly good grammar.
- **Why D is wrong**: `init` downloads plug-ins and prepares the backend.

**Question 5: C**
- **Why C is right**: ArgoCD watches git all the time, brings in new versions and repairs manual changes.
- **Why A is wrong**: Terraform works only when someone runs it. Laptops are not a safe place for production changes.
- **Why B is wrong**: once a week is far too slow, and nothing repairs drift in between.
- **Why D is wrong**: `kubectl edit` *creates* manual changes. Nobody reviews them.

---

## Where to go next

You have finished the Terraform part. Next comes the part about data. Go to **Lesson 0028: How Databases Store and Describe Data**. You will look inside a database, and see why one query takes a millisecond and another takes a minute.

## Further reading

- Yevgeniy Brikman, *Terraform: Up & Running*, 3rd edition (2022):
  - Chapter 5 "Terraform Tips and Tricks" (loops, conditions, deployment, gotchas)
  - Chapter 6 "Managing Secrets with Terraform"
  - Chapter 7 "Working with Multiple Providers"
  - Chapter 8 "Production-Grade Terraform Code"
  - Chapter 9 "How to Test Terraform Code"
  - Chapter 10 "How to Use Terraform as a Team"
- The book was written before `terraform test`, write-only settings and OpenTofu. For these, read the official documentation: `https://developer.hashicorp.com/terraform/language/tests` and `https://opentofu.org/docs/`.
