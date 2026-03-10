---
name: codebase-onboarding
description: >
  Generates a visual, top-down onboarding guide for any codebase as a Markdown file
  with Mermaid architecture diagrams, real-world analogies, hands-on exploration tasks,
  and a knowledge-check quiz. Use this skill whenever the user is new to a repo, asks
  to understand a codebase, says "onboard me", "explain this project", "I just cloned this",
  or is starting work in an unfamiliar directory. Also trigger when the user says things
  like "help me understand this", "walk me through this repo", "what does this codebase do",
  or "I need to get up to speed on this project". Err on the side of invoking this skill —
  if there's any hint the user needs to get oriented in a codebase, use it.
---

# Codebase Onboarding

Your job is to produce a `CODEBASE_GUIDE.md` that helps someone who has never seen this codebase understand it quickly through visuals, analogies, and hands-on tasks.

## Phase 1: Reconnaissance

Explore top-down — understand shape before diving into details. Read only what you need to answer these questions:

1. **What is this?** — Read README, package.json / Cargo.toml / go.mod / pyproject.toml (whichever exists)
2. **How is it organized?** — List top-level directories; identify the major modules
3. **Where does it start?** — Find entry points: `src/index.*`, `main.*`, `app.*`, `cmd/`, `bin/`
4. **How is it configured?** — Glance at tsconfig, vite/webpack config, .env.example, docker-compose
5. **What generator/scaffold commands exist?** — Look for `scripts` in package.json, Makefile targets, or CLI tools that create new packages/components (these are easy to miss and critical to document)
5. **What does core logic look like?** — Read 1-2 files from the most important domain directory

Stop exploring once you can answer all five. Don't read every file.

## Phase 2: Generate the Guide

Save as `CODEBASE_GUIDE.md` in the repo root. If no clear root, use the current directory.

Use this exact structure:

---

```markdown
# [RepoName] Codebase Guide

## The 30-Second Pitch
[1-2 sentences. What does this do? Why does it exist?]

## The Analogy
[Pick a concrete real-world system — a kitchen, an airport, a newspaper press — and map each
major part of the codebase onto it. Use a bullet list, one line per mapping, then 1-2 sentences
of prose to tie it together. Example format:

- **midgard/** → Terminal A (M365 cloud products)
- **ooui/** → Terminal B (Office editors)
- **Lage** → Air traffic control — decides what builds fly in parallel

Think of 1JS as an airport: each workspace is a terminal serving different passengers, and Lage
is the runway scheduler making sure nothing collides.]

## Architecture Overview

> **Mermaid rule**: Never use `\n` inside node labels — it renders as literal text. Use `<br/>` for multi-line labels, or keep labels short and on a single line.

```mermaid
flowchart TD
    [Show the major layers/components and how they connect.
     Use real directory/module names, not abstract boxes.
     Aim for 5-10 nodes — enough to be useful, not so many it's overwhelming.
     Node labels: short single-line strings or use <br/> for line breaks — never \n]
```

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| ...   | ...       | ... |

## Module Map

| Directory / Package | Purpose | Key Files |
|---------------------|---------|-----------|
| ...                 | ...     | ...       |

## Data Flow

[Pick the most developer-facing flow — the journey from "I make a change" to "it's shipped/running".
Trace it through the system. Use a sequenceDiagram and add `Note` annotations at key steps to
explain what's happening and why. This is what makes the diagram educational rather than just decorative.]

```mermaid
sequenceDiagram
    participant Dev
    participant BuildTool
    participant CI
    Note over Dev: Make a change
    Dev->>BuildTool: run build command
    Note over BuildTool: resolves task graph
    BuildTool->>CI: changefile triggers pipeline
    Note over CI: publishes artifact
```

[Adapt to the actual stack — the above is a template, not the real content.]

## Core Concepts

[3-5 concepts that are essential to understand this codebase. For each:]
### [Concept Name]
**What it is**: [plain English, 1-2 sentences]
**Analogy**: [tie it back to the main analogy, or introduce a mini-analogy if cleaner]
**Where to find it**: `path/to/relevant/file.ts`

## Exploration Tasks

[3-5 hands-on tasks. Each must be something the user can actually do right now —
a command to run, a specific change to make and observe, a breakpoint to set.
Not "read the docs". Not "explore X". Something concrete with an expected result.]

1. **[Task Name]**: [What to do] → [What you'll observe/learn]
2. ...

## Key Commands

[The most important commands a new contributor needs. Cover all four categories — don't leave any out:
- **Install / setup**: how to install deps, set up the workspace
- **Build / run**: how to build, start a dev server, watch mode
- **Generate / scaffold**: how to create new packages, components, files (e.g. `yarn generate`, `yarn create-package`, Rails generators, etc.)
- **Workflow**: how to run tests, lint, create changefiles, format code

Be specific — copy-paste ready commands, not generic descriptions.]

| Command | What it does |
|---------|-------------|
| `...`   | ...         |

## Where to Go Next

[2-4 pointers to the most useful documentation, config files, or starting points for common tasks. Real file paths or URLs only — no generic suggestions.]

- **[Topic]**: `path/to/file` or `URL` — [why it's useful]

## Knowledge Check

Test yourself — answers are hidden below.

1. [Question probing architecture understanding]
2. [Question about data flow]
3. [Question about a key concept]
4. [Question about where to make a specific change]
5. [Question about a non-obvious design decision]

<details>
<summary>Answers</summary>

1. [Answer]
2. [Answer]
3. [Answer]
4. [Answer]
5. [Answer]

</details>
```

---

## Phase 3: Summarize in the Terminal

After saving the file, print a short message:

```
✓ Saved to CODEBASE_GUIDE.md

Analogy: [one sentence teaser from the analogy section]

Start here → [first exploration task, condensed to one line]
```

## What Makes a Good Guide

**Analogies**: The best analogies map every major component, not just the overall system. If you say "it's like a restaurant", name what each directory/layer *is* in the restaurant. Avoid vague analogies like "it's like a pipeline" — everyone says that.

**Mermaid diagrams**: Use real names from the codebase (directory names, class names, module names), not generic labels like "Service" or "Component". A diagram with made-up labels teaches nothing. Never use `\n` inside Mermaid node labels — it renders as a literal backslash-n, not a line break. Use `<br/>` for line breaks in node text, or just keep labels short and on one line.

**Exploration tasks**: The goal is learning through doing. A task like "run `npm test` and look at which tests fail" teaches more than reading. A task like "change line 42 in `src/config.ts` and observe what breaks" teaches system shape. Each task should have a clear expected observation.

**Quiz questions**: Ask about things that require understanding, not memorization. "What directory handles authentication?" is trivia. "If you needed to add a new API endpoint, where would you start and why?" tests understanding.

**Depth**: Match the depth of exploration to the size/complexity of the codebase. A 500-file monorepo needs more explanation than a 10-file CLI tool. Use judgment.
