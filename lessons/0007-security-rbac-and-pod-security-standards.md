# Lesson 0007: Configuration, Secrets, RBAC & Workload Security

> **Kubernetes Version Scope**: Covers upstream Kubernetes **v1.24–v1.32** (including v1.24 bound ServiceAccount tokens, v1.25 removal of PodSecurityPolicy, v1.29 kubeadm `admin.conf` split, and v1.30 GA for `ValidatingAdmissionPolicy` and `AppArmor`). Clearly separates **upstream Kubernetes** features from **third-party tools** (External Secrets Operator, Sealed Secrets, Secrets Store CSI Driver, Kyverno, OPA Gatekeeper, Cosign, Falco).

---

## 1. What Is It?

Kubernetes security and configuration answer four simple questions: **how apps receive their settings and passwords**, **who is calling the API server**, **what that caller is allowed to do**, and **what a running container is allowed to touch on a node**. Together, ConfigMaps, Secrets, Authentication, RBAC (Role-Based Access Control), and Pod Security Standards (PSS) protect both your application data and the cluster itself.

* **Category**: Configuration Management, Identity, Authorization, Admission Control & Workload Hardening.
* **Problem It Solves**: Without these controls, passwords get baked into container images or stored in plain text, any user or Pod can read every Secret or delete any namespace, and a hacked container running as `root` can take over the host server.
* **Where It Is Used**: Every `kubectl` command, every application Pod (`mart-sales`, `mart-auth`, `mart-banking`), every operator (`ArgoCD`, `CNPG` for `store-pg`), and every Secret saved inside `etcd` (the cluster database). (Lesson 0001 introduced the API pipeline; this lesson goes deep inside every security gate.)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      THE OFFICE BUILDING ANALOGY                        │
│                                                                         │
│ • ConfigMap            = The office notice board (public settings like  │
│                          working hours or database hostnames).          │
│ • Secret               = A sealed envelope with a door PIN or DB key.   │
│ • Encryption at rest   = Locking those envelopes inside a steel safe    │
│                          (etcd) instead of leaving them on a desk.      │
│ • X.509 certificate    = A printed photo ID card. Hard to cancel early. │
│ • ServiceAccount token = A temporary visitor badge for one desk (Pod).  │
│ • Role / ClusterRole   = A list of rooms and actions you may perform.   │
│ • RoleBinding          = The rule: "Sara gets this list in mart-app."  │
│ • Pod Security (PSS)   = Airport security at the door: no crowbars,     │
│                          no master keys, no walking into the boiler room│
└─────────────────────────────────────────────────────────────────────────┘
```

**What this analogy shows**: You need more than one lock. A locked front door (authentication) does not help if a visitor can walk into the server room (missing authorization) or carry dangerous tools inside (missing Pod Security).

```mermaid
flowchart LR
    U["Human or Pod Caller"] -->|"1. Who are you? (AuthN)"| API["API Server (kube-apiserver)"]
    API -->|"2. Allowed? (AuthZ / RBAC)"| RBAC["Role / ClusterRole Check"]
    RBAC -->|"3. Safe Spec? (Admission)"| ADM["PSA / Webhooks / CEL Policy"]
    ADM -->|"4. Save State"| ETCD["etcd (Encrypted Secrets at Rest)"]
    ETCD -->|"5. Deliver Configs"| POD["Hardened Pod (securityContext + tmpfs)"]
```

**How to read this diagram**: Every request hits the **API Server** first. Gate 1 (**AuthN**) checks who you are. Gate 2 (**AuthZ / RBAC**) checks if you have permission. Gate 3 (**Admission**) checks if the Pod or object follows safety rules. Only after passing all three gates is data written to **etcd** or delivered to a **Pod**.

---

## 2. Why Do We Use It?

### Before vs. After

```
BEFORE (Hardcoded config, shared super-admin cert, root containers, plain etcd):
• App passwords baked into Dockerfiles or printed in startup logs.
• Developer copies super-admin.conf (group system:masters) to a laptop.
  Laptop lost ──> finder owns all of prod; no RBAC rule can revoke it.
• Pods run as root (UID 0) with full host access. One app bug = node hacked.
• etcd backups hold Secrets in plain Base64 (readable by anyone with the file).

AFTER (Separated config, least-privilege RBAC, restricted PSA, encrypted etcd):
• Settings live in ConfigMaps; passwords live in Secrets (or Vault + ESO).
• Developer "sara" gets read-only access inside mart-app only.
  Laptop lost ──> admin deletes one RoleBinding ──> access stops in seconds.
• Pods run as non-root with dropped capabilities and read-only root filesystems.
• etcd encrypts Secrets on disk with EncryptionConfiguration (secretbox / KMS).
```

### Key Benefits
1. **Build one image, run everywhere**: By following the **12-Factor App** rule of separating code from configuration, the same container image moves from `mart-lab` to production (`mart-app`) simply by swapping ConfigMaps and Secrets.
2. **Small blast radius**: When a token or laptop is lost, least-privilege RBAC limits what the attacker can touch, and API audit logs show exactly who did what.
3. **Defense in depth**: Even if an attacker breaks into an application container, Pod Security rules stop them from escaping to the host kernel (`knode-01`..`knode-06`).

### When Should You Avoid Over-Restricting?
* **Never turn off RBAC**: Keep `--authorization-mode=Node,RBAC` enabled on every cluster.
* **Do not enforce `restricted` Pod Security on `kube-system`**: Infrastructure Pods like `Cilium` (CNI — Container Network Interface), `kube-proxy`, and storage CSI (Container Storage Interface) drivers need host network or node access by design. Keep `kube-system` at `privileged`.
* **Do not jump straight to `enforce=restricted` on busy app namespaces**: Start with `warn=restricted` and `audit=restricted` first so you see which Deployments need fixing before blocking rollouts.

---

## 3. How Does It Work?

### 3.1 Configuration & Secrets Delivery

#### ConfigMaps vs. Secrets
* **ConfigMap**: Holds non-sensitive text settings as `key: value` pairs or whole config files (like `nginx.conf`, feature flags, database hostnames, or ports).
* **Secret**: Holds sensitive values (database passwords, API tokens, TLS certificates `tls.crt`/`tls.key`, or private registry logins `.dockerconfigjson`).

> [!WARNING]
> **Base64 is NOT encryption.** Kubernetes shows Secret data in Base64 (`U3VwZXJTZWNyZXQ=`), which is just a text encoding format. Anyone who can read a Secret can decode it in one second with `base64 -d`. Real security requires **RBAC limits**, **Encryption at Rest**, and **safe handling**.

#### How Pods Receive Configs: `env` vs. `envFrom` vs. `volumeMounts`

There are three ways to pass a ConfigMap or Secret into a container:
1. **`env` (single key)** or **`envFrom` (all keys)**: Injects keys as Linux environment variables inside the container. Easy for simple values like `PORT=8080` or `LOG_LEVEL=info`.
2. **Command-line arguments**: Passes environment variables into `command` or `args` when the app starts.
3. **`volumeMounts` (mounted files)**: Mounts the ConfigMap or Secret as a folder of files inside the container (each key becomes one file). **For Secrets, the kubelet mounts them on `tmpfs` (a RAM-only filesystem)** so passwords are never written to the worker node's physical disk.

#### Reload Behavior: Which Changes Auto-Update?

This is one of the most common surprises in Kubernetes operations:

| Delivery Method | Updates in Running Pod? | Why? |
| :--- | :--- | :--- |
| **`env` / `envFrom`** | **No** | Linux processes read environment variables only once when they start. You **must restart the Pod** to see new values. |
| **Normal `volumeMounts`** (entire folder) | **Yes** (after delay) | The `kubelet` periodically syncs the folder (default ~1 minute) and swaps an atomic symlink (`..data`). If the app watches files or reloads on `SIGHUP`, it picks up changes with zero downtime. |
| **`volumeMounts` with `subPath`** | **No** | `subPath` mounts a single file directly instead of the symlinked directory. Because the symlink cannot be swapped, the kubelet **never updates** `subPath` files. You must restart the Pod. |

#### `immutable: true` and `imagePullSecrets`
* **`immutable: true`**: Setting `immutable: true` on a ConfigMap or Secret locks its data permanently. To change it, you create a new object (like `app-config-v2`). **Why do this?** It prevents accidental edits in production and stops the `kubelet` from watching thousands of unchanging objects, reducing API server load.
* **`imagePullSecrets`**: A Secret of type `kubernetes.io/dockerconfigjson` (for example, `gitlab-regcred` in `mart-app`) holds registry credentials so the `kubelet` can pull private container images from `git.paloma.example:5050`.

#### Encryption at Rest (`EncryptionConfiguration`)
By default, `etcd` stores Secrets in plain text (protobuf + Base64). Anyone with an `etcd` backup file or root access to the disk can read every Secret.

To fix this, configure the API server flag `--encryption-provider-config=/etc/kubernetes/enc/encryption-config.yaml` on **every control-plane node**:
1. The API server reads the `providers` list from top to bottom.
2. The **first provider** in the list encrypts all **new writes** before saving to `etcd` (for example, `k8s:enc:secretbox:v1:key1:<ciphertext>`).
3. **All providers** in the list are tried when **reading** old Secrets. That is why `identity: {}` (plaintext) must always be placed **last** during migration—never first!
4. In Kubernetes **v1.29+**, **`KMS v2`** (Key Management Service v2) is **GA (Generally Available)** and is the strongest option because the master encryption key stays in an external vault (HashiCorp Vault, AWS KMS) instead of sitting in a file on the control-plane disk.

#### Upstream Secrets vs. Third-Party Secret Managers
Upstream Kubernetes Secrets are basic building blocks. In production GitOps repos (`ArgoCD` + Git), you must never commit plain Base64 Secrets to Git! Teams use one of these **third-party** tools:

| Tool | Upstream or Third-Party? | How It Works | Best For |
| :--- | :--- | :--- | :--- |
| **Kubernetes `Secret`** | **Upstream K8s** | Stored in `etcd`; delivered via `env` or `tmpfs` volume. | Core runtime mechanism used by all tools below. |
| **External Secrets Operator (ESO)** | **Third-Party (CNCF)** | An operator reads secrets from Vault / AWS / Consul and creates normal K8s `Secret` objects automatically. | Centralized secret vaults, rotation, and Paloma GitOps workflows. |
| **Sealed Secrets (Bitnami)** | **Third-Party** | Encrypts a Secret on your laptop with the cluster's public key (`SealedSecret` YAML). Safe to commit to Git; controller inside cluster decrypts it. | Small clusters without an external Vault server. |
| **Secrets Store CSI Driver** | **Third-Party (SIG Auth)** | Mounts secrets straight from Vault/KMS into the Pod as a CSI volume without storing a K8s `Secret` in `etcd`. | High-security environments avoiding `etcd` Secret copies. |

#### Safe Credential Hygiene (Real Paloma Rules)
* **Never log config dumps**: In `mart-lab`, services once printed `initial config: {...}` at boot, leaking the DB password and MinIO secret into `kubectl logs`. Anyone with read-only `view` access can read `pods/log`!
* **Never share one password across tools**: Avoid reusing the same credential for both `ArgoCD` Git access and `gitlab-regcred`. Separate credentials mean rotating one does not break the other.
* **Never paste tokens into shell history or chat**: Use placeholders like `<password>` or `<consul-token>` in documentation.

---

### 3.2 The 3-Stage API Security Pipeline (AuthN → AuthZ → Admission)

The **API Server (`kube-apiserver`)** is the single front door to the cluster. Every `kubectl` command, controller reconciliation, and node heartbeat goes through this 3-stage funnel:

```
┌─────────────────────────────────────────────────────────────────────────┐
│             THE 3-STAGE API SECURITY PIPELINE                           │
│                                                                         │
│  HTTPS Request                                                          │
│       │                                                                 │
│       ▼                                                                 │
│ ┌───────────────────────────────────┐   Fail ──> HTTP 401 Unauthorized  │
│ │ 1. Authentication (AuthN)         │   ("Who are you?")                │
│ │    • X.509 Client Cert (CN / O)   │                                   │
│ │    • ServiceAccount JWT Token     │                                   │
│ │    • OIDC (SSO / Keycloak)        │                                   │
│ └─────────────────┬─────────────────┘                                   │
│                   │ Pass                                                │
│                   ▼                                                     │
│ ┌───────────────────────────────────┐   Fail ──> HTTP 403 Forbidden     │
│ │ 2. Authorization (AuthZ)          │   ("May you do this action?")     │
│ │    • Node authorizer (kubelets)   │                                   │
│ │    • RBAC (Role / ClusterRole)    │                                   │
│ └─────────────────┬─────────────────┘                                   │
│                   │ Pass                                                │
│                   ▼                                                     │
│ ┌───────────────────────────────────┐   Fail ──> HTTP 403 Forbidden     │
│ │ 3. Admission Control              │   ("Does the object follow rules?")│
│ │    Phase A: Mutating (edit spec)  │                                   │
│ │    Phase B: OpenAPI Schema Check  │                                   │
│ │    Phase C: Validating (PSA, CEL, │                                   │
│ │             Webhooks)             │                                   │
│ └─────────────────┬─────────────────┘                                   │
│                   │ Pass                                                │
│                   ▼                                                     │
│              Saved to etcd                                              │
└─────────────────────────────────────────────────────────────────────────┘
```

```mermaid
sequenceDiagram
    participant Caller as "User or Pod"
    participant API as "API Server"
    participant AuthN as "AuthN Plugin"
    participant AuthZ as "RBAC Authorizer"
    participant Adm as "Admission (Mutate then Validate)"
    participant Etcd as "etcd Database"

    Caller->>API: HTTPS Request (Cert or Bearer JWT)
    API->>AuthN: Verify signature and expiry
    alt Invalid Identity
        AuthN-->>Caller: 401 Unauthorized
    else Valid Identity
        API->>AuthZ: Can subject perform verb on resource?
        alt No Matching Allow Rule
            AuthZ-->>Caller: 403 Forbidden
        else Allowed
            API->>Adm: Run Mutating then Validating plugins (PSA, CEL, Webhooks)
            alt Violates Policy
                Adm-->>Caller: 403 Forbidden (Admission rejected)
            else Compliant
                API->>Etcd: Persist object
                Etcd-->>Caller: 201 Created / 200 OK
            end
        end
    end
