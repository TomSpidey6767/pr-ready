# pr-ready

A [Claude skill](https://claude.com/skills) that gets your code change ready to ship: commit message, self code review, docs check, and pull request description, in one pass.

> Español: see [README.es.md](README.es.md)

## Why

Good changes stall in review when nobody can tell what they do or why. `pr-ready` makes Claude look at your real diff and produce what a maintainer wants to see, so reviews go faster.

## What it does

Given a diff (or access to your repo), Claude will:

1. Write a commit message that follows your repo's style, or Conventional Commits by default.
2. Review the diff like a skeptical maintainer, with findings grouped as Blocker, Should fix, and Nit.
3. Check whether the README, docs, docstrings or CHANGELOG need an update.
4. Draft a clear PR description: what, why, how, testing, and notes for reviewers.

It stays honest: it will not claim tests pass unless they were run, and it asks when the "why" is unclear.

## Install

**Claude.ai / Claude app:** download the `.skill` file from the [Releases](../../releases) page, or zip the `skills/pr-ready` folder, then add it under Settings > Capabilities > Skills.

**Claude Code:** copy the skill folder into your skills directory:

```bash
cp -r skills/pr-ready ~/.claude/skills/
```

## Usage

Just ask naturally:

- "Write the commit message for my staged changes"
- "Review this diff and tell me if it's ready to merge"
- "Prepare a PR for what I just did"

See [examples/](examples/) for sample output.

## Repo layout

```
skills/pr-ready/
  SKILL.md                      # the skill itself
  references/
    commit-conventions.md       # commit types, scopes, breaking changes
    review-checklist.md         # what to look for in a review
    pr-template.md              # PR description structure
examples/                       # sample inputs and outputs
```

## Contributing

Ideas and fixes are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md). Good first contributions: support for other commit conventions, language-specific review checklists (Python, Go, Rust, TypeScript), and new examples.

## License

MIT. See [LICENSE](LICENSE).
