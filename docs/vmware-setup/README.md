# VMware Lab Setup

This directory tracks VMware Fusion host setup, VM lifecycle, network discovery and design, and repeatable rebuild procedures for the networking and DevSecOps lab.

## Current rebuild — 2026-12-24

The seven inventoried lab VM bundles, including their contained virtual disks and snapshots, have been deleted with the user's explicit authorization. The user accepts the loss of the previous Kubernetes/K3s and PostgreSQL/CNPG lab data.

**Current status:** VM teardown and filesystem verification are complete. VMware/macOS host networking has been inspected at a read-only baseline level; saved vmnet configuration and service/interface mapping still need review. No VMware virtual-network reset or host network change has been performed. No replacement VMs or lab networks have been created.

See the [Teardown README](teardown/README.md) for the detailed authorization, inventory, commands, results, deletion evidence, host preservation checks, and network inspection log.

## Documentation

- [Teardown and rebuild log](teardown/README.md) — authorization, original seven-VM inventory, shutdown-state verification, deletion, post-delete checks, and host-network baseline.
- [ISO Q&A](iso-qanda.md) — ISO files, file types, SHA-256 checksums, integrity verification, and safe use as VMware installation media.
- [Security notes](security/README.md) — checksum versus key fingerprint versus digital signature, Ubuntu ISO verification workflow, observed results, and pending checks.
- This README — scope, working rules, current rebuild status, and planned VMware setup documentation.
- Future setup records will document selected virtual networks, VM specifications, guest installation, provisioning, and validation.

## Operating rules

1. Keep VMware Fusion installed unless a separate decision is made.
2. Preserve macOS, personal files, Homebrew, MacPorts, Tailscale, Remote Login, and general host networking unless explicitly included in a later scope.
3. Record actual host and VMware configuration before changing it.
4. Do not report a shutdown, deletion, or cleanup as complete until command output verifies it.
5. Record exact VM names, disk locations, network assignments, resource settings, commands, and observed results.
6. Keep implemented lab facts separate from proposed architecture and production guidance.
7. Rebuild in small phases and validate each phase before continuing.
8. Do not reset VMware virtual networks or alter host routes/interfaces without separate inspection and explicit approval.

## Planned documentation

As the environment is rebuilt, add:

- VMware host and Fusion version inventory.
- Read-only inventory of VMware virtual networks, vmnet files, hardware ports, network services, and host routes.
- Selected isolated lab subnet, verified against the home LAN, Tailscale, VPN, and other host routes.
- VM inventory with CPU, memory, disk, firmware, NICs, and network assignments.
- Ubuntu installation and base provisioning steps.
- Snapshot and backup policy.
- Teardown and clean-rebuild verification.

## Current host network facts

Observed on 2026-12-24 after VM deletion:

- Host LAN interface `en0`: `192.168.1.76`, MTU 1500.
- Home LAN route: `192.168.1.0/24` via `en0`; default gateway `192.168.1.254`.
- Additional default route and Tailscale `100.64.0.0/10` route via `utun4`.
- VMware preferences directory contains `networking`, `networking.bak.0`, `vmnet1/`, and `vmnet8/`.
- No `vmnet*` interface appeared in the filtered `ifconfig` output; this is not enough evidence to conclude VMware networking is disabled.
- Further read-only inspection of VMware's saved networking configuration and macOS hardware/service mapping is pending.

No host network settings have been changed. Do not treat any proposed subnet or topology as implemented until it is configured and tested.


## Q&A — Understanding macOS networking before VMware setup

### Q: Why does macOS show so many entries in `netstat -rn -f inet`?

A routing table is the operating system's set of instructions for choosing an outgoing network interface and, when needed, a gateway for each destination. It is not a list of VMware networks or a list of devices that the user manually created.

macOS keeps separate routes for directly connected networks, individual hosts, loopback, link-local traffic, VPN/tunnel interfaces, and default gateways. More-specific routes are used for their destinations instead of the general default route. The route table can change as interfaces, DHCP leases, VPNs, and peers become active or expire.

### Q: What do the routes in the 2026-12-24 host output represent?

The following interpretation is based on the user's captured IPv4 routing table:

| Route entry | Interface | Explanation |
|---|---|---|
| `default 192.168.1.254` | `en0` | Default gateway on the home LAN, normally the router used for ordinary internet access. |
| `default link#18` | `utun4` | A second default-route entry associated with the Tailscale tunnel. Its presence alone does not prove that all traffic is sent through Tailscale; macOS route selection and VPN policy determine the effective path. |
| `100.64/10` | `utun4` | Tailscale address space (100.64.0.0/10) routed through the tunnel. |
| `100.70.107.122` | `utun4` | The Mac's Tailscale IPv4 address, as identified in the contemporaneous Tailscale status output. |
| `100.127.71.73` | `utun4` | A Tailscale peer address; the contemporaneous status output identified this peer as the iPhone. |
| `100.100.100.100/32` and `100.100.100.100` | `utun4` | Tailscale's special DNS resolver address, represented by a network/prefix route and a host route. |
| `127` and `127.0.0.1` | `lo0` | Loopback routes. Applications use `127.0.0.1` / `localhost` to reach services on the same Mac. Traffic stays on the host. |
| `169.254` | `en0` | IPv4 link-local range. It is used for local-link communication and automatic addressing when applicable; it is not the Mac's primary LAN subnet in this capture. |
| `169.254.241.29` | `en0` | A specific link-local neighbor entry observed on the Wi-Fi interface. |
| `192.168.1` | `en0` | Directly connected home LAN, equivalent to `192.168.1.0/24` in this context. |
| `192.168.1.76/32` and `192.168.1.76` | `en0` / `lo0` | The Mac's own Wi-Fi IPv4 address and a host/local route associated with that address. |
| `192.168.1.84`, `.98`, `.134`, `.135` | `en0` | Individual LAN neighbor/host entries. The adjacent hardware addresses are MAC addresses, not IP addresses. |
 
