# Container Learning Path: Linux Foundations to Kubernetes

## Purpose

This guide explains why this lab progresses from Linux networking and process isolation, through container engines and the Container Runtime Interface (CRI), and finally to Kubernetes orchestration.

The goal is not merely to learn commands. It is to understand what each layer is responsible for, how packets and processes move through the stack, and where to troubleshoot when a containerized application fails.

Learning sequence:

1. Linux kernel foundations
2. Container engines: Podman and Docker
3. OCI runtimes and containerd
4. CRI and CNI integration
5. Kubernetes Pods and controllers
6. Production application operations

The lower layers are not replaced by Kubernetes. Kubernetes coordinates them.

## 1. The layers and their responsibilities

| Layer | Main responsibility | Examples |
|---|---|---|
| Linux kernel | Process isolation, resource controls, networking | namespaces, cgroups, veth, bridge, routing, netfilter |
| OCI specifications | Standardize image and runtime behavior | OCI image and runtime specifications |
| OCI runtime | Create and start an isolated process from a bundle | runc, crun |
| Container engine/runtime service | Manage images, containers, snapshots and lifecycle | Podman, Docker Engine, containerd, CRI-O |
| CRI | Runtime API used by kubelet | RunPodSandbox, CreateContainer, StartContainer |
| CNI | Configure sandbox interfaces and IP connectivity | bridge, host-local IPAM, Flannel, Calico |
| Kubernetes control plane | Store desired state, schedule work and reconcile resources | API server, scheduler, controllers |
| Node agent | Make assigned Pods run on a node | kubelet |
| Application platform | Expose, secure, observe and deliver applications | Services, DNS, Ingress/Gateway, policies, metrics, GitOps |

**Important distinctions**

- OCI is a set of specifications, not a container engine.
- runc and crun are OCI runtimes. They configure Linux isolation and start processes.
- containerd is a runtime service. It manages container lifecycle and uses an OCI runtime such as runc.
- CRI is the Kubernetes-facing runtime API. It is not a runtime and it is not CNI.
- CNI is a network plugin interface and configuration convention. It does not schedule Pods.
- Kubernetes declares and reconciles desired state. It relies on node components and runtime/network implementations to execute that state.

## 2. Phase 1 — Linux kernel foundations

### Concepts

A Linux container is a set of ordinary Linux processes with configured isolation and resource controls. The kernel supplies the mechanisms:

- **Namespaces** provide isolated views of system resources: PID, network, mount, UTS, IPC, user, cgroup and time.
- **Cgroups v2** account for and limit resources such as CPU, memory and process count.
- **veth pairs** act like a virtual Ethernet cable with two endpoints.
- **Linux bridges** switch Ethernet frames between attached ports at Layer 2.
- **Routes** choose the next hop for Layer 3 traffic.
- **Netfilter / nftables / iptables** can filter, track and translate packets.
- **ARP** resolves IPv4 next-hop addresses to Ethernet MAC addresses on a local link.

### Packet-flow example

For two namespaces on the same subnet:

1. A process in namespace blue sends an ICMP Echo Request to green.
2. The kernel checks the route and determines the destination is on-link.
3. If the destination MAC is unknown, ARP resolves it.
4. The frame exits the blue veth endpoint.
5. The Linux bridge switches the Ethernet frame to the green veth endpoint.
6. The green namespace receives the IP packet and sends an ICMP Echo Reply.

This is Layer 2 switching. The bridge does not route the packet, and the IP TTL does not decrease.

For traffic to a different subnet, the namespace sends the frame to its configured gateway MAC. A router performs Layer 3 forwarding, decrements IPv4 TTL, selects an outgoing interface and emits a new Ethernet frame.

### Protocol and port reminders

- Ethernet and ARP do not use TCP/UDP ports.
- ICMP is carried directly in IP (IPv4 protocol number 1); it does not use TCP or UDP ports. Echo uses ICMP type, code, identifier and sequence fields.
- TCP and UDP use source and destination ports.
- DNS commonly uses UDP port 53 and can also use TCP port 53. DNS-over-TLS commonly uses TCP 853; DNS-over-HTTPS commonly uses TCP 443.

### Lab evidence

Verified on netlab-container01:

