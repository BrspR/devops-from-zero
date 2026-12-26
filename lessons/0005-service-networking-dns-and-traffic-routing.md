# Lesson 0005: Linux Networking Fundamentals, Services & CoreDNS

---

## 1. What Is It?

**Kubernetes networking** connects every Pod to every other Pod across all worker nodes without needing manual port mapping or NAT between Pods. On top of that flat Pod network, a **Service** provides a permanent virtual IP address and DNS name in front of short-lived Pods, and **CoreDNS** turns easy-to-remember Service names (like `mart-sales`) into those IP addresses.

* **Category**: Core Kubernetes Networking / Linux Kernel Data Plane / Service Discovery.
* **Problem It Solves**:
  1. Containers on different servers normally cannot talk directly to each other without messy port forwarding. Kubernetes gives every Pod a unique, cluster-wide IP address.
  2. Pods crash, restart, and scale up or down constantly, changing their IP addresses every time. A Service gives clients one permanent address that never changes.
  3. Applications should not hardcode IP addresses. CoreDNS gives every Service a predictable DNS name.
* **Where It Is Used**: Every microservice call inside Paloma (`mart-banking` calling `mart-sales`, apps talking to `store-pg` Postgres or `nats-box`), external entry points (`apisix-gateway`), and node-level packet routing on `knode-01` through `knode-06`.

### Everyday Analogy: The Office Building & Phone Directory

```
┌─────────────────────────────────────────────────────────────────────────┐
│                THE OFFICE BUILDING & PHONE ANALOGY                      │
│                                                                         │
│ • Network Namespace (netns) = A private locked room with its own phone. │
│   (Each Pod lives in its own isolated room with its own network stack.) │
│                                                                         │
│ • veth pair = A two-ended patch cable through the wall.                 │
│   (One plug sits inside the Pod's room; the other plugs into the host.) │
│                                                                         │
│ • Linux Bridge / CNI = The floor switchboard & building hallways.       │
│   (Connects rooms on the same floor and routes mail between floors.)    │
│                                                                         │
│ • Pod IP = An employee's temporary desk number (changes if they move).  │
│                                                                         │
│ • Service = The permanent department extension (e.g., Ext 104 = Sales). │
│   (Callers dial Ext 104. The switchboard picks an available desk.)      │
│                                                                         │
│ • EndpointSlice = The live board showing which desks are staffed today. │
│   (Only healthy, ready Pods appear on this list.)                       │
│                                                                         │
│ • CoreDNS = The company reception phone directory.                      │
│   (You ask: "What is Sales's extension?" It replies: "10.96.4.10".)     │
└─────────────────────────────────────────────────────────────────────────┘
```

**What this diagram shows:** Each Pod is isolated inside its own Linux network room (`netns`). A virtual cable (`veth`) connects the Pod to the node's networking layer. Because Pods change desks (IPs) often, callers dial a permanent Service extension looked up in CoreDNS, and the kernel forwards the call to a healthy Pod listed in `EndpointSlice`.

---

## 2. Why Do We Use It?

### How Kubernetes Differs from Ordinary Docker Bridge Networking

If you have used plain Docker (`docker run` on one server), you already know the **Docker bridge** model:

```
ORDINARY DOCKER BRIDGE (Single Host):
• Container A (172.17.0.2) and Container B (172.17.0.3) are on Host 1.
• They sit behind Host 1's private bridge (docker0).
• A container on Host 2 (172.17.0.2!) has the SAME private IP!
• Host 2 CANNOT reach Container A by 172.17.0.2.
• You must publish host ports (-p 8080:80) and use Host1-IP:8080 with NAT.
  Two containers on the same host cannot both publish port 80 on the host!

KUBERNETES FLAT POD NETWORK (Multi-Host):
• Every Pod gets a cluster-unique IP (e.g., Pod A = 10.0.1.15, Pod B = 10.0.2.42).
• Pod A on knode-02 talks directly to Pod B on knode-03 using 10.0.2.42.
• NO host port mapping (-p) and NO NAT between Pods!
• Every Pod sees its own IP the exact same way other Pods see it.
```

**What this diagram shows:** Plain Docker isolates container IPs to a single host and relies on host port publishing and NAT to talk across machines. Kubernetes builds a flat cluster network so every Pod has a unique IP reachable directly from any node or Pod without NAT.

### Without Services & CoreDNS vs. With Them

```
WITHOUT SERVICE & COREDNS (Direct Pod IPs):
mart-banking calls Pod mart-sales-1 at 10.0.2.42:8080.
mart-sales-1 crashes or rolls out a new version.
Kubernetes creates mart-sales-2 at 10.0.4.19:8080.
mart-banking still calls 10.0.2.42 ──> Connection Refused / Timeout (Outage!)

WITH SERVICE & COREDNS:
mart-banking calls http://mart-sales:8080
CoreDNS resolves "mart-sales" ──> ClusterIP 10.96.4.10 (VIP, never changes)
Kernel DNATs 10.96.4.10:8080 ──> healthy Pod in EndpointSlice (10.0.4.19:8080)
Zero config changes in mart-banking, zero downtime!
```

**What this diagram shows:** Hardcoding Pod IPs breaks during every rollout or restart. Putting CoreDNS and a Service in front decouples callers from changing Pod IPs.

### Key Benefits

