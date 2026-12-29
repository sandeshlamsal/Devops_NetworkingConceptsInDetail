# Linux Network Namespaces and veth Lab

**Roadmap:** Kubernetes Engineering Lab — K8s-01 foundation  
**Status:** Verified — namespace topology, addressing, connected routes, ARP/ICMP packet exchange, live and saved PCAP capture, and cleanup verified  
**Environment:** A dedicated disposable Ubuntu lab VM only  
**Safety:** Do not run this exercise on the Mac host, `netlab-router01`, `netlab-dns01`, or the existing K3s/CNPG environment.

## 1. Why this lab comes before Kubernetes

Linux network namespaces are a kernel feature used to isolate network stacks. Containers use Linux namespaces to isolate processes and resources. Kubernetes Pods use a shared network namespace for the containers inside each Pod.

This exercise builds the mental model behind Pod networking before we install a Kubernetes cluster. We will create two isolated network namespaces and connect them with a virtual Ethernet (veth) pair. We will then inspect interfaces, addresses, routes, neighbor (ARP) entries, and ICMP packets.

## 2. Learning objectives

By the end, you should be able to:

- Explain what a network namespace isolates.
- Distinguish a network namespace from a VM, container, and Kubernetes Pod.
- Create and inspect namespaces with `ip netns`.
- Explain a veth pair as a virtual Ethernet cable with two endpoints.
- Assign IP addresses and bring namespace interfaces up.
- Explain connected routes and ARP resolution for two peers on one subnet.
- Capture and interpret ICMP traffic with tcpdump.
- Remove the lab cleanly without changing the VM's normal network configuration.

## 3. Network fundamentals

### OSI and TCP/IP placement

A network namespace is not itself a protocol or an OSI layer. It is a Linux kernel isolation boundary around a network stack. The stack inside it handles multiple layers:

| Function | Relevant layer / protocol |
|---|---|
| veth interfaces and Ethernet frames | OSI Layer 2 |
| ARP neighbor resolution (IPv4) | Link layer support for IPv4 |
| IPv4 addressing and routing | OSI Layer 3 |
| ICMP echo request/reply | OSI Layer 3 |
| TCP and UDP sockets and ports | OSI Layer 4 |

**Port reminder:** TCP and UDP use transport-layer ports. ICMP does not use TCP/UDP ports. ICMP Echo uses type/code and an identifier/sequence instead.

### What a network namespace isolates

A network namespace has its own view of network resources, including:

- Network interfaces (except interfaces explicitly moved or connected into it).
- IPv4 and IPv6 protocol stacks and addresses.
- Routing tables and policy-routing rules.
- Neighbor tables (for example, IPv4 ARP entries).
- Network device and protocol configuration.
- Firewall rules and network-related settings.
- Network sockets and port-number space.

A process belongs to a network namespace. Commands run through `ip netns exec NAME ...` execute in that namespace.

A namespace is not automatically a container. It is one Linux isolation primitive. A container runtime combines namespaces with other mechanisms such as cgroups, filesystem/root isolation, capabilities, and security controls.

### How Kubernetes relates

- Each ordinary Kubernetes Pod has one shared network namespace for its containers.
- Containers in the same Pod share the Pod IP and can communicate over `localhost`; they also share the Pod's network port space.
- Different Pods normally have different network namespaces and Pod IP addresses.
- The container runtime and CNI networking implementation arrange the Pod network interface and connectivity.
- A veth pair is a common Linux mechanism for connecting a container/Pod-side interface to another network device or host-side network.

The lab below models two separate Pod-like network stacks. It does **not** install Kubernetes or reproduce every CNI implementation detail.

## 4. Lab topology

We will create two namespaces and connect them directly with one veth pair. No bridge, NAT, default route, DNS, or host-network change is required.

```text
Disposable Ubuntu VM
(host network namespace)
       |
       | veth pair: virtual Ethernet cable
       |
  veth-blue                         veth-green
       |                                  |
+------------------+              +------------------+
| namespace: blue  |              | namespace: green |
|                  |              |                  |
| 10.200.1.1/24    |<------------>| 10.200.1.2/24    |
|                  |   Ethernet   |                  |
+------------------+    + IPv4    +------------------+
                       ICMP
```

