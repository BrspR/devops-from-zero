# Lesson 0002: Container Runtime, Images, Registry Mirrors & Node Operations

---

## 1. What Is It?

The **Container Runtime** is the software on each worker node (`knode-02` through `knode-06`) that downloads container images, prepares filesystems, and runs isolated Linux processes (containers). Kubernetes itself never starts a Linux process directly—instead, the node agent (**`kubelet`**) sends standard requests over **CRI** (Container Runtime Interface) to a runtime such as **`containerd`**, which uses a low-level runner like **`runc`** (or a **Wasm** shim) to start your app.

* **Category**: Node Execution Layer / Container Runtime / Node Operations.
* **Problem It Solves**: Without a container runtime, Kubernetes can plan *where* a Pod should go, but nothing on the server can pull `git.paloma.example:5050/mart/sales` or create the Linux namespaces and cgroups that run it.
* **Where It Is Used**: Every worker and control plane node in every Kubernetes cluster, plus node-level image caching, private registry auth (`gitlab-regcred`), and local registry mirrors (`cache.dockerhub.paloma.example`, `cache.k8s.paloma.example`).

```
+-------------------------------------------------------------------------+
|                    FROM YAML TO A RUNNING LINUX PROCESS                 |
|                                                                         |
|  kubectl apply ──> kube-apiserver ──> kube-scheduler picks "knode-03"   |
|                                              │                          |
|                                              ▼                          |
|                                     kubelet on knode-03                 |
|                                              │  (CRI gRPC over Unix     |
|                                              ▼   socket)                |
|                                     containerd daemon                   |
|                                    ┌─────────┴─────────┐                |
|                                    ▼                   ▼                |
|                          Pull Image Layers     Create Pod Sandbox       |
|                     (/etc/containerd/certs.d)  ("pause" container)      |
|                                    │                   │                |
|                                    └─────────┬─────────┘                |
|                                              ▼                          |
|                                    runc / runwasi shim                  |
|                                 (Starts App Container Task)             |
+-------------------------------------------------------------------------+
```

*Plain-text explanation*: `kubelet` receives Pod instructions from `kube-apiserver`, then speaks gRPC (Google Remote Procedure Call) over `/run/containerd/containerd.sock` to `containerd`. `containerd` pulls the image (checking `/etc/containerd/certs.d/` mirrors first), mounts the layered filesystem, creates a Pod sandbox (`pause` container), and launches a shim + `runc` (or Wasm runtime) to execute your app.

```mermaid
flowchart LR
    kub["Node Agent (kubelet)"] -->|"CRI gRPC (/run/containerd/containerd.sock)"| ctd["containerd"]
    ctd -->|"1. Pull & Unpack Layers"| img["Content Store & OverlayFS Snapshots"]
    ctd -->|"2. Create Sandbox & Container"| shim["containerd-shim-runc-v2 (or runwasi)"]
    shim -->|"3. Spawn Process"| runc["OCI Runtime (runc / WasmEngine)"]
    runc -->|"4. Isolates via Kernel"| lin["Linux Namespaces + systemd cgroups"]
    cli["Admin Debug Tools (crictl / ctr)"] -.->|"Inspects Runtime"| ctd
```

*Plain-text explanation*: Notice that `containerd` does not keep your container alive itself—`containerd-shim-runc-v2` acts as the lightweight parent process for each container so `containerd` can even be upgraded or restarted without killing running app containers!

---

## 2. Why Do We Use It?

### Before vs. After CRI (and Why `dockershim` Was Removed in v1.24)

```
BEFORE (Kubernetes <= v1.23 with dockershim):
kubelet ──> dockershim (extra translation glue inside kubelet) ──> dockerd ──> containerd ──> runc
• Docker included CLI, Swarm, image builder, and REST daemon — 90% unused by K8s.
• Extra hop added memory overhead, bugs, and tight coupling to Docker releases.

AFTER (Kubernetes >= v1.24 — upstream CRI standard):
kubelet ──> CRI gRPC ──> containerd ──> runc
• dockershim was completely removed in Kubernetes v1.24.
• Shorter path, fewer moving parts, standard OCI images still work 100% identically.
```

> **Upstream Kubernetes vs. Third-Party Runtimes**: Upstream Kubernetes defines **CRI** (the gRPC contract) and **`RuntimeClass`** (`node.k8s.io/v1`). `containerd`, `CRI-O`, `runc`, and Wasm shims (`runwasi`, `Spin`, `WasmEdge`) are separate third-party projects maintained under the CNCF (Cloud Native Computing Foundation) or OCI (Open Container Initiative).

### Key Benefits
1. **Smaller, Faster Node Stack**: `containerd` does only what Kubernetes needs—image transfer, snapshot storage, and container execution.
2. **Pluggable Runtimes via `RuntimeClass`**: The same cluster can run normal Linux containers with `runc`, extra-isolated sandboxes (Kata / gVisor), and ultra-light **Wasm** modules side by side.
3. **Resilient Image Fetching Behind Firewalls**: With `containerd`'s `/etc/containerd/certs.d/` mirror directory, nodes behind restricted networks pull `docker.io` or `registry.k8s.io` images transparently through local caches without changing a single Deployment YAML.

### When Does Runtime Knowledge Matter Most?
* **Pods stuck in `ImagePullBackOff` or `ErrImagePull`**: Auth (`imagePullSecrets`), wrong tag/digest, or missing registry mirror on one worker node.
* **Pods stuck in `ContainerCreating`**: `containerd` hung, CNI network setup failed, or node disk filled up.
* **Node `NotReady` / `DiskPressure` / `MemoryPressure`**: `kubelet` stops scheduling new Pods and starts garbage-collecting images or evicting Pods.

---

## 3. How Does It Work? (Mental Model & Internals)

### 3.1 Images, Snapshots (OverlayFS), Containers, and Tasks in `containerd`

Inside `containerd`, four distinct concepts work together—and understanding them makes `crictl` and `ctr` output easy to read:

```
1. IMAGE (e.g. git.paloma.example:5050/mart/sales:v2.1)
   └── Manifest + JSON config + compressed read-only tar layers stored in Content Store (/var/lib/containerd)

2. SNAPSHOTS (OverlayFS Layered Filesystem)
   ├── Lowerdir (Read-Only): Base OS layer + Go/Node deps + App binary (shared across Pods!)
   └── Upperdir (Writable): Thin empty writable layer created per container (lost on container delete)

3. CONTAINER (Metadata Object)
   └── Ties together: Rootfs Snapshot + OCI Runtime Spec (command, env, mounts, limits)

4. TASK (Live Running OS Process)
   └── The actual Linux PID running inside namespaces (NET, PID, MNT, UTS, IPC) and cgroups
```

