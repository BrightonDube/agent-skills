---
name: building-release-artifacts
description: Use when packaging software, Docker images, binaries, libraries or immutable deployment artifacts.
---

# Building release artifacts

Inspect language manifests, architecture, runtime and artifact destination. Choose native packages for libraries/binaries, Docker for portable services, managed build output for platforms that require it. Build the exact trusted commit with locked dependencies and pinned toolchains. Run tests in compatible environment.

For Docker use multi-stage builds, minimal maintained base, pinned digest with automated update process, nonroot runtime, .dockerignore, health endpoint and explicit architecture. Never bake secrets into layers or pass via build args; use secret mounts where needed. Keep writable data outside container filesystem. Verify image starts and handles graceful termination.

Publish to GHCR or appropriate registry with scoped write token; tag commit SHA and optional semver, capture immutable digest, generate SBOM and provenance/attestation as appropriate. Scan dependencies and artifact, enforce documented severity policy, verify signatures/provenance when used. Deploy exactly the artifact tested; never rebuild per environment. Do not promote untrusted PR artifacts to production.

For libraries, verify package contents, version, license, compatibility matrix and registry identity; publish only trusted approved release/tag with scoped credentials; avoid double-publish.

Deliver Dockerfile/build scripts, artifact metadata (commit, digest, architecture, test status), registry retention and reproducible build instructions. Validate clean build and smoke test; no claim of publish without registry evidence.

Reference: https://docs.docker.com/build/building/best-practices/ ; https://slsa.dev/spec/v1.2/build-track-basics