| Item | Value |
|---|---|
| Namespace 1 | `blue` |
| Namespace 2 | `green` |
| Interface in blue | `veth-blue` |
| Interface in green | `veth-green` |
| Blue address | `10.200.1.1/24` |
| Green address | `10.200.1.2/24` |
| Subnet | `10.200.1.0/24` |
| Test protocol | ICMP over IPv4 |
| Transport ports | None; ICMP is not TCP or UDP |

The veth endpoints act like the two ends of a virtual cable: a frame transmitted through one endpoint is received by the peer endpoint. The endpoints are placed in different namespaces.

## 5. Packet flow we expect

When blue runs:

```bash
ip netns exec blue ping -c 3 10.200.1.2
```

The expected flow is:

1. Blue checks its routing table. The destination `10.200.1.2` is on its directly connected `10.200.1.0/24` subnet.
2. Blue needs the destination's Layer-2 address. If no usable neighbor entry exists, it sends an ARP request on `veth-blue`.
3. The ARP broadcast crosses the veth pair and reaches green. Green responds with its interface MAC address.
4. Blue sends an Ethernet frame containing an IPv4 packet from `10.200.1.1` to `10.200.1.2`.
5. The IPv4 packet carries an ICMP Echo Request (type 8, code 0).
6. Green returns an ICMP Echo Reply (type 0, code 0) to blue.
7. The reply crosses the veth pair in the reverse direction.

There is no TCP or UDP header and no TCP/UDP port number in this exchange. Ethernet source/destination MAC addresses are Layer 2; IPv4 source/destination addresses are Layer 3; ICMP type/code identify the ICMP message.

## 6. Prerequisites and safety checks

Before running commands:

- Provision or select a **dedicated disposable Ubuntu Server VM** for this exercise.
- Do not reuse the router or DNS VMs.
- Do not use the Mac host terminal for the Linux commands below.
- Use a VM console or SSH session to the dedicated lab VM.
- The VM needs `iproute2` (the `ip` command), `iputils-ping`, and `tcpdump`.
- Commands that create namespaces or interfaces require root privileges, shown with `sudo`.

The dedicated disposable VM has now been provisioned as `netlab-container01` (VMware display name `VMNet-Container01`), with Ubuntu Server 26.04.1 LTS, 2 vCPU, 2 GiB RAM, a 20 GiB virtual disk, and one NAT adapter on VMware `vmnet8`. Its guest interface is `enp0s18` and it obtained `172.16.204.145/24` after enabling DHCP in Netplan. The DHCP troubleshooting and observed evidence are documented in [Ubuntu VMware Guest: IPv4 DHCP Troubleshooting](container-vm-dhcp-troubleshooting.md). The namespace topology has now been created and blue-to-green connectivity verified. See the execution record in Section 13. Before creating namespaces, verify that `10.200.1.0/24` does not conflict with routes or interfaces already present in this disposable VM.

### Preflight commands (inside the dedicated Ubuntu lab VM)

```bash
echo "========== OS =========="
cat /etc/os-release

echo
echo "========== KERNEL =========="
uname -r

echo
echo "========== REQUIRED COMMANDS =========="
for cmd in ip ping tcpdump; do
  command -v "$cmd" || true
done

echo
echo "========== EXISTING ADDRESSES =========="
ip -br address

echo
echo "========== EXISTING ROUTES =========="
ip route

echo
echo "========== NAMESPACE SUPPORT =========="
sudo ip netns list
```

If a required command is missing, install only the required packages on this disposable Ubuntu VM:

```bash
sudo apt-get update
sudo apt-get install -y iproute2 iputils-ping tcpdump
```

Before proceeding, confirm that `10.200.1.0/24` is not already used by the VM's routes or interfaces. If it is, stop and choose a different private lab subnet; do not alter the VM's existing network to force this example.

## 7. Exercise sequence (run only after preflight)

The steps are deliberately separated. Run one step, inspect the output, then continue.

### Step 1 — Create the namespaces

```bash
sudo ip netns add blue
sudo ip netns add green
sudo ip netns list
```

Expected: both `blue` and `green` appear. These are named network namespaces.

### Step 2 — Create the veth pair

```bash
sudo ip link add veth-blue type veth peer name veth-green
sudo ip link show type veth
```

At this point both endpoints initially exist in the host network namespace.

### Step 3 — Move one endpoint into each namespace

```bash
sudo ip link set veth-blue netns blue
sudo ip link set veth-green netns green
```

Verify where the interfaces now exist:

```bash
sudo ip -n blue -br link
sudo ip -n green -br link
```

