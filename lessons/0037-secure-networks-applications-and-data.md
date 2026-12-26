# Lesson 0037: Secure Networks, Applications and Data

> A house has a fence, a door, a safe and a dog. None of them is perfect. Together they are quite good. This lesson shows the fences, doors and safes of computer systems. You will hide a server in a private network, sign a file, look inside a certificate, and break a small program of your own to see how the attack works.

## Before you start

**After this lesson you will be able to:**

- Name the three things that security protects, and say which tool protects which one.
- Draw a private network with one guarded entrance, and say what belongs where.
- Explain VPN, bastion host and zero trust in plain words.
- Tell encryption, hashing and signing apart, and choose the right one.
- Explain what happens when a browser shows the little lock (TLS).
- Decide where passwords and keys should live.
- Recognise the most common attacks on web programs, and name the defence.

**Read these lessons first:**

- Lesson 0002: IP addresses, ports, DNS, SSH and HTTP.
- Lesson 0003: Docker, for one part of the lab.
- Lesson 0011: users, roles and Secrets in Kubernetes. This lesson is about everything around the cluster.
- Lesson 0010 helps: NetworkPolicy and Ingress.

**A plan for several sittings**

| Sitting | Read | Then do |
| :--- | :--- | :--- |
| First | Sections 1 and 2, then 3.1 to 3.4 | 6.1 and 6.2: a network without a door |
| Second | 3.5 to 3.7 | 6.3: your own SSH key |
| Third | 3.8 to 3.10 | 6.4 to 6.7: lock, sign, and look into a certificate |
| Fourth | 3.11 to 3.13 | 6.8: store a password in the right way |
| Fifth | 3.14 and 3.15 | 6.9: attack your own program |
| Sixth | 3.16 to 3.18, and Sections 4, 5 and 7 to 9 | The exercises, then 6.11 |

**A word about honesty.** You will learn how attacks work, because you cannot stop what you do not understand. Try them only on your own programs. Attacking systems of other people is a crime in most countries, also "only to test". Companies hire people for such tests, with a written contract.

**New words in this lesson**

| Word | Plain meaning |
| :--- | :--- |
| Attack surface | Everything that a stranger can reach: addresses, ports, forms |
| Defence in depth | Several layers of protection, one behind the other |
| Least privilege | Each person and program gets only the rights that it needs |
| Firewall | A guard that allows or refuses connections by rules |
| VPC | Virtual Private Cloud: your own closed network at a cloud provider |
| Subnet | A part of a network, with its own range of addresses |
| NAT | Network Address Translation: many machines go out through one address |
| Bastion host | The one guarded machine through which administrators enter |
| VPN | Virtual Private Network: a protected tunnel into a private network |
| Zero trust | Nobody is trusted because of the place where they are |
| MFA | Multi-Factor Authentication: a password and a second proof, such as a key or a phone |
| Encryption | Making data unreadable for everybody without the key |
| Hash | A short fingerprint of data. There is no way back |
| Signature | A proof that the data comes from the owner of a key, and is unchanged |
| TLS | Transport Layer Security: the protection behind the `s` in `https` |
| Certificate | A public key with a name, signed by somebody whom others trust |
| CA | Certificate Authority: an organisation that signs certificates |
| KMS | Key Management Service: a guarded place that uses keys for you and never gives them away |
| Injection | An attack: input from a user is run as a command |
| Session | The time between login and logout, remembered with an ID |
| CVE | A public number for a known security hole |

---

## 1. What Is It?

### The problem in daily life

Think of a small hotel. The front door is open for everybody, because guests must come in. The rooms have keys. The cash is in a safe. Behind the reception is a door with a sign: "Staff only".

Now a man in work clothes walks in. He says that he must check the heating. Nobody has seen him before. Nobody asks. Ten minutes later he stands in the office, next to the guest list and the spare keys.

The hotel had locks. It lost because everybody inside was trusted.

### In computers

A company network is such a hotel. The website must be open to everybody. The database must not be. Between the two there are networks, programs, people and passwords, and each of them can be the weak place.

**Security** means three things here:

- **Secure networks**: who can *reach* a machine?
- **Secure applications**: what can a stranger *do* with the program that must be reachable?
- **Secure data**: what does a thief *get*, if all the rest fails?

```text
stranger ──► [ network ] ──► [ application ] ──► [ data ]
              who may          what may           is it readable
              knock?           you ask?           without the key?
```

**In words**: a request passes three guards. The first decides whether it may knock at all. The second checks what the visitor wants. The third is the last hope: even a stolen disk should be useless.

---

## 2. Why Do We Use It?

**An attack costs more than the stolen data.** There is fraud, extortion, repair work, lawyers, fines, and lost trust. Sometimes it stops real life. Hospitals had to send patients away, because their computers were locked by criminals.

**Attackers do not only take. They also put things in.** A false delivery paper sends a truck to the wrong place. A false employee gets a real salary. So protect *writing* as carefully as reading. And data that looks harmless can have value: a list of deliveries tells a thief where the truck is.

**Most attacks are boring.** You may think: "We are small, nobody is interested in us." But most attacks are not aimed at anyone. A robot visits every address on the internet and tries hundreds of old, known holes. A new server with an open port is usually found within hours, often within minutes.

**Many tools begin open.** You install a database, and it accepts everybody. You start a server, and all ports are reachable. In the first labs of this book, that was comfortable. In real life it means that one forgotten setting is enough.

There is a better idea, and it comes from lifts. In the old days, a lift fell when the rope broke. Then an engineer built one in which strong hooks always want to grip the wall. Only the pull of the rope holds them back. If the rope breaks, the lift stops by itself. The *safe* state is the normal state. This is called **secure by default**: everything is closed, until somebody opens it on purpose.

**Security cannot be added at the end.** It belongs in every decision, like the brakes in a car. A security team helps, but it does not take your own part away from you.

### How much is enough?

Security costs time and comfort. A flower shop does not need the vault of a bank. Ask two questions: what would really hurt us, and what is cheap to do? Section 5 gives you an order.

One rule is always true: **the secure way must also be the easy way.** If a company demands a new password with twelve special rules every month, people write it on a note next to the screen. The rule was strict, and the result is worse.

---

## 3. How Does It Work?

### 3.1 Three aims and two questions

Lena sends a letter to her bank. Three things can go wrong on the way. Somebody reads it. Somebody changes the amount. Or somebody else writes a letter in her name. So we want three things:

| Aim | Question | Technical name |
| :--- | :--- | :--- |
| Secret | Can only the right person read it? | **Confidentiality** |
| Unchanged | Is it still what was written? | **Integrity** |
| Genuine | Does it really come from Lena? | **Authenticity** |

These three are different. A message can be secret and still be changed. A message can be genuine and still be read by everybody, like a signed poster on a wall.

When a person or a program arrives, there are two questions, always in this order:

1. **Who are you?** This is **authentication**. You show a password, a key or a certificate.
2. **What may you do?** This is **authorisation**. A known person is not allowed to do everything.

Lesson 0011 showed both for Kubernetes. They are the same everywhere.

### 3.2 Many layers

No layer is perfect. So we use several, one behind the other. A castle has water around it, then a wall, then a gate, then guards, then a tower. This is **defence in depth**.

There is a good test for your own system. Ask: "Can the mistake of *one* person open everything?" If yes, the person is not the problem. The design is. People make mistakes every week. So there must always be a second layer.

Three ideas make every layer stronger:

- **A small attack surface.** What is not reachable cannot be attacked. Close ports that nobody uses. Remove sample programs. Put admin pages on a separate network. Let a program listen only on the address where it is needed.
- **Least privilege.** Give each person and each program only the rights that they need. Never run a service as `root`. Give each program its own user or container. Then a thief who takes over one program gets one room, and not the house. If somebody did get `root`, no cleaning helps. Install the machine again.
- **No default passwords.** Thousands of databases were once emptied and held for ransom, because they were installed, reachable from the internet, and had no password. Other things arrive with a password from the factory: a router, a small computer, a ready-made program. Everybody can read this password in the manual, thieves too. Change it before you do anything else. Installing is the first step, not the last. Be careful with ready-made images, too.

> #### 🔎 Going deeper (optional, skip on first read)
>
> - On Linux, ports below 1024 traditionally need special rights. A program does not need them for that. It can listen on 8080, and a load balancer in front listens on 443.
> - Newer systems let a *program* begin without any rights. It must ask for each one: files, network, camera. You know this from your phone. Some newer tools for servers and desktop programs work in the same way.
> - Two safe parts can be unsafe together. For example, a safe upload function plus a safe file server can hand out dangerous files. So look at the whole system from time to time.

### 3.3 A private network

**The problem.** Your shop has a web server and a database. Both have an address. If both addresses are public, the whole world can knock at your database.

**The idea.** Put everything into a private network. Give only *one* thing a public address: the entrance.

From Lesson 0002 you know private addresses. Here is how networks grow together:

- A **switch** connects computers in one room or one network.
- A **router** connects networks with each other, and sends each packet the right way.
- The **internet** is a very large number of networks, connected by routers.

