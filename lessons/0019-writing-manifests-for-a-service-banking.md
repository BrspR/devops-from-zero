# Lesson 0019: Writing Manifests for a Service — Kustomize, Banking & GitOps

> Part of the **human-way command series** (0011–0019). This capstone ties Lessons 0003–0018 together: how one microservice (`mart-banking`) travels from a `git push` in `~/banking` to live Pods in `mart-app`, how **Kustomize** bases, overlays, patches, generators, components, and replacements work in `~/manifests`, how **ArgoCD Image Updater** promotes builds, and how to write manifests for a brand-new service from scratch. Every command follows the human rule: **at most one pipe (`|`)**, **zero `&&` or `;` chains**, and **zero loops**. Real secrets are replaced with `<consul-token>` / `<password>`.

---

## 1. What Is It?

A service's **manifests** are the declarative YAML files describing everything Kubernetes needs to run it: **Deployments** (Pods, probes, resources), **Services** (stable internal DNS and port mapping), **Routes** (`ApisixRoute`, `Ingress`, or Gateway API `HTTPRoute`), **ConfigMaps/Secrets**, **HPAs** (HorizontalPodAutoscalers), and **Kustomize** overlays for each environment. In Paloma's setup, these live in `~/manifests/service/<name>/` and are reconciled continuously by ArgoCD—engineers never run `kubectl apply` on production services by hand.

* **Category**: Declarative Kubernetes configuration, Kustomize packaging, and GitOps delivery.
* **Problem It Solves**: Gives every environment one auditable, diffable, reversible source of truth ("what runs where, with which image tag, CPU/RAM, and route") without duplicating YAML files across dev, sandbox, and production.
* **Where It Is Used**: `~/manifests/service/*/` (`banking`, `sales`, `auth`, `pay-connector`, etc.) and `~/manifests/argocd/environments/*/apps/`.
* **Everyday Analogy**: Think of a franchise restaurant manual. `base/` is the master blueprint shared by every branch (kitchen layout, menu, safety rules). Each `overlays/<env>/` folder is one branch's small sticky note of local overrides ("Production Berlin has 2 grills and extra storage; Lab only has 1 grill"). Kustomize staples the blueprint and sticky note together into the final building plan, and ArgoCD is the inspector making sure the live restaurant matches that plan.

### ASCII Folder Layout (`service/banking/`)

```text
service/banking/
├── base/                                     ◄── Shared across ALL environments
│   ├── kustomization.yaml                    (Lists every file belonging to base!)
│   ├── deployment.yaml                       (HTTP API: port 8080, readiness + liveness probes)
│   ├── deployment-consumer-*.yaml            (5 NATS consumers: same image + command/args)
│   ├── service.yaml                          (Stable ClusterIP/NodePort 80->8080, 50051->50051)
│   └── apisixroute.yaml                      (Public path /banking/* -> service mart-banking:80)
└── overlays/                                 ◄── Environment-only differences
    ├── production/                           (Prod .215: tag latest-<sha>, 2 replicas, anti-affinity, 2 consumers deleted)
    ├── sandbox/                              (Lab .23: tag develop-<sha>, host dev.paloma.example, maxSurge: 0)
    └── blue-production/                      (Prod .215: second isolated copy with namePrefix: blue-)
```

### Mermaid End-to-End CI/CD & Kustomize Delivery View

```mermaid
flowchart TD
    DEV["1. Push code to ~/banking (main or develop)"] --> CI["2. GitLab CI builds docker/dockerfile"]
    CI -->|"main -> :latest-sha / develop -> :develop-sha"| REG["3. Registry: git.paloma.example:5050/mart/banking"]
    REG -->|"Polls matching allowTags regex"| IU["4. ArgoCD Image Updater"]
    IU -->|"Commits newTag into overlays/<env>/kustomization.yaml"| GIT["5. ~/manifests Git Repo"]
    BASE["base/ YAML files"] --> KUST["kustomize build overlays/<env>"]
    GIT --> KUST
    KUST --> ARGO["6. ArgoCD Server-Side Apply -> ns: mart-app"]
    ARGO --> K8S["7. Rolling Update -> New ReplicaSet & Ready Pods"]
```

**Plain-text explanation of the diagram**: Developers push application code to `~/banking`, never to `~/manifests`. GitLab CI builds the container image and pushes a commit-tagged image (`latest-<sha>` on `main`, `develop-<sha>` on `develop`) to the registry. ArgoCD Image Updater notices the new tag matching its `allowTags` regex and commits only the updated `newTag:` line into `~/manifests/service/banking/overlays/<env>/kustomization.yaml`. ArgoCD then runs `kustomize build` (combining `base/` with `overlays/<env>/`) and applies the rendered objects to `mart-app` using Server-Side Apply.

---

## 2. Why Do We Use It?

### Before vs. After

```text
BEFORE (Swarm / manual kubectl edits):
  kubectl edit on prod → fixes issue temporarily → nobody knows → next deploy overwrites it.

AFTER (Kustomize base + overlays + GitOps):
  Edit 1 file → k kustomize (render) → k diff -k → git push → ArgoCD syncs → git revert = instant rollback.
```

### Why Kustomize (`base/` + `overlays/`) Beats Copy-Pasting 3 Full Folders
1. **Fix once, fix everywhere**: Fixing a broken `targetPort` or `readinessProbe` in `base/` automatically fixes `production`, `sandbox`, and `blue-production` on the next render.
2. **Crystal-clear pull requests**: An overlay only shows *what differs* ("prod runs 2 replicas with node anti-affinity and `2` CPU cores"), rather than hiding 3 changed lines inside 400 lines of repeated YAML.
3. **Zero template syntax**: Unlike Helm Go-templates (`{{ .Values... }}`), every file in Kustomize is valid, readable YAML that Kubernetes tools understand natively.

### When Should You Avoid Kustomize-from-Scratch?
* **Third-party infrastructure with official Helm charts** (APISIX, NATS, SigNoz, Prometheus): Keep using Helm + a values file in Git (Lesson 0017).
* **Dynamic runtime app config** (database passwords, feature flags, timeouts): Store in **Consul KV** (`production/config/banking.yaml`), which your Go services read at startup (`CONSUL_WATCH=true`).

---

## 3. How Does It Work? (The Mental Model)

### 3.1 Environment Routing Table (Real Estate Mapping)

| Environment | Target Cluster | `~/manifests` Branch | Overlay Folder | CI Image Tag Format | Image Updater CR |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **production** | `knode-01..06` (`config2`) | `main` | `overlays/production` | `latest-<sha>` | `production-mart-all` |
| **blue-production** | `knode-01..06` (`config2`) | `main` | `overlays/blue-production` | `blue-<sha>` / `blue-latest` | `production-mart-all` (alias `blue-banking`) |
| **sandbox / lab** | `mart-lab` `.23` (`config3`) | `develop` | `overlays/sandbox` | `develop-<sha>` | `lab-mart-all` |

> **Important real-world note**: `~/manifests/CLAUDE.md` still mentions older `git-<sha>` tags, whereas your actual `.gitlab-ci.yml` and `imageupdaters/mart-all.yaml` use `latest-<sha>` and `develop-<sha>`. Always trust the live CI file and `ImageUpdater` CR!

### 3.2 How Kustomize Merges `base/` + `overlay/`

```text
  base/kustomization.yaml loads:
    deployment.yaml + service.yaml + apisixroute.yaml + 5 consumer deployments
         │
         ▼  (overlays/production/kustomization.yaml processes in order)
    1. Apply images:     sets newTag: latest-e2b1dff5 on EVERY matching image
    2. Apply patches:    merges consul-patch.yaml + resources-patch.yaml by container name
    3. Apply $patch: delete: removes 2 retired consumers from final render
    4. Generators/Components/Replacements (if configured): builds ConfigMaps/Secrets & injects values
         │
         ▼
    Final 6 YAML objects sent to API Server!
```

