# Lesson 0006: CNI, Ingress, Gateway API, NetworkPolicies & Service Mesh

---

## 1. What Is It?

Lesson 0005 showed how a **Service** gives Pods a fixed virtual IP and DNS name. Now we look at the four layers around Services that make a real production cluster work:

1. **CNI (Container Network Interface)**: The network plugin (such as **Flannel**, **Calico**, or **Cilium**) that actually gives every Pod its IP address and carries packets across nodes.
2. **Edge Gateways (`Ingress`, Apache APISIX, and Gateway API)**: The smart Layer 7 front door that receives external HTTP/HTTPS traffic, terminates TLS certificates, and routes URLs like `paloma.example/banking/*` to internal Services.
3. **`NetworkPolicy`**: The internal firewall rules that decide which Pods are allowed to talk to which Pods and external IPs.
4. **Service Mesh**: An optional extra layer (such as **Istio**, **Linkerd**, or **Cilium Service Mesh**) that adds mutual TLS (mTLS), SPIFFE workload identity, retries, and circuit breaking for Pod-to-Pod traffic.

* **Category**: Cluster Networking / Edge Traffic Routing / Micro-segmentation Security.
* **Problem It Solves**:
  * Plain Kubernetes does **not** include a Pod network driver—without a CNI plugin, Pods stay `Pending` or `ContainerCreating`.
  * A `LoadBalancer` Service only understands Layer 4 (IP + TCP/UDP port); it cannot inspect hostnames or URL paths or decrypt HTTPS for 20 microservices on one public IP.
  * By default, Kubernetes lets **every Pod talk to every other Pod** across all namespaces—one compromised Pod can scan your database unless `NetworkPolicy` locks the doors.
* **Where It Is Used**: In Paloma's production cluster (`knode-01`–`knode-06`), **Cilium** is the CNI, **Cilium L2 announcements** publish VIP `192.0.2.219`, **Apache APISIX** terminates TLS and routes `/banking/*` and `/auth/*`, and `NetworkPolicy` isolates `mart-app` services such as `mart-pay-connector` and `mart-sales`.

### Everyday Analogy: The Secured Office Campus

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    THE SECURED OFFICE CAMPUS ANALOGY                    │
│                                                                         │
│ • CNI (Flannel / Calico / Cilium) = The roads, hallways, and room keys. │
│   (Gives every office a room number and connects floors together.)      │
│                                                                         │
│ • VIP + L2 Announcement = The single street number on the front gate.   │
│   (One security guard holds the gate sign ".219" at any given time.)    │
│                                                                         │
│ • Ingress / APISIX / Gateway API = The lobby reception desk.            │
│   (Checks HTTPS badge, reads "Visiting Banking", sends to floor 3.)     │
│                                                                         │
│ • NetworkPolicy = Keycard locks on every department door.               │
│   (Reception can open port 8080; coworkers use side door 50051.)        │
│                                                                         │
│ • Service Mesh = Armored couriers checking ID cards on every hallway    │
│   trip (mTLS + retries). Great for strict compliance; extra work if     │
│   your hallways are already locked down!                                │
└─────────────────────────────────────────────────────────────────────────┘
```

**What this diagram shows:** The CNI builds the underlying roads between Pods. The VIP and Gateway (`Ingress`, APISIX, or Gateway API) provide one smart lobby for outside visitors. `NetworkPolicy` acts as door keycards inside the building, and a Service Mesh adds encrypted courier checks between rooms when needed.

---

## 2. Why Do We Use It?

### Before vs. After (Paloma Production Edge Story)

```
BEFORE (NodePort + No Policy + SNAT):
Customer ──> NodePort 30104 on any node ──> mart-pay-connector
• Every node exposes high ports; no shared TLS or path routing.
• Any Pod in any namespace can hit mart-pay-connector or forge headers.
• Client IP is hidden by SNAT behind node internal IP 10.0.0.200.

AFTER (Cilium VIP + APISIX + Local Policy + NetworkPolicy):
Customer ──> Transparent WAF ──> VIP 192.0.2.219 (one L2 lease holder)
         ──> APISIX Pod on that same node (TLS ends, forward-auth runs)
         ──> mart-pay-connector:8080 (NetworkPolicy allows ONLY apisix!)