A private network is therefore a network whose router does not let strangers in. In a cloud you do not buy a switch. You describe the network, and software builds it. This is a **VPC** (Virtual Private Cloud). A cloud account usually comes with a default network for trying things out. For production, make your own.

**Subnets.** You divide the network into parts, called **subnets**. Each gets a range of addresses. The range is written in CIDR form (Lesson 0002). `10.20.1.0/24` means: the first 24 bits are fixed, so there are 256 addresses, from `10.20.1.0` to `10.20.1.255`. And `0.0.0.0/0` means *every address in the world*. When you see it in a firewall rule for incoming traffic, stop and think.

```mermaid
flowchart LR
    U["Customer"] --> LB
    subgraph VPC["Private network (VPC)"]
      subgraph Pub["Public subnet"]
        LB["Load balancer"]
        NAT["NAT gateway"]
      end
      subgraph App["Private subnet: programs"]
        S1["shop-api"]
        S2["shop-api"]
      end
      subgraph Data["Private subnet: data"]
        DB[("Database")]
      end
    end
    LB --> S1
    LB --> S2
    S1 --> DB
    S2 --> DB
    S1 --> NAT
    NAT --> W["Internet: updates, payment provider"]
```

**In words**: the customer reaches only the load balancer. It stands in the public subnet. The load balancer calls the programs in the first private subnet. The programs call the database in the second one. If a program must reach the internet, it goes out through the NAT gateway. No arrow goes from the internet to a program or to the database.

In real life, each kind of subnet exists two or three times, in different buildings of the provider. So the fire in one building does not stop the shop.

The small part for the few open machines has an old name: **DMZ** (demilitarised zone).

What makes a subnet public or private? The **route table**. This is a list that says: "for this destination, go this way". If several rows match, the most exact one wins. A public subnet has a row that sends `0.0.0.0/0` to the **internet gateway**, the door to the internet. A private subnet has no such row.

**Firewalls.** A firewall checks each connection against rules: from where, to which port. You can place it in front of a whole subnet, or in front of a single machine. (In AWS, the first is called a *network ACL*, and the second a *security group*.)

Look at what each one does before you write any rule. The firewall of a single machine usually blocks everything from outside at first. The one for a subnet often lets everything through at first. Good rules name other groups and not addresses: "the database accepts port 5432 only from the programs". Kubernetes has its own firewall between Pods, the NetworkPolicy (Lesson 0010).

**What do you gain?** One more layer. Different kinds of work are separated. And you have a few points where you can see and control the traffic. There are two directions, and people use the points of a compass:

- **North-south**: traffic into and out of the network.
- **East-west**: traffic between your own machines. It is usually much more, and it is often forgotten.

Clouds can write a record of all connections, called **flow logs**. After a break-in, they show who talked to whom.

👉 **Now try 6.1 and 6.2.**

### 3.4 The way out needs a guard, too

Coming in is one direction. Your servers also go *out*: for updates, or to call the payment provider.

**NAT** (network address translation) lets many private machines share one public address. An answer can come back, but nobody outside can start a connection. Your router at home does the same.

**A forward proxy** goes further. It stands between your machines and the internet and allows only a list of known targets. Why is this useful? Imagine a thief who has taken over a program. Now the thief must bring the data out. If the machine may talk only to the update server and the payment provider, this becomes difficult.

(The reverse proxy from Lesson 0009 looks similar. It stands in front of *your servers* and receives the customers. The forward proxy stands in front of *your own machines* when they go out.)

### 3.5 From castle to zero trust

For many years, companies built a strong wall and trusted everything inside. This is called **castle and moat**. A moat is the water around a castle.

The problem: one hole is enough. A stolen laptop, one employee who opens a bad attachment, or one old test server. Then the thief is inside, and nobody asks questions any more. Thieves often stay unnoticed for weeks or months.

**Zero trust** turns this around. **The place does not count.** A request from the office is treated like a request from a café. For each request:

1. The *person* or program proves who it is, if possible with MFA.
2. The *device* is known, updated and encrypted.
3. The connection is encrypted, also inside.
4. A rule allows exactly this action, and nothing more. The rule can also look at the country, the time of day, or how often somebody asks.
5. Everything is logged and watched. If something looks strange, the access ends.

An IP address is not a proof. It can be shared, and it can be taken over. Between programs, certificates do this work: both sides show one. This is **mutual TLS**, and a service mesh (Lesson 0010) can do it for you.

Google described its own way under the name *BeyondCorp*. Employees there open internal tools through an **access proxy**: a front door on the normal internet that checks the person and the device for each request. No VPN is needed. The wall is no longer around the company. It is around each single program.

**Is this for you?** Complete zero trust is years of work. But the first steps are cheap, and they bring the most:

- **Single sign-on** (SSO): one account per person, in one place, for all tools. When somebody leaves, you close one account.
- **MFA** for everybody. The best second proof is a hardware key or a *passkey*, because a false website cannot steal it. A code by SMS is weaker, but better than nothing.
- A list of all company devices.
- Encryption and login also for internal pages.

### 3.6 How do administrators get in?

The servers are in a private network. Now you want to look at one. There are several ways.

**A bastion host.** This is one guarded machine at the edge of the network, also called a jump host. Only it can be reached from outside, and only with a strong login. From there you go on. All other servers refuse SSH from the internet. So you have to guard and log one door, instead of fifty.

**SSH with a key pair.** SSH (Lesson 0002) gives you a terminal on another machine, through an encrypted connection. Use keys, not passwords. A key pair has two halves:

- The **private key** stays on your laptop. Never send it to anybody, and never copy it to a server. Protect it with a **passphrase**. Then a stolen file alone is worth nothing.
- The **public key** goes to the server. It is added as a line in the file `~/.ssh/authorized_keys`. You can show it to the whole world.

SSH is strict about file rights: if other users can read your private key, it refuses to use it.

**The question at the first connection.** SSH shows a **fingerprint** of the server and asks if you know it. Most people type `yes` without looking. Better: compare it with a value that a colleague or the provider gives you. If SSH later says that the fingerprint has *changed*, stop. Perhaps the server was installed again. Perhaps somebody stands in between. Ask before you go on.

**Jumping without leaving your key behind.** With `ssh -J bastion server`, your laptop opens the second connection *through* the bastion. Your private key never touches it. Section 7.2 shows how to save this.

Old guides use `ssh -A` instead. It lends your key to the bastion while you are connected, and an intruder there could use it. So prefer `-J`. If you do not want to type the passphrase each time, the helper `ssh-agent` remembers the open key until you log out.

SSH can also carry other connections: with **port forwarding** you reach a private web page or a database as if it were on your laptop.

**The difficulty with many servers.** Twenty people times a hundred servers makes two thousand entries. Who removes the key when Omid leaves? So larger companies use short-lived access. You log in with SSO and get a certificate that works for some hours. Tools such as Teleport do this, and the clouds have their own versions. They also write down who did what.

**RDP** (Remote Desktop Protocol) shows the desktop of a Windows server. Never open it to the internet. It is one of the favourite targets of criminals. Put it behind a VPN or a gateway.

**A VPN** puts your device into the private network, through an encrypted tunnel. It has three common uses:

| Use | Example |
| :--- | :--- |
| A person reaches the company network | Working from home |
| Two networks become one ("site to site") | The office and the cloud |
| A person hides their traffic from the local network | Reading mail in a hotel |

In a good VPN, both sides prove who they are, usually with certificates or keys. With a **full tunnel**, *all* traffic goes through the company, also your music. With a **split tunnel**, only the traffic for company addresses does. The first gives more control. The second is faster. For site to site, both routers need a row in their route tables that says which addresses are on the other side.

A VPN is still castle and moat: once you are in, you are in. So combine it with the ideas of 3.5.

👉 **Now try 6.3.**

### 3.7 In the cloud: accounts are walls

> This part is for reading. You do not need a cloud account.

In a cloud, one more thing must be protected: the account itself. Whoever controls it can delete everything, including the backups.

**Several accounts instead of one.** Inside one account, it is hard to separate rights cleanly. Between two accounts, *nothing* is shared from the beginning. So many companies use one account per environment, and sometimes per team. A mistake in the test account cannot delete production. A thief who gets into the test account is still outside production. You also see the cost of each, and you can look at the log of each one alone.

There is a small extra gift. You log in to each account separately. So it is harder to believe that you are in test when you are really in production.

Separate Terraform state (Lesson 0026) is not enough. It separates the *files*, but not the networks.

Common special accounts are:

- One **main** account that only manages the others and pays the bill. Nothing runs there.
- One for **logs**. The other accounts may write there, but not delete. So a thief cannot remove the traces.
- One for the **security** team, which may look into all others.

**The first user** of an account, often called *root*, can do everything. Give it a long password and MFA, and lock it away. Do not use it for daily work.

**One person, one user, many roles.** Do not create Lena five times in five accounts. Lena has one user, and *takes a role* in the account where she works, like putting on a uniform. A role for another account needs a yes on both sides. The target account says "people from there may take this role". And Lena's own account says "Lena may do this".

**Programs take roles, too.** A server can ask a special address inside the cloud, the **metadata address**, and gets short-lived login data. This is better than a saved key. But there is a danger. If an attacker can make your program open any address, it can open this one as well, and read out the login data. So use the newer, protected version of the service (in AWS: *IMDSv2*), and block the address for programs that do not need it. Give the role few rights.

