# Binary Verification (SLSA Level 3)

> Last verified: v1.218.7. Distribution channels and integrity mechanisms re-checked against
> the v1.240.0 release assets and `.github/workflows/release.yml` (2026-12-15).

NFTBan distributes the pre-built Go binary `nftban-core` with SLSA Level 3 provenance.

---

## Overview

NFTBan distributes the pre-built Go binary `nftban-core` with **SLSA Level 3** provenance. This means you can cryptographically verify that:

1. The binary was built from NFTBan's official GitHub repository
2. The binary was built in an isolated, tamper-resistant environment
3. The binary matches the exact source code commit claimed

4. The binary was not modified after build

> **Scope (be precise).** SLSA Level 3 provenance covers the standalone release asset
> **`nftban-core-linux-amd64`** only. The `nftban-core` inside the RPM/DEB packages is built
> by a separate release job, so this provenance does not describe it. The `nftband` binary and
> the RPM/DEB **packages** are covered by SHA-256 checksums (`SHA256SUMS`) only and are **not
> cryptographically signed** (no GPG or cosign signatures).

### Integrity mechanisms (as of v1.240.0)

| Mechanism | What exists | What it shows |
|---|---|---|
| Checksums | `SHA256SUMS` in each GitHub release, covering the packages and the standalone binaries. The release pipeline checks the downloaded assets against the build checksums before publishing. | Your file equals the file listed in the same release. |
| Signatures | None. The packages and `SHA256SUMS` are not signed. | — |
| Provenance / attestation | SLSA Level 3 provenance (`nftban-core-linux-amd64.intoto.jsonl`), produced by the OpenSSF `slsa-github-generator` Go builder and signed through Sigstore, for `nftban-core-linux-amd64` only. | Which repository, commit and builder produced that one binary. |
| SBOM | `sbom.spdx.json`: a component list of the packages and `nftband-linux-amd64`. Not listed in `SHA256SUMS`. | Components, not vulnerabilities. |
| Automated verification on install | None in the packages: installing an `.rpm` or `.deb` does not check checksums or provenance. | — |

Each release also ships `VERIFY.txt` with the exact verification commands for that release.

---

## What is SLSA?

| Term | Description |
|------|-------------|
| **SLSA** | Supply-chain Levels for Software Artifacts |
| **Provider** | OpenSSF (Open Source Security Foundation) |
| **Level 3** | Authenticated builders + non-falsifiable provenance |
| **Provenance** | Signed proof of how a binary was built |

### SLSA Levels

| Level | Requirements | NFTBan |
|-------|--------------|--------|
| SLSA 1 | Provenance exists | ✅ |
| SLSA 2 | Build service is tamper-resistant | ✅ |
| **SLSA 3** | **Authenticated, isolated builders** | ✅ |
| SLSA 4 | Reproducible builds | ❌ (future) |

---

## NFTBan Binaries

| Binary | Description | CGO |
|--------|-------------|-----|
| `nftban-core` | Main CLI backend (feeds, geoip, sync) | No |

### Architectures

- `linux-amd64` (x86_64) only. As of v1.237.0 the release assets are
  `nftban-core-linux-amd64` and its provenance `nftban-core-linux-amd64.intoto.jsonl`;
  no ARM64 binary is published.

> **Historical note (≤ v1.100.0).** Releases up to v1.100.0 also shipped `nftban-ui` (Web GUI server, port 3940) and `nftban-ui-auth` (PAM authentication daemon). Both were retired in v1.100.1b.A and removed entirely by v1.100.1b.D. SLSA build coverage now applies only to `nftban-core`. See [archive/Web-GUI-and-nftban-ui-retired](Web-GUI-and-nftban-ui-retired).

---

## Verifying Binaries

### Step 1: Install SLSA Verifier

```bash
# Using Go
go install github.com/slsa-framework/slsa-verifier/v2/cli/slsa-verifier@latest

# Or download binary from:
# https://github.com/slsa-framework/slsa-verifier/releases
```

### Step 2: Download Binary and Provenance

From GitHub Releases:
```bash
# Download binary
curl -LO https://github.com/itcmsgr/nftban/releases/download/v1.0.0/nftban-core-linux-amd64

# Download provenance
curl -LO https://github.com/itcmsgr/nftban/releases/download/v1.0.0/nftban-core-linux-amd64.intoto.jsonl
```

### Step 3: Verify

```bash
slsa-verifier verify-artifact nftban-core-linux-amd64 \
  --provenance-path nftban-core-linux-amd64.intoto.jsonl \
  --source-uri github.com/itcmsgr/nftban \
  --source-tag v1.0.0
```

### Expected Output

```
Verified signature against tlog entry index X
Verified SLSA provenance
PASSED: Verified SLSA provenance
```

### If Verification Fails

```
FAILED: could not verify provenance
```

**Do NOT use the binary if verification fails!**

---

## What the Provenance Contains

The `.intoto.jsonl` file contains:

```json
{
  "predicateType": "https://slsa.dev/provenance/v1",
  "predicate": {
    "buildDefinition": {
      "buildType": "https://github.com/slsa-framework/slsa-github-generator/go@v1"
    },
    "runDetails": {
      "builder": {
        "id": "https://github.com/slsa-framework/slsa-github-generator/.github/workflows/builder_go_slsa3.yml@refs/tags/v2.0.0"
      }
    }
  },
  "subject": [
    {
      "name": "nftban-core-linux-amd64",
      "digest": {
        "sha256": "abc123..."
      }
    }
  ]
}
```

This proves:
- **Who** built it (OpenSSF's trusted builder)
- **Where** the source came from (GitHub repo)
- **What** commit was used
- **How** it was built (exact build parameters)

---

## Distribution Channels

### Option 1: GitHub Releases (SLSA Verified)

```bash
# Download and verify (recommended)
curl -LO https://github.com/itcmsgr/nftban/releases/download/v1.0.0/nftban-core-linux-amd64
curl -LO https://github.com/itcmsgr/nftban/releases/download/v1.0.0/nftban-core-linux-amd64.intoto.jsonl

slsa-verifier verify-artifact nftban-core-linux-amd64 \
  --provenance-path nftban-core-linux-amd64.intoto.jsonl \
  --source-uri github.com/itcmsgr/nftban
```

### Option 2: Packages from GitHub Releases

Download the `.rpm` or `.deb` and `SHA256SUMS` from the same release and check the package
with `sha256sum -c SHA256SUMS --ignore-missing` before you install it (see
[Installation Guide](Installation-Guide)). The packages carry no signature and no provenance,
and the package install does not verify itself.

As of v1.240.0 the supported install path is the release packages. This page no longer
lists a `curl … | bash` installer: automatic provenance verification by such an installer
could not be confirmed. The repository's `install.sh` is a source-checkout bootstrap. From a source checkout,
`install/download-binaries.sh` downloads the standalone binaries and checks them with
`slsa-verifier` or against `SHA256SUMS`. When the provenance file or the checksum entry is
missing, it warns and skips that check rather than stopping.

---

## SHA256 vs SLSA

| Feature | SHA256 Only | SLSA Provenance |
|---------|-------------|-----------------|
| Integrity check | ✅ | ✅ |
| Tamper detection | ✅ | ✅ |
| Source verification | ❌ | ✅ |
| Build environment proof | ❌ | ✅ |
| Commit traceability | ❌ | ✅ |
| Cryptographic signing | ❌ | ✅ |

**Bottom line:** SHA256 tells you "this file wasn't corrupted." SLSA tells you "this file came from the official repo, built securely."

---

## For Package Maintainers

If you're building NFTBan packages for a Linux distribution:

### Verifying Source

```bash
# Clone with specific tag
git clone --branch v1.0.0 https://github.com/itcmsgr/nftban.git

# Verify tag signature (if GPG signed)
git tag -v v1.0.0
```

### Using Pre-built Binaries

If your package uses pre-built binaries from releases:

```bash
# In your package build script
slsa-verifier verify-artifact nftban-core-linux-amd64 \
  --provenance-path nftban-core-linux-amd64.intoto.jsonl \
  --source-uri github.com/itcmsgr/nftban \
  --source-tag "${PKGVER}"
```

### Building from Source

```bash
# Build with same flags as SLSA builder
CGO_ENABLED=0 go build \
  -trimpath \
  -mod=readonly \
  -ldflags="-s -w -X main.Version=${VERSION}" \
  ./cmd/nftban-core
```

---

## Troubleshooting

### "No provenance found"

The binary was downloaded without its `.intoto.jsonl` file. Download both:
```bash
curl -LO https://github.com/.../nftban-core-linux-amd64
curl -LO https://github.com/.../nftban-core-linux-amd64.intoto.jsonl
```

### "Source URI mismatch"

You're verifying against the wrong repository:
```bash
# Wrong
--source-uri github.com/someone-else/nftban

# Correct
--source-uri github.com/itcmsgr/nftban
```

### "Tag mismatch"

Binary was built from different tag:
```bash
# Check provenance for actual tag
cat nftban-core-linux-amd64.intoto.jsonl | jq .predicate
```

---

## References

- [SLSA Framework](https://slsa.dev/)
- [OpenSSF SLSA Go Builder](https://github.com/slsa-framework/slsa-github-generator)
- [SLSA Verifier](https://github.com/slsa-framework/slsa-verifier)
- [In-toto Attestation Format](https://in-toto.io/)

---

## Quick Reference

```bash
# Install verifier
go install github.com/slsa-framework/slsa-verifier/v2/cli/slsa-verifier@latest

# Verify binary
slsa-verifier verify-artifact BINARY \
  --provenance-path BINARY.intoto.jsonl \
  --source-uri github.com/itcmsgr/nftban

# List release artifacts
gh release view v1.0.0 --repo itcmsgr/nftban

# Download all artifacts
gh release download v1.0.0 --repo itcmsgr/nftban
```

---

## See Also

- [Security Architecture](Security-Architecture) - Security model
- [Installation Guide](Installation-Guide) - Installation procedures

---

**Validation:** the table of integrity mechanisms was compared with the v1.240.0 release assets and `.github/workflows/release.yml`, 2026-12-15. The verification commands themselves: not yet verified for v1.240.0.