1. **Flat, NAT-free Pod communication**: Pods talk to Pods across nodes using real Pod IPs, making logging, debugging, and peer-to-peer clustering clean.
2. **Permanent Service identity**: A `ClusterIP` (Virtual IP, or **VIP**) and DNS name stay fixed even when Pods restart 50 times.
3. **Health-aware Layer 4 load balancing**: Only Pods passing their `readinessProbe` stay in `EndpointSlice` and receive traffic.
4. **Automatic service discovery**: CoreDNS watches the Kubernetes API server and creates DNS records seconds after a Service is created.

### When Should You Avoid Certain Options?

* **Avoid `NodePort` for public internet users**: It opens high ports (`30000–32767`) on every node IP and offers no TLS or HTTP path routing. Use a `LoadBalancer` plus an Ingress/API Gateway (like APISIX) instead.
* **Avoid standard `ClusterIP` when clients must pick individual replicas**: Clustered databases (like PostgreSQL replicas or NATS clusters) need direct Pod-to-Pod addressing. Use a **Headless Service** (`clusterIP: None`).
* **Avoid `externalTrafficPolicy: Cluster` when your app needs the real client IP**: `Cluster` rewrites the source IP via SNAT (Source Network Address Translation) when hopping between nodes.

---

## 3. How Does It Work? (Linux Kernel, Packet Traces, Services & DNS)

To truly debug Kubernetes networking, you must understand both layers:
1. **The Linux Kernel Layer** (how packets actually move on a node).
2. **The Kubernetes Control Layer** (Services, EndpointSlices, `kube-proxy`, and CoreDNS).

---

### 3.1 Linux Networking Building Blocks

Every Pod's network is built from five standard Linux kernel features:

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
   * **SNAT (Source NAT) / Masquerading**: Rewrites the packet's **source IP**. Used when a Pod (`10.0.2.42`) calls an external internet IP (`8.8.8.8`). The node replaces the private Pod IP with the node's own LAN IP so the internet router knows where to send replies back. **Masquerade** is simply automatic SNAT that uses the outgoing interface's IP.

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

---

### 3.2 Packet Datapath Engines: `iptables` vs. `nftables` vs. `IPVS` vs. `eBPF`

A Kubernetes Service `ClusterIP` is **not** attached to a network interface. It is a virtual IP implemented by packet-rewriting rules in the Linux kernel. Upstream Kubernetes (`kube-proxy`) and third-party CNIs (like Cilium) use four different kernel engines:

| Engine | Who Programs It | How It Works | Strengths & Limits (v1.24–v1.32) |
| :--- | :--- | :--- | :--- |
| **`iptables`** | `kube-proxy` (Upstream default through v1.30+) | Sequential list of firewall/NAT rules (`KUBE-SERVICES` -> `KUBE-SVC-...` -> `KUBE-SEP-...`). Picks a Pod using random probability. | Simple and battle-tested, but slow when you have 5,000+ Services because rules are walked one by one ($O(n)$) and rewritten as a whole batch. |
| **`nftables`** | `kube-proxy` (**Alpha in v1.29, Beta in v1.31**) | Modern replacement for `iptables` inside Linux kernel. Uses indexed maps/sets instead of flat chains. | Much faster rule updates and lookups than `iptables`, lower CPU overhead, cleaner kernel hook path. |
| **`IPVS`** | `kube-proxy` (`--proxy-mode=ipvs`) | Linux kernel Layer 4 load balancer using hash tables ($O(1)$ lookup). | Handles thousands of Services fast; supports round-robin, least-connections, and source hashing. Still uses `iptables` for some SNAT/masquerade helpers. |
| **`eBPF`** | **Cilium** (Third-party CNI, `kubeProxyReplacement=true`) | Runs small verified bytecode programs directly on Linux socket and `tc` (traffic control) hooks with hash maps. | Bypasses `iptables` completely; supports socket-level load balancing, L7 policy, and direct DSR (Direct Server Return). Note: If `kubeProxyReplacement=false` (as in some clusters), `kube-proxy` still handles Service NAT while Cilium handles Pod routing and NetworkPolicy. |

---

### 3.3 Step-by-Step Packet Traces (5 Core Flows)

Let us trace a real packet hop by hop in five everyday scenarios.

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
4. **In BGP routed mode (Calico / Cilium BGP)**: No outer wrapper is added. The network routers know `10.0.2.0/24 -> 192.0.2.103` and forward the raw packet directly.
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

---

### 3.4 Upstream Kubernetes Service Types & Traffic Policies

Upstream Kubernetes defines **four `spec.type` values** plus **Headless Services**:

1. **`ClusterIP` (Default)**:
   * Allocates an internal virtual IP (e.g., `10.96.4.10`) reachable **only from inside the cluster**.
   * Used for internal microservices (`mart-sales`, `mart-profit`) and internal databases (`store-pg-rw`).
2. **`NodePort`**:
   * Builds on top of `ClusterIP` and opens a static port (`30000–32767` by default) on **every node's IP**.
   * Any node receives traffic on `NodeIP:nodePort` and forwards it to the Service's `ClusterIP` backends.
3. **`LoadBalancer`**:
   * Builds on top of `NodePort` + `ClusterIP` and asks an external controller (cloud provider LB, MetalLB, or **Cilium LB-IPAM**, which is third-party) for an external IP (`status.loadBalancer.ingress`).
   * Used for production entry points such as `apisix-gateway` (`192.0.2.219`).
4. **`ExternalName`**:
   * Allocates **no ClusterIP** and selects **no Pods**. Instead, CoreDNS returns a DNS `CNAME` record pointing to an external hostname (for example, `rds.example.com`).
   * Useful when you want apps to call a local Service name today and later switch it to an in-cluster database without changing app code.
