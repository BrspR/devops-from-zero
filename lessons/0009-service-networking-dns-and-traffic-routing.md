# Lesson 0009: Linux Networking Fundamentals, Services & CoreDNS

---

## Before you start

In Lesson 0004 you typed `curl http://shop-api`, and it worked. Why? No computer in the world has the name `shop-api`. This lesson follows that request, step by step.

**After this lesson you will be able to:**

* Explain how Pods find and reach each other.
* Write the right name for a Service, also from another namespace.
* Choose between the types of Services.
* Read three network errors, and know where to look for each one.
* Find out in a few minutes why a Service does not answer.
* Explain how DNS, load balancers and moving addresses work outside Kubernetes, and how each of them can fail.

**Lessons to read first:** Lesson 0002, Section 3.7 (IP, port, DNS), Lesson 0004 (Pods, labels, Services) and Lesson 0007 (readiness).

**How to split it:**

* **First sitting:** Sections 1 and 2, 3.1 and 3.2, then the lab 6.1 and 6.2.
* **Second sitting:** 3.3 and 3.4, then 6.3 and 6.4.
* **Third sitting:** 3.5 and 3.6, then 6.5, and Scenario 1 in Section 9.
* **Fourth sitting:** 3.7, then 6.6 and 6.7, Section 7.1, and Sections 10 and 12. Clean up (6.8) at the very end.
* **Fifth sitting:** 3.8 to 3.12, the ideas behind every network, also outside Kubernetes. Then the "Extra questions" in Section 12.
* **Sixth sitting:** 3.13 and 3.14. They are short, and you can also read them when you need them.
* **Skip on the first read:** all 🔎 blocks, and 6.9 to 6.11, which are "read along".

**For practice** you need the `kind` cluster and the image `shop-api:1.0`. Section 6.1 checks both.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **Pod network** | The network on which every Pod has its own address |
| **CNI** | Container Network Interface: the plug-in that builds this network. Lesson 0010 explains it |
| **Service** | A fixed name and address in front of changing Pods |
| **ClusterIP / VIP** | The address of a Service. VIP means "virtual IP" |
| **EndpointSlice** | The list of Pod addresses behind a Service |
| **kube-proxy** | The program on each node that makes Service addresses work |
| **CoreDNS** | The phone book of the cluster |
| **NAT** | Network Address Translation: changing an address on a packet on its way |
| **Packet** | A small piece of data that travels through the network |
| **FQDN** | Fully Qualified Domain Name: the complete name, with nothing left out |
| **Load balancing** | Sharing requests among several copies |
| **Pool** | The list of workers behind a load balancer |
| **Reverse proxy** | A program that takes requests and passes them on to workers |
| **Sticky session** | The same caller always comes back to the same worker |
| **Service discovery** | How programs find each other when addresses change |
| **Routing table** | A list on each machine: which way to which network |
| **CIDR** | A way to write a range of addresses, such as `10.0.2.0/24` |

---

## 1. What Is It?

### The picture to keep in your head

Think of a large office.

* Each **Pod** is a person at a desk with a telephone. The desk number is the **Pod IP**. When a person leaves, the next one gets another desk.
* A **Service** is the number of a department, such as 104 for Sales. This number never changes.
* The **EndpointSlice** is the list at the reception: "Who is at work in Sales today, and at which desk?"
* **CoreDNS** is the phone book: "Sales? That is 104."

You look up "Sales" and call 104. Somebody who is at work answers. You never need to know who.

```
 mart-banking                                               the Pods of mart-sales
┌────────────┐  1. "Where is mart-sales?"   ┌───────────┐
│            │ ───────────────────────────> │  CoreDNS  │
│   a Pod    │ <─────────────────────────── └───────────┘
│            │  2. "At 10.96.4.10"
│            │                                              ┌──> Pod 10.0.2.42
│            │  3. call 10.96.4.10  ──>  the node picks one ┼──> Pod 10.0.4.19
└────────────┘                           from the list      └──> Pod 10.0.3.18
```

**In words:** first the caller asks the phone book for the address. Then it calls this address. On the way, the node replaces the address of the Service with the address of one real Pod. The caller notices nothing.

### The definition

**Kubernetes networking** has three layers, and this lesson goes through them in this order:

1. The **Pod network**: every Pod has its own address, and can reach every other Pod.
2. **Services**: a fixed address in front of Pods that come and go.
3. **CoreDNS**: a name for this address.

### Where do you meet it at Paloma?

Everywhere. `mart-banking` asks `mart-sales` for an order. Many services call the database at `store-pg-rw`. And every request from a customer comes in through one Service, `apisix-gateway`.

---

## 2. Why Do We Use It?

### Without a Service, and with one

```
WITHOUT:
mart-banking calls the Pod 10.0.2.42.
The Pod is replaced. The new one has the address 10.0.4.19.
mart-banking still calls 10.0.2.42 ──> nobody is there.

WITH A SERVICE AND DNS:
mart-banking calls http://mart-sales:8080.
The name leads to 10.96.4.10. This never changes.
The node sends the call to a Pod that is ready now, for example 10.0.4.19.
```

**In words:** in the first story, somebody must change a setting each time a Pod is replaced. In the second, nobody does anything.

### How is it different from Docker on one computer?

With Docker you opened a door for each container with `-p 8090:8080` (Lesson 0003). On ten computers with a hundred containers this becomes a big list of doors. In addition, two containers on two computers may have the same private address.

Kubernetes makes one rule instead: **every Pod has its own address, unique in the cluster, and every Pod can reach every other Pod directly.** No doors, no lists. This is called a **flat network**.

### What you gain

1. **Names instead of addresses.** You write `http://mart-sales`, on your laptop and in production.
2. **Only healthy Pods are called.** A Pod that is not ready gets no requests (Lesson 0007).
3. **Requests are shared** among the copies.
4. **It keeps itself up to date.** You write a selector once, and never a list of addresses.

### When should you not use a certain option?

* Do not send customers to a `NodePort`. It has a strange high number, and no HTTPS of its own. Use a front door (Lesson 0010).
* Do not use a normal Service if the caller must choose one certain Pod, as with the copies of a database. Use a headless Service (Section 3.5).

---

## 3. How Does It Work?

### 3.1 Every Pod has an address

When a Pod starts, a plug-in gives it an address and connects it to the others. This plug-in is the **CNI** plug-in. In your `kind` cluster it is `kindnet`, and at Paloma it is Cilium.

Each node owns a range of addresses. For example, all Pods on `knode-02` begin with `10.0.1.`, and all on `knode-03` with `10.0.2.`. So it is always clear where to send a packet.

What must you remember?

* Containers in the *same* Pod share one address. They talk through `localhost`.
* *Different* Pods talk through their Pod addresses, on the same node or on another one.
* The address of a Pod is temporary. Never write it into a settings file.

The network of the Pods follows one simple rule: **every Pod can reach every other Pod by its address, on all nodes, without address translation.** The address that a Pod sees on itself is the address that others see. People call this a *flat* network.

The nodes can reach the Pods in the same direct way. The kubelet needs this, for example, when it calls a Pod for a health check. The rule only says that the way *exists*. Who is *allowed* to use it is a second question, and Lesson 0010 answers it.

### 3.2 A Service and its list

A Service has three parts that matter:

```yaml
spec:
  selector:
    app: web          # who belongs to me?
  ports:
    - port: 80        # the door of the Service. Callers use it
      targetPort: 8080   # the door of the Pod. The program listens there
```

Kubernetes looks for all Pods with the label `app: web`, and writes their addresses into an **EndpointSlice**. This list is always up to date. New Pod: it is added. Pod gone: it is removed. Pod not ready: it stays on the list, but with the note `ready: false`, and gets no requests. If the selector names two labels, a Pod needs *both*. Other labels on the Pod do no harm.

If you remember one thing for the day when something is broken: **a Service is only as good as its list.** Look at the list first.

👉 **Now try 6.1 and 6.2.** You make a Service, and watch its list change.

### 3.3 The address that belongs to nobody

The address of a Service is strange. No computer has it. No cable leads to it. If you `ping` it, often nobody answers.

How can it work? On every node there is a program named **kube-proxy**. It reads all Services and lists, and writes rules into the Linux kernel. (The kernel is the core of the operating system.) A rule says:

> "If a packet wants to go to `10.96.4.10`, door 80: cross this out, and write the address of one of these Pods."

It is like mail that is forwarded: the post office puts a new address on the envelope, and the letter arrives. For the answer, the node changes the address back. So the caller believes that it has talked to `10.96.4.10` the whole time.

This change of an address is called **NAT**. If the *destination* is changed, as here, it is **DNAT**.

`kube-proxy` does not carry the packets itself. It only writes the rules. So there is no central machine that all traffic must pass. The node of the *caller* chooses the Pod, and each new node brings its own power for this work. In some clusters the CNI plug-in, such as Cilium, does this job instead.

### 3.4 Names: the phone book of the cluster

Every Service gets a name in CoreDNS. The full name is:

```
web . net-lab . svc.cluster.local
 |       |            |
 |       |            `-- the same for all Services of this cluster
 |       `--------------- the namespace
 `----------------------- the name of the Service
```

You rarely type all this. It is like in a family: at home, the first name is enough.

| Where is the caller? | What to write |
| :--- | :--- |
| In the same namespace | `http://web` |
| In another namespace | `http://web.net-lab` |
| Always right | `http://web.net-lab.svc.cluster.local` |

**The answer stays right.** Some programs ask DNS once, and remember the answer for ever. For a normal Service this does no harm, because its number does not change as long as the Service exists.

**The ending can differ.** `cluster.local` is only the usual choice. The person who builds a cluster can choose another ending. So the short forms are also the ones that you can carry from cluster to cluster.

**The most common name mistake:** an app moves to a new namespace, and still uses the short name. It now looks in the wrong room, and says `no such host` or `could not resolve host`.

👉 **Now try 6.3 and 6.4.** You call a Service by all its names.

### 3.5 Types of Services

| Type | In plain words | Who can reach it? |
| :--- | :--- | :--- |
| **ClusterIP** (default) | An internal number | Only Pods and nodes of the cluster |
| **NodePort** | The same, plus a door on *every* node, from 30000 to 32767 | Everyone who can reach a node |
| **LoadBalancer** | The same, plus an address of its own for the outside | Customers |
| **ExternalName** | Only a second name for an address outside (in DNS, a `CNAME` entry, see 3.8), such as a rented database | Pods of the cluster |

The first three are built on each other, like floors of a house. A `LoadBalancer` normally also has a node port and a cluster address.

A `LoadBalancer` needs somebody who hands out outside addresses. In a cloud, the cloud does it. This can take some minutes, and at some clouds you get a name instead of a number. In your own building you need a helper, such as MetalLB or Cilium. In `kind` there is none by default, so the column `EXTERNAL-IP` stays at `<pending>`. This is not your mistake.

**A headless Service** is a special case: `clusterIP: None`. It has no number of its own. The phone book returns the addresses of *all* Pods, and the caller chooses. A database needs this, because "the main copy" and "a second copy" are not the same.

### 3.6 Three errors, three places to look

This table is worth more than any theory. When a call fails, read the *exact* words.

| The error | In the office | What it means | Look here |
| :--- | :--- | :--- | :--- |
| `could not resolve host`, `no such host` | The name is not in the book | Wrong name or namespace, or DNS is ill | `kubectl get svc -A` |
| `connection refused` | You reach the place, and nobody opens | Wrong port, or the list is empty | The list, and `targetPort` |
| `timed out` | It rings, and nothing happens | The packet is lost, or a firewall drops it | NetworkPolicy, network plug-in (Lesson 0010) |

**In words:** "Refused" is a quick and clear no. "Timed out" is silence. This difference saves hours.

👉 **Now try 6.5.** You break a Service in three ways, and see different errors.

### 3.7 Do you still see who is calling?

A customer calls from outside. Which address does your app see? This depends on one field, `externalTrafficPolicy`.

* **`Cluster`** (default): any node may take the call, and pass it to a Pod on another node. So that the answer finds its way back, the node writes *its own* address on the envelope. The app sees the address of a node, and not the one of the customer. (Changing the *source* of a packet is called **SNAT**.)
* **`Local`**: a node gives the call only to Pods on *itself*. Nothing must be rewritten, and the app sees the real customer.