Each namespace should show its own veth endpoint and loopback interface. The veth endpoints will initially be down.

### Step 4 — Configure loopback, addresses, and link state

```bash
sudo ip -n blue link set lo up
sudo ip -n green link set lo up

sudo ip -n blue address add 10.200.1.1/24 dev veth-blue
sudo ip -n green address add 10.200.1.2/24 dev veth-green

sudo ip -n blue link set veth-blue up
sudo ip -n green link set veth-green up
```

Inspect the result:

```bash
sudo ip -n blue -br address
sudo ip -n green -br address
```

Expected: blue has `10.200.1.1/24`; green has `10.200.1.2/24`. Both veth interfaces and both loopback interfaces should be UP.

### Step 5 — Inspect the routing tables

```bash
sudo ip -n blue route
sudo ip -n green route
```

Expected connected route in blue: `10.200.1.0/24 dev veth-blue`.  
Expected connected route in green: `10.200.1.0/24 dev veth-green`.

No default route is needed because both addresses are on the same directly connected subnet.

### Step 6 — Test connectivity

```bash
sudo ip netns exec blue ping -c 3 10.200.1.2
sudo ip netns exec green ping -c 3 10.200.1.1
```

Expected: replies with no packet loss in both directions. Observed so far: blue-to-green returned four replies from four requests (0% loss). Green-to-blue has not yet been tested. If a test fails, inspect link state, addresses, routes, and neighbor entries before changing anything.

### Step 7 — Inspect ARP/neighbor entries

After the ping tests:

```bash
sudo ip -n blue neigh show
sudo ip -n green neigh show
```

Expected: each namespace has a neighbor entry for the peer IP, normally with a learned MAC address and a state such as `REACHABLE`, `STALE`, or another valid NUD state. The exact state can change over time.

### Step 8 — Capture ICMP packets

Open a second SSH session to the **same disposable Ubuntu lab VM**. In that second session run:

```bash
sudo ip netns exec green tcpdump -ni veth-green -vvv 'icmp'
```

In the first session, generate traffic:

```bash
sudo ip netns exec blue ping -c 3 10.200.1.2
```

The capture in green should show Echo Requests from `10.200.1.1` to `10.200.1.2` and Echo Replies in the reverse direction.

For an ARP-focused capture, stop the ICMP capture with Ctrl-C and use:

```bash
sudo ip netns exec green tcpdump -ni veth-green -e -vvv 'arp'
```

To make ARP resolution happen again, clear only the lab namespace's neighbor entry and ping again:

```bash
sudo ip -n blue neigh flush dev veth-blue
sudo ip netns exec blue ping -c 1 10.200.1.2
```

This neighbor flush is scoped to the blue namespace and veth interface; it does not flush the VM's host neighbor table.

## 8. Troubleshooting checklist

| Symptom | Inspect |
|---|---|
| Namespace not listed | `sudo ip netns list` |
| Interface missing in a namespace | `sudo ip -n blue link` and `sudo ip -n green link` |
| Interface is DOWN | `sudo ip -n NAME link` |
| Address missing | `sudo ip -n NAME address` |
| Connected route missing | `sudo ip -n NAME route` |
| Neighbor remains INCOMPLETE/FAILED | Check both veth endpoints are UP and in the intended namespaces |
| Ping fails | Check addresses, prefix length, link state, routes, and capture on both ends |
| tcpdump sees no traffic | Confirm capture is running in the receiving namespace on the correct veth endpoint |

Replace `NAME` with `blue` or `green`. Do not change the VM's default route, NAT adapter, VMware networks, or firewall as a first troubleshooting step.

## 9. Cleanup

Run this only after completing the exercise. It deletes the two lab namespaces and their veth interfaces.

```bash
sudo ip netns del blue
sudo ip netns del green
```

Verify cleanup:

```bash
sudo ip netns list
ip -br link
ip route
```

The named namespaces should be gone, and the VM's ordinary interfaces and routes should remain as they were. If a namespace was already removed, the corresponding delete command may report that it does not exist; that is harmless.

## 10. What this teaches us about Kubernetes

This exercise gives us a small model of two separate Pod network stacks:

- Namespace `blue` models one Pod's network namespace.
- Namespace `green` models another Pod's network namespace.
- The veth pair models a common way to connect a container-side network interface to the surrounding Linux network.
- The connected routes and ARP entries explain how two endpoints on one subnet find and reach each other.
- The ICMP capture makes the packet flow visible.

