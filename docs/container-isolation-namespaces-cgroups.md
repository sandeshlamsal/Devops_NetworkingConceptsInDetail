# Container Isolation: Linux Namespaces, cgroups, Filesystems, and Kubernetes Pods

**Roadmap:** Kubernetes Engineering Lab — Phase 1, K8s-01/K8s-02  
**Status:** Conceptual documentation completed; read-only inspection exercise is prepared but its output has not yet been recorded.  
**Environment:** Explanations apply to Linux containers and Kubernetes. Hands-on inspection is intended for the dedicated disposable VM `netlab-container01`.  
**Safety:** This document is educational. Do not change cgroup limits, namespace membership, runtime configuration, or host networking on production systems.

## 1. The central idea: what is a container?

A Linux container is not normally a separate operating-system kernel or a lightweight virtual machine. It is one or more ordinary Linux processes started with a carefully constructed set of isolation and resource-control settings.

Those processes still use the host's Linux kernel. The kernel gives them restricted views of system resources and enforces resource limits and security checks.

A useful mental model is:

- **Namespaces** decide what a process can see.
- **cgroups** account for and constrain how much resource a group of processes can consume.
- **Filesystem construction** decides which files and directories the process sees as its root and mount points.
- **Capabilities and security policies** restrict which privileged operations the process may perform.
- **The container runtime** assembles these kernel features and starts the process.

No single one of these mechanisms, by itself, is a complete container.

### Container versus virtual machine

| Area | Linux container | Virtual machine |
|---|---|---|
| Kernel | Shares the host Linux kernel | Runs a guest kernel |
| Main isolation mechanism | Kernel namespaces, cgroups, mounts, security controls | Hypervisor virtual hardware and guest OS boundary |
| Startup | Usually starts a process; often fast | Boots a guest operating system |
| Operating-system image | User-space filesystem/image | Full guest OS disk/image |
| Resource use | Shares host kernel and usually shares host OS | Has guest OS overhead and virtual hardware allocation |
| Boundary | Kernel-enforced process/resource isolation | Hypervisor boundary plus guest-kernel isolation |

A container can be strongly isolated when correctly configured, but it is not automatically equivalent to a VM security boundary.

## 2. How the mechanisms fit together

Consider a container running an application called `web`.

1. An image supplies the application executable, libraries, and user-space files.
2. The runtime prepares a root filesystem and mount points for the container.
3. The runtime creates or joins the required namespaces.
4. The runtime places the process in the appropriate cgroup hierarchy.
5. Capabilities, seccomp, Linux Security Modules (such as AppArmor), user identity, and other security settings constrain the process.
6. The runtime starts the application process.
7. The kernel enforces the configured namespace, resource, filesystem, and security boundaries while the process runs.

Conceptually:

```text
Container image
  ├── application executable
  ├── libraries and user-space files
  └── image layers
          |
          v
Container runtime (e.g. containerd + OCI runtime)
  ├── mount/root filesystem setup
  ├── namespaces: PID, NET, MNT, UTS, IPC, USER, ...
  ├── cgroups: CPU, memory, I/O, PIDs, ...
  └── security: capabilities, seccomp, LSM, credentials
          |
          v
Linux kernel
  ├── schedules processes
  ├── routes packets
  ├── manages memory and filesystems
  └── enforces isolation and resource controls
```

This is a conceptual view. The exact sequence and component boundaries depend on the runtime, operating system, and configuration.

## 3. Linux namespaces: isolation of what a process can see

A namespace gives a process a separate view of a particular global resource. Different namespace types isolate different resource categories.

A process can be a member of one namespace of each applicable type. Child processes normally inherit their parent's namespace membership unless a new namespace is created or they are moved into another one.

### Namespace types

| Namespace | Isolates / changes the process view | Container example |
|---|---|---|
| PID | Process ID number space and process visibility | A process can appear as PID 1 inside a container while having a different PID on the host |
| NET | Network devices, addresses, routes, firewall context, sockets, and port-number space | A container can have its own interface and IP address |
| MNT | Mount table and filesystem mount view | A container sees its own root filesystem and mounts |
| UTS | Hostname and NIS domain name | A container can have its own hostname |
| IPC | System V IPC objects and POSIX message queues | IPC objects can be isolated between workloads |
| USER | User and group ID mappings and associated privilege scope | UID 0 inside a user namespace can map to an unprivileged host UID |
| CGROUP | View of the cgroup hierarchy | A process can see a namespace-relative cgroup view; this is distinct from resource limiting itself |
| TIME | Certain system clocks and offsets | Specialized use cases can give processes different time namespace offsets |

