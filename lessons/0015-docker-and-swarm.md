# Lesson 0015: Docker & Swarm — Operating Real Hosts

> Part of the **human-way command series** (0011–0019). You already know basic `docker run`, `docker ps`, and `docker build`—so this lesson skips the intro and focuses on what you actually operate on `prod-store-1` (the `store` stack), the `shop` Swarm host, the scraper boxes, and `crictl` on Kubernetes nodes. Every command follows the human rule: **at most one pipe (`|`)**, **zero `&&` or `;` chains**, and **zero loops**.

---

## 1. What Is It?

**Docker Swarm** is Docker's built-in container orchestrator: instead of running containers directly by hand, you declare *services* (for example, "keep 1 copy of `store_app` running this image"), and Swarm's manager schedules *tasks* (containers) to match that desired state. It works like a lightweight Kubernetes running on one or a few Linux servers.

* **Category**: Container runtime (`docker` / `containerd`) and lightweight orchestration (Swarm).
* **Problem It Solves**: Automatic restarts on crash, rolling image updates, encrypted Swarm secrets, and overlay networks without operating an entire Kubernetes control plane.
* **Where It Is Used**: `prod-store-1` (`store` Django stack), `scraper.example`, and the scraper servers—while `crictl` is the matching container runtime tool on your Kubernetes worker nodes (`knode-01..06`).
* **Everyday Analogy**: Think of Docker Swarm as a single neighborhood restaurant managed by one head chef who makes sure every station (`store_app`, `store_webserver`) has the right number of cooks. Kubernetes is a national restaurant chain with regional headquarters, inspectors, and automated delivery trucks.

### ASCII Architecture View

```text
docker stack deploy -c docker-compose.yml store
        │
        ▼
  Stack "store"
   ├── Service store_app        ──► Task store_app.1        ──► Container store_app.1.psuixkyx0y59…
   └── Service store_webserver  ──► Task store_webserver.1  ──► Container store_webserver.1.o9pfsm3c…
```

### Mermaid Swarm Rolling Update View

```mermaid
flowchart TD
    A["1. git pull origin main"] --> B["2. docker build -t app:3f9a2c1 ."]
    B --> C["3. docker service update --image app:3f9a2c1 store_app"]
    C --> D{"Swarm Manager checks update_config"}
    D -- "stop-first (Default)" --> E["Stop old container -> Start new container"]
    D -- "start-first" --> F["Start new container -> Wait healthy -> Stop old"]
    E --> G{"New task healthy?"}
    F --> G
    G -- "Yes" --> H["docker service ls shows 1/1"]
    G -- "No (fails)" --> I["docker service ps --no-trunc shows ERROR"]
```

**Plain-text explanation of the diagram**: A Swarm deployment is three clean steps: pull the latest code, build a tagged image, and tell the Swarm service to roll out that tag. By default (`stop-first`), Swarm stops the old container before starting the new one (brief pause, low memory usage). With `start-first`, Swarm starts the new container first for zero downtime—provided enough RAM and free ports exist. If the new task crashes, `docker service ps --no-trunc` displays the exact reason.

---

## 2. Why Do We Use It?

### Docker Swarm ↔ Kubernetes Translation Map

| Docker Swarm Concept | Kubernetes Equivalent | Practical Note |
| :--- | :--- | :--- |
| Stack (`docker stack deploy`) | Set of manifests / ArgoCD Application | `docker stack deploy` ≈ `k apply -k` |
| Service (`store_app`) | Deployment + Service | One Swarm object handles both scheduling and VIP routing |
| Task (`store_app.1`) | Pod (`mart-banking-7cdb...`) | Represents one running slot of a service |
| `docker service update --image` | Tag bump in Git / `k set image` | Triggers rolling replacement of tasks |
| `docker service ps --no-trunc` | `k get po` + `k describe po` | Shows failed historical attempts + full error text |
| `docker service logs` | `k logs deploy/X` | Streams logs from all tasks of a service |
| Overlay network | CNI (`Cilium`) | Connects containers across Swarm nodes |
| `docker secret` | Kubernetes `Secret` | Mounted under `/run/secrets/` inside tasks |
| Routing mesh (`-p 80:80`) | `NodePort` / `LoadBalancer` | Listens on **every** Swarm node, forwarding to active tasks |

### When Should You Avoid Docker Swarm?
* **Multi-team microservices with GitOps & autoscaling**: Use Kubernetes (already done for `mart-*`).
* **One-off temporary test containers**: Plain `docker run --rm -it` is simpler.

---

## 3. How Does It Work? (The Mental Model)

1. **Container IDs and task names change on every deploy**:
   `store_app.1.psuixkyx0y59…` becomes `store_app.1.<new-task-id>`. Never hardcode container IDs—run `docker ps | grep store_app` fresh each time to find the current container.
2. **Swarm skips updates if the image string did not change**:
   If you rebuild `:latest` locally and run `docker service update --image app:latest app`, Swarm compares the text `"app:latest"` == `"app:latest"`, says "no change," and keeps the old container running! Fix this either by passing `--force` or (much better!) tagging every build with a unique Git SHA (`git log --oneline -1`) so rollbacks actually have an older tag to return to.
