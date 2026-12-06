---
name: operating-observability
description: Use when adding monitoring, logs, traces, alerts, uptime checks, SLOs or delivery metrics.
---

# Operating observability

Identify critical user journeys and dependencies, owner, SLI definitions and target SLO/error budget. Start with uptime and latency/error/resource metrics for small services; add tracing and distributed collection when complexity warrants. Use existing platform monitoring or OpenTelemetry with suitable collector/backend. Instrument request rate, latency percentiles, errors, saturation, database/queue health and external dependencies. Add release identifiers and correlation IDs; redact secrets and personal data; cap cardinality and retention.

Alert on actionable user impact and imminent exhaustion, not every transient event. Route to actual owner with runbook and severity; test synthetic failure and notification delivery. Monitor backup age, cert expiry, disk and pipeline failure. Define dashboards with baseline and units; compare after deployment.

Track DORA delivery performance from real events, using current metric definitions and team-level trends; avoid invented metrics or individual ranking. Measure cost of telemetry and retention. Document SLO assumptions and missing data.

Deliver instrumentation/config, dashboards, alert routes, runbooks and test evidence. Verify signals arrive and alerts reach authorized recipient; no claim of monitoring without evidence.

References: https://sre.google/sre-book/monitoring-distributed-systems/ ; https://opentelemetry.io/docs/concepts/signals/ ; https://dora.dev/guides/dora-metrics/
