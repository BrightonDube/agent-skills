---
name: configuring-ansible
description: Use when configuring provisioned Linux or Windows hosts, installing services, hardening servers, patching or deploying with Ansible.
---

# Configuring Ansible

Consume Terraform's allowlisted outputs or verified dynamic inventory. Confirm host OS, SSH/WinRM access, trusted host keys, environment, privilege escalation and inventory groups. Never disable host key verification as a default.

## Implementation
- Generate ansible.cfg, inventory per environment, group_vars, requirements.yml pinned collections, site.yml and roles as justified (base, hardening, runtime, proxy/TLS, application, monitoring, backup). Keep secrets in Vault or external manager; no_log for sensitive tasks; never put plaintext secrets in git or output.
- Use declarative modules, explicit desired state, templates and handlers. Shell only when necessary with changed_when/failed_when and guards; avoid always-changed tasks. Validate config before restart. Use least privilege and safe SSH changes with an existing session and recovery path.
- Configure patching, time sync, service user, firewall, log rotation, TLS renewal, runtime and persistent storage. Do not expose DB or internal services publicly. Respect provider firewall ownership and avoid Terraform/Ansible managing same object.
- Deploy pinned artifact digest from release skill; use serial batches on multi-host fleet, drain traffic, health check and rejoin; stop on failure. Single host: document downtime or implement tested blue/green with adequate capacity.

## Verification
Run ansible-lint, syntax-check, inventory inspection, check mode and diff only with safe output (check mode is not proof). Apply to disposable/staging hosts; rerun and expect no unintended changes; verify service health and connectivity. Test rollback and preserve access. Never run against all production hosts by accident; explicit inventory and limit required.

## Deliverable
Playbooks/roles, dependencies, inventory mapping, variables, credential setup, test results, recovery instructions and changed-host report.

References: https://docs.ansible.com/projects/ansible/latest/playbooks_checkmode.html ; https://docs.ansible.com/projects/ansible/latest/playbooks_strategies.html