*Plain-text explanation*:
* **Images** are stored once on disk per node. If 5 microservices share `alpine:3.20`, `containerd` downloads and stores that base layer only once.
* **Snapshots** stack those read-only layers using Linux **OverlayFS** (`lowerdir`) and place one thin writable layer (`upperdir`) on top for temporary runtime files.
* A **Container** in `containerd` is just metadata and mounted filesystem layers; a **Task** is the live running Linux process inside it. If a container crashes, its Task exits, while the Container metadata may linger briefly so `kubelet` can read its exit code and logs (`kubectl logs --previous`).

---

### 3.2 The Pod Sandbox (`pause` Container) Lifecycle

Why do `crictl ps` or `crictl pods` show a tiny `pause` container for every Pod?

```
Step 1: kubelet asks containerd to create a Pod Sandbox (RunPodSandbox).
Step 2: containerd starts registry.k8s.io/pause:3.10.
        • CNI plugin (Cilium) attaches a veth interface and assigns the Pod IP (e.g. 10.244.2.18).
        • pause holds the Pod's Linux network (NET) & IPC namespaces open.
Step 3: containerd starts your app container (and any init/sidecar containers),
        attaching them into pause's existing network namespace!
Step 4: If your app container crashes and restarts, the Pod IP stays alive
        because the pause sandbox never died!
```

*Plain-text explanation*: The `pause` container uses almost zero CPU and only a few megabytes of RAM. It exists as an anchor holding the Pod's network IP and shared namespaces steady even while app containers crash and restart inside the Pod.

---

### 3.3 `crictl` vs. `ctr` (Important Tool Difference!)

On a worker node like `knode-03`, you will see two runtime CLIs:

| Tool | Who Uses It | Default Scope | Main Use Case |
| :--- | :--- | :--- | :--- |
| **`crictl`** | Kubernetes admins (`kubelet` view) | Uses CRI (`k8s.io` namespace automatically) | Daily node debugging: list Pods (`crictl pods`), containers (`crictl ps -a`), logs, manual `crictl pull`, `crictl rmi --prune` |
| **`ctr`** | `containerd` low-level developers | Defaults to `"default"` namespace — **you MUST add `-n k8s.io`**! | Low-level inspection of `containerd` snapshots, tasks, content blobs, or importing tar images (`ctr -n k8s.io images import`) |

> **Remember**: If you run plain `ctr images ls` without `-n k8s.io`, it prints **empty output** because Kubernetes stores all its images and containers inside the `k8s.io` namespace!

---

### 3.4 Registry Mirrors (`/etc/containerd/certs.d/`)

In networks where `docker.io`, `registry.k8s.io`, `gcr.io`, `ghcr.io`, or `quay.io` are blocked or slow, `containerd` can check a local mirror cache first.

```
Pod requests: registry.k8s.io/pause:3.10
   │
   ▼
containerd checks /etc/containerd/config.toml -> config_path = "/etc/containerd/certs.d"
   │
   ▼
Looks up /etc/containerd/certs.d/registry.k8s.io/hosts.toml
   │
   ├── Tries [host."https://cache.k8s.paloma.example"] first (capabilities = ["pull", "resolve"])
   │       └── ✅ Found! Downloads layers rapidly from local cache.
   └── (Optional fallback to upstream server if reachable)
```

*Plain-text explanation*: Each registry gets its own subfolder under `/etc/containerd/certs.d/` containing a `hosts.toml` file. Once `config_path = "/etc/containerd/certs.d"` is enabled in `/etc/containerd/config.toml`, adding or editing `hosts.toml` files takes effect on the very next image pull—**no `containerd` restart required**.

---

### 3.5 Image Tags vs. Immutable Digests & `imagePullPolicy`

* **Mutable Tag (`:latest`, `:v1.2`, `:sandbox`)**: A human-friendly pointer that can be overwritten in GitLab (`git.paloma.example:5050/mart/sales:latest`). Two nodes pulling `:latest` an hour apart can silently run different code!
* **Immutable Digest (`@sha256:4b825dc6...`)**: A cryptographic hash of the exact image manifest. Guaranteed byte-for-byte identical everywhere and safe for production rollbacks and audits.

How **`imagePullPolicy`** decides whether to talk to the registry:
* **`Always`**: Queries the registry on every container start (uses local layers if digest matches, **but fails if the registry is down or auth fails**!). Default when tag is `:latest` or omitted.
* **`IfNotPresent`**: Uses the local cached image on the node if already present; pulls only if missing. Default when a specific tag (like `:v2.4.1`) or `@sha256:...` digest is given.
* **`Never`**: Never calls any registry; fails immediately if the image is not pre-loaded on that node.

---

### 3.6 WebAssembly (`Wasm`), `RuntimeClass`, and `PodOverhead`

Standard Linux containers share the host Linux kernel and still boot a small OS user-space (taking seconds and tens of megabytes). **WebAssembly (Wasm)** with **WASI** (WebAssembly System Interface) runs compiled bytecode (from Rust, Go, C++) inside a tight capability-based sandbox with **no guest OS**:
* **Sub-millisecond cold starts** (<1 ms) and tiny footprints (hundreds of KB to a few MB).
* **True CPU architecture portability**: One Wasm module runs on `x86-64` and `ARM64` without rebuilding.
* **How Kubernetes runs Wasm**: `containerd` loads a **`runwasi`** shim (such as `containerd-shim-spin-v2` or `wasmedge`) instead of `runc`. You package the `.wasm` binary as a standard OCI artifact, push it to a normal registry, define a **`RuntimeClass`** (`apiVersion: node.k8s.io/v1`) pointing `handler: spin`, and set `spec.runtimeClassName: wasmtime-spin` on the Pod.
* **`PodOverhead`**: When a non-default runtime (like a Kata micro-VM or gVisor sandbox) needs extra RAM/CPU *outside* the container for its hypervisor/sandbox, `RuntimeClass.overhead.podFixed` adds that fixed amount to the Pod's resource footprint so `kube-scheduler` accounts for it accurately.

---

### 3.7 Node Lifecycle, Conditions, Pressure, Garbage Collection & Graceful Shutdown

`kubelet` constantly reports node health to `kube-apiserver` under `Node.status.conditions`:

| Node Condition | Healthy Value | What Happens When Unhealthy |
| :--- | :---: | :--- |
| **`Ready`** | `True` | If `False` or `Unknown` (kubelet stopped heartbeating for `node-monitor-grace-period`, default `40s`), node is tainted `node.kubernetes.io/unreachable`; after `pod-eviction-timeout` (default `5m`), Pods are rescheduled elsewhere. |
| **`MemoryPressure`** | `False` | `True` means node available RAM dropped below `evictionHard` (`memory.available<100Mi`). `kubelet` kills/evicts lowest-QoS Pods (`BestEffort` first). |
| **`DiskPressure`** | `False` | `True` means rootfs or `/var/lib/containerd` space or inodes ran low (`nodefs.available<10%`, `imagefs.available<15%`). `kubelet` triggers aggressive image GC and Pod eviction, and blocks new Pods. |
| **`PIDPressure`** | `False` | `True` means too many OS processes/threads are running on the node (`pid.available`). |