---

## 4. Decision Tree — "I Need to Change `mart-banking`"

```text
What kind of change are you making?
│
├── New Go application code or bugfix ───────────► Do NOT edit ~/manifests!
│                                                  Merge to main/develop → CI builds → Image Updater commits tag → ArgoCD syncs.
├── Runtime app config (DB URL, fee rate, flags) ► Edit Consul KV (production/config/banking.yaml) → k rollout restart deploy/mart-banking
├── Change identical across ALL environments
│   (probes, ports, new env var, new consumer) ──► Edit service/banking/base/
├── Change for ONE environment ONLY
│   (replicas, RAM/CPU, Consul key, delete pod) ─► Edit service/banking/overlays/<env>/
├── Change public URL path or auth plugin ───────► Edit base/apisixroute.yaml (+ JSON6902 patch in sandbox if host differs)
└── Onboarding a brand-new microservice ─────────► Follow §6.6 12-step checklist
```

---

## 5. Tradeoff Analysis — Kustomize Patch Styles & Modern Features

| Mechanism | How It Looks | Best Use Case | Watch-Out / Version Note |
| :--- | :--- | :--- | :--- |
| **Strategic Merge Patch** (`patches: - path: ...`) | Partial YAML matching `kind` + `name` + container `name` | Changing `replicas`, `env`, `resources`, `affinity` on native K8s objects | `patchesStrategicMerge:` is **deprecated** in Kustomize v5+ (use `patches: - path:` instead). Does **not** merge CRD lists properly! |
| **`$patch: delete`** | Stub YAML (`apiVersion`, `kind`, `metadata.name`, `$patch: delete`) | Removing an entire Deployment/Service in one overlay | Requires ArgoCD `prune: true` (or `k delete`) to remove the live cluster object. |
| **JSON 6902 Patch** (`patches: - target: ... op: replace`) | List of exact path operations (`replace`, `add`, `remove`) | Editing list items by index (`hosts`, `paths`, `ports[1]`) and **CRDs** (`ApisixRoute`) | Fragile if base list order/length changes (see the `blue-production` `nodePort` bug in §7.11!). |
| **`configMapGenerator` / `secretGenerator`** | Generates ConfigMap/Secret from `literals` or `.env`/config files | Auto-triggering Pod restarts when config changes | Appends content hash (e.g. `app-cfg-8b4f9k`); updates Deployment references automatically! |
| **`components`** (`kind: Component`) | Reusable partial Kustomize package included via `components:` | Adding standard sidecars, PDBs, or monitoring annotations across 14 services | Available in Kustomize v3.7+ / `kubectl` v1.21+. |
| **`replacements`** | Copies a field value from source object → target field(s) | Replacing deprecated `vars:` (e.g. injecting generated Service/ConfigMap name into CRD) | Modern standard replacing `vars:` in Kustomize v4.5+ / `kubectl` v1.24+. |

---

## 6. Command Deep Dive — The Human Manifest Workflow

### 6.1 Inspect What Exists Locally (Read-Only)

1. Enter `~/manifests` and list base + overlay files:
   ```bash
   cd ~/manifests
   ```
   ```bash
   ls service/banking/base/ service/banking/overlays/*/
   ```
2. Read the production `kustomization.yaml` and recent commit history:
   ```bash
   cat service/banking/overlays/production/kustomization.yaml
   ```
   ```bash
   git log --oneline -10 -- service/banking/
   ```

---

### 6.2 Render Locally (100% Safe, Never Touches Cluster)

Always inspect the **rendered output**—not just individual patch files—before committing:

1. Render production manifests to a temporary file:
   ```bash
   k kustomize service/banking/overlays/production > /tmp/bank-prod.yaml
   ```
2. Count rendered objects and check their kinds, names, and images:
   ```bash
   grep -c '^kind:' /tmp/bank-prod.yaml
   ```
   ```bash
   grep -E '^kind:|^  name:' /tmp/bank-prod.yaml
   ```
   ```bash
   grep image: /tmp/bank-prod.yaml
   ```
   **What you should see (real output)**:
   ```text
   6
   kind: Service           name: mart-banking
   kind: Deployment        name: mart-banking
   kind: Deployment        name: mart-banking-consumer-heading-sync
   kind: Deployment        name: mart-banking-consumer-purchase-unconfirmed
   kind: Deployment        name: mart-banking-consumer-user-sync
   kind: ApisixRoute       name: mart-banking-route
   image: git.paloma.example:5050/mart/banking:latest-e2b1dff5   (x4)
   ```
   Notice `base/` has 5 consumers, and `overlays/production` deletes 2 (`sales-profit`, `purchase-cancellation-approved`) → leaving 3 consumers + 1 API + 1 Service + 1 ApisixRoute = 6 objects.

---

### 6.3 Edit & Diff Before vs. After Locally

1. Render clean baseline before editing:
   ```bash
   k kustomize service/banking/overlays/production > /tmp/before.yaml
   ```
2. Edit the overlay patch:
   ```bash
   nano service/banking/overlays/production/resources-patch.yaml
   ```
3. Render after editing and compare:
   ```bash
   k kustomize service/banking/overlays/production > /tmp/after.yaml
   ```
   ```bash
   diff /tmp/before.yaml /tmp/after.yaml
   ```
   **Rule**: The `diff` must show **only** the lines you intended to change. Also render `overlays/blue-production` before/after if you edited `base/` to verify no unintended side effects!

---

### 6.4 Preview Against Live Cluster (`k diff -k`)

```bash
export KUBECONFIG=~/.kube/config2
```
```bash
k diff -k service/banking/overlays/production
```
* Shows the exact delta against live etcd objects. If you see unexpected `image:` diffs, Image Updater committed a tag bump after your last pull—run `git pull --rebase` first!

---

### 6.5 Commit, Push & Verify Rollout

1. Review status, stage, and commit with a clear message:
   ```bash
   git status
   ```
   ```bash
   git add service/banking/overlays/production/resources-patch.yaml
   ```
   ```bash
   git commit -m "banking: prod memory limit 1536Mi"
   ```
2. Pull any recent Image Updater commit cleanly, then push:
   ```bash
   git pull --rebase
   ```
   ```bash
   git push
   ```
3. Watch ArgoCD sync and Pod rollout:
   ```bash
   k get app -n argocd | grep banking
   ```
   ```bash
   k rollout status deploy/mart-banking -n mart-app
   ```
   ```bash
   k get deploy mart-banking -n mart-app -o yaml | grep -A 3 limits
   ```

---

### 6.6 New Service Checklist (12 Steps Using `banking` as Template)

Suppose developers ship a new service `ledger-report` (HTTP `:8080`, 1 NATS consumer `NewReportConsumer`):

1. Create directory tree:
   ```bash
   mkdir -p service/ledger-report/base service/ledger-report/overlays/production service/ledger-report/overlays/sandbox
   ```
2. Copy `base/deployment.yaml`, `base/service.yaml`, `base/apisixroute.yaml` from `service/banking/base/`, then rename every `mart-banking` → `mart-ledger-report`, image → `git.paloma.example:5050/mart/ledger-report`, `CONSUL_KEY` → `config/ledger-report.yaml`. Verify zero leftover `banking` references:
   ```bash
   grep -rn banking service/ledger-report/
   ```
