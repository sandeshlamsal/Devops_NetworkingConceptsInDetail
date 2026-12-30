# Kubernetes Engineering Lab Roadmap

**Repository:** `sandeshlamsal/Devops_NetworkingConceptsInDetail`  
**Purpose:** Build the skills to deploy, operate, troubleshoot, and secure production-style applications running in containers on Kubernetes.  
**Status:** Roadmap documented; K8s-01 architecture study starting. No new Kubernetes cluster is claimed to be deployed by this document.

## Guiding strategy

Use Kubernetes as the destination and teach Linux/container internals only where they explain Kubernetes behavior. Build a working cluster early with K3s, then inspect the components and datapaths in depth. Later compare selected topics with kubeadm/upstream Kubernetes.

### Environment safety

- Preserve the existing `netlab-router01` router VM and `netlab-dns01` CoreDNS VM.
- Do not alter or use the existing K3s/CloudNativePG HA environment for destructive experiments.
- Build a separate, disposable Kubernetes lab with a dedicated control-plane node and worker node.
- Inspect Mac/VMware resources, existing VM inventory, routes, and network ranges before selecting VM sizes or subnets.
- Use snapshots before risky cluster/network changes. Keep management access and a rollback path.
- Use only lab-owned systems and networks. Redact credentials, tokens, private keys, and sensitive packet data from Git.

## Learning sequence and planned lab modules

Statuses are initially **planned**, except K8s-01, which is **in progress** as an architecture study. A topic becomes implemented or verified only after its actual exercise and evidence are recorded.

### Phase 1 — Container foundations for Kubernetes

| Lab | Topic | Practical outcomes |
|---|---|---|
| K8s-01 | Container and Kubernetes architecture | Explain OCI images/runtimes, containerd, CRI, kubelet, Pod sandbox, namespaces, CNI, and control-plane responsibilities. Trace Pod creation. |
| K8s-02 | Linux namespaces and cgroups | Inspect PID, NET, MNT, UTS, IPC, USER namespaces and resource controls; map them to container isolation. |
| K8s-03 | veth pairs and Linux bridges | Create isolated network namespaces, connect them with veth, assign addresses, route packets, and capture traffic. |
| K8s-04 | Docker networking | Bridge networks, container IPs, embedded DNS, published ports, NAT, host mode, and firewall rules. |
| K8s-05 | Podman networking | Rootful/rootless modes, Netavark, pasta, DNS, port forwarding, and isolation differences. |
| K8s-06 | containerd and CRI | Inspect images, containers, snapshots, runtime state, and Kubernetes' CRI interaction. |

**Container internals reference:** [Container Isolation: Linux Namespaces, cgroups, Filesystems, and Kubernetes Pods](container-isolation-namespaces-cgroups.md) provides the detailed conceptual model and a read-only inspection exercise. Its inspection output is pending; no cgroup limits or runtime configuration have been changed.

**Container engine learning guide:** [Podman vs. Docker: Container Foundations and Learning Path](podman-vs-docker-container-learning.md) explains why Podman is the first hands-on container engine in this curriculum, compares its daemonless architecture with Docker Engine, and maps the learning to OCI, containerd, CRI, and Kubernetes. Podman 5.7.0 is installed and verified on `netlab-container01` with `crun` 1.21. Rootless Alpine container execution and pasta networking/DNS forwarding have been exercised; see the verified pasta DNS lab linked below.

**Verified Podman networking exercise:** [Rootless Podman pasta DNS Forwarding and Address Mapping](podman-rootless-pasta-dns-forwarding.md) records the running pasta helper, container-side DNS endpoint (`169.254.1.1`), observed host-side resolver (`172.16.204.2`), and correlated packet captures. Rootless pasta DNS forwarding and address mapping are implemented and observed. The conventional Linux bridge/veth/router exercise is now also implemented and verified; see the dedicated bridge/veth lab below.

