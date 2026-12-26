# Lesson 0035: Incidents, On-Call, Postmortems and Chaos

> Part 4 of 4 about running systems for real people (0032–0035), and the last lesson of this book. Something will break one day. This lesson takes away the fear of that day. At the end we look back at the whole journey, and at what comes next.

## Before you start

**After this lesson you will be able to:**

- Explain what being on call means, and what makes it bearable.
- Follow a clear order when something breaks: help the users first, search for the cause later.
- Name the roles in an incident, and take one of them.
- Write a useful message to customers while you still do not know the cause.
- Write a postmortem that finds reasons, and not guilty people.
- Practise a failure before it happens.
- Run a small, safe chaos experiment in your own cluster.

**Read these lessons first:**

- Lesson 0034: SLO, error budget and alerts.
- Lesson 0032: retries, bulkheads and cascading failure. The story in this lesson uses them.
- Lesson 0033: feature flags and rollback.
- Lesson 0004: the practice cluster `shop`, for the lab.
- Lesson 0029: failover, RPO and RTO, for the exercise.

**A plan for several sittings**

| Sitting | Read | Then do |
| :--- | :--- | :--- |
| First | Sections 1 and 2, then 3.1 to 3.3 | 6.1: a dry run on paper |
| Second | 3.4 (the story) and 3.5 | Exercise E: write the postmortem |
| Third | 3.6 and 3.7 | 6.2 to 6.5: a chaos experiment |
| Fourth | Sections 4, 5 and 7 to 9 | The other exercises, then 6.6 |
| Last | The end of the book, after the answer key | Choose your next project |

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| Incident | Something is broken, it affects users, and it needs an organised reaction |
| On call | You are the person who reacts if something breaks, also at night |
| Page | An alert that wakes you. The word comes from old pocket pagers |
| Acknowledge | "I have seen it, and I am working on it" |
| Escalate | Get more help, or a more experienced person |
| Mitigate | Reduce the pain for the users, even if you do not know the cause |
| Severity | How bad is it? Often SEV1 (worst) to SEV3 or SEV4 |
| Incident commander | The person who keeps the overview and decides |
| Runbook | A short text: "If this alert comes, do this first" |
| Postmortem | A written review after an incident |
| Blameless | We ask how it could happen, and not whose fault it was |
| Action item | One concrete improvement, with a name and a date |
| Game day | A planned exercise in which the team practises a failure |
| Chaos engineering | Breaking something on purpose, in a controlled way, to learn |
| Hypothesis | A guess that you can test |

---

## 1. What Is It?

### The problem in daily life

A fire alarm rings in a school. Two pictures:

**School A** has no plan. One teacher looks for the fire. Another one calls the parents. A third one runs back for the class list. Three people call the fire brigade, and each one gives a different address. Everybody works hard. Nobody knows what the others are doing.

**School B** practises twice a year. One person leads. One person counts the children. One person talks to the fire brigade. The others go outside. It looks almost boring.

The fire is the same in both schools. The difference is the preparation.

### In computers

An **incident** is a fire in your system. This lesson has three parts:

```text
   BEFORE                      DURING                       AFTER
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────────┐
│ on-call plan    │      │ roles            │      │ postmortem          │
│ runbooks        │ ───► │ help users first │ ───► │ improvements        │
│ practice, chaos │      │ communicate      │      │                     │
└─────────────────┘      └──────────────────┘      └─────────────────────┘
        ▲                                                     │
        └──────────── what we learned goes back ──────────────┘
```

**In words**: before the incident, you prepare. During the incident, you work with clear roles. Afterwards, you write down what you learned. The arrow at the bottom is the most important one. Without it, the same incident comes back.

---

## 2. Why Do We Use It?

### A brain under stress is a different brain

In an emergency, your body prepares to fight or to run. That helps against a bear. It does not help with a database. Under stress, people look only in one direction. They believe the first idea, and forget to tell the others.

This is not weakness. It happens to everybody, also to people with twenty years of experience. So we do not ask people to be heroes. We build a frame that holds them: roles, checklists, and practice.

### What you gain

| Without a process | With a process |
| :--- | :--- |
| Five people repair the same thing, or against each other | One person decides, one repairs, one informs |
| The boss calls every five minutes | There is an update every 30 minutes, at a known place |
| "We think it works again" | A number shows that it works again |
| The same outage in March and in May | A list of improvements with names and dates |
| Fear of the next night | Practice |

### When is it too much?

A single broken page of an internal tool needs a ticket, and not a commander. For everything in between, use this rule: **if you are not sure whether it is an incident, treat it as one.** A false alarm costs ten minutes. A late alarm costs hours.

It helps to write down the signs before you need them. Google's SRE book suggests a short list of questions for this (see "Further reading"). Every team can make its own. For our shop, it could look like this:

| Sign | Why it counts |
| :--- | :--- |
| People cannot buy, pay or log in | They feel it now |
| Data may be lost, or strangers may see it | Waiting can make it worse for ever |
| You are stuck, or you need people from another team | Alone, it will take too long |
| It is spreading to more and more services | In half an hour it is bigger |

One sign is enough.

---

## 3. How Does It Work?

### 3.1 On call, in a healthy way

**On call** means: for some days, you are the first person who reacts. You have a phone and a laptop near you. You do not have to work all the time, but you must be reachable.

What does a healthy on-call plan look like?

- **Two people.** The *primary* gets the call. The *secondary* gets it if the primary does not answer.
- **Enough people for a rotation.** If you are on call every second week, you will burn out. Six to eight people for one rotation is a common wish.
- **Time or money in return.** On-call time is work.
- **Few calls.** If there are more than one or two real incidents in a shift, there is no time to repair the reasons. Then the *system* must be improved, and not the person.
- **A handover.** "This happened. This is still open. Look at this disk on Thursday."
- **New people first go along.** At first, they only watch. Then they lead, while somebody experienced watches.

