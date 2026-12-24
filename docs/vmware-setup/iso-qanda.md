# VMware ISO Q&A

This page explains ISO images used as virtual-machine installation media, with a focus on verifying Ubuntu Server installation downloads before attaching them to a VMware Fusion VM.

**Scope:** This page combines general ISO/checksum concepts with the specific Ubuntu ISO inspected on 2026-12-24. A command being documented does not mean a verification step has been completed; observed results and pending checks are labeled separately.

## Q: What is an ISO file?

An ISO file is a single image file that represents the contents and boot structure of an optical disc, such as a CD or DVD. Operating-system installers are commonly distributed as bootable ISO images.

In VMware Fusion, the ISO can be connected to a VM's virtual CD/DVD drive. The VM boots from that virtual media and runs the operating-system installer.

An ISO is not the installed operating system or a virtual hard disk:
- **ISO:** installation media, usually read-only when mounted by the VM.
- **Virtual disk (for example, VMDK):** the VM's writable disk where Ubuntu is installed.
- **VM bundle (.vmwarevm):** the VMware VM package containing its configuration and virtual disk files.

## Q: What is a checksum?

A checksum is a value calculated from the contents of a file. It can be used to detect whether a file differs from a known-good copy.

For software downloads, a cryptographic hash such as **SHA-256** is commonly used. SHA-256 produces a 256-bit digest, normally displayed as 64 hexadecimal characters.

Think of the digest as a digital fingerprint:
- The same exact file should produce the same SHA-256 digest.
- If the file changes, even slightly, its digest will almost certainly change.
- The digest does not reveal or restore the file's contents.
- A checksum is not encryption; it does not hide the file.

## Q: What does `shasum -a 256` do on macOS?

The command calculates a SHA-256 digest for the specified file:

```bash
shasum -a 256 "$ISO"
```

Command breakdown:

| Part | Meaning |
|---|---|
| `shasum` | macOS command-line utility for calculating and checking hash digests. |
| `-a 256` | Select the SHA-256 algorithm. |
| `"$ISO"` | The file whose contents are being hashed. Quoting protects paths that contain spaces. |

The command prints the digest followed by the filename. It reads the file; it does not modify the ISO.

## Q: Why did we calculate a checksum for the downloaded Ubuntu ISO?

The ISO is the installation media we plan to attach to the temporary VMware test VM. Checking it before installation is a sensible supply-chain and troubleshooting step.

A checksum comparison helps detect:
- an incomplete or corrupted download;
- accidental modification after download;
- a file that does not match the publisher's expected release artifact.

This reduces the chance of troubleshooting an installer problem caused by damaged media. It is also a basic habit for handling operating-system images and other important software artifacts.

## Q: Why is checksum verification important before installing an operating systems ISO?

A bootable ISO is trusted installation media: the installer may partition disks, create users, install system packages, and establish the starting state of a server or lab. Before allowing a VM to boot from it, we want evidence that the file is the exact release artifact we intended to download.

Checksum verification is important for several reasons:

1. **Detect download damage.** Network interruptions, storage problems, or other transfer errors can leave a file incomplete or altered. A matching SHA-256 digest is strong evidence that the local bytes match the published file.
2. **Detect unexpected changes.** If the ISO is modified after download, recalculating its digest will produce a different value with overwhelming probability.
3. **Reduce installation troubleshooting.** If the installer behaves unexpectedly, a verified ISO helps rule out a damaged or substituted installation image as the cause.
4. **Support software supply-chain security.** Verifying the checksum against an authenticated publisher manifest helps establish that the image matches the release artifact Ubuntu published—not merely a file with a plausible name.
5. **Make the process repeatable and auditable.** Recording the release, architecture, source, digest, and verification result lets us confirm exactly which installation media was used later.

**Important distinction:** a locally calculated checksum is not proof by itself. It becomes useful for verification when compared with the expected digest from a trusted source. A signed checksum manifest adds publisher authentication: first validate the manifest's signature with a trusted Ubuntu signing key, then compare the ISO with the digest in that manifest.