### 3.8 Encryption: locks and keys

**Encryption** turns readable text into nonsense. Only somebody with the right key can turn it back.

Three rules come before all details:

1. **Never invent your own method.** You will not see its mistakes. Use old methods that thousands of experts have tried to break, in a well-known library.
2. **Only the key must be secret.** A good method stays safe even if the attacker knows exactly how it works. "Nobody knows how we do it" is not protection.
3. **The key must be random and long.** Breaking a good method is not impossible. It would take far longer than the age of the universe. This is true only if the key is really random. Let a computer make it. People choose birthdays and names, and such things can be guessed.

There are two families.

**One key for both directions (symmetric).** The same key locks and unlocks, as at your front door. It is very fast. Today's good names are **AES-GCM** and **ChaCha20-Poly1305**. Both also notice if somebody has changed the data. The problem: how do you give the key to a person on the other side of the world? If you can send the key safely, you could send the message in the same way.

**Two keys (asymmetric).** Everybody can have your *public* key. It can only lock. Your *private* key opens. Think of an open padlock that you send to a friend. The friend puts a letter in a box and closes the lock. Now nobody can open it except you, because the key never left your house. Common names are **RSA** and **elliptic curves**. This solves the problem of the key. But it is slow, and works only for small pieces of data.

**Both together (hybrid).** So real systems combine them. The two sides use key pairs to agree on a fresh, random key. This **session key** then encrypts the real data, quickly. When the talk is over, both forget it. That gives a bonus: if somebody steals the private key next year, the recorded talks of today still cannot be read. This is called **forward secrecy**.

👉 **Now try 6.4.**

### 3.9 Fingerprints and signatures

**A hash** is a fingerprint of data. You put in one word or a whole film, and you always get a value of the same length. A small change gives a completely different value. And there is no way back from the fingerprint to the data.

Good methods are **SHA-256** (from the family SHA-2) and **SHA-3**. The old ones, **MD5** and **SHA-1**, are broken: people can make two different files with the same fingerprint. Do not use them for security.

*What is it good for?* You download a program. The makers publish the fingerprint on their page. You calculate it yourself. If both are equal, the file is complete and unchanged. (This helps only if the page itself is genuine.)

**A MAC** (message authentication code) is a fingerprint with a secret mixed in. Without the secret, nobody can calculate it. **HMAC** is the common way to do it. A website uses it, for example, for a cookie: it writes "user 42" and adds the MAC. If the visitor changes 42 to 43, the MAC no longer fits.

**A digital signature** uses a key pair, the other way round. The *private* key signs, and the *public* key checks. Everybody can check, but only one person can sign. This gives you "unchanged" and "genuine" together. You meet signatures in Git commits (Lesson 0021), in software packages, in container images, and in certificates.

| | Needs | Tells you |
| :--- | :--- | :--- |
| Hash | Nothing | "This is the same data" |
| MAC | One shared secret | "Unchanged, and made by one of us" |
| Signature | A key pair | "Unchanged, and made by the owner of this key" |

⚠️ None of the three hides anything. For hiding you need encryption.

👉 **Now try 6.5 and 6.6.**

### 3.10 TLS: the little lock in the browser

You sit in a café and open your bank. Between you and the bank are the Wi-Fi of the café, your provider and many routers. Any of them could read along, or even pretend to be the bank. This attack is called **man in the middle**.

**TLS** (Transport Layer Security) protects the connection. `https` is HTTP inside TLS. Its older name was SSL, and many people still say it. Use version 1.3, or 1.2 if you must. Switch off everything older.

At the beginning, both sides shake hands. This is the **handshake**, in three steps:

1. **Agree.** "I speak these versions and methods." "Good, we take this one."
2. **Exchange a key.** Both sides work out a fresh session key (3.8).
3. **Prove.** The server shows its certificate, and signs a part of this talk with its private key. So it proves that it really owns the certificate.

After that, everything is encrypted with the fast method. The packets are numbered, so nobody can repeat or remove one without being noticed.

**Why do you believe the certificate?** A **certificate** says: "This public key belongs to `shop.example.com`." Anybody could write that. So a **certificate authority** (CA) signs it. Your computer contains a list of CAs that it trusts, the **root** certificates. Roots are very valuable, and their keys stay offline in a safe. So a root signs an **intermediate** certificate, and that one signs yours.

```text
Root CA             (in the list on your computer)
   └─ signs ─► Intermediate CA
                    └─ signs ─► shop.example.com   (on the server)
```

**In words**: your browser begins at the bottom and follows the signatures up. If it ends at a root that it knows, the chain is good. The server must send its own certificate *and* the intermediate one. A forgotten intermediate certificate is a very common mistake: it works in one browser, and fails in `curl`.

**How do you get a certificate?**

1. You make a key pair. The private key stays on your server.
2. You send a request with the public key and the name (a **CSR**, certificate signing request).
3. The CA wants a proof that the name is yours. Usually it gives you a random text. You put it on your web server, or into the DNS as a `TXT` entry. Only the owner of the domain can do that.
4. The CA signs, and you install the certificate.

**Let's Encrypt** does this for free, and tools such as *certbot* or *cert-manager* do all four steps for you. They speak a common language called **ACME**. Clouds offer free certificates for their own load balancers. You can also buy certificates.

**Certificates end.** An expired one stops your site as surely as a broken server. The allowed time is becoming shorter step by step. Since March 2026 it is at most 200 days. From March 2027 it is 100 days, and from March 2029 only 47 days. (The browser makers and the companies that sell certificates decided this together in 2025.) So automatic renewal is no longer a luxury. Add an alert for "ends in less than 14 days" (Lesson 0034), because the automatic part can fail quietly.

**A private CA.** For names inside your company, you can be your own CA. Then your own machines must trust your root. (Root lists change. Keep them current, also in old containers, or good certificates suddenly look bad.) This is common for mutual TLS between programs. Kubernetes does it, too: `kubeadm` creates a CA for the cluster (Lesson 0011).

**Tell the browser to insist.** The first visit might still use plain `http`. With the header `Strict-Transport-Security` (**HSTS**) your site says: "From now on, only `https`." The browser remembers it, and nobody can push it back.

👉 **Now try 6.7.**

### 3.11 Secrets: where do passwords live?

A **secret** is a small piece of data that opens something: a password, a token, a private key. There are three kinds, and each needs its own tool:

| Kind | Example | Where it belongs |
| :--- | :--- | :--- |
| Personal | Lena's login for the mail | A password manager |
| Infrastructure | The database password of `shop-api` | A secret store |
| Customer | The password of a customer | Hashed, in the database (3.12) |

**The best secret is the one you do not have.** Can the program use a role instead of a password (3.7)? Can people log in with SSO, or with a link that you mail to them and that works only once? Can a payment provider keep the card numbers, and give you only a **token**, a stand-in number that is useless for a thief? Do you need the date of birth at all? Nobody can steal what you do not keep.

**Personal secrets.** A good password is *different for each site*, *long*, and *hard to guess*. A strange short one like `P@ss1!` is weak. Five or six random words are strong, and you can remember them. "Random" means chosen by dice or by a computer, not by you.

For all other passwords, use a **password manager**. Then you need to remember only one. Choose a product that independent experts check regularly, that offers MFA, and that encrypts everything on your own device. Then even its maker cannot read your passwords. Websites should allow long passwords, and allow pasting, or these tools do not work.

**Infrastructure secrets.** You know from Lesson 0021 that they do not belong in Git, also not for a minute. They do not belong in a mail or a chat either. Each copy lives on in many computers and backups. A text file on the server is not much better. If you have no other way, keep it outside the program folder, because people copy and zip that folder. Make it readable only for the user of the program.

A **secret store** is the proper place. Examples are HashiCorp Vault and its open sister OpenBao, and the secret managers of the clouds. What do you gain?

- One place, encrypted, instead of thirty files.
- A log: who read which secret, and when?
- **Rotation**: changing a secret regularly, or at once after an accident.
- **Short-lived secrets**: the store creates a database user when a program asks, and deletes it after an hour. A stolen password is then soon worthless.

Such a store has an API for programs, a command line for people and scripts, and often a web page. Another way is a tool such as **SOPS**. It encrypts secrets inside a file, and the encrypted file may go into Git. Who can open the file? You can lock it for several people at once. Each of them opens it with their own private key.

**But who guards the key of the store?** Now all secrets hang on one key. This key is a secret again. The chain ends with a **KMS** (key management service). It keeps a master key inside special hardware. The key never comes out. You send something in, and the service encrypts or decrypts it for you, if your role allows it.

Large files are not sent to the KMS. It works like this:

1. A fresh **data key** encrypts the file.
2. The KMS encrypts the data key with its master key.
3. You store the locked file together with the locked data key. You throw the open data key away.

To read the file, you first ask the KMS to open the data key. This is **envelope encryption**: a key inside an envelope.

