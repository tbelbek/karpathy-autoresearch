---
description: Run Karpathy's closed-loop experiment runner on the current repo. Edits one file, runs it, keeps changes that improve a scalar metric.
---

Read the `karpathy-autoresearch` skill, then run the loop in the current working directory.

## Usage

- `/karpathy-autoresearch` — start a run. If `program.md` is missing, scaffold one by analyzing this repo (see "Bootstrap flow" below), show it to the user, and stop so they can review before the loop runs.
- `/karpathy-autoresearch status` — summarize the latest run from `.autoresearch/results.tsv` without starting a new one.
- `/karpathy-autoresearch resume` — continue an interrupted run on the existing `autoresearch/<tag>` branch, picking up from the next unfilled hypothesis.

## Bootstrap flow (when no program.md exists)

The goal: make the skill immediately usable in any repo without forcing the user to write a program from scratch. Do this:

1. **Scan the repo.** Identify:
   - Entry-point scripts or main files (`main.*`, `train.*`, `app.*`, `index.*`, or by `package.json` "main", `pyproject.toml` scripts, `Cargo.toml` bin)
   - Test/benchmark commands (`package.json` scripts, `pyproject.toml` `[tool.pytest]`, `Makefile` targets, README quickstart blocks)
   - Candidate metrics in README / benchmarks (latency, tokens/sec, accuracy, test coverage %, bundle size, memory)
   - Hot files by line count and git churn (`git log --pretty=format: --name-only | sort | uniq -c | sort -rn | head`)

2. **Propose a program.** Fill `program.template.md` with:
   - **Editable file:** the single hottest / most obviously perf-relevant file (ask user to confirm)
   - **Frozen files:** test files, configs, lockfiles, any file the user names as sacred
   - **Command:** the project's existing test/benchmark command
   - **Metric:** a scalar the command's output contains — if unclear, propose 2–3 options and ask
   - **Hypotheses:** 5 plain-English ideas derived from a quick read of the editable file

3. **Write to `program.md`** at the repo root. Do NOT start the loop. Print:
   ```
   Scaffolded program.md. Review it, then run /karpathy-autoresearch again to start the loop.
   ```

4. The user reviews, edits if needed, and re-invokes.

## Authorization (every run, always)

Before the first trial:
1. Echo back editable file, frozen files, metric (+ direction), per-trial budget, total budget.
2. Confirm `git status --porcelain` is clean, OR user explicitly accepts potential loss of uncommitted work on `git reset`.
3. Ask: "Authorize up to N trials / H hours on branch `autoresearch/<tag>`? (yes/no)".
4. If no, stop. If yes, begin.

## Guardrails

- Never modify frozen files.
- Never skip `git reset --hard` on a rejected trial.
- Always append one row to `.autoresearch/results.tsv` per trial (including crashes, timeouts, parse failures).
- Stop cleanly when ANY of: total trials reached, total wall-clock reached, N consecutive no-improvement trials, user interrupts.

## Output

At end of run:
- Git branch `autoresearch/<tag>` with one commit per kept trial
- `.autoresearch/results.tsv` with full audit trail
- Summary to user: metric start → end, top 3 wins, top 3 dead ends, next ideas

If the current directory is a claude-obsidian vault (has `wiki/`), also file `wiki/experiments/<tag>.md` and append to `wiki/log.md`.
