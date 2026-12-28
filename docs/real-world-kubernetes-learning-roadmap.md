# Real-World Container and Kubernetes Networking Roadmap

> **Purpose:** build the practical skills required to deploy, operate, troubleshoot, and secure real applications running in containers on Kubernetes. Networking is the foundation; the outcome is a production-like application platform, not a collection of disconnected command exercises.

> **Status:** roadmap approved; implementation is in progress. Only items explicitly marked verified have been demonstrated. Planned exercises are not evidence of implementation.

## 1. End goal

Build and operate a realistic application platform on a dedicated Kubernetes cluster:

- Browser-facing frontend and backend API.
- Database with persistent storage.
- Internal DNS and Kubernetes service discovery.
- External HTTP/HTTPS access through Ingress or Gateway.
- TLS certificates and secure application traffic.
- Container image build, scan, registry, and deployment workflow.
- Resource requests/limits, health probes, configuration, and secrets.
- NetworkPolicies and least-privilege workloads.
- Logs, metrics, troubleshooting runbooks, rolling updates, and rollback.

The learner should be able to explain the complete request path, prove it with commands and packet captures, diagnose failures at the correct layer, and apply a safe fix.

## 2. Learning path

Learn the Linux mechanism first, then the container abstraction, then Kubernetes orchestration:

1. Linux and VMware networking: interfaces, Ethernet, IP, routes, DNS, DHCP, NAT, firewall, TCP/UDP/ICMP, packet capture.
2. Linux network namespaces: isolation, veth pairs, bridges, routes, and namespace-specific packet flow.
3. Docker: bridge networks, embedded DNS, published ports, NAT, host networking, and container inspection.
4. Podman: rootful/rootless networking, Netavark, pasta, DNS, and port forwarding.
5. Kubernetes foundations: nodes, Pods, container runtime, CNI, Pod CIDRs, and node-to-node communication.
6. Kubernetes Services and DNS: ClusterIP, endpoints, service datapath, CoreDNS, and service discovery.
7. North-south traffic: Ingress/Gateway, LoadBalancer concepts, TLS, and external access.
8. Network security: NetworkPolicy, default-deny, DNS allowances, egress controls, and CNI enforcement.
9. Operations: packet capture, logs, metrics, probes, failure diagnosis, and recovery.
10. Production-style application capstone: deploy, expose, secure, monitor, update, and troubleshoot a multi-tier application.

## 3. Existing VMware lab — verified baseline

This describes the current hands-on environment, not the future Kubernetes cluster.

| Component | Current observed state |
|---|---|
| Host | Intel Mac, macOS 15.8.1, VMware Fusion 26.5.0 |
| VM1 | Ubuntu 26.04.1, hostname netlab-router01, user netadmin |
| VM1 NAT NIC | ens33, 172.16.204.141/24, default gateway 172.16.204.2 |
| VM1 private NIC | ens37, 172.16.249.2/24 |
| VM2 | Ubuntu 26.04.1, hostname netlab-dns01, user netadmin |
| VM2 NAT NIC | ens33, 172.16.204.144/24, default gateway 172.16.204.2 |
| VM2 private NIC | ens37, 172.16.249.10/24 |
| VMnet1 | Host-only segment 172.16.249.0/24; Mac host bridge 172.16.249.1 |
| VMnet8 | NAT segment 172.16.204.0/24; VMware NAT/DNS proxy 172.16.204.2 |
| Local DNS | CoreDNS 1.15.0 installed on VM2 and configured to bind 172.16.249.10:53 |
| Local zone | lab.home.arpa; verified router.lab.home.arpa -> 172.16.249.2 and dns.lab.home.arpa -> 172.16.249.10 |
| Reachability | VM1 and VM2 private addresses ping each other; Mac successfully queried local CoreDNS records |

### Current limitations — do not overstate completion

- CoreDNS was started manually in the foreground. A permanent systemd service is not yet verified.
- Local authoritative DNS answers were verified from the Mac.
- External forwarding returned an answer with EDNS disabled. EDNS behavior through the VMware DNS proxy showed anomalous responses and remains under investigation.
- Next DNS exercise: capture the CoreDNS upstream query and response on VM2 ens33.
- VM1 IP forwarding and NAT are not yet configured or verified.
- VM3/DHCP client exercises are planned, not implemented.
- No dedicated Kubernetes cluster is part of this current two-VM baseline.