* **Image Garbage Collection (GC)**: `kubelet` automatically cleans unused cached images when disk usage crosses `imageGCHighThresholdPercent` (default `85%`) down until `imageGCLowThresholdPercent` (default `80%`), deleting least-recently-used unreferenced images first.
* **Graceful Node Shutdown** (GA since K8s v1.21+): When enabled in `kubelet` config (`shutdownGracePeriod: 60s`, `shutdownGracePeriodCriticalPods: 20s`), systemd notifies `kubelet` via D-Bus inhibitor lock during `reboot`/`poweroff`. `kubelet` gracefully terminates normal Pods first (giving them time to drain), then critical system Pods last, before the OS powers off.

---

## 4. Decision Tree: Diagnosing Image, Runtime & Node Failures

```
Pod is failing to start or Node is unhealthy — follow this branch:
│
├── Pod shows ErrImagePull / ImagePullBackOff
│   ├── Event says "unauthorized" or "401/403"?
│   │   └── Check imagePullSecrets in Pod/SA & verify secret exists in the SAME namespace!
│   ├── Event says "manifest unknown" or "not found"?
│   │   └── Typo in image repo/tag, or CI pipeline never pushed that tag.
│   └── Event says "i/o timeout" or "dial tcp ... lookup"?
│       └── SSH to THAT specific worker node -> test "sudo crictl pull <image>"
│           └── Check /etc/containerd/certs.d/<registry>/hosts.toml on that node!
│
├── Pod stuck in ContainerCreating for minutes
│   ├── Check "kubectl describe pod" Events first!
│   │   ├── Network/CNI error? -> Check Cilium pods on that node.
│   │   ├── Volume mount error? -> Check Lesson 0004 (Storage/CSI).
│   │   └── Runtime/sandbox error? -> SSH to node: "sudo systemctl status containerd" & "df -h /var/lib/containerd"
│
└── Node shows NotReady or DiskPressure / MemoryPressure
    ├── Run "kubectl describe node <node>" -> Check Conditions & Allocated resources
    └── SSH to node -> Check "sudo journalctl -u kubelet -n 50 --no-pager" & "df -h"
```

---

## 5. Tradeoff Analysis

### 5.1 Container Runtimes: `containerd` vs. `CRI-O` vs. `Docker` (Legacy)

| Feature | `containerd` (Standard) | `CRI-O` | Docker Engine (`dockershim`) |
| :--- | :--- | :--- | :--- |
| **Upstream Status** | CNCF Graduated; default across `kubeadm`, EKS, GKE, AKS | CNCF Graduated; default in OpenShift / Fedora CoreOS | **`dockershim` removed in K8s v1.24** |
| **Footprint & Extras** | Lightweight daemon; supports K8s + `ctr`/`nerdctl` + Wasm (`runwasi`) | Minimal; built strictly 1-to-1 for Kubernetes CRI | Heavy (CLI, Compose, Swarm, build daemon) |
| **Best For** | 95% of clusters including Paloma (`knode-01..06`) | Red Hat / OpenShift clusters | Local laptop image building (`docker build`), NOT K8s nodes |

### 5.2 Image Pull Strategies: Mutable Tag (`Always`) vs. Version Tag / Digest (`IfNotPresent`)

| Strategy | Reliability | Speed | Rollback & Audit Safety |
| :--- | :--- | :--- | :--- |
| **`:latest` + `imagePullPolicy: Always`** | **Risky**: If GitLab registry is down during a node reboot, Pods cannot start! | Slower (contacts registry on every Pod start) | Poor — `:latest` overwrites history |
| **`:v1.4.2` or `@sha256:...` + `IfNotPresent`** | **High**: Cached layers on node start immediately even if registry has brief outage | Fast (uses local cache) | Strong — exact code is pinned in Git |

### 5.3 Linux Containers (`runc`) vs. WebAssembly (`Wasm` via `RuntimeClass`)

| Dimension | Linux Container (`runc`) | Wasm Module (`runwasi` + `Spin`/`WasmEdge`) |
| :--- | :--- | :--- |
| **Cold Start Time** | ~0.5 – 5 seconds | **< 1 millisecond** |
| **Memory & Image Size** | 20 MB – 1 GB+ | **500 KB – 5 MB** |
| **Compatibility** | Runs any Linux binary, Postgres, legacy apps | Needs WASI-compatible compiled code (Rust, Go, JS/Python runtimes) |
| **Best For** | Microservices (`mart-sales`), databases (`store-pg`), stateful apps | Edge functions, serverless scale-to-zero, ultra-dense plugins |

---

## 6. Command Deep Dive (Daily-First Order)

> **Human-Way Rule**: One command per step, max one `| grep` pipe, no `&&` chains, no loops, no `$(...)`. Always check read-only state before making node changes.

### 6.1 Cluster-Side Image & Node Health Inspection (`kubectl`)

| Command / Flag | What It Does | When You Use It |
| :--- | :--- | :--- |
| `k describe pod <pod> -n mart-app` | Shows Pod image, pull secret, container exit code, and `Events` | First step for `ImagePullBackOff` or `ContainerCreating` |
| `k get nodes -o wide` | Shows node `STATUS`, K8s version, OS, and `CONTAINER-RUNTIME` (`containerd://...`) | Checking runtime versions and spotting `NotReady` nodes |
| `k describe node knode-03` | Shows `Conditions` (`DiskPressure`, `MemoryPressure`), `Images`, and `Events` | Seeing why a node stopped accepting Pods |
| `k get runtimeclass` | Lists available `RuntimeClass` handlers (e.g., `runc`, `wasmtime-spin`) | Checking whether Wasm or sandbox runtimes exist |

**Step-by-step triage before SSHing to a node**:
1. Check Pod events for pull errors (read-only):
   ```bash
   kubectl describe pod mart-sales-7f8b4c9d6-x9k2m -n mart-app | grep -A 15 Events
   ```
   *What you should see*: Messages like `Pulling image "..."`, `Failed to pull image ...: unauthorized`, or `i/o timeout`.
2. Verify whether the `gitlab-regcred` pull secret exists in that exact namespace (read-only):
   ```bash
   kubectl get secret -n mart-app | grep regcred
   ```
   *What you should see*: `gitlab-regcred   kubernetes.io/dockerconfigjson   1   ...`.
3. Check node conditions and runtime version (read-only):
   ```bash
   kubectl get nodes -o wide
   ```
   *What you should see*: `STATUS: Ready` and `CONTAINER-RUNTIME: containerd://1.7.x` (or `2.0.x`) across `knode-01..06`.

---

### 6.2 Creating Registry Auth Secrets (`imagePullSecrets`)

Private registries like `git.paloma.example:5050/mart/*` require a `kubernetes.io/dockerconfigjson` Secret in **every namespace** that pulls from them.

