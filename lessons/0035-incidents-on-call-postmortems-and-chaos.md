# Lesson 0035: Incidents, On-Call, Postmortems and Chaos

> Part 4 of 4 about running systems for real people (0032–0035), and the last lesson of the main road. (Lessons 0036 to 0040 are for those who want to go further.) Something will break one day. This lesson takes away the fear of that day. At the end we look back at the whole journey, and at what comes next.

## Before you start

**After this lesson you will be able to:**

- Explain what being on call means, and what makes it bearable.
- Follow a clear order when something breaks: help the users first, search for the cause later.
- Name the roles in an incident, and take one of them.
- Write a useful message to customers while you still do not know the cause.
- Write a postmortem that finds reasons, and not guilty people.
- Practise a failure before it happens.
- Run a small, safe chaos experiment in your own cluster.
- Calculate how many people an on-call plan needs, and how many incidents it can carry.
- Search for a fault with a method, and not by luck.
- Turn many small alerts into knowledge about the big weak points.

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
| Fourth | Sections 4, 5 and 7 to 9 | The other exercises, without questions 5 to 7 of Exercise A |
| Fifth | 3.8 and 3.9 | Questions 5 and 6 of Exercise A |
| Sixth | 3.10 to 3.13 | Question 7 of Exercise A, then 6.6 |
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
| MTTF, MTTR | Mean time to failure, mean time to repair: how often it breaks, and how long it stays broken |
| Triage | Deciding who or what needs help first |
| Confirmation bias | Seeing only the facts that support your first idea |
| Negative result | A test that shows "this does not work" or "this was not the reason". It is useful |
| Tag | A short word that you attach to an alert, such as `cause:network` |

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

**An outage has a long tail.** The system was down for two hours, and the damage lasts for days. Orders must be entered again by hand, the hotline is full, parcels leave late, and newspapers or authorities ask questions. So count the whole tail when you ask whether prevention is too expensive.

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
- **Developers take part.** Somebody who was woken by their own code at 3 a.m. writes the next version differently: with tests, clear logs and a switch to turn it off.
- **Say thank you.** After a hard night, a free morning and a word in front of the team are right. But do not pay so much for each solved incident that incidents become attractive.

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

Before a restart, save the evidence quickly: the logs, a picture of the dashboards, `kubectl describe` of one sick Pod. If you can, keep *one* broken Pod out of the traffic and restart the others. Better still: prepare a small script on a quiet day that collects all this with one command. Then saving the evidence costs seconds, and nobody has to choose between evidence and customers.

"Restart everything" often works, but in a large system it is slow. First look for the one thing that *all* sick services have in common, for example the same database or the same login service. Often it is enough to repair or restart that one.

**A symptom is like a fever.** A fever says "this person is ill". It does not say which illness it is. "All pages hang" is the same: ten different faults look exactly like this from outside. So do not jump from the symptom to a cause. Ask which test would tell two possible causes apart, and do that test.

**The most valuable question of all is: "What has changed?"** Ask about code, configuration, flags, certificates, data, traffic, and about things at your suppliers.

### 3.3 The roles

| Role | Does | Does **not** do |
| :--- | :--- | :--- |
| **Incident commander** | Keeps the overview, decides, distributes work, removes obstacles, asks "What is the next step?" | Type commands |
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

The idea comes from hospitals and from aviation, where a hidden mistake can cost lives. People do what seems right to them at that moment, with the information that they have. So we do not ask "Who was so careless?" We ask: **"Why did this seem right? And why did the system allow it?"**

| Blaming | Blameless |
| :--- | :--- |
| "Tom forgot the index." | "Our tests use 500 rows. So a missing index is not visible." |
| "Sam made it worse with more Pods." | "The runbook did not say that the database connections are limited." |
| "They should have been more careful." | "The flag went from 1% to 100% in one step. There was no step in between." |

"Be more careful" is never an improvement. People are already careful. Change the system, so that the right thing is easy and the wrong thing is difficult.