```

**How to read both diagrams**: If Stage 1 fails, you get **`401 Unauthorized`** (bad cert or expired token). If Stage 2 fails, you get **`403 Forbidden`** from RBAC (we know who you are, but you lack permission). If Stage 3 fails, you also get **`403 Forbidden`** (you have RBAC permission to create Pods, but Pod Security or a policy webhook blocked the unsafe Pod spec).

#### Stage 1: Authentication (AuthN) — Humans vs. ServiceAccounts

Kubernetes deliberately has **no `User` object** in `etcd`. Human identity comes from outside:
1. **X.509 Client Certificates (`kubeadm` PKI)**:
   `kubeadm init` builds a private **PKI (Public Key Infrastructure)** in `/etc/kubernetes/pki/`:
   * `ca.crt` / `ca.key`: Cluster **CA (Certificate Authority)** (10-year life). Signs API server TLS certs and client certs in `admin.conf`, `super-admin.conf`, `controller-manager.conf`, `scheduler.conf`. Leaf certs expire every **1 year**.
   * `front-proxy-ca.crt`: Aggregation CA for extension APIs like `metrics-server`.
   * `etcd/ca.crt`: Dedicated CA for `etcd` cluster traffic.
   * `sa.key` / `sa.pub`: RSA key pair (not a cert) used to sign and verify ServiceAccount tokens.
   * **How cert fields map to identity**: Certificate Subject **`CN`** (Common Name) becomes the **username** (e.g., `CN=sara` → user `sara`). Subject **`O`** (Organization) becomes the **group(s)** (e.g., `O=kubeadm:cluster-admins`).
   * **Important v1.29 Change & Revocation Risk**: Kubernetes has **no certificate revocation list**. A leaked cert works until it expires! Before v1.29, `admin.conf` had `O=system:masters`, which bypasses RBAC completely and **cannot be blocked** by deleting any ClusterRoleBinding. Since **Kubernetes v1.29**, `kubeadm` puts `admin.conf` into group `kubeadm:cluster-admins` (which *can* be cut off by deleting its ClusterRoleBinding) and keeps `system:masters` only in `super-admin.conf`.
2. **External OIDC (OpenID Connect)**: Connects Kubernetes to SSO providers (Keycloak, Okta, Entra ID) with MFA (Multi-Factor Authentication) and instant offboarding. Best for teams with many engineers.
3. **ServiceAccounts (Identities for Pods & Automation)**:
   Unlike humans, a **ServiceAccount** *is* a real namespaced Kubernetes object. Its full RBAC username is `system:serviceaccount:<namespace>:<name>`.
   * **Important v1.24 Change**: Before Kubernetes v1.24, creating a ServiceAccount automatically generated a permanent, never-expiring Secret token. **Since v1.24, Kubernetes stopped auto-creating Secret tokens.** Instead, the `kubelet` calls the **`TokenRequest` API** to mount a short-lived, **projected bound JWT (JSON Web Token)** at `/var/run/secrets/kubernetes.io/serviceaccount/token`.
   * The token is bound to a specific Pod name and UID. When the Pod is deleted, the token dies immediately. The `kubelet` refreshes it roughly every hour (with `--service-account-extend-token-expiration=true` default keeping legacy apps working up to 1 year).

> [!IMPORTANT]
> **Shared Signing Key Trap**: Default `kubeadm` clusters share the same `iss` (issuer) and `aud` (audience) string (`https://kubernetes.default.svc.cluster.local`). The only reason a `mart-lab` token fails on `prod` is because each cluster has its own `sa.key`. Never share signing keys between dev and prod in your own apps (a real Paloma `auth` service incident allowed dev user JWTs on prod!).

#### Stage 2: Authorization (AuthZ) & RBAC

Kubernetes supports multiple authorizers; production clusters use `--authorization-mode=Node,RBAC`:
* **`Node` authorizer**: Limits each `kubelet` so it can only read Secrets/ConfigMaps used by Pods actually scheduled onto that node. Paired with the **`NodeRestriction`** admission controller so a compromised node cannot relabel itself as a control-plane node.
* **`RBAC` (Role-Based Access Control)**: **Deny-by-default** and **additive only**. There is no "deny" rule in RBAC—if no rule explicitly grants permission, the action is denied.

RBAC uses **4 objects** built from **3 rule ingredients**:

| Object | Scope | Purpose |
| :--- | :--- | :--- |
| **`Role`** | One Namespace | Lists allowed actions inside one namespace (e.g., `mart-app`). |
| **`ClusterRole`** | Cluster-wide | Lists allowed actions for cluster-scoped objects (`nodes`, `pv`, `namespaces`), non-resource URLs (`/healthz`), OR reusable rules for any namespace. |
| **`RoleBinding`** | One Namespace | Connects a `Role` (or a `ClusterRole`!) to subjects inside **one** namespace. |
| **`ClusterRoleBinding`** | Cluster-wide | Connects a `ClusterRole` to subjects across **every** namespace + cluster-scoped resources. |

* **The 3 Rule Ingredients**:
  1. `apiGroups`: `""` for core resources (`pods`, `services`, `secrets`, `configmaps`, `nodes`), `"apps"` for `deployments`, `"postgresql.cnpg.io"` for CNPG (CloudNativePG) CRDs (Custom Resource Definitions).
  2. `resources`: Plural lowercase names (`pods`, `secrets`), plus **subresources** like `pods/log`, `pods/exec`, `pods/portforward` (granting `pods` does **NOT** grant `pods/exec` or `pods/log`!). You can also restrict to specific objects with `resourceNames: ["my-secret"]`.
  3. `verbs`: `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`, `deletecollection`.
* **Dangerous Privilege-Escalation Verbs**: Never grant `escalate` (lets a user modify Roles to add permissions they do not own), `bind` (lets a user bind a Role they do not own, like `cluster-admin`), or `impersonate` (lets a user act as `system:masters` or another admin).
* **`roleRef` is immutable**: Once you create a RoleBinding or ClusterRoleBinding, you cannot edit which role it points to—you must delete and recreate the binding.

#### Stage 3: Admission Control & Policy Enforcement

After RBAC approves the caller, Admission Control inspects and optionally changes the object before saving to `etcd`:
1. **Mutating Admission** runs first (e.g., injects default `StorageClass`, `ServiceAccount`, or sidecar proxies).
2. **Object Schema Validation** checks valid YAML fields against the OpenAPI schema.
3. **Validating Admission** runs last (all validating checks can run in parallel; if *any* rejects, the whole request fails):
   * **Built-in PSA (Pod Security Admission)** — checks Pods against Pod Security Standards.
   * **`ValidatingAdmissionPolicy` (Upstream K8s, GA in v1.30)** — uses fast, built-in **CEL (Common Expression Language)** expressions directly inside `kube-apiserver` without running external webhook servers!
   * **Dynamic Webhooks — Third-Party Engines**: **Kyverno** (YAML-based policies, great for verifying Cosign image signatures and mutating defaults) and **OPA Gatekeeper** (Rego-based policies using `ConstraintTemplate` and `Constraint`).

---

### 3.3 Workload Security, Supply Chain, Audit & STRIDE

#### Pod Security Standards (PSS) & Pod Security Admission (PSA)
In **Kubernetes v1.25**, the old, complex **PodSecurityPolicy (PSP)** was completely removed and replaced by **Pod Security Admission (PSA)** enforcing three standard **Pod Security Standards (PSS)** profiles via namespace labels:

| Level | What It Allows / Blocks | Typical Use |
| :--- | :--- | :--- |
| **`privileged`** | Allows everything. No restrictions. | `kube-system` (Cilium, kube-proxy, CSI drivers). |
| **`baseline`** | Blocks known container escapes: `privileged: true`, `hostNetwork`, `hostPID`, `hostIPC`, `hostPath` volumes, `hostPort`, dangerous Linux capabilities, unsafe sysctls. | First safety step for normal app namespaces. |
| **`restricted`** | Everything in `baseline` **PLUS**: `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]` (only `NET_BIND_SERVICE` may be added back), `seccompProfile.type: RuntimeDefault` (or `Localhost`), and only safe volume types (`configMap`, `secret`, `emptyDir`, `pvc`, `projected`, `downwardAPI`). | Production hardened namespaces (`mart-app` target). |

