# Planned Enterprise Two-Data-Center Lab Architecture

> **Status:** Planned design / reference architecture — not yet deployed.  
> **Last updated:** 2027-01-01  
> **Implementation platform:** Intel Mac, VMware Fusion, Ubuntu Server VMs.  
> **Management approach:** Hybrid (central dashboard and automation UI plus native product GUIs).

This document is the design reference for the new enterprise lab. It deliberately separates the **verified current state** from the **planned target state**. Do not treat proposed networks, devices, links, or services as already configured.

## 1. Design goals

- Model two independently segmented sites: Data Center A (DC-A) and Data Center B (DC-B).
- Keep a central management plane for infrastructure inventory, automation, and operational access.
- Use open-source software and open standards where practical.
- Enforce explicit routing and firewall policy between management, infrastructure, workload, and remote-access zones.
- Provide a foundation for identity integration, MFA, group-based authorization, Kubernetes, monitoring, and disaster-recovery exercises.
- Operate within the host's 32 GiB RAM and 12 logical CPUs by starting only the VMs needed for each lab.

## 2. Planned logical architecture

The following diagram is a **target logical topology**, not a VMware network configuration or a record of deployed services.

```mermaid
flowchart TB
    ADMIN["Administrator workstation<br/>Intel MacBook"]
    INTERNET["External networks / Internet<br/>simulated through VMware NAT initially"]

    subgraph MGMT["Central management plane"]
        MGMTVM["netlab-mgmt01<br/>SSH / Git / Ansible / OpenTofu"]
        PORTAL["Planned web interfaces<br/>Homepage + Semaphore UI"]
        IDP["Planned identity services<br/>AD integration / MFA / groups"]
        OBS["Planned observability<br/>metrics / logs / alerts"]
    end

    subgraph DCA["Data Center A — isolated site"]
        FW_A["OPNsense DC-A<br/>routing + policy enforcement"]
        A_INFRA["DC-A infrastructure segment<br/>DNS / directory / shared services"]
        A_K8S["DC-A Kubernetes segment<br/>control plane + workers"]
        A_APP["DC-A application/workload segment"]
        FW_A --- A_INFRA
        FW_A --- A_K8S
        FW_A --- A_APP
    end

    subgraph DCB["Data Center B — isolated site"]
        FW_B["OPNsense DC-B<br/>routing + policy enforcement"]
        B_INFRA["DC-B infrastructure segment"]
        B_K8S["DC-B Kubernetes segment"]
        B_APP["DC-B application/workload segment"]
        FW_B --- B_INFRA
        FW_B --- B_K8S
        FW_B --- B_APP
    end

    ADMIN -->|"SSH / HTTPS administration"| MGMTVM
    ADMIN -->|"Browser"| PORTAL
    INTERNET -->|"NAT / controlled egress"| FW_A
    MGMTVM -->|"Management access<br/>approved ports only"| FW_A
    MGMTVM -->|"Management access<br/>approved ports only"| FW_B
    FW_A <-->|"Planned site-to-site tunnel<br/>or routed inter-site link"| FW_B
    IDP -.->|"Identity / policy integration"| MGMTVM
    IDP -.->|"Authentication / group policy"| A_INFRA
    IDP -.->|"Authentication / group policy"| B_INFRA
    OBS -.->|"Telemetry"| A_INFRA
    OBS -.->|"Telemetry"| B_INFRA
```

### Diagram interpretation

- The Mac is the administrator workstation, not a data-center workload.
- `netlab-mgmt01` is the initial management host. It is not currently connected to dedicated DC-A/DC-B networks.
- Each site has its own firewall boundary. Inter-site traffic must pass through an explicitly designed connection and policy.
- Infrastructure, Kubernetes, and application networks are separate logical security zones. They may be implemented as separate VMware networks, VLANs, or routed interfaces depending on the final design.
- Homepage is a landing page; it is not an identity provider or a security boundary.
- Identity and observability components are planned integrations, not installed services.

## 3. Planned network-zone model

Exact CIDRs, VLAN IDs, gateway addresses, and DHCP scopes are **intentionally TBD** until the VMware virtual-network design is reviewed and approved.

