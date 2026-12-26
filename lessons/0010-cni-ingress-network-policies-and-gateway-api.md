# Lesson 0010: CNI, Ingress, Gateway API, NetworkPolicies & Service Mesh

---

## Before you start

In Lesson 0009 your Pods learned to call each other by name. Three questions stayed open. Who builds the network between the Pods? How does a customer come in from outside? And how do you forbid calls that nobody should make?

**After this lesson you will be able to:**

* Say what a network plug-in (CNI) does.
* Close a Pod so that only certain other Pods may call it.
* Avoid the most common trap: a rule that blocks DNS by accident.
* Bring two web apps behind one front door, sorted by host name.
* Tell apart an Ingress and an Ingress controller.

**Lessons to read first:** Lesson 0004 (labels, namespaces) and Lesson 0009 (Services, DNS, "refused" and "timed out"). The labels are important here. Read that part again if you are not sure.

**How to split it:**

* **First sitting:** Sections 1 and 2, 3.1 and 3.2, then the lab 6.1 to 6.3.
* **Second sitting:** 3.3 and 3.4, then 6.4, and Scenario 1 in Section 9.
* **Third sitting:** 3.5 to 3.8, then 6.5.
* **Fourth sitting:** Sections 7.1 and 7.2, 10 and 12. Clean up (6.6) at the very end.
* **Skip on the first read:** all 🔎 blocks, and 6.7 to 6.10, which are "read along".

**For practice** you need the `kind` cluster and the image `shop-api:1.0`. Section 6.1 checks both.

### New words in this lesson

| Word | Plain meaning |
| :--- | :--- |
| **CNI** | Container Network Interface: the common language for network plug-ins |
| **NetworkPolicy** | A list of allowed calls to or from certain Pods |
| **Inbound / ingress** | Traffic that comes *in* |
| **Outbound / egress** | Traffic that goes *out* |
| **Default deny** | "Everything is forbidden, except what is on the list" |
| **Reverse proxy** | A program that takes requests and passes them on to the right app |
| **Ingress** | A YAML object with rules: "this host name goes to this Service" |
| **Ingress controller** | The program that reads these rules and does the work |
| **TLS** | The encryption behind `https://` |
| **Certificate** | A file that proves "I really am this website" |
| **Gateway API** | The newer way to write rules for the front door |
| **Service mesh** | An extra layer that encrypts and watches calls between Pods |
| **Layer 4 / Layer 7** | Layer 4 sees only addresses and ports. Layer 7 also reads the web request |

> **Careful with one word.** "Ingress" has two meanings. In a NetworkPolicy, `ingress` means "traffic coming in to a Pod". As an object, `Ingress` is a set of rules for the front door. They have nothing to do with each other. This confuses many people at first.

---

## 1. What Is It?

### The picture to keep in your head

Think of an office building.

* The **network plug-in (CNI)** is the builder. It builds the corridors and gives each room a number. Without corridors, nobody can visit anybody.
* The **front door** is the reception. A visitor says "I want to go to Banking", and the reception sends them to the right floor. It also checks the ID.
* A **NetworkPolicy** is a lock with a list on a room door: "Only people from Reception may come in."
* A **service mesh** is a bodyguard for every walk through the corridor. Some companies need this. Most small ones do not.

```
   customer
      │  https://paloma.example/banking
      ▼
┌──────────────┐     the front door reads the request,
│  front door  │     and knows where it must go
└──────┬───────┘
       │                      🔒 = NetworkPolicy: who may come in?
       ├──────────────> 🔒 mart-banking ──────> 🔒 database
       └──────────────> 🔒 mart-sales
 ════════════════════════════════════════════════════════
   the Pod network, built by the CNI plug-in, carries it all
```

**In words:** the customer knows only one door. Behind it, the request is sent to the right app. Each app has its own lock. Under everything lies the network from the CNI plug-in.

### Where do you meet it at Paloma?

* **Cilium** is the network plug-in.
* **Apache APISIX** is the front door. It ends the encryption, checks who is logged in, and sends `/banking/...` to one service and `/auth/...` to another.
* **NetworkPolicies** say which service may call which.

---

## 2. Why Do We Use It?

### Why a front door?

You have twenty web apps. Without a front door you need twenty public addresses, twenty certificates, and twenty places where you check a login.

In a cloud, each Service of the type `LoadBalancer` can also cost money every month. With one front door you have one address, one bill, one place for certificates and one place for the login. The apps behind it need to know nothing about this.

A Service of the type `LoadBalancer` alone cannot do this job. It works on Layer 4: it sees "address and port", like a postal worker who reads only the envelope. To sort by `/banking` or `/auth`, somebody must open the letter. This is Layer 7.

### Why locks inside the building?

By default, **every Pod may call every other Pod**, in all namespaces. This is comfortable at the beginning.

Now imagine that an attacker gets into one small, forgotten app. From there, they can knock at the door of the database. With a NetworkPolicy, the database answers only the few apps that really need it. The attacker is still inside, but in a small room.

```
BEFORE:  every Pod  ──────────────>  database

AFTER:   mart-sales ──────────────>  database
         any other Pod ──> ✋ (silence)
```

**In words:** before, everybody can knock at the database. After, one app gets an answer, and all others hear nothing.

### What you gain

1. One address and one certificate for many apps.
2. A clear list of who may call whom.
3. A small mistake or a break-in in one app does not open all the others.

### When should you not use it?

* **NetworkPolicy for outgoing calls**: do not begin with this. First you must know every address that the app needs. Start with incoming calls.
* **A service mesh**: do not install one because it is modern. Install it when you have a need that you can name.
* **A front door for a tool that only you use**: `port-forward` is enough.

---

## 3. How Does It Work?

### 3.1 Who builds the network?

Kubernetes itself has no Pod network. It only describes what it needs: "each Pod gets an address, and all Pods reach each other." A plug-in must do it. The common language between Kubernetes and the plug-in is **CNI**.

When a Pod starts, this happens:

1. The kubelet asks the container runtime to create the Pod.
2. The runtime calls the plug-in: "Here is a new Pod. Connect it."
3. The plug-in gives it an address, and lays a virtual cable from the Pod to the node.

When the Pod ends, the plug-in removes the cable, and the address is free again.

The best-known plug-ins:

| Plug-in | In one sentence | Does it enforce NetworkPolicies? |
| :--- | :--- | :---: |
| **Flannel** | Small and simple | **No** |
| **Calico** | Common in companies, with strong rules | Yes |
| **Cilium** | Modern and quick, with good tools for watching traffic | Yes |
| **kindnet** | The one in your `kind` cluster | Yes, in newer versions of `kind` |

Look at the last column. **With a plug-in that knows no policies, your rules are accepted and do nothing.** No error, no warning. So always test a rule.

If a cluster has no plug-in at all, its nodes stay `NotReady`.

👉 **Now try 6.1.**

### 3.2 NetworkPolicy: three rules to remember

**Rule 1. No policy: everything is allowed.**

**Rule 2. As soon as one policy selects a Pod, only the listed calls are allowed.** All others are thrown away. The caller hears nothing, and sees `timed out`. (Lesson 0009: silence, not a clear no.)

**Rule 3. Policies add up.** One policy allows A, and another allows B. Then A and B are allowed. There is no "forbid" in a normal NetworkPolicy. You forbid something by *not* listing it.

Here is the smallest useful policy. It closes all Pods of a namespace for incoming calls:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: close-the-doors
spec:
  podSelector: {}        # {} means: all Pods in this namespace
  policyTypes:
    - Ingress            # we talk about incoming calls
```

There is no list of allowed calls. So nothing is allowed.

And this one opens one door again:

```yaml
spec:
  podSelector:
    matchLabels:
      app: web           # this lock is on the door of "web"
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: friend      # these visitors may come in
      ports:
        - protocol: TCP
          port: 8080            # and only through this door
```

There are two selectors, and beginners often mix them up. The upper one says **where the lock is**. The lower one, under `from`, says **who may come in**.

One more trap: `port` is the port of the **Pod** (8080), and not the port of the Service (80). At the moment of the check, the address has already been changed to the one of the Pod.

👉 **Now try 6.2 and 6.3.** You close a door, and open it for one friend.

### 3.3 The little dash that changes everything

You want: "Pods with `role: reader`, but only from the namespace `reporting`." Compare two versions.

**Version A: one dash.**

```yaml
from:
  - namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: reporting
    podSelector:
      matchLabels:
        role: reader
```

There is one entry in the list. Both conditions belong to it. It means **and**: the right namespace *and* the right label.

**Version B: two dashes.**

```yaml
from:
  - namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: reporting
  - podSelector:
      matchLabels:
        role: reader
```

There are two entries. It means **or**: *every* Pod of `reporting`, or Pods with `role: reader` in the policy's own namespace.

Version B is much more open, and no program will warn you. Count the dashes. Then test with a Pod that must *not* get in.

(The label `kubernetes.io/metadata.name` holds the name of the namespace. Kubernetes puts it on every namespace by itself.)

### 3.4 Outgoing calls, and the DNS trap

With `Egress` under `policyTypes` you limit what a Pod may call. A team writes: "The app may call only the database." It sounds right. A minute later nothing works, not even the database.

Why? The app calls the database *by name*. So it must first ask CoreDNS. This question is also an outgoing call. It was not on the list.

**If you limit outgoing calls, always allow DNS too**: port 53, with UDP and TCP, to the DNS Pods in `kube-system`. (UDP and TCP are two ways to send data. DNS uses both.)

👉 **Now try 6.4.** You step into this trap on purpose, and get out again.

### 3.5 The front door: rules and a worker

For the front door you need two things:

* An **Ingress**: an object with rules, such as "`shop.test` goes to the Service `web`".
* An **Ingress controller**: a program that reads the rules and does the work.

Think of a restaurant. The Ingress is the menu. The controller is the cook. A menu without a cook makes nobody full.

**This is the most common surprise.** You create an Ingress in a new cluster. `kubectl` says `created`. And nothing happens, because Kubernetes brings no controller along. This is on purpose: there are many good ones, and the choice is yours. You must install one. Well-known ones are Traefik, HAProxy, Contour and Apache APISIX. (The widely used project "Ingress-NGINX" has been retired. You will still meet it, but do not choose it for something new.)

In a cloud, there is a second kind of cook. Some controllers do not carry the traffic themselves. They set up a load balancer of the cloud for you. You have less to run, but you pay for it.

How does the controller know where a request should go? It reads two things:

1. the **host name**, such as `shop.test`. The browser sends it along in a line named `Host`.
2. the **path**, such as `/banking`.

So many websites can share one address.

What if no rule fits? Then the controller answers with its own `404` page. Or you name a Service for this case in the field `defaultBackend`, for example one with a friendly "page not found". This Service is called the **default backend**.

**The name must lead to the door.** The controller has one public address. In the DNS of your domain, you add one entry for each host name:

* an **A record**, if you have an address: `shop.example.com` → `192.0.2.80`;
* a **CNAME record**, if your cloud gives you a name and no address: `shop.example.com` → `lb-17.cloud.example`.

Many names may point to the same door. For a test without DNS, write a line such as `192.0.2.80 shop.example.com` into the file `/etc/hosts` on your own computer. Do not forget to remove it afterwards.

**Which rule wins?** If several paths fit, the longest one wins. `/a/pictures` beats `/a`.

**The path stays as it is.** A rule sends `/reports` to the app `reports`. The app then receives a request for `/reports`, and *not* for `/`. If it only knows `/`, it answers 404. Many controllers can cut the path off (**rewriting**). Be careful. The pages of the app often contain links such as `/login`. Without the first part, this link leads to a different app. It is safer to give each larger app its own host name: `reports.example.com`.

**Several Ingress objects become one.** The controller reads all Ingress objects and puts them together. This has some traps:

* An Ingress can only point to Services in its *own* namespace.
* But two teams in two namespaces can both write a rule for `shop.example.com`. If the rules contradict each other, there is no fixed answer to who wins. It depends on the controller. So decide in the company which team may use which name.
* A special note (annotation) usually holds for the *whole* Ingress object. If only one path needs it, put this path into a second Ingress object. And check notes twice: a typing mistake in a note gives no error.

👉 **Now try 6.5.** You install a controller, and put two apps behind one door.

### 3.6 HTTPS ends at the front door

Customers use `https://`. The connection is encrypted with **TLS**. For this the server needs two files: a **certificate** and a **private key**. In Kubernetes both are stored in a Secret (Lesson 0011).

