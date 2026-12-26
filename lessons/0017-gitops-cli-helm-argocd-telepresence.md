# Lesson 0017: GitOps CLIs — ArgoCD, Helm & Telepresence

> Part of the **human-way command series** (0011–0019). This lesson teaches how to **operate** the three control tools around your manifests: inspecting what **ArgoCD** sees (`k get app`, `argocd app diff`, Image Updater), managing **Helm**-installed infrastructure (APISIX, NATS, SigNoz, `k8s-infra`, Consul, monitoring), and debugging locally with **Telepresence** on `mart-lab` / `dev`. Every command follows the human rule: **at most one pipe (`|`)**, **zero `&&` or `;` chains**, and **zero loops**.

---

## 1. What Is It?

| Tool | Plain-English Definition | What It Owns on Paloma Clusters |
| :--- | :--- | :--- |
| **ArgoCD** | A GitOps controller watching `~/manifests` (`main` / `develop`) that keeps the cluster synchronized to Git automatically. | Every `mart-*` microservice (`production-mart-banking`, etc.) |
| **Helm** | A Kubernetes package manager that combines a chart (templates + defaults) with your `values.yaml` into a versioned *release*. | Infrastructure: APISIX, NATS, SigNoz, `k8s-infra`, Consul, monitoring |
| **Telepresence** | A developer network tunnel that connects your laptop to cluster DNS/Pod IPs and can redirect a Service's traffic to your laptop. | `traffic-manager` Deployment + injected `traffic-agent` sidecars |

* **Category**: GitOps continuous delivery, Kubernetes packaging, and local-to-cluster traffic interception.
* **Problem It Solves**: Stops manual drift on production microservices (ArgoCD), makes complex multi-manifest infrastructure installable and roll-backable with one values file (Helm), and lets developers debug one microservice on their laptop against live dev NATS/Postgres without redeploying Docker images (Telepresence).
* **Everyday Analogy**:
  * **ArgoCD** = a strict building inspector holding the architect's Git blueprints: if someone moves a wall by hand, the inspector puts it back (`selfHeal`).
  * **Helm** = IKEA furniture: a box of pre-cut templates (the chart) plus your custom choices (`apisix-values.yaml`) equals an assembled release stored with numbered revision receipts (`v5`, `v6`, `v7`).
  * **Telepresence** = call forwarding on an office phone: calls to `mart-sales` ring directly on your laptop instead of the cluster Pod.

### ASCII Architecture View

```text
  Git push (~/manifests) ──► ArgoCD (polls ~3m or webhook) ──► Server-Side Apply ──► Cluster matches Git
                                       ▲                                                    │
                                       └────── selfHeal: manual kubectl edit detected ◄─────┘

  Helm: Chart (.tgz) + values file (-f apisix-values.yaml) ──► helm upgrade ──► Secret sh.helm.release.v1.apisix.v7
```

### Mermaid ArgoCD, Helm & Telepresence Ownership View

```mermaid
flowchart LR
    GIT["~/manifests (Git)"] --> ARGO["ArgoCD Controller (ns: argocd)"]
    ARGO -->|"Sync + selfHeal"| APPS["mart-* Apps (ns: mart-app)"]
    IU["ArgoCD Image Updater"] -->|"Commits newTag"| GIT
    VAL["apisix-values.yaml"] --> HELM["Helm CLI (Your Laptop)"]
    HELM -->|"Stores Release Secret"| INFRA["Infra Releases (APISIX, NATS, SigNoz)"]
    DEV["Developer Laptop (telepresence)"] <-->|"Tunnel + Intercept (Lab Only!)"| TM["traffic-manager (ns: ambassador)"]
```

**Plain-text explanation of the diagram**: Two clear ownership lanes keep your clusters sane. First, `mart-*` applications are owned by ArgoCD reading from Git (with Image Updater committing new `newTag:` lines into `~/manifests`). Second, cluster infrastructure like APISIX, NATS, and SigNoz is owned by Helm driven by `*-values.yaml` files kept in Git. Meanwhile, Telepresence operates strictly on `mart-lab` / dev via `traffic-manager` so developers can intercept traffic safely without touching production.

---

## 2. Why Do We Use It?

### Key Benefits
1. **ArgoCD**: Every deploy is a Git commit; drift is healed automatically; `Synced` and `Healthy` status gives instant visibility per service.
2. **Helm**: Third-party infra ships as tested charts; `values.yaml` keeps your customizations small and explicit; `helm history` + `helm rollback` give per-revision recovery.
3. **Telepresence**: Developers run code locally in VS Code/GoLand while talking straight to `store-pg-rw` and `nats.nats-system` inside `mart-lab`.

### When Should You Avoid It?
* **Never mix owners on the same resource**: Do not manage one object with Helm *and* ArgoCD *and* manual `k patch`—pick one owner (apps → ArgoCD; infra → Helm).
* **Never run `telepresence intercept` on production (`config2`)**: Intercepting steals real customer requests onto a laptop. Only ever connect/intercept against `mart-lab` (`~/.kube/config3`).

---

## 3. How Does It Work? (The Mental Model)

### 3.1 ArgoCD Objects & App-of-Apps
* **`Application` CRD** (in namespace `argocd`):
  * `spec.source`: `repoURL` + `path` (e.g. `service/banking/overlays/production`) + `targetRevision` (`main` or `develop`).
  * `spec.destination`: Target cluster + namespace (`mart-app`).
  * `spec.syncPolicy.automated`: `{ prune: true, selfHeal: true }`.
  * `status.sync` (`Synced` / `OutOfSync` / `Unknown`) and `status.health` (`Healthy` / `Progressing` / `Degraded` / `Missing`).