The availability and use of a namespace type depend on the Linux kernel and runtime configuration. Do not assume every container uses a separate instance of every namespace type.

### PID namespace in detail

A PID namespace isolates process ID numbering and process visibility.

For example, the same process may be seen as:

- PID 1 from inside its container's PID namespace.
- PID 24870 from the host's initial PID namespace.

These are two views of the same process, not two separate processes.

The process with PID 1 inside a PID namespace has special responsibilities. It is the namespace's init process: it adopts orphaned child processes and should handle termination signals correctly. A poorly behaved PID 1 can cause shutdown and child-reaping problems.

A PID namespace is not a CPU or memory limit. Those controls belong to cgroups.

### NET namespace in detail

A network namespace isolates a network stack view, including:

- Network interfaces and their network configuration.
- IPv4/IPv6 addresses and routing tables.
- Neighbor tables, such as IPv4 ARP entries.
- Network sockets and TCP/UDP port-number space.
- Network-related firewall configuration and settings.

A container with its own NET namespace can have an interface such as `eth0` and a private IP address. The host can have a different interface and address.

**Important Kubernetes distinction:** containers in one ordinary Pod share the Pod's network namespace. They do not each get an independent Pod network namespace. Therefore, containers in the same Pod share the Pod IP, localhost, and network port space. Two processes in that Pod cannot normally bind the same IP/port combination at the same time.

TCP and UDP sockets use transport ports. ICMP does not use TCP/UDP ports; ICMP messages are identified by ICMP fields such as type, code, identifier, and sequence.

### MNT namespace in detail

A mount namespace isolates the list and arrangement of filesystem mounts visible to a process.

The runtime typically constructs a container root filesystem and mounts required paths before starting the application. The process then sees that filesystem as its `/`.

A mount namespace does not itself create image layers. Image storage and root filesystem assembly are handled by the image/runtime storage implementation, commonly using OverlayFS on Linux.

### USER namespace in detail

A user namespace can map user and group IDs between the namespace and the host.

For example, UID 0 inside a user namespace may map to a nonzero, unprivileged UID on the host. This can reduce the impact of container root privileges.

Do not assume root inside every container is mapped this way. User namespace use depends on runtime and cluster configuration.

### UTS and IPC namespaces

- **UTS:** allows a container to have its own hostname.
- **IPC:** isolates relevant inter-process communication resources.

These explain why a process can have a container-specific hostname and why IPC objects need not be visible across unrelated containers.

### CGROUP namespace is not the same as cgroup resource control

A cgroup namespace changes how a process sees cgroup paths. It does not create CPU or memory limits by itself.

The resource controller hierarchy is managed by cgroups. This distinction is important: **namespace = view/isolation; cgroup = accounting and resource control.**

## 4. cgroups: controlling resource consumption

Control groups (cgroups) are a Linux kernel mechanism for organizing processes into hierarchical groups and measuring or controlling resource use.

Namespaces answer, “What can this process see?” cgroups answer, “How much resource can this group use, and how is its use accounted for?”

Common cgroup-controlled resources include:

| Resource | What can be controlled or observed |
|---|---|
| CPU | CPU time allocation/weight and maximum bandwidth |
| Memory | Memory usage limits and accounting; memory pressure and OOM behavior |
| I/O | Block-device I/O weights or limits, depending on controller and device |
| PIDs | Maximum number of tasks/processes in a cgroup |
| CPU accounting/statistics | Usage counters and throttling statistics |
| Memory events | High/max/OOM event counters, depending on controller |

Linux has cgroups v1 and v2. Modern distributions commonly use the unified cgroups v2 hierarchy, but always inspect the actual system rather than assuming.

### cgroups v2 files

On a cgroups v2 system, the hierarchy is commonly mounted at:

`/sys/fs/cgroup`

Useful files include:

| File | Meaning |
|---|---|
| `cgroup.controllers` | Controllers available to be enabled for child cgroups |
| `cgroup.subtree_control` | Controllers enabled for child cgroups |
| `cgroup.procs` | Process IDs directly associated with a cgroup |
| `cpu.max` | CPU bandwidth quota and period |
| `cpu.stat` | CPU usage and throttling statistics |
| `memory.current` | Current memory usage |
| `memory.max` | Memory hard limit, or `max` when unlimited |
| `memory.events` | Memory limit and OOM event counters |
| `pids.current` | Current task count |
| `pids.max` | Maximum permitted task count |