```bash
kubectl create secret docker-registry gitlab-regcred --docker-server=git.paloma.example:5050 --docker-username=<username> --docker-password=<token> --docker-email=<email> -n mart-app
```
* *Important*: Always replace `<username>`, `<token>`, and `<email>` with placeholders in docs, and use a GitLab Deploy Token (read-only `read_registry` scope) rather than a personal password.

---

### 6.3 Node-Level Inspection with `crictl` (Run via SSH on Worker Nodes)

`crictl` talks to `/run/containerd/containerd.sock` using the CRI protocol.

| Command | What It Does | When You Use It |
| :--- | :--- | :--- |
| `sudo crictl pods` | Lists Pod sandboxes (`pause` containers) on this node | Checking if sandbox creation succeeded |
| `sudo crictl ps` | Lists currently running containers on this node | Finding container IDs when API server is down |
| `sudo crictl ps -a` | Lists ALL containers including exited/crashed ones | Finding crashed control plane or app containers |
| `sudo crictl logs <container-id>` | Prints container stdout/stderr directly from disk | Reading logs even if `kube-apiserver` is unreachable |
| `sudo crictl pull <image>` | Tests pulling an image through `containerd` & `certs.d` mirrors | Isolating mirror/network errors from K8s `imagePullSecrets` |
| `sudo crictl images` | Lists all cached images and sizes on this node | Checking if an image is cached or eating disk space |
| `sudo crictl rmi --prune` | Removes cached images not currently used by any container | Freeing `/var/lib/containerd` disk space (**mutating**) |

**Step-by-step node check**:
1. Check `containerd` and `kubelet` service status (read-only):
   ```bash
   sudo systemctl status containerd
   ```
   ```bash
   sudo journalctl -u kubelet -n 50 --no-pager
   ```
   *What you should see*: `active (running)` for `containerd`, and no `misconfigured cgroup driver` or `PLEG is not healthy` errors in `kubelet`.
2. Check disk space on `/var/lib/containerd` (read-only):
   ```bash
   df -h /var/lib/containerd
   ```
   *What you should see*: Usage safely below `85%` (above `85%`, `kubelet` triggers image garbage collection; above `90%`, `DiskPressure` may trigger).
3. Test pulling through the mirror directly (read-only test / populates cache):
   ```bash
   sudo crictl pull docker.io/library/nginx:alpine
   ```
   *What you should see*: `Image is up to date for ...` or a fast download via `cache.dockerhub.paloma.example`.

---

### 6.4 Low-Level `containerd` Inspection with `ctr`

Use `ctr` only when `crictl` does not show enough detail (like snapshot mounts or manual offline `.tar` image import). Always pass `-n k8s.io`:

1. List images inside Kubernetes' `containerd` namespace:
   ```bash
   sudo ctr -n k8s.io images ls | grep mart
   ```
   *What you should see*: Image names, media types, sizes, and architectures (`linux/amd64`).
2. List live running OS tasks (PIDs) managed by `containerd`:
   ```bash
   sudo ctr -n k8s.io tasks ls
   ```
   *What you should see*: `TASK`, `PID`, and `STATUS` (`RUNNING`).
3. Import an offline image tarball onto an air-gapped node (mutating):
   ```bash
   sudo ctr -n k8s.io images import /tmp/sales-v2.1.tar
   ```

#### Advanced (optional): Pinpointing Pod IPs or image sizes with `crictl` JSONPath
Normally `sudo crictl pods` and reading by eye is enough. When scanning dozens of images on a tight disk, you can inspect a specific sandbox IP cleanly with:
```bash
sudo crictl inspectp <pod-sandbox-id> | grep -A 3 '"ip"'
```

---

## 7. Configuration Breakdown: Line by Line & Field-Level Reference

### 7.1 Main `containerd` Config: `/etc/containerd/config.toml`

```toml
version = 2                                                # containerd config schema version 2

[plugins."io.containerd.grpc.v1.cri"]
  sandbox_image = "registry.k8s.io/pause:3.10"             # Pause container used to hold Pod net/IPC namespaces

  [plugins."io.containerd.grpc.v1.cri".registry]
    config_path = "/etc/containerd/certs.d"                # Enables per-registry hosts.toml mirror directory!

  [plugins."io.containerd.grpc.v1.cri".containerd]
    default_runtime_name = "runc"                          # Default low-level runtime for Pods

    [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
      runtime_type = "io.containerd.runc.v2"               # Uses containerd-shim-runc-v2 per container

      [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
        SystemdCgroup = true                               # CRITICAL: must match kubelet cgroupDriver: systemd
```

*Note*: If you ever add `config_path = "/etc/containerd/certs.d"` to `/etc/containerd/config.toml` for the first time, you **must** run `sudo systemctl restart containerd` once. After `config_path` is active, adding or changing `hosts.toml` files inside `certs.d/` works dynamically without restarting `containerd`!

---

### 7.2 Registry Mirror Files: `/etc/containerd/certs.d/<registry>/hosts.toml`

`/etc/containerd/certs.d/docker.io/hosts.toml`:
```toml
server = "https://registry-1.docker.io"                    # Real upstream Docker Hub endpoint

[host."https://cache.dockerhub.paloma.example"]                # Local mirror tried FIRST
  capabilities = ["pull", "resolve"]                       # Mirror can resolve tags/digests AND download layers
```

`/etc/containerd/certs.d/registry.k8s.io/hosts.toml`:
```toml
server = "https://registry.k8s.io"                         # Upstream Kubernetes system registry

[host."https://cache.k8s.paloma.example"]
  capabilities = ["pull", "resolve"]
```

You should mirror all common upstream registries (`docker.io`, `registry.k8s.io`, `gcr.io`, `ghcr.io`, `quay.io`) on **every** node (`knode-01..06`).

---

### 7.3 Kubelet Configuration: `/var/lib/kubelet/config.yaml` (Relevant Runtime & Eviction Fields)

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cgroupDriver: systemd                                      # Must match containerd SystemdCgroup = true
containerRuntimeEndpoint: unix:///run/containerd/containerd.sock
imageGCHighThresholdPercent: 85                            # Start deleting unused images at 85% disk full
imageGCLowThresholdPercent: 80                             # Stop deleting unused images once down to 80%
evictionHard:
  memory.available: "100Mi"                                # Trigger MemoryPressure & evict Pods below 100Mi free
  nodefs.available: "10%"                                  # Trigger DiskPressure below 10% free rootfs
  imagefs.available: "15%"                                 # Trigger DiskPressure below 15% free imagefs
shutdownGracePeriod: 60s                                   # Total graceful shutdown window on node reboot
shutdownGracePeriodCriticalPods: 20s                       # Last 20s reserved for system-critical Pods
```

---

### 7.4 `RuntimeClass` & Wasm Manifest

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: wasmtime-spin                                      # Referenced by Pod spec.runtimeClassName
handler: spin                                              # Maps to containerd runtime / shim (containerd-shim-spin-v2)
overhead:
  podFixed:
    memory: "10Mi"                                         # Optional fixed overhead added to Pod scheduling math
    cpu: "10m"
scheduling:
  nodeSelector:
    wasm-ready: "true"                                     # Ensures scheduler only picks nodes with the Spin shim installed
```

