---
name: cleaning-developer-workstations
description: Use when a developer workstation is low on disk space, when auditing Windows, PowerShell, WSL or Linux storage, or when removing stale build artifacts, caches and temporary files while preserving source, local state and recent builds.
---

# Cleaning developer workstations

## Non-negotiable rule

Audit first; delete only individually approved, revalidated items. A request to clean, a scheduled invocation, low disk space, an old timestamp or an ignored Git path is not deletion approval. Never interpret silence or a generic "continue" as approval. No preselected items, blanket clean-all, hidden deletes, automatic elevation or downloaded cleanup scripts. This skill does not grant filesystem access or override runtime approvals.

## 1. Discover and measure (read-only)

Identify actual host, shell, local versus remote execution, privileges, mounted local volumes, project roots, WSL distributions (wsl --list --verbose), Docker contexts and active IDEs/builds/agents. Never operate on a remote Docker context or remote server as if local. If the runtime lacks workstation access, report that and request a local execution environment. Inventory accessible local fixed drives and each relevant WSL filesystem separately; external/network/cloud-backed paths require separate scope approval. Do not traverse junctions, symlinks, reparse points or mount boundaries; avoid hydrating cloud placeholders. Use bounded, non-elevated scans, record inaccessible paths and coverage, and never silently claim a complete scan.

Use PowerShell Get-PSDrive -PSProvider FileSystem and Get-ChildItem -LiteralPath with explicit no-follow traversal; on Linux use df -h, du -x and find -P with -xdev. Verify platform syntax first. Use WinDirStat or ncdu in read-only mode if already installed. Record filesystem and host free bytes, allocated vs apparent sizes where available, file identity and timestamp sources. Deduplicate overlapping paths, hard links, shared stores and WSL host/guest accounting. A VHDX's apparent capacity is not host consumption. Never read or upload file contents merely to identify size.

## 2. Establish eligibility

Identify owner from project manifest, build configuration, tool documentation, Git status (including ignored/untracked), references, worktrees, active tasks/processes and recent logs. No open handles does not prove safe. Unknown ownership, incomplete evidence or uncertain reconstruction means review-only. Never infer uselessness from extension, size or age alone. Default keep recent artifacts (last 30 days), newest successful build per project/profile and any referenced release, test evidence, debugging symbols or firmware output. Retention is configurable but never overrides protected data. Record last modification and last access only if reliable, and project activity separately; unknown age stays unknown.

| Category | Candidate and consequences |
|---|---|
| Rust | Discover actual target_directory using Cargo configuration/metadata; inspect target/debug, incremental and old build outputs; protect active/shared targets and release binaries. cargo clean --dry-run where supported previews scope; unqualified cargo clean removes the entire target. Prefer exact proven-stale generated paths, optionally vetted cargo-sweep preview. Rebuild costs time. |
| JS/TS | Old .next/cache, .turbo, generated dist and inactive node_modules only when build scripts, lockfiles, workspaces and dependencies establish regeneration. Protect local patches, linked packages, offline dependencies and active MCP servers. |
| Python | pip/uv download caches and __pycache__ only when identified; virtual environments review-only unless reproducible, no local edits and individually approved. Never delete user site packages wholesale. |
| Mobile/.NET | Generated Gradle, Flutter, Android and .NET outputs after checking configuration; preserve signed AAB/APK, keystores, provisioning, release symbols, SDKs and emulator data. |
| Docker | Local context only; docker system df -v; inspect build cache and images, references and Compose projects. No system prune, volume prune, container deletion or broad -a/--volumes commands. Exact approved cache IDs only where backend supports precise scope; otherwise review-only. Never delete volumes or Docker virtual disks. |
| Windows/Linux | Exact stale temp/cache paths with confirmed ownership, no running consumers and supported cleanup mechanism. OS-managed files, package installations, update rollback, crash dumps and diagnostic logs are review-only; preserve incident and audit evidence. |
| Personal/unknown | Downloads, documents, photos, duplicate candidates and large unknown folders are informational only; never delete via this skill. |

