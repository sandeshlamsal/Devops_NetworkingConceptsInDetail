# Linux Networking Fundamentals for Kubernetes & DevOps

A hands-on networking and DevSecOps lab to build practical Linux networking and security skills, then connect them to container, Kubernetes/K3s, software supply-chain, and operational security.

> **Lab status:** Planning / Phase 0. This roadmap describes intended work. A topic is not implemented until its lab, commands, observed output, and limitations are documented.

## Goals

- Understand host communication across local and routed networks.
- Troubleshoot connectivity from the Linux host, through firewalls and DNS, to applications.
- Practice SSH, Telnet, SCP, SFTP, curl, dig, nslookup, ip, ss, tcpdump, traceroute, nc, and firewall tools.
- Understand proxies, NAT, routing, ports, sockets, TLS, certificates, and packet flow.
- Map concepts to Kubernetes: nodes, Pods, Services, CoreDNS, kube-proxy/service routing, CNI, NetworkPolicy, Ingress, and control-plane communication.
- Practice container, image, registry, repository, CI/CD, Kubernetes workload, runtime, and supply-chain security.
- Work through realistic defensive scenarios: leaked secrets, vulnerable images, excessive permissions, untrusted artifacts, exposed services, and suspicious runtime behavior.
- Build a repeatable troubleshooting method with evidence from real tests.

## Lab principles

1. Learn by testing: include an explanation, topology or packet flow, commands, expected observations, and a hands-on exercise.
2. Evidence over assumptions: record actual commands and output. Separate expected results from observed results.
3. Safe by default: use only lab-owned VMs and networks. Do not scan or alter networks without authorization. Use narrowly scoped temporary firewall rules with rollback.
4. Separate facts from guidance: distinguish implemented and tested work from production recommendations and future ideas.
5. Kubernetes connection: explain why each concept matters to Kubernetes and include a Kubernetes exercise where appropriate.
6. Reproducibility: document prerequisites, setup, validation, cleanup, and limitations.

## Lab environment strategy

Use a **modular environment**, not a separate permanent VM set for every topic:

- **Permanent core:** two small Ubuntu VMs, `net-client` and `net-server`, for SSH, Telnet, SCP/SFTP, TCP/UDP, ports, basic DNS client tests, HTTP, and packet analysis.
- **On-demand router:** add `net-router` with two network interfaces for routing, forwarding, NAT, and multi-subnet firewall exercises.
- **On-demand DNS:** add `net-dns` for BIND9 authoritative DNS, recursion/forwarding, caching, and reverse lookups.
- **On-demand proxy:** add `net-proxy` for Squid forward proxy and Nginx reverse proxy; add a second backend only for load-balancing exercises.
- **Kubernetes integration:** use the existing K3s lab only for the later Kubernetes networking phase. Keep it separate from fault-injection experiments.

Proposed starting VM sizes are 1 vCPU, 1 GiB RAM, and 12–15 GiB disk per small Ubuntu guest. These are planning estimates, not deployed settings. Initially run only the core pair; start optional guests only when needed.

The existing Kubernetes lab uses VMware guests and a private 172.16.204.0/24 network. Reuse of those VMs or that network is not assumed. During Phase 0, inspect VMware networks and select a non-overlapping isolated network that does not conflict with the Kubernetes lab, home LAN, Tailscale, or VPN routes. Do not change the working Kubernetes lab while building this lab.

**Detailed design:** [Modular lab environment architecture](docs/lab-environment-architecture.md) — VM roles and resources, network segments, topic-to-topology mapping, provisioning stages, software, safety rules, and Phase 0 exit criteria.

**Security roadmap:** [Kubernetes, Container, and Supply-Chain Security Labs](security/README.md) — container hardening, image scanning and signing, SBOMs, Git/repository security, private registries, CI/CD, Kubernetes RBAC and workload hardening, admission policies, runtime detection, and real-world incident scenarios.