The route table therefore shows several logical purposes coexisting: home LAN, Tailscale, local-host communication, and link-local networking. It does not show a VMware `vmnet1` or `vmnet8` route in the captured excerpt.

### Q: What are `en0`, `utun4`, and `lo0`?

- `en0`: the host's Wi-Fi/LAN interface in this capture; it had IPv4 address `192.168.1.76`.
- `utun4`: a macOS virtual tunnel interface used by the Tailscale VPN in this capture.
- `lo0`: the loopback interface for communication within the Mac itself.

Interface names can vary between Macs and configurations. Confirm the mapping with `networksetup -listallhardwareports` rather than assuming every `enN` name has the same role on another host.

### Q: Why are there multiple routes for the same general area, such as two default routes or multiple 100.100.100.100 entries?

Routes can overlap in scope. A default route matches destinations that have no more-specific route. A route for `100.64.0.0/10` is more specific than a default route, and a `/32` host route is more specific still. The same destination may also appear in different forms because the kernel maintains both network-prefix and individual-host/neighbor information.

Do not conclude which path wins solely from seeing two rows. Consider prefix specificity, route flags, interface state, VPN policy, and the live route lookup for the destination.

### Q: What do the routing-table columns mean?

- **Destination** — destination network or individual host the route matches.
- **Gateway** — next-hop router, directly reachable link, or local/interface-related destination used by the route.
- **Flags** — route state and properties.
- **Netif** — outgoing network interface associated with the route.
- **Expire** — remaining lifetime for a temporary/learned route when one is applicable; a blank value generally means no displayed expiry.

Common flags visible in this capture:

| Flag | General meaning |
|---|---|
| `U` | Route is up/usable. |
| `G` | Route uses a gateway. |
| `H` | Host-specific route (one destination address rather than a whole subnet). |
| `S` | Static route. |
| `C` | Cloning is enabled/associated with the route; the kernel may create more-specific child routes. |
| `L` | Link-layer information is associated with the route. |
| `W` | A cloned route is marked as having been created/used through cloning. |
| `I` | Route is associated with an interface-scoped/interface route property in this BSD-derived routing display. |

Flags are implementation-specific BSD/macOS route metadata; interpret the complete flag combination in context rather than treating every letter as a separate network. The `!` shown in the `Expire` column for the link-local network row is a display marker, not an IPv4 address or subnet.

### Q: Does this output mean VMware networking is already active?

Not necessarily. The captured route table and filtered `ifconfig` output did not show a `vmnet*` interface, but the VMware preferences directory contained `networking`, `networking.bak.0`, `vmnet1/`, and `vmnet8/`. Saved configuration files can remain even when a virtual interface is not currently visible. Inspect the VMware configuration and service state before drawing a conclusion.

### Q: Which existing networks must be avoided when choosing a lab subnet?

At minimum, the 2026-12-24 capture established these ranges:

- Home LAN: `192.168.1.0/24`.
- Tailscale CGNAT range: `100.64.0.0/10`.
- Loopback: `127.0.0.0/8`.
- IPv4 link-local: `169.254.0.0/16`.

Also check any corporate VPN, other active routes, and VMware's saved vmnet configuration at the time of design. Do not select a lab subnet merely because it is absent from this partial table; verify the complete current route table and intended connectivity first.

### Q: What read-only commands help explain the host's network state?

Run these on the Mac before changing VMware networking:

```bash
echo "===== IPv4 ROUTING TABLE ====="
netstat -rn -f inet

echo
echo "===== INTERFACE ADDRESSES ====="
ifconfig

echo
echo "===== HARDWARE PORT MAPPING ====="
networksetup -listallhardwareports

echo
echo "===== NETWORK SERVICE ORDER ====="
networksetup -listnetworkserviceorder

echo
echo "===== ROUTE TO A DESTINATION ====="
route -n get 100.127.71.73
```

The destination in the last command is the iPhone Tailscale peer observed in the 2026-12-24 capture; replace it with a destination relevant to the investigation. These are inspection commands and do not intentionally change routes or interfaces.

**Lab rule:** Treat route-table output as a dated observation, not a permanent configuration guarantee. Capture it again immediately before selecting VMware subnets or changing virtual network modes. No host route, Tailscale setting, or VMware virtual network was changed as part of documenting this Q&A.


### Q: Can we preserve the actual routing-table output as a troubleshooting case study?

Yes. This is the exact IPv4 route-table excerpt supplied during the 2026-12-24 host inspection. It is retained as historical evidence; it is not a claim that the routes will remain unchanged.

```text
Destination        Gateway            Flags               Netif Expire
default            192.168.1.254      UGScg                 en0
default            link#18            UCSIg               utun4
100.64/10          link#18            UCS                 utun4
100.70.107.122     100.70.107.122     UH                  utun4
100.100.100.100/32 link#18            UCS                 utun4
100.100.100.100    link#18            UHWIi               utun4
100.127.71.73      link#18            UHWIi               utun4
127                127.0.0.1          UCS                   lo0
127.0.0.1          127.0.0.1          UH                    lo0
169.254            link#6             UCS                   en0      !
169.254.241.29     f8:7d:76:ca:b7:df  UHLSW                 en0      !
192.168.1          link#6             UCS                   en0      !
192.168.1.76/32    link#6             UCS                   en0      !
192.168.1.76       1a:bc:e2:34:9d:46  UHLWI                 lo0
192.168.1.84       64:7:f6:a6:7b:c2   UHLWI                 en0   1194
192.168.1.98       f8:7d:76:ca:b7:df  UHLWI                 en0   1180
192.168.1.134      2e:62:7e:fc:7b:2a  UHLWI                 en0    965
192.168.1.135      7a:7c:11:dc:29:76  UHLWI                 en0   1145
```

### Q: Why do some gateway fields show `link#6` or `link#18` instead of an IP address?

A route does not always need an IP next-hop router. For a directly connected network, the kernel can indicate that the destination is reachable on a particular link/interface. In this output, `link#6` is associated with `en0`, while `link#18` is associated with `utun4`. The interface column is the useful clue for understanding which link the route uses.