| Zone | Scope | Intended use | Default policy intent |
|---|---|---|---|
| Host / hypervisor | Mac and VMware host networks | Hypervisor administration and VM connectivity | Do not expose guest management services unnecessarily |
| Management | Central management services | SSH, automation, inventory, approved web administration | Initiate only approved administrative flows |
| DC-A infrastructure | Site A shared services | DNS, directory, time, infrastructure services | Permit only required service flows |
| DC-A Kubernetes | Site A cluster nodes | Kubernetes control plane and node traffic | Explicit cluster and management rules |
| DC-A workloads | Site A applications | Application-to-application traffic | Deny by default; allow documented dependencies |
| DC-B infrastructure | Site B shared services | Site B shared services | Explicit site-local policy |
| DC-B Kubernetes | Site B cluster nodes | Kubernetes control plane and node traffic | Explicit cluster and management rules |
| DC-B workloads | Site B applications | Application traffic | Deny by default; allow documented dependencies |
| Inter-site transit | Between DC-A and DC-B firewalls | Routed connectivity or site-to-site VPN | Only approved prefixes and ports |
| Remote access | Remote administrators/workforce | Authenticated access to permitted services | Identity-aware access; MFA and group policy target |

### Addressing rules

1. Select non-overlapping private IPv4 ranges for the lab zones.
2. Avoid overlap with the Mac's active LAN, VMware vmnet8 NAT, VPN routes, and any connected home/corporate networks.
3. Reserve predictable ranges for gateways, infrastructure services, VM nodes, and DHCP pools.
4. Document both forward and reverse DNS plans.
5. Do not hard-code proposed addresses in automation until the IP plan is approved.
6. Record every later subnet, adapter, route, DHCP, DNS, or firewall change in the VM/network change register.

## 4. Current verified state versus planned state

### Verified now

| Component | Verified state |
|---|---|
| Hypervisor | VMware Fusion 26.5.0 on Intel Mac |
| Management VM | `netlab-mgmt01` running Ubuntu Server 26.04.1 LTS |
| Guest CPU | 2 vCPU reported by guest |
| Guest memory | 3.3 GiB usable reported by guest; Fusion assignment still needs GUI confirmation |
| Virtual disk | 50 GB virtual disk |
| Root filesystem | 47 GB ext4, expanded to use the LVM free space |
| Guest network | `ens33`, DHCP address `172.16.204.148/24` at last verification |
| Default gateway | `172.16.204.2` |
| Firewall | UFW active; incoming denied by default; SSH allowed |
| SSH | Key-based login verified; password and keyboard-interactive authentication disabled; root login disabled |
| Mac SSH alias | `ssh netlab-mgmt01` works using a client-side alias |
| Basic tools | Git, curl, wget, jq installed |
| Automation / portal tools | Ansible, OpenTofu, Homepage, Semaphore UI not yet installed |

The `172.16.204.148` address is the observed VMware NAT DHCP address, **not** an approved permanent management subnet or static assignment.

### Planned, not yet deployed

- Dedicated management network and stable addressing.
- DC-A and DC-B VMware network segments.
- OPNsense firewall VMs and firewall policies.
- Inter-site routed link or site-to-site VPN.
- Internal DNS architecture and records.
- AD-compatible identity integration, MFA, and group-based access.
- Ansible and OpenTofu automation.
- Homepage and Semaphore UI.
- Kubernetes clusters in either site.
- Monitoring, logging, backup, and recovery services.

## 5. Planned traffic flows and security boundaries

### Administrator to management VM

1. Administrator initiates SSH from the Mac.
2. The current lab uses VMware NAT reachability to `172.16.204.148`.
3. SSH server authenticates the dedicated Ed25519 public key.
4. Server policy denies password, keyboard-interactive, and root SSH login.
5. Future design: restrict management access to a dedicated management subnet or authenticated remote-access path.

### Management plane to a data-center node

1. Automation controller selects an inventory target.
2. Traffic originates from the management zone.
3. Site firewall evaluates source, destination, protocol, port, and connection state.
4. Only documented management protocols are permitted.
5. Target authenticates the automation identity and applies least-privilege authorization.
6. Execution result and configuration change are retained for audit.

### DC-A to DC-B

1. A source workload or service sends traffic to a destination in the remote site's approved prefix.
2. DC-A firewall evaluates the inter-site policy.
3. Traffic crosses the planned routed transit or VPN.
4. DC-B firewall independently evaluates the inbound policy.
5. Return traffic follows the defined routing and stateful firewall behavior.
6. Validation must include both allowed and denied flows, route inspection, and failure behavior.

### Protocol documentation requirement

For each implemented flow, record the OSI layer, protocol, transport, source/destination addresses, TCP/UDP ports where applicable, and relevant packet fields. ICMP does not use TCP or UDP ports. Include packet captures or command output where useful.

## 6. Management platform responsibilities

