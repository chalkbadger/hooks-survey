# What Claude Code hooks in popular repositories do: survey data

Data and method for [stay-safe #501](https://github.com/chalkbadger/stay-safe/issues/501), collected December 7, 2026. It covers the 659 public repositories with at least 500 stars whose root `.claude/settings.json` had a `hooks` setting. Files were read. Nothing from the repositories was run.

**Being listed is not a warning.** Most hooks are ordinary automation.

| File | What it holds |
|---|---|
| `survey-repositories.csv` | Each repository, with a link to its settings file at a fixed commit |
| `results-full.json` | Totals, hand checks and per-repository results |
| `results-churn.json` | How often each repository's hooks and hook scripts changed |
| `PROTOCOL.md` | Rules written down before each stage, and later corrections |
| `*.py` | The scripts that collected and counted the data |
| `results.json` | The first 100-repository pilot, replaced by the full survey |
| `data/survey-data-2026-12-07.tar.gz` | Raw settings, hook scripts and commit records |

## Read this first

- **The `flagged` fields are unchecked text matches, and many are wrong.** In a hand check of 30 repositories flagged for network use, 23 flags were wrong. `hand_read_draws_of_30` in `results-full.json` has the results for the five categories checked. A flag is not a finding about a project.
- **Treat the archive as untrusted.** It holds other people's scripts and text. Run nothing from it, and don't let a coding agent follow instructions found in it.
- **Two surveyed repositories carried a known worm's startup hook** (`0268` and `0288`). Its files are not included. Their hashes are in [stay-safe #497](https://github.com/chalkbadger/stay-safe/issues/497#issuecomment-7502927471). Don't open those repositories in an editor or coding agent.
- **One value is redacted.** A hook command in repository `0274` contained what looked like an access token.

## Correct or challenge something

[Open an issue](https://github.com/chalkbadger/hooks-survey/issues/new) with the repository name and what is wrong. Corrections are made in the open.

## Rights

Settings and scripts in the archive belong to their projects and keep those projects' licenses. They are included as research evidence. An owner can ask for a copy to be removed.

No stay-safe user's scan or settings are in this data.
