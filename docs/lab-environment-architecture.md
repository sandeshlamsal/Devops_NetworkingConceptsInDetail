# Networking Lab Environment Architecture

> **Status: Proposed only — not deployed.** All VM names, sizes, networks, and topology in this document are design targets. Phase 0 must verify VMware networking and allocate addresses before implementation.

## 1. Design decision

Use a modular, reusable environment rather than building a separate permanent VM set for every topic.

- Keep two small Ubuntu guests as the permanent core: `net-client` and `net-server`.
- Add a router/firewall guest for routing, NAT, forwarding, and multi-subnet firewall exercises.
- Add a DNS guest when authoritative DNS, caching, forwarding, and zone configuration are studied.
- Add a proxy guest and backend web servers for forward/reverse proxy and load-balancing exercises.
- Use packet capture tools on the core guests and router; a separate capture VM is not initially required.
- Use the existing K3s cluster only during the Kubernetes networking phase, with change control and rollback. Do not use it as the network fault-injection environment.

This keeps the always-on footprint small while allowing realistic multi-host experiments.

## 2. Host and resource assumptions

The host is the existing Intel Mac running VMware Fusion. Prior lab inventory recorded approximately 32 GiB RAM and 12 logical CPUs; recheck these values during Phase 0 before assigning resources.

Proposed guest sizing (starting estimates, not measured requirements):

| Guest | vCPU | RAM | Disk | Lifecycle | Main purpose |
|---|---:|---:|---:|---|---|
| net-client | 1 | 1 GiB | 15 GiB | Persistent | Client tools and test traffic |
| net-server | 1 | 1 GiB | 15 GiB | Persistent | SSH, test services, web endpoints |
| net-router | 1 | 1 GiB | 12 GiB | On demand | Two-interface routing, NAT, firewall |
| net-dns | 1 | 1 GiB | 12 GiB | On demand | BIND9 authoritative/recursive DNS exercises |
| net-proxy | 1 | 1 GiB | 12 GiB | On demand | Squid and/or Nginx proxy exercises |
| web-backend-2 | 1 | 768 MiB–1 GiB | 10–12 GiB | On demand | Second backend for load balancing |

Do not keep every optional guest running. Start with net-client and net-server. Use snapshots before risky configuration changes and shut down optional guests when a phase is complete. Memory allocations can be reduced or increased based on observed guest usage.

## 3. Virtual network design

Create a dedicated VMware custom/host-only network for this lab after inspecting existing vmnet assignments. Do not assume a subnet is free. Avoid overlap with:

- the current Kubernetes lab network (previously recorded as 172.16.204.0/24);
- the user's home LAN;
- Tailscale routes;
- VMware default NAT/host-only networks; and
- any VPN or corporate routes active on the Mac.

Suggested logical segments (subnet values intentionally unassigned until Phase 0):

| Segment | Connected systems | Purpose |
|---|---|---|
| LAB-MGMT | Mac host + lab guests as required | SSH administration |
| LAB-A | net-client and one side of net-router | Client-side subnet |
| LAB-B | net-server and other side of net-router | Server-side subnet |
| LAB-SVC | optional DNS/proxy/backends | Service-specific tests if needed |

A simpler initial deployment may use one isolated host-only segment for both core VMs. Introduce LAB-A and LAB-B only when routing exercises begin. Keep management access available when experimenting with guest firewall rules.

### Conceptual topology

    Mac host (VMware Fusion)
       |
       +---- Isolated LAB-MGMT / initial core segment
       |       +---- net-client
       |       +---- net-server
       |
       +---- LAB-A ---- net-router ---- LAB-B
       |                    |
       |                    +---- optional net-dns
       |                    +---- optional net-proxy
       |                    +---- optional web-backend-1
       |                    +---- optional web-backend-2
       |
       +---- Existing K3s lab (separate environment; not joined to this lab)

The final topology, interface names, IP addresses, routes, gateway, and DNS settings must be captured from VMware and the guests during Phase 0. Do not copy example addresses into configuration before confirming they do not overlap.

## 4. Which environment to use for each topic

