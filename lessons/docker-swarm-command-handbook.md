# Docker Swarm Command Handbook

## Production-oriented reference: commands, switches, workflows, and troubleshooting

> **Audience:** Docker users moving into real-world Swarm operations.
>
> **Scope:** Swarm-mode commands plus the general Docker commands you
> routinely need to inspect and debug a Swarm cluster. This is a
> practical reference, not a list of every command in the entire Docker
> CLI.
>
> **Version note:** Docker CLI options vary by Engine/API version. Check
> `docker version` and each local `docker <command> --help` before using
> newer flags. Some options documented by current Docker releases
> require a newer API than older hosts provide.

------------------------------------------------------------------------

## 1. What problem does Docker Swarm solve?

A single Docker host can run containers, but it does not coordinate a
fleet of hosts. You must decide where containers run, replace failed
containers, distribute replicas, publish services, and coordinate
updates.

Swarm is Docker Engine's built-in container orchestrator. It turns
multiple Docker Engines into one cluster and lets you declare the
desired state of applications.

### What Swarm manages

-   **Nodes:** Docker Engines participating in the cluster.
-   **Managers:** Maintain cluster state, schedule tasks, and expose the
    cluster-management API.
-   **Workers:** Run assigned tasks. A manager can also run tasks unless
    drained.
-   **Services:** The desired definition of an application workload.
-   **Tasks:** Individual scheduled attempts to run a service container.
-   **Stacks:** Groups of services deployed from a Compose file.
-   **Overlay networks:** Multi-host networks for service-to-service
    communication.
-   **Secrets and configs:** Centrally managed files delivered to
    services.

### Mental model

``` text
                    Operators
                        |
                Docker CLI (manager)
                        |
              +---------------------+
              |   Manager quorum    |
              | Raft cluster state  |
              +---------------------+
                 /       |       \
                /        |        \
          Worker 1   Worker 2   Manager 3
             |          |          |
          Task A     Task B     Task C
             \__________|__________/
                 Overlay network
```

A service is the desired state ("run 4 replicas"). Tasks are the
scheduler's individual work assignments ("run this replica on node 2").

### Docker alone vs Swarm

  -----------------------------------------------------------------------
  Standalone Docker                   Docker Swarm
  ----------------------------------- -----------------------------------
  `docker run` starts a container on  `docker service create` declares a
  one host                            cluster service

  You restart or replace containers   Swarm reconciles tasks toward
  yourself                            desired state

  You choose the host manually        Scheduler chooses eligible nodes

  Compose is commonly used on one     `docker stack deploy` deploys a
  host                                multi-service stack

  Container IPs are host-local        Overlay networking connects
                                      services across nodes

  You manage rollout steps yourself   Service update policies coordinate
                                      rolling updates
  -----------------------------------------------------------------------

### Production request path

``` text
Client
  |
Published service port
  |
Swarm routing mesh / ingress network
  |
Service virtual IP (VIP) or DNSRR
  |
One of the service tasks
  |
Container
```

------------------------------------------------------------------------

## 2. Before running commands

### Know which node you are connected to

``` bash
docker context ls
docker context show
docker info
docker version
```

-   `docker context ls` lists configured Docker endpoints.
-   `docker context show` prints the active context name.
-   `docker info` shows Engine and Swarm state.
-   `docker version` shows client/server versions and API versions.

**Important:** Most cluster-management commands (`docker node`,
`docker service`, `docker stack`, `docker secret`, `docker config`, and
`docker swarm`) must be run against a manager. `docker service ps` and
`docker node ls` are not worker-node commands.

### Global Docker CLI switches

These switches can appear before a Docker command, for example
`docker --context prod node ls`.

  ---------------------------------------------------------------------------
  Switch                  Meaning                 When to use it
  ----------------------- ----------------------- ---------------------------
  `-H`, `--host`          Connect to a Docker     Target a specific Engine;
                          daemon socket or TCP    be careful with remote TCP
                          endpoint                access

  `--context`             Select a configured     Switch between lab,
                          Docker context          staging, and production

  `--config`              Use an alternate Docker Isolate CLI
                          CLI config directory    credentials/configuration

  `-D`, `--debug`         Enable client debug     Diagnose CLI/API
                          output                  communication

  `-l`, `--log-level`     Set client log level    Increase diagnostics
                          (`debug`, `info`,       
                          `warn`, `error`,        
                          `fatal`)                

  `--tls`                 Use TLS; commonly       Secure daemon connections
                          enabled automatically   
                          with TLS verification   

  `--tlscacert`           CA certificate path     Trust a private daemon CA

  `--tlscert`             Client certificate path Authenticate to a
                                                  TLS-protected daemon

  `--tlskey`              Client private key path Authenticate to a
                                                  TLS-protected daemon

  `--tlsverify`           Verify daemon TLS       Avoid trusting an
                          certificate             unverified remote daemon

  `-v`, `--version`       Print CLI version and   Quick client-version check
                          exit                    
  ---------------------------------------------------------------------------

### Safe operating rule

Read state first, decide second, mutate third.

``` bash
docker info
docker node ls
docker service ls
docker stack ls
```

Do not run destructive commands against a production context until you
have confirmed the context, cluster, target object, and impact.

------------------------------------------------------------------------

## 3. `docker swarm` --- cluster lifecycle and security

### Command map

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `docker swarm init`                 Create a new Swarm and make this
                                      Engine a manager

  `docker swarm join`                 Join this Engine to an existing
                                      Swarm

  `docker swarm join-token`           Display or rotate worker/manager
                                      join tokens

  `docker swarm leave`                Remove this Engine from the Swarm

  `docker swarm update`               Change cluster-wide Swarm settings

  `docker swarm ca`                   Inspect or rotate the Swarm root CA

  `docker swarm unlock`               Unlock an autolocked manager after
                                      daemon restart

  `docker swarm unlock-key`           Display or rotate the manager
                                      unlock key
  -----------------------------------------------------------------------

### 3.1 Initialize a Swarm

