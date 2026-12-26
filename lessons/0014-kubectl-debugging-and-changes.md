# Lesson 0014: kubectl — Debugging, Ephemeral Containers & Making Safe Changes

> Part of the **human-way command series** (0011–0019). Every command follows the human rule: **at most one pipe (`|`)**, **zero `&&` or `;` chains**, **zero loops**, and about 3 switches per command. Commands in §6.6 onward **modify the cluster**—read the warning before running them on production (`config2`).

---

## 1. What Is It?

Lesson 0013 taught you how to *look* (`get`, `describe`, `explain`). This lesson teaches the second half of `kubectl`: looking **inside** running or crashed workloads (`logs`, `exec`, `cp`, `port-forward`, `attach`, `debug`) and **making controlled changes** (`rollout`, `scale`, `edit`, `patch`, `replace`, `apply --server-side`, `wait`, `diff`, `delete`, `cordon`/`drain`), plus checking permissions safely (`auth can-i --as`) before applying changes.

* **Category**: Workload debugging, ephemeral diagnostics, and imperative/declarative state changes.
* **Problem It Solves**: `get` and `describe` tell you *that* a Pod is broken (`CrashLoopBackOff`). These tools tell you *why* (application logs, container filesystem, live network reachability) and let you fix or safely roll out changes.
* **Where It Is Used**: Every crash investigation in `mart-app`, Postgres/NATS CLI sessions, temporary `port-forward` tunnels to Grafana/NATS, and emergency rollbacks or node maintenance on `knode-01..06`.
* **Everyday Analogy**: Think of an auto mechanic:
  * `k logs --previous` = reading the car's black-box recorder right after the engine stalled.
  * `k exec` = opening the hood while the engine is running.
  * `k debug` = plugging a diagnostic scanner onto the running engine without turning it off (even on a sealed car with no shell inside!).
  * `k port-forward` = a private test-drive track directly from your laptop to one Pod.
  * `k diff` → `k apply` = checking the repair checklist *before* turning a wrench.

### ASCII Architecture View

```text
  READ / DEBUG                                     CHANGE / MUTATE
  ┌────────────────────────────────────────┐       ┌────────────────────────────────────────┐
  │ k logs         ──► /var/log/pods/...   │       │ k rollout      ──► new ReplicaSet      │
  │ k exec / debug ──► container namespace │       │ k scale        ──► .spec.replicas      │
  │ k port-forward ──► local tunnel :port  │       │ k patch / edit ──► live etcd object    │
  │ k cp           ──► tar stream in/out   │       │ k diff/apply   ──► Server-Side Apply   │
  │ k wait         ──► block until Ready   │       │ k cordon/drain ──► node maintenance    │
  └────────────────────────────────────────┘       └────────────────────────────────────────┘
```

### Mermaid Debug & Change Flow View

```mermaid
flowchart TD
    S["Pod Problem Observed"] --> Q1{"Is the Pod crashing?"}
    Q1 -- "Yes (CrashLoopBackOff)" --> L["k logs pod -n ns --previous"]
    Q1 -- "No (Running, wrong behavior)" --> Q2{"Does image have sh?"}
    Q2 -- "Yes" --> EX["k exec -it pod -n ns -- sh"]
    Q2 -- "No (Distroless / minimal)" --> DB["k debug -it pod --image=nicolaka/netshoot --target=app"]
    L --> FIX{"Permanent or Emergency?"}
    EX --> FIX
    DB --> FIX
    FIX -- "Permanent (GitOps)" --> GIT["Edit ~/manifests -> k diff -k -> git push -> ArgoCD"]
    FIX -- "Emergency / Non-Argo" --> IMP["k rollout restart / k patch / k apply --server-side"]
    IMP --> WAIT["k wait / k rollout status"]
```

**Plain-text explanation of the diagram**: Start by checking whether the Pod is crashing. If yes, read `--previous` logs before deleting anything. If it is running, open a shell with `exec`—or attach an **ephemeral debug container** with `k debug` if the production image is distroless (has no `sh`). Once you find the root cause, decide whether the fix belongs in Git (`~/manifests` → `k diff -k` → `git push`) or needs an immediate emergency action (`rollout restart`, `patch`, `cordon`), then verify completion with `k rollout status` or `k wait`.

---

## 2. Why Do We Use It?

### Before vs. After

```text
BEFORE (Blind restarting):
  Pod is CrashLoopBackOff → run `k delete pod` → new Pod crashes again → error log lost!

AFTER (Systematic debugging):
  1. k logs <pod> -n mart-app --previous   → "dial tcp store-pg-rw:5432: connection refused"
  2. Realize Postgres is unreachable, not the app → zero evidence destroyed, solved in 30s.
```

### The GitOps Rule (Read Before Every Mutation!)
Your `mart-*` services are managed by **ArgoCD with `selfHeal: true`**. Any manual edit (`k scale`, `k edit`, `k patch`) you apply directly to an ArgoCD-owned Deployment in `mart-app` is **automatically reverted within ~3 minutes**:

```text
k scale / k edit / k patch on mart-banking  ──►  works for ~3 min  ──►  ArgoCD: "Drift!"  ──►  reverted to Git
```
* **For permanent changes**: Edit `~/manifests`, render, `k diff`, and `git push` (Lesson 0019).
* **When manual commands make sense**: Emergencies (stop bleeding now), pausing ArgoCD first (§6.6), or things ArgoCD does not own (Helm releases, bare debug Pods, `k cordon`/`k drain`).
* **`k rollout restart` exception**: Only bumps a Pod template annotation (`restartedAt`), which ArgoCD allows without reverting—handy for forcing a service to re-read Consul KV config.

### When Should You Avoid It?
* **Never run `k delete pod` before `k logs --previous`**: Deleting the Pod destroys its previous container log file.
* **Never use `k edit` on prod as a "fix"**: Your fix vanishes on the next ArgoCD sync or Helm upgrade.

---

## 3. How Does It Work? (The Mental Model)

### 3.1 Inside `logs`, `exec`, `attach`, and `debug`

```text
k logs         ──► API Server ──► kubelet ──► reads node file /var/log/pods/<pod>/<container>/N.log
k exec         ──► API Server ──► kubelet ──► containerd starts a NEW process inside container namespaces
k attach       ──► API Server ──► kubelet ──► connects directly to PID 1's live stdin/stdout
k debug        ──► API Server ──► kubelet ──► adds an EPHEMERAL container sharing Pod network (+ PID with --target)
k port-forward ──► API Server ──► kubelet ──► streams TCP tunnel from laptop 127.0.0.1:L to Pod :R
```

