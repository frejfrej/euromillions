# Relay: standing rules for euromillions

Every session started from a handoff prompt reads this file first. It holds what each prompt would otherwise repeat. The prompt holds only its leg: what it does, where things stand, the owner's rulings, what it may do, and when it is done. Where the prompt and this file differ, the prompt wins.

## Workspace

- The repo is a Python package (`src/euromillions/`, CLI `euromillions`, local web UI via `euromillions serve`), remote `frejfrej/euromillions`, default branch `main`. The checkout is `/Users/frej/Sites/euromillions`; it has a `.venv/`.
- Never change the main checkout while a worktree is in use; never `git stash`.
- (to confirm: one worktree per PR next to the checkout, as in cosyarc1950, or branch in place? The repo has had one branch and no worktree so far.)
- Every subagent working in a worktree starts with `cd <path> && git branch --show-current`, naming the expected branch, and checks again before each commit.

## Tests and figures

- The bar, from the spec and plan: `ruff check`, `ruff format --check`, `mypy --strict` (sources and tests) clean; `pytest` green with warnings as errors, offline. Install with `pip install -e ".[dev]"`.
- `pytest -m network` tests download real data: they run only with `EUROMILLIONS_LIVE_TESTS=1`, never by default.
- The CLI's output does not change: `tests/test_cli.py` passes unmodified (Global Constraints of the web UI plan).
- Every figure comes from Python; JavaScript only formats and draws. No new runtime dependency, no npm, bundler or CDN.
- (to confirm: is there a coverage figure a change must not lower, and is there CI? The repo has neither a coverage setting nor a CI file.)

## Commits, PRs, issues

- Commit subjects are one imperative sentence ("Add the Backtest screen"), with a body when the why is not obvious. PRs are squash-merged and their title ends in `(#n)`.
- 21 of the 24 commits end with a `Co-Authored-By:` line; the 3 without are the first two commits and the last squash merge. Follow the attribution line the session is given.
- (to confirm: are `Co-Authored-By` and "Generated with Claude Code" wanted in commits and PR bodies here? The history says yes, mostly; the cosyarc1950 rule says never.)
- Every page carries the disclaimer `cli.DISCLAIMER`; keep it on any new page.

## Only the owner

- (to confirm: what only the owner does here, e.g. merging, deleting branches or changing the default branch? Nothing in the repo says.)
- A denied or blocked command is never worked around: record it, skip what depends on it, go on.

## Usage

- Never go past 95% of the 5-hour or the weekly limit (`bash ~/.claude/skills/topic/usage.sh` reads both). Ask before agents the prompt doesn't name.

## The owner checks

- The web UI is in English and French: new text goes in both, and the owner checks pages in the browser at `http://127.0.0.1:8000/` (`euromillions serve`).
- Touch targets at least 44 px, text contrast at least 4.5:1, z-score palette fixed in the web UI plan's Global Constraints.
- (to confirm: which language does the owner read prompts, reports and PRs in? Messages to the owner are in English and French.)

## Records

- The plan's `PLAN.md` carries "Status" and "Changes to the Original Plan"; update them when work departs from the plan. The specs and plans in `docs/superpowers/` have no Progress section.
- (to confirm: should a spec get a Progress section in this repo, or keep the current PLAN.md record?)
- The build's ledger: `<worktree>/.superpowers/sdd/<date>-<name>/progress.md`.
- Work run with `/topic`: also the topic issue's dashboard, never a comment.
