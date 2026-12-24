# Kubernetes, Container, and Supply-Chain Security Labs

> **Status: Proposed roadmap — not implemented.** The exercises below are plans. A lab is complete only after its setup, exact commands, observed output, findings, limitations, cleanup, and recovery are recorded.

## 1. Purpose and scope

Build practical security skills across the software delivery and Kubernetes runtime lifecycle:

1. Source code and dependency management.
2. Container build files and image construction.
3. Image scanning, SBOM generation, signing, and provenance.
4. Registry authentication, authorization, and transport security.
5. CI/CD pipeline controls and deployment gates.
6. Kubernetes identity, authorization, workload isolation, and network controls.
7. Runtime detection, incident investigation, and recovery.
8. Operational governance, evidence, and compliance-oriented reporting.

The emphasis is defensive engineering and realistic operations. Use deliberately vulnerable applications, disposable credentials, isolated registries, and lab-only clusters. Do not test against systems or repositories without authorization.

## 2. Lab architecture and safety boundaries

### Recommended environment

Keep security exercises modular and avoid adding heavy services permanently to the networking core.

- **Source workstation:** Mac host or a dedicated Linux client for Git, scanners, and CLI tools.
- **Container build host:** one Linux VM with Docker Engine or Podman; use the runtime already selected for the exercise and record its version.
- **Private registry:** optional local registry or Harbor deployment when registry features are studied. Start with a lightweight registry; deploy Harbor only when its authentication, project, scanning, and policy features are needed.
- **Kubernetes target:** a dedicated disposable single-node or small multi-node lab cluster for security experiments. Do not use the existing K3s HA learning cluster for destructive exercises.
- **Observability:** optional Falco and audit-log collection when runtime detection is introduced.

The networking lab's proposed `net-client` and `net-server` can support basic SSH, TLS, registry connectivity, and packet-capture exercises. Container and Kubernetes security may need separate VMs or a disposable cluster. Do not assume that the networking VMs or existing K3s nodes are already configured for this.

### Safety rules

- Keep intentionally vulnerable workloads and registries on isolated lab networks.
- Never use real passwords, production tokens, private keys, customer data, or employer repositories.
- Use disposable accounts, short-lived tokens, and synthetic secrets.
- Do not expose insecure registries, dashboards, Kubernetes API servers, or test applications to the public Internet.
- Treat image layers, build logs, shell history, CI artifacts, and PCAPs as possible secret-leak locations.
- Snapshot or rebuild disposable targets before exploit-style demonstrations.
- Prefer non-destructive validation; do not run container escape or host-compromise demonstrations on a daily-use host.
- Record cleanup and verify that test credentials, workloads, roles, and network exposure are removed.

## 3. Security learning roadmap

### Track A — Linux and container security foundations

- [ ] Linux users, groups, file permissions, ownership, and umask.
- [ ] Process isolation, namespaces, cgroups, and container runtime architecture.
- [ ] Root in a container vs root on the host; user namespaces and rootless containers.
- [ ] Linux capabilities: inspect defaults and drop unnecessary capabilities.
- [ ] Read-only root filesystem, writable volumes, and filesystem permissions.
- [ ] Seccomp profiles and syscall restrictions.
- [ ] AppArmor or SELinux concepts and profile enforcement where supported.
- [ ] Privileged containers, host PID/network namespaces, hostPath, and device access.
- [ ] Container lifecycle and daemon/socket access risks.

**Tools:** `id`, `ps`, `lsns`, `findmnt`, `capsh`, `getcap`, `podman` or `docker`, `ctr` where relevant.

**Evidence:** compare a deliberately over-permissive test container with a least-privilege version. Record effective user, capabilities, mounts, namespaces, and runtime settings.

### Track B — Dockerfile and image hardening

- [ ] Inspect image layers and understand what remains in each layer.
- [ ] Demonstrate why deleting a secret in a later layer does not remove it from earlier layers.
- [ ] Use build secrets rather than embedding credentials in Dockerfiles or build arguments.
- [ ] Pin base images by digest and explain tag mutability.
- [ ] Use minimal and distroless images where operationally appropriate.
- [ ] Multi-stage builds and removal of compilers/package managers from runtime images.
- [ ] Run as a non-root UID/GID.
- [ ] Set explicit entrypoint, command, health checks, and stop behavior.
- [ ] Drop capabilities, use read-only root filesystems, and avoid unnecessary packages.
- [ ] Compare image size, package inventory, attack surface, and operational trade-offs.