> #### 🔎 Going deeper (optional, skip on first read)
>
> - When a program crashes, the system may write its whole memory into a file, a **core dump**. All passwords are in there. Switch core dumps off in production, or protect them like secrets.
> - A program should forget a password as soon as it does not need it any more.
> - Let a tool watch files that hold secrets. It reports when somebody changes the file or its rights. This is called **file integrity monitoring**.
> - Logs are another leak. Some programs print their whole configuration at the start.
> - In your pipeline, let a tool search each commit for secrets. If one was pushed, deleting the commit does not help. Somebody may have copied it. Change the secret.

### 3.12 The passwords of your customers

Do you need a customer's password back? No. You only need to know if the typed one is *right*. So do not encrypt it. **Hash** it.

This is the difference: the password of your database is *encrypted*, because a program must read it again. The password of a customer is *hashed*, because nobody ever needs to read it. If a site can send you your old password by mail, it does this wrong.

A plain SHA-256 is not enough, for two reasons:

- **It is too fast.** A thief with a graphics card tries billions of candidates per second. So we use methods that are *slow on purpose* and need much memory: **Argon2id**, **scrypt** or **bcrypt**. A tenth of a second does not disturb your customer. It ruins the thief.
- **Equal passwords give equal hashes.** Thieves have large tables with the hashes of all common passwords. So we add a **salt**: a random value, different for each customer, stored next to the hash. Now two customers with the same password have different hashes, and the tables are useless.

Some teams add a **pepper**: one more secret for all customers, which is *not* in the database.

Four more rules:

- Use the login function of your framework or an identity service. Do not write it yourself.
- Plan for change. Store the name of the method next to the hash. In five years you will need a stronger one.
- **Slow down guessing, but do not lock people out after three mistakes.** An old phone with an old password tries by itself, again and again, and would lock out its owner. Let each further try wait longer.
- Offer MFA.

**Two ways to know a customer.** *First party*: you keep the hash and check it yourself. *Third party*: somebody else checks the person ("Log in with ..."), and gives you a signed note. The common standards are **OAuth 2.0** and **OpenID Connect** (OIDC). Check the signature, check that the note was made for *you*, and check that it is fresh. Otherwise somebody could use a stolen note again.

👉 **Now try 6.8.**

### 3.13 Data at rest, and data on the way

**On the way** ("in transit") means: moving through a network. TLS protects it.

**At rest** means: lying on a disk. This is often the easier target. Data lies there for years. There are many copies: replicas, backups, test databases, an extract on a laptop. The live database is watched every day. The copy from three years ago is not. Attackers rarely break good encryption. They look for the forgotten copy without any.

You can encrypt at three levels:

| Level | Protects against | Does not protect against | Price |
| :--- | :--- | :--- | :--- |
| The whole disk | A stolen disk or laptop | A thief who is logged in to the running machine | Almost nothing. Always do it |
| The database | The above, and people with access to the files | Somebody who can ask the database | Some work, a little speed |
| The program, field by field | The above, and administrators of the database | A thief inside the program | Much work. The database cannot search or sort these fields |

For very sensitive data, let the program decrypt with the rights of the *current user*, and not with one key that opens everything.

Do two levels at once make sense? Yes. If somebody forgets one setting, the other still holds.

**Where does the encryption end?** Many systems use TLS only up to the load balancer. Behind it, everything travels in plain text. "It is our own network." You know the answer from 3.5. Certificates inside were once hard work. Today tools create and renew them by themselves. So encrypt inside, too.

> #### 🔎 Going deeper (optional, skip on first read): "end to end"
>
> People use this phrase for two things. The older meaning is "encrypted on every part of the way". The newer meaning is stronger: *not even the company in the middle can read it.* Messengers such as Signal work like this. The keys are only on the devices of the two people.
>
> If a product promises it, ask three questions. Who makes and keeps the keys? Which data is included, and what about names, times and backups? And whom do I still have to trust? Usually it is the maker of the app, because the app sees everything before it is encrypted.

### 3.14 Attacks on the program: when input becomes a command

The network is closed now. But port 443 must be open, for customers *and* attackers. So the program itself must be strong.

**OWASP** is an open community that collects real attacks. Its list of the ten most important kinds, the **OWASP Top 10**, is renewed every few years. Read the current one. The order changes, but the ideas stay for decades.

**Injection.** A program glues a text from a user into a command:

```text
SELECT item FROM orders WHERE customer = '  + what the user typed +  '
```

The user does not type a name. The user types a quote sign and then a piece of SQL. The database cannot know which part is yours and which part is from the stranger. It runs everything.

- **Defence: never glue.** Use **placeholders** (prepared statements). You send the command and the data separately. Then data can never become a command.
- The same happens with shell commands. Do not build them from user text.
- "From a user" also means data that is *already in your database*. A user may have written it last month.
- Some file formats can carry commands. **XML** can tell the reader to load another file (*external entities*). **YAML** readers in some languages can create any object. Switch these functions off, or use the "safe" way of loading.
- A file name from a user can contain `../` and climb out of your folder. This is **directory traversal**. For uploads, invent a random file name, and keep the original name only as text in the database.
- If a user can give you an *address* that your server opens, it may point into your own network (3.7). Allow only known targets.

**Cross-site scripting (XSS).** Now the text of the user does not reach a database. It reaches the *browser of another person*. Somebody writes a review that contains a small script. Your page shows the review, and the script runs in the browser of every reader. It can act in their name, or steal their session.

- **Defence:** make text harmless when you *show* it. The sign `<` becomes `&lt;`. This is called **escaping**. Good templates do it by themselves. Do not switch it off. Checking the input is a useful second layer.
- The victim is often one of *you*. A stranger writes a hostile text into the contact form. Weeks later, an administrator opens it in an internal tool, with high rights. Log viewers and admin pages must escape, too.
- Your site also becomes a weapon against your own visitors.

**Cross-site request forgery (CSRF).** Omid is logged in to his bank. In another tab he opens a bad page. That page quietly sends a request to the bank: "transfer 100". His browser adds the cookie of the bank, so the request looks real.

- **Defence:** each form contains a random token that must come back. A foreign page does not know it.
- The cookie setting **`SameSite`** tells the browser not to send the cookie with requests from other sites. `Strict` is the strongest. But then Omid also looks logged out when he follows a normal link to his bank. `Lax` allows that and is a good middle. Some sites use two cookies: one for looking, and a strict one for changes. Set the value yourself, because browsers do not all choose the same default.

👉 **Now try 6.9.**

### 3.15 Attacks on the program: sessions and rights

**The session ID is a cloakroom ticket.** After the login, your browser gets a long random ID. Whoever holds the ticket gets the coat. There are three attacks:

| Attack | How it works |
| :--- | :--- |
| Hijacking | Steal the ticket |
| Fixation | Give the victim a ticket that the attacker already knows, and wait for the login |
| Prediction | Guess the next ticket, because the numbers follow a pattern |

The rules follow from this:

- Use the session function of your framework, and keep it updated. The IDs must be long and really random.
- Make a **new** ID after each login.
- Never put the ID into an address. Addresses end up in logs, and people share them. It really happened: a shop sent out a marketing mail, and the link contained the session ID of the person who wrote it. Thousands of readers were logged in as this one person.
- Put it only in a cookie, with `Secure` (only over https), `HttpOnly` (scripts cannot read it) and `SameSite`.
- A cookie that is set for `example.com` also goes to every sub-domain. If `blog.example.com` belongs to another company, it receives the session. So use a name such as `www.example.com`, and set cookies only for this name.

**Knowing an address is not a right.** Lena opens `/orders/1023` and sees her order. Out of curiosity she types 1024. If she sees the order of somebody else, your program has the most common hole of all: **broken access control**. Check on *every* request: may *this* person see *this* object? A hidden button is no check. A link that you once gave out is no permission. Check again when it is used.

Random IDs in addresses, or paths such as `/users/me`, make guessing harder. They are an extra, and never a replacement for the check.

**Answers can tell too much.** "403 forbidden" for an existing order and "404 not found" for a missing one tells a stranger which orders exist. So does "this mail address is not registered". If somebody may not see a thing, answer as if it did not exist.

**APIs have the same problems, without a page to look at.** An attack program with a valid token looks like a normal customer. So one stolen account must never open the data of others. Also test your API with rubbish: a **fuzzing** tool sends thousands of random and broken inputs, and you see whether the program refuses them calmly.

### 3.16 Code from strangers: the supply chain

Most of the code in your product was not written by you. By common estimates, it is more than two thirds. It is open source from people whom you have never met. That is normal and good. But it is a door.

**Old holes.** When a hole becomes known, it gets a number, a **CVE**. From this moment, everybody can read about it, also attackers. So you must know what you use:

- Keep a complete list of all parts, including the plugins of your build tool. Such a list is called an **SBOM** (software bill of materials).
- Let the pipeline compare it with known holes, and stop the build for serious ones.
- Let a tool propose updates automatically (Lesson 0013).
- Some holes never get a number. For your most important parts, follow the news of the project.

**Poisoned parts.** In a **supply chain attack**, somebody puts bad code into a library that others use. In 2024, a back door was found in `xz`, a small tool that is on almost every Linux system. The attacker had worked for the project for years, to win trust. Build servers and their plugins are targets, too: whoever controls them can change your product without touching your Git.

