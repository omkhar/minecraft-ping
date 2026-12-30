# Release Verification

This document uses ASD-STE100 Simplified Technical English.

`minecraft-ping` publishes signed release artifacts, signed SPDX SBOMs, and
checksums from the repository release workflow. Public releases also publish
GitHub provenance data. GitHub attestations are not available when a private
repository belongs to a personal account.

## Recommended Trust Check

For most users, use this verification procedure:

1. download the required artifact
2. verify it with `gh attestation verify`
3. optionally compare the published checksum and inspect the SBOM or provenance bundle for additional audit context

If `gh attestation verify` succeeds against the repository release workflow and tag, you have verified that the artifact matches a GitHub-published attestation for that release.

## Quick Verification With GitHub Attestations

Download the release assets you want to inspect:

```bash
gh release download vX.Y.Z \
  --repo omkhar/minecraft-ping \
  --pattern 'minecraft-ping_*' \
  --dir release-assets
```

Verify a downloaded artifact against the repository release workflow:

```bash
gh attestation verify release-assets/minecraft-ping_X.Y.Z_Linux_amd64.tar.gz \
  --repo omkhar/minecraft-ping \
  --signer-workflow omkhar/minecraft-ping/.github/workflows/release.yml \
  --source-ref refs/tags/vX.Y.Z \
  --deny-self-hosted-runners
```

Repeat that command for each artifact you care about.

### Platform Filename Map

Use the asset name that matches your platform:

- release archives follow `minecraft-ping_X.Y.Z_<OS>_<ARCH>`
- macOS, Linux, and source archives use `.tar.gz`
- Windows archives use `.zip`
- Linux packages use `minecraft-ping_X.Y.Z_linux_<arch>.<format>`

Intel macOS (`amd64`) archives are no longer part of the release matrix. `v2.0.6` is the final release that shipped a `Darwin_amd64` archive.

Examples:

- `minecraft-ping_X.Y.Z_Darwin_arm64.tar.gz`
- `minecraft-ping_X.Y.Z_Linux_amd64.tar.gz`
- `minecraft-ping_X.Y.Z_Windows_amd64.zip`
- `minecraft-ping_X.Y.Z_source.tar.gz`
- `minecraft-ping_X.Y.Z_linux_arm64.deb`

The attestation flow is the same for each published artifact. Replace the filename in the example command with the asset you downloaded.

## Checksums

`checksums.txt` is a convenience index of release-asset digests.
It is useful when you are mirroring assets, verifying multiple downloads at once, or comparing a local file against the published digest list.

Procedure:

1. download `checksums.txt`
2. find the expected line for your artifact
3. compute the local SHA-256 digest
4. confirm the values match

Example:

```bash
grep '<artifact>$' release-assets/checksums.txt
```

Then compute the local digest with the tool that matches your platform:

- macOS: `shasum -a 256 release-assets/<artifact>`
- Linux: `sha256sum release-assets/<artifact>`
- PowerShell: `Get-FileHash release-assets/<artifact> -Algorithm SHA256`

The checksum file supplies additional data. Use `gh attestation verify` or the
applicable provenance bundle for the primary verification.

## Optional Cosign Bundle Verification

Sigstore bundles also accompany release artifacts and SBOMs.
Use these when you want an offline-style blob verification path instead of the GitHub attestation flow.

To verify a specific artifact bundle directly with `cosign`:

```bash
cosign verify-blob \
  --bundle release-assets/minecraft-ping_X.Y.Z_Linux_amd64.tar.gz.sigstore.json \
  --certificate-identity-regexp '^https://github\.com/omkhar/minecraft-ping/\.github/workflows/release\.yml@refs/tags/v.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  release-assets/minecraft-ping_X.Y.Z_Linux_amd64.tar.gz
```

To verify a generated SBOM the same way, point `cosign verify-blob` at the `.spdx.json` file and its `.spdx.json.sigstore.json` bundle.

## Provenance Bundles

Public releases also include `.provenance.jsonl` assets.
These are downloadable copies of the GitHub artifact attestations for each published release artifact.

- To download one directly:

```bash
gh release download vX.Y.Z \
  --repo omkhar/minecraft-ping \
  --pattern 'minecraft-ping_X.Y.Z_Linux_amd64.tar.gz.provenance.jsonl' \
  --dir release-assets
```

- If you use `gh attestation verify`, you do not need the provenance bundles separately.
- If you need an auditable offline artifact trail, keep the provenance bundle alongside the release asset it describes.
- Continue to use `gh attestation verify` as the supported verification command.
  The provenance bundle contains an archived copy of the attestation that this command checks.

## SBOM Assets

Each published artifact also has:

- an SPDX SBOM file: `.spdx.json`
- a Sigstore bundle for that SBOM: `.spdx.json.sigstore.json`

The SBOMs describe artifact contents. They are useful for inventory, dependency review, and downstream compliance checks.
They supplement artifact verification rather than replace it.

## Main Branch Builds

The `Build Binaries` workflow (`.github/workflows/build-binaries.yml`) publishes a prerelease when a merge to `main` changes a shipped file.
It also runs each week and rebuilds when a new Go patch release is available.
These builds do not replace the tagged releases. The newest `vX.Y.Z` release stays the latest release.

- The tag is `build-<version>`.
- The version is `<upstream>+git<YYYYMMDDHHMMSS>.g<sha7>`.
  `<upstream>` is the newest `vX.Y.Z` tag without the `v`.
  A build of a merge uses the UTC commit time. A scheduled or manual build uses the UTC run time.
  Thus a rebuild of the same commit gets a higher version.
- The workflow does not delete or replace a published build.
- Linux packages use `minecraft-ping_<version>_<arch>.deb`. The package `Version` field is the same as `<version>`.
- Each build also contains the platform archives, `SHA256SUMS`, and a Cosign bundle for each `.deb` file and for `SHA256SUMS`.
- The release notes contain a `Go toolchain: goX.Y.Z` line.
- Builds do not contain SBOMs, GitHub provenance bundles, RPM or APK packages, or a source archive.

To verify a build package and the checksum file:

```bash
identity='https://github.com/omkhar/minecraft-ping/.github/workflows/build-binaries.yml@refs/heads/main'
issuer='https://token.actions.githubusercontent.com'
cosign verify-blob \
  --bundle SHA256SUMS.sigstore.json \
  --certificate-identity "$identity" \
  --certificate-oidc-issuer "$issuer" \
  SHA256SUMS
cosign verify-blob \
  --bundle minecraft-ping_<version>_amd64.deb.sigstore.json \
  --certificate-identity "$identity" \
  --certificate-oidc-issuer "$issuer" \
  minecraft-ping_<version>_amd64.deb
sha256sum --check --ignore-missing SHA256SUMS
```

## What Releases Contain

Published release assets include:

- platform archives for macOS `arm64`, Linux, and Windows
- a source archive
- Linux packages where supported by the release pipeline
- `checksums.txt`
- SPDX SBOM files and their Sigstore bundles
- GitHub provenance bundles for the published release artifacts