**Your first night alone.** You will be nervous. Here is what experienced people wish somebody had told them:

- You do not have to solve everything. You have to *notice*, *limit the damage*, and *get help*.
- **Calling a colleague at 3:20 is not a failure.** Waiting until 5:00 because you are embarrassed is one.
- Write down each step. At 4 in the morning, your memory is not reliable.

### 3.2 The order: first the users, then the cause

Imagine a kitchen with water all over the floor. You do not begin by asking why the pipe broke. **You close the main tap.**

```text
1. NOTICE        An alert, or a customer calls.
2. ACKNOWLEDGE   "I have it."
3. ASSESS        Who is affected? How bad? Is it getting worse?
4. CALL          Declare an incident if needed. Get help.
5. MITIGATE      Reduce the pain. NOW.
6. CONFIRM       Does the number show that users are fine again?
7. UNDERSTAND    Look for the cause, in peace.
8. LEARN         Postmortem and improvements.
```

**In words**: step 5 comes **before** step 7. This feels wrong to curious people. But every minute in which you study the cause costs the users another minute.

**What can you do to mitigate, without knowing the cause?**

| Action | When it helps |
| :--- | :--- |
| Roll back the last release | Something was released recently. This is the most common case |
| Switch off a feature flag | A new function was switched on |
| Undo the last change of configuration | Somebody changed a setting |
| Send the traffic somewhere else | One region or one group of servers is sick |
| Refuse part of the load | Overload (Lesson 0032) |
| Switch off something unimportant | Suggestions or reports take capacity away from payments |
| Restart | The state is broken. It helps often, but it destroys evidence |
| Add capacity | Only if you *know* that capacity is the problem |

Before a restart, save the evidence quickly: the logs, a picture of the dashboards, `kubectl describe` of one sick Pod. If you can, keep *one* broken Pod out of the traffic and restart the others.

**The most valuable question of all is: "What has changed?"** Ask about code, configuration, flags, certificates, data, traffic, and about things at your suppliers.

### 3.3 The roles

| Role | Does | Does **not** do |
| :--- | :--- | :--- |
| **Incident commander** | Keeps the overview, decides, distributes work, asks "What is the next step?" | Type commands |
| **Operator** | Changes the system. Says every step aloud before doing it | Answer questions from the management |
| **Communicator** | Informs customers and colleagues at fixed times | Speculate about the cause |
| **Writer** | Writes the timeline: what, when, who | Judge |

In a small team, one person has two roles. That is fine. Two rules matter most:

1. **Everybody knows who is the commander.** If the role moves to another person, say it clearly: "Noor, you are the commander now. Do you accept?" — "Yes, I am the commander."
2. **Only the operator changes the system.** A helpful colleague who changes "one small thing" without telling anybody is the most dangerous person in the room.

The commander does not need to be the best engineer. It is a different skill: staying calm, listening, deciding.

**One place for everything**: one chat channel or one call, and one document. The first lines of the document are always the current state, so that people who arrive later do not have to ask.

### 3.4 A complete incident, step by step

This story is invented, but every part of it has happened somewhere. The shop has an SLO for payments: 99.9% in 30 days. On call today: **Sam**. It is a Friday, and marketing starts a campaign at noon.

**12:00** The campaign begins. At the same time, a developer switches on the flag `gift-cards` for all customers. It was tested with 1% of them for a week, without a problem.

**12:06** Sam's phone rings: `PaymentBurnsBudgetFast`. *Customers see errors when they pay.* Sam presses "acknowledge".

**12:08** Sam looks at the dashboard. 25% of the payments fail. The time for a payment has grown from 0.2 to 8 seconds. Traffic is three times higher than usual.

> **Sam thinks**: "Three times the traffic. That must be it. We need more Pods."

**12:10** Sam increases `shop-api` from 10 to 25 Pods.

**12:14** It is worse. Now 40% of the payments fail. A new message appears in the log: `too many clients already`.

> This is a very human mistake: the first idea was plausible, and it was acted on before it was checked. You know this problem from Lesson 0032: more Pods need more database connections.

**12:15** Sam declares an incident, SEV1, and calls for help. **Noor** answers: "I take command. Sam, you are the operator. **Lena**, please take communication and the timeline."

**12:17** Noor: "First, back to the state before. Sam, go to 10 Pods. Say when it is done." Sam: "10 Pods. Done." The failures go back to 25%.

**12:19** Lena writes on the status page:

> *Since 12:00, some customers cannot complete their payment. If you saw an error, please do not pay again yet. We are working on it. Next update at 12:45.*

She does not write a cause, because nobody knows it.

**12:21** Noor asks the most valuable question: "What has changed today?" Three answers come: the campaign, the flag `gift-cards`, and a new certificate for the mail server.

**12:24** Sam looks at the slowest queries in the database. One is new. It searches for gift cards for every payment, and it reads the whole table. There is no index. With 1% of the customers this was invisible.

**12:26** Noor: "We have two ideas. We could create the index now, or switch the flag off. What is faster, and what can we undo?" The flag wins on both.

**12:28** Sam: "I am switching `gift-cards` off now." … "Done."

**12:33** The query is gone. But 15% of the payments still fail.

> Why? The customers and the services all repeat their failed requests. The first cause is gone, and the crowd is still there.

**12:34** Noor: "Let us give the database some air. Can we refuse the product suggestions at the gateway?" Sam does it. The load falls by a third.

**12:38** Failures: 0.05%. Noor: "We wait ten minutes before we believe it."

**12:45** Lena writes: *Payments work again since 12:38. We are still watching. We are checking all payments between 12:00 and 12:38. If you paid twice, you will get the money back. Next update at 14:00.*

**12:50** The suggestions are switched on again. Everything stays calm.

**13:10** Ben, a developer, compares all payments of this time with the bank, with the help of the idempotency keys (Lesson 0030). 41 payments were paid, but the shop shows them as failed. They are corrected.

