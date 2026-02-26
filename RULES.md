# Project Rules & Constitution (RULES.md)

**MANDATORY FOR ALL AGENTS: Read and adhere to these protocols without exception.**
This repository uses a high-density, multi-agent parallel execution architecture. To prevent regressions and context fragmentation, these rules are absolute.

## 1. PACO (Project Autonomous Coordination) Core
- **Absolute Path Enforcement:** Always use absolute working directory paths in prompts and logic.
- **Fast-Forward Only:** Code modifications and PRs are valid ONLY if they can be fast-forwarded to `origin/main`.
- **Rebase-First Workflow:** Before finalizing any task, agents MUST run `git pull --rebase origin main` and resolve conflicts locally.
- **State Auditing:** Use `git diff --cached` and `git status` before committing to ensure no unintended files are staged.

## 2. The "Crap Folder" Protocol (Safety Valve)
- **NEVER** delete or overwrite critical existing files without a rollback strategy.
- Before a destructive operation, create a folder named `_crap_[timestamp]/` and move the target file(s) there.
- Wait for explicit user approval if an action is overly destructive or changes core architecture.

## 3. Bookkeeping and Informing Duties
Agents are responsible for tracking state meticulously.
1. **MEMORY.md:** Must be updated with any architectural decisions, contextual shifts, or "Rules of Thumb" discovered during execution.
2. **STATUS.md:** Must be updated with your active locks (what you are working on) before you start, and cleared when you finish.
3. **ROADMAP.md:** Task completion must be marked here. Pick up your next task from the top of the unassigned list.

## 4. GitHub Automation
- The repository is connected to GitHub.
- After successfully completing a discrete task and passing verification, agents MUST push their changes.