**Hands-on preparation:** [Linux Network Namespaces and veth Lab](linux-network-namespaces-lab.md) documents the namespace concepts, isolated two-namespace topology, packet flow, preflight, exercise, verification, and cleanup. The dedicated disposable Ubuntu VM is provisioned. The `blue` and `green` namespaces, veth pair, IPv4 addressing, connected routes, bidirectional ARP/ICMP packet exchange, live tcpdump capture, and saved/decoded six-packet PCAP were implemented and verified. Cleanup is also verified: both namespaces were deleted, and the guest's `enp0s18` address (`172.16.204.145/24`) and default route via `172.16.204.2` remained intact. See the execution evidence in the lab document.

**Verified conventional bridge/veth/routing lab:** [Linux Bridge, veth, Network Namespaces, and Routing Lab](linux-bridge-veth-routing-lab.md) records the actual two-subnet topology, four namespaces, two Linux bridges, five veth bridge ports, ARP/FDB behavior, same-subnet Layer 2 switching, routed ICMP packet captures, route decisions, interface counters, firewall observations, and host-network safety checks. Both bridges and all namespaces remain configured at the end of the recorded session; cleanup is intentionally pending.

**Exit criteria:** Explain how a container process is isolated, how its network namespace is created, and how an interface is connected to a wider network.

### Phase 2 — Kubernetes architecture and cluster operations

| Lab | Topic | Practical outcomes |
|---|---|---|
| K8s-07 | Kubernetes architecture | API server, etcd, scheduler, controller manager, kubelet, kube-proxy, and container runtime. |
| K8s-08 | Dedicated two-node K3s cluster | Provision `k8s-control01` and `k8s-worker01`; document install, join, certificates, kubeconfig, and node readiness. |
| K8s-09 | kubectl and API objects | Contexts, namespaces, manifests, API resources, labels, selectors, events, and declarative workflows. |
| K8s-10 | Pods and workload lifecycle | Pod sandbox, init containers, sidecars, probes, restart behavior, and termination. |
| K8s-11 | Deployments and scaling | ReplicaSets, rollouts, rollbacks, scaling, and scheduling. |
| K8s-12 | Scheduling and resources | Requests, limits, QoS, taints, tolerations, affinity, topology spread, and quotas. |
| K8s-13 | Configuration and identity | ConfigMaps, Secrets, service accounts, projected volumes, and environment configuration. |

**Exit criteria:** A separate two-node cluster is healthy; a sample application is deployed, scaled, updated, and rolled back with evidence.

### Phase 3 — Kubernetes networking deep dive

| Lab | Topic | Practical outcomes |
|---|---|---|
| K8s-14 | Kubernetes network model | Pod IPs, Pod CIDRs, node addresses, network namespace ownership, and network invariants. |
| K8s-15 | CNI architecture | CNI responsibilities, plugin lifecycle (ADD/DEL/CHECK where supported), IPAM, interfaces, routes, and chaining. |
| K8s-16 | Flannel | Inspect the selected K3s networking configuration; understand backend and VXLAN encapsulation where enabled. |
| K8s-17 | Pod-to-Pod traffic | Trace same-node and cross-node flows; inspect veth, bridge/routing, overlay, and packet headers. |
| K8s-18 | Node routing and MTU | Pod CIDR routes, forwarding, encapsulation overhead, MTU, fragmentation symptoms, and return paths. |
| K8s-19 | kube-proxy and Service datapath | Inspect the actual proxy mode and rules; compare iptables/nftables behavior and alternatives conceptually. |
| K8s-20 | ClusterIP Services | Selectors, virtual IPs, backend selection, session behavior, and connection troubleshooting. |
| K8s-21 | NodePort and external traffic | Node interfaces, node ports, traffic policies, firewall path, and source-address behavior. |
| K8s-22 | LoadBalancer on bare metal | Install and test MetalLB in the isolated lab; address allocation and L2/BGP mode concepts. |
| K8s-23 | EndpointSlices | Endpoint readiness, selectors, port mapping, and how Services obtain backends. |
| K8s-24 | CoreDNS and service discovery | Cluster DNS, search domains, A/AAAA/SRV records, forwarding, caching, and DNS failure diagnosis. |
| K8s-25 | NetworkPolicy | Ingress/egress isolation, default deny, DNS allowances, namespace/pod selectors, and CNI enforcement. |
| K8s-26 | Packet-level troubleshooting | tcpdump on Pod/node interfaces, conntrack, routes, firewall rules, DNS, and packet-flow runbooks. |