5. **Headless Service (`spec.clusterIP: None`)**:
   * Not a separate `spec.type`, but a `ClusterIP` Service with `clusterIP: None`.
   * No VIP is allocated, and `kube-proxy` creates no load-balancing NAT rules. Instead, CoreDNS returns **all individual Pod IPs** (`A` records) directly, plus per-Pod DNS names (`<pod-name>.<svc>.<ns>.svc.cluster.local`) for StatefulSets such as `store-pg` or `nats`.

#### `EndpointSlices` vs. Legacy `Endpoints`

* **Legacy `Endpoints` (v1 API)**: Stored **all** Pod IPs for a Service in one single object in `etcd`. When a Service had 2,000 Pods and just 1 Pod restarted, the entire giant object had to be rewritten and pushed to every single node.
* **`EndpointSlice` (`discovery.k8s.io/v1`, GA in v1.21, default in v1.24–v1.32+)**: Splits endpoints into small chunks (default max **100 endpoints per slice**). When 1 Pod changes, only one small slice updates. It also supports dual-stack IPv4/IPv6, topology hints, and readiness conditions (`ready`, `serving`, `terminating`).

#### `externalTrafficPolicy`: `Cluster` vs. `Local` (The SNAT Trap)

```
Option A: externalTrafficPolicy: Cluster (Default)
Client (203.0.113.5) ──> Node 1 (No local Pod) ──[SNAT src=10.0.0.200]──> Node 2 (App Pod)
• Node 1 rewrites source IP to its own internal IP so Node 2 sends replies back through Node 1.
• App Pod logs source IP = 10.0.0.200 (WRONG! Real user IP is lost).

Option B: externalTrafficPolicy: Local
Client (203.0.113.5) ──> Node 2 (Has local Pod) ──[NO SNAT!]──> App Pod
• Node 2 keeps src=203.0.113.5 and delivers ONLY to Pods on Node 2.
• ⚠️ Warning: If traffic lands on a node with NO local Pod, that node DROPS the packet!
```

**What this diagram shows:** `Cluster` spreads traffic across all nodes at the cost of losing the client's real IP via SNAT. `Local` preserves the client's real IP and avoids cross-node hops, but requires every node receiving external VIP traffic to host a ready local Pod.

* **`internalTrafficPolicy` (GA in v1.26+)**: Works similarly for **internal** Pod-to-Service traffic. Setting `internalTrafficPolicy: Local` forces Pods on a node to talk only to backend Pods on that **same node** (useful for node-local caches or log collectors).
* **`sessionAffinity: ClientIP`**: Makes `kube-proxy` or eBPF stick a client IP to the same backend Pod for a timeout window (`sessionAffinityConfig.clientIP.timeoutSeconds`, default `10800` seconds = 3 hours). Default is `None`.

---

### 3.5 CoreDNS & the `ndots:5` Mystery

Inside every cluster, CoreDNS runs as a Deployment (usually 2 replicas in `kube-system`) fronted by the `kube-dns` Service (for example, `10.96.0.10`).

When `kubelet` starts a Pod, it writes `/etc/resolv.conf` inside the container:

```text
nameserver 10.96.0.10
search mart-app.svc.cluster.local svc.cluster.local cluster.local
options ndots:5
```

Every Service gets a **Fully Qualified Domain Name (FQDN)**:

```text
<service-name>.<namespace>.svc.cluster.local
```

For example: `mart-sales.mart-app.svc.cluster.local`.

#### Why `ndots:5` Causes Extra DNS Lookups for External Domains

`ndots:5` tells the Linux DNS resolver: *"If a hostname has **fewer than 5 dots**, treat it as a relative name first and try appending every suffix in `search` before trying it as an absolute domain."*

Look at what happens when a Pod in `mart-app` looks up `api.github.com` (which has only **2 dots**, fewer than 5):
1. Query 1: `api.github.com.mart-app.svc.cluster.local` -> `NXDOMAIN` (Not Found)
2. Query 2: `api.github.com.svc.cluster.local` -> `NXDOMAIN`
3. Query 3: `api.github.com.cluster.local` -> `NXDOMAIN`
4. Query 4: `api.github.com.` (finally sent to upstream DNS -> **Success!**)

If the app sends both IPv4 (`A`) and IPv6 (`AAAA`) queries (very common in Go, Python, and glibc), that single lookup becomes **8 DNS queries** instead of 2! Under heavy traffic to external APIs, `ndots:5` can overload CoreDNS.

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

## 4. Decision Tree: Choosing the Right Service & DNS Setup

```
How do callers reach your workload?
│
├── Callers are INSIDE the cluster only
│   ├── Need load balancing across Pods?
│   │   ├── Yes, any node's Pod is fine ──> ClusterIP (default)
│   │   └── Yes, prefer same-node Pod   ──> ClusterIP + internalTrafficPolicy: Local
│   └── Need direct Pod IPs (Postgres replicas, NATS cluster)?
│       └── Headless Service (clusterIP: None)
│
├── Callers need an alias to an EXTERNAL hostname (e.g. external DB)?
│   └── ExternalName Service (returns DNS CNAME, no VIP)
│
└── Callers are OUTSIDE the cluster
    ├── Dev/lab or quick test without an LB controller?
    │   └── NodePort (ports 30000-32767)
    └── Production edge (cloud LB or bare-metal Cilium LB-IPAM)?
        ├── Need real client source IP at the Pod?
        │   └── LoadBalancer + externalTrafficPolicy: Local
        │       (Verify every LB node runs a ready Pod!)
        └── Client IP at Layer 4 is not required?
            └── LoadBalancer + externalTrafficPolicy: Cluster
```