``` bash
docker swarm init --advertise-addr 10.0.0.10
```

  -----------------------------------------------------------------------------------
  Switch                              Meaning                 When to use it
  ----------------------------------- ----------------------- -----------------------
  `--advertise-addr`                  Address other nodes     Multi-NIC hosts;
                                      should use to reach     specify the routable
                                      this manager            cluster address

  `--listen-addr`                     Local address/interface Bind manager control
                                      and port for inbound    traffic to a specific
                                      manager traffic;        interface
                                      default is              
                                      `0.0.0.0:2377`          

  `--data-path-addr`                  Address/interface used  Separate control-plane
                                      for container data-path and application traffic
                                      traffic                 networks

  `--data-path-port`                  UDP port for overlay    Change the overlay
                                      data path; default is   VXLAN UDP port where
                                      4789                    required

  `--availability`                    Initial node            Initialize a manager
                                      availability: `active`, that should not run
                                      `pause`, or `drain`     application tasks with
                                                              `drain`

  `--autolock`                        Encrypt manager key     Stronger protection for
                                      material at rest and    manager state; securely
                                      require unlock after    store the unlock key
                                      daemon restart          

  `--cert-expiry`                     Node certificate        Adjust certificate
                                      lifetime                renewal policy

  `--default-addr-pool`               Default subnet pool(s)  Prevent overlap with
                                      for automatically       existing network ranges
                                      allocated overlay       
                                      networks                

  `--default-addr-pool-mask-length`   Subnet mask length      Define per-network
                                      allocated from the      subnet size
                                      default pool            

  `--dispatcher-heartbeat`            Worker heartbeat        Advanced tuning;
                                      interval                normally keep the
                                                              default

  `--external-ca`                     Configure an external   Integrate a supported
                                      certificate-signing     external CA
                                      endpoint                

  `--force-new-cluster`               Recover a manager by    Disaster recovery only;
                                      forming a new           understand quorum and
                                      single-manager cluster  backup state first
                                      from its existing state 

  `--max-snapshots`                   Number of old Raft      Advanced
                                      snapshots to retain     recovery/debugging
                                                              policy

  `--snapshot-interval`               Raft log entries        Advanced manager-state
                                      between snapshots       tuning

  `--task-history-limit`              Number of historical    Control task-history
                                      task records retained   visibility/storage
  -----------------------------------------------------------------------------------

**What to see:** A success message identifies the new manager and prints
a worker join command. Treat the join token as a credential.

**Production notes** - Use a stable, routable manager address. Do not
advertise a temporary or public interface by accident. - Open the
required ports between nodes: TCP 2377 for manager control, TCP/UDP 7946
for node communication, and UDP 4789 for overlay data path by default.
Adapt firewall rules if you changed ports. - Use an odd number of
managers, commonly 3 or 5, to maintain quorum through failures. - Plan
address pools before creating overlay networks; overlapping subnets
cause hard-to-debug routing problems.

### 3.2 Join a node

Run the join command on the machine being added:

``` bash
docker swarm join --token <worker-token> 10.0.0.10:2377
```

  -----------------------------------------------------------------------
  Switch                  Meaning                 When to use it
  ----------------------- ----------------------- -----------------------
  `--token`               Worker or manager join  Required to
                          token                   authenticate the node's
                                                  role

  `--advertise-addr`      Address this joining    Multi-NIC
                          node advertises         worker/manager

  `--listen-addr`         Local address/port on   Bind to a specific
                          which it listens        interface

  `--data-path-addr`      Interface/address used  Dedicated data network
                          for overlay data        
                          traffic                 

  `--availability`        Initial scheduling      Join a node as `drain`
                          availability            when preparing it for
                                                  manager-only duties
  -----------------------------------------------------------------------

To join as a manager, use the manager token instead of the worker token.
The token determines the role.

### 3.3 Get or rotate join tokens

``` bash
docker swarm join-token worker
docker swarm join-token manager
docker swarm join-token --rotate worker
docker swarm join-token --rotate manager
```

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `worker`                            Display the worker join
                                      command/token

  `manager`                           Display the manager join
                                      command/token

  `--rotate`                          Invalidate the previous token for
                                      that role and issue a new one

  `-q`, `--quiet`                     Print only the token
  -----------------------------------------------------------------------

**Security:** Do not paste join tokens into tickets, chat rooms, shell
history, or public logs. Rotate a token if it may have leaked.

### 3.4 Leave a Swarm

Worker:

``` bash
docker swarm leave
```

Manager, only when you understand the quorum impact:

``` bash
docker swarm leave --force
```

  -----------------------------------------------------------------------
  Switch                  Meaning                 Warning
  ----------------------- ----------------------- -----------------------
  `--force`               Force a manager to      Can damage quorum if
                          leave without first     used carelessly; do not
                          demoting it             use as routine cleanup

  -----------------------------------------------------------------------

A manager should generally be demoted before it leaves. Maintain a
manager majority while changing membership.

### 3.5 Update Swarm settings

``` bash
docker swarm update --autolock=true
docker swarm update --task-history-limit 10
```

Common switches (availability depends on Engine/API version):

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `--autolock=true` /                 Enable or disable manager autolock
  `--autolock=false`                  

  `--cert-expiry`                     Set node certificate validity

  `--dispatcher-heartbeat`            Set worker heartbeat interval

  `--max-snapshots`                   Set retained old Raft snapshots

  `--snapshot-interval`               Set Raft snapshot interval

  `--task-history-limit`              Set retained task history
  -----------------------------------------------------------------------

### 3.6 Unlock key

``` bash
docker swarm unlock-key
docker swarm unlock-key --rotate
docker swarm unlock-key --quiet
docker swarm unlock
```

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `--rotate`                          Replace the current unlock key

  `-q`, `--quiet`                     Print only the key

  `docker swarm unlock`               Prompt for/provide the unlock key
                                      to unlock a manager
  -----------------------------------------------------------------------

Store the key in an approved secrets vault. Losing it can prevent an
autolocked manager from restarting normally.

### 3.7 Root CA

``` bash
docker swarm ca
docker swarm ca --rotate
```

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `--rotate`                          Rotate the Swarm root CA

  `--ca-cert`                         Supply a CA certificate for the new
                                      root, where supported

  `--external-ca`                     Configure an external CA endpoint,
                                      where supported

  `--ca-key`                          Supply a CA key where supported;
                                      protect it as a high-value secret
  -----------------------------------------------------------------------

CA rotation is a security/maintenance operation. Read the local
`docker swarm ca --help` and schedule it deliberately.

------------------------------------------------------------------------

## 4. `docker node` --- manage cluster machines

### Command map

  Command                 Purpose
  ----------------------- -------------------------------
  `docker node ls`        List nodes
  `docker node inspect`   Detailed node information
  `docker node ps`        Tasks assigned to a node
  `docker node update`    Change availability or labels
  `docker node promote`   Promote worker(s) to manager
  `docker node demote`    Demote manager(s) to worker
  `docker node rm`        Remove a node record

### 4.1 List nodes

``` bash
docker node ls
docker node ls --filter role=manager
docker node ls --filter availability=drain
docker node ls --quiet
```

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `-f`, `--filter`                    Filter by supported fields such as
                                      `id`, `label`, `membership`,
                                      `name`, `role`, and `availability`

  `-q`, `--quiet`                     Print node IDs only

  `--format`                          Format output using a Go template
  -----------------------------------------------------------------------

Read the columns: - **HOSTNAME:** machine name. - **STATUS:** node
connection state, such as `Ready` or `Down`. - **AVAILABILITY:**
scheduler state: `Active`, `Pause`, or `Drain`. - **MANAGER STATUS:**
manager role/reachability and leader status. - **ENGINE VERSION:**
Docker Engine version reported by the node.

### 4.2 Inspect a node

``` bash
docker node inspect worker-01
docker node inspect --pretty worker-01
```

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `--pretty`                          Human-readable formatted details

  `-f`, `--format`                    Go template output

  `-s`, `--size`                      Not a general node-inspect switch;
                                      do not assume it applies
  -----------------------------------------------------------------------

