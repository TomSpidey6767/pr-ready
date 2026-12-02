# Commit conventions

Use the repo's existing style if it has one (check `git log`). Otherwise use Conventional Commits.

## Format

```
<type>(<optional scope>): <subject>

<optional body: why this change, context, trade-offs>

<optional footer: BREAKING CHANGE, Fixes #123, Co-authored-by>
```

## Types

| Type | Use for |
|------|---------|
| feat | A new user-facing capability |
| fix | A bug fix |
| docs | Documentation only |
| refactor | Code change that neither fixes a bug nor adds a feature |
| perf | Performance improvement |
| test | Adding or correcting tests |
| build | Build system or dependency changes |
| ci | CI configuration |
| chore | Maintenance that does not touch src or tests |
| revert | Reverting a previous commit |

## Scope

A short noun for the area touched: `auth`, `parser`, `cli`. Omit it if the change is cross-cutting or the repo does not use scopes.

## Breaking changes

Mark them with `!` after the type or scope, and explain in the footer:

```
feat(api)!: remove deprecated v1 endpoints

BREAKING CHANGE: /v1/users is gone; use /v2/users.
```

## Examples

Input: Added JWT login and fixed the token expiry check
Output: split into two commits:
- `feat(auth): add JWT-based login`
- `fix(auth): reject tokens past their expiry time`

Input: Fixed typo in README
Output: `docs: fix typo in installation section`

Input: Renamed a helper function used in 12 files
Output: `refactor(utils): rename parseDate to parseISODate`

## Subject line checklist

- Imperative mood: "add", not "added" or "adds".
- 72 characters or fewer.
- Describes the result, not the process ("fix crash on empty input", not "work on crash").
- No trailing period.
