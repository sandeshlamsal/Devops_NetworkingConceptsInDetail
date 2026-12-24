# VMware Fusion Networking Recovery — Final Checklist

**Date:** 2026-12-24  
**Fusion version:** 26.5.0 (build 25993742)  
**Scope:** VMware Fusion host networking recovery after the lab VM teardown.

This record separates verified results from checks that are still pending. It does not claim that VMware networking is fully operational until host adapter visibility and connectivity have been verified.

## 1. Verified baseline and preservation

- The seven old lab VM bundles were deleted with explicit authorization; VMware Fusion remains installed.
- The saved VMware network configuration was backed up at:
  `~/Documents/VMware-Network-Backup-2026-12-24`
- Existing VMnet configuration was preserved:
  - VMnet1 subnet: `172.16.249.0/24`
  - VMnet8 subnet: `172.16.204.0/24`
  - VMnet8 NAT gateway: `172.16.204.2`
  - VMnet8 host adapter address in saved NAT configuration: `172.16.204.1`
  - VMnet8 DHCP pool in saved configuration: `172.16.204.128–172.16.204.254`
- The global VMware networking configuration enables DHCP and host virtual adapters for VMnet1 and VMnet8, and NAT for VMnet8.
- No home-LAN, Tailscale, macOS route, or other general host-network settings were intentionally changed during this recovery.

## 2. Recovery actions performed

The bundled Fusion startup mechanism was inspected before use:

- `Contents/Library/services/services.sh` was reviewed.
- The bundled `Open VMware Fusion Services` launcher was confirmed to exist, be executable, and carry a valid VMware Developer ID signature.
- The bundled `MountHelper`, `DiskHelper`, and `IDHelper` executables and their launch-daemon property lists were present.
- VMware Fusion was quit normally before starting services.
- The following supported bundled launcher was invoked with administrator privileges:

```bash
sudo "/Applications/VMware Fusion.app/Contents/Library/services/Open VMware Fusion Services"
```

The launcher returned:

```text
2026-12-24T13:45:18.376| ServiceImpl_Opener: PID 13566
```

A subsequent process check found no process with PID 13566, consistent with the launcher process having exited. This alone is not a service-health test.

## 3. Verified service results after startup

Command used:

```bash
sudo "/Applications/VMware Fusion.app/Contents/Library/vmnet-cli" --verbose --status
```

Observed output:

```text
Features configured on vmnet0 are:    Bridge
Features configured on vmnet1 are: subnet DHCP   HostOnlyAdapter
Runtime features on vmnet1 are: DHCP
DHCP service on vmnet1 is running
Hostonly virtual adapter on vmnet1 is disabled
Features configured on vmnet8 are: subnet DHCP NAT  HostOnlyAdapter
Runtime features on vmnet8 are: DHCP NAT
DHCP service on vmnet8 is running
NAT service on vmnet8 is running
Hostonly virtual adapter on vmnet8 is disabled
Some/All of the configured services are not running
```

Helper installation and launchd registration checks showed:

- `/Library/PrivilegedHelperTools/com.vmware.MountHelper` present.
- `/Library/PrivilegedHelperTools/com.vmware.DiskHelper` present.
- `/Library/PrivilegedHelperTools/com.vmware.IDHelper` present.
- `launchctl list` showed `com.vmware.MountHelper`, `com.vmware.DiskHelper`, and `com.vmware.IDHelper` registered. Their displayed PIDs were `-`; do not interpret registration alone as proof of every helper operation.

**Confirmed recovery:** VMnet1 DHCP is running; VMnet8 DHCP and NAT are running.

**Not yet confirmed:** Host-only virtual adapters are reported disabled on both VMnet1 and VMnet8. The filtered `ifconfig` check returned no `vmnet*` interfaces. Therefore, full host-to-VMnet connectivity is not yet established.

## 4. Pending final verification checklist

Run these read-only checks before reopening Fusion or creating replacement VMs:

```bash
c

echo "========== VMNET PROCESSES =========="
ps aux | grep -E '[v]mnet-(dhcpd|natd|bridge|netifup)'

echo
echo "========== VMNET8 GATEWAY =========="
ping -c 3 -W 1000 172.16.204.2

echo
echo "========== VMNET1 HOST ADDRESS =========="
ping -c 3 -W 1000 172.16.249.1

echo
echo "========== ROUTE TO VMNET8 =========="
route -n get 172.16.204.2

echo
echo "========== ROUTE TO VMNET1 =========="
route -n get 172.16.249.1

echo
echo "========== VMWARE NAT CONFIG =========="
grep -n -E 'useMacosVmnetVirtApi|ip =|netmask|device' \
  "/Library/Preferences/VMware Fusion/vmnet8/nat.conf"

echo
echo "========== VMNET INTERFACES =========="
ifconfig | grep -A 5 -E '^vmnet[0-9]+:' || true

echo
echo "========== FINAL VMNET STATUS =========="
sudo "/Applications/VMware Fusion.app/Contents/Library/vmnet-cli" --verbose --status
```

Record the complete output. A failed ping alone does not identify the cause; correlate it with interface state, route lookup, daemon processes, and VMware's own status.

### Completion criteria

- [ ] VMnet1 DHCP remains running.
- [ ] VMnet8 DHCP remains running.
- [ ] VMnet8 NAT remains running.
- [ ] VMware host-only adapter state is understood and, if required for the chosen design, enabled through a supported and reviewed procedure.
- [ ] Expected host virtual interfaces are visible, or Fusion's current networking architecture is otherwise verified to provide the required host connectivity.
- [ ] Route lookups for `172.16.249.1` and `172.16.204.2` select the expected VMware paths rather than the home default route.
- [ ] Connectivity tests and their limitations are recorded.
- [ ] A final status capture is saved.

## 5. Safety and next-step rules

- Do not run `vmnet-cli --configure` again as a troubleshooting shortcut; it can reconfigure VMware networking.
- Do not repeatedly run `vmnet-cli --start` or manually launch DHCP/NAT daemons while diagnosing the remaining adapter issue.
- Do not manually copy privileged helpers, create launch-daemon files, or edit generated DHCP/NAT configuration.
- Do not change the home router, Tailscale, macOS routes, or host network interfaces as part of this VMware-only recovery.
- Keep the backup directory intact.
- If the adapter issue persists, inspect the relevant Fusion logs and supported configuration path before authorizing another change.

## 6. Current recovery status

**Partial recovery — DHCP and NAT services are running; host adapter and route/connectivity verification remain open.**

Do not mark VMware networking fully recovered, and do not begin VM provisioning, until the pending checks above are reviewed and the intended lab network path is demonstrated.