3. Prefer `type: ClusterIP` for new services (APISIX connects directly via Pod/Service IPs; if you truly need NodePort, check unused `301xx` ports first with `grep -rn nodePort service/`).
4. Copy `deployment-consumer-user-sync.yaml`, rename labels/container, set `args: ["--consumer", "NewReportConsumer"]`.
5. List **every** YAML file in `service/ledger-report/base/kustomization.yaml` under `resources:` (unlisted files are silently ignored!).
6. Create `overlays/production/kustomization.yaml` (`resources: [../../base]`, `images:` without hardcoding stale tags once Image Updater runs, `consul-patch.yaml`, `resources-patch.yaml`) and `overlays/sandbox/` (`dev.paloma.example` host patch, `maxSurge: 0`).
7. Create ArgoCD Application files (`argocd/environments/production/apps/production-mart-ledger-report.app.yaml` and sandbox equivalent).
8. **Register** the new `.app.yaml` inside `argocd/environments/production/apps/kustomization.yaml` (forgetting this step means ArgoCD never sees the app!).
9. Add an image rule in `argocd/environments/production/imageupdaters/mart-all.yaml` (`allowTags: regexp:^latest-[0-9a-f]+$`) and the lab `ImageUpdater` (`^develop-[0-9a-f]+$`).
10. Create `production/config/ledger-report.yaml` and `sandbox/config/ledger-report.yaml` in Consul KV and verify ACL policy (`service/common/consul-acl-policy.yaml`).
11. Copy `~/banking/.gitlab-ci.yml` into `~/ledger-report/` (uses `$CI_REGISTRY_IMAGE` generically).
12. Render both overlays (`k kustomize`), inspect output, commit, push, and watch `k get app -n argocd | grep ledger`.

---

## 7. Configuration Breakdown (Line by Line) & Complete Field-Level Reference Blocks

### 7.1 `base/deployment.yaml` (HTTP API)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mart-banking                 # Overlay patches match this exact name
  namespace: mart-app                # All mart microservices live here
  labels:
    app: mart-banking                # Label on the Deployment itself
spec:
  replicas: 1                        # Base default; production overlay raises to 2
  selector:
    matchLabels:
      app: mart-banking              # IMMUTABLE after creation! Must match template.metadata.labels
  template:
    metadata:
      labels:
        app: mart-banking            # Pod label — Service and Deployment selectors match this
    spec:
      imagePullSecrets:
        - name: gitlab-regcred       # Registry Secret in mart-app (missing -> ImagePullBackOff)
      containers:
        - name: mart-banking         # Container name — overlay strategic patches match on this!
          image: git.paloma.example:5050/mart/banking   # No tag here; overlay images: injects newTag
          imagePullPolicy: Always    # Always check registry (safe even if tag reused)
          ports:
            - name: http
              containerPort: 8080    # Port Go app listens on (matches EXPOSE 8080)
              protocol: TCP
          env:
            - name: CONSUL_ADDR
              value: "https://consul-server.consul.svc.cluster.local:8501"
            - name: CONSUL_KEY
              value: "config/banking.yaml"             # Overlays patch to production/ or sandbox/
            - name: CONSUL_WATCH
              value: "true"
            - name: CONSUL_TOKEN
              value: "<consul-token>"                  # Candidate to move into Secret / Vault
          readinessProbe:            # Failing -> removed from Service Endpoints (NO restart)
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 3
          livenessProbe:             # Failing -> container RESTARTED (keep independent of DB/NATS!)
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 20
            periodSeconds: 10
          resources:
            requests:                # Scheduler reservation on node
              cpu: "200m"
              memory: "256Mi"
            limits:                  # Hard caps: CPU throttled; memory -> OOMKilled (Exit 137)
              cpu: "1000m"
              memory: "1280Mi"
```

### 7.2 `base/deployment-consumer-user-sync.yaml` (NATS Consumer)
```yaml
metadata:
  name: mart-banking-consumer-user-sync
  labels:
    app: mart-banking-consumer-user-sync    # Unique label so mart-banking Service does NOT select it
spec:
  replicas: 1                               # Kept at 1 for ordered processing
  template:
    spec:
      containers:
        - name: mart-banking-consumer-user-sync
          image: git.paloma.example:5050/mart/banking
          command: ["./main"]               # REQUIRED: Dockerfile has CMD ["./main"], no ENTRYPOINT;
          args: ["--consumer", "NewUserSyncConsumer"]  # args alone replaces CMD -> "--consumer: not found"!
          # No ports, no Service, no ApisixRoute — consumers pull from NATS, never serve HTTP
```

### 7.3 `base/service.yaml` & `base/apisixroute.yaml`
```yaml
apiVersion: v1
kind: Service
metadata:
  name: mart-banking                 # Cluster DNS: mart-banking.mart-app.svc.cluster.local
  namespace: mart-app
spec:
  type: NodePort                     # Reachable internally + node:30103 (ClusterIP works for APISIX)
  selector:
    app: mart-banking
  ports:
    - name: http
      port: 80                       # Port callers hit: http://mart-banking
      targetPort: 8080               # Container port (mismatch -> Connection refused 503!)
      nodePort: 30103
    - name: grpc
      port: 50051
      targetPort: 50051
      nodePort: 30052
```
```yaml
apiVersion: apisix.apache.org/v2
kind: ApisixRoute
metadata:
  name: mart-banking-route
  namespace: mart-app
