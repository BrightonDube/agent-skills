---
name: designing-ci-cd
description: Use when creating or fixing CI/CD workflows, branch checks, release triggers, GitHub Actions, Jenkins or GitLab pipelines.
---

# Designing CI/CD

Inspect real build/test commands and lockfiles. Prefer GitHub Actions for GitHub projects; Jenkins only for justified custom/private runners and maintained controller; GitLab CI for GitLab-native projects; Azure Pipelines or existing platform when required. Keep build/test scripts portable in repository rather than embedding all logic in YAML.

## Pipeline contract
- PR targeting default branch: lint/typecheck/unit/integration tests/build/security checks; untrusted code has read-only token, no production credentials and isolated runners. Add merge_group if merge queue is enabled.
- Push to main (including merged PR): rerun required checks against resulting commit; build once; publish immutable artifact; deploy only after dependencies succeed. Do not also deploy on PR closed event. Direct push only when explicitly allowed for small projects.
- Protected branch/rulesets: required stable checks, review policy, no bypass by automation; confirm feature availability for repo plan. Ensure path-filtered required checks still complete.
- Separate production environment and concurrency group; don't cancel a deployment in progress; prevent stale revisions deploying over newer ones. Document queue behavior and cross-workflow locking.
- Pin third-party actions to verified full commit SHA, scoped job permissions, OIDC where supported, masked secrets. Never use pull_request_target to execute fork code with secrets. Cache dependencies by lockfile; do not trust untrusted artifacts in privileged jobs.
- Use timeouts, bounded retries only for transient failures, readable logs, retained test reports and failure notifications. Scheduled jobs for audits/drift, not unconditional deployment.

## Handoff
Generate actual workflow files matching provider syntax (.github/workflows, Jenkinsfile, .gitlab-ci.yml); provide branch rules, environments, variables and rollback entrypoint. For infrastructure jobs delegate to provisioning-terraform. Run local tests, workflow lint (actionlint for GitHub), verify event and permissions matrix, and test failed-check and successful staging paths. Never claim branch protection or a run exists without API evidence.

References: https://docs.github.com/en/actions/reference/security/secure-use ; https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/control-deployments ; https://www.jenkins.io/doc/pipeline/ ; https://docs.gitlab.com/ci/pipelines/
