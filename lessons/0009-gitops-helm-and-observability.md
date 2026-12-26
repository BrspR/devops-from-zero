# Lesson 0009: Packaging (Helm & Kustomize), CI/CD, GitOps (ArgoCD) & Observability

---

## 1. What Is It?

**Helm** and **Kustomize** are tools that turn reusable templates or base files into clean Kubernetes **YAML** (Yet Another Markup Language) configuration files. **CI/CD** (Continuous Integration / Continuous Delivery) automates building, scanning, and shipping your code, while **GitOps** (Git-driven Operations) with **ArgoCD** keeps a Git repository as the single source of truth so the cluster always matches Git. **Observability** (metrics, logs, traces, and alerts) lets you see inside your running cluster and catch problems before customers complain.

* **Category**: Packaging, Delivery Automation, and Day-2 Operations (mostly third-party tools sitting on top of upstream Kubernetes).
* **Upstream vs. Third-Party**: Upstream Kubernetes itself only includes built-in Kustomize (`kubectl apply -k`), container log capture (`stdout`/`stderr` to `/var/log/pods`), **cAdvisor** (Container Advisor, built into `kubelet`), and the **Metrics Server** add-on (for `kubectl top` and autoscaling). **Helm**, **ArgoCD**, **Prometheus**, **Grafana**, **Alertmanager**, **Fluent Bit**, **Fluentd**, **Loki**, **OpenSearch**, **OpenTelemetry**, **SigNoz**, and **Telepresence** are third-party tools you install on top of Kubernetes.
* **Problem It Solves**:
  * Without **Helm** or **Kustomize**, you end up copy-pasting thousands of lines of YAML for every environment (dev, staging, prod), and one typo causes an outage.
  * Without **GitOps**, engineers run `kubectl edit` on live clusters, nobody knows what changed, and the next `kubectl apply` silently overwrites the fix.
  * Without **Observability**, faults hide for months. In our Paloma estate, VM clocks ran 2–3 minutes fast because the VMware ESXi hosts had no NTP (Network Time Protocol), and nobody knew because Alertmanager's only configured receiver was `"null"` (meaning alerts were silently thrown away).
* **Where It Is Used in Paloma**:
  * Every `mart-*` microservice (`mart-auth`, `mart-banking`, `mart-sales`, `mart-pay-connector`) lives in `~/manifests` using **Kustomize** bases and overlays, deployed by **ArgoCD**.
  * **APISIX** (our API gateway) is installed with **Helm** in the `apisix` namespace.
  * **SigNoz** (with OpenTelemetry Collector and ClickHouse) runs in the `signoz` namespace, alongside Prometheus and Alertmanager.
  * **Telepresence** runs in `ambassador` (prod) and `telepresence` (lab) for local testing against cluster services.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     THE RESTAURANT KITCHEN ANALOGY                      │
│                                                                         │
│ • Helm Chart + values.yaml    = A Meal Kit + Your Order Slip            │
│   (The kit recipe is fixed. Your slip says "4 portions, extra sauce".)  │
│                                                                         │
│ • Kustomize Base + Overlay    = A Standard Dish + Local Tweaks          │
│   (Same base recipe; lab gets mild spice, prod gets full security.)     │
│                                                                         │
│ • Git Repo (~/manifests)      = The Official Recipe Book                │
│   (If it is not written in the book, it does not exist.)                │
│                                                                         │
│ • ArgoCD                      = The Head Chef                           │
│   (Checks the plates every 3 minutes. If a plate differs from the book, │
│    selfHeal fixes it right away.)                                       │
│                                                                         │
│ • Observability (Metrics/Logs/Traces) = Thermometers, Logbook & Smoke   │
│   Alarm (Useless if the alarm bell is wired to "null" — nobody hears!)  │
└─────────────────────────────────────────────────────────────────────────┘
```

In plain words, think of this lesson as the factory line and dashboard of your cluster. Packaging tools (Helm and Kustomize) build the blueprints. CI/CD builds and tests the container images. ArgoCD delivers those blueprints continuously and keeps the cluster honest. Observability watches the running factory so you know the moment a machine overheats.

---

## 2. Why Do We Use It?

### Manual `kubectl` vs. Packaged GitOps + Observability

```
BEFORE (manual kubectl apply / edit + blind guessing):
1. Engineer runs "kubectl edit deploy/mart-banking" in prod.
   └── Change lives ONLY in etcd (cluster memory), not in Git.
2. Next week, a teammate runs "kubectl apply -f banking.yaml" from their laptop.
   └── The emergency fix is silently wiped out. Outage returns.
3. Users say "checkout is slow", but you only have "kubectl logs" on one Pod.
   └── You cannot tell if the slowness is APISIX, Go code, or Postgres.

AFTER (Helm/Kustomize + CI/CD + ArgoCD + Observability):
1. Developer pushes code ──> CI builds image, scans for CVEs, tags with commit SHA.
2. Image digest/tag lands in ~/manifests (Kustomize overlay or Helm values).
3. ArgoCD detects the Git commit ──> syncs cluster ──> Git log = full audit trail.
4. Someone runs "kubectl edit" by hand ──> ArgoCD selfHeal reverts it in seconds.
5. Metrics alert you when latency spikes; Traces pinpoint the slow SQL query;
   Structured Logs with a Correlation ID show the exact failed request.
