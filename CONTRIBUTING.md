# Contributing to pr-ready

Thanks for helping. This project is a Claude skill, so most contributions are improvements to Markdown instructions, which makes it a friendly place to start.

## Ways to contribute

- **Report a problem:** open an issue with the prompt you used, what Claude produced, and what you expected.
- **Add a language checklist:** create `skills/pr-ready/references/review-<language>.md` (for example `review-python.md`) and reference it from `SKILL.md`.
- **Add an example:** put a real or realistic diff and the ideal output in `examples/`.
- **Improve the instructions:** tighten wording, fix unclear steps, or explain the reasoning behind a rule.

## Guidelines

1. Keep `SKILL.md` under 500 lines. Put detail in `references/` and point to it from `SKILL.md`.
2. Explain why a rule exists instead of shouting MUST. Models follow reasoning better than commands.
3. Prefer the imperative voice ("Cite file and line").
4. Test your change: give Claude a few real diffs with the skill installed and check the output.
5. One logical change per pull request, with a clear description.

## Commit style

This repo uses Conventional Commits (`feat:`, `fix:`, `docs:`...). The skill can write them for you.

## Code of conduct

Be kind and assume good faith. Critique ideas, not people.
