# Lesson 0040: SRE Teams, Launches and Engagement

> Machines do not run a service alone. People do. This lesson is about the people: how a team finds and trains new colleagues, how it protects its time, how it talks, how it brings a new product to the public, and what we can learn from pilots and lifeguards.

## Before you start

**After this lesson you will be able to:**

- Describe who works in a site reliability team, and why a mixture is good.
- Write a learning plan for a new colleague who will be on call.
- Organise tickets and interruptions so that people can still think.
- Recognise a team that is drowning, and help it without doing its work.
- Run a weekly production meeting that is worth the time.
- Prepare a launch with a checklist, stages, feature flags and a plan B.
- Decide if and how an operations team should take over a service.

**Read these lessons first:**

- Lesson 0034, especially 3.7 (toil) and 3.8 (what an SRE team does).
- Lesson 0035: on call, incidents and postmortems.
- Lesson 0033: feature flags and the technical side of a release.
- Lesson 0036 helps, but you can also read it later.

You do not need an SRE team to use this lesson. If you are alone, or if you are three people, most ideas become smaller, but they stay true. There are few commands here, and much to talk about.

**A plan for several sittings**

| Sitting | Read | Then do |
| :--- | :--- | :--- |
| First | Sections 1, 2, 3.1 and 3.2 | 6.1: the outage game |
| Second | 3.3 and 3.4 | 6.2: look into a pile of tickets |
| Third | 3.5 | Questions 5 and 6 of Exercise A |
| Fourth | 3.6 and 3.7 | 6.3 and 6.4: feature flag and launch plan |
| Fifth | 3.8 to 3.10 | Questions 9 and 10 of Exercise A |
| Sixth | Sections 4 to 11 | The rest of Section 12, then 6.5 |

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| SRE | Site reliability engineer, or the whole field (Lesson 0034) |
| Shadowing | You go along with an experienced person, and only watch |
| Reverse shadowing | You lead, and the experienced person watches |
| Mentor | An experienced colleague who cares for your learning |
| Reverse engineering | Finding out how a thing works by examining it |
| Interrupt | Anything that takes you away from planned work |
| Flow | A state of deep, happy concentration |
| Ops mode | More work is answered with more people, and not with better systems |
| Production meeting | A weekly talk about the state of the service |
| Tech lead | The person who gives the technical direction of a team |
| Launch | The day on which outside people first see something new |
| Launch checklist | Questions that must be answered before a launch |
| Dark launch | Real traffic also goes to the new system, but nobody sees its answers |
| Production readiness review | A structured check before a team takes over a service |
| Onboarding | Taking in a new person or a new service, step by step |
| Framework | A prepared frame for programs, with the common parts already inside |
| Platform | Shared, ready-made building blocks and tools on which many teams build |
| Swing capacity | Reserve that you can move to the place where it is needed |

---

## 1. What Is It?

### The problem in daily life

A restaurant opens. The cook is excellent. But a new waiter gets ten tables on the first day, without any explanation. The telephone rings in the kitchen all the time. A newspaper has announced a "grand opening with a free dessert", and nobody has told the cook. On Saturday, the restaurant collapses, although the food is very good.

Nothing was wrong with the oven. The restaurant had problems with *training*, *interruptions* and *planning*.

### The plain explanation

The other lessons of this block explained reliable *systems*. This lesson explains how *people* work together around them. Four questions guide us:

1. How do new people become good colleagues? (3.1, 3.2)
2. How does a team keep time to think? (3.3, 3.4, 3.5)
3. How does something new reach the public without a disaster? (3.6, 3.7)
4. Which services does the team care for, and how? (3.8, 3.9)

At the end, 3.10 looks at other professions in which mistakes cost lives.

---

## 2. Why Do We Use It?

**Tools become old, reasons do not.** A company changes its monitoring program every few years. But the thoughts behind a decision stay useful: *why* did we choose this goal, *why* do we refuse work above this limit? So write down your reasons, and not only your settings. A team that knows the reasons can decide well in a new situation.

**It is cheaper to begin early.** It is the same with security. If a small company begins on day one with a few good habits, they grow with it. If it waits until it has a hundred services, it must rebuild a running machine. You do not need a big team for this. One person who asks "What happens if this fails?" is a beginning.

**Perhaps you already have this person.** In many companies, somebody quietly does this work without the title: writes the scripts, repairs the alerts, asks about backups. Find this person, say thank you, and give them time for it.

### A small calculation

A team of six has 20 tickets per week. Each needs 20 minutes. That is less than 7 hours, so it does not sound bad.

```text
the tickets themselves      20 × 20 minutes  =  about 7 hours
getting back into the work  20 × 40 minutes  =  about 13 hours
```

**In words**: if the tickets are thrown at people in the middle of other work, the time to find back into this work costs more than the tickets. (The 40 minutes are an assumption. Measure your own.) If one person takes all tickets in one block, most of the 13 hours disappear. The tickets are the same, only the organisation is different.

---

## 3. How Does It Work?

### 3.1 Who is in the team?

A good football team does not have eleven goalkeepers.

**Two kinds of experience.** An SRE team mixes people who come from software development with people who know operating systems and networks very deeply. All can program. The first group brings good engineering, the second one knows what really happens below. Together, they see more.

**One character trait** helps especially: people who quickly get bored by manual work, and who can replace it with software. If somebody enjoys doing the same thing by hand for the hundredth time, the system will never improve.

**Different people see different dangers.** A team in which all have the same history also has the same blind spots. Mixed teams find better solutions. But they must take more care when they talk, because less goes without saying.

**Half running, half building.** The same people run the service *and* improve it. Imagine a pilot who also designs the aeroplane. They feel each weakness on their own skin, and they have the time to remove it. If you take away one half, you lose the effect: only running makes tired people, and only building makes people who forget reality.

**Easy moves.** If engineers may change between the product teams and the SRE team, both sides learn. The developer who was an SRE for a year writes other programs afterwards.

**The difficulties, honestly:**

- Such people are hard to find, because you want two professions in one person.
- The rules are unusual. "We stop releases until the next quarter, because the budget is empty" sounds strange to many managers.
- So it works only with strong support from the top. Without it, the first angry phone call breaks the rules.
- One person with the title "responsible for reliability", but without the skills and the time, changes little.

### 3.2 How new people learn

Many teams train like this: "Here is the ticket queue. Take the next ones. If you have questions, ask somebody. One day you will understand it all." This is called *trial by fire*. Some people survive it. Others, who would have become excellent, leave. And nobody learns *why* something works, only which button helped last time.

A new person has three questions. What am I doing here? How far have I come? When am I ready? Give them a path that answers all three.

**Why so much effort?** On call, you put the service into the hands of one person at night. The whole team must trust this person: they know the system, they can examine strange things, they ask for help, and they stay calm. Training builds this trust. And people learn in different ways: some read, some listen, some must touch. So offer a mixture.

| Better | Worse |
| :--- | :--- |
| A path with steps that build on each other | A flood of random tickets |
| Thinking, comparing, understanding the basics | Only following lists |
| Reading about old failures together | Keeping failures secret |
| Breaking and repairing a practice system | The first real repair is at 3 in the morning |
| Everybody knows something about everything | One expert per part, whom nobody can replace |
| A small, real project from the beginning | The interesting work goes to the old hands |

#### A learning path

Follow the way of a request through your system: first the entrance (DNS, load balancer), then the frontend, then the services behind it, then databases and the platform. At the end, put it all together: how do we search for faults, whom do we call?

For each part, write one page. It does not contain commands, because commands become old. It contains:

- What stands before it, and what behind it.
- The names of the colleagues who know it well.
- What you must know before you go on. ("How do you roll back a release of this part?")
- Two or three good documents.
- Questions that you can answer only if you have understood it. ("Which part will be full first? What would you do then?")

