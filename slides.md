---
theme: seriph
title: Git Worktrees with AI Agents and Codex
info: |
  A practical team introduction to using git worktrees with AI coding agents.
class: text-left
drawings:
  persist: false
transition: slide-left
mdc: true
css: unocss
---

# Git Worktrees with AI Agents and Codex

Run more work in parallel. Keep branches isolated. Review changes with less noise.

<div class="mt-12 text-sm opacity-70">
For teams using Codex, local agents, and GitHub-based delivery
</div>

---
layout: two-cols
---

# Why this matters

AI agents are useful, but they are messy when several tasks share one checkout.

- Branch switches interrupt running work
- Test artifacts and generated files collide
- One agent can overwrite another agent's edits
- Review context gets blurry
- "What changed?" becomes harder to answer

::right::

```mermaid
flowchart TD
  A["One checkout"] --> B["Agent task A"]
  A --> C["Agent task B"]
  A --> D["Human edits"]
  B --> E["Same files"]
  C --> E
  D --> E
  E --> F["Conflicts, noise, lost context"]
```

---

# The core idea

A git worktree is a second working directory for the same repository.

Each worktree has:

- Its own checked-out branch
- Its own working tree files
- Its own test/build artifacts
- Shared git object storage under the hood

The result: one repo, many isolated workspaces.

---
layout: center
---

# One branch, one folder, one agent

```mermaid
flowchart LR
  R["Repository"] --> W1["../repo-feature-a<br/>branch: feature-a<br/>agent: Codex"]
  R --> W2["../repo-bugfix-b<br/>branch: bugfix-b<br/>agent: Codex"]
  R --> W3["../repo-review-c<br/>branch: review-c<br/>human review"]
```

---

# What changes in the way we work

Before:

- One checkout is the center of all work
- Branch switching is normal
- Agent sessions compete for the same filesystem
- Cleanup is manual and error-prone

After:

- The worktree is the unit of work
- Each task gets its own folder
- Agents run in isolated repo roots
- Cleanup is part of the lifecycle

---

# The agent workflow

```mermaid
sequenceDiagram
  participant H as Human
  participant W as Worktree
  participant A as Agent
  participant G as GitHub

  H->>W: Create worktree for task
  H->>A: Start Codex in that folder
  A->>W: Edit, test, inspect
  A->>G: Push branch / open PR
  H->>W: Review local diff
  H->>W: Remove worktree when merged
```

---

# How to start

Create a worktree:

```bash
codex-wt-add /path/to/new-worktree [ref]
```

Then:

```bash
cd /path/to/new-worktree
code-review-graph build --repo "$PWD"
code-review-graph daemon add "$PWD" --alias "$(basename "$PWD")"
codex
```

Remove it when done:

```bash
codex-wt-rm /path/to/new-worktree
```

---

# Naming convention

Use names that make ownership obvious.

```text
../project-auth-timeout
../project-cache-reload
../project-pr-123-review
../project-docs-worktrees
```

Good names include:

- The project
- The task
- The issue or PR number when relevant

Avoid generic folders like `tmp`, `agent1`, or `test`.

---

# Rules that prevent pain

- Treat every worktree as its own repo root
- Start Codex from inside the worktree
- Build a separate `code-review-graph` index per worktree
- Register only the active worktree, not a parent folder
- Rebuild the index after switching branches inside a worktree
- Remove worktrees after merge or abandonment

---

# Reviewing work

Run review commands from the current worktree:

```bash
git status --short --branch
git diff --stat origin/main...HEAD
code-review-graph detect-changes --repo "$PWD" --base origin/main
```

This keeps findings tied to the exact branch and filesystem the agent touched.

---
layout: two-cols
---

# Parallel work pattern

Use separate worktrees when tasks can proceed independently.

- Feature build
- Bug investigation
- PR review
- CI fix
- Documentation update

Do not split tightly-coupled edits across agents unless ownership is clear.

::right::

```mermaid
flowchart TD
  T["Backlog item"] --> Q{"Independent?"}
  Q -->|Yes| W["New worktree"]
  Q -->|No| S["Same worktree or human coordination"]
  W --> A["Assign one agent"]
  A --> R["Review branch diff"]
```

---

# Mental model for colleagues

Think of a worktree as a disposable desk.

- Put one task on the desk
- Give one agent that desk
- Keep the main desk clean
- Throw the desk away when the task is done

The branch remains in git. The temporary filesystem does not need to live forever.

---

# Common mistakes

- Starting the agent in the wrong folder
- Reusing one worktree for unrelated tasks
- Registering a parent directory with many worktrees
- Forgetting to rebuild indexes after branch switches
- Removing a worktree before pushing useful commits
- Assuming local dependencies are shared across worktrees

---

# Recommended team defaults

- Use `codex-wt-add` and `codex-wt-rm`, not raw `git worktree` commands
- Keep worktrees outside the main repo folder
- One branch per task
- One agent per worktree
- Push early when work becomes valuable
- Delete worktrees aggressively after merge

---

# Quick start checklist

```bash
# 1. Create isolated workspace
codex-wt-add ../project-docs-worktrees

# 2. Enter it
cd ../project-docs-worktrees

# 3. Index it for review tools
code-review-graph build --repo "$PWD"
code-review-graph daemon add "$PWD" --alias "$(basename "$PWD")"

# 4. Start agent
codex

# 5. Clean up later
codex-wt-rm ../project-docs-worktrees
```

---
layout: center
---

# Takeaway

Worktrees turn AI-assisted development from "many agents in one room" into "one task per room."

Less collision. Better review. Faster parallel work.