- Created blue and green network namespaces and connected them with a veth pair.
- Verified connectivity, ARP neighbor entries and packet capture.
- Created Linux bridges br-lab0 and br-lab1, with separate router and outside namespaces.
- Verified same-subnet switching and routed traffic between 10.200.1.0/24 and 10.200.2.0/24.
- Captured Ethernet MAC changes and IPv4 TTL decrement across the router.
- Cleaned up the CNI test network separately; the foundational br-lab0 and br-lab1 lab remains distinct.

Related guide: [Linux network namespaces lab](linux-network-namespaces-lab.md).

## 3. Phase 2 — Container engines: Podman and Docker

A container engine provides user-facing workflows to pull images, create containers, configure storage and networking, and manage lifecycle.

### Podman

Podman supports daemonless operation and rootless containers. Its components include the Podman CLI, container libraries, conmon, an OCI runtime such as crun, and networking/storage components such as Netavark and aardvark-dns.

### Docker

A typical Docker Engine workflow uses the Docker CLI, Docker API, dockerd, containerd, a containerd shim and an OCI runtime such as runc. Exact internal details vary by version and configuration.

### Comparison

| Topic | Podman | Docker Engine |
|---|---|---|
| User interface | podman CLI | docker CLI |
| Service architecture | Can run daemonless; rootless is a first-class workflow | Commonly uses Docker daemon (dockerd) |
| Runtime | Often crun or runc | Commonly runc through containerd |
| Networking | Netavark with aardvark-dns in this lab | Docker-managed networking, commonly bridge networks |
| Image format | OCI-compatible images; Docker image compatibility | OCI/Docker-compatible images |
| Typical use | Rootless workflows, local containers, Pods | Broad developer ecosystem, Compose and Engine workflows |

Neither docker run nor podman run creates a Kubernetes Deployment. These tools create and manage containers through their own engine workflows.

### Lab evidence

On netlab-container01:

- Installed Podman 5.7.0.
- Inspected crun, conmon, Netavark, aardvark-dns and pasta.
- Ran an Alpine container rootlessly using pasta networking.
- Compared the container network namespace with the VM host namespace.
- Captured ICMP and DNS traffic inside the container network namespace and on the VM interface.
- Docker packages were installed for comparison, but the Docker service was intentionally masked/inactive during the manual bridge and CNI exercises to avoid changing the lab's networking state.

Related guide: [Podman vs Docker container learning](podman-vs-docker-container-learning.md).

## 4. Phase 3 — OCI, containerd and runtime internals

### OCI specifications

The OCI image specification describes how container images are structured and distributed, including manifests, configuration and filesystem layers.

The OCI runtime specification describes how to configure and run a container from a bundle, including process settings, mounts, namespaces, capabilities and resource configuration.

An OCI runtime such as runc or crun applies that configuration using Linux kernel facilities.

### containerd

containerd is a runtime service that manages image content, snapshots, containers and tasks. It delegates low-level process creation to an OCI runtime.

A simplified path is:

~~~text
client / CRI -> containerd -> shim -> OCI runtime -> Linux kernel
~~~

This is a conceptual view; exact process and shim details depend on the runtime and version.

### Why learn this layer?

When a Pod is stuck in creation or startup, Kubernetes objects alone may not explain the failure. Understanding containerd, image pulls, snapshots, runtime errors, namespaces and cgroups helps locate the failing layer.

## 5. Phase 4 — CRI and CNI, tested without Kubernetes

This phase deliberately bypasses the Kubernetes control plane so that runtime and networking operations can be observed directly.

### CRI: runtime lifecycle interface

CRI is the gRPC API through which kubelet asks a container runtime to perform operations. Examples include RunPodSandbox, CreateContainer, StartContainer, StopContainer, RemoveContainer, StopPodSandbox and RemovePodSandbox.

crictl is a diagnostic client for CRI. It lets us issue and inspect runtime operations directly; it does not act as kubelet or a Kubernetes API server.

### CNI: sandbox network configuration

In this lab, the CNI bridge plugin:

1. Creates or uses a Linux bridge (cni-lab0).
2. Creates a veth pair.
3. Places one endpoint in the sandbox network namespace as eth0.
4. Attaches the host endpoint to the bridge.
5. Calls host-local IPAM to allocate a Pod IP.
6. Configures the sandbox interface and routes.
7. When configured, installs masquerading rules for outbound traffic.