Not every controller is available or enabled in every cgroup. File presence and permissions depend on kernel configuration, system manager, and hierarchy setup.

### Example: CPU limit

A cgroups v2 `cpu.max` value has two numbers:

```text
QUOTA PERIOD
```

For example:

```text
50000 100000
```

This allows up to 50,000 microseconds of CPU time in each 100,000-microsecond period: a quota equivalent to 0.5 CPU of sustained bandwidth. It does not pin the process to a particular CPU core.

### Example: memory limit

A `memory.max` value of:

```text
536870912
```

sets a limit of 536,870,912 bytes (512 MiB) for that cgroup.

If a workload exceeds its permitted memory and the kernel cannot reclaim enough memory, the cgroup can experience an out-of-memory event and a process may be killed. Kubernetes may then report a container termination reason such as `OOMKilled`. Exit code 137 is commonly associated with SIGKILL, but by itself it does not prove that the kernel OOM killer was responsible; inspect the container's termination reason and events.

### Example: PID limit

A `pids.max` value limits the number of tasks in a cgroup. This can help prevent a process from creating an unbounded number of child processes or threads.

### Cgroups and Kubernetes resource requests/limits

Kubernetes resource settings are translated by the node's kubelet and container runtime into Linux resource-control configuration.

- **CPU request:** influences scheduling and relative CPU allocation/weighting; it is not generally a hard CPU ceiling.
- **CPU limit:** normally becomes a CPU bandwidth quota. A container can be throttled when it attempts to exceed the configured limit.
- **Memory request:** informs scheduling and resource accounting/eviction decisions; it is not the same as a hard memory ceiling.
- **Memory limit:** normally becomes a memory cgroup limit. Exceeding it can lead to OOM behavior.
- **Ephemeral storage request/limit:** managed through Kubernetes node/runtime storage accounting and enforcement; it is not simply a cgroup memory or CPU controller.

Exact mapping and behavior depend on Kubernetes version, cgroup version, runtime, and node configuration.

## 5. Filesystems and image layers

Namespaces and cgroups are not the whole container story. The container also needs a filesystem view.

A typical OCI image is composed of read-only filesystem layers. When a container is created, the runtime/storage driver assembles those layers and provides a writable layer for that container.

A simplified OverlayFS-style view:

```text
Container process sees: /
          |
          v
+--------------------------+
| Merged container rootfs  |
+--------------------------+
| Writable upper layer     |  container-specific changes
+--------------------------+
| Read-only image layers   |  application + libraries + OS files
+--------------------------+
```

- Image layers are generally reusable and read-only.
- A container's writable layer stores changes made by that container.
- A container's writable layer is normally ephemeral relative to the lifecycle of that container.
- Volumes and bind mounts provide data paths with lifecycle and sharing behavior independent of the container writable layer.
- A mount namespace controls which mounts the process sees; it is not itself the image-layer storage engine.

In Kubernetes, use PersistentVolumes/PersistentVolumeClaims or another suitable storage mechanism for data that must survive Pod/container replacement. Do not rely on the container writable layer for durable application data.

## 6. Security controls: isolation is layered

A container runtime can apply several additional controls:

- **Linux capabilities:** split traditional root privileges into narrower privileges. A container should receive only the capabilities it needs.
- **seccomp:** filters system calls a process can make.
- **AppArmor or SELinux:** mandatory access-control policies that constrain process access.
- **no-new-privileges:** prevents a process from gaining additional privilege through certain execution paths.
- **UID/GID and user namespaces:** reduce or constrain host identity and privilege mapping.
- **Read-only root filesystem:** prevents writes to the container root filesystem, except for explicitly writable mounts.
- **Resource limits:** reduce denial-of-service risk from excessive resource consumption.

These controls complement one another. A namespace is not a complete security policy, and a cgroup is not a filesystem or network isolation mechanism.

## 7. Container runtime architecture

The following terms describe different responsibilities. They are related, but they are not interchangeable.

| Component | Main responsibility |
|---|---|
| OCI image specification | Defines image format and metadata conventions |
| OCI runtime specification | Defines how to configure and launch a container process |
| containerd | High-level container runtime daemon; manages image and container lifecycle and coordinates lower-level runtime operations |
| runc | Common OCI runtime that creates and starts Linux containers using kernel features |
| CRI | Kubernetes Container Runtime Interface used by kubelet to communicate with a runtime |
| kubelet | Kubernetes node agent that manages Pods assigned to its node |
| CNI | Networking plugin specification/ecosystem used to configure container network connectivity |
| Pod sandbox | Runtime-managed Pod environment that anchors Pod-level resources, including the shared network namespace |