A **mentor** looks at the answers. This is not an exam, it is a talk. With each finished step, the new person gets more access: first only reading, later changing.

This list helps three groups. The learner sees where the system ends and what is important. The mentor sees what is difficult. And the team has a common promise: whoever has done this is one of us.

**New people repair the documentation.** Experienced people do not notice that a page is wrong, because they do not need it. A newcomer notices it at once. So give them the two oldest pages as a task, and let them ask the expert for this part. Then they know the page, the part and the colleague.

#### A real piece of work

Learning alone is dry. Let the person own something small on the side. Good first projects:

- A tiny visible change in the product, and then follow it all the way into production.
- Monitoring for a place where the team is blind at the moment.
- Automation of a small annoyance that nobody had time for.

Later, an experienced colleague will come and ask *them* how it works. This feels very good.

#### Three abilities that matter

1. **Finding out how unknown things work.** There is always something that you have never seen: a new version, a foreign service. Practise it like a detective.
2. **Comparing.** Many faults are the question "Which one is not like the others?" Is it only this version, only this region, only this kind of machine? In a large system, you must think in shares and probabilities, and not only in steps. (Lesson 0035, section 3.9 shows the method.)
3. **Improvising.** The instruction does not help, and the expert is on a plane. Then you need a second tool and a third idea. The greatest danger is a belief that you have never tested. If you are stuck, take a step back and ask: "What do I *know*, and what do I only *assume*?"

A good exercise for all three: "The team that built this service is on a ship without internet. You must run it from tomorrow. Find out how it works." The learner follows a request from the browser on, looks for a second entrance, and draws a map. Then an experienced colleague looks at the map. Nearly always, the expert learns something as well, because the system has changed since they last looked.

#### Five steps to being on call

1. **Read about failures.** Collect your best postmortems for teaching. Some teams have a reading club, and invite the author. Write good ones in such a way that somebody who joins next year can understand them.
2. **Play an outage.** Once a week, for 30 to 60 minutes, somebody is the *game master* and has prepared an incident. Two colleagues are "on call". They say what they would do, and the game master tells them what they see.

   The incident can be an old one, or a guess about a function that comes next month. The game master also plays the other teams, and leads the players back if they follow a wrong trail for too long. Funny names and a relaxed mood take away the fear. You will do this in 6.1.
3. **Break something real, but separate.** Take a copy of the system without customers, give it artificial traffic, and let an experienced colleague break it. Or do it together: before each damage, everybody says what they expect. Then look. The surprises are the lesson, and some of them are new bugs.
4. **Shadow.** The learner gets a copy of each alert, at first only in working hours, and with different colleagues. There is no pressure, because somebody else is responsible. Afterwards, the two talk about it: "Why did you look there first?" If there is a postmortem, write it *together*. If you give it to the newcomer alone, they learn that postmortems are a punishment for the youngest.
5. **Reverse shadow.** The newcomer leads. The experienced colleague examines quietly in the background, changes nothing, and helps if asked.

Then comes a last check, and the first own shift. Celebrate it! It is a big day.

**Learning does not end there.** The system changes while you look away. So let colleagues present what is coming, regularly, and record it. Then you have a library for the next newcomers. Give talks for the developers, too. The better they know your work, the better they build.

👉 **Now try 6.1.**

### 3.3 Interruptions: protecting the time to think

Work that keeps a system alive comes in three kinds:

| Kind | Example | An answer is expected in |
| :--- | :--- | :--- |
| **Pages** | Alerts from production | Minutes |
| **Tickets** | "Please check my configuration" | Hours, days or weeks |
| **Regular duties** | Releases, updates, small questions | No fixed time, but they interrupt you |

Teams usually measure how fast they answer, how many requests wait, how bad and how frequent they are, and how many people they have. All these numbers push into one direction: answer faster! Not one of them shows what it does to the people.

#### Why an interruption is expensive

You know the feeling: you have worked on a problem for an hour, everything is in your head, and you forget the time. This is called **flow**. In this state, people do their best work, and they like it.

"Do you have a minute?" The question takes 20 minutes. But then the whole building in your head is gone, and you must build it again. The real price can be two hours.

There is a surprise: *full-time* interrupt work can also be satisfying. If tickets are your only task today, you close one after the other, and you see your success. Then the tickets are no interruption. **The mixture makes people ill**: trying to write a program while the alerts can ring at any moment.

Over some months, most people are happiest with some of both, one after the other. The best share differs from person to person, so ask.

#### One thing at a time

So the rule is: **when you come to work in the morning, you know if today is a project day or an interrupt day.** Never both. A whole week in one mode is ideal. A day is good. Half a day is the minimum.

What does this mean for the team?

- **On call means on call.** Do not plan any project progress for this week. If nothing happens, take tickets, tidy up the documentation, and do other work that you can drop at once. If a project cannot wait for a week, then somebody else must be on call.
- **The second person** may work on projects if they are only a reserve. If they really help, they are on interrupt duty as well.
- **Never give tickets to random people.** Then *everybody* can be interrupted at any moment. One person takes them, full-time, for a fixed time. If it is too much for one, take two. Do not spread it over all.
- **Give long tasks to a role and not to a person.** A release that takes three weeks belongs to "the release duty of this week". It is handed over in a tidy way. For this, the steps must be written down.
- **If it is not your turn, let it be.** Some people help out with tickets, because it feels useful. It hides how much work there really is, and their project stands still.
- If only one person can solve something, solve it with them once, and write it down.

#### Fewer interruptions

A typical ticket duty: everybody has it for one week every two months, suffers, and is happy when it ends. The next person suffers from the same things. Nobody ever looks for the reason.

- **Hand over the tickets, too**, and not only the alerts: "This one came five times."
- **Look through all tickets and pages regularly**, sorted by kind. Is there one reason behind many? If you can repair it soon, silence the alert until the planned day of the repair. That helps the person on duty, and it is a friendly deadline for the repair.
- **Set rules for the people who ask.** A request should make sense, and contain all that you need. If the other person can do a step alone, let them do it, and you only check it. In return, you answer quickly and in a friendly way. Respect goes in both directions.
- **Ask if the thing is worth it.** An old tool with three users causes a third of all tickets, and nobody wants to repair it. Then perhaps it is not that important. Replace it, switch it off, or give it back.

👉 **Now try 6.2.**

### 3.4 Helping a team that is drowning

Sometimes the work grows for months. The team only runs from ticket to ticket. Nobody improves anything, so the next month is worse. This is **ops mode**: more machines need more people, for ever.

A proven help: send *one* experienced person into the team for some time. This person does **not** help to empty the queue. They look at how the team works, and help it to change. One person is enough. Two can look like an inspection, and the team begins to defend itself.

If you are this person, go in three steps.

#### Step 1: understand

Go along on call. Is the service really large, or only noisy? If it is small but important, ask what stops the team from improving it. The aim is a service that works, and not only to keep alerts away from the developers. If it is young, prepare it for growth: a hundred requests per second can become ten thousand within a year.

Find out **what causes the most stress**. It is not always the biggest outage. Sometimes a tiny thing rings every night.

Then look for *dry wood*, meaning fires that have not begun yet:

- Only one person knows a certain part.
- A small tool that the team built itself has silently become very important.
- "We do not repair this, the new system is coming soon." (For a year.)
- Alerts that everybody knows and nobody has explained. (Find the reason, or change the alert.)
- Customers complain, and there is no SLO.
- The capacity plan is: "When the memory is full, we add a server."
- Postmortems whose only action is "undo the change", and not "find out why".
- "We know nothing about this part. The developers do." At the very least, know what the users feel when it breaks, and how urgent that is.

#### Step 2: show how it can be

