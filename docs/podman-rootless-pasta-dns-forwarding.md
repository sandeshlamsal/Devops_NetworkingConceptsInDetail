# Rootless Podman Networking: pasta DNS Forwarding and Address Mapping

## Purpose

This lab documents how a rootless Podman container uses `pasta` for networking and how DNS requests addressed to the container-side forwarding address are relayed to the host's configured DNS resolver.

The focus is the observed DNS path, not a generic claim that every rootless container uses the same addresses or behavior. Podman networking can vary by version, configuration, and network mode.

## Lab status

**Implemented and verified** on the dedicated Ubuntu VM `netlab-container01` using the running rootless Podman container `alpine-lab01`.

This document records observed behavior from the lab captures and process inspection. It does not claim that every implementation detail inside pasta has been independently traced or that every DNS transport behaves identically.

## 1. Lab environment

| Item | Observed value |
|---|---|
| VM hostname | `vmnet-lab-container01` |
| SSH user | `netadmin` |
| VM interface | `enp0s18` |
| VM IPv4 address | `172.16.204.145/24` |
| VMware NAT gateway / observed DNS resolver | `172.16.204.2` |
| Container | `alpine-lab01` |
| Container image | `docker.io/library/alpine:latest` |
| Container command | `sleep 3600` |
| Podman network mode | `pasta` |
| OCI runtime | `crun` |
| DNS forwarding address visible in container | `169.254.1.1` |
| Container network namespace path | `/run/user/1000/netns/netns-61ddfed5-5b08-14ae-0687-e31441f06650` |
| pasta process PID at inspection | `8961` |
| pasta version | `0.0~git20260120.386b5f5-1ubuntu0.1` |

The container and VM showed the same IPv4 address, `172.16.204.145`, in their respective network namespace inspections. Do not interpret that as proof that they share one network namespace: namespace inode inspection showed distinct network namespaces. Rootless `pasta` provides user-mode networking and can configure a guest-side view that resembles the host network.

## 2. Architecture and packet path

### 2.1 Logical DNS flow

```text
Alpine application (nslookup)
        |
        | DNS query: UDP, destination port 53
        | 172.16.204.145:44844 -> 169.254.1.1:53
        v
Alpine network namespace
        |
        v
pasta DNS forwarding endpoint
        |
        | Corresponding host-side DNS query
        | 172.16.204.145:58651 -> 172.16.204.2:53
        v
Ubuntu VM network / enp0s18
        |
        v
VMware NAT DNS resolver (172.16.204.2)
        |
        v
DNS response returns through pasta
        |
        v
Alpine DNS client
```

This is a logical representation of the observed exchange. The host-side and container-side packets were not byte-for-byte identical: the observed destination address, UDP source port, and DNS transaction ID differed. The captures support DNS proxying/forwarding by pasta. They do not expose every internal function call or prove the implementation's complete transaction-tracking algorithm.

### 2.2 Protocol layers and ports

| Layer / protocol | Role in this test |
|---|---|
| Application layer | DNS query for `example.com` |
| Transport | UDP (IP protocol number 17) |
| Destination port | 53, DNS |
| Source port | Ephemeral client port, selected by the DNS client or forwarding process |
| Network | IPv4 |
| ICMP test | IPv4 protocol number 1; ICMP has types/codes and identifier/sequence, not TCP/UDP ports |

The observed DNS test used UDP port 53. DNS can also use TCP port 53 in other circumstances; this particular capture does not establish how every TCP DNS case is handled by this installed pasta build.

## 3. Inspect the running container and networking mode

Connect from the Mac or another SSH client:

```bash
ssh netadmin@172.16.204.145
```

Run on `netlab-container01`:

```bash
echo "========== CONTAINER STATUS =========="
podman ps

echo
echo "========== PODMAN NETWORK MODE =========="
podman inspect --format '{{.HostConfig.NetworkMode}}' alpine-lab01

echo
echo "========== CONTAINER NETWORK NAMESPACE =========="
podman inspect --format '{{.NetworkSettings.SandboxKey}}' alpine-lab01

echo
echo "========== CONTAINER RESOLVER CONFIGURATION =========="
podman exec alpine-lab01 cat /etc/resolv.conf
```

Observed:

- Network mode: `pasta`.
- Namespace path: `/run/user/1000/netns/netns-61ddfed5-5b08-14ae-0687-e31441f06650`.
- Resolver file contained:
  ```text
  nameserver 169.254.1.1
  nameserver 172.16.204.2
  ```

Interpretation:

- `169.254.1.1` is the container-visible DNS forwarding endpoint configured for pasta in this run.
- `172.16.204.2` is the second resolver listed in the container's resolver file and was also tested explicitly.
- A resolver list does not prove which server will be selected for every query or exactly when fallback occurs. Resolver retry behavior depends on the client implementation and configuration.
- Explicitly querying each address tests that address directly; it does not test automatic fallback.

## 4. Inspect the pasta helper process

Run:

```bash
echo "========== PASTA PROCESS =========="
ps -ef | grep -E '[p]asta|[s]lirp4netns'

echo
echo "========== PASTA VERSION =========="
pasta --version
```

Observed process (line wrapped here for readability):

```text
netadmin 8961 1 ... /usr/bin/pasta
  --config-net
  --dns-forward 169.254.1.1
  -t none -u none -T none -U none
  --no-map-gw --quiet
  --netns /run/user/1000/netns/netns-61ddfed5-5b08-14ae-0687-e31441f06650
  --map-guest-addr 169.254.1.2
```

Important observations:

- Pasta runs as the unprivileged `netadmin` user.
- Its `--netns` argument identifies the container network namespace it configures/manages.
- `--config-net` requests network configuration in that namespace.
- `--dns-forward 169.254.1.1` configures the DNS forwarding address observed by the container.
- `--map-guest-addr 169.254.1.2` is another guest-side address mapping option; it is not the DNS address in this capture.
- `-t none`, `-u none`, `-T none`, and `-U none` disable the corresponding configured port-forwarding/mapping features. They do **not** mean that ordinary outbound TCP or UDP application traffic is globally disabled.
- `PPID 1` means the process was reparented or launched under a process tree whose current parent is PID 1. It is not evidence that pasta runs as root; the process owner shown is `netadmin`.

Do not copy these generated namespace paths, PIDs, or full command-line arguments into another host's configuration. They are runtime-specific observations.

## 5. Generate a DNS query from Alpine

Run:

```bash
podman exec alpine-lab01 nslookup example.com 169.254.1.1
```

This explicitly directs the DNS client to the pasta forwarding address.

The observed test resolved `example.com` to an IPv4 address. A prior test using the second configured resolver also succeeded:

```bash
podman exec alpine-lab01 nslookup example.com 172.16.204.2
```

These are two separate explicit-server tests.

## 6. Capture packets inside the container network namespace

The host has `tcpdump`; the minimal Alpine image did not. Use the host's tcpdump executable while entering only the container's network namespace.

Start capture:

```bash
PID=$(podman inspect --format '{{.State.Pid}}' alpine-lab01)

sudo nsenter -t "$PID" -n tcpdump -ni any -vvv \
  'icmp or (udp port 53)'
```

In another SSH session, generate test traffic:

```bash
podman exec alpine-lab01 ping -c 2 172.16.204.2
podman exec alpine-lab01 nslookup example.com 169.254.1.1
```

Stop the capture with Ctrl+C.

Observed container-side DNS packets included:

```text
172.16.204.145.44844 > 169.254.1.1.53:
  7779+ A? example.com.

172.16.204.145.44844 > 169.254.1.1.53:
  7780+ AAAA? example.com.

169.254.1.1.53 > 172.16.204.145.44844:
  7779 q: A? example.com. ... A 104.20.23.154

169.254.1.1.53 > 172.16.204.145.44844:
  7780 q: AAAA? example.com. ...
```

Interpretation:

- Source port `44844` is the DNS client's ephemeral UDP port in this observed exchange.
- Destination port `53` is DNS.
- Transaction IDs `7779` and `7780` identify the two DNS transactions as observed at this capture point.
- `A` asks for an IPv4 address.
- `AAAA` asks for an IPv6 address.
- The observed A response included `104.20.23.154`.
- The AAAA response had no AAAA answer in the decoded answer section; the displayed additional-record section contained an A record. Do not interpret an A record in the additional section as an AAAA answer.

The capture also showed ICMP echo requests from `172.16.204.145` to `172.16.204.2`, and replies in the opposite direction. ICMP does not use TCP/UDP ports.

The warning that the `any` device does not support promiscuous mode is expected for this capture type and did not prevent packet capture. The capture completed with 8 packets and 0 packets dropped by the kernel in the recorded run.

## 7. Capture the corresponding traffic on the Ubuntu VM interface

In a separate SSH session, run on the VM (not inside the container namespace):

```bash
sudo tcpdump -ni enp0s18 -vvv 'icmp or (udp port 53)'
```

While it runs, use the other session to generate the same traffic:

```bash
podman exec alpine-lab01 ping -c 2 172.16.204.2
podman exec alpine-lab01 nslookup example.com 169.254.1.1
```

Stop tcpdump with Ctrl+C.

Observed VM-side DNS packets included:

```text
172.16.204.145.58651 > 172.16.204.2.53:
  17930+ A? example.com.

172.16.204.145.47062 > 172.16.204.2.53:
  15150+ AAAA? example.com.

172.16.204.2.53 > 172.16.204.145.58651:
  17930*- q: A? example.com. ... A 104.20.23.154

172.16.204.2.53 > 172.16.204.145.47062:
  15150*- q: AAAA? example.com. ...
```

Compare the two capture points:

| Field | Container namespace | VM `enp0s18` |
|---|---|---|
| DNS destination | `169.254.1.1` | `172.16.204.2` |
| A-query source port | `44844` | `58651` |
| AAAA-query source port | `44844` | `47062` |
| A-query transaction ID | `7779` | `17930` |
| AAAA-query transaction ID | `7780` | `15150` |
| DNS response source | `169.254.1.1:53` | `172.16.204.2:53` |

