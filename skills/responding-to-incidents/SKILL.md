---
name: responding-to-incidents
description: Use when investigating failed deployments, outages, security incidents, degraded service or recurring operational failures.
---

# Responding to incidents

Establish incident severity, owner, affected users, environment and start time. Preserve evidence; identify last known healthy release, recent changes and observed signals. Use read-only diagnostics first; do not guess root cause. Maintain timestamped timeline and separate facts from hypotheses.

Prioritize mitigation: pause further deployments, rollback compatible artifact, fail over, reduce load or isolate compromised component as authorized. Do not run destructive commands, rotate credentials blindly, or restore production data without approved plan. For security exposure preserve evidence and coordinate scoped revocation/rotation. Verify target and blast radius before writes.

Confirm recovery through external critical-path smoke tests, metrics and user impact; monitor for recurrence. Communicate status to relevant owner without sensitive logs. If no access, state exact blocker and hand off actionable diagnostic steps.

After stabilization conduct blameless postmortem: impact, timeline, contributing factors, detection gaps, mitigation, root cause evidence, corrective actions with owners/dates and regression tests. Update runbooks, alerts and pipeline gates. Do not mark resolved until evidence supports it.

Reference: https://sre.google/sre-book/postmortem-culture/
