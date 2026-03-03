---
name: pr-review
description: Review pull requests against JIRA ticket criteria, best practices for the language(s) used, and repo patterns. Use when the user asks to review a PR with a repo and PR id, or says "review this PR" with context. Posts inline comments and a summary with a recommendation (approve vs request changes); does not submit approval or request changes.
---

# PR Review

## When to Use

Apply this skill when the user asks to review a PR, for example:

- `{repo}, {pr id} — Please review this PR.`
- Or with explicit repo and PR number provided.

Resolve `{repo}` and `{pr id}` from the message (e.g. `cars-search-service`, `123` or `HotelEngine/cars-search-service`, `123`).

## Review Workflow

### 1. Gather PR and commit context

- Fetch the PR diff and description: `gh pr view <pr_id> --repo <repo>` (use full `owner/repo` if needed).
- Get commit messages for the PR to find the JIRA ticket key (e.g. `CARS-123`).

### 2. Check JIRA ticket criteria

- Identify the JIRA ticket mentioned in the commit message or PR title/description.
- Use Atlassian MCP (if available) to fetch the ticket and its acceptance criteria / definition of done.
- Verify the PR fulfills those criteria; call out any gaps in the review.

### 3. Code review

- **Language best practices**: Apply idiomatic and recommended practices for the language(s) in the PR (TypeScript, JavaScript, Node.js). Check style, safety, performance, and alignment with that language's common style guides and docs.
- **Existing patterns**: Compare to patterns in the target repo. Match naming, file layout, module structure, and shared components.

### 4. Other reviewers' comments

- Read all existing review comments and threads.
- For each substantive comment: reply with **affirmation** (agree and optionally add context) or **dissent** (polite disagreement with reasoning).
- Do not repeat others' points without adding value.

### 5. Post feedback and make a recommendation

- **Inline comments**: Post comments on the specific lines in the diff (not only in the summary). See [GitHub API usage](#github-api-usage) below.
- **Comment types**: 🔴 Critical | ⚠️ Warning | 💡 Suggestion | ✅ Praise.
- **Summary**: Post an overall review comment with findings and JIRA/language/pattern summary.
- **Recommendation**: In the summary, state a clear **Recommendation: Approve** or **Recommendation: Request changes** with brief reasoning. Do **not** run `gh pr review --approve` or `--request-changes`; the user decides whether to act on the recommendation.
- **AI disclaimer**: Include at the end of the summary (and optionally in key comments): e.g. `— Made with AI (model: [model name])`.

## GitHub API usage

The GitHub API requires `line` as an **integer**, not a string. Using `-f line=218` can send it as a string and return 422. Use `--input -` with JSON so `line` is sent as a number.

### Getting required values

1. **Commit SHA:** `gh pr view <pr_id> --repo <repo> --json headRefOid | jq -r .headRefOid`
2. **Line numbers in the PR head:** Fetch the PR branch and inspect the file:
   ```bash
   git fetch origin pull/<pr_id>/head:pr-<pr_id>
   git show pr-<pr_id>:<file_path> | awk 'NR>=N && NR<=M {print NR": "$0}'
   ```
   Use the line number from the **resulting file** (the PR head), not the diff position.

### Posting inline comments

```bash
gh api --method POST repos/{owner}/{repo}/pulls/{pr_number}/comments \
  --input - <<'EOF'
{
  "body": "Your comment here",
  "commit_id": "<commit_sha>",
  "path": "src/index.ts",
  "line": 42,
  "side": "RIGHT"
}
EOF
```

- `line` must be an **integer** (no quotes in JSON)
- `side`: `"RIGHT"` for the PR head (new code), `"LEFT"` for the base
- For multi-line comments: add `"start_line": N` and `"start_side": "RIGHT"`

### Posting the summary review

```bash
gh api --method POST repos/{owner}/{repo}/pulls/{pr_number}/reviews \
  --input - <<'EOF'
{
  "commit_id": "<commit_sha>",
  "event": "COMMENT",
  "body": "## PR Review Summary\n\n...your summary..."
}
EOF
```

- `event`: `"COMMENT"` for review feedback only; `"APPROVE"` or `"REQUEST_CHANGES"` to submit approval/request-changes (the skill does not do this by default)

## Checklist before submitting review

- [ ] JIRA ticket identified and criteria checked
- [ ] Language best practices and repo patterns reviewed
- [ ] Other reviewers' comments addressed (affirm or dissent)
- [ ] Inline comments on relevant lines; summary comment posted
- [ ] AI disclaimer included
- [ ] Recommendation (approve vs request changes) included in summary; no `gh pr review` run
