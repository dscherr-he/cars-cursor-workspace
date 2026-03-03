# PR Review — Examples

## Example user prompt

```
HotelEngine/cars-search-service, 42
Please review this PR.
Ensure that the ticket meets the criteria specified in the JIRA ticket mentioned in the commit message.
Ensure that it adheres to best practices for the language(s) used and follows existing patterns in the repo.
Consider comments by other reviewers and reply with affirmation or dissent.
Recommend whether to approve or request changes (do not submit approval or request changes yourself).
```

Here `repo` = `HotelEngine/cars-search-service`, `pr id` = `42`. If the repo is in the current workspace, the user may say only `cars-search-service, 42`.

## Example inline comment body

```
⚠️ **Warning:** This function does not handle the case where the supplier returns an empty result set.

**Problem:** If `results` is `undefined` or an empty array, calling `.map()` on it will throw or silently return `[]` without logging, making it hard to debug supplier issues.

**Fix:** Add a guard and log the empty response:
```ts
if (!results?.length) {
  logger.warn('Supplier returned empty results', { supplier, requestId });
  return [];
}
```

---

*— Made with AI (model: Cursor Auto)*
```

## Example recommendation (in summary only)

Include in the summary comment, for the user to act on. Do **not** run `gh pr review`:

- **Recommendation: Approve** — JIRA criteria met, no critical issues, patterns followed. Example summary line: *"**Recommendation: Approve.** JIRA criteria verified, TypeScript patterns consistent with existing services."*
- **Recommendation: Request changes** — Missing acceptance criterion or critical bug. Example: *"**Recommendation: Request changes.** CARS-123 criterion X not addressed; see inline comments."*
