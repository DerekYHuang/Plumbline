# Plumbline: guide for working in this repo

Plumbline checks AI-written SQL **before it runs** and flags queries that will run fine but
return the wrong answer: filter values that don't exist in the data (`'Locally Funded'` vs
`'Locally funded'`), invented columns or IDs, and joins that double-count. It profiles a
database once into a catalog, then checks each query against the catalog in milliseconds.
It is deterministic: no LLM inside the check.

The plan of record is `Portfolio Project Blueprint.pdf` in the repo root (gitignored, not
public). Milestones M0–M7 come from it.

## Status (keep this section current)

- **Done: M0–M4.** Baseline, profiler, checks, scoring, packaging. Version 0.1.0 is
  pushed to `main`; the `v0.1.0` tag is not created yet.
- **Headline numbers** (BIRD Mini-Dev, 500 questions): 22.1% of qwen2.5-coder:7b's
  silent wrong answers caught (68/308); 25.4% on the held-out qwen3.5:4b (85/335); 1.8%
  gold false alarms, all from the fan-out rule, 0% from Plumbline's own rules; p95 about
  16 ms per check. `python -m bench.reproduce --all` reproduces all of them (14/14).
- **Next: M5**, the agent interface: a repair loop (feed the hint back to the model
  once, measure the accuracy lift), a REST API (FastAPI) and an MCP server.
- **Rule backlog**, ranked by measured misses: `docs/milestones/m3-review.md` → Open
  decisions.

## Layout

```
src/plumbline/      the product (pip-installable as plumbline-sql)
  profiler.py       scan a SQLite DB once -> catalog
  catalog.py        catalog format (one JSON per DB), load/save, staleness check
  query.py          SQLGlot parse + qualify + scopes: tie each column to its table
  rules/            schema.py, value.py (the core), fanout.py (grainguard adapter)
  check.py          check_sql(sql, catalog) -> CheckResult
  findings.py       Finding: rule, severity, message, evidence, hint
  cli.py            `plumbline profile` / `plumbline check`
bench/              research harness (run from repo root with python -m bench.<x>)
  generate.py       model writes SQL (Ollama); --redo-truncated for thinking models
  score.py          execute vs gold -> labels (correct/wrong_result/exec_error/...)
  score_checks.py   score Plumbline against the labels, with 95% Wilson intervals
  mutate.py         mutation test set: inject one fault into gold queries, execute
  fetch_data.py     download BIRD Mini-Dev from source, verify SHA-256 (data_manifest.json)
  reproduce.py      one command: fetch -> verify -> profile -> score -> compare
compare/            M0 go/pivot comparison vs sqlsure / grainguard / graincheck
results/            committed summaries, chart, and results/predictions/ (model answers)
docs/               findings-log.md (dated, append-only), milestones/mN-review.md,
                    m3-hand-review.md, m0-baseline.md, demo-script.md
data/               BIRD data + catalogs (gitignored; `python -m bench.fetch_data`)
bench/runs/         raw per-run outputs (gitignored)
```

## Commands

```bash
pip install -e ".[dev]"            # dev install (includes grainguard + pre-commit)
pytest -q                          # 133 tests; must stay green
ruff check .                       # same as CI and the pre-commit hook
python -m bench.fetch_data         # data into data/bird_mini_dev/, hash-checked
python -m bench.reproduce --all    # reproduce every headline number (~20 min)
python -m bench.score_checks <run> # score the checks on a run's labels
```

## How we work here

- **Every number is measured.** Never write a target or estimate as a result. Report
  misses as misses (detection is below the blueprint's 40% target, and the README
  says so).
- **Held-out discipline:** don't change rules after looking at a model run's errors
  until that run's numbers are recorded. Mutation sets and second models exist to catch
  overfitting; one rule (the q496 IN-list case) was caught that way.
- **Read before trusting:** a flagged *gold* query is read by hand before it's called a
  false alarm; a near-zero score is checked for a pipeline bug first.
- **Findings go in `docs/findings-log.md`**: dated, append-only, with evidence.
- **Each milestone ends with `docs/milestones/mN-review.md`** (template: m0-review.md):
  a plain-English rundown, a mermaid structure diagram, every problem hit with
  researched alternatives (real links) and a verdict, and open decisions. Don't start
  the next milestone before the review exists.
- **The README's first section is the problem statement**, and its numbers stay current.
- **Code style:** clear explanatory docstrings and comments (the owner must be able to
  explain and rewrite every part); small commits, one per logical step; ruff-clean.
- **Long jobs** (model generation, mutation builds) flush output per item, print
  progress, and can resume after a crash.