**What this diagram shows:** Start with who the caller is (inside vs. outside). Inside traffic uses `ClusterIP` or Headless Services. Outside traffic in production uses `LoadBalancer` (choosing `Local` only when client IP preservation is required and Pod placement guarantees a local Pod).

---

## 5. Tradeoff Analysis

### 5.1 Comparing Kubernetes Service Types

| Feature | `ClusterIP` | `NodePort` | `LoadBalancer` | `Headless` (`clusterIP: None`) | `ExternalName` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Reachable From** | Cluster internal only | External (all Node IPs) | External VIP + internal | Cluster internal only | Cluster internal DNS |
| **Virtual IP Assigned** | Yes (`10.96.x.x`) | Yes (`ClusterIP`) + Node port | Yes (`ClusterIP` + VIP) | **No** (`None`) | **No** |
| **DNS Answer** | Single VIP (`A`) | Single VIP (`A`) | Single VIP (`A`) | List of Pod IPs (`A`) | External hostname (`CNAME`) |
| **Ports Allowed** | Any (`1–65535`) | `30000–32767` (host) | Any (`80`, `443`, etc.) | Any | None (DNS only) |
| **Best Use Case** | Microservices (`mart-sales`) | Quick testing | Production ingress (`apisix`) | StatefulSets (`store-pg`, `nats`) | External SaaS / cloud RDS |

### 5.2 Comparing `kube-proxy` Modes & Cilium eBPF

| Dimension | `iptables` | `nftables` (v1.29–v1.31+) | `IPVS` | Cilium eBPF (`kubeProxyReplacement=true`) |
| :--- | :--- | :--- | :--- | :--- |
| **Lookup Speed** | Slow at scale ($O(n)$) | Fast ($O(1)$ maps) | Fast ($O(1)$ hash) | Fastest ($O(1)$ eBPF socket/tc) |
| **Rule Update Cost** | Full chain reload | Incremental atomic update | Per-entry netlink update | Direct eBPF map update |
| **Upstream K8s?** | Yes (built-in) | Yes (built-in, Beta v1.31) | Yes (built-in) | **Third-party CNI** (replaces `kube-proxy`) |
| **Complexity** | Low | Low-Medium | Medium (needs kernel modules) | Medium-High (Cilium-managed) |

---

## 6. Command Deep Dive (The Human Way)

> **Human-Way Rule**: Every command below uses simple flags, at most one pipe (`| grep`), and zero `&&` chains or loops. Always run safe read-only inspection commands before making changes.

### 6.1 Stage 1 — Inspection & Discovery

#### 1. List Services in `mart-app`
```bash
kubectl get svc -n mart-app -o wide
```
**What you should see:** A table with `NAME`, `TYPE`, `CLUSTER-IP`, `EXTERNAL-IP`, `PORT(S)`, `AGE`, and `SELECTOR`. Check that `CLUSTER-IP` is assigned (or `None` for headless) and `SELECTOR` matches your Pod labels.

#### 2. Check Legacy Endpoints and Modern EndpointSlices
```bash
kubectl get endpoints mart-sales -n mart-app
```
**What you should see:** The Pod IP and target port list (for example `10.0.2.42:8080,10.0.3.18:8080`). If you see `<none>`, zero healthy Pods match the Service selector.

Now check the modern `EndpointSlice` resource (default in K8s v1.24–v1.32):
```bash
kubectl get endpointslices -n mart-app -l kubernetes.io/service-name=mart-sales -o wide
```
**What you should see:** Slice name, `ADDRESSTYPE` (`IPv4`), `PORTS`, `ENDPOINTS` (the Pod IPs), and `AGE`.

#### 3. Deep Inspect a Service (Selectors, Ports, Session Affinity, Events)
```bash
kubectl describe svc mart-sales -n mart-app
```
**What you should see:** `Type`, `IP`, `Port`, `TargetPort`, `Endpoints`, `Session Affinity`, and `Events` at the bottom.

#### 4. Check Pod Labels to Verify Selector Match
```bash
kubectl get pods -n mart-app --show-labels
```
**What you should see:** Every Pod's labels in the rightmost column. Compare them character-for-character with the Service's `Selector`.

### 6.2 Stage 2 — Connectivity & DNS Probing

#### 1. Launch an Interactive Debug Pod (`netshoot`)
```bash
kubectl run netshoot --rm -it --restart=Never --image=nicolaka/netshoot -n mart-app -- /bin/bash
```
**What you should see:** A bash prompt inside a temporary Pod in `mart-app` that deletes itself automatically when you type `exit`.

#### 2. Inspect `/etc/resolv.conf` Inside the Debug Pod
```bash
cat /etc/resolv.conf
```
**What you should see:** `nameserver 10.96.0.10`, `search mart-app.svc.cluster.local svc.cluster.local cluster.local`, and `options ndots:5`.

#### 3. Test Short Name vs. Cross-Namespace FQDN with `nslookup` and `dig`
```bash
nslookup mart-sales
```
**What you should see:** CoreDNS (`10.96.0.10`) resolves `mart-sales.mart-app.svc.cluster.local` to its `ClusterIP`.