**Container learning path:** [From Linux Foundations to Kubernetes](docs/container-learning-path-linux-to-kubernetes.md) explains the progression from Linux namespaces and networking, through Podman/Docker, OCI, containerd, CRI and CNI, to Kubernetes Pods, Deployments, and production operations. It clearly separates verified direct-CRI experiments from planned Kubernetes-managed labs.

**Verified rootless Podman DNS lab:** [pasta DNS Forwarding and Address Mapping](docs/podman-rootless-pasta-dns-forwarding.md) documents the actual container-side and VM-side packet captures, DNS address mapping, pasta process arguments, protocol fields, troubleshooting, and Kubernetes relevance.

**VMware setup and rebuild:** [VMware Lab Setup](docs/vmware-setup/README.md) — host setup documentation and the current [VMware teardown log](docs/vmware-setup/teardown/README.md).

### Initial topology (conceptual)

    Mac host (VMware Fusion)
       |
       +---- Isolated lab management / core segment
       |       +---- net-client (Ubuntu)
       |       +---- net-server (Ubuntu)
       |
       +---- Optional LAB-A ---- net-router ---- LAB-B
       |                              |
       |                              +---- net-dns (optional)
       |                              +---- net-proxy (optional)
       |                              +---- backend servers (optional)
       |
       +---- Existing K3s lab (separate; later integration only)

IP addresses, interface names, gateway, DNS server, and VM sizing will be recorded after environment discovery. Do not assume example addresses are assigned.

## Learning roadmap

### Phase 0 — Inventory, design, and baseline

- [ ] Inspect VMware virtual networks and current VM inventory.
- [ ] Decide whether to reuse existing guests or create two dedicated Ubuntu guests.
- [ ] Design an isolated lab subnet and record addressing, gateway, DNS, and routing.
- [ ] Record host/guest OS versions, CPU, memory, disk, interfaces, and routes.
- [ ] Verify baseline reachability and document the initial topology.
- [ ] Create a safe reset and cleanup procedure.

**Deliverable:** baseline environment document and topology diagram.

### Phase 1 — Networking foundations

- [ ] Network models: Ethernet, IP, TCP, UDP, ICMP, and encapsulation.
- [ ] IPv4 addressing, subnet masks/CIDR, network and broadcast addresses.
- [ ] MAC addresses, ARP, and neighbor tables.
- [ ] Default gateways and routing tables.
- [ ] Ports, sockets, listeners, and ephemeral ports.
- [ ] MTU, fragmentation, and path MTU discovery.
- [ ] TCP handshake/teardown, retransmissions, UDP behavior, and ICMP.
- [ ] Read packet captures and correlate packets with application behavior.

**Core commands:** ip, ping, tracepath, traceroute, ss, ip neigh, tcpdump, nc.

**Kubernetes connection:** node addresses, Pod CIDRs, Service CIDRs, MTU/CNI issues, listening ports, and connectivity checks.

### Phase 2 — Remote access and file transfer

- [ ] SSH client/server, host keys, authentication, key pairs, agents, and client config.
- [ ] SSH troubleshooting: DNS, routing, port reachability, host-key mismatch, permissions, authentication, and server logs.
- [ ] SCP and SFTP file transfer; permissions and ownership.
- [ ] Telnet as a legacy plaintext protocol and basic TCP-port diagnostic.
- [ ] Compare Telnet with SSH; explain why Telnet must not be used for secure administration.
- [ ] Use nc for controlled TCP/UDP connectivity tests.

**Kubernetes connection:** SSH to nodes, remote administration, copying diagnostic artifacts, and distinguishing node access from Pod/Service access.

### Phase 3 — DNS and name resolution

- [ ] Resolver configuration: /etc/hosts, /etc/resolv.conf, NSS.
- [ ] DNS records: A, AAAA, CNAME, PTR, MX, TXT, and SRV.
- [ ] Recursive vs authoritative DNS, caching, TTL, and search domains.
- [ ] Query tools: dig, nslookup, and getent hosts.
- [ ] Troubleshoot NXDOMAIN, SERVFAIL, timeout, wrong records, and stale cache.
- [ ] Understand split-horizon DNS and service discovery.