For this VMware lab, the practical rule is: **calculate locally → authenticate Ubuntu's checksum manifest → compare the ISO → only then use the ISO as installation media.** All three verification stages were completed successfully for this ISO on 2026-12-24.

**Important:** calculating a SHA-256 value locally is only the first half of verification. The value must be compared with a trusted checksum published by Ubuntu. For stronger authenticity assurance, verify Ubuntu's signed checksum manifest using Ubuntu's signing key. A hash copied from an untrusted location could be replaced along with a malicious file.

## Q: What did our Ubuntu ISO inspection show on 2026-12-24?

The user ran these read-only inspection commands on the Mac:

```bash
ISO="$HOME/Downloads/ubuntu-26.04.1-live-server-amd64.iso"

ls -lh "$ISO"
file "$ISO"
shasum -a 256 "$ISO"
```

Observed output:

```text
-rw-r--r--@ 1 sandeshlamsal  staff   2.7G Dec 21 10:08 /Users/sandeshlamsal/Downloads/ubuntu-26.04.1-live-server-amd64.iso

/Users/sandeshlamsal/Downloads/ubuntu-26.04.1-live-server-amd64.iso:
ISO 9660 CD-ROM filesystem data (DOS/MBR boot sector)
'Ubuntu-Server 26.04.1 LTS amd64' (bootable)

cc8a95cde20f6ced61a322420de00f10cc3c90ced545daa46cb9c1a117f1d927
/Users/sandeshlamsal/Downloads/ubuntu-26.04.1-live-server-amd64.iso
```

What this establishes:
- The file exists at the recorded path.
- Its displayed size is 2.7 GB.
- macOS recognizes it as an ISO 9660 image with a DOS/MBR boot sector and identifies it as bootable Ubuntu Server 26.04.1 LTS for AMD64.
- The local SHA-256 digest was calculated successfully.

**What this establishes:** this inspection recorded the local file and digest. The subsequent verification record below documents the authenticated-manifest comparison and successful signature check.

## Q: How do I compare the local checksum with Ubuntu's published checksum?

Use the official Ubuntu release download page for the exact release and architecture. Download the checksum manifest (usually named `SHA256SUMS`) from that same official release directory.

After saving the manifest locally, search it for the exact ISO filename:

```bash
cd "$HOME/Downloads"

grep 'ubuntu-26.04.1-live-server-amd64.iso' SHA256SUMS
```

Then compare the published digest with the locally calculated digest. They must match exactly.

You can also let macOS check the file against the manifest:

```bash
grep -F "ubuntu-26.04.1-live-server-amd64.iso" SHA256SUMS | shasum -a 256 -c
```
Expected successful result for the target ISO:

```text
ubuntu-26.04.1-live-server-amd64.iso: OK
```

Run the check from the directory containing both the ISO and the manifest, or adjust the manifest's file paths accordingly. Filtering the manifest first ensures that only the target ISO entry is checked. If the grep command returns no line, stop and obtain the correct manifest for the exact Ubuntu release; do not compare against a different release or architecture.

## Q: What does GPG signature verification add?

A checksum manifest proves that the ISO matches the digest in that manifest. But if an attacker could replace both the ISO and the manifest, a plain checksum comparison alone would not establish that the manifest came from Ubuntu.

Ubuntu publishes a detached signature for its checksum manifest (commonly `SHA256SUMS.gpg`). GPG can verify that signature against a trusted Ubuntu signing key.

The high-level verification chain is:

1. Obtain the ISO, checksum manifest, and detached signature from Ubuntu's official release source.
2. Verify the manifest's signature using the appropriate trusted Ubuntu release signing key.
3. Check the ISO against the now-authenticated manifest with `shasum -a 256 -c`.

Follow Ubuntu's current official verification instructions for key fingerprints and keyring setup. Do not trust a signing key merely because it was downloaded alongside the ISO; confirm its fingerprint through an independent official Ubuntu channel.

