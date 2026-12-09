# Intent Radar

[![CI](https://github.com/marchikx/intent-radar/actions/workflows/ci.yml/badge.svg)](https://github.com/marchikx/intent-radar/actions/workflows/ci.yml) ![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

Small, **offline** Python library that turns Ashby-style job JSON into normalized leads, runs transparent rule gates, scores intent 0–100, and emits an **evidence passport** (quotes from the source document only).

Runs fully offline from JSON input: no scraping and no network calls.

## Demo

**Preview (offline):** run `pytest -q` or `make verify`, then inspect the JSON **passport** printed in tests — it is the demo artifact (quoted fields only, no network).

---

## What It Does

- Parses Ashby job board JSON from **local fixtures**
- Normalizes **company**, **role**, and **location**
- Applies three rule gates: **headcount band**, **tool keywords**, **pay signal**
- Produces a **0–100 rule score** with a per-gate breakdown
- Builds a JSON **passport** with quoted fields from the posting

---

## Architecture

```mermaid
flowchart LR
  F[fixtures/*.json] --> P[ats_ashby.parse]
  P --> N[normalize_job]
  N --> G[gates.evaluate]
  G --> S[score.compute]
  G --> PP[passport.build]
  S --> PP
```

---

## Trade-offs

- **Rule gates vs ML:** Explainable PASS/FAIL and fixed weights — not adaptive ranking (intentional for auditability).
- **Fixtures only:** CI-safe and fast; live Ashby API collection is a separate adapter, not in this repo.
- **Scope:** Small library surface — schedulers and CRM export live in the calling stack.

---

## Project Layout

```text
intent_radar/
  ats_ashby.py    # fixture load + parse
  normalize.py    # company / role / location
  gates.py        # headcount, tools, pay
  score.py        # 0–100 rule score
  passport.py     # evidence dict
fixtures/
  sample_ashby_job.json
tests/
  test_*.py
```

---

## Quick Start

```bash
python -m venv .venv
.venv\Scripts\activate   # Windows
pip install -e ".[dev]"
pytest -q
```

Or:

```bash
make verify
```

---

## Design notes

- Gates are pure functions with an explicit PASS/FAIL result.
- Scores are explainable: each gate carries its own weight.
- Passports keep **source quotes** separate from **inference**.

---

## License

MIT — see [LICENSE](LICENSE).