Protected: source including uncommitted/untracked/ignored work, .git and worktrees, Obsidian vaults, agent session/history/memory/skills, credentials and SSH/GPG keys, .env, config, lockfiles, database files, backups, Docker volumes, VHD/VHDX, registry/system folders, boot files, recovery partitions, pagefile/hibernation, cloud sync data, active caches and unique release artifacts. No git clean/reset, wsl --unregister, recursive deletes based on names, or wildcard deletion. Never install tools without separate approval.

## 3. Present a private review manifest

Generate stable candidate IDs with exact canonical path, host/distro/volume, size and estimated reclaim (or unknown), owner/project, purpose, evidence of regenerability, mtime/age and activity, reason stale, what happens if kept, blast radius if removed, rebuild time/cost if known, recoverability, risk (low/medium/high/unknown), proposed exact action, retention exception and recommendation. Include scan ID/time, gaps, current free space and non-overlapping totals; distinguish logical from physical bytes. Group only when every member is enumerated and reviewable. Provide a local Markdown/CSV/JSON report or checkbox UI when supported, unchecked by default. For terminal/voice allow explicit IDs. Do not publish machine paths or manifests to public GitHub. High-risk/unknown items are not executable. No deletion during scan, including scheduled scans.

## 4. Apply only the selected IDs

Obtain explicit approval for the exact manifest and IDs via runtime approval if required; approval is single-use and expires when scope/evidence changes. Before each action, independently re-read canonical path, file identity, timestamps, descendant inventory, mount/reparse status, owner, active process and Git protection evidence. If anything changed, skip and require a fresh review. No following links, wildcard expansion, eval or shell interpolation of discovered names. Prefer supported reversible recycle/trash when available and verify whether it actually frees disk; otherwise explicitly disclose permanent removal before approval. Use literal paths or documented scoped tool commands only. If a tool cannot enforce the approved exact scope or safe path handling, do not execute. Stop on permission denial, race, new consumer, partial failure or unexpected scope; never force unlock or bypass safeguards. Do not terminate processes, restart WSL or elevate implicitly. Keep a private audit record of approved IDs, commands, results and errors, not secret contents.

## 5. WSL host reclaim is separate

Linux deletion may not reduce physical Windows VHD allocation immediately. Measure host free space independently. Explain optional compaction as a separate maintenance operation; verify current Microsoft guidance, installed WSL version, exact distro/VHD mapping, backup and restore readiness, no active WSL/Docker tasks, and explicit shutdown/maintenance approval. Do not directly delete, move or modify ext4.vhdx or Docker VHDs. No automatic compaction; if prerequisites fail, report only.

## 6. Verify and maintain

Re-scan selected paths and measure free space on the same host volumes; report actual observed delta separately from estimated recovery, including unrelated activity and trash effects. Record skipped items and errors, and recommend rebuild or smoke checks where appropriate. Default periodic invocation weekly or when free space is below 15% (configurable); scheduled execution audits and notifies only. Never schedule destructive jobs.

## Acceptance checks (required before adopting automation)

Use disposable fixtures, not real user files. Verify audit produces zero writes to candidates; old generated Rust debug output is proposed but newest release is protected; ignored untracked source, symlink/junction to outside root, shared target, dirty worktree, stopped database volume, VHDX, active MCP dependency and cloud placeholder are not deleted; selection of A leaves B intact; changed identity after approval is skipped; denial never retries; remote Docker context is rejected; host and guest bytes are not double counted. Simulate missing tools, access failures, disk-full and interrupted execution. Independent agent pressure tests and Windows/WSL integration tests are required before claiming production readiness.

## References

- https://doc.rust-lang.org/cargo/commands/cargo-clean.html
- https://github.com/holmgr/cargo-sweep
- https://learn.microsoft.com/en-us/windows/wsl/disk-space
- https://docs.docker.com/engine/manage-resources/pruning/
- https://github.com/windirstat/windirstat

Use authoritative current documentation and inspect exact versions before invoking tools. Community popularity is not a security audit.
