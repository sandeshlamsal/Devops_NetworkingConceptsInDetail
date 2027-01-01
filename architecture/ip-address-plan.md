# Enterprise Two-Data-Center Lab — IP Address Plan

**Status:** Proposed / not deployed  
**Baseline inspected:** 2027-01-01  
**Repository:** `sandeshlamsal/Devops_NetworkingConceptsInDetail`

## 1. Purpose and change safety

This document records the read-only VMware/macOS network inspection and proposes an address plan for the two-data-center lab. No VMware network, DHCP, NAT, VM adapter, guest IP, or firewall settings were changed during this inspection.

The existing management VM `netlab-mgmt01` must remain reachable while the new network is designed and staged.

## 2. Verified host network baseline

### Physical and VPN networks observed

| Network/interface | Observed address or route | Notes |
|---|---|---|
| macOS Wi-Fi `en0` | `192.168.1.76/24` | Physical LAN; default gateway `192.168.1.254` |
| Tailscale `utun4` | `100.70.107.122/32` | Route `100.64.0.0/10` via utun4; Tailscale IPv6 ULA also present |
| VMware `bridge101` | `172.16.204.1/24` | vmnet8 host-side interface |
| VMware `bridge100` | `172.16.249.1/24` | vmnet1 host-side interface |

The route table also showed Tailscale service routes including `100.100.100.100/32`, `100.127.71.73`, `12.12.12.12`, and `99.99.99.99` via utun4. Other utun interfaces were present but did not show IPv4 addresses in the captured `ifconfig` output. This is only a snapshot; VPN route policy can change.

### VMware host networks

Captured using `vmrun -T fusion listHostNetworks`:

| Index | Name | Type | DHCP | Subnet | Mask |
|---:|---|---|---|---|---|
| 0 | vmnet0 | bridged | false | empty | empty |
| 1 | vmnet1 | hostOnly | true | 172.16.249.0 | 255.255.255.0 |
| 8 | vmnet8 | nat | true | 172.16.204.0 | 255.255.255.0 |

### vmnet8 NAT network

- Subnet: `172.16.204.0/24`
- Host-side address: `172.16.204.1` on `bridge101`
- NAT gateway: `172.16.204.2`
- DHCP pool: `172.16.204.128–172.16.204.254`
- DHCP DNS: `172.16.204.2`
- DHCP router: `172.16.204.2`
- DHCP default lease: 1800 seconds; maximum lease: 7200 seconds
- NAT IPv6 disabled in the inspected `nat.conf`
- No incoming TCP or UDP port-forward rules were configured in the inspected `nat.conf`.
- VMware status reported DHCP and NAT services running, but the vmnet8 host-only virtual adapter disabled. The host bridge was nevertheless active and the management guest was reachable. Do not conflate the virtual-adapter status with the NAT service status.

### vmnet1 host-only network

- Subnet: `172.16.249.0/24`
- Host-side address: `172.16.249.1` on `bridge100`
- DHCP pool: `172.16.249.128–172.16.249.254`
- DHCP DNS: `172.16.249.1`
- DHCP default lease: 1800 seconds; maximum lease: 7200 seconds
- VMware status reported DHCP running and the host-only virtual adapter disabled. The host bridge was nevertheless active.

### Current management VM

| Property | Verified value |
|---|---|
| Hostname | `netlab-mgmt01` |
| User | `netadmin` |
| IPv4 | `172.16.204.148/24` |
| Network | vmnet8 NAT |
| Default gateway | `172.16.204.2` |
| Mac SSH alias | `netlab-mgmt01` |
| SSH alias test | Successful; hostname and user returned correctly |

The SSH test that invoked `sudo systemctl is-active ssh` without a TTY returned “sudo: A terminal is required to authenticate”. This is a non-interactive sudo limitation, not an SSH login failure.

## 3. Legacy DHCP reservations requiring review

The vmnet8 DHCP configuration still contains custom reservations from the deleted K3s lab:

| Legacy name | Reserved address |
|---|---|
| k3s-master | 172.16.204.133 |
| k3s-worker1 | 172.16.204.134 |
| k3s-worker2 | 172.16.204.135 |
| k3s-worker3 | 172.16.204.136 |
| k3s-server2 | 172.16.204.137 |
| k3s-server3 | 172.16.204.138 |
| k3s-api-lb | 172.16.204.140 |