`Local` has a price. **A node without a ready Pod drops the call.** So make sure that calls arrive only at nodes where a Pod runs.

```
Cluster:  customer ──> node 1 (no Pod) ──[writes its own address]──> node 2 ──> Pod
          The Pod sees "node 1". It works from every node.

Local:    customer ──> node 2 ──> Pod on node 2
          The Pod sees the customer. On a node without a Pod: silence.
```

**In words:** `Cluster` is comfortable and forgets the caller. `Local` remembers the caller and is strict.

👉 **Now try 6.6 and 6.7.** You open a door on the node, and make a headless Service.

### 3.8 Names and load outside the cluster: DNS

Inside the cluster, Kubernetes connects the programs for you. Outside, people did this work long before Kubernetes, and they still do. This and the next five sections explain the general ideas. You will find each of them again inside Kubernetes.

The simplest way to find a service is **DNS**, the phone book of the internet. The owner of the service tells you the name. You write it into your configuration. That is all. For a small team with a few services that rarely move, this is often the best choice.

Three rules make it work well:

* **Use a name for the job, not for the machine.** `payments.example.com` is good. `server17.example.com` is bad. If the service moves, somebody changes one line in the phone book, and not the settings of ten programs. Such a second name is called an **alias**.
* **One name or many?** If the owner gives you *one* name, then the owner must spread the load and replace broken machines. If you get *several* names, this is your work.
* **A service should not tell others the name of its own machine.** In links that it creates, it must use the public name. Otherwise a customer gets a link that only works inside the building.

**Who answers when you ask for `www.example.com`?** Nobody knows all names of the world. So your question goes through a chain, and it reads the name from right to left:

1. Your computer asks its **resolver**, a helper that usually belongs to your internet provider, your company or your cloud.
2. The resolver asks a **root server**: "Who knows about `.com`?"
3. It asks the server for `.com`: "Who knows about `example.com`?"
4. It asks *that* server: "What is the address of `www`?" This last one has the original list. It is called the **authoritative** server.

This sounds slow, but everybody on the way remembers the answer for a while. How long? The owner decides it with the **TTL** (time to live). A long TTL is fast and saves questions. With a short one, a change arrives sooner. Before you move a service, lower the TTL a day earlier.

The lists contain several kinds of entries. `A` gives an IPv4 address, and `AAAA` gives an IPv6 address. `CNAME` says "this is another name for that name". `TXT` holds any text, for example to prove that a domain is yours (Lesson 0037).

Normally nobody signs these answers, so a liar on the way could give you a false address. **DNSSEC** adds signatures to the entries. It is useful, but a mistake in its setup can make the whole domain unreachable.

**With or without `www`?** Some visitors type `example.com`, and others type `www.example.com`. For DNS these are two different names. Create both, choose one as the main name, and let the web server send visitors of the other one there (a *redirect*).

**You rent a domain name, you never own it.** You pay a **registrar** each year. If the payment fails, the name can go to somebody else, and your service disappears for the world. So switch on automatic renewal, and let the reminders go to a team address and not to one person. The contact data of an owner can often be looked up by anybody, with the command `whois`. Many registrars can hide it, so ask for that.

Public IP addresses also come down such a chain: a world organisation gives large blocks to regions, the regions to providers and clouds, and they lend one to you.

**DNS can also share the load.** One name may have several addresses, and each caller gets another one first. This is called **DNS round robin** ("one after the other"). It is cheap, and it has weak points:

* The phone book does not know who is ill. It continues to give out the address of a dead machine.
* It shares out *callers*, not *work*. One heavy caller can keep one machine busy, while the others sleep.
* Many programs remember the first answer for a long time. Then all their calls go to one machine.
* Each machine must be reachable directly by the callers.

**DNS is very good at one other thing: choosing a place on the map.** Suppose that your service runs in Frankfurt and in Singapore. A special DNS server checks the health of both places, and gives each caller the address of a near and healthy one. ("Near" means near in the network. On the map, the shortest way may look different.) If Frankfurt is down, everybody gets Singapore.

This is called **global server load balancing**. It also helps to move to another data centre after a disaster, or to give a new version to a few percent of the callers. DNS then has done its job. In the chosen place, a normal load balancer takes over (3.9).

⚠️ **If DNS is down, everything is down.** The best service is useless if nobody finds it. People forget this, because DNS is invisible as long as it works. Use DNS servers in different places, and not on the same machines as your service. Large companies use two providers. And keep your public status page with *another* provider. You need it exactly on the day when your own systems are dark.

### 3.9 Load balancers: one address, many workers

A **load balancer** stands between the callers and the workers, like the person at the entrance of a restaurant who leads guests to free tables. The callers know only one address. It is often called a **virtual IP** or **VIP**, because it does not belong to one of the workers. Behind it is a **pool**, the list of workers. A Kubernetes Service is the same idea: its cluster address is the VIP, and the EndpointSlice is the pool.

For each pool, somebody must answer four questions:

1. How is the next worker chosen? One after the other, or the one with the fewest open connections?
2. How do we test whether a worker is healthy, how often, and after how many failures is it out?
3. Must the same caller always come back to the same worker?
4. What happens if *no* worker is healthy? A quick, clear "503, please try later" is better than silence.

**Two kinds.** Every load balancer looks at a different depth:

| | Layer 4 | Layer 7 |
| :--- | :--- | :--- |
| Looks at | Addresses and ports only | The content, for example the path of an HTTP request |
| Works for | Every TCP or UDP protocol | The protocols that it understands |
| Can do | Forward very fast | Choose by path or header, repeat a request, add encryption, keep answers in a cache |
| In Kubernetes | A Service | Ingress and Gateway (Lesson 0010) |

**Software or a special device?** A program such as nginx, HAProxy or Envoy is cheap and flexible. It is a **reverse proxy**: it accepts the request and makes a second one to the worker. Special hardware can carry more traffic, but it is expensive, and few people know how to operate it. Today, clouds rent the same function as a service.

**Three things to know about a reverse proxy:**

* The worker sees the address of the proxy, and not of the customer. A good proxy writes the real one into the header `X-Forwarded-For`. Your log must use this header. Believe it only if it comes from your own proxy, because every caller can write such a header.
* It can keep answers and give them out again. This helps if the *workers* are the narrow place. It does not help if the proxy itself is the narrow place. A **CDN** (content delivery network) is the same idea around the world: thousands of caching proxies, near to the customers.
* All traffic goes through it, so it can become the narrow place itself.

**Sticky sessions.** Some programs keep the data of a visitor in their own memory. Then the visitor must come back to the same worker. The load balancer can remember this with a small cookie, or with the address of the caller. This makes the answers faster.

The price: the load becomes uneven, because some visitors stay for hours. And the address is a bad sign to use: a whole company can arrive with one address, so thousands of people land on the same worker. If you can, keep session data in a shared store, and do without stickiness.

**Different pools for different work.** A layer 7 load balancer can send long reports to one pool, and quick searches to another. Then ten slow reports cannot block a thousand fast searches.

**It is part of your program's design.** Do not think of the load balancer as "something that the network people have". Availability, growth and safe releases all depend on it. If another team owns the big one, you can still run a small one of your own behind it. In Kubernetes, you already do.

### 3.10 Finding services when everything moves

With hundreds of services, and copies that live only for minutes, nobody can write addresses into files. Then you need **service discovery**. It has two halves:

1. **Announce**: a new copy says "I am here, and I am ready."
2. **Look up**: a caller asks "Who can do payments?"

Kubernetes has this built in. The EndpointSlice is the first half, and CoreDNS is the second. Outside Kubernetes, people use tools such as Consul.

How much of this do you need? Ask three questions. How often do things change? Who will operate the extra tool? How many teams must know about each change? Three people who eat lunch together can use plain DNS names. A company with hundreds of services cannot.

**Discovery is itself a service, so it can fail.** So callers should remember the last answer for a short time. And do not write your own discovery tool. The first version is easy. The version that still works during a network failure is very hard.

**Five ways, from easy to strong:**

| Way | Good | Not so good |
| :--- | :--- | :--- |
| Addresses in a settings file | No extra tool | Every change is work by hand, and typing mistakes cause outages |
| A load balancer in front of each service | Callers know one address | One more stop on the way, and one more thing to operate |
| DNS names | Every program can use it | Old answers stay for the time of the TTL |
| A register, and a library inside your program | News in less than a second, no extra stop | Each program must include it, in each language |
| A register, and a small helper program next to yours (a *local proxy*) | The same, without changing your program | The helper needs memory and CPU everywhere |

Kubernetes combines the third and the fifth: a DNS name for the Service, and rules on each node that find a living Pod.

Tools also behave differently when the network is cut in two halves. Some prefer to give **no answer** rather than an old one (ZooKeeper and etcd). Others prefer to give a **possibly old answer** rather than none (Consul can be used in this way). For finding a service, an old answer is often better than none. Lessons 0029 and 0030 explain this choice. It also means: you cannot exchange one tool for another without thinking.

### 3.11 One machine, several networks

A laptop usually has one network. A server often has several **network cards** (interfaces), each in a different network:

```text
              ┌──────────────── server ────────────────┐
customers ────┤ card 1: production                     │
backup    ────┤ card 2: large copies at night          │
admins    ────┤ card 3: SSH and administration         │
              │ lo: loopback, only the server itself   │
              └────────────────────────────────────────┘
```

**In words:** customers come through the first card. Backups use a network of their own, so that a large copy at night does not slow down the customers. Administrators use a third one, which nobody can reach from outside. The fourth, **loopback** (`localhost`), never leaves the machine.

This has consequences for programs:

* **On which card does the program listen?** Many programs listen on *all* of them (`0.0.0.0`) if you say nothing. Then the admin page is also open on the customer side. Make the address a setting, and listen only where it is needed. In a Pod this is different: a Pod normally has one card, so listening on all addresses is right there, and NetworkPolicies do the protection (Lesson 0010).
* **Which way do packets go out?** The **routing table** decides. It is a list: "to reach this network, use that card". For everything that is not on the list, there is the **default gateway**, the router that knows the way to the rest of the world.
* **What if two ways seem possible?** This is dangerous. Suppose that you send private customer data to a partner, through an encrypted tunnel (a **VPN**). The packets could also go over the normal internet. Which way they take can depend on the order in which the routes appeared. In the worst case, everything works, and the private data travels on the open road. Nobody notices. An error that appears *every time* is much better than one that comes and goes.

  A **static route**, written by hand, can remove the doubt. Encrypt the connection itself, too (TLS), so that a wrong road does less harm.
* **Two equal machines can number their cards differently.** `eth0` on one may be the customer side, and on the other the admin side. Check it, and do not guess. Modern Linux uses names that depend on the position of the card, such as `ens34`, to avoid this.

For safety, two cards can also work together under one address. If one cable fails, the other continues. This is called **bonding**. The switches must be prepared for it. Otherwise packets can run in a circle.

**Two meanings of "hostname".** A machine has a name that it calls *itself*. You see it with the command `hostname`. The phone book (DNS) also has names that lead to addresses. These are two different things, and nobody guarantees that they agree. One machine can have many DNS names, and one DNS name can lead to many machines.

So a program should not conclude from its own hostname how others can reach it. A complete name with all its endings, such as `web1.shop.example.com`, is called a **fully qualified domain name** (FQDN).

**A practical habit:** keep a list of all connections to other companies and systems: name, address, port, and the way that the packets should take. One day, somebody must write firewall rules, and will thank you.

**A network on top of a network.** Virtual machines and containers get their own addresses, switches and firewalls, all made by software. The packets still travel through the same cables, but the cables know nothing about it. This is called **software-defined networking**. The Pod network is an example. An older way to divide one cable into several networks is the **VLAN**: each packet carries a number, and there are only about 4,000 numbers. Newer methods such as **VXLAN** have about 16 million.

### 3.12 An address that moves

Some programs can run only once, for example an old database. Then you prepare a second machine that waits. Both machines send each other a short sign of life, a **heartbeat**. If the first one falls silent, the second one starts the program, and takes over the address:

```text
before:   192.0.2.50 ──► machine A (works)      machine B (waits)
after:    192.0.2.50 ──► machine B (works)      machine A (broken)
```