| Topic | Minimum guests | Optional additions | Exercises |
|---|---|---|---|
| OSI/TCP-IP, IPv4, CIDR, MAC, ARP | Client + Server | Router for multiple subnets | Inspect interfaces, neighbors, routes, MTU; calculate subnet ranges |
| SSH | Client + Server | — | Keys, known_hosts, ssh_config, authentication and server logs |
| Telnet | Client + Server | — | Demonstrate plaintext risk only in isolated lab; test TCP reachability |
| SCP/SFTP/rsync | Client + Server | — | Transfer, permissions, ownership, key-based authentication |
| TCP/UDP/ports/sockets | Client + Server | — | nc listeners, ss output, connection refused vs timeout |
| DNS basics | Client + Server | DNS VM | hosts file, resolver, dig, record lookup and failure cases |
| Authoritative DNS | Client + DNS | — | BIND9 zones, A/AAAA/CNAME/PTR, SOA, NS, TTL |
| Recursive DNS and caching | Client + DNS | — | Forwarders, cache, recursion policy, SERVFAIL and NXDOMAIN |
| Host firewall | Client + Server | Router for forwarding chain | UFW/nftables allow, reject, drop; inspect counters |
| Routing | Client + Router + Server | — | Two subnets, forwarding, static routes and return path |
| NAT | Client + Router + Server | — | SNAT, DNAT, masquerade and port forwarding |
| HTTP/HTTPS and TLS | Client + Server | DNS VM | curl, OpenSSL, local CA, SAN, expiry and SNI |
| Forward proxy | Client + Proxy + Server | DNS VM | Squid, proxy variables, authentication concepts, NO_PROXY |
| Reverse proxy | Client + Proxy + Server | Second backend | Nginx upstreams, host routing, headers and health checks |
| Load balancing | Client + Proxy + two backends | DNS VM | Round-robin, backend failure and health-check behavior |
| Packet analysis | Client + Server | Router | tcpdump captures, filters, PCAP analysis, TCP handshake and retransmits |
| VLAN/segmentation | Two or more virtual segments | Router | Segment isolation and inter-subnet policy; verify VMware support |
| Kubernetes networking | Existing K3s lab | Temporary diagnostic Pod | CNI, Pod/Service/DNS/Ingress flow, NetworkPolicy and node ports |

### Important protocol safety notes

- Telnet is not a secure remote administration protocol. Use it only in the isolated lab to understand legacy plaintext behavior or, where appropriate, as a basic TCP connection test. Prefer SSH for administration.
- Do not expose lab DNS, proxy, or test web services to the public Internet.
- Do not run broad scans or disruptive tests against networks you do not own or administer.
- Capture files can contain credentials, cookies, internal names, or other sensitive data. Sanitize before committing PCAPs or logs.

## 5. Suggested software by role

Install only when the corresponding phase begins; record package versions and commands in the phase notes.

| Role | Candidate software/tools |
|---|---|
| All Ubuntu guests | iproute2, iputils-ping, openssh-client, curl, wget, netcat-openbsd, dnsutils, traceroute/tracepath, tcpdump |
| net-server | openssh-server, nginx or a simple HTTP test service |
| net-router | iproute2, nftables; optionally UFW for comparison |
| net-dns | bind9, bind9-utils, dnsutils |
| net-proxy | squid and nginx (compare forward and reverse proxy roles) |
| Mac host | VMware Fusion, SSH client; Wireshark optionally for PCAP analysis |

Use nftables as the primary modern Linux packet-filtering implementation to understand, while learning UFW and iptables compatibility where relevant. Do not assume every Kubernetes component uses the same packet-filtering path.

## 6. Phase-by-phase provisioning strategy

### Stage A — Core pair (Phase 0–3)

1. Inspect VMware networks and available host resources.
2. Select a non-overlapping isolated network.
3. Create or clone two minimal Ubuntu VMs.
4. Name them net-client and net-server.
5. Record static/reserved addressing only after subnet selection.
6. Configure SSH from Mac to each guest and between guests.
7. Take clean baseline snapshots.
8. Run basic ping, route, neighbor, port, SSH, SCP, and DNS-client checks.

### Stage B — Router and segmentation (Phase 4–5)

1. Create net-router with two virtual NICs connected to LAB-A and LAB-B.
2. Connect net-client to LAB-A and net-server to LAB-B.
3. Record routes before enabling forwarding.
4. Enable IPv4 forwarding only for the exercise.
5. Configure explicit routes and test both directions.
6. Add firewall rules and NAT as separate experiments.
7. Verify each result with route inspection and packet captures.
8. Restore configuration and record rollback.

Do not lock yourself out: preserve a management interface/path that is not subject to the test firewall rules.

### Stage C — DNS services (Phase 3)