Each namespace uses three independent modes:
* **`enforce`**: Blocks non-compliant Pods with `403 Forbidden`. (Note: `enforce` checks **Pods only**—a Deployment is accepted, then its ReplicaSet fails to create Pods!)
* **`warn`**: Allows creation, but prints a clear warning to the `kubectl` user (checks Pod templates on Deployments too!).
* **`audit`**: Allows creation, and records the violation in the API audit log.

#### Linux Kernel Hardening Inside `securityContext`
* **`runAsNonRoot: true` / `runAsUser: 10001`**: Stops processes running as UID `0` (`root`). Even if an attacker escapes the app, they are an unprivileged user.
* **`allowPrivilegeEscalation: false`**: Blocks Linux `setuid`/`setgid` binaries (like `sudo` or `su`) from gaining higher privileges inside the container.
* **`capabilities.drop: ["ALL"]`**: Linux splits root power into ~40 capabilities (`CAP_NET_ADMIN`, `CAP_SYS_ADMIN`, `CAP_CHOWN`). Dropping `ALL` removes every extra kernel power.
* **`readOnlyRootFilesystem: true`**: Makes the container's root image read-only so attackers cannot write malware scripts or modify app binaries (mount an `emptyDir` at `/tmp` if the app needs scratch space).
* **`seccompProfile.type: RuntimeDefault`**: **Seccomp (Secure Computing Mode)** blocks dangerous Linux system calls (~40 out of 400+ syscalls, like `kexec_load` or `reboot`) at the kernel boundary.
* **`appArmorProfile` (GA in Kubernetes v1.30)** & **`seLinuxOptions`**: **LSMs (Linux Security Modules)** like **AppArmor** (Ubuntu/Debian nodes) and **SELinux (Security-Enhanced Linux)** (RHEL/Rocky nodes) restrict exactly which host file paths and sockets a process may access, even if it has root.
* **Host Escape Dangers**: Never allow `privileged: true` (gives full host device and kernel access), `hostNetwork: true` (sniffs all node traffic), `hostPID: true` (sees and kills host processes), `hostIPC: true`, or `hostPath` mounts (especially `/var/run/docker.sock` or `/etc/kubernetes/pki`).

#### Software Supply Chain, Audit Logs & Runtime Detection
* **Minimal Base Images**: Over 80% of container vulnerabilities come from bloated OS packages (`curl`, `apt`, `bash` inside Ubuntu base images). Use **Distroless**, **Chainguard**, or **`scratch`** images for compiled binaries.
* **Scanning & Cryptographic Signing (Third-Party)**: Scan images in CI with **Trivy** or **Grype**. Sign approved images with **Cosign (Sigstore)** in CI, then use a **Kyverno** `ClusterPolicy` (`verifyImages`) in the cluster so unsigned or tampered images are rejected at admission.
* **Kubernetes Audit Logging**: Turn on `--audit-policy-file` and `--audit-log-path` on `kube-apiserver`, and stream logs off-cluster to a **SIEM (Security Information and Event Management)** or write-once object storage so attackers cannot erase their tracks.
* **Runtime Detection (Third-Party — Falco)** & **Compliance (CIS / `kube-bench`)**: Even hardened Pods can have zero-day bugs. **Falco** (CNCF project) attaches **eBPF (Extended Berkeley Packet Filter)** probes to the Linux kernel and alerts immediately if a container spawns `bash`/`sh`, reads `/etc/shadow`, or opens an unexpected outbound connection. **`kube-bench`** checks nodes and control plane settings against the **CIS (Center for Internet Security) Kubernetes Benchmark**.

#### STRIDE Threat Modeling for Kubernetes
**STRIDE** is a structured way to spot security gaps before an attacker does:

| Letter | Threat | What Could Go Wrong in K8s? | Key Kubernetes Defenses |
| :---: | :--- | :--- | :--- |
| **S** | **Spoofing** (Fake Identity) | Attacker pretends to be a valid user, Pod, or worker node. | mTLS (`kubeadm` PKI), `Node` authorizer + `NodeRestriction`, OIDC with MFA, bound ServiceAccount tokens. |
| **T** | **Tampering** (Malicious Edits) | Altered container image, edited `etcd` records, or changed Pod files. | Image signing (**Cosign** + **Kyverno**), isolate `etcd` port `2379`, `readOnlyRootFilesystem: true`. |
| **R** | **Repudiation** ("Wasn't Me!") | Someone deletes a PVC or edits RBAC and denies doing it. | Individual user identities (no shared `admin.conf`), API **Audit Logging** shipped to SIEM. |
| **I** | **Information Disclosure** | Stolen Secrets from `etcd` or logs; Pod calling cloud metadata `169.254.169.254`. | `EncryptionConfiguration` (secretbox / KMS v2), strict RBAC on `secrets` and `pods/log`, `NetworkPolicy` egress rules, Cilium WireGuard/IPsec. |
| **D** | **Denial of Service (DoS)** | Noisy Pod triggers OOMKill on neighbours; request flood crashes API server. | Container `resources.requests`/`limits`, `LimitRange`, `ResourceQuota`, **APF** (API Priority and Fairness). |
| **E** | **Elevation of Privilege** | Container breakout via `privileged: true` or `hostPath: /var/run/docker.sock`. | `PSS restricted` (`runAsNonRoot`, `drop: ["ALL"]`, `allowPrivilegeEscalation: false`), `seccompProfile`, no `escalate`/`bind`/`impersonate` RBAC verbs. |

---

## 4. Decision Tree

```
Need to store and inject app configuration?
├── Non-sensitive settings (ports, URLs, nginx.conf)? ──> ConfigMap
│   ├── Needs live updates without Pod restart? ──> Normal volumeMount (NO subPath)
│   └── Only read at startup? ──> env / envFrom (or immutable: true)
└── Sensitive data (passwords, keys, tokens)? ──> Secret (+ Encryption at Rest in etcd)
    ├── GitOps repo (ArgoCD) needs encrypted manifests? ──> Sealed Secrets or External Secrets Operator
    └── Central Vault already exists? ──> External Secrets Operator (ESO) or CSI Secrets Store

Who needs API access?
├── A program inside a Pod? ──> Dedicated ServiceAccount (never "default")
│   ├── Never calls Kubernetes API? ──> automountServiceAccountToken: false
│   └── Calls Kubernetes API? ──> Role + RoleBinding with exact verbs/resources
└── A human engineer?
    ├── Objects in ONE namespace? ──> RoleBinding (to Role or ClusterRole like "view")
    ├── Cluster-scoped objects (nodes, PVs)? ──> ClusterRole + ClusterRoleBinding
    └── Emergency break-glass only? ──> admin.conf / super-admin.conf on control plane

Which Pod Security & Policy tool?
├── Standard root/host/capability checks? ──> Built-in PSA/PSS labels (enforce=baseline -> restricted)
├── Simple custom checks (e.g. required labels, registry prefix) on K8s 1.30+? ──> ValidatingAdmissionPolicy (CEL)
└── Image signature verification (Cosign) or automatic mutation? ──> Kyverno / OPA Gatekeeper
```

```mermaid
flowchart TD
    Q1{"What are you protecting?"}
    Q1 -->|"App Config / Passwords"| C1{"Sensitive?"}
    C1 -->|"No"| CM["Use ConfigMap"]
    C1 -->|"Yes"| SEC["Use Secret + Encryption at Rest + ESO or SealedSecrets"]
    Q1 -->|"API Access (Who)"| I1{"Human or Pod?"}
    I1 -->|"Pod"| SA["Dedicated ServiceAccount + RoleBinding"]
    I1 -->|"Human"| SCOPE{"One Namespace or Cluster-Wide?"}
    SCOPE -->|"One Namespace"| RB["RoleBinding (to Role or view/edit ClusterRole)"]
    SCOPE -->|"Cluster-Wide"| CRB["ClusterRole + ClusterRoleBinding"]
    Q1 -->|"Container Runtime Safety"| P1{"Need Custom Rules or Signing?"}
    P1 -->|"Standard Hardening"| PSA["Built-in PSA (baseline then restricted)"]
    P1 -->|"Custom Validation (v1.30+)"| CEL["ValidatingAdmissionPolicy (CEL)"]
    P1 -->|"Cosign / Mutation"| KYV["Kyverno or OPA Gatekeeper"]
```

**How to read these trees**: Follow the three branches based on what you are solving—data delivery, API permissions, or container hardening. Always pick the simplest upstream Kubernetes feature first (`ConfigMap`, `RoleBinding`, `PSA`, `ValidatingAdmissionPolicy`) before adding third-party webhooks.

---

## 5. Tradeoff Analysis

### ConfigMap / Secret Delivery Methods

| Method | Auto-Reloads in Pod? | Disk Exposure on Node | Best For |
| :--- | :--- | :--- | :--- |
| **`env` / `envFrom`** | **No** (restart required) | Visible in Pod spec / process env | Simple scalars (`PORT`, `DB_HOST`) |
| **Normal `volumeMounts`** | **Yes** (~60s kubelet sync) | `tmpfs` RAM-only (for Secrets) | Config files, TLS certs, hot-reload apps |
| **`volumeMounts` + `subPath`** | **No** (symlink skipped) | `tmpfs` RAM-only (for Secrets) | Mounting 1 file into an existing directory (only if restart on change is OK) |

### Identity & Secret Encryption Options

| Identity Method | Revocable? | Setup Effort | Best For |
| :--- | :--- | :--- | :--- |
| **X.509 Client Cert (`kubeadm`)** | **No** (valid until 1y expiry; `system:masters` unkillable) | Low | Break-glass admin only |
| **ServiceAccount Bound Token** | **Yes** (delete Pod or SA) | Low | Pods, CI/CD pipelines |
| **External OIDC (Keycloak/SSO)** | **Yes** (disable user in IdP) | High | Every human engineer |

| Encryption Provider | Where Key Lives | Notes |
| :--- | :--- | :--- |
| **`identity`** | None | Plaintext. Default. Put **last** during migration. |
| **`aescbc`** | Control-plane file | Not recommended (padding-oracle weakness). |
| **`aesgcm`** | Control-plane file | Fast, but must rotate key every 200k writes. |
| **`secretbox`** | Control-plane file | Best local-key default for self-hosted `kubeadm` clusters. |
| **`kms` (v2, GA v1.29)** | External KMS / HSM / Vault | Strongest: key never sits next to `etcd`. |

### Policy Enforcement Engines