* **App-of-Apps (`production-argocd-apps`)**: Points at `argocd/environments/production/apps` and manages all individual `Application` objects! That is why editing one `Application` directly gets reverted unless you pause `production-argocd-apps` first.
* **Image Updater**: Polls container registries for matching tags (`^latest-[0-9a-f]+$`) and writes `newTag:` commits straight to `service/<svc>/overlays/<env>/kustomization.yaml`.

### 3.2 Helm Releases & Revisions
```text
Chart (apisix-2.14.1.tgz) + Values (defaults + apisix-values.yaml)
       │ helm upgrade --install
       ▼
Release "apisix" in ns apisix, Revision 7  (stored in Secret: sh.helm.release.v1.apisix.v7)
       │ helm rollback apisix 6
       ▼
Revision 8  (new revision holding Revision 6's exact manifests)
```
* **Crucial trap**: Passing `-f values.yaml` *without* `--reuse-values` builds from **chart defaults + your file only**, dropping any earlier `--set` flags. Passing `--reuse-values` merges your `-f` file on top of the previous release's live values (handy, but can hide old drift).

### 3.3 Telepresence Versions & Sidecars
1. `telepresence connect` connects your laptop daemon to `traffic-manager` inside the cluster, giving your laptop cluster DNS and Pod IP routing.
2. `telepresence intercept mart-sales --port 8080:http` injects a `traffic-agent` sidecar into `mart-sales` and routes HTTP traffic to your laptop's `localhost:8080`.
3. **Version rule**: Client and `traffic-manager` versions must match closely (e.g. `2.28.0` ↔ `2.28.0`). Running a `2.31` client against a `2.20` manager or having two `traffic-manager` Helm releases installed (`ambassador` + `telepresence`) causes webhook fights and failed intercepts!

---

## 4. Decision Tree

```text
What GitOps / CLI task do you need?
│
├── "Did my Git push deploy to prod?" ───────────► k get app -n argocd | grep banking   (Synced? Healthy?)
│   ├── Stuck OutOfSync or Unknown? ──────────────► k describe app production-mart-banking -n argocd | grep -A 15 Conditions
│   └── Synced but Degraded? ─────────────────────► Manifests applied fine; check Pods: k get po -n mart-app | grep banking
│
├── "Which image tag will ArgoCD deploy?" ───────► cat ~/manifests/service/banking/overlays/production/kustomization.yaml
│
├── Update Helm infra (APISIX, NATS, SigNoz)?
│   ├── Inspect current user values ──────────────► helm get values apisix -n apisix
│   ├── Preview upgrade safely first ─────────────► helm template ... -f values.yaml  (or helm diff upgrade)
│   ├── Apply upgrade with pinned version ────────► helm upgrade apisix apisix/apisix --version 2.14.1 -n apisix -f apisix-values.yaml
│   └── Roll back broken Helm release ────────────► 1. helm history apisix -n apisix   2. helm rollback apisix <rev> -n apisix
│
└── Debug locally on mart-lab with Telepresence?
    ├── Normal workflow ──────────────────────────► 1. connect → 2. list → 3. intercept → 4. leave → 5. quit
    └── Intercept fails / hangs? ─────────────────► 1. telepresence version   2. helm list -A | grep traffic
```

---

## 5. Tradeoff Analysis

| Aspect | ArgoCD + Kustomize (`mart-*` apps) | Helm CLI (`apisix`, `nats`, `signoz`) | ArgoCD + Helm Chart |
| :--- | :--- | :--- | :--- |
| Source of truth | Git (`~/manifests`) | Laptop `-f values.yaml` + cluster Release Secret | Git (`values.yaml` in Git) |
| Auto-heals manual drift (`selfHeal`) | **Yes** | **No** (manual edits stay until next `helm upgrade`) | **Yes** |
| Rollback mechanism | `git revert <sha>` + push | `helm rollback <release> <rev>` | `git revert <sha>` + push |
| Risk of "who changed prod?" | **Low** (full Git commit log) | **High** (anyone with kubeconfig can run `--set`) | **Low** |
| Where Paloma uses it today | All 14 microservices | Core infrastructure (`apisix`, `nats`, `signoz`, `consul`) | Optional future improvement |

---

## 6. Command Deep Dive

### 6.1 ArgoCD via `kubectl` (90% of Daily Operations)

1. Check all Applications, filter for one service, or show **only** broken/unsynced ones:
   ```bash
   k get app -n argocd
   ```
   ```bash
   k get app -n argocd | grep banking
   ```
   ```bash
   k get app -n argocd | grep -v 'Synced.*Healthy'
   ```
2. Inspect why an Application is `OutOfSync` or `Unknown`:
   ```bash
   k describe app production-mart-banking -n argocd | grep -A 15 Conditions:
   ```
   ```bash
   k get app production-mart-banking -n argocd -o yaml | grep -A 5 'sync:'
   ```
3. Check Image Updater CRs, live image tags, and Image Updater logs:
   ```bash
   k get imageupdaters -A
   ```
   ```bash
   k get app production-mart-banking -n argocd -o yaml | grep -A 3 images
   ```
   ```bash
   k logs deploy/argocd-image-updater-controller -n argocd --tail 100 | grep banking
   ```
4. Force ArgoCD to re-read Git immediately instead of waiting ~3 minutes:
   ```bash
   k annotate app production-mart-banking -n argocd argocd.argoproj.io/refresh=hard --overwrite
   ```
5. Retrieve initial ArgoCD UI admin password (2 steps) and port-forward UI:
   1. Read base64 secret value:
      ```bash
      k get secret argocd-initial-admin-secret -n argocd -o yaml | grep password
      ```
   2. Decode it locally:
      ```bash
      echo '<base64-value>' | base64 -d
      ```
   3. Open UI tunnel to `https://localhost:8443`:
      ```bash
      k port-forward svc/argocd-server 8443:443 -n argocd
      ```