Usually only the front door has them. It opens the encryption, reads the request, and passes it on inside the cluster. This is called **TLS termination**. The advantage: only one place must renew certificates. The price: behind the door, the request usually travels as plain, readable HTTP. If this is not acceptable for you, a *service mesh*, an extra layer between the Pods, can encrypt that part too (3.8).

Certificates run out after some months. Let a program renew them. **cert-manager** is widely used for this. It runs in the cluster, asks a certificate office such as Let's Encrypt, proves that the domain is yours, and writes the new certificate into the Secret. Let's Encrypt costs nothing.

If the Secret has a wrong name, the visitor often sees a warning in the browser, because the controller shows a certificate of its own.

### 3.7 The newer way: Gateway API

An Ingress is simple, but it can do little. Everything special was put into extra notes, and each controller had its own. So the Kubernetes project made a successor: the **Gateway API**. Ingress still works, but it gets no new features.

The Gateway API splits the work among three objects, and so among three people:

| Object | The question | Who usually writes it? |
| :--- | :--- | :--- |
| `GatewayClass` | What kind of door is on offer? | The people who run the platform |
| `Gateway` | Which door do we open, with which port and certificate? | The operations team |
| `HTTPRoute` | Which request goes to which app? | The team of the app |

**In words:** the team of an app can change its own route, and does not touch the door that all share.

You also need a controller here. The objects do not belong to a fresh cluster. They must be installed as CRDs (Lesson 0005).

Some products have their own objects too. At Paloma the rules for APISIX are written as `ApisixRoute`. The idea is the same: a host, a path, and a Service.

### 3.8 Do you need a service mesh?

A **service mesh** looks after the calls *between* Pods. It can encrypt each call, prove who is calling, repeat a failed call, and measure everything. The apps need no change.

It also brings many new parts that can fail. A good rule: **if you cannot say which problem it solves for you, you do not need it yet.** For many companies a network plug-in with policies and one front door are enough.

One more thing that a mesh can do: **mirroring**. It sends a copy of the real requests to a new version and throws its answers away. So you test with real traffic, and no customer notices. Be careful with requests that change something. The copy of an order must not be written into the real database a second time.

Identity is the other strong point. A first rule says "nobody may call anybody". Further rules then allow single calls, such as "the shop page may read from the price service". The mesh does not look at the address. It looks at a certificate that it gave to each service. One program needs an exception: the page that customers open. Their browsers have no such certificate.

---

### 🔎 Going deeper (optional, skip on first read): how CNI works on the node

Kubernetes itself does **not** create the virtual cables of a Pod (`veth` pairs, Lesson 0009) or assign Pod IPs. Instead, `kubelet` tells the container runtime (`containerd`), and `containerd` executes the **CNI plugin**.

1. **CNI Binaries (`/opt/cni/bin/`)**: Executable files installed on every node (for example `cilium-cni`, `calico`, `flannel`, `bridge`, `host-local`, `loopback`).
2. **CNI Config (`/etc/cni/net.d/`)**: A JSON file (such as `05-cilium.conflist` or `10-calico.conflist`) telling the runtime which plugin and **IPAM (IP Address Management)** driver to run.
3. **CNI Lifecycle (`ADD`, `DEL`, `CHECK`)**:
   * **Pod starts (`ADD`)**: `containerd` creates an empty network namespace (`netns`), then calls the CNI binary with `CNI_COMMAND=ADD`. The plugin creates the `veth` pair, asks IPAM for a free Pod IP (from a per-node CIDR like `10.0.1.0/24` or a dynamic IP pool), assigns the IP inside the Pod, and configures host routes/eBPF maps.
   * **Pod stops (`DEL`)**: `containerd` calls `CNI_COMMAND=DEL`. The plugin removes the `veth` pair, cleans up routes/eBPF entries, and returns the IP to IPAM.
   * **Health check (`CHECK`)**: Verifies the Pod's network interface and routes are still valid.

```
kubelet ──> containerd (creates Pod netns) ──> Reads /etc/cni/net.d/*.conflist
                                                       │
                                                       ▼
                                         Runs /opt/cni/bin/<cni-plugin> (ADD)
                                                       │
                       ┌───────────────────────────────┴───────────────────────────────┐
                       ▼                                                               ▼
             Allocates Pod IP (IPAM)                                     Wires veth + host routes/eBPF
```

**What this diagram shows:** `kubelet` and `containerd` delegate all Pod IP allocation and interface wiring to the CNI binary listed in `/etc/cni/net.d/`.

### 🔎 Going deeper (optional, skip on first read): comparing network plug-ins

| Feature | **Flannel** | **Calico** | **Cilium** (Used in Paloma) |
| :--- | :--- | :--- | :--- |
| **Main Mechanism** | Simple Linux bridge + **VXLAN** overlay (`flannel.1`) | BGP direct routing **or** IPIP / VXLAN overlay | **eBPF** programs on kernel socket and `tc` hooks |
| **Upstream `NetworkPolicy`?** | **No** by itself (accepts YAML, enforces nothing!). Since v0.25.5, an extra controller can be switched on (`netpol.enabled`) | **Yes** (`iptables`/eBPF + `GlobalNetworkPolicy` CRD) | **Yes** (identity-based eBPF + `CiliumNetworkPolicy` CRD) |
| **L7 HTTP/gRPC Policy?** | No | Limited / Envoy add-on | **Yes** (built-in Envoy L7 rules) |
| **BGP / L2 VIP Support** | No | BGP Pod routing + BGP LoadBalancer | **LB-IPAM** + **L2 ARP** + **BGP control plane** |
| **Observability** | Basic host tools (`tcpdump`) | Flow logs (Enterprise/OSS) | **Hubble** + `cilium-dbg monitor` |
| **Best Fit** | Tiny labs / learning | Classic routed data centers & strict policies | Modern production clusters needing speed, VIPs & visibility |

#### Overlay Networking vs. BGP Routed Networking

* **Overlay (VXLAN / IPIP)**: Wraps Pod packets inside outer node-to-node packets (UDP port `8472` for VXLAN). Works on **any** LAN or cloud network because switches only see node IPs. Tradeoff: small encapsulation overhead and lower MTU (`1450` instead of `1500`).
* **BGP Routed (No Overlay)**: Each node runs a BGP (Border Gateway Protocol) speaker that tells physical routers: *"Pod subnet `10.0.2.0/24` is behind node `192.0.2.103`."* No encapsulation overhead, full 1500 MTU, highest throughput—but requires physical/cloud routers that peer via BGP.

### 🔎 Going deeper (optional, skip on first read): how one address wanders between nodes (Cilium at Paloma)

In your own building there is no cloud that hands out public addresses. This block shows how Paloma solves it.

First, one word. **ARP** is the way computers in one local network find each other. One calls into the room: "Who has the address .219?" The right one answers: "Me!" Every other computer then sends its data there. A shared address is a **VIP** (Lesson 0009). At each moment exactly one node may answer for it. So the nodes need an agreement: a **Lease**. This is a small object in the cluster that says who has the job at the moment.

In the picture, **WAF** means Web Application Firewall: a filter against attacks, in front of the cluster. **XFF** is short for `X-Forwarded-For`, a line in the web request that holds the address of the customer.

```mermaid
flowchart TD
    Op["cilium-operator Deployment (LB-IPAM assigns 192.0.2.219)"] -->|Writes VIP to Service status| API["kube-apiserver"]
    API -->|Watch Leases & Services| K2["knode-02 cilium-agent (eBPF + L2 Lease Holder)"]
    API -->|Watch Leases & Services| K3["knode-03 cilium-agent (eBPF + L2 Standby)"]
    WAF["Transparent WAF (keeps real client IP)"] -->|"ARP who has .219 -> knode-02"| K2
    K2 -->|"externalTrafficPolicy: Local (No SNAT)"| APISIX["APISIX Pod on knode-02 (TLS ends, adds XFF)"]
    APISIX -->|"HTTP :8080 (allowed by NetworkPolicy)"| App["mart-pay-connector Pod"]
```

**Plain-text explanation of this architecture:**
1. **`cilium-operator` (Deployment)** watches LoadBalancer Services and picks an IP from a third-party `CiliumLoadBalancerIPPool` (LB-IPAM).
2. **`cilium-agent` (DaemonSet, one per node)** loads eBPF programs onto `ens34` and each Pod's `veth`. Rather than filtering by volatile IPs, Cilium assigns each set of Pod labels a numeric **security identity** and stores policies in fast kernel eBPF hash maps.
3. **Cilium L2 Announcer**: Eligible agents race for a Kubernetes `Lease` (`cilium-l2announce-apisix-apisix-gateway`). Only the **lease holder** answers ARP requests for `192.0.2.219`.
4. **Why `Local` + L2 Needs Care in Paloma**: Cilium's L2 announcer **does not check Pod readiness**. If the lease holder node has no ready APISIX Pod (for example, during a drain or pod crash), it still answers ARP for `.219` and **silently drops traffic**. That is why Paloma uses two separate controls:
   * `CiliumL2AnnouncementPolicy.spec.nodeSelector: {apisix.paloma.example/l2: "true"}` on worker nodes `knode-02`–`knode-05` (excluding control plane `knode-01` and `knode-06`).
   * `podAntiAffinity` (`requiredDuringSchedulingIgnoredDuringExecution`) + `replicaCount: 4` on the APISIX Deployment so each labelled worker hosts exactly one APISIX Pod.
   * **Maintenance Rule**: Always remove the `apisix.paloma.example/l2` label from a lease-holder node **first** (waiting ~15s for the lease to move) before draining or rebooting that node!

