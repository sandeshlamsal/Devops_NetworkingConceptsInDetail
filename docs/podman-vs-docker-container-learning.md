# Podman vs. Docker: Container Foundations and Learning Path

## Purpose

This document explains why Podman is the next hands-on tool in this lab, how it compares with Docker, and how the knowledge transfers to Kubernetes.

**Learning decision:** Start with Podman to learn OCI containers, images, namespaces, cgroups, rootless execution, storage, networking, and lifecycle operations. Then study containerd and the Kubernetes Container Runtime Interface (CRI). Podman is not a Kubernetes requirement and will not be used as a substitute for understanding the Kubernetes runtime architecture.

## Current lab baseline (verified)

The dedicated VM is:

- VMware VM: `VMNet-Container01`
- Guest hostname: `vmnet-lab-container01`
- Guest user: `netadmin`
- Guest address: `172.16.204.145/24`
- Ubuntu Server 26.04.1 LTS
- 2 vCPU and 2 GiB RAM
- One VMware NAT interface; default gateway and DNS are `172.16.204.2`

Read-only checks already completed on this VM established:

- The host uses the unified cgroup v2 hierarchy (`cgroup2fs`).
- Available cgroup controllers include CPU, memory, I/O, PIDs, and others.
- The SSH shell and its sshd parent processes share the host's namespace identities and session cgroup.
- No Docker, Podman, containerd, ctr, nerdctl, runc, crun, kubelet, or kubectl executable was installed at the time of the check.
- No container runtime service or corresponding package was found at the time of the check.
- The VM has 2 CPUs, approximately 1.4 GiB memory available at the time of inspection, and about 4.5 GiB free on the root filesystem.
- The virtual disk is 20 GiB, while the root logical volume/filesystem is approximately 9.8 GiB. Disk and LVM layout must be inspected before considering any storage changes.

These are observations from the lab at the time of inspection, not permanent guarantees. Recheck before installing software or changing storage.

## What is a container?

A container is an isolated group of Linux processes. It is not a small virtual machine. Containers normally share the host's Linux kernel while receiving isolated views of selected system resources.

Container isolation and resource management combine several kernel facilities:

- **Namespaces** isolate what processes can see: process IDs, network interfaces and routes, mount points, hostnames, IPC objects, users, and related views.
- **cgroups** account for and constrain resource consumption such as CPU, memory, I/O, and task count.
- **Filesystem layers** provide an image-based root filesystem, commonly using OverlayFS, with a writable container layer and optional mounts.
- **Capabilities and security controls** restrict privileged operations. Seccomp and Linux Security Modules can further reduce the system-call and kernel attack surface.

A container runtime coordinates these facilities; it does not replace them.

## Podman architecture

Podman is a daemonless container engine. A persistent central daemon is not required for the ordinary local `podman` command workflow.

Simplified flow:

```text
User
 |
 v
podman CLI
 |
 v
Podman libraries / container management
 |
 +--> image and container storage
 |
 +--> conmon (monitoring / lifecycle support)
 |
 v
OCI runtime (commonly crun or runc)
 |
 v
Linux kernel
 |-- namespaces
 |-- cgroups
 |-- capabilities / security controls
 |-- filesystem and networking
 v
Container processes
```

“Daemonless” does not mean that no helper processes are involved. Components such as conmon and the OCI runtime still participate in container creation and supervision. It means Podman does not require a single always-running Docker-style engine daemon to receive every CLI request.

Podman supports rootless operation. In rootless mode, an ordinary user can run containers using user namespaces and the permissions available to that user. Some operations and networking features have limitations compared with rootful execution; rootless does not mean that every container is automatically safe.

## Docker architecture

Docker Engine commonly uses a client/server design:

```text
User
 |
 v
docker CLI
 |
 v
Docker Engine API
 |
 v
dockerd
 |
 v
containerd
 |
 v
containerd-shim
 |
 v
OCI runtime (commonly runc)
 |
 v
Linux kernel
 |-- namespaces
 |-- cgroups
 |-- capabilities / security controls
 |-- filesystem and networking
 v
Container processes
```

