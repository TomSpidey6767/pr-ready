---
name: pr-ready
description: Gets a code change ready to ship - writes the commit message, drafts the pull request description, runs a focused self code review, and checks whether docs need updating. Use this skill whenever the user wants to commit, open or prepare a PR, write a commit message or changelog entry, review their own diff or someone else's, or asks "is this ready to merge?", even if they never say "pull request" or "review" explicitly. Also use it when the user pastes a git diff, a patch, or says they just finished a feature or fix.
---

# pr-ready

Turn a raw change into something a maintainer can understand and merge quickly. Reviewers rarely reject good work; they stall on work they cannot understand. Every step below exists to remove that friction.

## Workflow

Work through these steps in order. Skip a step only if the user asked for something narrower (for example, "just the commit message").

### 1. Understand the change

Get the real diff before writing anything. If you have a shell, run `git status`, `git diff --staged` (or `git diff` if nothing is staged) and `git log -5 --oneline` to learn the repo's existing commit style. If you have no shell, ask the user to paste the diff.

Write down for yourself, in one sentence each: what changed, why it changed, and what could break. If you cannot answer "why", ask the user. Do not invent motivation.

### 2. Write the commit message

Follow the project's existing style first. If there is none, use Conventional Commits. Details and examples are in `references/commit-conventions.md`; read it when you need the type list, the scope rules, or the breaking-change syntax.

Core rules:
- Subject: imperative mood, 72 characters or fewer, no trailing period.
- Body: explain why, not what. The diff already shows what.
- One logical change per commit. If the diff mixes unrelated changes, say so and propose how to split it.

### 3. Run a self code review

Review the diff the way a skeptical maintainer would. Use `references/review-checklist.md` for the full checklist. Report findings grouped by severity:

- **Blocker**: bugs, security problems, data loss, broken public API.
- **Should fix**: missing tests, unhandled errors, confusing naming, leftover debug code.
- **Design question**: a decision only the author can make (for example, what a function should return for empty input, or whether a behavior change is intended). State the options and the trade-off; do not pretend there is one right answer.
- **Nit**: style or taste. Keep these few; too many nits bury the real issues.

Cite file and line for each finding. If the diff looks clean, say so plainly instead of manufacturing issues.

### 4. Check documentation impact

Ask: would a user or contributor behave differently because of this change? If yes, check whether the README, docs, docstrings, CHANGELOG, or CLI help text needs an update, and say exactly which file and what to add. If a new public function, flag, or config option appears without docs, that is a "Should fix".

### 5. Draft the PR description

Use the structure in `references/pr-template.md`. Adapt to the repo's own PR template if one exists in `.github/`. Always include what changed, why, how it was tested, and anything the reviewer should look at closely. Link issues with closing keywords (`Fixes #123`) only if the user gave you the number.

## Output format

Present results in this order, with these headings, so the user can copy each part directly:

1. **Commit message** (in a code block)
2. **Review findings** (grouped by severity, or "No issues found")
3. **Docs to update** (omit for tiny changes if nothing applies)
4. **PR description** (in a code block)

Reply in the language the user writes in. Keep code, commit types and file names as they are.

## Principles

- Never claim tests pass or that you ran code unless you actually did. Say "not verified" when that is the case.
- Prefer the repo's conventions over these defaults.
- Be honest about uncertainty. A short "I'm not sure why X changed, can you confirm?" beats a confident wrong explanation.
- Keep it proportional. Size the output to the size of the change:
  - Tiny change (about 1 to 10 lines): at most 3 findings in total, a commit message with a short body, and a PR description of a few lines. Skip empty sections instead of writing "None".
  - Medium change: the full format, but only findings that matter.
  - Large change: the full format, and suggest splitting it if it mixes concerns.
  A reviewer's attention is limited, and a long answer to a small diff hides the one finding that matters.