---

### 6.2 ArgoCD CLI (`argocd`)

If you install the `argocd` binary locally:
```bash
argocd login localhost:8443 --insecure --username admin
argocd app list
argocd app get production-mart-banking
argocd app diff production-mart-banking
argocd app sync production-mart-banking
argocd app history production-mart-banking
argocd app set production-mart-banking --sync-policy none
```
* **`argocd app diff`** shows the exact line-by-line drift between Git and live objects—what `selfHeal` would overwrite.

---

### 6.3 Helm — Read-Only Inspection

```bash
helm list -A
helm list -n nats-system
helm status apisix -n apisix
helm get values apisix -n apisix
helm get values apisix -n apisix --all
helm history apisix -n apisix
helm get manifest nats -n nats-system | grep -A 5 'kind: StatefulSet'
helm repo list
helm search repo apisix --versions
```
* `helm get values` shows **only** user-supplied overrides; `--all` merges them with all chart defaults (long).
* `helm history` shows revision numbers, chart versions, and statuses (`deployed`, `superseded`, `failed`, `pending-upgrade`).

---

### 6.4 Helm — Safe Upgrade Workflow (Render → Compare → Upgrade)

1. Enter `~/manifests` and edit your values file:
   ```bash
   cd ~/manifests
   ```
   ```bash
   nano apisix-values.yaml
   ```
2. Render the proposed chart locally into `/tmp/apisix-new.yaml` (**always pin `--version`!**):
   ```bash
   helm template apisix apisix/apisix --version 2.14.1 -n apisix -f apisix-values.yaml > /tmp/apisix-new.yaml
   ```
3. Export the currently running manifests into `/tmp/apisix-live.yaml`:
   ```bash
   helm get manifest apisix -n apisix > /tmp/apisix-live.yaml
   ```
4. Compare before touching the cluster (`diff` shows exactly what changes!):
   ```bash
   diff /tmp/apisix-live.yaml /tmp/apisix-new.yaml
   ```
   *(If you install the `helm-diff` plugin, `helm diff upgrade apisix apisix/apisix --version 2.14.1 -n apisix -f apisix-values.yaml` replaces steps 2–4.)*
5. Run the upgrade and check history:
   ```bash
   helm upgrade apisix apisix/apisix --version 2.14.1 -n apisix -f apisix-values.yaml
   ```
   ```bash
   helm history apisix -n apisix
   ```
   *(Real SigNoz `k8s-infra` upgrade example combining reused cluster values + updated values file: `helm upgrade k8s-infra ~/.cache/helm/repository/k8s-infra-0.16.0.tgz -n signoz --reuse-values -f k8s-infra-values.yaml`—here `-f` overrides keys in reused values.)*

---

### 6.5 Helm — Rollback & Uninstall (`WARNING:`)

```bash
helm rollback apisix 6 -n apisix
helm list -n ambassador -a
```
* Always pass `-a` to `helm list` when troubleshooting—a stuck `pending-upgrade` release blocks all future upgrades until rolled back!
* **`WARNING:` `helm uninstall <release> -n <ns>` deletes the release's Deployments and Services, yet usually leaves behind CRDs and PersistentVolumeClaims (PVCs).** Double-check `k get pvc -n <ns>` afterward if cleaning up completely.

---

### 6.6 Telepresence — Daily Flow (`mart-lab` / Dev Only!)

1. Point at `mart-lab` and verify matching versions **before** connecting:
   ```bash
   export KUBECONFIG=~/.kube/config3
   ```
   ```bash
   telepresence version
   ```
2. Connect your laptop to the cluster network (specifying namespace and manager namespace):
   ```bash
   telepresence connect --namespace mart-app --manager-namespace ambassador
   ```
3. Check status, list interceptable workloads, and verify cluster DNS works from your laptop:
   ```bash
   telepresence status
   ```
   ```bash
   telepresence list
   ```
   ```bash
   curl -s http://mart-banking.mart-app/health
   ```
4. Intercept traffic to your local process (`localhost:8080` → Service port named `http`):
   ```bash
   telepresence intercept mart-sales --port 8080:http
   ```