---

### 7.5 Field-Level Reference Blocks

#### 1. `.spec.containers[*].image`
* **FIELD**: `.spec.containers[*].image` (and `.spec.initContainers[*].image`)
* **TYPE**: `string`
* **MEANING**: Registry address, repository path, and tag or immutable `@sha256:...` digest of the OCI container image.
* **EXPECTED VALUES**: Optional in schema (required in practice); defaults to `docker.io/library/<name>:latest` if registry/tag are omitted.
* **EXAMPLE**: `image: "git.paloma.example:5050/mart/sales:v2.4.1"` or `image: "git.paloma.example:5050/mart/sales@sha256:9f86d081..."`
* **WHY IT EXISTS**: Tells `containerd` exactly where to fetch the root filesystem and startup metadata.
* **OPERATIONAL USE**: Pinning immutable releases in GitOps (`~/manifests`) and auditing which exact build is running in production.
* **OUTPUT INTERPRETATION**: `kubectl describe pod` shows both `Image:` (what you asked for) and `Image ID:` (the resolved `@sha256:...` digest actually running on the node).
* **TROUBLESHOOTING**: If `Image` looks right but old code still runs, check `Image ID`! Using a mutable tag like `:latest` with `IfNotPresent` keeps running stale cached bytes.
* **RELATED FIELDS**: `.spec.containers[*].imagePullPolicy`, `.spec.imagePullSecrets`.

#### 2. `.spec.containers[*].imagePullPolicy`
* **FIELD**: `.spec.containers[*].imagePullPolicy`
* **TYPE**: `string` (enum)
* **MEANING**: Controls when `kubelet` instructs `containerd` to contact the remote registry before starting the container.
* **EXPECTED VALUES**: `"Always"`, `"IfNotPresent"`, `"Never"`. Defaults to `"Always"` if tag is `:latest` or omitted; defaults to `"IfNotPresent"` for any explicit version tag or digest.
* **EXAMPLE**: `imagePullPolicy: IfNotPresent`
* **WHY IT EXISTS**: Balances image freshness against startup speed and resilience if a registry goes offline.
* **OPERATIONAL USE**: Setting `IfNotPresent` on tagged production builds so Pods can still restart if GitLab registry is temporarily unreachable.
* **OUTPUT INTERPRETATION**: In `kubectl describe pod` Events, `Pulled` means a registry fetch occurred; `Container image "..." already present on machine` means `IfNotPresent` used the local cache.
* **TROUBLESHOOTING**: `ErrImageNeverPull` means `imagePullPolicy: Never` was set, yet the image does not exist locally on that worker node.
* **RELATED FIELDS**: `.spec.containers[*].image`, `.spec.imagePullSecrets`.

#### 3. `.spec.imagePullSecrets`
* **FIELD**: `.spec.imagePullSecrets` (Pod spec) or `ServiceAccount.imagePullSecrets`
* **TYPE**: `array` of `LocalObjectReference` (`{ name: string }`)
* **MEANING**: List of `kubernetes.io/dockerconfigjson` Secret names in the **same namespace** holding registry credentials.
* **EXPECTED VALUES**: Optional array; each `name` must exist in the Pod's namespace.
* **EXAMPLE**:
  ```yaml
  imagePullSecrets:
  - name: gitlab-regcred
  ```
