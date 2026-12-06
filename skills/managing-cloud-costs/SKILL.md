---
name: managing-cloud-costs
description: Use when selecting infrastructure, estimating CI/CD costs, scaling servers or controlling cloud spend.
---

# Managing cloud costs

Record budget, currency, regions, workload demand, data transfer, storage growth, build minutes, runner requirements, uptime and recovery targets. Verify current provider pricing and quotas; model fixed and variable costs including backups, IPs, load balancers, licenses, egress, registry, observability and taxes where applicable. Distinguish estimate from observed bill. Do not provision or purchase without authorization.

Choose smallest viable capacity; measure utilization, latency and saturation before scaling. Prefer managed services only when their cost/operational tradeoff is justified. Compare vertical scaling vs horizontal scaling, identify stateful constraints, and delegate infrastructure changes to provisioning-terraform. Use budgets and alerts, tagging, retention policies and cleanup for ephemeral environments. Budget alerts are not hard spending caps unless verified. Avoid unsafe automatic deletion of persistent resources.

Optimize CI via lockfile caches, selective builds with stable required checks, bounded matrix, cancellation of superseded nondeployment jobs and artifact retention. Assess hosted vs self-hosted runner total cost including patching/security.

Deliver priced options with dated assumptions, monthly cost model, scaling triggers, alerts and review cadence. Verify actual resource usage after rollout; avoid claiming savings without comparison.

Reference: https://www.finops.org/framework/