*(Note: In Paloma's current setup, `kubeProxyReplacement` is `false`, so `kube-proxy` iptables handles Service DNAT/SNAT while Cilium handles Pod routing, LB-IPAM, L2 announcements, and NetworkPolicy enforcement.)*

### 🔎 Going deeper (optional, skip on first read): the Gateway API in detail

`Ingress` gets no new features, because complex routing forced vendors into messy `annotations`. **Gateway API v1** has been stable since late 2023. It has its own version numbers, and is installed separately from Kubernetes. It uses a clean **three-role split**:
1. **Infrastructure Provider -> `GatewayClass`** (cluster-scoped): Declares which controller handles gateways (e.g., `io.cilium/gateway-controller` or `apisix`).
2. **Cluster / Platform Operator -> `Gateway`** (namespaced): Defines the listening ports (`80`, `443`), VIP/LoadBalancer, TLS certificate Secrets, and which namespaces may attach routes (`allowedRoutes`).
3. **Application Team -> `HTTPRoute` / `GRPCRoute` / `TLSRoute`**: Defines hostnames, path matches, header/URL-rewrite filters, traffic-splitting weights, and `backendRefs` to Services. (Cross-namespace backends require an explicit **`ReferenceGrant`** for security.)

### 🔎 Going deeper (optional, skip on first read): inside a service mesh

A **Service Mesh** manages **east-west** (Pod-to-Pod) traffic inside the cluster with L7 intelligence and zero-trust security, without changing application code.

* **Control Plane vs. Data Plane**:
  * **Control Plane** (`istiod`, Linkerd control plane, Cilium operator): Issues certificates, pushes routing/retry configs, and manages service identities.
  * **Data Plane**: Intercepts Pod packets to encrypt, route, retry, and measure metrics.
* **Three Data Plane Models**:
  1. **Sidecar Proxy (Classic Istio / Linkerd)**: Injects an Envoy or linkerd2-proxy container into **every Pod**. Since K8s v1.29 (on by default; stable since v1.33), **Native Sidecars** (`initContainers` with `restartPolicy: Always`) fix startup/shutdown ordering bugs where the app started before the proxy was ready. *Cost*: High memory/CPU across hundreds of Pods.
  2. **Ambient Mode (Istio Ambient)**: Removes per-Pod sidecars! Uses a lightweight shared per-node L4 proxy (**`ztunnel`**) for mTLS, and spins up an optional per-namespace L7 **Waypoint Proxy** only for namespaces that need L7 retries/routing.
  3. **Sidecarless eBPF (Cilium Service Mesh)**: Encrypts the traffic between nodes in the kernel (WireGuard or IPsec) and handles L3/L4 routing in eBPF. It uses a shared per-node Envoy proxy only when L7 HTTP features are configured. Note: encryption between nodes is not the same as mTLS between two Pods. Cilium has a separate feature for proving identities. Check its state in the documentation of your version.
* **Core Features**:
  * **mTLS & SPIFFE Identity**: Both client and server Pods verify X.509 certificates automatically rotated by the mesh, encoding identity as a **SPIFFE ID** (`spiffe://cluster.local/ns/mart-app/sa/mart-banking`).
  * **Resilience**: Automated **retries** on safe 503 errors, per-route **timeouts**, and **circuit breaking** (ejecting failing backend Pods so one slow service does not cascade into a full outage).
* **When a Service Mesh Is Unnecessary**: Do **not** install a Service Mesh if your cluster is small-to-medium, you do not need Pod-to-Pod mTLS/SPIFFE yet, or your CNI (Cilium) + API Gateway (APISIX) already solve your encryption, policy, and routing needs. A mesh adds real operational complexity.

---

## 4. Decision Trees

### 4.1 How does a request come in?

```
Who needs to reach the app?
│
├── Only other Pods                    ──> ClusterIP Service. No front door
├── Only me, for a test                ──> kubectl port-forward
└── Customers
    │
    ├── Is it a web app (HTTP)?
    │   ├── Is there already a front door in the company?
    │   │   └── Yes ──> use it, in its own way (at Paloma: ApisixRoute)
    │   ├── A new platform?
    │   │   └── Gateway API, with a controller that supports it
    │   └── A small cluster, or old files?
    │       └── Ingress, with a controller
    │
    └── Something else, such as a game?
        └── LoadBalancer Service
```

### 4.2 Which lock do I need?

```
What do I want to limit?
│
├── Who may call my Pod?              ──> NetworkPolicy with Ingress. Start here
├── What may my Pod call?             ──> NetworkPolicy with Egress. Do not forget DNS
├── Which web address may be called?  ──> a policy of the network plug-in
│   (allow GET, forbid DELETE)            (for example CiliumNetworkPolicy)
└── Each call must be encrypted and
    prove who it is                   ──> encryption in the plug-in, or a service mesh
```

**In words:** in both trees the first branch is the simplest one. Take the first one that fits.

### 🔎 Going deeper (optional, skip on first read): the full tree for a cluster in your own building

```
1. How do external clients enter the cluster?
   ├── Need L4 VIP on bare metal?
   │   ├── Nodes & WAF/clients share L2 VLAN ──> Cilium LB-IPAM + L2 Policy
   │   └── Traffic arrives across L3 routers ──> Cilium BGP Control Plane
   │
   ├── Need real client source IP at the Gateway Pod?
   │   ├── Transparent proxy/WAF preserves IP ──> externalTrafficPolicy: Local
   │   │   (+ 1 gateway Pod per L2-labelled node + label-removal before drain!)
   │   └── Upstream L7 proxy adds XFF header  ──> Cluster + trusted proxy IP
   │
   └── Which L7 routing API should you write?
       ├── Existing working gateway CRDs (APISIX ApisixRoute) ──> Keep them
       ├── New platform wanting portability & role split      ──> Gateway API v1
       └── Legacy manifests only                              ──> Ingress v1

2. How should you secure Pod-to-Pod traffic?
   ├── Need port/namespace allow-lists (8080, 50051, 5432)?
   │   └── Upstream NetworkPolicy (Ingress first; add Egress ONLY with DNS :53!)
   ├── Need HTTP method/path filtering inside the cluster?
   │   └── CiliumNetworkPolicy (L7 Envoy rule)
   └── Need automated Pod-to-Pod mTLS, SPIFFE IDs & L7 circuit breaking everywhere?
       ├── Already running Cilium? ──> Evaluate Cilium WireGuard / Service Mesh
       └── Need full Istio L7 mesh? ──> Istio Ambient (or Native Sidecars)
```

**In words:** first decide how the public address is announced, then how the customer's address is kept, then which rules you write. The second part is about locks between Pods.

---

## 5. Tradeoffs

### 5.1 Three ways to write the rules of the front door

| | `Ingress` | A product's own objects, such as `ApisixRoute` | Gateway API |
| :--- | :--- | :--- | :--- |
| **Easy to learn?** | Yes, one object | Medium | Three objects |
| **What can it do?** | Host, path, HTTPS | Everything that the product can | Much, also sharing traffic between versions |
| **Can I change the controller later?** | Mostly | No | Yes, mostly |
| **Future** | Works, but gets nothing new | Depends on the product | This is where the work goes |

### 5.2 How strict should the locks be?

| | No policies | Only incoming | Incoming and outgoing |
| :--- | :--- | :--- | :--- |
| **Safety** | None | Good | Best |
| **Work** | None | Little: "who calls me?" | Much: every single destination |
| **Typical accident** | A break-in spreads | One forgotten caller | DNS is blocked |

### 🔎 Going deeper (optional, skip on first read): service mesh approaches

| Dimension | Sidecar (Istio / Linkerd) | Istio Ambient (`ztunnel` + Waypoint) | Sidecarless eBPF (Cilium) | No Mesh (CNI + Gateway) |
| :--- | :--- | :--- | :--- | :--- |
| **Pod Memory Overhead** | High (1 proxy per Pod) | Low-Medium (per-node + optional L7) | Low (shared kernel + node Envoy) | **Lowest** |
| **Encryption and identity** | mTLS built-in | mTLS built-in | Encryption between nodes (WireGuard/IPsec); proof of identity is a separate feature | Manual, in the app |
| **L7 Retries & Circuit Breaking** | Full | With Waypoint proxy | With Envoy L7 | At API Gateway only |
| **Operational Complexity** | High | Medium | Medium | **Low** |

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

**Step 3.** Is your `kind` new enough for policies?

```bash
kind version
```

**What you should see:** `v0.24` or higher. Older versions accept policies and ignore them. Then update `kind`, delete the cluster with `kind delete cluster --name shop`, and create it again. (The cluster keeps the plug-in it was born with. So a new `kind` alone does not help an old cluster.)

**Step 4.** Bring the image into the cluster. If it does not exist, build it again (Lesson 0003, Section 6.3).

```bash
kind load docker-image shop-api:1.0 --name shop
```

**Step 5.** Create a namespace. If it says `AlreadyExists`, go on.

```bash
kubectl create namespace door-lab
```

**Step 6.** Make it the normal place for your commands.

```bash
kubectl config set-context --current --namespace=door-lab
```

**Step 7.** Start an app, and a Service in front of it.

```bash
kubectl create deployment web --image=shop-api:1.0
```

```bash
kubectl expose deployment web --port=80 --target-port=8080
```

**Step 8.** Start two visitors. One has the label `role=friend`, and the other one does not.

```bash
kubectl run friend --image=curlimages/curl --labels=role=friend --command -- sleep 36000
```

```bash
kubectl run stranger --image=curlimages/curl --labels=role=stranger --command -- sleep 36000
```

**Step 9.** Wait until all three Pods are `1/1 Running`. Repeat the command until they are.

```bash
kubectl get pods --show-labels
```

**Step 10.** Can both visitors come in?

```bash
kubectl exec friend -- curl -s -S -m 5 http://web
```

```bash
kubectl exec stranger -- curl -s -S -m 5 http://web
```

**What you should see:** the greeting, twice. There is no policy, so everything is allowed. (`-m 5` means: give up after five seconds.)

Too fast? `container not found` means that the visitor has not started yet. An error with `connect` means that `web` has not started yet. Go back to step 9.

Always do this test first. If a call does not work *before* the policy, the policy is not guilty.

### 6.2 Close the door

**Step 1.** Make a folder and a file.

```bash
mkdir -p ~/devops-lab/0010
```

```bash
cd ~/devops-lab/0010
```

```bash
nano close.yaml
```

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: close-the-doors
spec:
  podSelector: {}
  policyTypes:
    - Ingress
```

**Step 2.** Send it.

```bash
kubectl apply -f close.yaml
```

**Step 3.** Try again, as the friend.

```bash
kubectl exec friend -- curl -s -S -m 5 http://web
```

**What you should see:** five seconds of silence. Then an error with `timed out`. Nobody says "no". The packets are thrown away.

If the greeting still comes, wait a few seconds and try again. If it still comes, your cluster is too old (step 3 in 6.1).

### 6.3 Open it for one friend

**Step 1.** Write the second policy. The first one stays active.

```bash
nano open-for-friend.yaml
```

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: open-for-friend
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: friend
      ports:
        - protocol: TCP
          port: 8080
```

**Step 2.** Send it.

```bash
kubectl apply -f open-for-friend.yaml
```

**Step 3.** Test both visitors.

```bash
kubectl exec friend -- curl -s -S -m 5 http://web
```

```bash
kubectl exec stranger -- curl -s -S -m 5 http://web
```

**What you should see:** the friend gets the greeting. The stranger gets `timed out`. If the friend is still locked out, wait a few seconds and try once more.

Both policies are active at the same time. The first allows nothing, and the second allows the friend. Added together: the friend may come in.

**Step 4.** Let Kubernetes read the rule to you.

```bash
kubectl describe networkpolicy open-for-friend
```

**What you should see:** the rule in almost plain English: `Allowing ingress traffic`, `To Port: 8080/TCP`, `From: PodSelector: role=friend`.

**Step 5.** Make the classic mistake. In `open-for-friend.yaml`, change `port: 8080` to `port: 80`, and apply it.

```bash
kubectl apply -f open-for-friend.yaml
```

Wait a few seconds, and test the friend as in step 3.

**What you should see:** `timed out`. The rule must name the port of the Pod, and not the port of the Service.

**Step 6.** Repair it. Change `port` back to `8080`, apply it, and test the friend again. **Go on only when the greeting is back.** Section 6.4 needs it.

### 6.4 The DNS trap

Now we limit what the friend may *call*.

**Step 1.** Write the policy.

```bash
nano friend-out.yaml
```

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: friend-out
spec:
  podSelector:
    matchLabels:
      role: friend
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: web
      ports:
        - protocol: TCP
          port: 8080
```

In words: "The friend may call only `web`, port 8080." It sounds complete.

**Step 2.** Send it, and wait a few seconds.

```bash
kubectl apply -f friend-out.yaml
```

**Step 3.** Test.

```bash
kubectl exec friend -- curl -s -S -m 5 http://web
```

**What you should see:** an error with `Resolving timed out`, or `Could not resolve host`. Read the word "resolve". It is about the *name*. The friend may not ask the phone book.

**Step 4.** Is `web` itself still reachable? Look up its address.

```bash
kubectl get service web
```

Now call this address, without the name. Use the `CLUSTER-IP` from your own output instead of `10.96.71.12`.

```bash
kubectl exec friend -- curl -s -S -m 5 http://10.96.71.12
```

**What you should see:** the greeting. This proves it: only DNS is missing.

**Step 5.** Add the missing part at the very end of `friend-out.yaml`. The dash before `to` must be at the same column as the dash before the first `to`.

```yaml
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

Look at the dashes: `namespaceSelector` and `podSelector` belong to *one* entry. So it means: the DNS Pods, *and* only in `kube-system`.

**Step 6.** Apply it, wait a few seconds, and test with the name.

```bash
kubectl apply -f friend-out.yaml
```

```bash
kubectl exec friend -- curl -s -S -m 5 http://web
```

**What you should see:** the greeting. If `apply` says `error parsing`, compare the columns with the first entry.

### 6.5 Two apps behind one front door

**Step 1.** Remove the three policies. They would also keep out the front door.

```bash
kubectl delete networkpolicy --all
```

**Step 2.** Start a second app, with another greeting.

```bash
kubectl create deployment pay --image=shop-api:1.0
```

```bash
kubectl set env deployment/pay GREETING="Hello from the pay desk"
```

```bash
kubectl expose deployment pay --port=80 --target-port=8080
```

**Step 3.** Write the rules.

```bash
nano ingress.yaml
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: front-door
spec:
  ingressClassName: contour
  rules:
    - host: web.shop.test
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
    - host: pay.shop.test
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: pay
                port:
                  number: 80
```

In words: "Who asks for `web.shop.test` goes to the Service `web`. Who asks for `pay.shop.test` goes to `pay`." `Prefix` with `/` means: all paths. The port is the one of the *Service* this time.

**Step 4.** Send it.

```bash
kubectl apply -f ingress.yaml
```

```bash
kubectl get ingress
```

**What you should see:** the object is there. But nobody works with it yet. We have a menu and no cook.

**Step 5.** Install a cook. We use **Contour**. It is an Ingress controller that can be installed with one command. It downloads its files from the internet.

```bash
kubectl apply -f https://projectcontour.io/quickstart/contour.yaml
```

You are applying a file from the internet here. In your practice cluster this is fine. In a company you download it first, read it, and store it in Git. If the address no longer works, look for "Getting started" on the website of Contour.

**Step 6.** Wait until its Pods run. This can take some minutes.

```bash
kubectl get pods -n projectcontour
```

**What you should see:** Pods named `contour-...` and `envoy-...`, all `Running`, and `envoy` with `2/2`. A Pod named `contour-certgen-...` is `Completed`. That is right, it had only one task. Some Pods may show `ContainerCreating` or a restart at first. Wait.

**Step 7.** Open a tunnel to the front door. Leave this window open.

```bash
kubectl port-forward -n projectcontour service/envoy 8888:80
```

**Step 8.** In a second window, visit the first app. `-H` sends a header along. We say which website we want, because these names do not exist in the real DNS.

```bash
curl -H "Host: web.shop.test" http://localhost:8888
```

**What you should see:** `Hello from shop-api | version 1.0 | ...`

Too fast? `Connection refused` or `Empty reply` means that the front door is not ready. Wait, start the tunnel again, and repeat.

**Step 9.** Visit the second one. Same address, same port, another name.

```bash
curl -H "Host: pay.shop.test" http://localhost:8888
```

**What you should see:** `Hello from the pay desk | version 1.0 | ...`

**Step 10.** Ask for a website that has no rule.

```bash
curl -i -H "Host: other.shop.test" http://localhost:8888
```

**What you should see:** `404 Not Found`. This answer comes from the front door itself. Remember it: a 404 does not always come from your app.

In `kubectl get ingress` the column `ADDRESS` can stay empty here. In `kind` nobody hands out outside addresses (Lesson 0009, Section 3.5). In a company, an empty `ADDRESS` is often a sign that no controller feels responsible.

Stop the tunnel with Ctrl + C.

### 6.6 Clean up (at the very end)

Exercise E1 in Section 12 uses these objects. Do it first.

```bash
kubectl delete namespace door-lab
```

```bash
kubectl delete -f https://projectcontour.io/quickstart/contour.yaml
```

```bash
kubectl config set-context --current --namespace=default
```

Keep the cluster for Lesson 0011.

### 6.7 Read along: look around at a company

> You can skip 6.7 to 6.10 on the first read. The names come from Paloma. Many of these commands need Cilium or APISIX, and do not work in your `kind` cluster.

#### 1. Check Cilium DaemonSet Health
```bash
kubectl get ds cilium -n kube-system -o wide
```
**What you should see:** `DESIRED` equals `READY` (e.g., `6` of `6` on `knode-01`–`knode-06`).

```bash
kubectl exec -n kube-system ds/cilium -c cilium-agent -- cilium-dbg status --brief
```
**What you should see:** One line ending in `OK` (note: Cilium v1.15+ renamed the in-pod CLI from `cilium` to `cilium-dbg`).

#### 2. Check LoadBalancer IP Pool and L2 Lease Holder
```bash
kubectl get ciliumloadbalancerippools
```
**What you should see:** `DISABLED: false`, `CONFLICTING: False`, and `IPS AVAILABLE` showing free VIPs. (`CONFLICTING: True` means two pools overlap and allocation stops.)

```bash
kubectl get nodes -L apisix.paloma.example/l2
```
**What you should see:** Only eligible workers (`knode-02`–`knode-05`) show `true` in the `L2` column.

```bash
kubectl get leases -n kube-system | grep l2announce
```
**What you should see:** `cilium-l2announce-apisix-apisix-gateway` with the current `HOLDER` node (must be one of the `L2=true` workers).

#### 3. Check Gateway Service & APISIX Pods
```bash
kubectl describe svc apisix-gateway -n apisix
```
**What you should see:** `Type: LoadBalancer`, `LoadBalancer Ingress: 192.0.2.219`, `External Traffic Policy: Local`, and a `HealthCheck NodePort` (`3xxxx`).

```bash
kubectl get pods -n apisix -l app.kubernetes.io/name=apisix -o wide
```
**What you should see:** 4 `Running` (`1/1`) Pods, one each on `knode-02`, `knode-03`, `knode-04`, and `knode-05`.

#### 4. List Routes and NetworkPolicies
```bash
kubectl get apisixroutes,networkpolicies,ciliumnetworkpolicies -A
```
**What you should see:** Active `ApisixRoute` objects in `mart-app` and any applied `NetworkPolicy` or `CiliumNetworkPolicy` objects. (`No resources found` for NetworkPolicies means Pods currently allow all traffic.)

```bash
kubectl get gatewayclasses,gateways,httproutes -A
```
**What you should see:** Gateway API resources if Gateway API CRDs are installed (or `the server doesn't have a resource type` if not yet installed).

### 6.8 Read along: test connections

#### 1. Verify Real Client IP in `mart-panel` Logs (Human Inspection)
```bash
kubectl logs -n mart-app deploy/mart-panel --tail=40
```
**What you should see:** Read the last quoted field (`$http_x_forwarded_for`) by eye. If every line ends with `"10.0.0.200"`, SNAT is hiding client IPs. If you see varied public client IPs, real client IPs are arriving!

#### 2. Verify Exactly One Node Answers ARP for the VIP (Run on a LAN Node)
```bash
arping -c 5 -I ens34 192.0.2.219
```
**What you should see:** All 5 replies coming from the **exact same MAC address** (the current lease holder). Two different MACs means an IP conflict on the LAN.

#### 3. Probe `NetworkPolicy` Behavior from a Specific Namespace
```bash
kubectl run np-probe --rm -it --restart=Never -n mart-app --image=nicolaka/netshoot -- nc -zvw3 mart-sales 50051
```
**What you should see:** `succeeded!` if allowed, or `timed out` after 3 seconds if a `NetworkPolicy` silently drops the connection. (Always launch `np-probe` inside the **source namespace** you want to test, such as `-n apisix` vs. `-n mart-app`.)

### 6.9 Read along: move the public address before you restart a node

Read the 🔎 block "how one address wanders between nodes" first. The short version: one node answers for the public address. If you empty this node, the address must move *before*.

> ⚠️ These commands change a cluster with customers on it. In namespaces that ArgoCD looks after, changes by hand are taken back (Lesson 0014). There you change the files in Git.

#### Moving the VIP Safely Before Draining a Lease-Holder Node (Step-by-Step)
1. Check who currently holds the L2 VIP lease:
   ```bash
   kubectl get leases -n kube-system | grep l2announce
   ```
   **What you should see:** Suppose `knode-03` is listed as `HOLDER`.
2. Remove the L2 label from `knode-03` **before** draining or rebooting it:
   ```bash
   kubectl label node knode-03 apisix.paloma.example/l2-
   ```
   **What you should see:** `node/knode-03 unlabeled`.
3. Confirm a different labelled worker wins the lease (~15 seconds):
   ```bash
   kubectl get leases -n kube-system | grep l2announce
   ```
   **What you should see:** `HOLDER` changes to `knode-02`, `knode-04`, or `knode-05`.
4. Verify external HTTPS still returns `200`:
   ```bash
   curl -sI https://paloma.example/
   ```
   **What you should see:** `HTTP/2 200` (or expected app redirect). Only now is it safe to `kubectl drain knode-03 --ignore-daemonsets`.
5. After maintenance, once `knode-03`'s APISIX Pod is `1/1 Running` again, restore the label:
   ```bash
   kubectl label node knode-03 apisix.paloma.example/l2=true
   ```
   **What you should see:** `node/knode-03 labeled`.

#### Dry-Run Validate a NetworkPolicy Against the API Server
```bash
kubectl apply --dry-run=server -f networkpolicy.yaml
```
**What you should see:** `networkpolicy.networking.k8s.io/<name> created (server dry run)`.

#### Check the result, and the state of the Gateway API

```bash
kubectl get gateway -A
```
**What you should see:** `PROGRAMMED: True` and an `ADDRESS` assigned.

```bash
kubectl describe httproute banking -n mart-app
```
**What you should see:** Under `Status.Parents`, `Accepted: True` and `ResolvedRefs: True`. (`ResolvedRefs: False` means a missing backend Service or missing cross-namespace `ReferenceGrant`.)

```bash
kubectl describe networkpolicy mart-pay-connector-ingress -n mart-app
```
**What you should see:** Plain-English summary of `PodSelector`, `Allowing ingress traffic` sources, and ports.

### 6.10 🔎 Going deeper (optional, read along): inside Cilium

#### 1. Inspect Cilium eBPF Endpoints & Watch Live Policy Drops
First find the Cilium Pod on the destination node:
```bash
kubectl get pods -n kube-system -l k8s-app=cilium -o wide
```
**What you should see:** One `cilium-xxxxx` Pod per node. Pick the Pod running on the node where your target Pod lives.

List local endpoints and check whether Policy Enforcement is `Enabled` or `Disabled`:
```bash
kubectl exec -n kube-system <cilium-pod> -c cilium-agent -- cilium-dbg endpoint list
```
**What you should see:** Each local Pod's `ENDPOINT` ID, `IDENTITY`, and `POLICY (ingress)` / `POLICY (egress)`.

Watch live dropped packets (press `Ctrl+C` to stop):
```bash
kubectl exec -n kube-system <cilium-pod> -c cilium-agent -- cilium-dbg monitor --type drop
```
**What you should see:** Lines like `xx drop (Policy denied) ... identity 30562->40211: 10.0.2.14:41822 -> 10.0.3.57:50051 tcp SYN`, proving a NetworkPolicy dropped the packet.

#### 2. Verify eBPF Attachment and `cilium_host` on a Worker Node
```bash
sudo bpftool net show dev ens34
```
**What you should see:** `tcx/ingress cil_from_netdev` attached to `ens34`.

```bash
ip -br addr show cilium_host
```
**What you should see:** `cilium_host@cilium_net UP 10.0.0.200/32` (the node's internal Pod-CIDR router IP).

#### Advanced (optional): three facts in one line

> Normally, reading `kubectl logs` or `kubectl describe svc` by eye is faster and less error-prone. Use `jsonpath` only when scripting a single compact status check across fields.

```bash
kubectl get svc apisix-gateway -n apisix -o jsonpath='{.spec.externalTrafficPolicy} {.spec.healthCheckNodePort} {.status.loadBalancer.ingress[0].ip}{"\n"}'
```
**What you should see:** `Local 3xxxx 192.0.2.219`.

---

## 7. Config Line by Line

Read 7.1 and 7.2 first. They are the two that you will write yourself. The rest is for later.

### 7.1 A complete NetworkPolicy
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: mart-pay-connector-policy
  namespace: mart-app
spec:
  podSelector:
    matchLabels:
      app: mart-pay-connector
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: apisix
    ports:
    - protocol: TCP
      port: 8080                  # Container port (after Service DNAT!)
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: mart-app
    ports:
    - protocol: TCP
      port: 50051                 # Sibling gRPC calls inside mart-app
  egress:
  - to:                           # Always allow DNS, port 53
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
      podSelector:                # Same "-" item = AND!
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
  - to:
    - podSelector:
        matchLabels:
          cnpg.io/cluster: store-pg
    ports:
    - protocol: TCP
      port: 5432
```

**In words:**

* **The lock** (`podSelector`) is on the Pods `app: mart-pay-connector`. This is an app that talks to partner companies.
* **`policyTypes`** names both directions. So everything that is not listed is closed, inside and out.
* **First `ingress` entry**: Pods from the namespace `apisix`, the front door, may call port 8080.
* **Second `ingress` entry**: Pods from its own namespace may call port 50051. The apps use it to talk to each other with gRPC (Lesson 0009, Section 7.1).
* **First `egress` entry**: it may ask the DNS Pods. Look at the comment "AND": both selectors belong to one dash.
* **Second `egress` entry**: it may call the Pods of the database `store-pg`, port 5432.
* What is missing? Any call to the outside. An app that talks to partner companies would need one more entry. You see how quickly one is forgotten.

### 7.2 An Ingress with HTTPS
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: paloma-ingress
  namespace: mart-app
spec:
  ingressClassName: apisix        # Which Ingress Controller implements this
  tls:
  - hosts:
    - paloma.example                   # Must match SNI hostname
    secretName: paloma-tls        # Secret type kubernetes.io/tls in mart-app
  rules:
  - host: paloma.example
    http:
      paths:
      - path: /banking
        pathType: Prefix          # Matches /banking and /banking/...
        backend:
          service:
            name: mart-banking
            port:
              number: 80
```

**In words:**

* **`ingressClassName`** says which controller should do the work. If no controller has this name, nothing happens. If you leave the line out, the class that is marked as the default is used. With two controllers and no default, it is not clear who feels responsible: perhaps nobody, perhaps both.
* **`tls`** says: for `paloma.example`, use the certificate from the Secret `paloma-tls`. It must be in the same namespace.
* **`rules`** says: a request for the host `paloma.example`, with a path that begins with `/banking`, goes to the Service `mart-banking`, port 80.
* The app receives the path *with* `/banking`. If it does not expect this, the path must be cut. Each controller has its own way to do so.

### 🔎 Going deeper (optional, skip on first read): three more files from the platform

#### A. The pool of public addresses, and who may announce them (Cilium)
```yaml
apiVersion: cilium.io/v2alpha1   # Cilium 1.18 and newer: cilium.io/v2
kind: CiliumLoadBalancerIPPool
metadata:
  name: ip-pool
spec:
  blocks:                         # Inclusive VIP range (keep outside DHCP!)
  - start: "192.0.2.219"
    stop: "192.0.2.230"
---
apiVersion: cilium.io/v2alpha1
kind: CiliumL2AnnouncementPolicy
metadata:
  name: l2-announcement-policy
spec:
  externalIPs: true               # Announce Service.spec.externalIPs
  loadBalancerIPs: true           # Announce LB-IPAM VIPs (like .219)
  interfaces:                     # LAN NIC(s) where ARP is answered
  - ens34
  nodeSelector:                   # Only labelled workers may win the lease
    matchLabels:
      apisix.paloma.example/l2: "true"
```

**In words:** the first object says which addresses may be handed out. The second says which nodes may answer for them: only those with the label `apisix.paloma.example/l2: "true"`, and only through the network card `ens34`.

#### B. The same rule for APISIX: an `ApisixRoute`
```yaml
apiVersion: apisix.apache.org/v2
kind: ApisixRoute
metadata:
  name: mart-banking-route
  namespace: mart-app
spec:
  ingressClassName: apisix        # Targets APISIX ingress controller
  http:
  - name: mart-banking-main
    match:
      hosts: [paloma.example]
      paths: [/banking/*]
    plugin_config_name: mart-forward-auth   # Shared ApisixPluginConfig
    backends:
    - serviceName: mart-banking
      servicePort: 80             # Service port (not container port!)
    plugins:
    - name: proxy-rewrite
      enable: true
      config:
        regex_uri: ["^/banking/(.*)", "/$1"]
```

**In words:** requests for `paloma.example/banking/...` go to the Service `mart-banking`, port 80. `plugin_config_name` adds the shared check "is this person logged in?". `proxy-rewrite` cuts off `/banking`, so that the app sees only the rest of the path. The strange text is a pattern: "take everything after `/banking/`, and keep only this."

#### C. The same rule with the Gateway API
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: cilium
spec:
  controllerName: io.cilium/gateway-controller
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: edge
  namespace: apisix
spec:
  gatewayClassName: cilium
  listeners:
  - name: https
    protocol: HTTPS
    port: 443
    hostname: "paloma.example"
    tls:
      mode: Terminate
      certificateRefs:
      - kind: Secret
        name: paloma-tls
    allowedRoutes:
      namespaces:
        from: Selector            # Safer than "All"; default is "Same"
        selector:
          matchLabels:
            kubernetes.io/metadata.name: mart-app
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: banking
  namespace: mart-app
spec:
  parentRefs:
  - name: edge
    namespace: apisix
    sectionName: https
  hostnames: ["paloma.example"]
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /banking
    filters:
    - type: URLRewrite
      urlRewrite:
        path:
          type: ReplacePrefixMatch
          replacePrefixMatch: /
    backendRefs:
    - name: mart-banking
      port: 80
```

**In words:** three objects, separated by `---`. The class says who does the work. The Gateway opens port 443 with a certificate, and accepts only routes from the namespace `mart-app`. The HTTPRoute hangs itself on this door with `parentRefs`, and names host, path and target.

### 🔎 Going deeper (optional, use it like a dictionary): the fields in detail

```text
FIELD: Ingress.spec.ingressClassName
TYPE: string
MEANING: Selects which Ingress Controller manages this Ingress resource.
EXPECTED VALUES: Name of an existing IngressClass (e.g., nginx, traefik, apisix). Optional if a cluster default IngressClass exists.
EXAMPLE: ingressClassName: apisix
WHY IT EXISTS: Allows multiple Ingress Controllers to coexist in the same cluster without fighting over objects.
OPERATIONAL USE: Always set explicitly so manifests behave predictably across lab and prod clusters.
OUTPUT INTERPRETATION: Shown under the CLASS column of kubectl get ingress.
TROUBLESHOOTING: If kubectl get ingress shows empty ADDRESS forever, check that a controller matching ingressClassName is running.
RELATED FIELDS: IngressClass.spec.controller, Ingress.spec.rules
```

```text
FIELD: Ingress.spec.tls[]
TYPE: array of objects (hosts: []string, secretName: string)
MEANING: Configures HTTPS certificates and hostnames for TLS termination at the Ingress Controller.
EXPECTED VALUES: secretName referencing a kubernetes.io/tls Secret in the same namespace as the Ingress. Optional.
EXAMPLE:
  tls:
  - hosts: [paloma.example]
    secretName: paloma-tls
WHY IT EXISTS: Centralizes HTTPS certificate management at the edge instead of inside every application Pod.
OPERATIONAL USE: Often paired with cert-manager annotations to renew TLS Secrets automatically.
OUTPUT INTERPRETATION: Port 443 appears in the PORTS column of kubectl get ingress.
TROUBLESHOOTING: Browser shows a fake/default self-signed cert if secretName is missing, misspelled, or lacks tls.crt/tls.key.
RELATED FIELDS: Secret.type (kubernetes.io/tls), Ingress.spec.rules[].host
```

```text
FIELD: GatewayClass.spec.controllerName
TYPE: string
MEANING: Unique domain-style identifier naming the controller implementation for this GatewayClass.
EXPECTED VALUES: Controller-specific string (e.g., io.cilium/gateway-controller, gateway.envoyproxy.io/gatewayclass-controller). Required.
EXAMPLE: controllerName: io.cilium/gateway-controller
WHY IT EXISTS: Ties the cluster-wide GatewayClass blueprint to the exact controller binary watching the API server.
OPERATIONAL USE: Created once by the infrastructure team; verify status Accepted=True before creating Gateways.
OUTPUT INTERPRETATION: Shown in kubectl get gatewayclasses under CONTROLLER and ACCEPTED columns.
TROUBLESHOOTING: ACCEPTED=False or Unknown means the controller is not installed or controllerName has a typo.
RELATED FIELDS: Gateway.spec.gatewayClassName, GatewayClass.status.conditions
```

```text
FIELD: Gateway.spec.listeners[].allowedRoutes
TYPE: object (namespaces: {from, selector}, kinds)
MEANING: Controls which namespaces and route types may attach to this Gateway listener.
EXPECTED VALUES: namespaces.from: Same (default), All, or Selector. Optional; defaults to Same.
EXAMPLE:
  allowedRoutes:
    namespaces:
      from: Selector
      selector:
        matchLabels:
          kubernetes.io/metadata.name: mart-app
WHY IT EXISTS: Prevents random teams in other namespaces from attaching routes onto the production Gateway without permission.
OPERATIONAL USE: Platform operators keep Gateway in apisix/infra namespace and use Selector to allow mart-app routes.
OUTPUT INTERPRETATION: Rejected cross-namespace HTTPRoutes show Accepted=False (NotAllowedByListeners) in their status.
TROUBLESHOOTING: A route in mart-app failing to attach to a Gateway in apisix usually forgot allowedRoutes.namespaces.from: Selector/All.
RELATED FIELDS: HTTPRoute.spec.parentRefs, Gateway.status.listeners[].attachedRoutes
```

```text
FIELD: HTTPRoute.spec.parentRefs[] and HTTPRoute.spec.rules[].backendRefs[]
TYPE: arrays of objects
MEANING: parentRefs attaches the route to a Gateway listener; backendRefs sends matched HTTP requests to target Services.
EXPECTED VALUES: parentRefs: {name, namespace, sectionName}. backendRefs: {name, port, weight}.
EXAMPLE:
  parentRefs:
  - name: edge
    namespace: apisix
    sectionName: https
WHY IT EXISTS: Decouples route owners (app teams) from edge infrastructure (Gateway) and lets one rule split traffic across Services by weight.
OPERATIONAL USE: Inspect status.parents[] with kubectl describe httproute to confirm Accepted=True and ResolvedRefs=True.
OUTPUT INTERPRETATION: ResolvedRefs=False indicates a missing backend Service, bad port, or missing cross-namespace ReferenceGrant.
TROUBLESHOOTING: 404 responses usually mean hostnames or path matches didn't match, or parentRefs pointed to a wrong sectionName.
RELATED FIELDS: Gateway.spec.listeners[].name, ReferenceGrant.spec
```

```text
FIELD: NetworkPolicy.spec.podSelector
TYPE: LabelSelector object (matchLabels / matchExpressions)
MEANING: Chooses which Pods inside the policy's own namespace are protected/restricted by this policy.
EXPECTED VALUES: Any label selector; {} selects ALL Pods in that namespace. Required field (may be {}).
EXAMPLE:
  podSelector:
    matchLabels:
      app: mart-pay-connector
WHY IT EXISTS: Scopes firewall enforcement precisely to one workload or the entire namespace (default deny).
OPERATIONAL USE: Always run kubectl get pods -n <ns> --show-labels to confirm your podSelector selects the intended Pods.
OUTPUT INTERPRETATION: Shown under PodSelector in kubectl describe networkpolicy and flips Cilium endpoint POLICY to Enabled.
TROUBLESHOOTING: An empty pod match list means a label typo—the policy enforces nothing!
RELATED FIELDS: NetworkPolicy.spec.policyTypes, NetworkPolicy.metadata.namespace
```

```text
FIELD: NetworkPolicy.spec.policyTypes
TYPE: array of strings
MEANING: Declares whether this policy isolates Ingress, Egress, or both for the selected Pods.
EXPECTED VALUES: ["Ingress"], ["Egress"], or ["Ingress", "Egress"]. Optional (inferred if omitted, but always set explicitly!).
EXAMPLE:
  policyTypes:
  - Ingress
WHY IT EXISTS: Lets you lock down inbound traffic without accidentally blocking outbound DNS, Postgres, or NATS.
OPERATIONAL USE: Keep as ["Ingress"] until you have mapped every outbound dependency including CoreDNS port 53.
OUTPUT INTERPRETATION: Listed in kubectl describe networkpolicy under PolicyTypes.
TROUBLESHOOTING: Adding "Egress" with empty egress rules immediately blocks all outbound connections including DNS!
RELATED FIELDS: NetworkPolicy.spec.ingress, NetworkPolicy.spec.egress
```

```text
FIELD: NetworkPolicy.spec.ingress[].from[] and egress[].to[] (podSelector / namespaceSelector / ipBlock)
TYPE: array of NetworkPolicyPeer objects
MEANING: Defines allowed source peers (for ingress) or destination peers (for egress) using Pod labels, Namespace labels, or CIDRs.
EXPECTED VALUES: Combinations of podSelector, namespaceSelector, and ipBlock ({cidr, except}).
EXAMPLE:
  from:
  - namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: apisix
WHY IT EXISTS: Enables dynamic label-based firewall rules across changing Pod IPs plus static CIDR rules for external subnets.
OPERATIONAL USE: Remember: fields in ONE "-" item = AND; separate "-" items = OR. Ports match the Pod's container port, not Service port.
OUTPUT INTERPRETATION: Printed cleanly under "Allowing ingress traffic" in kubectl describe networkpolicy.
TROUBLESHOOTING: Putting namespaceSelector and podSelector as two separate "-" items accidentally allows ALL Pods in the namespace!
RELATED FIELDS: NetworkPolicy.spec.ingress[].ports, NetworkPolicy.spec.podSelector
```

```text
FIELD: CiliumLoadBalancerIPPool.spec.blocks (Third-Party Cilium CRD)
TYPE: array of IP block objects (cidr or start/stop)
MEANING: Defines the external IP ranges that Cilium LB-IPAM can assign to type: LoadBalancer Services.
EXPECTED VALUES: Inclusive start/stop pairs or CIDR strings (replaced deprecated "cidrs" in Cilium 1.15+).
EXAMPLE:
  blocks:
  - start: "192.0.2.219"
    stop: "192.0.2.230"
WHY IT EXISTS: Gives bare-metal clusters real LoadBalancer VIPs without needing a cloud provider or separate MetalLB install.
OPERATIONAL USE: Always reserve this IP block outside your LAN DHCP scope to prevent duplicate IP collisions.
OUTPUT INTERPRETATION: kubectl get ciliumloadbalancerippools shows DISABLED, CONFLICTING, and IPS AVAILABLE.
TROUBLESHOOTING: LoadBalancer Services stuck at EXTERNAL-IP <pending> mean the pool is full, conflicting, or disabled.
RELATED FIELDS: CiliumL2AnnouncementPolicy.spec, Service.status.loadBalancer.ingress
```

```text
FIELD: CiliumNetworkPolicy.spec.ingress[].toPorts[].rules.http (Third-Party Cilium CRD)
TYPE: array of HTTP rule objects (method, path, host, headers)
MEANING: Enforces Layer 7 HTTP allow-listing (methods, URL paths, headers) via Cilium's per-node Envoy proxy.
EXPECTED VALUES: Regex strings for method (e.g., "GET") and path (e.g., "/api/.*"); ports must be strings (e.g., "8080").
EXAMPLE:
  rules:
    http:
    - method: "GET"
      path: "/healthz"
WHY IT EXISTS: Stops callers who are allowed on TCP 8080 from calling sensitive POST/DELETE admin endpoints.
OPERATIONAL USE: Reserve for sensitive paths because Envoy inspection adds extra latency and CPU vs. pure L3/L4 eBPF.
OUTPUT INTERPRETATION: Disallowed HTTP requests return HTTP 403 "Access denied" instead of timing out.
TROUBLESHOOTING: Unexpected 403 responses after enabling CNP L7 rules mean a legitimate API path/method is missing from rules.http.
RELATED FIELDS: CiliumNetworkPolicy.spec.endpointSelector, NetworkPolicy.spec.ingress
```

---

## 8. What Can You Change?

**Blast radius** means: how much breaks if I get it wrong? The rows about Cilium and APISIX belong to the 🔎 blocks.

| Setting | Where to Change | Default | Blast Radius |
| :--- | :--- | :--- | :--- |
| **`CiliumL2AnnouncementPolicy` `nodeSelector`** | Cilium CRD + node labels | All nodes | **High**: Moves the VIP (~15s); must match nodes running APISIX Pods under `Local`. |
| **`CiliumLoadBalancerIPPool.spec.blocks`** | Cilium CRD | None | **High**: Overlapping with LAN DHCP causes ARP conflicts across the network. |
| **`externalTrafficPolicy`** | APISIX Helm values | `Cluster` | **Critical**: Setting `Local` when the lease holder lacks a ready Pod causes a 100% outage. |
| **`NetworkPolicy.spec.policyTypes`** | App manifests repo | No policy (open) | **Critical**: Adding `Egress` without DNS port `53` breaks every outbound connection and name lookup. |
| **`Gateway.spec.listeners[].allowedRoutes`** | Gateway YAML | `Same` namespace | **Medium**: Too strict blocks `HTTPRoute`s in app namespaces; `All` allows any namespace to attach. |
| **APISIX `replicaCount` & `podAntiAffinity`** | APISIX Helm values | `1` replica | **High**: Fewer replicas than L2-labelled nodes breaks `externalTrafficPolicy: Local`. |

---

## 9. Troubleshooting

### The calm method

1. **Did it work before the policy or the route existed?** If you do not know, test without it, in a practice cluster.
2. **Read the exact error.** "Resolve": DNS. "Timed out": a policy, or the network. "404": the front door has no rule for this. "503": the front door has a rule, but no ready Pod behind it.
3. **Ask Kubernetes to read the rule to you**: `kubectl describe networkpolicy`, or `kubectl describe ingress`.
4. **Test from the right place.** A policy looks at *who* is calling. So start your test Pod in the same namespace, and with the same labels, as the real caller.

You can replay the first story in your own cluster, as in 6.2 and 6.3.

### Scenario 1: The first policy, and one forgotten caller

* **What people see**: External browser traffic through APISIX works (`200 OK`), but `mart-profit` logs `rpc error: code = Unavailable ... context deadline exceeded` calling `mart-sales:50051`.
* **Step 1. Gather facts**:
  ```bash
  kubectl describe networkpolicy -n mart-app
  ```
  ```bash
  kubectl run np-probe --rm -it --restart=Never -n mart-app --image=nicolaka/netshoot -- nc -zvw3 mart-sales 50051
  ```
  **What you should see:** `nc` times out, and `describe networkpolicy` shows only `apisix` on port `8080` is allowed.
* **Step 2. The idea**: Adding the first `Ingress` policy switched `mart-sales` to default-deny for all other callers, accidentally dropping sibling gRPC port `50051`.
* **Step 3. Check the idea**: If the cluster uses Cilium, run `cilium-dbg monitor --type drop` on the `cilium-agent` Pod on `mart-sales`'s node—it prints `Policy denied` for destination TCP port `50051`.
* **Step 4. Repair**: Add a second `ingress` rule in the manifests repo. It allows Pods from the namespace `mart-app` on TCP `50051`. Section 7.1 shows such a rule.
* **What it teaches**: before you close a door, write down everybody who uses it. Ask the other teams, too.

---

### Scenario 2 (optional): Every customer seems to have the same address

This story belongs to Section 3.7 of Lesson 0009, and to the 🔎 block about Cilium in this lesson.

* **What people see**: The log of `mart-panel` shows `10.0.0.200` for every user. But that is the address of a node.
* **Step 1. Gather facts**:
  ```bash
  kubectl logs -n mart-app deploy/mart-panel --tail=40
  ```
  ```bash
  kubectl describe svc apisix-gateway -n apisix
  ```
  ```bash
  kubectl get leases -n kube-system | grep l2announce
  ```
  **What you should see:** `External Traffic Policy: Cluster` on `apisix-gateway`, and `knode-01` (whose `cilium_host` IP is `10.0.0.200`) holding the L2 lease!
* **Step 2. The idea**: `kube-proxy` is replacing the source address (SNAT) of external traffic from `knode-01` to worker nodes because `externalTrafficPolicy` is `Cluster` (and `knode-01` has no APISIX Pod anyway).
* **Step 3. Check the idea**: Check `tcpdump` on `knode-01` port `443` to confirm real public client IPs reach `.219` (proving the WAF is transparent), and check `sudo iptables -t nat -S | grep apisix-gateway` to confirm `KUBE-MARK-MASQ`.
* **Step 4. Repair, in this order, so that the site stays up**:
  1. Scale APISIX to 4 replicas with required `podAntiAffinity` across `knode-02`–`knode-05`.
  2. Label `knode-02`–`knode-05` with `apisix.paloma.example/l2=true` and add `nodeSelector` to `CiliumL2AnnouncementPolicy` so `knode-01` releases the VIP.
  3. Update APISIX Helm values to `externalTrafficPolicy: Local`, wait for `rollout status`, then configure Gin `SetTrustedProxies` (`10.0.0.0/16`) + `NetworkPolicy` so internal Pods cannot spoof `X-Forwarded-For`.

---

### Scenario 3 (optional): The site goes down because one node is emptied

This story belongs to the 🔎 block about Cilium.

* **What people see**: An engineer empties a node for maintenance with `kubectl drain knode-03 --ignore-daemonsets`. `https://paloma.example/` stops answering at once.
* **Step 1. Gather facts**:
  ```bash
  kubectl get leases -n kube-system | grep l2announce
  ```
  ```bash
  kubectl get pods -n apisix -o wide
  ```
  **What you should see:** `knode-03` is still the L2 lease `HOLDER`, even though its APISIX Pod is `Terminating` or gone!
* **Step 2. The idea**: Cilium L2 announcement ignores Pod health. Because `externalTrafficPolicy` is `Local`, `knode-03` keeps answering ARP for `.219` and drops every packet while its APISIX Pod is absent. (`drain` does not touch DaemonSets. So the Cilium agent keeps running, and keeps the address, until the node is switched off or the label is removed.)
* **Step 3. Check the idea**: Probe `curl -sI http://<knode-03-ip>:<healthCheckNodePort>/healthz` -> returns `503 Service Unavailable` (`localEndpoints: 0`), while `arping` confirms `knode-03` still answers for `.219`.
* **Step 4. Repair**: Run `kubectl label node knode-03 apisix.paloma.example/l2-`. Another node takes over the address after about 15 seconds. Next time, do this **before** you empty the node (Section 6.9).
* **What it teaches**: ask before each maintenance: "Which special job does this node have right now?"

---

### If you see this, look there

| What you see | What is probably behind it | Command to run |
| :--- | :--- | :--- |
| LoadBalancer `EXTERNAL-IP <pending>` | Pool empty or conflicting | `kubectl get ciliumloadbalancerippools` |
| Every user shows node IP `10.0.0.200` | `externalTrafficPolicy: Cluster` SNAT | `kubectl describe svc apisix-gateway -n apisix` |
| Site down after switching to `Local` | Lease holder lacks ready APISIX Pod | `kubectl get leases -n kube-system \| grep l2announce` |
| `nc` times out after NetworkPolicy | Missing `from` / `port` rule | `cilium-dbg monitor --type drop` |
| All DNS lookups fail after NetworkPolicy | `Egress` enabled without port `53` rule | `kubectl describe networkpolicy -n <ns>` |
| HTTP `403 Access denied` inside cluster | Cilium L7 `CiliumNetworkPolicy` rule | `kubectl get ciliumnetworkpolicies -A` |
| `Ingress` has empty `ADDRESS` | Missing or mismatched `ingressClassName` | `kubectl get ingressclass` |
| `HTTPRoute` returns 404 or won't attach | `allowedRoutes` or `ResolvedRefs=False` | `kubectl describe httproute <name> -n <ns>` |

---

## 10. Callouts

### ⚠️ Exam Alert

* **No policy = open; any policy = default deny for listed `policyTypes`**: Setting `podSelector: {}` with `policyTypes: [Ingress]` and no `ingress` rules creates a namespace-wide default-deny inbound firewall.
* **One `-` item vs. two `-` items**: Combining `namespaceSelector` and `podSelector` under a single `-` list item means **AND**. Putting `-` in front of each means **OR**.
* **Controllers are mandatory**: Creating an `Ingress` without an Ingress Controller, a `Gateway` without a `GatewayClass` controller, or a `NetworkPolicy` on Flannel (no policy engine) stores YAML in `etcd` and does **nothing**!

### 🧠 Retrieval Practice

* What is the difference between an Ingress and an Ingress controller?
* No policy selects a Pod. Who may call it?
* A call is blocked by a policy. Does the caller see "refused" or "timed out"?

Then:

1. (Optional, from the 🔎 block "how CNI works on the node".) In which two folders of a node do you find the network plug-in and its settings?
2. Why did `NetworkPolicy` break DNS lookups when someone added `policyTypes: [Ingress, Egress]` with only a Postgres egress rule?
3. What is the difference between `GatewayClass`, `Gateway`, and `HTTPRoute`, and which team owns each?

### ⚡ Common Mistake

* **Using Service `port` (80) instead of container `targetPort` (8080) in `NetworkPolicy`**: NetworkPolicy evaluates packets **after** Service DNAT, so `ports[].port` in `NetworkPolicy` must match the Pod's container port (`8080`), not the Service front-end port (`80`)!
* **(Optional, from the 🔎 block about Cilium.) Adding `nodeSelector` to the APISIX Deployment to match L2 nodes**: Put `nodeSelector` on `CiliumL2AnnouncementPolicy`, and use `podAntiAffinity` + `replicaCount` on the APISIX Deployment so Pods spread one per node instead of piling onto one worker.

### 📋 Key Concept

**Kubernetes stores wishes. Somebody must fulfil them.** An Ingress needs a controller. A NetworkPolicy needs a network plug-in that enforces it. A `LoadBalancer` needs somebody who hands out addresses. If nobody is there, the object is stored, and nothing happens. So "created" never means "it works". Test it.

* (Optional, from the 🔎 block about Cilium.) **Real client IP survives only if every hop preserves it.** Walk the chain end to end: Transparent WAF (preserves source IP) -> Cilium L2 Lease Holder -> `externalTrafficPolicy: Local` (skips SNAT) -> APISIX (`remote_addr` -> `X-Forwarded-For`) -> Backend App (`SetTrustedProxies` limited to `10.0.0.0/16` + `NetworkPolicy` blocking internal XFF spoofing).

### 💡 Pro Tip

* **Begin with incoming calls.** Roll out `Ingress`-only policies first (`policyTypes: [Ingress]`). Only add `Egress` after listing every dependency (CoreDNS `53/UDP+TCP`, Postgres `5432`, NATS `4222`, Consul `8500`, MinIO `9000`) and testing it in a practice cluster.

### 🔬 Hands-On Exercise (in its own namespace)

The same idea as in 6.2 and 6.3, now with less help: you write both policies yourself. You need only your `kind` cluster. The image `netshoot` is large, so the first start takes a while. `nc -zvw3 web 80` asks only: "is the door open?", and waits at most three seconds.

1. Create a scratch namespace and a web Pod + Service:
   ```bash
   kubectl create namespace np-lab
   ```
   **What you should see:** `namespace/np-lab created`.
2. Start a target nginx Pod and expose it:
   ```bash
   kubectl run web -n np-lab --image=nginx:alpine --labels=app=web --port=80
   ```
   ```bash
   kubectl expose pod web -n np-lab --port=80
   ```
   **What you should see:** `pod/web created` and `service/web exposed`. Before you go on, wait until `kubectl get pods -n np-lab` shows `1/1 Running`. Otherwise step 3 says `refused`.
3. Confirm open connectivity before any policy (`succeeded!`):
   ```bash
   kubectl run probe --rm -it --restart=Never -n np-lab --image=nicolaka/netshoot -- nc -zvw3 web 80
   ```
   **What you should see:** `Connection to web ... port 80 [tcp/http] succeeded!`.
4. Write a file `deny-all.yaml`. The policy is named `default-deny-ingress`, lives in the namespace `np-lab`, and closes all Pods for incoming calls. Then apply it:
   ```bash
   kubectl apply -f deny-all.yaml
   ```
   **What you should see:** `networkpolicy.networking.k8s.io/default-deny-ingress created`.
5. Repeat Step 3 and watch it time out:
   ```bash
   kubectl run probe --rm -it --restart=Never -n np-lab --image=nicolaka/netshoot -- nc -zvw3 web 80
   ```
   **What you should see:** `nc: connect to web port 80 (tcp) failed: Operation timed out`.
6. Write a file `allow-client.yaml`, also for the namespace `np-lab`. It allows calls to `app: web` from Pods with the label `role: client`, on TCP port `80`. (Here the Pod itself listens at port 80.) Apply it. Then test with this label:
   ```bash
   kubectl run probe --rm -it --restart=Never -n np-lab --labels=role=client --image=nicolaka/netshoot -- nc -zvw3 web 80
   ```
   **What you should see:** `succeeded!`.
7. Clean up:
   ```bash
   kubectl delete namespace np-lab
   ```
   **What you should see:** `namespace "np-lab" deleted`.

---

## 11. Cheat Sheet

These work in every cluster:

| Task | Human Command |
| :--- | :--- |
| Read a rule in plain words | `kubectl describe networkpolicy NAME` |
| Test a rule from a certain Pod | `kubectl exec POD -- curl -s -S -m 5 http://SERVICE` |
| List all policies | `kubectl get networkpolicy -A` |
| List the rules of the front door | `kubectl get ingress` |
| Test the front door through a tunnel | `curl -H "Host: NAME" http://localhost:8888` |
| Probe a port from the namespace of the caller | `kubectl run p --rm -it --restart=Never -n <ns> --image=nicolaka/netshoot -- nc -zvw3 <svc> <port>` |

These work only with Cilium, APISIX or the Gateway API, or on a node. They belong to the 🔎 and "read along" parts:

| Task | Human Command |
| :--- | :--- |
| Check Cilium agent status | `kubectl exec -n kube-system ds/cilium -c cilium-agent -- cilium-dbg status --brief` |
| Check VIP pools | `kubectl get ciliumloadbalancerippools` |
| Check current L2 VIP holder | `kubectl get leases -n kube-system \| grep l2announce` |
| Remove L2 label before drain | `kubectl label node <node> apisix.paloma.example/l2-` |
| Restore L2 label after maintenance | `kubectl label node <node> apisix.paloma.example/l2=true` |
| List Ingresses, Gateway API, Policies | `kubectl get ingress,httproutes,networkpolicies -A` |
| Watch live Cilium policy drops | `kubectl exec -n kube-system <cilium-pod> -c cilium-agent -- cilium-dbg monitor --type drop` |
| Inspect Gateway API route status | `kubectl describe httproute <name> -n <ns>` |
| Check CNI binaries & config on node | `ls /opt/cni/bin` and `ls /etc/cni/net.d` |

---

## 12. Exercises

### A. Knowledge check

**Warm-up**

* W1. Match: *the builder of the corridors*, *the reception*, *the lock with a list*. With: Ingress controller, CNI plug-in, NetworkPolicy.
* W2. Policy 1 allows calls from `web`. Policy 2 allows calls from `pay`. Both select the same Pod. Who may call it?
* W3. An app may call only the database, and now it cannot even find the database. What did the team forget?

**Main questions**

1. **Why** does creating an upstream `Ingress` manifest on a bare Kubernetes cluster not expose any HTTP route until you install an Ingress Controller?
2. (Optional, from the 🔎 blocks of Lessons 0009 and 0010.) **Why** does `Cilium` scale better than `iptables`-based CNIs when you have thousands of Services and Policies?
3. **Why** would a platform team choose **not** to install Istio sidecars on a cluster already running Cilium and APISIX?

### B. Predict the output

Write down your guess first.

1. You install **Flannel** as your cluster CNI, then apply a valid `default-deny-ingress` `NetworkPolicy` in namespace `payments`. Does `kubectl apply` succeed, and what happens when a Pod tries to connect to `payments`?
2. You run `kubectl get pods -n mart-app --show-labels` and see `app=mart-sales`. You apply a `NetworkPolicy` with `podSelector: {matchLabels: {app: mart-sale}}` (without the last `s`). Do you get an error? Are the Pods of `mart-sales` protected now?

### C. Read the YAML

Count the dashes.
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: tricky-policy
  namespace: mart-app
spec:
  podSelector:
    matchLabels:
      app: store-pg
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: mart-app
    - podSelector:
        matchLabels:
          role: db-client
    ports:
    - protocol: TCP
      port: 5432
```
1. Look closely at the two `-` dashes under `from:`. Does this allow `(namespace mart-app AND role=db-client)` or `(ANY pod in mart-app OR any pod with role=db-client in mart-app)`?
2. How would you rewrite `from:` so **only** Pods with `role: db-client` inside a specific namespace `reporting` may connect?

### D. Troubleshooting scenario

A team adds a strict `NetworkPolicy` to `mart-banking` with `policyTypes: [Ingress, Egress]`. They allow ingress from `apisix` on `8080`, and egress to `store-pg` Pods on `5432` and `nats` Pods on `4222`. Immediately after ArgoCD syncs, `mart-banking` fails to connect to `store-pg-rw` with `dial tcp: lookup store-pg-rw.mart-app.svc.cluster.local: i/o timeout`.

* **Hint 1:** Notice the error happens during **lookup** (DNS resolution), before TCP port `5432` is even reached.
* **Hint 2:** Which system namespace and ports handle DNS resolution inside Kubernetes?
* **Question:** What rule is missing, and what are the exact namespace/pod labels and ports needed to fix it?

### E. Practical challenge

**E1.** Write one file with two objects for your practice cluster:

* an Ingress that sends the host `help.shop.test` to a Service named `help`, port 80;
* a NetworkPolicy for the Pods `app: help`. Only Pods from the namespace `projectcontour` may call them, and only on port 8080.

If you like, try it. Create a third app `help` as in 6.5, step 2, and visit it through the front door. (You need the namespace `door-lab` and Contour. If you have already cleaned up, repeat 6.1 and the steps 5 to 7 of 6.5.)

**E2.** (Optional, from the 🔎 parts about the Gateway API.) Write a **Gateway API** (`gateway.networking.k8s.io/v1`) pair of manifests:
1. A `Gateway` named `public-gw` in namespace `infra-gw` using `gatewayClassName: cilium`, listening on HTTPS port `443` with TLS `Terminate` using Secret `paloma-tls`, and allowing routes **only** from namespaces labelled `env: prod`.
2. An `HTTPRoute` named `sales-route` in namespace `mart-app` attaching to `public-gw` for host `api.paloma.example`, matching path prefix `/sales`, and forwarding to Service `mart-sales` on port `8080`.

### F. Competency checklist

**Enough to continue with Lesson 0011:**

- [ ] Say what a CNI plug-in does.
- [ ] Write a policy that closes a Pod, and one that opens it for a certain label.
- [ ] Explain "and" and "or" in a policy by counting dashes.
- [ ] Explain why DNS must be allowed when you limit outgoing calls.
- [ ] Explain why an Ingress alone does nothing.

**For your second read (with the 🔎 blocks):**

- [ ] Explain `/opt/cni/bin`, `/etc/cni/net.d`, IPAM, and compare Flannel, Calico, and Cilium.
- [ ] Explain why `externalTrafficPolicy: Local` + Cilium L2 requires removing the node L2 label before draining.
- [ ] Explain `Ingress` vs. Ingress Controller, `ApisixRoute`, and Gateway API's 3-role split (`GatewayClass`, `Gateway`, `HTTPRoute`).
- [ ] Write `NetworkPolicy` rules using `podSelector`, `namespaceSelector`, `ipBlock`, AND vs. OR logic, and DNS egress port `53`.
- [ ] Explain Service Mesh data planes (Sidecar / Native Sidecar, Ambient, Sidecarless eBPF), mTLS, SPIFFE identity, and when to skip a mesh.

---

### Answer key for exercises A–E

* **W1**: The builder is the CNI plug-in. The reception is the Ingress controller. The lock is the NetworkPolicy.
* **W2**: Both, `web` and `pay`. Policies add up.
* **W3**: DNS. The app must be allowed to ask CoreDNS, on port 53 with UDP and TCP.

#### A. Knowledge check
1. An `Ingress` object is only declarative configuration stored in `etcd`. An external controller Pod (NGINX, Traefik, APISIX) must watch the API server and program a real reverse proxy to make routes work.
2. `iptables` reads long lists of rules, one after the other; Cilium keeps eBPF hash maps in the kernel, where an entry is found directly, and groups Pods by security identity rather than rewriting rules for every Pod IP change.
3. Because every sidecar consumes extra RAM/CPU, complicates Pod lifecycle and debugging, and Cilium and APISIX can already do much of the work: encryption between nodes, policies, and login checks and routing at the front door.

#### B. Predict the output
1. `kubectl apply` **succeeds** (the API server accepts valid `NetworkPolicy` YAML), **but traffic still succeeds** because Flannel has no NetworkPolicy enforcement engine!
2. There is **no error**, and the Pods are **not protected**. The policy selects Pods with the label `app: mart-sale`, and there are none. (With Cilium, `cilium-dbg endpoint list` shows `Disabled` under `POLICY (ingress)` for these Pods.) So always test with a call that must fail.

#### C. Read the YAML
1. Because there are **two separate `-` items**, it means **OR**! Any Pod in `mart-app` (even without `role: db-client`) is allowed, and also any Pod in `mart-app` (the policy's own namespace) with `role: db-client` is allowed.
2. Remove the second `-` so both selectors share **one** list item (**AND**):
   ```yaml
   from:
   - namespaceSelector:
       matchLabels:
         kubernetes.io/metadata.name: reporting
     podSelector:
       matchLabels:
         role: db-client
   ```

#### D. Troubleshooting scenario
* **Root cause:** The **DNS egress trap**. `policyTypes` includes `Egress`, so all outbound traffic not explicitly listed is dropped—including DNS queries to CoreDNS!
* **Fix:** Add an `egress` rule allowing `UDP` and `TCP` port `53` to `namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: kube-system}}` + `podSelector: {matchLabels: {k8s-app: kube-dns}}` (using a single `-` item so it means AND).

#### E1. Practical challenge

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: help-door
  namespace: door-lab
spec:
  ingressClassName: contour
  rules:
    - host: help.shop.test
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: help
                port:
                  number: 80
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: help-only-from-front-door
  namespace: door-lab
spec:
  podSelector:
    matchLabels:
      app: help
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: projectcontour
      ports:
        - protocol: TCP
          port: 8080
```

