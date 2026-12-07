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

## Repo checks (seeded defects)

- [ ] `npm test` is green, `npm run repro` is red, `npm run negative` is green, and `npm run typecheck` passes.
- [ ] This does not fix a defect listed in `SEEDED.md`. The seeded defects are deliberate.
- [ ] No dependency was pinned to a vulnerable version, and `npm audit` is clean.
- [ ] If the file, test or assertion counts changed, `SEEDED.md`, `README.md` and `CONTRIBUTING.md` were updated together.
- [ ] A new case has a report in `issues/`, a reproduction in `repro/` (red) or `negative/` (green), and a row in `SEEDED.md`.