What helps:

- Take libraries from your own store, not directly from the internet during the build. Fix exact versions with a lock file (Lesson 0013).
- Check signatures, and sign your own images.
- Be able to answer: which source, which libraries and which build made this running program? Could anybody change it in between? This is the **chain of custody** (Lesson 0033).
- Treat images like fresh food. An image that nobody has built for a year is full of known holes, although your code has not changed. Rebuild regularly from a current base. Small base images have a smaller attack surface (Lesson 0006). Tools that update servers do not see what is inside containers.

**Find problems early.** The earlier, the cheaper. People call this **shift left**, because on a drawing of the pipeline, the beginning is on the left. Two kinds of tools:

- **SAST** (static testing) reads your code, without starting it.
- **DAST** (dynamic testing) attacks the running program in the test environment.

**Choose the language with care.** In C and C++, the programmer looks after the memory by hand, and mistakes there are dangerous. Makers of large products, such as Windows and Chrome, reported that about 70% of their serious holes came from this. Languages such as Go, Rust, Java and Python make most of these mistakes impossible. Nobody can rewrite everything. But new parts can begin in a safe language.

### 3.17 Notice it, and react

Assume that one day, somebody *is* inside. Then the question is: will you notice?

- **Everybody has their own account**, also administrators. With a shared account `admin`, nobody can find out who did it. Log all actions of administrators.
- **Look for patterns.** Many programs refuse a bad request politely, and let the same caller try a million more times. Log refused requests together with the caller. If one caller collects hundreds, block it.
- **Limit the speed.** An API gateway can allow each key only so many requests per minute. During an attack, this also makes the theft slow. It gives you time.
- **A WAF** (web application firewall) stands in front and recognises known attack patterns. It is a useful extra layer. It does not repair your program.
- **Allow or block?** A list of everybody who is *allowed* is the strongest, but it is much work. A list of who is *blocked* (withdrawn certificates, closed accounts) is easier, but always one step behind. Between your own programs, a list of the allowed is realistic: NetworkPolicies and roles are exactly that.
- **Keep the logs** in another place, for long enough. Many break-ins are found only months later.

**Security is never finished.** One review per year is not enough. You need a way to hear about new holes, and a way to roll out a repair quickly. So here is a surprise: **a fast, boring pipeline is a security tool.** A team that can deploy everything again on any afternoon can close a hole on any afternoon.

If you find an intruder, treat it as an incident (Lesson 0035), with one addition: do not delete the traces.

### 3.18 The whole picture

Now all parts together. First, a customer:

1. The browser asks the DNS for the address, and gets the one of the load balancer.
2. The WAF and the load balancer accept only port 443. TLS begins here.
3. The load balancer opens a *new* encrypted connection to a program in the private subnet.
4. The program checks the session, and then the right for this object.
5. It asks the database with placeholders. The database accepts only this program, in its own subnet, on an encrypted disk.

Then an employee:

1. She logs in with SSO and MFA, on a known laptop.
2. An access proxy, a VPN or a bastion lets her in, and writes it down.
3. Her role allows her to read logs. It does not allow her to read customer data.

And if one layer fails? Then the next one is still there. That is the whole idea.

---

## 4. Decision Tree

```text
What do you want to protect?
│
├── A message or file on its way ─────────────► TLS
├── A file that you send to one person ───────► age or GPG (public key of the receiver)
├── "Is this file complete and unchanged?"
│     ├── The fingerprint comes from a
│     │   page that you trust ────────────────► hash (SHA-256)
│     └── Anybody could have changed both ────► signature
├── A disk or a laptop ───────────────────────► disk encryption
└── A password
      ├── A customer's ───────────────────────► Argon2id, scrypt or bcrypt, with a salt
      ├── A program's
      │     ├── Can it use a role instead? ───► role, no password at all
      │     └── No ───────────────────────────► secret store
      └── Your own ───────────────────────────► password manager, and MFA

Who must reach the machine?
│
├── The whole world ──────────────────────────► only through the load balancer
├── Only our programs ────────────────────────► private subnet, firewall by group
└── Our administrators
      ├── A few people, a few servers ────────► bastion with SSH keys, or a VPN
      └── Many people, many tools ────────────► SSO + access proxy (zero trust)
```

**In words**: first ask *what* you protect, and then *against whom*. For passwords, the most important question is whether somebody must be able to read them again. For machines, ask who really has to reach them. The answer is almost never "the whole world".

---

## 5. Tradeoffs

| Choice | You gain | You pay |
| :--- | :--- | :--- |
| Private network with one entrance | A small attack surface | A way in for administrators must be built and guarded |
| Zero trust | One hole does not open everything | Much work. Every old program needs a login |
| VPN | Quick to set up, works with everything | Inside, everybody can reach much |
| Encrypt inside, too | Nobody can listen in the network | Certificates everywhere, and harder fault finding |
| Encrypt single fields | The strongest protection of data | No search, no sorting, and key care |
| Short-lived secrets | A theft is worth little | If the secret store is down, nothing starts |
| Strict block rules | Fewer attacks come through | Real customers are blocked, too |

**A sensible order for a small team.** The first five cost little and stop most attacks:

1. MFA for everybody, and a password manager.
2. Updates, for servers, images and libraries.
3. Databases and admin pages are not reachable from the internet.
4. Backups that a thief cannot delete, and a tested restore (Lesson 0015).
5. No secrets in Git.
6. Then: one account per person, least privilege, logs in another place.
7. Later: a secret store, encryption inside, an access proxy.

---

## 6. Commands and Hands-On

Everything here runs on your laptop. You need a terminal, `openssl`, `ssh-keygen`, `curl` and Python 3. For 6.2 you also need Docker. On Windows, use WSL.

On macOS, the built-in `openssl` is a relative with the name LibreSSL. The commands work with current versions, but some texts look different. `sha256sum` may be missing. Then type `shasum -a 256` instead.

> ⚠️ We use `openssl` because it shows each step. It is a tool for learning and for certificates. To really encrypt a file for somebody, use **age** or **GPG**. They make the difficult choices for you.

### 6.1 Prepare a folder

Make a folder:

```bash
mkdir -p ~/security-lab
```

Go into it:

```bash
cd ~/security-lab
```

Check the tool:

```bash
openssl version
```

You see a version number, for example `OpenSSL 3.5.5`. Any version 3 is fine.

### 6.2 A network without a door

Docker can create a network that has no way in or out. We put a small web server into it. It plays the role of a database.

**Step 1.** Create the closed network:

```bash
docker network create --internal lab-private
```

You see a long ID.

**Step 2.** Start the server inside it:

```bash
docker run -d --name lab-db --network lab-private nginx:1.27
```

**Step 3.** Visit it from *inside* the network. This starts a second container for one moment:

```bash
docker run --rm --network lab-private busybox:1.36 wget -qO- http://lab-db
```

You see the HTML of the nginx welcome page. The neighbour can reach it.

**Step 4.** Now try it from *outside* the network:

```bash
docker run --rm busybox:1.36 wget -T 3 -qO- http://lab-db
```

You see an error, for example:

```text
wget: bad address 'lab-db'
```

The name is not even known outside.

**Step 5.** Can somebody inside reach the internet?

```bash
docker run --rm --network lab-private busybox:1.36 wget -T 3 -qO- http://example.com
```

Again an error. The exact text varies. A thief in this container could not send your data home.

*What did you learn?* You did not set a password or write a firewall rule. The protection is the network itself. This is a private subnet in small.

Leave the containers until 6.10.

**If it does not work:** "Conflict. The container name is already in use" means that you ran step 2 before. Go on with step 3.

### 6.3 Your own SSH key

> Real keys live in `~/.ssh`. We make a practice key in the lab folder, so nothing of yours is overwritten.

**Step 1.** Create a key pair:

```bash
ssh-keygen -t ed25519 -f ./lab-key -C "security lab"
```

`-t ed25519` is the modern kind of key. `-f` is the file name. `-C` is a comment. It asks for a passphrase twice. Type some words. The screen shows nothing while you type, and this is normal.

**Step 2.** Look at the files:

```bash
ls -l lab-key lab-key.pub
```

```text
-rw------- 1 lena lena 444 Dec 23 15:38 lab-key
-rw-r--r-- 1 lena lena  94 Dec 23 15:38 lab-key.pub
```

`lab-key` is the private key: only you can read it. `lab-key.pub` is the public one: everybody may read it.

**Step 3.** Show the fingerprint:

```bash
ssh-keygen -lf lab-key.pub
```

```text
256 SHA256:rkX/m9gi85d7gNj9rdv0yDxuL/6bP9QJOFg2eEY4mDE security lab (ED25519)
```

Yours is different. This short text is what you compare with a colleague, instead of the whole key.

**Step 4.** Show the public key:

```bash
cat lab-key.pub
```

It is one line. On a real server, this line would go into `~/.ssh/authorized_keys`.

### 6.4 One key: lock and unlock a file

**Step 1.** Write a message:

```bash
echo "Pay 100 to Lena" > order.txt
```

**Step 2.** Encrypt it. You are asked for a password:

```bash
openssl enc -aes-256-cbc -pbkdf2 -salt -in order.txt -out order.enc
```