5. Always stop the intercept and disconnect when finished (so teammates' dev traffic is not stuck pointing at your laptop!):
   ```bash
   telepresence leave mart-sales
   ```
   ```bash
   telepresence quit
   ```
   *(If a stray `traffic-agent` sidecar remains on a workload: `telepresence uninstall mart-sales-consumer-user-sync`.)*

---

### 6.7 Telepresence — Fixing Version & Manager Mismatches

1. Check client, root daemon, user daemon, and Traffic Manager versions:
   ```bash
   telepresence version
   ```
2. Check for duplicate `traffic-manager` installations or competing mutating webhooks:
   ```bash
   helm list -A | grep -i traffic
   ```
   ```bash
   k get deploy -A | grep traffic-manager
   ```
   ```bash
   k get mutatingwebhookconfigurations | grep agent-injector
   ```
   **What you should see**: Exactly **one** `traffic-manager` and **one** `agent-injector` webhook, matching your laptop client minor version (e.g., `v2.28.0`).

---

## 7. Output Line-by-Line & Field-Level Reference Blocks

### 7.1 `k get app -n argocd`
```text
NAME                          SYNC STATUS   HEALTH STATUS
production-mart-banking       Synced        Healthy
production-mart-sales         OutOfSync     Healthy       ← Git ≠ cluster (sync pending or blocked by error)
production-mart-notification  Synced        Degraded      ← Manifests applied fine, Pods/Probes unhealthy!
production-argocd-apps        Synced        Healthy       ← Parent app-of-apps managing all Applications
```
* **`Synced / Healthy`**: Cluster matches Git and workloads are healthy.
* **`OutOfSync / Healthy`**: New Git commit not applied yet (or sync failed—check `Conditions:`).
* **`Synced / Progressing`**: Rolling update currently underway.
* **`Synced / Degraded`**: **Not** an ArgoCD bug—your Pods or Services are failing (`k get po -n mart-app`).
* **`Unknown`**: ArgoCD repo-server cannot read Git (branch deleted, auth failure, or domain URL mismatch).

### 7.2 `helm history apisix -n apisix`
```text
REVISION  UPDATED                   STATUS      CHART          APP VERSION  DESCRIPTION
5         Mon Sep 21 10:02:11 2026  superseded  apisix-2.14.1  3.16.0       Upgrade complete
6         Thu Sep 24 18:40:03 2026  superseded  apisix-2.14.1  3.16.0       Upgrade complete
7         Wed Sep 30 09:12:55 2026  deployed    apisix-2.14.1  3.16.0       Upgrade complete
```

### 7.3 `telepresence version`
```text
Client          : v2.28.0
Root Daemon     : v2.28.0
User Daemon     : v2.28.0
Traffic Manager : v2.28.0     ← Only shown when connected; must stay compatible with Client!
```

### 7.4 Field-Level Reference Blocks (ArgoCD, Helm & Telepresence)

```text
FIELD: Application.spec.syncPolicy.automated (prune, selfHeal)
TYPE: Object (Boolean subfields `prune` and `selfHeal`)
MEANING: Controls whether ArgoCD automatically syncs new Git commits (`automated`), deletes cluster resources removed from Git (`prune`), and reverts manual `kubectl` drift (`selfHeal`).
EXPECTED VALUES: `automated` block present (`{prune: true, selfHeal: true}`) or omitted/null (manual sync only).
EXAMPLE:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
WHY IT EXISTS: Enforces Git as the single source of truth so clusters cannot drift silently or keep orphaned objects.
OPERATIONAL USE: Keep both `true` on `mart-*` apps; temporarily patch `automated: null` (on `production-argocd-apps` first, then target app) during emergencies or DB restores (`pg-sync-prod-to-dev.sh`).
OUTPUT INTERPRETATION: Setting `selfHeal: false` alone still allows `automated` to sync whenever Image Updater pushes a new Git commit!
TROUBLESHOOTING: If `prune: true` runs with a typo in `spec.source.path`, ArgoCD can delete live workloads—always review Application path changes carefully.
RELATED FIELDS: Application.spec.syncPolicy.syncOptions, Application.spec.ignoreDifferences
```

```text
FIELD: Application.spec.ignoreDifferences
TYPE: Array of Objects (ResourceIgnoreDifferences)
MEANING: Tells ArgoCD to ignore specific live fields mutated automatically by cluster controllers or webhooks when calculating `Synced` vs `OutOfSync`.
EXPECTED VALUES: List matching `group`, `kind`, and `jsonPointers` (e.g., `/spec/replicas` for HPA, `/webhooks/0/clientConfig/caBundle` for Cert-Manager).
EXAMPLE:
  ignoreDifferences:
  - group: apps
    kind: Deployment
    jsonPointers:
    - /spec/replicas
WHY IT EXISTS: Without `ignoreDifferences`, an HPA scaling replicas from 2 to 4 causes ArgoCD to mark the app `OutOfSync` and fight the HPA back to 2.
OPERATIONAL USE: Inspect whenever an Application stays permanently `OutOfSync` right after syncing cleanly.
OUTPUT INTERPRETATION: Matching fields stop triggering `OutOfSync` and are skipped by `selfHeal` (when paired with `RespectIgnoreDifferences=true` syncOption).
TROUBLESHOOTING: If an app flips `OutOfSync` seconds after every sync, run `argocd app diff <app>` to spot which controller-owned field changed and add it here.
RELATED FIELDS: Application.spec.syncPolicy.syncOptions (`ServerSideApply=true`, `RespectIgnoreDifferences=true`)
```

```text
FIELD: Helm Release Secret (sh.helm.release.v1.<name>.v<rev>) & --reuse-values vs -f
TYPE: Kubernetes Secret (`type: helm.sh/release.v1`) / CLI Precedence Rule
MEANING: Helm stores every release revision's templates and supplied values inside a gzipped base64 Secret in the release namespace; `-f` vs `--reuse-values` decides how the next upgrade merges values.
EXPECTED VALUES: Passing `-f values.yaml` alone merges chart defaults + `values.yaml`. Passing `--reuse-values` preserves prior release values.
EXAMPLE: helm upgrade apisix apisix/apisix --version 2.14.1 -n apisix -f apisix-values.yaml
WHY IT EXISTS: Enables `helm history` and `helm rollback` without needing an external Helm database.
OPERATIONAL USE: Always store the full values file in Git (`~/manifests/apisix-values.yaml`) and pass `-f` so upgrades never depend on forgotten `--set` history.
OUTPUT INTERPRETATION: If an upgrade unexpectedly resets a setting like `replicaCount`, check `helm get values <rel> -n <ns>` before upgrading—someone used `--set` earlier without saving it to the file!
TROUBLESHOOTING: If a release is stuck in `pending-upgrade` (failed/interrupted Ctrl+C), run `helm list -a` and `helm rollback <rel> <last-deployed-rev>` to unlock it.
RELATED FIELDS: --version, --atomic, --wait
```

```text
FIELD: Helm Hook Annotation ("helm.sh/hook")
TYPE: String Annotation inside Chart Templates
MEANING: Tells Helm to run a resource (usually a `Job` for DB migration or `helm test`) at a specific lifecycle moment instead of normal upgrade order.
EXPECTED VALUES: Comma-separated hooks such as `pre-install`, `post-install`, `pre-upgrade`, `post-upgrade`, `test`, paired with `helm.sh/hook-delete-policy`.
EXAMPLE:
  annotations:
    "helm.sh/hook": pre-upgrade
    "helm.sh/hook-delete-policy": before-hook-creation
WHY IT EXISTS: Lets charts run schema migrations or secret generators before starting new application Pods.
OPERATIONAL USE: Inspected with `helm get manifest <rel> -n <ns> | grep -B 3 -A 5 helm.sh/hook` when an upgrade hangs waiting for a pre/post hook Job.
OUTPUT INTERPRETATION: Note that `helm template` renders hooks by default, whereas ArgoCD translates Helm hooks into ArgoCD Sync Waves (`PreSync`, `Sync`, `PostSync`).
TROUBLESHOOTING: If `helm upgrade` fails with `Job already exists`, check `helm.sh/hook-delete-policy` or delete the leftover finished hook Job.
RELATED FIELDS: helm.sh/hook-weight, helm.sh/hook-delete-policy
```

```text
FIELD: Telepresence --manager-namespace & traffic-agent Sidecar
TYPE: CLI Flag / Mutating Webhook Injection
MEANING: Directs `telepresence connect` to the exact namespace hosting the `traffic-manager` pod, which coordinates `traffic-agent` sidecar injection during `intercept`.
EXPECTED VALUES: Usually `ambassador` or `telepresence` (must match where Helm installed `traffic-manager`).
EXAMPLE: telepresence connect --namespace mart-app --manager-namespace ambassador
WHY IT EXISTS: If two `traffic-manager` releases exist or `traffic-manager` is not in the default `ambassador` namespace, connecting fails or injects conflicting webhooks.
OPERATIONAL USE: Always pass both `--namespace` and `--manager-namespace` explicitly when connecting to `mart-lab`.
OUTPUT INTERPRETATION: `telepresence version` shows `Traffic Manager: v2.28.0` only after a successful connection.
TROUBLESHOOTING: `workload "<svc>.default" not found` means `--namespace mart-app` was omitted; version mismatch or stuck intercepts mean check `helm list -A | grep traffic`.
RELATED FIELDS: MutatingWebhookConfiguration (agent-injector), telepresence uninstall
```

---

## 8. What Can You Change? (Customization)

| Knob | Where You Set It | Effect & Blast Radius |
| :--- | :--- | :--- |
| `syncPolicy.automated.prune` | `Application` YAML | Deletes live cluster objects removed from Git. Off = leftover junk; On = wrong `path` deletes live workloads! |
| `syncPolicy.automated.selfHeal` | `Application` YAML | Auto-reverts manual cluster edits. Disable only temporarily during emergencies. |
| `syncOptions: ServerSideApply=true` | `Application` YAML | Required for huge CRDs (`Cilium`, `Prometheus`); avoid mixing with client-side apply managers. |
| `ignoreDifferences` | `Application` YAML | Stops ArgoCD fighting HPAs or webhook `caBundle` controllers. |
| ImageUpdater `allowTags` & `updateStrategy` | `imageupdaters/mart-all.yaml` | Boundary between environments (`^latest-` prod vs `^develop-` lab). Loosening regex leaks prod code into dev! |
| Helm `--version` | `helm upgrade` flag | Prevents surprise major chart jumps. Always pin it. |
| Helm `--atomic` / `--wait --timeout 10m` | `helm upgrade` flag | `--atomic` auto-rolls back if Pods fail readiness within `--timeout`. |
| Telepresence `--manager-namespace` | `telepresence connect` flag | Selects the single valid `traffic-manager` instance on `mart-lab`. |

---

## 9. Troubleshooting Common Problems

### Scenario 1: Pushed to `main`, Nothing Deployed in ArgoCD
1. **Symptom**: `k get app -n argocd | grep banking` stays `OutOfSync`.
2. **Gather**: `k describe app production-mart-banking -n argocd | grep -A 15 Conditions:` → shows `ComparisonError: authentication required` or `repository not found`.
3. **Hypothesis**: Repository URL changed (`paloma` → `paloma`) or repo secret credentials expired.
4. **Fix**: Update the repository Secret in `argocd` (`k get secret -n argocd -l argocd.argoproj.io/secret-type=repository`), then trigger a hard refresh (`k annotate app production-mart-banking -n argocd argocd.argoproj.io/refresh=hard --overwrite`).

### Scenario 2: `helm upgrade` Fails With `another operation (install/upgrade/rollback) is in progress`
1. **Gather**: `helm list -n apisix -a` → shows `STATUS: pending-upgrade`.
2. **Cause**: A previous `helm upgrade` was interrupted (`Ctrl+C`, VPN drop, or laptop sleep).
3. **Fix**: Run `helm history apisix -n apisix` to find the last `deployed` revision, then `helm rollback apisix <rev> -n apisix` to unlock the release cleanly.

### Scenario 3: Telepresence `intercept` Fails While `connect` Works
1. **Gather**: Run `telepresence version`, `helm list -A | grep -i traffic`, and `k get mutatingwebhookconfigurations | grep agent-injector`.
2. **Hypothesis**: Either client/manager versions differ wildly (`2.31` vs `2.20`) or two `traffic-manager` installations are fighting.
3. **Fix**: Uninstall the old duplicate release, standardize on one manager version (e.g. `2.28.0`), install the matching client, and connect explicitly with `--manager-namespace`.

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) |
| :--- | :--- |
| `OutOfSync` forever after clean sync | `describe app` Conditions; `argocd app diff` (needs `ignoreDifferences`) |
| `Synced / Degraded` | Pods/Services in `mart-app` (`k get po -n mart-app`), **not** ArgoCD |
| `Unknown` on all lab apps at once | Branch deleted in Git (`git ls-remote <repo> refs/heads/develop`) |
| `UPGRADE FAILED: ... field is immutable` | Chart changed Pod selector labels → requires delete + recreate of that resource |
| `rendered manifests contain a resource that already exists` | Resource created manually outside Helm → delete or adopt with Helm annotations |
| `telepresence connect` hangs | Wrong `$KUBECONFIG`, VPN down, or wrong `--manager-namespace` |
| `telepresence intercept` → `no such workload` | Missing `--namespace mart-app` in `telepresence connect` |