**In words:** the address `192.0.2.50` does not belong to a machine. It moves to the one that works. Machine B announces in the local network: "This address is now at my network card." The callers keep using the same name and the same address.

People call this a **virtual IP**, too. So the word has two meanings: an address that *moves* (here), and the public address of a *load balancer* (3.9). Often both are true: two load balancers share one address that moves between them. MetalLB and Cilium do exactly this for a Service of the type `LoadBalancer`, if they work in "layer 2" mode.

**What moves, and what does not?** Only the address moves. The memory of machine A is gone. Open connections break, and half-finished database transactions are lost. So the callers will see errors at strange places, in the middle of a sentence so to speak. A program that calls through such an address must expect this: open a new connection, and repeat the work *if it is safe to repeat* (Lesson 0032).

### 3.13 How long does a trip take?

A feeling for these times helps you with every slow system. The numbers are rough, and they change with the hardware. Only the size counts:

| What the computer does | Rough time | If memory took one second… |
| :--- | :--- | :--- |
| Read from memory | 100 nanoseconds | 1 second |
| Read a small piece from an SSD | 20–100 microseconds | some minutes |
| There and back inside one data centre | 0.5 milliseconds | more than an hour |
| Read from a spinning disk | some milliseconds | half a day or more |
| There and back between Europe and America | about 100 milliseconds | more than a week |

**In words:** the last column makes the times human. For the processor, memory is on the desk, and another continent is a long journey. A nanosecond is a billionth of a second, a microsecond a millionth, a millisecond a thousandth.

Two lessons follow. First, a program that asks its database 200 small questions, one after the other, waits for 200 trips. One larger question is much better. Second, keep a program and its database in the same place. No cable can be faster than light.

### 3.14 Special cases of a Service

**A Service for something outside.** Your database still runs on an old server, outside the cluster. You want your Pods to call it by a normal cluster name, `old-db`. You can create a Service *without* a selector. Then Kubernetes does not fill the list of addresses. You write the list yourself, as an `EndpointSlice` with the address of the old server. Its label `kubernetes.io/service-name: old-db` connects it to the Service.

One day, the database moves into the cluster. Then you give the Service a selector, and delete your own list. Otherwise, some calls still go to the old server. No program needs a change.

This also helps with testing. In the namespace `test`, the Service `orders-db` leads to a small database Pod, which you throw away after each test. In the namespace `prod`, a Service with the *same name* leads to the big server outside. The program says only `orders-db` in both places. So its settings are equal, and your test tells you more about production.

One danger: nobody checks this address. Kubernetes has no readiness question for a server outside. If it is dead, or if it gets a new address, the Service still sends calls to the old place. Keeping the list correct is your job. (If the outside system has a DNS name and no fixed address, use the type `ExternalName`, see 3.5.)

**The other direction: an old server must call into the cluster.** The names of the cluster do not work out there. The usual way is an *internal* load balancer. This is a Service of the type `LoadBalancer`, but with an address that only your private network can reach. Then you give this address a name in the DNS of the company. Some companies use a common directory for both worlds instead, for example Consul.

**A Service may come first.** You can create it before its Pods exist. The list of addresses is empty then. It fills itself when Pods with the right labels are ready.

**A quick Service without a file.** `kubectl expose deployment web --port=80` makes a Service. It takes the labels for the search from the Deployment, so you cannot mistype them. (You use this in 6.6. For real work, write a file.)

**A Service that is always there.** `kubectl get service` also shows `kubernetes` in the namespace `default`. You did not make it. It leads to the API server, so that programs inside the cluster can find it.

**The address of a Service stays the same for its whole life.** You cannot change `clusterIP` later. You must delete the Service and create it again. You may choose the address yourself when you create it, but it must be free, and in the range that the cluster uses for Services. This range is chosen when the cluster is built. It must not overlap with the addresses of the nodes, of the Pods, or of your company network. Otherwise some calls end at the wrong place.

**An older way to find a Service.** When a Pod starts, Kubernetes also writes the Services of its namespace into the environment of the Pod, for example `SHOP_API_SERVICE_HOST` and `SHOP_API_SERVICE_PORT`. This has a weak point. A Service that is created *after* the Pod is missing. So use names from the DNS. You should still know these variables, because they sometimes surprise people.

If your Service is named `redis`, a variable `REDIS_PORT` appears with a value such as `tcp://192.0.2.10:6379`. A program that expects only a number there may crash. You can switch the variables off in the Pod with `enableServiceLinks: false`.

**Programs that watch the list themselves.** A program can ask the Kubernetes API: "Tell me at once when the addresses behind this Service change." Ingress controllers and some databases do this. They do not need the address of the Service. For normal programs, the Service is enough.

---

### 🔎 Going deeper (optional, skip on first read): the Linux building blocks

The network plug-in does not invent anything new. It puts together five parts that Linux already has. (Lesson 0003 mentioned the first one.)

1. **Network Namespace (`netns`)**:
   * A Linux network namespace is an isolated copy of the kernel's network stack. It has its own network interfaces, IP addresses, routing table, and `iptables`/`nftables` rules.
   * When Kubernetes creates a Pod, the container runtime creates one network namespace for that Pod. Every container inside the same Pod shares that single `netns`, which is why containers in one Pod share `localhost` and one IP address.
2. **`veth` Pair (Virtual Ethernet Cable)**:
   * A `veth` pair is a virtual patch cable with two ends. Whatever packet enters one end immediately comes out the other end.
   * One end (`eth0`) sits inside the Pod's `netns`. The other end (`vethXXXXXX` or `lxcXXXXXX` in Cilium) sits in the worker node's root network namespace.
3. **Linux Bridge (`cbr0` / CNI bridge) and Routes**:
   * On traditional bridge-based setups (such as simple CNI bridge plugins), the host-side ends of all Pod `veth` cables plug into a virtual switch called a **Linux bridge**.
   * The node also has a **routing table** (`ip route`) that tells the kernel which interface (`eth0`, `ens34`, `cilium_host`, `flannel.1`) to send packets out of for each destination IP range (CIDR = Classless Inter-Domain Routing).
4. **MTU (Maximum Transmission Unit) and Fragmentation**:
   * **MTU** is the largest packet size (in bytes) an interface can send without splitting it up. Standard Ethernet uses **1500 bytes**.
   * If a cluster uses an **overlay network** such as **VXLAN** (Virtual Extensible LAN), the kernel wraps each Pod packet inside an extra outer UDP/IP header (**50 bytes** of overhead). So the Pod's `eth0` MTU must drop from `1500` to **`1450`** (or **`1480`** for IPIP).
   * **Why MTU mismatch breaks apps**: If Pod `eth0` thinks MTU is `1500`, it sends 1500-byte packets. Adding the 50-byte VXLAN header makes 1550 bytes, which the physical NIC (`ens34`, MTU `1500`) drops or fragments. Symptoms: small `ping` or `curl /healthz` works, but large JSON payloads, TLS handshakes, or database queries hang forever!
5. **NAT (SNAT, DNAT, and Masquerading)**:
   * **DNAT (Destination NAT)**: Rewrites the packet's **destination IP and port**. Used when you send a packet to a Service VIP (`10.96.4.10:80`) and the kernel rewrites the destination to a real Pod IP (`10.0.2.42:8080`).
   * **SNAT (Source NAT) / Masquerading**: Rewrites the packet's **source IP**. Used when a Pod (`10.0.2.42`) calls an external internet IP (`8.8.8.8`). The node replaces the private Pod IP with the node's own LAN IP so the internet router knows where to send replies back. **Masquerade** is automatic SNAT that uses the outgoing interface's IP.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      INSIDE ONE WORKER NODE                             │
│                                                                         │
│  ┌──────────────────────┐        ┌──────────────────────┐               │
│  │  Pod A (netns-A)     │        │  Pod B (netns-B)     │               │
│  │  eth0: 10.0.1.15/32  │        │  eth0: 10.0.1.16/32  │               │
│  └──────────┬───────────┘        └──────────┬───────────┘               │
│             │ veth cable                    │ veth cable                │
│  ═══════════╪═══════════════════════════════╪═════════════════════════  │
│             ▼                               ▼   (Host Root Namespace)   │
│        [vethA / lxcA]                  [vethB / lxcB]                   │
│             │                               │                           │
│             └──────────► [ Linux Bridge / eBPF Router ]                 │
│                                    │                                    │
│                                    ▼                                    │
│                        [ Physical NIC: ens34 ]                          │
│                           192.0.2.102                                │
└─────────────────────────────────────────────────────────────────────────┘
```

**What this diagram shows:** Pods live inside separate network namespaces. Each Pod connects to the host kernel via a `veth` pair. From there, either a Linux bridge (traditional CNI) or eBPF hooks (Cilium) route packets between local Pods or out the physical NIC (`ens34`) to other nodes.

### 🔎 Going deeper (optional, skip on first read): four engines for Service addresses

Section 3.3 said: "`kube-proxy` writes rules into the kernel." There are several places in Linux for such rules. You normally do not choose. But the names appear in many texts, so here they are. **eBPF** is a way to load small, checked programs into the running kernel.

A Kubernetes Service `ClusterIP` is **not** attached to a network interface. It is a virtual IP implemented by packet-rewriting rules in the Linux kernel. Upstream Kubernetes (`kube-proxy`) and third-party CNIs (like Cilium) use four different kernel engines:

| Engine | Who Programs It | How It Works | Strengths & Limits |
| :--- | :--- | :--- | :--- |
| **`iptables`** | `kube-proxy` (long the default) | Sequential list of firewall/NAT rules (`KUBE-SERVICES` -> `KUBE-SVC-...` -> `KUBE-SEP-...`). Picks a Pod using random probability. | Simple and battle-tested, but slow when you have 5,000+ Services because rules are walked one by one. |
| **`nftables`** | `kube-proxy` (alpha in v1.29, beta in v1.31, stable since v1.33) | Modern replacement for `iptables` inside Linux kernel. Uses indexed maps/sets instead of flat chains. | Much faster rule updates and lookups than `iptables`, lower CPU overhead, cleaner kernel hook path. |
| **`IPVS`** | `kube-proxy` (`--proxy-mode=ipvs`) | Linux kernel Layer 4 load balancer using hash tables: it finds an entry directly, without reading a list. | Outdated in new Kubernetes versions, so do not start with it. Handles thousands of Services fast; supports round-robin, least-connections, and source hashing. Still uses `iptables` for some SNAT/masquerade helpers. |
| **`eBPF`** | **Cilium** (Third-party CNI, `kubeProxyReplacement=true`) | Runs small verified bytecode programs directly on Linux socket and `tc` (traffic control) hooks with hash maps. | Bypasses `iptables` completely; supports socket-level load balancing, L7 policy, and direct DSR (Direct Server Return). Note: If `kubeProxyReplacement=false` (as in some clusters), `kube-proxy` still handles Service NAT while Cilium handles Pod routing and NetworkPolicy. |

### 🔎 Going deeper (optional, skip on first read): five journeys of a packet

Here we follow a real packet from station to station. Read one journey at a time, with a pencil.

#### Flow 1: Pod-to-Pod on the Same Node
Suppose Pod A (`10.0.1.15`) on `knode-02` sends a TCP packet to Pod B (`10.0.1.16`) also on `knode-02`.

```mermaid
flowchart LR
    PodA["Pod A netns (10.0.1.15)"] -->|"1. eth0 default route"| VethA["Host vethA"]
    VethA -->|"2. Bridge or eBPF lookup"| VethB["Host vethB"]
    VethB -->|"3. Crosses veth pair"| PodB["Pod B netns (10.0.1.16)"]