A simplified container launch flow outside Kubernetes:

1. A user asks a container engine to run an image.
2. The engine resolves/pulls the image if necessary.
3. The runtime prepares the container root filesystem.
4. The runtime configures namespaces, cgroups, credentials, and security settings.
5. An OCI runtime such as runc creates and starts the process.
6. The kernel schedules and enforces the process's configured boundaries.

The exact division of work varies among Docker Engine, containerd, CRI-O, Podman, and their runtime configurations.

## 8. How Kubernetes Pods relate to containers

A Pod is Kubernetes' smallest deployable and scheduling unit. A Pod can contain one or more containers.

The key design is that containers in one ordinary Pod share selected Pod-level resources, especially the network namespace.

### Typical Pod namespace sharing

| Resource | Typical relationship among containers in one Pod |
|---|---|
| Network namespace | Shared: one Pod IP, localhost, interfaces, routes, and port space |
| IPC namespace | Commonly shared |
| UTS/hostname view | Pod-level hostname behavior is shared |
| PID namespace | Not shared by default in the general case; can be shared with `shareProcessNamespace: true` |
| Mount namespace/root filesystem | Each container has its own container filesystem/mount view; volumes can be mounted into multiple containers |
| User namespace | Depends on Kubernetes/runtime configuration and feature support |
| cgroups | Runtime and kubelet organize resource control for Pod/container processes; exact hierarchy depends on system and configuration |

This table describes common behavior, not an immutable rule for every Kubernetes version or runtime.

### Why containers in a Pod share the network namespace

Suppose a Pod contains:

- `api` container listening on TCP port 8080.
- `metrics` sidecar listening on TCP port 9090.

Both containers use the same Pod network namespace and Pod IP, for example `10.42.1.7`.

The sidecar can reach the API using:

`http://127.0.0.1:8080`

The API and sidecar share the same network port space. If both try to listen on the same address and TCP port, the second bind will normally fail with an address-in-use error.

This is why sidecars communicate over localhost and why port conflicts can occur inside a Pod even though the containers have separate filesystems.

### Pod sandbox and the network namespace

The runtime creates a Pod sandbox (or equivalent runtime-managed Pod environment) before starting the workload containers. That sandbox anchors shared Pod resources, especially the Pod network namespace.

A simplified lifecycle:

1. Kubernetes API receives a Pod object.
2. Scheduler assigns the Pod to a node.
3. Kubelet observes the assigned Pod.
4. Kubelet asks the runtime through CRI to prepare the Pod sandbox.
5. Runtime/network integration configures the Pod network, commonly invoking the configured CNI plugin.
6. Runtime starts the Pod's application containers in the appropriate shared and container-specific namespaces.
7. Kubelet monitors status and reports it to the API server.

Implementation details vary by Kubernetes distribution and runtime. Inspect the actual K3s configuration later rather than assuming every distribution uses the same runtime, CNI, or Service datapath.

## 9. How the Linux namespace lab maps to Pods

The completed namespace exercise created two independent network namespaces:

| Namespace lab | Kubernetes concept it helps model |
|---|---|
| `blue` namespace | One Pod's isolated network stack |
| `green` namespace | A different Pod's isolated network stack |
| `veth-blue` / `veth-green` | A virtual Ethernet connection between network namespaces |
| `10.200.1.1/24` | Example Pod-side IP |
| `10.200.1.2/24` | Example second Pod-side IP |
| ARP + ICMP capture | How directly connected IP endpoints resolve and exchange packets |

The exercise does not create actual containers or Kubernetes Pods. It isolates only the network stack using named Linux network namespaces. A real Pod adds runtime-managed process, mount, cgroup, and security configuration plus CNI integration and Kubernetes lifecycle management.

## 10. Example: following one application process

Imagine a web server running as PID 1 inside a container.

- The **PID namespace** makes it appear as PID 1 inside the container.
- The **NET namespace** gives it a network stack and port space (or, in a Pod, the shared Pod network stack).
- The **MNT namespace** gives it the intended root filesystem and mounts.
- The **UTS namespace** provides the configured hostname view.
- The **USER namespace**, if configured, maps its UID/GID and privilege scope.
- The **cgroup** accounts for and may limit its CPU, memory, I/O, and task count.
- **Capabilities/seccomp/LSM policies** constrain operations it can perform.
- The **Linux kernel** executes the process and enforces all these controls.