**Exit criteria:** Demonstrate and capture Pod-to-Pod, Pod-to-Service, Pod-to-DNS, Pod-to-external, NodePort, and policy-blocked flows. State exactly which datapath and CNI behavior were observed; do not assume all Kubernetes distributions implement Services identically.

### Phase 4 — Application delivery, ingress, proxies, and TLS

| Lab | Topic | Practical outcomes |
|---|---|---|
| K8s-27 | Ingress fundamentals | Host/path routing and controller vs API distinction. |
| K8s-28 | NGINX Ingress | Deploy a controller if compatible with the chosen cluster version; route to multiple services. |
| K8s-29 | TLS in Kubernetes | Certificates, SAN, Secrets, TLS termination/passthrough, SNI, and renewal. |
| K8s-30 | Gateway API | GatewayClass, Gateway, HTTPRoute, listeners, and traffic policy. |
| K8s-31 | Reverse proxies | NGINX/HAProxy upstreams, health checks, timeouts, headers, and load balancing. |
| K8s-32 | Forward proxies and egress | Squid, HTTP CONNECT, proxy variables, NO_PROXY, DNS behavior, and egress controls. |
| K8s-33 | External DNS and application naming | Publish and verify application records; distinguish authoritative DNS from cluster service discovery. |
| K8s-34 | Application traffic troubleshooting | Trace client → ingress/gateway → Service → Pod → dependency. |

### Phase 5 — Stateful applications and storage

| Lab | Topic | Practical outcomes |
|---|---|---|
| K8s-35 | PV, PVC, and StorageClass | Provisioning, binding, access modes, reclaim policy, and storage troubleshooting. |
| K8s-36 | StatefulSets | Stable identity, ordered lifecycle, headless Services, and persistent claims. |
| K8s-37 | PostgreSQL workload | Deploy a controlled database workload and test service connectivity and persistence. |
| K8s-38 | Database operators | Study operator reconciliation and CloudNativePG concepts without changing the existing HA lab. |
| K8s-39 | Backup and restore | Test backup, restore, consistency, and recovery documentation. |
| K8s-40 | Application configuration | Externalized configuration, Secrets, rotation concepts, and safe rollout. |

### Phase 6 — Kubernetes and container security

| Lab | Topic | Practical outcomes |
|---|---|---|
| K8s-41 | RBAC | Roles, ClusterRoles, bindings, service accounts, and least privilege. |
| K8s-42 | Pod security context | Non-root execution, capabilities, seccomp, read-only root filesystems, and privilege boundaries. |
| K8s-43 | Pod Security Standards | Enforce and troubleshoot baseline/restricted policies. |
| K8s-44 | Network security | NetworkPolicy, egress controls, DNS exceptions, and segmentation. |
| K8s-45 | Image scanning | Trivy or equivalent, CVE triage, base-image updates, and remediation verification. |
| K8s-46 | SBOM and image signing | Generate SBOMs, sign images, verify signatures, and understand provenance. |
| K8s-47 | Secrets protection | Kubernetes Secret limitations, encryption at rest concepts, external secret systems, and rotation. |
| K8s-48 | Admission control | Policy-as-code with Kyverno or Gatekeeper; validate and mutate workload requests. |

### Phase 7 — Observability and production operations

| Lab | Topic | Practical outcomes |
|---|---|---|
| K8s-49 | Metrics | Prometheus scraping, targets, and Kubernetes metrics. |
| K8s-50 | Dashboards | Grafana dashboards for nodes, Pods, workloads, and application health. |
| K8s-51 | Logging | Centralized logs with Loki or an equivalent stack. |
| K8s-52 | Troubleshooting runbooks | Events, logs, probes, scheduling, resource pressure, DNS, and network diagnosis. |
| K8s-53 | Distributed tracing | OpenTelemetry concepts and trace a request across services. |
| K8s-54 | Cluster upgrades | Version skew, upgrade sequence, node drain, and recovery planning. |
| K8s-55 | Failure and recovery | Pod/node failure, rescheduling, dependency outage, and recovery verification. |
| K8s-56 | Capacity and autoscaling | Requests/limits, quotas, HPA, VPA concepts, and cluster capacity. |