spec:
  ingressClassName: apisix
  http:
  - name: mart-banking-main
    match:
      paths:
      - /banking/*
      hosts:
      - paloma.example
    plugin_config_name: mart-forward-auth   # Checks JWT via mart-auth before proxying
    backends:
    - serviceName: mart-banking
      servicePort: 80
    plugins:
    - name: proxy-rewrite
      enable: true
      config:
        regex_uri:
        - ^/banking/(.*)
        - /$1                               # Strips /banking prefix before app sees path
```

### 7.4 `overlays/production/kustomization.yaml`, `consul-patch.yaml`, `resources-patch.yaml`, `$patch: delete`
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
images:
- name: git.paloma.example:5050/mart/banking
  newTag: latest-e2b1dff5                   # Written by Image Updater — do not hand-edit
resources:
- ../../base
patches:                                    # Modern replacement for deprecated patchesStrategicMerge
- path: consul-patch.yaml
- path: resources-patch.yaml
- path: delete-consumer-sales-profit.yaml
- path: delete-consumer-purchase-cancellation-approved.yaml
- path: consul-patch-consumer-user-sync.yaml
- path: consul-patch-consumer-heading-sync.yaml
- path: consul-patch-consumer-purchase-unconfirmed.yaml
```
* **`resources-patch.yaml`** raises `replicas: 2`, sets `nodeAffinity` (`NotIn ["knode-01", "knode-06"]`) and `podAntiAffinity` (`topologyKey: kubernetes.io/hostname` so both Pods sit on separate worker nodes), and raises CPU limit to `"2"`.
* **`delete-consumer-sales-profit.yaml`** includes a `# why` comment explaining the gRPC replacement plus `$patch: delete` so ArgoCD `prune` removes it cleanly in prod.

### 7.5 `overlays/sandbox/kustomization.yaml` (JSON6902 + Single-Node RollingUpdate)
```yaml
patches:
- target:
    group: apisix.apache.org
    version: v2
    kind: ApisixRoute
    name: mart-banking-route
  patch: |-
    - op: replace
      path: /spec/http/0/match/hosts
      value:
        - dev.paloma.example
- target:
    kind: Deployment                        # Applies to EVERY Deployment in sandbox overlay
  patch: |-
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: placeholder
    spec:
      strategy:
        type: RollingUpdate
        rollingUpdate:
          maxSurge: 0                       # Single-node mart-lab has no room for extra Pod
          maxUnavailable: 1                 # Stop old Pod first, then start new Pod
```

### 7.6 `overlays/blue-production` (Real Index-Based Bug & `commonLabels` Lesson)
* Uses `namePrefix: blue-` and JSON6902 Service patch converting `NodePort` → `ClusterIP` (`op: remove /spec/ports/0/nodePort`). When `grpc` port (`ports[1]`, `nodePort: 30052`) was later added to `base/service.yaml`, `ports/1/nodePort` stayed behind on a `ClusterIP` Service, causing API rejection (`spec.ports[1].nodePort: Forbidden`)! **Lesson**: Whenever `base/` grows, re-render **every** overlay with `k kustomize`!
* Also note: `commonLabels` injects labels into `.spec.selector` too (immutable!). Newer Kustomize (`v5+`) provides `labels:` with `includeSelectors: false` so organizational labels (`team: banking`) do not break Services or immutable selectors.

### 7.7 Modern Kustomize Features: Generators, Components & Replacements
1. **`configMapGenerator` / `secretGenerator`**:
   ```yaml
   configMapGenerator:
   - name: banking-env
     literals:
     - APP_ENV=production
     - LOG_LEVEL=info
   ```
   Generates `banking-env-7k9f2m4x8b` and updates Deployment `envFrom`/`configMapRef` automatically—any config change rotates the hash and triggers a clean rolling update!
2. **`components`** (`kind: Component`): Reusable mixin folders (for example, adding a standard Prometheus scrape annotation or PodDisruptionBudget across services without copy-pasting).
3. **`replacements`** (replaces deprecated `vars:`): Copies a value dynamically from one resource field (source) into one or more target resource fields (targets).

---

### 7.8 Complete 10-Field Reference Blocks (All Core Service Manifest Resources)

#### 1. Deployment Fields
```text
FIELD: Deployment.spec.selector.matchLabels & .spec.template.spec.containers[*].command/.args
TYPE: Map of Strings (`matchLabels`) / Array of Strings (`command`, `args`)
MEANING: `matchLabels` defines which Pods this Deployment owns (immutable after creation!); `command` overrides image `ENTRYPOINT` and `args` overrides image `CMD`.
EXPECTED VALUES: `matchLabels` must match `template.metadata.labels`. If image only has `CMD ["./main"]` (no `ENTRYPOINT`), `args` alone replaces `./main`!
EXAMPLE:
  selector:
    matchLabels:
      app: mart-banking
  ...
  command: ["./main"]
  args: ["--consumer", "NewUserSyncConsumer"]
WHY IT EXISTS: Prevents controllers from adopting unrelated Pods (`selector`) and lets one binary image run multiple worker modes (`command` + `args`).
OPERATIONAL USE: Always set `command: ["./main"]` alongside `args:` for Go consumer deployments, and never modify `matchLabels` on an existing Deployment.
OUTPUT INTERPRETATION: `field is immutable` on ArgoCD sync = someone tried changing `matchLabels` (e.g. via `commonLabels`); `exec: "--consumer": executable file not found` = missing `command: ["./main"]`.
TROUBLESHOOTING: Changing `matchLabels` requires deleting and recreating the Deployment (or using `labels: includeSelectors: false` in Kustomize).
RELATED FIELDS: Deployment.spec.template.metadata.labels, Deployment.spec.strategy.rollingUpdate
```

```text
FIELD: Deployment.spec.template.spec.containers[*].readinessProbe vs .livenessProbe
TYPE: Probe Object (`httpGet` / `tcpSocket` / `exec`, `periodSeconds`, `failureThreshold`)
MEANING: `readinessProbe` decides whether the Pod receives Service traffic (added/removed from `EndpointSlices`); `livenessProbe` decides whether kubelet kills and restarts the container.
EXPECTED VALUES: `periodSeconds: 5–10`, `timeoutSeconds: 1–3`, `failureThreshold: 3`.
EXAMPLE:
  readinessProbe:
    httpGet:
      path: /health
      port: 8080
    periodSeconds: 5
WHY IT EXISTS: Protects customers from requests hitting warming-up or dependency-broken Pods (`readiness`), and recovers deadlocked processes (`liveness`).
OPERATIONAL USE: Keep `livenessProbe` checking only process health (`/livez`), reserving DB/NATS dependency checks for `readinessProbe` (`/health`).
OUTPUT INTERPRETATION: Failing `readinessProbe` produces `0/1 Running` + `Endpoints: <none>`; failing `livenessProbe` produces climbing `RESTARTS` and `Exit Code 143/137`.
TROUBLESHOOTING: Making `livenessProbe` fail whenever NATS/Postgres blips triggers cluster-wide restart storms (as happened with `sales-profit` consumer!).
RELATED FIELDS: startupProbe, terminationGracePeriodSeconds, EndpointSlice
```

#### 2. Service Fields
```text
FIELD: Service.spec.ports[*].port, .targetPort, .nodePort & .spec.type
TYPE: Integer (`port`, `targetPort`, `nodePort`) / String (`type`)
MEANING: `port` is the virtual Service port callers connect to (`80`); `targetPort` is the container port inside the Pod (`8080`); `nodePort` (`30000–32767`) opens a cluster-wide node port; `type` is `ClusterIP`, `NodePort`, or `LoadBalancer`.
EXPECTED VALUES: `type: ClusterIP` (internal/APISIX default) or `NodePort` (`30000–32767`, must be unique cluster-wide!).
EXAMPLE:
  type: ClusterIP
  ports:
    - name: http
      port: 80
      targetPort: 8080
WHY IT EXISTS: Decouples stable client ports (`http://mart-banking:80`) from internal container listening ports (`8080`) and ephemeral Pod IPs.
OPERATIONAL USE: Check `k describe svc <name> -n mart-app | grep -E 'TargetPort|Endpoints'` on every 502/503 outage.
OUTPUT INTERPRETATION: `Endpoints: <none>` = selector mismatch or `0/1` unready Pods; `Connection refused` directly to Service = `targetPort` mismatch.
TROUBLESHOOTING: Converting `NodePort` to `ClusterIP` in an overlay MUST remove `nodePort` from **every** item in `ports[]`, or API Server rejects with `Forbidden`.
RELATED FIELDS: Service.spec.selector, Service.spec.externalTrafficPolicy, EndpointSlice
```

#### 3. HTTPRoute / Ingress / ApisixRoute Fields
```text
FIELD: HTTPRoute.spec.parentRefs & .spec.rules (Gateway API v1, GA K8s v1.29+) vs Ingress & ApisixRoute
TYPE: Arrays of Objects (`parentRefs`, `hostnames`, `rules` -> `matches`, `backendRefs`)
MEANING: Gateway API (`HTTPRoute` under `gateway.networking.k8s.io/v1`) is the upstream successor to `Ingress` (`networking.k8s.io/v1`), separating cluster `Gateway` infrastructure from per-service routing rules (`HTTPRoute`), analogous to `ApisixRoute`.
EXPECTED VALUES: `parentRefs` points to a `Gateway` name/namespace; `rules[*].matches` defines paths/headers; `backendRefs` points to Service name and `port` (NOT `targetPort`).
EXAMPLE:
  apiVersion: gateway.networking.k8s.io/v1
  kind: HTTPRoute
  spec:
    parentRefs:
    - name: main-gateway
      namespace: apisix
    hostnames: ["paloma.example"]
    rules:
    - matches:
      - path: { type: PathPrefix, value: /banking }
      backendRefs:
      - name: mart-banking
        port: 80
WHY IT EXISTS: Replaces vendor-specific Ingress annotations (`nginx.ingress.kubernetes.io/*`) with portable, role-oriented routing APIs; in Paloma today, `ApisixRoute` (`apisix.apache.org/v2`) plays this role for APISIX.
OPERATIONAL USE: Inspect `status.parents[*].conditions` (`Accepted`, `ResolvedRefs`) on `HTTPRoute` (or `Events` on `ApisixRoute`/`Ingress`) when external HTTP returns 404/503.
OUTPUT INTERPRETATION: `ResolvedRefs: False` = backend Service missing or wrong port; `Accepted: False` = host/Gateway attachment rejected.
TROUBLESHOOTING: Always verify whether a controller (`apisix-ingress-controller` or Gateway controller) is actually running—an `Ingress`/`HTTPRoute` YAML object alone routes nothing without a controller!
RELATED FIELDS: GatewayClass, Gateway, Ingress.spec.ingressClassName, ApisixRoute.spec.http
```

#### 4. ConfigMap Fields
```text
FIELD: ConfigMap.data & .immutable (v1)
TYPE: Map of String->String (`data`) / Boolean (`immutable`, GA K8s v1.21+)
MEANING: Stores non-sensitive configuration key-value pairs or whole config files mounted as env vars (`envFrom`) or files (`volumes`); `immutable: true` locks contents permanently.
EXPECTED VALUES: Plain UTF-8 strings (`data`); `immutable: true` or `false` (default `false`).
EXAMPLE:
  apiVersion: v1
  kind: ConfigMap
  metadata:
    name: banking-config
  immutable: true
  data:
    APP_ENV: "production"
WHY IT EXISTS: Separates configuration from container images, and `immutable: true` protects clusters from accidental edits while cutting API Server watch load.
OPERATIONAL USE: Remember: env-var ConfigMaps **do NOT update** inside running Pods on change (restart Pod or use `configMapGenerator` hash); volume-mounted ConfigMaps update after ~60s kubelet sync (unless `subPath` was used!).
OUTPUT INTERPRETATION: Missing ConfigMap produces `CreateContainerConfigError` in Pod status.
TROUBLESHOOTING: Never store passwords or `<consul-token>` inside a ConfigMap; if `immutable: true` must change, create a new ConfigMap name (which Kustomize `configMapGenerator` does automatically).
RELATED FIELDS: Pod.spec.containers[*].envFrom, Pod.spec.volumes[*].configMap, Kustomize configMapGenerator
```

#### 5. Secret Fields
```text
FIELD: Secret.type, .data (base64) vs .stringData, & .immutable (v1)
TYPE: String (`type`), Map (`data`/`stringData`), Boolean (`immutable`)
MEANING: Holds sensitive credentials (`gitlab-regcred`, DB passwords, TLS keys). Values in `data` MUST be base64-encoded; `stringData` is write-only convenience plaintext converted to `data` by the API Server.
EXPECTED VALUES: `Opaque` (default), `kubernetes.io/dockerconfigjson` (`imagePullSecrets`), `kubernetes.io/tls` (`tls.crt` + `tls.key`).
EXAMPLE:
  apiVersion: v1
  kind: Secret
  metadata:
    name: banking-consul
  type: Opaque
  stringData:
    CONSUL_TOKEN: "<consul-token>"
WHY IT EXISTS: Isolates credentials from Pod specs and enables Kubernetes RBAC restrictions (`can-i get secrets`) + etcd Encryption at Rest.
OPERATIONAL USE: Always remember **base64 is encoding, NOT encryption!** Never commit plaintext Secrets into `~/manifests`—use External Secrets Operator, Sealed Secrets, or Consul/Vault instead.
OUTPUT INTERPRETATION: Missing `gitlab-regcred` causes `ImagePullBackOff` (`unauthorized`); missing env Secret causes `CreateContainerConfigError`.
TROUBLESHOOTING: Ensure base64 strings have no trailing newline (`echo -n val | base64 -w0`); inspect RBAC with `k auth can-i get secrets --as=...`.
RELATED FIELDS: Pod.spec.imagePullSecrets, Kustomize secretGenerator, RBAC Role
```

#### 6. HorizontalPodAutoscaler (`HPA`, `autoscaling/v2` GA K8s v1.23+) Fields
```text
FIELD: HorizontalPodAutoscaler.spec.scaleTargetRef, .minReplicas/.maxReplicas, & .metrics
TYPE: Object (`scaleTargetRef`), Integers (`minReplicas`/`maxReplicas`), Array (`metrics`)
MEANING: Automatically scales a Deployment/StatefulSet's `.spec.replicas` up and down between `minReplicas` and `maxReplicas` based on observed CPU, memory, or custom metrics (`autoscaling/v2`).
EXPECTED VALUES: `apiVersion: autoscaling/v2` (replaced removed `v2beta1`/`v2beta2` in K8s v1.25–1.26!); `averageUtilization: 70` (percentage of container `requests.cpu`!).
EXAMPLE:
  apiVersion: autoscaling/v2
  kind: HorizontalPodAutoscaler
  spec:
    scaleTargetRef:
      apiVersion: apps/v1
      kind: Deployment
      name: mart-banking
    minReplicas: 2
    maxReplicas: 4
    metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
WHY IT EXISTS: Absorbs traffic spikes automatically without manually editing `replicas` at 3 a.m.
OPERATIONAL USE: Requires **Metrics Server** AND container `.resources.requests` set; pair with ArgoCD `ignoreDifferences` on `/spec/replicas` so ArgoCD doesn't fight the HPA!
OUTPUT INTERPRETATION: `TARGETS: <unknown>/70%` in `k get hpa` means Metrics Server is unreachable OR the Deployment lacks `resources.requests.cpu`.
TROUBLESHOOTING: With required `podAntiAffinity` across 4 eligible worker nodes (`knode-02..05`), setting `maxReplicas: 6` leaves Pods 5 and 6 stuck `Pending` forever!
RELATED FIELDS: Deployment.spec.replicas, container.resources.requests, ArgoCD ignoreDifferences
```

#### 7. Kustomization (`kustomization.yaml`) Fields
```text
FIELD: Kustomization.resources, .images, .patches, .configMapGenerator, .components, .replacements
TYPE: Arrays of Strings/Objects (`kustomize.config.k8s.io/v1beta1`)
MEANING: `resources` lists base files/folders to load; `images` swaps image names/tags; `patches` applies Strategic Merge or JSON6902 diffs; `generators` create hashed ConfigMaps/Secrets; `components` include reusable optional features; `replacements` copy values between fields.
EXPECTED VALUES: Every file in `base/` must appear in `resources:`; overlays reference `../../base`; use `patches:` (not deprecated `patchesStrategicMerge:`).
EXAMPLE:
  apiVersion: kustomize.config.k8s.io/v1beta1
  kind: Kustomization
  resources:
  - ../../base
  images:
  - name: git.paloma.example:5050/mart/banking
    newTag: latest-e2b1dff5
  patches:
  - path: resources-patch.yaml
WHY IT EXISTS: Composes environment-specific manifests cleanly without duplicating base YAML or introducing brittle text-templating syntax.
OPERATIONAL USE: Always inspect the final result with `k kustomize overlays/<env>`—unlisted files in `base/` are silently ignored!
OUTPUT INTERPRETATION: Deprecation warnings mentioning `patchesStrategicMerge` or `commonLabels` mean upgrade to `patches:` and `labels: includeSelectors: false` (`kustomize edit fix`).
TROUBLESHOOTING: If a patch "does nothing", verify `metadata.name`, `kind`, `namespace`, and container `name:` match `base/` identically.
RELATED FIELDS: ArgoCD Application.spec.source.path, kubectl diff -k
```

#### 8. ArgoCD Image Updater Configuration & Annotations
```text
FIELD: ImageUpdater CR (`images[].allowTags`, `updateStrategy`) & Legacy App Annotations
TYPE: CRD Spec (`argocd-image-updater.argoproj.io/v1alpha1`) / String Annotations (`argocd-image-updater.argoproj.io/image-list`)
MEANING: Instructs ArgoCD Image Updater which container registry tags are eligible for an environment (`allowTags`), how to rank them (`newest-build` vs `semver`), and where to commit the `newTag` (`write-back-method: git`).
EXPECTED VALUES: `allowTags: regexp:^latest-[0-9a-f]+$` (prod) vs `regexp:^develop-[0-9a-f]+$` (lab); `updateStrategy: newest-build` (for commit-SHA tags!).
EXAMPLE:
  # Annotation style (classic) or ImageUpdater CR (Paloma mart-all.yaml):
  argocd-image-updater.argoproj.io/image-list: banking=git.paloma.example:5050/mart/banking
  argocd-image-updater.argoproj.io/banking.allow-tags: regexp:^latest-[0-9a-f]+$
  argocd-image-updater.argoproj.io/banking.update-strategy: newest-build
  argocd-image-updater.argoproj.io/write-back-method: git:secret:argocd/git-creds
WHY IT EXISTS: Automates continuous image tag promotion into `~/manifests` while preserving full Git commit history and environment boundaries.
OPERATIONAL USE: Inspect `k get imageupdaters -A` and `k logs deploy/argocd-image-updater-controller -n argocd` whenever a new CI build fails to deploy.
OUTPUT INTERPRETATION: `no available image found` = no tag in registry matches `allowTags` regex yet; `Access denied` = registry pull secret/PAT lacks `read_registry`.
TROUBLESHOOTING: Never allow both `latest-*` and `develop-*` in the lab `allowTags` regex—`newest-build` will deploy production code into dev whenever `main` builds more recently!
RELATED FIELDS: Kustomization.images[].newTag, Application.spec.source.targetRevision
```

---

## 8. What Can You Change? (Customization)

| Knob | File Location | Blast Radius & Watch-Out |
| :--- | :--- | :--- |
| `replicas` | `overlays/<env>/resources-patch.yaml` | Scales Pods; with required `podAntiAffinity`, max replicas = eligible worker nodes (`4`). |
| `requests` / `limits` | `overlays/<env>/resources-patch.yaml` | Too-low memory `limits` → `OOMKilled` (`137`); too-high `requests` → Pods stuck `Pending`. |
| `readinessProbe` / `livenessProbe` | `base/deployment.yaml` | Wrong path/port breaks **all** environments at once. Keep liveness free of DB/NATS checks! |
| `selector.matchLabels` | `base/deployment.yaml` | **Immutable!** Changing it causes ArgoCD sync failure (`field is immutable`). |
| Container `name` | `base/deployment.yaml` | Renaming silently breaks every strategic merge patch targeting the old name. |
| `CONSUL_KEY` / `CONSUL_TOKEN` | `overlays/<env>/consul-patch.yaml` | Wrong key loads empty/dev config in prod! |
| `images[].newTag` | `overlays/<env>/kustomization.yaml` | Owned by Image Updater—manual edits get overwritten on next CI build. |
| `ApisixRoute` hosts / paths | `base/apisixroute.yaml` + JSON6902 | Controls public URL exposure (`paloma.example` vs `dev.paloma.example`). |
| `nodePort` | `base/service.yaml` | Must be globally unique (`30000–32767`) across the whole cluster. |
| `$patch: delete` | `overlays/<env>/delete-*.yaml` | Removes resource from render → ArgoCD `prune` deletes it live. |

---

## 9. Troubleshooting Common Problems

### Scenario 1: Consumer Restarts Every ~60s With `/healthz` 503
1. **Gather**: `k get po -n mart-app | grep sales-profit` → climbing restarts. `k logs <pod> -n mart-app --previous` → `"consumer NewSalesProfitConsumer disabled"`. `k describe po ... | grep -A 15 Events:` → `Liveness probe failed: 503`.
2. **Hypothesis**: Newer image retired that consumer (replaced by gRPC), so health returns 503 and liveness keeps killing it.
3. **Fix in Git**: Add `delete-consumer-sales-profit.yaml` with `$patch: delete` to the production overlay and push.

### Scenario 2: APISIX Returns 503 While Pods Show `1/1 Running`
1. **Gather**: `k describe svc mart-pay-beta-provider -n mart-app | grep -E 'TargetPort|Endpoints'` → `TargetPort: 80/TCP`, while container listens on `8080`.
2. **Fix in Git**: Update `targetPort: 8080` in `base/service.yaml` → render (`k kustomize`) → push.

### Scenario 3: New Service / New File Added to `base/` Never Deploys
1. **Cause A**: Forgot to list the new `.yaml` file under `resources:` in `base/kustomization.yaml`.
2. **Cause B**: Forgot to add a new `.app.yaml` file inside `argocd/environments/production/apps/kustomization.yaml`.
3. **Test**: Run `k kustomize service/<svc>/overlays/production | grep '^  name:'`—if your object is missing from the render, Kustomize never loaded it!

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) |
| :--- | :--- |
| `ComparisonError` in ArgoCD Application | Render locally with `k kustomize` — syntax or JSON6902 patch error |
| `field is immutable` on sync | `selector.matchLabels` changed in base or via `commonLabels` |
| Strategic patch "does nothing" | `metadata.name`, `namespace`, or container `name` mismatch vs `base/` |
| Consumer crash: `exec: "--consumer": not found` | Missing `command: ["./main"]` alongside `args:` |
| `ImagePullBackOff` | `gitlab-regcred` missing in namespace, or tag does not exist in registry |
| APISIX `404` | Host/path mismatch in `ApisixRoute`, or wrong `proxy-rewrite` regex |
| APISIX `401` Persian JSON | Forward-auth active — valid behavior when Authorization header is missing/expired |
| Two services collide on `nodePort` | Duplicate port in `base/service.yaml` (`grep -rn nodePort service/`) |

---

## 9a. AI → Human Translator

### 9a.1 Reading a Service Directory in a `for` Loop
**AI command (for reading, not typing):**
```bash
for f in service/pay-beta-provider/base/*.yaml; do echo "=== $f"; cat "$f"; done; echo; ls service/pay-beta-provider/overlays/*; echo; git show --stat HEAD; git show HEAD | head -150; echo; git branch -a --contains HEAD; git log --oneline -3 origin/develop 2>/dev/null
```
**Human version (inspect structure, then read the merged render!):**
1. Enter service folder and list base + overlays:
   ```bash
   cd ~/manifests/service/pay-beta-provider
   ```
   ```bash
   ls base overlays/*
   ```
2. Render the live production result directly:
   ```bash
   k kustomize overlays/production
   ```

### 9a.2 Rendering While Filtering Out Tokens
**AI command (for reading, not typing):**
```bash
cd /home/you/manifests; kubectl kustomize service/pay-nova/overlays/sandbox 2>&1 | grep -v -iE 'password|secret|token' ; echo ----; cat argocd/environments/lab/apps/sandbox-mart-pay-nova-provider.app.yaml
```
**Human version (2 clean steps):**
```bash
k kustomize ~/manifests/service/pay-nova/overlays/sandbox | grep -v -i token
```
```bash
cat ~/manifests/argocd/environments/lab/apps/sandbox-mart-pay-nova-provider.app.yaml
```

### 9a.3 Listing All Sandbox & Production Apps + Paths
**AI command (for reading, not typing):**
```bash
cd /home/you/manifests; echo "=== sandbox apps ==="; ls argocd/environments/sandbox/apps/ 2>&1; echo; echo "=== production apps ==="; ls argocd/environments/production/apps/ 2>&1; echo; echo "=== targetRevisions sandbox ==="; grep -rn "targetRevision\|repoURL\|path:" argocd/environments/sandbox/ 2>&1 | head -80
```
**Human version:**
```bash
ls ~/manifests/argocd/environments/*/apps/
```
```bash
grep -rn 'path:' ~/manifests/argocd/environments/sandbox/apps/
```

### 9a.4 Stash-Render-Pop One-Liner for "Byte-Identical" Check
**AI command (for reading, not typing):**
```bash
git stash -u -q && kubectl kustomize ... > before.yaml; git stash pop -q && ...
```
**Human version**: Follow §6.3 (render `/tmp/before.yaml` before editing, edit, render `/tmp/after.yaml`, run `diff`), or use the 5 numbered stash steps in Lesson 0016 §6.7.

---

## 10. Key Callouts & Exam Alerts

### ⚠️ Exam Alert (CKA / CKAD)
* `spec.selector.matchLabels` **must** match `template.metadata.labels` and is **immutable** on Deployments.
* `command` overrides Dockerfile `ENTRYPOINT`; `args` overrides Dockerfile `CMD`. Setting `args` without `command` on an image that only used `CMD ["./main"]` executes the first arg as the binary!
* Readiness failures only remove the Pod from Service `EndpointSlices`; liveness failures restart the container.
* `k kustomize DIR` equals `kustomize build DIR`; `k apply -k DIR` builds and applies in one step.
* `autoscaling/v2` (GA K8s v1.23+) is the current HPA API—`v2beta1`/`v2beta2` were removed in K8s v1.25–1.26.

### 🧠 Retrieval Practice
1. Walk through the 7 steps from `git push` in `~/banking` to a running Pod in `mart-app`. Which tool writes back to `~/manifests`?
2. Why do `mart-banking-consumer-*` Deployments require `command: ["./main"]` alongside `args:`?
3. Why does `overlays/sandbox` use a JSON6902 patch instead of a strategic merge patch to swap `paloma.example` for `dev.paloma.example` on `ApisixRoute`?

### ⚡ Common Mistake
* Hand-editing `newTag:` in `overlays/production/kustomization.yaml`—Image Updater overwrites it on the next build.
* Adding a YAML file to `base/` without listing it under `resources:` in `base/kustomization.yaml` (silently ignored!).
* Adding a new consumer in `base/` without adding its Consul patch in `overlays/production/` → runs in prod with the dev `CONSUL_KEY`!
* Changing `base/service.yaml` ports without re-rendering `overlays/blue-production/` → `nodePort` left on a `ClusterIP` Service breaks ArgoCD sync!

### 📋 Key Concept
* **The render is the truth.** `k kustomize overlays/<env>` shows the exact YAML ArgoCD will apply. Always **render → diff → push → verify**—never push unrendered manifest edits.

### 💡 Pro Tip
* Keep a short `# why` comment inside every patch and `$patch: delete` stub (`# Replaced by gRPC CommissionService...`)—it is priceless context for the next on-call engineer at 3 a.m.
* Run `kustomize edit fix` (or replace `patchesStrategicMerge:` with `patches: - path:`) once per overlay to eliminate Kustomize v5 deprecation warnings, confirming before/after renders are byte-identical.

