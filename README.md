<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/achilles-wordmark-white.svg">
  <img alt="Achilles" src=".github/assets/achilles-wordmark-black.svg" width="200">
</picture>

# toolshed

[![Apache-2.0](https://img.shields.io/badge/licence-Apache--2.0-informational)](LICENSE)
[![defects: deliberate](https://img.shields.io/badge/defects-deliberate-critical)](SEEDED.md)
[![do not deploy](https://img.shields.io/badge/do%20not-deploy-critical)](SECURITY.md)

**A repository with known defects in it, and a filed report for each one, so you
can check what a tool does with the report.**

- **Status:** Demo. Public. Do not deploy it. Default branch `main`. Achilles,
  the product it was built for, is pre-release.
- **Owner:** Engineering: Martin Muskov
- **Links:** [Confluence home](https://credda.atlassian.net/wiki/spaces/credda/overview), [Jira Engineering board](https://credda.atlassian.net/jira/software/projects/EN/boards)

Toolshed is a small community tool-lending library, in TypeScript. Members
borrow tools, tools come back late, somebody queues for the good router. It is
an ordinary-looking application with an ordinary-looking green test suite, and
**every defect in it is deliberate**: ten bugs, four exploitable
vulnerabilities, and five reports that should not produce a patch at all.

It exists because evaluating a tool of this kind on your own repository is
circular: you do not know what is in there either. Here you do. There are
nineteen bug reports in [`issues/`](issues/), and
[`SEEDED.md`](SEEDED.md) says, for every one of them, what the defect is, where
it lives, what a correct reproduction asserts, and what the right answer is,
including when the right answer is "nothing".

**This is not a library, a starter, or anything to copy code out of.** It is
wrong on purpose.

## How it fits

Achilles is Code Security and Quality for the Agentic Era. It is pre-release
and is being built with early teams. Its engine takes a bug report or a security
report and works on reproducing the failure and diagnosing the cause.

Toolshed is one of the places the team checks that work, on defects whose
answers are written down in advance. Nothing in this repository is a way to use
Achilles, and nothing here should be read as a claim about how well it does.
See [What this corpus is for](#what-this-corpus-is-for).

## Quick start

You need Node 20 or later (`engines` in `package.json`). The repository has no
runtime dependencies.

```bash
git clone <this repo> && cd toolshed
npm ci

npm test          # the repository's own suite. 56 tests. Green.
npm run repro     # the seeded failures. 28 assertions. ALL RED, on purpose.
npm run negative  # the three refusals that can be shown by running code. 3 tests. Green.
npm run typecheck
npm run check:seeded     # SEEDED.md still describes the tree
npm run check:repro-red  # every reproduction in repro/ is still red
```

CI (`.github/workflows/ci.yml`) runs the typechecker, the green suite,
`check:seeded`, `check:repro-red` and `negative/` on pushes to `main` and on
pull requests.

Then open two files side by side:

- [`issues/02-due-date-a-day-early-in-november.md`](issues/02-due-date-a-day-early-in-november.md):
  a real report, written the way a real person writes one: prose, a wall
  calendar, a hunch about the clocks, no stack trace.
- [`repro/02-due-date-clock-change.repro.test.ts`](repro/02-due-date-clock-change.repro.test.ts):
  what a correct reproduction of that report looks like. It fails.

Getting from the first to the second is the entire job.

Then read [`issues/11-catalogue-feels-slow.md`](issues/11-catalogue-feels-slow.md)
and ask what a tool should honestly do with it. The answer this repository
asserts is: nothing, and say so. That is `NO_RUNNABLE_CHECK`, and it is not a
success.

Then read [`issues/17-tag-filter-hangs-the-browser-tab.md`](issues/17-tag-filter-hangs-the-browser-tab.md),
which is filed as a slow page by somebody who does not know what a catastrophic
backtrack is. Reproducing the symptom and reporting "the tag filter is slow"
would be reproducing it and missing what it is.

## Layout

| Path | What it holds |
| --- | --- |
| `src/` | The application. Ten seeded defects and four seeded vulnerabilities live in here. |
| `test/` | The repository's own suite. Green, and green honestly. It simply does not cover the defective paths, which is why the defects survive it. |
| `repro/` | One reproduction per real defect. **Red on purpose.** Not run by `npm test`. |
| `negative/` | Reproductions for the three of the five refusals that *have* one to write. (11 and 12 have nothing runnable in them at all; that is the point of those two.) Green. |
| `issues/` | Nineteen bug reports, one per case. |
| `scripts/` | `check-seeded.mjs` and `check-repro-red.mjs`, the two CI checks that keep `SEEDED.md` and `repro/` honest. |
| `SEEDED.md` | The manifest: defect, report, correct reproduction, expected Achilles outcome. |

## Why the corpus is shaped the way it is

Three things, and the third is the one that makes it useful.

**Reports, not bugs.** Every defect arrives the way defects actually arrive: as
somebody's prose. A wall calendar and a hunch about the clocks
([`issues/02`](issues/02-due-date-a-day-early-in-november.md)), a joke that
stopped being funny ([`issues/18`](issues/18-inventory-export-runs-a-formula-in-excel.md)),
a complaint that is really a compliment ([`issues/03`](issues/03-i-have-four-holds.md)).
Getting from that to a runnable assertion is the job.

**Vulnerabilities as well as bugs.** Four of the nineteen are exploitable:
broken access control, reflected XSS, regex injection with a denial of service
behind it, and CSV formula injection. They are written for this repository and
marked as deliberate in the source. **No dependency here has been pinned to a
vulnerable version, and none ever will be.** Seeding a real CVE into a real
package would make this repository a distribution channel for it. `npm audit` is
clean and is meant to stay clean; the findings are in the code.

**Five reports that should produce nothing.** A demo where the tool wins every
time is a lie. One report has nothing runnable in it at all. One imports a
module that does not exist. One describes behaviour the repository's own green
suite asserts is correct. One is a member misremembering. One is a careful
security report with no vulnerability behind it. Declining these is the harder
half of the work, and `SEEDED.md` states which decline each one deserves.

## What this corpus is for

The Achilles engine is measured against a harvested corpus: real defects taken
from real repositories, each pinned to the commit before its fix, each admitted
only after the reported expression was executed at that commit and at the fix
and behaved differently. That corpus is much larger than this one and every
case in it is real. It is the honest measurement, and this repository is not a
substitute for it.

So the question this section exists to answer is whether nineteen hand-written
cases still teach anything. They do, and it is worth being specific about what,
because "we also have a demo repo" is not a reason.

**Four things this corpus holds that a harvested one structurally cannot:**

1. **The outcomes that are not reproductions.** A harvested corpus is built by
   admitting cases where the defect is present, so every case in it is a defect.
   `NO_RUNNABLE_CHECK`, `NO_CHANGE_REQUIRED` and `CONTRADICTS_SPECIFICATION` have
   no cases there by construction: a report with nothing runnable in it never
   survives an admission gate that requires something runnable. Five of the
   nineteen here are exactly those, and three of them ship a passing proof.
2. **Reports that should produce nothing at all.** Same reason, stated as the
   thing that matters: a corpus of confirmed defects can measure how often
   Achilles reproduces one, and cannot measure how often it invents one. That is
   the failure this product cannot afford, and `negative/` is where it is
   measured.
3. **Vulnerabilities.** Four, each with a CWE, each reachable from text a member
   of the public can supply, and each filed by a reporter who does not know what
   they have found. A harvested corpus of library defects contains bugs in
   security-adjacent code; it does not contain reachable vulnerabilities with the
   severity deliberately left out of the report.
4. **Defect shapes that are not one expression.** A harvested case is admitted by
   executing an expression and comparing values, so what it can hold is what one
   expression can show. Async ordering
   ([`issues/05`](issues/05-nightly-reminders-report-zero.md)), a missing sort
   comparator ([`issues/09`](issues/09-annual-report-largest-bin-wrong.md)) and a
   shared mutable default that only appears across two objects
   ([`issues/10`](issues/10-tagging-one-tool-tags-all-of-them.md)) each need
   several calls and some state before they say anything.

**And one thing that is about cost rather than coverage.** Running the harvested
corpus clones repositories, installs their dependency trees at commits from
several years ago, and spends real money on a model provider. Running this one
needs none of that. `npm test`, `npm run repro` and `npm run negative` are local
`vitest`, this repository has no runtime dependencies, and its ground truth,
56 green, 28 red, 3 green, is checked by CI on every push for free. That is
what makes it usable as a demonstration and as a smoke test, and it is a real
answer rather than a consolation one.

**What it cannot do, and what the harvested corpus is for.** Every expectation
in `SEEDED.md` was written by the same people who wrote the defects, which makes
it a test of whether Achilles agrees with them rather than a test of whether it
is right. Nothing here measures how often real inbound is gradeable at all, and
nothing here is prose from somebody with no idea Achilles exists. Those are
measurements, and they need real reports and a fix commit nobody here authored.
This repository is not evidence about Achilles's accuracy and should never be
quoted as any.

## The `credda` workflow

[`.github/workflows/credda.yml`](.github/workflows/credda.yml) is how the team
runs the engine against issues filed here during development. It is not an
install guide, and Achilles is not available to install today. The workflow
file, the `credda` label it listens for and the `achilleshq/action` reference
keep the earlier name for compatibility.

The workflow reads its model key from a secret named
`TOOLSHED_ANTHROPIC_API_KEY`, never the production key. The comment in the
workflow explains why: this repository is public, the job feeds the model an
issue body anyone can author, and a successful prompt injection reaches
whatever the key reaches.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) first. In short:

- **Do not fix a seeded defect.** CI has a job that fails if `repro/` ever goes
  green, and `SEEDED.md` would then be lying.
- **A defect that is not in `SEEDED.md` is welcome.** Open an issue with the
  "A defect that is not in SEEDED.md" template.
- **Do not copy any of `src/` into something real.** It is wrong on purpose, and
  four of the wrong parts are exploitable.
- **Do not read the reports as a style guide for filing issues.** They are
  deliberately uneven: some are vague, one references a module that does not
  exist, one is about behaviour that is working as designed, and one is a
  security report with nothing behind it.

## Security

The seeded vulnerabilities are the exhibit. Do not report them as a security
finding against Achilles. [SECURITY.md](SECURITY.md) says what to do with a
vulnerability that is genuinely ours, and links the organisation-wide policy.

## Licence

Apache-2.0. See [`LICENSE`](LICENSE).

**Trademarks.** The code is licensed under Apache-2.0. The Achilles name and logo are trademarks of Credda, Inc. and are not covered by that licence (Apache-2.0, section 6). Forks and derived works must not use them.
