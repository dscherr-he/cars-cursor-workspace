---
name: setup
description: Set up the cars Cursor workspace for a new engineer. Clones missing repos, verifies the directory layout, and opens the workspace file. Use when someone says "set up my workspace", "run setup", "I'm new to this workspace", or "help me get started".
---

# Workspace Setup

## When to Use

Run this skill when an engineer is setting up the cars workspace for the first time, or when they report that repos are missing from the sidebar.

## What It Does

1. Detects the workspace root (the directory containing this repo)
2. Discovers all cars repos from the `team-cars` GitHub topic
3. Clones any missing repos alongside the workspace
4. Verifies the final layout
5. Prompts the engineer to open the workspace file in Cursor

---

## Setup Workflow

### Step 1 — Detect the workspace root

The workspace root is the parent directory of `cars-cursor-workspace`. Determine it from the current working directory:

```bash
WORKSPACE_ROOT="$(cd "$(dirname "$(pwd)")" && pwd)"
echo "Workspace root: $WORKSPACE_ROOT"
```

If the current directory is already the workspace root (i.e. `cars-cursor-workspace` is a subfolder), use `pwd` directly. Confirm with the engineer before proceeding if the path looks unexpected.

### Step 2 — Discover repos from the `team-cars` GitHub topic

All cars team repos are tagged with the `team-cars` GitHub topic. Fetch the current list:

```bash
REPOS=$(gh api "search/repositories?q=org:HotelEngine+topic:team-cars&per_page=100" \
  --jq '.items[] | .name' | sort)
echo "$REPOS"
```

This is the source of truth. The workspace file (`cars.code-workspace`) reflects this same list.

> **Note:** If the topic returns no results, fall back to the known repos listed in `cars.code-workspace`: `cars-search-service`, `engine-integrations-cars-shared`, `engine-integrations-supplier-cars-amadeus`, `engine-integrations-supplier-cars-hertzgroup`, `sapi-cars-dx`, `car-rental-address-correction-llm`.

### Step 3 — Clone missing repos

For each repo discovered, check whether the directory exists in `$WORKSPACE_ROOT`. If it is missing, clone it. If it already exists, skip it.

```bash
cd "$WORKSPACE_ROOT"
for repo in $REPOS; do
  if [ -d "$repo" ]; then
    echo "✓ $repo already exists, skipping"
  else
    echo "Cloning $repo..."
    git clone "git@github.com:HotelEngine/$repo.git"
  fi
done
```

> **Note:** Not all repos need to be cloned for day-to-day work. If the list is long, offer to clone only the repos the engineer is likely to need, or let them clone additional ones later as needed.

### Step 4 — Verify layout

After cloning, confirm the expected repos are present:

```bash
for repo in cars-cursor-workspace $REPOS; do
  if [ -d "$WORKSPACE_ROOT/$repo" ]; then
    echo "✓ $repo"
  else
    echo "✗ $repo — MISSING"
  fi
done
```

Report any failures to the engineer and suggest they check their GitHub SSH access (`ssh -T git@github.com`) if clones failed.

### Step 5 — Open the workspace

Tell the engineer to open the workspace file in Cursor:

```
File → Open Workspace from File…
→ select: <WORKSPACE_ROOT>/cars-cursor-workspace/cars.code-workspace
```

Or from the terminal:

```bash
cursor "$WORKSPACE_ROOT/cars-cursor-workspace/cars.code-workspace"
```

### Step 6 — Report results

Summarise what was done:
- Which repos were already present
- Which repos were cloned
- Any errors encountered
- Confirm the workspace file path to open

---

## Keeping the Workspace Up to Date

The workspace file (`cars.code-workspace`) is generated from the `team-cars` GitHub topic. To add a new repo to the workspace:

1. Tag the repo with the `team-cars` topic on GitHub
2. Add the repo path to `cars.code-workspace` (as `"../repo-name"`)
3. Open a PR in `cars-cursor-workspace` with both changes

To find all repos currently in scope:

```bash
gh api "search/repositories?q=org:HotelEngine+topic:team-cars&per_page=100" \
  --jq '[.items[] | .name] | sort | .[]'
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `Permission denied (publickey)` during clone | Run `ssh -T git@github.com` to test SSH access; add your key to GitHub if needed |
| Repo cloned but not visible in Cursor sidebar | Re-open the workspace file (`File → Open Workspace from File…`) |
| Wrong workspace root detected | Run the skill again from inside the `cars-cursor-workspace` directory |
| Engineer uses a non-standard directory | The workspace file uses relative paths, so any parent directory works as long as all repos are siblings |
| A repo is missing from the workspace | Tag it with `team-cars` on GitHub and add it to `cars.code-workspace` |
