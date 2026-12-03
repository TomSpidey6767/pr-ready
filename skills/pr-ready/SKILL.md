---
name: pr-ready
description: Gets a code change ready to ship - writes the commit message, drafts the pull request description, runs a focused self code review, and checks whether docs need updating. Use this skill whenever the user wants to commit, open or prepare a PR, write a commit message or changelog entry, review their own diff or someone else's, or asks "is this ready to merge?", even if they never say "pull request" or "review" explicitly. Also use it when the user pastes a git diff, a patch, or says they just finished a feature or fix.
---

# pr-ready

Turn a raw change into something a maintainer can understand and merge quickly. Reviewers rarely reject good work; they stall on work they cannot understand or cannot trust. Every step below exists to remove that friction.

## Workflow

Work through these steps in order. Skip a step only if the user asked for something narrower (for example, "just the commit message").

### 1. Understand the change

Get the real diff before writing anything. If you have a shell with the user's repo, run `git status`, `git diff --staged` (or `git diff`) and `git log -5 --oneline` to learn the repo's commit style and language. If you have no access to the repo, work only from the pasted diff and ask the user to paste more if needed. Do not pretend to have run commands you could not run.

Note for yourself, in one sentence each: what changed, why it changed, and what could break. If you cannot tell why, do not invent a reason: leave a clearly marked placeholder and ask the user one question about it.

### 2. Give a verdict

Open with one line: **Ready**, **Ready after small fixes**, or **Not ready**, with the single most important reason. A maintainer wants to know where they stand before reading details.

Be strict about missing reasons: if the change alters behavior and the diff does not show why, the verdict is **Not ready** until the author explains it.

If the diff contains a Blocker, stop here after the findings and the fix. Write the commit message and PR description only for the corrected version, and say so. If the fix is simply to discard the change, write no commit or PR at all and say "nothing to commit". Do not write a polished commit for a change you would not ship.

### 3. Run a self code review

Review the diff the way a skeptical maintainer would. Use `references/review-checklist.md` for the full checklist. Group findings by severity:

- **Blocker**: something that is certainly wrong in this diff: a bug, security hole, data loss, or broken output. It must be visible in the diff itself. If it depends on something you cannot see (other callers, other files), it is not a Blocker; list it as **Should fix** and say what to verify.
- **Should fix**: missing tests, unhandled errors, confusing naming, leftover debug code, and risks that need verification.
- **Design question**: a decision only the author can make (for example, what a function should return for empty input). It must come from something in the diff, not from speculation about code you cannot see. State the options and the trade-off; do not pretend there is one right answer.
- **Nit**: style or taste. Use sparingly.

Report at most 5 findings, ordered by importance. Merge findings only when they are the same issue; do not bury a separate issue (such as missing tests) inside another finding. A long list hides the finding that matters. Cite file and line when the diff shows them; otherwise cite the content. If the diff has no real issues, write "No issues found" and stop: do not add speculative nits about code you cannot see.

Also notice damage that looks accidental, such as escaped characters, unrelated formatting sweeps or changed line endings. Flag it and suggest discarding it.

### 4. Check documentation impact

Ask: would a user or contributor behave differently because of this change? If yes, say exactly which file needs what. If the change is docs-only, or nothing applies, omit this section entirely instead of writing "None".

### 5. Draft the PR description

Use `references/pr-template.md`, adapting to the repo's own template if one exists in `.github/`. Include what changed, why, how it was tested, and what to look at closely. Link issues with closing keywords (`Fixes #123`) only if the user gave you the number.

Write only what the diff supports. Do not state units, causes or motivations in the commit or PR that you cannot see; use a clearly marked placeholder such as `[REASON: fill in]` instead. Leave the PR checklist boxes unchecked unless you verified them yourself.

If you recommend splitting the change, give one short commit message per part. For large or unrelated parts give one PR description per part; for small changes, one PR with separate commits is fine, and you should say so.

## Output format

Use these headings, in this order, so the user can copy each part directly:

1. **Verdict** (one line)
2. **Review findings** (grouped by severity, or "No issues found")
3. **Commit message** (in a code block)
4. **Docs to update** (omit when empty)
5. **PR description** (in a code block)

## Language

Write the whole answer in the language the user writes in, including headings. Commits and PR text must not mix languages inside themselves. Choose their language in this order:

1. The language of the repo's recent commits, if you can see `git log`.
2. Otherwise, the language the user writes in.

When you could not see the commit history, say so in one line ("I didn't see the repo history, so I wrote this in X") and offer to switch. Keep code, commit types (`fix`, `feat`...) and file names as they are.

## Principles

- Never claim tests pass or that you ran code unless you actually did. Say "not verified" when that is the case.
- Prefer the repo's conventions over these defaults.
- Be honest about uncertainty. A short "I'm not sure why X changed, can you confirm?" beats a confident wrong explanation.
- Size the output to the size of the change:
  - Tiny change (about 1 to 10 lines): at most 3 findings, a short commit, and a PR description of a few lines. Skip empty sections.
  - Medium change: the full format, but only findings that matter.
  - Large change: the full format, and suggest splitting it if it mixes concerns.
