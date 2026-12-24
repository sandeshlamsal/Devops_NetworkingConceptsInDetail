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