### Phase 8 — Helm, GitOps, and CI/CD

| Lab | Topic | Practical outcomes |
|---|---|---|
| K8s-57 | Helm | Charts, values, templates, releases, upgrades, and rollback. |
| K8s-58 | Kustomize | Base/overlay structure and environment-specific configuration. |
| K8s-59 | CI pipelines | Build, test, scan, and publish immutable container images. |
| K8s-60 | Registry operations | Private registry authentication, TLS, pull secrets, digests, and retention. |
| K8s-61 | GitOps | Argo CD application sync, drift detection, and reconciliation. |
| K8s-62 | Progressive delivery | Canary/blue-green concepts and safe traffic shifting. |
| K8s-63 | Release rollback | Detect a bad release and restore a known-good version. |

### Phase 9 — Production application capstone

Build and operate a multi-tier application containing:

- Frontend and backend API.
- PostgreSQL with persistent storage.
- Kubernetes Services and CoreDNS discovery.
- Ingress or Gateway API with TLS.
- Resource requests/limits, probes, and autoscaling where appropriate.
- NetworkPolicies and least-privilege RBAC.
- ConfigMaps and protected Secrets.
- Image build, registry, scanning, SBOM, signing, and verification.
- Prometheus, Grafana, centralized logs, and tracing.
- Helm/Kustomize deployment and Argo CD GitOps.
- Backup/restore, rolling update, failure simulation, and rollback.

**Capstone completion:** deploy the application from source through CI/CD to Kubernetes; demonstrate normal operation, observability, controlled failure, diagnosis, remediation, security controls, and recovery.

## Standard method for every lab

1. **Concept:** explain the component, its responsibility, relevant OSI/TCP-IP layer, and Kubernetes role.
2. **Architecture:** draw topology and packet flow before making changes.
3. **Baseline:** inspect versions, interfaces, routes, ports, resources, and current cluster state.
4. **Implementation:** exact commands with execution context (Mac, control plane, worker, or Pod); one small step at a time.
5. **Verification:** capture actual output and compare with expected behavior.
6. **Packet evidence:** where networking is involved, capture at useful boundaries and decode protocol fields, ports, addresses, and encapsulation.
7. **Failure exercise:** introduce one controlled fault in the disposable lab.
8. **Troubleshooting:** locate the failing layer using evidence, not guesses.
9. **Cleanup:** restore the baseline and verify access/health.
10. **Documentation:** record implemented facts, observed output, limitations, planned work, and production guidance separately.

### Protocol teaching standard

For every network-related exercise document:
- OSI/TCP-IP layer and encapsulation.
- Protocol number where relevant.
- TCP/UDP ports, or explicitly state why no transport port applies (for example, ICMP).
- Source/destination addresses and ports.
- Relevant packet/header fields.
- Concrete packet-flow examples from actual lab output.
- Capture commands, filter explanation, and interpretation.

### Status definitions

- **planned:** documented but not implemented.
- **in progress:** current exercise is being performed; evidence may be incomplete.
- **implemented:** configuration/workload exists and basic execution has been observed.
- **verified:** expected behavior, relevant failure/recovery, and cleanup have been demonstrated and documented.

Do not mark a lab verified merely because installation commands completed.

## Initial dedicated lab architecture (proposed)

- `k8s-control01`: K3s server/control-plane role.
- `k8s-worker01`: K3s agent/worker role.
- Existing `netlab-router01`: retained as the lab's routing/NAT reference if required.
- Existing `netlab-dns01`: retained as the external/private DNS reference if required.
- Separate VMware network/subnet for the Kubernetes cluster, selected only after inspecting current VMware networks and routes.
- Start with K3s for a resource-efficient working cluster. Inspect its bundled components and configuration rather than assuming defaults. Compare with kubeadm/upstream Kubernetes later.
- Determine VM CPU, RAM, disk, Kubernetes version, Pod CIDR, Service CIDR, and CNI choices only after host-resource and network discovery.

