# VMware Teardown — Fresh Lab Rebuild

**Date:** 2026-12-24  
**Status:** Seven lab VM bundles deleted and filesystem verification passed; host networking verification remains pending.  
**Scope authorized by user:** Delete all VMware VMs, virtual disks, and snapshots. The user accepts losing the existing Kubernetes/K3s and PostgreSQL/CNPG lab data.

## 1. Objective and scope

Reset the VMware virtual-machine environment so the networking and DevSecOps lab can be recreated from a clean VM baseline.

### Included in the authorized deletion

- All VMware virtual machines in the current lab inventory.
- VM virtual disks, including VMDK files.
- VM snapshots and VM-specific supporting files contained in the VM bundles.
- Existing K3s control-plane/worker and API load-balancer VMs.
- Existing guest operating systems and their lab data, including Kubernetes and PostgreSQL/CNPG data.

### Explicitly not included

- VMware Fusion application.
- macOS and personal files outside the VM bundles.
- Homebrew and MacPorts installations.
- Tailscale.
- macOS Remote Login / SSH configuration.
- General macOS network configuration.

Do not remove VMware virtual network interfaces or alter host networking as part of VM deletion unless a separate inventory and approval specifically covers those changes.

## 2. Initial host observations

The following facts were observed from the user's Mac Terminal on 2026-12-24:

| Check | Observed result |
|---|---|
| macOS Remote Login | On; command returned: Remote Login: On |
| VMware CLI version command | vmware -v returned zsh: command not found: vmware; this does not establish that Fusion is absent |
| VMware vmrun | Available at /Applications/VMware Fusion.app/Contents/Library/vmrun |
| Running VM count | 7 |
| VM bundle directory | $HOME/Virtual Machines.localized |
| Reported directory usage | 50G |

The VM inventory below came from the successful vmrun list and filesystem find commands.

## 3. VM inventory captured

All seven VMs were reported as running:

| VM bundle | VMX file | Initial state |
|---|---|---|
| K3s-api-lb.vmwarevm | K3s-api-lb.vmx | Running |
| Worker1.vmwarevm | Worker1.vmx | Running |
| Server3.vmwarevm | Server3.vmx | Running |
| Server2.vmwarevm | Server2.vmx | Running |
| Worker2.vmwarevm | Worker2.vmx | Running |
| Worker3.vmwarevm | Worker3.vmx | Running |
| Ubuntu 64-bit Server 26.04.1.vmwarevm | Ubuntu 64-bit Server 26.04.1.vmx | Running |

Full VMX paths observed:

~~~~text
/Users/sandeshlamsal/Virtual Machines.localized/K3s-api-lb.vmwarevm/K3s-api-lb.vmx
/Users/sandeshlamsal/Virtual Machines.localized/Worker1.vmwarevm/Worker1.vmx
/Users/sandeshlamsal/Virtual Machines.localized/Server3.vmwarevm/Server3.vmx
/Users/sandeshlamsal/Virtual Machines.localized/Server2.vmwarevm/Server2.vmx
/Users/sandeshlamsal/Virtual Machines.localized/Worker2.vmwarevm/Worker2.vmx
/Users/sandeshlamsal/Virtual Machines.localized/Worker3.vmwarevm/Worker3.vmx
/Users/sandeshlamsal/Virtual Machines.localized/Ubuntu 64-bit Server 26.04.1.vmwarevm/Ubuntu 64-bit Server 26.04.1.vmx
~~~~

## 4. Commands already run

The user ran the following checks:

~~~~bash
sudo systemsetup -getremotelogin

vmware -v

/Applications/VMware\ Fusion.app/Contents/Library/vmrun list

find "$HOME/Virtual Machines.localized" \
  -type f -name "*.vmx" -print

find "$HOME/Virtual Machines.localized" \
  -maxdepth 2 -type d -name "*.vmwarevm" -print

du -sh "$HOME/Virtual Machines.localized" 2>/dev/null
~~~~

Observed key output:

~~~~text
Remote Login: On
zsh: command not found: vmware
Total running VMs: 7
50G    /Users/sandeshlamsal/Virtual Machines.localized
~~~~

The full VMX list is recorded in section 3.

## 5. Teardown execution log

| Step | Action | Status |
|---|---|---|
| 1 | Confirm user authorization for deletion of all VMware VMs, disks, and snapshots, including loss of K3s/CNPG data | Complete |
| 2 | Capture running VM inventory and VM bundle paths | Complete |
| 3 | Check running VM state before shutdown | Complete — all seven already powered off; individual soft-stop commands returned “not powered on” |
| 4 | Verify vmrun list reports zero running VMs | Complete — `Total running VMs: 0` |
| 5 | Inspect VM bundles, VMX files, virtual disks, and snapshot metadata | Complete — seven bundles and their contents inventoried; 50G before deletion |
| 6 | Delete the seven VM bundles and their contained virtual disks/snapshots | Complete — user typed `DELETE`; all seven exact bundles removed |
| 7 | Verify no VM bundles or VMX files remain in the target lab directory | Complete — no bundle paths printed; directory usage 32K |
| 8 | Verify VMware Fusion remains installed and macOS Remote Login/Tailscale remain available | Partially verified — Fusion app exists; Remote Login On; Tailscale status command works and shows iPhone active; client/server version mismatch warning observed |