* **WHY IT EXISTS**: Lets `kubelet` authenticate to private registries like `git.paloma.example:5050` without exposing credentials in plain Deployment specs.
* **OPERATIONAL USE**: Granting namespaces (`mart-app`, `mart-banking`) access to private GitLab images (can also be attached once to the namespace's `ServiceAccount`).
* **OUTPUT INTERPRETATION**: Missing or wrong secret causes `Failed to pull image ...: unauthorized` or `denied: access forbidden`.
* **TROUBLESHOOTING**: Secrets cannot be referenced across namespaces! If `gitlab-regcred` exists in `mart-app` but not `mart-banking`, Pods in `mart-banking` fail with `ImagePullBackOff`.
* **RELATED FIELDS**: `.spec.containers[*].image`, `ServiceAccount.imagePullSecrets`.

#### 4. `.spec.runtimeClassName` & `RuntimeClass`
* **FIELD**: `Pod.spec.runtimeClassName` / `RuntimeClass.handler` / `RuntimeClass.overhead.podFixed`
* **TYPE**: `string` (`runtimeClassName`, `handler`), `ResourceList` (`podFixed`)
* **MEANING**: Selects a non-default CRI runtime handler (such as Wasm `spin` or Kata `kata-qemu`) configured in `containerd`, plus optional scheduling overhead.
* **EXPECTED VALUES**: Optional string matching an existing cluster-scoped `RuntimeClass` object's `.metadata.name`. If omitted, uses `containerd`'s `default_runtime_name` (`runc`).
* **EXAMPLE**: `runtimeClassName: wasmtime-spin`
* **WHY IT EXISTS**: Allows heterogeneous workloads (standard Linux containers, micro-VMs, Wasm sandboxes) to coexist in one Kubernetes cluster.
* **OPERATIONAL USE**: Running Wasm workloads or stronger-isolated multi-tenant workloads only on capable nodes (via `RuntimeClass.scheduling.nodeSelector`).
* **OUTPUT INTERPRETATION**: If `RuntimeClass` does not exist, API admission rejects Pod creation. If the shim is missing on the chosen node, Pod stays stuck in `CreateContainerError` / `RunContainerError`.
* **TROUBLESHOOTING**: Always combine `RuntimeClass.scheduling.nodeSelector` with labels on nodes that actually have the shim binary installed.
* **RELATED FIELDS**: `RuntimeClass.handler`, `RuntimeClass.overhead.podFixed`, `RuntimeClass.scheduling`.

#### 5. `Node.status.conditions`
* **FIELD**: `.status.conditions` (on `Node`, `apiVersion: v1`)
* **TYPE**: `array` of `NodeCondition` objects (`type`, `status`, `reason`, `message`, `lastHeartbeatTime`)
* **MEANING**: Current health signals reported by `kubelet` to `kube-apiserver`.
* **EXPECTED VALUES**: `Ready: "True"`; `MemoryPressure: "False"`; `DiskPressure: "False"`; `PIDPressure: "False"`.
* **EXAMPLE**:
  ```yaml
  - type: DiskPressure
    status: "False"
    reason: KubeletHasNoDiskPressure
    message: kubelet has no disk pressure
  ```
* **WHY IT EXISTS**: Drives `kube-scheduler` taint injection and `kubelet` Pod eviction decisions automatically.
* **OPERATIONAL USE**: Confirming whether a worker node (`knode-02..06`) is healthy enough for Pods or suffering disk/memory exhaustion.
* **OUTPUT INTERPRETATION**: `Ready: Unknown` means `kubelet` stopped sending heartbeats (node crashed, `kubelet` died, or network split). `DiskPressure: True` means image/rootfs storage crossed the eviction threshold.
* **TROUBLESHOOTING**: Check `lastTransitionTime` and `message` in `kubectl describe node <node>`, then SSH to inspect `df -h`, `free -h`, and `journalctl -u kubelet`.
* **RELATED FIELDS**: `Node.spec.taints`, `Node.status.allocatable`.

---

## 8. What Can You Change? (Customization & Blast Radius)

| Setting | Where to Change | Default | Blast Radius / Risk |
| :--- | :--- | :--- | :--- |
| **Registry Mirrors** | `/etc/containerd/certs.d/<registry>/hosts.toml` | None (upstream direct) | **Low–Medium**: No `containerd` restart needed (once `config_path` is set). Must copy to **all** nodes! |
| **Cgroup Driver** | `/etc/containerd/config.toml` (`SystemdCgroup`) & `/var/lib/kubelet/config.yaml` (`cgroupDriver`) | `systemd` (modern) | **Critical**: Mismatch crashes `kubelet`. Requires restarting `containerd` + `kubelet` (drain node first!). |
| **Pause Sandbox Image** | `/etc/containerd/config.toml` (`sandbox_image`) | `registry.k8s.io/pause:3.10` | **Medium**: Requires `systemctl restart containerd`; keep aligned with `kubeadm` version. |
| **Image GC Thresholds** | `/var/lib/kubelet/config.yaml` (`imageGCHighThresholdPercent`) | `85%` high / `80%` low | **Medium**: Lowering frees disk earlier; requires `systemctl restart kubelet`. |
| **Graceful Node Shutdown** | `/var/lib/kubelet/config.yaml` (`shutdownGracePeriod`) | `0s` (disabled unless configured) | **Medium**: Gives Pods clean drain time during OS `reboot`; requires `systemctl restart kubelet`. |
| **`imagePullPolicy`** | Deployment / Pod YAML | `Always` (`:latest`) / `IfNotPresent` (tagged) | **Low**: Only affects that workload's Pods. |

---

## 9. Troubleshooting Common Problems

### Diagnostic Workflow
1. **Read Pod Events (`kubectl describe pod`)**: Never guess before reading the exact error (`unauthorized` vs `i/o timeout` vs `manifest unknown`).
2. **Isolate Secret vs. Node Network**: Test `sudo crictl pull <image>` on the specific node where the Pod was scheduled.
3. **Check Runtime & Disk Health**: Run `sudo systemctl status containerd`, `sudo journalctl -u kubelet -n 50`, and `df -h`.

---

### Scenario 1: `ImagePullBackOff` — Missing or Misplaced `imagePullSecrets`
* **Symptom**: `kubectl get pods -n mart-banking` shows `ImagePullBackOff`. `kubectl describe pod` says: `Failed to pull image "git.paloma.example:5050/mart/banking:v1.2.0": unauthorized: HTTP Basic: Access denied`.
* **Hypothesis**: Either `imagePullSecrets` is missing from the Deployment, or `gitlab-regcred` exists in `mart-app` but was never created in `mart-banking`.
* **Step-by-Step Verification & Fix**:
  1. Check secrets in `mart-banking` (read-only):
     ```bash
     kubectl get secret -n mart-banking | grep regcred
     ```
  2. Check if the Deployment specifies `imagePullSecrets` (read-only):
     ```bash
     kubectl get deploy mart-banking -n mart-banking -o yaml | grep -A 3 imagePullSecrets
     ```
  3. Create the secret in `mart-banking` (mutating):
     ```bash
     kubectl create secret docker-registry gitlab-regcred --docker-server=git.paloma.example:5050 --docker-username=<username> --docker-password=<token> -n mart-banking
     ```
  4. Delete the failing Pod so the ReplicaSet recreates it cleanly (or verify the existing Pod recovers on its next backoff retry).

### Scenario 2: `ErrImagePull` Timeout on Only One Worker Node (`knode-04`)
* **Symptom**: Pods pull fine on `knode-02` and `knode-03`, but fail on `knode-04` with `dial tcp: lookup registry.k8s.io: i/o timeout`.
* **Hypothesis**: `/etc/containerd/certs.d/registry.k8s.io/hosts.toml` was never deployed to `knode-04` (or `config_path` is missing in `knode-04`'s `/etc/containerd/config.toml`).
* **Step-by-Step Verification & Fix** (SSH to `knode-04`):
  1. Check `config_path` (read-only):
     ```bash
     sudo grep config_path /etc/containerd/config.toml
     ```
     *What you should see*: `config_path = "/etc/containerd/certs.d"`.
  2. Check if `hosts.toml` exists (read-only):
     ```bash
     cat /etc/containerd/certs.d/registry.k8s.io/hosts.toml
     ```
  3. Create the missing directory and `hosts.toml` (mutating):
     ```bash
     sudo mkdir -p /etc/containerd/certs.d/registry.k8s.io
     ```
     Write `/etc/containerd/certs.d/registry.k8s.io/hosts.toml` with `server = "https://registry.k8s.io"` and `[host."https://cache.k8s.paloma.example"]` (`capabilities = ["pull", "resolve"]`).
  4. Verify immediately with `sudo crictl pull registry.k8s.io/pause:3.10`.

### Scenario 3: Node `DiskPressure` & `ContainerCreating` Stuck
* **Symptom**: `kubectl describe node knode-05` shows `DiskPressure: True`. New Pods on `knode-05` hang or get immediately evicted (`Evicted`).
* **Hypothesis**: Old image layers, exited containers, or huge container log files filled `/var/lib/containerd` or `/var/log/pods`.
* **Step-by-Step Verification & Fix** (SSH to `knode-05`):
  1. Check filesystem usage (read-only):
     ```bash
     df -h
     ```
  2. Check largest directories under `/var/lib` or `/var/log` (read-only):
     ```bash
     sudo du -sh /var/lib/containerd
     ```
  3. Prune unused cached images (safe for running Pods — only deletes unreferenced images):
     ```bash
     sudo crictl rmi --prune
     ```
  4. Verify `DiskPressure` returns to `False` via `kubectl describe node knode-05`.

### "If You See X, Investigate Y" Quick Guide

| What You See (X) | Where to Look (Y) | Command to Run |
| :--- | :--- | :--- |
| `ImagePullBackOff` (`unauthorized`) | Missing `imagePullSecrets` in Pod's namespace | `kubectl get secret -n <ns>` |
| `ErrImagePull` (`i/o timeout`) | Missing `/etc/containerd/certs.d/` mirror on that node | `sudo crictl pull <image>` (on node) |
| `ErrImageNeverPull` | `imagePullPolicy: Never` with uncached image | `sudo crictl images` (on node) |
| `misconfigured cgroup driver` | `kubelet` `cgroupDriver` vs `containerd` `SystemdCgroup` | `sudo journalctl -u kubelet -n 30` |
| `DiskPressure: True` | `/var/lib/containerd` or `/var/log/pods` full | `df -h` & `sudo crictl rmi --prune` |
| `ctr images ls` returns empty | Missing `-n k8s.io` namespace flag | `sudo ctr -n k8s.io images ls` |

---

## 10. Key Callouts & Exam Alerts

### ⚠️ Exam Alert (CKA / CKAD / CKS)
* **`dockershim` was removed in Kubernetes v1.24**: Modern exam clusters run `containerd` (or `CRI-O`). Use **`crictl`**—not `docker`—to debug containers and pull images on cluster nodes.
* **Secrets are Namespaced**: An `imagePullSecret` in `default` cannot be used by a Pod in `mart-app`. Each namespace needs its own copy.
* **Cgroup Driver Alignment**: `containerd` (`SystemdCgroup = true`) and `kubelet` (`cgroupDriver: systemd`) must match on every node.

### 🧠 Retrieval Practice
1. What are the two things the `pause` container does for every Pod?
2. Why does `ctr images ls` appear empty on a Kubernetes node unless you add `-n k8s.io`?
3. When you update a `hosts.toml` file under `/etc/containerd/certs.d/` (with `config_path` already set), do you need to restart `containerd`?
4. What is the difference between an image tag (`:v1.2`) and an image digest (`@sha256:...`)?

### ⚡ Common Mistake
* **Using `imagePullPolicy: Always` with `:latest` in production**: If your private registry (`git.paloma.example:5050`) goes down for maintenance while a node reboots or a Pod scales up, every new Pod fails with `ImagePullBackOff` even though the image is already sitting on the node's disk! Always deploy immutable version tags or digests in production.

### 📋 Key Concept
* **Containers Are Just Isolated Linux Processes**: There is no guest kernel or hypervisor inside a standard `runc` container. Namespaces isolate *what a process can see* (PIDs, network, mounts), and cgroups limit *what it can use* (CPU, RAM). That is why a `cgroupDriver` mismatch between `kubelet` and `containerd` breaks resource accounting and crashes `kubelet`.

### 💡 Pro Tip
* During cluster maintenance or upgrades (`kubeadm upgrade` + `containerd` upgrade), drain the node first (`kubectl drain <node> --ignore-daemonsets --delete-emptydir-data`). Even though `containerd-shim-runc-v2` tries to keep running tasks alive during a `containerd` restart, draining prevents active user traffic from hitting surprises.

### 🔬 Hands-On Exercise
Run these safe read-only inspections on one worker node (e.g., `knode-02`):
1. Check `containerd` version and runtime status from `kubectl`:
   ```bash
   kubectl get nodes -o wide
   ```
2. SSH to `knode-02` and list Pod sandboxes (`pause` + status):
   ```bash
   sudo crictl pods
   ```
3. List cached images on `knode-02`:
   ```bash
   sudo crictl images
   ```
4. Check which registry mirrors are configured:
   ```bash
   ls -la /etc/containerd/certs.d/
   ```
5. Check `kubelet` image GC and cgroup settings:
   ```bash
   sudo grep -E "cgroupDriver|imageGC" /var/lib/kubelet/config.yaml
   ```

---

## 11. Cheat Sheet

| Action | Human-Way Command |
| :--- | :--- |
| Check node status & runtime version | `kubectl get nodes -o wide` |
| Inspect node pressure & conditions | `kubectl describe node <node-name>` |
| List `RuntimeClass` objects | `kubectl get runtimeclass` |
| Create registry pull secret | `kubectl create secret docker-registry gitlab-regcred --docker-server=... --docker-username=<user> --docker-password=<token> -n <ns>` |
| List Pod sandboxes on node | `sudo crictl pods` |
| List all containers (including crashed) | `sudo crictl ps -a` |
| Read container logs on node | `sudo crictl logs <container-id>` |
| Test image pull via mirrors on node | `sudo crictl pull <image>` |
| List cached images via `crictl` | `sudo crictl images` |
| Prune unused images on node | `sudo crictl rmi --prune` |
| Inspect `containerd` images (`ctr`) | `sudo ctr -n k8s.io images ls` |
| View `kubelet` logs on node | `sudo journalctl -u kubelet -n 50 --no-pager` |
| View `containerd` logs on node | `sudo journalctl -u containerd -n 50 --no-pager` |

---

## 12. Assessment & Practice Exercises

### A. Knowledge Check
1. Why did Kubernetes remove `dockershim` in v1.24, and why do Docker-built container images still work in Kubernetes today?
2. Explain the difference between a `containerd` **Image**, **Snapshot (OverlayFS)**, **Container**, and **Task**.
3. Why does a Pod running **Wasm** via `RuntimeClass` start in under 1 millisecond compared to a standard Linux container?

### B. Command Practice (Predict Output First!)
1. On `knode-02` (an active Kubernetes worker node running 20 Pods), you run `sudo ctr images ls` (without `-n k8s.io`). What will it print and why?
2. A Deployment sets `image: git.paloma.example:5050/mart/sales:v2.3.0` and leaves `imagePullPolicy` blank. What value does Kubernetes set by default? What if the image was `...:latest`?
3. You run `kubectl describe node knode-03` and see `DiskPressure: True`. What automatic action will `kubelet` perform?

### C. YAML / Config Reading
Read these two snippets from `knode-04` and answer the questions below:

Snippet 1 (`/etc/containerd/config.toml`):
```toml
[plugins."io.containerd.grpc.v1.cri".registry]
  config_path = "/etc/containerd/certs.d"
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
  SystemdCgroup = true
```
Snippet 2 (`/var/lib/kubelet/config.yaml`):
```yaml
cgroupDriver: cgroupfs
imageGCHighThresholdPercent: 85
imageGCLowThresholdPercent: 80
```
1. What is misconfigured between Snippet 1 and Snippet 2, and what error will `kubelet` log?
2. If you add a new file `/etc/containerd/certs.d/ghcr.io/hosts.toml`, do you need to restart `containerd`? Why or why not?

### D. Troubleshooting Scenario
**Symptom**: A Pod in namespace `mart-banking` is stuck in `ImagePullBackOff` for `git.paloma.example:5050/mart/auth:v1.9.0`. You SSH into `knode-02` (where the Pod is scheduled) and run `sudo crictl pull git.paloma.example:5050/mart/auth:v1.9.0` with no extra flags—wait: assume `crictl` succeeds using node-level auth or public pull, OR `curl -I https://git.paloma.example:5050/v2/` returns `401 Unauthorized` (confirming the registry is reachable!). Meanwhile `kubectl describe pod` shows `failed to authorize: failed to fetch anonymous token: unexpected status ... 401 Unauthorized`.

**Hints (Read before jumping to the solution!)**:
* *Hint 1*: The network path and DNS to `git.paloma.example:5050` work! So is this a mirror problem?
* *Hint 2*: You know `gitlab-regcred` already exists in `mart-app`. Does that help a Pod in `mart-banking`?
* *Hint 3*: Which two places in `mart-banking` should you inspect?

### E. Practical Challenge
1. Write a complete `RuntimeClass` manifest named `wasmtime-spin` using `handler: spin`, `10Mi` memory overhead, and `nodeSelector: runtime: wasm`.
2. Write the 3 human-way commands you would run on a worker node suffering from `DiskPressure: True` to verify disk usage, inspect cached images, and safely prune unused images.

### F. Competency Checklist
Before moving to Lesson 0003, confirm you can do all of these:
- [ ] Explain CRI, `dockershim` removal (v1.24), `containerd`, `runc`, and the `pause` Pod sandbox.
- [ ] Explain the difference between `crictl` and `ctr -n k8s.io`.
- [ ] Configure `/etc/containerd/certs.d/<registry>/hosts.toml` mirrors and explain `config_path`.
- [ ] Choose safely between `Always` vs `IfNotPresent` and tags vs `@sha256:` digests.
- [ ] Create and wire `imagePullSecrets` in the correct namespace.
- [ ] Explain `RuntimeClass`, `PodOverhead`, and how `Wasm` runs via `runwasi`.
- [ ] Diagnose `ImagePullBackOff`, `ContainerCreating`, `DiskPressure`, and `cgroupDriver` mismatches.

---

### Answer Key

#### Multiple-Choice & Scenario Quiz

**Question 1**: A Pod is stuck in `ImagePullBackOff` with `401 Unauthorized`. Testing `curl -I https://git.paloma.example:5050/v2/` from the worker node connects immediately (HTTP 401 challenge, proving TLS and DNS work). What is the most likely cause?
* **A)** `containerd` daemon is stopped.
* **B)** `imagePullSecrets` is missing from the Pod/ServiceAccount, or the Secret is in the wrong namespace.
* **C)** `containerd` does not support OCI images.
* **D)** The worker node disk is 100% full.
* **Correct Answer**: **B**.
  * *Why A is wrong*: If `containerd` were stopped, `kubelet` would fail with CRI socket connection refused, not an HTTP `401 Unauthorized` from the registry.
  * *Why C is wrong*: `containerd` natively uses OCI images.
  * *Why D is wrong*: A full disk triggers `DiskPressure` and filesystem write errors, not `401 Unauthorized`.