**Tools:** Docker/BuildKit or Podman/Buildah, Dive (optional), Trivy, Syft.

**Exercise:** build a deliberately weak sample image, inspect its layers and packages, then harden it and compare scan results. Use synthetic secrets only.

### Track C — Image vulnerability management and SBOM

- [ ] Scan OS packages and application dependencies.
- [ ] Understand CVE, CVSS, severity, exploitability, and false positives.
- [ ] Compare scanning at build time, registry time, and deployment time.
- [ ] Generate SBOMs in SPDX or CycloneDX formats.
- [ ] Compare SBOM contents across image versions.
- [ ] Identify outdated, vulnerable, and unmaintained dependencies.
- [ ] Establish severity thresholds and documented exceptions.
- [ ] Rebuild images after base-image and dependency updates.
- [ ] Verify that a fixed image no longer contains the targeted vulnerable package.

**Tools:** Trivy, Grype, Syft, OS/package manager tooling.

**Evidence:** preserve sanitized scan output, SBOM, image digest, scanner version, timestamp, and remediation result. A scan with zero findings is not proof that an image is secure.

### Track D — Git and source repository security

- [ ] Detect accidentally committed secrets with Gitleaks or an equivalent scanner.
- [ ] Demonstrate secret exposure in Git history using synthetic values and rotate/remove the test credential.
- [ ] Add pre-commit and CI secret scanning.
- [ ] Scan direct and transitive dependencies.
- [ ] Review lockfiles and dependency update practices.
- [ ] Use branch protection, required reviews, and status checks.
- [ ] Understand signed commits/tags and verified identities.
- [ ] Apply least-privilege repository tokens and short-lived credentials.
- [ ] Protect CI variables and restrict access to secrets from untrusted pull requests.
- [ ] Generate and retain security scan artifacts without leaking sensitive values.

**Tools:** Gitleaks, GitHub secret scanning and Dependabot where available, Renovate (optional), Semgrep (optional).

**Real-world scenario:** a developer commits a test token. Detect it, revoke it, determine exposure scope, remove it from active history where appropriate, and add prevention controls. Rewriting history alone does not revoke a leaked credential.

### Track E — Private registries and image trust

- [ ] Run a local/private OCI registry in the isolated lab.
- [ ] Configure TLS and trust a lab CA on authorized clients.
- [ ] Configure authentication and test anonymous vs authenticated access.
- [ ] Apply least-privilege push/pull permissions.
- [ ] Understand repository/project separation and tag immutability.
- [ ] Pull images by digest and verify the resolved digest.
- [ ] Configure image retention and cleanup.
- [ ] Scan images in or before registry publication where supported.
- [ ] Sign images and verify signatures before deployment.
- [ ] Compare a mutable tag with a pinned digest during deployment.
- [ ] Test expired, untrusted, or mismatched certificates safely.

**Tools:** OCI Distribution-compatible registry, Harbor (advanced), Cosign/Sigstore, ORAS, Trivy.

**Evidence:** registry configuration with secrets redacted, TLS validation, authorization matrix, image digest, signature verification output, and cleanup.

### Track F — CI/CD and software supply-chain security

- [ ] Map source-to-build-to-registry-to-deployment trust boundaries.
- [ ] Build images in a controlled pipeline.
- [ ] Add secret, dependency, static-analysis, and image scans.
- [ ] Generate SBOMs and attach them to build artifacts.
- [ ] Record image digest, build identity, and provenance.
- [ ] Sign images and verify signatures in the deployment path.
- [ ] Restrict runner permissions and use least-privilege tokens.
- [ ] Avoid privileged CI runners unless strictly required.
- [ ] Protect build caches and artifacts from cross-branch contamination.
- [ ] Introduce policy gates with documented exception handling.
- [ ] Demonstrate a failed build gate and a successful remediated build.