| Option | Upstream K8s? | Mutates Objects? | Verify Image Signatures? | Operational Cost |
| :--- | :--- | :--- | :--- | :--- |
| **Pod Security Admission (PSA)** | **Yes** (built-in GA v1.25) | No | No | Zero (just namespace labels) |
| **ValidatingAdmissionPolicy (CEL)** | **Yes** (GA v1.30) | No | No | Zero extra Pods (runs inside API server) |
| **Kyverno** | Third-Party | **Yes** | **Yes** (Cosign) | Extra webhook Pods to monitor |
| **OPA Gatekeeper** | Third-Party | Limited | Via Ratify | Extra webhook Pods + Rego language |

---

## 6. Command Deep Dive (Human-Way CLI)

> **Human-Way Rules**: Every command below uses at most **one pipe** (`| grep`, `| head`, or `| tail`), **no `&&` chains**, **no loops**, **no `awk`/`sed`/`eval`**, and **no `$(...)` subshells**. Always pass `KUBECONFIG=` explicitly (`~/.kube/config2` = prod, `~/.kube/config3` = `mart-lab`). Run read-only checks first.

### 6.1 Stage 1 — Inspection & Discovery (Read-Only)

#### 1. Check who the API server thinks you are
```bash
KUBECONFIG=~/.kube/config2 kubectl auth whoami
```
* **What it does**: Sends a `SelfSubjectReview` to the API server and prints your authenticated username and groups.
* **What you should see**:
  ```
  ATTRIBUTE   VALUE
  Username    kubernetes-admin
  Groups      [kubeadm:cluster-admins system:authenticated]
  ```
  If `Groups` contains `system:masters`, this file is an unrevocable superuser key—treat it like root.

#### 2. Audit who holds cluster-wide and namespace permissions
```bash
KUBECONFIG=~/.kube/config2 kubectl get clusterrolebindings -o wide
KUBECONFIG=~/.kube/config2 kubectl get rolebindings -n mart-app -o wide
KUBECONFIG=~/.kube/config2 kubectl describe clusterrole view
```
* **What it does**: `-o wide` adds the `USERS`, `GROUPS`, and `SERVICEACCOUNTS` columns so you can immediately see who holds `cluster-admin` or namespace roles.
* **What you should see**: A table listing each binding, its `ROLE`, and every human user, group, or ServiceAccount attached to it.

#### 3. Check Pod Security Admission labels on all namespaces
```bash
KUBECONFIG=~/.kube/config2 kubectl get ns -L pod-security.kubernetes.io/enforce,pod-security.kubernetes.io/warn
```
* **What it does**: `-L` adds columns showing the PSA `enforce` and `warn` labels on every namespace.
* **What you should see**: Namespaces with blank columns use the cluster default (`privileged` unless configured otherwise).

#### 4. Inspect ConfigMaps and Secrets safely (without leaking values into terminal history)
```bash
KUBECONFIG=~/.kube/config2 kubectl get configmaps -n mart-app
KUBECONFIG=~/.kube/config2 kubectl get secrets -n mart-app
KUBECONFIG=~/.kube/config2 kubectl describe secret gitlab-regcred -n mart-app
```
* **What it does**: `describe secret` shows the Secret's `Type`, key names, and byte sizes **without printing the secret values**.
* **What you should see**: `Type: kubernetes.io/dockerconfigjson` and `Data: .dockerconfigjson: 184 bytes`.

### 6.2 Stage 2 — Probing Permissions & Certificates

#### 1. Test what a user or ServiceAccount can do (`kubectl auth can-i`)
```bash
KUBECONFIG=~/.kube/config2 kubectl auth can-i list nodes --as=sara
KUBECONFIG=~/.kube/config2 kubectl auth can-i get secrets -n mart-app --as=system:serviceaccount:mart-app:default
KUBECONFIG=~/.kube/config2 kubectl auth can-i get pods --subresource=log -n mart-app --as=sara
KUBECONFIG=~/.kube/config2 kubectl auth can-i --list -n mart-app --as=sara
```
* **What it does**: Sends a `SubjectAccessReview` using `--as` (impersonation) without executing the action. Safe to run on production.
* **What you should see**: `yes` (exit code 0) or `no` (exit code 1). `--list` prints a table of allowed `Resources`, `Resource Names`, and `Verbs`. Notice `--subresource=log` tests `pods/log` specifically!

#### 2. Check the API server TLS certificate and its SANs (Subject Alternative Names)
Step 1: Grab the server certificate and save it to `/tmp/apiserver-full.txt`:
```bash
openssl s_client -connect 192.0.2.215:6443 </dev/null > /tmp/apiserver-full.txt
```
Step 2: Read the subject, expiry date, and allowed IP/DNS names:
```bash
openssl x509 -in /tmp/apiserver-full.txt -noout -subject -dates -ext subjectAltName
```
* **What you should see**:
  ```
  subject=CN = kube-apiserver
  notBefore=Mar  2 09:14:00 2026 GMT
  notAfter=Mar  2 09:14:00 2027 GMT
  X509v3 Subject Alternative Name:
      DNS:kubernetes, DNS:kubernetes.default, IP Address:10.96.0.1, IP Address:192.0.2.215
  ```
  If you connect using an IP or hostname not listed under `Subject Alternative Name`, `kubectl` fails with `x509: certificate is valid for ..., not ...`.

### 6.3 Stage 3 — Mutation (Generate YAML, Test Safely, Then Apply)

Always generate YAML with `--dry-run=client -o yaml`, inspect it, commit to Git (`manifests` repo), and let `ArgoCD` apply it in production.

#### 1. Generate Role, RoleBinding, ClusterRole, and ClusterRoleBinding YAML
```bash
kubectl create role cnpg-reader -n mart-app --verb=get,list,watch --resource=clusters.postgresql.cnpg.io --dry-run=client -o yaml
kubectl create rolebinding sara-view -n mart-app --clusterrole=view --user=sara --dry-run=client -o yaml
kubectl create clusterrole node-reader --verb=get,list,watch --resource=nodes --dry-run=client -o yaml
kubectl create clusterrolebinding sara-node-reader --clusterrole=node-reader --user=sara --dry-run=client -o yaml
```
* **What you should see**: Clean, valid YAML printed to the screen without touching the cluster.

#### 2. Test a Pod Security level safely with `--dry-run=server`
```bash
KUBECONFIG=~/.kube/config3 kubectl label --dry-run=server --overwrite ns mart-app pod-security.kubernetes.io/enforce=restricted
```
* **What it does**: Sends the label change to the API server, which evaluates **all existing Pods** in `mart-app` against `restricted` and prints warnings without saving anything.
* **What you should see**:
  ```
  Warning: existing pods in namespace "mart-app" violate the new PodSecurity enforce level "restricted:latest"
  Warning: mart-sales-7f8b4c9d6-x2kf: allowPrivilegeEscalation != false, unrestricted capabilities, runAsNonRoot != true, seccompProfile
  namespace/mart-app labeled (server dry run)
  ```

#### 3. Create a short-lived ServiceAccount token on `mart-lab`
Step 1: Create a temporary ServiceAccount on lab:
```bash
KUBECONFIG=~/.kube/config3 kubectl create serviceaccount ci-deployer -n mart-app
```
Step 2: Request a 10-minute JWT token:
```bash
KUBECONFIG=~/.kube/config3 kubectl create token ci-deployer -n mart-app --duration=10m
```
Step 3: Check its permissions with `can-i`:
```bash
KUBECONFIG=~/.kube/config3 kubectl auth can-i --list -n mart-app --as=system:serviceaccount:mart-app:ci-deployer
```
Step 4: Clean up when finished:
```bash
KUBECONFIG=~/.kube/config3 kubectl delete sa ci-deployer -n mart-app
```
* **What you should see**: A JWT string printed to stdout (never stored in `etcd`; expires automatically in 10 minutes).

### 6.4 Stage 4 — Verification & Audit

#### 1. Check kubeadm certificate expiration (run on a control-plane node)
```bash
sudo kubeadm certs check-expiration
```
* **What you should see**:
  ```
  CERTIFICATE   EXPIRES                  RESIDUAL TIME   CERTIFICATE AUTHORITY   EXTERNALLY MANAGED
  admin.conf    Mar 02, 2027 09:14 UTC   160d            ca                      no
  apiserver     Mar 02, 2027 09:14 UTC   160d            ca                      no
  ```
  Any `RESIDUAL TIME` under 30 days should be renewed with `sudo kubeadm certs renew all` followed by restarting control-plane static Pods.

#### 2. Find Pods rejected by Pod Security Admission
```bash
KUBECONFIG=~/.kube/config2 kubectl get events -n mart-app --field-selector reason=FailedCreate
```
* **What you should see**: Events on the **ReplicaSet** showing `Error creating: pods "..." is forbidden: violates PodSecurity "restricted:latest": ...`.

### 6.5 Stage 5 — Low-Level OS & `etcd` Inspection

#### 1. Check if `apiserver.crt` expires within 30 days (2,592,000 seconds) and check encryption flag
```bash
sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -checkend 2592000
sudo grep -- --encryption-provider-config /etc/kubernetes/manifests/kube-apiserver.yaml
```
* **What you should see**: `Certificate will not expire` (exit code 0) for `checkend`. If `grep` returns nothing, Secrets in `etcd` are **not encrypted at rest**.

#### 2. Verify Secret encryption directly inside `etcd` (read-only check)
```bash
kubectl -n kube-system exec etcd-knode-01 -- etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt --key=/etc/kubernetes/pki/etcd/healthcheck-client.key get /registry/secrets/mart-app/gitlab-regcred | head -c 120
```
* **What you should see**:
  * **Encrypted**: Starts with `k8s:enc:secretbox:v1:key1:` followed by unreadable binary bytes.
  * **Unencrypted**: Readable key names and JSON strings. Stop immediately if you see plaintext—do not dump Secrets to your terminal!

#### 3. Check UID and mounted token inside a running Pod
```bash
KUBECONFIG=~/.kube/config2 kubectl exec -n mart-app deploy/mart-sales -- id
KUBECONFIG=~/.kube/config2 kubectl exec -n mart-app deploy/mart-sales -- ls /var/run/secrets/kubernetes.io/serviceaccount/
```
* **What you should see**: `uid=10001 gid=10001` (safe non-root). If `ls` shows `ca.crt namespace token` on a Pod that never calls the Kubernetes API, set `automountServiceAccountToken: false`.

> ### Advanced (optional)
> **Why the simple human command is normally enough**: Running `kubectl get pods -n mart-app -o yaml | grep serviceAccountName` or `kubectl describe pod <name>` shows you ServiceAccounts and `kubeconfig` details without memorizing complex JSONPath syntax.
>
> However, if you want a compact table of every Pod's ServiceAccount or want to decode the embedded client certificate inside `~/.kube/config2`, here are the advanced forms:
> ```bash
> # Table of Pod names and ServiceAccounts
> KUBECONFIG=~/.kube/config2 kubectl get pods -n mart-app -o custom-columns=POD:.metadata.name,SA:.spec.serviceAccountName
>
> # Extract and inspect your local kubeconfig's embedded client certificate
> kubectl config view --raw --minify --kubeconfig ~/.kube/config2 -o jsonpath='{.users[0].user.client-certificate-data}' | base64 -d | openssl x509 -noout -subject -issuer -enddate
> ```

---

## 7. Configuration Breakdown: Line by Line & Field-Level Reference