**There is rarely one single cause.** In our story, at least five things came together: a query without an index, a test with little data, a flag with a jump from 1% to 100%, a campaign at the same minute, and a runbook without a warning. If any one of them had been different, there would have been no incident, or a smaller one. So the word "root cause" can mislead you. Look for *all* the conditions that were needed.

It also helps to separate the **trigger** from the weakness. The trigger is the last push, here the campaign. The weakness was sleeping in the system before, here the query without an index. If you only remove the trigger, the next push will come.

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

**Treat the evidence like a detective.** Much of it disappears with the restart. People who were there mix what they *saw* with what they *believe*. Both are useful, but write them down separately. And compare the configuration of today with the backup of last night. This often shows a change that nobody remembers.

**"Somebody typed a wrong number" is not the end of the search.** A large cloud provider once lost an important service for hours, because one number in a command was wrong, and far too many servers were removed. The company did not write "human error" in its report. The tool had allowed it. Afterwards, the tool got a lower limit and works more slowly. Ask also: why did the same runbook work well last time? Did a second person look at it? Has somebody removed a check since then?

**Learn from good days, too.** After an outage, every strange thing looks like a cause. But the same strange things were there on good days. So sometimes look back at a change that went *well*. Who almost typed the wrong command, and how did they notice it? This shows you which safety nets really work.

**If you write a report for customers**, it has three tasks: explain what happened, say sorry, and say what you will do better.

How you speak about an outage counts as much as how you repair it. People forgive a fault more easily than silence or excuses.

### 3.6 Practice before the fire

You cannot learn to swim while you are drowning. Practice costs time and money, and sometimes even a minute of outage. So the management must support it openly. There are four levels of practice. Begin with the first one.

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

In a large system, some server is always broken. At Netflix, the engineers asked: why wait until it happens at night? In the cloud, a server disappears too often to ignore it, and too rarely to be sure that every service survives it. So they made it more frequent. They wrote a program that switches off random servers during working hours. They called it **Chaos Monkey**. After that, all teams built services that survive the loss of a server. They had no other choice.

Later, more "monkeys" followed. One makes answers slow. One deletes things that nobody uses. One looks for services that break the agreed rules. The largest one plays the loss of a whole region. The finds were often surprising. For example, some lists of cluster members only grew, and never forgot an old address. Each part was strong, but the whole was not. This is why you must test the whole, too.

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

**In words**: first you define what "good" looks like. Then you write down what you expect. You limit the danger. You break exactly one thing, and look at the number.

Both results are useful. If the guess was right, you have more trust. If it was wrong, you found a weakness on a Tuesday at ten, and not on Christmas night.

Three details make the experiment honest. Choose a number that can be seen from outside, such as finished orders per minute. Check that you can really measure it today. And write down beforehand which result would prove you wrong, because a few errors per hour are normal in every large system.

**Conditions before you begin:**

- You can *see* how the users are (Lesson 0034). Without that, it is only vandalism. Ask also: does the monitoring use the same network that you want to break? If everything is green in the middle of an experiment, be suspicious.
- The normal weaknesses are already repaired. If you *know* that it will fail, you do not need an experiment. You need a repair.
- You can stop immediately.
- Everybody who is affected knows about it. Your boss, too.
- Begin in a test environment.
- Your system can afford a few lost requests. If every single request is irreplaceable, choose another method.
- You can follow one request through all services. If it survives, you want to know what saved it.
- You have a plan for the time after. The system does not always become healthy by itself when the experiment ends.

**Why is a test environment not enough in the end?** It is smaller, and quieter. Many problems exist only in the complete system. An example: a caller waits 50 ms at most. Service A normally needs 20 ms, sometimes 30, and service B the same. Each one alone is fine. But the caller needs both, one after the other, and sometimes 60 ms are too much. Two safe parts can make an unsafe whole.

**Why do good systems become weak?** There are three quiet reasons:

- **Drift.** Every day, there is a little pressure to be cheaper and faster. Each small step seems harmless. After a year, the system stands at the edge. A system without any reserve does not bend, it breaks at once.
- **Success hides information.** The better your protection works, the less you see of what it protects you from.
- **No practice.** People learn to repair what breaks often. What breaks once in five years finds everybody unprepared.