Now test a Headless Service (such as NATS or Postgres) with `dig`:
```bash
dig +short nats-headless.nats-system.svc.cluster.local
```
**What you should see:** Multiple individual Pod IPs returned (one per line) instead of a single `ClusterIP`.

#### 4. Test TCP Port Connectivity and HTTP Response
```bash
nc -zvw3 mart-sales 8080
```
**What you should see:** `Connection to mart-sales ... port 8080 [tcp/*] succeeded!`. If it says `timed out`, check NetworkPolicies or CNI routing. If it says `Connection refused`, the Pod is reachable, but the container is not listening on port `8080`.

Then test HTTP:
```bash
curl -sv http://mart-sales:8080/healthz
```
**What you should see:** HTTP headers (`< HTTP/1.1 200 OK`) and response body. Type `exit` to leave and auto-delete the `netshoot` Pod.

#### 5. Access an Internal Service from Your Laptop (`port-forward`)
```bash
kubectl port-forward svc/store-pg-rw 5432:5432 -n mart-app
```
**What you should see:** `Forwarding from 127.0.0.1:5432 -> 5432`. You can now connect locally to `localhost:5432` without exposing the database externally.

### 6.3 Stage 3 — Mutation (Safe Dry-Run First)

#### 1. Generate Service YAML Without Applying (`--dry-run=client`)
```bash
kubectl expose deploy mart-sales --name=mart-sales --port=8080 --target-port=8080 -n mart-app --dry-run=client -o yaml
```
**What you should see:** Clean Service YAML printed to your terminal so you can review or save it into your GitOps `~/manifests` repo before applying.

> **Warning (mutating command):** In GitOps clusters managed by ArgoCD (`selfHeal: true`), running `kubectl patch` or `kubectl expose` directly on live objects will be reverted by ArgoCD. Always commit Service changes to Git, or test only in a scratch namespace (`mart-lab`).

### 6.4 Stage 4 — Verification & CoreDNS Health

#### 1. Check CoreDNS Pods and Service
```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide
```
**What you should see:** Two `coredns-*` Pods in `Running` state (`1/1` Ready) on different nodes.

#### 2. Check CoreDNS Logs for Errors or Loops
```bash
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50
```
**What you should see:** Clean startup lines (`CoreDNS-1.x.x`, `.:53`). Repeated `Loop ... detected` or `i/o timeout` lines point to broken upstream DNS forwarding.

#### 3. Inspect the CoreDNS Configuration (`Corefile`)
```bash
kubectl get cm coredns -n kube-system -o yaml
```
**What you should see:** The `Corefile` block showing plugins (`errors`, `health`, `kubernetes cluster.local`, `forward . /etc/resolv.conf`, `cache 30`, `loop`, `reload`).

### 6.5 Stage 5 — Low-Level Linux Networking on a Worker Node

Run these read-only inspection commands over SSH on a worker node (such as `knode-02`) to see the kernel objects discussed in §3:

#### 1. Check Network Interfaces and Node Routes
```bash
ip -br addr
```
**What you should see:** Physical NIC (`ens34`), CNI host interface (`cilium_host` or `cni0`/`flannel.1`), and per-Pod `veth`/`lxc` interfaces.

```bash
ip route
```
**What you should see:** Routes sending other nodes' Pod CIDRs through the CNI tunnel or gateway, plus the default route out `ens34`.

#### 2. Check `kube-proxy` Rules (`iptables`, `nftables`, or `IPVS`)
```bash
sudo iptables -t nat -S | grep mart-sales
```
**What you should see:** `KUBE-SVC-...` and `KUBE-SEP-...` DNAT rules matching the Service's `ClusterIP` and backend Pod IPs (if `kube-proxy` is in `iptables` mode).

If `kube-proxy` is in `nftables` mode (K8s v1.29–v1.31+):
```bash
sudo nft list table ip kube-proxy | grep mart-sales
```
**What you should see:** `kube-proxy` chains and verdict maps pointing to backend Pod endpoints.

If `kube-proxy` is in `IPVS` mode:
```bash
sudo ipvsadm -ln | grep -A3 10.96.4.10
```
**What you should see:** The virtual server IP (`10.96.4.10:8080`) followed by its backend Pod IP (`Masq`) entries.

#### 3. Check Listening NodePorts on the Host
```bash
sudo ss -tlnp | grep 30
```
**What you should see:** Sockets bound by `kube-proxy` (or Cilium) if `NodePort` services exist.

### Advanced (optional)

> Normally, `kubectl get svc -o wide` and `kubectl get endpointslices -o wide` show everything you need by eye. Only use `custom-columns` or `jsonpath` when you want a single compact report across many Services.

```bash
kubectl get svc -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,TYPE:.spec.type,CLUSTER-IP:.spec.clusterIP,POLICY:.spec.externalTrafficPolicy
```
**What you should see:** A 5-column table listing every Service's namespace, name, type, virtual IP, and `externalTrafficPolicy`.

---

## 7. Configuration Breakdown: Line by Line & Field-Level Reference

### 7.1 Annotated Service & DNS Config Manifests

#### A. ClusterIP Service (`mart-sales-svc.yaml`)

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

#### B. Headless Service + Pod `dnsConfig` (`nats-headless.yaml`)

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
      value: "2"                  # Avoid 4 extra queries for external domains
  containers:
  - name: app
    image: curlimages/curl:8.10.1