### 7.1 ConfigMap & Secret Consumed by a Pod (`app-config-pod.yaml`)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: sales-config-v1
  namespace: mart-app
immutable: true
data:
  LOG_LEVEL: "info"
  app.yaml: |
    port: 8080
    timeoutSeconds: 10
---
apiVersion: v1
kind: Secret
metadata:
  name: sales-db-secret
  namespace: mart-app
type: Opaque
stringData:
  DB_PASSWORD: "<db-password>"
---
apiVersion: v1
kind: Pod
metadata:
  name: mart-sales-demo
  namespace: mart-app
spec:
  imagePullSecrets:
  - name: gitlab-regcred
  containers:
  - name: sales
    image: git.paloma.example:5050/mart/sales:v1.2.0
    envFrom:
    - configMapRef:
        name: sales-config-v1
    env:
    - name: DB_PASS
      valueFrom:
        secretKeyRef:
          name: sales-db-secret
          key: DB_PASSWORD
    volumeMounts:
    - name: cfg-vol
      mountPath: /etc/sales/config
      readOnly: true
  volumes:
  - name: cfg-vol
    configMap:
      name: sales-config-v1
```

* **`immutable: true`**: Locks `sales-config-v1` so nobody can edit it in place; reduces API watch traffic.
* **`stringData`**: Lets you write plain text in YAML before applying; the API server converts it to Base64 under `data` upon storage (never commit real passwords in `stringData` to Git!).
* **`imagePullSecrets`**: Tells the `kubelet` to use `gitlab-regcred` when pulling from the private registry.
* **`envFrom` vs `env` vs `volumeMounts`**: `envFrom` loads all keys from `sales-config-v1` as env vars (does not auto-reload). `cfg-vol` mounts the keys as files under `/etc/sales/config/` without `subPath` (does auto-reload after kubelet sync).

#### Field-Level Reference: `ConfigMap` & `Secret`

```yaml
FIELD: .immutable (ConfigMap and Secret)
TYPE: Boolean
MEANING: Prevents any future updates to the data or binaryData/stringData fields of the ConfigMap or Secret.
EXPECTED VALUES: true or false. Optional; defaults to false.
EXAMPLE: immutable: true
WHY IT EXISTS: Protects production apps from accidental live edits and lowers kube-apiserver memory/watch load because kubelets stop polling immutable objects.
OPERATIONAL USE: Enable on versioned configs (e.g., sales-config-v1); create a v2 object when values change.
OUTPUT INTERPRETATION: kubectl describe shows "Immutable: true". Attempting kubectl patch returns "field is immutable".
TROUBLESHOOTING: If a rollout fails because you tried to edit an immutable ConfigMap, create a new named ConfigMap and update the Pod reference.
RELATED FIELDS: .data, .binaryData, .stringData
```

```yaml
FIELD: .type (Secret)
TYPE: String
MEANING: Declares the structure and purpose of the Secret so Kubernetes and tools know how to validate and use it.
EXPECTED VALUES: Opaque (default), kubernetes.io/tls, kubernetes.io/dockerconfigjson, kubernetes.io/basic-auth, kubernetes.io/ssh-auth.
EXAMPLE: type: kubernetes.io/tls
WHY IT EXISTS: Enforces required keys (for example, tls.crt and tls.key for TLS Secrets) and allows kubelet to recognize registry credentials.
OPERATIONAL USE: Set kubernetes.io/dockerconfigjson for imagePullSecrets and kubernetes.io/tls for Ingress/Gateway certificates.
OUTPUT INTERPRETATION: Shown in the TYPE column of "kubectl get secrets".
TROUBLESHOOTING: ImagePullBackOff with "unauthorized" often happens when an imagePullSecret was mistakenly created as Opaque instead of kubernetes.io/dockerconfigjson.
RELATED FIELDS: .data, .spec.imagePullSecrets
```

```yaml
FIELD: .spec.containers[*].envFrom and .spec.containers[*].volumeMounts[*].subPath
TYPE: Array of EnvFromSource / String
MEANING: envFrom imports every key from a ConfigMap or Secret as environment variables; subPath mounts a single key as a file instead of a directory.
EXPECTED VALUES: envFrom uses configMapRef or secretRef; subPath is a relative filename string (e.g., "app.yaml").
EXAMPLE: subPath: app.yaml
WHY IT EXISTS: envFrom avoids repeating 20 env entries; subPath lets you place one config file inside an existing folder (like /etc/nginx) without hiding other files in that folder.
OPERATIONAL USE: Use normal volumeMounts (no subPath) whenever an app supports live config reloading; use envFrom or subPath when a restart on change is acceptable.
OUTPUT INTERPRETATION: Inspecting a running Pod with "kubectl exec ... -- ls -la /etc/sales/config" shows "..data" symlinks for normal mounts, and a plain file (never updated) when subPath is used.
TROUBLESHOOTING: "I updated the ConfigMap 10 minutes ago, why does the container still have the old file?" -> Check if subPath or envFrom is used; restart the Pod (or remove subPath).
RELATED FIELDS: .spec.volumes[*].configMap, .spec.volumes[*].secret, .spec.containers[*].env
```

---

### 7.2 RBAC: Role, RoleBinding, ClusterRole & ServiceAccount

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ci-deployer
  namespace: mart-app
automountServiceAccountToken: false
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: cnpg-reader
  namespace: mart-app
rules:
- apiGroups: ["postgresql.cnpg.io"]
  resources: ["clusters", "backups", "scheduledbackups"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["secrets"]
  resourceNames: ["store-pg-app"]
  verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: sara-cnpg-reader
  namespace: mart-app
subjects:
- kind: User
  name: sara
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: cnpg-reader
  apiGroup: rbac.authorization.k8s.io
```

* **`automountServiceAccountToken: false`**: Stops Kubernetes from mounting an API token into Pods using `ci-deployer` unless explicitly overridden on the Pod.
* **`apiGroups: ["postgresql.cnpg.io"]`**: Targets CloudNativePG custom resources. Core Kubernetes resources use `""`.
* **`resourceNames: ["store-pg-app"]`**: Allows `get` **only** on that single Secret, not on all Secrets in `mart-app`. (Note: `list` and `watch` cannot be restricted by `resourceNames` reliably.)
* **`subjects` + `roleRef`**: Grants `cnpg-reader` to user `sara` inside `mart-app` only.

#### Field-Level Reference: `Role`, `RoleBinding` & `ServiceAccount`

```yaml
FIELD: .rules[*].apiGroups (Role / ClusterRole)
TYPE: Array of strings
MEANING: Lists the Kubernetes API groups that contain the target resources.
EXPECTED VALUES: "" for the core group (pods, secrets, services, nodes), "apps" (deployments), "networking.k8s.io" (ingresses), or CRD group names like "postgresql.cnpg.io". "*" matches all groups (avoid in prod).
EXAMPLE: apiGroups: ["", "apps"]
WHY IT EXISTS: Multiple API groups can have resources with similar names; specifying the group prevents ambiguity and restricts scope.
OPERATIONAL USE: Run "kubectl api-resources" to check the exact APIGROUP column before writing a Role.
OUTPUT INTERPRETATION: An empty string "" in YAML means the core v1 API group.
TROUBLESHOOTING: "User cannot list deployments in API group apps" means "apps" is missing from apiGroups (putting "" only does not cover Deployments).
RELATED FIELDS: .rules[*].resources, .rules[*].verbs
```

```yaml
FIELD: .rules[*].resources and .rules[*].resourceNames (Role / ClusterRole)
TYPE: Array of strings
MEANING: resources names the plural API objects (or subresources like pods/log); resourceNames narrows the rule to specific named objects.
EXPECTED VALUES: Lowercase plural names from "kubectl api-resources" (e.g., "pods", "pods/log", "secrets"). resourceNames is optional; empty means all objects of that type.
EXAMPLE: resources: ["secrets"], resourceNames: ["store-pg-app"]
WHY IT EXISTS: Enables least privilege down to subresources (read logs without exec) and single objects (read one Secret without reading all Secrets).
OPERATIONAL USE: Use pods/log instead of pods/*; use resourceNames with "get" or "update" for single Secrets or ConfigMaps.
OUTPUT INTERPRETATION: In "kubectl auth can-i --list", resourceNames appears in the "Resource Names" column.
TROUBLESHOOTING: Granting "pods" does NOT allow "kubectl logs" or "kubectl exec"—you must add "pods/log" or "pods/exec" explicitly. Also note: "list" and "create" ignore resourceNames checks in most cases.
RELATED FIELDS: .rules[*].apiGroups, .rules[*].verbs
```

```yaml
FIELD: .rules[*].verbs (Role / ClusterRole)
TYPE: Array of strings
MEANING: The exact HTTP/API actions permitted on the matching resources.
EXPECTED VALUES: "get", "list", "watch", "create", "update", "patch", "delete", "deletecollection". Special escalation verbs: "bind", "escalate", "impersonate".
EXAMPLE: verbs: ["get", "list", "watch"]
WHY IT EXISTS: Separates read-only viewers from writers and deleters.
OPERATIONAL USE: Use ["get", "list", "watch"] for read-only roles; avoid "*" and never grant "bind", "escalate", or "impersonate" to normal users.
OUTPUT INTERPRETATION: Shown under the Verbs column in "kubectl describe role <name>".
TROUBLESHOOTING: "cannot watch resource" in an operator log means "watch" was left out even though "get" and "list" are present.
RELATED FIELDS: .rules[*].resources, .rules[*].apiGroups
```

```yaml
FIELD: .subjects[*] and .roleRef (RoleBinding / ClusterRoleBinding)
TYPE: Array of Subject objects / RoleRef object
MEANING: subjects lists who receives permissions (User, Group, or ServiceAccount); roleRef points to the single Role or ClusterRole being granted.
EXPECTED VALUES: Subject kinds: User, Group (require apiGroup: rbac.authorization.k8s.io), ServiceAccount (requires namespace, no apiGroup). roleRef.kind is Role or ClusterRole; roleRef is immutable.
EXAMPLE: roleRef: { kind: ClusterRole, name: view, apiGroup: rbac.authorization.k8s.io }
WHY IT EXISTS: Separates permission definitions (Role) from who holds them (Binding) so one ClusterRole like "view" can be reused safely per namespace.
OPERATIONAL USE: Use RoleBinding -> ClusterRole "view" to give an engineer read-only access inside one namespace without giving cluster-wide access.
OUTPUT INTERPRETATION: "kubectl get rolebindings -o wide" prints subjects under USERS, GROUPS, SERVICEACCOUNTS.
TROUBLESHOOTING: Trying to change roleRef.name with "kubectl apply" fails with "cannot change roleRef"—delete and recreate the binding instead. A typo in User name fails silently with 403 Forbidden.
RELATED FIELDS: metadata.namespace, ServiceAccount
```

