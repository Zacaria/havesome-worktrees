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

How we keep agent work isolated, reviewable, and easy to clean up.

<div class="mt-12 text-sm opacity-70">
20-minute team intro: what to know, what changes, how to start
</div>

---

# The problem we are solving

AI agents are fast enough that our old "one local checkout" habit becomes the bottleneck.

- Two tasks can need different branches at the same time
- Agents produce real filesystem changes, not just suggestions
- Build output, generated files, and test state collide
- A branch switch can invalidate the context an agent was using
- Review gets harder when unrelated work shares one folder

The fix is not more discipline inside one checkout. The fix is more isolation.

---

# The one-sentence model

A git worktree is another working folder for the same repository.

```mermaid
flowchart LR
  R["Same git repository"] --> A["../app-auth-fix<br/>branch: auth-fix"]
  R --> B["../app-cache-investigation<br/>branch: cache-investigation"]
  R --> C["../app-pr-123-review<br/>branch: pr-123-review"]
```

One repository. Multiple folders. One branch per folder.

---

# Why it fits AI agents

Agents need a stable local world.

- They read files and infer patterns
- They run commands and interpret output
- They edit several files in sequence
- They may keep working while you review something else

When the folder changes underneath them, their assumptions rot.

Worktrees give each agent a stable folder.

---

# What changes for us

Before worktrees:

- "My repo" is one folder
- Switching branches is normal
- Every task shares dependencies and build output
- Parallel agent work feels risky

After worktrees:

- "My task" is one folder
- Branch switching becomes rare
- Each agent owns one isolated workspace
- Cleanup is explicit

---

# The new default

```text
one task
one branch
one worktree
one agent session
```

This is the mental shift.

The worktree becomes the unit of work, not the branch name alone.

---

# Basic lifecycle

```mermaid
sequenceDiagram
  participant H as Human
  participant W as Worktree
  participant A as Codex
  participant G as GitHub

  H->>W: Create isolated folder
  H->>A: Start agent inside it
  A->>W: Edit, test, commit
  A->>G: Push branch / PR
  H->>W: Review exact diff
  H->>W: Remove folder when done
```

The lifecycle is boring on purpose.

---

# Start with the wrappers

Create:

```bash
codex-wt-add ../project-task-name [ref]
```

Enter:

```bash
cd ../project-task-name
```

Remove:

```bash
codex-wt-rm ../project-task-name
```

Prefer these wrappers over raw `git worktree` commands for Codex-managed worktrees.

---

# First commands inside a worktree

```bash
code-review-graph build --repo "$PWD"
code-review-graph daemon add "$PWD" --alias "$(basename "$PWD")"
codex
```

Rules:

- Run these from the worktree root
- Build a separate index for each worktree
- Register the worktree itself, not the parent folder

---

# Branch switches are now exceptional

If you switch branches inside a worktree:

```bash
code-review-graph build --repo "$PWD"
```

But the better habit is simpler:

- New task means new worktree
- Different branch means different folder
- Finished task means remove the worktree

---

# Naming matters

Good worktree names make ownership obvious:

```text
../api-cache-refresh
../api-pr-842-review
../web-login-timeout
../docs-worktrees-talk
```

Weak names create confusion:

```text
../tmp
../agent1
../test
../new-branch
```

Name the folder for the task, not for the tool.

---

# What agents can do safely now

With one worktree per task, agents can:

- Run tests without blocking another branch
- Generate files without polluting your main checkout
- Keep a long investigation open
- Fix CI while another agent builds a feature
- Review a PR in a disposable folder

This makes parallelism practical instead of performative.

---

# What still needs human judgment

Worktrees isolate files. They do not remove coordination.

Be careful when tasks touch:

- The same modules
- Migrations or persistent data
- Shared config
- Public API contracts
- Generated schemas
- Release-critical code

Isolation prevents accidental collisions. It does not resolve product or architecture conflicts.

---

# Review from the worktree root

```bash
git status --short --branch
git diff --stat origin/main...HEAD
code-review-graph detect-changes --repo "$PWD" --base origin/main
```

Review questions:

- Is this branch scoped to one task?
- Are generated files intentional?
- Did the agent run the right tests?
- Is anything missing because another worktree had local-only context?

---

# Common mistakes

- Starting Codex in the original checkout by accident
- Creating several unrelated changes in one worktree
- Registering a directory that contains many worktrees
- Forgetting to rebuild the index after a branch switch
- Deleting a worktree before pushing useful commits
- Assuming `node_modules`, build output, or local env files are shared

Most mistakes come from forgetting that each worktree is its own repo root.

---

# Recommended team agreement

For agent-assisted work:

- Use a worktree for every non-trivial task
- Use `codex-wt-add` and `codex-wt-rm`
- Keep worktrees outside the main repo folder
- Start Codex from inside the worktree
- Push valuable work before cleanup
- Remove stale worktrees weekly

This is small process. It buys a lot of clarity.

---

# Five-minute demo

```bash
# Create a task workspace
codex-wt-add ../project-docs-worktrees

# Move into the isolated repo root
cd ../project-docs-worktrees

# Prepare review tooling for this exact folder
code-review-graph build --repo "$PWD"
code-review-graph daemon add "$PWD" --alias "$(basename "$PWD")"

# Start the agent
codex
```

Then show `git worktree list`, `git status`, and cleanup.

---

# When not to use a new worktree

Do not create one for every tiny action.

Probably unnecessary:

- Fixing a typo
- Reading code only
- Running one command
- Continuing the exact same task in the same branch

Use worktrees when isolation, parallelism, or disposable review has value.

---

# Takeaway

Worktrees make agent work easier to trust.

They give every task a clear home:

- The folder shows the scope
- The branch carries the change
- The agent has stable context
- The review starts from a clean boundary

One task. One worktree. One agent.