**Kubernetes connection:** CoreDNS, Pod resolver configuration, Service DNS names, headless Services, search paths, and DNS failure diagnosis.

### Phase 4 — Firewalls and traffic control

- [ ] Host firewalls and packet-filtering concepts.
- [ ] UFW basics and underlying nftables/iptables concepts.
- [ ] Inbound vs outbound rules, stateful filtering, and allow/deny order.
- [ ] TCP/UDP ports, ICMP, loopback, interface and source/destination matching.
- [ ] Inspect rules and counters; test allowed and blocked traffic.
- [ ] Apply temporary rules with explicit rollback and recovery access.
- [ ] Understand cloud security groups and network ACLs conceptually.

**Kubernetes connection:** node firewall requirements, control-plane and kubelet ports, CNI traffic, NodePort, LoadBalancer, and NetworkPolicy. These mechanisms are not interchangeable with a host firewall.

### Phase 5 — Routing, NAT, and network segmentation

- [ ] Connected routes, static routes, route metrics, and policy routing.
- [ ] Forwarding between interfaces and Linux router behavior.
- [ ] SNAT, DNAT, masquerading, and port forwarding.
- [ ] VLAN and subnet segmentation concepts.
- [ ] Diagnose asymmetric routing and return-path failures.
- [ ] Capture packets on both sides of a router/NAT boundary.

**Kubernetes connection:** Pod-to-Pod routing, egress, Service virtual IPs, NodePort, external traffic, and CNI datapaths.

### Phase 6 — HTTP, TLS, certificates, and proxies

- [ ] HTTP request/response, methods, headers, and status codes.
- [ ] TLS handshake, trust chains, CA certificates, SAN, expiry, and SNI.
- [ ] Inspect endpoints with curl and openssl s_client.
- [ ] Forward proxy vs reverse proxy; explicit vs transparent proxy.
- [ ] Environment proxy variables and NO_PROXY.
- [ ] Reverse proxy routing, virtual hosts, and load balancing.
- [ ] Diagnose certificate, proxy, DNS, and upstream connection errors.

**Kubernetes connection:** Ingress controllers, Gateway API concepts, service meshes, image-pull proxies, API server TLS, and application-to-service traffic.

### Phase 7 — Packet analysis and troubleshooting workflow

- [ ] Capture traffic with tcpdump; read PCAPs with Wireshark where useful.
- [ ] Filter by interface, host, port, protocol, and direction.
- [ ] Follow a connection across client, server, and router.
- [ ] Identify DNS failures, refused connections, timeouts, resets, retransmits, and MTU symptoms.
- [ ] Build a layered troubleshooting checklist: application → DNS → socket/port → host firewall → route → network path → destination.
- [ ] Practice fault injection in the isolated lab and restore the baseline.

**Kubernetes connection:** debug from Pod, node, Service, CoreDNS, ingress, and external endpoint layers; use kubectl exec, kubectl run, kubectl get, kubectl describe, and logs as appropriate.

### Phase 8 — Kubernetes networking deep dive

- [ ] Kubernetes network model and Pod networking requirements.
- [ ] CNI responsibilities and plugin architecture.
- [ ] Pod-to-Pod communication on same and different nodes.
- [ ] ClusterIP, NodePort, LoadBalancer, ExternalName, and headless Services.
- [ ] Service endpoint selection and datapath implementation.
- [ ] kube-proxy modes and alternatives at a conceptual/practical level.
- [ ] CoreDNS and service discovery.
- [ ] Ingress and Gateway API traffic flow.
- [ ] NetworkPolicy semantics and CNI enforcement.
- [ ] K3s-specific networking components and configuration.
- [ ] Troubleshoot API server, kubelet, node, Pod, Service, DNS, and ingress paths.

**Deliverable:** documented packet-flow and troubleshooting guide using the separate Kubernetes lab where practical.

