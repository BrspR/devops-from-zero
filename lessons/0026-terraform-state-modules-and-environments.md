# Lesson 0026: Terraform State, Modules and Environments

> Part 2 of 3 about Terraform (0025–0027). Everything here runs on your laptop with Docker. Cloud examples are marked **read along**.

## Before you start

**After this lesson you will be able to:**

- Explain what the state file is, and why it must never go into git.
- Store the state in a shared place and explain what a lock does.
- Notice when reality has moved away from your code, and repair it.
- Bring something that already exists under Terraform's care.
- Turn repeated code into a module with inputs and outputs.
- Lay out folders for dev, stage and prod, so that a mistake in one cannot break another.

**Read these lessons first:**

- Lesson 0025 (Terraform first steps): you need `init`, `plan`, `apply` and the plan symbols.
- Lesson 0003 (Docker): you will use containers and networks.
- Lesson 0021 (git): helpful for the part about versions.

**A plan for several sittings**

| Sitting | Read | Then do |
| :--- | :--- | :--- |
| First | Sections 1, 2, and 3.1 to 3.3 | 6.1 to 6.3: state, lock and drift |
| Second | 3.4 | 6.4 and 6.5: import, and a shared state |
| Third | 3.5 to 3.7 | 6.6 and 6.7: modules and environments |
| Fourth | Sections 4, 5 and 7 to 9 | The exercises |

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| State | A file where Terraform records what it created |
| Backend | The place where the state is kept |
| Local backend | The state is a file on your laptop. This is the default |
| Remote backend | The state is in a shared place, such as cloud storage or a database |
| Lock | A "do not disturb" sign: only one person may change the state at a time |
| Drift | Reality has changed, but the code has not |
| Import | Telling Terraform about a thing that already exists |
| Module | A folder of Terraform code that you can use many times |
| Root module | The folder where you run `terraform` |
| Child module | A module that the root module uses |
| Environment | One complete copy of the system, for one purpose: dev, stage or prod |
| Workspace | A way to keep several states for the same folder |
| Blast radius | How much can break when one thing goes wrong |

---

## 1. What Is It?

This lesson has three topics. They answer three questions that every team meets, in this order.

| Question | Topic |
| :--- | :--- |
| "How does Terraform remember what it made?" | **State** |
| "I am copying the same 30 lines again. Can I avoid that?" | **Modules** |
| "How do I test a change without touching real customers?" | **Environments** |

### State, in daily life

Think of the cloakroom in a theatre. You give your coat. The attendant gives you ticket number 47 and writes in a book: "47 = blue coat, hook 12". Later the attendant looks in the book and brings the right coat.

If the book is lost, the coats still hang there. But nobody knows which coat belongs to which ticket.

**State is Terraform's book.** Your code says `docker_container.web`. Docker knows the container by a long ID such as `3f1c9a...`. The state connects the two.

```text
   your code                 the state (the book)             the real thing
docker_container.web  ───►  web = container 3f1c9a...  ───►  running container 3f1c9a...
```

**In words**: the name on the left is yours. The ID on the right belongs to Docker. The line in the middle is stored in the state.

### Modules, in daily life

A baker has one cookie cutter in the shape of a star. The baker does not cut each star by hand. The cutter stays the same, and the dough can be different.

**A module is a cookie cutter for infrastructure.** You write the shape once. You use it many times with different values.

### Environments, in daily life

A theatre group rehearses before the show. The rehearsal room has the same script and the same scenes. But there is no audience. If someone falls, nobody has lost an evening.

- **dev** (development): the place to try things. It may break.
- **stage** (staging): the last rehearsal. It should look like production. It may have fewer and smaller servers, to save money. The rest should be the same.
- **prod** (production): the show, with real customers.

---

## 2. Why Do We Use It?

### Why does Terraform need a state at all?

Could Terraform not look at Docker each time and find its container by name? There are three problems with that.

1. **Names are not unique everywhere.** In some clouds, ten servers can have the same name.
2. **Terraform must know what is *its own*.** Imagine that Terraform sees a container that is not in your code. Is it an old one that it should delete? Or does it belong to a colleague? Without notes, it cannot know.
3. **Deleted code leaves no trace.** You remove a block from `main.tf`. Now nothing in the code mentions that container. Only the state still remembers it, so only the state makes a clean delete possible.

### Before and after

```text
BEFORE: state on one laptop, one big folder, copied code
  - A colleague cannot apply. The book is on your laptop.
  - Two people apply at once. The book gets mixed up.
  - A typing error in the dev part deletes something in prod.
  - A bug fix must be copied into six places. One is forgotten.

AFTER: shared state with a lock, modules, one folder per environment
  - Everybody reads the same book, one person at a time.
  - The dev folder does not know prod exists.
  - The fix is made once, in the module.
```

### Why must the state never go into git?

This is a very common beginner mistake. Git feels like the right place, because everything else goes there. There are three reasons against it.

1. **Secrets.** The state stores every value as readable text. If Terraform creates a database password, the password is in the file. Anyone who can read the repository can read it. Git also keeps old versions forever.
2. **Old copies.** You must remember to pull before you run and push after you run. One day somebody forgets. Then Terraform works with an old book and makes wrong decisions.
3. **No lock.** Git does not stop two people from running `apply` at the same moment.

If you did commit a state file already, you are in good company. Do this:

1. Treat every secret in it as leaked. Change those passwords.
2. Remove the file from git, and add it to `.gitignore`.
3. Move the state to a remote backend.

---

## 3. How Does It Work?

### 3.1 What is inside the state?

It is a JSON file. (JSON is a text format for data, with names and values.) Here is a small, shortened example:

```json
{
  "version": 4,
  "terraform_version": "1.17.3",
  "serial": 7,
  "lineage": "5c1e0d2a-...",
  "outputs": {},
  "resources": [
    {
      "mode": "managed",
      "type": "docker_container",
      "name": "web",
      "instances": [
        { "attributes": { "id": "3f1c9a...", "name": "shop-web" } }
      ]
    }
  ]
}
```

| Line | Meaning |
| :--- | :--- |
| `version` | The version of the file format |
| `terraform_version` | The Terraform that last wrote it |
| `serial` | A counter. It grows by one with every change |
| `lineage` | The "family name" of this state. It stops you from mixing up two different projects |
| `outputs` | The saved output values |
| `mode: managed` | Terraform created and controls this |
| `type` and `name` | Together they are your nickname: `docker_container.web` |
| `attributes` | Everything Terraform knows about the real thing, including its ID |

⚠️ **Never edit this file by hand.** One missing comma can stop the whole project. Use the `terraform state` commands instead. Do not write scripts that read the file either. Its format belongs to Terraform and may change. If a script needs a value, make it an `output`.