**13:30** Noor: "The incident is over. Thank you, all of you. Sam, eat something. We write the postmortem on Monday."

**What did it cost?**

```text
time with failures          38 minutes
payments in this time       about 11,400
failed                      about 2,850
budget (5,000,000 payments per month × 0.1%)    5,000
used                        2,850 ÷ 5,000  =  57% of the budget
```

**What was good in this story?**

- The alert described the pain of the customers, and came after 6 minutes.
- The commander undid the change that made it worse, first of all.
- They chose the fastest step that could be undone, and not the most beautiful one.
- The messages were honest, had a time for the next update, and contained no guesses.
- Nobody asked: "Who switched this on?"

### 3.5 The postmortem: learning without blame

A few days later, the team writes a **postmortem**. It has one goal: that this does not happen again, and that others can learn from it.

**Why blameless?** Suppose the developer who switched on the flag is punished. What does the team learn? "If I make a mistake, I should hide it." Next time, nobody says at 12:21 which flag was changed. The incident then takes three hours.

People do what seems right to them at that moment, with the information that they have. So we do not ask "Who was so careless?" We ask: **"Why did this seem right? And why did the system allow it?"**

| Blaming | Blameless |
| :--- | :--- |
| "Tom forgot the index." | "Our tests use 500 rows. So a missing index is not visible." |
| "Sam made it worse with more Pods." | "The runbook did not say that the database connections are limited." |
| "They should have been more careful." | "The flag went from 1% to 100% in one step. There was no step in between." |

"Be more careful" is never an improvement. People are already careful. Change the system, so that the right thing is easy and the wrong thing is difficult.

**There is rarely one single cause.** In our story, at least five things came together: a query without an index, a test with little data, a flag with a jump from 1% to 100%, a campaign at the same minute, and a runbook without a warning. If any one of them had been different, there would have been no incident, or a smaller one. So the word "root cause" can mislead you. Look for *all* the conditions that were needed.

A useful technique is to ask "why" several times:

```text
Payments failed.                      Why? The database was too slow.
The database was too slow.            Why? A new query read the whole table.
Nobody noticed the query.             Why? With 1% of the customers, it was too rare.
Then it went directly to 100%.        Why? The tool allows it, and no rule says otherwise.
```

**In words**: the first answers are technical. The later ones are about how we work. The best improvements are often in the later ones.

Good **action items** have a name, a date, and an end that you can check:

- ❌ "Improve monitoring."
- ✅ "Alert when more than 80% of the database connections are in use. Sam, until 15 January."

### 3.6 Practice before the fire

You cannot learn to swim while you are drowning. There are four levels of practice. Begin with the first one.

| Level | What you do | Risk |
| :--- | :--- | :--- |
| 1. Dry run | One person tells an old incident as a story. The others say what they would do | None |
| 2. Game day in a test environment | You really break something, at an announced time | Small |
| 3. Planned failover in production | A switchover of the database, at a quiet hour, with everybody awake | Controlled |
| 4. Regular chaos in production | Small, automatic failures during working hours | Only for experienced teams |

**A failover that was never practised is a hope, and not a plan.** The same is true for backups. A backup counts only when somebody has restored it (Lesson 0015).

For each exercise, measure two things that you know from Lesson 0029:

- **RTO**: how long did it take until everything worked again?
- **RPO**: how much data was missing?

Then compare them with what you promised. The first time, the difference is often shocking. That is the reason for the exercise.

### 3.7 Chaos engineering: a scientific experiment

In a large system, some server is always broken. At Netflix, the engineers asked: why wait until it happens at night? They wrote a program that switches off random servers during working hours. They called it **Chaos Monkey**. After that, all teams built services that survive the loss of a server. They had no other choice.

**Chaos engineering is not "breaking things and laughing".** It is an experiment, with these steps:

```mermaid
flowchart TD
    A["1. Normal state: which number shows that users are fine?"] --> B["2. Hypothesis: 'If one Pod dies, nobody notices.'"]
    B --> C["3. Limit the damage: where, how long, how do we stop?"]
    C --> D["4. Break ONE thing"]
    D --> E{"Is the number still good?"}
    E -- "Yes" --> F["More trust. Next time, a bigger experiment"]
    E -- "No" --> G["Stop. You found a weakness while everybody is awake"]
    G --> H["Repair it, and repeat the experiment"]
```

**In words**: first you define what "good" looks like. Then you write down what you expect. You limit the danger. You break exactly one thing, and look at the number. Both results are useful. If the guess was right, you have more trust. If it was wrong, you found a weakness on a Tuesday at ten, and not on Christmas night.

**Conditions before you begin:**

- You can *see* how the users are (Lesson 0034). Without that, it is only vandalism.
- The normal weaknesses are already repaired. If you *know* that it will fail, you do not need an experiment. You need a repair.
- You can stop immediately.
- Everybody who is affected knows about it. Your boss, too.
- Begin in a test environment.

👉 **Now try 6.2 to 6.5.**

> #### 🔎 Going deeper (optional, skip on first read)
>
> - **Measuring incidents.** *Time to detect* is from the beginning to the first alert. *Time to recover* is from the beginning to healthy users. Watch the direction over many months. Averages over a few incidents mean little, because every incident is different.
> - **Counting incidents as a goal is dangerous.** If a team gets a bonus for few incidents, the incidents do not disappear. The reports do.
> - **Near misses.** The disk was at 98%, and somebody noticed by chance. Write a short postmortem for that, too. It is the cheapest lesson that you can get.
> - **Automation surprise.** Many large outages began with a tool that did exactly what it was told, on far too many machines. Add chaos experiments for your automation: what does it do if it gets an empty list?
> - **People are part of the system.** Try an exercise in which the most experienced person may not say anything. You will find out quickly which knowledge exists only in one head.
> - **Tools for Kubernetes.** Chaos Mesh and LitmusChaos can kill Pods, slow down networks and fill disks, with time limits. Learn the principle by hand first.