### Phase 9 — Integrated networking scenarios and operational runbooks

- [ ] SSH works by IP but not hostname.
- [ ] DNS resolves but application port is unreachable.
- [ ] Connection refused vs connection timeout.
- [ ] Firewall silently drops traffic.
- [ ] Wrong route or missing return route.
- [ ] Proxy works for one destination but fails for another.
- [ ] TLS certificate mismatch or expired certificate.
- [ ] Pod can reach an IP but cannot resolve a Service name.
- [ ] Pod-to-Pod works on one node but fails across nodes.
- [ ] Service has no usable endpoints.
- [ ] Ingress reaches controller but not backend.
- [ ] MTU-related intermittent connectivity.

**Deliverable:** reusable troubleshooting runbooks with symptoms, diagnostic commands, evidence, root cause, fix, verification, and rollback.

### Phase 10 — Container, Kubernetes, and supply-chain security

The detailed security roadmap is maintained in [security/README.md](security/README.md). Planned modules:

- [ ] Linux and container isolation: namespaces, cgroups, capabilities, rootless containers, seccomp, AppArmor/SELinux.
- [ ] Dockerfile and image hardening: minimal images, non-root users, read-only filesystems, build secrets, and layer inspection.
- [ ] Image vulnerability scanning, CVE triage, SBOM generation, and remediation verification.
- [ ] Git/repository security: secret scanning, dependency scanning, signed commits, branch protection, and token hygiene.
- [ ] Private registries: TLS, authentication, authorization, image digests, signing, and verification.
- [ ] CI/CD and supply-chain security: build provenance, SBOM artifacts, least-privilege runners, and security gates.
- [ ] Kubernetes RBAC, service-account identity, Pod Security Standards, Secrets, audit logs, and API access.
- [ ] Workload hardening, NetworkPolicy, admission control, and policy-as-code with Kyverno or Gatekeeper.
- [ ] Runtime detection with Falco or equivalent, investigation, containment, and recovery.
- [ ] Real-world defensive scenarios: leaked secrets, vulnerable images, overprivileged Pods, untrusted images, unexpected egress, and exposed dashboards.

**Safety boundary:** use isolated, disposable security targets. Do not run destructive tests on the existing K3s HA lab or systems you do not own/administer. Record detection, remediation, verification, cleanup, and limitations for every scenario.

## Standard format for every lab

Each topic should use this structure:

1. **Objective** — what the exercise teaches.
2. **Concept** — concise explanation and relevant protocol/OSI layer.
3. **Why it matters for Kubernetes** — concrete operational connection.
4. **Topology and prerequisites** — hosts, interfaces, addresses, ports, packages.
5. **Implementation** — exact commands, with host context clearly labeled.
6. **Validation** — expected result and actual observed output.
7. **Failure exercise** — introduce one controlled fault.
8. **Troubleshooting** — commands and interpretation.
9. **Cleanup / rollback** — restore the original state.
10. **Findings and limitations** — what was proven and what was not tested.
11. **Production guidance** — clearly separated from lab implementation.

Never publish private keys, passwords, tokens, sensitive host data, or unredacted captures containing credentials.

## Proposed repository structure

    .
    ├── README.md
    ├── docs/
    │   ├── lab-environment-architecture.md
    │   ├── environment-inventory.md
    │   ├── networking-fundamentals.md
    │   ├── kubernetes-networking-map.md
    │   └── troubleshooting-methodology.md
    ├── phases/
    │   ├── phase-00-lab-baseline/
    │   ├── phase-01-networking-foundations/
    │   ├── phase-02-ssh-telnet-scp-sftp/
    │   ├── phase-03-dns/
    │   ├── phase-04-firewalls/
    │   ├── phase-05-routing-nat-segmentation/
    │   ├── phase-06-http-tls-proxies/
    │   ├── phase-07-packet-analysis/
    │   ├── phase-08-kubernetes-networking/
    │   └── phase-09-integrated-troubleshooting/
    ├── scripts/
    │   ├── diagnostics/
    │   └── setup/
    ├── diagrams/
    └── runbooks/