| Component | Planned responsibility | Important boundary |
|---|---|---|
| Git | Versioned source of truth for documentation and automation | Never commit secrets or private keys |
| OpenTofu | Declarative provisioning where a supported provider exists | Verify VMware Fusion/provider capabilities before relying on automation |
| Ansible | Guest OS and service configuration | Use scoped credentials and least privilege |
| Semaphore UI | Browser-based Ansible job execution | Restrict access; protect credentials |
| Homepage | Unified service landing page | Not SSO, IAM, or authorization |
| OPNsense | Site routing, firewalling, VPN, segmentation | Each site has independently reviewed policy |
| Identity provider / AD integration | User/group identity and authentication | MFA and group authorization must be explicitly validated |
| Monitoring/logging | Health, telemetry, event and audit visibility | Define retention and protect sensitive logs |

## 7. Implementation sequence and gates

| Phase | Work | Exit criteria |
|---|---|---|
| 0 — Management VM foundation | OS, storage, SSH, host firewall, inventory | Existing management VM baseline is documented and access verified |
| 1 — VMware network design | Inspect existing vmnet networks; define zones, subnets, adapters | Approved network diagram and IP plan; no overlap |
| 2 — Firewall foundation | Deploy OPNsense site firewalls and configure interfaces | Interface, routing, NAT, and allow/deny tests pass |
| 3 — DNS and time | Define internal zones, forwarding, reverse lookup, NTP | Name resolution and time synchronization validated from intended zones |
| 4 — Automation | Git, Ansible, OpenTofu/provider evaluation | Reproducible test run and documented state handling |
| 5 — Management UI | Semaphore UI and Homepage | Browser access restricted and tested; automation job succeeds |
| 6 — DC-A/DC-B services | Site infrastructure and inter-site connectivity | Site isolation, approved flows, and failure tests pass |
| 7 — Identity and remote access | AD/group integration, MFA, remote-access policies | Positive and negative authorization tests pass |
| 8 — Kubernetes | Build site clusters and workload networks | Cluster, CNI, DNS, ingress, and workload tests pass |
| 9 — Operations | Monitoring, logging, backup, restore, runbooks | Recovery exercise and evidence review pass |

Do not start a later phase merely because packages installed. Require the phase exit criteria to pass.

## 8. Validation checklist

- [ ] Confirm actual CPU, RAM, disk, firmware, and NIC allocation in VMware Fusion.
- [ ] Inventory current VMware vmnet networks and host routes.
- [ ] Check proposed subnets for overlap with host, NAT, VPN, and other networks.
- [ ] Approve management, DC-A, DC-B, workload, and transit CIDRs.
- [ ] Document each VM's NIC-to-network mapping.
- [ ] Validate gateway reachability and route selection.
- [ ] Validate firewall allow and deny cases.
- [ ] Validate segmentation from each source zone.
- [ ] Validate DNS forward and reverse lookups.
- [ ] Validate inter-site route and tunnel behavior.
- [ ] Validate identity, MFA, and group-based authorization.
- [ ] Validate automation execution and audit evidence.
- [ ] Validate service recovery after VM or link restart.

For every validation, record ID, date, target, exact commands or GUI steps, expected output, actual output, PASS/FAIL, evidence, limitations, and recovery procedure.

## 9. Change-control requirements

Every change to VM hardware or guest/network configuration must be recorded with:

- Date and time.
- VM/hostname and affected interface or service.
- Setting changed.
- Before and after values.
- Reason and approval/context.
- Exact VMware UI steps or commands.
- Verification output.
- Reboot/service restart requirement.
- Rollback or recovery steps.

This includes CPU, RAM, virtual disk, partitions, LVM, filesystems, swap, NICs, IP addresses, routes, DNS, firewall rules, runtime settings, and OS configuration.

Maintain a verified current-state baseline separately from the planned target design. Never silently replace historical values.

## 10. Known lab limitations

- A two-site topology running on one physical Mac is a logical/site simulation, not two physically independent data centers.
- VMware virtual networks and OPNsense VMs can demonstrate segmentation, routing, NAT, and VPN behavior, but do not reproduce physical switch redundancy, carrier diversity, or real geographic failure domains.
- AD, MFA, ZTNA, and commercial enterprise features must be described according to the exact implementation used. A local substitute or simulation must not be labelled as a full commercial equivalent.
- VMware Fusion automation capabilities must be tested; do not assume vSphere provider support maps directly to Fusion.
- Host memory and CPU are constrained. Use staged VM startup and record resource assignments.

## 11. Immediate next step

Before creating additional networks or changing the management VM, inspect VMware Fusion:

1. Confirm the management VM's assigned CPU and RAM.
2. Confirm virtual disk capacity and firmware.
3. Inspect existing vmnet8 and vmnet1 configuration.
4. Record current host routes and address ranges.
5. Draft and approve the IP plan.
6. Only then create the additional virtual networks and firewall VMs.

**This file is a planned architecture reference. Update it as decisions are approved and implementation evidence becomes available.**