**Tools:** GitHub Actions or another CI system, Trivy, Gitleaks, Syft, Cosign, SLSA provenance concepts.

**Real-world scenario:** an image passes compilation but fails a security gate due to a critical package vulnerability or missing signature. Trace the evidence, fix or formally exception the finding, rebuild, and verify the new digest.

### Track G — Kubernetes identity and access control

- [ ] Understand authentication, authorization, admission, and audit stages.
- [ ] Inspect users, groups, service accounts, and kubeconfig contexts.
- [ ] Create namespace-scoped Roles and RoleBindings.
- [ ] Compare Role vs ClusterRole and RoleBinding vs ClusterRoleBinding.
- [ ] Apply least privilege and test allowed/denied API operations.
- [ ] Avoid default service-account token mounting when unnecessary.
- [ ] Use short-lived projected service-account tokens.
- [ ] Inspect impersonation and effective permissions with `kubectl auth can-i`.
- [ ] Protect kubeconfig files and API credentials.
- [ ] Enable and inspect audit logging where the lab distribution supports it.

**Tools:** `kubectl`, `kubectl auth can-i`, `kubectl get role,rolebinding,clusterrole,clusterrolebinding`, audit policy/logging.

**Exercise:** create an overprivileged service account in a disposable namespace, prove the excess access, replace it with a minimal Role, and demonstrate denied operations.

### Track H — Kubernetes workload and cluster hardening

- [ ] Pod Security Standards: Privileged, Baseline, and Restricted.
- [ ] Enforce non-root execution and explicit seccomp profile.
- [ ] Disallow privileged mode and unnecessary privilege escalation.
- [ ] Drop Linux capabilities and use read-only root filesystems.
- [ ] Restrict hostNetwork, hostPID, hostIPC, hostPath, and host ports.
- [ ] Set resource requests/limits and understand denial-of-service implications.
- [ ] Apply NetworkPolicies and verify enforcement by the installed CNI.
- [ ] Protect Kubernetes Secrets and understand encryption-at-rest configuration.
- [ ] Restrict API server exposure and secure control-plane/node communication.
- [ ] Review admission controllers and policy engines.
- [ ] Assess node OS, kubelet, runtime, and cluster configuration.
- [ ] Benchmark against relevant CIS Kubernetes and distribution guidance.

**Tools:** kube-bench, kube-linter, kubescape (optional), Kyverno or Gatekeeper, kubectl, CNI-specific NetworkPolicy tooling.

**Important:** NetworkPolicy enforcement depends on the CNI. A manifest being accepted by the API server does not prove that traffic is filtered.

### Track I — Admission policy and image enforcement

- [ ] Understand mutating vs validating admission.
- [ ] Use Pod Security Admission labels.
- [ ] Build policy rules for non-root, allowed registries, image digests, and prohibited privilege settings.
- [ ] Use Kyverno or Gatekeeper for policy-as-code.
- [ ] Require signed images and verify attestations where supported.
- [ ] Test audit/warn modes before enforcement.
- [ ] Demonstrate allowed and denied deployments.
- [ ] Document policy exceptions, ownership, and expiry.

**Exercise:** block a workload using an untrusted registry or privileged security context; then deploy a compliant workload and capture the admission decision.

### Track J — Runtime security and incident response

- [ ] Establish normal process, network, and filesystem behavior for a test workload.
- [ ] Deploy Falco or an equivalent runtime detection tool.
- [ ] Detect unexpected shells, package managers, sensitive file access, and suspicious process execution.
- [ ] Correlate alerts with Kubernetes namespace, Pod, container, and image digest.
- [ ] Investigate unexpected outbound connections using logs and packet captures.
- [ ] Practice containment: isolate workload, preserve evidence, and avoid destroying forensic context prematurely.
- [ ] Rotate service-account or application credentials after suspected exposure.
- [ ] Rebuild from trusted images and verify integrity.
- [ ] Document recovery, lessons learned, and control improvements.

**Safety:** runtime tests must be limited to disposable workloads in the dedicated security environment. Do not attempt host escape or persistence on the Mac or production systems.

### Track K — Real-world security scenarios