* **`logs --previous`**: Every container crash/restart rotates the container log file on the node. `--previous` reads the log file from the **previous terminated container**, not the brand-new starting one.
* **`attach` warning**: Unlike `exec`, `k attach` hooks your keyboard straight into the running main process (PID 1). Pressing `Ctrl+C` while attached can send `SIGINT` and **kill the production container**! Prefer `k logs -f` to read output and `k exec` to run commands; use `attach` only for interactive single-process jobs/containers meant for stdin.
* **`kubectl debug` (GA in Kubernetes v1.25+)**: Many modern images (Distroless, scratch Go binaries) have **no `sh`, no `wget`, no `ls`**. `k debug` injects a temporary **ephemeral container** (e.g. `nicolaka/netshoot` or `busybox`) directly into the running Pod's network namespace—so `localhost`, Pod IP, DNS, and NetworkPolicy match the real Pod **without restarting it**. Adding `--target=<container>` also lets it see the app container's process list and filesystem (`/proc/<pid>/root`).

### 3.2 `apply` vs `replace` vs `patch` vs Server-Side Apply (`--server-side`)

* **Client-Side `apply`** (classic default): `kubectl` stores your last-applied YAML inside a huge `kubectl.kubernetes.io/last-applied-configuration` annotation on the object, computes a 3-way diff on your laptop, and sends a patch. Can hit annotation size limits (`262144` bytes) on big CRDs (`Cilium`, `Prometheus`, `Apisix`).
* **Server-Side Apply (`--server-side`, GA in Kubernetes v1.22+)**: The **API Server** computes the diff and records **who owns each field** inside `.metadata.managedFields` (e.g., `kubectl-client-side-apply`, `argocd-controller`, `kube-controller-manager`).
  * Prevents two tools from silently overwriting each other's fields (returns a `Conflict` unless you explicitly pass `--force-conflicts`).
  * No giant annotation limit—ArgoCD uses `ServerSideApply=true` for large CRDs!
* **`replace`**: Overwrites the **entire** object specification with your YAML file. Dangerous if controllers added fields (like `clusterIP` on Services), and fails with `409 Conflict` if `resourceVersion` changed. Use `replace --force` only when immutable fields (`spec.selector`) must be recreated (causes brief downtime!).
* **`patch`**: Sends a partial update directly without needing the whole YAML file:
  * **Strategic Merge Patch** (default for native K8s resources): Smartly merges lists by key (e.g. matches `containers` by `name:`). Does **not** work on CRDs!
  * **JSON Merge Patch (`--type=merge`)**: Simple JSON object merge; replaces entire arrays if touched. Works on CRDs (`argocd` Application!).
  * **JSON Patch (`--type=json`)**: Array of exact operations (`op: replace`, `path: /spec/ports/0/nodePort`).

---

## 4. Decision Tree

```text
What do you need to do?
│
├── Inspect a crashing Pod (CrashLoopBackOff) ─────► k logs <pod> -n Y --previous
├── Watch live logs of a healthy/running Pod ────────► k logs deploy/X -n Y -f --tail 100
├── Run commands inside a Pod that HAS sh/bash ──────► k exec -it <pod> -n Y -- sh
├── Debug a distroless Pod (NO sh inside!) ──────────► k debug -it <pod> -n Y --image=nicolaka/netshoot --target=<c>
├── Copy a dump/file out of a Pod ───────────────────► k cp <ns>/<pod>:/tmp/file ./file -c <container>
├── Reach an internal UI/DB from your laptop ────────► k port-forward svc/X 3000:80 -n Y
├── Test RBAC permissions before acting ─────────────► k auth can-i patch svc -n apisix --as=<user-or-sa>
│
└── Make a safe cluster change
    ├── Preview difference vs live cluster first! ───► k diff -k <dir>   (or k diff -f file.yaml)
    ├── Test YAML syntax & admission without saving ► k apply -f file.yaml --dry-run=server
    ├── Apply declaratively (CRDs / modern default) ► k apply --server-side -f file.yaml
    ├── Wait cleanly in automation/scripts ──────────► k wait --for=condition=Available deploy/X -n Y --timeout=120s
    ├── Restart pods cleanly (reload Consul/TLS) ────► k rollout restart deploy/X -n Y
    ├── Emergency undo of last Deployment rollout ───► k rollout undo deploy/X -n Y
    ├── Permanent production change ─────────────────► Edit ~/manifests → render → k diff -k → git push
    └── Node OS / disk maintenance ──────────────────► k cordon <node> → k drain <node> --ignore-daemonsets --delete-emptydir-data
```

---

## 5. Tradeoff Analysis

| Change Method | Speed | Survives ArgoCD `selfHeal`? | Field Ownership Safety | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| `k edit` | Fast | **No** (reverted in ~3m) | Low (manual) | Quick inspection or 2-minute emergency relief |
| `k patch` | Fast & scriptable | **No** (reverted) | Partial | Toggling one field (`externalTrafficPolicy`, pausing Argo) |
| `k scale` | Instant | **No** (if `replicas` in Git) | Low | Temporarily stopping a consumer during incident |
| `k rollout restart` | Instant | **Yes** (annotation ignored) | Safe | Reloading Consul KV or rotated TLS secrets |
| `k apply -f` (Client-Side) | Medium | Only if Git matches | Uses annotation | Simple native labs; fails on >256 KB CRDs |
| `k apply --server-side` | Medium | Only if Git matches | **Best** (`managedFields`) | Large CRDs, multi-manager objects, GitOps sync |
| `k replace --force` | Slow (downtime!) | Only if Git matches | Overwrites object | Replacing immutable fields (`spec.selector`) in labs |
| Git push to `~/manifests` | ~1–3 min | **Yes (is the source)** | Full Git audit log | **Every permanent production change** |

---

## 6. Command Deep Dive (Ordered by Daily Use)

### 6.0 Complete Command & Flag Reference Table