1. Create net-dns on the appropriate isolated segment.
2. Install BIND9.
3. Configure a lab-only DNS zone and client resolver.
4. Test successful and intentionally failed queries.
5. Test authoritative answers, recursion/forwarding only if configured, caching, reverse lookup, and TTL.
6. Save sanitized configuration and command output.

### Stage D — Proxy and web services (Phase 6)

1. Configure a simple HTTP backend on net-server.
2. Add net-proxy and configure Squid as a forward proxy.
3. Verify client requests through the proxy and compare direct access.
4. Configure Nginx as a reverse proxy to a backend.
5. Add a second backend only for load-balancing exercises.
6. Test backend failure, logs, headers, TLS termination, and recovery.

### Stage E — Packet analysis (Phase 7)

Use tcpdump on the client, server, and router to capture the same test flow from different points. Start with narrow filters and short captures. Analyze DNS, TCP connection setup, HTTP, TLS metadata, retransmissions, resets, and routing/NAT behavior. Keep sensitive captures out of Git unless carefully sanitized.

### Stage F — Kubernetes integration (Phase 8)

Use the existing K3s lab only after the standalone networking topics are understood. Start with read-only inspection and temporary diagnostic Pods. Document the actual K3s version, CNI configuration, routes, interfaces, and observed traffic path. Make no cluster-wide firewall, routing, CNI, or service changes without a separate test plan, baseline, and rollback.

## 7. Baseline and validation checklist

On each Ubuntu guest, collect and save:

    hostnamectl
    uname -a
    ip -br link
    ip -br address
    ip route
    ip rule
    ip neigh
    resolvectl status
    ss -tulpen
    sudo nft list ruleset
    sudo ufw status verbose

A command may be absent or not applicable. Record that fact. Also record VMware virtual network names, guest NIC-to-network mapping, MAC addresses, assigned IP addresses, DNS, gateway, and whether the Mac host can reach each guest.

## 8. Operational rules

- Start with only net-client and net-server.
- Add one optional VM only when the next lab requires it.
- Snapshot before configuration changes; capture baseline first.
- Make one change at a time and validate from both ends.
- Use time-bounded experiments and document exact cleanup.
- Keep the lab isolated; do not bridge it to the home or corporate network.
- Preserve Mac-to-guest management access during firewall/routing tests.
- Do not use the K3s cluster for destructive network experiments.
- Record actual facts separately from proposed design and production guidance.

## 9. Phase 0 exit criteria

Phase 0 is complete only when:

- VMware network inventory has been inspected.
- A non-overlapping isolated subnet has been selected and recorded.
- The core VM count and resource sizing have been confirmed against host capacity.
- net-client and net-server are reachable through the intended management path.
- Guest addressing, routes, DNS, interfaces, and MAC addresses are documented.
- Baseline snapshots and cleanup procedure exist.
- No changes have been made to the existing K3s lab.

**Next action:** perform Phase 0 inventory on the Mac and choose the isolated VMware network before creating or configuring guests.


## VMware NAT connectivity model (planned)

The proposed initial VM internet-access design is VMware NAT (`vmnet8`) using a dedicated private subnet that does not overlap the Mac's home LAN or existing VPN/Tailscale routes.

Observed host baseline:
- Mac home-LAN address: `192.168.1.76` on `en0`.
- Home router/default gateway: `192.168.1.254`.
- Home LAN: `192.168.1.0/24`.

Illustrative design only (not configured):
- VMware NAT subnet: `172.20.10.0/24`.
- Example VM address: `172.20.10.10/24`.
- Example VMware NAT gateway: `172.20.10.2`.

Expected outbound flow:

```text
VM private address
  -> VMware NAT gateway/service (vmnet8)
  -> Mac host network
  -> home router (192.168.1.254)
  -> Internet
```

VMware NAT translates the VM's source address/port for traffic leaving the virtual subnet and tracks the connection so replies can be returned to the originating VM. The home router may then perform its own NAT translation for internet access; this two-stage arrangement is commonly called double NAT. The home router does not normally need a route to the VM's private NAT subnet.

This is a design recommendation, not an implemented state. Before creating VMs, inspect VMware's existing network configuration, check for subnet overlap (including VPN/Tailscale routes), and record the actual NAT gateway and DHCP pool. See [VMware setup Q&A](../vmware-setup/README.md) for the detailed NAT packet walkthrough, NAT vs bridged vs host-only comparison, and guest verification commands.