Inspect node labels, platform, resources, manager status, and address
when diagnosing scheduling.

### 4.3 Show tasks on a node

``` bash
docker node ps worker-01
docker node ps --no-trunc worker-01
docker node ps --filter desired-state=running worker-01
```

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `-f`, `--filter`                    Filter tasks by supported task
                                      fields such as desired state, name,
                                      node, or ID

  `--no-trunc`                        Show full IDs and avoid truncating
                                      long values

  `-q`, `--quiet`                     Print task IDs only

  `--format`                          Format output
  -----------------------------------------------------------------------

Use this to answer: "What is this machine running?" and "Which task
failed here?"

### 4.4 Drain a node for maintenance

``` bash
docker node update --availability drain worker-02
```

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `--availability active`             Allow the scheduler to place tasks
                                      on this node

  `--availability pause`              Prevent new tasks from being
                                      assigned, while existing tasks
                                      continue running

  `--availability drain`              Prevent new tasks and move
                                      Swarm-managed service tasks away
                                      from the node

  `--label-add key=value`             Add/update a node label

  `--label-rm key`                    Remove a node label

  `--role`                            Not a normal node-update role
                                      switch; use promote/demote commands
  -----------------------------------------------------------------------

After maintenance:

``` bash
docker node update --availability active worker-02
```

**Important:** Drain affects Swarm service tasks, not arbitrary
standalone containers started with `docker run`.

### 4.5 Labels and placement

``` bash
docker node update --label-add disk=ssd worker-01
docker node update --label-add zone=west worker-02
docker node update --label-rm zone worker-02
```

Labels are key/value metadata used by placement constraints. They do not
automatically move a service unless its placement rules require a
different node.

### 4.6 Promote and demote

``` bash
docker node promote worker-03
docker node demote manager-03
```

No common operational switches are required; provide one or more node
names/IDs.

**Quorum rule:** A majority of managers must be available to make
progress. For 3 managers, quorum is 2; for 5, quorum is 3. Do not
casually demote or stop multiple managers.

### 4.7 Remove a node

``` bash
docker node rm worker-03
docker node rm --force worker-03
```

  -----------------------------------------------------------------------
  Switch                  Meaning                 When to use it
  ----------------------- ----------------------- -----------------------
  `-f`, `--force`         Force removal of the    Only when normal
                          node record             removal is impossible
                                                  and the node's state is
                                                  understood

  -----------------------------------------------------------------------

Preferred workflow: drain if appropriate, have the node leave the Swarm,
then remove its node record from a manager.

------------------------------------------------------------------------

## 5. `docker service` --- the most important Swarm command family

A service is a declarative workload. You tell Swarm how many tasks
should exist and what each task should run. Swarm schedules and
reconciles them.

### Command map

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `docker service create`             Create a service

  `docker service ls`                 List services

  `docker service inspect`            Inspect service configuration

  `docker service ps`                 List service tasks and task history

  `docker service logs`               Read service logs

  `docker service scale`              Change replica count

  `docker service update`             Change a service

  `docker service rollback`           Roll back the previous service
                                      specification

  `docker service rm`                 Remove service(s)
  -----------------------------------------------------------------------

### 5.1 List services

``` bash
docker service ls
docker service ls --filter name=api
docker service ls --filter mode=replicated
docker service ls --quiet
```

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `-f`, `--filter`                    Filter by supported service fields
                                      such as `id`, `label`, `mode`, and
                                      `name`

  `-q`, `--quiet`                     IDs only

  `--format`                          Go template output
  -----------------------------------------------------------------------

Read `REPLICAS` as actual running/ready tasks versus desired tasks, for
example `3/3`. If it says `2/3`, investigate task state.

### 5.2 Inspect a service

``` bash
docker service inspect api
docker service inspect --pretty api
```

  Switch             Meaning
  ------------------ --------------------------------------
  `--pretty`         Human-readable service specification
  `-f`, `--format`   Go template output

Inspect image, replicas/mode, networks, mounts, published ports,
placement constraints, resources, secrets/configs, and update policy.

### 5.3 Inspect service tasks

``` bash
docker service ps api
docker service ps --no-trunc api
docker service ps --filter desired-state=running api
docker service ps --filter 'desired-state=shutdown' api
```

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `-f`, `--filter`                    Filter tasks by fields such as
                                      desired state, name, node, or ID

  `--no-trunc`                        Show full task IDs and error text

  `-q`, `--quiet`                     Task IDs only

  `--format`                          Go template output
  -----------------------------------------------------------------------

**Professional debugging habit:** Use `--no-trunc` when a task fails.
The `ERROR` column often contains the actual reason: image pull failure,
rejected placement, mount failure, or port conflict.

### 5.4 Read service logs

``` bash
docker service logs api
docker service logs --follow api
docker service logs --tail 100 api
docker service logs --since 30m api
docker service logs --timestamps api
docker service logs --details api
```

  -----------------------------------------------------------------------
  Switch                  Meaning                 When to use it
  ----------------------- ----------------------- -----------------------
  `-f`, `--follow`        Stream new log lines    Watch startup or an
                                                  incident

  `--tail`                Number of most recent   Limit noisy output
                          lines; `all` is also    
                          accepted                

  `--since`               Show logs since a       Focus on a recent
                          timestamp/duration      incident

  `-t`, `--timestamps`    Include timestamps      Correlate events across
                                                  nodes

  `--details`             Include extra           Diagnose metadata
                          attributes provided by  
                          the logging driver      

  `--no-resolve`          Do not resolve          Avoid name-resolution
                          task/node names, where  overhead
                          supported               
  -----------------------------------------------------------------------

`docker service logs` depends on a compatible logging driver and log
availability. If logs are missing, inspect the service logging
configuration and the node/container logs.

### 5.5 Scale a service

``` bash
docker service scale api=5
docker service scale api=2 worker=4
```

There are no special switches in the normal form. The `SERVICE=REPLICAS`
argument sets the desired replica count.

Expected result: Swarm creates or removes tasks until the service
converges toward the requested number. A replica count is not a
guarantee that tasks can be scheduled; resources and constraints still
apply.

### 5.6 Create a production-minded service

``` bash
docker service create \
  --name api \
  --replicas 3 \
  --publish published=8080,target=8080,protocol=tcp,mode=ingress \
  --network app-net \
  --reserve-cpu 0.25 \
  --reserve-memory 256M \
  --limit-cpu 1 \
  --limit-memory 512M \
  --update-parallelism 1 \
  --update-delay 10s \
  --update-order start-first \
  --update-failure-action rollback \
  --restart-condition on-failure \
  --restart-delay 5s \
  --with-registry-auth \
  registry.example.com/team/api:1.4.2
```

This is an illustrative pattern. Ensure the network exists, the image is
accessible, and the registry credentials are available.