| Command / Flag | Plain-English Meaning | When You Use It |
| :--- | :--- | :--- |
| `logs <pod>` | Print container `stdout` + `stderr` | Always your first debug command |
| `-f` | Follow (stream new lines live; `Ctrl+C` stops) | Watching live errors |
| `--tail N` | Print only the last `N` lines | Avoid dumping 50 MB of old logs |
| `--since 10m` | Only logs from the last 10 minutes | "What happened right when the alert fired?" |
| `--previous` (`-p`) | Logs from the **previous** crashed container run | `CrashLoopBackOff` investigation |
| `-c <container>` | Pick container inside multi-container Pod | `-c postgres` in `store-pg-1` |
| `-l app=X` | Combine logs from all Pods matching label | Seeing both replicas of `mart-banking` |
| `deploy/X` | Let `kubectl` pick one Pod of the Deployment | Avoids copying stale Pod hashes |
| `--timestamps` | Prepend RFC3339 timestamps to every log line | Apps that forget to print timestamps |
| `exec -it X -- sh` | Interactive shell inside container | Exploring env, filesystem, internal DNS |
| `exec X -- cmd` | Run one command inside container and exit | `-- env`, `-- df -h` |
| `exec -i X -- cmd < file` | Feed local file as `stdin` (no `-t`!) | `psql < init-db.sql` |
| `debug -it X --image=...` | Attach ephemeral debug container to Pod (v1.25+ GA) | Troubleshooting distroless Pods without restart |
| `port-forward svc/X L:R` | Forward `127.0.0.1:L` on laptop to Service port `R` | Grafana, NATS exporter, Postgres |
| `cp ns/pod:/src ./dst` | Copy files between container and laptop | Exporting dumps or configs |
| `run tmp --rm -it --image=...` | Throwaway diagnostic Pod deleted on exit | `nicolaka/netshoot`, `curlimages/curl` |
| `rollout status/restart/undo` | Monitor, restart, or roll back Deployments | Deploys and emergencies |
| `scale --replicas=N` | Change Pod count on Deployment/StatefulSet | Stopping a broken consumer |
| `edit` | Open live object YAML in `$KUBE_EDITOR` (`nano`) | Inspecting/emergency hotfix |
| `patch --type=... -p '{...}'` | Partial field update (`strategic`, `merge`, `json`) | One-field surgical updates |
| `diff -f / -k` | Preview exact diff against live cluster | **Always run before `apply`!** |
| `apply --server-side` | Apply declaratively with server-side field ownership | Large CRDs, modern safe apply |
| `--dry-run=client` / `server` | Test YAML generation or server validation without saving | Generating YAML (`client`) or testing RBAC/webhooks (`server`) |
| `wait --for=condition=...` | Block until condition (`Ready`, `Available`) or `delete` | Safe scripting instead of `sleep 30` |
| `auth can-i --as=...` | Test RBAC permissions as a specific user or ServiceAccount | Verifying least privilege safely |
| `cordon` / `uncordon` / `drain` | Mark node unschedulable / safely evict Pods | Kernel reboots & disk maintenance |

---

### 6.1 Daily #1 — Reading Logs (`logs`)

1. Stream the last 100 lines of a specific Pod or Deployment:
   ```bash
   k logs mart-banking-7cdb77b766-xgv4c -n mart-app -f --tail 100
   ```
   ```bash
   k logs deploy/mart-banking -n mart-app --tail 200
   ```
2. Read the crash reason from a `CrashLoopBackOff` container:
   ```bash
   k logs mart-banking-7cdb77b766-xgv4c -n mart-app --previous
   ```
3. Read logs from all replicas together, or pick the `postgres` container in CNPG:
   ```bash
   k logs -l app=mart-banking -n mart-app --tail 50
   ```
   ```bash
   k logs store-pg-1 -n mart-app -c postgres --tail 100
   ```
4. Filter by recent time window:
   ```bash
   k logs deploy/mart-sales-consumer-pay-status-checked -n mart-app --since 15m
   ```

---

### 6.2 Daily #2 — Running Commands Inside Containers (`exec`)

1. Open an interactive shell inside a container that has `sh`:
   ```bash
   k exec -it mart-pay-connector-5ddffb9cd9-sz7xh -n mart-app -- sh
   ```
   Useful checks once inside (run one at a time):
   ```bash
   env
   wget -S -O- http://mart-pay-beta-provider:80/health
   nslookup store-pg-rw.mart-app.svc.cluster.local
   nc -zv nats.nats-system 4222
   cat /etc/resolv.conf
   exit
   ```
   *(Everything before `--` belongs to `kubectl`; everything after `--` runs inside the container.)*

2. Run one non-interactive command and return immediately:
   ```bash
   k exec store-pg-1 -n mart-app -c postgres -- df -h /var/lib/postgresql/data
   ```
   ```bash
   k exec deploy/mart-banking -n mart-app -- env
   ```

3. Feed a local SQL file into Postgres via `stdin` (**use `-i`, never `-t`**):
   ```bash
   k exec -i store-pg-1 -n mart-app -c postgres -- psql -U postgres -d postgres < ~/mart-snapshot-deploy/init-db.sql
   ```
   **Why no `-t`**: `-t` allocates an interactive keyboard terminal, which corrupts file redirections and prints `Unable to use a TTY - input is not a terminal`.

---

### 6.3 Weekly — Port-Forwarding & Copying Files (`port-forward`, `cp`)

1. Open a private tunnel from your laptop (`127.0.0.1:<local>`) to a Service or Pod (`<remote>`):
   ```bash
   k port-forward svc/grafana 3000:80 -n monitoring
   ```
   ```bash
   k port-forward svc/nats-exporter 7777:7777 -n nats-system
   ```
   ```bash
   k port-forward pod/store-pg-1 15432:5432 -n mart-app
   ```
   **How to read `3000:80`**: Left (`3000`) = your laptop port (`http://localhost:3000`). Right (`80`) = the Service port inside the cluster. Runs until you press `Ctrl+C`.

2. Copy a file out of a specific container (`-c`) cleanly:
   ```bash
   k cp mart-app/store-pg-1:/tmp/ledger.dump ./ledger.dump -c postgres
   ```

---

### 6.4 Weekly — Throwaway Pods & Ephemeral Debug Containers (`run`, `debug`)

1. Launch a throwaway `netshoot` or `curl` Pod inside the namespace (`--rm` deletes it when you exit):
   ```bash
   k run tmp-netshoot --rm -it --image=nicolaka/netshoot -n mart-app -- bash
   ```
   ```bash
   k run tmp-curl --rm -it --image=curlimages/curl -n mart-app -- sh
   ```

2. **Attach an ephemeral container to an existing Distroless Pod (`k debug`, GA in K8s v1.25+)**:
   When a Go/Distroless Pod has no `sh` and you need to inspect its exact network interface or `/proc` filesystem without restarting the Pod:
   ```bash
   k debug -it mart-banking-7cdb77b766-xgv4c -n mart-app --image=nicolaka/netshoot --target=mart-banking
   ```
   **What you should see**: An interactive shell attached inside the live Pod's network namespace. (`--target=mart-banking` enables process namespace sharing so you can even inspect `/proc/1/root` or run `ss -tlnp` on the Pod's sockets!) Note that ephemeral containers stay listed in `pod.spec.ephemeralContainers` until that Pod is replaced.

