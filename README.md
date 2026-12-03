# pr-ready

A [Claude skill](https://claude.com/skills) that gets your code change ready to ship: verdict, self code review, commit message, docs check, and pull request description, in one pass.

> Español: see [README.es.md](README.es.md)

## Why

Good changes stall in review when nobody can tell what they do or why. `pr-ready` makes Claude look at your real diff and produce what a maintainer wants to see, so reviews go faster.

## What it does

Given a diff (or access to your repo), Claude will:

1. Open with a one-line **verdict**: Ready, Ready after small fixes, or Not ready.
2. Review the diff like a skeptical maintainer. Findings are grouped as **Blocker**, **Should fix**, **Design question** and **Nit**, capped at 5 and ordered by importance. A Blocker is only something certainly wrong in the diff itself.
3. Write a commit message that follows your repo's style, or Conventional Commits by default.
4. Check whether the README, docs, docstrings or CHANGELOG need an update.
5. Draft a clear PR description: what, why, how, testing, and notes for reviewers.

It stays honest: it will not claim tests pass unless they were run, it will not invent *why* a change was made (it leaves a placeholder and asks), and when a change should not ship it writes the commit and PR only for the corrected version.

Other behaviors:

- Suggests splitting a change that mixes unrelated things.
- Flags accidental damage in a diff, such as escaped characters or unrelated formatting changes.
- Answers in the language you write in. Commits follow the language of your repo's `git log` when it can see it; otherwise it uses your language and says so.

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

To get the most out of it, paste the full output of `git diff` (or `git diff --staged`). See [examples/](examples/) for sample output.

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

## Status

Early version, tested by hand on small and medium diffs. Feedback on bad or unhelpful output is the most useful contribution right now: open an issue with the diff, what the skill produced and what you expected.

## Contributing

Ideas and fixes are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md). Good first contributions: support for other commit conventions, language-specific review checklists (Python, Go, Rust, TypeScript), and new examples.

## License

MIT. See [LICENSE](LICENSE).