#### `service create` switches --- identity and image

  ---------------------------------------------------------------------------
  Switch                      Meaning                 When to use it
  --------------------------- ----------------------- -----------------------
  `--name`                    Assign service name     Stable operational
                                                      identity

  `--mode`                    `replicated`, `global`, Replicas, one-per-node
                              `replicated-job`, or    agents, or finite jobs
                              `global-job`            

  `--replicas`                Desired task count for  Set application
                              replicated mode         capacity

  `--replicas-max-per-node`   Maximum tasks of this   Spread replicas across
                              service per node        machines

  `--with-registry-auth`      Send registry auth      Private registry image
                              details to agents       pulls

  `--no-resolve-image`        Skip registry           Advanced/offline or
                              digest/platform         registry
                              resolution              troubleshooting;
                                                      understand image
                                                      consistency trade-off

  `--quiet` / `-q`            Suppress progress       Scripts or quieter
                              output                  output

  `--detach` / `-d`           Return without waiting  Automation; default
                              for convergence         behavior may wait
                                                      depending on CLI
                                                      version

  `--hostname`                Set container hostname  Software requiring a
                                                      known hostname

  `--workdir` / `-w`          Set working directory   Override image working
                              in container            directory

  `--user` / `-u`             Run as user or UID,     Least privilege
                              optionally group        

  `--init`                    Use a small init        Reap child processes
                              process inside the      and forward signals
                              container               

  `--tty` / `-t`              Allocate a pseudo-TTY   Interactive-style
                                                      workloads; uncommon for
                                                      services

  `--args`                    Override command        Change image command
                              arguments               arguments
  ---------------------------------------------------------------------------

#### Environment, DNS, and process settings

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `--env`, `-e`                       Set an environment variable; repeat
                                      for multiple values

  `--dns`                             Add a custom DNS server

  `--dns-option`                      Add a DNS resolver option

  `--dns-search`                      Add a DNS search domain

  `--host`                            Add a host-to-IP mapping
                                      (`host:ip`)

  `--sysctl`                          Set namespaced kernel parameters
                                      supported by the container

  `--ulimit`                          Set process resource limits

  `--stop-signal`                     Signal sent to stop the container

  `--stop-grace-period`               Time to wait before force-killing
                                      after stop signal

  `--cap-add`                         Add Linux capability

  `--cap-drop`                        Drop Linux capability

  `--read-only`                       Make container root filesystem
                                      read-only

  `--no-healthcheck`                  Disable image-defined health check

  `--isolation`                       Select isolation mode where
                                      supported (platform-specific)

  `--oom-score-adj`                   Adjust OOM-killer preference within
                                      supported range
  -----------------------------------------------------------------------

#### Resource controls

  -----------------------------------------------------------------------
  Switch                  Meaning                 Practical use
  ----------------------- ----------------------- -----------------------
  `--reserve-cpu`         Reserve CPU capacity    Scheduler placement
                          for scheduling          requirement

  `--reserve-memory`      Reserve memory for      Prevent overpacking
                          scheduling              nodes

  `--limit-cpu`           CPU usage limit         Bound CPU consumption

  `--limit-memory`        Memory limit            Prevent one service
                                                  consuming all host
                                                  memory

  `--limit-pids`          Maximum process count   Limit process explosion

  `--memory-swap`         Memory plus swap limit  Advanced memory policy;
                          semantics               verify Engine/API
                                                  support

  `--memory-swappiness`   Tune swapping behavior  Advanced Linux memory
                                                  tuning
  -----------------------------------------------------------------------

Reservations affect placement decisions; limits constrain runtime
resource use. Do not set limits so low that normal startup or traffic
spikes cause repeated task failures.

#### Networking and mounts

  Switch              Meaning
  ------------------- ------------------------------------------------------
  `--network`         Attach service tasks to one or more networks
  `--publish`, `-p`   Publish a service port
  `--mount`           Attach a bind mount, volume, or supported mount type
  `--config`          Attach a Swarm config to the service
  `--secret`          Attach a Swarm secret to the service

Published port long syntax:

``` bash
--publish published=8080,target=80,protocol=tcp,mode=ingress
```

-   `published=8080`: port clients connect to.
-   `target=80`: port inside the service task.
-   `protocol=tcp`: TCP or UDP.
-   `mode=ingress`: routing mesh accepts traffic on Swarm nodes.
-   `mode=host`: publish directly on each node running a task; port
    conflicts and placement matter.

Mount long syntax example:

``` bash
--mount type=volume,source=api-data,target=/var/lib/api
```

-   `type`: `volume`, `bind`, or supported mount type.
-   `source`: named volume or host path.
-   `target`: path inside the container.
-   `readonly`: mount read-only where applicable.
-   `volume-nocopy`: prevent initial copy into an empty volume, for
    supported volume mounts.

#### Placement and labels

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `--constraint`                      Require nodes to match an
                                      expression

  `--placement-pref`                  Add a soft placement preference,
                                      such as spreading by a label

  `--label`                           Add service-level labels

  `--container-label`                 Add labels to task containers
  -----------------------------------------------------------------------

Examples:

``` bash
--constraint 'node.role==worker'
--constraint 'node.labels.disk==ssd'
--constraint 'node.hostname!=worker-04'
--placement-pref 'spread=node.labels.zone'
```

Multiple constraints are combined as requirements (AND). Constraints can
leave tasks pending if no node matches.

#### Restart policy

  Switch                     Meaning
  -------------------------- -----------------------------------------------
  `--restart-condition`      `none`, `on-failure`, or `any`
  `--restart-delay`          Delay between restart attempts
  `--restart-max-attempts`   Maximum attempts before giving up
  `--restart-window`         Time window used to evaluate restart attempts

#### Rolling update policy

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `--update-parallelism`              Maximum tasks updated
                                      simultaneously; `0` means all at
                                      once

  `--update-delay`                    Delay between update batches

  `--update-failure-action`           `pause`, `continue`, or `rollback`
                                      after failure

  `--update-monitor`                  Period to monitor each updated task
                                      for failure

  `--update-max-failure-ratio`        Failure ratio tolerated during
                                      update

  `--update-order`                    `start-first` or `stop-first`

  `--rollback-parallelism`            Maximum tasks rolled back
                                      simultaneously

  `--rollback-delay`                  Delay between rollback batches

  `--rollback-failure-action`         `pause` or `continue` on rollback
                                      failure

  `--rollback-monitor`                Monitor period after rollback task
                                      starts

  `--rollback-max-failure-ratio`      Failure ratio tolerated during
                                      rollback

  `--rollback-order`                  `start-first` or `stop-first`
                                      during rollback
  -----------------------------------------------------------------------

`start-first` can reduce downtime but temporarily needs capacity for old
and new tasks at once. It may not work for host-mode ports or
applications that cannot run two instances concurrently.

#### Logging

  Switch           Meaning
  ---------------- -----------------------------------
  `--log-driver`   Select logging driver
  `--log-opt`      Configure driver-specific options

Choose a logging driver and retention/centralization policy
deliberately. Local log files are not a durable centralized logging
system.

### 5.7 Update an existing service