```

**Plain-text explanation of every hop:**
1. Pod A's kernel checks its own routing table: `10.0.1.16` is not its own IP, so it sends the packet out `eth0` toward its default gateway.
2. The packet travels across the `veth` pair into `knode-02`'s host namespace.
3. On a bridge CNI, the Linux bridge looks up Pod B's MAC address in its forwarding table and sends the frame straight into Pod B's `veth`. On Cilium, an eBPF program on `vethA` sees `10.0.1.16` is a local endpoint and redirects the packet directly into `vethB` without crossing a bridge.
4. No physical NIC is touched, and no NAT happens. Pod B sees source IP `10.0.1.15`.

#### Flow 2: Pod-to-Pod Across Different Nodes (Overlay VXLAN vs. Routed BGP)
Suppose Pod A (`10.0.1.15`) on `knode-02` (`192.0.2.102`) sends a packet to Pod C (`10.0.2.42`) on `knode-03` (`192.0.2.103`).

```mermaid
sequenceDiagram
    participant PodA as "Pod A on knode-02 (10.0.1.15)"
    participant K2 as "knode-02 Kernel & CNI (192.0.2.102)"
    participant K3 as "knode-03 Kernel & CNI (192.0.2.103)"
    participant PodC as "Pod C on knode-03 (10.0.2.42)"

    PodA->>K2: Packet src=10.0.1.15 dst=10.0.2.42
    Note over K2: VXLAN mode wraps packet in UDP:8472 (outer src=.102 dst=.103)
    Note over K2: BGP routed mode sends raw packet directly via node route
    K2->>K3: Packet crosses physical switch over ens34
    Note over K3: VXLAN unwraps outer header (BGP skips unwrap)
    K3->>PodC: Delivers original packet src=10.0.1.15 dst=10.0.2.42
```

**Plain-text explanation of every hop:**
1. Pod A sends the packet (`src=10.0.1.15`, `dst=10.0.2.42`) out `eth0` to `knode-02`.
2. `knode-02`'s routing table knows `10.0.2.0/24` lives on `knode-03`.
3. **In VXLAN overlay mode (Cilium default / Flannel)**: The kernel wraps the inner Pod packet inside an outer UDP packet (`src=192.0.2.102`, `dst=192.0.2.103`, UDP port `8472` for VXLAN). The physical switch only sees node IPs and forwards it normally.
4. **In BGP routed mode (Calico / Cilium BGP)**: No outer wrapper is added. The network routers know `10.0.2.0/24 -> 192.0.2.103` and forward the raw packet directly. (BGP, Border Gateway Protocol, is the language in which routers tell each other which addresses they can reach.)
   * *Which one is better?* The overlay works on nearly every network, and nobody must talk to the network team. The price: wrapping costs a little work, and a firewall between the nodes sees only node addresses. Routing saves this work, and firewalls and monitoring see the real Pod addresses. But the routers must take part.
5. `knode-03` receives the packet on `ens34`, unwraps the VXLAN header (if used), looks up `10.0.2.42`, and delivers the packet through Pod C's `veth` pair. Pod C still sees source IP `10.0.1.15`.

#### Flow 3: Node-to-Pod
Suppose a process on `knode-02` (such as `kubelet` running a liveness probe) connects to Pod C (`10.0.2.42`) on `knode-03`.
1. `kubelet` sends a packet from `knode-02`'s node IP (or `cilium_host` IP, e.g., `10.0.1.1`) to `10.0.2.42`.
2. `knode-02`'s routing table routes `10.0.2.0/24` via `cilium_host` / VXLAN tunnel (or direct BGP route) to `knode-03`.
3. `knode-03` delivers the packet to Pod C's `veth` pair without NAT. Pod C responds back to `knode-02`'s routeable IP.

#### Flow 4: Pod-to-External Network (Egress Masquerade / SNAT)
Suppose Pod A (`10.0.1.15`) on `knode-02` calls an external API on the internet (`93.184.216.34:443`).
1. Pod A sends the packet (`src=10.0.1.15`, `dst=93.184.216.34`) out `eth0` to `knode-02`.
2. `knode-02` sees `93.184.216.34` is outside the cluster Pod CIDR and Service CIDR.
3. Before leaving `ens34`, the kernel applies **SNAT / Masquerade**: it replaces `src=10.0.1.15` with `knode-02`'s LAN IP (`192.0.2.102`) and records the translation in the Linux **conntrack** (connection tracking) table.
4. The external server replies to `192.0.2.102`. `knode-02` checks conntrack, reverses the NAT back to `dst=10.0.1.15`, and delivers the reply to Pod A.

#### Flow 5: Client-to-Service (`ClusterIP`, `NodePort`, and `LoadBalancer`)
Suppose `mart-banking` (`10.0.1.15`) calls `http://mart-sales:8080`, whose `ClusterIP` is `10.96.4.10` and backend Pod is `10.0.2.42:8080`.
1. `mart-banking` asks CoreDNS (`10.96.0.10`) for `mart-sales`. CoreDNS returns `10.96.4.10`.
2. `mart-banking` sends a SYN packet to `10.96.4.10:8080`.
3. On `knode-02`, `kube-proxy` rules (or Cilium eBPF socket LB) intercept `10.96.4.10:8080` and perform **DNAT** to one healthy Pod from `EndpointSlice`: `10.0.2.42:8080`. Kernel conntrack remembers this mapping.
4. The packet routes across the Pod network (Flow 1 or Flow 2) to `10.0.2.42:8080`.
5. When `10.0.2.42` replies to `10.0.1.15`, conntrack on `knode-02` reverses the DNAT so `mart-banking` thinks the reply came from `10.96.4.10:8080`.

### 🔎 Going deeper (optional, skip on first read): more about lists and policies

* **Legacy `Endpoints` (v1 API)**: Stored **all** Pod IPs for a Service in one single object in `etcd`. When a Service had 2,000 Pods and only 1 Pod restarted, the entire giant object had to be rewritten and pushed to every single node.
* **`EndpointSlice` (`discovery.k8s.io/v1`, stable since v1.21; the old `Endpoints` API is marked as outdated since v1.33)**: Splits endpoints into small chunks (default max **100 endpoints per slice**). When 1 Pod changes, only one small slice updates. It also supports dual-stack IPv4/IPv6, topology hints, and readiness conditions (`ready`, `serving`, `terminating`).

* **`internalTrafficPolicy` (GA in v1.26+)**: Works similarly for **internal** Pod-to-Service traffic. Setting `internalTrafficPolicy: Local` forces Pods on a node to talk only to backend Pods on that **same node** (useful for node-local caches or log collectors).
* **`sessionAffinity: ClientIP`**: Makes `kube-proxy` or eBPF stick a client IP to the same backend Pod for a timeout window (`sessionAffinityConfig.clientIP.timeoutSeconds`, default `10800` seconds = 3 hours). Default is `None`.

### 🔎 Going deeper (optional, skip on first read): why one name causes eight questions (`ndots`)

CoreDNS runs as a Deployment in the namespace `kube-system`, usually with two Pods. In front of it is a Service with the old name `kube-dns`.

Nobody writes the names into this phone book by hand. CoreDNS watches the API server. When you create a Service, the control plane gives it an address, CoreDNS sees the new object, and the name works a moment later, without a restart. Besides `A` and `AAAA`
entries there are `SRV` entries. An `SRV` entry also tells the port, if the port of the Service has a name.

When `kubelet` starts a Pod, it writes `/etc/resolv.conf` inside the container:

```text
nameserver 10.96.0.10
search mart-app.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

**In words:** the first line says where the phone book is. The second line is a list of endings that are tried for short names. That is why `mart-sales` alone is enough. The third line, `ndots:5`, is the surprise.

`ndots:5` tells the Linux DNS resolver: *"If a hostname has **fewer than 5 dots**, treat it as a relative name first and try appending every suffix in `search` before trying it as an absolute domain."*

Look at what happens when a Pod in `mart-app` looks up `api.github.com` (which has only **2 dots**, fewer than 5):
1. Query 1: `api.github.com.mart-app.svc.cluster.local` -> `NXDOMAIN` (DNS language for "this name does not exist")
2. Query 2: `api.github.com.svc.cluster.local` -> `NXDOMAIN`
3. Query 3: `api.github.com.cluster.local` -> `NXDOMAIN`
4. Query 4: `api.github.com.` (finally sent to upstream DNS -> **Success!**)

If the app sends both IPv4 (`A`) and IPv6 (`AAAA`) queries (very common in Go, Python, and glibc), that single lookup becomes **8 DNS queries** instead of 2! For most apps this does not matter. For an app that makes thousands of outside calls, it can overload CoreDNS.

**Two clean fixes:**
1. **Trailing dot in URLs/config**: Put a dot at the end (`api.github.com.`). Linux sees the trailing dot as an absolute FQDN and skips the `search` list immediately (1 lookup instead of 4). Note: double-check HTTPS SNI/Host header behavior in older HTTP libraries before changing production URLs.
2. **Pod `spec.dnsConfig`**: Lower `ndots` to `"2"` on workloads that call many external domains:
   ```yaml
   spec:
     dnsConfig:
       options:
         - name: ndots
           value: "2"
   ```
   With `ndots:2`, `api.github.com` (2 dots) goes straight to external DNS, while `mart-sales` (0 dots) and `mart-sales.mart-app` (1 dot) still use the cluster search domains!

---

## 4. Decision Tree: Which Service Do I Need?

```
Who calls your app?
│
├── Only other Pods in the cluster
│   ├── Any copy may answer?
│   │   └── ClusterIP  (the default. Take this one if you are not sure)
│   └── The caller must choose a certain copy (database, NATS)?
│       └── Headless Service  (clusterIP: None)
│
├── Your Pods want to call something OUTSIDE under a local name
│   └── ExternalName
│
└── People or systems outside the cluster
    ├── It is only you, for a test?
    │   └── No new Service at all: kubectl port-forward
    ├── A test in your own network?
    │   └── NodePort
    └── Real customers?
        └── One LoadBalancer for the front door (Lesson 0010),
            and ClusterIP for everything behind it
            └── Must the app know the real address of the customer?
                ├── No  ──> externalTrafficPolicy: Cluster
                └── Yes ──> externalTrafficPolicy: Local,
                            with a ready Pod on each node that takes calls
```

**In words:** most Services in a cluster are `ClusterIP`. Usually only one or two are open to the outside.

---

## 5. Tradeoffs

### 5.1 The types side by side

| | `ClusterIP` | `NodePort` | `LoadBalancer` | Headless | `ExternalName` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Who can reach it?** | Inside | Whoever reaches a node | Outside and inside | Inside | Inside |
| **Own address?** | Yes | Yes, plus a node port | Yes, plus one for outside | No | No |
| **What does DNS answer?** | The Service address | The Service address | The Service address | All Pod addresses | Another name |
| **Good for** | `mart-sales` | Tests | `apisix-gateway` | `nats`, databases | A database outside |
| **Costs** | Nothing | An open door on each node | Often money, in a cloud | The caller must choose | Nothing is checked |

### 5.2 `Cluster` or `Local`?

| | `Cluster` | `Local` |
| :--- | :--- | :--- |
| **Does the app see the customer's address?** | No | Yes |
| **Does every node work?** | Yes | Only nodes with a ready Pod |
| **Are requests shared evenly?** | Yes | Only within each node |

### 5.3 Which engine moves the packets? (optional, belongs to the 🔎 block "four engines")

| | `iptables` | `nftables` | `IPVS` | Cilium with eBPF |
| :--- | :--- | :--- | :--- | :--- |
| **Speed with thousands of Services** | Slower | Fast | Fast | Fast |
| **Part of Kubernetes?** | Yes, long the default | Yes, stable since v1.33 | Yes, but on its way out in new versions | No, a separate project |
| **Do you need to choose?** | No, it is there | For large or new clusters | Not for new clusters | If you use Cilium anyway |

---

## 6. Commands and Hands-On

> **The human rule:** one command per step, at most one pipe. Look first, change second.

### 6.1 Prepare the practice cluster

**Step 1.** Is the cluster there?

```bash
kind get clusters
```

**What you should see:** `shop`. If not, create it with `kind create cluster --name shop`.

**Step 2.** Are you talking to it?

```bash
kubectl config current-context
```

**What you should see:** `kind-shop`. If not, run `kubectl config use-context kind-shop`. (Another cluster name? Then it is `kind-YOURNAME`.)

**Step 3.** Bring the image into the cluster. If it does not exist, build it again (Lesson 0003, Section 6.3).

```bash
kind load docker-image shop-api:1.0 --name shop
```

**Step 4.** Create a namespace. If it says `AlreadyExists`, go on.

```bash
kubectl create namespace net-lab
```

**Step 5.** Make it the normal place for your commands.

```bash
kubectl config set-context --current --namespace=net-lab
```

**Step 6.** Start two copies of the shop, under the name `web`.

```bash
kubectl create deployment web --image=shop-api:1.0 --replicas=2
```

**Step 7.** Start a Pod for tests. It has `curl`, and only sleeps until we need it.

```bash
kubectl run tester --image=curlimages/curl --command -- sleep 36000
```

**Step 8.** Wait until all three Pods are `1/1 Running`.

```bash
kubectl get pods
```

If `tester` is missing or not `Running` tomorrow, delete it with `kubectl delete pod tester`, and repeat step 7.

### 6.2 A Service and its list

**Step 1.** Make a folder and a file.

```bash
mkdir -p ~/devops-lab/0009
```

```bash
cd ~/devops-lab/0009
```

```bash
nano service.yaml
```

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 8080
```

