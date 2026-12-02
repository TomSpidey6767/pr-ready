# Self code review checklist

Go through the diff once per section. Only report what you actually find.

## Correctness
- Does the code do what the commit message says?
- Off-by-one errors, wrong comparison operators, inverted conditions.
- Null, empty, and boundary inputs handled?
- Error paths: are errors swallowed, logged, or propagated deliberately?
- Concurrency: shared mutable state, race conditions, missing awaits.

## Security
- User input reaching SQL, shell commands, file paths, or HTML without validation or escaping.
- Secrets, tokens, or credentials committed (including in test fixtures and comments).
- New dependencies: necessary, maintained, and pinned sensibly?
- Authorization checks present on new endpoints or actions.

## Tests
- New behavior has a test; a bug fix has a regression test that fails without the fix.
- Tests assert behavior, not implementation details.
- No tests disabled, skipped, or weakened to make CI pass.

## Compatibility
- Public API, CLI flags, config keys, or file formats changed? Flag as breaking if so.
- Database migrations reversible and safe on large tables?

## Readability and maintenance
- Names say what things are. Functions do one thing.
- Dead code, commented-out blocks, leftover `console.log` / `print` / `TODO` without an issue.
- Comments explain why, not what.
- Duplicated logic that should share a helper (only if it is more than trivial).

## Performance (only when relevant)
- Queries or network calls inside loops.
- Unbounded memory growth, missing pagination.

## Scope
- Does the diff contain unrelated changes (formatting sweeps, drive-by refactors)? Suggest splitting them out.

## Severity guide
- **Blocker**: will cause bugs, security holes, data loss, or break users.
- **Should fix**: will cause pain later, or the project's own standards require it.
- **Nit**: preference only. Limit to a handful.