### 3.2 Backends: where the book is kept

```mermaid
flowchart LR
    A["Your laptop"] -- "1. take the lock" --> L["Lock"]
    A -- "2. read the state" --> S["Remote backend: shared state"]
    A -- "3. change real things" --> R["Real infrastructure"]
    A -- "4. write the new state" --> S
    A -- "5. give the lock back" --> L
    B["Colleague's laptop"] -. "must wait while the lock is taken" .-> L
```

**In words**: before Terraform works, it takes a lock. It reads the shared state. It changes the real things. It writes the new state. Then it gives the lock back. If a colleague starts at the same time, their Terraform sees the lock and stops with a message.

Common remote backends:

| Backend | Where the state lives |
| :--- | :--- |
| `s3` | Amazon S3 storage, or another store that speaks the same language |
| `gcs` | Google Cloud Storage |
| `azurerm` | Microsoft Azure storage |
| `pg` | A PostgreSQL database. We use this one in the lab |
| `http` | A web server. GitLab offers this for its projects |

A good remote backend gives you four things: everybody reads the same copy, it can lock, it can encrypt, and it keeps old versions so you can go back.

### 3.3 Drift

**Drift** means that reality has changed, but the code has not. Usually somebody fixed something by hand, at night, during a problem. That is human. The trouble comes later, when `apply` quietly undoes the fix.

When you run `plan`, Terraform first asks the real system about every item in its book. This step is called a **refresh**. Then it compares. So a plan with no code changes should say `No changes`. If it says something else, you have found drift.

You have two honest choices:

- **Reality is wrong**: run `apply`. Terraform puts things back.
- **Reality is right**: change the *code* to match. Then the plan becomes empty.

👉 **Now try 6.1 to 6.3.** Then come back.

### 3.4 Import

Many teams start using Terraform when a lot already exists. **Import** writes an existing thing into the book, so that Terraform can manage it from now on. It does not create anything and it does not change the thing.

You need two parts: a block that describes the thing, and its real ID.

👉 **Now try 6.4 and 6.5.**

### 3.5 Modules

A module is only a folder with `.tf` files. You have already written one. The folder where you run `terraform` is the **root module**.

When a root module uses another folder, that folder is called a **child module**.

```text
              inputs (variables)
 root module ────────────────────►  child module
 "live/dev"   name, port, text      "modules/web-page"
             ◄────────────────────   creates a container
              outputs (url)
```

**In words**: the root module gives values to the child. The child creates the resources. The child gives back answers. The root cannot look inside the child. It only sees the outputs. This is like a coffee machine: you press a button (input) and you get coffee (output).

One mistake is very common in a first module: a fixed name inside it, such as `name = "shop-web"`. It works once. The second use fails, because the name is already taken. So make names an input. Other good inputs are the things that differ between dev and prod, such as the size and the number of copies.

### 3.6 One state per environment

The most important design decision is: **which things share one state?**

```text
ONE BIG STATE                          SMALL STATES
┌───────────────────────────┐          ┌─────┐ ┌───────┐ ┌──────┐
│ dev + stage + prod        │          │ dev │ │ stage │ │ prod │
│ one mistake reaches all   │          └─────┘ └───────┘ └──────┘
└───────────────────────────┘          a mistake stays in its own box
```

**In words**: on the left, everything is in one book, so one wrong command can reach everything. On the right, each environment has its own book. A command in the dev folder cannot see prod. We say that the **blast radius** is smaller. (Separate states do not separate the *networks*. Lesson 0037 explains how to do that.)

A ship uses the same idea. Its hull is divided by walls. If one part fills with water, the ship still floats. You will meet these walls, called **bulkheads**, again in Lesson 0032.

Why so much care? A mistake in normal app code usually breaks one part of one app. A mistake in infrastructure code can break the network, the database and *all* apps at once. So infrastructure code needs more walls and more checks than other code.

### 3.7 Good modules: small, joined together, shown by example

**Keep them small.** Imagine one module with the network, the database and all apps of a company. What goes wrong?

- Every plan takes many minutes.
- Whoever changes one label needs the rights to change *everything*.
- One mistake can reach everything.
- Nobody understands all of it, and nobody reads a plan with a thousand lines. The one line about the deleted database is in there too.
- It is almost impossible to test.

So let each module do one thing.

**Join them.** Small modules work together like building bricks. The output of one is the input of the next. This is called **composition**.

```text
 module "servers" ──► output: group name ───┐
                                            ├──► module "shop-service" ──► output: url
 module "balancer" ─► output: address ──────┘
```

**In words**: one module only knows how to run a group of servers. Another only knows how to make a load balancer. Neither knows anything about the shop. A third module, `shop-service`, uses both and adds the shop's own settings. The first two can be used again for other services.

To make this work, a module should not go and look for things by itself. Give it what it needs as inputs, for example the network ID. Return everything useful as outputs. One input is nearly always worth having: `environment`. If every name contains it, such as `shop-dev` and `shop-prod`, nobody mixes them up.

**Show an example.** A child module cannot run alone. So put a small root module next to it that uses it:

```text
modules/web-page/      ← the module
examples/web-page/     ← a tiny project that uses it, with a README
tests/                 ← automatic tests that run the example
```

**In words**: the example does three jobs. You can try the module by hand. A test can run it automatically (Lesson 0027). And a colleague sees how to use it. A module can have several examples, one for each important way to use it. Each example gets its own test.

Here is a good trick: write the example *first*, before the module exists. You then think like a user: "what would I like to type?" The module becomes much nicer to use. So a good order for a new module is this. First decide what it must do and what you skip (the list in Lesson 0027, Section 3.8). Then write the example, then the small modules, and at the end the tests.

👉 **Now try 6.6 and 6.7.** You will write a small module and use it twice.

---

## 4. Decision Tree

```text
Where should the state live?
│
├── Only me, learning on my laptop ─────► local backend (the default)
├── A team, or a CI pipeline ───────────► remote backend with a lock
└── "Can I put it in git?" ─────────────► no

How should I separate environments?
│
├── dev / stage / prod ─────────────────► one FOLDER per environment, one state each
├── A quick throw-away copy to test ────► a WORKSPACE is fine
└── Network vs app inside prod ─────────► separate folders too, if they change
                                          at very different speeds

plan shows something I did not write. What now?
│
├── Somebody changed it by hand
│     ├── The change was wrong ─────────► apply (puts it back)
│     └── The change was right ─────────► write it into the code
├── The thing exists, but Terraform wants to create it ─► import
└── Terraform should stop managing it, but it must stay ► removed block
```

---

## 5. Tradeoffs

### Folders or workspaces for environments?

A **workspace** keeps a second state for the *same* folder. You switch with a command. A **folder per environment** means separate files and separate states.