---

## 9a. AI → Human Translator

### 9a.1 Listing Every App's Source Path with `custom-columns`
**AI command (for reading, not typing):**
```bash
kubectl -n argocd get applications -o custom-columns=NAME:.metadata.name,PATH:.spec.source.path,REV:.spec.source.targetRevision,SYNC:.status.sync.status,HEALTH:.status.health.status --no-headers
```
**Human version (2 simple steps):**
1. Check cluster sync/health table:
   ```bash
   k get app -n argocd
   ```
2. Check paths directly in Git where they live:
   ```bash
   grep -rn 'path:\|targetRevision' ~/manifests/argocd/environments/production/apps/
   ```

### 9a.2 Searching Everything Named `migrat*` Across the Cluster
**AI command (for reading, not typing):**
```bash
kubectl get all,cronjob,job,pvc,cm,secret,svc,ingress,apisixroute -A 2>/dev/null | grep -i migrat
kubectl get ns | grep -i migrat; kubectl -n argocd get applications | grep -i migrat
```
**Human version (3 separate commands):**
```bash
k get all -A | grep -i migrat
```
```bash
k get job,cj -A | grep -i migrat
```
```bash
k get app -n argocd | grep -i migrat
```

### 9a.3 Searching Inside a Helm `.tgz` Chart Using a Loop
**AI command (for reading, not typing):**
```bash
CHART=~/.cache/helm/repository/apisix-2.14.1.tgz
for f in $(tar -tzf $CHART | grep -iE 'charts/apisix-ingress-controller/templates/.*secret'); do echo "----- $f"; tar -xzOf $CHART "$f"; done 2>/dev/null | grep -nE 'genPrivateKey|lookup|genCA'
```
**Human version (unpack once into `/tmp`, then `grep -rn` normally):**
1. Make scratch folder:
   ```bash
   mkdir -p /tmp/apisix-chart
   ```