Do not treat the current VMnet8 NAT segment as the future Pod CIDR or Service CIDR. Select those ranges only after inspecting VMware, home, VPN, and Tailscale routes.

## 4. Architecture strategy

### Stage A — finish current networking foundation

Keep VM1 and VM2 intact. Complete DNS packet capture and service lifecycle work before adding container workloads.

### Stage B — Linux namespace sandbox

Use existing Ubuntu guests for lightweight namespace exercises where practical. Create disposable namespaces and veth pairs; do not change host VMware interfaces or existing default routes.

### Stage C — Docker and Podman

Use a dedicated disposable Linux guest or clean snapshot. Keep container bridges isolated from existing VMware VMnet1/VMnet8 addressing. Do not install or alter Docker/Podman on the existing K3s/CNPG environment.

### Stage D — dedicated Kubernetes cluster

Create a separate, fresh two-node K3s cluster on VMnet1 or another explicitly selected private segment:

- k8s-control01: control-plane node.
- k8s-worker01: worker node.

Resource sizing must be decided after checking actual host memory and CPU. The Mac was previously inventoried with 32 GiB RAM; avoid running every optional VM simultaneously. Keep the existing K3s/CNPG cluster separate and unchanged.

Initially use the K3s default networking stack and inspect what is actually installed before changing anything. Do not assume CNI, kube-proxy mode, interface names, or CIDRs; record the deployed configuration.

### Conceptual application traffic path

    Browser / test client
        |
        | HTTPS (TCP 443)
        v
    Ingress controller / Gateway
        |
        | HTTP or HTTPS to backend Service
        v
    Frontend Pod
        |
        | HTTP API request to Service DNS name
        v
    Backend API Pod
        |
        | configured database TCP port
        v
    Database Service
        |
        v
    Database Pod + persistent volume

DNS resolution, routing, CNI forwarding, Service translation, firewall policy, and application listeners all participate in this path. Each hop will be inspected rather than treated as magic.

## 5. Hands-on lab exercise plan

Every exercise must include: objective, concept, OSI/TCP-IP layer, protocol and port explanation, topology, commands with execution host identified, expected output, actual observed output, packet-flow example, one controlled failure, troubleshooting, cleanup/rollback, limitations, and production guidance.

### Module 0 — finish and baseline the current lab

**0.1 CoreDNS upstream packet capture**
- Keep the current foreground CoreDNS process running on VM2.
- In a second VM2 session capture UDP port 53 on ens33 to/from 172.16.204.2.
- From the Mac query google.com through 172.16.249.10 with EDNS disabled.
- Correlate the client-to-CoreDNS query with the separately generated CoreDNS-to-upstream query and response.
- Explain DNS as application-layer traffic, UDP/53, ephemeral source port, and why forwarding is a new DNS exchange rather than IP routing.
- Investigate the EDNS anomaly without changing configuration until packet evidence is collected.

**0.2 CoreDNS service lifecycle**
- Create a least-privilege systemd unit after validating Corefile and zone file.
- Test start, stop, restart, enable-at-boot, logs, and failure recovery.
- Confirm binding only to the intended private address and no port conflict with systemd-resolved.
- Verify local authoritative answers and external forwarding after reboot.

**0.3 Client resolver integration**
- Configure a lab client to use the lab DNS server.
- Verify getent hosts, resolvectl, dig, and application-level name resolution.
- Test NXDOMAIN, timeout, incorrect record, TTL/cache behavior, and recovery.
- Keep DNS configuration reversible so SSH management remains available.

**0.4 Router forwarding and NAT**
- Verify current route tables and interface roles on VM1.
- Explain IPv4 forwarding as a Layer 3 function; it does not use TCP/UDP ports.
- Enable forwarding only for the exercise, then configure narrowly scoped forwarding/NAT rules with rollback.
- Capture traffic on both VM1 interfaces and compare source/destination addresses before and after NAT.
- Do not change VMware NAT service or the existing K3s network.

### Module 1 — Linux network namespaces and veth pairs

**1.1 Create isolated namespaces**
- Create ns-client and ns-server.
- Inspect namespace interfaces, routes, and loopback.
- Explain that a network namespace isolates interfaces, routes, sockets, and related network state.

**1.2 Connect namespaces with a veth pair**
- Create a veth pair, move one end into each namespace, assign addresses from a dedicated test range, and bring links up.
- Ping between namespaces and inspect neighbor/ARP resolution.
- Capture ICMP on veth interfaces. ICMP has no TCP/UDP port.

