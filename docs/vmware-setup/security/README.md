# VMware Lab Security Notes

This section records security concepts and verification practices used while preparing VMware guest installation media. It distinguishes observed lab results from checks that are still pending.

## 1. Why verify installation media?

An operating-system ISO is not just an ordinary download. A VM may boot from it and use its installer to partition virtual disks, install privileged system components, configure accounts, and establish the initial trust state of a server.

Verifying installation media helps us:

- detect incomplete, corrupted, or unexpectedly modified downloads;
- reduce troubleshooting caused by damaged installation media;
- confirm that the file matches the intended release and architecture;
- reduce the risk of using a substituted or tampered image;
- preserve an auditable record of the exact image used to build the lab.

A filename and a plausible file type are not proof of integrity or origin.

## 2. Three related but different security terms

### 2.1 Checksum / cryptographic hash

A checksum is a value calculated from file contents. For software verification we use a cryptographic hash such as SHA-256. SHA-256 produces a 256-bit digest, conventionally shown as 64 hexadecimal characters.

For this lab, macOS calculated the digest with:

```bash
shasum -a 256 "$HOME/Downloads/ubuntu-26.04.1-live-server-amd64.iso"
```

The digest lets us compare the local file with a digest published by the software publisher. A matching SHA-256 value is strong evidence that the bytes are identical to the file represented by that expected digest.

**A hash alone does not identify the publisher.** If an attacker can replace both a download and an unauthenticated checksum file, the replacement can still pass a simple comparison.

### 2.2 Public key and key fingerprint

In public-key cryptography, a key pair contains:
- a **private key**, which its owner keeps secret and uses to create signatures;
- a **public key**, which others can use to verify signatures.

A public-key fingerprint is a shorter identifier calculated from the public key. It helps people check that the key they obtained is the intended key.

The fingerprint is not the ISO checksum. It identifies the public key, not the ISO file.

Before relying on a public key, compare its full fingerprint with the fingerprint published through an independently trusted, official publisher channel. Do not assume a key is authentic merely because it was downloaded from the same location as the ISO or checksum manifest.

### 2.3 Digital signature

A digital signature is created using the signer's private key. A verifier uses the corresponding public key to check that:
- the signed data has not changed since it was signed; and
- the signature was made by whoever controls the matching private key.

A valid signature does not automatically prove that the key belongs to Ubuntu. That is why key identity and fingerprint verification matter.

## 3. How the verification chain fits together

The process has two separate checks:

1. **Authenticate the checksum manifest.** Verify the detached GPG signature on Ubuntu's `SHA256SUMS` file using an Ubuntu public key whose fingerprint has been independently confirmed.
2. **Verify the ISO against the manifest.** Compare the local ISO's SHA-256 digest with the entry for the exact filename in that authenticated manifest.

Conceptual flow:

```text
Ubuntu trusted signing-key fingerprint
                 |
                 v
       Confirm public-key identity
                 |
                 v
SHA256SUMS.gpg --verify--> SHA256SUMS
                              |
                              v
                 SHA-256 entry for ISO
                              |
                              v
                 Compare local ISO hash
                              |
                              v
                   ISO matches manifest
```

The fingerprint, signature, and checksum are complementary:
- **SHA-256 checksum:** are these file bytes the expected bytes?
- **Public-key fingerprint:** is this the public key we intend to trust?
- **GPG signature:** was this manifest signed by the holder of the matching private key and has it remained unchanged?

## 4. Lab commands and their purpose

The following commands illustrate the workflow. Use the release-specific official Ubuntu directory and current Ubuntu verification guidance. Do not treat a signature as trusted until the signing-key fingerprint has been checked independently.

Download the manifest and detached signature:

```bash
cd "$HOME/Downloads"
curl -fLO https://releases.ubuntu.com/26.04/SHA256SUMS
curl -fLO https://releases.ubuntu.com/26.04/SHA256SUMS.gpg
```

Find the exact image entry:

```bash
grep -F "ubuntu-26.04.1-live-server-amd64.iso" SHA256SUMS
```

