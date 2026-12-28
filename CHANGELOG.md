# Changelog

Notable changes to the reusable workflows, one entry per release tag `vX.Y.Z`. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/): a removed or renamed input, output or secret, or a
permission a caller has to grant anew, is a major release.

## [Unreleased]

## [2.0.1] - 2026-12-28

### Fixed

* `image-build`, `image-release`, `go-binaries`, `helm-release`: the cosign sign step retries up
  to four times, because the public Rekor v1 log returns HTTP 500 on and off. See
  [docs/rekor-v2-migration.md](docs/rekor-v2-migration.md) for the move to Rekor v2.

## [2.0.0] - 2026-11-17

### Changed

* `secobserve-image`: **breaking**, `api-base-url` has no built-in default any more; it falls back
  to the caller's `SECOBSERVE_API_BASE_URL` variable, and without either the upload is skipped
  with a warning.

## [1.2.0] - 2026-11-17

### Added

* `actions/trivyignore`: fetches the `.trivyignore.yaml` compiled from approved SecObserve
  assessments for a Trivy gate. The endpoint comes from the `url` input or the `TRIVYIGNORE_URL`
  environment variable; once set, the action never fails the job.

## [1.1.0] - 2026-10-22

### Added

* `github-release`: the GitHub release of a tag with generated notes, optionally naming the
  image digest; for image-only releases, which had no GitHub release.

## [1.0.0] - 2026-10-08

### Added

* `go-checks`: build, vet, gofmt, tests with an optional coverage gate, module tidiness,
  generated-output drift, golangci-lint, govulncheck and gosec.
* `image-build`: the CI image of a commit, multi-arch, with an SBOM, signed with cosign; fork
  pull requests build without pushing.
* `image-release`: the image of a release tag with semver tags, :latest only for the newest
  stable tag, SBOM and provenance attestations, signed and verified.
* `secobserve-image`: SBOM and Trivy uploads to SecObserve that report without gating.
* `release-guard`: refuses a release tag that is not on `main`.
* `go-binaries`: cross-compiled binaries with SBOMs, a signed checksum file and the GitHub
  release.
* `helm-lint` and `helm-release`: chart lint and render per values file, and OCI publishing to
  `ghcr.io/<owner>/charts` with optional signing.