**Write the next postmortem yourself**, a really good one. Do not criticise the old ones. Some people believe that a system would be fine if only the careless people were gone. This is wrong, and research on accidents shows it again and again. Say it like this: "You were on call, and you decided well with what you knew. Please tell me what you were thinking at each moment. Then we can see where the system misled you."

**Sort the fires** into two lists: work that should not exist (automate it, or remove the reason), and work that belongs to the job. Explain for each point why it is on this list.

#### Step 3: let them change it

- **Begin with an SLO.** Without a number, nobody can say if a problem is important. If the team has none, bring the leaders into one room until there is one. All other advice depends on it.
- **Do not repair things yourself.** Otherwise the team learns that changes are made by others. Find a small task, explain which problem it solves for good, give it to somebody in the team, and be the reviewer. Repeat this two or three times. Write further ideas into tickets.
- **Always give the reason, also if nobody asks.** "No" teaches nothing. "I do not stop this release because of the tests, I stop it because our error budget is empty" teaches a lot. When you are gone, the team should be able to guess what you would have said.
- **Ask questions that lead to the principles.** "This alert rings often, and nobody does anything. What does it tell us about our SLO?" is a good question. "Why is this such a mess?" is not a question. It is an insult.

At the end, write a report: what was the situation, which decisions helped, and what does the team do next? Then leave, but stay reachable. Look in now and then during the next months.

### 3.5 Talking and working together

In a system, data must flow to the right place. In a team it is the same: news about the service, the projects and the people must reach everybody who needs it. Think of your team as a service with an API. Others must know how to ask you something, and what they get back. A bad API is hard to change later.

An SRE often has **two homes**: the product whose service they run, and the group of all SREs. The first one gives purpose. The second one gives common methods, and the courage to say no.

#### The production meeting

There is one meeting that is really worth its time. Once a week, for 30 to 60 minutes, the team looks at its **service**, and not at what each person has done. In the end, all should have the same picture. And what you learn from running the system goes back into its design.

| Point | Question |
| :--- | :--- |
| Planned changes | What happens next week, when, and what do we expect? |
| Numbers | SLOs, load, use of machines. What is slowly changing? |
| Outages | What happened, and what did we learn? |
| Pages | Did this alert ring correctly? Did it have to ring at all? |
| Quiet events | What should have rung and did not? What needs care, but not at night? What can we delete? |
| Old tasks | What did we promise last week? Is it done? |

- **Change the chairperson.** Then the service belongs to everybody. It is also good practice for leading an incident.
- **In a video call, let somebody from the smaller group lead.** Otherwise the larger room talks among itself.
- **All members of the team come, and the developers, too.** If they do not want to, there is a problem in the relationship. Repair this first, perhaps with one person whom both sides trust. If there are too many, each group sends one or two people. Busy people can write their comments before.
- **Use one shared document.** Everybody writes in it before and during the meeting.
- **Keep small promises.** Nothing builds more trust than tasks that are really done a week later.

If it always takes longer than an hour, you are lost in details, or you have too many services for one meeting.

#### Roles, and what a team does not do

A team usually has a *tech lead* (technical direction), a *manager* (people, and everything that nobody else does) and sometimes a *project manager*. Some teams need sharp borders between them. Others share the work freely. This makes them more flexible, but they must talk more.

**Specialise, but not too much.** If a team cares for only one area, it becomes very good at it. But it may forget the rest of the world. Write a short text that says what your team does, and, more important, what it does **not** do.

#### Projects over borders

A company had many dashboard tools. Each team had built its own, because each was praised for its own, and because it was hard to work with others. When some of the authors discovered each other, they first found their tools too different to join. A year later, they had become more similar, and the groups met again. Together, they were faster than all of them alone. The common tool was then *recommended* to others, and not forced on them.

What this and similar projects teach:

- **A project of one person mostly fails**, unless it is very small.
- **Work across several places only if you must.** It costs time and many messages. If you do it, cut the work into parts, and give each part to one group in one place, with a clear aim and a date. The part is finished only when the whole project uses it.
- **Decisions like to happen in the corridor.** Then the others feel excluded. Decide in writing, and invite everybody.
- **Write designs down**, and let all comment.
- **Discuss with a time limit.** Then choose, write down the reason, and go on. If you cannot agree, ask somebody whom all respect.
- **Helpers for some weeks** bring ideas, and later they carry the tool into their own teams. But the parts that they built have no owner afterwards. People who need the result themselves are the best helpers.
- **Meet in person now and then**, perhaps at a neutral place. After a year of e-mails, a colleague is only an address.
- **Watch the size.** A small project needs little management. When it grows, it needs a clear direction, or it wants to do everything and finishes nothing.

👉 **Now try questions 5 and 6 of Exercise A, Section 12.**

### 3.6 Bringing something new to the public

A **launch** is any change that people outside can see: a new product, but also a new button. If you launch once a year, each launch is an adventure. If you launch many times a week, you need a process that is light, or nobody will use it.

Some launches are hard, because the date cannot move. A television show at 20:00 on Saturday does not wait for your bug.

#### Who takes care of it?

At Google, it began with a few experienced volunteers who gave advice. Later there was a small full-time team. Its members have broad experience, they stand on nobody's side, and they do five things: check the plan, connect the teams, push open tasks, give the final yes, and teach. They also say honestly: "If we take this shortcut, this may happen."

Because they see all launches, they notice which step troubles every team, and get it removed or automated. And they make sure that a launch that fails does not pull other products down.

Do you need such a team? Yes, if your company grows very fast, launches all the time, and has many users. Otherwise, one experienced person with a list is enough.

#### A process that people do not avoid

A good process is **light** (little work for the developers), **robust** (it finds the obvious mistakes), **thorough** (it asks about the important points each time), **scalable** (it works for one and for fifty launches) and **adaptable** (it fits a new button and a new product). These wishes fight each other. Three things help:

1. Keep it to the most important points.
2. Let an experienced person decide what fits this case.
3. Make a **fast lane**. A change without a new program and with less than about 10% more traffic gets a tiny checklist.

If the process is too heavy, people go around it. Then it protects nobody.

#### The checklist

Pilots with 20,000 hours still use a checklist before each flight. They are not stupid. Memory fails under stress.

- **Each question has a real accident behind it.** Otherwise it has no place on the list. If everybody adds something "to be safe", the list dies from its weight.
- **Each question leads to a concrete action.** Not "Is it scalable?", but "Run a load test with three times the expected traffic, and write the result here."
- **Lead people to shared building blocks.** "Use our common rate limiter" replaces ten questions. So the list becomes *shorter* over the years.
- **Clean it up** once or twice a year.
- **In a new kind of product, ask for the purpose** of each question. The first phone app is an example: you cannot repair it within minutes, because each user has to install the update.

Here are the themes. Section 7.2 contains a complete list.

| Theme | Important questions |
| :--- | :--- |
| Architecture | Which way does a request take? How many requests does *one page* cause? Is the traffic of users separate from the rest? |
| Connections | Are DNS, load balancer and monitoring ready? |
| Capacity | Is there advertising? How large is the peak? It can be 15 times higher than planned, and it is a different mixture than your test. Beginning in one country is a good protection. Are new machines ordered early enough? |
| Failures | What if a machine, a building or a dependency is missing? And what if it is missing while our program *starts*? Is there a cheaper mode? What if the input is nonsense? |
| Clients | Do programs ask on their own (synchronising, saving, "are you there?")? Do they wait longer after an error, with a random part (Lesson 0032)? |
| Manual steps | Are they written down now, while they are fresh, so that somebody else can do them? A person can also be a *single point of failure* |
| Development | Is everything in git? How do we repair a bug on the evening of the launch? |
| Partners | What can they carry? Can a cache of ours help while they are down? What if they are late, and the date is fixed? |
| Plan | Who does what, in which order, and what if a step fails? |

### 3.7 Techniques for a calm launch

#### Write the plan