The Docker daemon manages API requests and coordinates image, container, network, and volume operations. Docker uses containerd for lower-level container lifecycle management and an OCI runtime to create the container process environment. Exact component details can vary by release and configuration.

## Podman and Docker compared

| Area | Podman | Docker Engine |
|---|---|---|
| Main operating model | Daemonless CLI workflow | Client/server with `dockerd` |
| Container execution | OCI runtime such as crun or runc | containerd plus OCI runtime, commonly runc |
| Rootless containers | Supported | Supported |
| Image format | OCI and Docker-compatible images | OCI and Docker-compatible images |
| CLI experience | Docker-like commands for common operations | Docker CLI |
| Compose workflows | Podman Compose and compatible options; compatibility varies | Mature Docker Compose ecosystem |
| Kubernetes role | Useful for local container learning and image work; not a Kubernetes CRI runtime replacement | Docker Engine itself is not the Kubernetes CRI runtime in modern Kubernetes |
| Best learning value here | Understand containers and rootless operation with a lightweight workflow | Understand the widely used Docker developer workflow and daemon architecture |

Neither product bypasses Linux namespaces or cgroups. Both ultimately rely on the Linux kernel to isolate and manage container processes.

## Why learn Podman in this lab?

### 1. Make container isolation visible

The namespace lab already created two network namespaces, `blue` and `green`, and connected them with a veth pair. Podman lets us move from manually creating isolated kernel resources to seeing how a container engine assembles them into a repeatable container.

We can inspect a running container's:

- PID and parent process relationship.
- Network namespace identity.
- Mount namespace identity.
- cgroup membership and resource-control files.
- Interfaces, routes, and address configuration.
- Root filesystem and mounted volumes.

This connects the earlier Linux namespace and cgroup exercises to the practical container abstraction.

### 2. Learn rootless security

Rootless containers are important because a container workload should not need host root privileges by default. Podman gives us a practical way to explore:

- User namespaces and UID/GID mappings.
- Rootless storage locations.
- Rootless networking behavior.
- Capability restrictions.
- Why container root is not automatically host root.
- Which operations require additional privileges and why.

We will verify actual mappings and behavior on this VM rather than assuming that all rootless configurations behave identically.

### 3. Learn the OCI container lifecycle

The Open Container Initiative (OCI) defines interoperable specifications for container images and runtimes. Podman provides a practical interface to learn the lifecycle:

1. Pull an image from a registry.
2. Inspect image metadata and layers.
3. Create and start a container.
4. Inspect the process and its isolation.
5. Execute a command inside the container.
6. View logs and exit status.
7. Stop and remove the container.
8. Persist data using a volume or bind mount.

The OCI runtime is responsible for creating the container process environment according to the runtime specification. Podman is the higher-level engine coordinating the operation.

### 4. Build a bridge to Kubernetes

Kubernetes does not require Docker Engine. The kubelet communicates with a container runtime through the Container Runtime Interface (CRI). Common Kubernetes runtimes include containerd and CRI-O.

Keep these roles distinct:

- **Podman:** a container engine useful for local development, image operations, and learning container behavior.
- **containerd:** a container runtime commonly used by Kubernetes nodes; it exposes CRI support through its CRI plugin.
- **CRI:** the Kubernetes-facing runtime API between kubelet and the runtime.
- **OCI runtime:** a lower-level runtime such as runc or crun that creates and runs container processes.
- **CNI:** a family of container-networking specifications/plugins used by Kubernetes networking implementations; it is not the same thing as CRI.

Learning Podman first makes namespaces, cgroups, image layers, container lifecycle, and rootless behavior concrete. We will then compare those observations with the containerd/CRI path used by the Kubernetes cluster.

## Why not install Docker and Podman together immediately?

The lab VM has only 2 GiB RAM and a root filesystem with approximately 4.5 GiB free at the last check. Installing multiple engines and downloading several images immediately would add storage and operational complexity before we understand the fundamentals.