3. **Debug a node's host filesystem** (creates a `node-debugger-*` Pod—always delete it afterward!):
   1. Start the node debug shell (`/host` mounts the node's `/` drive):
      ```bash
      k debug node/knode-02 -it --image=busybox
      ```
   2. After exiting, find and delete the leftover `node-debugger-*` Pod:
      ```bash
      k get po -A | grep node-debugger
      ```
      ```bash
      k delete pod node-debugger-knode-02-<suffix> -n default
      ```

---

### 6.5 Changes #1 — Rollouts & Scaling (`rollout`, `scale`)

1. Restart one or several Deployments cleanly (e.g. to reload Consul config):
   ```bash
   k rollout restart deploy/mart-banking -n mart-app
   ```
   ```bash
   k rollout restart deploy mart-banking mart-banking-consumer-heading-sync mart-banking-consumer-purchase-unconfirmed -n mart-app
   ```
2. Watch rollout completion and verify exit status:
   ```bash
   k rollout status deploy/mart-banking -n mart-app
   ```
3. Inspect revision history and undo an emergency bad deploy:
   ```bash
   k rollout history deploy/mart-banking -n mart-app
   ```
   ```bash
   k rollout history deploy/mart-banking -n mart-app --revision=5
   ```
   ```bash
   k rollout undo deploy/mart-banking -n mart-app
   ```
   *(Remember: under ArgoCD `selfHeal`, `undo` is temporary until you revert the tag or commit in Git!)*

4. Scale a Deployment (`pods` cannot be scaled—always check `ownerReferences` first!):
   ```bash
   k scale deploy mart-banking-consumer-sales-profit --replicas=0 -n mart-app
   ```

---

### 6.6 Changes #2 — `edit`, `patch`, `replace`, `diff`, `apply --server-side`, `wait`, `auth can-i --as`

1. Check RBAC permissions before making or automating a change (safe read-only):
   ```bash
   k auth can-i patch services -n apisix --as=system:serviceaccount:mart-app:default
   ```

2. Open live object in `nano` (emergency/inspection):
   ```bash
   export KUBE_EDITOR=nano
   k edit deploy mart-banking -n mart-app
   ```

3. Surgical one-field patch (`strategic` default vs `--type=merge` for CRDs):
   ```bash
   k patch svc apisix-gateway -n apisix -p '{"spec":{"externalTrafficPolicy":"Local"}}'
   ```
   **Pausing ArgoCD `selfHeal` before an emergency experiment (2 mandatory steps, because `production-argocd-apps` owns every Application)**:
   1. Pause the parent app-of-apps first:
      ```bash
      k patch app production-argocd-apps -n argocd --type merge -p '{"spec":{"syncPolicy":{"automated":null}}}'
      ```
   2. Pause the specific Application you are debugging:
      ```bash
      k patch app production-mart-notification -n argocd --type merge -p '{"spec":{"syncPolicy":{"automated":null}}}'
      ```

4. **Dry-run, Diff, Server-Side Apply, and Wait (The Safe Change Workflow)**:
   1. Generate YAML safely without touching any cluster (`--dry-run=client`):
      ```bash
      k create deploy test-web --image=nginx --dry-run=client -o yaml > test-web.yaml
      ```
   2. Validate against real admission webhooks & schemas without saving (`--dry-run=server`):
      ```bash
      k apply -f test-web.yaml --dry-run=server
      ```
   3. Preview exact changes against live cluster (`diff` exits `0` if identical, `1` if changes exist, `>1` on error):
      ```bash
      k diff -k ~/manifests/service/banking/overlays/production
      ```
   4. Apply with **Server-Side Apply** (records field ownership in `managedFields`; handles large CRDs cleanly):
      ```bash
      k apply --server-side -f store-pg-cluster.yaml
      ```
   5. Wait cleanly until Deployment is available (no `sleep 30` guessing!):
      ```bash
      k wait --for=condition=Available deploy/test-web -n default --timeout=120s
      ```

5. **`WARNING:` Destructive commands (`replace --force` and `delete --force`)**:
   * `k replace --force -f file.yaml` **deletes and recreates** the object (causing downtime!). Only use when an immutable field like `spec.selector` must change in a lab.
   * `k delete pod X -n Y --grace-period=0 --force` skips graceful shutdown and kubelet confirmation. **Never** run on a StatefulSet (`store-pg`, `nats`) unless the node is confirmed powered off—otherwise two Pods can run with the same identity and corrupt data!

---

### 6.7 Changes #3 — Node Maintenance (`cordon`, `drain`, `uncordon`)

**`WARNING:` Draining evicts live Pods from the node. On Cilium L2 + `externalTrafficPolicy: Local`, remove the VIP label (`apisix.paloma.example/l2-`) BEFORE draining the lease holder (Lesson 0006)!**

1. Stop new Pods from scheduling onto `knode-02`:
   ```bash
   k cordon knode-02
   ```
2. Safely evict existing Pods (respecting PodDisruptionBudgets):
   ```bash
   k drain knode-02 --ignore-daemonsets --delete-emptydir-data --timeout=5m
   ```
   * `--ignore-daemonsets`: DaemonSets (`cilium`, `node-exporter`) are pinned to every node and cannot be evicted—`drain` refuses to run without this flag.
   * `--delete-emptydir-data`: Pods using scratch `emptyDir` volumes lose that temporary data—read the Pod list first.
   * **Trap**: Pods backed by `local-path` PVCs (MinIO, SigNoz ClickHouse) **cannot move** to another node; they stay `Pending` until `knode-02` returns and is uncordoned.
3. Re-enable scheduling after maintenance:
   ```bash
   k uncordon knode-02
   ```

---

### 6.8 Safe, Idempotent Scripting Principles (Ch 27)

When you put `kubectl` commands inside a deploy/sync script (such as `pg-sync-prod-to-dev.sh`):
1. **Idempotency**: Running the script twice must yield the same safe state. Use `k apply` (not `k create`, which fails with `AlreadyExists` on run #2!).
2. **Never blindly `sleep`**: Use `k wait --for=condition=Ready pod -l app=X --timeout=120s` or `k rollout status`.
3. **Validate before mutating**: Run `k diff` or `--dry-run=server` first; remember `k diff` returns exit `1` when differences exist, so scripts using `set -e` must handle `diff` exit codes explicitly.
4. **Always restore state on failure**: If a script pauses ArgoCD `automated` sync before a database restore, pair it with cleanup logic so a crash mid-script does not leave auto-sync disabled forever.

---

## 7. Output Line-by-Line & Field-Level Reference Blocks

### 7.1 `k rollout status`
```text
Waiting for deployment "mart-banking" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "mart-banking" rollout to finish: 1 old replicas are pending termination...
deployment "mart-banking" successfully rolled out
```
If it stalls on line 1 for >60s, open a second terminal, run `k get po -n mart-app | grep banking`, and `k describe po <newest-pod>` to see why the new Pod is not `Ready`.

### 7.2 `k describe po` → `Last State` (After a Crash)
```text
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       OOMKilled          ← Or Error / Completed
      Exit Code:    137                ← 137 = SIGKILL/OOM (128+9), 1 = app error, 143 = SIGTERM (128+15)
      Started:      Thu, 01 Oct 2026 10:00:01
      Finished:     Thu, 01 Oct 2026 10:00:31
    Restart Count:  6
```

### 7.3 `k diff -k`
```text
-        image: git.paloma.example:5050/mart/banking:latest-e2b1dff5
+        image: git.paloma.example:5050/mart/banking:latest-9a1c0b77
```
`-` = currently live in the cluster; `+` = what will replace it after apply. Empty output (exit `0`) = cluster already matches.

### 7.4 Field-Level Reference Blocks

```text
FIELD: .metadata.managedFields
TYPE: Array of Objects (ManagedFieldsEntry)
MEANING: Records which field manager (e.g., `kubectl-client-side-apply`, `argocd-controller`, `kube-controller-manager`) owns each specific YAML field in the live object.
EXPECTED VALUES: Maintained automatically by the API Server (Server-Side Apply); hidden by default in `k get -o yaml` on newer kubectl unless `--show-managed-fields` is passed.
EXAMPLE:
  managedFields:
  - manager: argocd-controller
    operation: Apply
    apiVersion: apps/v1
    fieldsType: FieldsV1
    fieldsV1: {"f:spec":{"f:replicas":{}}}
WHY IT EXISTS: Prevents silent overwrites when multiple controllers (such as HPA changing `replicas` while ArgoCD manages `image`) touch the same object.
OPERATIONAL USE: Inspect with `k get deploy mart-banking -n mart-app -o yaml --show-managed-fields` when debugging Server-Side Apply conflicts.
OUTPUT INTERPRETATION: Shows exact manager name (`operation: Apply` vs `Update`) and JSON field tree (`f:spec`) that manager owns.
TROUBLESHOOTING: Seeing `Apply failed with 1 conflict: conflict with "kubectl-edit" using apps/v1: .spec.replicas` means a human hand-edited a field ArgoCD expects to own—pass `--force-conflicts` in ArgoCD or revert the manual edit.
RELATED FIELDS: .metadata.resourceVersion, --server-side, --field-manager
```

```text
FIELD: .spec.ephemeralContainers
TYPE: Array of Objects (EphemeralContainer)
MEANING: Lists temporary troubleshooting containers injected into a running Pod via `kubectl debug` without recreating the Pod.
EXPECTED VALUES: Optional array; added via the `/ephemeralcontainers` subresource only (cannot be defined in initial Deployment YAML).
EXAMPLE:
  ephemeralContainers:
  - name: debugger-x9k2p
    image: nicolaka/netshoot
    targetContainerName: mart-banking
    stdin: true
    tty: true
WHY IT EXISTS: Production images should be minimal/distroless without shells or `curl`, so operators need a safe way to attach tools to live broken Pods.
OPERATIONAL USE: Created automatically by `k debug -it <pod> --image=nicolaka/netshoot --target=<app>`.
OUTPUT INTERPRETATION: Visible in `k describe po <pod>` under `Ephemeral Containers:`; stays attached until the Pod itself terminates.
TROUBLESHOOTING: If `k debug` hangs at `Pulling image`, check registry mirrors on the node (Lesson 0002) or use a cached image (`busybox` / internal mirror).
RELATED FIELDS: .spec.containers, .status.ephemeralContainerStatuses
```

```text
FIELD: .status.containerStatuses[*].lastState.terminated.exitCode
TYPE: Integer
MEANING: The Linux process exit code returned by the container the last time it stopped or was killed.
EXPECTED VALUES: 0 (clean exit), 1–127 (application error), 137 (128+9 SIGKILL, typically OOMKilled), 143 (128+15 SIGTERM, graceful stop).
EXAMPLE: exitCode: 137
WHY IT EXISTS: Distinguishes an application code panic/config error (Exit 1) from kernel Out-Of-Memory termination (Exit 137) or normal shutdown (Exit 143).
OPERATIONAL USE: Checked in `k describe po` right after seeing `CrashLoopBackOff` or rising `RESTARTS`.
OUTPUT INTERPRETATION: `Reason: OOMKilled` + `Exit Code: 137` means raise memory `limits`; `Error` + `Exit Code: 1` means read `k logs --previous`.
TROUBLESHOOTING: Never assume Exit 137 is always OOM—a container whose liveness probe failed and ignored SIGTERM for `terminationGracePeriodSeconds` also gets SIGKILL (137), so always read `Reason:` too!
RELATED FIELDS: .spec.containers[*].resources.limits.memory, .spec.terminationGracePeriodSeconds
```

```text
FIELD: .spec.terminationGracePeriodSeconds
TYPE: Integer (seconds)
MEANING: Maximum time Kubernetes waits between sending SIGTERM (graceful shutdown) and sending SIGKILL (force kill) when deleting or replacing a Pod.
EXPECTED VALUES: Non-negative integer; defaults to `30` seconds if omitted.
EXAMPLE: terminationGracePeriodSeconds: 30
WHY IT EXISTS: Gives web servers and NATS consumers time to finish in-flight HTTP requests or ack messages before being killed.
OPERATIONAL USE: Raise on slow-draining payment/database workers; inspect when Pods take ~30s to terminate during rollouts.
OUTPUT INTERPRETATION: If a Pod always takes exactly 30s to disappear, the app is ignoring `SIGTERM` and waiting out the grace timer before getting `SIGKILL`.
TROUBLESHOOTING: Setting `--grace-period=0 --force` on `k delete pod` bypasses this wait and removes the API entry immediately—risky for StatefulSets (`store-pg`, `nats`).
RELATED FIELDS: .spec.containers[*].lifecycle.preStop, .metadata.finalizers
```

---

## 8. What Can You Change? (Customization)

| Knob | Where You Set It | Default | Blast Radius |
| :--- | :--- | :--- | :--- |
| `KUBE_EDITOR` | `~/.bashrc` | `vi` | Terminal only (`export KUBE_EDITOR=nano` for `k edit`). |
| `--grace-period` on `delete` | Per command | Pod's `terminationGracePeriodSeconds` (`30s`) | `--grace-period=0 --force` skips cleanup; last resort for stuck `Terminating` Pods on dead nodes. |
| `drain --timeout` | Per command | Forever (waits indefinitely) | Always pass `--timeout=5m` so a PDB block fails visibly instead of hanging silently. |
| `revisionHistoryLimit` | Deployment `.spec` | `10` old ReplicaSets | Controls how many past revisions `k rollout undo` can reach. |
| `logs --max-log-requests` | Per command | `5` concurrent streams | Needed when running `k logs -l app=X` across more than 5 Pods. |
| Container log rotation | Kubelet `containerLogMaxSize` | `10Mi` | `--previous` only holds the last rotated log before deletion. |

---

## 9. Troubleshooting Common Problems

### Scenario 1: `CrashLoopBackOff` Right After a Deploy
1. **Symptom**: `k get po -n mart-app | grep banking` shows restarts climbing (`0/1 CrashLoopBackOff`).
2. **Gather**: Run `k logs <pod> -n mart-app --previous` (before deleting anything!) → sees `consul: ACL not found` or `dial tcp: connection refused`.
3. **Hypothesis**: Wrong `CONSUL_KEY`/`CONSUL_TOKEN` in the overlay, or a missing key in Consul.
4. **Test**: Inspect the Pod's environment key paths (never print tokens publicly):
   ```bash
   k exec deploy/mart-banking -n mart-app -- env | grep CONSUL_KEY
   ```
5. **Fix**: Fix the overlay in `~/manifests` and push. For immediate emergency relief while fixing Git, `k rollout undo deploy/mart-banking -n mart-app`.

### Scenario 2: "I Scaled a Broken Consumer to 0, and 3 Minutes Later It Came Back!"
1. **Symptom**: `mart-sales-consumer-...` restarted itself after `k scale --replicas=0`.
2. **Hypothesis**: ArgoCD `selfHeal: true` saw cluster `replicas: 0` differed from Git `replicas: 1` and reverted it.
3. **Fix**:
   * **Permanent removal**: Add a `$patch: delete` file or set `replicas: 0` in `~/manifests` and push (Lesson 0019).
   * **Temporary experiment**: Pause ArgoCD automated sync on `production-argocd-apps` and the target Application first (§6.6).

### Scenario 3: Pod Stuck in `Terminating` for 20 Minutes
1. **Gather**: `k describe po <pod> -n <ns>` → check which node it is on and check `Finalizers:` in `k get po <pod> -n <ns> -o yaml | grep -A 5 finalizers`.
2. **Check causes**:
   * **Node `NotReady` / powered off**: Kubelet cannot report back that the container exited. Bring the node back, or (if confirmed dead) run `k delete pod <pod> -n <ns> --grace-period=0 --force`.
   * **App ignoring `SIGTERM`**: Wait up to `terminationGracePeriodSeconds`.
   * **PVC finalizer (`kubernetes.io/pvc-protection`)**: On a PVC, this means a Pod is still referencing that PVC.

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) |
| :--- | :--- |
| `Exit Code 137` + `Reason: OOMKilled` | Memory limit too low or memory leak |
| `Exit Code 1` | Application startup/runtime error → `k logs X --previous` |
| `Exit Code 143` | `SIGTERM` — normal rollout stop or liveness probe failure |
| `unable to upgrade connection: container not found` | Wrong `-c <name>`, or container is mid-crash/restarting |
| `OCI runtime exec failed: exec: "bash": not found` | No `bash` in image → try `sh`, or use `k debug --image=nicolaka/netshoot` |
| `cannot exec into a container in a completed pod` | Job finished (`Completed`) — read `k logs` instead of `exec` |
| Manual change reverted after ~3 minutes | ArgoCD `selfHeal: true` |
| `drain` hangs: `violate the pod's disruption budget` | PodDisruptionBudget (`k get pdb -A`) blocking eviction |
| `port-forward`: `address already in use` | Another process uses that local port — pick another left-hand port |

---

## 9a. AI → Human Translator

### 9a.1 Capturing a Pod Name into `$M` and Running `sh -c`
**AI command (for reading, not typing):**
```bash
export KUBECONFIG=~/.kube/config2; M=$(kubectl -n minio get pod -l app=minio -o name); kubectl -n minio exec $M -- sh -c 'df -h /export; du -sh /export/* 2>/dev/null; ls /export' 2>&1
```
**Piece-by-piece breakdown**: ① Set prod kubeconfig (`;`). ② Capture `pod/<name>` into `$M` via subshell `$(...)` (`;`). ③ Run 3 disk commands inside `$M` via `sh -c`.
**Human version (2 clean steps):**
1. Open a shell directly on the Deployment (`deploy/minio` avoids copying Pod names!):
   ```bash
   export KUBECONFIG=~/.kube/config2
   ```
   ```bash
   k exec -it deploy/minio -n minio -- sh
   ```
2. Run each command inside and read each output:
   ```bash
   df -h /export
   du -sh /export/*
   ls /export
   ```

### 9a.2 Shell Function Wrapping `psql` Over `<<<`
**AI command (for reading, not typing):**
```bash
q(){ timeout 180 kubectl -n mart-app exec -i store-pg-2 -c postgres -- psql -U postgres -d "$1" -At -F $'\t' -v ON_ERROR_STOP=1; }
q mart_sales <<<"SET default_transaction_read_only=on; SELECT column_name FROM information_schema.columns WHERE table_name='sellers' ORDER BY ordinal_position;" | tr '\n' ' '
```
**Piece-by-piece breakdown**: ① Define a Bash function `q()`. ② Feed SQL via herestring `<<<` querying `information_schema.columns` on replica `store-pg-2` and flatten newlines with `tr`.
**Human version:**
1. Open interactive `psql` on the read-only replica `store-pg-2`:
   ```bash
   k exec -it store-pg-2 -n mart-app -c postgres -- psql -U postgres -d mart_sales
   ```
2. At the `mart_sales=#` prompt, print columns/indexes neatly:
   ```sql
   \d sellers
   ```

### 9a.3 Chaining 3 NATS Commands in `sh -c`
**AI command (for reading, not typing):**
```bash
kubectl -n nats-system exec deploy/nats-box -- sh -c 'nats stream info events 2>&1; echo ====; nats consumer report events 2>&1; echo ====; nats stream subjects events 2>&1 | head -60'
```
**Piece-by-piece breakdown**: Executes 3 `nats` commands separated by `====` headers inside `nats-box` and slices to 60 lines.
**Human version:**
1. Enter `nats-box`:
   ```bash
   k exec -it deploy/nats-box -n nats-system -- sh
   ```
2. Type them one by one so each stays readable:
   ```bash
   nats stream info events
   nats consumer report events
   nats stream subjects events
   ```

### 9a.4 Restart + Rollout Status + Get Pods `&&` Chain
**AI command (for reading, not typing):**
```bash
kubectl -n mart-app rollout restart deploy/mart-banking && kubectl -n mart-app rollout status deploy/mart-banking --timeout=180s && kubectl -n mart-app get pods -l app=mart-banking -o wide
```
**Piece-by-piece breakdown**: Restarts Deployment (`&&`), waits for rollout (`&&`), lists Pods wide.
**Human version (3 separate commands):**
1. Restart:
   ```bash
   k rollout restart deploy/mart-banking -n mart-app
   ```
2. Watch status:
   ```bash
   k rollout status deploy/mart-banking -n mart-app
   ```
3. Confirm new Pods and nodes:
   ```bash
   k get po -n mart-app -o wide | grep banking
   ```

### 9a.5 Inline `KUBECONFIG` for Cleanup
**AI command (for reading, not typing):**
```bash
KUBECONFIG=~/.kube/config3 kubectl -n mart-app delete pod node-debugger-mart-lab-wxf84
```
**Human version (check the exact name first, then delete):**
1. Find the debug Pod name safely:
   ```bash
   k --kubeconfig ~/.kube/config3 get po -A | grep node-debugger
   ```
2. Delete that exact Pod:
   ```bash
   k --kubeconfig ~/.kube/config3 delete pod node-debugger-mart-lab-wxf84 -n mart-app
   ```

---

## 10. Key Callouts & Exam Alerts

### ⚠️ Exam Alert (CKA / CKAD)
* `k run X --image=nginx --dry-run=client -o yaml > pod.yaml` is the fastest exam trick to generate valid Pod YAML without memorizing indentation.
* Running `k logs` on a multi-container Pod without `-c` errors out and **prints all container names** in that Pod—read the error message and re-run with `-c <name>`.
* `k drain <node>` fails on every real cluster unless you pass `--ignore-daemonsets`.
* `k rollout undo` reverts to the **previous** revision, not necessarily "the last healthy one"—check `k rollout history` and use `--to-revision=N` when needed.
* `k debug` ephemeral containers (GA v1.25+) attach to live Pods **without restarting them**; `--target=<container>` shares the process namespace.

### 🧠 Retrieval Practice
1. Why is `k logs <pod> --previous` always better than `k delete pod <pod>` when a Pod is in `CrashLoopBackOff`?
2. You scaled a consumer to `0` on prod and it returned 3 minutes later. Why did it come back, and what are the two proper ways to stop it?
3. When applying a large CRD (`ApisixRoute` or `Prometheus`), why does `k apply --server-side` succeed where classic client-side `apply` can hit an annotation limit?

### ⚡ Common Mistake
* Running `k delete pod` before checking `k logs --previous`—you erase the crash evidence.
* Trying `k scale po <name>`—Pods have no `.spec.replicas`. Trace `ownerReferences` first.
* Passing `-it` instead of `-i` when piping a `.sql` file into `psql` or running `pg_dump`—a TTY breaks redirection and corrupts binary dumps.
* Forgetting `-c postgres` on CNPG Pods (`store-pg-1`) and failing to find `psql`.

### 📋 Key Concept
* **Read before you change; make real changes in Git.** Use `logs --previous → exec / debug → describe` to diagnose, manual `kubectl` commands only for emergencies or non-Argo infrastructure, and `~/manifests` + `k diff` + `git push` for permanent production state.

### 💡 Pro Tip
* `deploy/mart-banking` works directly in `logs`, `exec`, `port-forward`, and `rollout`—no copying random Pod hashes.
* Keep `k get po -n mart-app -w` open in a second terminal while running `k rollout restart` or `k wait` so you visually verify zero-downtime transitions.

### 🔬 Hands-On Exercise (On `mart-lab`, `~/.kube/config3`)
1. Point your terminal at the lab cluster:
   ```bash
   export KUBECONFIG=~/.kube/config3
   ```
2. Verify the server IP so you are 100% sure you are on `mart-lab` (`.23`):
   ```bash
   k config view --minify | grep server
   ```
3. Trigger a clean rolling restart of `mart-banking` in the lab:
   ```bash
   k rollout restart deploy/mart-banking -n mart-app
   ```
4. Wait cleanly for rollout completion:
   ```bash
   k rollout status deploy/mart-banking -n mart-app
   ```
   **What you should see**: `deployment "mart-banking" successfully rolled out`.
5. Wait via `k wait` on `Available` condition:
   ```bash
   k wait --for=condition=Available deploy/mart-banking -n mart-app --timeout=60s
   ```
   **What you should see**: `deployment.apps/mart-banking condition met`.
6. Check the fresh Pod's logs and test `/health` internally:
   ```bash
   k logs deploy/mart-banking -n mart-app --tail 30
   ```
   ```bash
   k run tmp-curl --rm -it --image=curlimages/curl -n mart-app -- curl -s http://mart-banking/health
   ```
7. Preview Kustomize changes without applying (`diff` is read-only):
   ```bash
   k diff -k ~/manifests/service/banking/overlays/sandbox
   ```

---

## 11. Cheat Sheet

| Goal | Human-Way Command |
| :--- | :--- |
| Stream live logs | `k logs deploy/X -n Y -f --tail 100` |
| Read crashed container log | `k logs X -n Y --previous` |
| Logs from last 15 minutes | `k logs deploy/X -n Y --since 15m` |
| CNPG Postgres logs | `k logs store-pg-1 -n mart-app -c postgres --tail 100` |
| Interactive shell in Pod | `k exec -it X -n Y -- sh` |
| Ephemeral debug container (no `sh`!) | `k debug -it X -n Y --image=nicolaka/netshoot --target=C` |
| Node host filesystem debug | `k debug node/knode-02 -it --image=busybox` |
| Feed SQL file via stdin (no `-t`!) | `k exec -i X -n Y -c postgres -- psql -U postgres < f.sql` |
| Forward local port to Service | `k port-forward svc/X 8080:80 -n Y` |
| Copy file out of container | `k cp ns/pod:/path ./file -c container` |
| Restart Deployment | `k rollout restart deploy/X -n Y` |
| Watch rollout finish | `k rollout status deploy/X -n Y` |
| Roll back Deployment | `k rollout undo deploy/X -n Y` |
| Wait until condition met | `k wait --for=condition=Available deploy/X -n Y --timeout=120s` |
| Generate YAML skeleton safely | `k run X --image=nginx --dry-run=client -o yaml > x.yaml` |
| Preview live cluster diff | `k diff -k DIR` |
| Apply with Server-Side Apply | `k apply --server-side -f file.yaml` |
| Inspect field ownership | `k get deploy X -n Y -o yaml --show-managed-fields` |
| Patch one JSON field | `k patch svc X -n Y -p '{"spec":{"externalTrafficPolicy":"Local"}}'` |
| Node maintenance off / on | `k cordon N` → `k drain N --ignore-daemonsets --delete-emptydir-data` → `k uncordon N` |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check
1. Explain the difference between **Client-Side Apply** and **Server-Side Apply (`--server-side`)**. What metadata field stores field ownership?
2. Why is `k attach` risky on a production Pod compared to `k logs -f` + `k exec`?
3. When writing a Bash script to deploy or sync Kubernetes resources safely, why should you use `k apply` + `k wait` instead of `k create` + `sleep 30`?

### B. Command Practice (Predict Before Running!)
Predict what happens **before** checking the Answer Key:
1. You run `k exec store-pg-1 -n mart-app -c postgres -- psql -U postgres -d postgres < init-db.sql` (notice: **no `-i`**!). What happens to `init-db.sql`?
2. You run `k diff -f deploy.yaml` when the cluster already matches `deploy.yaml` except `image` changed. What exit code (`0`, `1`, or `2`) does `k diff` return?

### C. YAML / API Reading
Inspect this `k describe po` snippet:
```text
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
    Restart Count:  5
```
1. What does `Exit Code: 137` (`128 + 9`) tell you happened to the container process?
2. Which YAML field under `.spec.containers[*].resources` caused the kernel to terminate it, and what is the proper GitOps fix?

### D. Troubleshooting Scenario
**Symptom**: `mart-banking` is in `CrashLoopBackOff` on `mart-lab` after a commit. You run `k logs <pod> -n mart-app` and see only a single startup banner: `2026/10/02 starting server...` before the terminal exits.
* **Hint 1**: Why is the current container's log almost empty?
* **Hint 2**: Which single flag reads the container run that actually crashed?

### E. Practical Challenge
On `mart-lab` (`~/.kube/config3`), design a 4-step safe human workflow to test changing a scratch Nginx Pod without causing a blind failure:
1. Generate `scratch-deploy.yaml` (`replicas: 1`, `image: nginx`) using `--dry-run=client`.
2. Validate it against the API Server using `--dry-run=server` (no object created!).
3. Apply it using `--server-side`.
4. Wait cleanly until `Available=True` with `k wait`, then clean up with `k delete`.

### F. Competency Checklist
Before moving to Lesson 0015, verify you can:
- [ ] Explain why `k logs --previous` comes before `k delete pod` on `CrashLoopBackOff`.
- [ ] Use `k exec -i` (no `-t`) for file redirects and `k debug --image=nicolaka/netshoot --target=...` on distroless Pods.
- [ ] Explain why manual edits on ArgoCD-managed apps revert in ~3 minutes and how to pause `production-argocd-apps` first.
- [ ] Preview changes with `k diff` and explain Server-Side Apply (`managedFields`) vs Client-Side Apply.
- [ ] Perform safe node maintenance (`cordon` → `drain --ignore-daemonsets --delete-emptydir-data` → `uncordon`) and remember Cilium L2 VIP label removal.

---

### Multiple-Choice Assessment

#### Question 1
`mart-banking` is in `CrashLoopBackOff`. `k logs <pod> -n mart-app` only prints `starting server...`. What should you run next?
* A) `k delete pod <pod> -n mart-app`
* B) `k logs <pod> -n mart-app --previous`
* C) `k rollout restart deploy/mart-banking -n mart-app`
* D) `k exec -it <pod> -n mart-app -- sh`