```

### Key Benefits
1. **No duplicated YAML**: Kustomize overlays and Helm `values.yaml` files let you share 90% of a configuration across lab and production while keeping environment differences explicit.
2. **Full audit trail and drift protection**: Every production change has a Git commit author, timestamp, and review history. Drift (manual live changes) is spotted and fixed automatically.
3. **Packaged third-party software**: Helm lets you install complex stacks like APISIX, Prometheus, or SigNoz with one command and track every upgrade revision.
4. **Faster incident response**: Metrics tell you *what* is wrong, logs tell you *why*, and distributed traces tell you *where* across microservices.

### When Should You Avoid Each Tool?
* **Avoid Helm** for your own simple internal microservices when you do not need templating logic. Writing Go templates (`{{ .Values.foo }}`) for 15 small services adds complexity; Kustomize is cleaner.
* **Avoid Kustomize** when installing huge third-party apps (like APISIX or Prometheus Operator) that ship hundreds of interconnected objects configured by upstream charts. Use Helm for those.
* **Avoid ArgoCD `selfHeal`** during an active database restore or emergency live debugging. If `automated` sync is enabled, ArgoCD will fight your manual `kubectl scale --replicas=0` command. Disable the `automated` block cleanly first, do the work, update Git, and re-enable it.
* **Avoid heavy observability stacks on tiny nodes**: SigNoz with ClickHouse needs serious RAM and disk I/O (Input/Output). Running it with long retention on a 1-node lab at 90% memory pressure can starve your actual apps.

---

## 3. How Does It Work? (Architecture & Lifecycles)

### 3.1 Helm: Charts, Releases, Values, Hooks & Dependencies

A **Chart** is a folder (or `.tgz` archive) containing YAML templates and default settings. A **Release** is one live installation of that chart in a namespace (you can install the same chart twice under two release names). A **Repository** (or **OCI** — Open Container Initiative — registry) is a server storing packaged charts. Every `helm install` or `helm upgrade` creates a new **Revision** (`v1`, `v2`, `v3`), stored inside Kubernetes as a Secret named `sh.helm.release.v1.<release>.v<N>`.

#### Values Precedence (Who Wins?)
When Helm renders templates, it merges settings from lowest priority to highest priority:
1. Chart's default `values.yaml` (lowest priority)
2. Parent chart's `values.yaml` (if this is a subchart)
3. First `-f values-base.yaml` file passed on the command line
4. Later `-f values-prod.yaml` file passed on the command line (overrides earlier `-f` files)
5. `--set key=value` or `--set-string` on the command line (highest priority — wins over everything!)

#### Built-in Template Objects, Dependencies, Hooks & Tests
* **Built-in objects**: Inside `templates/*.yaml`, Helm exposes `.Values` (merged config from `values.yaml` + `-f` + `--set`), `.Release` (`Name`, `Namespace`, `Revision`, `IsInstall`, `IsUpgrade`), and `.Chart` (`Name`, `Version`, `AppVersion`).
* **Dependencies / Subcharts**: Listed in `Chart.yaml` under `dependencies:`. Running `helm dependency update` downloads `.tgz` subcharts into the `charts/` folder (for example, an app chart pulling in a Redis subchart).
* **Hooks**: Normal Kubernetes Jobs or Pods carrying an annotation like `helm.sh/hook: pre-upgrade` or `post-install`. Helm runs them at a specific moment in the release lifecycle (such as running a database migration Job before starting new app Pods).
* **Helm Tests**: Pods annotated with `helm.sh/hook: test`. When you run `helm test <release>`, Helm launches that Pod (such as a `curl` check against your Service) and passes if the Pod exits with code `0`.

```
                  HELM UPGRADE LIFECYCLE
  Chart Templates ──┐
  values.yaml     ──┼──> Helm Engine (Client) ──> Plain K8s YAML
  -f prod.yaml    ──┤                                  │
  --set tag=v2    ──┘                                  ▼
                                              Pre-Upgrade Hook (Job)
                                                       │ (success)
                                                       ▼
                                            Apply YAML to API Server
                                                       │
                                                       ▼
                                          Save Secret: sh.helm.release.v1.<rel>.vN
```

```mermaid
flowchart LR
    C["Chart Templates and Chart.yaml"] --> Engine["Helm Template Engine"]
    V1["Default values.yaml"] --> Engine
    V2["Override -f prod-values.yaml"] --> Engine
    V3["CLI --set flags (Highest Priority)"] --> Engine
    Engine -->|"Renders Plain YAML"| Hook["Pre-Upgrade Hook Job"]
    Hook -->|"Exits 0"| Apply["Apply to Kubernetes API"]
    Apply --> Secret["Store Revision Secret vN"]
```

**Diagram Explanation**: Helm renders templates on your laptop (or inside ArgoCD's `repo-server`). It merges `values.yaml`, `-f` files, and `--set` flags into plain Kubernetes YAML, runs any `pre-upgrade` hook Job first, applies the objects to the Kubernetes API server, and records the release snapshot in a `sh.helm.release.v1.*` Secret so `helm history` and `helm rollback` work later.

> [!WARNING]
> **Silent Ignored Keys**: If you put a key in `values.yaml` that the chart's `templates/` never read, Helm does **not** warn you—it silently ignores it. For example, APISIX chart `2.14.1` hardcoded `real_ip_header` inside `templates/configmap.yaml`, so no value key could change it until chart `2.17.0` added `apisix.nginx.http.realIpHeader`. Always inspect rendered output with `helm template` before trusting a values change.

---

### 3.2 Kustomize: Bases, Overlays, Generators, Components & Replacements

**Kustomize** takes **plain, valid Kubernetes YAML** (no `{{ }}` template syntax!) and modifies it cleanly for each environment. It has been built directly into `kubectl` (`kubectl apply -k` and `kubectl kustomize`) since Kubernetes v1.14.

* **Base**: Shared YAML files (for example, `service/banking/base/deployment.yaml` and `service.yaml`) used by every environment.
* **Overlay**: Environment-specific folder (for example, `service/banking/overlays/sandbox` or `overlays/prod`) that points back to `../../base` and applies small differences (replica count, CPU limits, image tag, ingress host).
* **Strategic Merge Patch vs. JSON 6902 Patch**:
  * **Strategic Merge Patch** looks like a partial Kubernetes YAML object. You only write the fields you want to change (e.g., `replicas: 3`), and Kustomize merges it smartly by Kubernetes key (like matching container `name: banking`).
  * **JSON 6902 Patch** is a precise list of `op` (`replace`, `add`, `remove`), `path` (`/spec/template/spec/containers/0/image`), and `value`. Use JSON patches when deleting a specific list item by index or editing **CRDs** (CustomResourceDefinitions) that lack strategic merge metadata.
  * *Version Note (K8s v1.27–v1.32)*: Built-in Kustomize upgraded to v5+, where old `patchesStrategicMerge` and `patchesJson6902` fields are deprecated in favor of the single unified `patches:` list!
* **`configMapGenerator` and `secretGenerator`**: Instead of writing a static `ConfigMap`, you let Kustomize generate it from key-value pairs or `.env` files. Kustomize appends a **content hash** to the name (e.g., `banking-config-7f9c2b8d4m`) and automatically updates every Deployment reference! When the config changes, the generated name changes, which forces Kubernetes to perform a rolling restart of Pods—solving the classic bug where editing a ConfigMap leaves old Pods running stale settings.
* **`components`**: Reusable partial features (like "add an OpenTelemetry sidecar" or "add a PodDisruptionBudget") that overlays can opt into without duplicating patches.
* **`replacements`**: The modern replacement for deprecated `vars`. It copies a value from one Kubernetes object field (like a ConfigMap name or Service host) into another object field cleanly.

```
~/manifests/
└── service/
    └── banking/
        ├── base/
        │   ├── kustomization.yaml    (lists deployment.yaml, service.yaml)
        │   ├── deployment.yaml
        │   └── service.yaml
        └── overlays/
            ├── sandbox/
            │   ├── kustomization.yaml  (base + 1 replica + develop tag + ConfigMap)
            │   └── patch-resources.yaml
            └── prod/
                ├── kustomization.yaml  (base + 3 replicas + prod tag + PDB component)
                └── patch-resources.yaml
```

```mermaid
flowchart TD
    Base["Base Manifests (Deployment and Service)"] --> OverlayLab["Overlay: sandbox (develop tag, 1 replica)"]
    Base --> OverlayProd["Overlay: prod (release tag, 3 replicas)"]
    Gen["configMapGenerator (adds content hash)"] --> OverlayProd
    Comp["Component: PDB and AntiAffinity"] --> OverlayProd
    OverlayLab --> OutLab["kubectl apply -k overlays/sandbox"]
    OverlayProd --> OutProd["kubectl apply -k overlays/prod"]
```

**Diagram Explanation**: Both `sandbox` and `prod` overlays read the exact same `base/` files so you never copy-paste the core Deployment or Service. Each overlay layers on its own replica count, resource limits, generated ConfigMaps with hashed names, and optional shared components before Kustomize outputs pure Kubernetes YAML.

---

### 3.3 CI/CD Pipeline Flow: From Source Commit to Running Pod

Understanding **CI vs. CD** stops people from mixing up responsibilities:
* **CI (Continuous Integration)**: Runs when developers push code. It compiles code, runs unit tests, builds a container image, scans it for **CVEs** (Common Vulnerabilities and Exposures, e.g. with Trivy), and pushes the image to a container registry (`git.paloma.example:5050`) with an **immutable tag or digest** (like `develop-3f2a9c1` or `@sha256:9b3c...`—never mutable `:latest` alone!).
* **CD (Continuous Delivery / Deployment)**: Runs after the image exists. It updates the manifest repository (`~/manifests`), promotes changes from `sandbox` to `prod`, syncs the cluster, and verifies health probes.

```
[Developer Git Push] ──> [CI Runner: Build + Test + Trivy Scan]
                                │
                                ▼
                    [Push Immutable Image Tag]
                    (e.g. git.paloma.example:5050/mart/banking:develop-3f2a9c1)
                                │
                                ▼
             [CD Step: ArgoCD Image Updater / Pipeline MR]
             (Updates image tag in ~/manifests/service/banking/overlays/sandbox)
                                │
                                ▼
             [ArgoCD Syncs Cluster ──> RollingUpdate ──> Readiness Probe OK]
```

**Supply-Chain & Secrets Rule in CI/CD**: Never bake database passwords or registry tokens into Dockerfiles or commit raw Kubernetes `Secret` YAML into Git. Store CI secrets in protected GitLab CI variables, and deliver cluster secrets via encrypted or external secret managers (such as **External Secrets Operator** reading Vault/Consul, **SealedSecrets**, or **SOPS**).

---

### 3.4 GitOps & ArgoCD Architecture

**ArgoCD** is a Kubernetes controller running inside your cluster (in the `argocd` namespace) that continuously watches Git and reconciles live objects.

```
          git.paloma.example (mart/manifests, branch develop / main)
                   ▲
                   │ git fetch (every ~180s, or instant webhook)
┌──────────────────┴────────────────────────────────────────────────────┐
│ namespace: argocd                                                     │
│                                                                       │
│  argocd-repo-server ──> clones Git, runs kustomize / helm template    │
│         │               (produces DESIRED YAML, cached in Redis)      │
│         ▼                                                             │
│  argocd-application-controller (StatefulSet)                          │
│    • Compares DESIRED YAML vs. LIVE cluster state ──> Sync Status     │
│    • Evaluates pod/deployment readiness          ──> Health Status    │
│    • automated: applies Git commits automatically                     │
│    • selfHeal:  reverts live kubectl edits back to Git                │
│    • prune:     deletes live objects removed from Git                 │
│                                                                       │
│  argocd-server ──> Web UI + gRPC/REST API (used by argocd CLI)        │
│  argocd-image-updater-controller ──> watches registry, commits tags   │
└───────────────────────────────┬───────────────────────────────────────┘
                                │ applies changes to K8s API Server
                                ▼
                  mart-app, apisix, minio, signoz ...
```

```mermaid
sequenceDiagram
    participant Reg as "Container Registry"
    participant IU as "Image Updater"
    participant Git as "Git Repo (mart/manifests)"
    participant Repo as "argocd-repo-server"
    participant Ctrl as "argocd-application-controller"
    participant K8s as "Kubernetes API Server"

    Reg->>IU: "New tag develop-3f2a9c1 pushed"
    IU->>Git: "Commits newTag into kustomization.yaml"
    Ctrl->>Repo: "Request rendered manifests for develop"
    Repo->>Git: "git fetch latest commit"
    Repo-->>Ctrl: "Returns Desired YAML"
    Ctrl->>K8s: "Reads Live objects and compares"
    Ctrl-->>Ctrl: "Detects OutOfSync"
    Ctrl->>K8s: "Applies new Deployment spec (if automated)"
    K8s-->>Ctrl: "Pods become Ready -> Synced and Healthy"
```

**Diagram Explanation**: Notice the strict separation of duties. ArgoCD Image Updater does not patch Pods directly—it commits the new tag into Git (`mart/manifests`). Next, `argocd-repo-server` clones Git and renders Kustomize/Helm into desired YAML. Finally, `argocd-application-controller` compares desired YAML against live cluster objects and applies the difference.

#### Critical ArgoCD Concepts You Must Master
1. **`Application` vs. `ApplicationSet` vs. `AppProject`**:
   * **`Application`**: Links one Git repo/path to one target cluster/namespace.
   * **`ApplicationSet`**: A template generator (using List, Git directory, or Cluster generators) that automatically stamps out dozens of `Application` objects (e.g., one per microservice folder).
   * **`AppProject`**: A security fence around Applications. It restricts *which* Git repos an app can pull from (`sourceRepos`), *which* clusters/namespaces it can deploy to (`destinations`), and *which* cluster-scoped resources (like `ClusterRole`) are allowed.
2. **Synced vs. Healthy (Crucial Distinction!)**:
   * **Sync Status** (`Synced`, `OutOfSync`, `Unknown`) only compares **YAML text**: Does the cluster's object specification match Git's rendered YAML? `Unknown` means ArgoCD could not even render Git (e.g., deleted branch or bad Kustomize syntax).
   * **Health Status** (`Healthy`, `Progressing`, `Degraded`, `Suspended`, `Missing`) looks at **runtime behavior**: Are the Pods actually `Ready`? `Missing` means a resource defined in Git does not exist yet in the cluster.
   * **Why `Synced` does NOT mean `Healthy`**: You push a Deployment YAML with a typo in the container image name (`nginxx:1.25`). ArgoCD applies the YAML cleanly, so Sync Status = **`Synced`**. Meanwhile, the Pod fails with `ImagePullBackOff`, so Health Status = **`Degraded`**!
   * **Why `Healthy` does NOT mean working for users**: Suppose a Pod starts and passes a simple TCP port `8080` readiness probe (`Healthy`), AND matches Git (`Synced`), yet an expired third-party API key causes every `/checkout` HTTP request to return `500 Internal Server Error` to customers! Always verify real business endpoints and observability metrics.
3. **`automated`, `selfHeal`, and `prune` are separate switches**:
   * `automated` present = ArgoCD auto-syncs whenever **Git changes**.
   * `selfHeal: true` = ArgoCD auto-syncs whenever **someone edits the cluster live**.
   * `prune: true` = ArgoCD deletes objects in the cluster when their YAML is **deleted from Git**.
   * *Remember*: Setting `selfHeal: false` alone does **not** freeze an app! If `automated` is still present, any new commit from Image Updater will still trigger a sync and overwrite your manual replica count. To freeze an app safely, remove the whole `automated` block.
4. **Sync Waves, Hooks & App of Apps**:
   * **Sync Waves** (`argocd.argoproj.io/sync-wave: "-1"`, `"0"`, `"1"`): Lower numbers apply and become healthy first (e.g., wave `-1` for Namespace/CRDs, `0` for Database, `1` for App).
   * **Resource Hooks** (`PreSync`, `Sync`, `PostSync`, `SyncFail`): Run Jobs (like DB schema migrations) before or after a sync.
   * **App of Apps**: One parent `Application` pointing to a folder of child `Application` YAML files. Beware: if the parent App has `selfHeal: true` and you manually turn off `automated` on a child App, the parent will turn it right back on!

---

### 3.5 Observability Architecture (Metrics, Logs, Traces & Alerts)

Observability has **three pillars**, and each answers a different question:
1. **Metrics** (numbers over time, e.g., CPU %, HTTP 5xx rate, pod restarts): Tells you **something is wrong** and powers alerts.
2. **Logs** (timestamped text or **JSON** — JavaScript Object Notation — events from apps): Tells you **why** a specific error happened (stack traces, failed SQL error codes).
3. **Traces** (timing a single request across multiple microservices): Tells you **where** time was spent across APISIX -> `mart-auth` -> `mart-banking` -> `store-pg`.

#### Metrics: Upstream Metrics Server vs. Prometheus Stack
* **Upstream `metrics-server`**: Lightweight in-memory collector that queries each node's `kubelet` Summary API to power `kubectl top nodes`, `kubectl top pods`, and **HPA** (HorizontalPodAutoscaler). It stores **no history** and **cannot fire alerts**.
* **Third-Party Prometheus Ecosystem**:
  * **Prometheus**: Pull-based time-series database. It discovers targets in Kubernetes and scrapes HTTP `/metrics` endpoints every 15–30 seconds.
  * **Prometheus Operator (`ServiceMonitor` & `PodMonitor` CRDs)**: Instead of editing one huge `prometheus.yml` file by hand, you create a `ServiceMonitor` YAML next to your app, and the Operator updates Prometheus automatically.
  * **Three key metric sources**:
    1. **`cAdvisor`** (built into upstream `kubelet`): Measures per-container CPU throttling, memory working set, and disk I/O.
    2. **`node-exporter`** (DaemonSet on every node): Measures Linux OS hardware stats—host disk space, network drops, CPU load, and **clock skew** (`node_time_seconds`).
    3. **`kube-state-metrics`** (Deployment): Watches the Kubernetes API and turns object state into metrics—how many Pods are `Pending`, Deployment desired vs. available replicas, or PVC status.
  * **Recording Rules & Alert Rules**: Recording rules pre-calculate heavy **PromQL** (Prometheus Query Language) queries so Grafana dashboards load fast. Alert rules check thresholds (e.g., `NodeClockSkewDetected` or `KubePodCrashLooping`) and send firing alerts to **Alertmanager**.
  * **Alertmanager**: Deduplicates, groups, silences, and routes alerts to Slack, Telegram, email, or a webhook. **If Alertmanager only routes to `"null"`, every alert disappears silently.** To reduce alert noise, alert on **symptoms** (high 5xx error budget burn, disk filling within 4 hours) rather than noisy CPU spikes, and set sensible `for:` durations (e.g., `for: 5m`).

#### Logging: From `stdout` to Centralized Search
* **Upstream Kubernetes**: Containers write logs to **`stdout` and `stderr`** (standard output and standard error—never inside private files in the container unless using a sidecar!). The container runtime (`containerd`) + `kubelet` writes those lines to the host disk under `/var/log/pods/<namespace>_<pod>_<uid>/` and rotates them (configured via kubelet `containerLogMaxSize` and `containerLogMaxFiles`) so logs do not fill the node disk.
* **Third-Party Centralized Pipeline**: Because Pod logs vanish when a Pod is deleted or rescheduled, a DaemonSet agent (**Fluent Bit**—lightweight C binary—or **Fluentd**) tails `/var/log/pods` on every node, parses JSON fields, attaches Kubernetes metadata (pod name, namespace, labels), and ships them to **Grafana Loki** (label-indexed, lightweight), **OpenSearch/Elasticsearch** (full-text search), or **SigNoz ClickHouse**.
* **Structured Logs, Correlation IDs & Sensitive-Data Risks**: Print **JSON logs** with a **`correlation_id`** (or `trace_id`) on every log line so you can filter all services for one user transaction. **Security Warning**: Never log passwords, **JWTs** (JSON Web Tokens), bank card numbers, or `Authorization` headers; redact them before logging, and enforce strict log retention so sensitive data does not linger forever.

#### Distributed Tracing: OpenTelemetry & SigNoz
```
  App Pods (OTel SDK) ──OTLP gRPC 4317 / HTTP 4318──> OTel Collector ──> ClickHouse ──> SigNoz UI
  (injects traceparent header)                      (receive->process->export)   (TTL drops old rows)

  Node Exporter / cAdvisor / kube-state-metrics ──> Prometheus ──> Alertmanager ──> Webhook / Chat
                                                    (scrape)       (route/group)   ("null" = silent drop!)
```

```mermaid
flowchart LR
    Client["User Request"] -->|"HTTP"| Gateway["APISIX (creates traceparent)"]
    Gateway -->|"Injects traceparent header"| Auth["mart-auth Pod"]
    Auth -->|"Propagates traceparent"| Bank["mart-banking Pod"]
    Auth -->|"OTLP 4317"| Col["OTel Collector"]
    Bank -->|"OTLP 4317"| Col
    Col -->|"Batch Export"| CH["ClickHouse DB (with TTL)"]
    CH --> UI["SigNoz UI (Traces and Logs)"]
```

**Diagram Explanation**: **Trace context propagation** works like a relay baton. APISIX creates a **W3C** `traceparent` HTTP header containing a unique `trace_id` and passes it to `mart-auth`, which passes the same `trace_id` to `mart-banking`. Each service exports its timing span over **OTLP** (OpenTelemetry Protocol) on port `4317` (**gRPC**) or `4318` (HTTP) to the **OTel Collector**. The Collector limits memory, adds `deployment.environment` tags, batches spans, and writes them to **ClickHouse** (or Jaeger/Tempo). ClickHouse **TTL** (Time-To-Live) rules automatically delete old rows so the disk does not fill up.

#### Telepresence (Local Debugging Bridge)
**Telepresence** injects a `traffic-agent` sidecar into one cluster Pod and connects your laptop's virtual **TUN** (network tunnel) interface (`tel0`) through a cluster `traffic-manager` Pod. Requests sent to `mart-auth` inside the cluster flow down to your laptop's `localhost:8080` so you can debug code in your IDE against live cluster dependencies without building and pushing an image.

---

## 4. Decision Tree

```
You need to package, deploy, change, or observe something in Kubernetes:
│
├── 1. PACKAGING: How should I package these manifests?
│   ├── Third-party software (APISIX, Prometheus, SigNoz, Cert-Manager)?
│   │   └── Use HELM with a version-controlled "-f values.yaml" file in Git.
│   └── Your own microservices (mart-auth, mart-banking, mart-sales)?
│       └── Use KUSTOMIZE (base + sandbox/prod overlays) in ~/manifests.
│
├── 2. DEPLOYMENT: How do I change a running workload?
│   ├── Managed by ArgoCD?
│   │   ├── Normal change ──> Edit ~/manifests (develop for lab, main for prod) & merge.
│   │   └── Emergency live fix needed RIGHT NOW?
│   │       ├── Step A: Save current spec.syncPolicy.automated first.
│   │       ├── Step B: Remove automated block (and check parent App of Apps!).
│   │       └── Step C: Apply live fix ──> commit same fix to Git ──> restore automated.
│   ├── Managed by Helm (e.g., APISIX)?
│   │   ├── Values file in Git is complete? ──> "helm upgrade -f values.yaml"
│   │   └── Values missing from Git? ──> run "helm get values" first, save to Git, then -f.
│   └── Live-applied (not in ArgoCD, e.g., lab store-pg)? ──> "kubectl apply/patch" & document.
│
├── 3. TESTING CODE LOCALLY: Need live DB/NATS without a full CI push?
│   └── Use Telepresence intercept (always name port: "--port 8080:http" or "50051:grpc").
│
└── 4. OBSERVABILITY: What signal should I check first?
    ├── "Is CPU/RAM high or are 5xx errors spiking across the cluster?" ──> METRICS (Prometheus/Grafana)
    ├── "Which microservice in the chain added 3 seconds of latency?" ──> TRACES (SigNoz/OTel)
    └── "What exact exception or SQL error caused this 500?"          ──> LOGS (Loki/SigNoz/kubectl logs)
```

---

## 5. Tradeoff Analysis

### 5.1 Helm vs. Kustomize

| Dimension | Helm | Kustomize |
| :--- | :--- | :--- |
| **What it does** | Renders Go templates (`{{ .Values.x }}`) into YAML and tracks release revisions in cluster Secrets. | Patches and overlays plain valid YAML manifests without template variables. |
| **How it works** | Client merges chart templates + `values.yaml` + `-f` + `--set`, applies hooks, stores `sh.helm.release.v1.*`. | Reads `kustomization.yaml`, merges `base/` + `overlays/` + `patches:` + generators into plain YAML. |
| **Advantages** | Huge ecosystem of ready-made third-party charts; built-in release history, rollback, hooks, and tests. | Built into `kubectl apply -k`; no learning Go template syntax; every file is valid Kubernetes YAML; easy to read diffs. |
| **Disadvantages** | Complex templates are hard to debug; silent ignored keys if a value name has a typo; `--reuse-values` traps. | No built-in release revision history or lifecycle hooks (relies on ArgoCD/Git for history). |
| **Operational Complexity** | Medium–High when writing custom charts; Low when consuming official charts. | Low–Medium; very predictable output. |
| **Security Implications** | Charts may execute pre/post hooks or pull subcharts from untrusted repos; always inspect rendered output with `helm template`. | Output is static and transparent; `secretGenerator` hashes help rotations, though raw secrets still must not sit unencrypted in Git. |
| **Best Use Cases** | Installing and upgrading third-party infrastructure (APISIX, Prometheus, Cert-Manager, SigNoz). | Managing your own internal applications (`mart-auth`, `mart-banking`) across dev/staging/prod overlays. |
| **Paloma Choice & Why** | **APISIX & SigNoz**: We consume upstream charts with pinned `--version` and Git-stored `-f` values files. | **`mart-app` services**: All 14 microservices share clean bases and small overlays in `~/manifests`. |

### 5.2 ArgoCD `automated` (`prune` + `selfHeal`) vs. Manual Sync

| Dimension | `automated: {prune: true, selfHeal: true}` | Manual Sync (`automated` omitted) |
| :--- | :--- | :--- |
| **What it does** | Automatically syncs Git commits, reverts live `kubectl` drift, and deletes objects removed from Git. | Shows `OutOfSync` diff in UI/CLI and waits for an engineer to click Sync or run `argocd app sync`. |
| **Advantages** | Zero configuration drift; instant deployments on merge; guarantees Git equals Cluster. | Human safety gate before prod changes; emergency live `kubectl scale` edits stay intact. |
| **Disadvantages** | A broken Git path with `prune: true` can delete live Services/Deployments; fights emergency live fixes. | Drift can accumulate if nobody syncs; requires human action for every release. |
| **Security Implications** | Anyone with Git merge rights effectively deploys to the cluster—enforce branch protection and MR approvals! | Two-person control possible (one merges MR, ops triggers sync during maintenance window). |
| **Paloma Choice & Why** | **Lab (`develop`)** and stable stateless prod apps for speed and zero drift. | Sensitive prod maintenance windows, or paused temporarily by removing `automated` during `pg-sync`. |

### 5.3 Upstream Metrics Server vs. Prometheus Stack (and Logging Backends)

| Tool / Option | Role & How It Works | Advantages | Disadvantages & Limits | When to Choose |
| :--- | :--- | :--- | :--- | :--- |
| **Metrics Server** (Upstream) | Queries kubelet Summary API in memory; exposes `metrics.k8s.io`. | Tiny footprint; required for `kubectl top` and HPA. | No historical storage, no dashboards, no alerting. | Every cluster (baseline requirement). |
| **Prometheus + Grafana + Alertmanager** | Pull-scrapes `/metrics` every 15–30s; PromQL queries; routes alerts. | Rich PromQL queries, long history, flexible alerting, industry standard. | Needs disk/RAM sizing; high-cardinality labels can blow up memory. | Production monitoring, **SLOs** (Service Level Objectives), and real alerting. |
| **Fluent Bit + Loki** | Fluent Bit tails `/var/log/pods`; Loki indexes only metadata labels, not full text. | Very low RAM/storage footprint compared to OpenSearch; pairs nicely with Grafana. | Slow if you search unindexed regexes over huge time ranges. | Cost-efficient Kubernetes log aggregation. |
| **Fluentd + OpenSearch / ClickHouse (SigNoz)** | Full-text indexing (OpenSearch) or columnar analytics (ClickHouse). | Fast arbitrary text search and rich trace+log correlation (SigNoz). | Heavy CPU/RAM/disk usage; requires strict TTL retention policies. | Deep trace+log correlation and full-text search when cluster resources allow. |

---

## 6. Command Deep Dive (Human-Way, Daily-First)

> **Human-Way Rule**: Every command below uses at most **one pipe** (usually `| grep`), **no `&&` chains**, **no loops**, **no `awk`**, **no `sed`**, and **no `$(...)`**. Read-only commands come first; mutating or dangerous commands are marked clearly. Always pass `KUBECONFIG=~/.kube/config3` (lab) or `KUBECONFIG=~/.kube/config2` (prod) and check which cluster you are targeting first!

### Key CLI Flags Reference

| Tool & Flag | What It Does | When You Use It |
| :--- | :--- | :--- |
| `argocd app list` | Shows Sync + Health status for every ArgoCD app. | Morning health check or after a merge. |
| `argocd app get <app> --refresh` | Forces ArgoCD to re-read Git right now (`--hard-refresh` clears cache). | After pushing a fix to Git instead of waiting 3 minutes. |
| `argocd app diff <app>` | Compares Git rendered YAML against live cluster objects. | Before syncing, to see exactly what will change. |
| `helm list -n <ns>` | Lists installed Helm releases, chart versions, and statuses. | Checking what version of APISIX or SigNoz is running. |
| `helm template <rel> <chart> -f <file>` | Renders final Kubernetes YAML locally without touching the cluster. | Verifying your `values.yaml` actually changes the output. |
| `helm upgrade -f <file> --wait --timeout 20m` | Upgrades using Git file as truth and waits up to 20m for Pods. | Upgrading slow-rolling HA apps like APISIX safely. |
| `kubectl apply -k <overlay-dir>` | Builds Kustomize overlay and applies resulting YAML. | Testing or applying a Kustomize environment directly. |
| `kubectl kustomize <overlay-dir>` | Renders Kustomize output to stdout without applying anything. | Reviewing final YAML before committing or applying. |

### 6.1 Stage 1 — Inspection & Discovery (Read-Only)

**Step 1: Verify which cluster your `kubectl` is touching (do this every session!)**
```bash
KUBECONFIG=~/.kube/config3 kubectl config view --minify | grep server
```
* **What you should see**: `server: https://198.51.100.23:6443` (lab) or `192.0.2.215:6443` (prod). Never trust just the context name because both files use `kubernetes-admin@kubernetes`.

**Step 2: Inspect ArgoCD Applications**
```bash
argocd app list
argocd app get sandbox-mart-auth
argocd app history sandbox-mart-auth
```
* **What you should see**:
  * `app list` prints columns `NAME  CLUSTER  NAMESPACE  PROJECT  STATUS  HEALTH  SYNCPOLICY`.
  * `app get` shows `Sync Status: Synced to develop (3f2a9c1)` and `Health Status: Healthy`.
  * `app history` lists deployment IDs, timestamps, and Git commit SHAs.
* **Verify**: Both `Synced` and `Healthy`. If `Unknown`, inspect `kubectl -n argocd describe app sandbox-mart-auth` and read the `Conditions` block.

**Step 3: Preview what a sync would change (and save `automated` state before touching an app)**
```bash
argocd app diff sandbox-mart-auth
KUBECONFIG=~/.kube/config3 kubectl -n argocd get application sandbox-mart-auth -o yaml | grep -A 4 automated
```
* **What you should see**: `argocd app diff` prints nothing when everything matches Git (exit code `0`). If there is drift, it prints a unified diff (`===== apps/Deployment mart-app/mart-auth ======`). The `grep -A 4 automated` shows the exact `prune` and `selfHeal` settings (`sandbox-mart-sales` has `selfHeal: false`, so never guess!).

> ### Advanced (optional): One-line table of all apps' automated policies
> If you want a compact table across all 15 apps at once instead of checking one app with `yaml | grep`, you can run:
> ```bash
> KUBECONFIG=~/.kube/config3 kubectl -n argocd get applications -o custom-columns=NAME:.metadata.name,REV:.spec.source.targetRevision,AUTO:.spec.syncPolicy.automated
> ```
> Normally `argocd app list` plus checking one app's YAML by eye is plenty and easier to remember under pressure.

**Step 4: Inspect Helm releases, values, and manifests (Read-Only)**
```bash
KUBECONFIG=~/.kube/config2 helm list -n apisix
KUBECONFIG=~/.kube/config2 helm history apisix -n apisix
KUBECONFIG=~/.kube/config2 helm get values apisix -n apisix
KUBECONFIG=~/.kube/config2 helm get manifest apisix -n apisix > live-apisix.yaml
```
* **What you should see**: `helm list` displays `apisix  apisix  16  ...  deployed  apisix-2.14.1  3.16.0`. `helm get values` shows only the custom overrides stored in the release Secret (add `--all` to see chart defaults merged in). `helm get manifest` saves the exact YAML currently applied to the cluster.

**Step 5: Inspect Kustomize rendered output without touching the cluster**
```bash
kubectl kustomize ~/manifests/service/banking/overlays/sandbox | grep -A 5 "image:"
```
* **What you should see**: The exact final container image line (and surrounding lines) that Kustomize produces for `sandbox`. Run `kubectl kustomize <dir>` without `grep` to inspect the full rendered manifests.

---

### 6.2 Stage 2 — Connectivity & Probing (Read-Only)

**Step 1: Verify ArgoCD login and Git branch existence**
```bash
argocd context
argocd account get-user-info
git ls-remote https://git.paloma.example/mart/manifests.git refs/heads/develop
```
* **What you should see**: `Logged In: true` for your user, and `<commit-sha>  refs/heads/develop`. If `git ls-remote` returns empty output, the `develop` branch was deleted in GitLab, which makes every lab ArgoCD app turn `Unknown`!

**Step 2: Verify Metrics Server & Prometheus/SigNoz Pods**
```bash
KUBECONFIG=~/.kube/config2 kubectl top nodes
KUBECONFIG=~/.kube/config2 kubectl -n signoz get pods
KUBECONFIG=~/.kube/config2 kubectl -n monitoring get servicemonitors
```
* **What you should see**: `kubectl top nodes` prints CPU and Memory usage per node (`knode-01..06`). In `signoz`, `signoz-0` and `chi-signoz-clickhouse-cluster-0-0-0` should both be `1/1 Running`.

**Step 3: Check ClickHouse disk usage in SigNoz (Read-Only)**
```bash
KUBECONFIG=~/.kube/config2 kubectl -n signoz exec -it chi-signoz-clickhouse-cluster-0-0-0 -- clickhouse-client -q "SELECT database, formatReadableSize(sum(bytes_on_disk)) FROM system.parts WHERE active GROUP BY database"
```
* **What you should see**: Rows like `signoz_logs  38.12 GiB` and `signoz_traces  11.40 GiB`. Check a day apart; if a database only grows forever, its retention TTL is missing or set too long.

**Step 4: Connect and intercept with Telepresence (Lab)**
```bash
telepresence version
telepresence connect --namespace mart-app
telepresence list
telepresence intercept mart-auth --port 8080:http
```
* **What you should see**:
  1. `version` must show matching versions (`Client: v2.28.0` and `Traffic Manager: v2.28.0`).
  2. `list` shows `mart-auth: ready to intercept`, changing to `intercepted` after `intercept`.
  3. Always specify `--port 8080:http` (or `50051:grpc`) because Paloma services expose two named ports (`http` and `grpc`).
* **Clean disconnect (two separate steps)**:
  ```bash
  telepresence leave mart-auth
  telepresence quit
  ```

---

### 6.3 Stage 3 — Mutation & Rollouts (Proceed Carefully)

> [!CAUTION]
> **Mutating & Dangerous Commands Ahead**:
> * `argocd app sync --prune` **deletes live Kubernetes objects** not present in Git! Always run `argocd app diff` or `--dry-run` first.
> * `helm uninstall <rel>` deletes all Kubernetes objects created by that release.
> * On production (`config2`), run mutating commands only during an approved change window.

**Step 1: Preview and sync an ArgoCD Application**
```bash
argocd app sync sandbox-mart-auth --dry-run
argocd app sync sandbox-mart-auth
argocd app wait sandbox-mart-auth --health --timeout 300
```
* **What you should see**: `--dry-run` shows what would change without applying. The real sync prints a resource table ending with `Phase: Succeeded`. `wait` exits `0` once `Health Status: Healthy`.

**Step 2: Freeze an ArgoCD Application cleanly before emergency work, then restore it**
```bash
KUBECONFIG=~/.kube/config3 kubectl -n argocd patch application sandbox-mart-auth --type merge -p '{"spec":{"syncPolicy":{"automated":null}}}'
```
* **What you should see**: `application.argoproj.io/sandbox-mart-auth patched`. Check `argocd app get sandbox-mart-auth`—`Sync Policy` now says `<none>`.
* **Restore it afterwards (using the exact values you saved in Stage 1)**:
  ```bash
  KUBECONFIG=~/.kube/config3 kubectl -n argocd patch application sandbox-mart-auth --type merge -p '{"spec":{"syncPolicy":{"automated":{"prune":true,"selfHeal":true}}}}'
  ```

**Step 3: Safe Helm upgrade using rendered diff first**
```bash
helm lint ./my-chart -f apisix-values.yaml
helm template apisix ~/.cache/helm/repository/apisix-2.14.1.tgz -n apisix -f apisix-values.step3.yaml > new-apisix.yaml
diff -u live-apisix.yaml new-apisix.yaml
```
* **What you should see**: `helm lint` confirms zero syntax errors (`1 chart(s) linted, 0 chart(s) failed`). `diff -u` shows the exact lines that will change when you upgrade. If `diff -u` prints **nothing**, your values change was ignored by the chart! Using the cached `.tgz` also works offline when upstream repos are unreachable.

**Step 4: Run the Helm upgrade (and verify with `kubectl rollout status`)**
```bash
KUBECONFIG=~/.kube/config2 helm upgrade apisix apisix/apisix --version 2.14.1 -n apisix -f apisix-values.step3.yaml --wait --timeout 20m
KUBECONFIG=~/.kube/config2 kubectl -n apisix rollout status deploy/apisix --timeout=20m
```
* **What you should see**: `Release "apisix" has been upgraded. Happy Helming!`.
* **Why avoid `--reuse-values` on chart upgrades**: `-f` rebuilds cleanly from chart defaults + your Git file, so Git remains the single source of truth. `--reuse-values` carries forward hidden `--set` flags from months ago and skips new chart defaults during a version bump (Helm 3.14+ added `--reset-then-reuse-values` to mitigate that, though an explicit `-f` file in Git is still best).

**Step 5: Roll back a bad Helm release or ArgoCD sync**
```bash
KUBECONFIG=~/.kube/config2 helm rollback apisix 15 -n apisix
argocd app rollback sandbox-mart-auth 11
```
* **What you should see**: Helm prints `Rollback was a success! Happy Helming!` and creates a *new* revision (e.g., `17`) whose contents match revision `15`. Note that `argocd app rollback` is **refused** while `automated` sync is active—for automated apps, use **`git revert <commit>`** in `~/manifests` instead!

**Step 6: Apply a Kustomize overlay**
```bash
KUBECONFIG=~/.kube/config3 kubectl apply -k ~/manifests/service/banking/overlays/sandbox --dry-run=server
KUBECONFIG=~/.kube/config3 kubectl apply -k ~/manifests/service/banking/overlays/sandbox
```
* **What you should see**: `--dry-run=server` validates the rendered manifests against the API server without writing them. Applying prints `configmap/banking-config-7f9c2b8d4m created` and `deployment.apps/mart-banking configured`.

---

### 6.4 Stage 4 — Verification, Logs & Metrics

**Step 1: Inspect ArgoCD controller logs when sync or image updates fail**
```bash
KUBECONFIG=~/.kube/config3 kubectl -n argocd logs deploy/argocd-repo-server --tail=100
KUBECONFIG=~/.kube/config3 kubectl -n argocd logs statefulset/argocd-application-controller --tail=100
KUBECONFIG=~/.kube/config3 kubectl -n argocd logs deploy/argocd-image-updater-controller --tail=100
```
* **What you should see**: Healthy Image Updater cycles print `errors=0`. If you see `HTTP Basic: Access denied`, the registry credential is a user password instead of a GitLab **PAT** (Personal Access Token) with `read_registry` scope.

**Step 2: Useful PromQL queries (run in Prometheus or Grafana UI)**
* **Clock skew per node (seconds)**:
  ```promql
  node_time_seconds - timestamp(node_time_seconds)
  ```
  *Normal*: Near `0.000` seconds. Our Paloma incident showed `+171` seconds because ESXi had no NTP! Also check `node_timex_sync_status == 0` (kernel says clock is unsynchronized).
* **Container CPU throttling ratio**:
  ```promql
  rate(container_cpu_cfs_throttled_periods_total[5m]) / rate(container_cpu_cfs_periods_total[5m])
  ```
  *Normal*: `< 0.05` (under 5%). High throttling means CPU `limits` are choking the app even if average CPU looks fine.
* **Pod restart rate (15m)**:
  ```promql
  increase(kube_pod_container_status_restarts_total[15m]) > 0
  ```
  *Normal*: Empty result (zero restarts).

---

### 6.5 Stage 5 — Low-Level OS & Network Verification

**Step 1: Verify Telepresence virtual network interface (`tel0`)**
```bash
ip -brief addr | grep tel
ip route | grep tel0
```
* **What you should see**: `tel0  UNKNOWN  10.x.x.x/16` and routes sending cluster Pod/Service CIDRs into `tel0`. Once you run `telepresence quit`, `tel0` disappears.

**Step 2: Verify registry tags with `curl` (two human steps, no `jq` or `$()` needed)**
```bash
curl -s -u "<registry-user>:<pat-token>" "https://git.paloma.example/jwt/auth?service=container_registry&scope=repository:mart/banking:pull"
```
* **What you should see**: JSON containing `"token":"<jwt-string>"`. Copy that token by eye, then run:
  ```bash
  curl -s -H "Authorization: Bearer <jwt-string>" https://git.paloma.example:5050/v2/mart/banking/tags/list
  ```
* **Verify**: Plain Basic auth directly against `/v2/` returns `401 Unauthorized` even with a valid PAT; only this two-step bearer exchange proves your Image Updater credential works.

---

## 7. Configuration Breakdown: Line by Line & Field-Level Reference

### 7.1 Helm `Chart.yaml` and `values.yaml`

```yaml
# Chart.yaml
apiVersion: v2
name: mart-gateway-addon
description: Paloma API gateway wrapper chart
type: application
version: 1.4.0
appVersion: "3.16.0"
dependencies:
  - name: apisix
    version: "2.14.1"
    repository: "https://charts.apiseven.com"
    condition: apisix.enabled
```

```yaml
# values.yaml
apisix:
  enabled: true
  replicaCount: 4
  image:
    repository: git.paloma.example:5050/mirror/apisix
    tag: "3.16.0-debian"
```

* `apiVersion: v2`: Helm 3 chart format (Helm v2 used `apiVersion: v1`).
* `type: application`: Deployable chart (`library` means template helpers only).
* `dependencies[]`: Pulls upstream `apisix` `2.14.1` as a subchart into `charts/` when you run `helm dependency update`. `condition: apisix.enabled` lets `values.yaml` toggle the subchart on or off.

#### Field-Level Reference: Helm `Chart.yaml` & `values.yaml`

```
FIELD:           Chart.yaml -> .version
TYPE:            String (SemVer 2.0)
MEANING:         The version number of the Helm Chart packaging itself (templates + defaults).
EXPECTED VALUES: Any valid SemVer string like "1.4.0" or "2.14.1". Required field.
EXAMPLE:         version: 1.4.0
WHY IT EXISTS:   Separates chart template/bugfix changes from application code releases.
OPERATIONAL USE: Passed to "helm upgrade --version 2.14.1" to pin exact chart templates.
OUTPUT INTERPRETATION: Shown in the CHART column of "helm list" (e.g., apisix-2.14.1).
TROUBLESHOOTING: If chart packaging fails lint, check that version follows MAJOR.MINOR.PATCH.
RELATED FIELDS:  .appVersion, .dependencies[*].version

FIELD:           Chart.yaml -> .appVersion
TYPE:            String (quoted recommended)
MEANING:         The version of the actual application software running inside the Pods.
EXPECTED VALUES: Optional string (e.g., "3.16.0" or "v1.2.3"). Quote numbers like "3.16" so YAML does not parse them as floats.
EXAMPLE:         appVersion: "3.16.0"
WHY IT EXISTS:   Informational metadata telling operators what software version the chart deploys.
OPERATIONAL USE: Displayed in "helm list" under APP VERSION; sometimes referenced via {{ .Chart.AppVersion }}.
OUTPUT INTERPRETATION: Does NOT automatically change container image tags unless a template explicitly uses .Chart.AppVersion.
TROUBLESHOOTING: Seeing old appVersion in "helm list" when you changed values.yaml image.tag is normal; appVersion comes from Chart.yaml.
RELATED FIELDS:  .version, values.yaml -> image.tag

FIELD:           Chart.yaml -> .dependencies[*]
TYPE:            Array of dependency objects ({name, version, repository, condition})
MEANING:         Declares subcharts that Helm should bundle into charts/ and render alongside this chart.
EXPECTED VALUES: Optional list; version supports SemVer ranges ("^2.14.0") or exact pins ("2.14.1").
EXAMPLE:         dependencies: [{name: apisix, version: "2.14.1", repository: "https://charts.apiseven.com"}]
WHY IT EXISTS:   Lets teams reuse existing charts (like Redis or APISIX) inside a higher-level umbrella chart.
OPERATIONAL USE: Run "helm dependency update" after editing this list to refresh Chart.lock and charts/*.tgz.
OUTPUT INTERPRETATION: Subchart values live under a top-level key matching the subchart's name (e.g., apisix:).
TROUBLESHOOTING: "found in Chart.yaml, but missing in charts/ directory" means you forgot to run "helm dependency update".
RELATED FIELDS:  values.yaml -> <subchart-name>

FIELD:           values.yaml -> .replicaCount (and .image.tag)
TYPE:            Integer / String (chart-defined schema)
MEANING:         User-facing knobs consumed by Go templates inside templates/ via {{ .Values.replicaCount }}.
EXPECTED VALUES: Defined per chart (check chart's values.yaml or values.schema.json). Optional if chart provides defaults.
EXAMPLE:         replicaCount: 4
WHY IT EXISTS:   Allows one chart to serve dev (1 replica) and prod (4 replicas) without editing templates.
OPERATIONAL USE: Overridden via "-f prod-values.yaml" in Git or "--set replicaCount=4".
OUTPUT INTERPRETATION: Inspect with "helm get values <rel>" (overrides) or "--all" (merged).
TROUBLESHOOTING: If changing a value does nothing, run "helm template" — the chart probably uses a different key path or hardcodes the setting.
RELATED FIELDS:  Chart.yaml -> .dependencies[*].condition
```

---

### 7.2 Kustomize `kustomization.yaml` (Modern Overlay Example)

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: mart-app

resources:
  - ../../base

components:
  - ../../components/pdb-strict

configMapGenerator:
  - name: banking-config
    literals:
      - LOG_LEVEL=info
      - OTEL_ENV=prod

images:
  - name: git.paloma.example:5050/mart/banking
    newTag: latest-8a1c4d2

patches:
  - path: patch-replicas.yaml
  - target:
      kind: Deployment
      name: mart-banking
    patch: |-
      - op: replace
        path: /spec/template/spec/containers/0/resources/limits/memory
        value: 512Mi

replacements:
  - source:
      kind: ConfigMap
      name: banking-config
      fieldPath: metadata.name
    targets:
      - select:
          kind: Deployment
          name: mart-banking
        fieldPaths:
          - spec.template.spec.containers.[name=banking].envFrom.[0].configMapRef.name
```

* `namespace: mart-app`: Stamps `metadata.namespace` onto all namespaced objects rendered here.
* `resources`: Points to `../../base` (reads the base `kustomization.yaml`).
* `images`: Swaps the tag without touching base YAML—this is the exact field ArgoCD Image Updater modifies!

#### Field-Level Reference: Kustomize `kustomization.yaml`

```
FIELD:           kustomization.yaml -> .patches
TYPE:            Array of objects ({path} or {target, patch})
MEANING:         Applies Strategic Merge patches or JSON 6902 patches on top of base resources.
EXPECTED VALUES: Optional list. Replaces deprecated patchesStrategicMerge and patchesJson6902 in Kustomize v5+.
EXAMPLE:         patches: [{path: patch-replicas.yaml}]
WHY IT EXISTS:   Lets overlays tweak only environment differences (CPU, replicas) without duplicating base YAML.
OPERATIONAL USE: Used in overlays/sandbox and overlays/prod inside ~/manifests.
OUTPUT INTERPRETATION: Run "kubectl kustomize <dir>" to verify the patch actually matched your target resource.
TROUBLESHOOTING: "no matches for Id" means target kind/name/group in your patch does not match any resource in resources:.
RELATED FIELDS:  .resources, .components

FIELD:           kustomization.yaml -> .configMapGenerator / .secretGenerator
TYPE:            Array of generator objects
MEANING:         Builds ConfigMap or Secret resources from files/literals and appends a content hash to their name.
EXPECTED VALUES: Optional list; requires name: and literals:/envs:/files:.
EXAMPLE:         configMapGenerator: [{name: banking-config, literals: ["LOG_LEVEL=info"]}]
WHY IT EXISTS:   Automatically updates Pod references and triggers a rolling restart whenever config data changes.
OPERATIONAL USE: Ensures Pods never run with stale environment variables after a config commit.
OUTPUT INTERPRETATION: Deployed name looks like "banking-config-7f9c2b8d4m".
TROUBLESHOOTING: If a Deployment does not restart, check that it references "banking-config" cleanly so Kustomize can rewrite the name.
RELATED FIELDS:  .generatorOptions.disableNameSuffixHash

FIELD:           kustomization.yaml -> .components
TYPE:            Array of file paths or URLs
MEANING:         Includes reusable, optional Kustomize feature bundles (resources + patches) into an overlay.
EXPECTED VALUES: Optional list pointing to folders whose kustomization.yaml has kind: Component.
EXAMPLE:         components: ["../../components/pdb-strict"]
WHY IT EXISTS:   Avoids copy-pasting shared features (like PDBs or sidecars) across 14 service overlays.
OPERATIONAL USE: Prod overlays include pdb-strict and monitoring components; sandbox overlays skip them.
OUTPUT INTERPRETATION: Rendered objects appear in "kubectl kustomize" output just like base resources.
TROUBLESHOOTING: Error "kind must be Component" means the referenced folder used kind: Kustomization instead of Component.
RELATED FIELDS:  .resources, .patches

FIELD:           kustomization.yaml -> .replacements
TYPE:            Array of {source, targets} objects
MEANING:         Copies a field value from one resource into one or more target resource fields.
EXPECTED VALUES: Optional list (replaces deprecated vars).
EXAMPLE:         replacements: [{source: {kind: ConfigMap, name: banking-config, fieldPath: metadata.name}, targets: [...]}]
WHY IT EXISTS:   Passes dynamic values (like hashed names or Service hosts) between objects without templates.
OPERATIONAL USE: Wires generated names or shared domain names into env vars, Ingress hosts, or annotations.
OUTPUT INTERPRETATION: Target field shows the copied value in "kubectl kustomize" output.
TROUBLESHOOTING: Empty or error means source fieldPath did not exist or target selector matched zero resources.
RELATED FIELDS:  .configMapGenerator, .patches
```

---

### 7.3 ArgoCD `Application`, `ApplicationSet` & `AppProject`

```yaml
# Application (modelled on Paloma lab sandbox-mart-auth)
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: sandbox-mart-auth
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: mart-lab-project
  source:
    repoURL: https://git.paloma.example/mart/manifests.git
    targetRevision: develop
    path: service/auth/overlays/sandbox
  destination:
    server: https://kubernetes.default.svc
    namespace: mart-app
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - PruneLast=true
      - CreateNamespace=false
```

```yaml
# AppProject (security fence for the lab apps)
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: mart-lab-project
  namespace: argocd
spec:
  description: Restricts lab apps to mart/manifests and mart-app namespace
  sourceRepos:
    - https://git.paloma.example/mart/manifests.git
  destinations:
    - namespace: mart-app
      server: https://kubernetes.default.svc
  clusterResourceWhitelist:
    - group: ""
      kind: Namespace
```

```yaml
# ApplicationSet (generates an Application for each service automatically)
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: mart-lab-services
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - service: auth
          - service: banking
          - service: sales
  template:
    metadata:
      name: "sandbox-mart-{{service}}"
    spec:
      project: mart-lab-project
      source:
        repoURL: https://git.paloma.example/mart/manifests.git
        targetRevision: develop
        path: "service/{{service}}/overlays/sandbox"
      destination:
        server: https://kubernetes.default.svc
        namespace: mart-app
```

#### Field-Level Reference: ArgoCD `Application`, `ApplicationSet` & `AppProject`

```
FIELD:           Application -> .metadata.finalizers
TYPE:            Array of strings
MEANING:         Controls cascading deletion when the ArgoCD Application object itself is deleted.
EXPECTED VALUES: Optional. Standard value: ["resources-finalizer.argocd.argoproj.io"].
EXAMPLE:         finalizers: ["resources-finalizer.argocd.argoproj.io"]
WHY IT EXISTS:   Prevents orphaned workloads—or accidentally wiping production workloads—when removing an Application.
OPERATIONAL USE: Remove the finalizer BEFORE deleting an Application if you want to unmanage it while keeping Pods running.
OUTPUT INTERPRETATION: With the finalizer, "kubectl delete app <name>" deletes every Deployment/Service it owns!
TROUBLESHOOTING: Application stuck in "Terminating" means ArgoCD cannot delete a child resource (check permissions or stuck PVC).
RELATED FIELDS:  .spec.syncPolicy.automated.prune

FIELD:           Application -> .spec.source.targetRevision
TYPE:            String
MEANING:         Git branch, tag, or commit SHA (or Helm chart version) that ArgoCD renders.
EXPECTED VALUES: Branch ("develop", "main"), tag ("v1.2.0"), SHA, or "HEAD". Required.
EXAMPLE:         targetRevision: develop
WHY IT EXISTS:   Separates lab tracking ("develop") from production tracking ("main").
OPERATIONAL USE: Pin to a commit SHA or release tag for strict prod control; track "develop" in lab.
OUTPUT INTERPRETATION: Shown in "argocd app get" next to Sync Status (e.g., "Synced to develop (3f2a9c1)").
TROUBLESHOOTING: "Unknown: unable to resolve 'develop' to a commit SHA" means someone deleted the branch in GitLab!
RELATED FIELDS:  .spec.source.repoURL, .spec.source.path

FIELD:           Application -> .spec.source.path
TYPE:            String
MEANING:         Folder inside the Git repository containing raw YAML, a Kustomize kustomization.yaml, or a Helm Chart.yaml.
EXPECTED VALUES: Relative directory path inside repoURL (e.g., "service/auth/overlays/sandbox").
EXAMPLE:         path: service/auth/overlays/sandbox
WHY IT EXISTS:   Lets one monorepo (~/manifests) hold dozens of services and environments cleanly.
OPERATIONAL USE: ArgoCD auto-detects kustomization.yaml or Chart.yaml inside this directory.
OUTPUT INTERPRETATION: Displayed under Path in "argocd app get".
TROUBLESHOOTING: With prune: true, a typo pointing to an empty folder tells ArgoCD to delete live objects!
RELATED FIELDS:  .spec.source.targetRevision, .spec.syncPolicy.automated.prune

FIELD:           Application -> .spec.syncPolicy.automated.prune
TYPE:            Boolean
MEANING:         Tells ArgoCD whether to delete live cluster objects that no longer exist in Git.
EXPECTED VALUES: true or false (default: false).
EXAMPLE:         prune: true
WHY IT EXISTS:   Stops deleted manifests from lingering as zombie objects in the cluster.
OPERATIONAL USE: Safe when paired with PruneLast=true and good code review; dangerous if a path typo renders empty YAML.
OUTPUT INTERPRETATION: Listed in "argocd app get" under Sync Policy as "Automated (Prune)".
TROUBLESHOOTING: If a resource vanishes unexpectedly, check recent Git commits removing files or changing .spec.source.path.
RELATED FIELDS:  .spec.syncPolicy.automated.selfHeal, .spec.syncPolicy.syncOptions

FIELD:           Application -> .spec.syncPolicy.automated.selfHeal
TYPE:            Boolean
MEANING:         Forces ArgoCD to automatically re-apply Git state if someone edits live cluster objects manually.
EXPECTED VALUES: true or false (default: false).
EXAMPLE:         selfHeal: true
WHY IT EXISTS:   Stops configuration drift from "kubectl edit" or manual "kubectl scale" commands.
OPERATIONAL USE: Must be disabled (by removing the whole automated block) before manual maintenance like pg-sync!
OUTPUT INTERPRETATION: When active, manual edits revert within ~5 seconds without any new Git commit.
TROUBLESHOOTING: "Why did my replicas jump back from 0 to 2?" -> selfHeal=true or automated saw a new Image Updater commit.
RELATED FIELDS:  .spec.syncPolicy.automated

FIELD:           ApplicationSet -> .spec.generators & .spec.template
TYPE:            Array of generator objects / Application spec template
MEANING:         Generates multiple ArgoCD Application resources dynamically from a list, Git folders, or clusters.
EXPECTED VALUES: One or more generators (list, git, clusters, matrix) + an Application template with {{variables}}.
EXAMPLE:         generators: [{list: {elements: [{service: auth}]}}]
WHY IT EXISTS:   Eliminates copy-pasting 15 nearly identical Application YAML files.
OPERATIONAL USE: Standard way to manage multi-service microservices or multi-cluster fleet add-ons.
OUTPUT INTERPRETATION: Creates child Application objects owned by the ApplicationSet (visible in "argocd app list").
TROUBLESHOOTING: If child apps disappear suddenly, check ApplicationSet controller logs—a Git generator failure can prune apps if preserveResourcesOnDeletion is not set.
RELATED FIELDS:  Application -> .spec.source.path

FIELD:           AppProject -> .spec.sourceRepos & .spec.destinations
TYPE:            Arrays of strings / {server, namespace} objects
MEANING:         Security allow-lists restricting which Git repos and cluster/namespaces Applications in this project can touch.
EXPECTED VALUES: Exact URLs/namespaces or "*" wildcard (avoid "*" in prod!).
EXAMPLE:         sourceRepos: ["https://git.paloma.example/mart/manifests.git"]
WHY IT EXISTS:   Prevents a dev team's Application from reading an untrusted Git repo or deploying into kube-system.
OPERATIONAL USE: Create separate AppProjects for lab, prod-apps, and platform-infra.
OUTPUT INTERPRETATION: Violations fail sync with "application repo ... is not permitted in project ...".
TROUBLESHOOTING: When adding a new namespace or Helm repo, add it to the AppProject first or ArgoCD refuses to sync.
RELATED FIELDS:  Application -> .spec.project, AppProject -> .spec.clusterResourceWhitelist
```

---

### 7.4 Prometheus `ServiceMonitor` + OTel Collector + Alertmanager

```yaml
# Prometheus Operator ServiceMonitor (in mart-app)
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: mart-banking-metrics
  namespace: mart-app
  labels:
    release: prometheus-stack
spec:
  selector:
    matchLabels:
      app: mart-banking
  namespaceSelector:
    matchNames:
      - mart-app
  endpoints:
    - port: http
      path: /metrics
      interval: 15s
```

#### Field-Level Reference: `ServiceMonitor`

```
FIELD:           ServiceMonitor -> .spec.selector
TYPE:            LabelSelector object (matchLabels / matchExpressions)
MEANING:         Matches the Kubernetes Service labels (NOT Pod labels directly!) that Prometheus should discover.
EXPECTED VALUES: Must match labels on the target Service's metadata.labels. Required.
EXAMPLE:         selector: {matchLabels: {app: mart-banking}}
WHY IT EXISTS:   Decouples monitoring configuration from static IP addresses as Pods scale and restart.
OPERATIONAL USE: Always verify the target Service actually carries these labels ("kubectl get svc --show-labels").
OUTPUT INTERPRETATION: Appears in Prometheus UI under Status -> Targets once matched.
TROUBLESHOOTING: Target missing in Prometheus? 90% of the time either Service labels, port name, or Prometheus's serviceMonitorSelector label (e.g., release: prometheus-stack) does not match!
RELATED FIELDS:  .spec.endpoints[*].port, .spec.namespaceSelector

FIELD:           ServiceMonitor -> .spec.endpoints[*].port
TYPE:            String (named port!)
MEANING:         The NAME of the port on the Kubernetes Service (not the numeric port number!).
EXPECTED VALUES: String matching spec.ports[*].name on the Service (e.g., "http" or "metrics").
EXAMPLE:         port: http
WHY IT EXISTS:   Allows Services to remap container port numbers without breaking scrape configs.
OPERATIONAL USE: Pair with path: /metrics and interval: 15s (or 30s to save storage).
OUTPUT INTERPRETATION: Scrapes every EndpointSlice IP backing that Service on the resolved port.
TROUBLESHOOTING: Using a number like "8080" instead of the port name "http" silently results in zero scraped targets!
RELATED FIELDS:  Service -> .spec.ports[*].name, PodMonitor -> .spec.podMetricsEndpoints

FIELD:           ServiceMonitor -> .spec.namespaceSelector
TYPE:            Object ({matchNames: [...]} or {any: true})
MEANING:         Specifies which namespaces Prometheus should search for Services matching .spec.selector.
EXPECTED VALUES: List of namespace names or any: true; if omitted, searches only the ServiceMonitor's own namespace.
EXAMPLE:         namespaceSelector: {matchNames: ["mart-app"]}
WHY IT EXISTS:   Allows a central ServiceMonitor in monitoring/ to scrape Services in mart-app/, or vice versa.
OPERATIONAL USE: Keep ServiceMonitors in each app namespace with explicit matchNames for clean team ownership.
OUTPUT INTERPRETATION: Missing namespace in matchNames yields 0 targets even when labels match.
TROUBLESHOOTING: Ensure Prometheus's RBAC ClusterRole permits listing Services/Endpoints in the target namespace.
RELATED FIELDS:  .spec.selector
```

*(Operational note: For OTel Collector pipelines, keep `memory_limiter` first and `batch` last under `service.pipelines`. For Alertmanager, always wire `route.receiver` to a real webhook, email, or chat receiver—never leave `"null"` as the only receiver.)*

---

## 8. What Can You Change? (Customization)

| Setting | Where to Change | Default | Blast Radius if Wrong |
| :--- | :--- | :--- | :--- |
| `automated.selfHeal` | Application `spec.syncPolicy` | `false` | **High**: `true` reverts emergency live edits; `false` allows manual drift to stay. |
| `automated.prune` | Application `spec.syncPolicy` | `false` | **High**: a wrong `source.path` deletes live Deployments and Services. |
| `targetRevision` | Application `spec.source` | — | **Critical**: deleting the tracked branch turns all apps `Unknown`. |
| Git poll interval | `argocd-cm` (`timeout.reconciliation`) | `180s` | **Low**: slower or faster Git polling (use GitLab webhooks for instant sync). |
| Image Updater `allowTags` | `imageupdaters/*.yaml` | — | **Critical**: loose regex (`latest\|develop`) lets prod images run in dev! |
| Helm `-f` vs `--reuse-values` | Helm CLI flags | clean `-f` | **High**: `--reuse-values` hides settings outside Git and skips new chart defaults. |
| `memory_limiter.limit_mib` | OTel Collector ConfigMap | — | **Medium**: set higher than Pod memory limit = OTel Collector gets OOMKilled. |
| ClickHouse retention TTL | SigNoz UI Settings page | chart default | **High**: too long fills disk and crashes ClickHouse; too short loses incident history. |
| Alertmanager `route.receiver` | Alertmanager Secret/CRD | `"null"` | **Critical**: `"null"` drops every firing alert in silence! |
| Log rotation max size/files | Kubelet config (`containerLogMaxSize`) | `10Mi` / `5` | **Medium**: too large fills `/var/log/pods` and triggers `DiskPressure`. |

---

## 9. Troubleshooting Common Problems

### Scenario 1: Dev Services Come Back Seconds After Scaling to 0 (`pg-sync` Incident)
* **Symptom**: Before restoring a Postgres dump into `mart-lab`, you scale all `mart-app` Deployments to `0`. Seconds later, Pods restart and write into the half-restored database.
* **Gather**:
  ```bash
  argocd app get sandbox-mart-auth | grep -E "Sync Policy|Sync Status"
  KUBECONFIG=~/.kube/config3 kubectl -n argocd get app sandbox-mart-auth -o yaml | grep -A 4 automated
  ```
* **Hypothesis**: `selfHeal: true` reverts manual `kubectl scale` edits, AND even if `selfHeal` is `false`, `automated` still syncs whenever ArgoCD Image Updater pushes a new `develop-*` commit.
* **Test**: Set only `selfHeal: false`. Replicas stay at `0` for ~3 minutes until Image Updater commits a tag—then `automated` syncs and scales them right back up!
* **Fix**: Save each app's exact `automated` block (remember `sandbox-mart-sales` differs!), remove the whole `automated` block per app, perform the DB restore, then restore each saved block. Use a `trap` cleanup handler in scripts so crashes never leave apps unfrozen or permanently frozen.

### Scenario 2: Every Lab App Turns `Unknown` at Once
* **Symptom**: All 15 lab Applications in ArgoCD show `Sync Status: Unknown`. Existing Pods still serve traffic, but new commits never deploy.
* **Gather**:
  ```bash
  KUBECONFIG=~/.kube/config3 kubectl -n argocd describe app sandbox-mart-auth | grep -A 6 Conditions
  git ls-remote https://git.paloma.example/mart/manifests.git refs/heads/develop
  ```
  Conditions say `unable to resolve 'develop' to a commit SHA`, and `git ls-remote` returns nothing.
* **Hypothesis**: Every lab app tracks `targetRevision: develop`, and someone deleted the `develop` branch (e.g., ticked "Delete source branch" when merging an MR).
* **Test**: Check GitLab merge request history—confirmed `develop` was deleted on merge.
* **Fix**:
  1. Recreate `develop` from `main` in `~/manifests` and push (`git push origin origin/main:refs/heads/develop`).
  2. Refresh ArgoCD: `argocd app get sandbox-mart-auth --refresh`.
* **Prevention**: Protect the `develop` branch in GitLab settings and never merge `develop` directly into `main` with "Delete source branch" enabled.

### Scenario 3: Dev Cluster Silently Runs Production Images
* **Symptom**: A fix merged to `develop` never shows up on `dev.paloma.example`, yet a prod-only fix appears! Running Pods show `:latest-<sha>` instead of `:develop-<sha>`.
* **Gather**:
  ```bash
  KUBECONFIG=~/.kube/config3 kubectl -n mart-app describe deploy mart-banking | grep Image
  KUBECONFIG=~/.kube/config3 kubectl -n argocd logs deploy/argocd-image-updater-controller --tail=200 | grep -i "setting new image"
  ```
* **Hypothesis**: Image Updater's `allowTags` regex allows both `develop-*` and `latest-*` tags, combined with `updateStrategy: newest-build`. Because `main` builds more often, `latest-*` is almost always newer!
* **Test**: Inspect `lab/imageupdaters/mart-all.yaml`—it reads `allowTags: regexp:^(latest|develop|sandbox)-[0-9a-f]+$`.
* **Fix**: Tighten `allowTags` to `^develop-[0-9a-f]+$` on the `develop` branch. Services without a `develop-*` build yet log `no available image found` and stay on their existing pin—which is safe and expected.

### "If You See X, Investigate Y" Quick-Triage Matrix

| What You See (X) | Likely Cause (Y) | First Command to Run |
| :--- | :--- | :--- |
| App `Unknown`: `unable to resolve '<branch>'` | Target Git branch deleted or repo unreachable | `git ls-remote <repo> refs/heads/develop` |
| App `Synced` + `Degraded` | YAML matches Git, but Pod is crashing / failing probes | `kubectl -n <ns> describe pod <pod>` |
| App `Synced` + `Healthy`, yet users get 500s | Wrong business config/secret or TCP probe too weak | `kubectl -n <ns> logs deploy/<name> --tail=100` |
| Manual scale/edit reverts in 5 seconds | `selfHeal: true` active on Application | `argocd app get <app>` |
| `argocd app rollback` returns an error | Refused while `automated` sync is enabled | Use `git revert <sha>` in `~/manifests` |
| `helm upgrade --wait` times out (`context deadline exceeded`) | Slow rolling update (e.g. podAntiAffinity waiting) | `kubectl -n <ns> rollout status deploy/<name>` |
| Helm `-f values.yaml` change does nothing | Chart ignores that key or overrides it | `helm template ... \| grep <setting>` |
| Prometheus `ServiceMonitor` shows 0 targets | Label selector or named `port:` mismatch | `kubectl -n <ns> get svc --show-labels` |
| Alert rule fires in Prometheus, zero notifications | Alertmanager routes to `"null"` receiver | Inspect Alertmanager `route.receiver` config |
| SigNoz UI empty / dashboards blank | ClickHouse or `signoz-0` down or disk full | `kubectl -n signoz get pods` |
| Telepresence `multiple interceptable ports` | Service has both `http` and `grpc` ports | Add `--port 8080:http` or `--port 50051:grpc` |

---

## 10. Key Callouts & Pedagogical Drills

### ⚠️ Exam Alert (CKAD / CKA / GitOps)
* **Deleting an ArgoCD `Application` with `resources-finalizer.argocd.argoproj.io` deletes every Deployment, Service, and PVC it deployed!** Always remove the finalizer first if you only want ArgoCD to stop managing the app.
* **`helm rollback <rel> <rev>` creates a NEW revision number** (e.g., rolling back from rev 16 to 15 creates rev 17). It does not erase history.
* **Prometheus `ServiceMonitor` selects `Service` labels, NOT `Pod` labels**, and its `endpoints[].port` expects the **port name** (`http`), not the port number (`8080`).

### 🧠 Retrieval Practice
1. Explain why an ArgoCD Application can be **`Synced`** and **`Degraded`** at the same time—and why it can be **`Synced`** and **`Healthy`** yet still broken for customers.
2. What is the difference between what `selfHeal` reacts to and what `automated` reacts to?
3. Why does Kustomize's `configMapGenerator` append a random-looking hash to the ConfigMap name, and what operational problem does that solve?

### ⚡ Common Mistake
* **Trusting the kubeconfig context name**: Both `config2` (prod) and `config3` (lab) name their context `kubernetes-admin@kubernetes`. Never assume—always pass `KUBECONFIG=~/.kube/config3` (or `config2`) and verify with `kubectl config view --minify | grep server`.
* **Using `--reuse-values` blindly during a Helm chart upgrade**: Old `--set` flags stay invisible outside Git, and new chart version defaults are skipped. Save values to Git first with `helm get values`, then upgrade with `-f`.

### 📋 Key Concept
* **Git is the truth; the cluster is just a mirror.** Any change made directly in the cluster is temporary. ArgoCD will either overwrite it (`selfHeal`), wipe it on the next CI commit (`automated`), or lose it on cluster rebuild. The exact same rule applies to Helm: the `-f values.yaml` file stored in Git is the release.

### 💡 Pro Tip
* When `helm upgrade --wait` reports `failed: context deadline exceeded`, do not panic and blindly roll back before checking `kubectl rollout status deploy/<name>`. In Paloma's APISIX incident, strict `podAntiAffinity` made 4 replicas take ~14 minutes to rotate while Helm's timeout was 10 minutes—the actual Pods rolled out cleanly!

### 🔬 Hands-On Exercise (Read-Only Lab Inspection, `KUBECONFIG=~/.kube/config3`)
1. Confirm you are pointed at the **lab** cluster (`198.51.100.23`):
   ```bash
   KUBECONFIG=~/.kube/config3 kubectl config view --minify | grep server
   ```
2. List all ArgoCD Applications and inspect `sandbox-mart-sales` vs `sandbox-mart-auth`:
   ```bash
   argocd app list
   KUBECONFIG=~/.kube/config3 kubectl -n argocd get app sandbox-mart-sales -o yaml | grep -A 5 syncPolicy
   KUBECONFIG=~/.kube/config3 kubectl -n argocd get app sandbox-mart-auth -o yaml | grep -A 5 syncPolicy
   ```
   Spot how `sandbox-mart-sales` differs on `selfHeal`.
3. Render a Kustomize overlay locally (read-only) and check the generated ConfigMap name:
   ```bash
   kubectl kustomize ~/manifests/service/auth/overlays/sandbox | grep -A 3 "kind: ConfigMap"
   ```

---

## 11. Cheat Sheet

| Action | Human-Way Command |
| :--- | :--- |
| Check target cluster IP | `KUBECONFIG=~/.kube/config3 kubectl config view --minify \| grep server` |
| List / inspect ArgoCD app | `argocd app list` / `argocd app get <app> --refresh` |
| Preview ArgoCD sync diff | `argocd app diff <app>` |
| Sync / freeze ArgoCD app | `argocd app sync <app>` / patch `.spec.syncPolicy.automated` to `null` |
| Check Git branch exists | `git ls-remote <repo-url> refs/heads/develop` |
| Render Kustomize locally | `kubectl kustomize <overlay-dir>` |
| Apply Kustomize overlay | `kubectl apply -k <overlay-dir>` |
| List / history Helm release | `helm list -n <ns>` / `helm history <rel> -n <ns>` |
| Inspect Helm user overrides | `helm get values <rel> -n <ns>` |
| Render Helm YAML offline | `helm template <rel> <chart.tgz> -n <ns> -f values.yaml` |
| Upgrade / rollback Helm | `helm upgrade <rel> <chart> -n <ns> -f values.yaml --wait --timeout 20m` / `helm rollback <rel> <rev> -n <ns>` |
| Check real Pod rollout | `kubectl -n <ns> rollout status deploy/<name>` |
| Clock skew check (PromQL) | `node_time_seconds - timestamp(node_time_seconds)` |
| Telepresence intercept | `telepresence intercept <svc> --port 8080:http` |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check
1. Why is `Synced` + `Healthy` in ArgoCD not a 100% guarantee that customers can use the application?
2. Why should CI pipelines push container images with an immutable tag or digest (`develop-<sha>` or `@sha256:...`) instead of overwriting `:latest`?
3. What happens if you run `helm upgrade` with `-f values.yaml` without `--reuse-values` when someone previously ran `helm upgrade --set replicaCount=4`?
4. Why do Kubernetes containers log to `stdout`/`stderr` instead of writing to `/var/log/app.log` inside the container?

### B. Command Practice (Predict Output First!)
Before running or reading the Answer Key, predict what each step prints or returns:
1. You push a new commit to `~/manifests` on branch `develop`, then immediately run:
   ```bash
   argocd app diff sandbox-mart-auth
   ```
   *(Assume ArgoCD's 180s poll has not run yet, and you did NOT pass `--refresh`.)* What do you expect? How do you force it to check Git immediately?
2. You run:
   ```bash
   kubectl kustomize ~/manifests/service/banking/overlays/sandbox | grep -A 2 "kind: ConfigMap"
   ```
   Why does `metadata.name` have random characters like `-7f9c2b8d4m` at the end?

### C. YAML / API Reading
Inspect this `ServiceMonitor` snippet and answer the two questions below:
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: mart-sales-mon
  namespace: mart-app
spec:
  selector:
    matchLabels:
      app: mart-sales
  endpoints:
    - port: "8080"
      path: /metrics
```
1. Why will Prometheus discover **zero** targets from this `ServiceMonitor`?
2. If the `mart-sales` Service lives in `mart-app` and has `ports: [{name: http, port: 8080}]`, what two things might still prevent Prometheus from loading this `ServiceMonitor` even after fixing `port:`?

### D. Troubleshooting Scenario (Read Hints Before the Solution!)
**Symptom**: You run `KUBECONFIG=~/.kube/config3 kubectl scale deploy/mart-banking -n mart-app --replicas=0` to prepare for a database maintenance task. Ten seconds later, `kubectl get pods -n mart-app` shows `mart-banking` Pods running again!
* **Hint 1**: Check whether the Deployment is controlled by an ArgoCD `Application` (`argocd app get sandbox-mart-banking`).
* **Hint 2**: Suppose you patch `selfHeal: false`, scale to `0` again, and 4 minutes later the Pods STILL come back! Check Image Updater commits on `develop`.
* **What is the right sequence to keep it at 0 safely?**

### E. Practical Challenge
Design a complete **Kustomize + GitOps promotion workflow** on paper (or in a scratch folder) for a new Paloma service `mart-notify`:
1. Show the directory tree (`base/` + `overlays/sandbox/` + `overlays/prod/`).
2. In `overlays/prod/`, include a `configMapGenerator` for `LOG_LEVEL=warn`, an image tag `v1.2.0`, and a `patches:` entry setting `replicas: 3`.
3. Write the matching `Application` manifest for `prod` with `targetRevision: main` and manual sync (no `automated` block, for a human gate), plus `PruneLast=true`.

### F. Competency Checklist
Before moving to Lesson 0010, verify you can:
- [ ] Explain the difference between Helm `Chart.yaml` `version` and `appVersion`, and list Helm's values precedence order.
- [ ] Use `helm template` + `diff -u` to verify a values change before running `helm upgrade`.
- [ ] Build a Kustomize base + overlay using `patches:`, `configMapGenerator`, `components`, and `replacements`.
- [ ] Explain why `Synced` != `Healthy` != "working for users" in ArgoCD, and freeze/restore an automated app safely.
- [ ] Distinguish Kubernetes Metrics Server from Prometheus (`ServiceMonitor`, `kube-state-metrics`, `node-exporter`, `cAdvisor`), Alertmanager, Fluent Bit/Loki, and OpenTelemetry/SigNoz.

---

### Answer Key

#### Section A (Knowledge Check)
1. **Why `Synced` + `Healthy` != working for users**: `Synced` only means live YAML matches Git. `Healthy` only means Pods pass their configured `readinessProbe`. If the readiness probe only checks TCP port `8080` (or `/healthz` returns 200 without checking Postgres), a bad DB credential or business-logic bug still produces `Synced` + `Healthy` while returning HTTP 500s to users.
2. **Why immutable tags/digests**: If CI overwrites `:latest`, Kubernetes `imagePullPolicy: IfNotPresent` will not pull the new image on nodes that already cached `:latest`, ArgoCD sees no YAML change in Git, and you cannot roll back to "yesterday's `:latest`". Immutable `develop-<sha>` tags or `@sha256:...` digests guarantee every node runs the exact same audited binary.
3. **Helm `-f` without `--reuse-values`**: Helm rebuilds values starting from chart defaults + your `-f` file. Any old `--set replicaCount=4` setting that was never written into the `-f` file is dropped, silently resetting replicas back to the chart default (often `1`).
4. **Why `stdout`/`stderr`**: Kubernetes (`kubelet` + `containerd`) automatically captures `stdout`/`stderr`, stores them on the node under `/var/log/pods`, rotates them so disks do not fill, and lets `kubectl logs` and Fluent Bit collect them without extra mounts or per-app log rotation scripts.

#### Section B (Command Practice)
1. Without `--refresh`, `argocd-repo-server` may still serve its cached commit from up to 180 seconds ago, so `argocd app diff` can print **nothing** (exit `0`). Force an immediate check with `argocd app get sandbox-mart-auth --refresh` (or `argocd app diff sandbox-mart-auth --hard-refresh`).
2. `configMapGenerator` appends a hash of the ConfigMap's contents (`-7f9c2b8d4m`). Whenever you edit a literal value, Kustomize generates a *new* name and updates the Deployment's `envFrom` reference automatically, forcing Kubernetes to perform a rolling update so Pods receive the new settings.

#### Section C (YAML / API Reading)
1. **`port: "8080"` is wrong**: Prometheus Operator `ServiceMonitor` `endpoints[].port` requires the **port name** (`http`), never the numeric port string `"8080"`.
2. **Two other blockers**: (a) Prometheus instances typically filter which `ServiceMonitor` objects they watch using `serviceMonitorSelector` (for example, requiring `metadata.labels.release: prometheus-stack`), and (b) Prometheus's `ServiceAccount` RBAC must allow reading `Service` and `Endpoints`/`EndpointSlices` in `mart-app`.

#### Section D (Troubleshooting Scenario)
* **Root cause**: First `selfHeal: true` reverted the manual scale. After turning off only `selfHeal`, `automated` remained enabled, so ArgoCD Image Updater's next commit on `develop` triggered a full sync and restored the Git replica count.
* **Correct sequence**: (1) Inspect and save `.spec.syncPolicy.automated` first (`kubectl -n argocd get app sandbox-mart-banking -o yaml | grep -A 4 automated`). (2) Patch `.spec.syncPolicy.automated` to `null` (removing the entire `automated` block). (3) Scale to `0` and do the DB maintenance. (4) Restore the exact saved `automated` block.

#### Section E (Practical Challenge — Reference Solution)
* Tree: `service/mart-notify/base/{kustomization.yaml,deployment.yaml,service.yaml}`, `overlays/sandbox/kustomization.yaml`, `overlays/prod/{kustomization.yaml,patch-replicas.yaml}`.
* `overlays/prod/kustomization.yaml`: references `../../base`, defines `configMapGenerator` with `LOG_LEVEL=warn`, `images:` with `newTag: v1.2.0`, and `patches: [{path: patch-replicas.yaml}]` setting `spec.replicas: 3`.
* ArgoCD `Application`: `spec.source.targetRevision: main`, `spec.source.path: service/mart-notify/overlays/prod`, `spec.syncPolicy.syncOptions: [PruneLast=true]`, and **no** `automated:` key under `syncPolicy` so an operator triggers production syncs intentionally.

---

### Bonus Scenario Quiz (Quick Exam Prep)

**Question 1**: Before a restore on `mart-lab`, you set `selfHeal: false` on every app and scale all `mart-app` deployments to `0`. Around minute 4, `mart-banking` starts again and writes into the half-restored database. What happened?
* A) `selfHeal: false` is ignored by ArgoCD; only the Web UI can disable it.
* B) Image Updater pushed a new tag commit to `develop`; `automated` was still active, so ArgoCD synced the app and restored Git's replica count.
* C) The HorizontalPodAutoscaler scaled it back up because CPU was `0`.
* D) `prune: true` recreated the Deployment after it reached `0` replicas.

**Answer: B**. `selfHeal` only watches *cluster drift*, whereas the `automated` block reacts to *new Git commits*.
* *Why not A?* `selfHeal: false` works via CLI/YAML, it just does not pause Git-triggered syncs.
* *Why not C?* HPA scales up on high load, never from `0` replicas on `0` CPU.
* *Why not D?* `prune` only deletes objects removed from Git; it never scales Deployments up.

**Question 2**: APISIX was installed with `--set replicaCount=4` months ago, without saving that setting to Git. You upgrade from chart `2.14.1` to `2.17.0` using `helm upgrade apisix apisix/apisix --version 2.17.0 -n apisix -f apisix-values.yaml`. Afterward, APISIX drops to 1 replica. Why?
* A) Chart `2.17.0` removed support for multiple replicas.
* B) `-f` starts cleanly from chart defaults plus the file; the unrecorded `--set replicaCount=4` was not in the file and was dropped.
* C) Helm always resets `replicas` to `1` during minor chart upgrades.
* D) ArgoCD `selfHeal` reverted the replica count.

**Answer: B**. Without `--reuse-values`, Helm merges only the new chart defaults and `-f` files. Always extract live overrides first with `helm get values apisix -n apisix` and put them in Git.
* *Why not A or C?* Both chart versions support `replicaCount`, and Helm has no "reset to 1" rule.
* *Why not D?* APISIX here is a Helm release, not managed by an ArgoCD `selfHeal` Application.

**Question 3**: Prometheus has the `NodeClockSkewDetected` rule configured, and cluster nodes jumped `+171` seconds five times a day for months. Yet zero notifications ever arrived. Where is the fault?
* A) `node-exporter` cannot read clocks inside VMware VMs.
* B) Alertmanager's only configured receiver is `"null"`, so every firing alert was dropped silently.
* C) The PromQL rule only runs when Grafana is open in a browser.
* D) SigNoz ClickHouse was down, blocking Prometheus alerts.

**Answer: B**. Prometheus evaluated the rule and sent alerts to Alertmanager, which routed them to `"null"` (a dead-end receiver with no webhook, Slack, or email integration).
* *Why not A?* `node-exporter` read the VM clock accurately (`node_time_seconds` proved every jump).
* *Why not C or D?* Prometheus evaluates alert rules continuously on the server regardless of Grafana or SigNoz.