2. Unpack chart archive:
   ```bash
   tar -xzf ~/.cache/helm/repository/apisix-2.14.1.tgz -C /tmp/apisix-chart
   ```
3. Search templates cleanly:
   ```bash
   grep -rn 'genCA\|lookup' /tmp/apisix-chart/apisix/charts/apisix-ingress-controller/templates/
   ```

### 9a.4 Helm Upgrade With Output Piped to `tail -5`
**AI command (for reading, not typing):**
```bash
cd ~/manifests && KUBECONFIG=~/.kube/config2 helm -n signoz upgrade k8s-infra ~/.cache/helm/repository/k8s-infra-0.16.0.tgz --reuse-values -f k8s-infra-values.yaml --wait --timeout 10m 2>&1 | tail -5
```
**Human version (never pipe `helm upgrade` through `tail`—if it fails, `tail` hides the error!):**
1. Enter manifests folder and set prod kubeconfig:
   ```bash
   cd ~/manifests
   ```
   ```bash
   export KUBECONFIG=~/.kube/config2
   ```
2. Run upgrade directly so you read the full output:
   ```bash
   helm upgrade k8s-infra ~/.cache/helm/repository/k8s-infra-0.16.0.tgz -n signoz --reuse-values -f k8s-infra-values.yaml
   ```
3. Verify revision history:
   ```bash
   helm history k8s-infra -n signoz
   ```

---

## 10. Key Callouts & Exam Alerts

### ⚠️ Exam Alert
* `helm get values <rel>` prints **only** user-supplied values; pass `--all` to see merged chart defaults too.
* `helm upgrade ... -f new.yaml` **without** `--reuse-values` builds from chart defaults + `new.yaml` only—any previous `--set` values not in `new.yaml` are **dropped**!
* Deleting an ArgoCD `Application` that has `resources-finalizer.argocd.argoproj.io` **deletes its live cluster workloads**. Remove the finalizer first if you only want ArgoCD to stop managing it.
* `argocd app rollback` is refused while `automated` sync is enabled—disable automated sync or (better!) run `git revert` in Git.

### 🧠 Retrieval Practice
1. What is the operational difference between `OutOfSync / Healthy` and `Synced / Degraded`?
2. Why should you always pin `--version` on every `helm upgrade`?
3. Why did setting `selfHeal: false` alone fail to stop `mart-banking` from coming back during a lab DB restore?

### ⚡ Common Mistake
* Running `k patch` on a Helm-managed Service (`apisix-gateway`) and forgetting to copy the setting into `apisix-values.yaml`—next `helm upgrade` wipes it out.
* Editing an ArgoCD `Application` in the UI and wondering why it reverted—`production-argocd-apps` owns it.
* Leaving `telepresence intercept` running on `mart-lab` after logging off ("why does `dev.paloma.example` hit a colleague's dead laptop?").

### 📋 Key Concept
* **One owner per resource, and Git stores the truth.** Microservices belong to ArgoCD (`~/manifests`); infrastructure belongs to Helm (`*-values.yaml` in Git). Manual `kubectl` edits are emergency-only and must be copied back to Git the same day.