Small and regular stress works against all three, like training for a muscle.

**Four kinds of faults that you can create:** stop a copy; make answers slow; let one certain call fail; and take people away (see below). Slow answers find other mistakes than stopping does: a missing plan B, or a program that breaks when answers arrive in another order. To let one call fail, you can mark a single request at the entrance: "this one will fail between G and H". So you hurt one request, and not all.

**What to break first?** At the beginning, chance is good enough, because there are many weaknesses. Later, think backwards: what does a successful order need? Take away one of these supports. Also study the days on which something broke and *nobody* noticed. Something has caught the fault. What was it? Some companies let a program find these supports in the traces.

**After you have found a weakness:** repair it here, look for the same weakness in all other services, and then let a tool repeat the experiment regularly. The tool needs limits: never stop the last copy, never hit the same customer with every experiment, and tell the monitoring that a test is running.

**Who takes part?** At Netflix, every service takes part, unless its team asks for an exception and explains it. For a beginning, volunteers are better. You get some good stories, and less resistance. And silence does not mean yes. An engineer once announced chaos tests by mail, got no answer, and started. The test environment was broken for a week.

**Test the people, too.** Choose some colleagues by chance. For one day, they are "not there" and may not answer. What can nobody else do? Write this down like the result of an outage. Agree on a code word that means: "This is a real emergency, the exercise is over."

👉 **Now try 6.2 to 6.5.**

> #### 🔎 Going deeper (optional, skip on first read)
>
> - **Measuring incidents.** *Time to detect* is from the beginning to the first alert. *Time to recover* is from the beginning to healthy users. Watch the direction over many months. Averages over a few incidents mean little, because every incident is different.
> - **Counting incidents as a goal is dangerous.** If a team gets a bonus for few incidents, the incidents do not disappear. The reports do.
> - **Near misses.** The disk was at 98%, and somebody noticed by chance. Write a short postmortem for that, too. It is the cheapest lesson that you can get.
> - **Automation surprise.** Many large outages began with a tool that did exactly what it was told, on far too many machines. Add chaos experiments for your automation: what does it do if it gets an empty list?
> - **People are part of the system.** Try an exercise in which the most experienced person may not say anything. You will find out quickly which knowledge exists only in one head.
> - **Tools for Kubernetes.** Chaos Mesh and LitmusChaos can kill Pods, slow down networks and fill disks, with time limits. Learn the principle by hand first.

### 3.8 On call in numbers: how much is healthy?

Section 3.1 described a healthy plan in words. This part gives you numbers, so that you can discuss it with your team and your manager.

**Why we care about the repair time.** The users feel two things: how often it breaks, and how long it stays broken. The technical names are *mean time to failure* (MTTF, the average time until the next failure) and *mean time to repair* (MTTR). People make the second one longer. Someone must wake up, find the laptop, log in and read. So a system that repairs itself can fail *more often* than another one and still be available for a larger part of the year.

Where a person is needed, preparation helps more than talent. Google found that a written guide for an alert (a runbook or *playbook*) makes the repair about three times faster than improvising. An engineer who has practised and holds a good runbook beats the lonely hero.

**How fast must you react?** This follows from the SLO, and not from a feeling. 99.99% leaves about 13 minutes per quarter. If you need 15 minutes to reach your laptop, the budget is gone before you begin. Common values are 5 minutes for a service that users see directly, and 30 minutes for others. Everything that is not a page waits for working hours. A page, on the other hand, comes before all other work, also before your project.

Let the alert reach you in more than one way, for example first a message in an app, and then a phone call. One of the two will wake you, also when the internet is slow.

**How much time?** At least half of an SRE's time belongs to engineering (Lesson 0034, section 3.7). Of the rest, at most a quarter of the total time should be on-call duty. Now you can calculate the team. Each week needs a primary and a secondary, so two person-weeks. If nobody should be on call for more than one week in four, you need **eight people**.

With two teams in different parts of the world, each covers its own daytime, and **six people per place** are enough. Nobody has to work at night, which is healthier. The price: two teams must keep each other informed.