**1.3 Add a Linux bridge**
- Connect multiple namespace veth endpoints to a bridge.
- Compare same-subnet Layer 2 forwarding with routed communication.
- Inspect bridge membership, forwarding database, and ARP/neighbor tables.

**1.4 Controlled failures**
- Bring one veth down.
- Remove an address or route.
- Add a narrow firewall drop rule inside the namespace.
- Diagnose link-down, no-route, neighbor-resolution, and filtering symptoms separately.
- Restore baseline and delete test namespaces.

**Kubernetes connection:** a Pod has its own network namespace; veth devices commonly connect Pod namespaces to the node CNI datapath.

### Module 2 — Docker networking

**2.1 Container baseline**
- Install Docker Engine on a disposable guest.
- Run a small web container and inspect process, namespace, address, route, and listening socket.
- Explain image vs container and host vs container network namespaces.

**2.2 User-defined bridge network**
- Create a dedicated Docker bridge and attach two containers.
- Verify container-to-container reachability by name and IP.
- Inspect embedded DNS behavior and network configuration.

**2.3 Published ports**
- Publish a container port to a host port.
- Compare host listening sockets and NAT/firewall rules.
- Capture client-to-host and host-to-container traffic.
- Explain that -p hostPort:containerPort publishes a port; it is not the same as a Kubernetes Service.

**2.4 Network modes and failures**
- Compare bridge, host, and none modes.
- Test wrong container port, stopped listener, name-resolution failure, and network isolation.
- Inspect iptables/nftables rules without blindly flushing or replacing them.
- Remove test containers and networks.

**Kubernetes connection:** container network namespaces and veth plumbing are foundational to Pod networking; Docker bridge is not the Kubernetes CNI.

### Module 3 — Podman networking

**3.1 Rootful and rootless**
- Run equivalent workloads rootfully and rootlessly.
- Inspect user namespace and network behavior.
- Explain why rootless networking may use different forwarding components.

**3.2 Netavark, pasta, DNS, and ports**
- Inspect active network backend and available versions.
- Test container name resolution, outbound connectivity, and published ports.
- Compare Podman behavior with Docker without assuming implementation equivalence.

**3.3 Failure and cleanup**
- Break a port mapping or name lookup in a disposable network.
- Diagnose from host and container perspectives.
- Remove containers and networks.

**Kubernetes connection:** Podman helps explain OCI containers and local image workflows; Kubernetes nodes use a runtime such as containerd, not Docker Engine as the Kubernetes runtime by default.

### Module 4 — Kubernetes cluster and CNI foundations

**4.1 Build separate two-node K3s cluster**
- Create fresh control-plane and worker VMs on selected private VMware segment.
- Record node IPs, MACs, routes, DNS, kernel, K3s version, and firewall state.
- Install K3s with explicit token handling; never commit tokens.
- Join worker and verify node readiness.
- Preserve existing K3s/CNPG lab.

**4.2 Inspect node datapath**
- Identify container runtime, CNI configuration, Pod CIDR, Service CIDR, routes, bridge/VXLAN interfaces, and relevant firewall rules.
- Identify components actually present, such as Flannel, kube-proxy, and CoreDNS.
- Explain CNI responsibilities: allocate Pod IPs, connect Pod namespaces, and provide node-level connectivity.

**4.3 Pod-to-Pod traffic**
- Deploy test Pods on same node, then different nodes.
- Record Pod IPs and node placement.
- Test ICMP where permitted and TCP with a known listener.
- Capture packets inside Pod namespace and on node.
- For overlay networking, inspect outer node-to-node packets and inner Pod traffic; explain encapsulation and MTU.

**4.4 Failure scenarios**
- Wrong listener port.
- Pod not Ready.
- Pod scheduled to another node.
- Controlled CNI/route diagnosis using read-only inspection first.
- Avoid destructive CNI fault injection until disposable cluster rebuild is proven.

### Module 5 — Kubernetes Services and service discovery

**5.1 ClusterIP**
- Deploy backend Deployment and ClusterIP Service.
- Inspect selectors, EndpointSlices, and endpoints.
- Call Service from another Pod.
- Explain stable virtual IP vs changing Pod IP.

**5.2 Service DNS**
- Query service.namespace.svc.cluster.local.
- Inspect Pod resolv.conf, search domains, and CoreDNS configuration.
- Capture DNS requests and responses (normally UDP/53; TCP/53 can also be used).
- Compare Pod DNS with external lab CoreDNS zone.