Large launches have many steps in many systems, and some need hours. Write down the order, who does each step, and what you do if it fails. Do not expect that a setting behaves in production exactly as it did in the test system.

Think about the date, too. Sometimes a new thing must stay invisible until a minister has said it on a stage. And what if it does not work in time? A plan B can be very small: a second slide that says "coming in the next days".

#### Few first, then more

Nearly nothing should start for the whole world by the push of one button. Go in stages: a few machines, one data centre, all. After each stage, wait and watch. Good tools do this alone, and go back alone if the new version behaves badly (Lesson 0036, section 3.2).

This also works outside your own servers. App stores can offer a new version to 5% of the phones first. And **invitations** or a daily limit for new accounts keep the number of users under control.

#### Feature flags as a system

You know the feature flag from Lessons 0013 and 0033: the code is there, but switched off. In a large company, this becomes a system of its own. It can:

- Test many changes at the same time, each with a small group of users, usually 1 to 10%.
- Raise the share step by step, up to 100%.
- Send one user always to the same variant.
- Switch each change off alone, at once.
- Fall back to the old way by itself if the new code fails.
- *Measure* if users like it. So you can try a half-finished idea with a few people, before you spend months on making it perfect.

The flag system itself must be tested very well. Then most small changes need no launch review at all.

There are two kinds. The simple one changes only the surface, for example the colour of a button. The strong one can change any logic, and may even send a user to different servers. You will build a small one in 6.3.

#### A dark launch

You want to know if the new search can carry the load. So the system sends each real question to the old *and* to the new search. The user sees only the old answer. The new one is thrown away, or compared. So you test with real traffic, and nobody is hurt. (Be careful with actions that change something, such as payments. Never do these twice.)

#### Clients that behave badly

Programs outside your building are the most difficult part. A new version asks every 60 seconds, and not every 600: ten times more traffic. Somebody decides that all phones load updates at 02:00, "because people are asleep": now all of them come at once. Each client should choose a random time. After an error, it waits longer and longer, with a random part. And it does not repeat errors that will not change, for example a "not found" (Lesson 0032).

**Keep control over clients.** Let each app fetch a small settings file now and then. In it stand things like "ask every 600 seconds", or "new function: off". So you can calm down a million phones within hours. You can also ship a function *asleep*, and wake it up later. If it causes trouble, you switch it off, and nobody has to install anything. You also need only one version of the app, and not one with the function and one without.

#### Load tests, because you cannot guess

You might think: twice the traffic needs twice the CPU, and when it is full, everything becomes a bit slower. Real systems do not behave like this. Empty systems are slow at first, because caches are cold. Then there is a comfortable middle part. And near the limit there is a bend: suddenly, times explode.

One service wrote a detailed log entry for each error of a neighbour. Writing the entry cost more than normal work. So a few errors made it slower, this caused more errors, and more entries, until it stood still. Nobody could have calculated this. A load test shows it (Lesson 0033, section 3.6).

And do not confuse the first day with a normal day. A launch often brings more visitors than any later week, and exactly then, everybody is watching.

👉 **Now try 6.3 and 6.4.**

> #### 🔎 Going deeper (optional, skip on first read)
>
> **What no launch process can solve.** Three problems come after the launch:
>
> - **Success.** With a hundred times more users than planned, the design no longer fits. It must be built again while it is running. For some time, there will be fewer new functions.
> - **Slowly growing work.** Alerts, updates and manual steps become more each month, unless somebody works against it. Measure it, and keep it below half of the time (Lesson 0034, section 3.7).
> - **The ground moves.** The base systems change, and each team must follow, only to stay where it is. A good rule: **whoever changes a shared base in a breaking way must also bring the tool that moves the users over.**

### 3.8 Which services does the team take over?

There are always more services than SREs. So the first question is: which ones need this care? Many do not. An internal tool that may be broken for a day does not need a night shift.

When a team "takes over production", it cares for six things: the architecture and its dependencies, monitoring, emergencies, capacity, changes, and performance.

#### Small help first

Not each service needs a marriage. Often this is enough:

- **Good documentation**: "How we build services here", with examples to copy.
- **A few hours of advice** before a launch. One or two SREs read the design, and point at the dangerous places.

This is no longer enough when the service has grown a hundred times, or when many others depend on it.

#### Way 1: the review of a finished service

This is called a **production readiness review**. It has six steps:

1. **Agree.** One to three SREs meet the developers. What is the goal (SLO)? Which larger changes may be necessary? What is the time plan?
2. **Analyse.** The SREs learn the service and compare it with a checklist. Does an update hit too many copies at once? Does a page for customers depend on a system that was built for nightly jobs? Are all errors that users see recorded, and do they raise an alert? What do the last postmortems say?
3. **Improve.** Sort the findings by importance, agree on a plan, and repair them **together**. This step can take the longest time. The reviewers work like members of the developer team, so that both sides see and understand each change.
4. **Train.** The reviewers teach the rest of their team: the design, the way of the requests, exercises.
5. **Hand over in steps.** First some duties, then the access rights, then the pager. The developers stay near. Some of them often stay in the on-call rotation.
6. **Go on improving.** The service changes all the time. What you learn goes back to the developers, and into the documentation.

The weak point: it comes **late**. The design is fixed, changes are expensive, and everybody waits for the few reviewers.

#### Way 2: help from the beginning

A mistake on paper costs an eraser. The same mistake in a running system costs a quarter of a year. So SREs join when the service is only a drawing. This is worth it if the service will be large, replaces an important one, or belongs to something that they already run.

- **Design**: you avoid whole kinds of outages. And if there is a compromise, both sides know it and decided it together. Nobody says "Who had this stupid idea?" two years later.
- **Build**: ready libraries, good monitoring, emergency switches.
- **Launch**: stages, flags, dark launch.
- **Afterwards**: the team already knows the service, and the two groups like each other.

An example of good teamwork: an important database was replaced while the service was running. The SREs knew how to read huge amounts of data safely, so they designed this part. The developers knew the rules of the business, so they changed that part. Very early, both agreed on the *interface* between the two parts, and then they could work at the same time.

The new system ran beside the old one, and they compared the results until they were equal. Only then did they switch over. The users noticed nothing.

**Sometimes the team does not take the service in the end.** Perhaps it needs hardly any care. Perhaps nobody uses it. Both are fine. The first one is even a success.

#### Way 3: a platform

Reviews do not grow well. Each one needs two or three people for some months. Each team builds its own logging, a bit different from the others. A good repair in one service does not help the next one. And the number of small services grows much faster than the number of SREs.

The answer: put the knowledge into **code**. SREs and developers build **frameworks** and a common **platform**. Logging, metrics, load shedding, timeouts and settings are already inside, and they behave in the same way for each service, also in different programming languages. The developers write only the business part.

- A new service can be ready for production in days.
- Taking it over needs one person, and not three.
- During an outage, all services look familiar, and automation can work with all of them.
- An improvement in the platform helps everybody at once.
- The size of the platform team depends on the platform, and no longer on the number of services.
- Even services without an SRE team become better.

And there is a new way to share the duty: **the SREs are on call for the platform, and the developers are on call for their own program.** Before, there were only "everything" and "nothing". Today, many companies call this *platform engineering*. Lesson 0038, section 3.6 describes the team behind such a platform. A cluster with ArgoCD, common Helm charts and ready dashboards is a small step in this direction.

👉 **Now try questions 9 and 10 of Exercise A, Section 12.**

### 3.9 When the operations team builds software

Lesson 0036, section 3.13 described a program that plans capacity. At Google, SREs built it themselves. That is not strange. The people who run a service know its problems, and their colleagues are the first users and give quick feedback. Such projects also keep the engineers learning, and they attract people with different backgrounds. That helps to avoid blind spots. And only with software can the work grow without the team growing at the same speed.

What they learned is useful for each internal tool:

**Building it**

1. **Begin small, and improve.** The first version of the calculating part was so simple that they made jokes about it. But it stood behind a clean interface, and later a better one replaced it. If the requirements are unclear, keep the parts general, but always show one *real* use.
2. **Accept data as it is.** Work with the formats that teams already have. Do not fit the tool to one big customer only.
3. **Stay a user.** The authors went on running services. So they noticed at once what was annoying.
4. **Keep the same quality rules** as for a product: reviews, tests, a reliability check by another team. Trust grows slowly, and one bad day destroys it.

**Bringing it to people**

5. **One e-mail is not enough.** You need a plan, documentation, patience, and a manager who supports it.
6. **Begin with those who have nothing.** Teams with a half-good tool of their own do not want to move. Teams without any are thankful, and then they tell others. Measure how much time they save.
7. **Help the first users in person.** Some are afraid that the tool takes away their job. Show them that they will own the settings and the results, and no longer the boring work.
8. **Promise little.** Say clearly what works now and what is a dream. Deliver small improvements at a steady rhythm, for example twice a year.
9. **100% is not the goal.** The last few special cases often cost more than they give.

**Choosing the project and the people**

Most of these tools begin as a small side project of one person. That is fine for a small team. In a large one, ten people then write ten little scripts for the same job, and nobody can use the script of another. So at some point, decide openly: does it stay a hobby, does it become a planned project, or does it get a team of its own?

- *Good signs*: somebody in the team knows the problem from daily work, the users are technical people, it reduces toil, and it fits the goals of the company.
- *Bad signs*: it touches everything at once, it works only when it is completely finished, it helps only one team, or it wants to be able to do everything.
- Mix people who learn quickly with experienced ones. Bring in specialists, for example for mathematics, once the simple version works.
- SREs often lack experience with product work: talking to users, writing down requirements, choosing priorities. Ask a product manager to help.
- **The authors stay SREs.** They go on running services for a part of their time, so they do not lose contact with reality.
- Give the authors time without interruptions. Nobody can program between two alerts.
- Tell everybody *why* you do this: new colleagues learn one way and not five, and each team can use the work of the others.

### 3.10 What other professions can teach us

Web services are young. Pilots, doctors, lifeguards and engineers in power plants have worked on reliability for much longer. Four ideas appear nearly everywhere: be prepared, learn from failures, automate sensibly, and decide with reasons. But the *form* differs, because the price of a mistake differs. If a video does not start, you press the button again. If a plane does not land, there is no second try.

#### Being prepared

- **Safety comes first, really.** In some factories, each management meeting begins with safety, and each worker may stop the machine. The head of one large metal company wanted to hear about each injury within 24 hours, and gave the workers his own phone number.
- **Small things matter.** On a submarine, a forgotten bit of oil can end in a disaster. So the crew does the boring care each day.
- **Reserve on wheels.** Telephone companies have mobile stations on trucks (*swing capacity*). They drive them to a big festival or to a flood. A wave can also come from nowhere: if the private number of a star becomes public, thousands call at once.
- **Practise in a way that fits the danger.** Air traffic controllers use very exact simulators, because nobody may test with real passengers. The navy practises with real machines, several times per week, within strict limits. Lifeguards are tested by surprise, with an actor who pretends to drown.
- **Certificates that end.** A lifeguard must repeat the exam regularly, and must learn each new pool or beach again.
- **Think long before you build**, if a change is dangerous. For some military systems, the design took a year and the programming three weeks. The makers of medical machines ask the surgeons who use them and the technicians who repair them.
- **Several independent walls**, one behind the other. Nuclear plants are the best-known example.

#### Learning from failures

In many fields, the law demands a report after each accident. The best teams do more: they examine the **near misses**, too. In aviation and shipping, people can report such events in confidence, and all others can read about them.

Lifeguards write a report each time when one of them had to go into the water. Then they discuss it without blaming anybody, and train what was difficult. And after a terrible event, somebody helps the *helpers*. Remember this for your own team: after a hard night, ask how the person is, and not only how the server is.

#### Automation: yes, but

Not everybody trusts it. On a submarine, several people open one valve together, because a fast machine can also make a fast, terrible mistake. Trading companies learned this in a painful way: in 2012, a wrongly installed program lost about 440 million dollars in less than an hour.

Others need automation exactly *because* it is fast. In some nuclear plants, there is a rule: if the reaction must come within 30 minutes, a machine does it, since people need time to think.

The nicest example comes from eye surgery. In the past, a person typed the values into the laser. Sometimes the left and the right eye were exchanged. First, the machine learned to warn about unusual values. Later, it recognised the eye from a photo. A whole kind of mistakes was gone. **Good automation does not only do the work. It checks the human.**

It can also be the other way round: in air traffic control, a machine does the switch to the reserve system, but people check a new installation by hand.

#### Deciding with reasons

- Agree on the basis of a decision *before*, and not afterwards.
- Say which data you use, and which things you only assume.
- Try a change in a controlled experiment first, as good factories do. Introduce it only if the numbers are really better.
- Good data wins against feelings, and also against the opinion of the person with the highest salary.

Other fields decide in other ways, for good reasons. "Never change what works" is sensible in a power plant that stays the same for forty years. A thick book with instructions for each case fits a slow world, or people with little training. In a system that changes each day, the book is old tomorrow. There, people must understand the system.

One idea from trading is worth copying: a **separate** group watches the risk. It may stop everything at once, and only this group may start it again. The traders who would like to earn money do not decide.

#### And our own field?

Most web services do not endanger lives. So we may move faster than a hospital, and the error budget (Lesson 0034) says how much faster. But be honest: if your software controls an ambulance or a medical device, then the rules of the hospital count, and not those of a video site.

**Two pilots.** A hundred years ago, two people flew a small, fragile aeroplane, and sometimes they had to repair it during the flight. Today, two people fly a machine with hundreds of passengers. Everything has grown, except the crew. Why? The cockpit shows the important things and hides the rest. There are reserves for each important part. And the crew is trained for the bad day.

This is the goal for a team like yours. The duties stay the same for years: reliable, observable, enough capacity, quick help. But the activities change. In the past, somebody built a dashboard for twenty machines. Now somebody builds a system that finds twenty thousand machines and makes the dashboards itself. **A small team, good tools, deep understanding.**

---

## 4. Decision Tree

```text
What is my problem?
│
├── A new colleague starts on Monday
│   └── learning path + mentor + small project. No random tickets (3.2)
│
├── Nobody finds time for projects
│   ├── interruptions hit everybody ──► one person takes them, full-time (3.3)
│   ├── the same ticket again and again ──► find the reason, repair it
│   └── more than half of the time is operations ──► give work back (Lesson 0034)
│       └── it stays bad for months ──► one experienced helper (3.4)
│
├── Something new goes public
│   ├── small, no new program, little traffic ──► fast lane
│   └── everything else ──► checklist, load test, stages, flag, plan B (3.6, 3.7)
│
├── Developers ask: "Will you run our service?"
│   ├── unimportant, or needs little care ──► documentation, some advice
│   ├── still a drawing ──► join now (way 2)
│   ├── already running and important ──► readiness review (way 1)
│   └── the tenth similar service ──► build a platform (way 3)
│
└── Many teams build the same tool
    └── bring the authors together. Recommend, do not force (3.5)
```

**In words**: find your problem on the left, and follow the branch. The number in brackets tells you where to read.

---

## 5. Tradeoffs