Why only *one* primary, and not the whole team? If ten people get the same alert, each one thinks that another one will take it. And nine are disturbed for nothing.

What does the secondary do? This varies. In some teams the secondary takes only the calls that the primary misses. In others the secondary also handles the small, less urgent work. Two related teams can also be the secondary for each other.

**How many incidents?** One incident costs much more than the repair. You also search for the reason, write the postmortem and repair the weak point. Together that is about six hours. So in a shift of 12 hours, there is room for **at most two incidents**. The normal number should be zero. If the same small thing wakes you every night, the plan is not balanced, even if each case takes only five minutes.

**Pay or free time.** Give something in return for duty outside working hours, and set an upper limit for it. The limit protects people from taking too many shifts for the money.

#### Feeling safe

Your brain has two ways to think. One is fast and automatic: you see something, and your hand moves. The other is slow and careful. Under stress, the body pushes you to the fast way. "The last three times it was the network, so it is the network again." This trap is called **confirmation bias**: you look only for facts that support your first idea.

The fast way feels good, but in an incident the slow way is usually better. The right balance is this: act on facts, step by step, and question your ideas while you act.

Three things take away enough fear to think slowly:

1. **Clear ways to get help.** You know whom to call. Developers of the service are also reachable.
2. **A clear procedure** for incidents, so that you do not have to invent one (3.3 and 3.11).
3. **Blameless postmortems** (3.5). You know that nobody will hunt you afterwards.

#### Too much, and what to do about it

Sometimes the load is too high. Then treat it like any other engineering problem, with measurable goals: "fewer than 5 tickets per day, fewer than 2 pages per shift, by the end of March". The usual tools:

- Repair the monitoring. Each alert must match something that threatens the SLO.
- One incident should create about one page. If a broken switch sends 60 messages, group them. During a big outage, a storm of messages also disturbs the people who repair it. Silence the doubles.
- Borrow an experienced SRE from another team for some months.
- As a last step, **give the pager back**. Until the service is good enough, its developers are on call for it, or both teams share the duty. This is not a punishment. Both sides look at the list of problems and work it off together.

Being on call is not a goal in itself. It is the way to stay in touch with reality. Engineers who feel how the system behaves build better systems.

#### Too little is also a risk

If nothing happens for half a year, people forget how the system works. They become unsure, or too sure of themselves. So each engineer should be on call at least once or twice per quarter. This also means that a rotation can be too large.

And if a shift almost never brings a single event, ask if this service needs somebody awake at night at all.

For the time between the shifts, use practice (3.6): a weekly game in which one person plays an old incident, and a yearly exercise in which the whole company practises a disaster for several days.

👉 **Now try question 5 in Exercise A, Section 12.**

### 3.9 A method for finding the fault

Some people seem to find each fault by magic. They do not. They follow a method, and they know the system. You can learn both. The first one is in this section.

```mermaid
flowchart LR
    R["Report"] --> T["Triage: help first"]
    T --> E["Examine"]
    E --> D["Diagnose: make guesses"]
    D --> X["Test one guess"]
    X -- "wrong" --> E
    X -- "right" --> C["Cure and write down"]
```

**In words**: a report comes in. You first reduce the damage. Then you look at the system, make a guess, and test it. If the guess was wrong, you look again. You go around this circle until a guess survives. Then you repair, and you write it down.

This is how a doctor works, too: complaint, first aid, examination, possible illnesses, test.

#### Report

A good report has three parts: what did you expect, what happened, and how can one repeat it? Use the same form for everybody, and put each report into a ticket system that you can search. Do not send it to your favourite colleague. That person becomes the helper for everything, and nobody else learns about the problem. The form can also help the reporter: it asks for the details that you always need, and it offers a small test or repair that people can do themselves.

#### Triage

*Triage* is a word from hospitals: who needs help first? You know the answer from 3.2: first the users, then the cause. Pilots learn the same rule. In an emergency they first keep the plane in the air, and then look for the fault. If the system is damaging data, it is better to stop it completely than to let it run.

#### Examine