```yaml
FIELD: .automountServiceAccountToken (ServiceAccount and Pod.spec)
TYPE: Boolean
MEANING: Controls whether the kubelet automatically mounts a projected API bearer token at /var/run/secrets/kubernetes.io/serviceaccount/token.
EXPECTED VALUES: true (default) or false. If set on both ServiceAccount and Pod, the Pod's setting wins.
EXAMPLE: automountServiceAccountToken: false
WHY IT EXISTS: Most application Pods (web APIs, workers) never talk to the Kubernetes API. Not mounting a token removes a prime target if the container is compromised.
OPERATIONAL USE: Set false on every application ServiceAccount and Pod by default; enable only for controllers or deployers that need API calls.
OUTPUT INTERPRETATION: Inside the Pod, "ls /var/run/secrets/kubernetes.io/serviceaccount/" returns "No such file or directory" when disabled.
TROUBLESHOOTING: If an app crashes with "open /var/run/secrets/kubernetes.io/serviceaccount/token: no such file", that Pod actually calls the K8s API—re-enable token mounting and bind a minimal Role.
RELATED FIELDS: .spec.serviceAccountName
```

---

### 7.3 Hardened Restricted Pod & Namespace PSA Labels

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: mart-app
  labels:
    pod-security.kubernetes.io/enforce: baseline
    pod-security.kubernetes.io/enforce-version: v1.30
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/warn-version: v1.30
    pod-security.kubernetes.io/audit: restricted
---
apiVersion: v1
kind: Pod
metadata:
  name: hardened-demo
  namespace: mart-app
spec:
  serviceAccountName: ci-deployer
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
    appArmorProfile:
      type: RuntimeDefault
  containers:
  - name: app
    image: git.paloma.example:5050/mart/sales:v1.2.0
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
    volumeMounts:
    - name: tmp
      mountPath: /tmp
  volumes:
  - name: tmp
    emptyDir: {}
```

* **`pod-security.kubernetes.io/enforce: baseline` + `warn: restricted`**: Blocks dangerous host escapes right away while warning developers about anything still missing for `restricted`. Pinning `v1.30` prevents surprise breakages during cluster upgrades.
* **`appArmorProfile.type: RuntimeDefault`**: **GA in Kubernetes v1.30** (previously configured via annotations). Applies containerd's default AppArmor profile on supported Linux nodes.
* **`emptyDir` at `/tmp`**: Gives the app a writable temp folder while keeping the main container filesystem read-only (`readOnlyRootFilesystem: true`).

#### Field-Level Reference: `securityContext` & PSA Labels

```yaml
FIELD: .spec.securityContext.runAsNonRoot, .runAsUser, .runAsGroup, .fsGroup
TYPE: Boolean / Integer (UID/GID)
MEANING: Forces containers to run as a non-zero Linux user ID and sets group ownership on mounted volumes.
EXPECTED VALUES: runAsNonRoot: true (required by PSS restricted); UIDs/GIDs typically 1000–65534 (e.g., 10001).
EXAMPLE: runAsNonRoot: true, runAsUser: 10001, fsGroup: 10001
WHY IT EXISTS: Stops processes running as UID 0 (root). Even if an attacker exploits the app, they cannot write root-owned system files.
OPERATIONAL USE: Set at Pod level so it applies to all containers (including initContainers), unless a specific container overrides it.
OUTPUT INTERPRETATION: "kubectl exec ... -- id" prints uid=10001 gid=10001 groups=10001.
TROUBLESHOOTING: "CreateContainerConfigError: container has runAsNonRoot and image will run as root" -> The container image lacks a non-root USER instruction; set runAsUser: 10001 explicitly.
RELATED FIELDS: .spec.containers[*].securityContext.allowPrivilegeEscalation
```

```yaml
FIELD: .spec.containers[*].securityContext.allowPrivilegeEscalation and .capabilities.drop
TYPE: Boolean / Array of capability strings
MEANING: allowPrivilegeEscalation: false sets Linux no_new_privs so setuid binaries cannot gain privileges; capabilities.drop removes Linux kernel root capabilities.
EXPECTED VALUES: allowPrivilegeEscalation: false (required by PSS restricted); capabilities.drop: ["ALL"] (required by PSS restricted; only NET_BIND_SERVICE may be added back).
EXAMPLE: allowPrivilegeEscalation: false, capabilities: { drop: ["ALL"] }
WHY IT EXISTS: Prevents privilege escalation tricks inside the container and strips powerful kernel rights (like CAP_NET_RAW or CAP_SYS_ADMIN).
OPERATIONAL USE: Standard baseline/restricted hardening on every application container.
OUTPUT INTERPRETATION: PSA restricted check passes; inside the container, "cat /proc/1/status | grep CapEff" shows 0000000000000000.
TROUBLESHOOTING: If a container fails to bind port 80 as non-root, either listen on port 8080 (preferred) or add capabilities.add: ["NET_BIND_SERVICE"] after dropping ALL.
RELATED FIELDS: .spec.containers[*].securityContext.privileged, .spec.securityContext.seccompProfile
```

```yaml
FIELD: .spec.containers[*].securityContext.readOnlyRootFilesystem
TYPE: Boolean
MEANING: Mounts the container's root image layer as read-only so no process inside can modify binaries or drop scripts there.
EXPECTED VALUES: true or false (defaults to false). Not mandatory in PSS restricted, but strongly recommended.
EXAMPLE: readOnlyRootFilesystem: true
WHY IT EXISTS: Blocks attackers from downloading tools or tampering with application code on disk during runtime (STRIDE: Tampering).
OPERATIONAL USE: Pair with emptyDir volumes for /tmp, /var/cache, or log sockets that legitimately need writes.
OUTPUT INTERPRETATION: "touch /test" inside the container fails with "Read-only file system".
TROUBLESHOOTING: App crashes on boot with "Permission denied" or "Read-only file system" writing to /tmp or /app/cache -> Add an emptyDir volumeMount for that specific path.
RELATED FIELDS: .spec.volumes[*].emptyDir
```

```yaml
FIELD: .spec.securityContext.seccompProfile and .appArmorProfile (GA v1.30)
TYPE: Object { type: String, localhostProfile?: String }
MEANING: Enables Linux kernel syscall filtering (seccomp) and mandatory file/network path confinement (AppArmor).
EXPECTED VALUES: type: RuntimeDefault (recommended and required for seccomp under PSS restricted), Localhost, or Unconfined.
EXAMPLE: seccompProfile: { type: RuntimeDefault }
WHY IT EXISTS: Cuts the Linux kernel attack surface by blocking ~40+ dangerous system calls that normal apps never need.
OPERATIONAL USE: Set RuntimeDefault at the Pod level on every workload. Use AppArmor RuntimeDefault on Ubuntu worker nodes (v1.30+ GA).
OUTPUT INTERPRETATION: "kubectl get pod <p> -o yaml | grep -A2 seccompProfile" shows RuntimeDefault.
TROUBLESHOOTING: Older clusters (< v1.25) or custom kernels without AppArmor support ignore or reject appArmorProfile if the node runtime lacks it—verify node OS support first.
RELATED FIELDS: .spec.containers[*].securityContext.privileged
```

```yaml
FIELD: .spec.hostNetwork, .spec.hostPID, .spec.hostIPC, .spec.containers[*].securityContext.privileged
TYPE: Boolean
MEANING: Shares the worker node's network stack, process tree, or shared memory with the Pod, or gives full root hardware/kernel access (privileged).
EXPECTED VALUES: false (default). Forbidden by both PSS baseline and PSS restricted.
EXAMPLE: hostNetwork: false
WHY IT EXISTS: Needed only by low-level node agents (Cilium CNI, kube-proxy, node-exporter).
OPERATIONAL USE: Audit cluster-wide to ensure zero normal application Pods set any of these to true.
OUTPUT INTERPRETATION: A Pod with hostPID: true sees all host processes when running "ps aux".
TROUBLESHOOTING: Any Pod setting any of these to true is immediately rejected in namespaces with enforce: baseline or enforce: restricted.
RELATED FIELDS: Namespace PSA labels, .spec.volumes[*].hostPath
```

```yaml
FIELD: metadata.labels["pod-security.kubernetes.io/<mode>"] (Namespace)
TYPE: String (Label on Namespace)
MEANING: Configures the built-in Pod Security Admission controller for that namespace.
EXPECTED VALUES: <mode> is enforce, warn, or audit. Value is privileged, baseline, or restricted. Optional <mode>-version label pins K8s version (e.g., "v1.30" or "latest").
EXAMPLE: pod-security.kubernetes.io/enforce: restricted
WHY IT EXISTS: Replaces the deprecated PodSecurityPolicy (removed in v1.25) with simple, built-in namespace-level Pod security checks.
OPERATIONAL USE: Roll out safely by setting enforce=baseline alongside warn=restricted and audit=restricted first.
OUTPUT INTERPRETATION: Missing labels default to privileged (unless changed in AdmissionConfiguration on the API server).
TROUBLESHOOTING: Deployment shows 0/3 ready with zero Pods -> Run "kubectl describe rs <rs-name>" to see the FailedCreate PodSecurity error.
RELATED FIELDS: Pod .spec.securityContext
```

---

### 7.4 `EncryptionConfiguration` & `ValidatingAdmissionPolicy` (v1.30 GA)

#### `EncryptionConfiguration` (`/etc/kubernetes/enc/encryption-config.yaml`)
```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
- resources:
  - secrets
  providers:
  - secretbox:
      keys:
      - name: key1
        secret: <base64-32-byte-key>
  - identity: {}
```

* **Not a `kubectl apply` resource**: This file lives on control-plane disk (`chmod 600`, `root:root`) and is passed to `kube-apiserver` via `--encryption-provider-config`. Never commit it to Git!
* **Order matters**: `secretbox` is first (encrypts all new Secret writes). `identity: {}` is last (allows reading old unencrypted Secrets until you rewrite them).

```yaml
FIELD: .resources[*].providers (EncryptionConfiguration)
TYPE: Array of provider objects
MEANING: Ordered list of encryption providers used by kube-apiserver before storing resources in etcd.
EXPECTED VALUES: secretbox, kms (v2 GA in v1.29), aesgcm, aescbc, identity.
EXAMPLE: - secretbox: { keys: [...] } followed by - identity: {}
WHY IT EXISTS: Protects Secrets at rest in etcd backups and stolen control-plane disks.
OPERATIONAL USE: Put the active encryption provider FIRST and identity: {} LAST; after enabling, rewrite existing Secrets so they become encrypted on disk.
OUTPUT INTERPRETATION: In etcdctl get, encrypted Secrets begin with "k8s:enc:secretbox:v1:key1:".
TROUBLESHOOTING: Putting identity: {} first silently disables encryption for all new writes! Losing the key makes all encrypted Secrets permanently unreadable.
RELATED FIELDS: kube-apiserver flag --encryption-provider-config
```

#### `ValidatingAdmissionPolicy` (Upstream K8s, GA in v1.30)
```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: require-paloma-registry
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
    - apiGroups: [""]
      apiVersions: ["v1"]
      operations: ["CREATE", "UPDATE"]
      resources: ["pods"]
  validations:
  - expression: "object.spec.containers.all(c, c.image.startsWith('git.paloma.example:5050/'))"
    message: "All container images must come from Paloma private registry git.paloma.example:5050."