---

## 4. Decision Tree

```text
An alert wakes me
│
├── Do users suffer?
│     ├── No ──► note it, ticket for the morning, improve the alert
│     └── Yes, or I do not know
│          │
│          ├── Did something change in the last hours?
│          │     └── Yes ──► undo it first. Ask questions afterwards
│          ├── Is it getting worse, or do I need others?
│          │     └── Yes ──► declare an incident, get help
│          └── No idea after 15 to 30 minutes ──► get help. Really.

Which severity?
│
├── Many users cannot do the most important thing, or data is in danger ─► SEV1: everybody, now
├── Something important is slow or partly broken ───────────────────────► SEV2: on-call team, now
└── Annoying, there is a way around ───────────────────────────────────► SEV3: working hours

Do I write a postmortem?
│
├── SEV1 or SEV2 ─────────────────────► yes
├── Data was lost or seen by others ──► yes, always
├── It was only luck ─────────────────► yes, a short one
└── A known, small problem ───────────► no, but count how often it happens
```

⚠️ If private data may be affected, there are often legal deadlines. Inform the responsible people in your company at once. This is not a decision for the on-call engineer alone.

---

## 5. Tradeoffs

| Choice | You win | You pay |
| :--- | :--- | :--- |
| Roll back immediately | Quick help | Less evidence. The new function is gone for now |
| Search for the cause first | Understanding | The users wait |
| Declare early | Help arrives in time | Sometimes a false alarm |
| Inform often and openly | Trust | It takes one person's time |
| Blameless postmortems | Honest facts | Needs patience, especially from managers |
| Long postmortem for everything | Completeness | Nobody reads them. Keep small ones small |
| Chaos in a test environment | No risk for customers | It never behaves exactly like production |
| Chaos in production | Real answers | Needs experience, limits and trust |

---

## 6. Hands-on

6.1 needs only paper, or a few friendly people. From 6.2 on, you need the practice cluster from Lesson 0004.

### 6.1 A dry run

Do this alone, or with friends. One person reads one line after the other. After each line, stop. Everybody answers: *What do I know? What do I do next? Whom do I inform?*

1. It is 22:40. An alert says: "12% of the logins fail."
2. You look at the dashboard. The failures began at 22:31. CPU and memory are normal.
3. In the log of `login-api` you see: `certificate has expired`.
4. The certificate belongs to an internal service. The colleague who usually renews it is on holiday.
5. A colleague from marketing writes to you directly: "Is something wrong? A journalist is asking."
6. You find a runbook. It is two years old. The first command does not exist any more.

There is no perfect answer. Section 12 contains one possible way. The interesting part is what you *missed*. For most people, it is one of these: telling others, asking for help, or saying honestly "I do not know yet".

### 6.2 Prepare the chaos lab

1. Look which cluster you are talking to. **Never skip this step before you break something:**
   ```bash
   kubectl config current-context
   ```
   **What you should see**: `kind-shop`. If you see anything else, stop. Change to the practice cluster:
   ```bash
   kubectl config use-context kind-shop
   ```
   If that context does not exist, create the cluster first:
   ```bash
   kind create cluster --name shop
   ```
2. Create a separate room for the experiment. This limits the damage:
   ```bash
   kubectl create namespace chaos-lab
   ```
3. Create a folder:
   ```bash
   mkdir -p ~/devops-lab/0035
   ```
4. Go there:
   ```bash
   cd ~/devops-lab/0035
   ```