- **Metrics**: what do the graphs show, and when did it begin?
- **Logs**: they are most useful when they have a fixed structure (Lesson 0014), and when you can raise the level of detail *while the program runs*, without a restart. With much traffic, log only one request in a thousand, or only requests that match a filter.
- **Traces**: which service did the slow request visit? For that, all services must pass on the same request number.
- **State pages**: a page in the program that shows its current settings, open connections and last errors.
- **Your own small client**: send a request yourself, for example with `curl`, and look at the complete answer. If the test from outside only says "failed", improve it, so that it also shows *what* came back.
- **Special tools**: if you ask the same question every month, write a small tool for it, and share it.

#### Diagnose

These four ways of thinking lead to good guesses:

1. **Simplify.** Each part receives something and gives something back. Send in test data with a known result, and look between the parts: where does right become wrong? If you can repeat the fault in a test system, you have won half of the battle.
2. **Divide.** With few parts, go from one end to the other. With many parts, cut the chain in the middle: is the data still right here? Then you know which half contains the fault. Cut again.
3. **Ask "what", "where" and "why".** *What* is the program doing at the moment? *Where* does it use its time and memory? *Why* does it do that? For example: the database is slow. What? It uses all of its CPU. Where? It is sorting. Why? The query asks for an order that has no index.
4. **Ask what touched it last.** A running system tends to keep running until something pushes it: a release, a new setting, more traffic. Keep a log of all changes, and draw them as lines into your graphs. Then you see at one glance that the errors began one minute after release 5.2.

#### Test

A good test separates the guesses. "Can the app reach the database?" is good: with *yes*, a network fault is out; with *no*, a slow query is out. Begin with the most probable guess, and with tests that are safe. It often helps to walk the way of the program yourself, step by step: the same machine, the same address, the same user. Three warnings:

- **The test may lie.** From your laptop, the database does not answer, because a firewall blocks laptops. The server may reach it without a problem. Test from the place that has the trouble.
- **The test may change the system.** Very detailed logs make a slow program even slower. Is it slow because of the fault, or because of your logs?
- **Some tests only suggest.** Faults that depend on exact timing are hard to repeat. "It did not happen in ten tries" proves little.

Write down what you guessed, what you did and what you saw. After an hour you will not remember, and you need the list to put everything back to normal. A shared chat is a good place. It adds the time by itself, and others can follow without disturbing you.

#### Traps

- You look at a graph that has nothing to do with it, or you read it in a wrong way.
- You do not know how to change the system safely, or how to undo a change.
- You love an unlikely theory. Common things are common. If you hear hooves in the city, think of horses and not of zebras. If two explanations fit equally well, try the simpler one first. And yet, now and then it is a zebra. In large systems, several small faults can also act together.
- You hold on to the reason of the last incident.
- You take a coincidence for a cause. Two curves rise together. Perhaps one causes the other, perhaps a third thing drives both, and with thousands of curves some match by pure chance.

#### Cure, and accept "probable"

In production, you often cannot *prove* the cause. Too many things act together, and you cannot break it again to check. "This was very probably the reason" is an honest result. Write down what went wrong, how you found it, how you repaired it, and how it can be prevented. Then look if the same mistake is hiding in other places.

**A negative result is a result.** "We tested the new web server. It cannot hold more than 800 connections, so we did not choose it." This sentence saves the next team a month. Publish it, together with the tools that you used. Be a little suspicious of a report that mentions no failure at all. Either the author did not look closely, or they left something out.

#### A short example

A team launches a new service, and its answers become slower each hour. The number of requests has not changed. First, they add servers. This does not cure anything, but it lets the launch go on while they search.

Then they ask "where does the time go?" A profile shows: the program reads through a list for each request. The question "what touched it last?" leads to a security scan that runs since yesterday. Each request with an unknown address adds one more entry to this list, and nothing ever removes one. So the reason was not *more* work, but a *different kind* of work. They remove the useless entries, and the service is fast again.

**Make it easier for next time.** Build metrics and structured logs in from the first day. Give the parts clear interfaces, so that you can look between them. And give each request one number that all services pass on.