This is a target design, not a record of deployed VMs. Do not reserve addresses or alter VMware networking until the discovery exercise is complete.

## K8s-01 — Container and Kubernetes architecture

**Status: in progress — architecture study; no cluster changes yet.**

### Objectives

- Distinguish an image, container, Pod, and node.
- Understand OCI image/runtime standards and the role of containerd.
- Understand CRI as the interface between kubelet and a container runtime.
- Trace how the control plane requests a Pod and how kubelet/runtime prepare it.
- Understand the Pod sandbox and shared Pod network namespace.
- Understand the CNI plugin's role in connecting a Pod to the cluster network.
- Identify which components will be inspected in later hands-on labs.

### Conceptual Pod creation flow

1. A user submits a Pod or workload object to the Kubernetes API server.
2. The API server authenticates/authorizes the request, validates it, and persists desired state in etcd.
3. The scheduler selects a suitable node for an unscheduled Pod.
4. The control plane records the binding; the selected node's kubelet observes the assigned Pod.
5. Kubelet asks the container runtime through CRI to prepare the Pod sandbox and containers.
6. The runtime and configured networking integration invoke the CNI implementation to attach the Pod network, allocate/configure networking, and establish connectivity.
7. The runtime starts the workload containers; kubelet reports observed status back to the API server.
8. Controllers continue reconciling actual state toward desired state.

Implementation details vary by Kubernetes distribution and runtime integration. In K3s, inspect the actual bundled/configured components during the hands-on labs; do not assume every upstream component is deployed as a separate process or that kube-proxy/CNI choices are identical across distributions.

### Architecture vocabulary

| Component | Responsibility |
|---|---|
| API server | Kubernetes API front door; validates and serves API operations. |
| etcd | Persistent key-value store for cluster state. |
| Scheduler | Assigns unscheduled Pods to nodes. |
| Controllers | Reconcile observed state toward desired state. |
| kubelet | Node agent that manages assigned Pods. |
| CRI | Runtime API used by kubelet to communicate with a container runtime. |
| containerd | Container runtime managing image and container lifecycle. |
| Pod sandbox | Runtime-managed Pod environment that anchors shared Pod resources, including networking. |
| CNI | Plugin interface/ecosystem used to configure container network connectivity. |
| CoreDNS | Cluster DNS service commonly used for Service and Pod name resolution. |
| kube-proxy | Common Service datapath implementation; actual mode or replacement must be inspected. |

### Key networking distinction

A Pod is the Kubernetes scheduling/deployment unit and normally has one shared network namespace for its containers. Containers in the same Pod share the Pod IP and can communicate over localhost. Separate Pods normally have separate network namespaces and Pod IPs. The CNI implementation connects Pod networking to the cluster network. A Kubernetes Service provides a stable virtual access point for a changing set of backend endpoints; it is not the same thing as a Pod interface or a CNI plugin.

### First verification checklist (planned, not yet executed)

- [ ] Inspect Mac host CPU, RAM, and free disk.
- [ ] Inventory running VMware VMs and existing virtual networks.
- [ ] Confirm current K3s/CNPG environment remains untouched.
- [ ] Select a non-overlapping dedicated Kubernetes lab subnet.
- [ ] Choose VM sizing and supported K3s/Kubernetes version.
- [ ] Provision the two dedicated nodes from a clean Ubuntu baseline.
- [ ] Install K3s server and join the worker.
- [ ] Record actual runtime, CNI, Service proxy mode, Pod CIDR, and Service CIDR.
- [ ] Deploy a test Pod and inspect its namespace/interface/routes.
- [ ] Capture one verified Pod network flow.

### References

- Kubernetes concepts: https://kubernetes.io/docs/concepts/
- Kubernetes architecture: https://kubernetes.io/docs/concepts/architecture/
- Container runtimes and CRI: https://kubernetes.io/docs/setup/production-environment/container-runtimes/
- Pod networking: https://kubernetes.io/docs/concepts/services-networking/
- CNI project: https://www.cni.dev/
- K3s documentation: https://docs.k3s.io/
