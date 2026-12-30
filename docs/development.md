# Development

This document uses ASD-STE100 Simplified Technical English.

This document tells maintainers and contributors how to validate a change.

## Prerequisites

- Use the Go toolchain version declared in `go.mod`.
- Before a release, update `go.mod` to the latest stable Go patch release that you intend to support.
- For the container-backed integration path, install Docker or Podman.
- For full local parity checks, use an environment with working IPv4 and IPv6 loopback networking.

## Day-To-Day Workflow

Useful commands during normal development:

```bash
make test
make verify
make coverage
make clean-repo
go run . -h
go run . -V
```

## Local Preflight

Before opening a pull request, run the checks that are reasonable to execute locally:

```bash
make verify
make coverage
make clean-repo
```

If you edit [AGENTS.md](../AGENTS.md) or anything under `.agents/skills/`, regenerate and verify the agent-native mirrors in the same change:

```bash
make agents-sync
make agents-verify
```

`make agents-verify` checks generated-surface drift only. It does not install or invoke LLM CLIs, and CI must not require provider API keys for agent-surface validation.

If you have `deadcode`, run it before a large refactor or a change that removes
much code:

```bash
make deadcode
```

If you have `go-mutesting` installed locally, run mutation checks before large refactors or protocol changes:

```bash
make mutation
```

That mutation entrypoint covers the supported non-`main` packages. The root CLI and command packages stay guarded by their focused unit tests, mutation-killer tests, and integration coverage.

If you have these tools, run the same types of checks that CI runs:

- `actionlint`
- `gofmt`
- `goimports`
- `staticcheck`
- `ineffassign`
- `gocritic`
- `govulncheck`
- `gosec`
- `gitleaks`

CI defines the required tool versions and matrix coverage.
See [Runtime Versions](RUNTIME.md) for the current pins and the update procedure.

If `mandoc` is available locally, it is also worth checking the man page source:

```bash
mandoc -Tlint man/minecraft-ping.1
```

## Networking, Packaging, And Release-Path Changes

If your change touches networking behavior, release automation, or integration harnesses, also validate the release path locally:

```bash
make integration
```

`make integration` and `scripts/run_release_integration.sh` build local binaries in a temporary directory, then run the integration harness against those locally built artifacts. They do not validate the release archives under `dist/`.

By default, the integration script validates the native staging backend. To exercise the Linux container-backed path locally:

```bash
CONTAINER_CLI="${CONTAINER_CLI:-docker}"
"$CONTAINER_CLI" build -f docker/staging-minecraft.Dockerfile -t minecraft-staging-image:ci .
MINECRAFT_RELEASE_INTEGRATION_BACKEND=container scripts/run_release_integration.sh
```

Useful environment overrides:

- `CONTAINER_CLI`: container runtime to use, for example `docker` or `podman`
- `MINECRAFT_STAGING_IMAGE`: staging image tag
- `MINECRAFT_STAGING_IMAGE_ARCHIVE`: compressed image archive to load before running
- `MINECRAFT_RELEASE_INTEGRATION_CONTAINER_NAME`: explicit container name

The helper script is a Bash entry point. On Windows, use Git Bash or WSL. If you need a native PowerShell equivalent for the binary backend, build the probe binary and staging server first, then run:

```powershell
$work = Join-Path $env:TEMP "minecraft-ping-dev"
New-Item -ItemType Directory -Force -Path $work | Out-Null
go build -o (Join-Path $work 'minecraft-ping.exe') .
go build -o (Join-Path $work 'minecraft-staging-server.exe') ./cmd/staging-server
go run ./cmd/release-integration `
  -binary (Join-Path $work 'minecraft-ping.exe') `
  -backend binary `
  -server-binary (Join-Path $work 'minecraft-staging-server.exe')