| Question | Workspaces | One folder per environment |
| :--- | :--- | :--- |
| How much code do you copy? | None | A little (modules keep it small) |
| Can you see what exists by looking at the files? | No | **Yes** |
| Can dev and prod have different logins? | Not easily: they share one backend | **Yes** |
| How easily can you hit the wrong environment? | Easily: you must remember where you are | Harder: the folder name is in your prompt |
| Best for | Short experiments | dev, stage, prod |

**Rule of thumb**: use folders for environments that live long. Use workspaces for copies that live for an afternoon.

### One big state or many small ones?

| | One big state | Many small states |
| :--- | :--- | :--- |
| Speed of `plan` | Slow when large | Fast |
| Blast radius | Everything | One part |
| Create everything with one command | Yes | No, you run it per folder |
| Sharing values between parts | Direct | Needs an extra step |

Start small and split when it hurts. Split first by environment. Then split things that change rarely (the network) from things that change daily (the apps).

### Should everything be a module?

No. A module that wraps a single resource, with the same settings under new names, only adds a layer to read. Make a module when you use a *group* of things more than once, or when you want to hide details that others should not have to know.

The big win comes in a company with many teams. One module can describe "how we run a service here": the servers, the scaling, the load balancer and the alarms. Each team then runs its own service with ten lines. The hard thinking was done once, and everybody gets the tested version. The experts no longer have to build every service themselves, so nobody waits for them. When a company rule changes, they publish a new version of the module, and each team moves to it.

---

## 6. Hands-on

If you use OpenTofu, type `tofu` instead of `terraform`. Outputs are examples. Your IDs will differ.

### 6.1 Look inside the state

1. Create the folder structure for this lesson:
   ```bash
   mkdir -p ~/tf-lab/04-state
   ```
   ```bash
   cd ~/tf-lab/04-state
   ```
2. Create `main.tf` with `nano main.tf`:
   ```hcl
   terraform {
     required_providers {
       docker = {
         source  = "kreuzwerker/docker"
         version = "~> 4.0"
       }
       random = {
         source  = "hashicorp/random"
         version = "~> 3.6"
       }
     }
   }

   provider "docker" {}

   resource "docker_network" "shop" {
     name = "shop-net"
   }

   resource "random_password" "db" {
     length  = 20
     special = false
   }
   ```
   **New here**: `docker_network` creates a Docker network. `random_password` comes from the `random` provider and invents a password. `length = 20` is the number of characters. `special = false` means letters and digits only.
3. Prepare and apply. Type `yes` when asked:
   ```bash
   terraform init
   ```
   ```bash
   terraform apply
   ```
   **What you should see**: `Apply complete! Resources: 2 added, 0 changed, 0 destroyed.`
4. List what is in the book:
   ```bash
   terraform state list
   ```
   **What you should see**:
   ```text
   docker_network.shop
   random_password.db
   ```
5. Look at one entry:
   ```bash
   terraform state show docker_network.shop
   ```
   **What you should see**: the network with all its details, including a long `id`. That ID is the link to the real thing.
6. Now ask for the password:
   ```bash
   terraform state show random_password.db
   ```
   **What you should see**: `result = (sensitive value)`. Terraform hides it. Good.
7. But look at the file itself:
   ```bash
   grep '"result"' terraform.tfstate
   ```
   **What you should see**: the password, in plain text.
   ```text
               "result": "k3Zq...",
   ```

That last step is the best argument against putting state in git. The screen hides the secret. The file does not.

### 6.2 See a lock with your own eyes

Even the local state has a lock.

1. In your first terminal, start an apply, but do not finish it:
   ```bash
   terraform apply -replace=random_password.db
   ```
   `-replace` asks for a new copy of one resource. Terraform shows a plan and waits for your `yes`. **Do not answer yet.** It is holding the lock.
2. Open a second terminal and go to the same folder:
   ```bash
   cd ~/tf-lab/04-state
   ```
3. Ask for a plan there:
   ```bash
   terraform plan
   ```
   **What you should see** (shortened):
   ```text
   Error: Error acquiring the state lock

   Lock Info:
     ID:        1c6e6f0e-...
     Operation: OperationTypeApply
     Who:       you@laptop
     Created:   2026-...
   ```
   **How to read it**: somebody is busy. `Who` and `Created` tell you who, and since when. In a team, you ask that person.
4. Go back to the first terminal and type `no`. The lock is released.
5. Run `terraform plan` again in the second terminal. It works now.

### 6.3 Create drift and find it

1. Delete the network by hand, as a tired colleague might do:
   ```bash
   docker network rm shop-net
   ```
2. Ask Terraform only about drift:
   ```bash
   terraform plan -refresh-only
   ```
   **What you should see**: a message that objects have changed outside of Terraform, and `docker_network.shop has been deleted`. `-refresh-only` means: "Compare your book with reality. Do not plan any repair."
3. Repair it:
   ```bash
   terraform apply
   ```
   **What you should see**: `Plan: 1 to add, 0 to change, 0 to destroy.` Type `yes`. The network is back.

☕ **A good place to stop.** Your files stay as they are.

### 6.4 Import something that already exists

1. Create a network by hand. Imagine it was made two years ago:
   ```bash
   docker network create legacy-net
   ```
   **What you should see**: a long ID. Copy it.
2. Create `import.tf` with `nano import.tf`. Put your own ID in it:
   ```hcl
   import {
     to = docker_network.legacy
     id = "PASTE-YOUR-LONG-ID-HERE"
   }

   resource "docker_network" "legacy" {
     name = "legacy-net"
   }
   ```
   **Line by line**: `import` is an instruction for the next apply. `to` is the address in your code. `id` is the real thing. The `resource` block describes how it should look.
3. Preview:
   ```bash
   terraform plan
   ```
   **What you want to see**:
   ```text
   Plan: 1 to import, 0 to add, 0 to change, 0 to destroy.
   ```
   ⚠️ **If the plan wants to change or replace the thing, stop.** It means that your block does not describe the real thing well enough. Compare, adjust the block and plan again. For example, if the plan shows `~ driver = "x" -> "y"`, the real thing has the left value. Write `driver = "x"` into your block. Only apply when nothing would be destroyed.
   **If you are stuck**: delete `import.tf`, remove the practice network with `docker network rm legacy-net`, and continue with 6.5.
4. Apply it:
   ```bash
   terraform apply
   ```
   **What you should see**: `Apply complete! Resources: 1 imported, 0 added, 0 changed, 0 destroyed.`
5. Remove the `import { ... }` block from the file. It has done its job. Keep the `resource` block.

There is also an older way, the command `terraform import docker_network.legacy <ID>`. It writes to the state at once, without a preview. The block is safer.