#### Question 2
You need to permanently stop `mart-banking-consumer-sales-profit` on production. Which action actually keeps it stopped?
* A) `k scale deploy mart-banking-consumer-sales-profit --replicas=0 -n mart-app`
* B) `k delete deploy mart-banking-consumer-sales-profit -n mart-app`
* C) Add a `$patch: delete` file in `service/banking/overlays/production/` in `~/manifests` and push to Git
* D) `k edit deploy mart-banking-consumer-sales-profit -n mart-app` and set `replicas: 0`

#### Question 3
You must load `init-db.sql` from your laptop into the CNPG primary `store-pg-1`. Which command works correctly?
* A) `k exec store-pg-1 -n mart-app -c postgres -- psql -U postgres -d postgres < init-db.sql`
* B) `k exec -i store-pg-1 -n mart-app -c postgres -- psql -U postgres -d postgres < init-db.sql`
* C) `k exec -it store-pg-1 -n mart-app -c postgres -- psql -U postgres -d postgres < init-db.sql`
* D) `k port-forward pod/store-pg-1 5432:5432 -n mart-app` without running `psql`

---

## Answer Key

### Section A — Knowledge Check
1. Client-Side Apply stores a `last-applied-configuration` annotation on the laptop side (hitting size limits on huge CRDs). Server-Side Apply (`--server-side`, GA 1.22+) merges fields on the API Server and tracks per-field ownership inside `.metadata.managedFields`, preventing silent overwrites between controllers.
2. `k attach` binds your terminal directly to PID 1's `stdin`/`stdout`; pressing `Ctrl+C` can send `SIGINT` and terminate the container. `k logs -f` reads logs safely, and `k exec` spawns a separate diagnostic process.
3. `k create` fails if the object already exists (not idempotent), and `sleep 30` guesses timing—failing if an image pull takes 35s or wasting time if it takes 3s. `k apply` is idempotent, and `k wait` exits the instant the condition is true (or fails clearly on timeout).