If the server listens on TCP port 8080, that is a Layer 4 TCP socket in the process's network namespace. A client packet is routed through the relevant interfaces and network datapath to that socket. If the process is in a Pod, the socket belongs to the shared Pod network namespace, not to a private network namespace unique to that one container.

## 11. Read-only inspection exercise — prepared, not yet verified

**Connect from the Mac or iPhone terminal:**

```bash
ssh netadmin@172.16.204.145
```

Run the following on the guest `netlab-container01`. These commands inspect the current shell process and cgroup filesystem; they do not create namespaces or change resource limits.

```bash
echo "========== CURRENT PROCESS =========="
ps -p $$ -o pid,ppid,user,comm

echo
echo "========== NAMESPACE TYPES =========="
ls -l /proc/self/ns/

echo
echo "========== CGROUP MEMBERSHIP =========="
cat /proc/self/cgroup

echo
echo "========== CGROUP FILESYSTEM =========="
stat -fc %T /sys/fs/cgroup/

echo
echo "========== AVAILABLE CGROUP CONTROLLERS =========="
cat /sys/fs/cgroup/cgroup.controllers
```

How to interpret the results:

- `/proc/self/ns/` contains links such as `pid:[...]`, `net:[...]`, and `mnt:[...]`. The number in brackets is a namespace inode identifier. Matching identifiers indicate processes share that namespace.
- `/proc/self/cgroup` shows the process's cgroup membership. On a unified cgroups v2 system, the line commonly begins with `0::`.
- `stat -fc %T /sys/fs/cgroup/` commonly reports `cgroup2fs` for a cgroups v2 mount.
- `cgroup.controllers` lists controllers available at that hierarchy level. Availability does not necessarily mean every controller is enabled for every child cgroup.

Do not infer that a process has no resource controls merely because a controller is absent from one directory. Inspect the relevant parent/child cgroup hierarchy and system manager configuration before drawing conclusions.

## 12. Troubleshooting concepts

| Symptom | Likely area to inspect |
|---|---|
| Process sees unexpected PIDs | PID namespace membership and process tree |
| Container cannot reach expected IP | NET namespace, interface, route, neighbor table, firewall, CNI |
| Port bind fails with address in use | Shared network namespace/port space, another process listening |
| Container cannot see an expected file | Root filesystem, MNT namespace, bind/volume mount, permissions |
| Container exits immediately | Main process lifecycle, PID 1 signal handling, logs and runtime status |
| CPU usage is throttled | CPU quota/weight, `cpu.stat`, Kubernetes CPU limit |
| Container is OOMKilled | Memory cgroup limit/events, node memory pressure, workload usage |
| Cannot create more processes | PID cgroup limit or other process/resource limits |
| Container root has unexpected host privileges | User namespace mapping, capabilities, privileged mode, security policy |

Troubleshoot with read-only evidence first. Avoid changing cgroups, firewall rules, or runtime configuration until the failing layer is identified.

## 13. Production guidance

- Use non-root container users where practical.
- Apply CPU and memory requests/limits based on measured workload behavior.
- Avoid privileged containers unless a documented requirement exists.
- Drop unnecessary Linux capabilities.
- Use seccomp and AppArmor/SELinux profiles where supported.
- Use read-only root filesystems when the application permits it.
- Mount only required files and volumes; make durable data independent of the container writable layer.
- Treat Pod network ports as shared across all containers in that Pod.
- Monitor CPU throttling, memory pressure, OOM events, restarts, and PID usage.
- Validate actual cgroup version and runtime behavior on the target nodes.
- Do not treat namespaces or cgroups alone as a complete security boundary.

## 14. Status and next step

| Item | Status |
|---|---|
| Container versus VM conceptual model | Documented |
| Namespace types and responsibilities | Documented |
| cgroups v1/v2 distinction and key controls | Documented |
| Filesystem layers and mount namespace distinction | Documented |
| Capabilities and security controls | Documented |
| containerd, OCI runtime, CRI, CNI, and kubelet roles | Documented |
| Kubernetes Pod namespace-sharing model | Documented |
| Mapping to completed blue/green namespace lab | Documented |
| Read-only inspection commands | Prepared; execution output pending |
| Hands-on cgroup limit and runtime inspection | Planned; not yet performed |

**Next:** run the read-only inspection in Section 11 and record the actual namespace IDs, cgroup membership, cgroup version, and available controllers. Only after that baseline should we proceed to inspect real container processes and their cgroup placement.