**Step 2.** Send it.

```bash
kubectl apply -f service.yaml
```

**Step 3.** Look at the Service.

```bash
kubectl get service web
```

**What you should see:** type `ClusterIP`, an address such as `10.96.71.12`, and `80/TCP`.

**Step 4.** Look at the list.

```bash
kubectl get endpointslices -l kubernetes.io/service-name=web
```

**What you should see:** port `8080`, and two addresses under `ENDPOINTS`.

**Step 5.** Are these really your Pods? Compare.

```bash
kubectl get pods -o wide
```

**What you should see:** the two addresses of `web` are the same as in the list. `tester` is not on the list, because it has another label.

**Step 6.** Add a copy, and look at the list again.

```bash
kubectl scale deployment web --replicas=3
```

```bash
kubectl get endpointslices -l kubernetes.io/service-name=web
```

**What you should see:** three addresses. (Only two? Wait a moment, and repeat.) You told only the Deployment. The Service noticed it by itself.

Would you like to see it happen? Open a second terminal, and run the command with `-w` (watch) at the end. Then change the number of copies in the first terminal. A new line appears with each change. `Ctrl+C` ends the watching. At the end, set the number back to `3`, because the next steps expect three copies.

```bash
kubectl get endpointslices -l kubernetes.io/service-name=web -w
```

### 6.3 Call it by name

**Step 1.** Call the Service from the test Pod.

```bash
kubectl exec tester -- curl -s http://web
```

**What you should see:** `Hello from shop-api | version 1.0 | host web-...`

**Step 2.** Repeat it several times. The name after `host` changes, because the calls are shared.

**Step 3.** See the address that is used.

```bash
kubectl exec tester -- curl -sv http://web
```

**What you should see:** among other lines, one with `Trying 10.96...:80`. This is the address of the Service, not of a Pod.

**Step 4.** Ask the phone book directly, with the full name.

```bash
kubectl exec tester -- nslookup web.net-lab.svc.cluster.local
```

**What you should see:** at the top the address of the DNS server, and below it the name and the address of your Service.

**Step 5.** Where does the Pod know the phone book from?

```bash
kubectl exec tester -- cat /etc/resolv.conf
```

**What you should see:** a line `search net-lab.svc.cluster.local svc.cluster.local cluster.local`, and a line `nameserver` with an address. The line `search` is the reason why the short name `web` is enough.

### 6.4 Call from another room

**Step 1.** Make a second namespace, with its own test Pod.

```bash
kubectl create namespace other-lab
```

```bash
kubectl run tester --image=curlimages/curl -n other-lab --command -- sleep 36000
```

**Step 2.** Wait until `kubectl get pods -n other-lab` shows `Running`. Then try the short name.

```bash
kubectl exec -n other-lab tester -- curl -s -S http://web
```

**What you should see:** `Could not resolve host: web`. In this room there is no `web`.

**Step 3.** Add the namespace.

```bash
kubectl exec -n other-lab tester -- curl -s http://web.net-lab
```

**What you should see:** the greeting.

### 6.5 Break it in three ways

Before each part, the good file must be active, and `curl http://web` must work. After each change, wait a few seconds. The rules on the node need a moment.

**Part 1: a wrong label.** In `service.yaml`, change the selector to `app: wbe`. Apply it.

```bash
kubectl apply -f service.yaml
```

```bash
kubectl get endpointslices -l kubernetes.io/service-name=web
```

**What you should see:** no error from `apply`. But the column `ENDPOINTS` says `<unset>`: the list is empty.

```bash
kubectl exec tester -- curl -s -S -m 5 http://web
```

**What you should see:** an error, usually `Connection refused` or `Could not connect to server`. (`-m 5` means: give up after five seconds.)

**Part 2: a wrong `targetPort`.** Set the selector back to `app: web`, apply, and check that the greeting comes. Then change `targetPort` to `9999`, and apply. Look at the list and call again.

**What you should see:** the list is full, but the call fails again with the same kind of error. The Pods are found. Nobody listens at door 9999. So the same error has two possible causes, and only the list tells you which one it is.

(New versions of `curl` write `Could not connect to server` instead of `Connection refused`. Use `-v` instead of `-s -S`, and you see the exact reason.)

**Part 3: a Pod that is not ready.** Set `targetPort` back to `8080`, apply, and check that the greeting comes. Then give the Deployment a wrong readiness question:

```bash
kubectl patch deployment web -p '{"spec":{"template":{"spec":{"containers":[{"name":"shop-api","readinessProbe":{"httpGet":{"path":"/wrong","port":8080}}}]}}}}'
```

This long text adds a readiness probe to the container named `shop-api`. (`kubectl create deployment` named the container after the image.)

```bash
kubectl get pods
```

**What you should see:** a new Pod with `0/1 Running`. The old ones stay, because the update waits (Lesson 0007).

Compare two views of the list:

```bash
kubectl get endpointslices -l kubernetes.io/service-name=web
```

```bash
kubectl describe service web
```

**What you should see:** the first list also contains the Pod that is **not** ready. There are four Pods now, and the table shows only three addresses and then `+ 1 more...`. So it counts all four. In the second, the line `Endpoints:` shows only the ready ones. There are three. So an address in the first list is not a promise. Always look at `READY` too.

Go back:

```bash
kubectl rollout undo deployment/web
```

Wait until `kubectl get pods` shows three Pods of `web` with `1/1`, and no others. Section 6.7 counts them.

### 6.6 A door on the node

**Step 1.** Make a second Service of the type `NodePort`.

```bash
kubectl expose deployment web --name=web-door --type=NodePort --port=80 --target-port=8080
```

**Step 2.** Which door did it get?

```bash
kubectl get service web-door
```

**What you should see:** something like `80:31204/TCP`. The second number is the door on the node. Yours is different.

**Step 3.** Knock at this door, from the node itself. Use your own number.

```bash
docker exec shop-control-plane curl -s http://localhost:31204
```

**What you should see:** the greeting. If it says that it cannot connect, use the address of the node instead of `localhost`. You find it with `kubectl get nodes -o wide`, in the column `INTERNAL-IP`.

Why not from your laptop? The node is a container in Docker. On macOS and Windows you cannot reach it directly. On Linux you can, with the same `INTERNAL-IP`. For your own tests, `port-forward` is simpler anyway.

### 6.7 A Service without its own address

**Step 1.** Create a headless Service for the same Pods.

```bash
kubectl expose deployment web --name=web-direct --cluster-ip=None --port=8080
```

**Step 2.** Ask the phone book.

```bash
kubectl exec tester -- nslookup web-direct.net-lab.svc.cluster.local
```

**What you should see:** not one address, but three. They are the addresses of the Pods.

**Step 3.** Call it. Which port do you need?

```bash
kubectl exec tester -- curl -s http://web-direct:8080
```

Here you talk to a Pod directly, so you must use *its* port, 8080. Nobody translates 80 into 8080.

### 6.8 Clean up (at the very end)

The exercises in Sections 10 and 12 use these objects. Do them first.

```bash
kubectl delete namespace net-lab other-lab
```

```bash
kubectl config set-context --current --namespace=default
```

Keep the cluster for Lesson 0010.

### 6.9 Read along: the same questions at a company

> You can skip 6.9 to 6.11 on the first read. The names come from Paloma.

1. Which Services are there, and which labels do they look for?
   ```bash
   kubectl get svc -n mart-app -o wide
   ```
   *What you should see*: the type, the address, the ports, and the `SELECTOR` in the last column.
2. Who is on the list?
   ```bash
   kubectl get endpointslices -n mart-app -l kubernetes.io/service-name=mart-sales
   ```
   *What you should see*: the addresses of the Pods and their port. In older texts you find `kubectl get endpoints`. It still works, but newer versions print a warning that it is outdated.
3. All facts together, only with ready Pods:
   ```bash
   kubectl describe svc mart-sales -n mart-app
   ```
4. Do the labels match? Compare them with the selector, letter by letter.
   ```bash
   kubectl get pods -n mart-app --show-labels
   ```
5. Is a database reachable from my laptop, for a short look?
   ```bash
   kubectl port-forward svc/store-pg-rw 5432:5432 -n mart-app
   ```
   *What you should see*: `Forwarding from 127.0.0.1:5432 -> 5432`. The database is not opened to the world. The tunnel ends with Ctrl + C.
6. Prepare the YAML of a new Service without creating it:
   ```bash
   kubectl expose deploy mart-sales --name=mart-sales --port=8080 --target-port=8080 -n mart-app --dry-run=client -o yaml
   ```
   *What you should see*: YAML on the screen. Save it in Git. In a cluster with ArgoCD, a change by hand is taken back (Lesson 0014).

**A Pod full of network tools.** The image `nicolaka/netshoot` contains `dig`, `nc`, `tcpdump` and many others. It is large, and very useful.

```bash
kubectl run netshoot --rm -it --restart=Never --image=nicolaka/netshoot -n mart-app -- /bin/bash
```

| Inside it, type | What you learn |
| :--- | :--- |
| `cat /etc/resolv.conf` | Which phone book and which endings are used |
| `nslookup mart-sales` | Does the name have an address? |
| `dig +short nats-headless.nats-system.svc.cluster.local` | A headless Service: several addresses, one per line |
| `nc -zvw3 mart-sales 8080` | Is the door open? It says `succeeded`, `refused` or `timed out` |
| `curl -sv http://mart-sales:8080/healthz` | Does the app answer? |

Leave with `exit`. The Pod is then deleted.

### 6.10 Read along: is the phone book itself healthy?

1. Are the DNS Pods running?
   ```bash
   kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide
   ```
   *What you should see*: usually two Pods named `coredns-...`, `1/1 Running`. In a company they should be on different nodes.
2. What do they say?
   ```bash
   kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50
   ```
   *What you should see*: only a few lines from the start. Many lines with `i/o timeout` mean that CoreDNS cannot reach the DNS server outside. `Loop ... detected` means that it asks itself in a circle.
3. How is it set up?
   ```bash
   kubectl get cm coredns -n kube-system -o yaml
   ```
   *What you should see*: the `Corefile`. The part `kubernetes cluster.local` answers for Services. The part `forward . /etc/resolv.conf` passes all other names to the outside.

All three also work in your `kind` cluster.

### 6.11 🔎 Going deeper (optional, read along): on the node itself

These commands only read. They show the building blocks from the 🔎 blocks of Section 3. You need SSH to a node.

1. Which network interfaces are there?
   ```bash
   ip -br addr
   ```
   *What you should see*: the real network card (`ens34`), one from the network plug-in (`cilium_host`, `cni0` or `flannel.1`), and one `veth...` or `lxc...` for each Pod.
2. Which way do packets take?
   ```bash
   ip route
   ```
   *What you should see*: a line for the Pod range of each other node, and a line `default` for everything else.
3. The rules of `kube-proxy` in the mode `iptables`:
   ```bash
   sudo iptables -t nat -S | grep mart-sales
   ```
   *What you should see*: rules with `KUBE-SVC-...` (the Service) and `KUBE-SEP-...` (one Pod each).
4. In the mode `nftables`:
   ```bash
   sudo nft list table ip kube-proxy | grep mart-sales
   ```
5. In the mode `IPVS`:
   ```bash
   sudo ipvsadm -ln | grep -A3 10.96.4.10
   ```
   *What you should see*: the address of the Service, and below it the Pods (`Masq`).

**Do not look for node ports with `ss`.** In old versions, `kube-proxy` opened a real door for each node port, and `ss -tlnp` showed it. Newer versions only write rules. So an empty list proves nothing. Test the port with `curl` or `nc`.

#### Advanced (optional): one table for all Services