### 🔬 Hands-On Exercise (Local, 100% Read-Only)
1. Render production `mart-banking` and count objects:
   ```bash
   k kustomize ~/manifests/service/banking/overlays/production > /tmp/bank-prod.yaml
   ```
   ```bash
   grep -c '^kind:' /tmp/bank-prod.yaml
   ```
2. Render sandbox `mart-banking` and compare object names:
   ```bash
   k kustomize ~/manifests/service/banking/overlays/sandbox > /tmp/bank-sandbox.yaml
   ```
   ```bash
   grep -E '^kind:|^  name:' /tmp/bank-sandbox.yaml
   ```
3. Check the sandbox host and single-node rolling update settings:
   ```bash
   grep -A 2 hosts: /tmp/bank-sandbox.yaml
   ```
   ```bash
   grep -A 3 rollingUpdate /tmp/bank-sandbox.yaml
   ```
4. Render `blue-production` and verify prefixed names:
   ```bash
   k kustomize ~/manifests/service/banking/overlays/blue-production | grep '^  name:'
   ```

---

## 11. Cheat Sheet

| Goal | Human-Way Command / File |
| :--- | :--- |
| Render overlay safely | `k kustomize service/banking/overlays/production` |
| List objects in render | `k kustomize ... \| grep -E '^kind:\|^  name:'` |
| Check rendered images | `k kustomize ... \| grep image:` |
| Verify edits locally | Render `before.yaml` → edit → render `after.yaml` → `diff` |
| Preview against live cluster | `k diff -k service/banking/overlays/production` |
| Change shared across all envs | `service/<svc>/base/` |
| Single-env field override | `overlays/<env>/` (`patches: - path: ...`) |
| Remove base object in one env | `$patch: delete` stub |
| Edit CRD lists / indexed items | JSON6902 patch (`target:` + `op: replace/remove`) |
| Auto-restart Pods on config edit | `configMapGenerator` / `secretGenerator` |
| Image tag promotion | Managed by Image Updater (`allowTags` + `newest-build`) |
| Runtime app config change | Consul KV (`production/config/<svc>.yaml`) + `k rollout restart` |
| Add a brand-new service | `base` + `overlays` + `.app.yaml` + `apps/kustomization` + `ImageUpdater` + Consul + CI |
| Check ArgoCD & Pod status | `k get app -n argocd \| grep X` → `k get po -n mart-app \| grep X` |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check
1. Explain why `overlays/production` has `patches: - path:` (strategic merge) for Deployment resources/env, yet uses JSON6902 (`op: replace`) for `ApisixRoute` hosts.
2. What is the difference between `commonLabels` and `labels: includeSelectors: false` in Kustomize, and why can `commonLabels` break an existing Deployment on ArgoCD sync?
3. Explain how `configMapGenerator` causes a Deployment to perform a rolling update automatically when a ConfigMap value changes.