### 6.5 Move the state to a shared place

We use a PostgreSQL database in a container as the remote backend. (PostgreSQL, often called Postgres, is a popular database. Lesson 0028 teaches it.) In a company it would be cloud storage or a real database server. The idea is the same.

1. Start the database:
   ```bash
   docker run -d --name tf-state-db -e POSTGRES_PASSWORD=practice-only -p 127.0.0.1:5433:5432 postgres:17
   ```
   **What each part means**: `-d` runs it in the background. `-e` sets the password. It is a practice password for your laptop. `-p 127.0.0.1:5433:5432` opens it on port 5433, for your laptop only.
   **What you should see**: a long container ID.
2. Tell Terraform where the database is. We use an environment variable, so that the password does not land in your Terraform files:
   ```bash
   export PG_CONN_STR='postgres://postgres:practice-only@localhost:5433/postgres?sslmode=disable'
   ```
   This works only in this terminal. The line is still in the history of your shell. That is fine for a practice password. Lesson 0027 shows better ways.
   `sslmode=disable` turns off encryption. That is acceptable on your own laptop and nowhere else.
3. Create `backend.tf` with `nano backend.tf`:
   ```hcl
   terraform {
     backend "pg" {}
   }
   ```
   `backend "pg"` means "keep the state in Postgres". The braces are empty, because the address comes from the environment variable.
4. Move the state:
   ```bash
   terraform init -migrate-state
   ```
   Terraform asks if it should copy the existing state to the new backend. Type `yes`.
   **What you should see**: `Successfully configured the backend "pg"!`
   **If you see `connection refused`, `connection reset` or `EOF`**: the database is still starting. Wait ten seconds and run the command again.
   **If you opened a new terminal in between**: it does not know the address any more. Repeat step 2 there.
5. Check that nothing changed in the real world:
   ```bash
   terraform plan
   ```
   **What you should see**: `No changes.` The book has moved. The things are the same.
6. Look at the state in the database:
   ```bash
   docker exec tf-state-db psql -U postgres -c "SELECT id, name FROM terraform_remote_state.states;"
   ```
   **What you should see**:
   ```text
    id |  name
   ----+---------
     1 | default
   (1 row)
   ```
   `default` is the name of the first workspace.

⚠️ The old local file `terraform.tfstate` may still be there, together with a `.backup` file. Both can contain the password. In a real project, delete them once the plan says `No changes`.

7. Clean up. Destroy the resources first, then the database. **If you remove the database first, you lose the book.**
   ```bash
   terraform destroy
   ```
   ```bash
   docker rm -f -v tf-state-db
   ```
   `-f` stops and removes the container. `-v` also removes its data.

☕ **Another good place to stop.** The next part begins with a new folder.

### 6.6 Write a module

Now we build this layout:

```text
~/tf-lab/05-shop/
├── modules/
│   └── web-page/          ← the cookie cutter
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── live/
    ├── dev/main.tf        ← one cookie, with its own state
    └── prod/main.tf       ← another cookie, with its own state
```

**In words**: `modules` holds the shapes. `live` holds the things that really run. Each folder in `live` is one environment, and you run `terraform` there.

1. Create the folders:
   ```bash
   mkdir -p ~/tf-lab/05-shop/modules/web-page ~/tf-lab/05-shop/live/dev ~/tf-lab/05-shop/live/prod
   ```
2. Go to the module folder:
   ```bash
   cd ~/tf-lab/05-shop/modules/web-page
   ```
3. Create `variables.tf`. These are the inputs:
   ```hcl
   variable "name" {
     description = "Name of the container"
     type        = string
   }

   variable "port" {
     description = "Port on the laptop"
     type        = number
   }

   variable "message" {
     description = "Text shown on the page"
     type        = string
     default     = "Hello"
   }
   ```
   `name` and `port` have no default, so whoever uses the module **must** give them. `message` is optional.
4. Create `main.tf`:
   ```hcl
   terraform {
     required_providers {
       docker = {
         source  = "kreuzwerker/docker"
         version = "~> 4.0"
       }
     }
   }

   locals {
     page = "<h1>${var.message}</h1>\n<p>served by ${var.name}</p>\n"
   }

   resource "docker_image" "nginx" {
     name         = "nginx:1.28-alpine"
     keep_locally = true
   }

   resource "docker_container" "this" {
     name  = var.name
     image = docker_image.nginx.image_id

     ports {
       internal = 80
       external = var.port
     }

     upload {
       file    = "/usr/share/nginx/html/index.html"
       content = local.page
     }
   }
   ```
   **New here**:
   - `locals { ... }` gives a name to a value that you use inside the module. It is a sticky note, not an input. The user of the module cannot change it. You read it with `local.page` (without the "s"). It is also good for mysterious values that appear in several places. `local.http_port` says more than `80`.
   - `"this"` is a common nickname when a module has only one main thing of a type.
   - There is **no** `provider "docker" {}` block. A child module says *which* provider it needs. The root module decides *how to connect*.
5. Create `outputs.tf`:
   ```hcl
   output "url" {
     description = "Address of the page"
     value       = "http://localhost:${var.port}"
   }
   ```

### 6.7 Use the module for dev and prod

1. Go to the dev folder:
   ```bash
   cd ~/tf-lab/05-shop/live/dev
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

   module "shop_page" {
     source = "../../modules/web-page"

     name    = "shop-dev"
     port    = 8101
     message = "Hello from DEV"
   }

   output "url" {
     value = module.shop_page.url
   }
   ```
   **Line by line**:

   | Line | Meaning |
   | :--- | :--- |
   | `module "shop_page" {` | Use a module, and call this copy `shop_page` |
   | `source = "../../modules/web-page"` | Where the module is: two folders up, then down |
   | `name`, `port`, `message` | The inputs |
   | `module.shop_page.url` | Read the output `url` of that copy |

3. Start it:
   ```bash
   terraform init
   ```
   ```bash
   terraform apply
   ```
   **What you should see in the plan**: addresses that begin with the module name, such as `module.shop_page.docker_container.this`.
4. Visit the page:
   ```bash
   curl http://localhost:8101
   ```
   **What you should see**: `<h1>Hello from DEV</h1>` and a second line. If the connection fails, wait a few seconds and try again. The web server may still be starting.
5. Now prod. Copy the file:
   ```bash
   cp ~/tf-lab/05-shop/live/dev/main.tf ~/tf-lab/05-shop/live/prod/main.tf
   ```
6. Go there:
   ```bash
   cd ~/tf-lab/05-shop/live/prod
   ```