### Q: Why do some rows show MAC addresses in the Gateway column?

For directly reachable IPv4 neighbors, macOS may display the resolved link-layer (Ethernet/Wi-Fi) address in the routing/neighbor table. For example, the row for `192.168.1.84` shows `64:07:f6:a6:7b:c2`. This is the neighbor's MAC address, not an IP gateway and not a VMware virtual MAC assignment.

The kernel uses address resolution (ARP on IPv4 Ethernet/Wi-Fi networks) to map a local IPv4 neighbor to its link-layer address. These entries can be learned dynamically and can age out.

### Q: What do the numbers in the Expire column mean?

Values such as `1194`, `1180`, `965`, and `1145` are remaining expiry/lifetime values for dynamic neighbor/route entries, as displayed at the time of capture. They are not port numbers, subnet masks, or latency measurements. They can count down and be refreshed when traffic is exchanged. The `!` marker on the link-local entries is a special route-table display marker; do not interpret it as a numeric expiry.

### Q: How does macOS decide between a default route and a more specific route?

A key routing principle is **longest-prefix match**: among matching routes, the route with the most-specific network prefix is normally preferred, subject to the operating system's route-selection rules and policies.

For example:

- A route for `100.64.0.0/10` matches addresses in the Tailscale range and is more specific than `default` (`0.0.0.0/0`).
- A route for one host, such as `100.127.71.73/32`, is more specific than the encompassing `100.64.0.0/10` network route.
- The home LAN route `192.168.1.0/24` is more specific than a default route, so local home-LAN destinations are reached on `en0` rather than sent to the internet gateway.

This explains why two default routes do not automatically mean every packet is duplicated or randomly sent over both links. To inspect the route selected for a particular destination, use `route -n get <destination-ip>` and review the returned gateway/interface. For example:

```bash
route -n get 192.168.1.84
route -n get 100.127.71.73
route -n get 1.1.1.1
```

These commands query route selection; they do not add or delete routes.

### Q: What is the practical lesson for our VMware lab?

The Mac already participates in multiple networks simultaneously. A lab subnet must not overlap with the home LAN, Tailscale, a work VPN, or another active VMware network. An overlap can cause ambiguous reachability, unexpected routing, or loss of access to a VM.

Before assigning a subnet to a new VMware network:

1. Capture the current route table and interface mapping.
2. Read VMware's saved `networking` configuration and inspect `vmnet1` / `vmnet8`.
3. Identify any VPN or other routes that may be active during lab use.
4. Choose a private subnet that does not overlap with any of those networks.
5. Configure one network at a time and verify the host and guest routes afterward.

The actual route output above is a baseline snapshot from 2026-12-24. Re-run the checks before implementation because DHCP leases, Tailscale peers, VPNs, and interface state may have changed.


### Q: If my home gateway is `192.168.1.254`, how can the Mac also reach the different `100.64.0.0/10` network?

This is possible because a computer can have multiple network interfaces and multiple routes at the same time. The home router is the gateway for the home LAN and ordinary internet traffic; it is not required to be the gateway for every network the Mac can reach.

In the 2026-12-24 capture:

- The Mac's home/Wi-Fi address was `192.168.1.76` on `en0`.
- The home LAN was `192.168.1.0/24`.
- The home router/default gateway was `192.168.1.254` on `en0`.
- Tailscale installed a route for `100.64.0.0/10` through the virtual tunnel interface `utun4`.
- The Mac's Tailscale address was `100.70.107.122`.
- The iPhone Tailscale peer shown in the route table was `100.127.71.73`.

These are two different network paths:

```text
HOME LAN / NORMAL INTERNET PATH

Mac
192.168.1.76
    |
    | en0 (Wi-Fi)
    v
Home router / default gateway
192.168.1.254
    |
    v
Internet


TAILSCALE OVERLAY PATH

Mac's Tailscale interface
100.70.107.122
    |
    | utun4 (virtual tunnel)
    v
Tailscale encrypted transport
    |
    v
iPhone's Tailscale address
100.127.71.73
```

When the Mac sends a packet to `100.127.71.73`, macOS checks the routing table. The destination belongs to `100.64.0.0/10`, so the more-specific Tailscale route through `utun4` is selected instead of the ordinary default route through `192.168.1.254`.

Tailscale then transports the traffic to the peer. Depending on connectivity, the encrypted transport may travel directly between peers or through a relay. If it travels over the internet, the home router can carry the underlying encrypted packets as ordinary internet traffic. The router does not need a route for the inner Tailscale destination `100.127.71.73`; Tailscale handles that virtual destination inside its overlay.

**Important distinction:**

- `192.168.1.254` is a gateway on the physical home LAN.
- `utun4` is a virtual tunnel interface used by Tailscale.
- `100.64.0.0/10` is Tailscale's address range in this setup.
- The physical network provides connectivity for the tunnel; the overlay provides the virtual addressing and peer routing.

A useful analogy: the home router is the road that provides access to the outside world, while Tailscale is a private, encrypted route carried over that connectivity. The two address spaces do not need to be the same.

#### How to verify the selected path on macOS

Run these read-only commands:

```bash
# Check the route to the iPhone's Tailscale IP
route -n get 100.127.71.73

# Check the route to another device on the home LAN
route -n get 192.168.1.84

# Check the route to a public internet IP
route -n get 1.1.1.1

# Review all IPv4 routes
netstat -rn -f inet
```

Compare the returned `interface` and gateway values. The first destination should use the Tailscale path when that route is active; the home-LAN destination should use `en0`; a public internet destination normally uses the active default-route policy.

**Lab learning:** This is why VMware subnet planning must account for more than the Mac's Wi-Fi subnet. A virtual machine network can coexist with the home LAN and Tailscale, but its subnet must not overlap with either one or with routes introduced by work VPNs or other virtual networks.


## Q&A: How does the Mac get `192.168.1.76`?

The Mac's `192.168.1.76` address is its private IPv4 address on the home LAN. In the captured host output, it is assigned to interface `en0`.

The usual mechanism is **DHCP (Dynamic Host Configuration Protocol)**:

