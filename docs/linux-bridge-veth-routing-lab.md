# Linux Bridge, veth, Network Namespaces, and Routing Lab

**Status: implemented and verified on \`netlab-container01\`.** This document records the observed lab, not a production network design. The four namespaces and two bridges remain configured at the end of the recorded session; cleanup has not been performed.

## 1. Objectives

Build a small Linux network from kernel primitives and prove the difference between:

- Layer 2 Ethernet switching by a Linux bridge.
- Layer 3 IPv4 forwarding by a router namespace.
- A veth pair as a virtual Ethernet cable between network namespaces.
- ARP neighbor discovery versus a bridge forwarding database (FDB).
- A host namespace versus isolated network namespaces.
- Packet capture at an endpoint, bridge, and router boundary.

This is the conventional bridge/veth comparison to the earlier rootless Podman pasta networking lab. It is also a useful foundation for understanding how container network namespaces and CNI implementations connect workloads.

## 2. Environment and safety boundary

Run commands on the Ubuntu guest, not on the Mac:

~~~bash
ssh netadmin@172.16.204.145
~~~

Guest: Ubuntu Server 26.04.1 LTS, hostname netlab-container01, user netadmin.

Host-side management interface and route, verified at the end:

~~~text
enp0s18 UP 172.16.204.145/24
default via 172.16.204.2 dev enp0s18
net.ipv4.ip_forward = 0
~~~

The lab deliberately leaves host IPv4 forwarding disabled. Routing is enabled only inside the isolated router namespace. No VMware network, DHCP, NAT, host route, or host firewall change was part of this exercise. Preserve this boundary.

## 3. Topology

~~~text
Network A: 10.200.1.0/24                     Network B: 10.200.2.0/24

blue                    green                         outside
10.200.1.10             10.200.1.20                   10.200.2.10
    |                       |                              |
blue-eth0               green-eth0                    outside-eth0
    | veth pair             | veth pair                    | veth pair
veth-blue               veth-green                    veth-outside
    |                       |                              |
    +----------- br-lab0    |              br-lab1 --------+
                  |         |                 |
                  | veth-router-a             | veth-router-b
                  |                           |
              router-eth0                 router-eth1
              10.200.1.254                10.200.2.254
                    \                       /
                     +--- router namespace-+
~~~

The host namespace owns br-lab0 and br-lab1. The endpoint interfaces live in their respective network namespaces. Each veth pair behaves like a virtual cable: a frame transmitted at one endpoint is received at its peer.

### Addressing and interfaces

| Namespace | Interface | IPv4 address | Default gateway |
|---|---|---|---|
| Host | br-lab0 | 10.200.1.1/24 | Not a gateway for these endpoints |
| blue | blue-eth0 | 10.200.1.10/24 | 10.200.1.254 |
| green | green-eth0 | 10.200.1.20/24 | 10.200.1.254 |
| router | router-eth0 | 10.200.1.254/24 | Connected route |
| router | router-eth1 | 10.200.2.254/24 | Connected route |
| outside | outside-eth0 | 10.200.2.10/24 | 10.200.2.254 |

br-lab1 has no IPv4 address; it is an L2-only bridge. The address 10.200.1.1 belongs to the host-side bridge interface. It is not the endpoint default gateway; the router address is 10.200.1.254.

### Observed MAC addresses

| Endpoint | MAC address |
|---|---|
| blue-eth0 | 3e:60:e4:e7:b9:22 |
| green-eth0 | ce:c8:dd:43:5c:e1 |
| router-eth0 | fa:f8:7f:a8:80:e2 |
| router-eth1 | 5a:69:62:f8:fa:0f |
| outside-eth0 | b6:87:21:22:42:cd |
| br-lab0 | ea:fa:80:9f:fd:ca |

The host-side veth port MAC addresses differ from the peer endpoint MAC addresses. For example, veth-blue has MAC 1a:11:f3:41:3a:b8, while blue-eth0 has MAC 3e:60:e4:e7:b9:22.

## 4. Protocol and layer model

| Mechanism | Layer / protocol | Port? | Purpose in this lab |
|---|---|---|---|
| Ethernet | OSI Layer 2 | No TCP/UDP port | Carries frames between veth endpoints and bridge ports |
| ARP | IPv4 neighbor resolution over Ethernet | No TCP/UDP port | Maps an on-link IPv4 next-hop address to a MAC address |
| IPv4 | OSI Layer 3 | No transport port itself | Addresses and routes packets between the two subnets |
| ICMP | IPv4 protocol number 1 | No TCP/UDP port | Echo request/reply used by ping |
| TCP/UDP | OSI Layer 4 | Uses transport ports | Not exercised by the ping tests in this lab |

The bridge forwards Ethernet frames based on destination MAC and its learned FDB. The router makes an IPv4 route decision based on the destination IP address. ARP is used to resolve the next-hop MAC on each Ethernet segment. A router does not forward the original Ethernet frame unchanged across the routed boundary.

## 5. What was implemented

Four network namespaces were present at final verification:

~~~bash
sudo ip netns list
~~~

Observed namespaces: outside, router, green, blue.

The two bridges and their ports were verified:

~~~bash
ip -d link show br-lab0
bridge link show master br-lab0
ip -d link show br-lab1
bridge link show master br-lab1
~~~

Observed bridge configuration:

- Both bridges UP, MTU 1500.
- br-lab0 ports: veth-blue, veth-green, veth-router-a.
- br-lab1 ports: veth-router-b, veth-outside.
- All five ports UP/LOWER_UP and in forwarding state.
- STP disabled (stp_state 0); VLAN filtering disabled (vlan_filtering 0).
- Multicast snooping enabled.
- This is a small, loop-free teaching topology; STP and VLAN filtering were not enabled or tested.

### Namespace interfaces and routes

~~~bash
for ns in blue green router outside; do
  echo "----- $ns -----"
  sudo ip -n "$ns" -br addr
  sudo ip -n "$ns" route
done
~~~

Observed routes:

- blue: 10.200.1.0/24 connected; default via 10.200.1.254.
- green: 10.200.1.0/24 connected; default via 10.200.1.254.
- router: 10.200.1.0/24 via router-eth0 and 10.200.2.0/24 via router-eth1.
- outside: 10.200.2.0/24 connected; default via 10.200.2.254.

The router namespace alone has IPv4 forwarding enabled:

~~~bash
sudo ip netns exec router sysctl net.ipv4.ip_forward
sysctl net.ipv4.ip_forward
~~~

Observed router value: 1. Observed host value: 0.

## 6. Packet flow A — Blue to Green, same subnet

Blue (10.200.1.10) and Green (10.200.1.20) share 10.200.1.0/24. Blue's connected route means it treats Green as on-link. It does not send this traffic to its default gateway.

When Blue's neighbor entry was flushed, the capture showed:

~~~text
ARP request:
3e:60:e4:e7:b9:22 > ff:ff:ff:ff:ff:ff
Who has 10.200.1.20? Tell 10.200.1.10

ARP reply:
ce:c8:dd:43:5c:e1 > 3e:60:e4:e7:b9:22
10.200.1.20 is-at ce:c8:dd:43:5c:e1

ICMP request:
Ethernet source 3e:60:e4:e7:b9:22
Ethernet destination ce:c8:dd:43:5c:e1
IPv4 10.200.1.10 > 10.200.1.20, TTL 64
ICMP echo request, protocol number 1

ICMP reply:
Ethernet source ce:c8:dd:43:5c:e1
Ethernet destination 3e:60:e4:e7:b9:22
IPv4 10.200.1.20 > 10.200.1.10, TTL 64
ICMP echo reply
~~~

The ping succeeded: 2 packets transmitted, 2 received, 0% loss. The reply TTL remained 64. No router hop occurred, so the router did not decrement the TTL.

A bridge capture was taken with:

~~~bash
sudo timeout 8 tcpdump -ni br-lab0 -e -vvv 'arp or icmp' &
CAPTURE_PID=$!
sleep 2
sudo ip netns exec blue ping -c 2 10.200.1.20
wait "$CAPTURE_PID"
~~~

The capture observed ARP resolution followed by unicast ICMP frames between Blue's and Green's MAC addresses. This demonstrates Layer 2 switching on br-lab0.

## 7. Packet flow B — Blue to Outside, routed between subnets

Blue's destination 10.200.2.10 is not in its local 10.200.1.0/24 subnet. Its route selects the default gateway 10.200.1.254.

The sequence is:

1. Blue ARPs for 10.200.1.254, not for 10.200.2.10.
2. Blue sends an Ethernet frame to router-eth0's MAC fa:f8:7f:a8:80:e2. The IPv4 destination remains 10.200.2.10.
3. The router receives the packet on router-eth0.
4. The router route table selects router-eth1 for 10.200.2.0/24.
5. The router resolves Outside's MAC on Network B if needed, then emits a new Ethernet frame on router-eth1.
6. The IPv4 source and destination remain 10.200.1.10 and 10.200.2.10; the Ethernet source/destination change for the new link.
7. The router decrements IPv4 TTL from 64 to 63.
8. Outside replies via its default gateway 10.200.2.254. The return packet is routed back to Blue in the same manner.

Router capture command:

~~~bash
sudo timeout 12 ip netns exec router \
  tcpdump -ni any -e -vvv 'icmp' &
CAPTURE_PID=$!
sleep 2
sudo ip netns exec blue ping -c 3 10.200.2.10
wait "$CAPTURE_PID"
~~~

Observed request for sequence 1:

~~~text
router-eth0 In
3e:60:e4:e7:b9:22
IPv4 10.200.1.10 > 10.200.2.10, TTL 64
ICMP echo request, id 21139, seq 1

router-eth1 Out
5a:69:62:f8:fa:0f
IPv4 10.200.1.10 > 10.200.2.10, TTL 63
ICMP echo request, id 21139, seq 1
~~~

Observed reply:

~~~text
router-eth1 In
b6:87:21:22:42:cd
IPv4 10.200.2.10 > 10.200.1.10, TTL 64
ICMP echo reply, id 21139, seq 1

router-eth0 Out
fa:f8:7f:a8:80:e2
IPv4 10.200.2.10 > 10.200.1.10, TTL 63
ICMP echo reply, id 21139, seq 1
~~~

The same four observations repeated for sequences 2 and 3. The ping succeeded 3/3 with 0% loss. The router capture reported 12 packets captured, 0 dropped.

The router's route decisions were also checked explicitly:

~~~bash
sudo ip -n router route get 10.200.2.10 from 10.200.1.10 iif router-eth0
sudo ip -n router route get 10.200.1.10 from 10.200.2.10 iif router-eth1
~~~

Observed:
- Incoming router-eth0, outgoing router-eth1 for Blue to Outside.
- Incoming router-eth1, outgoing router-eth0 for Outside to Blue.

## 8. Green and Outside routed validation

Green was configured with default gateway 10.200.1.254. Outside was configured with default gateway 10.200.2.254.

Observed tests:

| Test | Result |
|---|---|
| Blue → Green (10.200.1.20) | 2/2, 0% loss, TTL 64 |
| Blue → Outside (10.200.2.10) | 3/3, 0% loss, TTL 63 |
| Outside → Blue (10.200.1.10) | 3/3, 0% loss, TTL 63 |
| Green → Outside (10.200.2.10) | 3/3, 0% loss, TTL 63 |
| Outside → Green (10.200.1.20) | 3/3, 0% loss, TTL 63 |
| Router ↔ Outside on Network B | 3/3 in each tested direction |

A test from Outside to 10.200.1.1 failed. That address is the host-side br-lab0 interface, not Blue or the router gateway. It was not a valid test of Outside-to-Blue connectivity. The correct endpoint test, Outside to 10.200.1.10, succeeded. No host route or host forwarding change was made to force reachability to the bridge's host-side address.

## 9. ARP neighbor table versus bridge FDB

These are related but different tables.

### ARP neighbor table

~~~bash
sudo ip -n blue neigh show
sudo ip -n green neigh show
sudo ip -n router neigh show
sudo ip -n outside neigh show
~~~

Observed examples:

- Blue: 10.200.1.254 → fa:f8:7f:a8:80:e2 (router gateway MAC).
- Blue: 10.200.1.20 → ce:c8:dd:43:5c:e1 (Green MAC).
- Router: 10.200.2.10 → b6:87:21:22:42:cd (Outside MAC).
- Outside: 10.200.2.254 → 5a:69:62:f8:fa:0f (router gateway MAC).

ARP answers: “What MAC address should I use to reach this on-link IPv4 neighbor/next hop?”

The state STALE is a normal neighbor-cache state. It means the mapping is retained but has not recently been confirmed; it is not by itself an error.

### Bridge forwarding database (FDB)

~~~bash
sudo bridge fdb show br br-lab0
sudo bridge fdb show br br-lab1
~~~

Observed dynamic learned mappings included:

- Blue endpoint MAC 3e:60:e4:e7:b9:22 → veth-blue.
- Green endpoint MAC ce:c8:dd:43:5c:e1 → veth-green.
- Router A MAC fa:f8:7f:a8:80:e2 → veth-router-a.
- Router B MAC 5a:69:62:f8:fa:0f → veth-router-b.
- Outside MAC b6:87:21:22:42:cd → veth-outside.

The bridge learns source MAC addresses on ingress ports and uses the destination MAC to select an egress port. Unknown unicast and broadcast handling can involve flooding within the bridge's forwarding domain. Permanent local MAC and multicast entries in the FDB output are not extra endpoint devices.

In short: ARP maps an IP neighbor to a MAC; the bridge FDB maps a MAC to a bridge port.

## 10. Interface counters and interpretation

Command used:

~~~bash
ip -s link show br-lab0
ip -s link show veth-blue
ip -s link show veth-green
ip -s link show veth-router-a
ip -s link show br-lab1
ip -s link show veth-router-b
ip -s link show veth-outside
~~~

Observed final veth counters:

| Interface | RX packets | TX packets | RX errors/drops | TX errors/drops |
|---|---:|---:|---:|---:|
| veth-blue | 68 | 121 | 0 / 0 | 0 / 0 |
| veth-green | 47 | 66 | 0 / 0 | 0 / 0 |
| veth-router-a | 59 | 59 | 0 / 0 | 0 / 0 |
| veth-router-b | 53 | 84 | 0 / 0 | 0 / 0 |
| veth-outside | 56 | 61 | 0 / 0 | 0 / 0 |

These counters are cumulative since interface creation/reset; they include earlier lab tests and are not a per-ping accounting report. RX means received by that interface; TX means transmitted by that interface.

The bridge device counters showed 76 RX / 32 TX packets for br-lab0 and 29 RX / 14 TX for br-lab1. Each bridge device showed two cumulative TX drops, while the veth ports showed zero errors and drops. Bridge-device counters do not represent every frame switched between bridge ports; use per-port counters and packet captures to understand forwarding. The two bridge TX-drop values were not isolated to a specific cause in this exercise and should not be interpreted as proof of failed endpoint traffic.

## 11. Router forwarding counters and firewall observation

Commands:

~~~bash
sudo ip netns exec router nstat -az | grep -E 'IpInReceives|IpForwDatagrams|IpOutRequests|IpInDiscards|IpOutDiscards'
sudo ip netns exec router sysctl net.ipv4.ip_forward
sudo ip netns exec router nft list ruleset
sudo ip netns exec router iptables -S
~~~

Observed router values:

~~~text
IpInReceives       57
IpForwDatagrams    41
IpInDiscards        0
IpOutRequests      16
IpOutDiscards       0
net.ipv4.ip_forward = 1
~~~

These IP counters are cumulative and include more than the final ping. The nftables ruleset was empty. iptables showed INPUT, FORWARD, and OUTPUT policies all ACCEPT. This is an intentionally permissive isolated teaching router, not a production firewall configuration. No filtering rules were added.

## 12. Capture details and troubleshooting notes

- Endpoint capture: use tcpdump inside the namespace, for example sudo ip netns exec blue tcpdump -ni blue-eth0 -e -vvv 'arp or icmp'.
- Bridge capture: capture on br-lab0 to observe frames traversing the bridge's host-visible interface.
- Router capture: use sudo ip netns exec router tcpdump -ni any -e -vvv 'icmp' to observe ingress and egress on both router interfaces.
- The any pseudo-interface may warn that promiscuous mode is unsupported. This is expected; it uses Linux cooked capture and still produced packets.
- Exit status 124 from a command wrapped in timeout is expected when the timeout expires after the capture window. Check tcpdump's packet and drop summary.
- If same-subnet ping fails, inspect interface state, connected routes, ARP neighbor entries, bridge membership, and FDB learning.
- If cross-subnet ping fails, inspect both endpoint default routes, router interface addresses, router connected routes, router namespace ip_forward, ARP on both sides, and captures on both router interfaces.
- A route lookup with ip route get is a read-only kernel route decision query; it does not send a packet.
- ICMP uses IPv4 protocol number 1 and has no TCP/UDP port. Do not use a filter such as tcp port 22 to capture ping.

## 13. Relationship to containers and Kubernetes

A Linux network namespace provides an isolated network stack: interfaces, addresses, routes, neighbor state, sockets, and firewall context. A veth pair provides a virtual link between namespaces or between a namespace and a host-side bridge. A Linux bridge connects multiple Ethernet ports into one Layer 2 forwarding domain. A router namespace with interfaces on two subnets performs Layer 3 forwarding.

Container networking commonly composes these same primitives, often with additional IPAM, NAT, policy, overlays, eBPF, or runtime orchestration. The exact implementation depends on the container engine and CNI plugin.

Kubernetes connection:

- A Pod normally has one shared network namespace for its containers.
- A CNI implementation configures connectivity for that Pod sandbox.
- A Pod-to-Pod packet may be switched, routed, encapsulated, or processed by an eBPF datapath depending on the CNI and topology.
- A Kubernetes Service is a stable virtual access mechanism for backend endpoints; it is not itself a Linux bridge or a veth pair.
- NetworkPolicy enforcement depends on the selected networking implementation; creating a Linux bridge alone does not implement Kubernetes NetworkPolicy.

This lab proves the Linux primitives and packet behavior in this specific local topology. It does not prove that a particular Kubernetes CNI uses this exact bridge topology.

## 14. Production guidance (not implemented in this lab)

Production networks require deliberate design for loop prevention, VLAN segmentation, firewall policy, address management, observability, failure handling, and change control. Consider STP where Layer 2 loops are possible; use VLAN filtering only with an explicit VLAN design; restrict forwarding with least-privilege firewall policy; and plan MTU and routing across all hops. Do not copy this lab's permissive router firewall policies into production.

The lab has STP disabled, VLAN filtering disabled, and permissive router filter policies. Those are recorded facts, not recommendations.

## 15. Current state and cleanup

At the end of the recorded session:

- Namespaces blue, green, router, and outside existed.
- Bridges br-lab0 and br-lab1 existed.
- All five bridge ports were UP and forwarding.
- Blue/Green and Blue/Outside/Green connectivity tests passed as listed above.
- Host enp0s18 remained UP at 172.16.204.145/24.
- Host default route remained via 172.16.204.2.
- Host IPv4 forwarding remained 0.
- Router namespace IPv4 forwarding remained 1.
- No cleanup had been run.

**Do not run cleanup until the lab evidence is committed and the user explicitly chooses to remove the topology.** A later cleanup procedure should delete the four lab namespaces and two lab bridges only, then verify that enp0s18, its address, the VMware default route, and SSH access remain intact.