```bash
kubectl get svc -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,TYPE:.spec.type,CLUSTER-IP:.spec.clusterIP,POLICY:.spec.externalTrafficPolicy
```

---

## 7. Config Line by Line

### 7.1 A normal Service

You have already written the short form in 6.2. This is the long form, with all the usual fields:

```yaml
apiVersion: v1                    # Core Kubernetes API group
kind: Service                     # Resource kind
metadata:
  name: mart-sales                # DNS name inside namespace (mart-sales)
  namespace: mart-app             # Namespace scope
spec:
  type: ClusterIP                 # Internal VIP only (default if omitted)
  sessionAffinity: None           # Distribute requests evenly (or ClientIP)
  internalTrafficPolicy: Cluster  # Route across all cluster nodes (or Local)
  selector:
    app: mart-sales               # Must match Pod metadata.labels exactly
  ports:
  - name: http                    # Required when Service exposes >1 port
    protocol: TCP                 # TCP, UDP, or SCTP
    port: 80                      # Port callers connect to on the VIP
    targetPort: 8080              # Port the container listens on inside Pod
  - name: grpc
    protocol: TCP
    port: 50051
    targetPort: grpc              # Can reference Pod containerPort name!
```

**In words:**

* `name` becomes the DNS name. Choose it with care, because other apps will write it into their settings.
* `selector` is the most important line. It must match the labels of the **Pods**.
* `ports` has two entries here, because this app has two doors: one for HTTP, and one for **gRPC** (a quick way for programs to call each other). With two ports, each one needs a name.
* `port` is what callers use. `targetPort` is where the program listens. It can be a number, or the *name* of a port in the Pod.
* `sessionAffinity: None` means: each new connection may go to another Pod. `ClientIP` means: the same caller stays with the same Pod.
* `internalTrafficPolicy: Cluster` means: Pods on all nodes may answer.

### 7.2 A headless Service, and a Pod with its own DNS setting

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nats-headless
  namespace: nats-system
spec:
  clusterIP: None                 # Headless: no VIP, DNS returns all Pod IPs
  publishNotReadyAddresses: false # Wait until Pod readinessProbe passes
  selector:
    app: nats
  ports:
  - name: client
    port: 4222
    targetPort: 4222
---
apiVersion: v1
kind: Pod
metadata:
  name: external-caller
  namespace: mart-app
spec:
  dnsPolicy: ClusterFirst         # Default: use CoreDNS for cluster names
  dnsConfig:
    options:
    - name: ndots
      value: "2"                  # Fewer questions for names outside the cluster
  containers:
  - name: app
    image: curlimages/curl:8.10.1
```

**In words:** the first object has `clusterIP: None`. That one line makes it headless. `publishNotReadyAddresses: false` means: do not name Pods that are not ready yet. The second object is a Pod with a changed DNS setting. You need it only for apps that call many addresses outside. The reason is in the 🔎 block about `ndots` in Section 3.

### 🔎 Going deeper (optional, use it like a dictionary): the fields in detail

```text
FIELD: Service.spec.type
TYPE: string
MEANING: Controls how and where the Kubernetes Service is exposed.
EXPECTED VALUES: ClusterIP (default), NodePort, LoadBalancer, ExternalName. Optional; defaults to ClusterIP.
EXAMPLE: type: LoadBalancer
WHY IT EXISTS: Lets one Service API cover internal VIPs, host ports, cloud/metal VIPs, and external DNS aliases.
OPERATIONAL USE: Set ClusterIP for internal apps, LoadBalancer for external gateways, ExternalName for external DNS aliases.
OUTPUT INTERPRETATION: Shown under the TYPE column of kubectl get svc.
TROUBLESHOOTING: If set to ClusterIP by mistake, external users cannot reach the Service; if LoadBalancer stays <pending>, no LB controller is assigning IPs.
RELATED FIELDS: Service.spec.clusterIP, Service.spec.externalTrafficPolicy, Service.status.loadBalancer.ingress
```

```text
FIELD: Service.spec.clusterIP
TYPE: string
MEANING: The virtual IPv4/IPv6 address assigned to the Service inside the cluster, or "None" for a Headless Service.
EXPECTED VALUES: Valid IP from the cluster service CIDR (auto-assigned if omitted), or "None". An address cannot be changed later.
EXAMPLE: clusterIP: None
WHY IT EXISTS: Allocates a permanent VIP for load balancing, or disables VIP allocation so DNS returns raw Pod IPs.
OPERATIONAL USE: Omit to let Kubernetes auto-assign a VIP; set to "None" for StatefulSets like store-pg or nats-headless.
OUTPUT INTERPRETATION: Shown in CLUSTER-IP column of kubectl get svc (either 10.96.x.x or None).
TROUBLESHOOTING: Changing clusterIP on an existing Service fails because it is immutable; you must delete and recreate the Service.
RELATED FIELDS: Service.spec.type, Service.spec.selector
```

```text
FIELD: Service.spec.selector
TYPE: map[string]string
MEANING: Key-value label filter used by the EndpointSlice controller to find backend Pods in the same namespace.
EXPECTED VALUES: Any valid label map (e.g., {app: mart-sales}). Optional; if omitted, no EndpointSlices are auto-created.
EXAMPLE:
  selector:
    app: mart-sales
WHY IT EXISTS: Decouples the Service from specific Pod names or IPs so rolling updates work seamlessly.
OPERATIONAL USE: Always check that spec.selector is a subset of the target Deployment's spec.template.metadata.labels.
OUTPUT INTERPRETATION: Shown in the SELECTOR column of kubectl get svc -o wide and in kubectl describe svc.
TROUBLESHOOTING: If kubectl get endpointslices -l kubernetes.io/service-name=<svc> shows <unset>, 90% of the time spec.selector has a typo or mismatched label.
RELATED FIELDS: EndpointSlice.endpoints, Pod.metadata.labels
```

```text
FIELD: Service.spec.ports[].port and Service.spec.ports[].targetPort
TYPE: integer (port) / integer or string (targetPort)
MEANING: "port" is the Service VIP port clients call; "targetPort" is the actual container port inside the Pod.
EXPECTED VALUES: port: 1-65535 (required). targetPort: 1-65535 or named containerPort (optional; defaults to "port").
EXAMPLE:
  port: 80
  targetPort: 8080
WHY IT EXISTS: Lets clients call standard port 80 or 443 while non-root containers listen safely on high ports like 8080.
OPERATIONAL USE: Set port to what callers expect and targetPort to what the app listens on in ss -tlnp.
OUTPUT INTERPRETATION: Shown in PORT(S) column of kubectl get svc (e.g., 80/TCP or 80:31204/TCP for NodePort).
TROUBLESHOOTING: "Connection refused" when EndpointSlice is populated usually means targetPort does not match the container's listening port.
RELATED FIELDS: Service.spec.ports[].nodePort, Pod.spec.containers[].ports[].containerPort
```

```text
FIELD: Service.spec.ports[].nodePort
TYPE: integer
MEANING: Static port opened on every cluster node's IP for NodePort and LoadBalancer Services.
EXPECTED VALUES: 30000-32767 by default (optional; auto-assigned if omitted on NodePort/LoadBalancer).
EXAMPLE: nodePort: 31080
WHY IT EXISTS: Allows external traffic or an external LoadBalancer to enter the cluster through any worker node.
OPERATIONAL USE: Leave blank to auto-allocate unless a firewall or external proxy requires a fixed port.
OUTPUT INTERPRETATION: Appears after the colon in kubectl get svc (e.g., 80:31080/TCP).
TROUBLESHOOTING: Applying a Service with nodePort: 80 fails API validation unless API server --service-node-port-range was changed.
RELATED FIELDS: Service.spec.type, Service.spec.ports[].port
```

```text
FIELD: Service.spec.externalTrafficPolicy
TYPE: string
MEANING: Controls whether external traffic (NodePort / LoadBalancer) may hop across nodes or must stay on the receiving node.
EXPECTED VALUES: Cluster (default) or Local. Optional.
EXAMPLE: externalTrafficPolicy: Local
WHY IT EXISTS: Cluster spreads load evenly using SNAT; Local avoids SNAT and extra hops so the Pod sees the real client IP.
OPERATIONAL USE: Set Local on edge gateways (like apisix-gateway) when apps need client IPs, AND ensure every VIP node has a ready Pod.
OUTPUT INTERPRETATION: Visible in kubectl describe svc ("External Traffic Policy: Local") and enables healthCheckNodePort.
TROUBLESHOOTING: Traffic drops silently if Local is set on a LoadBalancer node that has zero local ready Pods. Node SNAT masks client IPs if set to Cluster.
RELATED FIELDS: Service.spec.healthCheckNodePort, Service.spec.internalTrafficPolicy
```

```text
FIELD: Service.spec.sessionAffinity
TYPE: string
MEANING: Controls whether connections from the same client IP stick to the same backend Pod.
EXPECTED VALUES: None (default) or ClientIP. Optional.
EXAMPLE: sessionAffinity: ClientIP
WHY IT EXISTS: Supports legacy stateful applications that store session state in local memory instead of Redis.
OPERATIONAL USE: Keep None for stateless microservices so load spreads evenly; use ClientIP only when sticky sessions are mandatory.
OUTPUT INTERPRETATION: Shown in kubectl describe svc as "Session Affinity: ClientIP".
TROUBLESHOOTING: Uneven traffic distribution across replicas can occur if one proxy IP sends all requests under ClientIP affinity.
RELATED FIELDS: Service.spec.sessionAffinityConfig.clientIP.timeoutSeconds
```

```text
FIELD: EndpointSlice.endpoints[].conditions.ready
TYPE: boolean
MEANING: Indicates whether a specific backend Pod is healthy and allowed to receive Service traffic.
EXPECTED VALUES: true or false (managed automatically by the EndpointSlice controller).
EXAMPLE: ready: true
WHY IT EXISTS: Ensures kube-proxy and Cilium only send new traffic to Pods passing their readinessProbe.
OPERATIONAL USE: Inspect during 503 outages to see which Pods are failing readiness checks vs. terminating.
OUTPUT INTERPRETATION: Non-ready Pods have ready: false in YAML and are excluded from kube-proxy/eBPF load-balancing backends.
TROUBLESHOOTING: If all endpoints show ready: false, check kubectl describe pod for failing Readiness probe events.
RELATED FIELDS: Service.spec.publishNotReadyAddresses, Pod.status.conditions
```

```text
FIELD: Pod.spec.dnsPolicy and Pod.spec.dnsConfig.options
TYPE: string (dnsPolicy) / array of objects (dnsConfig.options)
MEANING: Controls which DNS server a Pod uses and custom /etc/resolv.conf options such as ndots.
EXPECTED VALUES: dnsPolicy: ClusterFirst (default), Default, ClusterFirstWithHostNet, None. ndots: "1" to "15" (default "5").
EXAMPLE:
  dnsPolicy: ClusterFirst
  dnsConfig:
    options:
    - name: ndots
      value: "2"