**Question 2**: You add `/etc/containerd/certs.d/registry.k8s.io/hosts.toml` on `knode-02`. Pods pulling `registry.k8s.io/pause:3.10` now succeed on `knode-02`, but Pods scheduled to `knode-03` still fail with `ErrImagePull` (`i/o timeout`). Why?
* **A)** You forgot to restart `containerd` on `knode-02`.
* **B)** Mirror configurations under `/etc/containerd/certs.d/` are local to each node, and `knode-03` is missing the file.
* **C)** `knode-03` ignores `hosts.toml` for `pause` images.
* **D)** `RuntimeClass` needs to be created for mirrors.
* **Correct Answer**: **B**.
  * *Why A is wrong*: `knode-02` already worked—proving `config_path` was active and `hosts.toml` took effect without restarting.
  * *Why C is wrong*: `containerd` applies `certs.d` mirrors to all pulls equally, including `pause`, once configured on that node.
  * *Why D is wrong*: `RuntimeClass` selects container/Wasm execution handlers, not registry mirrors.

**Question 3**: After upgrading a node, `kubelet` crash-loops with `kubelet cgroup driver "cgroupfs" is different from containerd cgroup driver "systemd"`. What is the recommended production fix?
* **A)** Reinstall `containerd` from apt.
* **B)** Change `SystemdCgroup = false` in `/etc/containerd/config.toml`.
* **C)** Set `cgroupDriver: systemd` in `/var/lib/kubelet/config.yaml` and restart `kubelet`.
* **D)** Delete the node object with `kubectl delete node`.
* **Correct Answer**: **C**.
  * *Why A is wrong*: Reinstalling `containerd` leaves the mismatch intact.
  * *Why B is wrong*: While matching both on `cgroupfs` technically runs, `systemd` is the modern standard cgroup driver on systemd Linux hosts; splitting cgroup managers causes instability under pressure.
  * *Why D is wrong*: Deleting the Node object from the API server does not fix `kubelet`'s local config file.