5. Create the file:
   ```bash
   nano chaos.yaml
   ```
   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: web
     namespace: chaos-lab
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: web
     template:
       metadata:
         labels:
           app: web
       spec:
         containers:
           - name: web
             image: nginx:alpine
             ports:
               - containerPort: 80
             readinessProbe:
               httpGet:
                 path: /
                 port: 80
               periodSeconds: 2
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: web
     namespace: chaos-lab
   spec:
     selector:
       app: web
     ports:
       - port: 80
   ---
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: customer
     namespace: chaos-lab
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: customer
     template:
       metadata:
         labels:
           app: customer
       spec:
         containers:
           - name: customer
             image: busybox:1.37
             command:
               - sh
               - -c
               - |
                 while true; do
                   if wget -q -T 1 -O /dev/null http://web; then
                     echo "ok"
                   else
                     echo "FAIL"
                   fi
                   sleep 0.2
                 done
   ```
   You know the first two objects from Lesson 0004: a web server and its Service. Note that there is only **one** copy.
   The third object is our **customer**. It opens the page about five times per second, and writes `ok` or `FAIL`. `-T 1` means: give up after one second. This customer is our measurement of "Are the users fine?"
6. Start everything:
   ```bash
   kubectl apply -f chaos.yaml
   ```
7. Wait until both are ready:
   ```bash
   kubectl get pods -n chaos-lab
   ```
   **What you should see**: two Pods, both `1/1` and `Running`. If they say `ContainerCreating`, wait a moment and ask again. If you see `ImagePullBackOff`, the cluster cannot reach the internet.

### 6.3 Experiment 1: one copy

**Normal state**: the customer sees `ok`.
**Hypothesis**: "Kubernetes repairs everything by itself. If the Pod dies, the customer notices nothing."
**Limit**: only the namespace `chaos-lab`.
**Way to stop**: `kubectl apply -f chaos.yaml` brings back the original state.

1. In a second terminal, watch the customer:
   ```bash
   kubectl logs -n chaos-lab deployment/customer -f --tail 5
   ```
   **What you should see**: a stream of `ok`. In the first seconds after the start, there may be some `FAIL`, because the web server was not ready yet.
2. In the first terminal, delete the web Pod. You use the label, so you do not need its name:
   ```bash
   kubectl delete pod -n chaos-lab -l app=web
   ```
   **What you should see** in the second terminal: some lines with `FAIL`, and then `ok` again.
3. Count the failures of the last minute:
   ```bash
   kubectl logs -n chaos-lab deployment/customer --since=1m | grep -c FAIL
   ```
   **What you should see**: a number above 0, often between 5 and 20.
   If you see 0, more than a minute may have passed since step 2. Write `--since=5m` instead.

**Result**: the hypothesis was wrong. Kubernetes did repair it, within seconds. But "repaired quickly" is not the same as "nobody noticed".

### 6.4 Experiment 2: three copies

You found a weakness. Repair it, and repeat the experiment.

1. In `chaos.yaml`, change `replicas: 1` of the Deployment **web** to `replicas: 3`. Leave the customer as it is.
2. Apply the change:
   ```bash
   kubectl apply -f chaos.yaml
   ```
3. Wait until all three are ready:
   ```bash
   kubectl rollout status -n chaos-lab deployment/web
   ```
   **What you should see**: `successfully rolled out`.
4. Wait one minute, so that the old failures are not counted again. Then look at the names:
   ```bash
   kubectl get pods -n chaos-lab -l app=web
   ```
5. Delete **one** of them. Use a name from your own list:
   ```bash
   kubectl delete pod -n chaos-lab web-REPLACE-WITH-YOUR-NAME
   ```
6. Count again:
   ```bash
   kubectl logs -n chaos-lab deployment/customer --since=1m | grep -c FAIL
   ```
   **What you should see**: `0`, or perhaps 1 or 2.

If you see 1 or 2, you know the reason from Lesson 0033: the Pod stops, and at the same moment the Service is still forgetting it. A short `preStop` pause helps.

**Result**: now the hypothesis is right, for *one* lost Pod.

### 6.5 Experiment 3: a problem that copies do not solve

**Hypothesis**: "With three copies we are safe."

1. Give the Service a wrong selector, as a tired person might do. In `chaos.yaml`, in the **Service**, change `app: web` to `app: wep`. Then apply:
   ```bash
   kubectl apply -f chaos.yaml
   ```
   **What you should see** in the second terminal: only `FAIL`.
2. Look at the Pods:
   ```bash
   kubectl get pods -n chaos-lab
   ```
   **What you should see**: all are `1/1 Running`. Everything looks healthy, and nobody can buy anything.
3. Practise the right order. **Mitigate first**: undo the last change. Correct the selector, and apply again:
   ```bash
   kubectl apply -f chaos.yaml
   ```
   **What you should see**: `ok` again, after a moment.
4. Now think about it in peace: how would you have found it without knowing what changed? This command shows it:
   ```bash
   kubectl get endpointslices -n chaos-lab
   ```
   During the failure, the Service `web` had no addresses in the column `ENDPOINTS` (Lesson 0009).

**Result**: copies protect you from the loss of a Pod. They do not protect you from a wrong change, because all copies get the same wrong change. In real life, changes are the more frequent reason.

### 6.6 Clean up, at the very end

⚠️ Do the exercise in Section 10 first. It uses this lab. The next command deletes the namespace and everything in it. Check the context once more:

```bash
kubectl config current-context
```

```bash
kubectl delete namespace chaos-lab
```

If you do not need the practice cluster any more, delete it as well:

```bash
kind delete cluster --name shop
```

---

## 7. Templates, Line by Line

### 7.1 A runbook

A runbook is written for a tired person at three in the morning. Short sentences. Exact commands. The most probable step first.

```text
ALERT:        PaymentBurnsBudgetFast
MEANING:      Customers see errors when they pay.
SEVERITY:     SEV1 if more than 5% fail. Otherwise SEV2.

FIRST 5 MINUTES
1. Open the dashboard "Payment". How many fail? Since when?
2. What has changed? Look at the releases and the flags of today.
   If something changed shortly before the beginning: undo it.
3. Are more than 80% of the database connections in use?
   Then do NOT add Pods. It makes things worse.

IF THIS DOES NOT HELP
4. Declare an incident. Call the secondary.
5. Is the bank reachable? See its status page.
   If not: switch on the message "Please pay later".

LAST TESTED:  12 November, by Mia
```

Two lines deserve a closer look. Point 3 comes from the postmortem of our story. It is a lesson turned into a sentence. And `LAST TESTED` tells you whether you can trust the text. A wrong runbook is worse than none.

### 7.2 A message to customers

```text
WHAT:        Some customers cannot pay at the moment.
SINCE:       12:00
FOR YOU:     Please do not pay again yet. We will check all payments.
WE:          are working on it.
NEXT NEWS:   12:45
```

| Do | Do not |
| :--- | :--- |
| Say what the customer feels | Use names of internal systems |
| Give the time of the next message, and keep it | Promise when it will be repaired |
| Say "we do not know yet" | Guess the cause |
| Say what the customer should do | Blame a supplier |

⚠️ Do not write "your money is safe" or "no data was lost" unless you have checked it.

### 7.3 A postmortem template

```text
TITLE:         Payments failed for 38 minutes on Friday
DATE, STATUS:  ..., draft / reviewed / all actions finished
AUTHORS:       ...

SUMMARY        Three sentences that also a non-engineer understands.
IMPACT         Who was affected, how long, how many? Budget used? Money?
TIMELINE       Time | what happened | how did we know it?
HOW COULD IT HAPPEN?   All conditions that were needed. No names of guilty people.
HOW WE NOTICED         By an alert, or by a customer? After how many minutes?
WHAT HELPED            Keep this!
WHAT MADE IT HARDER    Missing information, wrong first idea, old runbook
WHERE WE WERE LUCKY    What could easily have been worse?

ACTIONS        What | who | until when | type
               - prevent it
               - notice it earlier
               - make the damage smaller
               - repair it faster