`-aes-256-cbc` is the method. `-pbkdf2` makes a real key from your password, slowly on purpose. `-salt` adds a random value.

**Step 3.** Look at the result:

```bash
cat order.enc
```

It begins with `Salted__`, and then comes nonsense.

**Step 4.** Decrypt it with the same password:

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -in order.enc
```

```text
Pay 100 to Lena
```

**Step 5.** Do step 4 again, with a wrong password. You see `bad decrypt` and perhaps some strange signs. (Very rarely, there is no error, but the text is still nonsense. This method does not check for changes. AES-GCM does.)

### 6.5 Fingerprints

**Step 1.** Take the fingerprint of the message:

```bash
sha256sum order.txt
```

```text
89dfa8e69bde1a3d863838c092c0ff6255d3003e254d5531ac31c722c769a466  order.txt
```

If you typed the same sentence, you get *exactly* this value, on every computer in the world.

**Step 2.** Write a false order:

```bash
echo "Pay 900 to Lena" > fake.txt
```

**Step 3.** Take its fingerprint:

```bash
sha256sum fake.txt
```

```text
c26aa275c0f9c715aa5333abe22fc70484a5e7b5007434a3817c1a11d3b505bd  fake.txt
```

One character is different in the text. Nothing is similar in the fingerprint.

**Step 4.** Now a fingerprint with a secret, a MAC:

```bash
openssl dgst -sha256 -hmac "only-we-know-this" order.txt
```

```text
HMAC-SHA2-256(order.txt)= b6d73434a338945c608e68e9a23516b47d29833695ce604f951ad402610c45d9
```

Change the secret and run it again. The value is completely different. Somebody who does not know the secret can read the order, but cannot make a fitting value for a false one.

### 6.6 Sign and check

**Step 1.** Make a private key:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 -out private.pem
```

Dots and plus signs may appear while it searches for large prime numbers.

**Step 2.** Take the public half out of it:

```bash
openssl pkey -in private.pem -pubout -out public.pem
```

**Step 3.** Sign the order with the *private* key:

```bash
openssl dgst -sha256 -sign private.pem -out order.sig order.txt
```

There is no output. The signature is in `order.sig`.

**Step 4.** Now you are the receiver. You have only the *public* key:

```bash
openssl dgst -sha256 -verify public.pem -signature order.sig order.txt
```

```text
Verified OK
```

**Step 5.** Somebody has changed the order on the way:

```bash
openssl dgst -sha256 -verify public.pem -signature order.sig fake.txt
```

The last line says:

```text
Verification failure
```

This is the whole secret behind signed commits, signed packages and certificates.

### 6.7 Your own certificate

**Step 1.** Create a key and a certificate for the name `localhost`. It signs itself:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout web.key -out web.crt -days 30 -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost"
```

**Step 2.** Look inside:

```bash
openssl x509 -in web.crt -noout -subject -issuer -dates
```

```text
subject=CN=localhost
issuer=CN=localhost
notBefore=Dec 23 12:08:50 2026 GMT
notAfter=Jan 22 12:08:50 2027 GMT
```

Section 7.1 explains each line.

**Step 3.** Start a tiny server with it:

```bash
openssl s_server -accept 8443 -cert web.crt -key web.key -www
```

It prints a few lines and waits. Leave it running. If it says "Address already in use", take another number, such as 8444, here and below.

**Step 4.** Open a **second terminal**, and go to the folder:

```bash
cd ~/security-lab
```

**Step 5.** Visit the server:

```bash
curl https://localhost:8443
```

```text
curl: (60) SSL certificate OpenSSL verify result: self-signed certificate (18)
```

`curl` refuses. The connection could be encrypted, but nobody whom `curl` trusts has confirmed the name. (Older versions write the sentence a little differently.)

**Step 6.** Now tell `curl` that you trust this certificate:

```bash
curl --cacert web.crt https://localhost:8443
```

You get a page with technical details about the connection. You have been your own certificate authority for a moment.

⚠️ On the internet, you will read the advice to use `curl -k`. It switches the check off. Then you have encryption, but you do not know with whom you are talking. Find the reason instead (Section 9, Story 2).

**Step 7.** Look at the certificate of a real site. This needs the internet:

```bash
curl -vI https://example.com
```

Find the lines that begin with `*`. They show the TLS version, the name, the end date and the issuer.

**Step 8.** Go back to the first terminal, and stop the server with `Ctrl+C`.

### 6.8 Store a password

Create the file `passwords.py` with this content:

```python
import hashlib
import os
import time

password = b"blue-river-table-seven"

print("fast :", hashlib.sha256(password).hexdigest()[:20])
print("fast :", hashlib.sha256(password).hexdigest()[:20])

for _ in range(2):
    salt = os.urandom(16)
    start = time.perf_counter()
    slow = hashlib.scrypt(password, salt=salt, n=2**15, r=8, p=1, maxmem=2**26)
    ms = (time.perf_counter() - start) * 1000
    print("slow :", slow.hex()[:20], "salt", salt.hex()[:8], round(ms), "ms")
```

**In words**: we take the same password four times. Twice with the fast SHA-256, and twice with the slow `scrypt` and a random salt. `n`, `r` and `p` say how much work and memory is needed. The program prints only the first part of each value.

Run it:

```bash
python3 passwords.py
```

One example:

```text
fast : 1548715a2a90d7c1bbb5
fast : 1548715a2a90d7c1bbb5
slow : 51a294e358bb0af91a34 salt 032ae3d9 71 ms
slow : 66d0de40464267057b36 salt 160ff2d7 63 ms
```

The two fast lines are equal. A thief sees at once that two customers have the same password. The two slow lines are different, because of the salt. And each needs about 70 milliseconds. A customer does not notice that. Somebody who wants to try a billion passwords does.

If Python says that `scrypt` does not exist, your Python was built with an old library. Read the output above instead.

### 6.9 Attack your own program

Create the file `shop.py`:

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE orders (customer TEXT, item TEXT)")
db.execute("INSERT INTO orders VALUES ('lena', 'blue shoes')")
db.execute("INSERT INTO orders VALUES ('omid', 'birthday gift')")

name = input("Your name: ")

print("--- glued together ---")
question = "SELECT item FROM orders WHERE customer = '" + name + "'"
print(question)
for row in db.execute(question):
    print(row[0])

print("--- with a placeholder ---")
for row in db.execute("SELECT item FROM orders WHERE customer = ?", (name,)):
    print(row[0])
```

**In words**: a tiny database in memory has two orders. The program asks for your name and searches twice. First the wrong way: it glues your text into the SQL. Then the right way: the `?` is a **placeholder**, and your text is sent separately.

**Step 1.** Start it, and type `lena`:

```bash
python3 shop.py
```

```text
Your name: lena
--- glued together ---
SELECT item FROM orders WHERE customer = 'lena'
blue shoes
--- with a placeholder ---
blue shoes
```

Both ways work. Nobody would notice a problem in a normal test.

**Step 2.** Start it again. Now type exactly this as your name:

```text
x' OR '1'='1
```

You see:

```text
--- glued together ---
SELECT item FROM orders WHERE customer = 'x' OR '1'='1'
blue shoes
birthday gift
--- with a placeholder ---
```

Read the SQL. Your quote sign has ended the name. Then comes a condition that is always true: 1 equals 1. So the database gives you *all* orders, also Omid's surprise. With the placeholder, the database looks for a customer with this strange name, and finds nobody.

**Step 3.** Start it once more, and type `o'neil`. This is a normal name, and the glued version crashes with a `syntax error`. So the unsafe way is not only dangerous. It is also wrong for honest customers.

### 6.10 Clean up, at the very end

> Do this after the exercises in Section 10 and 12, because some of them use these files.

Remove the container:

```bash
docker rm -f lab-db
```

Remove the network:

```bash
docker network rm lab-private
```

Leave the folder:

```bash
cd ~
```

⚠️ The next command deletes the whole lab folder. Check the name before you press Enter:

```bash
rm -r ~/security-lab
```

### 6.11 Read along: a certificate with a DNS proof

> You need your own domain for this, so read it only. It shows how the "proof by DNS" works in real life.

With **certbot**, the tool of Let's Encrypt, the proof can be made by hand:

```bash
sudo certbot certonly --manual --preferred-challenges dns -d shop.example.com
```

Certbot stops and shows a random text. It asks you to create a `TXT` entry with the name `_acme-challenge.shop.example.com` and this text. You do that at the company that manages your DNS. Then you check from another terminal if the world can see it:

```bash
dig TXT _acme-challenge.shop.example.com +short
```

When your text appears, you press Enter in certbot. Let's Encrypt looks at the DNS, finds the text, and signs. The files `fullchain.pem` (your certificate with the intermediate one) and `privkey.pem` are ready.

By hand, somebody must repeat this every few weeks or months. And one day, somebody forgets it. In real life, give certbot a plug-in for your DNS provider, or use cert-manager in Kubernetes.

---

## 7. Output and Configuration, Line by Line

### 7.1 A certificate

```text
subject=CN=localhost
issuer=CN=localhost
notBefore=Dec 23 12:08:50 2026 GMT
notAfter=Jan 22 12:08:50 2027 GMT
X509v3 Subject Alternative Name:
    DNS:localhost
```