```

## Linux Package Smoke Reproduction

If your change touches packaging, reproduce the Linux package smoke path locally when your environment supports it.

Build snapshot release artifacts:

```bash
goreleaser release --snapshot --clean --skip=sign
```

That step is the start of the release-artifact path. The commands below validate the generated archives and packages in `dist/`, not the locally built binaries used by `make integration`.

Validate the generated release archives:

```bash
make release-archive-smoke
```

Validate that the snapshot artifacts are reproducible across checkout paths:

```bash
make release-repro
```

Then run the smoke test for a Linux architecture your container runtime can execute:

```bash
make package-smoke ARCH=amd64
```

or:

```bash
make package-smoke ARCH=arm64
```

If you use Podman instead of Docker, set the runtime explicitly:

```bash
CONTAINER_CLI=podman scripts/release_linux_package_smoke.sh dist amd64
```

This path validates installability and basic execution of the generated `.deb`, `.rpm`, and `.apk` packages.
It also verifies the installed `minecraft-ping(1)` man page.
The package smoke script also asserts that the shipped binary reports the expected stamped version.

## CI Coverage

`Main Verify` currently covers:

- `go test -race ./...`
- shuffled `go test ./...`
- cross-platform `go test ./...` on Linux for `amd64` and `arm64`, macOS for `arm64`, and Windows for `amd64` and `arm64`
- lint, security, and workflow policy checks
- GoReleaser snapshot builds
- release archive smoke tests
- release reproducibility smoke tests against a second detached worktree
- Linux package smoke tests
- release-archive integration against the staging backend or staging container

Release-archive integration probes both Java and Bedrock over IPv4 and IPv6.
Intel macOS (`amd64`) is no longer part of the release-path validation matrix. `v2.0.6` is the final release that shipped a `Darwin_amd64` archive.

## Dependabot Updates

The `Dependabot Auto-Merge` workflow merges a Dependabot pull request after the required checks pass.
It uses the token of the job, so it needs no stored key.
A merge with that token starts no push workflow, so the last job starts each workflow that a push to `main` starts.
It starts `Build Binaries` only for the paths that start it on a push. A test compares the two lists.

That token cannot merge a change to a workflow file, so most action pins are in `.github/actions`.
These pins stay in the workflow files, and a maintainer merges their updates:

- `ossf/scorecard-action`, `actions/checkout`, and `github/codeql-action`.
  The Scorecard service accepts results only from a job that uses these actions directly.
- `actions/attest-build-provenance`, which makes the release provenance.

Dependabot puts these pins in the `workflow-files` group, so they do not delay the other updates.

## Release Automation

GitHub Actions builds releases from GitHub-verified signed, annotated tags at the current `main` head.
The workflow stages generated assets in a draft release and publishes that draft only after archive smoke, provenance, and SBOM checks pass.

Maintainer procedure:

1. Merge the release candidate to `main`.
2. Wait for `Main Verify` to complete successfully on that commit.
3. Create a GitHub-verified signed, annotated `vX.Y.Z` tag at that exact `main` head.
4. Push the tag to trigger the release workflow.

Main branch builds:

- The `Build Binaries` workflow publishes a signed `build-*` prerelease from `main`.
- It runs when a merge changes a shipped file, when a maintainer starts it manually, and each week.
- The weekly run rebuilds only when `setup-go` resolves a Go toolchain that differs from the newest build.
- A scheduled or manual build uses the run time in its version, so a rebuild of the same commit gets a higher version.
- Scheduled and manual runs wait for a running push build. They do not cancel it.
- The run that Dependabot Auto-Merge starts after a merge acts as a push. It cancels an older run.
- The workflow runs `go test -short ./...` before it builds and publishes.
- Refer to [docs/release-verification.md](release-verification.md#main-branch-builds) for the assets and the verification steps.

Release outputs:

- The release workflow always publishes signed release artifacts.
- The release workflow publishes signed SPDX SBOM assets for each release.
- The release workflow publishes GitHub artifact attestations and provenance bundles for public releases.
