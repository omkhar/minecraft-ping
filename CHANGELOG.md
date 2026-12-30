# Changelog

This document uses ASD-STE100 Simplified Technical English.

This file documents all notable project changes.

The format is intentionally simple and release-oriented.
Earlier tags exist in git history, but the changelog starts with the current public release line.

## Unreleased

- Changed the Dependabot auto-merge workflow to use the token of the job. It no longer needs a GitHub App key. All action pins moved to `.github/actions`, because that token cannot merge a change to a workflow file. After a merge, the workflow starts the workflows that a push to `main` starts.
- Changed the `Scorecard` workflow. It no longer publishes its results to the Scorecard service. It still sends them to code scanning.
- Moved the pins of the `slopgate` check to `.github/actions/slopgate/action.yml` and changed slopgate to 2.1.0. The check does the same work on each pull request.
- Changed the Dependabot cooldown from 7 days to 5 days. The `golang` image still has no cooldown.
- Fixed the default address filter for IPv6 literals with a zone. Before, the filter did not reject a zoned literal in a rejected IPv6 prefix, such as `::1%x` or `fe80::1%eth0`. The program connected to it without `--allow-private`. The filter now compares the address without its zone. `--allow-private` still keeps the zone.
- Bumped the Go toolchain in `go.mod` to 1.27.5. This removes the GO-2026-7038 finding that govulncheck reported on each pull request. The staging image now builds with the Go version that `go.mod` names, and Dependabot no longer delays `golang` image updates.
- Changed the `Label Pull Requests` workflow trigger from `pull_request_target` to `pull_request`. GitHub blocks `pull_request_target` in public repositories from 2026-12-02 unless a repository policy allows it. The labeler does not need it. Pull requests from this repository and from Dependabot still get labels. The workflow skips fork pull requests. A fork pull request gets a token that can only read.
- Added the `Build Binaries` workflow. Each merge to `main` that changes a shipped file publishes a signed `build-<version>` prerelease. The prerelease contains Linux `.deb` packages, platform archives, `SHA256SUMS`, and Cosign bundles.
- The build version is `<upstream>+git<YYYYMMDDHHMMSS>.g<sha7>`. A push build uses the commit time. A scheduled or manual build uses the run time, so a rebuild gets a higher version.
- A weekly run rebuilds when `setup-go` resolves a newer Go patch release. Scheduled and manual runs do not cancel a push build. Tagged `vX.Y.Z` releases do not change.
- GoReleaser snapshots use the `BUILD_VERSION` environment variable as the version when it has a value.
- Removed copied Dependabot-managed values from `docs/runtime-versions.json`. The runtime tests now read these values from `go.mod`, the staging Dockerfile, and the workflow `uses:` lines. They still require a full commit SHA and a full release tag on each action. A Dependabot update no longer needs a manual inventory edit.
- Bumped the Go toolchain to 1.27.3 (go.mod and the staging container image). This removes the GO-2026-6604 finding that govulncheck reported on each pull request.
- Bumped Staticcheck to v0.8.2 and gosec to v2.30.0. Older releases cannot read the export data that Go 1.27.2 and later write.
- Bumped deadcode and goimports to `golang.org/x/tools` v0.52.0, and built gocritic against the same release for the same reason.
- Made the release workflow delete stale same-tag draft releases before it stages assets. This prevents the publication of a leftover draft with old artifacts.
- Removed the Dependabot auto-merge workflow and its bot-approval token. Branch rules now require green checks and signatures, not review counts, which fits a single-maintainer repository.
- Added a Dependabot auto-merge workflow. It does not approve pull requests. It enables squash auto-merge on a Dependabot pull request with a GitHub App token, so the branch rules still require green checks before the merge. The workflow does nothing until the App secrets exist.

## v2.0.8 - 2026-09-06

- Removed the unused legacy programmatic ping API and simplified internal helpers. CLI behavior did not change.
- Bumped the Go toolchain to 1.27.1 (go.mod and the staging container image) and refreshed pinned CI tool versions.
- Updated Go, the staging image, CI tools, GitHub Actions, and fixed runner labels.
- Added a machine-checked runtime reference.
- Added complete function and limitation references.
- Added tests that keep the documentation surface consistent with the code.
- Fixed Windows CRLF handling and a port-reuse race in the test suites.

## v2.0.7 - 2026-07-01

- Bumped Go toolchain to `1.26.4` (`go.mod` and the staging container image) to stay on the latest stable patch release.
- Pinned the staging container's golang base image by multi-arch index digest (`golang:1.26.4-bookworm@sha256:b305420…`), clearing the OpenSSF Scorecard `Pinned-Dependencies` (`containerImage`) finding on `docker/staging-minecraft.Dockerfile`.
- Removed live LLM CLI smoke tests, provider-key CI plumbing, checked-in agent CLI npm dependencies, and old agent CLI ignore entries.
  Removed unused benchmarks, stale release gates, and opaque mutation suppressions. Agent-surface verification now checks structure only.
- Applied Go 1.21-1.26 idiomatic upgrades across the module.
  Used range-over-int, `errors.AsType`, `slices.Backward`, and `sync.WaitGroup.Go`.
  Removed obsolete loop-variable captures. Replaced `sort.Strings` with `slices.Sort`.
  Used `slices.Equal` or `bytes.Equal` for byte-slice comparisons. Behavior and public APIs did not change.
- Bumped pinned GitHub Actions (`github/codeql-action` 4.35.5 → 4.36.2, `release-drafter/release-drafter` 7.3.0 → 7.4.0).
- Removed Intel macOS (`amd64`) from the release matrix, release validation, and published support surface.
  `v2.0.6` remains the final release with a `Darwin_amd64` archive.
- Hardened release publication by keeping GoReleaser assets in a draft release until archive, provenance, and SBOM validation pass.

## v2.0.6 - 2026-04-18

- Added launch-readiness documentation, governance, support routing, release verification guidance, contributor entrypoints, and portable agent guidance for ongoing repository maintenance.
- Tightened release-path validation, workflow coverage, public-repo hygiene checks, and Go-idiomatic cleanup ahead of public launch.
- Fixed staging server shutdown ordering so listener cleanup happens before accept-loop waits on early serve errors.

## v2.0.5 - 2026-04-17

- Hardened network and release validation paths for the `v2.0.5` release.
- Updated pinned GitHub Actions dependencies and the Go toolchain to `1.26.2`.

## v2.0.4 - 2026-03-23

- Fixed the Syft certificate identity verification regex in release automation.
- Hardened input-surface coverage and deep validation fuzz scope.

## v2.0.3 - 2026-03-22

- Tightened open source release hygiene and aligned the module path.
- Improved PR mutation scope, reproducibility validation, Linux package smoke checks, and release pipeline hardening.

## v2.0.2 - 2026-03-22

- Enforced a stricter CLI parser contract.

## v2.0.1 - 2026-03-22

- Added the `minecraft-ping(1)` man page source and release smoke checks.
- Aligned documentation with the shipped CLI behavior.

## v2.0.0 - 2026-03-22

- Redesigned the CLI around explicit Java and Bedrock probing.
- Added release attestations and tightened release-package validation for the `v2` line.