- **`subject`**: for whom is it? `CN` means *common name*.
- **`issuer`**: who has signed it? Here it is the same name as the subject. So it is **self-signed**. On a real site you see the name of a CA.
- **`notBefore`** and **`notAfter`**: from when until when is it valid? The times are in GMT, not in your local time. If the clock of a computer is wrong by a day, a good certificate can look invalid.
- **`Subject Alternative Name`** (you see it if you add `-ext subjectAltName` to the command): the names for which it is valid. Browsers look only here, and not at the `CN`. If `www.shop.example.com` is missing in this list, visitors of that name get a warning.

### 7.2 SSH through a bastion

This is a part of the file `~/.ssh/config` on a laptop:

```text
Host bastion
    HostName bastion.example.com
    User lena
    IdentityFile ~/.ssh/id_ed25519

Host app-*
    User lena
    ProxyJump bastion
    ForwardAgent no
```

- **`Host bastion`**: a short name. From now on, `ssh bastion` is enough.
- **`HostName`**: the real address of this machine.
- **`User`**: the login name there. It is a personal one, not `admin`.
- **`IdentityFile`**: which private key to use.
- **`Host app-*`**: these rules are for every name that begins with `app-`.
- **`ProxyJump bastion`**: go through the bastion. `ssh app-1` now makes two connections, and you type one command. The name `app-1` is looked up by the *bastion*, because only it knows the private network.
- **`ForwardAgent no`**: do not lend your key to the machines on the way. Otherwise an administrator of the bastion could use it while you are connected.

### 7.3 The safety lines of a web server

You see these when you ask a site with `curl -I`:

```text
HTTP/2 200
strict-transport-security: max-age=31536000; includeSubDomains
content-security-policy: default-src 'self'
x-content-type-options: nosniff
set-cookie: session=<long random text>; Path=/; Secure; HttpOnly; SameSite=Lax
```

- **`strict-transport-security`** (HSTS): use only `https` for the next 31,536,000 seconds, which is one year. `includeSubDomains` adds all sub-domains. Begin with a small number. If one sub-domain cannot do `https`, it is unreachable for people whose browser has remembered this rule.
- **`content-security-policy`**: which scripts and pictures may this page load? `'self'` means: only from this site. It is a strong second layer against XSS.
- **`x-content-type-options: nosniff`**: the browser must not guess the type of a file.
- **`set-cookie`**: the session. `Secure`: only over `https`. `HttpOnly`: scripts cannot read it. `SameSite=Lax`: not with requests from foreign pages, except for a normal click on a link.

### 7.4 Firewall rules, as a table

Rules look different in each product. The content is always the same. Here are good rules for our picture in 3.3:

| Who | Accepts | From | Why |
| :--- | :--- | :--- | :--- |
| Load balancer | Port 443 | `0.0.0.0/0` | Customers. The only row with the whole world |
| Programs | Port 8080 | The group "load balancer" | Nobody else needs them |
| Database | Port 5432 | The group "programs" | Not the office, not the load balancer |
| All servers | Port 22 | The bastion | One guarded door for administrators |

Read such a table from the last column to the first. If nobody can say why a row exists, it should go.

---

## 8. What Can You Change?

| Try this | What happens |
| :--- | :--- |
| 6.2: create the network without `--internal` | Step 5 now works: the way out is open |
| 6.4: change one byte of `order.enc` and decrypt | Usually an error or nonsense. AES-CBC has no real check for changes |
| 6.6: sign `fake.txt` and check it | `Verified OK`. A signature says *who*, not *whether it is true* |
| 6.7: `-days 1`, and look at the dates | The certificate ends tomorrow |
| 6.7: visit `https://127.0.0.1:8443` with `--cacert` | Refused. The name in the address does not fit the certificate |
| 6.8: `n=2**14` | Half of the work, half of the time |
| 6.9: remove the glued part | The program is safe, and shorter |

---

## 9. Troubleshooting: Three Stories

### Story 1: "Permission denied (publickey)"

1. **What Omid sees**: he cannot log in to a server. Yesterday it worked.
2. **First thought**: "The server is broken."
3. **Look**: `ssh -v app-1` shows each step. In the output, SSH offers the key `id_rsa`. But Omid has made a new key, `id_ed25519`, and removed the old one from the server.
4. **Cause**: his `~/.ssh/config` still names the old file.
5. **Repair**: correct the `IdentityFile` line.
6. **Other common causes**: the private key can be read by others (then SSH says `UNPROTECTED PRIVATE KEY FILE`, and `chmod 600` on the file helps). The user name is wrong. The public key was copied with a line break in the middle.
7. **Lesson**: SSH tells you the reason, if you ask with `-v`.

### Story 2: Works in the browser, fails in the program

1. **What the team sees**: the new certificate looks fine in the browser. But a partner writes: "Your API is broken. Our program says `unable to get local issuer certificate`."
2. **First thought**: "Their program is old."
3. **Look**: they ask the server for everything that it sends:

   ```bash
   openssl s_client -connect shop.example.com:443 -servername shop.example.com
   ```

   In the part `Certificate chain`, there is only one entry, number 0.
4. **Cause**: the server sends only its own certificate. The *intermediate* one is missing. Some browsers find it by themselves or remember it. Most programs do not.
5. **Repair**: install the file with the full chain (`fullchain.pem`), and reload the web server.
6. **Lesson**: test a certificate with `curl`, and not only with a browser. And never "repair" this with a switch that turns the check off.

### Story 3: The password that was public for eleven minutes

1. **What happens**: at 16:02, a developer pushes a commit with a cloud key in a settings file. The project is public. At 16:13, she notices it and deletes the commit.
2. **First thought**: "Eleven minutes. Nobody has seen it."
3. **Look**: at 16:06, large servers were started in a region that the company never uses. Robots read every public commit within seconds.
4. **First step**: withdraw the key. Not delete the commit. *Withdraw the key.*
5. **Then**: stop the foreign servers, but keep the logs. Check what else the key was allowed to do, and what was done with it.
6. **So that it does not happen again**: a check for secrets before each commit and in the pipeline. A role with short-lived access instead of a key. A limit and an alert for costs. The postmortem does not blame the developer (Lesson 0035). It asks why a key with so many rights existed at all.

### If you see X, look at Y

| You see | Look at |
| :--- | :--- |
| `Connection timed out` | Firewall, route table, or VPN not connected. Packets disappear quietly |
| `Connection refused` | The machine is reachable, but nothing listens on this port |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Was the server installed again? Ask before you delete the old line in `known_hosts` |
| `certificate has expired` | The renewal has failed, or the web server was not reloaded after it |
| `certificate is not yet valid` | The clock of your machine |
| The name does not match | The list of names in the certificate (7.1) |
| `self-signed certificate` | A private CA, a test certificate, or a proxy that opens the traffic |
| Many logins fail from many addresses | Somebody tries stolen passwords. Slow down, ask for MFA |
| Large traffic out, at night | Who sends it? Treat it as an incident |

---

## 10. Key Callouts

### ⚠️ Exam Alert

Cloud and security exams like these pairs. Do not mix them up:

- **Authentication** is who you are. **Authorisation** is what you may do.
- **Encryption** can be reversed with a key. A **hash** cannot be reversed.
- To *send* a secret, use the **public** key of the receiver. To *sign*, use your own **private** key.
- A **NAT gateway** is for the way out. A **load balancer** is for the way in.
- **In transit** is moving, **at rest** is stored.

### 🧠 Retrieval Practice

Close the lesson and answer aloud:

1. What are the three aims of security?
2. What makes a subnet public?
3. Why do real systems use both kinds of encryption together?
4. Why is a salt needed if the hash is already slow?
5. What does zero trust *not* trust?

### ⚡ Common Mistake

**"It is internal, so it does not need a password."** Almost every large break-in story has this sentence in the middle. The attacker gets in through something small. Then the internal pages, databases and tools are open. Internal is a place, and a place is not a proof.

### 📋 Key Concept

**Ask what happens when this layer fails.** The firewall has a wrong rule. The password is stolen. The library has a hole. For each of them, there should be an answer that begins with "Then the thief still has to ...". If there is no such answer, you have found your next task.

### 💡 Pro Tip

**Put the end date of every certificate and every token into your monitoring.** Do it on the day when you create it. Most certificate problems are not attacks. They are birthdays that somebody forgot.

### 🔬 Hands-On Exercise

You receive a file and want to know if it is genuine. Play both sides:

1. Write a short text into `news.txt`.
2. Sign it with `private.pem` from 6.6, into `news.sig`.
3. Check it with `public.pem`.
4. Add one word to `news.txt`, and check again.
5. Now make a *second* key pair, and check the old signature with the new public key.

What do you expect in steps 3, 4 and 5? Write it down first. The answer is in the answer key.

---

## 11. Cheat Sheet

**Which tool for which need?**