Compare the local file with entries in the manifest:

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing
```

Expected successful result:

```text
ubuntu-26.04.1-live-server-amd64.iso: OK
```

After obtaining the appropriate Ubuntu public key and independently confirming its full fingerprint, verify the detached signature using the trusted keyring. For example, when the keyring file and signature files are in the current directory:

```bash
gpgv --keyring ./ubuntu.gpg SHA256SUMS.gpg SHA256SUMS
```

A successful GPG result is meaningful only if `ubuntu.gpg` contains the correct, independently authenticated Ubuntu signing key. A keyring downloaded from a server is not self-authenticating.

## 5. Current lab verification record — 2026-12-24

### Observed facts

| Item | Result |
|---|---|
| ISO | `ubuntu-26.04.1-live-server-amd64.iso` |
| Local location | `~/Downloads/ubuntu-26.04.1-live-server-amd64.iso` |
| File identification | Ubuntu Server 26.04.1 LTS, AMD64; ISO 9660 and bootable according to macOS `file` |
| Local SHA-256 | `cc8a95cde20f6ced61a322420de00f10cc3c90ced545daa46cb9c1a117f1d927` |
| Manifest source | `https://releases.ubuntu.com/26.04/SHA256SUMS` |
| Detached signature | `https://releases.ubuntu.com/26.04/SHA256SUMS.gpg` |
| Exact ISO entry found in manifest | Yes |
| Manifest digest for ISO | `cc8a95cde20f6ced61a322420de00f10cc3c90ced545daa46cb9c1a117f1d927` |
| Ubuntu CD Image signing-key fingerprint | `843938DF228D22F7B3742BC0D94AA3F0EFE21092` |
| Key identity | Ubuntu CD Image Automatic Signing Key (2012), `cdimage@ubuntu.com` |
| Detached signature verification | PASS — `gpgv` returned `Good signature` |
| Final ISO checksum comparison | PASS — `ubuntu-26.04.1-live-server-amd64.iso: OK` |
| Used to install a VMware guest | NOT YET — guest installation has not started |

### Commands and observed verification results

GnuPG was installed with MacPorts because Homebrew could not write to `/usr/local/libexec` on this Intel Mac. The working executable paths are under `/opt/local/bin`.

```bash
sudo /opt/local/bin/port install gnupg2
/opt/local/bin/gpg --version
/opt/local/bin/gpgv --version
```

The public keyring used for inspection was `~/Downloads/ubuntu.gpg`. Its key listing included the Ubuntu CD Image Automatic Signing Key (2012) with this full fingerprint:

```text
8439 38DF 228D 22F7 B374 2BC0 D94A A3F0 EFE2 1092
```

This fingerprint was compared with the independently published Ubuntu CD image signing-key fingerprint before relying on the signature.

The first attempt used `gpg --verify` with `--no-default-keyring --keyring`. GnuPG reported that the specified keyring was ignored because `use-keyboxd` was enabled, followed by `Can't check signature: No public key`. This was a local keyring-selection/configuration issue; it was not a failed signature result.

The successful verification used `gpgv` with the explicit keyring:

```bash
/opt/local/bin/gpgv \
  --keyring "$HOME/Downloads/ubuntu.gpg" \
  "$HOME/Downloads/SHA256SUMS.gpg" \
  "$HOME/Downloads/SHA256SUMS"
```

Observed result:

```text
gpgv: Signature made Thu Aug 27 17:43:09 2026 CDT
gpgv:                using RSA key 843938DF228D22F7B3742BC0D94AA3F0EFE21092
gpgv: Good signature from "Ubuntu CD Image Automatic Signing Key (2012) <cdimage@ubuntu.com>"
```

After successful signature verification, the ISO checksum was checked again:

```bash
cd "$HOME/Downloads"
shasum -a 256 -c SHA256SUMS --ignore-missing
```

Observed result:

```text
ubuntu-26.04.1-live-server-amd64.iso: OK
```

### Final verification status

**PASS — Ubuntu ISO verification completed.** The independently checked signing-key fingerprint identifies the intended Ubuntu CD image key; `gpgv` validated the detached signature on the checksum manifest; and the local ISO's SHA-256 digest matched the corresponding entry in that authenticated manifest.

The ISO has been verified but has **not** yet been used to install a VMware guest. This record establishes the checks performed on 2026-12-24; it does not claim that a VM has been created or installed.

## 6. Security lessons for the lab

- Prefer official publisher release locations for installation media and checksum manifests.
- Match the exact release, point release, architecture, and filename. Do not compare an ISO against a manifest for another release.
- Treat checksums and signatures as separate checks; neither replaces the other.
- Verify public-key fingerprints through an independent trusted channel before trusting signatures.
- Keep a record of source URL, filename, architecture, digest, verification commands, date, and results.
- Do not install or boot from media whose verification failed or whose provenance remains uncertain.
- A successful checksum comparison proves a match to the supplied manifest; it does not by itself prove the manifest is authentic.

## 7. Scope and limitations

This is a practical lab verification record, not a complete production software-supply-chain policy. Production environments may additionally require controlled key distribution, key rotation and revocation procedures, trusted build provenance, artifact retention, access controls, and centralized audit records.