1. The Mac joins the home Wi-Fi network through `en0`.
2. It broadcasts a DHCP Discover message to locate a DHCP server.
3. The DHCP server on the home network (commonly the router) offers an available address.
4. The Mac requests the offered address.
5. The DHCP server sends an acknowledgement and lease information.

The lease normally includes the assigned IP address, subnet mask, default gateway, and DNS server information. In this host capture:

- Mac LAN address: `192.168.1.76`
- Interface: `en0`
- LAN subnet: `192.168.1.0/24`
- Default gateway: `192.168.1.254`

The router is the default gateway; it is not the Mac's IP address. The address `192.168.1.76` is a private address used on the local network, not the Mac's public internet address.

### Verify the Mac's DHCP and interface configuration

Read-only commands:

```bash
ipconfig getifaddr en0
ipconfig getpacket en0
networksetup -getinfo Wi-Fi
```

`ipconfig getpacket en0` can show DHCP lease details when the interface is using DHCP. The Wi-Fi service name may differ on a particular Mac; check it with `networksetup -listallnetworkservices`.

### DHCP reservation versus a dynamically changing address

A DHCP-assigned address is leased, so it is not automatically guaranteed to remain the same forever. A router can often be configured with a DHCP reservation that consistently offers the same address to the Mac's network interface. That is different from manually configuring a static IP on the Mac.

**Lab note:** `192.168.1.76` is the observed address in this host snapshot. Do not assume it is permanent. Check the current address before using it in VMware lab configuration, and avoid assigning a lab VM an address that conflicts with the home LAN or its DHCP pool.


## Q&A: Who provides the DHCP server on a home network?

In a typical home network, the **home router provides the DHCP server service**. The DHCP server is software included in the router's firmware. The router's administrator or setup process enables and configures it; it is not dynamically created by the Mac.

The Mac is a **DHCP client**. Its Wi-Fi interface already has a MAC address (a link-layer hardware identifier). When it joins the LAN, it sends a DHCP request. The router's DHCP server identifies the requesting client using information such as the MAC address and/or DHCP client identifier, selects an available address from its configured pool, and leases that IP address to the client.