#### Answers to Exercises A–E
* **A1**: `dockershim` was extra maintenance glue inside `kubelet` translating CRI calls to Docker's full daemon (`dockerd`), which itself called `containerd` underneath. Docker images follow the open **OCI** standard, so `containerd` pulls and runs them directly with zero changes to your `Dockerfile`s.
* **A2**: **Image** = immutable manifest + compressed read-only layers; **Snapshot** = unpacked OverlayFS read-only layers + thin writable layer; **Container** = metadata + OCI spec + mounted rootfs; **Task** = the live Linux PID executing inside namespaces/cgroups.
* **A3**: Wasm modules have no Linux guest OS user-space and do not spin up full Linux namespaces or init processes per instance; the `runwasi` shim loads bytecode directly into an in-memory capability sandbox in microseconds.
* **B1**: Empty output! Kubernetes stores all images and containers in the `k8s.io` containerd namespace (`sudo ctr -n k8s.io images ls`).
* **B2**: For `:v2.3.0`, Kubernetes defaults `imagePullPolicy` to `IfNotPresent`. For `:latest` (or no tag), it defaults to `Always`.
* **B3**: `kubelet` runs aggressive image garbage collection (`crictl` equivalent) to delete unused cached images and, if pressure continues, evicts lower-priority Pods (`BestEffort` first) and rejects new Pods until disk space recovers.
* **C1**: `containerd` uses `SystemdCgroup = true`, while `kubelet` has `cgroupDriver: cgroupfs`. `kubelet` will crash on startup logging `misconfigured cgroup driver: kubelet cgroup driver "cgroupfs" is different from containerd cgroup driver "systemd"`.
* **C2**: **No restart needed.** Because `config_path = "/etc/containerd/certs.d"` is already enabled in `config.toml`, `containerd` reads `certs.d/` dynamically on every pull.
* **D (Solution)**:
  1. Network/DNS is healthy (`401` proves the registry answered).
  2. Secrets are strictly namespaced—having `gitlab-regcred` in `mart-app` does nothing for `mart-banking`.
  3. Inspect `kubectl get secret -n mart-banking` and `kubectl get deploy <name> -n mart-banking -o yaml | grep -A 3 imagePullSecrets`. Create `gitlab-regcred` in `mart-banking` and ensure the Deployment (or ServiceAccount) references it.
* **E1**:
  ```yaml
  apiVersion: node.k8s.io/v1
  kind: RuntimeClass
  metadata:
    name: wasmtime-spin
  handler: spin
  overhead:
    podFixed:
      memory: "10Mi"
  scheduling:
    nodeSelector:
      runtime: wasm
  ```
* **E2**:
  1. `df -h /var/lib/containerd` (check free disk space)
  2. `sudo crictl images` (inspect cached images)
  3. `sudo crictl rmi --prune` (safely remove unused cached images)