``` bash
docker service update --image registry.example.com/team/api:1.4.3 api
```

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `--image`                           Change service image

  `--force`                           Recreate tasks even when service
                                      spec did not otherwise require it;
                                      useful for rolling restart

  `--replicas`                        Change desired replica count

  `--rollback`                        Restore the previous service
                                      specification (also available as
                                      `docker service rollback`)

  `--update-*`                        Change rollout policy

  `--rollback-*`                      Change rollback policy

  `--env-add` / `--env-rm`            Add/update or remove environment
                                      variables

  `--label-add` / `--label-rm`        Add/update or remove service labels

  `--constraint-add` /                Add or remove placement constraints
  `--constraint-rm`                   

  `--mount-add` / `--mount-rm`        Add/update or remove a mount

  `--network-add` / `--network-rm`    Attach/detach a network

  `--publish-add` / `--publish-rm`    Add/update or remove a published
                                      port

  `--secret-add` / `--secret-rm`      Attach/detach a secret

  `--config-add` / `--config-rm`      Attach/detach a config

  `--limit-cpu`, `--limit-memory`     Change resource limits

  `--reserve-cpu`, `--reserve-memory` Change resource reservations

  `--dns-add` / `--dns-rm`            Add/remove DNS server

  `--dns-option-add` /                Add/remove DNS option
  `--dns-option-rm`                   

  `--dns-search-add` /                Add/remove DNS search domain
  `--dns-search-rm`                   

  `--no-healthcheck`                  Disable image health check

  `--with-registry-auth`              Send registry credentials to agents

  `--detach`, `-d`                    Return immediately rather than
                                      waiting for convergence

  `--quiet`, `-q`                     Suppress progress output
  -----------------------------------------------------------------------

**Example: safe image rollout**

``` bash
docker service update \
  --image registry.example.com/team/api:1.4.3 \
  --update-parallelism 1 \
  --update-delay 15s \
  --update-order start-first \
  --update-failure-action rollback \
  api
```

Then inspect:

``` bash
docker service ps --no-trunc api
docker service ls
docker service logs --tail 100 api
```

### 5.8 Force a rolling restart

``` bash
docker service update --force api
```

`--force` causes tasks to be recreated even if the service configuration
did not otherwise change. It is not the same as changing the image.

### 5.9 Roll back

``` bash
docker service rollback api
```

Or:

``` bash
docker service update --rollback api
```

A rollback returns to the previous service specification. It does not
guarantee that external database changes, persistent files, or other
side effects are reversed.

### 5.10 Remove a service

``` bash
docker service rm api
```

This removes the service and asks Swarm to stop its tasks. It does not
automatically remove unrelated volumes, networks, images, or external
data.

------------------------------------------------------------------------

## 6. `docker stack` --- deploy an application composed of services

A stack is a group of Swarm services described in a Compose YAML file.

### Command map

  Command                   Purpose
  ------------------------- ---------------------------------------
  `docker stack deploy`     Deploy/update stack from Compose file
  `docker stack ls`         List stacks
  `docker stack services`   List services in a stack
  `docker stack ps`         List tasks in a stack
  `docker stack rm`         Remove a stack

### 6.1 Deploy

``` bash
docker stack deploy --compose-file compose.yml payments
```

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `-c`, `--compose-file`              Compose file path; can be repeated
                                      where supported

  `--with-registry-auth`              Send registry authentication
                                      details to agents

  `--prune`                           Remove services no longer
                                      referenced by the stack file

  `--resolve-image`                   Control image digest/platform
                                      resolution (`always`, `changed`, or
                                      `never`, depending on version)

  `--detach`                          Return without waiting for services
                                      to converge, where supported
  -----------------------------------------------------------------------

**Important:** `docker stack deploy` uses the Compose file format
supported by the installed Docker CLI/Engine. Not every feature of
modern `docker compose` is supported by Swarm stack deploy. Validate the
file and test in a non-production cluster first.

### 6.2 List stacks

``` bash
docker stack ls
```

  Switch       Meaning
  ------------ --------------------------------
  `--format`   Format output
  `--quiet`    IDs/names only where supported

### 6.3 List stack services

``` bash
docker stack services payments
docker stack services --filter name=api payments
docker stack services --quiet payments
```

  Switch             Meaning
  ------------------ ------------------------
  `-f`, `--filter`   Filter services
  `-q`, `--quiet`    Print service IDs only
  `--format`         Go template output

### 6.4 List stack tasks

``` bash
docker stack ps payments
docker stack ps --no-trunc payments
docker stack ps --filter desired-state=running payments
```

  Switch             Meaning
  ------------------ ---------------------
  `-f`, `--filter`   Filter task rows
  `--no-trunc`       Full IDs and errors
  `-q`, `--quiet`    IDs only
  `--format`         Go template output

### 6.5 Remove a stack

``` bash
docker stack rm payments
```

This removes stack services and stack-managed networks/configs/secrets
as applicable to the stack deployment. Treat persistent external data
and volumes separately; verify what remains before cleanup.

------------------------------------------------------------------------

## 7. `docker network` --- service communication

Swarm overlay networks let tasks on different Docker hosts communicate
as if attached to a shared virtual network.

### Command map

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `docker network ls`                 List networks

  `docker network create`             Create a network

  `docker network inspect`            Inspect a network

  `docker network connect`            Connect a standalone container to a
                                      network

  `docker network disconnect`         Disconnect a standalone container

  `docker network rm`                 Remove network(s)

  `docker network prune`              Remove unused networks
  -----------------------------------------------------------------------

### 7.1 Create an overlay network

``` bash
docker network create --driver overlay --attachable app-net
```

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `--driver`, `-d`                    Network driver; use `overlay` for
                                      multi-host Swarm networking

  `--attachable`                      Allow standalone containers to
                                      attach to the overlay network

  `--subnet`                          Specify subnet CIDR

  `--ip-range`                        Allocate container addresses from a
                                      range within the subnet

  `--gateway`                         Set gateway address

  `--label`                           Add network metadata labels

  `--opt`                             Driver-specific option

  `--internal`                        Restrict external connectivity for
                                      the network

  `--ipv6`                            Enable IPv6 where supported
  -----------------------------------------------------------------------

Example with explicit address plan:

``` bash
docker network create \
  --driver overlay \
  --subnet 10.20.0.0/24 \
  --attachable \
  backend-net
```

### 7.2 List networks

``` bash
docker network ls
docker network ls --filter driver=overlay
docker network ls --filter scope=swarm
docker network ls --quiet
```

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `-f`, `--filter`                    Filter by fields such as driver,
                                      id, label, name, scope, and type

  `-q`, `--quiet`                     IDs only

  `--no-trunc`                        Do not truncate IDs

  `--format`                          Format output
  -----------------------------------------------------------------------

### 7.3 Inspect network

``` bash
docker network inspect app-net
docker network inspect --verbose app-net
```

  Switch              Meaning
  ------------------- -----------------------------
  `-f`, `--format`    Go template output
  `-v`, `--verbose`   Verbose network information

Inspect subnet, gateway, scope, driver, attached services/containers,
and peers when troubleshooting.

### 7.4 Connect and disconnect

``` bash
docker network connect app-net debug-container
docker network disconnect app-net debug-container
```