## Q: Is a checksum the same as a digital signature?

No.

| Checksum / hash | Digital signature |
|---|---|
| Calculates a digest from file contents. | Uses a private signing key to sign data (commonly the checksum manifest). |
| Detects differences when compared with a trusted expected digest. | Helps establish that the signed manifest was produced by the holder of the corresponding private key and was not altered. |
| Does not identify who published the digest. | Can be checked using the publisher's trusted public key. |

For trusted software-download verification, use both: authenticate the publisher's signed manifest, then compare the ISO to the manifest.

## Q: Does running `file` verify the ISO's integrity?

No. The `file` command identifies a file's format based on its contents and signatures. It helps confirm that the downloaded file looks like a bootable ISO image, but it does not prove that every byte is intact or that the file came from Ubuntu.

Use the checks for different purposes:

| Command | What it tells us |
|---|---|
| `ls -lh "$ISO"` | File exists and shows its size and timestamp. |
| `file "$ISO"` | Recognized file type and some boot/image metadata. |
| `shasum -a 256 "$ISO"` | Calculates the local SHA-256 digest. |
| `shasum -a 256 -c SHA256SUMS --ignore-missing` | Compares the local file with entries in the supplied manifest. |
| `gpg --verify SHA256SUMS.gpg SHA256SUMS` | Verifies the manifest's detached signature, provided the signing key is trusted. |

## Q: What should we record before using an ISO in VMware?

Record:
- exact ISO filename and full path;
- OS release and architecture;
- file size;
- local SHA-256 digest;
- source URL / official release page;
- whether the official checksum comparison passed;
- whether the signed checksum manifest was verified;
- date of verification.

Do not describe a checksum as "verified" unless it was compared against a trusted expected digest. Keep the local calculation and publisher verification as separate checklist items.

## Current ISO verification record

**Completed verification on 2026-12-24:** Ubuntu CD Image Automatic Signing Key (2012) fingerprint `843938DF228D22F7B3742BC0D94AA3F0EFE21092` was confirmed against Ubuntu's independently published fingerprint. `/opt/local/bin/gpgv --keyring "$HOME/Downloads/ubuntu.gpg" "$HOME/Downloads/SHA256SUMS.gpg" "$HOME/Downloads/SHA256SUMS"` returned `Good signature`, and the final `shasum -a 256 -c SHA256SUMS --ignore-missing` returned `ubuntu-26.04.1-live-server-amd64.iso: OK`. The ISO is verified but has not yet been used to install a VMware guest.

| Item | Status / observed value |
|---|---|
| ISO | `ubuntu-26.04.1-live-server-amd64.iso` |
| Local path | `~/Downloads/ubuntu-26.04.1-live-server-amd64.iso` |
| Release / architecture identified by `file` | Ubuntu Server 26.04.1 LTS, AMD64 |
| Size | 2.7 GB |
| ISO format recognition | PASS — ISO 9660, bootable |
| Local SHA-256 calculation | PASS |
| Local SHA-256 | `cc8a95cde20f6ced61a322420de00f10cc3c90ced545daa46cb9c1a117f1d927` |
| Comparison with official Ubuntu SHA256SUMS | PASS — `ubuntu-26.04.1-live-server-amd64.iso: OK` |
| GPG verification of official checksum manifest | PASS — `gpgv` reported `Good signature` from Ubuntu CD Image Automatic Signing Key (2012) |
| Used to install a VMware guest | NOT YET — guest installation has not started |

## Lab safety note

Only attach installation media after confirming it is the intended release and architecture. Keep the ISO separate from the VM's virtual hard disk. Do not delete or overwrite the source ISO as part of VM teardown unless that cleanup is separately intended.
 SHA256SUMS | shasum -a 256 -c