```

---

### 7.2 Field-Level Reference Blocks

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
EXPECTED VALUES: Valid IP from the cluster service CIDR (auto-assigned if omitted), or "None". Immutable after creation.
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
TROUBLESHOOTING: If kubectl get endpoints <svc> shows <none>, 90% of the time spec.selector has a typo or mismatched label.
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

## 8. What Can You Change? (Customization & Blast Radius)

| Setting | Where to Change | Default | Blast Radius |
| :--- | :--- | :--- | :--- |
| **Service `type`** | `Service.spec.type` | `ClusterIP` | **High**: Changing `ClusterIP` to `NodePort` or `LoadBalancer` exposes internal apps outside the cluster. |
| **Label `selector`** | `Service.spec.selector` | None | **Critical**: A single typo empties `EndpointSlice` and causes an immediate 100% outage for that Service. |
| **`targetPort`** | `Service.spec.ports[].targetPort` | Same as `port` | **Medium**: Breaks connections immediately if it does not match the container's listening port. |
| **`externalTrafficPolicy`** | `Service.spec.externalTrafficPolicy` | `Cluster` | **Critical**: Setting `Local` drops traffic on any node without a local Pod; setting `Cluster` hides real client IPs via SNAT. |
| **Pod `ndots`** | `Pod.spec.dnsConfig.options` | `5` | **Low-Medium**: Lowering to `2` cuts external DNS load; setting `0` breaks short Service names like `mart-sales`. |
| **CoreDNS `Corefile`** | `ConfigMap/coredns` in `kube-system` | Upstream defaults | **Critical**: Breaking the `Corefile` breaks DNS resolution for the entire cluster. |

---

## 9. Troubleshooting Common Problems

### Scenario 1: `curl: (7) Failed to connect` or Timeout Calling `mart-sales`

* **Symptom**: Pods in `mart-app` cannot connect to `mart-sales:8080`.
* **Step 1 — Gather Information**:
  ```bash
  kubectl get endpointslices -n mart-app -l kubernetes.io/service-name=mart-sales
  ```
  **What you should see:** If `ENDPOINTS` is `<unset>` or empty, the Service has no active backend Pods.
* **Step 2 — Form Hypothesis**: Either the Service `selector` does not match the Pod labels, OR the Pods are failing their `readinessProbe`.
* **Step 3 — Test**:
  ```bash
  kubectl describe svc mart-sales -n mart-app
  ```
  ```bash
  kubectl get pods -n mart-app --show-labels
  ```
  Check whether `Selector` matches the Pod labels and whether `READY` is `1/1` (`0/1` means readiness failed).
* **Step 4 — Surgical Fix**: Fix the mismatched label selector in your GitOps YAML (`~/manifests`), or inspect the failing container logs (`kubectl logs deploy/mart-sales -n mart-app`) to repair the readiness check.

---

### Scenario 2: External API Calls Are Slow and CoreDNS CPU Spikes (`ndots:5`)

* **Symptom**: A payment connector Pod making thousands of calls per minute to an external bank API sees high DNS latency and CoreDNS CPU spikes.
* **Step 1 — Gather Information**:
  ```bash
  kubectl exec -n mart-app deploy/mart-pay-connector -- cat /etc/resolv.conf
  ```
  **What you should see:** `options ndots:5` with 3 search domains.
* **Step 2 — Form Hypothesis**: Every external domain with fewer than 5 dots triggers 3 failed internal lookups (6 total with IPv6 `AAAA`) before querying the real external domain.
* **Step 3 — Test**: Inside a `netshoot` Pod, run:
  ```bash
  dig api.bank.example.com
  ```
  Notice the delay or trace `tcpdump` port `53` / CoreDNS query logs.
* **Step 4 — Surgical Fix**: Add `spec.dnsConfig.options` with `name: ndots`, `value: "2"` to the Deployment's Pod template in Git, so 2-dot external domains resolve directly while `mart-sales` and `mart-sales.mart-app` still resolve internally.

---

### Scenario 3: Large Payloads Hang While `ping` and Small Health Checks Succeed (MTU Mismatch)

* **Symptom**: `curl http://mart-sales:8080/healthz` returns `200 OK`, and `ping` works, but TLS handshakes or large JSON/gRPC payloads between Pods on `knode-02` and `knode-03` hang and time out.
* **Step 1 — Gather Information**: Check interface MTU on the worker node and inside a Pod:
  ```bash
  ip link show ens34
  ```
  ```bash
  kubectl exec -n mart-app deploy/mart-sales -- ip link show eth0
  ```
  **What you should see:** If `ens34` has `mtu 1500` and VXLAN is used, Pod `eth0` should have `mtu 1450` (or lower if the physical network uses VPN/PPPoE with lower MTU).
* **Step 2 — Form Hypothesis**: Pod `eth0` MTU is too high for the outer VXLAN tunnel header, and ICMP "Fragmentation Needed" packets are blocked by a firewall (Path MTU blackhole).
* **Step 3 — Test**: From a `netshoot` Pod on `knode-02`, ping a Pod on `knode-03` with the "Do Not Fragment" bit set:
  ```bash
  ping -M do -s 1422 -c 3 10.0.2.42
  ```
  (`1422` data + `28` IP/ICMP = `1450`). If `1422` fails while `1200` succeeds, MTU mismatch is confirmed.
* **Step 4 — Surgical Fix**: Configure the CNI's MTU setting (e.g., Cilium Helm `tunnelProtocol` / `mtu` or Flannel/Calico MTU ConfigMap) to `physical_MTU - 50` (for VXLAN) and restart the CNI DaemonSet Pods cleanly.