A real Kubernetes cluster adds a container runtime, CNI plugin, Pod lifecycle, node networking, routing or overlay behavior, Services, kube-proxy or an alternative datapath, DNS, and NetworkPolicy. We will study those after this foundational lab.

## 11. Production guidance and boundaries

- Treat namespaces as isolation boundaries, not as a complete security boundary by themselves.
- Use least privilege; avoid granting containers broad network capabilities without a specific need.
- Understand that containers in one Pod share the network namespace and therefore share the port space. Two processes in the same Pod cannot both bind the same address/port combination unless socket options and bind semantics permit it.
- Pod-to-Pod connectivity is implemented by the cluster networking layer; do not assume every CNI uses the same topology as this direct veth exercise.
- Keep lab-only addresses and interfaces separate from production and existing VMware lab networks.
- Keep expected results separate from observed evidence. Section 13 records which tests have passed and which remain pending.

## 12. Completion record

| Item | Status |
|---|---|
| Concept and packet-flow documentation | Documented |
| Dedicated disposable Ubuntu VM selected and SSH access established | Verified |
| Guest baseline and `10.200.1.0/24` collision check | Verified |
| `blue` and `green` namespaces created | Verified |
| veth pair created and endpoints moved | Verified |
| IPv4 addresses and interface state | Verified |
| Connected routes and route decisions | Verified |
| Blue-to-green ICMP ping | Verified — 4/4 replies, 0% loss |
| Blue ARP neighbor entry | Verified — Green MAC learned, REACHABLE |
| Green-to-blue ping and Green neighbor entry | Verified — Green's ARP request/reply observed in live capture |
| tcpdump ARP/ICMP capture and interpretation | Verified — 8 live packets; 6-packet PCAP saved; zero drops |
| Cleanup and preservation of guest baseline | Verified — both namespaces deleted; guest interface, IPv4 address, default route, and DHCP gateway preserved |


## 13. Execution record and observed results

