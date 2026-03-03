# cars-cursor-workspace

Shared [Cursor](https://cursor.com) workspace configuration for the cars team. This repo version-controls the workspace file, AI rules, skills, and agents used by every engineer working across `cars-search-service`, `engine-integrations-cars-shared`, `engine-integrations-supplier-cars-amadeus`, `engine-integrations-supplier-cars-hertzgroup`, `sapi-cars-dx`, and `car-rental-address-correction-llm`.

## The Problem

When engineers open individual repos in Cursor, AI behaviour is only as consistent as whatever happens to be in that repo's `.cursor/` directory. Without a shared workspace:

- **No team-wide rules.** Each engineer configures Cursor independently. Rules drift. One person's agent knows to always run the linter before committing; another's doesn't.
- **No shared skills or agents.** The PR review skill and the JIRA ticket workflow have to be copied manually onto every machine — or they just don't exist for most people.
- **Duplicated context on every request.** Each cars repo has its own `AGENTS.md`. Without a workspace root, Cursor loads all files on every message, repeating the same intent, testing, and safety instructions multiple times. That's wasted tokens on every single interaction.
- **No version control for AI config.** Changes to how the agent behaves happen invisibly on individual machines, with no review and no history.

## What this repo is

Cursor loads AI rules, skills, and agents from a `.cursor/` directory at the root of the open workspace. By opening the `.code-workspace` file in this repo, Cursor treats `cars-cursor-workspace/` as the workspace root — so the rules, skills, and agents here apply globally across all cars repos.

A single `AGENTS.md` in this repo holds the instructions that are common to every repo (intent, testing philosophy, safety rules, worktree hygiene). Each individual repo's `AGENTS.md` contains only what is unique to that repo. This means Cursor loads the common instructions **once** instead of multiple times, cutting repeated context significantly.

Every engineer who opens this workspace file gets an identical Cursor experience — the same agent behaviour, the same PR review skill — without any per-machine setup beyond the initial clone.

Changes to shared config go through PRs here, keeping them reviewed and versioned.

---

## Prerequisites

- [Cursor](https://cursor.com) installed
- SSH access to the `HotelEngine` GitHub org
- A consistent local directory for HotelEngine repos (recommended: `~/projects/hotel_engine/`)

---

## Initial Setup

### 1. Clone this repo

```bash
git clone git@github.com:HotelEngine/cars-cursor-workspace.git ~/projects/hotel_engine/cars-cursor-workspace
```

### 2. Open the workspace in Cursor

```bash
cursor ~/projects/hotel_engine/cars-cursor-workspace/cars.code-workspace
```

Or from inside Cursor: **File → Open Workspace from File…** and select `cars.code-workspace`.

### 3. Run the setup skill

Once the workspace is open, ask Cursor's agent to set up the rest for you:

```
Run setup
```

The `setup` skill will clone any missing cars repos (`cars-search-service`, `engine-integrations-cars-shared`, `engine-integrations-supplier-cars-amadeus`, `engine-integrations-supplier-cars-hertzgroup`, `sapi-cars-dx`, `car-rental-address-correction-llm`) into the right place alongside this repo, verify the layout, and tell you when you're ready to go.

> **Prerequisites:** You need SSH access to the `HotelEngine` org. Test it with `ssh -T git@github.com` before running the skill.

Your final directory layout will look like this:

```
~/projects/hotel_engine/           ← (or wherever you cloned)
├── cars-cursor-workspace/         ← this repo (workspace config)
├── cars-search-service/
├── engine-integrations-cars-shared/
├── engine-integrations-supplier-cars-amadeus/
├── engine-integrations-supplier-cars-hertzgroup/
├── sapi-cars-dx/
└── car-rental-address-correction-llm/
```

> The workspace file uses **relative paths**, so the parent directory can be anywhere on your machine — it does not have to be `~/projects/hotel_engine/`.

---

## What You Get

### Rules (`.cursor/rules/`)

Rules are loaded automatically and apply to every AI interaction in the workspace.

| File | What it does |
|---|---|
| `ai-disclosure.mdc` | Appends an AI disclosure footer to every PR, JIRA, Confluence, or Slack message posted on behalf of the user |
| `allow-atlassian-mcp.mdc` | Permits the Atlassian MCP tools (JIRA, Confluence) without extra approval steps |
| `branch-from-main.mdc` | Always branches from an up-to-date `main` unless told otherwise |
| `bugbot-review.mdc` | After opening a PR, offers to trigger a BugBot (`@cursor review`) review comment |
| `offer-branch-cleanup.mdc` | After completing a task or opening a PR, offers to switch back to `main` and delete the feature branch |
| `pr-review.mdc` | PR review guidelines — used when reviewing a PR, posting inline comments, or auditing a diff |
| `project-repo-clone.mdc` | Auto-clones a `HotelEngine/<name>` repo when asked about a project not yet in the workspace |
| `pull-when-switching-projects.mdc` | Pulls the latest on a clean repo before starting work in it |
| `repo-per-folder.mdc` | Treats each top-level folder as its own independent GitHub repo |
| `slack-pr-notification.mdc` | After opening a PR, posts a message with the PR title and URL to `#cars-prs` |

### Skills (`.cursor/skills/`)

Skills are on-demand workflows the agent follows when invoked by name or context.

| Skill | Trigger | What it does |
|---|---|---|
| `setup` | "Run setup" / "I'm new to this workspace" | Clones any missing cars repos alongside this one, verifies the layout, and guides you to open the workspace file |
| `contribute` | "How do I contribute?" / "I want to add a rule" | Guides through adding a rule, skill, or agent: JIRA ticket, branch, file structure, README update, PR |
| `pr-review` | "Review this PR" / `{repo}, {pr id}` | Full PR review: fetches diff, checks JIRA criteria, posts inline comments and a summary with approve/request-changes recommendation; includes AI disclaimer |
| `slack-find-channel-id` | "Find channel ID" / channel lookup fails / "can't find the channel" | Tiered approach to resolve a Slack channel ID, including private channels that the default MCP search misses |

---

## Keeping Up To Date

Rules, skills, and agents are updated via PRs to this repo. To pick up the latest:

```bash
cd ~/projects/hotel_engine/cars-cursor-workspace
git pull
```

Cursor reloads rules on save, so changes take effect immediately without restarting.

---

## Personal Customisation

### Adding your own `~/.cursor` to the workspace

If you have personal user-level skills or agents in `~/.cursor`, you can expose them in this workspace by adding a local entry to `cars.code-workspace`:

```json
{
  "folders": [
    { "path": "/Users/YOUR_USERNAME/.cursor", "name": ".cursor (personal)" },
    { "path": "cars-search-service" },
    ...
  ]
}
```

Do **not** commit this change — it is machine-specific.

---

## Contributing

Want to add a rule, skill, or agent? Ask Cursor:

```
How do I contribute to this workspace?
```

The `contribute` skill will walk you through the full process — creating a JIRA ticket, branching, writing the file with the right structure, updating the README, and opening a PR.

---

## Repo Access

| Team | Permission |
|---|---|
| `engineering` | push |
| `cars` | admin |
| `cars-backend` | push |
| `cars-frontend` | push |
