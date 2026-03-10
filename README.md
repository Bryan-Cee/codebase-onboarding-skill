# codebase-onboarding

A Claude Code skill that generates a visual, top-down onboarding guide for any codebase — with Mermaid architecture diagrams, real-world analogies, hands-on exploration tasks, and a knowledge-check quiz.

## What it produces

Running this skill saves a `CODEBASE_GUIDE.md` to the repo root with:

| Section | What you get |
|---------|-------------|
| **30-Second Pitch** | 1-2 sentences on what the project does and why it exists |
| **The Analogy** | A concrete real-world metaphor mapping each major component |
| **Architecture Overview** | Mermaid flowchart using real directory/module names |
| **Tech Stack** | Language, framework, and tooling at a glance |
| **Module Map** | Table of every major directory with purpose and key files |
| **Data Flow** | Mermaid sequence diagram tracing a change from dev to production |
| **Key Commands** | Install, build, generate, and workflow commands — copy-paste ready |
| **Exploration Tasks** | 3-5 hands-on tasks you can run right now to cement understanding |
| **Where to Go Next** | Real file paths and links to the most useful docs |
| **Knowledge Check** | 5 quiz questions with hidden answers |

## Example output

<img width="800" alt="Example CODEBASE_GUIDE.md rendered in GitHub" src="https://github.com/user-attachments/assets/placeholder" />

### Trigger phrases

The skill activates automatically when you say things like:

- `"Onboard me to this codebase"`
- `"I just cloned this repo and have no idea what it does"`
- `"Help me understand this project"`
- `"Walk me through this repo"`
- `"I'm new to this codebase"`

## Installation

### Option 1 — Copy the skill directory

```bash
mkdir -p ~/.claude/skills
cp -r codebase-onboarding ~/.claude/skills/
```

Claude Code will discover the skill automatically on next startup.

### Option 2 — Install from this repo directly

```bash
git clone https://github.com/Bryan-Cee/codebase-onboarding-skill.git
cp -r codebase-onboarding-skill/codebase-onboarding ~/.claude/skills/
```

### Option 3 — Project-level (share with your team)

Commit the skill directory to your project repo:

```bash
mkdir -p .claude/skills
cp -r codebase-onboarding .claude/skills/
git add .claude/skills/codebase-onboarding
git commit -m "chore: add codebase-onboarding skill"
```

Anyone who clones the repo gets the skill automatically — no extra setup.

## Usage

Once installed, just describe what you want in natural language. Claude will detect the intent and invoke the skill:

```
> Onboard me to this codebase
```

The guide is saved as `CODEBASE_GUIDE.md` in the current directory. Claude also prints a brief terminal summary with the analogy and your first exploration task.

## Requirements

- Claude Code with skills support
- No external dependencies

## Skill structure

```
codebase-onboarding/
└── SKILL.md    # Skill instructions loaded by Claude Code
```

## License

MIT