These commands are primarily for standalone containers. For Swarm
services, use `docker service update --network-add` or `--network-rm`,
or update the stack file and redeploy.

### 7.5 Remove and prune

``` bash
docker network rm app-net
docker network prune
docker network prune --force
```

  Switch            Meaning
  ----------------- -------------------------------------------------------
  `-f`, `--force`   Do not prompt for confirmation
  `--filter`        Limit what is considered for pruning, where supported

Do not prune networks during an incident without checking which services
depend on them.

------------------------------------------------------------------------

## 8. `docker secret` --- sensitive runtime data

Secrets are intended for sensitive values such as database passwords,
API keys, and certificates. Swarm distributes secrets to authorized
service tasks and exposes them in-memory to those tasks (commonly under
`/run/secrets/` on Linux).

### Command map

  Command                   Purpose
  ------------------------- ------------------
  `docker secret create`    Create a secret
  `docker secret ls`        List secrets
  `docker secret inspect`   Inspect metadata
  `docker secret rm`        Remove secret(s)

### 8.1 Create a secret

``` bash
docker secret create db_password ./db_password.txt
```

  Argument/switch   Meaning
  ----------------- ----------------------------------------------------------
  `SECRET`          Secret object name
  `FILE`            File containing secret data; `-` can mean standard input
  `--label`         Add metadata label

Avoid putting the secret value directly on the command line: command
arguments can be exposed through shell history and process inspection.

### 8.2 List and inspect

``` bash
docker secret ls
docker secret ls --filter name=db
docker secret inspect db_password
docker secret inspect --pretty db_password
```

  Switch             Meaning
  ------------------ -------------------------------
  `-f`, `--filter`   Filter secret list
  `-q`, `--quiet`    IDs only
  `--format`         Format output
  `--pretty`         Human-readable inspect output

Secret inspection does not reveal the secret payload.

### 8.3 Attach a secret to a service

``` bash
docker service update --secret-add db_password api
```

Useful secret-related update switches:

  ---------------------------------------------------------------------------------------------------
  Switch                                                          Meaning
  --------------------------------------------------------------- -----------------------------------
  `--secret-add`                                                  Add a secret to a service

  `--secret-rm`                                                   Remove a secret from a service

  `--secret`                                                      Attach secret at service creation

  `--secret-add source=...,target=...,uid=...,gid=...,mode=...`   Control in-container filename,
                                                                  ownership, and permissions
  ---------------------------------------------------------------------------------------------------

Use versioned secret names (for example `db_password_v2`) for rotation:
add the new secret, update the service to use it, verify, then remove
the old secret after no service references it.

### 8.4 Remove

``` bash
docker secret rm db_password
```

A secret cannot be removed while a service still references it.

------------------------------------------------------------------------

## 9. `docker config` --- non-sensitive configuration files

Configs are for non-secret configuration such as application settings,
proxy configuration, or feature flags. Do not store passwords or tokens
in configs.

### Command map

  Command                   Purpose
  ------------------------- -------------------------
  `docker config create`    Create a config
  `docker config ls`        List configs
  `docker config inspect`   Inspect config metadata
  `docker config rm`        Remove configs

### Examples

``` bash
docker config create nginx_conf ./nginx.conf
docker config ls
docker config inspect nginx_conf
docker config inspect --pretty nginx_conf
docker service update --config-add nginx_conf web
docker config rm nginx_conf
```

  Switch             Meaning
  ------------------ -------------------------------
  `--label`          Add config metadata
  `-f`, `--filter`   Filter list output
  `-q`, `--quiet`    IDs only
  `--format`         Format output
  `--pretty`         Human-readable inspect output

Service attachment switches:

  Switch           Meaning
  ---------------- ---------------------------------------
  `--config`       Attach config at service creation
  `--config-add`   Add/update config on existing service
  `--config-rm`    Remove config from existing service
  `source`         Config object name
  `target`         Path inside the container
  `uid`, `gid`     Ownership inside container
  `mode`           File permission bits

A config is immutable after creation. Create a new versioned config and
update the service to reference it.

------------------------------------------------------------------------

## 10. General Docker commands essential for Swarm debugging

These commands are not all Swarm-only, but they are essential when
diagnosing a task on the node where it runs.

### 10.1 `docker info`

``` bash
docker info
docker info --format '{{.Swarm.LocalNodeState}}'
```

Shows Engine state, Swarm membership, node role, manager count,
networks, storage, and runtime details.

### 10.2 `docker ps`

``` bash
docker ps
docker ps -a
docker ps --filter name=api
docker ps --no-trunc
```

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `-a`, `--all`                       Include stopped containers

  `-f`, `--filter`                    Filter by status, name, label,
                                      network, ancestor, and other
                                      supported fields

  `-q`, `--quiet`                     Container IDs only

  `--no-trunc`                        Full IDs/commands

  `--format`                          Go template output

  `-s`, `--size`                      Display writable-layer size
  -----------------------------------------------------------------------

Use this on the node that hosts the task. On a manager, `docker ps`
shows only containers on that manager, not every task in the cluster.

### 10.3 `docker logs`

``` bash
docker logs api-container
docker logs --follow --tail 100 api-container
docker logs --since 20m --timestamps api-container
```

  Switch                 Meaning
  ---------------------- -------------------------------------------------
  `-f`, `--follow`       Stream logs
  `--tail`               Number of recent lines
  `--since`              Logs since duration/timestamp
  `--until`              Logs before duration/timestamp, where supported
  `-t`, `--timestamps`   Add timestamps
  `--details`            Extra attributes from logging driver

For Swarm-wide service logs, prefer `docker service logs`.

### 10.4 `docker inspect`

``` bash
docker inspect api-container
docker inspect --type container api-container
```

  -----------------------------------------------------------------------
  Switch                              Meaning
  ----------------------------------- -----------------------------------
  `--type`                            Restrict object type (`container`,
                                      `image`, `volume`, `network`, etc.)

  `-f`, `--format`                    Go template output

  `-s`, `--size`                      Include size information where
                                      applicable
  -----------------------------------------------------------------------

### 10.5 `docker exec`

``` bash
docker exec -it api-container sh
docker exec -u 1000 api-container id
docker exec -w /app api-container pwd
```

  Switch                  Meaning
  ----------------------- --------------------------------------------------
  `-i`, `--interactive`   Keep standard input open
  `-t`, `--tty`           Allocate a pseudo-terminal
  `-u`, `--user`          Execute as a user/UID
  `-w`, `--workdir`       Set working directory
  `-e`, `--env`           Set environment variable for the exec process
  `--privileged`          Give extended privileges; avoid unless necessary
  `-d`, `--detach`        Run command in background

Use `docker exec` on the node that actually runs the task. It is an
investigative tool, not a durable configuration method.

### 10.6 `docker events`

``` bash
docker events
docker events --since 10m
docker events --filter type=service
docker events --filter type=container
```

  Switch             Meaning
  ------------------ ---------------------------------
  `--since`          Events since timestamp/duration
  `--until`          Stop at timestamp/duration
  `-f`, `--filter`   Filter event stream
  `--format`         Format event output

