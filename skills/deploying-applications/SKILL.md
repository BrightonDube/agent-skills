---
name: deploying-applications
description: Use when releasing software to VPS, Docker Compose, managed platforms, Kubernetes, serverless or other production environments.
---

# Deploying applications

## Release contract
Inputs: trusted tested commit, immutable artifact digest, target environment, config/secret references, migration plan, health checks, previous healthy release, authorized release policy. No deploy when inputs or permission are missing.

Choose target-specific strategy: single VM Compose with controlled restart or blue/green if capacity allows; multi-host Ansible rolling batches behind load balancer; managed platform native promotion/rollback; Kubernetes rolling updates with readiness/startup probes, resource requests and rollout timeout; canary for high-risk services with measurable gates. Never promise zero downtime on a single instance without proof.

Serialize deployments per environment across workflows. Verify target identity, artifact signature if required, capacity, backup readiness and compatibility. Apply backward-compatible expand/contract migrations exactly once with dedicated credentials and lock; separate destructive changes until old versions retired. Never blindly reverse data migrations or restore over live data.

Deploy, wait for readiness, run external smoke tests on critical user paths, compare error/latency signals, record commit/digest and time. Stop on failure; restore prior compatible artifact or roll forward if schema prevents rollback. Escalate if rollback fails. Retain enough known-good artifacts and config for recovery.

Generate deployment workflow/scripts, environment variables by name, runbook, health gates and explicit rollback procedure. Test failed readiness and rollback in staging, not just a successful command. Report evidence and observed downtime.

Reference: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/ ; https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/control-deployments