3. **Kubernetes nodes do NOT use Docker**:
   `knode-01..06` run **containerd** directly via the **CRI** (Container Runtime Interface). On those nodes there is no `docker` daemon—use `sudo crictl` (see §6.8).

---

## 4. Decision Tree

```text
On a Docker or Swarm host, what do you need?
│
├── What is running right now? ─────────────► docker service ls   (Swarm)  /  docker ps  (plain Docker)
├── Why does a Swarm service say 0/1? ──────► docker service ps store_app --no-trunc   (read ERROR column!)
├── Read service logs (even across restarts)► docker service logs --tail 50 store_app
├── Open a shell inside the live container ─► 1. docker ps | grep store_app   2. docker exec -it <id> sh
├── Inspect exact mounts, env, and image ───► docker service inspect --pretty store_app
│
├── Deploy new code
│   ├── Image built locally on this host ───► 1. git pull → 2. docker build → 3. docker service update --image
│   └── docker-compose.yml changed ─────────► docker stack deploy -c docker-compose.yml --with-registry-auth store
│
├── Disk space alert (/var/lib/docker full) ► 1. docker system df   2. docker image prune -a / builder prune
└── Same inspection on a k8s node (no docker)► sudo crictl ps / sudo crictl logs / sudo crictl images
```

---

## 5. Tradeoff Analysis

| Deployment Method | When to Use | Risk / Watch-out |
| :--- | :--- | :--- |
| `docker service update --image app:sha store_app` | Only the application image changed | Low risk; instant undo with `docker service rollback` |
| `docker stack deploy -c file stack` | `docker-compose.yml` changed (env, mounts, ports) | Evaluates **every** service in the stack; requires `--with-registry-auth` for private registries |
| `docker compose up -d` | Non-Swarm single host (e.g. standalone scraper box) | No Swarm rolling update; brief downtime while container recreates |
| Hand-run `docker run` | Quick temporary experiments only | Forgotten containers, no Compose audit trail |

---

## 6. Command Deep Dive (Ordered by Daily Use)

### 6.0 Complete Command & Flag Reference Table

| Command / Switch | Plain-English Meaning | When You Use It |
| :--- | :--- | :--- |
| `docker service ls` | List all Swarm services and `RUNNING/DESIRED` replicas (`1/1`) | First command on any Swarm host |
| `docker service ps S --no-trunc` | Show task attempts **without cutting off** the `ERROR` message | Diagnosing `0/1` services |
| `docker service logs --tail N -f S` | Stream logs for all tasks of service `S` | Reading errors without hunting container IDs |
| `docker service update --image I S` | Roll service `S` onto image `I` | Deploying a new build |
| `docker service update --force S` | Force new tasks even when image tag didn't change | Restarting `:latest` or reloading mounted configs |
| `docker service rollback S` | Revert service `S` to its previous working spec | Emergency rollback |
| `docker service inspect --pretty S` | Print human-readable service configuration | Checking env vars, mounts, ports, update order |
| `docker stack deploy -c F --with-registry-auth N` | Create or update all services in stack `N` from Compose file `F` | Applying `docker-compose.yml` changes |
| `docker stack ps N` | List tasks across an entire stack | Checking overall stack health |
| `docker ps \| grep X` | Find current container ID for running service `X` | Getting `<id>` for `docker exec` |
| `docker exec -it ID sh` | Open interactive shell inside container | Inspecting app settings or static files |
| `docker exec ID cmd` | Run one command inside container and exit | `env`, `ls`, `nginx -t` |
| `docker logs --tail N -f ID` | Stream logs of a single container | Non-Swarm hosts |
| `docker inspect ID` | Dump full low-level container JSON (`Mounts`, `State`, `NetworkSettings`) | Debugging volume mounts or exit codes |
| `docker build -t T --build-arg K=V DIR` | Build image `T` passing build-time variables | Next.js / Go builds |
| `docker system df` | Show disk usage split by Images, Containers, Volumes, Build Cache | Disk-full troubleshooting |
| `docker image prune -a` | Delete all images not used by a running/stopped container | Reclaiming GB of old image layers |
| `docker builder prune` | Delete Docker BuildKit cache | Often the single biggest disk hog |
| `docker cp ID:/src ./dst` | Copy files between container and host | Grabbing dumps or inspecting container files |
| `docker network ls` / `inspect` | Inspect Swarm overlay or bridge networks | Fixing container-to-container DNS/routing |

---

### 6.1 Daily #1 — Checking Swarm Service Health

1. Check all services (`1/1` vs `0/1`):
   ```bash
   docker service ls
   ```
2. Watch a rolling deploy live (`Ctrl+C` to stop):
   ```bash
   watch -n 2 docker service ls
   ```
3. See why a service is `0/1` without truncated error text:
   ```bash
   docker service ps store_app --no-trunc
   ```
4. Read the last 50 log lines of the service:
   ```bash
   docker service logs --tail 50 store_app
   ```

---

### 6.2 Daily #2 — Stepping Inside the Current Container

1. Find the active container ID with your eyes:
   ```bash
   docker ps | grep store_app
   ```