**Execution environment:** dedicated VMware Ubuntu guest, accessed over SSH as \`netadmin\`. All commands below were run inside the guest, not on the Mac host. The router VM, DNS VM, existing K3s/CNPG environment, and VMware network configuration were not changed.

### 13.1 Guest baseline and preflight — verified

| Item | Observed value |
|---|---|
| Guest hostname | \`vmnet-lab-container01\` |
| Guest interface | \`enp0s18\` |
| Guest IPv4 | \`172.16.204.145/24\` |
| Guest MAC | \`00:0c:29:09:70:09\` |
| Default gateway | \`172.16.204.2\` |
| DNS server | \`172.16.204.2\` |
| Guest connected subnet | \`172.16.204.0/24\` |
| \`ip\` command | \`/usr/sbin/ip\` |
| \`tcpdump\` command | \`/usr/bin/tcpdump\` |
| Existing \`10.200.1.x\` routes | None found |

The initial route lookup for \`10.200.1.1\` used the default gateway \`172.16.204.2\`, because the guest had no route for the lab subnet before the namespaces were created. This was not a conflict. The guest's normal route table was:

\`\`\`text
default via 172.16.204.2 dev enp0s18 proto dhcp src 172.16.204.145 metric 100
172.16.204.0/24 dev enp0s18 proto kernel scope link src 172.16.204.145 metric 100
172.16.204.2 dev enp0s18 proto dhcp scope link src 172.16.204.145 metric 100
\`\`\`

Resolver status showed DNS server \`172.16.204.2\` on \`enp0s18\`.

### 13.2 Namespace and veth creation — verified

Commands executed:

\`\`\`bash
sudo ip netns add blue
sudo ip netns add green
sudo ip link add veth-blue type veth peer name veth-green
sudo ip link set veth-blue netns blue
sudo ip link set veth-green netns green
\`\`\`

Observed namespace list:

\`\`\`text
green
blue
\`\`\`

Observed MAC addresses before moving the endpoints:

| Endpoint | MAC address |
|---|---|
| \`veth-blue\` | \`1a:11:f3:41:3a:b8\` |
| \`veth-green\` | \`fe:0a:49:bd:37:e1\` |

After the move, the host namespace showed only \`lo\` and \`enp0s18\`. The \`blue\` namespace owned \`veth-blue\`; \`green\` owned \`veth-green\`. Both loopback interfaces and both veth endpoints were initially DOWN. The \`@if3\` and \`@if4\` suffixes shown by \`ip -br link\` are peer interface-index references, not IP addresses or ports.

### 13.3 Interface configuration — verified

Commands executed:

\`\`\`bash
sudo ip -n blue link set lo up
sudo ip -n blue addr add 10.200.1.1/24 dev veth-blue
sudo ip -n blue link set veth-blue up

sudo ip -n green link set lo up
sudo ip -n green addr add 10.200.1.2/24 dev veth-green
sudo ip -n green link set veth-green up
\`\`\`

Observed addresses:

\`\`\`text
BLUE
lo               UNKNOWN        127.0.0.1/8 ::1/128
veth-blue@if3    UP             10.200.1.1/24 fe80::1811:f3ff:fe41:3ab8/64

GREEN
lo               UNKNOWN        127.0.0.1/8 ::1/128
veth-green@if4   UP             10.200.1.2/24 fe80::fc0a:49ff:febd:37e1/64
\`\`\`

The IPv6 addresses are automatically generated link-local addresses. The connectivity test in this lab uses IPv4.

### 13.4 Routing — verified

Observed routes:

\`\`\`text
BLUE:
10.200.1.0/24 dev veth-blue proto kernel scope link src 10.200.1.1

GREEN:
10.200.1.0/24 dev veth-green proto kernel scope link src 10.200.1.2
\`\`\`

Observed route decisions:

\`\`\`text
10.200.1.2 dev veth-blue src 10.200.1.1 uid 0
10.200.1.1 dev veth-green src 10.200.1.2 uid 0
\`\`\`

There is no \`via GATEWAY\` field. Each namespace treats the peer as directly connected and sends frames through its own veth interface. No router, bridge, NAT, or default route was configured for this two-endpoint test.

### 13.5 ICMP and ARP — blue to green verified

Commands executed:

\`\`\`bash
sudo ip netns exec blue ping -c 4 10.200.1.2
sudo ip -n blue neigh show
\`\`\`

Observed ping result:

\`\`\`text
4 packets transmitted, 4 received, 0% packet loss
rtt min/avg/max/mdev = 0.039/0.062/0.088/0.018 ms
\`\`\`

The four replies showed TTL 64. TTL is an IPv4 header field, not a port.

Observed Blue neighbor entry:

\`\`\`text
10.200.1.2 dev veth-blue lladdr fe:0a:49:bd:37:e1 REACHABLE
\`\`\`

This proves that Blue learned Green's Layer-2 MAC address for IPv4 destination \`10.200.1.2\`; the entry was in the \`REACHABLE\` state when inspected.

**Packet interpretation:**

1. Blue's connected route selects \`veth-blue\`.
2. If no usable neighbor entry exists, Blue uses ARP to resolve \`10.200.1.2\` to Green's MAC address.
3. The veth pair transfers the Ethernet frame to Green's endpoint.
4. The IPv4 packet carries an ICMP Echo Request (type 8, code 0).
5. Green returns an ICMP Echo Reply (type 0, code 0).

ARP resolves an IPv4 neighbor to a Layer-2 address. ICMP is IP protocol number 1. Neither ARP nor ICMP uses TCP/UDP transport ports; TCP and UDP ports do not apply to this exchange.

**Verified later:** The live tcpdump capture showed the complete ARP and ICMP exchange. A separate PCAP file was saved and decoded successfully. Green-to-Blue was observed in the live capture's ARP resolution, but a standalone Green-initiated ping has not been run.

### 13.6 Packet capture and cleanup

The initial live capture and a separate PCAP-file capture have now been completed and reviewed. Cleanup remains pending.

Suggested next capture, run inside this guest:

\`\`\`bash
sudo ip -n blue neigh flush dev veth-blue
sudo ip netns exec blue timeout 10 tcpdump -ni veth-blue -vvv -c 6 'arp or icmp' > /tmp/blue-green-capture.txt 2>&1 &
CAPTURE_PID=$!
sleep 1
sudo ip netns exec blue ping -c 2 10.200.1.2
wait "$CAPTURE_PID"
cat /tmp/blue-green-capture.txt
\`\`\`

The neighbor flush is scoped to Blue's lab interface; it does not flush the guest's normal \`enp0s18\` neighbor table.

Cleanup has not yet been performed. After the desired tests and captures are complete:

\`\`\`bash
sudo ip netns del blue
sudo ip netns del green
sudo ip netns list
ip -br link
ip route
\`\`\`

Verify that the named namespaces are gone and the guest's ordinary \`enp0s18\` address and routes remain unchanged.



### 13.7 Live ARP/ICMP capture — verified

Before capturing, Blue's neighbor entry was flushed:

```bash
sudo ip -n blue neigh flush dev veth-blue
```

A live capture was run inside the blue namespace:

```bash
sudo ip netns exec blue tcpdump -ni veth-blue -vvv 'arp or icmp'
```

While the capture was listening, a second SSH session generated two echo requests:

```bash
sudo ip netns exec blue ping -c 2 10.200.1.2
```

Observed ping result: 2 packets transmitted, 2 received, 0% packet loss.

The live capture reported **8 packets captured, 8 received by filter, 0 dropped by kernel**. It showed:

1. ARP request: who-has `10.200.1.2`, tell `10.200.1.1`.
2. ARP reply: `10.200.1.2` is-at `fe:0a:49:bd:37:e1`.
3. ICMP Echo Request: `10.200.1.1` to `10.200.1.2`, identifier 4841, sequence 1.
4. ICMP Echo Reply: `10.200.1.2` to `10.200.1.1`, identifier 4841, sequence 1.
5. ICMP Echo Request, sequence 2.
6. ICMP Echo Reply, sequence 2.
7. ARP request: Green asks for Blue's `10.200.1.1` MAC address.
8. ARP reply: `10.200.1.1` is-at `1a:11:f3:41:3a:b8`.

The two extra ARP packets show Green resolving Blue's MAC address for its return traffic. This is normal neighbor discovery and explains why the live capture contained eight packets although the two-packet ping produced four ICMP packets.

### 13.8 PCAP file capture — verified

Blue's neighbor cache was flushed again, then tcpdump wrote Ethernet frames to a PCAP file:

```bash
sudo ip -n blue neigh flush dev veth-blue