```

* **`admissionregistration.k8s.io/v1`**: GA in **v1.30**. Runs CEL rules directly inside `kube-apiserver` with no external webhook server needed.
* **`validations[*].expression`**: Checks every container in the Pod and rejects any image outside `git.paloma.example:5050/`. Pair with a `ValidatingAdmissionPolicyBinding` to target specific namespaces (like `mart-app`).

---

## 8. What Can You Change? (Customization)

| Setting | Where to Change | Default | Blast Radius |
| :--- | :--- | :--- | :--- |
| **User / SA RBAC permissions** | `Role` / `RoleBinding` in `manifests` Git repo | None (deny-by-default) | **Low**: Instant and reversible by editing or deleting the binding. |
| **`cluster-admin` bindings** | `ClusterRoleBinding` | `kubeadm:cluster-admins`, `system:masters` | **Critical**: Anyone added gains full control of every cluster resource and Secret. |
| **Token auto-mount** | `automountServiceAccountToken` on SA or Pod | `true` | **Low**: Only breaks Pods that actually talk to the Kubernetes API. |
| **SA token lifetime** | `kubectl create token --duration` / projected volume | Refreshed ~1h; valid up to 1y | **Low**: Too short breaks long-running batch jobs that fail to re-read the token file. |
| **PSA namespace level** | `pod-security.kubernetes.io/enforce` label | `privileged` | **High**: `enforce` immediately blocks new non-compliant Pods (running Pods stay). |
| **PSA version pin** | `enforce-version` label | `latest` | **Medium**: Cluster upgrades can tighten `latest` rules unexpectedly unless pinned. |
| **Encryption at rest** | `EncryptionConfiguration` + API server flag | `identity` (plaintext) | **Critical**: Losing the encryption key makes every Secret in `etcd` unrecoverable. |
| **Certificate renewal** | `sudo kubeadm certs renew all` | 1-year leaf certs | **High**: Must restart control-plane static Pods after renewing. |

---

## 9. Troubleshooting Common Problems

### Scenario 1: `sara` Cannot List Nodes or CNPG Clusters (Real Incident)
* **Symptom**: With the `store-sara` context, `kubectl get nodes` and `kubectl get clusters.postgresql.cnpg.io -n mart-app` both return `Error from server (Forbidden)`. With `~/.kube/config2`, both succeed.
* **Gather**:
  ```bash
  kubectl --context store-sara auth can-i --list -n mart-app
  KUBECONFIG=~/.kube/config2 kubectl get rolebindings,clusterrolebindings -A -o wide | grep sara
  ```
* **Hypothesis**: `sara` only has a `RoleBinding` in `mart-app` pointing to the built-in `view` ClusterRole. Two separate gaps exist: (1) `nodes` are **cluster-scoped**, so a `RoleBinding` can never grant access to them; (2) the built-in `view` ClusterRole does not automatically cover `postgresql.cnpg.io` CRDs unless CNPG's aggregate rules are present.
* **Test**:
  ```bash
  KUBECONFIG=~/.kube/config2 kubectl auth can-i list nodes --as=sara
  KUBECONFIG=~/.kube/config2 kubectl auth can-i list clusters.postgresql.cnpg.io -n mart-app --as=sara
  ```
  Both print `no`.
* **Fix**: Decide first if `sara` truly needs this access (keeping read-only accounts separated from admin `config2` is a security feature!). If needed, create a `Role` + `RoleBinding` for `clusters.postgresql.cnpg.io` in `mart-app`, and a read-only `ClusterRole` + `ClusterRoleBinding` for `nodes`.

### Scenario 2: Deployment Shows `0/3` Ready and Zero Pods After Labelling Namespace
* **Symptom**: You add `pod-security.kubernetes.io/enforce=restricted` to `mart-app`. ArgoCD syncs `mart-sales`, the Deployment shows `READY 0/3`, and `kubectl get pods -n mart-app` shows **no new Pods at all**—not `Pending`, not `CrashLoopBackOff`.
* **Gather**:
  ```bash
  KUBECONFIG=~/.kube/config2 kubectl get rs -n mart-app
  KUBECONFIG=~/.kube/config2 kubectl describe rs <newest-rs-name> -n mart-app | tail -10
  ```
* **Hypothesis**: PSA `enforce` evaluates **Pods** at admission time, not Deployments. The Deployment was accepted by the API server, so ArgoCD looks synced, while the ReplicaSet fails to create Pods with `FailedCreate ... violates PodSecurity "restricted:latest"`.
* **Test**: Run a server dry-run check to see the exact violations across existing Pods:
  ```bash
  KUBECONFIG=~/.kube/config2 kubectl label --dry-run=server --overwrite ns mart-app pod-security.kubernetes.io/enforce=restricted
  ```
* **Fix**: Temporarily set `enforce=baseline` and `warn=restricted` in Git so the rollout finishes. Fix the missing `securityContext` fields (`runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `seccompProfile: RuntimeDefault`) in `mart-lab` first, then production, and switch `enforce=restricted` last.

### Scenario 3: Passwords Leaked in Pod Logs & ConfigMap Env Var Did Not Update
* **Symptom**: A developer updates a ConfigMap key `LOG_LEVEL=debug` and expects the running `mart-auth` Pod to pick it up. Worse, during investigation, `kubectl logs` shows `initial config: {...}` printing the DB password and MinIO key in clear text.
* **Gather**:
  ```bash
  KUBECONFIG=~/.kube/config3 kubectl logs -n mart-app deploy/mart-auth | grep "initial config"
  KUBECONFIG=~/.kube/config3 kubectl describe deploy mart-auth -n mart-app | grep -A5 "Environment"
  ```
* **Hypothesis**: Two issues: (1) `mart-auth` receives the ConfigMap via `envFrom`, and **environment variables never reload inside a running container**; (2) the app dumps its entire config map at startup, turning `pods/log` (which read-only `view` users can read!) into a Secret leak.
* **Test**: Verify that a `view` user cannot read Secrets directly, yet *can* read logs:
  ```bash
  KUBECONFIG=~/.kube/config3 kubectl auth can-i get secrets -n mart-app --as=sara
  KUBECONFIG=~/.kube/config3 kubectl auth can-i get pods --subresource=log -n mart-app --as=sara
  ```
* **Fix**: (1) Restart the Deployment (`kubectl rollout restart deploy/mart-auth -n mart-app`) or switch to a non-`subPath` `volumeMount` if hot-reload is supported; (2) fix the app code to mask secret fields before logging; (3) rotate every leaked password and remove `pods/log` from non-privileged roles until patched.

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) | Human Command |
| :--- | :--- | :--- |
| `Forbidden: User "x" cannot ...` | Missing Role rule or wrong namespace | `kubectl auth can-i --list --as=x -n <ns>` |
| `... at the cluster scope` | Needs `ClusterRoleBinding`, not `RoleBinding` | `kubectl get clusterrolebindings -o wide` |
| Deployment `0/N`, zero Pods created | PSA `enforce` blocked the ReplicaSet | `kubectl describe rs <rs-name> -n <ns>` |
| ConfigMap updated, app still sees old value | Using `env` / `envFrom` or `subPath` mount | `kubectl describe pod <pod> \| grep -i subpath` |
| `x509: certificate has expired` | Expired cert **or** node clock skew | `sudo kubeadm certs check-expiration` and `chronyc tracking` |
| `x509: certificate is valid for A, not B` | API server cert SANs missing the IP/DNS used | `openssl x509 -in ... -noout -ext subjectAltName` |

> **Example Incident Note**: VM snapshots pushed every `knode` node's clock ~171 seconds forward, causing prod `cert-manager` to hit **51 restarts** because TLS `notBefore`/`exp` checks fail when clocks drift. Accurate NTP (`chrony`) is a security dependency!

---

## 10. Key Callouts & Pedagogical Drills

### ⚠️ Exam Alert (CKA / CKS)
* **A `RoleBinding` CAN reference a `ClusterRole`**, and the permissions stay strictly limited to that `RoleBinding`'s single namespace.
* **Cluster-scoped resources** (`nodes`, `persistentvolumes`, `namespaces`, `storageclasses`) **require** a `ClusterRoleBinding`. A `RoleBinding` cannot grant them.
* **Subresources are separate permissions**: Granting `pods` does **not** grant `pods/log` or `pods/exec`.
* **PodSecurityPolicy (PSP)** was removed in v1.25—use **Pod Security Admission (PSA)** labels on Namespaces.

### 🧠 Retrieval Practice
1. Which two X.509 certificate fields become the Kubernetes username and groups?
2. Why does a ConfigMap mounted with `subPath` fail to auto-update inside a running Pod, while a normal folder `volumeMount` updates automatically?
3. After enabling `secretbox` in `EncryptionConfiguration`, why are older Secrets still stored in plaintext in `etcd`, and how do you force them to be encrypted?

### ⚡ Common Mistake
* Placing `identity: {}` **first** in `EncryptionConfiguration`. Kubernetes uses the first provider for all new writes, so putting `identity` first silently leaves every new Secret unencrypted with **no error message**.

### 📋 Key Concept
* **Least privilege = smallest identity, smallest scope, shortest life.** Give every app its own `ServiceAccount` (disable auto-mount if it does not call the API), prefer `RoleBinding` over `ClusterRoleBinding`, use short-lived projected tokens instead of static certs, and assume one layer will fail (defense in depth).

### 💡 Pro Tip
* Run a fast cluster-wide admin audit regularly:
  ```bash
  KUBECONFIG=~/.kube/config2 kubectl get clusterrolebindings -o wide | grep cluster-admin
  ```
  Every row printed is a full owner of the entire cluster. Run this on `mart-lab` (`~/.kube/config3`) too, because test clusters often hold copies of sensitive data.

### 🔬 Hands-On Exercise (Lab Only — `mart-lab`)
Run on `~/.kube/config3` using a throwaway namespace:
1. Check your current identity:
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl auth whoami
   ```
2. Create a throwaway namespace and ServiceAccount:
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl create ns rbac-lab
   KUBECONFIG=~/.kube/config3 kubectl create serviceaccount lab-sa -n rbac-lab
   ```
3. Verify `lab-sa` cannot list Pods yet (**What you should see**: `no`):
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl auth can-i list pods -n rbac-lab --as=system:serviceaccount:rbac-lab:lab-sa
   ```
4. Create a `Role` and `RoleBinding` granting read-only Pod access:
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl create role pod-reader -n rbac-lab --verb=get,list,watch --resource=pods
   KUBECONFIG=~/.kube/config3 kubectl create rolebinding lab-sa-pod-reader -n rbac-lab --role=pod-reader --serviceaccount=rbac-lab:lab-sa
   ```
5. Re-test (**What you should see**: `yes`):
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl auth can-i list pods -n rbac-lab --as=system:serviceaccount:rbac-lab:lab-sa
   ```
6. Enforce `restricted` PSA on `rbac-lab` and try launching an unhardened Pod (**What you should see**: `Error from server (Forbidden): ... violates PodSecurity "restricted:latest"`):
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl label ns rbac-lab pod-security.kubernetes.io/enforce=restricted
   KUBECONFIG=~/.kube/config3 kubectl run root-test --image=busybox -n rbac-lab
   ```