**5.3 Service datapath**
- Inspect actual K3s service implementation and rules.
- Trace client Pod -> Service IP -> selected backend Pod.
- Compare Service virtual IP with real endpoint IP.
- Explain kube-proxy or deployed alternative based on evidence, not assumption.

**5.4 Failure scenarios**
- Incorrect selector/no endpoints.
- Wrong targetPort.
- DNS resolves but TCP connection fails.
- CoreDNS unavailable or blocked by NetworkPolicy.
- Distinguish NXDOMAIN, timeout, connection refused, and connection timeout.

### Module 6 — External application access: Ingress, Gateway, and TLS

**6.1 HTTP application**
- Deploy frontend and backend API.
- Test ClusterIP-only access first.
- Inspect HTTP methods, headers, status codes, and application logs.

**6.2 Ingress/Gateway**
- Install or inspect an ingress controller appropriate for the lab.
- Route a host name to frontend Service.
- Trace external client -> ingress listener -> Service -> Pod.
- Compare Ingress with NodePort and LoadBalancer concepts.

**6.3 TLS**
- Configure lab CA/certificate with correct SANs.
- Test trust, SNI, expiry, and HTTP-to-HTTPS behavior.
- Use curl and openssl s_client.
- Capture TLS handshake metadata without claiming encrypted application payload is readable.

**6.4 Failure scenarios**
- Wrong host rule.
- Missing Service endpoints.
- Wrong backend port.
- Certificate hostname mismatch or untrusted CA.
- Ingress reachable but backend unavailable.

### Module 7 — Kubernetes NetworkPolicy and workload security

**7.1 Policy behavior**
- Confirm selected CNI enforces NetworkPolicy before relying on policies.
- Deploy frontend, API, and database workloads.
- Apply default-deny ingress and egress policies in a dedicated namespace.
- Add only required frontend-to-API and API-to-database paths.

**7.2 DNS allowance**
- Demonstrate how egress policy can accidentally block DNS.
- Allow only required DNS path and verify name resolution.
- Capture DNS packets and correlate policy behavior.

**7.3 Verify least privilege**
- Test allowed and denied flows from each workload.
- Inspect policy selectors and Pod labels.
- Explain that NetworkPolicy is not a replacement for node firewalls, TLS, authentication, or application authorization.

**7.4 Cleanup and production guidance**
- Remove test policies or restore known baseline.
- Discuss policy rollout, observability, namespace boundaries, and staged enforcement.

### Module 8 — Real-world application capstone

Build a small multi-tier application using maintained images and source-controlled Kubernetes manifests:

- Frontend web application.
- Backend API.
- Database with persistent storage.
- ConfigMap and Kubernetes Secret (no secret values in Git).
- Readiness, liveness, and startup probes where appropriate.
- Resource requests and limits.
- ClusterIP Services and internal DNS.
- Ingress/Gateway with TLS.
- NetworkPolicies with explicit application flows.
- Centralized logs and basic metrics.

Exercises:
1. Build and tag an application image.
2. Run locally with Docker or Podman.
3. Push to a registry using secure credentials.
4. Deploy to Kubernetes using manifests; introduce Helm after the manifest workflow is understood.
5. Verify image pull, Pod readiness, Service endpoints, DNS, and ingress.
6. Perform rolling update and rollback.
7. Scale backend replicas and observe load distribution.
8. Simulate backend failure and confirm probes and recovery.
9. Break DNS, Service selectors, ports, TLS, and policy one at a time.
10. Diagnose incidents with kubectl, application logs, ip, ss, and tcpdump.
11. Document production-style runbook for deployment, verification, rollback, and incident response.

### Module 9 — Container and Kubernetes operations/security

Integrate with the repository security roadmap:
- Non-root containers, read-only filesystems, dropped capabilities, seccomp, and AppArmor where supported.
- Image scanning, SBOMs, image signing, digest pinning, and provenance.
- Registry authentication and least-privilege access.
- Kubernetes RBAC, service accounts, Secrets handling, Pod Security Standards, and admission policy.
- Runtime detection and audit evidence.
- Unexpected egress, exposed service, vulnerable image, and overprivileged workload scenarios.

## 6. Packet and protocol teaching standard

Every networking exercise must explain relevant protocol layer, transport, port behavior, packet fields, and packet flow.

