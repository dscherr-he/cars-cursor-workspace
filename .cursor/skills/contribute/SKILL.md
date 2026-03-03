---
name: contribute
description: Guide an engineer through contributing a change to this workspace repo (new rule, skill, agent, or workspace file update). Use when someone says "I want to add a rule", "contribute a skill", "update the workspace config", "how do I contribute", or similar.
---

# Contribute to cars-cursor-workspace

## When to Use

Run this skill when an engineer wants to make a change to the shared workspace config — adding a rule, updating a skill, adding an agent, or modifying the workspace file.

---

## Contribution Workflow

### Step 1 — Understand what they want to add

Ask (or infer from context) which type of change they are making:

| Type | Location | When to use |
|---|---|---|
| Rule | `.cursor/rules/<name>.mdc` | Behaviour that should apply automatically to every AI interaction in the workspace |
| Skill | `.cursor/skills/<name>/SKILL.md` | An on-demand workflow the agent follows when invoked |
| Agent | `.cursor/agents/<name>.md` | A background reviewer that activates automatically based on file type or context |
| Workspace file | `cars.code-workspace` | Adding/removing a top-level repo folder |

If the change belongs only in one specific repo (not all of them), tell the engineer to put it in that repo's own `.cursor/rules/` or `AGENTS.md` instead of here.

**What does not belong here:**
- Credentials, API keys, or tokens
- Ephemeral agent plans
- Personal machine-specific paths
- Repo-specific rules or guides

### Step 2 — Create a JIRA ticket if one doesn't exist

Check whether a JIRA ticket already exists (look at what the engineer told you, any branch name, or recent commits). If not, use the `create-jira-ticket` skill to create one before proceeding.

### Step 3 — Branch off main

```bash
cd <path-to-cars-cursor-workspace>
git checkout main && git pull
git checkout -b TICKET-XXXX-describe-the-change
```

Replace `TICKET-XXXX` with the JIRA ticket key.

### Step 4 — Create or edit the file

#### Adding a rule

Create `.cursor/rules/<name>.mdc` with this frontmatter:

```
---
description: One-line summary shown in Cursor Settings
alwaysApply: true
---

# Rule Title

Rule content in plain Markdown...
```

Use `alwaysApply: false` for rules that should only activate when the engineer explicitly enables them.

#### Adding a skill

Create the directory and skill file:

```
.cursor/skills/<name>/SKILL.md
```

With frontmatter:

```
---
name: skill-name
description: One-line description of when to trigger this skill
---

# Skill Title

Skill instructions...
```

Optionally add an `examples.md` in the same directory with usage examples.

#### Adding an agent

Create `.cursor/agents/<name>.md` with frontmatter:

```
---
name: agent-name
description: One-line description of when this agent activates
---

Agent instructions...
```

#### Updating the workspace file

Edit `cars.code-workspace` to add or remove a folder entry. Only use relative paths — never absolute paths or `~` shortcuts. Also tag the new repo with the `team-cars` GitHub topic.

### Step 5 — Update the README

Add the new rule, skill, or agent to the appropriate table in `README.md` so engineers know it exists:

- Rules → "Rules" table under "What You Get"
- Skills → "Skills" table under "What You Get"
- Agents → "Agents" table under "What You Get"

### Step 6 — Commit and open a PR

```bash
git add .
git commit -m "TICKET-XXXX: brief description of the change"
gh pr create --repo HotelEngine/cars-cursor-workspace \
  --title "TICKET-XXXX: brief description" \
  --body "$(cat <<'EOF'
## What

<!-- Describe what you added or changed -->

## Why

<!-- Explain why this belongs in the shared workspace config -->

## Type

<!-- Rule / Skill / Agent / Workspace file -->
EOF
)"
```

### Step 7 — Get approval and merge

- The PR requires at least **1 approving review** from a member of `@HotelEngine/cars`
- Once merged, engineers pick up the change with `git pull` in this repo