7. With `nano main.tf`, change three values: `name = "shop-prod"`, `port = 8102`, `message = "Hello from PROD"`.
8. Run `terraform init`, then `terraform apply`.
9. Prove that the two are separate. Go back to dev:
   ```bash
   cd ~/tf-lab/05-shop/live/dev
   ```
   ```bash
   terraform state list
   ```
   **What you should see**: only the dev things. This folder does not know that prod exists. Even a `terraform destroy` here cannot touch prod.
10. Clean up: run `terraform destroy` in `live/dev`, and again in `live/prod`.

---

## 7. Configuration Line by Line

### 7.1 Read along: a remote backend in S3

📖 **Do not run this.** It needs a cloud account. You will see this block in almost every company that uses AWS.

```hcl
terraform {
  backend "s3" {
    bucket       = "example-shop-terraform-state"
    key          = "prod/shop-page/terraform.tfstate"
    region       = "eu-central-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

| Line | Meaning |
| :--- | :--- |
| `backend "s3"` | Keep the state in S3, the file storage of AWS |
| `bucket` | The name of the storage box. A **bucket** is like a top-level folder with a world-wide unique name |
| `key` | The path of the file inside the bucket. **Every root folder needs its own key** |
| `region` | Which data centre area |
| `encrypt = true` | Store the file encrypted |
| `use_lockfile = true` | Create a small lock file next to the state while somebody works |

Two notes about this block:

- **You cannot use variables here** in classic Terraform. The backend is read before the variables are. People copy the block and forget to change `key`. Then two projects write into the same book. Check `key` twice.
- Older articles and books use `dynamodb_table = "..."` for the lock. DynamoDB is an AWS database. The lock file arrived later (Terraform 1.10), and the DynamoDB way is now **deprecated**, which means "still works, will be removed".

Switch on **versioning** for the bucket as well. Then S3 keeps older copies of the state, and you can go back after an accident.

Why do so many teams choose file storage like S3 for the state? The cloud runs it for you. It almost never loses a file. It costs very little. And it can encrypt, lock and keep old versions. Give the bucket four protections: versioning, encryption, a block on all public access, and `prevent_destroy` (Lesson 0027) so that nobody deletes it by accident.

**Less copying.** You can put the lines that are the same everywhere into one small file, for example `backend.hcl`, with `bucket`, `region` and `encrypt`. In each folder you then write only the `key`. You join the two parts when you prepare the folder:

```bash
terraform init -backend-config=backend.hcl
```

This is called a **partial configuration**. The `key` must still be different in every folder.

### 7.2 Where can a module come from?

```hcl
module "shop_page" {
  source = "git::https://git.example.com/infra/modules.git//web-page?ref=v1.2.0"
  name   = "shop-prod"
  port   = 8102
}
```

| Part | Meaning |
| :--- | :--- |
| `git::https://...modules.git` | Download from this git repository |
| `//web-page` | The folder inside the repository. The **double** slash is needed |
| `?ref=v1.2.0` | Exactly this version. `v1.2.0` is a git tag (Lesson 0021) |

Why does the version matter? Look at this picture:

```text
Without versions                 With versions
 dev  ─┐                          dev  ──► module v1.3.0  (new, being tested)
       ├─► modules/web-page       prod ──► module v1.2.0  (known to work)
 prod ─┘
 one edit reaches both            each one moves when you decide
```

**In words**: on the left, both environments use the same folder. When you change the module for a test in dev, the next prod apply gets the change too. On the right, each environment names a version. You try v1.3.0 in dev. When it works, you change one number in prod.

`ref` could also be a branch name or a commit hash. A tag is better than both. A branch moves: tomorrow the same name can give you other code. A commit hash never moves, but nobody can read it. A tag stays in place *and* has a friendly name.

While you write a module on your own laptop, use the local path from 6.7. Then you see each edit at once, without a new version every time. Use versions for the environments that you share with others.

If the module repository is private, Terraform needs a login for it. Use an SSH address and your SSH key (Lesson 0021). Never write a password into the `source` line.

There are also public libraries of ready-made modules, called **registries**. A module from there looks like this: `source = "terraform-aws-modules/vpc/aws"`, with a separate line `version = "~> 5.0"`. Modules in the public registry follow fixed rules: a naming scheme, a README, the usual file names and version tags. You can start quickly with one. But it is code from strangers that runs with your cloud login. Read it, and use a fixed version. Companies can also run a private registry for their own modules.

A version number has three parts: `MAJOR.MINOR.PATCH`. You know them from Lesson 0013, section 3.3. For a module they mean:

- **PATCH** grows for a bug fix. It is safe to take.
- **MINOR** grows for a new feature that breaks nothing.
- **MAJOR** grows when users must change their own code.

### 7.3 A typical folder layout for a company

```text
live/
├── dev/
│   ├── network/        ← changes twice a year
│   ├── database/       ← holds data, handle with care
│   └── shop-page/      ← changes every day
├── stage/
│   └── ... the same three
└── prod/
    └── ... the same three
modules/                ← usually its own git repository, with versions
├── network/
├── database/
└── web-page/
```

**In words**: first split by environment, then split by part. Each folder at the end has its own state. An app change cannot delete the network by accident, because the network is not in that state.

A few habits make such a layout pleasant to use:

- **Two repositories.** `modules` holds the building plans. `live` holds the houses that were built from them.
- **Extra folders next to the environments.** Many teams have `mgmt` for the tools of the team itself, such as the CI server. They have `global` for things that belong to all environments, such as user accounts and the state bucket.
- **The same path everywhere.** The folder `prod/database` keeps its state under the key `prod/database/terraform.tfstate`. Then everybody can guess where a state is.
- **The same file names everywhere.** `main.tf`, `variables.tf` and `outputs.tf` are the minimum. Some teams add `providers.tf` for the connections, and `dependencies.tf` for all `data` blocks. Terraform does not care about the names. Your colleagues do. When `main.tf` becomes long, split it by topic, for example `main-users.tf` and `main-storage.tf`. With the same first word, these files stay together in the list. If a folder needs ten files, it probably wants to be several smaller modules.

**One tool name you will hear: Terragrunt.** It is a small program around Terraform or OpenTofu that fills in the repeated backend lines, sets the key from the folder path, and can run many folders with one command.

With Terragrunt, an environment folder needs only one short file. It says which module to use, in which version, and with which input values. The provider and backend lines are not copied into each folder. To move prod to a new version, you change one number.

How does the shop page find the database address, if the database is in another folder? There are two common ways:

1. **Look it up in the real world** with a `data` source, for example by name.
2. **Read the outputs of the other state** with `terraform_remote_state`:
   ```hcl
   data "terraform_remote_state" "database" {
     backend = "s3"
     config = {
       bucket = "example-shop-terraform-state"
       key    = "prod/database/terraform.tfstate"
       region = "eu-central-1"
     }
   }
   ```
   Then `data.terraform_remote_state.database.outputs.address` gives the value. This way only reads. The shop page cannot change or break the state of the database. The catch is that whoever runs this must be allowed to read the *whole* other state, including its secrets. So many teams prefer way 1.