7. Clean up the lab namespace:
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl delete ns rbac-lab
   ```

---

## 11. Cheat Sheet

| Action | Human-Way Command |
| :--- | :--- |
| Check your authenticated identity | `kubectl auth whoami` |
| Check if you or a user can do X | `kubectl auth can-i <verb> <resource> -n <ns> --as=<user>` |
| Check ServiceAccount permission | `kubectl auth can-i <verb> <resource> -n <ns> --as=system:serviceaccount:<ns>:<sa>` |
| List all allowed permissions | `kubectl auth can-i --list -n <ns> --as=<user>` |
| List all role bindings + subjects | `kubectl get rolebindings,clusterrolebindings -A -o wide` |
| Generate Role YAML safely | `kubectl create role <name> --verb=get,list --resource=pods -n <ns> --dry-run=client -o yaml` |
| Generate RoleBinding YAML safely | `kubectl create rolebinding <name> --clusterrole=view --user=<u> -n <ns> --dry-run=client -o yaml` |
| Mint a short-lived SA token | `kubectl create token <sa> -n <ns> --duration=10m` |
| Dry-run test a PSA level | `kubectl label --dry-run=server --overwrite ns <ns> pod-security.kubernetes.io/enforce=restricted` |
| Check cert expiration (control plane) | `sudo kubeadm certs check-expiration` |
| Inspect a cert's SANs and dates | `openssl x509 -in <file> -noout -subject -issuer -dates -ext subjectAltName` |
| ⚠️ DANGER: Rewrite all Secrets (re-encrypt) | `kubectl get secrets -A -o json \| kubectl replace -f -` |

---

## 12. Assessment, Exercises & Answer Key

### A. Knowledge Check
1. Why is setting `automountServiceAccountToken: false` recommended for web API Pods like `mart-sales`, and why does it not break normal HTTP traffic?
2. Explain the difference between HTTP `401 Unauthorized` and HTTP `403 Forbidden` in the Kubernetes API pipeline, and name the two separate stages that can return `403`.
3. Why does a Kubernetes `ServiceAccount` created in v1.30 no longer automatically create a long-lived `Secret` containing its token, and how does a Pod receive its token instead?

### B. Command Practice (Predict First)
Predict what each command will output **before** checking the Answer Key:
1. `KUBECONFIG=~/.kube/config2 kubectl auth can-i get pods -n mart-app --as=sara` returns `yes`. What will `KUBECONFIG=~/.kube/config2 kubectl auth can-i get pods --subresource=exec -n mart-app --as=sara` print if the Role only lists `resources: ["pods"]`?
2. You run `kubectl label --dry-run=server --overwrite ns mart-app pod-security.kubernetes.io/enforce=restricted` and it prints two `Warning:` lines for existing Pods. Will existing running Pods be killed immediately if you remove `--dry-run=server` and apply the label?

### C. YAML / API Reading
Inspect this RoleBinding manifest and answer the questions below:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: audit-helper
  namespace: mart-banking
subjects:
- kind: ServiceAccount
  name: auditor
  namespace: mart-app
roleRef:
  kind: ClusterRole
  name: view
  apiGroup: rbac.authorization.k8s.io
```
1. Which ServiceAccount receives permissions, and which namespace does that ServiceAccount live in?
2. In which namespace(s) can that ServiceAccount read resources?
3. Can `auditor` read Secrets in `mart-banking`? Why or why not?

### D. Troubleshooting Scenario
**Symptom**: You add an `EncryptionConfiguration` file with `secretbox` to `/etc/kubernetes/manifests/kube-apiserver.yaml` on `knode-01` (only 1 of your 3 control-plane nodes). You create a new Secret `test-sec` in `mart-app`. When you run `kubectl get secret test-sec -n mart-app`, sometimes it works and sometimes it fails with `Internal error occurred: unable to transform key "/registry/secrets/mart-app/test-sec": no matching key was found`. Also, an older Secret `gitlab-regcred` is still plaintext in `etcd`.

* **Hints (read before jumping to the solution!)**:
  1. Look at how many control-plane nodes received the `EncryptionConfiguration` file versus how many API servers handle requests behind the load balancer.
  2. Remember when Kubernetes actually encrypts a Secret (`read` vs `write`).

### E. Practical Challenge
Design (on paper or in `mart-lab`) a complete, hardened setup for a new microservice `mart-notify` in namespace `mart-app`:
1. A dedicated ServiceAccount `mart-notify-sa` that does **not** auto-mount an API token.
2. A `ConfigMap` (`notify-cfg`) mounted as a normal directory (not `subPath`) so config reloads automatically, marked `immutable: false`.
3. A `Pod` spec that passes `PSS restricted` (`runAsNonRoot: true`, `runAsUser: 10001`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `readOnlyRootFilesystem: true` with `/tmp` `emptyDir`, `seccompProfile: RuntimeDefault`).
4. A `Role` + `RoleBinding` allowing an engineer `sara` to read `pods` and `pods/log` in `mart-app`, while explicitly **not** allowing `secrets` or `pods/exec`.

### F. Competency Checklist
Before moving to Lesson 0008, confirm you can do all of the following without looking up syntax:
- [ ] Explain why `env` and `subPath` mounts require a Pod restart to update, whereas normal directory `volumeMounts` auto-sync.
- [ ] Trace an API request through **AuthN → AuthZ (RBAC) → Admission (Mutate → Schema → Validate)** and tell `401` apart from `403`.
- [ ] Explain why `system:masters` certificates cannot be revoked by RBAC and how v1.29 `kubeadm` changed `admin.conf`.
- [ ] Write a `Role` and `RoleBinding` for a CRD (like `postgresql.cnpg.io`) and test it safely with `kubectl auth can-i --as=...`.
- [ ] Harden a Pod spec to satisfy **Pod Security Standards (`restricted`)** and troubleshoot a `0/N` Deployment blocked by PSA.
- [ ] Explain how `EncryptionConfiguration` works in `etcd` and why `identity: {}` must always be last.

---

### Answer Key

#### Section A — Knowledge Check
1. Most web API Pods only serve HTTP/gRPC traffic to clients and never call the Kubernetes API server (`kube-apiserver`). Disabling `automountServiceAccountToken` removes an unnecessary credential from the container filesystem so an attacker who compromises the app cannot steal the token to probe the cluster.
2. `HTTP 401 Unauthorized` happens in **Stage 1 (AuthN)** when your certificate or token is invalid, expired, or unrecognized. `HTTP 403 Forbidden` happens either in **Stage 2 (AuthZ / RBAC)** when you lack permission for that verb/resource, OR in **Stage 3 (Admission Control)** when RBAC allows you to create a Pod, but PSA, `ValidatingAdmissionPolicy`, or a Kyverno/OPA webhook rejects the unsafe specification.
3. Permanent Secret tokens never expired and remained valid even after Pods were deleted, creating a huge credential leak risk. Since **v1.24**, Kubernetes uses the **`TokenRequest` API** to mount short-lived, Pod-bound JWT tokens into `/var/run/secrets/kubernetes.io/serviceaccount/token` via projected volumes. When the Pod dies, the token becomes invalid.

#### Section B — Command Practice
1. It prints **`no`**. In RBAC, subresources like `pods/exec`, `pods/log`, and `pods/portforward` are separate from `pods`. Having `get` on `pods` does not grant `pods/exec`.
2. **No.** Existing running Pods continue running undisturbed. PSA `enforce` only checks **newly created or updated Pods** at admission time. (However, the next rolling update or ReplicaSet replacement Pod *will* be blocked until the Pod spec is fixed.)

#### Section C — YAML / API Reading
1. ServiceAccount `auditor`, which lives in namespace **`mart-app`**. (A RoleBinding in one namespace can legally grant permissions to a ServiceAccount from a different namespace!)
2. **Only inside `mart-banking`**. Even though `roleRef` points to the `ClusterRole` named `view`, using a `RoleBinding` limits the grant strictly to `metadata.namespace` (`mart-banking`).
3. **No.** The built-in `view` ClusterRole deliberately excludes `secrets` (though remember it *does* allow `pods/log`, so apps must never log secrets!).

#### Section D — Troubleshooting Scenario
* **Root Cause 1**: In an HA control plane, `EncryptionConfiguration` must be identical on **all** control-plane nodes (`knode-01` and its peers). Because only `knode-01` had the key, `test-sec` was encrypted by `knode-01`, and subsequent `kubectl get` calls routed to the other control-plane nodes failed to decrypt it because they lacked `key1`.
* **Root Cause 2**: Encryption at rest applies only on **write**. Existing Secrets (`gitlab-regcred`) stay plaintext in `etcd` until rewritten.
* **Solution**: Copy the exact same `encryption-config.yaml` and `--encryption-provider-config` flag to **every** control-plane node, verify all API servers restart cleanly, and then rewrite all existing Secrets with `kubectl get secrets -A -o json | kubectl replace -f -`. (Remember to test/backup `etcd` before mass-rewriting!)

#### Section E — Practical Challenge (Sample Solution)
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: mart-notify-sa
  namespace: mart-app
automountServiceAccountToken: false
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: notify-cfg
  namespace: mart-app
immutable: false
data:
  settings.yaml: |
    retries: 3
---
apiVersion: v1
kind: Pod
metadata:
  name: mart-notify
  namespace: mart-app
spec:
  serviceAccountName: mart-notify-sa
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: notify
    image: git.paloma.example:5050/mart/notify:v1.0.0
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
    volumeMounts:
    - name: cfg
      mountPath: /etc/notify
      readOnly: true
    - name: tmp
      mountPath: /tmp
  volumes:
  - name: cfg
    configMap:
      name: notify-cfg
  - name: tmp
    emptyDir: {}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: sara-pod-log-reader
  namespace: mart-app
rules:
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: sara-pod-log-binding
  namespace: mart-app
subjects:
- kind: User
  name: sara
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: sara-pod-log-reader
  apiGroup: rbac.authorization.k8s.io
```

#### Additional Multiple-Choice Review (With Wrong-Option Rationales)
1. **User `sara` needs to list nodes `knode-01`..`knode-05` and nothing else. What is the least-privilege fix?**
   * A) Create a `RoleBinding` in `mart-app` to a `ClusterRole` allowing `get,list` on `nodes`.
   * **B) Create a `ClusterRole` allowing `get,list,watch` on `nodes`, and a `ClusterRoleBinding` from `sara` to it.**
   * C) Issue `sara` a new certificate with `O=system:masters`.
   * D) Create a `Role` in `kube-system` allowing `list` on `nodes`, and bind it there.
   * **Why B is right**: `nodes` are cluster-scoped, so only a `ClusterRoleBinding` can grant access to them; keeping the `ClusterRole` limited to read verbs on `nodes` follows least privilege.
   * **Why A, C, D are wrong**: **A** fails because a `RoleBinding` only grants inside one namespace and cannot reach cluster-scoped `nodes`. **C** gives permanent, unrevocable superuser access (`system:masters`). **D** fails because `nodes` do not live in `kube-system` and cannot be granted via a namespaced `Role`.