#### "A trained person will not do that"

During the Apollo programme, a child played with a simulator of the spaceship and started a wrong program in the middle of the flight. The simulator crashed. An engineer wanted to add a check to the software. The answer was: a trained astronaut will never do this. So only a note was written. On a later real flight, a trained astronaut did exactly this, and important data was lost. The note helped the team to repair it in time.

The lesson: if a mistake is possible, one day somebody will make it. Add a check to the software. If you cannot, then at least write the danger down, together with the way back.

👉 **Now try question 6 in Exercise A, Section 12.**

### 3.10 Three kinds of emergencies that we cause ourselves

Many emergencies begin with something that we did. Three typical kinds, each with its lessons:

**1. The test that went too far.** A team blocks one database on purpose, to find hidden dependencies. Within minutes, several other services fail, which nobody expected. The team wants to end the test, and the command for it does not work.

- Stop the test at once when it hurts more than planned.
- Test the way back **before** the test. An "undo" that was never tried is only a hope.
- A process that nobody knows is not a process. The new incident plan was good, but half of the people had never heard of it.

**2. The change that looked harmless.** A small change of configuration goes to all servers on a Friday. It was seen as low risk, so the test on the first servers was short. A rare combination of settings makes the program crash everywhere.

- **Each** change goes out step by step, also the harmless one.
- The author watches the alerts and the chat after the change. In this story, the author did, and could undo it within minutes. That was luck, and luck is not a plan.
- Your own tools may depend on the broken system. If the login service is down, can you still log in to repair it? Keep a second way for access and for talking to each other, and command-line tools that work without the fancy web page. Use them now and then, so that you know they work.
- A speed limit for changes is a gift: it gives you time to notice.

**3. The automation that did too much.** A tool for old servers gets the wrong list and begins to erase healthy ones.

- Stop **all** automation first. Do not try to find out which one it is.
- Move the users to another place. A page that is a little slower is better than no page.
- Rebuild in the order of importance. And expect that the rebuilding itself becomes a problem: when hundreds of machines load their system at the same time, the network and the install server are overloaded. Test a mass rebuild once, before you need it.

**What all of them share.** Each problem had a solution, even if nobody saw it at first. If you do not find it, ask more people, and quickly. The person who caused it is often the one who knows most about it, so nobody must be afraid to say "that was me".

Afterwards, write the history down, and check that the actions are really done. Do not stop at the small repair ("this one setting now has a check"). Ask the harder question, too: "why could one setting stop everything?" And ask big questions before life asks them: What if the power fails in the whole building? What if there is water on the floor of the server room? What if one data centre is gone until tomorrow? What if somebody attacks us? Who does what in the first ten minutes?

### 3.11 Managing a larger incident

You know the four roles from 3.3. The system comes from fire departments, where people who have never met must work together within minutes. When an incident grows, a few more rules help.

**Clear roles give freedom.** This sounds strange. But if I know that Lena writes to the customers, I can forget the customers and look only at the database. If I am not sure, I have to think about both.

**Roles can split.** If the commander has too much to do, they create groups: "Mia leads the database group. Tom leads the payment group." Each leader works with the same rules. The other way round is also true: **the commander holds each role that nobody else has.** If there is no writer, the commander writes, or gives the task to somebody.

**The writer grows into a planner.** In a long incident, somebody must think about tomorrow: write tickets, order food, organise the handover to the next shift. This person also keeps the most important list of all: **what is different from normal at the moment?** "Alerts for group B are silenced. The suggestions are switched off. Server 7 is out of the traffic." After the incident, each line must be undone.

**One known place.** People must know where to find the commander: a room, a call or a channel. A text channel has a big advantage: it keeps a log by itself. A small bot can write all alerts of the service into it.

**A living document.** The state of the incident lives in one document that several people can edit at the same time. The commander makes sure that it is up to date, also when somebody else is typing. It may be messy, but the most important things are at the top: summary, who has which role, current state, what must happen before we close it (for example "30 minutes with normal numbers").