### B. Command Practice (Predict Before Running!)
Predict the outcome **before** checking the Answer Key:
1. You create `service/banking/base/pdb.yaml` and forget to add `- pdb.yaml` to `service/banking/base/kustomization.yaml`. You run `k kustomize service/banking/overlays/production | grep PodDisruptionBudget`. What prints?
2. You add a third port (`metrics`, `nodePort: 30199`) to `service/banking/base/service.yaml`, and push without checking `overlays/blue-production` (which converts `Service` to `ClusterIP` and only removes `/spec/ports/0/nodePort`). What happens when ArgoCD syncs `blue-production`?

### C. YAML / API Reading
Inspect this manifest snippet:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mart-ledger-consumer
spec:
  template:
    spec:
      containers:
        - name: mart-ledger-consumer
          image: git.paloma.example:5050/mart/ledger:latest-a1b2c3d4
          args: ["--consumer", "LedgerSyncConsumer"]
```
*(Assume the Dockerfile has `CMD ["./main"]` and NO `ENTRYPOINT`.)*
1. What exact error happens when kubelet starts this container?
2. What single field must be added above `args:` so it works?

### D. Troubleshooting Scenario
**Symptom**: A developer merges a fix into `~/ledger-report` `develop` branch, GitLab CI pushes `develop-88f12aa0`, yet `mart-lab` (`sandbox`) never deploys it. `k logs deploy/argocd-image-updater-controller -n argocd | grep ledger` prints `no available image found`.
* **Hint 1**: Look at the `allowTags` regex and branch rules on `lab-mart-all` in `argocd/environments/lab/imageupdaters/mart-all.yaml`.
* **Hint 2**: Also check whether `sandbox-mart-ledger-report.app.yaml` was added to `apps/kustomization.yaml` and whether `imageName` matches the exact registry path pushed by CI!

### E. Practical Challenge
Design (without pushing to `main`) the 4 key Kustomize/GitOps files for a new service `mart-receipt` (HTTP `:8080`, `ClusterIP`, route `/receipt/*`, prod `2` replicas, sandbox `dev.paloma.example`):
1. `base/kustomization.yaml` listing `deployment.yaml`, `service.yaml`, `apisixroute.yaml`.
2. `overlays/production/kustomization.yaml` using `patches:` (not deprecated `patchesStrategicMerge:`).
3. A JSON6902 patch in `overlays/sandbox/kustomization.yaml` swapping `/spec/http/0/match/hosts` to `["dev.paloma.example"]`.
4. Verify your local render with `k kustomize` and count rendered `kind:` lines (`3`).

### F. Competency Checklist
Before completing the 0011–0019 series, confirm you can:
- [ ] Trace the full 7-step pipeline from `git push` in app code → CI → Registry → Image Updater → `~/manifests` → ArgoCD → running Pods.
- [ ] Explain every field in `Deployment`, `Service`, `HTTPRoute`/`ApisixRoute`, `ConfigMap`, `Secret`, `HPA` (`autoscaling/v2`), `Kustomization`, and `ImageUpdater`.
- [ ] Choose correctly between Strategic Merge Patch, `$patch: delete`, JSON6902, `configMapGenerator`, `components`, and `replacements`.
- [ ] Always run `k kustomize` → local `diff` → `k diff -k` before committing manifest edits.
- [ ] Onboard a new microservice safely using the 12-step checklist without forgetting `kustomization.yaml` registration.

---

### Multiple-Choice Assessment

#### Question 1
You add `deployment-consumer-report.yaml` inside `service/banking/base/` and push to `main`. Nothing new deploys and ArgoCD stays `Synced`. Why?
* A) ArgoCD needs a manual hard refresh
* B) The file is not listed under `resources:` in `base/kustomization.yaml`, so Kustomize excludes it from the render
* C) Consumers require a matching Service first
* D) Image Updater must commit a tag before Kustomize reads new files

#### Question 2
In `overlays/sandbox`, you want `mart-banking-route` (`ApisixRoute`) to serve `dev.paloma.example` instead of `paloma.example`. Which overlay approach is right?
* A) Copy a partial `apisixroute.yaml` using strategic merge patch
* B) A JSON6902 patch with `op: replace`, `path: /spec/http/0/match/hosts`, `value: [dev.paloma.example]`
* C) Change `paloma.example` to `dev.paloma.example` directly inside `base/apisixroute.yaml`
* D) Run `k edit apisixroute mart-banking-route -n mart-app` on `mart-lab`

#### Question 3
A new consumer Pod crashes immediately at startup with `exec: "--consumer": executable file not found in $PATH`. What is missing from its Deployment YAML?
* A) `imagePullSecrets`
* B) `command: ["./main"]` (without `command`, `args` replaced the image's `CMD ["./main"]`)
* C) A `readinessProbe`
* D) `CONSUL_TOKEN`

---

## Answer Key

### Section A — Knowledge Check
1. Strategic merge understands native Kubernetes list merge keys (like container `name:` or env `name:`), whereas CRDs (`ApisixRoute`) lack built-in strategic merge schemas—so strategic merge would replace the entire `http` array! JSON6902 surgically updates `/spec/http/0/match/hosts`.
2. `commonLabels` injects labels into `.spec.selector.matchLabels` too—which is **immutable** on existing Deployments and can break Services by matching consumer Pods. `labels:` with `includeSelectors: false` adds metadata labels safely without mutating selectors.
3. `configMapGenerator` appends a short hash of the file contents to the ConfigMap name (e.g., `banking-env-7k9f2m4x`) and updates Deployment references automatically. Because the ConfigMap name in the Pod template changes, the Deployment automatically rolls out new Pods!

### Section B — Command Practice
1. **Nothing!** Kustomize only loads files explicitly listed in `resources:` inside `kustomization.yaml`. Unlisted files in `base/` are completely ignored.
2. ArgoCD sync **fails** for `blue-production` with `spec.ports[2].nodePort: Forbidden: may not be used when type is 'ClusterIP'`—because the JSON6902 patch only removed index `0`'s `nodePort`, leaving index `2`'s `nodePort` attached to a `ClusterIP` Service!

### Section C — YAML / API Reading
1. `exec: "--consumer": executable file not found in $PATH`—because Kubernetes substituted `args` for Dockerfile `CMD`, treating `--consumer` as the executable binary.
2. Add `command: ["./main"]` directly above `args:`.

### Section D — Troubleshooting Scenario
* Check three things in order: (1) does the ImageUpdater CR's `imageName` match `git.paloma.example:5050/mart/ledger-report`? (2) does `allowTags` match `^develop-[0-9a-f]+$` (not `^latest-`)? (3) is `sandbox-mart-ledger-report.app.yaml` registered in `argocd/environments/lab/apps/kustomization.yaml`?

### Section E — Practical Challenge
1. `base/kustomization.yaml`: `resources: [deployment.yaml, service.yaml, apisixroute.yaml]`.
2. `overlays/production/kustomization.yaml`: `resources: [../../base]`, `images:`, `patches: - path: resources-patch.yaml`.
3. `overlays/sandbox/kustomization.yaml`: `target: {group: apisix.apache.org, version: v2, kind: ApisixRoute, name: mart-receipt-route}`, `patch: - op: replace / path: /spec/http/0/match/hosts / value: [dev.paloma.example]`.
4. `k kustomize service/mart-receipt/overlays/sandbox | grep -c '^kind:'` → prints `3`.

### Multiple-Choice Assessment Answers
* **Question 1 — Correct: B**
  * **Why B is right**: Kustomize ignores any file in `base/` not listed under `resources:`; since the rendered output didn't change, ArgoCD reports `Synced`.
  * **Why A is wrong**: A hard refresh still renders the exact same `base/kustomization.yaml`.
  * **Why C is wrong**: NATS consumers intentionally have no Service.
  * **Why D is wrong**: Image Updater only updates `newTag:` in `overlays/`; it never adds new base files.
* **Question 2 — Correct: B**
  * **Why B is right**: JSON6902 edits the exact list path inside the `ApisixRoute` CRD cleanly without wiping `backends` or `plugins`.
  * **Why A is wrong**: Strategic merge lacks schema rules for `ApisixRoute` and overwrites the entire `http:` list unless copied completely.
  * **Why C is wrong**: Mutates `paloma.example` in production too!
  * **Why D is wrong**: Reverted within ~3 minutes by ArgoCD `selfHeal`.
* **Question 3 — Correct: B**
  * **Why B is right**: Without `ENTRYPOINT` in the Dockerfile, providing only `args:` replaces `CMD ["./main"]`, causing the container runtime to try running `--consumer` as a command.
  * **Why A is wrong**: Registry auth errors cause `ImagePullBackOff` before container execution starts.
  * **Why C is wrong**: Readiness probes only run after the process starts listening.
  * **Why D is wrong**: Missing Consul tokens cause an application-level startup log error, not an OCI `exec: not found` failure.