### Section B — Command Practice
1. Nothing runs! Without `-i`, `kubectl` does not forward your redirected `stdin` into the container. `psql` receives EOF immediately and exits `0`, leaving your database untouched.
2. Exit code **`1`**. (`k diff` returns `0` for no differences, `1` when differences are found, and `>1` on an actual error.)

### Section C — YAML / API Reading
1. `137 = 128 + 9` (`SIGKILL`). Combined with `Reason: OOMKilled`, the Linux kernel's Out-Of-Memory killer terminated the container immediately because it exceeded its memory allowance.
2. `.spec.containers[*].resources.limits.memory`. Fix it in `~/manifests` overlay (`resources-patch.yaml`), render with `k kustomize`, check `k diff -k`, and push to Git so ArgoCD applies it permanently.

### Section D — Troubleshooting Scenario
* **Hypothesis**: The current container only prints its initial banner before crashing 1 second later; the real panic/error is in the terminated previous container.
* **Command**: `k logs <pod> -n mart-app --previous`.

### Section E — Practical Challenge
1. `k create deploy scratch-web --image=nginx --dry-run=client -o yaml > /tmp/scratch-deploy.yaml`
2. `k apply -f /tmp/scratch-deploy.yaml --dry-run=server`
3. `k apply --server-side -f /tmp/scratch-deploy.yaml`
4. `k wait --for=condition=Available deploy/scratch-web -n default --timeout=60s` (then `k delete -f /tmp/scratch-deploy.yaml`).