| Choice | What you win | What it costs |
| :--- | :--- | :--- |
| A structured training | People stay, and they are good earlier | Time of the best colleagues |
| One person takes all interruptions | The others can think | This person has no project week |
| Rules for people who ask | Better questions, less work | Some people are annoyed at first |
| A specialised team | Real mastery | Walls between teams |
| A launch checklist | Old mistakes do not come back | Each launch is a bit slower |
| Feature flags | Quick stop, tests with few users | More combinations, and old flags must be removed (Lesson 0033) |
| Review of a finished service | Works with each existing service | Late and expensive |
| Help from the beginning | A better design | SREs work on things that may never be used |
| A platform | One improvement helps all | A large project of its own, and less freedom |
| SRE as a model | The team stays small, and the service reliable | Hard to hire. It needs real support from the managers |

---

## 6. Hands-on

You need a terminal with Python 3, paper, and for 6.1 best one or two other people. No cluster and no Docker.

1. Create a folder:
   ```bash
   mkdir -p ~/team-lab
   ```
2. Go there:
   ```bash
   cd ~/team-lab
   ```

### 6.1 The outage game

One person is the game master, the other one is on call. The game master reads the cards **one by one**, and only when the other person asks for this information. If you are alone, cover the right column, and write down your question before you look.

**The start**: "It is Tuesday, 14:10. Your phone rings: *shop-api: 8% of all requests fail*."

| If the player asks … | … the game master says |
| :--- | :--- |
| Since when? | "It began at 14:02." |
| Was something changed? | "The product team released version 2.8 at 11:00. At 14:00, somebody changed a setting of the payment service." |
| Which requests fail? | "Only payments. The rest is healthy." |
| All servers, or some? | "All in the same way." |
| What do the logs say? | "`payment: connection refused` with a port that you have never seen." |
| I undo the setting. | "Good. After two minutes, the errors go down to 0." |
| I restart everything. | "The errors stay. And for three minutes, *all* pages were slow." |
| I call the payment team. | "They answer after five minutes: 'Oh. We changed the port.'" |

Play it for 20 minutes. If the player is stuck, the game master may add pressure in a friendly way: "Another team calls. They ask how long it will take."

**Talk about it afterwards**: Which question brought the most? Did you *assume* something? When did you help the customers, and when did you search for the reason? (Lesson 0035 explains the order.)

Then change the roles. The new game master invents an incident, or takes an old one from your own company.

### 6.2 A pile of tickets

1. Create a list of one week. Each line contains the day, the subject and the minutes:
   ```bash
   nano tickets.csv
   ```
   ```text
   Mon,disk full on report server,20
   Mon,new user needs access,10
   Tue,disk full on report server,25
   Tue,question about invoice export,15
   Wed,new user needs access,10
   Wed,disk full on report server,20
   Wed,certificate will expire,40
   Thu,disk full on report server,30
   Thu,new user needs access,10
   Fri,question about invoice export,20
   Fri,disk full on report server,20
   Fri,new user needs access,10
   ```
2. Show only the subjects, sorted:
   ```bash
   cut -d, -f2 tickets.csv | sort
   ```
   `cut` takes a part of each line. `-d,` means that a comma separates the parts, and `-f2` takes the second one. `sort` puts equal lines together.
   **What you should see**: a list of 12 lines, with groups of equal lines. One group is the longest.
3. Count this group:
   ```bash
   grep -c "disk full" tickets.csv
   ```
   **What you should see**: `5`. (`-c` means *count*.)
4. Add up the minutes of this group on paper: 20 + 25 + 20 + 30 + 20 = 115.

**How to read it**: 5 of 12 tickets have one reason. Nearly two hours in a week, or about 100 hours in a year. And nobody has noticed it, because each day another person had duty. One hour for a clean-up job of old reports removes them all. The four tickets about access are the next candidate: a self-service form could replace them.

Now do the same with the real tickets of your team, or with your own interruptions of one day.

### 6.3 A feature flag with percentages

1. Create the file:
   ```bash
   nano flags.py
   ```
   ```python
   import hashlib, sys

   def place(flag, user):
       """Give each user a fixed place between 0 and 99, different for each flag."""
       text = f"{flag}:{user}".encode()
       return int(hashlib.sha256(text).hexdigest(), 16) % 100

   def is_on(flag, percent, user):
       return place(flag, user) < percent

   flag, percent = sys.argv[1], int(sys.argv[2])
   users = [f"user{n}" for n in range(1, 1001)]
   lucky = [u for u in users if is_on(flag, percent, u)]
   print(f"{flag} at {percent}%: {len(lucky)} of {len(users)} users")
   print("first ones:", ", ".join(lucky[:5]))
   ```
2. Switch the function `new-cart` on for 1% of the users:
   ```bash
   python3 flags.py new-cart 1
   ```
   **What you should see**: `new-cart at 1%: 13 of 1000 users`. It is not exactly 10, because the places are spread by a kind of dice.
3. Raise it to 10%:
   ```bash
   python3 flags.py new-cart 10
   ```
   **What you should see**: 107 users, beginning with `user2, user3, user15`.
4. Raise it to 50%:
   ```bash
   python3 flags.py new-cart 50
   ```
   **What you should see**: 526 users. `user2` and `user3` are still there. **Nobody who had the new function loses it when you raise the number.**
5. Now another flag:
   ```bash
   python3 flags.py new-search 10
   ```
   **What you should see**: about 10% again, but other users. So the two tests do not disturb each other much.
6. An accident! Switch it off:
   ```bash
   python3 flags.py new-cart 0
   ```
   **What you should see**: 0 users. No release was needed.

### 6.4 A plan for a launch

Take a small project of your own, or this one: "On 1 March, the shop starts gift cards. There will be an e-mail to 200,000 customers at 09:00."

1. Create a file:
   ```bash
   nano launch.md
   ```
2. Write an answer to each question of the short list in Section 7.2. One sentence is enough. "I do not know" is a good answer, too. It shows you what to do next.
3. Add the stages, with a date and a person for each.
4. Add the plan B.

Compare your plan with the answer key ("Section 6.4, one possible way").

### 6.5 Clean up, at the very end

⚠️ Do the exercises in Sections 10 and 12 first. If you would like to keep your launch plan, copy it to another place. Then go to your home folder:

```bash
cd ~
```

The next command deletes the folder with everything in it. Check the name first:

```bash
rm -r ~/team-lab
```

---

## 7. Configuration/Templates Line by Line

### 7.1 `flags.py`

| Line | Meaning |
| :--- | :--- |
| `text = f"{flag}:{user}"` | Put the name of the flag and the user together. So each flag shuffles the users in its own way |
| `hashlib.sha256(text)` | Calculate a fingerprint. The same text always gives the same one |
| `int(..., 16) % 100` | Make a number out of it, and take the rest after dividing by 100. It is always between 0 and 99 |
| `place(flag, user) < percent` | At 10%, the places 0 to 9 are in. At 50%, the places 0 to 49. So the first ones stay in |

Real systems store the percentage in a central place, so that you can change it for all servers at once.

### 7.2 A launch checklist

```text
LAUNCH: gift cards                 DATE: 1 March 09:00       OWNER: ...

1  DESIGN      Drawing of the parts. The way of one request.
2  TRAFFIC     Expected peak, and three times of it. Who measured it, and how?
               How does it look six months later?
3  CAPACITY    Enough with one part broken and one in maintenance?
4  FAILURES    For each dependency: what does the user see if it is gone? If it is slow?
               Can we restart each part without anybody noticing?
5  DATA        Backup, and a tested restore?
6  CLIENTS     Who asks automatically? How do they behave after errors?
7  MONITORING  Which three numbers show that it works? Who gets the alert?
               Who notices if the monitoring itself is dead?
8  SECURITY    Reviewed? Who may see it before the launch? What about misuse?
               Must a lawyer look at it?
9  BY HAND     Which steps are manual? Written down? Who is the second person?
10 GROWTH      What breaks first with ten times more users?
11 PARTNERS    Do they know the date and the numbers? Could we overload them?
12 ROLLOUT     Stages, times, flag, how to go back.
13 CALENDAR    Is it a Friday? A holiday? Another large change on the same day?
14 PLAN B      What do we say and do if it does not work in time?
```

