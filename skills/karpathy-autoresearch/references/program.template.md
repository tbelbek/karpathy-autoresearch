# Program — <RUN TAG>

Copy this file to `program.md` at the root of the project you want the loop to operate on. Fill in every section. The skill will refuse to start if anything is missing.

---

## Tag

`<e.g. apr13-speedup>` — dated run identifier. The loop creates branch `autoresearch/<tag>`.

## Editable surface

Exactly one file. The loop may edit only this file.

- `path/to/train.py`

## Frozen surface

Files the loop MUST NOT modify. Add everything that defines correctness or the experimental contract.

- `path/to/prepare.py`
- `path/to/evaluate.py`
- `pyproject.toml`
- `README.md`

## Command

One shell command that runs a single trial end-to-end. Stdout + stderr go to `run.log`.

```bash
uv run train.py > run.log 2>&1
```

## Metric

- **Name:** `val_bpb`
- **Direction:** `min` (lower is better) — or `max`
- **Extraction:** last line matching `val_bpb=([0-9.]+)` in `run.log`
- **Noise policy:** if best-so-far improvement is within noise band (e.g. Δ < 0.005), rerun once before accepting

## Secondary guards

A trial is rejected if any guard fails, regardless of metric.

- `peak_mem_gb < 12` — extracted from `run.log` line `peak_gb=…`
- run completes without non-zero exit

## Budgets

- **Per-trial wall-clock:** 5 minutes (hard kill at 10 minutes)
- **Total trials:** 50
- **Total wall-clock:** 4 hours
- **Stop after consecutive no-improvement trials:** 10

## Hypotheses (in priority order)

Plain-English ideas. The loop tries them top-down and generates follow-ups as results come in.

1. Cosine LR schedule instead of linear
2. Increase batch size to 64 if memory allows
3. Replace LayerNorm with RMSNorm
4. Remove bias terms from linear layers
5. Fused optimizer step

## Notes / constraints

Free-form. Things the agent must respect.

- Prefer code deletion. A trial that removes code and holds the metric is a win.
- One variable per trial. Do not combine hypotheses.
- Do not add dependencies beyond what is already in `pyproject.toml`.
- If a trial crashes from a trivial bug (typo, import), fix in place and re-run ONCE before deciding.

## Stopping criteria summary

Stop when ANY of these hit:
- Total trials reached
- Total wall-clock reached
- N consecutive no-improvement trials
- User interrupts
