---
name: orchestrating-devops
description: Use when starting a project, automating its operational lifecycle, or auditing an existing delivery architecture.
---

# Orchestrating DevOps

## Overview
Choose the smallest reliable operating model; treat infrastructure, release artifacts and operations as distinct lifecycles. Read project AGENTS.md, manifests, lockfiles, existing pipelines and deployment docs before changing anything.

## Decision record
Record stack, repo/default branch, environments, provider/region, deployment target, expected traffic, data sensitivity, budget, owners, RPO/RTO, availability and approval policy. Mark unknowns; never invent credentials or resource IDs. Inspect current infrastructure before proposing replacement.

| Project | Default |
|---|---|
| Static site/library | Hosted build or package release; no server by default |
| Small service | GitHub Actions, immutable artifact, managed platform or VM + Compose |
| Growing service | Separate staging/prod, managed DB, load balancing, rolling releases |
| Large/regulated | Isolated accounts, policy gates, auditable promotion, platform team; Kubernetes only when justified |

## Route work
Load sibling SKILL.md files by name: `designing-ci-cd`, `provisioning-terraform`, `configuring-ansible`, `building-release-artifacts`, `deploying-applications`, `securing-devops`, `operating-observability`, `managing-data-recovery`, `managing-cloud-costs`, `responding-to-incidents`. If unavailable, report missing guidance. Select only applicable skills. Keep app CI/CD separate from infrastructure changes. PR checks precede merge; trusted main push releases app after checks; infra changes get reviewed plans and approval. Never enable live deployment without agreed target and authorization.

## Deliverable
Architecture decision record, dependency diagram, files and actual validation results, required secrets by name (not value), bootstrap/runbook, rollback and ownership. Prove a failed test prevents release; prove successful test deployment and rollback in disposable staging when authorized. Distinguish prepared from deployed.

## Common mistakes
Do not introduce Kubernetes/Jenkins solely for prestige; do not auto-apply destructive infrastructure changes; do not call an untested pipeline production-ready.

Reference: https://dora.dev/capabilities/continuous-delivery/