Create phase files as work begins. This tree is proposed organization, not evidence that phases are complete.

## Initial diagnostic command reference

Run on a lab Ubuntu guest and save the output in the Phase 0 inventory:

    hostnamectl
    uname -a
    ip -br address
    ip route
    ip neigh
    resolvectl status
    ss -tulpen
    sudo ufw status verbose

Some commands may not be installed or applicable on every Ubuntu image. Record that fact rather than silently substituting results.

## Definition of done

- Each roadmap topic has an explanation and a reproducible hands-on exercise.
- Commands and outputs are captured with host context and date.
- At least one controlled failure and recovery are demonstrated for major topics.
- Kubernetes relationships are explained with packet flow and practical diagnostics.
- Runbooks distinguish DNS, routing, firewall, transport, TLS, proxy, and application-layer failures.
- Lab facts, untested assumptions, limitations, and production guidance remain clearly separated.

## Working agreement for future lab sessions

Proceed one phase and one test at a time. Before making network changes, capture the baseline and prepare rollback steps. After each successful test, update the relevant Markdown file with exact commands, actual results, interpretation, and cleanup. Do not mark a phase complete until its evidence is documented.


## Real-world container and Kubernetes learning path

The end goal is to deploy, operate, troubleshoot, and secure real applications running in containers on Kubernetes. The learning sequence is Linux networking -> network namespaces -> Docker -> Podman -> Kubernetes networking -> production-style application delivery.

**[Real-World Container and Kubernetes Networking Roadmap](docs/real-world-kubernetes-learning-roadmap.md)** includes:
- The verified current VMware/CoreDNS baseline and items that remain incomplete.
- A staged architecture that keeps the existing K3s/CNPG environment separate.
- Hands-on modules for Linux namespaces, Docker, Podman, a dedicated two-node K3s cluster, CNI, Services, CoreDNS, Ingress/Gateway, TLS, and NetworkPolicy.
- A multi-tier application capstone with frontend, API, database, persistent storage, image workflow, observability, and rollback.
- Packet-level teaching requirements, failure scenarios, troubleshooting, cleanup, and production guidance.

The roadmap is a plan, not a claim that all exercises or infrastructure have already been implemented. Each lab must be marked planned, in progress, implemented, or verified based on recorded evidence.

## Kubernetes engineering lab roadmap

The next learning phase is Kubernetes-first: container foundations, a dedicated two-node K3s cluster, Kubernetes networking, application delivery, storage, security, observability, GitOps, and a production-style capstone.

**[Kubernetes Engineering Lab Roadmap](docs/kubernetes-engineering-lab-roadmap.md)** contains the ordered K8s-01 through K8s-63 curriculum, proposed isolated infrastructure, safety requirements, evidence/status definitions, and the first architecture study. The existing router, CoreDNS, and K3s/CNPG environments are to remain undisturbed.

The new roadmap is a plan. K8s-01 is an architecture study in progress; no new cluster deployment is claimed until it is built and verified.

**Dedicated namespace-lab VM:** [Ubuntu VMware Guest IPv4 DHCP Troubleshooting](docs/container-vm-dhcp-troubleshooting.md) records the actual first-boot IPv4 issue, Netplan DHCP correction, observed lease, and remaining connectivity checks. The dedicated VM is provisioned. The original `blue`/`green` namespace topology, veth connection, addressing, routes, bidirectional ICMP/ARP tests, packet capture, PCAP decoding, and cleanup are verified. See the execution record in the namespace lab document.


**Verified Linux bridge/veth/router lab:** [Linux Bridge, veth, Network Namespaces, and Routing](docs/linux-bridge-veth-routing-lab.md) documents the current four-namespace, two-subnet exercise, including Layer 2 bridge switching, Layer 3 routing, ARP, FDB learning, tcpdump evidence, counters, and host-network safety. The topology remains configured; cleanup has not been performed.