These are stale configuration entries associated with the previous lab; their presence does not prove that the old VMs still exist. They are in the DHCP dynamic-pool range. Before removing them, back up the VMware network configuration, inspect current DHCP leases, and verify the management VM's lease/reservation situation. Do not edit VMware-generated configuration until a deliberate cleanup procedure is approved.

## 4. Proposed enterprise lab address space

### Candidate aggregate

Use `10.60.0.0/16` as the candidate private address aggregate for the new lab, subdivided into /24 segments. It does not overlap the IPv4 networks visible in the captured host routes (`192.168.1.0/24`, `172.16.204.0/24`, `172.16.249.0/24`, or Tailscale `100.64.0.0/10`).

**Approval remains pending:** the user must confirm whether any corporate VPN, work network, or other remote-access route not visible in this snapshot uses any part of `10.60.0.0/16`. Recheck active VPN routes before finalizing.

| Zone | Proposed subnet | Intended use |
|---|---|---|
| Management | `10.60.10.0/24` | Admin access, automation, monitoring and management services |
| DC-A infrastructure | `10.60.20.0/24` | Identity, DNS and site infrastructure |
| DC-A Kubernetes nodes | `10.60.30.0/24` | Kubernetes control-plane and worker VM/node interfaces |
| DC-A workloads | `10.60.31.0/24` | Dedicated workload/service-facing segment where applicable |
| DC-B infrastructure | `10.60.40.0/24` | Identity, DNS and site infrastructure |
| DC-B Kubernetes nodes | `10.60.50.0/24` | Kubernetes control-plane and worker VM/node interfaces |
| DC-B workloads | `10.60.51.0/24` | Dedicated workload/service-facing segment where applicable |
| Remote access | `10.60.240.0/24` | VPN/ZTNA client address pool; exact product and routing model TBD |
| Inter-site transit | `10.60.250.0/24` | DC-A to DC-B routed transit/VPN link |

All entries above are proposed only. No gateway, VLAN ID, DHCP pool, static assignment, or firewall rule is approved or configured yet.

Kubernetes Pod CIDRs and Service CIDRs must be planned separately and must not overlap the node, infrastructure, remote-access, inter-site, physical LAN, VMware, or VPN networks. Their exact values remain TBD pending CNI and cluster design.

## 5. Routing and security intent

- OPNsense is the planned site firewall/router for each data center.
- DC-A and DC-B remain separate routing and security domains.
- Inter-site connectivity will be routed through an explicit transit/VPN design; do not bridge the sites at Layer 2 by default.
- Inter-zone routing is deny-by-default, with only documented, necessary flows permitted.
- Management access must be authenticated and authorized; later integration should include directory users/groups, MFA, and group-based policy.
- Do not expose management dashboards directly to the physical LAN, NAT, or internet without an approved access-control design.
- Keep the existing management VM on vmnet8 during the initial build. Migration to the dedicated management segment is a later controlled change with rollback and reachability validation.

## 6. Important networking distinctions

- VM/node networks are ordinary Layer-2/Layer-3 networks for VM interfaces and routed infrastructure.
- Kubernetes Pod networking is provided by the selected CNI and uses its own Pod CIDR.
- Kubernetes Service addressing is a virtual cluster address range, not a directly attached VM subnet.
- Inter-site VPN tunnel addressing and underlay transport addressing are separate design concepts.
- TCP and UDP applications use transport ports; ICMP does not use TCP/UDP ports. Firewall policy must specify protocol and ports only where applicable.

## 7. Change log and verification

| Date | Scope | Change | Before | After | Verification / rollback |
|---|---|---|---|---|---|
| 2027-01-01 | macOS / VMware | Read-only inspection | Not recorded in this document | Verified baseline above | `ifconfig`, `netstat -rn -f inet`, `route -n get default`, `vmrun -T fusion listHostNetworks`, VMware DHCP/NAT config reads. No configuration changed; no rollback required. |

## 8. Next actions — not yet performed

1. Confirm whether corporate VPN/work networks use `10.60.0.0/16`.
2. Recheck active VPN route tables before approving the candidate aggregate.
3. Review and safely clean stale vmnet8 DHCP reservations, with backups and lease inspection.
4. Decide how VMware networks will map to isolated DC-A, DC-B, and management segments.
5. Finalize subnet, VLAN, gateway, DHCP, DNS, Pod CIDR, and Service CIDR assignments.
6. Approve the design before changing VMware networks or VM adapters.