---

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) | Human Command to Run |
| :--- | :--- | :--- |
| `Endpoints: <none>` | Service `selector` typo or Pods not Ready | `kubectl get pods -n <ns> --show-labels` |
| `Connection refused` to VIP | `targetPort` mismatch or app crashed | `kubectl describe svc <name> -n <ns>` |
| `Connection timed out` to VIP | NetworkPolicy drop or node-to-node CNI broken | `kubectl get networkpolicies -n <ns>` |
| `NXDOMAIN` on internal Service | Wrong namespace in DNS name or Service missing | `kubectl get svc -A \| grep <name>` |
| `hostNetwork` Pod cannot resolve `mart-sales` | Missing `dnsPolicy: ClusterFirstWithHostNet` | `kubectl get pod <name> -o yaml \| grep dnsPolicy` |
| Real client IP replaced by `10.0.0.x` | `externalTrafficPolicy: Cluster` SNAT | `kubectl describe svc <name> -n <ns>` |
| Small health checks pass, large data hangs | VXLAN/overlay MTU mismatch | `ip link show` |

---

## 10. Key Callouts & Pedagogical Drills

### ⚠️ Exam Alert (CKA / CKAD)
* **`port` vs. `targetPort`**: `port` is exposed on the Service VIP; `targetPort` is the container's listening port. If `targetPort` is omitted, it defaults to `port`.
* **NodePort range**: Default valid `nodePort` values are `30000–32767`.
* **`ClusterIP` cannot be `ping`ed**: `ClusterIP` is a virtual NAT rule for TCP/UDP/SCTP, not a real host interface. Always test Services with `nc -zvw3` or `curl`, never `ping`.

### 🧠 Retrieval Practice
1. In your own words, why can two Docker containers on different hosts clash on `172.17.0.2`, while Kubernetes Pods never need `-p` port mapping between nodes?
2. A Pod in namespace `payments` wants to reach Service `mart-sales` in namespace `mart-app` on port `8080`. What exact URL should it use?
3. Why does a default Pod with `ndots:5` send multiple failed DNS queries before resolving `api.github.com`?

### ⚡ Common Mistake
* **Using `ping` to test a Service**: When `ping 10.96.4.10` times out, engineers panic and think the network is dead. ICMP ping does not match TCP/UDP Service NAT rules. Use `nc -zvw3 10.96.4.10 8080`.
* **Forgetting `dnsPolicy: ClusterFirstWithHostNet`**: Pods running with `hostNetwork: true` default to the node's `/etc/resolv.conf`, so they cannot resolve `mart-sales.mart-app.svc.cluster.local` unless `ClusterFirstWithHostNet` is set.

### 📋 Key Concept
* **A Service is only a contract; `EndpointSlice` + `kube-proxy` (or Cilium eBPF) do the work.** The Service object stores the VIP and selector in `etcd`. The `EndpointSlice` controller watches Pods and builds the healthy IP list. Then `kube-proxy` or Cilium writes kernel rules so packets to the VIP actually reach those Pods.

### 💡 Pro Tip
* **Use named `targetPort`s**: Name your container ports (`name: http`, `containerPort: 8080`) in the Deployment, and set `targetPort: http` in the Service. Even if developers later move the container to port `9090`, you only update the Deployment—no Service edit needed.

