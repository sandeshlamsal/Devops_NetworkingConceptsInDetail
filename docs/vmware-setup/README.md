# VMware Lab Setup

This directory tracks VMware Fusion host setup, VM lifecycle, network discovery and design, and repeatable rebuild procedures for the networking and DevSecOps lab.

## Current rebuild — 2026-12-24

The seven inventoried lab VM bundles, including their contained virtual disks and snapshots, have been deleted with the user's explicit authorization. The user accepts the loss of the previous Kubernetes/K3s and PostgreSQL/CNPG lab data.

**Current status:** VM teardown and filesystem verification are complete. VMware/macOS host networking has been inspected at a read-only baseline level; saved vmnet configuration and service/interface mapping still need review. No VMware virtual-network reset or host network change has been performed. No replacement VMs or lab networks have been created.

See the [Teardown README](teardown/README.md) for the detailed authorization, inventory, commands, results, deletion evidence, host preservation checks, and network inspection log.

## Documentation

- [Teardown and rebuild log](teardown/README.md) — authorization, original seven-VM inventory, shutdown-state verification, deletion, post-delete checks, and host-network baseline.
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