**Where should this lookup stand?** Not inside the reusable module. Give the module a plain input such as `database_address`, and do the lookup in the environment folder that calls it. Then the module does not need to know where another team keeps its state. You can test it with any address, and use it in other projects.

### 7.4 Read along: one project, several places

A `provider` block describes one connection: one region and one account. What if you need two? Then you give the second one a nickname, called an **alias**:

```hcl
provider "aws" {
  region = "eu-central-1"
}

provider "aws" {
  alias  = "backup"
  region = "eu-west-1"
}

module "database_copy" {
  source    = "../../modules/database"
  providers = { aws = aws.backup }
}
```

| Line | Meaning |
| :--- | :--- |
| `provider "aws" { region = ... }` | The normal connection. Everything uses it, unless you say something else |
| `alias = "backup"` | The nickname of the second connection |
| `providers = { aws = aws.backup }` | "Inside this module, `aws` means the connection `backup`" |

For a single resource you write `provider = aws.backup` instead.

This example keeps a copy of the database in another part of the world. If a whole region fails, the copy is still there.

Another use is a second *account*. The block then contains `assume_role`, with the role that Terraform should take in the other account (Lesson 0027 explains roles).

**The rule for modules.** Do not write `provider` blocks inside a child module. The module would then decide the region and the login for everybody. Each block also starts its own helper process, so many of them make every plan slow. The root module makes the connections and hands them in. If a module needs two connections, it says so in `required_providers`, with the line `configuration_aliases = [aws.main, aws.backup]`.

**Use this rarely.** Three warnings:

1. **It ties places together.** You have a second region in case the first one fails. But if both are in one state, `plan` must talk to both. On the day when one region is down, Terraform cannot work in the other one either. Separate projects are safer. An alias is right when the parts really belong together. The same is true for two accounts, or for two different providers in one project.
2. **Running in several regions at once is hard.** The network between them is slow. You must decide who may write to the database. Two regions must not invent the same order number. And some countries have rules about where data may be stored. Lessons 0029 and 0030 explain the data part.
3. **Do not create a cluster and fill it in the same project.** The Kubernetes provider needs the address of the cluster before the cluster exists. Terraform cannot order this safely. Create the cluster in one project, and put the apps in with another one, or with ArgoCD.

And several cloud *companies*? Large firms often have more than one, for example after buying another firm. It is seldom a goal in itself, because the team must know everything twice. If you must, keep each cloud in its own project.

---

## 8. What Can You Change?

### State commands you may need

| Command | What it does | Danger |
| :--- | :--- | :--- |
| `terraform state list` | Lists everything in the book | None |
| `terraform state show ADDRESS` | Shows one entry | Shows many details, but hides sensitive values |
| `terraform state pull` | Prints the whole state | ⚠️ Prints secrets |
| `terraform state mv OLD NEW` | Changes a nickname in the book | Medium. A `moved` block is better (Lesson 0027) |
| `terraform state rm ADDRESS` | Forgets a thing. The real thing stays | Medium. Terraform will not manage it any more |
| `terraform force-unlock LOCK_ID` | Removes a stuck lock | ⚠️ Only when you are sure that nobody is working |

### Stop managing something, but keep it alive

Since Terraform 1.7 you can write this in your code, so that others can review it:

```hcl
removed {
  from = docker_network.legacy

  lifecycle {
    destroy = false
  }
}
```

`from` is the thing to forget. `destroy = false` means "do not delete the real one". Remove the old `resource` block at the same time.

### Workspaces

| Command | What it does |
| :--- | :--- |
| `terraform workspace list` | Shows all workspaces. `*` marks the active one |
| `terraform workspace new test1` | Creates one and switches to it |
| `terraform workspace select default` | Switches back |
| `terraform workspace delete test1` | Deletes an empty one |

In code, `terraform.workspace` gives the current name. For example, `name = "shop-${terraform.workspace}"` gives every copy its own container name.

Behind the scenes there is no magic. Each workspace has its own state file, in its own path of the *same* backend. Switching the workspace means "read another file from now on".

### Scripts and other texts in their own files

Sometimes a resource needs a longer text, such as a start-up script or a config file. Do not write a long script in the middle of your `.tf` file. Two languages in one file are hard to read, and your editor cannot help you. Put the text in its own file and fill in the values:

```hcl
content = templatefile("${path.module}/page.html.tpl", {
  shop_name = var.name
})
```

`templatefile` reads the file and replaces `${shop_name}` in it with the value. The file knows only the names that you hand over here. So you write `${shop_name}` in it, and not `${var.name}`. `path.module` means "the folder of this module". The next block explains why it is needed.

> #### 🔎 Going deeper (optional, skip on first read)
>
> - **Path traps in modules.** In a child module, `./page.html` means the folder where you *run* Terraform, not the folder of the module. Write `${path.module}/page.html` when a module brings its own files. There are two relatives: `path.root` is the folder of the root module, and `path.cwd` is the folder where the command was started. The last two are usually the same.
> - **Nested blocks or separate resources?** Some clouds let you write firewall rules inside the firewall block, or as separate resources. Do not mix both ways for one firewall. They overwrite each other. In a module, separate resources are better, because users can then add their own rules. For this they need the ID of the firewall, so give it to them as an `output`.
> - **Chicken and egg.** The bucket that stores the state must exist before the first state can be stored there. Teams create it once by hand or with a small separate project that has a local state. They then migrate that state into the new bucket. To delete the bucket one day, go the same way backwards: move the state back to the laptop first, then destroy. The good news: one bucket can hold the states of all projects of an account, so you do this once.
> - **What does a lock need?** Two people may try at the same moment, and only one may win. So the store must be able to say "write this, but only if it does not exist yet", and everybody must see the result at once. Lesson 0030 explains why this is harder than it sounds.
> - **Encrypted state.** OpenTofu (from version 1.7) can encrypt the state itself, before it leaves your laptop. Terraform relies on the backend for encryption.
> - **Generated code for imports.** With an `import` block and no `resource` block, `terraform plan -generate-config-out=generated.tf` writes a first draft of the resource for you. Always read and clean the draft.

---

## 9. Troubleshooting: Three Stories

### Story 1: "Error acquiring the state lock", and nobody is working