| Point | Why it is there |
| :--- | :--- |
| 2 | The first wave is often much higher than the usual day |
| 4 | *Slow* is a question of its own (Lesson 0032) |
| 7 | A dead monitoring looks exactly like a quiet day. Do not let your program send alerts by e-mail for each error either: in a bad hour, it will bury the mail server |
| 9 | The person who knows it may be ill on this day |
| 13 | On Friday evening, nobody is there to help |

### 7.3 Notes of a production meeting

```text
PRODUCTION MEETING shop-api        12 March        Chair: Mia
Present: Mia, Tom, Lena, and Sam (developer)

OLD TASKS     Tom: clean-up job for reports                       done
              Lena: alert for old certificates                    moved to next week
CHANGES       Tuesday 10:00 database update, about 5 minutes of slow answers
NUMBERS       Orders that work: 99.94% in 30 days  (goal 99.9%)   good
              Slowest 1%: 420 ms                   (goal 400 ms)  bad
              CPU 48%, last month 39%
OUTAGES       8 March, 12 minutes, payments. Postmortem is written
PAGES         "queue too long" rang 6 times, nobody had to act
              → raise the limit from 100 to 400 (Mia)
QUIET EVENTS  Import failed on Sunday, and no alert came
              → alert "last success older than 25 hours" (Tom)
NEW TASKS     Sam: find out why the CPU use is growing
```

| Part | What to notice |
| :--- | :--- |
| Old tasks | They come first. Otherwise nobody does them |
| Numbers | Each has its goal beside it, and the value of last month |
| Pages | Six rings without any action: the *alert* is wrong |
| Quiet events | The opposite: something was broken, and nothing rang |
| New tasks | Each has exactly one name |

---

## 8. What Can You Change?

| Where | You can choose | A good beginning |
| :--- | :--- | :--- |
| Training | Length, steps, who is the mentor | One page per part of the system, and one game per week |
| Shadowing | How many shifts | Working hours first, with at least two different colleagues |
| Interrupt duty | A day or a week | A week, if the team has five or more people |
| Tickets | Rules for a complete request | A form with three required fields |
| Production meeting | Rhythm and length | Weekly, 45 minutes |
| Fast lane | Which launches may use it | No new program, under 10% more traffic |
| Rollout | Stages and waiting time | 1%, 10%, 50%, 100%, with at least some hours between them |
| On-call sharing | Who is called for what | Platform team for the platform, developers for their program |

---

## 9. Troubleshooting: Three Stories

### Story 1: The new colleague leaves after three months

1. **Symptom**: the second new engineer in a year has quit.
2. **Gather**: from the first day on, they got all new tickets. After three months, they could close tickets quickly, but could not say how an order gets through the system.
3. **Cause**: trial by fire. No path, no project, and no feeling of progress.
4. **Fix**: a learning path of six pages, a mentor, and one small project. The tickets are shared by a weekly duty.
5. **Prevention**: ask each new person after four weeks: "Do you know what you are doing here, how far you have come, and what comes next?"

### Story 2: The project that is always nearly finished

1. **Symptom**: the new backup system has been "90% ready" for five months.
2. **Gather**: in the calendar of its author, there are whole free days. In the chat, there are about 15 small requests per day, all to this friendly, helpful person.
3. **Cause**: no protected time. Each request is small, and the sum is a full day.
4. **Fix**: a common address for requests, and one person on duty. The author is on project time for two weeks, and the team answers for them.
5. **Result**: it was finished in nine days.

### Story 3: The launch that was too successful

1. **Symptom**: at 20:15, a famous person shows the new app on television. At 20:16, it is dead.
2. **Gather**: load tests existed, with twice the expected traffic. The real traffic was 12 times higher. And each app that got an error tried again at once.
3. **Quick fix**: the settings file for the apps still worked, because it lies on another server. The team changed "retry after" from 1 second to 60 to 120 seconds, chosen at random. After ten minutes, the service was back.
4. **Cause**: nobody had asked the marketing team about television. The clients had no pause after errors.
5. **Prevention**: the question "Which events do you plan in the first week?" is on the checklist now. New accounts have a daily limit during the first days.

### If you see X, look at Y

| What you see | Where to look |
| :--- | :--- |
| Everybody is busy, nothing gets finished | Interruptions that are spread over all |
| The same alert each night, and nobody is angry any more | The meeting does not discuss pages |
| Developers release without telling anybody | The launch process is too heavy |
| Only one person can repair part X | No shadowing, no documentation |
| "That is not our service" during an outage | Unclear border between two teams |
| Many similar tools in one company | Each team is praised only for its own |
| The review of a new service finds a hundred problems | You came too late. Join at the design next time |

---

## 10. Key Callouts

### ⚠️ Exam Alert

- Shadowing: the *new* person watches. Reverse shadowing: the *experienced* person watches.
- Deploy is not launch. The code can be in production for weeks before users see it.
- A canary shows the new version to a few real users. A dark launch shows its answers to nobody.
- An SRE team limits operations work to 50% of its time. What is above goes back to the developers.

### 🧠 Retrieval Practice

1. Why is a 20-minute interruption much more expensive than 20 minutes?
2. Which three questions does each new colleague have?
3. Why should one helper, and not two, go into a drowning team?

### ⚡ Common Mistake

"We share the tickets fairly: each gets the next one." It sounds fair. But now each person can be interrupted at any time, and nobody can think. Fair is: **each has the same number of duty weeks.**

### 📋 Key Concept

**Attention is a resource, like CPU.** You can plan it, you can waste it, and you can overload it. A good team protects it as carefully as its servers.

### 💡 Pro Tip

Write a "stop doing" list once a quarter. Which report does nobody read? Which alert does nobody need? Which tool has two users? Removing one of them gives you time each week, for ever.

### 🔬 Hands-On Exercise

Measure your own interruptions for one day.

1. Take a sheet of paper. For each interruption, write down the time, who or what it was, and when you were *really* back in your work.
2. In the evening, add up both: the time of the interruptions, and the time to come back.
3. Sort them: could it wait until tomorrow? Could somebody else do it? Could it disappear completely?

**What you will probably see**: there are fewer urgent ones than you thought, and the way back is longer than you thought.

---

## 11. Cheat Sheet

| Topic | One sentence |
| :--- | :--- |
| Team | Mix software people and system people. Half running, half building |
| Training | A path, a mentor, a small project. No trial by fire |
| Way to on call | Read, play, break, shadow, reverse shadow |
| Interruptions | Today project *or* interrupts, never both |
| Tickets | One person on duty. Look for the common reason |
| Drowning team | One helper: understand, show, let them change it. First an SLO |
| Meeting | Weekly, about the service, with the developers |
| Projects over borders | Clear parts, written decisions, meet in person |
| Launch process | Light, with a fast lane. Each question has a real accident behind it |
| Rollout | Few first, then more. Flag off = back in a second |
| Dark launch | Real traffic, invisible answers |
| Clients | Random times, growing pauses, a settings file that you control |
| Taking over a service | Early is cheaper than late. A platform is better than a hundred reviews |
| Internal software | Begin small, stay a user, promise little |
| Other professions | Practise, report near misses, let machines check humans |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Why does an SRE team mix software developers and system experts?
2. What is wrong with "trial by fire"? Name two points.
3. Why should the newcomer not write the postmortem alone?
4. What is the difference between a page and a ticket?
5. Name four points on the agenda of a production meeting.
6. A project has people in three cities. Name three rules that help.
7. Why does each question of a launch checklist need a real accident behind it?
8. What is a dark launch, and for which actions is it dangerous?
9. What is the weak point of a readiness review for a finished service?
10. In the platform model, who is on call for what?

### B. Command Practice (predict before running)