```

Expected successful result for the target ISO:

```text
ubuntu-26.04.1-live-server-amd64.iso: OK
```

Run the check from the directory containing both the ISO and the manifest, or adjust the manifest's file paths accordingly. If the manifest does not contain this exact filename, stop and obtain the correct manifest for the exact Ubuntu release; do not compare against a different release or architecture.

## Q: What does GPG signature verification add?

A checksum manifest proves that the ISO matches the digest in that manifest. But if an attacker could replace both the ISO and the manifest, a plain checksum comparison alone would not establish that the manifest came from Ubuntu.

Ubuntu publishes a detached signature for its checksum manifest (commonly `SHA256SUMS.gpg`). GPG can verify that signature against a trusted Ubuntu signing key.

The high-level verification chain is:

1. Obtain the ISO, checksum manifest, and detached signature from Ubuntu's official release source.
2. Verify the manifest's signature using the appropriate trusted Ubuntu release signing key.
3. Check the ISO against the now-authenticated manifest with `shasum -a 256 -c`.

Follow Ubuntu's current official verification instructions for key fingerprints and keyring setup. Do not trust a signing key merely because it was downloaded alongside the ISO; confirm its fingerprint through an independent official Ubuntu channel.

## Q: Is a checksum the same as a digital signature?

No.

| Checksum / hash | Digital signature |
|---|---|
| Calculates a digest from file contents. | Uses a private signing key to sign data (commonly the checksum manifest). |
| Detects differences when compared with a trusted expected digest. | Helps establish that the signed manifest was produced by the holder of the corresponding private key and was not altered. |
| Does not identify who published the digest. | Can be checked using the publisher's trusted public key. |

For trusted software-download verification, use both: authenticate the publisher's signed manifest, then compare the ISO to the manifest.

## Q: Does running `file` verify the ISO's integrity?

No. The `file` command identifies a file's format based on its contents and signatures. It helps confirm that the downloaded file looks like a bootable ISO image, but it does not prove that every byte is intact or that the file came from Ubuntu.

Use the checks for different purposes:

| Command | What it tells us |
|---|---|
| `ls -lh "$ISO"` | File exists and shows its size and timestamp. |
| `file "$ISO"` | Recognized file type and some boot/image metadata. |
| `shasum -a 256 "$ISO"` | Calculates the local SHA-256 digest. |
| `shasum -a 256 -c SHA256SUMS --ignore-missing` | Compares the local file with entries in the supplied manifest. |
| `gpg --verify SHA256SUMS.gpg SHA256SUMS` | Verifies the manifest's detached signature, provided the signing key is trusted. |

## Q: What should we record before using an ISO in VMware?

Record:
- exact ISO filename and full path;
- OS release and architecture;
- file size;
- local SHA-256 digest;
- source URL / official release page;
- whether the official checksum comparison passed;
- whether the signed checksum manifest was verified;
- date of verification.

Do not describe a checksum as "verified" unless it was compared against a trusted expected digest. Keep the local calculation and publisher verification as separate checklist items.

## Current ISO verification record

| Item | Status / observed value |
|---|---|
| ISO | `ubuntu-26.04.1-live-server-amd64.iso` |
| Local path | `~/Downloads/ubuntu-26.04.1-live-server-amd64.iso` |
| Release / architecture identified by `file` | Ubuntu Server 26.04.1 LTS, AMD64 |
| Size | 2.7 GB |
| ISO format recognition | PASS — ISO 9660, bootable |
| Local SHA-256 calculation | PASS |
| Local SHA-256 | `cc8a95cde20f6ced61a322420de00f10cc3c90ced545daa46cb9c1a117f1d927` |
| Comparison with official Ubuntu SHA256SUMS | PASS — `ubuntu-26.04.1-live-server-amd64.iso: OK` |
| GPG verification of official checksum manifest | PASS — `gpgv` reported `Good signature` from Ubuntu CD Image Automatic Signing Key (2012) |
| Used to install a VMware guest | NOT YET — guest installation has not started |

## Lab safety note

Only attach installation media after confirming it is the intended release and architecture. Keep the ISO separate from the VM's virtual hard disk. Do not delete or overwrite the source ISO as part of VM teardown unless that cleanup is separately intended.