**Execution evidence (2026-12-24):** `vmrun list` reported `Total running VMs: 0` before deletion. The seven exact bundles were then listed, the user explicitly entered `DELETE`, and the removal loop completed for all seven. The final `find "$VM_DIR" -maxdepth 1 -type d -name "*.vmwarevm" -print` produced no paths. `du -sh "$VM_DIR"` reported `32K`. The graceful-stop attempts reported that each VM was not powered on; this was consistent with the zero-running-VM verification, not a failed shutdown of a running guest. The home-directory scan found no additional `.vmwarevm` bundles. Three `.vmx` files under `~/.Trash/VMware Fusion.app/Contents/Resources/` were identified as VMware application template/importer files and were deliberately left untouched.

## 6. Graceful shutdown — historical procedure

Use the full vmrun path because vmware is not on the user's shell PATH.

First request graceful shutdown of each VM:

~~~~bash
VMRUN="/Applications/VMware Fusion.app/Contents/Library/vmrun"
VM_DIR="$HOME/Virtual Machines.localized"

for VMX in \
  "$VM_DIR/K3s-api-lb.vmwarevm/K3s-api-lb.vmx" \
  "$VM_DIR/Worker1.vmwarevm/Worker1.vmx" \
  "$VM_DIR/Server3.vmwarevm/Server3.vmx" \
  "$VM_DIR/Server2.vmwarevm/Server2.vmx" \
  "$VM_DIR/Worker2.vmwarevm/Worker2.vmx" \
  "$VM_DIR/Worker3.vmwarevm/Worker3.vmx" \
  "$VM_DIR/Ubuntu 64-bit Server 26.04.1.vmwarevm/Ubuntu 64-bit Server 26.04.1.vmx"
do
  echo
  echo "===== Graceful shutdown: $(basename "$(dirname "$VMX")") ====="
  "$VMRUN" stop "$VMX" soft
done

echo
echo "===== RUNNING VM CHECK ====="
"$VMRUN" list
~~~~

If a guest does not shut down, stop and inspect the error. Do not immediately force power off. After shutdown, verify that the running VM count is zero before proceeding.

## 7. Deletion and verification policy — completed for the seven inventoried bundles

The following procedure was executed for the seven inventoried bundles:

1. Re-check the exact seven VM bundle paths.
2. Check for any additional VM bundles or registered VMs not present in the initial inventory.
3. Confirm the deletion target is only $HOME/Virtual Machines.localized and that the listed bundles are the intended lab VMs.
4. Remove the confirmed VM bundles, which contain their VM configuration, virtual disks, snapshots, and related VM files.
5. Do not use a broad wildcard deletion against the home directory or the VMware application directory.
6. Re-run filesystem checks and vmrun list; record actual output and remaining storage.

The user executed the deletion command after reviewing the seven exact targets and explicitly confirming with `DELETE`.

## 8. Clean-state acceptance criteria

The VM deletion portion is complete. Overall host cleanup remains subject to the remaining checks below:

- vmrun list reports zero running VMs.
- The seven inventoried VM bundles are absent from ~/Virtual Machines.localized.
- No VMX files remain in the target lab directory.
- No VM disk or snapshot files belonging to these seven bundles remain there.
- VMware Fusion application remains installed.
- macOS Remote Login remains On, unless the user changes it separately.
- Tailscale and host networking remain untouched and functional.

## 9. Post-deletion host verification (2026-12-24)

The user ran the following checks after VM deletion:

~~~~bash
ls -ld "/Applications/VMware Fusion.app"
sudo systemsetup -getremotelogin
tailscale status
find "$HOME/Virtual Machines.localized" -maxdepth 1 -type d -name "*.vmwarevm" -print
du -sh "$HOME/Virtual Machines.localized"
~~~~

Observed results:

| Check | Result |
|---|---|
| VMware Fusion application path | Present: `/Applications/VMware Fusion.app` |
| macOS Remote Login | On |
| Tailscale CLI | Runs and returns status |
| Tailscale Mac client/server versions | Warning: client `1.96.4-t41cb72f27` differs from tailscaled server `1.106.4-t88274021a-g0d21e28df` |
| Tailscale iPhone peer | Listed active; direct connection shown from `192.168.1.213:41641` |
| Old K3s worker peer | Listed offline; last seen 5 days ago |
| Remaining VM bundles in target directory | None printed |
| Target directory usage | 32K |

The Tailscale version warning is recorded as an observation, not treated as a confirmed connectivity failure. The old worker peer is expected to be offline after its VM was deleted. Tailscale should be checked/updated separately if needed; do not remove or reset Tailscale as part of this VMware VM teardown.

## 10. Rebuild boundary

After teardown verification, create a new VMware setup baseline before deploying guests:

- Inspect VMware virtual networks and host routes.
- Choose an isolated, non-overlapping subnet.
- Define VM names, CPU, RAM, disk, firmware, NIC count, and network assignments.
- Build the networking core first, then add optional router/DNS/proxy guests.
- Add Kubernetes and security-focused environments in later phases.
- Capture exact commands, configuration, and test output as each phase is implemented.

Planned settings must remain labeled as planned until deployed and tested.