CNI ADD configures networking; DEL tears it down and releases the IP allocation. The runtime invokes the configured CNI plugins during sandbox lifecycle.

### Sandbox versus application container

A Kubernetes Pod has a shared execution environment. At runtime, a Pod sandbox establishes important shared isolation, especially the network namespace. The pause sandbox process keeps that environment alive. Application containers created for that sandbox share its network namespace.

Therefore, containers in one Pod share:

- Pod IP address and network interfaces
- Routes and network namespace
- Loopback interface (localhost)
- TCP/UDP port space

Two containers in the same Pod cannot independently bind the same IP/port combination.

The Kubernetes Pod API object is not the same thing as the runtime sandbox. The API object is stored and managed by Kubernetes; the sandbox is a node-local runtime construct.

### Verified direct-CRI exercise

On netlab-container01:

- Configured containerd CRI to load CNI plugins from /usr/lib/cni.
- Verified CRI plugins were loaded and runtime/network conditions were ready.
- Pulled registry.k8s.io/pause:3.10.1 and docker.io/library/alpine:latest.
- Used crictl runp to create a Pod sandbox.
- Used crictl create and crictl start to run an Alpine application container in that sandbox.
- Compared /proc/<pause-pid>/ns/net and /proc/<app-pid>/ns/net; both referenced the same network namespace inode.
- Inspected the shared Pod IP, interfaces, routes and resolver configuration.
- Identified why 127.0.0.53 from the host's systemd-resolved stub is not a usable resolver inside an isolated Pod network namespace: loopback is namespace-local.
- Tested a manual CNI bridge ADD, connectivity and DEL lifecycle.
- Recreated a CRI sandbox with a default route and ipMasq: true; verified the CNI bridge, IPAM allocation, default route, NAT masquerading rules and connectivity to the VMware gateway.

**Boundary of the verified work:** these are direct CRI/containerd experiments. No kubelet, Kubernetes API server, scheduler, Deployment controller or Kubernetes-managed Pod was involved. Direct CRI sandbox tests are not evidence that a Kubernetes cluster has been deployed.

## 6. Phase 5 — Kubernetes orchestration

Kubernetes adds a control plane and node agents around the runtime capabilities learned above.

### Main components

- **API server:** exposes the Kubernetes API and validates/persists object requests.
- **etcd:** stores cluster state.
- **Scheduler:** selects a node for an unscheduled Pod.
- **Controllers:** reconcile actual state toward declared desired state.
- **kubelet:** watches assigned Pods and calls the CRI runtime on its node.
- **containerd / CRI-O:** creates sandboxes and application containers.
- **CNI plugin:** configures Pod networking.
- **kube-proxy or an alternative dataplane:** implements Service traffic handling, depending on cluster configuration.
- **CoreDNS:** provides cluster DNS service.

### Pod versus Deployment

| Resource | Meaning |
|---|---|
| Pod | Smallest deployable Kubernetes workload unit; contains one or more containers sharing Pod-level networking |
| ReplicaSet | Maintains a requested number of matching Pod replicas |
| Deployment | Manages ReplicaSets and provides declarative rollout, scaling and rollback for stateless workloads |
| Service | Stable virtual endpoint and discovery abstraction for a changing set of Pods |

A Pod can be created directly with a Pod manifest. A Deployment is normally preferred for replicated, restartable application workloads because it manages the desired number of Pods and rollout history.

### What happens after kubectl apply

For a Deployment:

1. kubectl sends the manifest to the API server.
2. The API server validates and stores the desired state.
3. The Deployment controller creates or updates a ReplicaSet.
4. The ReplicaSet controller creates Pod objects.
5. The scheduler assigns each unscheduled Pod to a node.
6. The kubelet on that node observes the assigned Pod.
7. The kubelet calls the CRI runtime to create the Pod sandbox and application containers.
8. The runtime invokes CNI to configure the Pod network.
9. The kubelet monitors the containers and reports status.
10. Controllers continue reconciling if Pods fail or the desired replica count changes.

This is the automation layer that was intentionally absent from our direct-CRI exercise.

## 7. Phase 6 — Production application operations

After the two-node K3s cluster is established, the learning path moves from individual containers to application operations:

- Pod-to-Pod networking and CNI datapath
- Services, ClusterIP, NodePort and LoadBalancer
- EndpointSlices and Service routing
- CoreDNS, search paths and DNS troubleshooting
- NetworkPolicy and traffic segmentation
- Ingress, reverse proxies, TLS and Gateway API
- ConfigMaps, Secrets and application configuration
- Persistent volumes, stateful applications and backups
- RBAC, Pod Security Standards, image scanning, SBOMs and signing
- Metrics, logs, traces, alerts and troubleshooting
- Helm, Kustomize, CI/CD and GitOps
- Upgrades, failure recovery, scaling and production capstone

The dedicated two-node K3s cluster is planned as a separate lab. Existing router, DNS and K3s/CNPG environments remain separate and must not be modified as part of these exercises unless explicitly planned.

## 8. Which tool should I use?

| Goal | Appropriate tool or layer |
|---|---|
| Learn namespaces, routes, bridges and packet flow | Linux ip, bridge, nsenter, tcpdump |
| Run a local rootless container | Podman |
| Use Docker ecosystem and Compose | Docker Engine / Docker Compose |
| Inspect a Kubernetes node's runtime directly | crictl, containerd tools |
| Configure a container sandbox's network | CNI plugin invoked by the runtime |
| Create and manage Kubernetes workloads | kubectl with Kubernetes API resources |
| Keep a replicated application running | Deployment / ReplicaSet |
| Provide stable in-cluster access | Service |
| Resolve service names inside a cluster | CoreDNS |

Do not confuse the tools: docker run and podman run are not substitutes for kubectl apply; crictl is not a Kubernetes controller; CNI does not schedule workloads.

## 9. Troubleshooting by layer

When an application cannot start or communicate, investigate from the lowest relevant layer upward:

1. **Kernel/process:** Is the process present? Are namespaces and cgroups correct? Are resource limits or permissions blocking it?
2. **Image/runtime:** Is the image present and unpacked? Did containerd and the OCI runtime create the task?
3. **CRI/sandbox:** Is the sandbox ready? Is the application container attached to the expected sandbox?
4. **CNI/network namespace:** Does eth0 have an address? Is the route table correct? Is the veth attached to the bridge?
5. **Host routing/firewall/NAT:** Is forwarding enabled? Are firewall and masquerading rules correct?
6. **DNS:** Which resolver is configured inside the Pod? Is it reachable from that network namespace? Does the query use the expected protocol and port?
7. **Kubernetes object/control plane:** Is the Pod scheduled? Are controllers creating replicas? Are events and conditions reporting errors?
8. **Application/service:** Is the process listening on the expected port? Do Service selectors and EndpointSlices match the Pods? Are readiness probes succeeding?

Use packet captures at more than one point when possible. Compare the same flow inside the Pod namespace, on the host veth/bridge, and on the host's external interface. This reveals where routes, MAC addresses, TTL and NAT translations change.

## 10. Learning status and next steps

| Phase | Status |
|---|---|
| Linux namespaces, veth and bridge foundations | Implemented and verified in the lab |
| Podman and rootless pasta networking | Implemented and verified in the lab |
| containerd and OCI runtime inspection | Implemented and verified in the lab |
| Manual CNI bridge/IPAM lifecycle | Implemented and verified in the lab |
| Direct CRI sandbox and application container | Implemented and verified in the lab |
| CRI sandbox default route and masquerading | Implemented and verified; DNS validation is the current exercise |
| Kubernetes API-managed Pods and Deployments | Planned; not yet implemented in the dedicated K3s lab |
| Two-node K3s and production application capstone | Planned |

### Immediate next exercise

Finish the DNS test from the current CRI sandbox using the reachable upstream resolver 172.16.204.2. Then configure CRI sandbox DNS explicitly and verify DNS from the application container.

After that, close and document the direct-CRI experiment, then begin the dedicated two-node K3s cluster phase. Do not treat the direct-CRI sandbox as a Kubernetes-managed Pod.

## Related repository guides

- [Kubernetes engineering lab roadmap](kubernetes-engineering-lab-roadmap.md)
- [Linux network namespaces lab](linux-network-namespaces-lab.md)
- [Container isolation: namespaces and cgroups](container-isolation-namespaces-cgroups.md)
- [Podman vs Docker container learning](podman-vs-docker-container-learning.md)
- [Podman rootless pasta DNS forwarding](podman-rootless-pasta-dns-forwarding.md)