1. In `flags.py`, you call `new-cart 100`. How many users have the function?
2. You raise `new-cart` from 10 to 20. Can a user lose the function?
3. What does `grep -c "access" tickets.csv` show?

### C. Output Reading

A team looks at its month:

```text
PERSON   PROJECT DAYS   DUTY DAYS   DAYS WITH BOTH
Mia            2             1             17
Tom            1             2             17
Lena           3             0             17
Sam            0             3             17
```

1. What is the problem?
2. The team has 20 working days and about one full day of interruptions per day for one person. Suggest a better plan.

### D. Troubleshooting Scenario

A product team starts a new app version for all phones on Friday at 17:00. The new version asks the server every 30 seconds for news. The old one asked every 10 minutes. At 18:30, the servers are full. The developers have gone home. The app has no settings file.

- **Hint 1**: How many times more requests are that?
- **Hint 2**: What can you change on the *server* side, if you cannot reach the phones?

### E. Practical Challenge

Write one page of a learning path for a new colleague, about a system that you know. It can be a small one, such as the shop from Lesson 0003.

1. Write what stands before and behind it, and who knows it.
2. Write three things that one must know before going on.
3. Write two questions that nobody can answer by copying a command.
4. Give it to somebody, and look at where they stop.

### F. Competency Checklist

- [ ] I can explain the way of a new colleague to the first own shift.
- [ ] I have played an outage, as player or as game master.
- [ ] I can explain the price of an interruption with numbers.
- [ ] I can sort a pile of tickets and find the common reason.
- [ ] I can say how one person helps a drowning team, and what they do not do.
- [ ] I can lead a production meeting with an agenda.
- [ ] I have written a launch plan with stages and a plan B.
- [ ] I can explain canary, feature flag and dark launch, and the difference.
- [ ] I can name three ways to work with a service, and when each one fits.

### Multiple-Choice Assessment

#### Question 1
A team of six gets 30 small tickets per week. What is the best organisation?
- A) Each ticket goes to a random person.
- B) One person per week takes all tickets and no project work.
- C) All six look into the queue every hour.
- D) The newest colleague always takes them.

#### Question 2
You help a drowning team for two months. You find a bug that causes many tickets, and you could repair it in an hour. What do you do?
- A) Repair it quickly in the evening
- B) Explain the problem, give the task to somebody in the team, and review the result
- C) Write to the manager who made the mistake
- D) Say nothing, because it is not your team

#### Question 3
Which launch may use the fast lane?
- A) A new payment provider
- B) A new colour of a button, without a new program, and with the same traffic
- C) The first phone app of the company
- D) An offer that is announced on television

#### Question 4
A new recommendation service should be tested with real traffic, but no user may see wrong results. What fits?
- A) A launch for all at night
- B) A dark launch
- C) A longer checklist
- D) A canary with 50%

#### Question 5
A company has 80 small services, and 6 SREs. What helps most in the long run?
- A) A readiness review for each service, one after the other
- B) SREs on call for all 80
- C) A common platform, and the developers on call for their own programs
- D) No monitoring for small services

---

## Answer Key

### Section 6.4, one possible way
- **Traffic**: 200,000 e-mails. Suppose that 10% click within an hour, and each visit causes 8 requests. That is 160,000 requests per hour, or about 45 per second on average, and the first minutes may be five times higher. So test with about 250 per second, and then beyond.
- **A better idea**: send the e-mails in ten waves of 20,000. Then the peak is much smaller, and you can stop after the first wave.
- **Stages**: 20 February, only colleagues. 24 February, flag at 1%. 26 February, 10%. 28 February, 100%, without any advertising. 1 March, the e-mail. So the code is no longer new when the crowd comes.
- **Monitoring**: gift cards sold per minute, failed payments, time of the slowest 1%.
- **Plan B**: the flag goes off. The page says "Gift cards are coming in a few days". The e-mail has not been sent, or only to the first wave.

### Section A
1. The first group brings good engineering, the second one knows what happens below. Together they see more, and both can replace manual work with programs.
2. For example: good people leave. Nobody learns why something works. The person does not know how far they have come.
3. They would learn that postmortems are a boring punishment for the youngest. Together, both learn.
4. A page needs an answer within minutes. A ticket can wait for hours or days.
5. For example: planned changes, numbers, outages, pages, quiet events, old tasks.
6. For example: give each city a part of its own. Decide in writing. Write the designs down. Meet in person sometimes.
7. Otherwise everybody adds questions "to be safe", the list becomes too long, and people go around it.
8. Real requests also go to the new system, but its answers are thrown away. It is dangerous for actions that change something, for example payments, because they would happen twice.
9. It comes late. The design is fixed, and changes are expensive.
10. The SREs are on call for the platform, and the developers for their own program.

### Section B
1. All 1000. Each place from 0 to 99 is smaller than 100.
2. No. Whoever has a place below 10 also has one below 20.
3. `4`, the four tickets about access.

### Section C
1. Nearly each day is a mixture of project and interruptions, for all four. Nobody can think in peace.
2. One person is on duty for a week, and the other three have project weeks. After four weeks, each had 5 duty days and 15 real project days. Before, each had at most 3 pure project days.

### Section D
From 600 seconds to 30 seconds: 20 times more requests.

*Now*: refuse this one kind of request early and cheaply, at the load balancer, for example 95 of 100. News can be late, and orders must work. If the app understands an answer like "come again in ten minutes" (the header `Retry-After`), send it. Add servers if you have some.
*Then*: stop the rollout in the app store, if it runs in stages, and prepare a repaired version.
*For the future*: no launch on Friday evening. Stages for the app, beginning with 1%. A settings file, so that the server decides how often the app asks.

### Multiple-Choice Answers

**Question 1: B**
- **Why B is right**: five people can work without interruption, and the sixth knows the task for this week.
- **Why A is wrong**: then all six can be interrupted at any time.
- **Why C is wrong**: this is six times the interruption for the same tickets.
- **Why D is wrong**: this is trial by fire, and the others never see the causes.

**Question 2: B**
- **Why B is right**: the team learns that it can change things itself. This stays when you leave.
- **Why A is wrong**: it helps once, and it teaches "changes are for others".
- **Why C is wrong**: blaming somebody closes all doors.
- **Why D is wrong**: showing such things is exactly your task.

**Question 3: B**
- **Why B is right**: no new program, no more traffic, easy to undo.
- **Why A is wrong**: a new dependency, and it is about money.
- **Why C is wrong**: a new kind of product, which you cannot repair quickly.
- **Why D is wrong**: the peak can be many times higher than on a normal day.

**Question 4: B**
- **Why B is right**: the traffic is real, and the answers stay invisible.
- **Why A is wrong**: users at night see wrong results, too.
- **Why C is wrong**: questions do not replace a test.
- **Why D is wrong**: half of the users would see the results.

**Question 5: C**
- **Why C is right**: the knowledge is in shared code, and each new service profits from it at once.
- **Why A is wrong**: with some months per review, it would take many years.
- **Why B is wrong**: six people cannot know 80 services.
- **Why D is wrong**: a small service can also stop an important one.

---

## Where to go next

- Lesson 0036 shows the technical side of very large systems, if you have not read it yet.
- Lesson 0038 is about architecture and how teams and systems change together.
- Lesson 0035, sections 3.8 to 3.13, has more numbers and rules for being on call.

## Further reading

- *Site Reliability Engineering* (edited by Betsy Beyer, Chris Jones, Jennifer Petoff and Niall Richard Murphy, O'Reilly). Google offers it free to read online.
  - Chapter 18: software engineering in SRE. Chapter 27: launches. Appendix E is a real launch checklist.
  - Chapters 28 to 32: training, interrupts, operational overload, communication, and the engagement model. Appendix F shows notes of a production meeting.
  - Chapters 33 and 34: other industries, and a look back.