Compare the two ports. The Ingress names the port of the *Service* (80). The policy names the port of the *Pod* (8080).

#### E2. Practical challenge (optional)

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: public-gw
  namespace: infra-gw
spec:
  gatewayClassName: cilium
  listeners:
  - name: https
    protocol: HTTPS
    port: 443
    tls:
      mode: Terminate
      certificateRefs:
      - kind: Secret
        name: paloma-tls
    allowedRoutes:
      namespaces:
        from: Selector
        selector:
          matchLabels:
            env: prod
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: sales-route
  namespace: mart-app
spec:
  parentRefs:
  - name: public-gw
    namespace: infra-gw
    sectionName: https
  hostnames: ["api.paloma.example"]
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /sales
    backendRefs:
    - name: mart-sales
      port: 8080
```

### Quiz with answers

Cover the answers with your hand. Choose first, then read.

**Question 1** (optional, from the 🔎 block about Cilium): APISIX runs with `externalTrafficPolicy: Local` and Cilium L2 announcements. `knode-04` currently holds the `cilium-l2announce-apisix-apisix-gateway` lease, and you must reboot `knode-04`. What is your first step?
* A) Run `kubectl drain knode-04 --ignore-daemonsets` immediately; Cilium detects the Pod leaving and moves the VIP.
* B) Run `kubectl label node knode-04 apisix.paloma.example/l2-`, wait for the lease `HOLDER` to move to another worker, and then drain `knode-04`.
* C) Scale APISIX to 5 replicas so `knode-04` keeps a spare Pod during drain.
* D) Delete the Lease object manually and reboot `knode-04` right away.

**Correct Answer: B**
* **Why B is right:** Cilium L2 announcements ignore Pod health. Removing the L2 label makes `knode-04` stop matching `CiliumL2AnnouncementPolicy.spec.nodeSelector`, cleanly handing the VIP to another healthy worker before its APISIX Pod terminates.
* **Why A is wrong:** Draining deletes the APISIX Pod while `knode-04` still holds the VIP lease, so all requests are lost until the node is switched off or someone moves the address.
* **Why C is wrong:** Required `podAntiAffinity` allows only 1 APISIX Pod per node, and draining evicts Pods from `knode-04` anyway.
* **Why D is wrong:** Because `knode-04` still matches the `nodeSelector`, its `cilium-agent` can win the lease back immediately!

**Question 2:** You apply a `NetworkPolicy` to `mart-sales` with `policyTypes: [Ingress, Egress]`, one ingress rule allowing namespace `apisix` on TCP `8080`, and no `egress` rules. What happens?
* A) Only external internet traffic is blocked; internal cluster calls continue working.
* B) APISIX can reach `mart-sales` on `8080`, but sibling calls on `50051` fail AND `mart-sales` loses all outbound access (DNS, Postgres, NATS).
* C) Nothing changes until a separate `default-deny` policy is created.
* D) The Kubernetes API server rejects the YAML because `egress` is missing.

**Correct Answer: B**
* **Why B is right:** Listing both `Ingress` and `Egress` turns both directions into default-deny except what is explicitly permitted: only `apisix:8080` inbound is allowed, and zero outbound traffic (including DNS port `53`) is allowed.
* **Why A is wrong:** NetworkPolicy restricts all Pod traffic matching selectors/CIDRs, internal and external alike.
* **Why C is wrong:** Any policy selecting a Pod already acts as default-deny for its listed `policyTypes`.
* **Why D is wrong:** Empty `egress` rules with `policyTypes: [Egress]` is valid Kubernetes syntax meaning "deny all egress".

**Question 3** (optional, from the 🔎 parts about the Gateway API): A developer in `mart-app` creates an `HTTPRoute` pointing `parentRefs` to `Gateway/edge` in namespace `apisix`, but `describe httproute` shows `Accepted: False` (`NotAllowedByListeners`). Why?
* A) `GatewayClass` does not support HTTPS.
* B) `Gateway/edge` kept the default `allowedRoutes.namespaces.from: Same`, rejecting routes from `mart-app`.
* C) The `HTTPRoute` forgot to specify a `ClusterIP`.
* D) `HTTPRoute` requires a sidecar Service Mesh proxy.

**Correct Answer: B**
* **Why B is right:** By default, a Gateway listener only accepts routes from its **own** namespace (`Same`). Cross-namespace attachment requires `allowedRoutes.namespaces.from: Selector` (matching `mart-app`) or `All`.
* **Why A is wrong:** `NotAllowedByListeners` specifically indicates namespace/kind route-attachment rules, not TLS capability.
* **Why C is wrong:** `HTTPRoute` references Service names in `backendRefs`, never a `ClusterIP` field.
* **Why D is wrong:** Gateway API works directly with Gateway controllers (Cilium, Envoy, APISIX) without requiring a Service Mesh.

---

## Where to go next

Continue with **Lesson 0011: Configuration, Secrets, RBAC & Workload Security**. You have put locks on the network. The next lesson puts locks on people, programs and passwords.

## Further reading

* **The Kubernetes Book** (Nigel Poulton) — Chapter 8 for Ingress.
* **Kubernetes: Up and Running**, 2nd edition — Chapter 8, "HTTP Load Balancing with Ingress". It is from 2019. It also uses Contour, but the installation has changed since then.
* **Fundamentals of DevOps and Software Delivery** (free online, gruntwork.io) — Part 7, "How to Set Up Networking".
* The official documentation at kubernetes.io: "Network Policies", "Ingress" and "Gateway API".