Run each scenario as a controlled incident exercise with a written hypothesis, evidence collection, containment, remediation, and verification.

1. **Publicly exposed dashboard:** discover unintended exposure in the lab, restrict access, validate from both allowed and denied paths.
2. **Overprivileged Pod:** identify privileged mode, host mounts, or excess capabilities; replace with a least-privilege manifest.
3. **Leaked repository secret:** detect synthetic credential, revoke it, assess use, clean up, and add preventive scanning.
4. **Vulnerable base image:** identify affected package/CVE, rebuild from a patched base, rescan, and redeploy by digest.
5. **Untrusted image:** attempt to deploy an unsigned or disallowed image and enforce admission policy.
6. **Compromised service account:** investigate excess permissions, revoke/replace credentials as appropriate, and verify reduced access.
7. **Unexpected egress:** identify destination and workload, apply scoped egress policy, and verify application dependencies still work.
8. **Malicious or tampered build artifact:** compare digest/provenance/signature, reject the untrusted artifact, and rebuild from a trusted workflow.
9. **Namespace isolation failure:** demonstrate missing NetworkPolicy, apply default-deny and explicit allow rules, then retest.
10. **Runtime suspicious process:** trigger a benign lab alert, investigate context, contain the workload, and record recovery evidence.

## 4. Suggested repository structure

Add the following alongside the networking phases:

```text
security/
├── README.md
├── 00-security-lab-architecture.md
├── 01-container-security/
├── 02-image-hardening-and-scanning/
├── 03-sbom-and-vulnerability-management/
├── 04-git-and-repository-security/
├── 05-private-registries-and-image-trust/
├── 06-ci-cd-and-supply-chain/
├── 07-kubernetes-rbac-and-identity/
├── 08-kubernetes-workload-hardening/
├── 09-admission-and-policy-as-code/
├── 10-runtime-security/
├── 11-real-world-incident-scenarios/
└── runbooks/
```

Create individual lab files as each exercise begins; this tree is proposed organization, not completed work.

## 5. Standard format for every security lab

1. **Objective and threat model** — asset, trust boundary, threat, and learning outcome.
2. **Environment** — exact host/cluster/runtime versions, topology, and isolation boundary.
3. **Baseline** — current configuration and expected safe state.
4. **Vulnerable or misconfigured state** — intentionally introduced lab-only condition.
5. **Detection** — commands, scanners, policies, logs, alerts, and evidence.
6. **Impact analysis** — what access or risk was demonstrated; avoid unsupported claims.
7. **Remediation** — least-privilege change, patch, policy, or credential rotation.
8. **Verification** — repeat the original test and prove the risk is reduced.
9. **Cleanup and rollback** — remove test resources and credentials; restore baseline.
10. **Findings and limitations** — observed facts, false positives, tool limitations, and what was not tested.
11. **Production guidance** — separately label recommended controls, ownership, monitoring, and operational trade-offs.

## 6. Suggested tools by capability

| Capability | Candidate tools |
|---|---|
| Image and filesystem inspection | Dive, container runtime CLI |
| Vulnerability scanning | Trivy, Grype |
| SBOM generation | Syft |
| Secret scanning | Gitleaks |
| Static analysis | Semgrep |
| Registry | OCI Distribution registry, Harbor |
| Signing and attestations | Cosign/Sigstore, ORAS |
| Kubernetes benchmark | kube-bench |
| Kubernetes manifest checks | kube-linter, Kubescape |
| Policy as code | Kyverno, OPA Gatekeeper |
| Runtime detection | Falco |
| Kubernetes operations | kubectl and distribution-specific tooling |

Tool selection is provisional. Install only when a lab needs it; record exact versions and avoid treating any single scanner or benchmark as a complete security assessment.

## 7. Definition of done

- Each lab has a documented threat model and isolated target.
- Findings include exact versions, commands, sanitized output, and image/manifest digests where relevant.
- Each major exercise demonstrates detection, remediation, and verification.
- Test credentials and vulnerable resources are removed or reset.
- Production recommendations are clearly separated from what was actually implemented.
- Real-world scenarios produce concise incident runbooks with evidence, containment, recovery, and lessons learned.