Example only (not a verified configuration of this user's router):

- Router/DHCP server: `192.168.1.254`
- Example DHCP pool: `192.168.1.100–192.168.1.200`
- Mac's observed address in the host snapshot: `192.168.1.76`

The example pool is illustrative. The observed Mac address does not prove the router's actual DHCP pool or prove that the router itself is the DHCP server; a separate DHCP server could also serve the LAN. To identify the actual DHCP server, inspect the DHCP packet information with:

```bash
ipconfig getpacket en0
```

Look for the DHCP server identifier (often shown as `server_identifier`). This identifies the server that issued the lease. A DHCP reservation can associate a client with a consistent address; otherwise, the leased address can change over time.


## Q&A: Who configures DNS — the ISP or router manufacturer?

Both may be involved, but they have different roles.

- **Router manufacturer:** builds DNS-related capabilities into the router firmware. The router may provide DNS forwarding/proxy service for devices on the LAN.
- **ISP:** often supplies the upstream DNS resolver addresses when it provisions or configures the internet service/router. Some ISPs manage the router remotely.
- **Router administrator:** can often choose different upstream resolvers or configure the router to use ISP-provided, public, or private DNS.
- **Public DNS providers:** services such as Google Public DNS (`8.8.8.8`) and Cloudflare DNS (`1.1.1.1`) can be selected instead of ISP DNS.
- **Private DNS administrators:** organizations can operate internal DNS resolvers for company or lab networks.

DNS and DHCP are separate services. DHCP assigns the Mac its network configuration and can also tell it which DNS resolver to use, using DHCP option 6 (DNS servers). The Mac then sends name-resolution queries to the configured resolver. A home router may act as the DNS address given to clients and forward their queries to an upstream resolver.

### Typical home-network flow

1. The Mac joins Wi-Fi and requests configuration from the DHCP server.
2. DHCP supplies the Mac's IP address, subnet information, default gateway, and DNS resolver address(es).
3. When the Mac needs to resolve a name such as `example.com`, it sends a DNS query to its configured resolver.
4. If the router is acting as a DNS forwarder, it sends the query to its upstream resolver (for example, an ISP or public DNS service) and returns the answer.

### Verify the DNS configuration on macOS

Read-only commands:

```bash
echo "===== DNS CONFIGURATION ====="
scutil --dns

echo
echo "===== NETWORK SERVICE DNS ====="
networksetup -getdnsservers Wi-Fi

echo
echo "===== DHCP OPTIONS RECEIVED ON en0 ====="
ipconfig getpacket en0
```

The DHCP packet may show the DNS server addresses offered to the Mac. `scutil --dns` shows the resolver configuration macOS is actually using, which can include additional resolvers or scoped settings (for example, VPN/Tailscale DNS). An empty result from `networksetup -getdnsservers Wi-Fi` can mean the service has no manually configured DNS servers; it does not by itself prove that the Mac has no DNS configuration.

**Important:** The router being the DHCP server does not mean it must also be the DNS resolver. DHCP and DNS can run on different systems. The actual DNS provider and path must be verified from the Mac's resolver and DHCP configuration rather than assumed from the router's manufacturer or ISP.


## Q&A: Who configures the DHCP service inside a home router — the manufacturer or the ISP?

The **router manufacturer builds DHCP server capability into the router's firmware**. The service is software that runs inside the router; it is not something the Mac creates.

Who configures it depends on how the router is supplied and managed:

1. **Router manufacturer:** develops and includes the DHCP server functionality in the router firmware. The manufacturer may also provide default settings.
2. **Internet Service Provider (ISP):** if the router is supplied or managed by the ISP, the ISP may enable, provision, or remotely manage its DHCP settings.
3. **Router owner/administrator:** can usually configure DHCP through the router's administration interface, if the ISP has not restricted access.

### Example DHCP configuration (illustrative only)

| Setting | Example |
|---|---|
| DHCP server | Enabled |
| Router LAN IP | `192.168.1.254` |
| Subnet mask | `255.255.255.0` |
| DHCP pool start | `192.168.1.100` |
| DHCP pool end | `192.168.1.200` |
| Lease duration | 24 hours |

These values are examples, not verified settings from the user's router. A DHCP server process runs on the router and leases addresses to clients such as the Mac and iPhone when they join the LAN.

**Remember:** The manufacturer builds the DHCP capability; the ISP may configure/manage it; and the owner may be able to change its settings. The exact responsibility depends on the router and ISP arrangement.


### Q&A: Can I assign a random IP address, or must it be within the DHCP scope? What is a DHCP scope?

An IP address must be valid for the device's subnet and must not conflict with another device. It does not necessarily have to be inside the DHCP scope.

**DHCP scope** is the range of IP addresses a DHCP server is configured to lease dynamically to clients.

Illustrative home-network configuration (not verified router settings):

| Setting | Example |
|---|---|
| Router/default gateway | `192.168.1.254` |
| Subnet mask | `255.255.255.0` |
| Network | `192.168.1.0/24` |
| DHCP pool start | `192.168.1.100` |
| DHCP pool end | `192.168.1.200` |

In this example, the DHCP server dynamically leases addresses from `192.168.1.100` through `192.168.1.200`. Addresses outside that pool may be used for manually configured static devices, provided they are valid host addresses in the subnet, available, and excluded from or otherwise protected against DHCP allocation conflicts.

For a typical `192.168.1.0/24` subnet:
- `192.168.1.0` is the network address.
- `192.168.1.255` is the broadcast address.
- Usable host addresses are generally `192.168.1.1` through `192.168.1.254`.
- The router commonly uses one usable address, such as `192.168.1.254`.

Do not choose an address just because it is outside the DHCP pool: first check that it is not already assigned or reserved. A DHCP reservation is another option when a device should consistently receive the same address from the router.

**DHCP scope is not the same as subnet.** The subnet defines the network's address space; the DHCP scope is only the portion of that space the DHCP server dynamically distributes.

A device configured on a different subnet (for example, `192.168.10.50/24` while the Mac is on `192.168.1.0/24`) needs an appropriate router and route between the networks to communicate.

Useful Mac checks:
```bash
ipconfig getifaddr en0
ipconfig getpacket en0
```
The first shows the current IPv4 address on `en0`; the second displays DHCP lease information when available.

**Lab planning rule:** Plan the subnet, DHCP pool, static/reserved addresses, subnet mask, and default gateway together. Do not assume the example pool above matches the actual home router.


### Q&A: Which subnet should a VMware VM use to reach the home Internet Gateway, and how does NAT connect the networks?

**Recommended design for this lab: VMware NAT networking (normally `vmnet8`) with a separate private subnet.**

The Mac's observed home-network configuration is:

| Component | Observed value |
|---|---|
| Mac Wi-Fi interface | `en0` |
| Mac home-LAN IPv4 address | `192.168.1.76` |
| Home LAN | `192.168.1.0/24` |
| Home router / default gateway | `192.168.1.254` |

Keep the home LAN unchanged. A VMware NAT VM does **not** need an address in `192.168.1.0/24`. It can use a separate private subnet behind VMware's virtual NAT service.

#### Proposed example topology (not yet configured or verified)

Use `172.20.10.0/24` as a candidate VMware NAT subnet, only after checking that it does not overlap with existing host, VPN/Tailscale, or VMware routes and networks.

| Component | Example address | Purpose |
|---|---|---|
| VMware NAT network | `172.20.10.0/24` | Private VM subnet |
| VMware NAT gateway | `172.20.10.2` | VM's default gateway (example only) |
| Example VM | `172.20.10.10` | VM address (could instead be assigned by VMware DHCP) |
| Example DHCP pool | `172.20.10.100–172.20.10.200` | Dynamic VM address pool (example only) |
| Mac on home LAN | `192.168.1.76` | Host's physical/Wi-Fi address |
| Home router | `192.168.1.254` | Mac's home-LAN default gateway |

The example gateway and DHCP pool are proposed values, not facts about the current VMware configuration. VMware NAT network settings determine the actual subnet, gateway, and DHCP pool.

#### How NAT maps the VM network to the home network

1. The VM sends an outbound packet to a destination outside its local subnet.
2. The VM sends it to its configured default gateway on the VMware NAT network.
3. VMware's NAT service translates the VM's private source address (for example, `172.20.10.10`) to an address on the Mac's reachable network as it forwards the traffic.
4. The Mac sends the resulting traffic through its home-network route, normally via `192.168.1.254`.
5. Replies return through the home network and VMware NAT tracks the connection and forwards the response to the VM.

This is address translation and forwarding; it does not mean the VM has joined the physical home LAN. The home router normally sees traffic originating from the Mac-side connection, not a directly attached `172.20.10.x` VM. Exact translation details depend on VMware's NAT implementation and configuration.

Text topology:

```text
VM: 172.20.10.10/24
Default gateway: VMware NAT gateway (example 172.20.10.2)
        |
        v
VMware NAT network (vmnet8; proposed 172.20.10.0/24)
        |
        v
VMware NAT service on the Mac
        |
        v
Mac home-LAN interface en0: 192.168.1.76
        |
        v
Home router / Internet Gateway: 192.168.1.254
        |
        v
Internet
```

#### NAT compared with bridged and host-only networking

| VMware mode | VM network placement | Typical internet behavior |
|---|---|---|
| NAT (`vmnet8`) | Separate private VMware subnet | Outbound access through the Mac's network using NAT |
| Bridged (`vmnet0`) | VM appears as another device on the physical LAN | VM obtains/uses a home-LAN address and uses the home router directly |
| Host-only (`vmnet1`) | Private network between host and VMs | No internet by default; additional routing/NAT would be needed |

**Why NAT is the recommended starting point:** it keeps lab VM addresses separate from the home LAN, avoids requiring a separate home-router DHCP lease for every VM, and normally allows outbound internet access for package downloads and updates. Bridged networking is useful when a VM must be directly reachable as a peer on the home LAN. Host-only is useful for isolated lab segments.

#### Important checks before configuring the proposed subnet

- Inspect the current VMware `networking` configuration and `vmnet1`/`vmnet8` files.
- Check the host route table and existing VMware/Tailscale routes for overlap with `172.20.10.0/24`.
- Confirm the actual NAT gateway and DHCP range in VMware settings rather than assuming the example values.
- Do not reset VMware virtual networks or change macOS host networking as part of this design without separate review and approval.

**Status:** The topology and addresses in this Q&A are a design recommendation only. The VMware NAT subnet has not yet been selected, configured, or connectivity-tested.


### Q&A: What are network interfaces (eth0, ens160, en0, utun4), why are they important, and how are they created?

A **network interface** is an operating-system-visible connection through which a computer sends and receives network traffic. An interface may represent a physical network adapter, a virtual adapter or tunnel, or a local loopback connection.

#### Common interface names

| Name | Common meaning | Example |
|---|---|---|
| `eth0` | Traditional Linux Ethernet interface name | Linux VM |
| `ens160` | Linux predictable Ethernet interface name | Some VMware Linux VMs |
| `enp0s3` | Linux predictable name based on PCI location | Some VirtualBox Linux VMs |
| `en0` | macOS network interface name | Mac Wi-Fi or Ethernet, depending on hardware mapping |
| `utun4` | macOS virtual tunnel interface | VPN or Tailscale tunnel |
| `lo` / `lo0` | Loopback interface | Local host communication (`127.0.0.1`) |
| `vmnet8` | VMware virtual NAT network interface/network | VMware NAT networking |

Names are operating-system and configuration dependent. Linux VPN interfaces may use names such as `tun0` or `wg0`; macOS commonly uses `utunN` for tunnel interfaces. A VMware network name such as `vmnet8` describes VMware's virtual network and should not be assumed to be the guest VM's own interface name.

#### How interfaces are created

**Physical interfaces:** The computer has a physical network adapter (for example, a Wi-Fi or Ethernet controller). Firmware and the operating system detect the hardware; the operating system loads a suitable driver and exposes a network interface.

**Virtual interfaces:** Software or the operating system creates or exposes a virtual connection. Examples include:
- VMware virtual networking for NAT and host-only networks.
- A virtual network adapter presented to a guest VM by the hypervisor. The guest operating system detects that virtual hardware and creates its own interface (for example, `ens160` or `eth0`).
- VPN software creating a tunnel interface, such as macOS `utun4` or Linux `tun0`/`wg0`.
- The operating system's loopback interface (`lo0` on macOS, commonly `lo` on Linux).

#### Example: the Mac's observed interfaces

From the host inspection in this lab:

| Interface | Role in the observed setup |
|---|---|
| `en0` | Mac's home-network interface; observed IPv4 address `192.168.1.76` |
| `utun4` | Tailscale/VPN tunnel interface used for the `100.64.0.0/10` route in the captured routing table |
| `lo0` | Loopback interface for local host communication |

Interface names and assignments can vary after reboot, hardware changes, or software/network configuration changes. The `utun4` observation describes the captured host state, not a guarantee that Tailscale will always use that exact numbered interface.

#### How the operating system uses an interface

The routing table determines the next hop and outgoing interface for a destination. For example, the captured Mac routing table contained a route for `100.64.0.0/10` through `utun4`. Traffic to a Tailscale peer in that range therefore uses the tunnel route rather than the ordinary home-LAN default route. Traffic to a home-LAN device such as `192.168.1.84` uses the connected `192.168.1.0/24` route on `en0`.

An interface can have one or more IP addresses, link state, and other configuration. Having an interface does not by itself guarantee connectivity: the interface must be operational and appropriately configured, and routing/firewall settings must permit the desired traffic.

#### Important distinctions

| Concept | Meaning |
|---|---|
| Network adapter | Physical or virtual hardware providing a network connection |
| Network interface | Operating system's representation of a network connection |
| IP address | Logical address configured on an interface |
| Route | Rule used to select a next hop and outgoing interface |

Example guest VM path (illustrative, not yet configured in this lab):

```text
VMware virtual network adapter
        |
        v
Guest Linux interface (e.g. ens160)
        |
        v
Guest IP address (e.g. 172.20.10.10/24)
        |
        v
Default route via VMware NAT gateway (example 172.20.10.2)
        |
        v
VMware NAT network/service
        |
        v
Mac host network and home gateway
```

#### Commands to inspect interfaces

On macOS:

```bash
ifconfig
networksetup -listallhardwareports
netstat -rn -f inet
```

On Linux (for example, inside an Ubuntu VM):

```bash
ip link show
ip addr show
ip route
```

Useful Linux administration commands (replace `eth0` with the actual interface name shown by `ip link`):

```bash
ip link set eth0 up
ip link set eth0 down
```

**Lab learning point:** The hypervisor presents virtual network hardware to the VM; the guest operating system detects it and creates an interface; DHCP or static configuration supplies IP settings; and the routing table selects the interface used to reach each destination.


### Q&A: How does VMware NAT work end to end?

**NAT (Network Address Translation)** changes packet address information so a device on a private network can communicate with destinations outside that private network. NAT is commonly used with routing; it does not replace routing.

#### Example lab and home network

The following is a proposed teaching example, not a configured or tested network:

| Component | Example address |
|---|---|
| Ubuntu VM | `172.20.10.10/24` |
| VMware NAT gateway | `172.20.10.2` |
| Mac home-LAN interface (`en0`) | `192.168.1.76` |
| Home router / Internet Gateway | `192.168.1.254` |
| Home LAN | `192.168.1.0/24` |

The VM is on a separate VMware NAT subnet. It does not need to be assigned an address from the home LAN.

#### Outbound connection: VM opens an HTTPS website

Suppose the VM runs:

```bash
curl https://google.com
```

1. **The VM creates traffic.** The packet has a VM-side source address (example `172.20.10.10`) and a destination address for the website. HTTPS normally uses destination TCP port `443`; the client uses an ephemeral source port.
2. **The VM checks its routing table.** If the destination is outside `172.20.10.0/24`, the VM sends the packet to its default gateway, the VMware NAT gateway (example `172.20.10.2`).
3. **VMware NAT translates the connection.** The VMware NAT service translates the VM's private source address and, when needed, source port to an address/port usable on the host's external network. It tracks the mapping so response traffic can be associated with the originating VM connection.
4. **The Mac forwards traffic toward the home router.** The Mac uses its host routing table and physical network connection. In this example, ordinary home-LAN internet traffic exits through `en0` toward `192.168.1.254`.
5. **The home router may perform another NAT translation.** A typical home router translates the Mac's private home-LAN source address to the household's public internet address.
6. **The response returns.** The home router reverses its translation and returns the traffic to the Mac. VMware NAT uses its connection-tracking state to reverse its mapping and deliver the response to the VM.

Conceptual address view (illustrative; the exact translated source address and port depend on VMware's NAT configuration and implementation):

| Point in path | Source | Destination |
|---|---|---|
| Before VMware NAT | VM `172.20.10.10:51000` | Website `:443` |
| After VMware NAT | Host-side/external address and mapped port (commonly the Mac's reachable host address) | Website `:443` |
| After home-router NAT | Household public IP and mapped port | Website `:443` |

The home router generally does not need a route to the VM's private `172.20.10.0/24` subnet. It sees the traffic after VMware NAT has translated it for the host's external network.

#### Why this is often called double NAT

In this example there can be two translation stages:
- VMware NAT translates the VM's private source address for traffic leaving the virtual network.
- The home router translates the Mac's private home-LAN address for internet access.

This is commonly called **double NAT**. It is a description of the two translation layers, not a guarantee that every packet undergoes an identical mapping; actual behavior depends on the host and router configuration.

#### Why outbound connections work more easily than unsolicited inbound connections

For an outbound connection, the VM initiates the session and VMware NAT records the mapping. Return packets can be matched to that existing connection and forwarded to the VM.

An unsolicited inbound connection has no existing mapping. To make a service on a NAT VM reachable from outside, an administrator may need a VMware NAT port-forwarding rule. If access must also originate from outside the home LAN, the home router may need a corresponding port-forwarding rule too. Host and guest firewalls must also permit the traffic. Do not expose services publicly without considering authentication and security.

#### NAT, routing, and other VMware network modes

| Concept/mode | What it does |
|---|---|
| Routing | Chooses the next hop and outgoing interface for a packet |
| NAT | Translates address information (and often ports) and tracks connections |
| VMware NAT (`vmnet8`) | Places VMs on a private virtual subnet and provides outbound access through the host |
| Bridged (`vmnet0`) | Connects the VM as a peer on the physical LAN; it typically gets a home-LAN address |
| Host-only (`vmnet1`) | Creates a private host/VM network; internet access is not provided by default |

#### Guest-side verification commands

Run these inside an Ubuntu VM after it has been created and configured:

```bash
# Show network interfaces
ip link show

# Show interface addresses
ip addr show

# Show routing table and default gateway
ip route

# Test IP connectivity (does not test DNS)
ping -c 4 1.1.1.1

# Test DNS and HTTPS together
curl -I https://google.com
```

If the IP connectivity test succeeds but the hostname/HTTPS test fails, investigate DNS and TLS/connectivity separately. A successful ping is not required for every internet destination because some destinations block ICMP.

**Lab status:** This section documents the recommended NAT design and expected packet flow only. VMware NAT has not yet been configured or connectivity-tested. Before implementation, inspect the current VMware `networking` file and `vmnet8` settings, check for subnet overlap with the Mac's LAN and Tailscale routes, and confirm the actual NAT gateway and DHCP pool. Do not assume the example values above are active.


## VMware command reference — macOS host

This section is a practical command reference for inspecting and managing VMware Fusion. Commands are grouped by purpose and identify whether they are read-only or can change VM/network state.

### Set reusable paths

Run these in the Mac terminal. Quoting the application path is important because `VMware Fusion.app` contains spaces.

```bash
VMRUN="/Applications/VMware Fusion.app/Contents/Library/vmrun"
VMNET="/Applications/VMware Fusion.app/Contents/Library/vmnet-cli"
VMNETCFG="/Applications/VMware Fusion.app/Contents/Library/vmnet-cfgcli"
```

### 1. VMware Fusion and VM inventory

| Command | Use case | Effect |
|---|---|---|
| `"$VMRUN" -v` | Display the installed `vmrun` version. | Read-only |
| `"$VMRUN" -T fusion list` | List VMs currently running under VMware Fusion. | Read-only |
| `find "$HOME/Virtual Machines.localized" -maxdepth 2 -name "*.vmwarevm" -print` | Find VM bundle directories in the usual Fusion VM location. | Read-only |
| `du -sh "$HOME/Virtual Machines.localized"` | Estimate disk space used by that VM directory. | Read-only |

A VM bundle (for example, `Ubuntu.vmwarevm`) contains the VM configuration and may contain virtual disks, snapshots, and supporting files. A VM can be powered off and still exist on disk; therefore, compare the running-VM list with the filesystem inventory.

### 2. VM lifecycle with `vmrun`

Use the exact path to the VM's `.vmx` file. Replace the example path below with the actual path on this Mac.

```bash
# List running VMs
"$VMRUN" -T fusion list

# Start a VM with its console
"$VMRUN" -T fusion start "/path/to/VM.vmwarevm/VM.vmx"

# Start a VM without opening its console
"$VMRUN" -T fusion start "/path/to/VM.vmwarevm/VM.vmx" nogui

# Request a graceful guest shutdown (requires VMware Tools)
"$VMRUN" -T fusion stop "/path/to/VM.vmwarevm/VM.vmx" soft

# Force power off (data-loss risk; use only when necessary)
"$VMRUN" -T fusion stop "/path/to/VM.vmwarevm/VM.vmx" hard

# Suspend a running VM
"$VMRUN" -T fusion suspend "/path/to/VM.vmwarevm/VM.vmx" soft
```

**Caution:** `start`, `stop`, and `suspend` change VM state. Prefer a guest OS shutdown or `stop ... soft` before a forced power-off. A hard stop is comparable to removing power and can cause guest filesystem or application recovery on the next boot.

Other useful `vmrun` operations (check the installed version's help for exact syntax and supported options):

- `listSnapshots` — list snapshots for a VM.
- `snapshot` — create a snapshot.
- `deleteSnapshot` — delete a snapshot.
- `getGuestIPAddress` — query a guest IP address when VMware Tools and guest state permit it.
- `checkToolsState` — check VMware Tools state.
- `readVariable` / `writeVariable` — read or write supported VM variables.

Do not use snapshot deletion or VM deletion commands as routine cleanup without confirming the target VM and backup requirements.

### 3. VMware virtual-network inspection

```bash
# Show help/options supported by this installed VMware release
"$VMNET" --help
"$VMNETCFG" --help

# Read the global VMware virtual-network configuration
sudo cat "/Library/Preferences/VMware Fusion/networking"

# Inspect saved VMnet configuration files
sudo find "/Library/Preferences/VMware Fusion/vmnet1" -maxdepth 3 -type f -print
sudo find "/Library/Preferences/VMware Fusion/vmnet8" -maxdepth 3 -type f -print

# Read the DHCP and NAT configuration
sudo cat "/Library/Preferences/VMware Fusion/vmnet1/dhcpd.conf"
sudo cat "/Library/Preferences/VMware Fusion/vmnet8/dhcpd.conf"
sudo cat "/Library/Preferences/VMware Fusion/vmnet8/nat.conf"
```

Use these commands to identify:
- Whether VMnet1 (commonly host-only) and VMnet8 (commonly NAT) are enabled in the saved configuration.
- The configured subnet and netmask.
- DHCP dynamic address pools and fixed MAC-to-IP reservations.
- The NAT gateway and host-side virtual adapter address.

**Important:** A saved configuration file proves that settings are present on disk; it does not prove that the virtual network is currently running.

### 4. macOS network and VMware service checks

```bash
# Show interfaces and their addresses/state
ifconfig

# Show only VMware vmnet interfaces, if present
ifconfig | grep -A 5 -E '^vmnet[0-9]+:'

# Show IPv4 routes
netstat -rn -f inet

# Ask macOS which route it would use for a destination
route -n get 172.16.204.2
route -n get 1.1.1.1

# Show processes whose names/paths match VMware networking
ps aux | grep -E '[v]mnet|[v]mware'

# Show VMware-related launch daemons and registered launchd jobs
ls -la /Library/LaunchDaemons | grep -i vmware
sudo launchctl list | grep -i vmware

# Show physical hardware port mapping and macOS network service order
networksetup -listallhardwareports
networksetup -listnetworkserviceorder
```

These checks help distinguish configuration on disk from active interfaces, routes, and processes. A missing `vmnet*` interface or route is evidence that the network is not currently visible/active in that inspection, but investigate service state and VMware's own configuration before attempting repair.

### 5. VMware networking utilities — caution

The Fusion application includes utilities such as `vmnet-cli`, `vmnet-cfgcli`, `vmnet-natd`, `vmnet-dhcpd`, and `vmnet-bridge`.

- Use `vmnet-cli --help` and `vmnet-cfgcli --help` to inspect the options supported by the installed Fusion release.
- Do not copy network-reset, configure, stop, or start options from a different Fusion version without checking the local help and understanding their effects.
- Do not launch `vmnet-natd` or `vmnet-dhcpd` manually as a troubleshooting shortcut. VMware manages these components as part of its virtual-network service lifecycle.
- Do not edit the generated “DO NOT MODIFY SECTION” of a VMware DHCP configuration file.
- Back up relevant configuration and capture the existing state before any approved network change.

### 6. Quick read-only diagnostic collection

This compact block gathers a useful baseline before creating VMs or changing virtual networks:

```bash
echo "===== VMWARE RUNNING VMS ====="
"$VMRUN" -T fusion list

echo
echo "===== VMWARE NETWORK CONFIG ====="
sudo cat "/Library/Preferences/VMware Fusion/networking"

echo
echo "===== VMNET INTERFACES ====="
ifconfig | grep -A 5 -E '^vmnet[0-9]+:' || true

echo
echo "===== IPV4 ROUTES ====="
netstat -rn -f inet

echo
echo "===== VMWARE NETWORK PROCESSES ====="
ps aux | grep -E '[v]mnet|[v]mware'

echo
echo "===== VMWARE NETWORK CONFIG FILES ====="
sudo find "/Library/Preferences/VMware Fusion/vmnet1" "/Library/Preferences/VMware Fusion/vmnet8" -maxdepth 3 -type f -print
```

### Lab-specific observation — 2026-12-24

During the current rebuild inspection:
- The Fusion application contained `vmrun`, `vmware-vmx`, `vmnet-cli`, `vmnet-cfgcli`, `vmnet-natd`, `vmnet-dhcpd`, and other networking utilities.
- The saved global configuration enabled DHCP and virtual adapters for VMnet1 and VMnet8, and enabled NAT for VMnet8.
- VMnet1 was configured as `172.16.249.0/24`; VMnet8 was configured as `172.16.204.0/24`.
- VMnet8's saved NAT gateway was `172.16.204.2`, host adapter `172.16.204.1`, and DHCP pool `172.16.204.128–172.16.204.254`. Old fixed DHCP reservations for the former K3s nodes and API load balancer remained in the file.
- The inspection did not show a `vmnet1` or `vmnet8` interface, a VMware NAT/DHCP process, or a connected route for either old subnet. Route lookups for `172.16.204.2` and `172.16.249.1` selected the Mac's default route via `en0` and `192.168.1.254`.
- No VMware network reset or host-network modification was performed.

These are dated observations from the supplied terminal output, not a guarantee of the current state. The existing VMware network settings have not yet been restarted, repaired, or selected for the rebuilt lab.