### Multiple-Choice Assessment Answers
* **Question 1 — Correct: B**
  * **Why B is right**: `--previous` reads the log file from the crashed container run before the current restart.
  * **Why A is wrong**: Destroys the previous log file while the replacement Pod crashes for the exact same reason.
  * **Why C is wrong**: Triggers a new rollout that hits the identical crash.
  * **Why D is wrong**: A crashing container kicks your shell out repeatedly and the error already printed before the crash.
* **Question 2 — Correct: C**
  * **Why C is right**: ArgoCD (`prune: true`, `selfHeal: true`) makes Git the source of truth; `$patch: delete` in the production overlay removes it from the rendered manifests and ArgoCD prunes it cleanly.
  * **Why A & D are wrong**: ArgoCD `selfHeal` reverts manual scaling or edits back to `replicas: 1` within minutes.
  * **Why B is wrong**: ArgoCD immediately recreates the deleted Deployment on the next reconciliation cycle.
* **Question 3 — Correct: B**
  * **Why B is right**: `-i` forwards `stdin` from `< init-db.sql`, while omitting `-t` prevents TTY corruption of the stream.
  * **Why A is wrong**: Without `-i`, `kubectl` ignores redirected input and `psql` exits without running the SQL.
  * **Why C is wrong**: Adding `-t` with `< file` fails with `Unable to use a TTY - input is not a terminal`.
  * **Why D is wrong**: `port-forward` only opens a tunnel; you still need a local `psql` client matching the server version.