Events are useful for correlating task creation, shutdown, health
status, and service changes. They are not a substitute for centralized
audit logging.

### 10.7 `docker stats`

``` bash
docker stats
docker stats --no-stream
docker stats api-container
```

  Switch          Meaning
  --------------- --------------------------------------------
  `--all`, `-a`   Include stopped containers where supported
  `--no-stream`   Print one snapshot and exit
  `--format`      Format output

Remember: stats are local to the Engine you query. Check each node or
use monitoring for cluster-wide visibility.

### 10.8 `docker pull`, `docker login`, and `docker image`

``` bash
docker login registry.example.com
docker pull registry.example.com/team/api:1.4.3
docker image ls
docker image inspect registry.example.com/team/api:1.4.3
```

  -----------------------------------------------------------------------
  Command/switch                      Meaning
  ----------------------------------- -----------------------------------
  `docker login`                      Authenticate to registry; use
                                      interactive/credential-helper
                                      handling

  `docker pull`                       Pull image to the local Engine

  `docker image ls -a`                List images, including intermediate
                                      images where present

  `docker image ls --digests`         Show image digests

  `docker image inspect`              Inspect image metadata

  `docker image rm`                   Remove local image reference/layers
                                      when unused

  `docker image prune`                Remove unused images; review impact
                                      first
  -----------------------------------------------------------------------

A successful pull on the manager does not guarantee every worker can
pull the image. Ensure each worker can reach the registry and that
private-registry auth is propagated where needed
(`--with-registry-auth`).

### 10.9 `docker system df`

``` bash
docker system df
docker system df --verbose
```

  Switch              Meaning
  ------------------- -------------------------------
  `-v`, `--verbose`   Detailed disk usage by object

Disk pressure can prevent task creation, image extraction, and container
writes. Check disk usage on the node reporting failures.

------------------------------------------------------------------------

## 11. Common production workflows

### Workflow A --- Join a new worker

On a manager:

``` bash
docker swarm join-token worker
```

On the new host, use the printed command:

``` bash
docker swarm join --token <worker-token> 10.0.0.10:2377
```

Back on a manager:

``` bash
docker node ls
docker node inspect --pretty worker-new
```

Check that the node is `Ready` and `Active`.

### Workflow B --- Deploy a stack

``` bash
docker stack deploy --compose-file compose.yml shop
docker stack services shop
docker stack ps --no-trunc shop
```

If replicas are not converging, inspect the task `CURRENT STATE` and
`ERROR` columns.

### Workflow C --- Release a new image

``` bash
docker service update --image registry.example.com/shop/api:2.1.0 shop_api
docker service ps --no-trunc shop_api
docker service logs --tail 100 shop_api
```

Confirm that desired and running replicas match before declaring
success.

### Workflow D --- Roll back a bad release

``` bash
docker service ps --no-trunc shop_api
docker service rollback shop_api
docker service ps --no-trunc shop_api
```

Then check logs and application health. Remember that database
migrations may not be reversible by a service rollback.

### Workflow E --- Maintain a worker

``` bash
docker node ls
docker node update --availability drain worker-02
docker node ps worker-02
```

Perform host maintenance. Then:

``` bash
docker node update --availability active worker-02
docker node ls
```

Do not drain multiple nodes at once unless capacity and failure
tolerance have been checked.

### Workflow F --- Find why a service has fewer replicas than desired

``` bash
docker service ls
docker service ps --no-trunc api
docker node ls
docker service inspect --pretty api
```

Investigate the task error: - `Rejected`:
placement/resource/constraint/port/mount problem is likely. -
`Preparing` or `Starting` for a long time: image pull, mount, or runtime
issue may be involved. - `Failed`: process exited or startup failed;
inspect logs on the node. - `Pending`: no eligible capacity or
constraints cannot be satisfied. - `Shutdown`: old task history; not
necessarily an active failure.

### Workflow G --- Debug a private image pull

``` bash
docker service ps --no-trunc api
docker login registry.example.com
docker pull registry.example.com/team/api:1.4.3
```

Run the registry connectivity/authentication test on affected worker
nodes too. For service creation/update, consider `--with-registry-auth`.
Avoid printing credentials in logs or commands.

### Workflow H --- Verify service networking

``` bash
docker service inspect --pretty api
docker network ls
docker network inspect app-net
docker service ps api
```

Check that both services are attached to the same intended overlay
network, DNS names are correct, and firewall rules permit node-to-node
overlay traffic.

------------------------------------------------------------------------

## 12. Troubleshooting decision table

  -------------------------------------------------------------------------------------------
  Symptom                 First commands                              What to inspect
  ----------------------- ------------------------------------------- -----------------------
  Service shows `2/3`     `docker service ps --no-trunc SERVICE`      Failed/rejected task
                                                                      error

  Node is `Down`          `docker node ls`;                           Host, daemon, network,
                          `docker node inspect --pretty NODE`         firewall

  Task is `Pending`       `docker service ps SERVICE`;                Constraints,
                          `docker service inspect --pretty SERVICE`   reservations, node
                                                                      availability

  `No such image` / pull  `docker service ps --no-trunc SERVICE`      Image tag, registry
  failure                                                             access, credentials

  Port conflict           `docker service ps --no-trunc SERVICE`      Host-mode published
                                                                      port, another
                                                                      task/process on same
                                                                      node

  Overlay connectivity    `docker network inspect NETWORK`            Overlay membership,
  fails                                                               ports, address overlap,
                                                                      node firewall

  Secret/config removal   `docker service inspect SERVICE`            Service still
  fails                                                               references the object

  Update stuck            `docker service ps --no-trunc SERVICE`      Update policy, failing
                                                                      new tasks, capacity

  Manager cannot make     `docker node ls`                            Manager quorum and
  changes                                                             reachability

  Disk full               `docker system df`; host disk tools         Images, container logs,
                                                                      volumes, filesystem
                                                                      capacity
  -------------------------------------------------------------------------------------------

### Read the task lifecycle

A typical task can move through states such as:

``` text
NEW -> PENDING -> ASSIGNED -> ACCEPTED -> PREPARING
    -> STARTING -> RUNNING -> COMPLETE
```

Failure paths may end in `REJECTED`, `FAILED`, or `SHUTDOWN`. Look at
the newest task row and its `ERROR` field; older failed rows may simply
be history from a previous rollout.

------------------------------------------------------------------------

## 13. Common beginner and production mistakes

1.  **Running cluster-management commands on a worker.** Use a manager
    for node/service/stack/secret/config/swarm management.
2.  **Treating `docker ps` as cluster-wide.** It only shows containers
    on the current Engine. Use `docker service ps` for cluster task
    placement.
3.  **Using mutable tags such as `latest` for controlled releases.**
    Prefer versioned tags and, for strict reproducibility, immutable
    digests.
4.  **Assuming `docker stack deploy` supports every Compose feature.**
    Swarm stack deployment has compatibility limits; validate against
    the installed version.
5.  **Draining a node without checking capacity.** Tasks may remain
    pending if the remaining nodes cannot host them.