| I want to | Use | Do not use |
| :--- | :--- | :--- |
| Store the password of a customer | Argon2id, scrypt, bcrypt, with salt | Encryption, MD5, SHA-256 alone |
| Store the password of a program | A role, or a secret store | Git, a chat message |
| Store my own password | A password manager | The same password twice |
| Encrypt a connection | TLS 1.3 or 1.2 | Your own method, SSL, TLS 1.0 |
| Encrypt a file for somebody | age, GPG | A zip file with a short password |
| Encrypt stored data | AES-GCM through a library, key in a KMS | A key next to the data |
| Check that a file is complete | SHA-256 | MD5, SHA-1 |
| Prove that a file comes from me | A digital signature | A hash alone |
| Check that my own cookie is unchanged | HMAC | A hash without a secret |
| Reach a private server | Bastion, VPN, access proxy | SSH or RDP open to the world |

**Commands**

| Command | What it does |
| :--- | :--- |
| `sha256sum <file>` | Fingerprint of a file |
| `ssh-keygen -t ed25519` | New SSH key pair |
| `ssh-keygen -lf <key.pub>` | Fingerprint of a key |
| `ssh -J bastion app-1` | Jump through a bastion |
| `ssh -v <host>` | Show each step of the login |
| `openssl x509 -in <crt> -noout -subject -issuer -dates` | Look into a certificate file |
| `openssl s_client -connect <host>:443 -servername <host>` | Show what a server sends |
| `curl -vI https://<host>` | TLS details and headers |
| `docker network create --internal <name>` | A closed network |

**To remember**

- Several layers. No single mistake may open everything.
- Closed by default. Open on purpose.
- Every request: who are you, and may you do *this* with *this* object?
- Never glue user text into a command.
- What you do not store, nobody can steal.
- A leaked secret is withdrawn first, and discussed later.
- Fast updates are security.

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check

1. Give an example of a message that is genuine but not secret.
2. A colleague says: "Our firewall is excellent, so internal pages need no login." What do you answer?
3. What does a NAT gateway allow, and what does it prevent?
4. Why is a customer's password hashed, and the password of the database encrypted?
5. What is the difference between hiding a button and checking a right?
6. Why can a fast pipeline be called a security tool?
7. What is envelope encryption? Use the words *data key* and *master key*.

### B. Predict

1. You sign a file, and then rename it. Is the signature still valid?
2. You use `curl` with `--cacert web.crt` for `https://example.com`. What happens?
3. Two customers have the password `sunshine`. You store them with `scrypt` and a salt. Are the stored values equal?

### C. Output Reading

```text
Certificate chain
 0 s:CN=shop.example.com
   i:C=US, O=Some CA, CN=Intermediate 7
```

1. What do `s:` and `i:` mean?
2. Is something missing?
3. Who notices it first, a browser or a program?

### D. Troubleshooting Scenario

After a move to a new private subnet, `shop-api` works, but it cannot reach the payment provider on the internet. The error is `Connection timed out`. Other programs in the old subnet can reach it.

1. Which part from 3.3 or 3.4 do you check first?
2. Why is the error not `Connection refused`?
3. A colleague wants to give `shop-api` a public address. What do you say?

### E. Practical Challenge

Take a system that you know: your own project, your home network, or the example shop in 3.3. Write three columns: *what is worth stealing*, *who can reach it*, *what happens if this layer fails*. Find the row with the weakest answer. Write down one cheap improvement.

### F. Competency Checklist

- [ ] I can draw a private network with a public and a private subnet.
- [ ] I can explain bastion, VPN and zero trust to a friend.
- [ ] I know when to encrypt, when to hash and when to sign.
- [ ] I have looked into a certificate, and know what each line means.
- [ ] I can explain injection, and I have seen the placeholder stop it.
- [ ] I know what to do first when a secret has leaked.

### Multiple-Choice Assessment

**1. A shop wants to store the passwords of its customers. What is best?**

- A. Encrypt them with AES-256, with the key in a KMS
- B. SHA-256, because it cannot be reversed
- C. Argon2id with a random salt for each customer
- D. A private database without internet access

**2. Which rule in a firewall for a database is the best?**

- A. Port 5432 from `0.0.0.0/0`, with a strong password
- B. Port 5432 from the group of the programs that need it
- C. All ports from the private network
- D. Port 5432 from the load balancer

**3. `curl` says `unable to get local issuer certificate`. The browser shows no problem. What is the most likely cause?**

- A. The certificate has expired
- B. The server does not send the intermediate certificate
- C. `curl` cannot do TLS
- D. The private key is wrong

**4. A user opens `/invoices/881`, changes it to `/invoices/882` and sees a foreign invoice. What repairs this?**

- A. Longer, random invoice numbers
- B. Encrypting the connection
- C. A WAF
- D. A check on each request: may this user see this invoice?

**5. A cloud key was pushed to a public repository and removed two minutes later. What comes first?**

- A. Rewrite the Git history
- B. Withdraw the key
- C. Look in the logs if somebody used it
- D. Make the repository private

---

## Answer Key

### Section A

1. A signed poster, a signed software package, or a signed press text. Everybody may read it, and everybody can check who wrote it.
2. One stolen laptop or one hole in a small program is enough, and the thief is inside. Then the pages have no protection. Internal pages need a login, too.
3. Machines inside can start connections to the internet and get answers. Nobody on the internet can start a connection to them.
4. Nobody needs to read the customer's password again. It is enough to compare. The database password must be used by a program, so it must be readable again.
5. Hiding a button changes only the page. Anybody can still send the request by hand. The check on the server decides whether it is carried out.
6. New holes appear every week. Whoever can release quickly and safely can also repair quickly and safely.
7. A data key encrypts the data. The master key, which never leaves the KMS, encrypts the data key. The locked data key is stored next to the data.

### Section B

1. Yes. The signature belongs to the content. The name of the file is not part of it.
2. It fails. With `--cacert`, `curl` trusts only the given file. The certificate of `example.com` was signed by somebody else.
3. No. Each customer has a different salt.

### Section C

1. `s:` is the subject: for whom the certificate is. `i:` is the issuer: who signed it.
2. Yes. Entry number 1, the certificate of "Intermediate 7", is missing.
3. Usually a program. Some browsers find or remember intermediate certificates by themselves.

### Section D

1. The way out: does the route table of the new subnet have a row that leads to a NAT gateway? Then the firewall rules for outgoing traffic.
2. Nobody answers. The packets have no way, or a firewall drops them quietly. "Refused" is an answer from a machine that was reached.
3. No. The program would then be reachable from outside, although it needs only the way *out*. Repair the route to the NAT gateway.

### Section E

There is no single right answer. A good one names something concrete, for example: "The backup disk lies in the same room and is not encrypted. Improvement: encrypt it, and keep a second one at another place."

### Hands-On Exercise (Section 10)

Step 3: `Verified OK`. Step 4: `Verification failure`, because the text has changed. Step 5: `Verification failure` as well. The text would be right, but the signature was made with another private key.

### Multiple-Choice Answers

**1: C.** It is slow on purpose, and the salt makes equal passwords look different.
- *A is wrong*: what can be decrypted can be stolen together with the key. Nobody needs the password back.
- *B is wrong*: it cannot be reversed, but it is so fast that billions of guesses per second are possible.
- *D is wrong*: it is a good layer, but it does not help if somebody gets a copy or a backup.

**2: B.** Only the programs that need the database can reach it.
- *A is wrong*: the whole world can knock and try. One hole in the database is enough.
- *C is wrong*: every machine inside could try every port.
- *D is wrong*: the load balancer never needs to talk to the database.

**3: B.** The chain has a gap. Browsers often close it by themselves.
- *A is wrong*: then the message would say `expired`, and the browser would complain, too.
- *C is wrong*: then no `https` site would work.
- *D is wrong*: with a wrong key, the handshake fails for everybody.

**4: D.** The hole is a missing check, so the repair is the check.
- *A is wrong*: it makes guessing harder. Whoever finds or gets the link still sees the invoice.
- *B is wrong*: the attacker has a perfectly encrypted connection.
- *C is wrong*: the request looks completely normal.

**5: B.** After that, the stolen copy is worthless.
- *A is wrong*: somebody may already have copied it. It is a later clean-up.
- *C is wrong*: it is the second step. While you read, the key still works.
- *D is wrong*: it is too late for the copies that exist.

---

## Where to go next

- **Lesson 0038** is about architecture, teams and change: how systems and companies grow without becoming rigid.
- Lesson 0011 shows the same ideas inside Kubernetes. Lesson 0010 shows the locks between Pods.
- Lesson 0027 shows how to handle secrets in Terraform.
- Lesson 0015 explains backups. They are your last layer.

## Further reading

- Yevgeniy Brikman, *Fundamentals of DevOps and Software Delivery*: Part 7 "How to Set Up Networking", Part 8 "How to Secure Communication and Storage", and the section "Secure by Default" in Part 11.
- Yevgeniy Brikman, *Terraform: Up & Running*, 3rd edition (2022): Chapter 6 "Managing Secrets with Terraform".
- Michael Nygard, *Release It!*, 2nd edition: Chapter 11 "Security".
- The OWASP Top 10 and the OWASP Cheat Sheet Series: `https://owasp.org`
- Mozilla's TLS recommendations: `https://wiki.mozilla.org/Security/Server_Side_TLS`
