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

<div class="mt-2 text-sm opacity-60">
May 2026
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
  R["Main repo"] --> W[".worktrees/"]
  W --> A["auth-fix<br/>branch: auth-fix"]
  W --> B["cache-investigation<br/>branch: cache-investigation"]
  W --> C["pr-123-review<br/>branch: pr-123-review"]
```

One repository. A `.worktrees/` folder. One task folder per branch.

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

My first attempt was with Codex CLI.

It worked, but the context switching was painful:

- Many terminal tabs
- Similar folder names
- Hard to see which task was still running
- Easy to lose the "where am I?" thread

The Codex GUI changes that experience:

- Open a worktree folder directly
- See work in progress
- See completed work with a tick
- Jump back into the right task with one click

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
layout: two-cols
---

# The GUI makes it practical

Worktrees are a Git feature. The useful change is the interface around them.

- Each task has a visible folder
- Each folder has visible state
- Opening the right workspace is one click
- Returning to past agent work is obvious

That removes the friction that made CLI-only worktrees feel heavy.

::right::

<img src="/codex-open-worktree.png" class="rounded shadow mt-8" />

<div class="text-xs opacity-70 mt-3">
Open the worktree folder directly from Codex.
</div>

---

# Untracked files stop colliding

This is one of the most practical benefits.

Each worktree can have its own untracked scratch files:

```text
HANDOFF.md
PR_DESCRIPTION.md
TEST_SCENARIO.md
TEST_REPORT.md
```

They can be generated, edited, and thrown away per task.

The main checkout stays clean. Other worktrees do not see the noise.

---

# Basic lifecycle

<div class="max-h-[360px] overflow-hidden text-sm">

```mermaid
sequenceDiagram
  participant H as Human
  participant W as Worktree
  participant A as Codex
  participant G as GitHub

  H->>W: Create folder
  H->>A: Start agent
  A->>W: Edit and test
  A->>G: Push / PR
  H->>W: Review
  H->>W: Clean up
```

</div>

The lifecycle is boring on purpose.

---

# How we start

I do not start by creating a worktree.

First, I explore the problem in the current context.

That can be a discussion, code reading, or an OpenSpec exploration.

When the direction is clear, I ask the agent to:

- Create a new worktree
- Put a `HANDOFF` file there from the current context
- Make the handoff rich enough to continue without losing the thread

Then I open that worktree folder in Codex.

---

# Inside the new worktree

Once the folder is open in Codex:

- Treat it as the only workspace for that task
- Tell the agent the goal and expected scope
- Let the agent work, test, and report from there
- Keep other tasks in other worktrees

The folder is the boundary.

---

# Dependencies are the practical wrinkle

Worktrees duplicate the repo files, but dependency folders can be expensive.

My rule:

- If the feature does not change dependencies, reuse the main `node_modules` with a symbolic link
- If dependency files changed, install dependencies inside that worktree

This keeps common worktrees fast without hiding real dependency changes.

---

# Branch switches are now exceptional

The better habit is simple:

- New task means new worktree
- Different branch means different folder
- Finished task means remove the worktree

---

# Naming matters

My convention is simple:

The worktree folder has the same name as the branch.

```text
branch:   cache-refresh-topic
folder:   cache-refresh-topic
```

But this is only a convention.

The branch is not tied to the worktree name. You can still change branch inside a worktree without friction.

Same name by default. Flexibility when needed.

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

# Review the worktree, not your memory

Review questions:

- Is this branch scoped to one task?
- Are generated files intentional?
- Did the agent run the right tests?
- Is anything missing because another worktree had local-only context?

The point is to review the change from the folder where the agent actually worked.

---

# Common mistakes

- Starting Codex in the original checkout by accident
- Creating several unrelated changes in one worktree
- Forgetting which branch a worktree is on
- Deleting a worktree before pushing useful commits
- Assuming `node_modules`, build output, or local env files are shared

Most mistakes come from forgetting that each worktree is its own repo root.

---

# Recommended team agreement

For agent-assisted work:

- Use a worktree for every non-trivial task
- Keep worktrees outside the main repo folder
- Start Codex from inside the worktree
- Push valuable work before cleanup
- Remove stale worktrees weekly

This is small process. It buys a lot of clarity.

---

# Five-minute demo

Demo path:

- Ask the agent to start a new worktree for a small task
- Open the new worktree folder in Codex
- Show that the task now has its own visible workspace
- Let the agent make a tiny change
- Return to the original workspace and show it stayed clean

The demo is about workflow, not command syntax.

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

---
layout: center
---

# Thank you

Questions?

<div class="mt-10 text-xl opacity-75">
One task. One worktree. One agent.
</div>