1. **Symptom**: every command stops with the lock message.
2. **Gather**: read `Who` and `Created` in the message. Perhaps it says that your CI server started two hours ago. (CI is the system that runs jobs automatically, Lesson 0013.)
3. **Ask first**: is that job still running? Look at it. Ask your team.
4. **Cause**: the job was killed in the middle. It never gave the lock back.
5. **Fix**: only when you are sure, use the ID from the message:
   ```bash
   terraform force-unlock 1c6e6f0e-...
   ```
   With the `pg` backend you do not need this. The lock disappears by itself when the connection ends.
6. **Afterwards**: run `terraform plan`. The killed job may have done half of its work.

### Story 2: "Terraform wants to create everything again"

1. **Symptom**: you run `plan` in a project that has worked for months. It says `Plan: 24 to add, 0 to change, 0 to destroy.`
2. **Stop. Do not apply.** The things already exist. Terraform is reading an empty book.
3. **Gather**: check these four things, one at a time.
   - `pwd`: are you in the right folder?
   - `terraform workspace show`: are you in the right workspace?
   - The `key` in the backend block: did someone change it?
   - Is there a local `terraform.tfstate`, while the team uses a remote one?
4. **Typical cause**: a wrong workspace, or a changed `key`.
5. **Fix**: go back to the right folder, workspace or key. Run `terraform init` if the backend block changed. The plan should then say `No changes`.
6. **If the state is really lost**: restore an older version from the bucket. If there is none, import the things one by one. It is slow, but possible. This is why bucket versioning matters.

### Story 3: "The module cannot find the Docker provider"

1. **Symptom**: `terraform init` says that it cannot find `hashicorp/docker`. You never wrote `hashicorp/docker`.
2. **Gather**: look for `required_providers` in the module folder.
3. **Cause**: the child module uses `docker_container`, but it does not say where the `docker` plug-in comes from. So Terraform guesses `hashicorp/docker`, which does not exist.
4. **Fix**: add the `required_providers` block with `source = "kreuzwerker/docker"` to the **module**, not only to the root folder.
5. **Remember**: every module that uses a provider not made by HashiCorp needs this block.

### If you see X, look at Y

| What you see | Where to look |
| :--- | :--- |
| `Module not installed` | Run `terraform init` after you add a module or change its `source` |
| `Missing required argument` in a module block | An input without a default. Give it a value |
| `Unsupported attribute` on `module.x.y` | The module has no output `y`. Add it to `outputs.tf` |
| `Backend configuration changed` | Run `terraform init -migrate-state` to move the state, or `-reconfigure` if you want to use the new place without copying |
| `Resource already managed by Terraform` during import | It is already in the book. Check with `terraform state list` |
| A good plan, but the apply says "already exists" | The plan compares the code with the state. It does not search the whole system for things made by hand. Import the thing, or choose another name |
| A new file called `errored.tfstate` | Terraform changed real things, but could not save the state in the shared place. Keep this file. When the connection works again, upload it with `terraform state push errored.tfstate`, and then delete it |

---

## 10. Key Callouts

### ⚠️ Exam Alert

- The state maps your resource addresses to real IDs. The default file name is `terraform.tfstate`.
- `sensitive` hides a value on the screen. It does **not** hide it in the state.
- `terraform state rm` does not delete the real thing. `terraform destroy` does.
- `terraform init` is needed after you change the backend, a provider or a module source.
- Backend blocks do not accept normal variables in Terraform.
- A value from a child module is visible only if the module has an `output` for it.

### 🧠 Retrieval Practice

1. Give three reasons why the state should not be in git.
2. What does a lock protect you from?
3. Why are folders better than workspaces for dev and prod?

### ⚡ Common Mistake

Copying a folder to make a new project, and forgetting to change the backend `key`. Now two projects share one state. The second project's plan wants to delete everything of the first project. If you ever see a plan that destroys things you do not recognise, check the `key` before anything else.

### 📋 Key Concept

**The code is your wish. The state is the memory. The real world is the truth.** A healthy project is one where all three agree, and `terraform plan` says `No changes`.

### 💡 Pro Tip

Before a risky change, save a copy of the state in a safe place outside git:

```bash
terraform state pull > ~/state-backup.json
```

⚠️ This file contains secrets. Delete it when you are done.

### 🔬 Hands-On Exercise

Use a workspace to run a second, short-lived copy.

1. Go to `~/tf-lab/05-shop/live/dev`.
2. In `main.tf`, change the name to `name = "shop-dev-${terraform.workspace}"`, and the port to `port = terraform.workspace == "default" ? 8101 : 8111`. The part with `?` means "if this is true, use the first value, otherwise the second".
3. Run `terraform apply`. The container `shop-dev-default` starts on port 8101.
4. Run `terraform workspace new test1`.
5. Run `terraform apply` again.
   **What you should see**: `2 to add`. This workspace has an empty book, so it creates a second copy.
6. Run `docker ps | grep shop-dev`. **What you should see**: two containers.
7. Run `terraform destroy`. Then run `terraform workspace select default` and `terraform destroy` again.
8. Run `terraform workspace delete test1`.

Think about step 7. Did you have to remember which workspace you were in? That is the weakness of workspaces.

---

## 11. Cheat Sheet

| Goal | Command or code |
| :--- | :--- |
| List everything in the state | `terraform state list` |
| Show one item | `terraform state show ADDRESS` |
| Look for drift only | `terraform plan -refresh-only` |
| Force a new copy of one thing | `terraform apply -replace=ADDRESS` |
| Import with a preview | `import { to = ... id = "..." }` then `terraform plan` |
| Forget a thing but keep it alive | `removed { from = ... lifecycle { destroy = false } }` |
| Move the state to a new backend | `terraform init -migrate-state` |
| Share backend settings between folders | `terraform init -backend-config=backend.hcl` |
| Fill values into a text file | `templatefile("${path.module}/file.tpl", { name = var.name })` |
| Wait for a lock instead of failing | `terraform plan -lock-timeout=5m` |
| Remove a stuck lock | `terraform force-unlock LOCK_ID` |
| Use a local module | `source = "../../modules/web-page"` |
| Use a module version from git | `source = "git::https://...modules.git//web-page?ref=v1.2.0"` |
| Read a module output | `module.NAME.OUTPUT` |
| Which workspace am I in? | `terraform workspace show` |

**A `.gitignore` for every Terraform repository:**

```text
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
*.tfvars
```

The last line blocks all value files, because some contain secrets. If you have value files without secrets that should be shared, name an exception, for example `!dev.tfvars`.

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Use the cloakroom picture to explain what happens when the state is lost.
2. What is the difference between a root module and a child module?
3. What are the two honest ways to deal with drift?
4. Why should prod name an exact module version?

### B. Command Practice (predict before running)

1. You run `terraform state rm docker_network.shop` and then `terraform plan`. The `resource` block is still in your code. What will the plan say?
2. You are in `live/dev` and run `terraform destroy`. What happens to the prod container?
3. You add a new `module` block and run `terraform plan` directly. What happens?