A focused sequence is better:

1. Inspect disk and LVM layout (read-only).
2. Install Podman and required dependencies.
3. Verify Podman version, storage driver, and runtime.
4. Run a minimal test container.
5. Inspect namespaces, cgroups, process tree, and filesystem.
6. Practice rootless execution and compare with a rootful run where appropriate.
7. Explore image layers, bind mounts, and named volumes.
8. Explore container networking and DNS.
9. Remove test containers and images and verify cleanup.
10. Move to containerd and Kubernetes CRI concepts.

We will not resize the filesystem or modify VMware networking as part of the initial Podman installation without first reviewing the inspection results and explaining the proposed change.

## Planned hands-on exercises

The following exercises are planned unless otherwise stated. The Podman installation, Alpine image/container creation, namespace/cgroup/process inspection, rootless pasta networking, DNS resolution, and packet-capture comparison have since been implemented and documented in the linked lab guides:

- [x] Install Podman on `netlab-container01`.
- Run a minimal image and inspect its metadata.
- Compare host and container `/proc/self/ns` identities.
- Inspect container cgroup membership and cgroup v2 resource controls.
- Inspect the container process tree and explain helper processes.
- Run a rootless container and inspect UID/GID mappings.
- Compare container root filesystem, image layers, and writable layer.
- Mount a host directory and test persistence.
- [x] Inspect container interfaces, routes, DNS, and connectivity using rootless pasta; see [Rootless Podman pasta DNS Forwarding and Address Mapping](podman-rootless-pasta-dns-forwarding.md). A conventional bridge/veth comparison remains planned.
- Apply CPU, memory, and PID limits and observe the resulting behavior.
- [x] Capture traffic inside the container network namespace and on the VM interface; compare DNS packets across the pasta forwarding boundary. See [Rootless Podman pasta DNS Forwarding and Address Mapping](podman-rootless-pasta-dns-forwarding.md).
- Clean up containers, images, and volumes safely.

For each exercise, record the exact command, the observed output, what each important field means, the packet/process/resource flow, troubleshooting cases, and production relevance.

## Production guidance and important cautions

- Prefer rootless execution where it meets the workload's requirements.
- Do not treat rootless mode as a complete security boundary.
- Avoid privileged containers unless a clearly justified requirement exists.
- Avoid mounting the host root filesystem or sensitive host sockets into containers.
- Use minimal, maintained images and pin image versions or digests for reproducibility.
- Keep secrets out of image layers and source control.
- Apply CPU, memory, and PID limits appropriate to the workload.
- Persist application data using deliberate volume and backup strategies.
- Scan images and track their provenance; later labs will cover SBOMs and signing.
- Understand the runtime and network implementation actually deployed; do not assume Podman commands describe a Kubernetes node's runtime.

## Relationship to the existing lab

The completed Linux network namespace exercise demonstrated that namespaces are kernel isolation mechanisms and that veth pairs can connect separate network namespaces. The container isolation document explains how namespaces, cgroups, filesystem layers, and security controls combine to create a container.

This Podman lab is the next practical layer: use a container engine to create and manage isolated processes, then inspect the kernel resources underneath. The later Kubernetes labs will reuse these concepts when studying Pod sandboxes, containerd, CRI, CNI, Services, and Pod networking.

## Immediate next step

Before installing Podman, connect to the VM:

```bash
ssh netadmin@172.16.204.145
```

Then run this read-only disk and LVM inspection:

```bash
echo "========== BLOCK DEVICES =========="
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS

echo
echo "========== LVM PHYSICAL VOLUMES =========="
sudo pvs

echo
echo "========== LVM VOLUME GROUPS =========="
sudo vgs

echo
echo "========== LVM LOGICAL VOLUMES =========="
sudo lvs
```

Review the output before making any storage changes. The inspection is intended to establish whether the existing volume group has free space and how the 20 GiB virtual disk is currently allocated.
