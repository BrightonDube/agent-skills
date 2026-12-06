---
name: securing-devops
description: Use when securing pipelines, infrastructure, credentials, dependencies, container images or software supply chains.
---

# Securing DevOps

Threat-model repository, runners, build dependencies, artifacts, cloud identities, hosts, networking and runtime data. Separate untrusted PR execution from privileged jobs. Use least-privilege job permissions and short-lived OIDC credentials where supported; verify issuer, audience, repository/ref/environment claims. For other providers use narrowly scoped rotated secrets in manager. Never print secrets, commit private keys, or authorize broad admin access for convenience.

Pin third-party actions to verified SHA; lock dependencies and automate reviewed updates. Use secret scanning, SAST, dependency and image scanning, IaC policy and license checks appropriate to stack. Document blocking thresholds, exception owners, expiry and remediation. Generate SBOM and artifact provenance; verify trust before deployment. Do not claim a SLSA level without meeting its requirements.

Restrict network ingress, secure TLS, patch base images and hosts, protect data and state, enforce scoped service accounts. Use isolated ephemeral runners when running untrusted code; do not expose persistent privileged runners or Docker socket to forks. Protect default branch and deployment environment; validate feature availability.

Deliver threat model, control matrix, CI gates, secrets inventory (names/owners only), rotation and incident runbook. Test permissions and failure gates in safe environment. Escalate exposed credentials for revocation/rotation; deleting git history alone is insufficient. Never bypass a security gate silently.

References: https://docs.github.com/en/actions/reference/security/secure-use ; https://slsa.dev/spec/v1.2/build-track-basics ; https://csrc.nist.gov/projects/ssdf
