# PR description template

Adapt to the repo's own template (`.github/pull_request_template.md`) if present.

```markdown
## What

One or two sentences: what this PR changes.

## Why

The problem or motivation. Link the issue if there is one (e.g. Fixes #123).

## How

Key implementation decisions, only the non-obvious ones. Mention alternatives you rejected and why.

## Testing

How you verified it: tests added, manual steps, environments. Say plainly if something is not tested.

## Notes for reviewers

Where to look closely, known limitations, follow-up work.

## Checklist

- [ ] Tests added or updated
- [ ] Docs updated (README, docstrings, CHANGELOG)
- [ ] No unrelated changes
- [ ] Breaking changes called out
```

## Tips

- Lead with the user-visible effect, not the file list.
- Include before/after output or a screenshot for behavior or UI changes.
- Keep small PRs small: a typo fix does not need every section.
- Leave checklist boxes unchecked unless you verified them. A checked box nobody verified is worse than an empty one.