2. Open a shell inside that exact container ID:
   ```bash
   docker exec -it 5bb0c92f8278 sh
   ```
3. Run quick checks inside one at a time:
   ```bash
   env | grep -i django
   ls -la /app/static/
   cat storeco/settings.py
   ```
   Or run a one-shot command without entering a shell:
   ```bash
   docker exec 5bb0c92f8278 env
   ```
   ```bash
   docker exec -it 452f48f7557f mysql -u root -p
   ```

---

### 6.3 Weekly — The Human Deploy Flow (Built on the Host)

For hosts like `shop_scraper` or `other_scraper` (step-by-step so you verify each result):

1. Move into the repo and pull the latest code:
   ```bash
   cd ~/shop_scraper
   ```
   ```bash
   git pull origin main
   ```
   *(If the server uses a dedicated deploy key for a private repo, run: `GIT_SSH_COMMAND='ssh -i ~/.ssh/scraper_deploy_ed25519 -o IdentitiesOnly=yes' git pull origin main`.)*
2. Check the short commit SHA so you can tag the image uniquely:
   ```bash
   git log --oneline -1
   ```
3. Build with that unique SHA tag (or `:latest` if your stack uses `:latest`):
   ```bash
   docker build -t other-scraper-backend:3f9a2c1 ./back-end
   ```
4. Update the Swarm service (use the exact service name from `docker service ls`):
   ```bash
   docker service update --image other-scraper-backend:3f9a2c1 scraper_backend
   ```
   *(If you reused `:latest`, add `--force` so Swarm replaces the task even though the tag string looks identical.)*
5. Verify the rollout succeeded:
   ```bash
   docker service ps scraper_backend
   ```

**Important note for Next.js frontends**:
```bash
docker build -t scraper-frontend:3f9a2c1 --build-arg NEXT_PUBLIC_API_BASE_URL=https://api-scraper.scraper.example ./front-end
```
`NEXT_PUBLIC_*` variables are compiled into the JavaScript bundle **at `docker build` time**—changing them later in `docker-compose.yml` `environment:` does nothing without rebuilding the image!

---

### 6.4 Weekly — Updating `docker-compose.yml` (`stack deploy`)

1. Move into the stack directory and make a dated backup copy first (human safety net!):
   ```bash
   cd /opt/shopapp
   ```
   ```bash
   cp docker-compose.yml docker-compose.yml.bak.2026-10-02
   ```
2. Edit the file in `nano`:
   ```bash
   nano docker-compose.yml
   ```
3. Deploy the stack (`--with-registry-auth` passes your `docker login` credentials to worker nodes):
   ```bash
   docker stack deploy -c docker-compose.yml --with-registry-auth store
   ```
4. Verify all services settle back to `1/1`:
   ```bash
   docker service ls
   ```

---

### 6.5 Weekly — Testing Nginx Config Inside a Swarm Container

Before restarting `store_webserver`, always validate Nginx syntax first:
1. Find the container ID:
   ```bash
   docker ps | grep webserver
   ```
2. Test Nginx configuration inside the running container:
   ```bash
   docker exec store_webserver.1.o9pfsm3c01xwu7gdzv8ubgmgp nginx -t
   ```
3. Only if `nginx -t` prints `syntax is ok` and `test is successful`, reload the service:
   ```bash
   docker service update --force store_webserver
   ```

---

### 6.6 Monthly — Reclaiming Disk Space Safely

1. Check host disk usage and Docker's breakdown first (read-only):
   ```bash
   df -h /var/lib/docker
   ```
   ```bash
   docker system df
   ```
   **What you should see**:
   ```text
   TYPE            TOTAL   ACTIVE   SIZE      RECLAIMABLE
   Images          41      6        18.2GB    15.9GB (87%)
   Containers      9       6        310MB     12MB (3%)
   Local Volumes   12      5        6.1GB     1.4GB (22%)
   Build Cache     220     0        9.8GB     9.8GB
   ```
2. **`WARNING:` Never run `docker volume prune` without checking `docker volume ls` first—volumes hold real databases (MySQL/Postgres)!**
   Safe cleanup targets are unused images, stopped containers, and build cache:
   ```bash
   docker image prune -a
   ```
   ```bash
   docker builder prune
   ```
   ```bash
   docker container prune
   ```

---

### 6.7 Monthly — Low-Level Inspection (`inspect`)

```bash
docker inspect 5bb0c92f8278 | grep -A 15 Mounts
docker service inspect --pretty store_app
docker image inspect nginx:latest | grep -i created
```

---

### 6.8 On Kubernetes Nodes (`knode-01..06`): `crictl` Instead of `docker`

When SSHed into a Kubernetes node (for example when `kube-apiserver` is down or debugging `ImagePullBackOff` directly on `knode-02`), `docker` is not installed—`containerd` is managed via `crictl`:

```bash
sudo crictl ps | grep banking
sudo crictl logs --tail 50 <container-id>
sudo crictl images | grep banking
sudo crictl inspect <container-id> | grep -i image
sudo crictl rmi --prune
```

### 6.9 Debugging Host DNS Inside a Throwaway Container

