---
name: provisioning-terraform
description: Use when creating, expanding, importing, replacing or reviewing cloud servers, networks, storage or infrastructure as code with Terraform.
---

# Provisioning Terraform

## Overview
Terraform owns resource lifecycle; Ansible owns host configuration. Select actual provider and verify current registry documentation, supported regions, quotas, pricing and resource schema. No provider-independent resource blocks exist.

## Workflow
1. Inventory existing resources and state; import existing infrastructure only with explicit mapping and approval. Separate environment/state boundaries and shared resources; avoid accidental duplicate ownership.
2. Generate versions.tf, providers.tf, main.tf, variables.tf, outputs.tf, backend configuration, example tfvars without secrets, README and modules only where reuse warrants. Pin compatible versions and commit provider lockfile. Configure network/firewall, private data services, SSH key, tags, disks, backups and capacity according to requirements. Use stable for_each keys for scale-out; review replacements for resize.
3. Bootstrap encrypted remote state with access control, locking (verify backend supports it), versioning and recovery; document bootstrap separately. Never commit state, sensitive tfvars or saved plans. Sensitive outputs still exist in state. Prefer federated identity; restrict plan and apply permissions.
4. Run terraform fmt -check -recursive, init, validate, tests where feasible, security checks and plan in correct environment. PR plans only for trusted code with appropriately scoped credentials. Inspect deletes/replacements, cost changes, dependency changes and state drift. Protect critical resources and require explicit approval for destructive/expensive changes.
5. After merge generate fresh plan for exact trusted commit and environment; approve that plan, then apply saved plan securely (or use managed platform's native approval). Reject stale plans and replan/reapprove; serialize writers; never disable locking. Separate live apply from normal app release. Do not force-unlock without confirming lock ownership and absence of active writers.
6. Verify resource IDs, connectivity, private firewall rules and expected capacity. Export allowlisted nonsecret inventory metadata to configuring-ansible; do not dump state into CI logs. For teardown require scope, backup/recovery evidence and explicit approval.

## Deliverable
Provider-specific tested HCL, state/bootstrap instructions, plan summary, estimated costs, inventory contract and recovery/import runbook. If credentials absent, deliver validated configuration and mark plan/apply unverified.

References: https://developer.hashicorp.com/terraform/tutorials/automation/automate-terraform ; https://developer.hashicorp.com/terraform/language/state/locking ; https://developer.hashicorp.com/terraform/language/state/remote