Use a template. Keep it afterwards, because it is the best source for the postmortem. ⚠️ Do not keep this document on the system that you are repairing.

**When do you declare?** Section 2 gave you signs. One more is a time limit: if an hour of concentrated work has not solved it, declare. And do not wait too long in general. It is easier to declare early and to close it after ten minutes than to bring order into chaos three hours later.

**Practise the process while nothing burns.** People forget it quickly. Use the same roles for normal work: a big planned change with several teams, or a disaster exercise. You can also replay an old incident that another team has solved.

**A short list for the wall:**

1. **Prioritise**: stop the damage, bring the service back, save the evidence.
2. **Prepare**: write the plan before, together with the people who will use it.
3. **Trust**: let each person work freely inside their role.
4. **Watch yourself**: if you feel panic, say so and get more help.
5. **Look around**: from time to time, ask if your current way is still the best one.
6. **Practise**, and **change roles**: whoever was the commander last time takes another role today.

### 3.12 Making postmortems a habit

One good postmortem is nice. A whole company that learns is much better. That needs some rules and some patience.

**Decide beforehand when you write one.** A usual list: users felt it for longer than X minutes; any data was lost; the person on call had to intervene (a rollback, moving the traffic); the repair took longer than Y; the monitoring did not notice it and a person found it by chance.

The last point is important: if no alert came, there is a gap in the monitoring. In addition, anybody who was affected may ask for one. A postmortem costs time, so do not write one for each small thing. But do not see it as a punishment either.

**Never look down on a team that writes many.** If people laugh about "the team with all the postmortems", the postmortems will stop, and the outages will not.

**Change anger into action.** Suppose that somebody writes: "This old tool is broken every week! I am sick of it, we should throw it away." The person is right, but nobody will act on this sentence. Write: "The tool needed four manual repairs this month. A rewrite of the import would remove all four. The next person on call will be thankful."

**Review it.** A draft that nobody has read might as well not exist. Experienced engineers should ask:

- Was all the important data saved?
- Is the impact complete?
- Did we dig deep enough for the causes?
- Are the actions the right ones, and is their priority right?
- Are the actions sensible? Right after an outage, people wish for extreme things. Look at them again some days later. A small test may protect you better than one more alert.
- Did everybody hear about it who should?

Use a tool in which several people can write and comment at the same time. A small program can prepare the draft: it copies the alerts, the chat and the graphs of the incident into the template. Set a regular meeting for open drafts, so that they get finished.

**Share it.** Begin with the team, and then go as wide as possible. Remove customer data first. Keep all postmortems in one place where everybody can search.

**Keep the habit alive:**

- A "postmortem of the month" in the company newsletter.
- A reading club: people meet, and discuss an interesting old one, also with those who were not there.
- A role play, in which the original commander is present and the others play the roles again.
- Leaders take part. If the head of the company praises a good postmortem, everybody notices.
- **Reward the right behaviour openly.** At Google, an engineer made a change that took a service down for some minutes, noticed it at once, and rolled it back. The engineer was praised in front of many colleagues, for the fast and careful reaction.
- Begin with a trial of some months, if people are afraid of the extra work.
- Ask the teams now and then: does the process help you? What is annoying? Then improve the process, too.

### 3.13 Tracking all outages, also the small ones

Suppose that your car makes a small noise each week. No single noise is worth a visit to the garage. But if you write them down, you see: it is always on cold mornings, and it becomes more frequent.

Postmortems have the same blind spot. They exist only for big incidents. A small problem that happens every day never gets one. Neither does a problem that hits twenty teams a little. And without a starting number, you cannot say if your work has improved anything. So good teams also keep a **list of all alerts and outages**.

A simple tool for this does five things:

1. **It collects.** Every alert lands in one place, also those that nobody answered. (An alert without an answer goes to the next person after some minutes.) Each team sees one list instead of five mailboxes.
2. **It groups.** One broken network switch can send 40 alerts to 6 teams. The tool lets people combine them into *one* incident. Now you can count incidents per day as well as alerts per day. The difference between these two shows how noisy your monitoring is.
3. **It takes notes.** Not each alert was an incident. Some were false alarms, some were tests. Mark them.
4. **It has free tags.** People add short words, such as `cause:network`, `cause:network:switch` or `action:rollback`. Do not force a fixed list on everybody. Each team knows best what it needs, and good tags spread on their own.
5. **It writes the handover.** At the end of the shift, the tool makes a message with everything that happened and that is still open. The same list is the basis of the weekly meeting.