WHY IT EXISTS: ClusterFirstWithHostNet is needed for hostNetwork Pods to resolve cluster Services; ndots tuning prevents wasted external DNS lookups.
OPERATIONAL USE: Always set ClusterFirstWithHostNet on hostNetwork DaemonSets that call cluster Services, and lower ndots on external-API heavy Pods.
OUTPUT INTERPRETATION: Reflected directly in cat /etc/resolv.conf inside the container.
TROUBLESHOOTING: hostNetwork Pods failing to resolve internal Service names almost always forgot dnsPolicy: ClusterFirstWithHostNet.
RELATED FIELDS: CoreDNS Corefile, Service.metadata.name
```

---

## 8. What Can You Change?

**Blast radius** means: how much breaks if I get it wrong?

| Setting | Where to Change | Default | Blast Radius |
| :--- | :--- | :--- | :--- |
| **Service `type`** | `Service.spec.type` | `ClusterIP` | **High**: Changing `ClusterIP` to `NodePort` or `LoadBalancer` exposes internal apps outside the cluster. |
| **Label `selector`** | `Service.spec.selector` | None | **Critical**: A single typo empties `EndpointSlice` and causes an immediate 100% outage for that Service. |
| **`targetPort`** | `Service.spec.ports[].targetPort` | Same as `port` | **Medium**: Breaks connections immediately if it does not match the container's listening port. |
| **`externalTrafficPolicy`** | `Service.spec.externalTrafficPolicy` | `Cluster` | **Critical**: Setting `Local` drops traffic on any node without a local Pod; setting `Cluster` hides real client IPs via SNAT. |
| **Pod `ndots`** | `Pod.spec.dnsConfig.options` | `5` | **Low-Medium**: Lowering to `2` cuts external DNS load; setting `0` breaks short Service names like `mart-sales`. |
| **CoreDNS `Corefile`** | `ConfigMap/coredns` in `kube-system` | Upstream defaults | **Critical**: Breaking the `Corefile` breaks DNS resolution for the entire cluster. |

---

## 9. Troubleshooting

### The calm method

Follow the request, from the name to the program. Stop at the first step that fails.

1. **Does the name have an address?** `nslookup <service>` in a Pod. If not: check the spelling and the namespace.
2. **Is the list full?** `kubectl get endpointslices -l kubernetes.io/service-name=<service>`. If not: compare labels.
3. **Are these Pods ready?** `kubectl get pods`. If not: it is a problem of the app, and not of the network.
4. **Does a Pod answer directly?** `curl http://<pod-ip>:<targetPort>` from another Pod. If yes, the mistake is in the Service. If it says "refused", the port is wrong.
5. **Silence?** Then something drops the packet. Look for NetworkPolicies (Lesson 0010).

You can practise Scenario 1 in your own cluster: it is Part 1 of 6.5. The others are read along.

### Scenario 1: A Service does not answer

* **What people see**: Pods in `mart-app` cannot connect to `mart-sales:8080`. Yesterday it worked.
* **Step 1. Look at the list**:
  ```bash
  kubectl get endpointslices -n mart-app -l kubernetes.io/service-name=mart-sales
  ```
  **What you should see:** If `ENDPOINTS` is `<unset>` or empty, the Service has no active backend Pods.
* **Step 2. The idea**: Empty list: the selector does not match the labels of the Pods. Full list, but no answer: the Pods are not ready, or the port is wrong.
* **Step 3. Check the idea**:
  ```bash
  kubectl describe svc mart-sales -n mart-app
  ```
  ```bash
  kubectl get pods -n mart-app --show-labels
  ```
  Check whether `Selector` matches the Pod labels and whether `READY` is `1/1` (`0/1` means readiness failed).
* **Step 4. Repair**: Correct the label in the YAML in Git. Or, if the Pods are not ready, read the log of the app (`kubectl logs deploy/mart-sales -n mart-app`).
* **What it teaches**: most "network problems" are a wrong label, a wrong port, or an app that is ill. The network itself is rarely guilty.

---

### Scenario 2 (optional): Calls to a bank are slow, and CoreDNS is very busy

This story needs the 🔎 block about `ndots` in Section 3.

* **What people see**: An app calls the address of a bank thousands of times per minute. Each call waits for DNS, and CoreDNS uses a lot of CPU.
* **Step 1. Look at the DNS settings of the Pod**:
  ```bash
  kubectl exec -n mart-app deploy/mart-pay-connector -- cat /etc/resolv.conf
  ```
  **What you should see:** `options ndots:5` with 3 search domains.
* **Step 2. The idea**: Every external domain with fewer than 5 dots triggers 3 failed internal lookups (6 total with IPv6 `AAAA`) before querying the real external domain.
* **Step 3. Check the idea**: In a `netshoot` Pod, run the following. `+search` tells `dig` to use the endings from `/etc/resolv.conf`, as an app would. `+showsearch` shows each attempt.
  ```bash
  dig +search +showsearch api.bank.example.com
  ```
  **What you should see:** several answers with `NXDOMAIN`, and then the real one.
* **Step 4. Repair**: Add `spec.dnsConfig.options` with `name: ndots`, `value: "2"` to the Deployment's Pod template in Git, so 2-dot external domains resolve directly while `mart-sales` and `mart-sales.mart-app` still resolve internally.
* **What it teaches**: "DNS is slow" may mean "we ask too many questions". Count them first.

---

### Scenario 3 (optional): Small answers arrive, big ones hang

This is a rare and famous puzzle. It is about the **MTU**, the largest packet that fits through a network. Think of a van that must drive through a low tunnel. A small car passes, and the van gets stuck. The 🔎 block "the Linux building blocks" explains it.

* **What people see**: `curl http://mart-sales:8080/healthz` returns `200 OK`, and `ping` works, but TLS handshakes or large JSON/gRPC payloads between Pods on `knode-02` and `knode-03` hang and time out.
* **Step 1. Look at the sizes**: Check interface MTU on the worker node and inside a Pod:
  ```bash
  ip link show ens34
  ```
  ```bash
  kubectl exec -n mart-app deploy/mart-sales -- ip link show eth0
  ```
  **What you should see:** If `ens34` has `mtu 1500` and VXLAN is used, Pod `eth0` should have `mtu 1450` (or lower if the physical network uses VPN/PPPoE with lower MTU).
* **Step 2. The idea**: Pod `eth0` MTU is too high for the outer VXLAN tunnel header, and ICMP "Fragmentation Needed" packets are blocked by a firewall (Path MTU blackhole).
* **Step 3. Check the idea**: From a `netshoot` Pod on `knode-02`, ping a Pod on `knode-03` with the "Do Not Fragment" bit set:
  ```bash
  ping -M do -s 1422 -c 3 10.0.2.42
  ```
  (`1422` data + `28` IP/ICMP = `1450`). If `1422` fails while `1200` succeeds, MTU mismatch is confirmed.
* **Step 4. Repair**: This concerns the whole cluster, so plan it with the team. Configure the CNI's MTU setting (e.g., Cilium Helm `tunnelProtocol` / `mtu` or Flannel/Calico MTU ConfigMap) to `physical_MTU - 50` (for VXLAN) and restart the CNI DaemonSet Pods cleanly.

---

### If you see this, look there

| What you see | What is probably behind it | Command to run |
| :--- | :--- | :--- |
| `Endpoints: <none>` | Service `selector` typo or Pods not Ready | `kubectl get pods -n <ns> --show-labels` |
| `Connection refused` to VIP | `targetPort` mismatch or app crashed | `kubectl describe svc <name> -n <ns>` |
| `Connection timed out` to VIP | NetworkPolicy drop or node-to-node CNI broken | `kubectl get networkpolicies -n <ns>` |
| `NXDOMAIN` on internal Service | Wrong namespace in DNS name or Service missing | `kubectl get svc -A \| grep <name>` |
| `hostNetwork` Pod cannot resolve `mart-sales` | Missing `dnsPolicy: ClusterFirstWithHostNet` | `kubectl get pod <name> -o yaml \| grep dnsPolicy` |
| Real client IP replaced by `10.0.0.x` | `externalTrafficPolicy: Cluster` SNAT | `kubectl describe svc <name> -n <ns>` |
| Small health checks pass, large data hangs | VXLAN/overlay MTU mismatch | `ip link show` |

---

## 10. Callouts

### ⚠️ Exam Alert

* **`port` vs. `targetPort`**: `port` is exposed on the Service VIP; `targetPort` is the container's listening port. If `targetPort` is omitted, it defaults to `port`.
* **NodePort range**: Default valid `nodePort` values are `30000–32767`.
* **`ClusterIP` cannot be `ping`ed**: `ClusterIP` is a virtual NAT rule for TCP/UDP/SCTP, not a real host interface. Always test Services with `nc -zvw3` or `curl`, never `ping`.

### 🧠 Retrieval Practice

* What is on the EndpointSlice?
* `port` or `targetPort`: which one does the caller use?
* "Refused" or "timed out": which one is a clear no, and which one is silence?

Then:

1. In your own words: why does Docker need `-p`, and why do Pods not need it to talk to each other?
2. A Pod in namespace `payments` wants to reach Service `mart-sales` in namespace `mart-app` on port `8080`. What exact URL should it use?
3. (Optional, from the 🔎 block about `ndots`.) Why does a default Pod with `ndots:5` send multiple failed DNS queries before resolving `api.github.com`?

### ⚡ Common Mistake

**Testing a Service with `ping`.** `ping` gets no answer, and people think that the network is dead. But the rules of a Service are made for certain ports, and `ping` does not use a port. Test with `curl`, or with `nc -zvw3 mart-sales 8080`.

* **For later, with `hostNetwork`** (Pods that use the network of the node itself): Pods running with `hostNetwork: true` default to the node's `/etc/resolv.conf`, so they cannot resolve `mart-sales.mart-app.svc.cluster.local` unless `ClusterFirstWithHostNet` is set.

### 📋 Key Concept

**A Service is not a program.** No process with the name `mart-sales` stands in the middle. The Service is only a wish: a name, an address and a selector. A controller turns it into a list. `kube-proxy` (or Cilium) turns the list into rules on every node. If you know this chain, you know where to look.

### 💡 Pro Tip

* **Give the port a name.** Name your container ports (`name: http`, `containerPort: 8080`) in the Deployment, and set `targetPort: http` in the Service. If the developers later move the app to port `9090`, you change only the Deployment.

### 🔬 Hands-On Exercise (in its own namespace)

Now without the shop, and with less help. You need only your `kind` cluster. **Before step 5**, write down which port you must use, and why.

1. Create a scratch namespace:
   ```bash
   kubectl create namespace svc-lab
   ```
   **What you should see:** `namespace/svc-lab created`.
2. Create a 2-replica Deployment listening on port `80`:
   ```bash
   kubectl create deployment web-demo --image=nginx:alpine --replicas=2 -n svc-lab
   ```
   **What you should see:** `deployment.apps/web-demo created`.
3. Expose it as a `ClusterIP` Service:
   ```bash
   kubectl expose deployment web-demo --port=8080 --target-port=80 -n svc-lab
   ```
   **What you should see:** `service/web-demo exposed`.
4. Verify the `EndpointSlice` has 2 ready Pod IPs:
   ```bash
   kubectl get endpointslices -n svc-lab -l kubernetes.io/service-name=web-demo -o wide
   ```
   **What you should see:** 2 Pod IPs listed under `ENDPOINTS` on port `80`.
5. Test DNS and HTTP from a one-shot Pod:
   ```bash
   kubectl run probe --rm -it --restart=Never --image=curlimages/curl -n svc-lab -- curl -sS -I http://web-demo:8080
   ```
   **What you should see:** `HTTP/1.1 200 OK` from nginx. (`-s` hides the progress display and `-S` still shows errors. `-I` asks only for the headers.)
6. Clean up everything cleanly:
   ```bash
   kubectl delete namespace svc-lab
   ```
   **What you should see:** `namespace "svc-lab" deleted`.

**One step further:** before you clean up, scale `web-demo` to `0` and repeat step 5. Which error do you get? Explain it with the table in Section 3.6.

---

## 11. Cheat Sheet

| Task | Human Command |
| :--- | :--- |
| List Services with selectors | `kubectl get svc -n <ns> -o wide` |
| Check active backend Pod IPs | `kubectl get endpointslices -n <ns> -l kubernetes.io/service-name=<svc>` |
| Inspect Service details & events | `kubectl describe svc <svc> -n <ns>` |
| Check Pod labels against selector | `kubectl get pods -n <ns> --show-labels` |
| Launch interactive network debug Pod | `kubectl run netshoot --rm -it --restart=Never --image=nicolaka/netshoot -n <ns> -- /bin/bash` |
| Test DNS lookup inside Pod | `nslookup <svc>.<ns>.svc.cluster.local` |
| Test TCP port through Service | `nc -zvw3 <svc> <port>` |
| Forward local laptop port to Service | `kubectl port-forward svc/<svc> 8080:<port> -n <ns>` |
| Check CoreDNS Pods | `kubectl get pods -n kube-system -l k8s-app=kube-dns` |
| Check `iptables` Service NAT rules | `sudo iptables -t nat -S \| grep <svc>` |
| Check `nftables` Service NAT rules | `sudo nft list table ip kube-proxy \| grep <svc>` |

---

## 12. Exercises

### A. Knowledge check

**Warm-up**

* W1. Put in the right order: *the node picks a Pod*, *the app asks CoreDNS*, *the Pod answers*, *the app calls the Service address*.
* W2. An app in the namespace `test` wants to call the Service `web` in `net-lab`. What is the shortest name that works?
* W3. Match the errors *could not resolve host*, *connection refused*, *timed out* with the causes *firewall*, *wrong name*, *wrong port*.