### C. Output Reading

```text
Error: Error acquiring the state lock

Lock Info:
  ID:        77b0c1de-...
  Path:      example-shop-terraform-state/prod/shop-page/terraform.tfstate
  Operation: OperationTypeApply
  Who:       ci-runner@build-1
  Created:   2026-11-03 09:12:44 UTC
```

1. Who holds the lock, and on which project?
2. What was that person or job doing?
3. What should you do before you think about `force-unlock`?

### D. Troubleshooting Scenario

A colleague copies `live/dev/shop-page` to `live/dev/cart-page`. They change the module inputs and run `terraform init` and `terraform plan`. The plan says that it will **replace** the running shop page container with one called `cart`.

- **Hint 1**: What else did they copy, besides the module block?
- **Hint 2**: Which line in the backend block must be different for every folder?

### E. Practical Challenge

Add a third environment, `stage`, to `~/tf-lab/05-shop`.

1. It runs on port 8103 and says "Hello from STAGE".
2. The module gets a new optional input, `restart_policy`, with the default `"no"`.
3. Only stage uses `"unless-stopped"`.
4. Prove that dev and prod are not changed by the new input. Apply dev and prod first, then change the module, then run `terraform plan` in both.

### F. Competency Checklist

- [ ] I can explain the state to a beginner, with an everyday picture.
- [ ] I know why the state must not be in git, and what to do if it happened.
- [ ] I can move a state to a remote backend.
- [ ] I can recognise drift, and choose between "repair" and "update the code".
- [ ] I can import an existing thing with a preview.
- [ ] I can write a module with inputs and outputs, and use it twice.
- [ ] I can explain why each environment has its own folder and its own state.

### Multiple-Choice Assessment

#### Question 1
A database password is created by Terraform and marked as sensitive. Where can somebody still read it?
- A) Nowhere. `sensitive` encrypts it.
- B) In the state file.
- C) Only in the output of `terraform plan`.
- D) In `.terraform.lock.hcl`.

#### Question 2
Your plan suddenly wants to create 40 things that already exist. What is the most likely reason?
- A) Docker deleted everything.
- B) Terraform is reading the wrong or an empty state.
- C) The provider is too old.
- D) You forgot `terraform fmt`.

#### Question 3
What is the best way to separate dev from prod?
- A) One folder and one state, with comments
- B) One folder and two workspaces
- C) Separate folders with separate states, ideally with separate logins
- D) Two git branches with the same backend `key`

#### Question 4
You run `terraform state rm docker_container.web`. What happens to the running container?
- A) It is stopped and deleted.
- B) It is restarted.
- C) It keeps running, and Terraform forgets about it.
- D) It is imported.

---

## Answer Key

### Section A
1. The coats still hang there, but nobody knows which one belongs to which ticket. The infrastructure still runs, but Terraform does not know that it owns it. It would try to create everything again.
2. The root module is the folder where you run the command. A child module is a folder that another module uses through a `module` block.
3. Run `apply` to put reality back, or change the code so that it matches reality.
4. So that a change to the module, tested in dev, does not reach prod by surprise. You move prod when you decide to.

### Section B
1. `1 to add`. The code still asks for the network, and the book no longer knows it. The apply would then create a second network, or fail with a name conflict, depending on the system. To bring the old one back into the book, import it.
2. Nothing. The dev folder has its own state. It does not know about prod.
3. An error: `Module not installed`. Run `terraform init` first.

### Section C
1. The CI job `ci-runner` on the machine `build-1`. The path shows the project: `prod/shop-page`.
2. An `apply`. That is the most delicate moment, because real things are being changed.
3. Look at the CI job. If it still runs, wait. If it has died, tell the team, then unlock, then run `plan` to see what was left half done.

### Section D
They also copied the backend block with the same `key`. So `cart-page` reads and writes the state of `shop-page`. Terraform thinks that the shop page should turn into the cart page. The fix is to give the new folder its own key, for example `dev/cart-page/terraform.tfstate`. Then run `terraform init -reconfigure`, because we do **not** want to copy the old state. The next plan shows only new things.

### Section E
In `modules/web-page/variables.tf`:

```hcl
variable "restart_policy" {
  description = "Docker restart policy"
  type        = string
  default     = "no"
}
```

In the container block of the module, add `restart = var.restart_policy`. In `live/stage/main.tf`, use the module with `name = "shop-stage"`, `port = 8103`, `message = "Hello from STAGE"` and `restart_policy = "unless-stopped"`.

Dev and prod were already running before you changed the module. Now run `terraform plan` in `live/dev` and `live/prod`. Both should say `No changes`, because the provider's own default is also `"no"`. A default that keeps the old behaviour is how you improve a module without surprising its users.

### Multiple-Choice Answers

**Question 1: B**
- **Why B is right**: the state stores every value as plain text, also the sensitive ones.
- **Why A is wrong**: `sensitive` only hides the value on the screen. It does not encrypt.
- **Why C is wrong**: the plan on the screen is exactly where it *is* hidden.
- **Why D is wrong**: the lock file only holds plug-in versions and checksums.

**Question 2: B**
- **Why B is right**: "create everything" means "my book is empty". Check the folder, the workspace and the backend key.
- **Why A is wrong**: it is possible, but very unlikely. You can check with `docker ps`.
- **Why C is wrong**: an old provider gives errors or small differences. It does not forget 40 things.
- **Why D is wrong**: `fmt` only changes spaces.

**Question 3: C**
- **Why C is right**: a mistake in one folder cannot reach the other. Separate logins add a second wall.
- **Why A is wrong**: comments do not stop a wrong command. One state means one blast radius.
- **Why B is wrong**: workspaces share the backend and the login, and you cannot see in the files which one is active.
- **Why D is wrong**: with the same key, both branches write to the same state and undo each other's work.

**Question 4: C**
- **Why C is right**: the command only changes the book. The real container is not touched.
- **Why A is wrong**: that would be `terraform destroy`.
- **Why B is wrong**: nothing is sent to Docker, so nothing restarts.
- **Why D is wrong**: import is the opposite. It adds something to the book.

---

## Where to go next

Go to **Lesson 0027: Terraform Loops, Secrets, Testing and Teamwork**. You will create many things without copying, rename things safely, protect secrets, and work with others.

## Further reading

- Yevgeniy Brikman, *Terraform: Up & Running*, 3rd edition (2022), Chapter 3 "How to Manage Terraform State" and Chapter 4 "How to Create Reusable Infrastructure with Terraform Modules". The book uses DynamoDB for locks. Newer versions can lock with S3 alone.
- Terraform documentation, "State" and "Modules": `https://developer.hashicorp.com/terraform/language`