• One controlled front door, one TLS certificate, one auth check.
• Sibling apps in mart-app still use gRPC port 50051.
• Real customer IP survives in X-Forwarded-For and cannot be forged inside.
```

**What this diagram shows:** Combining Cilium VIPs, an L7 gateway (APISIX), `externalTrafficPolicy: Local`, and `NetworkPolicy` turns an open cluster into a single-entry, auditable, least-privilege platform.

### Key Benefits

1. **Pluggable Pod networking**: CNI lets you pick simple overlays (Flannel), BGP routing (Calico), or eBPF speed and observability (Cilium).
2. **One public IP for dozens of services**: `Ingress`, `ApisixRoute`, or `Gateway API` routes by hostname and URL path and handles TLS in one place.
3. **Zero-trust internal doors**: `NetworkPolicy` turns "allow all" into an explicit allow-list.
4. **Role separation**: Gateway API splits cluster infrastructure (`GatewayClass`, `Gateway`) from app routes (`HTTPRoute`).

### When Should You Avoid Certain Features?

* **Avoid L2 VIP announcements across routed subnets**: L2 ARP announcements only work when clients (or the upstream WAF/router) sit on the same Layer 2 broadcast LAN as the worker nodes. Across routers, use BGP.
* **Avoid L7 HTTP `CiliumNetworkPolicy` on ultra-low-latency paths unless needed**: L7 rules redirect packets through a user-space Envoy proxy, adding CPU and latency. Use kernel L3/L4 `NetworkPolicy` when port-level rules are enough.
* **Avoid strict Egress `NetworkPolicy` before mapping dependencies**: Forgetting UDP/TCP port `53` for CoreDNS instantly breaks all DNS lookups inside that Pod!
* **Avoid a full Service Mesh on small/medium clusters**: If Cilium already provides encryption/policies and APISIX already handles edge routing and auth, adding Istio/Linkerd sidecars adds memory, CPU, and debugging overhead you may not need.

---

## 3. How Does It Work? (CNI, Routing APIs, Policies & Service Mesh)

> **Upstream Kubernetes vs. Third-Party Components**:
> * **Upstream Kubernetes**: CNI specification interface called by `kubelet`, `Ingress` (`networking.k8s.io/v1`), `GatewayClass`/`Gateway`/`HTTPRoute` (`gateway.networking.k8s.io/v1`, GA in late 2023 / K8s v1.29–v1.32+), and `NetworkPolicy` (`networking.k8s.io/v1`).
> * **Third-Party CNIs, Gateways & Meshes**: Flannel, Calico, Cilium (`CiliumLoadBalancerIPPool`, `CiliumL2AnnouncementPolicy`, `CiliumNetworkPolicy`), Apache APISIX (`ApisixRoute`), Istio, and Linkerd are installed separately as add-ons/CRDs.

---

### 3.1 How CNI Works (Binaries, Config, Lifecycle & IPAM)

Kubernetes itself does **not** create Pod `veth` pairs or assign Pod IPs. Instead, `kubelet` tells the container runtime (`containerd`), and `containerd` executes the **CNI plugin**.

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

#### Comparing CNI Implementations: Flannel vs. Calico vs. Cilium

| Feature | **Flannel** | **Calico** | **Cilium** (Used in Paloma) |
| :--- | :--- | :--- | :--- |
| **Main Mechanism** | Simple Linux bridge + **VXLAN** overlay (`flannel.1`) | BGP direct routing **or** IPIP / VXLAN overlay | **eBPF** programs on kernel socket and `tc` hooks |
| **Upstream `NetworkPolicy`?** | **No** (accepts YAML, enforces nothing!) | **Yes** (`iptables`/eBPF + `GlobalNetworkPolicy` CRD) | **Yes** (identity-based eBPF + `CiliumNetworkPolicy` CRD) |
| **L7 HTTP/gRPC Policy?** | No | Limited / Envoy add-on | **Yes** (built-in Envoy L7 rules) |
| **BGP / L2 VIP Support** | No | BGP Pod routing + BGP LoadBalancer | **LB-IPAM** + **L2 ARP** + **BGP control plane** |
| **Observability** | Basic host tools (`tcpdump`) | Flow logs (Enterprise/OSS) | **Hubble** + `cilium-dbg monitor` |
| **Best Fit** | Tiny labs / learning | Classic routed data centers & strict policies | Modern production clusters needing speed, VIPs & visibility |

#### Overlay Networking vs. BGP Routed Networking

* **Overlay (VXLAN / IPIP)**: Wraps Pod packets inside outer node-to-node packets (UDP port `8472` for VXLAN). Works on **any** LAN or cloud network because switches only see node IPs. Tradeoff: small encapsulation overhead and lower MTU (`1450` instead of `1500`).
* **BGP Routed (No Overlay)**: Each node runs a BGP (Border Gateway Protocol) speaker that tells physical routers: *"Pod subnet `10.0.2.0/24` is behind node `192.0.2.103`."* No encapsulation overhead, full 1500 MTU, highest throughput—but requires physical/cloud routers that peer via BGP.

---

### 3.2 Cilium Architecture & Paloma's L2 VIP + `Local` Flow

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

---

### 3.3 Edge Routing: `Ingress` vs. Apache APISIX vs. `Gateway API`

#### Why an `Ingress` Object Alone Does Nothing
An upstream `Ingress` resource (`networking.k8s.io/v1`) is **just a YAML text rule stored in `etcd`**. By itself, Kubernetes runs no reverse proxy for `Ingress`. You **must** install an **Ingress Controller** (such as Ingress-NGINX, Traefik, HAProxy, or Apache APISIX Ingress Controller) that watches `Ingress` objects, loads TLS Secrets, and configures its proxy engine.

#### TLS Termination & Host/Path Routing
Instead of installing SSL certificates inside 20 backend containers, the gateway loads a `kubernetes.io/tls` Secret (`tls.crt` + `tls.key`), decrypts HTTPS at the cluster edge (**TLS termination**), inspects the HTTP `Host` header (e.g., `paloma.example`) and URL path (e.g., `/banking/*`), rewrites or checks auth plugins, and forwards plain HTTP or internal mTLS to the backend `Service`.

#### Gateway API (`gateway.networking.k8s.io/v1`, GA) — The Modern Upstream Standard
`Ingress` stopped adding core features because complex routing forced vendors into messy `annotations`. **Gateway API v1** (GA in late 2023, standard across K8s v1.29–v1.32+) replaces it with a clean **three-role split**:
1. **Infrastructure Provider -> `GatewayClass`** (cluster-scoped): Declares which controller handles gateways (e.g., `io.cilium/gateway-controller` or `apisix`).
2. **Cluster / Platform Operator -> `Gateway`** (namespaced): Defines the listening ports (`80`, `443`), VIP/LoadBalancer, TLS certificate Secrets, and which namespaces may attach routes (`allowedRoutes`).
3. **Application Team -> `HTTPRoute` / `GRPCRoute` / `TLSRoute`**: Defines hostnames, path matches, header/URL-rewrite filters, traffic-splitting weights, and `backendRefs` to Services. (Cross-namespace backends require an explicit **`ReferenceGrant`** for security.)

---

### 3.4 `NetworkPolicy` Semantics (Default Allow, Default Deny, Additive Union, DNS Trap)

Upstream `NetworkPolicy` (`networking.k8s.io/v1`) follows four strict rules:

1. **No policy selects a Pod = Default Allow**: That Pod accepts all inbound (`Ingress`) and all outbound (`Egress`) connections.
2. **Any policy selects a Pod for `Ingress` = Default Deny Inbound (except allowed rules)**: Only traffic matching at least one `ingress` rule is allowed; everything else is silently dropped (timeout, not connection refused). Same for `Egress`.
3. **Policies are Additive (Union)**: There is **no `Deny` action** in upstream `NetworkPolicy`. If Policy A allows port `8080` and Policy B allows port `50051`, the Pod allows `8080` **OR** `50051`.
4. **AND vs. OR inside `from` / `to` (Critical YAML Rule)**:
   * Two selectors under **one** `-` list item (`- namespaceSelector: ...` + `podSelector: ...` at the same indent) = **AND** (must match BOTH namespace AND pod labels).
   * Two selectors as **two separate** `-` list items = **OR** (matches EITHER).

#### The DNS Egress Trap!
If you add `Egress` to `spec.policyTypes` on a Pod without adding an egress rule for DNS, the Pod **cannot resolve any hostname** (`mart-sales`, `store-pg-rw`, or external domains). Always include an egress rule allowing UDP and TCP port `53` to `kube-system` (`k8s-app: kube-dns`) whenever you restrict Egress!

---

### 3.5 Service Mesh Concepts (Sidecar, Ambient & Sidecarless eBPF)

A **Service Mesh** manages **east-west** (Pod-to-Pod) traffic inside the cluster with L7 intelligence and zero-trust security, without changing application code.

* **Control Plane vs. Data Plane**:
  * **Control Plane** (`istiod`, Linkerd control plane, Cilium operator): Issues certificates, pushes routing/retry configs, and manages service identities.
  * **Data Plane**: Intercepts Pod packets to encrypt, route, retry, and measure metrics.
* **Three Data Plane Models**:
  1. **Sidecar Proxy (Classic Istio / Linkerd)**: Injects an Envoy or linkerd2-proxy container into **every Pod**. Since K8s v1.28–v1.32, **Native Sidecars** (`initContainers` with `restartPolicy: Always`) fix startup/shutdown ordering bugs where the app started before the proxy was ready. *Cost*: High memory/CPU across hundreds of Pods.
  2. **Ambient Mode (Istio Ambient)**: Removes per-Pod sidecars! Uses a lightweight shared per-node L4 proxy (**`ztunnel`**) for mTLS, and spins up an optional per-namespace L7 **Waypoint Proxy** only for namespaces that need L7 retries/routing.
  3. **Sidecarless eBPF (Cilium Service Mesh)**: Handles mTLS (WireGuard/IPsec) and L3/L4 routing directly in kernel eBPF, using a shared per-node Envoy proxy only when L7 HTTP features are configured.
* **Core Features**:
  * **mTLS & SPIFFE Identity**: Both client and server Pods verify X.509 certificates automatically rotated by the mesh, encoding identity as a **SPIFFE ID** (`spiffe://cluster.local/ns/mart-app/sa/mart-banking`).
  * **Resilience**: Automated **retries** on safe 503 errors, per-route **timeouts**, and **circuit breaking** (ejecting failing backend Pods so one slow service does not cascade into a full outage).
* **When a Service Mesh Is Unnecessary**: Do **not** install a Service Mesh if your cluster is small-to-medium, you do not need Pod-to-Pod mTLS/SPIFFE yet, or your CNI (Cilium) + API Gateway (APISIX) already solve your encryption, policy, and routing needs. A mesh adds real operational complexity.

---

## 4. Decision Tree: Choosing Edge, Policy & Mesh Architecture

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

**What this diagram shows:** Pick VIP delivery (L2 vs. BGP), client IP handling (`Local` vs. `Cluster`), and routing API (`ApisixRoute` vs. `Gateway API` vs. `Ingress`) first, then layer `NetworkPolicy` (and only add a Service Mesh when L3/L4 policies + gateway features are genuinely not enough).

---

## 5. Tradeoff Analysis

### 5.1 Edge Routing APIs

| Dimension | `Ingress` (`networking.k8s.io/v1`) | `ApisixRoute` (`apisix.apache.org/v2`) | `Gateway API` (`gateway.networking.k8s.io/v1`) |
| :--- | :--- | :--- | :--- |
| **Upstream Standard?** | Yes (feature-frozen) | **No** (Apache APISIX CRD) | **Yes** (v1 GA, active standard) |
| **Role Separation** | None | None | **Yes** (`GatewayClass` / `Gateway` / `HTTPRoute`) |
| **Plugins & Auth** | Vendor-specific annotations | Native (`forward-auth`, `proxy-rewrite`) | Portable `filters` + `ExtensionRef` |
| **Portability** | Medium | Low (APISIX only) | **High** (Cilium, Envoy, Istio, APISIX) |

### 5.2 Service Mesh Approaches

| Dimension | Sidecar (Istio / Linkerd) | Istio Ambient (`ztunnel` + Waypoint) | Sidecarless eBPF (Cilium) | No Mesh (CNI + Gateway) |
| :--- | :--- | :--- | :--- | :--- |
| **Pod Memory Overhead** | High (1 proxy per Pod) | Low-Medium (per-node + optional L7) | Low (shared kernel + node Envoy) | **Lowest** |
| **mTLS & SPIFFE ID** | Built-in | Built-in | Built-in (WireGuard/IPsec + SPIFFE) | Manual / app-level |
| **L7 Retries & Circuit Breaking** | Full | With Waypoint proxy | With Envoy L7 | At API Gateway only |
| **Operational Complexity** | High | Medium | Medium | **Low** |

---

## 6. Command Deep Dive (The Human Way)

> **Cluster Context Reminder**: Always verify your `KUBECONFIG` before running commands (`~/.kube/config2` or `~/.kube/prod-cluster.yaml` for prod; `~/.kube/config3` or `~/.kube/dev-cluster.yaml` for lab). Every command below uses at most **one pipe** (`| grep`) and zero loops or `&&` chains.

### 6.1 Stage 1 — Inspection & Discovery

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

### 6.2 Stage 2 — Connectivity & Probing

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

### 6.3 Stage 3 — Mutation (With Maintenance Safety Warning)

> **Warning (mutating & high-blast-radius commands):** In ArgoCD-managed namespaces (`mart-*`), live `kubectl edit`/`apply` changes are overwritten by `selfHeal`. Always commit changes in `~/manifests` (or use `helm upgrade` for APISIX).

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

### 6.4 Stage 4 — Verification & Gateway API Status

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

### 6.5 Stage 5 — Low-Level OS & Cilium eBPF Inspection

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

### Advanced (optional)

> Normally, reading `kubectl logs` or `kubectl describe svc` by eye is faster and less error-prone. Use `jsonpath` only when scripting a single compact status check across fields.

```bash
kubectl get svc apisix-gateway -n apisix -o jsonpath='{.spec.externalTrafficPolicy} {.spec.healthCheckNodePort} {.status.loadBalancer.ingress[0].ip}{"\n"}'
```
**What you should see:** `Local 3xxxx 192.0.2.219`.

---

## 7. Configuration Breakdown: Line by Line & Field-Level Reference

### 7.1 Annotated YAML Manifests

#### A. Cilium VIP Pool & L2 Policy (`cilium-l2.yaml` — Third-Party Cilium CRDs)
```yaml
apiVersion: cilium.io/v2alpha1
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

#### B. Upstream `Ingress` (`paloma-ingress.yaml` — Core K8s)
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

#### C. Apache `ApisixRoute` (`mart-banking-route.yaml` — Third-Party APISIX CRD)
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

#### D. Gateway API (`gateway-and-route.yaml` — Upstream Standard v1 GA)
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

#### E. `NetworkPolicy` — Ingress + Safe Egress with DNS (`mart-pay-policy.yaml`)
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
  - to:                           # CRITICAL: Always allow CoreDNS on 53!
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

---

### 7.2 Field-Level Reference Blocks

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

## 8. What Can You Change? (Customization & Blast Radius)

| Setting | Where to Change | Default | Blast Radius |
| :--- | :--- | :--- | :--- |
| **`CiliumL2AnnouncementPolicy` `nodeSelector`** | Cilium CRD + node labels | All nodes | **High**: Moves the VIP (~15s); must match nodes running APISIX Pods under `Local`. |
| **`CiliumLoadBalancerIPPool.spec.blocks`** | Cilium CRD | None | **High**: Overlapping with LAN DHCP causes ARP conflicts across the network. |
| **`externalTrafficPolicy`** | APISIX Helm values | `Cluster` | **Critical**: Setting `Local` when the lease holder lacks a ready Pod causes a 100% outage. |
| **`NetworkPolicy.spec.policyTypes`** | App manifests repo | No policy (open) | **Critical**: Adding `Egress` without DNS port `53` breaks every outbound connection and name lookup. |
| **`Gateway.spec.listeners[].allowedRoutes`** | Gateway YAML | `Same` namespace | **Medium**: Too strict blocks `HTTPRoute`s in app namespaces; `All` allows any namespace to attach. |
| **APISIX `replicaCount` & `podAntiAffinity`** | APISIX Helm values | `1` replica | **High**: Fewer replicas than L2-labelled nodes breaks `externalTrafficPolicy: Local`. |

---

## 9. Troubleshooting Common Problems

### Scenario 1: Every Transaction Log Shows `10.0.0.200` Instead of Real User IPs

* **Symptom**: Audit logs in `mart-panel` show `10.0.0.200` for every user.
* **Step 1 — Gather Information**:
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
* **Step 2 — Form Hypothesis**: `kube-proxy` is SNATing external traffic from `knode-01` to worker nodes because `externalTrafficPolicy` is `Cluster` (and `knode-01` has no APISIX Pod anyway).
* **Step 3 — Test**: Check `tcpdump` on `knode-01` port `443` to confirm real public client IPs reach `.219` (proving the WAF is transparent), and check `sudo iptables -t nat -S | grep apisix-gateway` to confirm `KUBE-MARK-MASQ`.
* **Step 4 — Surgical Fix (Zero Downtime Order)**:
  1. Scale APISIX to 4 replicas with required `podAntiAffinity` across `knode-02`–`knode-05`.
  2. Label `knode-02`–`knode-05` with `apisix.paloma.example/l2=true` and add `nodeSelector` to `CiliumL2AnnouncementPolicy` so `knode-01` releases the VIP.
  3. Update APISIX Helm values to `externalTrafficPolicy: Local`, wait for `rollout status`, then configure Gin `SetTrustedProxies` (`10.0.0.0/16`) + `NetworkPolicy` so internal Pods cannot spoof `X-Forwarded-For`.

---

### Scenario 2: First `NetworkPolicy` Applied, Now `mart-profit` Times Out Calling `mart-sales`

* **Symptom**: External browser traffic through APISIX works (`200 OK`), but `mart-profit` logs `rpc error: code = Unavailable ... context deadline exceeded` calling `mart-sales:50051`.
* **Step 1 — Gather Information**:
  ```bash
  kubectl describe networkpolicy -n mart-app
  ```
  ```bash
  kubectl run np-probe --rm -it --restart=Never -n mart-app --image=nicolaka/netshoot -- nc -zvw3 mart-sales 50051
  ```
  **What you should see:** `nc` times out, and `describe networkpolicy` shows only `apisix` on port `8080` is allowed.
* **Step 2 — Form Hypothesis**: Adding the first `Ingress` policy switched `mart-sales` to default-deny for all other callers, accidentally dropping sibling gRPC port `50051`.
* **Step 3 — Test**: Run `cilium-dbg monitor --type drop` on the `cilium-agent` Pod on `mart-sales`'s node—it prints `Policy denied` for destination TCP port `50051`.
* **Step 4 — Surgical Fix**: Add a second `ingress` rule in the manifests repo allowing `namespaceSelector: {kubernetes.io/metadata.name: mart-app}` on TCP `50051`, commit, and let ArgoCD sync.

---

### Scenario 3: `paloma.example` Goes Down When Draining `knode-03` for Maintenance

* **Symptom**: An engineer runs `kubectl drain knode-03 --ignore-daemonsets` and `https://paloma.example/` immediately times out for 15–20 seconds (or until `knode-03` reboots).
* **Step 1 — Gather Information**:
  ```bash
  kubectl get leases -n kube-system | grep l2announce
  ```
  ```bash
  kubectl get pods -n apisix -o wide
  ```
  **What you should see:** `knode-03` is still the L2 lease `HOLDER`, even though its APISIX Pod is `Terminating` or gone!
* **Step 2 — Form Hypothesis**: Cilium L2 announcement ignores Pod health. Because `externalTrafficPolicy` is `Local`, `knode-03` keeps answering ARP for `.219` and drops every packet while its APISIX Pod is absent.
* **Step 3 — Test**: Probe `curl -sI http://<knode-03-ip>:<healthCheckNodePort>/healthz` -> returns `503 Service Unavailable` (`localEndpoints: 0`), while `arping` confirms `knode-03` still answers for `.219`.
* **Step 4 — Surgical Fix**: Always run `kubectl label node knode-03 apisix.paloma.example/l2-` **first** and wait for another node to take the lease before draining.

---

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) | Human Command to Run |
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

## 10. Key Callouts & Pedagogical Drills

### ⚠️ Exam Alert (CKA / CKAD)
* **No policy = open; any policy = default deny for listed `policyTypes`**: Setting `podSelector: {}` with `policyTypes: [Ingress]` and no `ingress` rules creates a namespace-wide default-deny inbound firewall.
* **One `-` item vs. two `-` items**: Combining `namespaceSelector` and `podSelector` under a single `-` list item means **AND**. Putting `-` in front of each means **OR**.
* **Controllers are mandatory**: Creating an `Ingress` without an Ingress Controller, a `Gateway` without a `GatewayClass` controller, or a `NetworkPolicy` on Flannel (no policy engine) stores YAML in `etcd` and does **nothing**!

### 🧠 Retrieval Practice
1. What are the two files/directories every Linux node uses for CNI plugins (`kubelet`/`containerd`)?
2. Why did `NetworkPolicy` break DNS lookups when someone added `policyTypes: [Ingress, Egress]` with only a Postgres egress rule?
3. What is the difference between `GatewayClass`, `Gateway`, and `HTTPRoute`, and which team owns each?

### ⚡ Common Mistake
* **Using Service `port` (80) instead of container `targetPort` (8080) in `NetworkPolicy`**: NetworkPolicy evaluates packets **after** Service DNAT, so `ports[].port` in `NetworkPolicy` must match the Pod's container port (`8080`), not the Service front-end port (`80`)!
* **Adding `nodeSelector` to the APISIX Deployment to match L2 nodes**: Put `nodeSelector` on `CiliumL2AnnouncementPolicy`, and use `podAntiAffinity` + `replicaCount` on the APISIX Deployment so Pods spread one per node instead of piling onto one worker.

### 📋 Key Concept
* **Real client IP survives only if every hop preserves it.** Walk the chain end to end: Transparent WAF (preserves source IP) -> Cilium L2 Lease Holder -> `externalTrafficPolicy: Local` (skips SNAT) -> APISIX (`remote_addr` -> `X-Forwarded-For`) -> Backend App (`SetTrustedProxies` limited to `10.0.0.0/16` + `NetworkPolicy` blocking internal XFF spoofing).

### 💡 Pro Tip
* **Test `NetworkPolicy` before enforcing Egress**: Roll out `Ingress`-only policies first (`policyTypes: [Ingress]`). Only add `Egress` after listing every dependency (CoreDNS `53/UDP+TCP`, Postgres `5432`, NATS `4222`, Consul `8500`, MinIO `9000`) and verifying with `cilium-dbg monitor --type drop` in `mart-lab`.

### 🔬 Hands-On Exercise (Safe Scratch Namespace in `mart-lab`)
Run each numbered step one by one (`KUBECONFIG=~/.kube/config3`):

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
   **What you should see:** `pod/web created` and `service/web exposed`.
3. Confirm open connectivity before any policy (`succeeded!`):
   ```bash
   kubectl run probe --rm -it --restart=Never -n np-lab --image=nicolaka/netshoot -- nc -zvw3 web 80
   ```
   **What you should see:** `Connection to web ... port 80 [tcp/http] succeeded!`.
4. Save a default-deny-ingress file `deny-all.yaml` (`podSelector: {}`, `policyTypes: [Ingress]`) and apply it:
   ```bash
   kubectl apply -f deny-all.yaml
   ```
   **What you should see:** `networkpolicy.networking.k8s.io/default-deny-ingress created`.
5. Repeat Step 3 and watch it time out:
   ```bash
   kubectl run probe --rm -it --restart=Never -n np-lab --image=nicolaka/netshoot -- nc -zvw3 web 80
   ```
   **What you should see:** `nc: connect to web port 80 (tcp) failed: Operation timed out`.
6. Apply `allow-client.yaml` allowing `podSelector: {matchLabels: {role: client}}` on TCP `80`, then probe with `--labels=role=client`:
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

| Task | Human Command |
| :--- | :--- |
| Check Cilium agent status | `kubectl exec -n kube-system ds/cilium -c cilium-agent -- cilium-dbg status --brief` |
| Check VIP pools | `kubectl get ciliumloadbalancerippools` |
| Check current L2 VIP holder | `kubectl get leases -n kube-system \| grep l2announce` |
| Remove L2 label before drain | `kubectl label node <node> apisix.paloma.example/l2-` |
| Restore L2 label after maintenance | `kubectl label node <node> apisix.paloma.example/l2=true` |
| List Ingresses, Gateway API, Policies | `kubectl get ingress,httproutes,networkpolicies -A` |
| Probe port from source namespace | `kubectl run p --rm -it --restart=Never -n <ns> --image=nicolaka/netshoot -- nc -zvw3 <svc> <port>` |
| Watch live Cilium policy drops | `kubectl exec -n kube-system <cilium-pod> -c cilium-agent -- cilium-dbg monitor --type drop` |
| Inspect Gateway API route status | `kubectl describe httproute <name> -n <ns>` |
| Check CNI binaries & config on node | `ls /opt/cni/bin` and `ls /etc/cni/net.d` |

---

## 12. Exercises, Assessments & Answer Key

### A. Knowledge Check
1. **Why** does creating an upstream `Ingress` manifest on a bare Kubernetes cluster not expose any HTTP route until you install an Ingress Controller?
2. **Why** does `Cilium` scale better than `iptables`-based CNIs when you have thousands of Services and Policies?
3. **Why** would a platform team choose **not** to install Istio sidecars on a cluster already running Cilium and APISIX?

### B. Command Practice (Predict First!)
Before checking the Answer Key, predict what happens for each scenario:
1. You install **Flannel** as your cluster CNI, then apply a valid `default-deny-ingress` `NetworkPolicy` in namespace `payments`. Does `kubectl apply` succeed, and what happens when a Pod tries to connect to `payments`?
2. You run `kubectl get pods -n mart-app --show-labels` and see `app=mart-sales`. You apply a `NetworkPolicy` with `podSelector: {matchLabels: {app: mart-sale}}` (missing the `s`). What does `cilium-dbg endpoint list` show under `POLICY (ingress)` for the `mart-sales` Pod?

### C. YAML / API Reading
Inspect this `NetworkPolicy` snippet carefully:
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

### D. Troubleshooting Scenario (Hints First!)
**Symptom:** A team adds a strict `NetworkPolicy` to `mart-banking` with `policyTypes: [Ingress, Egress]`. They allow ingress from `apisix` on `8080`, and egress to `store-pg` Pods on `5432` and `nats` Pods on `4222`. Immediately after ArgoCD syncs, `mart-banking` fails to connect to `store-pg-rw` with `dial tcp: lookup store-pg-rw.mart-app.svc.cluster.local: i/o timeout`.

* **Hint 1:** Notice the error happens during **lookup** (DNS resolution), before TCP port `5432` is even reached.
* **Hint 2:** Which system namespace and ports handle DNS resolution inside Kubernetes?
* **Question:** What rule is missing, and what are the exact namespace/pod labels and ports needed to fix it?

### E. Practical Challenge
Write a **Gateway API** (`gateway.networking.k8s.io/v1`) pair of manifests:
1. A `Gateway` named `public-gw` in namespace `infra-gw` using `gatewayClassName: cilium`, listening on HTTPS port `443` with TLS `Terminate` using Secret `paloma-tls`, and allowing routes **only** from namespaces labelled `env: prod`.
2. An `HTTPRoute` named `sales-route` in namespace `mart-app` attaching to `public-gw` for host `api.paloma.example`, matching path prefix `/sales`, and forwarding to Service `mart-sales` on port `8080`.

### F. Competency Checklist
Before moving to Lesson 0007, verify you can:
- [ ] Explain `/opt/cni/bin`, `/etc/cni/net.d`, IPAM, and compare Flannel, Calico, and Cilium.
- [ ] Explain why `externalTrafficPolicy: Local` + Cilium L2 requires removing the node L2 label before draining.
- [ ] Explain `Ingress` vs. Ingress Controller, `ApisixRoute`, and Gateway API's 3-role split (`GatewayClass`, `Gateway`, `HTTPRoute`).
- [ ] Write `NetworkPolicy` rules using `podSelector`, `namespaceSelector`, `ipBlock`, AND vs. OR logic, and DNS egress port `53`.
- [ ] Explain Service Mesh data planes (Sidecar / Native Sidecar, Ambient, Sidecarless eBPF), mTLS, SPIFFE identity, and when to skip a mesh.

---

### Answer Key

#### A. Knowledge Check
1. An `Ingress` object is only declarative configuration stored in `etcd`. An external controller Pod (NGINX, Traefik, APISIX) must watch the API server and program a real reverse proxy to make routes work.
2. `iptables` walks long sequential rule chains ($O(n)$) and reloads entire chains on updates; Cilium compiles eBPF hash maps ($O(1)$) in the kernel and groups Pods by security identity rather than rewriting rules for every Pod IP change.
3. Because every sidecar consumes extra RAM/CPU, complicates Pod lifecycle and debugging, and Cilium + APISIX already provide WireGuard/IPsec encryption, L3/L4/L7 policy, and edge auth/routing without per-Pod proxies.

#### B. Command Practice
1. `kubectl apply` **succeeds** (the API server accepts valid `NetworkPolicy` YAML), **but traffic still succeeds** because Flannel has no NetworkPolicy enforcement engine!
2. `POLICY (ingress)` remains **`Disabled`** on `mart-sales` because the typo (`mart-sale`) selects zero Pods.

#### C. YAML / API Reading
1. Because there are **two separate `-` items**, it means **OR**! Any Pod in `mart-app` (even without `role: db-client`) is allowed, AND any Pod in `mart-app` (the policy's own namespace) with `role: db-client` is allowed.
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

#### D. Troubleshooting Scenario
* **Root cause:** The **DNS egress trap**. `policyTypes` includes `Egress`, so all outbound traffic not explicitly listed is dropped—including DNS queries to CoreDNS!
* **Fix:** Add an `egress` rule allowing `UDP` and `TCP` port `53` to `namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: kube-system}}` + `podSelector: {matchLabels: {k8s-app: kube-dns}}` (using a single `-` item so it means AND).

#### E. Practical Challenge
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

#### Multiple-Choice Mastery Check

**Question 1:** APISIX runs with `externalTrafficPolicy: Local` and Cilium L2 announcements. `knode-04` currently holds the `cilium-l2announce-apisix-apisix-gateway` lease, and you must reboot `knode-04`. What is your first step?
* A) Run `kubectl drain knode-04 --ignore-daemonsets` immediately; Cilium detects the Pod leaving and moves the VIP.
* B) Run `kubectl label node knode-04 apisix.paloma.example/l2-`, wait for the lease `HOLDER` to move to another worker, and then drain `knode-04`.
* C) Scale APISIX to 5 replicas so `knode-04` keeps a spare Pod during drain.
* D) Delete the Lease object manually and reboot `knode-04` right away.

**Correct Answer: B**
* **Why B is right:** Cilium L2 announcements ignore Pod health. Removing the L2 label makes `knode-04` stop matching `CiliumL2AnnouncementPolicy.spec.nodeSelector`, cleanly handing the VIP to another healthy worker before its APISIX Pod terminates.
* **Why A is wrong:** Draining deletes the APISIX Pod while `knode-04` still holds the VIP lease, causing total packet drops until the node shuts down.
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

**Question 3:** In `Gateway API`, a developer in `mart-app` creates an `HTTPRoute` pointing `parentRefs` to `Gateway/edge` in namespace `apisix`, but `describe httproute` shows `Accepted: False` (`NotAllowedByListeners`). Why?
* A) `GatewayClass` does not support HTTPS.
* B) `Gateway/edge` kept the default `allowedRoutes.namespaces.from: Same`, rejecting routes from `mart-app`.
* C) The `HTTPRoute` forgot to specify a `ClusterIP`.
* D) `HTTPRoute` requires a sidecar Service Mesh proxy.

**Correct Answer: B**
* **Why B is right:** By default, a Gateway listener only accepts routes from its **own** namespace (`Same`). Cross-namespace attachment requires `allowedRoutes.namespaces.from: Selector` (matching `mart-app`) or `All`.
* **Why A is wrong:** `NotAllowedByListeners` specifically indicates namespace/kind route-attachment rules, not TLS capability.
* **Why C is wrong:** `HTTPRoute` references Service names in `backendRefs`, never a `ClusterIP` field.
* **Why D is wrong:** Gateway API works directly with Gateway controllers (Cilium, Envoy, APISIX) without requiring a Service Mesh.