**Main questions**

1. **Why** does a Kubernetes `ClusterIP` never show up when you run `ip addr` on a worker node?
2. (Optional, from the 🔎 block "more about lists and policies".) **Why** did Kubernetes replace single `Endpoints` objects with `EndpointSlices` (GA in v1.21) for large Services?
3. **Why** can setting `externalTrafficPolicy: Local` break traffic even though it fixes the SNAT client-IP problem?

**Extra questions for 3.8 to 3.12**

4. A team uses DNS round robin for three machines. One machine is broken. Why do some customers still get errors after an hour?
5. Your status page uses the same DNS provider as your shop. Why is this a bad idea?
6. A log shows the same caller address for every request. The service stands behind a reverse proxy. What is the reason, and where is the real address?
7. Private data to a partner sometimes travels through the VPN and sometimes over the open internet. Both ways "work". Why is this worse than a connection that never works?
8. A database address moves from machine A to machine B. What does the calling program notice?

### B. Predict the output

Write down your guess first.

1. You create `Service/api` with `port: 80`, `targetPort: 8080`, `selector: {app: api}`. Two Pods exist with labels `app: api, env: prod`, but one Pod is failing its `readinessProbe`. How many addresses does the line `Endpoints:` in `kubectl describe service api` show? And how many does `kubectl get endpointslices` show?
2. (Optional, from the 🔎 block about `ndots`.) An app in the namespace `mart-app` calls `google.com`. How many DNS questions are asked for IPv4, and in which order?

### C. Read the YAML

```yaml
apiVersion: v1
kind: Service
metadata:
  name: store-pg-read
  namespace: mart-app
spec:
  type: ClusterIP
  internalTrafficPolicy: Local
  selector:
    cnpg.io/cluster: store-pg
    role: replica
  ports:
  - name: postgres
    port: 5432
    targetPort: 5432
```
1. Can an external laptop connect directly to `store-pg-read` without `port-forward`? Why or why not?
2. Which Pods receive traffic from this Service?
3. (Optional, from the 🔎 block "more about lists and policies".) What happens if `mart-sales` runs on `knode-02` and calls `store-pg-read:5432`, when `store-pg-2` (the only replica) runs on `knode-04`?

### D. Troubleshooting scenario

After deploying a new Service `mart-audit` in namespace `mart-app`, `mart-banking` logs `dial tcp 10.96.18.44:8080: connect: connection refused`. However, `nslookup mart-audit` works and returns `10.96.18.44`.

* **Hint 1:** Notice the error is `connection refused`, **not** `no such host` and **not** `timed out`. That means DNS worked and packets reached something.
* **Hint 2:** Compare the Service's `targetPort` with what the `mart-audit` container actually listens on, and check whether `EndpointSlice` is empty.
* **Question:** What are the two most likely root causes, and which two commands confirm which one it is?

### E. Practical challenge

Write a YAML manifest for a **Headless Service** named `nats-cluster` in namespace `nats-system` that selects Pods with `app: nats`, exposes port `6222` (`cluster`), and includes `publishNotReadyAddresses: true` so NATS nodes can discover each other during startup before readiness passes. Section 7.2 helps you. (Optional: also write the few lines for a Pod that set `ndots` to `"2"`.)

### F. Competency checklist

**Enough to continue with Lesson 0010:**

- [ ] Explain why Pods need a Service in front of them.
- [ ] Call a Service in the same namespace, and in another one.
- [ ] Say what `port`, `targetPort` and `selector` do.
- [ ] Look at the list behind a Service, and explain why it can be empty.
- [ ] Say what "could not resolve", "refused" and "timed out" tell you.

**For your second read (with the 🔎 blocks):**

- [ ] Explain `netns`, `veth`, Linux bridge, routing, MTU, SNAT, and DNAT in plain English.
- [ ] Trace a packet from Pod A to Pod B (same node and cross-node) and from a Pod to a `ClusterIP` Service.
- [ ] Compare `ClusterIP`, `NodePort`, `LoadBalancer`, `ExternalName`, and Headless Services.
- [ ] Explain how `EndpointSlices`, `kube-proxy` (`iptables` / `nftables` / `IPVS`), and Cilium eBPF route Service traffic.
- [ ] Diagnose `<none>` endpoints, `ndots:5` DNS storms, SNAT client-IP loss, and VXLAN MTU blackholes.

---

### Answer key for exercises A–E

* **W1**: The app asks CoreDNS. The app calls the Service address. The node picks a Pod. The Pod answers.
* **W2**: `http://web.net-lab`
* **W3**: Could not resolve host: wrong name. Connection refused: wrong port. Timed out: firewall.

#### A. Knowledge check
1. Because `ClusterIP` is a **virtual IP** implemented as kernel routing/NAT rules (`iptables`, `nftables`, `IPVS`, or eBPF maps) by `kube-proxy` or Cilium, not bound to any physical or virtual interface.
2. A single `Endpoints` object stored every Pod IP in one `etcd` key, forcing every node to download the whole giant list whenever a single Pod changed. `EndpointSlices` split endpoints into chunks of up to 100 IPs so updates are small and fast.
3. Under `externalTrafficPolicy: Local`, a node only delivers traffic to Pods running locally on that same node. If an external load balancer or L2 VIP sends traffic to a node with no ready local Pod, that node drops the packet.

4. The DNS server does not know that the machine is broken, and continues to give out its address. Many programs also keep an old answer for a long time.
5. If the provider fails, the shop *and* the page that should inform the customers disappear together.
6. The proxy makes the second connection, so the service sees the proxy's address. The real one is in the header `X-Forwarded-For`, if your own proxy writes it.
7. Nobody notices the wrong way, because there is no error. A connection that never works is found in the first test.
8. Open connections break, and unfinished transactions are lost. The program must connect again, and repeat only what is safe to repeat.

#### B. Predict the output
1. `describe service` shows **one** address with port 8080: only the ready Pod. `get endpointslices` shows **two**. The second one is marked with `ready: false` inside the object, and gets no requests. The extra label `env: prod` does not matter.
2. **4 IPv4 queries** in order:
   1. `google.com.mart-app.svc.cluster.local` (`NXDOMAIN`)
   2. `google.com.svc.cluster.local` (`NXDOMAIN`)
   3. `google.com.cluster.local` (`NXDOMAIN`)
   4. `google.com.` (resolved!)
   *(Double that to 8 if the client queries both `A` and `AAAA` records.)*

#### C. Read the YAML
1. **No.** `type: ClusterIP` allocates an internal-only VIP reachable only inside the cluster.
2. Only Pods in namespace `mart-app` that have **both** labels `cnpg.io/cluster: store-pg` AND `role: replica` AND are passing readiness probes.
3. **The connection fails!** Because `internalTrafficPolicy: Local` restricts traffic from `knode-02` to replicas running on `knode-02` only; it will not forward across nodes to `knode-04`.

#### D. Troubleshooting scenario
* **The two likely causes:** (1) No Pod is ready, or the list is empty because of a wrong label. Then the node itself refuses the call. (Some network plug-ins drop it instead, and you see a timeout.) (2) The list is full, but `targetPort` is wrong. For example, it says `8080`, and the program listens at `8000`. Then the Pod refuses the call.
* **How to find out which one it is:**
  1. `kubectl get endpointslices -n mart-app -l kubernetes.io/service-name=mart-audit -o wide` (checks if Pod IPs exist and what port is targeted).
  2. `kubectl describe pod -n mart-app -l app=mart-audit` (checks whether the Pods are ready, and which port they name. The log of the app shows the port where it really listens).

#### E. Practical challenge
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nats-cluster
  namespace: nats-system
spec:
  clusterIP: None
  publishNotReadyAddresses: true
  selector:
    app: nats
  ports:
  - name: cluster
    port: 6222
    targetPort: 6222
```
Pod `dnsConfig` snippet:
```yaml
spec:
  dnsConfig:
    options:
    - name: ndots
      value: "2"
```

### Quiz with answers

Cover the answers with your hand. Choose first, then read.

**Question 1:** A developer creates a Service with `selector: { app: mart-api }`. Two Pods exist in the same namespace with `labels: { app: mart-api, version: v1 }`, and a third Pod exists with `labels: { app: mart-api, version: v2 }`. All three are Ready. How many Pod IPs appear in the Service's `EndpointSlice`?
* A) 0
* B) 1
* C) 2
* D) 3

**Correct Answer: D**
* **Why D is right:** Kubernetes label selectors use subset matching. Every Pod containing `app: mart-api` matches, even if it has extra labels like `version: v1` or `version: v2`.
* **Why A is wrong:** Only a missing label or label mismatch produces 0 endpoints.
* **Why B is wrong:** There is no rule picking only one Pod per version.
* **Why C is wrong:** The selector does not filter on `version: v1`, so the `v2` Pod matches too.

**Question 2:** Access logs on `mart-panel` show every user request arriving from `10.0.0.200` instead of real client IPs. Which Service setting stops cross-node SNAT so the real client IP reaches the edge Pod?
* A) `spec.type: ClusterIP`
* B) `spec.externalTrafficPolicy: Local`
* C) `spec.sessionAffinity: ClientIP`
* D) `spec.internalTrafficPolicy: Local`

**Correct Answer: B**
* **Why B is right:** `externalTrafficPolicy: Local` prevents the receiving node from forwarding external packets across nodes with SNAT, keeping the original client source IP intact.
* **Why A is wrong:** `ClusterIP` blocks external traffic completely; it does not fix external client IPs.
* **Why C is wrong:** `sessionAffinity: ClientIP` only makes connections stick to one Pod; it does not stop SNAT.
* **Why D is wrong:** `internalTrafficPolicy: Local` applies only to internal Pod-to-Service calls, not external `LoadBalancer`/`NodePort` traffic.

**Question 3** (optional, from the 🔎 block about `ndots`): A Pod in namespace `mart-app` runs `curl https://api.external.com`. CoreDNS logs show queries for `api.external.com.mart-app.svc.cluster.local` before the real query succeeds. Why does this happen, and what fixes it cleanly?
* A) CoreDNS is misconfigured; delete the `kubernetes` plugin from `Corefile`.
* B) `/etc/resolv.conf` has `ndots:5`; add `dnsConfig` with `ndots: "2"` (or use a trailing dot) on the Pod.
* C) The Pod lacks `dnsPolicy: ClusterFirstWithHostNet`; enable `hostNetwork: true`.
* D) The Service needs `clusterIP: None`; change it to a Headless Service.

**Correct Answer: B**
* **Why B is right:** `api.external.com` has 2 dots, which is less than `ndots:5`, so the OS tries all 3 search domains first. Setting `ndots: "2"` in `dnsConfig` (or adding a trailing dot `api.external.com.`) makes 2-dot external domains resolve directly.
* **Why A is wrong:** Deleting the `kubernetes` plugin from CoreDNS would break all internal cluster Service discovery.
* **Why C is wrong:** `ClusterFirstWithHostNet` is only for Pods using `hostNetwork: true`; enabling `hostNetwork` exposes the host network and does not change `ndots:5`.
* **Why D is wrong:** Headless Services are for internal StatefulSets; they have nothing to do with external DNS search paths.

---

## Where to go next

Continue with **Lesson 0010: CNI, Ingress, Gateway API, NetworkPolicies & Service Mesh**. There you learn who builds the Pod network, how customers come in, and how to forbid calls that should not happen.

Lesson 0017 teaches `curl` from the first step.

## Further reading

* **The Kubernetes Book** (Nigel Poulton) — Chapter 7 for Services, and Chapter 10 for names and DNS.
* **Kubernetes: Up and Running**, 2nd edition — Chapter 7, "Service Discovery". It is from 2019 and still talks about `Endpoints` instead of EndpointSlices.
* **Release It!**, 2nd edition (Michael T. Nygard) — Chapter 7 for machines with several networks, and Chapter 9, "Interconnect", for DNS, load balancers, discovery and moving addresses.
* **Fundamentals of DevOps and Software Delivery** (free online, gruntwork.io) — Part 7, about networks in general.
* The official documentation at kubernetes.io: "Service" and "DNS for Services and Pods".