### 🔬 Hands-On Exercise (Safe Scratch Namespace)
Run each numbered step one at a time in your lab cluster (`KUBECONFIG=~/.kube/config3` or `~/.kube/dev-cluster.yaml`):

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
   kubectl run probe --rm -it --restart=Never --image=curlimages/curl -n svc-lab -- curl -sI http://web-demo:8080
   ```
   **What you should see:** `HTTP/1.1 200 OK` from nginx.
6. Clean up everything cleanly:
   ```bash
   kubectl delete namespace svc-lab
   ```
   **What you should see:** `namespace "svc-lab" deleted`.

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

## 12. Exercises, Assessments & Answer Key

### A. Knowledge Check
1. **Why** does a Kubernetes `ClusterIP` never show up when you run `ip addr` on a worker node?
2. **Why** did Kubernetes replace single `Endpoints` objects with `EndpointSlices` (GA in v1.21) for large Services?
3. **Why** can setting `externalTrafficPolicy: Local` break traffic even though it fixes the SNAT client-IP problem?

### B. Command Practice (Predict First!)
Before running or checking the Answer Key, predict what each command prints:
1. You create `Service/api` with `port: 80`, `targetPort: 8080`, `selector: {app: api}`. Two Pods exist with labels `app: api, env: prod`, but one Pod is failing its `readinessProbe`. What does `kubectl get endpoints api` display?
2. Inside a Pod in namespace `mart-app`, you run `cat /etc/resolv.conf` and then `nslookup google.com`. How many DNS queries does the Pod's resolver attempt if IPv4-only is queried, and in what order?

### C. YAML / API Reading
Read this manifest carefully and answer the questions below:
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
3. What happens if `mart-sales` runs on `knode-02` and calls `store-pg-read:5432`, when `store-pg-2` (the only replica) runs on `knode-04`?

### D. Troubleshooting Scenario (Hints First!)
**Symptom:** After deploying a new Service `mart-audit` in namespace `mart-app`, `mart-banking` logs `dial tcp 10.96.18.44:8080: connect: connection refused`. However, `nslookup mart-audit` works and returns `10.96.18.44`.

* **Hint 1:** Notice the error is `connection refused`, **not** `no such host` and **not** `timed out`. That means DNS worked and packets reached something.
* **Hint 2:** Compare the Service's `targetPort` with what the `mart-audit` container actually listens on, and check whether `EndpointSlice` is empty.
* **Question:** What are the two most likely root causes, and which two commands confirm which one it is?

### E. Practical Challenge
Write a YAML manifest for a **Headless Service** named `nats-cluster` in namespace `nats-system` that selects Pods with `app: nats`, exposes port `6222` (`cluster`), and includes `publishNotReadyAddresses: true` so NATS nodes can discover each other during startup before readiness passes. Also write a Pod `dnsConfig` snippet that sets `ndots` to `"2"`.

### F. Competency Checklist
Before moving to Lesson 0006, verify you can:
- [ ] Explain `netns`, `veth`, Linux bridge, routing, MTU, SNAT, and DNAT in plain English.
- [ ] Trace a packet from Pod A to Pod B (same node and cross-node) and from a Pod to a `ClusterIP` Service.
- [ ] Compare `ClusterIP`, `NodePort`, `LoadBalancer`, `ExternalName`, and Headless Services.
- [ ] Explain how `EndpointSlices`, `kube-proxy` (`iptables` / `nftables` / `IPVS`), and Cilium eBPF route Service traffic.
- [ ] Diagnose `<none>` endpoints, `ndots:5` DNS storms, SNAT client-IP loss, and VXLAN MTU blackholes.

---

### Answer Key

#### A. Knowledge Check
1. Because `ClusterIP` is a **virtual IP** implemented as kernel routing/NAT rules (`iptables`, `nftables`, `IPVS`, or eBPF maps) by `kube-proxy` or Cilium, not bound to any physical or virtual interface.
2. A single `Endpoints` object stored every Pod IP in one `etcd` key, forcing every node to download the whole giant list whenever a single Pod changed. `EndpointSlices` split endpoints into chunks of up to 100 IPs so updates are small and fast.
3. Under `externalTrafficPolicy: Local`, a node only delivers traffic to Pods running locally on that same node. If an external load balancer or L2 VIP sends traffic to a node with no ready local Pod, that node drops the packet.

#### B. Command Practice
1. Only **1 Pod IP** (`<pod1-ip>:8080`) appears as a ready endpoint. Although both Pods match `app: api` (subset matching ignores `env: prod`), the `EndpointSlice` controller excludes unready Pods from active routing.
2. **4 IPv4 queries** in order:
   1. `google.com.mart-app.svc.cluster.local` (`NXDOMAIN`)
   2. `google.com.svc.cluster.local` (`NXDOMAIN`)
   3. `google.com.cluster.local` (`NXDOMAIN`)
   4. `google.com.` (resolved!)
   *(Double that to 8 if the client queries both `A` and `AAAA` records.)*

#### C. YAML / API Reading
1. **No.** `type: ClusterIP` allocates an internal-only VIP reachable only inside the cluster.
2. Only Pods in namespace `mart-app` that have **both** labels `cnpg.io/cluster: store-pg` AND `role: replica` AND are passing readiness probes.
3. **The connection fails!** Because `internalTrafficPolicy: Local` restricts traffic from `knode-02` to replicas running on `knode-02` only; it will not forward across nodes to `knode-04`.

#### D. Troubleshooting Scenario
* **Root causes:** Either (1) `EndpointSlice` is empty (or points to a wrong `targetPort` where the container is not listening), or (2) `targetPort` is set to e.g. `8080` while the container listens on `8000` (so the Pod's kernel sends TCP RST = `connection refused`). Note: an empty `EndpointSlice` in `iptables` mode often produces `connection refused` or `network unreachable` depending on kernel/CNI reject rules.
* **Confirming commands:**
  1. `kubectl get endpointslices -n mart-app -l kubernetes.io/service-name=mart-audit -o wide` (checks if Pod IPs exist and what port is targeted).
  2. `kubectl describe pod -n mart-app -l app=mart-audit` (checks the container's `Port` and Pod `Ready` state).

#### E. Practical Challenge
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

#### Multiple-Choice Mastery Check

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

**Question 3:** A Pod in namespace `mart-app` runs `curl https://api.external.com`. CoreDNS logs show queries for `api.external.com.mart-app.svc.cluster.local` before the real query succeeds. Why does this happen, and what fixes it cleanly?
* A) CoreDNS is misconfigured; delete the `kubernetes` plugin from `Corefile`.
* B) `/etc/resolv.conf` has `ndots:5`; add `dnsConfig` with `ndots: "2"` (or use a trailing dot) on the Pod.
* C) The Pod lacks `dnsPolicy: ClusterFirstWithHostNet`; enable `hostNetwork: true`.
* D) The Service needs `clusterIP: None`; change it to a Headless Service.

**Correct Answer: B**
* **Why B is right:** `api.external.com` has 2 dots, which is less than `ndots:5`, so the OS tries all 3 search domains first. Setting `ndots: "2"` in `dnsConfig` (or adding a trailing dot `api.external.com.`) makes 2-dot external domains resolve directly.
* **Why A is wrong:** Deleting the `kubernetes` plugin from CoreDNS would break all internal cluster Service discovery.
* **Why C is wrong:** `ClusterFirstWithHostNet` is only for Pods using `hostNetwork: true`; enabling `hostNetwork` exposes the host network and does not change `ndots:5`.
* **Why D is wrong:** Headless Services are for internal StatefulSets; they have nothing to do with external DNS search paths.
