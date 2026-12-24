# VMware VMnet8 NAT Internet Connectivity Test

**Test date:** 2026-12-24  
**Host:** Intel Mac, macOS 15.8.1  
**VMware Fusion:** 26.5.0 (build 25993742)  
**Purpose:** Verify the Mac-side VMware VMnet8 NAT path and provide a repeatable procedure for proving internet access from a guest VM.

## 1. Scope and test status

This run verified the **Mac host side** of VMnet8: the VMware host-side interface, NAT gateway reachability, NAT service process, host DNS resolution, and host HTTPS access.

It did **not** yet verify DHCP assignment, guest DNS, or internet access from inside a VM. Those guest tests remain pending until a temporary test VM is created and attached to VMnet8.

| Test layer | Status | Evidence |
|---|---|---|
| VMnet8 host interface | Passed | `bridge101` has `172.16.204.1/24` |
| VMware NAT gateway | Passed | `172.16.204.2` responds to ping |
| VMware NAT process | Passed | `vmnet-natd` process is running |
| Host DNS resolution | Passed | `example.com` resolved using host resolver `100.100.100.100` |
| Host HTTPS | Passed | `curl -I https://example.com` returned HTTP/2 200 |
| Guest DHCP | Pending | Requires a VM connected to VMnet8 |
| Guest DNS and internet | Pending | Must be tested inside that VM |

## 2. Observed network architecture

The following diagram reflects the addresses and interfaces observed during this test. The Mac's ordinary internet connection uses its home LAN; VMware NAT translates traffic from the private VMnet8 subnet before it leaves through the host. The home router may perform a further NAT translation.

```mermaid
flowchart TB
    VM["Temporary Ubuntu test VM<br/>Guest NIC: e.g. ens160<br/>Expected DHCP subnet: 172.16.204.0/24"]
    NAT["VMware VMnet8 NAT gateway<br/>172.16.204.2"]
    HOSTNET["VMnet8 host-side network<br/>macOS interface: bridge101<br/>Host address: 172.16.204.1/24"]
    MAC["Mac host<br/>Home LAN interface: en0<br/>192.168.1.76"]
    ROUTER["Home router / default gateway<br/>192.168.1.254"]
    INTERNET["Internet destination<br/>e.g. example.com : TCP/443"]

    VM <-->|"VM virtual NIC / private subnet"| HOSTNET
    VM -->|"Default route via 172.16.204.2"| NAT
    NAT -->|"VMware NAT translation"| MAC
    HOSTNET --- NAT
    MAC -->|"Host routing via en0"| ROUTER
    ROUTER --> INTERNET
    INTERNET --> ROUTER
    ROUTER --> MAC
    MAC --> NAT
    NAT --> VM
```

**Important:** `bridge101` is the observed macOS interface name for the VMnet8 host-side network in this Fusion installation. The VMware logical network is still VMnet8. Do not assume that macOS must expose an interface literally named `vmnet8`.

### Observed VMnet8 settings

| Component | Observed value |
|---|---|
| VMware logical network | VMnet8 |
| Network mode | NAT |
| Subnet | `172.16.204.0/24` |
| Host-side macOS interface | `bridge101` |
| Host-side address | `172.16.204.1/24` |
| NAT gateway | `172.16.204.2` |
| DHCP pool | `172.16.204.128–172.16.204.254` |
| Host home-LAN interface | `en0` |
| Host home-LAN address | `192.168.1.76` |
| Home router | `192.168.1.254` |

These are dated lab observations, not universal VMware defaults. Re-read the current VMware configuration before relying on them after a rebuild or network change.

## 3. Mac host-side verification

Run these checks on the Mac.

### 3.1 Confirm VMnet8 interface and route

```bash
ifconfig bridge101
route -n get 172.16.204.2
```

Expected observations from this lab:

- `bridge101` is active and has `172.16.204.1`.
- The route to `172.16.204.2` uses `bridge101`.

To inspect the bridge members:

```bash
ifconfig bridge101 | grep -E 'member:|inet |status:'
```

Observed members were `vmenet1` and `vmenet2`.

### 3.2 Test the host-side and NAT gateway addresses

```bash
ping -c 4 172.16.204.1
ping -c 4 172.16.204.2
```

Observed on 2026-12-24:

- `172.16.204.1`: 4 packets transmitted, 4 received, 0% loss.
- `172.16.204.2`: 4 packets transmitted, 4 received, 0% loss.

A failed ping alone does not prove NAT is broken; ICMP responses may be restricted. Continue with service and TCP/HTTPS checks.

### 3.3 Confirm the VMware NAT service process

```bash
ps aux | grep '[v]mnet-natd'
```

Observed process:

```text
/Library/Application Support/VMware/VMware Fusion/Services/Contents/Library/vmnet-natd
  -s 6
  -m /Library/Preferences/VMware Fusion/vmnet8/nat.mac
  -c /Library/Preferences/VMware Fusion/vmnet8/nat.conf
```

A running process is useful evidence, but it does not by itself prove guest internet connectivity.

### 3.4 Test DNS resolution on the Mac

```bash
nslookup example.com
```

Observed resolver: `100.100.100.100` (Tailscale DNS on this host).

Observed answer addresses included `172.66.147.243` and `104.20.23.154`.

**Interpretation:** This verifies DNS resolution from the Mac. It does not prove that a guest VM uses the same resolver or can resolve names.

### 3.5 Test HTTPS from the Mac

```bash
curl -I --connect-timeout 10 https://example.com
```

Observed result: `HTTP/2 200`.

**Interpretation:** The Mac can resolve the name and establish HTTPS to the external site. This is a host connectivity test, not a guest NAT test.

## 4. Guest VM verification — pending execution

After creating a temporary Ubuntu VM, connect its virtual network adapter to **Share with my Mac / NAT (VMnet8)** in VMware Fusion. Do not select Bridged for this test.

Boot the VM and run the following commands inside Ubuntu.

### 4.1 Confirm the guest NIC and DHCP address

```bash
ip -br link
ip -br address
ip route
```

Expected:

- A guest Ethernet interface (name varies, often `ens160`, `ens33`, or `enp0sX`).
- An address in the configured VMnet8 subnet; the observed DHCP pool is `172.16.204.128–172.16.204.254`.
- A default route via the configured NAT gateway, observed here as `172.16.204.2`.

If no address is assigned, inspect the VM's network adapter connection state and VMware DHCP service before changing network settings.

### 4.2 Test the NAT gateway from the guest

```bash
ping -c 4 172.16.204.2
```

This checks guest-to-gateway reachability. ICMP failure is not conclusive by itself; continue with the TCP test.

### 4.3 Test outbound IP connectivity without relying on DNS

```bash
ping -c 4 1.1.1.1
```

Some public destinations block ICMP. If ping fails, use the HTTPS test below rather than treating ping as the sole pass/fail criterion.

### 4.4 Test guest DNS

```get-dummy
```

Use the available resolver utility:

```bash
getent ahosts example.com
```

If `getent` is unavailable, install/use `dnsutils` only if needed and run:

```bash
nslookup example.com
```

Check the resolver configuration if name resolution fails:

```bash
cat /etc/resolv.conf
resolvectl status 2>/dev/null || true
```

### 4.5 Test guest HTTPS — decisive internet check

```bash
curl -I --connect-timeout 10 https://example.com
```

A successful HTTP response (for example, `HTTP/2 200` or another valid HTTP status) confirms the guest can establish HTTPS connectivity to the external site.

For a stronger test, check both name resolution and HTTPS from the guest. Record the exact output, guest IP, default gateway, and resolver.

## 5. Troubleshooting guide

| Symptom | What to inspect next |
|---|---|
| Guest has no IPv4 address | VM NIC is connected and set to NAT; VMware DHCP process and VMnet8 DHCP configuration |
| Guest has an IP but no default route | Guest DHCP lease/options and `ip route` |
| Guest can reach `172.16.204.2` but not public IPs | VMware NAT process, NAT configuration, host routing, and host firewall |
| Guest can reach public IPs but hostnames fail | Guest DNS configuration and resolver reachability |
| Mac HTTPS works but guest HTTPS fails | Guest IP, route, DNS, VM NIC mode, and VMware NAT/DHCP state |
| Gateway ping fails | Do not conclude NAT is broken from ICMP alone; test TCP/HTTPS and inspect routes/services |

Do not change the home router, Tailscale, macOS routes, or VMware network configuration as a first troubleshooting step. Capture the current state and isolate the failing layer first.

## 6. Completion criteria

The VMnet8 NAT internet test is complete only after all applicable guest checks are captured:

- [ ] Guest NIC is connected to VMware NAT / VMnet8.
- [ ] Guest receives an address from the configured VMnet8 subnet.
- [ ] Guest has a default route through the VMware NAT gateway.
- [ ] Guest can reach the NAT gateway (if ICMP is allowed).
- [ ] Guest can resolve an external DNS name.
- [ ] Guest can establish HTTPS to an external destination.
- [ ] Guest-side outputs and test date are recorded in this document.

## 7. Lab result as of 2026-12-24

**Host-side verification: PASS.** VMnet8 host interface, NAT gateway, NAT process, host DNS, and host HTTPS were verified from the Mac.

**Guest-side verification: NOT YET TESTED.** No temporary guest VM has yet been used to verify DHCP, guest DNS, or outbound internet through VMware NAT.

Keep these two outcomes separate. Do not describe the complete VMnet8 guest internet path as verified until the guest-side checklist has been completed.