**What can you learn from it?** There are three levels:

| Level | Question | Example |
| :--- | :--- | :--- |
| Count | How many alerts per week, per shift? | 14 this week |
| Compare | Is this more than last month? More than other teams? | Twice as many as in May |
| Understand | What is the shared reason? | A third have the tag `cause:certificate` |

Be careful with simple counting. "The database causes most incidents" may only mean that the database has the most nervous alerts. A number of incidents says nothing about how bad or how difficult they were. To see trends over many postmortems, give the template some fixed fields, for example cause, detection and duration.

**During an incident**, the list helps as well. The first question is often: "Have we seen this before, and what did we do?" The second: "Do others have trouble at the same time?" If you see that the database team is already working on an incident, you do not have to search in your own code. You can link your incident to theirs. And if the database looks sick, but its team has no alert at all, call them. Perhaps they do not know it yet.

Some teams use the same list as a diary for silent things: "Somebody used the emergency account at 14:10", or "the yearly key change was done". Nobody is woken, but later you can find it.

👉 **Now try question 7 in Exercise A, Section 12.**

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

| Healthy limits | |
| :--- | :--- |
| Time on call per person | At most 25% |
| People for one place, two places | 8, or 6 + 6 |
| Incidents per 12-hour shift | At most 2. Normal is 0 |
| Declare an incident at the latest | After an hour without a solution |

| Finding a fault | |
| :--- | :--- |
| The circle | Report → triage → examine → guess → test → cure |
| Four ways to a guess | Simplify, divide, ask what/where/why, ask what touched it last |
| A good test | Its result excludes at least one guess |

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
5. A team of four people shares the on-call duty, with a primary and a secondary each week. How much of their time is each person on duty? Is this healthy?
6. The app cannot reach the database. You try it from your laptop, and it does not work there either. A colleague says: "So the database is down." What is wrong with this test, and what is a better one?
7. In one month there were 200 alerts, but only 20 incidents. What does this tell you, and what do you do?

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
5. Two duties per week for four people: each person is on duty in two of four weeks, so half of the time. That is twice the healthy limit of a quarter. The team needs eight people, a second team in another place, or a simpler service.
6. A firewall may block laptops while the server is allowed. The test does not separate the guesses. Test from the place that has the trouble, for example from inside the Pod of the app. Then test from a second Pod. If only the app fails, the database is not down.
7. On average, one incident sends ten alerts. The monitoring is noisy. Group alerts that belong together, delete those that nobody acts on, and tag the incidents to find the shared causes.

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

Five more lessons wait if you want to go further. They are for reading in small pieces, and in any order: very large systems (0036), security (0037), architecture and teams (0038), the future of data systems (0039), and SRE teams and launches (0040).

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

Before you read on, build something. You need something that is yours.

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

You have worked through the whole main road, 35 lessons. You are one of these people now. Welcome.

---

## Where to go next

- Weak in one area? Go back to that lesson, and do only its exercises.
- Ready for your project? Begin with the checklist above, and with an empty git repository.

## Further reading

- Beyer, Jones, Petoff, Murphy (editors), *Site Reliability Engineering* (2016), Chapter 11 "Being On-Call", Chapter 12 "Effective Troubleshooting", Chapter 13 "Emergency Response", Chapter 14 "Managing Incidents", Chapter 15 "Postmortem Culture" and Chapter 16 "Tracking Outages". Free to read at `https://sre.google/books/`.
- Michael T. Nygard, *Release It!*, 2nd edition (2018), Chapter 2 (the investigation of an outage), Chapter 10 (the report about the storage outage) and Chapter 17 "Chaos Engineering".
- "Principles of Chaos Engineering": `https://principlesofchaos.org/`