If `docker build` fails during `apt-get update` or `apk add`, test whether host `/etc/resolv.conf` is broken by forcing Google DNS `8.8.8.8` in a throwaway Alpine container:
```bash
sudo docker run -it --rm --dns 8.8.8.8 alpine sh
```

---

## 7. Output Line-by-Line & Reference Blocks

### 7.1 `docker service ls`
```text
ID             NAME              MODE         REPLICAS   IMAGE                          PORTS
k3x9…          store_app         replicated   1/1        store-app:2026-09-30           
p0q2…          store_webserver   replicated   0/1        nginx:1.27                     *:80->80/tcp, *:443->443/tcp
│              │                 │            │          │                              └ Published via Swarm routing mesh on ALL nodes
│              │                 │            │          └ Desired image in service spec (NOT necessarily running yet!)
│              │                 │            └ Running / Desired replicas (0/1 = failing or starting)
│              │                 └ replicated (N copies) or global (1 copy per node)
│              └ <stack_name>_<service_name>
└ Short Swarm service ID
```

### 7.2 `docker service ps store_webserver --no-trunc`
```text
NAME                    IMAGE        NODE          DESIRED STATE  CURRENT STATE          ERROR
store_webserver.1       nginx:1.27   prod-store-1  Running        Starting 3 seconds ago
 \_ store_webserver.1   nginx:1.27   prod-store-1  Shutdown       Failed 10 seconds ago  "task: non-zero exit (1)"
 \_ store_webserver.1   nginx:1.27   prod-store-1  Shutdown       Failed 40 seconds ago  "task: non-zero exit (1)"
```
* `\_` rows = previous failed task attempts. Repeating `Failed` with `non-zero exit (1)` = container crash loop → inspect `docker service logs --tail 50 store_webserver`.
* `--no-trunc` prevents Swarm from chopping `"task: non-zero exit (1)"` or `"No such image..."` into `"task: non-zero…"`.

### 7.3 Task / Container Name Anatomy
```text
store_app.1.psuixkyx0y59n11dd67d2wdlx
│     │   │ └ Unique task ID (regenerated on every update/restart)
│     │   └ Replica slot number (#1)
│     └ Service name inside stack
└ Stack name
```

### 7.4 Field-Level Reference Blocks (Docker Daemon & Swarm Compose Fields)

```text
FIELD: deploy.update_config.order (docker-compose.yml)
TYPE: String
MEANING: Controls whether Swarm stops an old task before starting its replacement, or starts the replacement first during a rolling update.
EXPECTED VALUES: "stop-first" (default) or "start-first".
EXAMPLE:
  deploy:
    update_config:
      parallelism: 1
      order: start-first
WHY IT EXISTS: Lets single-replica stateless web services achieve zero-downtime updates when extra RAM is available.
OPERATIONAL USE: Set to `start-first` on HTTP backends that do not hold exclusive file locks or fixed host ports; keep `stop-first` on databases or tight-RAM hosts.
OUTPUT INTERPRETATION: Under `start-first`, `docker service ps` briefly shows two `Running` tasks before the old one transitions to `Shutdown`.
TROUBLESHOOTING: If `start-first` stalls at `Pending`, check if the service binds an exclusive host port (`mode: host`) or if the node lacks enough reserved memory for two simultaneous containers.
RELATED FIELDS: deploy.update_config.failure_action, deploy.update_config.parallelism
```