Examples:
- **DNS:** application layer; usually UDP ephemeral source port -> destination port 53; response reverses tuple. DNS can also use TCP/53.
- **HTTP:** application layer over TCP (commonly 80) or TLS over TCP (commonly 443); explain TCP handshake before HTTP exchange.
- **ICMP ping:** network layer; Echo Request/Reply; no TCP or UDP ports.
- **Kubernetes overlay:** inner Pod packet may be encapsulated inside outer node-to-node packet (for example VXLAN over UDP/4789 when that is the configured implementation). Confirm actual CNI before documenting a port.
- **Service access:** explain original destination Service IP/port and selected backend endpoint IP/port based on observed datapath.

For every capture identify capture host, interface, direction, source/destination IP, protocol, ports where applicable, flags/type/code, and what the packet proves. A capture on one interface does not prove what happened on another.

## 7. Standard troubleshooting method

Use the same sequence for Linux, Docker, Podman, and Kubernetes:

1. Is the application process running?
2. Is it listening on expected address and port?
3. Does name resolution return expected address?
4. Is destination IP/port correct?
5. Does source have a route?
6. Can neighbor/next hop be resolved?
7. Is firewall or NetworkPolicy blocking flow?
8. Does packet leave source interface?
9. Does it arrive at destination interface?
10. Does destination send a reply, and can reply return?
11. Does application accept and process request?

Classify symptoms precisely:
- **NXDOMAIN:** DNS says name does not exist.
- **SERVFAIL:** DNS server could not complete query.
- **Timeout:** no response arrived within client deadline; investigate path and service.
- **Connection refused:** a TCP rejection/reset commonly indicates destination was reachable but no listener accepted that port, though firewalls can also actively reject.
- **Connection timed out:** handshake or request did not complete; investigate drops, routing, and service health.
- **HTTP 502/503:** proxy/gateway reached an upstream failure or unavailable backend; inspect controller and backend logs/endpoints.

## 8. Repository documentation requirements

Create separate Markdown labs under a clear directory, for example:

    labs/
      01-linux-networking/
      02-tcpdump/
      03-linux-network-namespaces/
      04-docker-networking/
      05-podman-networking/
      06-kubernetes-foundations/
      07-kubernetes-services-dns/
      08-ingress-tls/
      09-network-policy/
      10-real-world-application/

Maintain an index with status: **planned**, **in progress**, **implemented**, and **verified**. Do not mark a lab verified until actual commands and results are captured.

Each lab must contain:
1. Objective and Kubernetes/production relevance.
2. Concepts and protocol/OSI layer.
3. Topology, addresses, interfaces, ports, and prerequisites.
4. Exact commands and whether they run on Mac, VM, node, or Pod.
5. Command and output field explanations.
6. Expected result versus actual result.
7. Packet-flow diagram and concrete packet examples.
8. Controlled failure and diagnostic steps.
9. Cleanup and rollback.
10. Limitations and production guidance.

Never commit credentials, kubeconfigs, tokens, private keys, unredacted packet captures, or sensitive host/network details. Use sanitized examples and .gitignore rules.

## 9. Completion criteria

The overall learning goal is achieved when the learner can:
- Build and explain Linux namespace and container networking.
- Deploy Docker and Podman workloads and diagnose their network paths.
- Build a separate multi-node Kubernetes cluster and explain its actual CNI datapath.
- Trace Pod-to-Pod, Pod-to-Service, DNS, ingress, and external traffic.
- Secure application communication with NetworkPolicy and TLS.
- Deploy a multi-tier application with persistent storage, probes, and resource controls.
- Build, scan, publish, and deploy container images safely.
- Diagnose realistic failures with packet evidence and repeatable runbooks.
- Explain what was tested, what remains unknown, and how to recover safely.

## 10. Immediate next steps

1. Finish CoreDNS upstream packet capture and investigate EDNS behavior.
2. Make CoreDNS a verified systemd service and test reboot persistence.
3. Configure a lab client to use private DNS and validate local/external names.
4. Complete router forwarding/NAT only after preserving baseline and management access.
5. Start Module 1 with Linux namespaces and veth pairs.
6. Move to Docker, then Podman.
7. Build dedicated two-node K3s cluster only after container networking is understood.
8. Build application capstone and operational/security exercises.

**Working pace:** one small exercise at a time. Run one command block, inspect its output, explain it, record evidence, then proceed.
