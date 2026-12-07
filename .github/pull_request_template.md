## What changed

## Why

Jira: EN-

## How it was tested

<!-- The exact commands you ran and what they printed. Say what you did not run, and why. -->

## Risk and rollback

<!-- What could break, who would notice, and how to undo it. -->

## Checklist

- [ ] No secrets: `gitleaks git . --no-banner --redact` is clean.
- [ ] Every number follows credda-honest-figures: read off a committed artifact, with its denominator and date.
- [ ] No `.github/` changes, unless this pull request intends them and says so.

## Repo checks (repro-check)

- [ ] `npm run check` passes, and `npm run build` still runs on Node 20.
- [ ] Nothing added means "this report is sufficient".
- [ ] `checkIssue` is still pure: no I/O, no clock, no network, no `eval`, snippets lexed and never executed.
- [ ] Zero runtime dependencies.
- [ ] Any new or changed regular expression has no quantifier applied to a group that can also match the empty string.
- [ ] A new category ships a fixture in `test/fixtures/`, and its fire rate from `node scripts/measure-corpus.mjs <cache>` is in the description.