6.  **Demoting or stopping too many managers.** Preserve quorum.
7.  **Publishing every service port.** Keep internal services on overlay
    networks and publish only intended entry points.
8.  **Putting passwords in environment variables or Compose files.**
    Prefer Swarm secrets for sensitive values.
9.  **Assuming a service rollback reverses database changes.**
    Application rollback and data rollback are separate plans.
10. **Using bind mounts without matching host paths on eligible nodes.**
    A task can fail when the path is absent or permissions differ.
11. **Setting reservations and limits without capacity planning.**
    Reservations affect scheduling; limits affect runtime.
12. **Pruning networks/images during an incident.** First establish
    ownership and dependencies.
13. **Using `--force` casually.** Force leave, force service updates,
    and force removals have different effects; understand each one.
14. **Ignoring Engine/API version differences.** A flag supported on one
    host may not be supported on another.

------------------------------------------------------------------------

## 14. Production design checklist

### Managers and availability

-   [ ] Use 3 or 5 managers for normal production quorum design.
-   [ ] Keep managers on separate failure domains where practical.
-   [ ] Maintain reliable manager-to-manager connectivity.
-   [ ] Protect join tokens and autolock unlock keys.
-   [ ] Back up and test recovery procedures for manager state.

### Workers and scheduling

-   [ ] Label nodes by zone, storage class, hardware, or workload
    purpose.
-   [ ] Use placement constraints only when needed.
-   [ ] Drain nodes before planned maintenance.
-   [ ] Verify enough remaining capacity before draining.
-   [ ] Keep Engine versions compatible and maintained.

### Services and releases

-   [ ] Pin application images to immutable release tags or digests.
-   [ ] Define CPU/memory reservations and limits based on measurements.
-   [ ] Set restart policies intentionally.
-   [ ] Define update and rollback policies.
-   [ ] Use health checks in images where appropriate.
-   [ ] Monitor replica convergence after every rollout.

### Networking and data

-   [ ] Plan non-overlapping overlay subnets.
-   [ ] Restrict published ports.
-   [ ] Use secrets for sensitive data and configs for non-sensitive
    files.
-   [ ] Understand volume locality and backup/restore requirements.
-   [ ] Test node-to-node firewall rules.

### Observability

-   [ ] Centralize logs.
-   [ ] Monitor node CPU, memory, disk, and network.
-   [ ] Monitor service desired vs running replicas.
-   [ ] Alert on manager quorum loss and node `Down` state.
-   [ ] Retain task history sufficient for incident investigation.

------------------------------------------------------------------------

## 15. Interview questions

Try answering these without looking up the answers.

1.  What is the difference between a Swarm service and a task?
2.  Why should a production Swarm normally have 3 or 5 managers instead
    of 2 or 4?
3.  What is the difference between `pause` and `drain` node
    availability?
4.  Why does `docker ps` not show every container in a cluster?
5.  What is the difference between a replicated service and a global
    service?
6.  What does the routing mesh do?
7.  What is the difference between an overlay network and a bridge
    network?
8.  What does `--update-parallelism` control?
9.  When can `start-first` updates cause scheduling or port problems?
10. Why does `docker service rollback` not guarantee application data
    rollback?
11. How do Swarm secrets differ from configs?
12. What does a task in `Pending` state suggest?
13. Why can a service fail to pull an image even when the manager can
    pull it?
14. What is manager quorum, and what happens when it is lost?
15. Why should a worker be drained before maintenance?

------------------------------------------------------------------------

## 16. Hands-on lab

Use a disposable lab cluster, not production.

### Exercise 1 --- Inspect the cluster

``` bash
docker info
docker node ls
docker service ls
docker network ls
```

Write down: - Number of managers and workers. - Which node is leader. -
Which nodes are active. - Which networks have Swarm scope.

### Exercise 2 --- Create an overlay network and service

``` bash
docker network create --driver overlay --attachable lab-net
docker service create --name web --replicas 2 --network lab-net nginx:stable
docker service ls
docker service ps --no-trunc web
```

Explain why two tasks may run on different nodes.

### Exercise 3 --- Scale and update

``` bash
docker service scale web=4
docker service update --image nginx:alpine web
docker service ps --no-trunc web
```

Observe task replacement and rollout history.

### Exercise 4 --- Roll back

``` bash
docker service rollback web
docker service ps --no-trunc web
```

Explain what was rolled back and what was not.

### Exercise 5 --- Drain a worker

``` bash
docker node update --availability drain worker-01
docker node ps worker-01
docker node ls
```

Then restore it:

``` bash
docker node update --availability active worker-01
```

Explain where the service tasks moved and why.

### Exercise 6 --- Clean up

``` bash
docker service rm web
docker network rm lab-net
```

Do not use `docker system prune -a --volumes` as a casual cleanup
command; it can delete data you intended to keep.

------------------------------------------------------------------------

## 17. Compact daily cheat sheet

``` bash
# Cluster
docker info
docker swarm join-token worker
docker node ls

# Nodes
docker node inspect --pretty NODE
docker node ps NODE
docker node update --availability drain NODE
docker node update --availability active NODE

# Services
docker service ls
docker service inspect --pretty SERVICE
docker service ps --no-trunc SERVICE
docker service logs --tail 100 SERVICE
docker service scale SERVICE=3
docker service update --image IMAGE SERVICE
docker service rollback SERVICE

# Stacks
docker stack ls
docker stack services STACK
docker stack ps --no-trunc STACK
docker stack deploy -c compose.yml STACK
docker stack rm STACK

# Networks
docker network ls
docker network inspect NETWORK
docker network create --driver overlay NETWORK

# Secrets/configs
docker secret ls
docker config ls
docker secret inspect SECRET
docker config inspect CONFIG

# Local node debugging
docker ps -a
docker logs --tail 100 CONTAINER
docker inspect CONTAINER
docker stats --no-stream
docker events --since 10m
docker system df
```

------------------------------------------------------------------------

## 18. Official references

Use the official CLI reference for the exact switches supported by your
installed Engine/API version:

-   [Docker CLI
    reference](https://docs.docker.com/reference/cli/docker/)
-   [Swarm command
    reference](https://docs.docker.com/reference/cli/docker/swarm/)
-   [Swarm
    init](https://docs.docker.com/reference/cli/docker/swarm/init/)
-   [Swarm
    join](https://docs.docker.com/reference/cli/docker/swarm/join/)
-   [Node command
    reference](https://docs.docker.com/reference/cli/docker/node/)
-   [Service
    create](https://docs.docker.com/reference/cli/docker/service/create/)
-   [Service
    update](https://docs.docker.com/reference/cli/docker/service/update/)
-   [Swarm mode
    overview](https://docs.docker.com/engine/swarm/swarm-mode/)
-   [Manage Swarm
    nodes](https://docs.docker.com/engine/swarm/manage-nodes/)

**Final reminder:** The handbook explains the operationally important
switches and command families. Docker adds and changes options over
time, so `docker <command> --help` on the target host is the final
authority for that host.
