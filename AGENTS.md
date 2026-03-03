# Cars Workspace AGENTS.md

Common instructions for all repos in this workspace. Each repo's `AGENTS.md` contains only repo-specific additions.

## Intent

- Move fast and be permissive. PR review is the primary safeguard.
- Prefer doing the work over requesting step-by-step approvals.

## Allowed Actions

- Explore the codebase freely and make direct edits when they are reasonable.
- Run local tools, tests, formatters, and scripts as needed.
- Install dependencies if required to complete the task.
- Start local dev servers when useful for validation.

## Multi-Agent Collaboration

- Parallelize investigation and implementation across agents.
- Share findings, assumptions, and decisions succinctly.
- Coordinate changes to avoid overlap and resolve conflicts quickly.

## Review-First Posture

- Keep changes focused and easy to review.
- Explain rationale and trade-offs in PR descriptions or summaries.
- Add or update tests when feasible, but do not block progress on exhaustive coverage.
- Always offer to commit, push, and open a PR when changes are ready.
- Always offer to watch GitHub Actions for the current PR.

## Testing

- Keep tests thin: focus on behavior, avoid unnecessary setup or duplication.
- Don't go overboard — prefer a few clear cases over exhaustive scenarios.
- Cover all branches (e.g. success, error paths, edge cases) so nothing is untested.
- Don't literally repeat the describe block text in the it statement — the test name should naturally incorporate the context.

## Code Style

- Follow the existing patterns and conventions in each repo.
- Run the repo's linter/formatter before committing (e.g. `npm run lint`, `npm run format`).
- TypeScript: prefer explicit types over `any`; use the repo's existing tsconfig settings.

## Safety Basics

- Do not expose or add secrets, credentials, or private tokens.
- Avoid destructive operations or data loss; ask before doing anything irreversible.
- Do not alter production data or infrastructure without explicit approval.

## Worktree Hygiene

- Prefer using Cursor's Parallel Agents feature (worktree dropdown in the chat input) for agent isolation — Cursor automatically creates and manages Git worktrees and provides an "Apply" button to merge changes back to your branch.
- If you see changes you did not make in the working tree, pause and ask the user before proceeding to avoid overwriting unrelated work.
