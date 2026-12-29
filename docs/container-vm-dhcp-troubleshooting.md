# Ubuntu VMware Guest: IPv4 DHCP Troubleshooting

**VM:** `netlab-container01` (VMware display name: `VMNet-Container01`)  
**Date tested:** 2026-12-29  
**OS:** Ubuntu Server 26.04.1 LTS  
**Kernel observed:** `7.0.0-30-generic`  
**Status:** IPv4 DHCP issue diagnosed and address acquisition verified; gateway, DNS, and external connectivity checks were not yet recorded.  
**Purpose:** Provision the dedicated disposable VM used for the Linux network-namespace lab without changing the existing router, DNS, or K3s/CNPG environments.

## 1. Symptom

After Ubuntu installation and first boot, the user could log in locally, but the VM had no IPv4 address. The interface had only an IPv6 link-local address.

Initial observations from the VM console:

- Hostname: `netlab-container01`.
- Interface: `enp0s18`.
- Interface state: `UP`.
- MAC address: `00:0c:29:09:70:09`.
- Driver: VMware-emulated Intel E1000 / `e1000`.
- IPv4 address: none.
- IPv6 link-local address was present.
- `systemd-networkd.service` was active (running).

The network device was detected and had carrier. This was not evidence of a missing VMware virtual NIC. The key issue was in the guest's Netplan configuration.

## 2. Relevant network concepts

### DHCP and the network layers

Dynamic Host Configuration Protocol (DHCP) automatically supplies IPv4 configuration such as an address, subnet mask/prefix, default gateway, and DNS server.

For IPv4, DHCP uses UDP:
- Client source: UDP port 68.
- Server destination: UDP port 67.
- Server source: UDP port 67.
- Client destination: UDP port 68.

DHCP operates at the application layer over UDP/IPv4. Before a client has an IPv4 address, its initial DHCP discovery is normally broadcast on the local link. The Ethernet frame and IPv4/UDP encapsulation carry the DHCP message across the virtual network.

A simplified initial exchange is:

1. DHCPDISCOVER: client looks for a DHCP server.
2. DHCPOFFER: server offers configuration.
3. DHCPREQUEST: client requests the offered configuration.
4. DHCPACK: server acknowledges the lease.

The VMware NAT network (`vmnet8`) provides DHCP for guests attached to that network. In this lab, the expected subnet is `172.16.204.0/24`, with VMware NAT gateway `172.16.204.2`.

### Why an UP interface can still have no IPv4 address

The interface's administrative/link state and its IP configuration are separate things. An Ethernet interface can be UP and have carrier while no DHCP client is configured to request an IPv4 lease. Starting `systemd-networkd` alone does not guarantee that a particular interface has DHCP enabled; the generated network configuration must request it.

### Netplan and systemd-networkd

Netplan is Ubuntu's network configuration layer. It reads YAML configuration from `/etc/netplan/` and generates backend configuration for a renderer such as `systemd-networkd`. Here, the active backend was `systemd-networkd`.

The relevant setting is:

```yaml
dhcp4: true
```

It instructs Netplan to configure IPv4 DHCP for that Ethernet interface.

## 3. Diagnostic evidence

### 3.1 Identify the actual interface

The guest did not use the commonly seen name `ens33`; its actual interface name was `enp0s18`. The Netplan configuration matched the VMware MAC address and set the interface name.

Commands used:

```bash
hostnamectl
ip -br link
ip -br addr
ip route
systemctl status systemd-networkd --no-pager -l
```

Observed facts:
- Hostname: `netlab-container01`.
- Interface: `enp0s18`.
- MAC: `00:0c:29:09:70:09`.
- Link state: UP.
- No IPv4 address before the fix.
- `systemd-networkd` was active.

### 3.2 Inspect Netplan

Commands:

```bash
ls -l /etc/netplan/
sudo cat /etc/netplan/*.yaml
sudo netplan get
networkctl status enp0s18 --no-pager
sudo journalctl -u systemd-networkd -n 40 --no-pager
```

The effective Netplan configuration initially contained the interface match and rename, but no `dhcp4: true` setting:

```yaml
network:
  version: 2
  ethernets:
    enp0s18:
      match:
        macaddress: "00:0c:29:09:70:09"
      set-name: "enp0s18"
```

The interface was shown by `networkctl` as `degraded (configuring)`, while the overall online state was shown as `online`. Logs showed link/carrier events and IPv6 link-local configuration. The absence of the IPv4 DHCP setting explained why the guest did not request an IPv4 lease.

## 4. Corrective change

The change was deliberately scoped to the new VM's existing interface. No VMware host network, router VM, DNS VM, firewall, or existing Kubernetes environment was changed.

### 4.1 Enable DHCP for the correct interface

Run inside the Ubuntu guest `netlab-container01`:

```bash
sudo netplan set network.ethernets.enp0s18.dhcp4=true
sudo netplan get
```

The effective configuration then showed:

```yaml
network:
  version: 2
  ethernets:
    enp0s18:
      match:
        macaddress: "00:0c:29:09:70:09"
      dhcp4: true
      set-name: "enp0s18"
```

### 4.2 Generate and apply

After checking the effective configuration:

```bash
sudo netplan generate
sudo netplan apply
```

- `netplan generate` validates the configuration and generates backend configuration.
- `netplan apply` applies the generated network configuration.

### 4.3 Verify the IPv4 lease

```bash
ip -4 -br addr show enp0s18
ip route
```

**Observed result after applying Netplan:**

```text
enp0s18    UP    172.16.204.145/24 metric 100
```

The DHCP fix successfully assigned `172.16.204.145/24` to `enp0s18`. This proves that the guest obtained an IPv4 address after DHCP was enabled.

The route table was requested in the same command block, but its result was not visible in the recorded screenshot. Therefore, the default route, DNS configuration, gateway reachability, and Internet connectivity are **not marked verified** in this document.

## 5. Packet-level view of the DHCP exchange

The DHCP exchange uses UDP ports 67 and 68; it does not use TCP. A packet capture can be used in a later verification pass to observe the actual exchange:

```bash
sudo tcpdump -ni enp0s18 -vvv 'udp and (port 67 or port 68)'
```

To trigger a fresh lease exchange for a controlled capture, use an approved DHCP client operation appropriate to the installed Ubuntu/networkd version. Do not stop or restart networking remotely without a recovery path. This packet capture was **not** recorded during the initial repair, so the four DHCP messages above describe the protocol flow, not a capture observed in this session.

## 6. Troubleshooting decision guide

| Observation | Interpretation / next check |
|---|---|
| Interface absent from `ip link` | Investigate virtual NIC presence, PCI/device detection, and driver. |
| Interface exists but is DOWN | Inspect link state and network configuration; do not assume DHCP is the cause. |
| Interface UP, carrier present, no IPv4 | Inspect Netplan for `dhcp4: true`; inspect networkd status/logs. |
| `dhcp4: true` present but no lease | Inspect DHCP client/networkd logs and capture UDP 67/68; then investigate VMware DHCP service and virtual-network attachment. |
| IPv4 lease present, no default route | Inspect DHCP-provided routes and Netplan/networkd route configuration. |
| Address and route present, name lookup fails | Inspect resolver configuration with `resolvectl status`; distinguish DNS failure from IP reachability. |
| Gateway responds but external IP fails | Investigate NAT/upstream path separately. |

Do not change VMware networking or restart services as the first response. Collect interface, Netplan, route, resolver, and service evidence first.

## 7. Current VM network facts and boundaries

| Item | Value / status |
|---|---|
| VMware VM | `VMNet-Container01` |
| Guest hostname | `netlab-container01` |
| Guest user | `netadmin` |
| Virtual NIC | One adapter, NAT on `vmnet8` |
| Guest interface | `enp0s18` |
| MAC address | `00:0c:29:09:70:09` |
| IPv4 address obtained | `172.16.204.145/24` |
| Expected vmnet8 subnet | `172.16.204.0/24` |
| Known VMware NAT gateway | `172.16.204.2` |
| Gateway reachability | Not yet verified in the recorded evidence |
| DNS resolution | Not yet verified in the recorded evidence |
| External IP connectivity | Not yet verified in the recorded evidence |

This VM is dedicated to the Linux network-namespace and container-foundations exercises. Keep it separate from `netlab-router01`, `netlab-dns01`, and the existing K3s/CNPG environment. Do not add a host-only adapter or alter those existing VMs as part of this DHCP repair.

## 8. Next verification

Before beginning the namespace exercise, verify the route and DNS settings from the guest:

```bash
echo "========== IPV4 ADDRESS =========="
ip -4 -br addr show enp0s18

echo
echo "========== ROUTES =========="
ip route

echo
echo "========== DNS =========="
resolvectl status enp0s18

echo
echo "========== VMWARE NAT GATEWAY =========="
ping -c 3 172.16.204.2

echo
echo "========== EXTERNAL IP REACHABILITY =========="
ping -c 3 1.1.1.1
```

Then test DNS separately, for example with `getent hosts example.com` if name resolution is configured. Record the actual outputs before changing this document's verification status.

## 9. Completion record

| Check | Status |
|---|---|
| Ubuntu installed and local login works | Verified |
| VMware virtual NIC detected | Verified |
| Correct interface name and MAC identified | Verified |
| Missing IPv4 DHCP setting identified | Verified |
| `dhcp4: true` added to Netplan | Verified |
| `netplan generate` completed without visible error | Verified |
| `netplan apply` completed without visible error | Verified |
| DHCP IPv4 address `172.16.204.145/24` obtained | Verified |
| Default gateway verified | Pending |
| DNS configuration and name resolution verified | Pending |
| External IP connectivity verified | Pending |
| SSH from Mac verified | Pending |
| Namespace lab executed | Pending |

**Evidence rule:** A command being issued is not the same as its result being verified. Keep the pending items open until their outputs have been captured.