### 💡 Pro Tip
* `k get app -n argocd | grep -v 'Synced.*Healthy'` is the fastest one-line health dashboard for every deployment in your cluster.
* Keep every Helm release's values file inside `~/manifests` (`apisix-values.yaml`, `k8s-infra-values.yaml`) so every upgrade is 100% reproducible.

### 🔬 Hands-On Exercise (Read-Only + Lab Safe)
1. Find any ArgoCD apps that are not `Synced / Healthy`:
   ```bash
   k get app -n argocd | grep -v 'Synced.*Healthy'
   ```
2. Inspect Conditions on `production-mart-banking`:
   ```bash
   k describe app production-mart-banking -n argocd | grep -A 10 Conditions:
   ```
3. List all Helm releases across namespaces:
   ```bash
   helm list -A
   ```
4. View user overrides currently applied to APISIX and compare against Git:
   ```bash
   helm get values apisix -n apisix
   ```
   ```bash
   cat ~/manifests/apisix-values.yaml
   ```
5. On `mart-lab` (`export KUBECONFIG=~/.kube/config3`), test a clean Telepresence round-trip:
   ```bash
   telepresence connect --namespace mart-app --manager-namespace ambassador
   ```
   ```bash
   telepresence list
   ```
   ```bash
   telepresence quit
   ```

---

## 11. Cheat Sheet

| Goal | Human-Way Command |
| :--- | :--- |
| All ArgoCD apps | `k get app -n argocd` |
| Unhealthy / unsynced apps | `k get app -n argocd \| grep -v 'Synced.*Healthy'` |
| Why an app is `OutOfSync` | `k describe app X -n argocd \| grep -A 15 Conditions:` |
| Force instant Git refresh | `k annotate app X -n argocd argocd.argoproj.io/refresh=hard --overwrite` |
| Check Image Updaters | `k get imageupdaters -A` |
| Compare Git vs live (Argo CLI) | `argocd app diff X` |
| List all Helm releases | `helm list -A` |
| View live user Helm values | `helm get values R -n NS` |
| View Helm revision history | `helm history R -n NS` |
| Render chart locally before upgrade | `helm template R CHART --version V -n NS -f values.yaml` |
| Upgrade with pinned version + file | `helm upgrade R CHART --version V -n NS -f values.yaml` |
| Roll back Helm release | `helm rollback R N -n NS` |
| Recover `pending-upgrade` lock | `helm list -n NS -a` → `helm rollback R <good-rev> -n NS` |
| Check Telepresence versions | `telepresence version` |
| Connect to lab cluster | `telepresence connect --namespace mart-app --manager-namespace ambassador` |
| Intercept a dev Service | `telepresence intercept SVC --port 8080:http` |
| Stop intercept / disconnect | `telepresence leave SVC` → `telepresence quit` |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check
1. Why is `Synced / Degraded` in ArgoCD **not** fixed by clicking Refresh or Sync? Where do you investigate instead?
2. Explain why passing `-f apisix-values.yaml` without `--reuse-values` is safer long-term than relying on `--set` + `--reuse-values`.
3. What causes `another operation (install/upgrade/rollback) is in progress` in Helm, and how do you clear it safely?

### B. Command Practice (Predict Before Running!)
Predict the outcome **before** checking the Answer Key:
1. You set `selfHeal: false` on `sandbox-mart-auth` (leaving `automated: {}` intact) and scale `mart-auth` to `0` while running a 6-minute Postgres restore. Around minute 4, Image Updater pushes a `develop-*` commit. What happens to `mart-auth`?
2. APISIX previously had `--set replicaCount=4` run manually months ago (never added to `apisix-values.yaml`, which leaves `replicaCount` unset so chart default is `1`). You run `helm upgrade apisix apisix/apisix --version 2.14.1 -n apisix -f apisix-values.yaml`. How many replicas run afterward?

### C. Output Reading
Read this real `k get app -n argocd` output:
```text
NAME                          SYNC STATUS   HEALTH STATUS
production-mart-banking       Synced        Healthy
production-mart-sales         OutOfSync     Healthy
production-mart-notification  Synced        Degraded
```
1. Which application has broken Pods or failing probes right now?
2. Which application has a difference between Git and the cluster, and what single `k describe` command reveals why it has not synced?

### D. Troubleshooting Scenario
**Symptom**: `telepresence connect` succeeds on `mart-lab`, yet `telepresence intercept mart-sales --port 8080:http` fails for every workload. Running `k get deploy -A | grep traffic-manager` prints **two** Deployments (`ambassador/traffic-manager` `v2.20.2` and `telepresence/traffic-manager` `v2.28.0`).
* **Hint 1**: Each `traffic-manager` installs its own `MutatingWebhookConfiguration` (`agent-injector`)!
* **Hint 2**: What happens when two webhooks and mismatched client/manager versions exist?

### E. Practical Challenge
Before upgrading APISIX (`apisix/apisix` version `2.14.1`) in namespace `apisix` with `~/manifests/apisix-values.yaml`, write the 4 numbered human-way commands to:
1. Export the currently running Helm manifest to `/tmp/apisix-live.yaml`.
2. Render the new chart locally to `/tmp/apisix-new.yaml` with `--version 2.14.1`.
3. Diff the two files so you verify only intended changes exist.
4. Run the upgrade and check `helm history`.

### F. Competency Checklist
Before moving to Lesson 0018, verify you can:
- [ ] Read `k get app -n argocd` and distinguish `OutOfSync/Healthy` from `Synced/Degraded` and `Unknown`.
- [ ] Force a hard refresh via `k annotate` and explain why `production-argocd-apps` reverts manual edits to child `Application` objects.
- [ ] Inspect Helm values (`helm get values`), preview upgrades (`helm template` + `diff`), pin `--version`, and recover `pending-upgrade` via `helm rollback`.
- [ ] Connect, intercept, leave, and quit Telepresence safely on `mart-lab` only, and diagnose version/duplicate-manager conflicts.