```

| Part | Why it is there |
| :--- | :--- |
| Summary | Most readers read only this |
| "How did we know it?" | Shows which information was missing at that moment |
| What helped | Learning is not only about mistakes |
| Where we were lucky | Luck is a weakness that has not hurt yet |
| Type of action | If all your actions are "prevent it", you forgot the next, different incident |

Five good actions that are really done are better than twenty in a list. Put them into the normal work plan. An action that lives only in the postmortem is already forgotten.

---

## 8. What Can You Change?

| Thing | Options | Advice |
| :--- | :--- | :--- |
| Length of an on-call shift | A day, a week, day and night in different countries | A week is common. Shorter, if the nights are hard |
| Time until the secondary is called | 5 to 15 minutes | 5 for SEV1 |
| Update interval | 15 to 60 minutes | 30 is a good start. Shorter for SEV1 |
| Who may declare an incident | Everybody, or only some | Everybody |
| Time until the postmortem | Some days | Within one week. Later, people forget |
| Who reads the postmortem | The team, or the whole company | As many as possible, without private data |
| Size of a chaos experiment | One Pod, one node, one region | Always the smallest that can teach you something |

---

## 9. Troubleshooting: Three Stories

### Story 1: Too many cooks

1. **Symptom**: 14 people are in the call. Three of them change things. After an hour, nobody knows what the current state is.
2. **What is missing**: a commander, and one operator.
3. **Fix**: somebody says: "I take command. Everybody stops for one minute. Who has changed what in the last 20 minutes?" All changes are written down. Then there is exactly one next step.
4. **Prevention**: practise the roles with a dry run. Write into the first line of each incident channel who the commander is.

### Story 2: The failover that had never been tried

1. **Symptom**: the leader of the database dies. The follower takes over within 40 seconds. The shop is still down for two hours.
2. **Gather**: the database is healthy. The app has the *address* of the old leader in its configuration.
3. **Cause**: three years ago, someone wrote down the address, and not the name of the Service (Lesson 0029).
4. **Fix**: change the configuration. During the stress, this alone takes 30 minutes, because nobody has the rights.
5. **Prevention**: a planned switchover every three months. The first one would have found this in five minutes, at a quiet hour.

### Story 3: The same incident for the third time

1. **Symptom**: a certificate has expired, in January, in April, and in July.
2. **Gather**: there are three good postmortems. Each one contains the action "Renew certificates automatically". It was never done. It had no name and no date.
3. **Cause**: the postmortem was treated as a duty, and not as a tool.
4. **Fix**: the action gets an owner and a place in the next work plan. The boss looks at open actions once a month.
5. **Remember**: a postmortem without finished actions is only a sad story.

### If you see X, look at Y

| What you see | What to think about |
| :--- | :--- |
| "I will quickly try something" | Say it aloud first. Is it the operator? Can it be undone? |
| Everybody is sure about the cause after two minutes | Which fact would prove the opposite? |
| Silence in the channel for 20 minutes | The commander asks: "What is the state? What is next?" |
| "It works again", but nobody knows why | Watch longer. It may come back |
| The person on call sounds exhausted | Replace them. After some hours, everybody makes mistakes |
| All dashboards are green, and customers complain | Believe the customers (Lesson 0034) |

---

## 10. Key Callouts

### ⚠️ Exam Alert

- Mitigate first, find the cause later.
- The incident commander coordinates. The operator changes the system.
- Blameless does not mean "without consequences for the system". It means: no guilty person.
- A chaos experiment needs a normal state, a hypothesis, a limit and a way to stop.
- RTO is about time. RPO is about lost data.

### 🧠 Retrieval Practice

1. What is the most valuable question during an incident?
2. Why did Sam's first action make things worse?
3. Why is "be more careful" not an action item?

### ⚡ Common Mistake

Staying alone for too long. You think: "Two more minutes, and I have it." An hour later, you still think so. Set a timer when you begin. If it rings after 20 minutes and the users still suffer, call somebody. This one habit shortens more incidents than any tool.

### 📋 Key Concept

**Failure is normal. Being surprised by it is optional.** You cannot decide whether something breaks. You can decide how many people notice, how long it takes, and whether you learn from it.

### 💡 Pro Tip

Keep a private notebook for incidents, also for the small ones. Write down three lines for each: what I saw, what it was, how I found it. After a year, you have the best troubleshooting book in the world, because it is about *your* systems.

### 🔬 Hands-On Exercise

Plan and run your own experiment in `chaos-lab`. The question: what happens if **all** web Pods die at the same time, although there are three?

1. Write down the normal state, your hypothesis, the limit, and the way to stop.
2. Check the context with `kubectl config current-context`.
3. Watch the customer in the second terminal, as in 6.3. Wait until you have seen only `ok` for one minute. Otherwise you count old failures from 6.5.
4. Delete all three:
   ```bash
   kubectl delete pod -n chaos-lab -l app=web
   ```
5. Count the failures of the last minute.
   **What you should see**: failures again, similar to 6.3.
6. Write one sentence about the result. For example: "Three copies help only if they do not all die for the same reason."

What could be such a common reason in real life? The same node, the same wrong release, the same full disk, the same database. This is why copies should be spread over several nodes (Lesson 0012), and why releases go out step by step (Lesson 0013).

---

## 11. Cheat Sheet

**When the phone rings**

```text
1. Breathe. Acknowledge.
2. Who suffers? How many? Getting worse?
3. What has changed? Undo it.
4. No success after 20 minutes, or it is big: get help, declare.
5. One commander, one operator, one voice to the outside.
6. Say each change aloud. Write down the time.
7. Better? Prove it with a number. Wait ten minutes.
8. Look for the cause tomorrow.
```

| Role | Sentence to remember |
| :--- | :--- |
| Commander | "What is the state? What is next? Who does it?" |
| Operator | "I am doing X now." … "Done." |
| Communicator | "Next update at ..." |

| Goal | Command |
| :--- | :--- |
| Where am I? | `kubectl config current-context` |
| Newest events | `kubectl get events -n NAMESPACE --sort-by=.lastTimestamp` |
| Older versions of a Deployment | `kubectl rollout history deployment/NAME -n NAMESPACE` |
| Go back | `kubectl rollout undo deployment/NAME -n NAMESPACE` |
| Log of a container before its crash | `kubectl logs POD -n NAMESPACE --previous` |

With Argo CD, you go back with a change in git (Lesson 0014).

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Why does "mitigate" come before "understand"?
2. What does the incident commander not do, and why?
3. Name three signs of a healthy on-call plan.
4. What is the difference between chaos engineering and vandalism?

### B. Command Practice (predict before running)

1. In `chaos-lab`, `web` has one copy. You run `kubectl delete pod -l app=web -n chaos-lab`. Will there be a new Pod? Will the customer see failures?
2. You run `kubectl delete deployment web -n chaos-lab`. Will Kubernetes bring the Pods back?
3. Your context is `production`, and you run the commands from 6.3. What protects you?

### C. Output Reading

This is a timeline from an incident channel:

```text
09:00  Release 5.2 is rolled out
09:12  First customer complains by phone
09:40  Alert: disk of the log server is full
09:41  Mia: "The disk is the problem! I am deleting old logs."
10:05  Still 10% errors
10:20  Tom: "By the way, there was a release at nine."
10:24  Rollback to 5.1
10:27  Errors are at 0%
```

1. How long did the customers suffer?
2. How long did it take from the rollback to the recovery?
3. Which question was asked too late?
4. What does the first entry with a customer tell you about the monitoring?

### D. Troubleshooting Scenario

You are the commander. 20 minutes ago, the payments began to fail. Three things happen in the same minute:

- The operator says: "I have an idea, but I am not sure. I could restart the database."
- The boss writes: "When will it work again?"
- A colleague says: "I have already changed something in the gateway."

- **Hint 1**: Which one is the most dangerous?
- **Hint 2**: Which step can be undone?

### E. Practical Challenge

Write the postmortem for the story in 3.4. Use the template from 7.3. One page is enough. It should contain:

1. A summary in three sentences.
2. At least four conditions that were needed.
3. What helped, and where the team was lucky.
4. Four action items: one to prevent it, one to notice it earlier, one to make the damage smaller, one to repair it faster.

Then check your text: does it contain a name next to a mistake? Change the sentence.

### F. Competency Checklist

- [ ] I know the order: notice, acknowledge, assess, call, mitigate, confirm, understand, learn.
- [ ] I can take the role of commander, operator or communicator.
- [ ] I can write an honest message without knowing the cause.
- [ ] I can write a postmortem without blaming anybody.
- [ ] I have run a chaos experiment, and one of my guesses was wrong.
- [ ] I check the context before I break something.
- [ ] I will ask for help early.

### Multiple-Choice Assessment

#### Question 1
Ten minutes after a release, 30% of the requests fail. What do you do first?
- A) Read the new code until you find the mistake
- B) Roll back the release
- C) Add more servers
- D) Write the postmortem

#### Question 2
Who should change the production system during an incident?
- A) Everybody who has an idea
- B) The most senior person
- C) The operator, after saying it aloud
- D) The communicator

#### Question 3
Which sentence belongs in a blameless postmortem?
- A) "Tom did not test properly."
- B) "The test environment has 500 rows, so the slow query was not visible there."
- C) "Everybody must be more careful."
- D) "The cause was human error."

#### Question 4
What do you need before the first chaos experiment?
- A) A special tool
- B) Permission to work at night
- C) A number that shows whether users are fine, a limit, and a way to stop
- D) At least 100 servers

---

## Answer Key

### Section A
1. The users suffer during every minute of searching. Many mitigations, such as a rollback, work without knowing the cause.
2. The commander does not type commands. A person who is deep in a technical detail loses the overview.
3. For example: two people per shift, a rotation with enough people, few calls, time off in return, a real handover.
4. Chaos engineering has a hypothesis, a measurement, a limit and a way to stop, and the people involved know about it.

### Section B
1. Yes, the Deployment creates a new one. And yes, the customer sees some failures until it is ready.
2. No. You deleted the promise itself. Only `kubectl apply -f chaos.yaml` brings it back.
3. In the best case, the missing namespace `chaos-lab` and your missing rights. Do not rely on that. The real protection is step 1 in 6.2: look first.

### Section C
1. At least from 09:12 to 10:27, so 75 minutes. Probably since about 09:00, so nearly 90 minutes.
2. Three minutes.
3. "What has changed?" The release at nine was known, but nobody asked for 80 minutes. The full disk was a second, independent problem that looked like the cause.
4. The customers were faster than the monitoring. An alert for a symptom is missing (Lesson 0034).

### Section D
The colleague with the secret change is the most dangerous, because now nobody knows the real state.

1. To the colleague: "Thank you for telling us. What exactly, and when? Please undo it. Tell the operator before each further change."
2. To the operator: "A restart of the database cannot be undone, and it cuts off everybody. What speaks for it? What else could we undo first? What has changed in the last hour?"
3. The boss gets an answer from the communicator: "We do not know yet. Next update at 14:30." Not a guess.

### Section E
Your text will be different. An example:

**Summary**: On Friday from 12:00 to 12:38, about 25% of the payments failed. A new query for gift cards was very slow and blocked the database during a campaign. We switched the function off, and corrected 41 payments that had an unclear state.

**Conditions**: a query without an index; a test database with little data; a flag that went from 1% to 100% in one step; a campaign in the same minute; a runbook without a warning about database connections; retries that kept the load high.

**What helped**: the alert came after 6 minutes; the flag could be switched off quickly; idempotency keys made the correction possible.

**Lucky**: it happened at noon, and not at night. Noor was at her desk.

**Actions**:
- *Prevent*: flags go from 1% to 10%, 50% and 100%, with an hour between the steps. Tom, 20 January.
- *Notice earlier*: a warning when 80% of the connections are in use. Sam, 15 January.
- *Smaller damage*: the search for gift cards gets a timeout of 200 ms and a fallback. Ben, 31 January.
- *Repair faster*: the runbook says "do not add Pods when the connections are full". Sam, 10 January.

Names next to *actions* are good. Names next to *mistakes* are not.

### Section 6.1, one possible way
1. Acknowledge. 12% is a lot, so probably SEV1 or SEV2.
2. It began at 22:31, so something changed or expired at 22:31.
3. An expired certificate explains the exact time. But why only 12%? Perhaps only some of the servers use it. Note the question.
4. Declare an incident and call the secondary. Do not try to do it alone because a colleague is on holiday.
5. One sentence, no guess: "There is a problem with the login. We are working on it. Please send the journalist to the press team." Then give communication to another person.
6. Do not type old commands blindly. Ask somebody who knows the system. Write "repair the runbook" on the list for the postmortem.

### Multiple-Choice Answers

**Question 1: B**
- **Why B is right**: the time fits, and a rollback is fast and can be undone.
- **Why A is wrong**: this can take hours. The users wait.
- **Why C is wrong**: the new servers would run the same broken version.
- **Why D is wrong**: first the fire, then the report.

**Question 2: C**
- **Why C is right**: one pair of hands, and everybody knows what is happening.
- **Why A is wrong**: changes against each other make the state unclear.
- **Why B is wrong**: the title does not matter. The role does.
- **Why D is wrong**: this person talks to customers and colleagues.

**Question 3: B**
- **Why B is right**: it describes a condition that you can change.
- **Why A is wrong**: it names a guilty person, and explains nothing.
- **Why C is wrong**: it changes nothing.
- **Why D is wrong**: "human error" is where the questions begin, and not where they end.

**Question 4: C**
- **Why C is right**: without a measurement you learn nothing. Without a limit and a stop it is dangerous.
- **Why A is wrong**: you did it with `kubectl delete pod`.
- **Why B is wrong**: working hours are better, because everybody is awake.
- **Why D is wrong**: your laptop was enough.

---

## The end of the book: look how far you have come

In Lesson 0001, you may not have known what a container is. Here is the road behind you:

| Part | Lessons | What you can do now |
| :--- | :--- | :--- |
| First steps | 0001–0004 | Use the terminal, build an image, run an app in Kubernetes |
| Kubernetes in depth | 0005–0012 | Explain how a cluster works, connect and protect apps, give them storage and the right size |
| Shipping | 0013–0015 | Build a pipeline, ship with GitOps, back up and restore a cluster |
| Tools | 0016–0024 | Search logs, talk to APIs, inspect and repair clusters, use git safely, write manifests |
| Infrastructure as Code | 0025–0027 | Describe servers and networks in files, and test and share them |
| Data | 0028–0031 | Choose a database, copy it, keep it correct, and work with messages |
| Reliability | 0032–0035 | Build things that survive, measure them, and stay calm when they break |

### The ideas that came back again and again

Technologies change. These ideas stay:

1. **Describe the wish, and let a machine compare it with reality.** Kubernetes, Terraform and Argo CD all do this.
2. **Small steps that you can undo.** Commits, canaries, expand and contract, feature flags.
3. **Doing it twice must be harmless.** `apply`, idempotency keys, message consumers.
4. **A timeout means "I do not know".** In networks, databases and messages.
5. **Every copy is a little late, and every machine will fail.** Plan for it.
6. **Measure what the user feels.** Everything else is a hint.
7. **Look before you act.** `plan`, `diff`, `--dry-run`, `current-context`.
8. **Mistakes are information.** For everybody, at every level.

### What to do next

You do not need another book now. You need something that is yours.

**Build one complete project.** Take a small app, your own or a free one, and give it everything:

- [ ] An image, built by a pipeline (0003, 0013)
- [ ] Manifests in git, shipped by Argo CD into a kind cluster (0004, 0014, 0024)
- [ ] A database with a backup that you have **restored** at least once (0015, 0028)
- [ ] Probes, limits and a graceful shutdown (0007, 0012, 0033)
- [ ] The rights that it needs, and no more (0011)
- [ ] One SLO, one dashboard, one alert (0034)
- [ ] One chaos experiment and one postmortem (this lesson)
- [ ] A README that a stranger understands

It will take longer than you think, and you will get stuck. That is the learning. A project like this also says more in a job interview than a list of tools.

**If you like exams**, these fit to what you have learned: *Certified Kubernetes Administrator* (CKA) or *Certified Kubernetes Application Developer* (CKAD) for Lessons 0004 to 0019, *HashiCorp Certified: Terraform Associate* for 0025 to 0027, and the LPIC certificates for Linux. Read the current contents on the official pages, because they change.

**Go back once.** In a few months, read the "Going deeper" blocks that you skipped. Many of them will suddenly be easy.

**Find people.** Help somebody who is at Lesson 0001. Nothing shows you so clearly what you have understood.

### One last thought

Every experienced person whom you admire has deleted the wrong thing, restarted the wrong server, and sat in front of an error for hours because of one missing space. They are not people who make no mistakes. They are people who kept going, wrote down what they learned, and asked for help.

You have worked through 35 lessons. You are one of these people now. Welcome.

---

## Where to go next

- Weak in one area? Go back to that lesson, and do only its exercises.
- Ready for your project? Begin with the checklist above, and with an empty git repository.

## Further reading

- Beyer, Jones, Petoff, Murphy (editors), *Site Reliability Engineering* (2016), Chapter 11 "Being On-Call", Chapter 12 "Effective Troubleshooting", Chapter 13 "Emergency Response", Chapter 14 "Managing Incidents" and Chapter 15 "Postmortem Culture". Free to read at `https://sre.google/books/`.
- Michael T. Nygard, *Release It!*, 2nd edition (2018), Chapter 17 "Chaos Engineering".
- "Principles of Chaos Engineering": `https://principlesofchaos.org/`