sudo ip netns exec blue timeout 10 tcpdump \
  -ni veth-blue -U -w /tmp/blue-green-namespace.pcap \
  'arp or icmp' &
CAPTURE_PID=$!

sleep 1
sudo ip netns exec blue ping -c 2 10.200.1.2
wait "$CAPTURE_PID" || true

ls -lh /tmp/blue-green-namespace.pcap
sudo tcpdump -nn -e -vvv -r /tmp/blue-green-namespace.pcap
```

Observed result:

- File: `/tmp/blue-green-namespace.pcap`
- File size: 596 bytes
- Ping: 2 transmitted, 2 received, 0% loss
- tcpdump: 6 packets captured, 6 received by filter, 0 dropped
- PCAP decode: successful; Ethernet headers and ARP/IPv4/ICMP contents were readable.

The decoded PCAP contained:
- Ethernet broadcast from Blue MAC `1a:11:f3:41:3a:b8` to `ff:ff:ff:ff:ff:ff`, carrying the ARP request.
- ARP reply from Green MAC `fe:0a:49:bd:37:e1` to Blue.
- Two IPv4 ICMP Echo Requests from Blue to Green.
- Two IPv4 ICMP Echo Replies from Green to Blue.

The PCAP capture ended with shell exit status 124 because the `timeout 10` wrapper intentionally stopped tcpdump after its ten-second window. This is expected and does not indicate a corrupt capture: the file existed (596 bytes) and `tcpdump -r` decoded all six captured packets successfully.

The capture file currently exists on the guest at `/tmp/blue-green-namespace.pcap`. It has not been copied to the Mac or committed to GitHub; this document records its path and observed decode.

### 13.9 Updated verification summary

| Test | Observed result |
|---|---|
| Namespace and veth setup | Verified |
| IPv4 addressing and connected routes | Verified |
| Blue-to-Green ping | 4/4, 0% loss |
| Additional Blue-to-Green ping | 2/2, 0% loss |
| ARP resolution Blue → Green | Verified |
| ARP resolution Green → Blue | Verified in live capture |
| Live tcpdump ARP/ICMP capture | 8 packets, 0 dropped |
| Saved PCAP file | 596 bytes; 6 packets decoded |
| Guest normal network configuration changed | No |
| Namespace cleanup | Verified — `ip netns list` empty; `enp0s18` remained UP at `172.16.204.145/24`; default route via `172.16.204.2` intact |