---

### Multiple-Choice Assessment

#### Question 1
`production-mart-sales` displays `Synced / Degraded` in `k get app -n argocd`. What should you run next?
* A) `k annotate app production-mart-sales -n argocd argocd.argoproj.io/refresh=hard --overwrite`
* B) `k get po -n mart-app | grep sales` followed by `describe`/`logs` on the unhealthy Pod
* C) `helm rollback production-mart-sales 1 -n mart-app`
* D) `k delete app production-mart-sales -n argocd`

#### Question 2
Someone applied `externalTrafficPolicy: Local` on `apisix-gateway` with `k patch svc`. A week later a teammate runs `helm upgrade apisix apisix/apisix --version 2.14.1 -n apisix -f apisix-values.yaml` and client IPs break again (`Cluster` returns). Why?
* A) ArgoCD `selfHeal` reverted it
* B) Helm re-rendered the Service from the chart + `apisix-values.yaml`, which did not contain `externalTrafficPolicy: Local`
* C) Cilium overwrote the Service spec
* D) The original `k patch` syntax was invalid

#### Question 3
`telepresence connect` works on `mart-lab`, but `intercept` fails across all workloads. `k get deploy -A | grep traffic-manager` shows two `traffic-manager` deployments. What is the right fix?
* A) Reboot your laptop
* B) Uninstall the old `traffic-manager` Helm release, standardize on one manager version matching your `telepresence` client, and connect with explicit `--manager-namespace`
* C) Delete the `mart-sales` Deployment
* D) Tell everyone to use `kubectl port-forward` for intercepts

---

## Answer Key

### Section A — Knowledge Check
1. `Synced` means ArgoCD already applied Git's YAML successfully; `Degraded` means the Kubernetes workloads themselves (Pods, Readiness probes, or Services) are unhealthy. Investigate `k get po -n mart-app` and `k describe po` / `k logs --previous`.
2. Relying on `--set` + `--reuse-values` hides settings in cluster Secrets that teammates cannot see in Git, and breaks across chart upgrades if key names change. Keeping everything in `-f values.yaml` inside Git makes upgrades reproducible and code-reviewable.
3. An interrupted `helm install` or `helm upgrade` leaves the release Secret stuck in `pending-upgrade`. List with `helm list -n <ns> -a` and run `helm rollback <release> <last-deployed-rev> -n <ns>` to clear the lock.

### Section B — Command Practice
1. `mart-auth` **scales back up to Git's replica count**! `selfHeal: false` only disables drift healing; `automated` still triggers a sync whenever a new Git commit arrives on `develop`. You must remove the whole `automated` block temporarily (e.g. `{"automated":null}`) during restores.
2. **1 replica!** Without `--reuse-values`, `-f apisix-values.yaml` starts from chart defaults (`replicaCount: 1`) plus `apisix-values.yaml`, dropping the forgotten `--set replicaCount=4`.

### Section C — Output Reading
1. `production-mart-notification` (`Synced / Degraded`—YAML is synced, runtime health is failing).
2. `production-mart-sales` (`OutOfSync`). Run `k describe app production-mart-sales -n argocd | grep -A 15 Conditions:`.

### Section D — Troubleshooting Scenario
* **Root cause**: Two `traffic-manager` deployments install two competing `agent-injector` mutating webhooks and mismatch the client version.
* **Fix**: `helm list -A | grep traffic` → `helm uninstall <old-release> -n <ns>`, match your local `telepresence` binary to the remaining manager's version, and connect with `--manager-namespace`.

### Section E — Practical Challenge
1. `helm get manifest apisix -n apisix > /tmp/apisix-live.yaml`
2. `helm template apisix apisix/apisix --version 2.14.1 -n apisix -f ~/manifests/apisix-values.yaml > /tmp/apisix-new.yaml`
3. `diff /tmp/apisix-live.yaml /tmp/apisix-new.yaml`
4. `helm upgrade apisix apisix/apisix --version 2.14.1 -n apisix -f ~/manifests/apisix-values.yaml` (then `helm history apisix -n apisix`).

### Multiple-Choice Assessment Answers
* **Question 1 — Correct: B**
  * **Why B is right**: `Synced` proves Git was applied cleanly; `Degraded` points to unhealthy Pods/endpoints inside `mart-app`.
  * **Why A is wrong**: Refreshing re-reads Git, which is already `Synced`.
  * **Why C is wrong**: `mart-sales` is managed by ArgoCD/Kustomize, not Helm.
  * **Why D is wrong**: Deleting an ArgoCD Application (with cascade finalizer + prune) can delete the live `mart-sales` service!
* **Question 2 — Correct: B**
  * **Why B is right**: Helm owns `apisix-gateway`; running `helm upgrade -f` resets any field omitted from `apisix-values.yaml` back to chart defaults (`Cluster`).
  * **Why A is wrong**: APISIX is deployed via Helm here, not ArgoCD.
  * **Why C is wrong**: Cilium reads the Service's `externalTrafficPolicy`; it never rewrites it.
  * **Why D is wrong**: It worked for a week, proving the `k patch` syntax worked fine.
* **Question 3 — Correct: B**
  * **Why B is right**: Duplicate `traffic-manager` releases fight via mutating webhooks and cause client/manager version conflicts.
  * **Why A is wrong**: Laptop reboots do not clean up duplicate cluster deployments/webhooks.
  * **Why C is wrong**: Destructive and unrelated to the Telepresence control plane.
  * **Why D is wrong**: `port-forward` opens a local tunnel to the cluster; it does not forward cluster traffic *to* your laptop like `intercept`.