```text
FIELD: log-opts (max-size / max-file) in /etc/docker/daemon.json
TYPE: JSON Object (String values)
MEANING: Caps the maximum size and rotated file count of Docker's default `json-file` container logs on disk.
EXPECTED VALUES: `max-size` like `"50m"` or `"100m"`, `max-file` like `"3"` or `"5"`. Default without setting is **unlimited**!
EXAMPLE:
  {
    "log-driver": "json-file",
    "log-opts": {
      "max-size": "50m",
      "max-file": "3"
    }
  }
WHY IT EXISTS: Without log rotation, chatty containers write gigabytes into `/var/lib/docker/containers/*/*-json.log` until the host root disk hits 100%.
OPERATIONAL USE: Configure on every Docker/Swarm host during initial setup (reload daemon without restarting containers via `sudo systemctl reload docker` if supported, or restart during maintenance).
OUTPUT INTERPRETATION: Only newly created containers pick up `daemon.json` log limits—existing containers keep their old log config until recreated.
TROUBLESHOOTING: If `df -h` shows `/` full while `docker system df` looks small, check large `*-json.log` files inside `/var/lib/docker/containers/`.
RELATED FIELDS: registry-mirrors, dns
```

```text
FIELD: --with-registry-auth (docker stack deploy / service update)
TYPE: CLI Boolean Switch
MEANING: Encrypts and forwards your current `~/.docker/config.json` registry credentials to Swarm manager/worker nodes so they can pull private images.
EXPECTED VALUES: Present or absent (required whenever pulling from private GitLab/Harbor registries in Swarm).
EXAMPLE: docker stack deploy -c docker-compose.yml --with-registry-auth store
WHY IT EXISTS: Swarm tasks are scheduled asynchronously across nodes, which do not automatically read your interactive `docker login` session unless credentials are stored in the Swarm Raft log.
OPERATIONAL USE: Always include on `docker stack deploy` when services pull private images.
OUTPUT INTERPRETATION: Missing this flag causes tasks to stay `0/1` with `No such image` or `pull access denied` in `docker service ps --no-trunc`.
TROUBLESHOOTING: Make sure you ran `docker login <registry>` as the same user before running `stack deploy --with-registry-auth`.
RELATED FIELDS: --resolve-image, docker login
```

```text
FIELD: crictl Namespace (k8s.io) vs ctr Default Namespace
TYPE: CLI Context / containerd Namespace
MEANING: containerd isolates images and containers into namespaces; Kubernetes stores all cluster Pod images in `k8s.io`.
EXPECTED VALUES: `crictl` targets `k8s.io` automatically; `ctr` defaults to `default` unless `-n k8s.io` is passed.
EXAMPLE: sudo crictl images | grep banking
WHY IT EXISTS: Allows multiple orchestrators (Kubernetes, BuildKit, plain containerd) to share one containerd daemon without colliding.
OPERATIONAL USE: Used directly on `knode-01..06` when debugging `ImagePullBackOff` or reading logs if `kubelet`/`kube-apiserver` is unreachable.
OUTPUT INTERPRETATION: Empty output from `sudo ctr images ls` does NOT mean images are missing—you forgot `-n k8s.io` (or should use `crictl images`).
TROUBLESHOOTING: If `crictl` prints `connect: no such file or directory`, verify `/etc/crictl.yaml` points to `unix:///run/containerd/containerd.sock`.
RELATED FIELDS: /etc/containerd/config.toml, registry mirrors
```

---

## 8. What Can You Change? (Customization)

| Knob | Where | Default | Effect & Blast Radius |
| :--- | :--- | :--- | :--- |
| `deploy.update_config.order` | `docker-compose.yml` | `stop-first` | `start-first` gives zero-downtime rollouts; needs enough RAM and non-conflicting ports. |
| `deploy.update_config.failure_action` | `docker-compose.yml` | `pause` | `rollback` automatically restores previous working task if new container fails healthcheck/startup. |
| `deploy.restart_policy` | `docker-compose.yml` | `any` | `on-failure` + `max_attempts` prevents infinite tight crash loops. |
| `deploy.resources.limits` | `docker-compose.yml` | Unlimited | Protects host RAM from one runaway container OOM-killing the server. |
| `log-opts` (`max-size`, `max-file`) | `/etc/docker/daemon.json` | **Unlimited!** | Must be set (`"50m"`, `"3"`) or container logs fill the server disk. |
| `registry-mirrors` | `/etc/docker/daemon.json` | None | Helps to pull base images reliably via your Nexus/mirror. |
| `dns` | `/etc/docker/daemon.json` | Host `/etc/resolv.conf` | Fixes container build/runtime DNS failures when host stub `127.0.0.53` fails. |

---

## 9. Troubleshooting Common Problems

### Scenario 1: Swarm Service Stuck at `0/1` After Deploy
1. **Symptom**: `docker service ls` shows `store_app 0/1`.
2. **Gather**: `docker service ps store_app --no-trunc` → read the `ERROR` column.
3. **Branch by error**:
   * `No such image` / `pull access denied`: Missing `--with-registry-auth` or `docker login`, or image was built locally on only 1 node of a multi-node Swarm.
   * `task: non-zero exit (1)`: App crashed on boot → read `docker service logs --tail 100 store_app`.
   * `no suitable node (insufficient resources)` / `port is already allocated`: CPU/RAM reservations too high or published port conflict (`sudo ss -tlnp | grep :80`).

### Scenario 2: Static Files Return `404` After Deploying New Image (`/static/admin/...`)
1. **Gather**: `curl -s -o /dev/null -w '%{http_code}\n' https://site/static/admin/css/base.css` → returns `404`.
2. **Test inside container**:
   1. `docker ps | grep store_app`
   2. `docker exec <id> ls /app/static/admin/` → directory missing or empty (`collectstatic` did not run during build/entrypoint).
3. **Check Nginx mount/location**: `grep -n -A5 'location /static/' /opt/shopapp/store.conf`.
4. **Fix**: Add `collectstatic --noinput` in the Dockerfile or entrypoint, rebuild, and redeploy. Never fix it with `docker exec ... cp`—that disappears on the next container replacement!

### Scenario 3: `docker service update --image app:latest app` Did Nothing
1. **Symptom**: Output says `verify: Service converged` instantly, and old code is still live.
2. **Cause**: Tag `:latest` matched the existing spec string, so Swarm skipped recreating tasks.
3. **Fix**: Tag builds with a unique Git SHA (`app:3f9a2c1`), or pass `--force` to force task replacement.

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) |
| :--- | :--- |
| `0/1` replicas in `docker service ls` | `docker service ps <svc> --no-trunc` (`ERROR` column) |
| `task: non-zero exit (137)` | OOM killed (`SIGKILL`) → check host RAM and `resources.limits` |
| `pull access denied` / `No such image` | `docker login` + `--with-registry-auth` |
| `port is already allocated` | Another service/process holds that port (`sudo ss -tlnp \| grep :80`) |
| `no space left on device` | `docker system df` → `image prune -a` and `builder prune` |
| `network ... not found` | Overlay network removed → re-run `docker stack deploy` |
| `exec: "bash": executable file not found` | Image uses Alpine/BusyBox → run `sh` instead |
| Changes made inside container vanish | Containers are ephemeral → put fix in Dockerfile or Compose volume |

---

## 9a. AI → Human Translator

### 9a.1 Checking Disk Usage Over SSH with `sshpass`
**AI command (for reading, not typing):**
```bash
export SSHPASS='<password>'; sshpass -e ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o ConnectTimeout=15 ubuntu@192.0.2.198 'sudo du -sh /var/opt/gitlab/* /opt/gitlab /var/log/gitlab /home /var/lib/docker 2>/dev/null | sort -rh | head -25' 2>&1 | grep -v "Warning: Permanently added"
```
**Piece-by-piece breakdown**: ① Export SSH password (`;`). ② Run non-interactive SSH ignoring host key checks. ③ Measure 5 directories remotely with `du -sh`, sort largest-first, trim 25 lines. ④ Hide SSH warning.
**Human version (use SSH keys once with `ssh-copy-id`, then log in normally):**
1. SSH into the server:
   ```bash
   ssh ubuntu@192.0.2.198
   ```
2. Check largest directories cleanly:
   ```bash
   sudo du -sh /var/opt/gitlab/* | sort -h
   ```
   ```bash
   sudo du -sh /var/lib/docker
   ```

### 9a.2 `system df` + Formatted Image Sizes in One Remote String
**AI command (for reading, not typing):**
```bash
sshpass -e ssh ubuntu@192.0.2.214 'docker system df; df -h / | tail -1; docker image inspect nginx:latest postgres:17 docs-web:latest --format "{{index .RepoTags 0}} {{.Size}}"'
```
**Piece-by-piece breakdown**: Connects remotely and runs `system df`, `df -h /`, and a Go-template `image inspect` loop.
**Human version (after `ssh ubuntu@192.0.2.214`):**
1. Check Docker usage:
   ```bash
   docker system df
   ```
2. Check root filesystem:
   ```bash
   df -h /
   ```
3. List images (`docker images` already shows `SIZE` in human MB/GB!):
   ```bash
   docker images
   ```

### 9a.3 Reading 4 Dockerfiles in a `for` Loop
**AI command (for reading, not typing):**
```bash
for f in /home/you/banking/docker/dockerfile /home/you/profit/docker/dockerfile /home/you/auth/docker/dockerfile /home/you/pay_connector/docker/dockerfile; do echo "=== $f"; cat "$f"; done 2>/dev/null | head -120
```
**Piece-by-piece breakdown**: Loops over 4 Dockerfiles, prints header banners, concatenates all contents, and cuts at 120 lines.
**Human version (read or diff directly):**
1. Read one Dockerfile:
   ```bash
   cat ~/banking/docker/dockerfile
   ```
2. Compare two Dockerfiles directly:
   ```bash
   diff ~/banking/docker/dockerfile ~/profit/docker/dockerfile
   ```

### 9a.4 Subshell Capture `$APP` + `sh -c` Static File Copy
**AI command (for reading, not typing):**
```bash
APP=$(docker ps -qf name=store_app)
docker exec $APP sh -c 'rm -rf /app/static/admin && cp -r /usr/local/lib/python3.12/site-packages/django/contrib/admin/static/admin /app/static/'
```
**Piece-by-piece breakdown**: Captures container ID into `$APP`, deletes static folder inside, copies Django admin static files.
**Human version (inspect safely first, and fix permanently in Dockerfile):**
1. Find the container ID:
   ```bash
   docker ps | grep store_app
   ```
2. Open a shell inside and inspect `/app/static/` before deleting anything:
   ```bash
   docker exec -it <id> sh
   ```

---

## 10. Key Callouts & Exam Alerts

### ⚠️ Exam Alert (LPIC / DCA / CKA)
* `docker service update` without a changed field does **nothing**—pass `--force` if you reused `:latest`.
* `docker stack deploy` completely ignores `build:` blocks in Compose files—images must already be built or pushed to a registry.
* `docker volume prune` deletes persistent data; `image prune` and `builder prune` only delete rebuildable artifacts.
* Swarm's ingress routing mesh exposes published ports (`-p 80:80`) on **all** Swarm nodes, forwarding traffic even if the task runs on another node.
* On Kubernetes nodes, `crictl` queries the `k8s.io` containerd namespace automatically; `ctr` defaults to `default` unless `-n k8s.io` is specified.

### 🧠 Retrieval Practice
1. Why do container IDs and task names on a Swarm host change after every deploy, and how do you find the active container safely?
2. Which command shows *why* a Swarm service stays at `0/1`, and which flag keeps the `ERROR` text from being cut off?
3. Why does changing `NEXT_PUBLIC_API_BASE_URL` in `docker-compose.yml` `environment:` not change a running Next.js frontend?

### ⚡ Common Mistake
* Editing files inside a running container (`docker exec ...`) and thinking the bug is fixed—the very next container recreation wipes it.
* Deploying `:latest` without `--force` and wondering why old code is still serving requests.
* Leaving `/etc/docker/daemon.json` without `log-opts` `"max-size"` until container logs consume 100% of `/var/lib/docker`.

### 📋 Key Concept
* **Containers are disposable; images, Compose files, and volumes are the truth.** Any fix that is not baked into the Dockerfile, stored in a persistent volume, or declared in `docker-compose.yml` will vanish.

### 💡 Pro Tip
* Tag locally built Swarm images with the Git short SHA (`git log --oneline -1`)—just like ArgoCD Image Updater uses commit-based tags in Kubernetes—so `docker service update --image app:<previous-sha>` rolls back reliably.
* `docker service logs` merges logs across all replicas automatically—no hunting container IDs just to read logs.

### 🔬 Hands-On Exercise (On a Docker/Swarm Host You Own)
1. View all services and check for `1/1`:
   ```bash
   docker service ls
   ```
2. Inspect task history and any past error messages for `store_app`:
   ```bash
   docker service ps store_app --no-trunc
   ```
3. Read the newest 30 log lines:
   ```bash
   docker service logs --tail 30 store_app
   ```
4. Find the current container ID:
   ```bash
   docker ps | grep store_app
   ```
5. Read the clean service configuration:
   ```bash
   docker service inspect --pretty store_app
   ```
6. Audit Docker disk usage (read-only):
   ```bash
   docker system df
   ```

---

## 11. Cheat Sheet

| Goal | Human-Way Command |
| :--- | :--- |
| List Swarm services | `docker service ls` |
| Why service is `0/1` (full error) | `docker service ps S --no-trunc` |
| Stream service logs | `docker service logs --tail 50 -f S` |
| Watch deploy settle | `watch -n 2 docker service ls` |
| Find live container ID | `docker ps \| grep S` |
| Shell inside container | `docker exec -it ID sh` |
| Deploy new image tag | `docker service update --image I:tag S` |
| Force restart with same tag | `docker service update --force S` |
| Roll back service spec | `docker service rollback S` |
| Apply Compose file to stack | `docker stack deploy -c docker-compose.yml --with-registry-auth N` |
| Build with build-time var | `docker build -t T --build-arg K=V DIR` |
| Readable service spec | `docker service inspect --pretty S` |
| Check disk usage | `docker system df` |
| Safe disk cleanup | `docker image prune -a` / `docker builder prune` |
| On Kubernetes node (`knode-0x`) | `sudo crictl ps \| grep X` / `sudo crictl logs ID` |

---

## 12. Exercises, Assessment & Progress

### A. Knowledge Check
1. Explain **why** `docker service update --image app:latest my_svc` skips restarting containers when you just rebuilt `:latest` on the host, and name the two ways to avoid this.
2. Why does `sudo ctr images ls` on `knode-02` appear empty when `sudo crictl images` shows dozens of Kubernetes images?
3. What happens to **existing** running containers right after you add `"log-opts": {"max-size": "50m"}` to `/etc/docker/daemon.json` and reload Docker?

### B. Command Practice (Predict Before Running!)
Predict the outcome **before** checking the Answer Key:
1. You change `NEXT_PUBLIC_API_BASE_URL` inside `docker-compose.yml` under `environment:` and run `docker stack deploy -c docker-compose.yml scraper`. Will the Next.js browser app call the new URL?
2. You run `docker system df` and see `Build Cache: 18.4GB (Reclaimable: 18.4GB)` and `Local Volumes: 12GB (Reclaimable: 4GB)`. Which prune command frees the 18.4 GB safely without risking any database files?

### C. Output Reading
Read this real `docker service ps` output:
```text
NAME                    IMAGE        NODE          DESIRED STATE  CURRENT STATE          ERROR
store_webserver.1       nginx:1.27   prod-store-1  Running        Starting 3 seconds ago
 \_ store_webserver.1   nginx:1.27   prod-store-1  Shutdown       Failed 10 seconds ago  "task: non-zero exit (1)"
```
1. What does the `\_` indentation indicate?
2. Why did the container stop with exit `(1)`, and which single command lets you read what Nginx complained about before exiting?

### D. Troubleshooting Scenario
**Symptom**: On `prod-store-1`, `docker service ls` shows `store_app 0/1` immediately after a stack deploy pulling a new private GitLab registry image.
* **Hint 1**: Which command shows whether Swarm failed to *pull the image* vs whether the container started and *crashed*?
* **Hint 2**: Remember Swarm worker nodes do not automatically inherit your personal `docker login` credentials unless a specific flag was passed to `docker stack deploy`.

### E. Practical Challenge
Write down the 4 separate human-way commands (no `&&` chains) to safely deploy a Git update to `scraper_backend` tagged with the current Git commit SHA, and verify it reached `1/1`:
1. Pull latest `main`.
2. Get the short commit SHA.
3. Build `./back-end` tagged with that SHA.
4. Update `scraper_backend` and inspect its task state.

### F. Competency Checklist
Before moving to Lesson 0016, verify you can:
- [ ] Map Docker Swarm concepts (`stack`, `service`, `task`, `routing mesh`) to Kubernetes (`manifests`, `Deployment+Service`, `Pod`, `NodePort`).
- [ ] Diagnose `0/1` Swarm services using `docker service ps --no-trunc` followed by `docker service logs`.
- [ ] Deploy with unique SHA tags (or `--force`) and `--with-registry-auth` for private registries.
- [ ] Safely clean disk space (`docker system df`, `image prune -a`, `builder prune`) without touching volumes (`volume prune`).
- [ ] Inspect containers directly on `knode-01..06` using `sudo crictl`.

---

### Multiple-Choice Assessment

#### Question 1
You rebuilt `scraper-frontend:latest` on the host and ran `docker service update --image scraper-frontend:latest scraper_frontend`. The site still serves the old frontend. Why?
* A) Swarm caches HTML pages in memory
* B) The image string (`:latest`) did not change in the service spec, so Swarm took no action
* C) You must run `docker stack rm` before every update
* D) Nginx must be rebuilt separately

#### Question 2
`docker service ls` shows `store_webserver 0/1`. What is the fastest 2-step sequence to find the root cause?
* A) Run `docker ps -a | grep webserver` and guess
* B) Run `docker service ps store_webserver --no-trunc`, then `docker service logs --tail 50 store_webserver`
* C) Reboot `prod-store-1`
* D) Re-run the exact same `docker stack deploy`

#### Question 3
A Kubernetes node (`knode-02`) reports `ImagePullBackOff` for `mart-banking`. There is no `docker` CLI on the node. Which command checks whether the image is cached locally on that node?
* A) `docker images`
* B) `sudo crictl images | grep banking`
* C) `k get images`
* D) `sudo ctr images ls` (without `-n`)

---

## Answer Key

### Section A — Knowledge Check
1. Swarm compares the desired service spec string (`app:latest`) with the running spec string (`app:latest`). Since the string matches, it assumes nothing changed. Fix by (a) tagging builds with unique Git SHAs (`app:3f9a2c1`), or (b) passing `--force` to `docker service update`.
2. `containerd` stores Kubernetes images in the `k8s.io` namespace. `crictl` automatically queries `k8s.io`, whereas raw `ctr` defaults to `default` unless `-n k8s.io` is passed.
3. Existing running containers **keep** their old log configuration until they are recreated; only newly created containers apply the new `log-opts` from `daemon.json`.

### Section B — Command Practice
1. **No!** `NEXT_PUBLIC_*` environment variables are compiled into static JavaScript during `docker build`—changing runtime `environment:` in Compose has no effect. You must rebuild with `--build-arg NEXT_PUBLIC_API_BASE_URL=...`.
2. `docker builder prune` safely deletes the 18.4 GB of Build Cache without touching any persistent data volume.

### Section C — Output Reading
1. `\_` indicates historical (superseded/failed) task attempts for slot `store_webserver.1`.
2. Exit `(1)` is an application/config startup error inside the container (not an OOM kill, which is `137`). Run `docker service logs --tail 50 store_webserver` to read the exact Nginx error line.

### Section D — Troubleshooting Scenario
* **Step 1**: Run `docker service ps store_app --no-trunc` to inspect the `ERROR` column (`No such image` / `pull access denied`).
* **Fix**: Run `docker login <registry>`, then redeploy with `docker stack deploy -c docker-compose.yml --with-registry-auth store`.

### Section E — Practical Challenge
1. `git pull origin main`
2. `git log --oneline -1` (note SHA, e.g. `3f9a2c1`)
3. `docker build -t other-scraper-backend:3f9a2c1 ./back-end`
4. `docker service update --image other-scraper-backend:3f9a2c1 scraper_backend` (then `docker service ps scraper_backend`)

### Multiple-Choice Assessment Answers
* **Question 1 — Correct: B**
  * **Why B is right**: Identical image reference = no spec change in Swarm; use a unique SHA tag or `--force`.
  * **Why A is wrong**: Swarm does not cache HTTP responses.
  * **Why C is wrong**: `docker stack rm` causes unnecessary full-stack downtime.
  * **Why D is wrong**: Nginx does not control whether Swarm replaces the frontend task.
* **Question 2 — Correct: B**
  * **Why B is right**: `service ps --no-trunc` distinguishes pull/scheduling errors from container crashes, and `service logs` shows the exact application error (e.g. broken `nginx.conf`).
  * **Why A is wrong**: `docker ps -a` hides Swarm scheduler errors like `No such image` or port allocation failures.
  * **Why C is wrong**: Rebooting wastes time and loses transient clues without fixing a broken config.
  * **Why D is wrong**: Re-applying the same broken Compose file produces the exact same `0/1` failure.
* **Question 3 — Correct: B**
  * **Why B is right**: Kubernetes worker nodes run `containerd` via CRI, and `crictl` inspects the `k8s.io` image store.
  * **Why A is wrong**: `docker` is not installed on Kubernetes worker nodes.
  * **Why C is wrong**: There is no `images` resource in the Kubernetes API.
  * **Why D is wrong**: `ctr` defaults to the `default` namespace instead of `k8s.io`, returning an empty/wrong list.
