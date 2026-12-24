# VMware Lab Setup

This directory tracks VMware Fusion host setup, VM lifecycle, network design, and repeatable rebuild procedures for the networking and DevSecOps lab.

## Current rebuild

The lab reset began on **2026-12-24**. The user explicitly authorized deletion of all VMware VMs, virtual disks, and snapshots, and accepts losing the existing Kubernetes/K3s and PostgreSQL/CNPG lab data.

The teardown is not yet complete. See the [Teardown README](teardown/README.md) for the observed inventory and execution log.

## Documentation

- [Teardown and rebuild log](teardown/README.md) — observed inventory, authorization, shutdown, deletion, and verification record.
- Future setup records will document VMware networking, VM specifications, guest installation, provisioning, and validation.

## Operating rules

1. Keep VMware Fusion installed unless a separate decision is made.
2. Preserve macOS, personal files, Homebrew, MacPorts, Tailscale, and Remote Login unless explicitly included in a later scope.
3. Record actual host and VMware configuration before changing it.
4. Do not report a shutdown, deletion, or cleanup as complete until command output verifies it.
5. Record exact VM names, disk locations, network assignments, resource settings, commands, and observed results.
6. Keep implemented lab facts separate from proposed architecture and production guidance.
7. Rebuild in small phases and validate each phase before continuing.

## Planned documentation

As the environment is rebuilt, add:

- VMware host and Fusion version inventory.
- Virtual network inventory and selected isolated lab subnet.
- VM inventory with CPU, memory, disk, firmware, NICs, and network assignments.
- Ubuntu installation and base provisioning steps.
- Snapshot and backup policy.
- Teardown and clean-rebuild verification.