This side-by-side evidence shows that the container-side request to the pasta DNS endpoint corresponds to a host-side DNS request to `172.16.204.2`. The different source ports and DNS transaction IDs demonstrate that the observed host-side DNS packets are not byte-for-byte copies of the container-side packets.

The captures are evidence of the forwarding behavior at the two observation points. They do not, by themselves, reveal all internal implementation details or prove that every DNS transport/query type follows precisely the same path.

## 8. Understand TTL and checksum observations

### TTL

Observed replies had TTL 255 in the container namespace capture and TTL 128 on the VM interface capture. The ICMP replies showed the same difference.

TTL is an IPv4 header field. Routers decrement it when forwarding packets, but a proxy or locally generated packet can have a new initial TTL. Therefore, the different observed TTLs do not prove that a packet crossed 127 routers. Treat TTL as evidence about the packet at the capture point, not as a direct hop count without knowing the packet's origin and path.

### UDP checksum warning

The VM-side capture reported messages such as:

```text
[bad udp cksum 0xf0eb -> 0x1426!]
```

This can occur when packet capture sees an outgoing packet before checksum offload is completed by the virtual or physical network interface. Since the DNS requests received valid replies and resolution succeeded, this warning alone is not evidence of a broken DNS exchange.

The container-side capture showed `udp sum ok`; response checksum display can also vary by capture point and offload behavior.

## 9. Resolver roles: forwarder vs recursive resolver vs authoritative server

Keep these roles separate:

- **DNS client:** `nslookup` in Alpine creates a query.
- **Pasta DNS forwarding endpoint:** receives the query addressed to `169.254.1.1` and forwards DNS traffic toward the host resolver.
- **Host-configured resolver:** `172.16.204.2` answered the observed host-side query.
- **Recursive resolution:** may happen behind the upstream resolver; this capture does not show whether it used a cache or which upstream servers it contacted.
- **Authoritative DNS:** serves records for zones it is responsible for. The pasta forwarding endpoint is not shown to be an authoritative server.

Pasta's DNS forwarding is not the same feature as Kubernetes CoreDNS. CoreDNS can serve cluster service records and forward other queries; pasta provides a rootless container-to-host DNS forwarding path.

## 10. Troubleshooting workflow

If name resolution fails, follow this order and keep the test scoped:

1. Check the container is running: `podman ps`.
2. Check the network mode: `podman inspect --format '{{.HostConfig.NetworkMode}}' alpine-lab01`.
3. Read the container resolver file: `podman exec alpine-lab01 cat /etc/resolv.conf`.
4. Check the pasta process: `ps -ef | grep -E '[p]asta|[s]lirp4netns'`.
5. Test the forwarding address explicitly: `podman exec alpine-lab01 nslookup example.com 169.254.1.1`.
6. Test the second configured resolver explicitly: `podman exec alpine-lab01 nslookup example.com 172.16.204.2`.
7. Capture inside the container network namespace using `nsenter -t "$PID" -n tcpdump`.
8. Capture on the VM interface `enp0s18` at the same time.
9. Compare destination addresses, source ports, transaction IDs, replies, and packet counts.
10. If the VM-side request is absent, inspect the pasta process and host resolver configuration before changing Podman networking.

Do not change VMware NAT, host routes, DHCP, firewall rules, or the VM's network configuration as an initial DNS troubleshooting step.

## 11. Production and Kubernetes relevance

This exercise teaches several transferable concepts:

- A container's resolver configuration may point to a local forwarding endpoint rather than directly to an upstream DNS server.
- A user-space networking helper can proxy traffic between a container network namespace and host networking.
- Capturing inside a container namespace and on the host interface reveals different views of the same application-level operation.
- DNS transaction IDs and UDP source ports can differ across a proxy boundary.
- A working DNS response does not by itself identify the recursive resolver's upstream path.
- Rootless networking is not necessarily a Linux bridge plus veth pair.

Kubernetes uses a different, cluster-oriented DNS architecture in the common case:

```text
Application in Pod
       |
       v
Pod /etc/resolv.conf
       |
       v
Cluster DNS Service (commonly CoreDNS)
       |
       +--> Kubernetes service discovery records
       |
       +--> Forward external names to configured upstream resolvers
```

The exact Kubernetes DNS path depends on the cluster configuration and datapath. Do not assume that Podman pasta is part of the Kubernetes node networking path.

## 12. Cleanup and current lab state

The test container was left running for subsequent container networking exercises. It was created with a one-hour `sleep 3600` command and may exit when that duration expires.

Check before continuing:

```bash
podman ps -a
```

Do not remove the container until the remaining inspection exercises are complete. If it has exited, it can be recreated using the already-pulled Alpine image:

```bash
podman run -d \
  --name alpine-lab01 \
  docker.io/library/alpine:latest \
  sleep 3600
```

No VMware network, DHCP, route, firewall, or existing router/DNS VM configuration was changed for this exercise.
