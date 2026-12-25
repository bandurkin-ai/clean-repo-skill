---
name: repository-cleanup
description: >-
  Безопасно очищает локальные Git-репозитории, рабочие деревья, временные и сборочные файлы по запросу, сохраняя данные проекта.
  Safely cleans local Git repositories, worktrees, temporary and build files when requested, while protecting project data.
  按需安全清理本地 Git 仓库、工作树、临时文件和构建产物，同时保护项目数据。
metadata:
  short-description: Safe local repository cleanup
---

# Repository Cleanup

Remove confirmed development clutter while protecting source, user data, active work, and project evidence. Project-specific cleanup rules and permissions take precedence. This skill does not grant deletion authority.

## Scope and authorization

Clean only clearly identified development artifacts. Keep product data, source files, test fixtures, evidence, logs needed to explain failures, and anything owned by another active task unless the user explicitly includes it.

Before deleting, identify the exact path, what created it, who owns it, whether a process or worktree still uses it, and how it can be recovered or recreated. Age, size, ignored status, and familiar-looking names are clues for review, never proof that data is disposable.

- Prefer a read-only inventory or dry run. Show the exact candidates and expected effect before a deletion that needs approval.
- Treat reports as proposals. Apply only the approved candidate set unless an earlier explicit instruction authorizes a bounded recurring cleanup.
- Recheck each candidate immediately before removal. Skip it if its state, ownership, or eligibility changed since the report.
- When authorization, ownership, active use, or recovery is unclear, leave the data in place and report the uncertainty.

## Inspect before cleanup

- Read the repository's `AGENTS.md`, cleanup scripts, and applicable project rules before choosing a deletion method. Prefer a maintained project cleanup command over a generic command.
- Establish the repository root. Inspect `git status --short --branch`, the current commit, and `git worktree list --porcelain`. Check task plans, locks, and process state when the project uses them.
- Classify each candidate as tracked, untracked, ignored, generated, user-created, or owned by another task. Ordinary `git status` does not list ignored files; inspect them separately when relevant.
- Resolve each candidate to an absolute path. Confirm it is inside the intended cleanup boundary and is not the boundary itself. Review links and their targets before recursive operations.
- Do not interrupt active work, remove another task's files, or delete shared dependencies or evidence to free disk space.

## Safe deletion rules

- For `git clean`, use `-n` only to preview. `-X` selects ignored paths and is not a safety guarantee. Do not turn a preview into a broad clean command.
- Avoid wildcard or root-level recursive deletion. Never use `git clean -x`, `git clean -xfd`, `git worktree remove --force`, or `git branch -D` as shortcuts. Use a force option only if a project procedure explicitly requires it and the exact consequences have been reviewed.
- Do not use `git add -A` or `git add .` as part of cleanup.
- On Windows, inspect junctions and symbolic links before recursive operations. Remove a link itself without traversing into its target; keep shared target data intact.
- Do not delete a folder merely because it is large. If unique user data is in scope, preserve or verify a recoverable copy first.
- Use literal, verified paths with deletion tools. When a tool supports a preview such as `-WhatIf` or an interactive confirmation, use it for the proposed exact targets; it does not replace checking ownership and scope.

## Git repositories and worktrees

- Never delete or rewrite `.git`, repository metadata, refs, or object storage as a disk-space shortcut.
- Use `git worktree list --porcelain` to establish which paths Git recognizes. Remove a linked worktree with `git worktree remove` or the repository's guarded wrapper. Git refuses ordinary removal of dirty worktrees; do not bypass this by force-removing a worktree or manually deleting its folder.
- `git worktree prune` removes stale administrative records for worktree directories that are already missing. It does not remove a live worktree directory. Use its dry-run option to inspect candidates before pruning metadata.
- A clean Git status is necessary but not sufficient: ignored files, external links, active processes, and project evidence may not appear in ordinary status output.
- Treat nested repositories, submodules, and worktrees on removable or network storage as protected until their ownership and purpose are established.
- Do not remove a branch just because its worktree was removed. Verify its commits are integrated into the intended target and follow the repository's branch-retention and authorization rules.

## Temporary and generated files

- Let a successful process remove only its own temporary directory. Keep failed-run temporary data for diagnosis until the project-defined retention period expires.
- Remove stale temporaries only after checking their last use and confirming no active process or lock owns them. Follow the project's retention rules; do not invent a universal age threshold.
- Treat build outputs, caches, and dependency directories as candidates only when the project identifies them as reproducible and confirms no process or worktree uses them.
- Do not remove the newest or only known-good build, cache, dependency store, test database, or recovery copy without explicit project guidance.

## Verify and report

After cleanup, verify the exact targets are gone, shared link targets remain intact, and Git's worktree list and repository status match expectations. Do not run the project's test suite unless requested. Report what was removed, what was skipped, any space recovered when known, and any remaining uncertainty.

## References

- [Git worktree documentation](https://git-scm.com/docs/git-worktree) — worktree removal, force behavior, and prune scope.
- [Git clean documentation](https://git-scm.com/docs/git-clean) — dry run, interactive behavior, and untracked or ignored files.
- [PowerShell Remove-Item documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/remove-item) — literal targets, preview, and confirmation options.
- [Microsoft junction and hard-link documentation](https://learn.microsoft.com/en-us/windows/win32/fileio/hard-links-and-junctions) — Windows link behavior.

