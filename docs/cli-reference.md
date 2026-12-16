# CLI reference

Detailed contracts for Diffrat's review output, configuration, local checks and scriptable gates. Paths are relative to the repository root unless linked otherwise. See the [README](../README.md) for a real captured example and quick start.

## Reproduce the README sample

Run this in a disposable directory with Git and Diffrat 1.1.2 installed. The fixture is synthetic; a different commit timestamp changes the abbreviated SHA, not the diff or heuristic report.

```bash
git init -b main
git config user.name "README audit"
git config user.email "audit@example.invalid"
mkdir -p src tests
printf 'def total(a, b):\n    return a + b\n' > src/calc.py
printf 'from src.calc import total\n\ndef test_total():\n    assert total(1, 2) == 3\n' > tests/test_calc.py
printf '# Synthetic audit fixture\n' > README.md
git add .
git commit -m 'Baseline'
git switch -c feature/validate-inputs
printf 'def total(a, b):\n    if a < 0 or b < 0:\n        raise ValueError("non-negative inputs required")\n    return a + b\n' > src/calc.py
printf '\ndef test_non_negative():\n    import pytest\n    with pytest.raises(ValueError):\n        total(-1, 1)\n' >> tests/test_calc.py
printf 'Validate input before computing total.\n' >> README.md
git add .
git commit -m 'Validate non-negative inputs'
env -u DIFFRAT_LLM_PROVIDER -u DIFFRAT_LLM_API_KEY -u DIFFRAT_LLM_BASE_URL diffrat review --base main --brief
```

The report is an example of review triage, not a result of running the synthetic tests. The command intentionally disables LLM configuration.

## Focus / Risk, categories, and ordering

Each changed file gets a coarse category: `source`, `tests`, `config`, `docs`,
`ci`, or `other`.

Focus/Risk hints are deterministic (paths, diff size, content on `source` /
`ci` hunks). No network or API key is required for the heuristic report. JSON
adds `category` on each file and a top-level `focus_risk` array
(`schema_version` stays `"1"`). Each hint has `code`, `message`, and
`severity` (`risk`, `warn`, or `info`) from `src/diffrat/scoring.py`. Content
hints may include optional `path` and `line`. Hints sort by severity, then code.

Each file also gets a non-negative integer `risk_score`. The text **Files** list
and JSON `files[]` sort by descending score (ties by path). **Files** groups by
category (`source`, `tests`, `ci`, `config`, `docs`, `other`). **Review order**
lists up to five highest-priority paths. Text lines show `risk=<score>` (binary
files use fixed score `5`).

| Signal | Weight constant | Points |
|---|---|---|
| Line share of non-binary diff | `RISK_WEIGHT_LINE_SHARE_MAX` (50) | scaled by file lines ÷ total |
| Security-sensitive path | `RISK_WEIGHT_SECURITY_SENSITIVE` | 40 |
| `source` without tests in diff | `RISK_WEIGHT_SOURCE_WITHOUT_TESTS` | 25 |
| `ci` category | `RISK_WEIGHT_CI_CATEGORY` | 20 |
| `config` category | `RISK_WEIGHT_CONFIG_CATEGORY` | 10 |
| Binary file | `RISK_WEIGHT_BINARY` | 5 (fixed) |

Common hint themes include large diffs, tests/config/CI touched, security-sensitive
paths, rename/copy, category composition, generated artifacts, lockfile/manifest
consistency, git-context signals on branch/range reviews, and content codes such
as `possible_secret`, `debug_leftover` (including Ruby `binding.pry` / `byebug` /
call-like `puts(`), `dangerous_call`, `broad_exception`,
`hardcoded_url_or_ip`, plus validator typo patterns (e.g.
`PROJECT_EXECUTOR_COMMENT_FILTER`). Full code list: `src/diffrat/scoring.py`.

## Review quality

After **Summary**, text reports include a **Review quality** section that rolls
Focus/Risk hints into three pillars (understand in seconds, one thing well,
safe to change in six months). JSON adds `review_quality.pillars[]` with per-pillar
`status` (`ok` / `warn` / `risk`) and matched codes.

Pillar definitions, status rules, and the full code→pillar table:
[`docs/review-quality.md`](review-quality.md).

## Changes section (diff hunks)

Text reports include a **Changes** section with unified-diff hunks unless
`--brief` is set. JSON has a top-level `changes` object (`changes.files` is empty
under `--brief`). Output is bounded:

| Limit | Value |
|---|---|
| Max files in Changes | 20 |
| Max diff lines per file | 100 |

Limits appear in `diffrat review --help` and JSON `changes.limits`.

### Single-file deep diff (`--hunks-for`)

`--hunks-for=<path>` shows **Changes** for one repository-relative path only
(500-line budget). **Files**, **Review order**, and **Focus / Risk** still
cover the full diff. Missing path → exit `1`. Cannot combine with `--brief`.

```bash
diffrat review --staged --hunks-for=src/foo.py
diffrat review --base main --hunks-for=src/foo.py --json
```

## Optional local checks (`--check`)

| Touched path pattern | Command run |
|---|---|
| `ci/` or `.github/workflows/` | `ci_validator` from `[tool.diffrat.checks]` when configured (no default command) |
| `src/<package>/<module>.py` | `pytest tests/test_<module>.py`, `mypy src/<package>/<module>.py`, and `bandit -r …` when `bandit` is on PATH |
| `tests/test_<name>.py` | `pytest tests/test_<name>.py` |
| other `tests/` files | `pytest tests` |
| `pyproject.toml` | `ruff check .` and `pip-audit` when available |
| lockfile / dependency manifests | `pip-audit` when available |

Failed checks → stderr + exit `3`. Missing optional tools are recorded as
**skipped** and do not fail the run alone.

## Scriptable gate (`--fail-on`)

Fail when requested hint codes appear (comma-separated, no spaces):

| Exit code | Meaning |
|---|---|
| `0` | Success (no requested codes matched) |
| `1` | Git error, usage error, or invalid `--fail-on` token |
| `2` | Empty diff (evaluated before `--fail-on`) |
| `3` | `--check` failure (takes precedence over exit `4`) |
| `4` | At least one requested hint code matched |

```bash
diffrat review --base main --fail-on=regex_typo,possible_secret
diffrat review --base main --json --fail-on=regex_typo,possible_secret
```

With `--json`, output includes top-level `fail_on.requested` / `fail_on.matched`.

## Configuration

Offline and deterministic by default (D-005). No API keys required for the
heuristic report.

### Optional LLM analysis (Phase 3)

Opt-in only — no `DIFFRAT_LLM_*` variables means no network requests. When
provider and API key are set, Diffrat sends diff-scoped prompts to an
OpenAI-compatible endpoint.

| Variable | Required | Purpose |
|---|---|---|
| `DIFFRAT_LLM_PROVIDER` | When enabled | e.g. `openai`, `ollama` |
| `DIFFRAT_LLM_API_KEY` | When enabled | API key or token |
| `DIFFRAT_LLM_BASE_URL` | Local/custom | API root URL (not `/chat/completions`) |

Copy-paste setup, troubleshooting, and JSON field shapes:
[`docs/llm.md`](llm.md).

Optional per-repo TOML at the git root (or `cwd`):

1. `pyproject.toml` → `[tool.diffrat]` (base)
2. `.diffrat.toml` overrides duplicate keys

Invalid content-rule regex → stderr warning and skip; review continues.

### `[tool.diffrat.checks]`

Map check code → command string (no `shell=True`). In v1, only `ci_validator`
may be configured. Without this entry, CI/workflow path changes still produce a
Focus/Risk warning, but `--check` does not run a project-specific validator.

```toml
[tool.diffrat.checks]
ci_validator = "python ci/validate-workflow-contracts.py --mode project"
```

### `[tool.diffrat.content_rules]`

Regex rules on **added** hunk lines. Shorthand or table form with optional
`paths`. See D-006 and this repo’s `pyproject.toml` for dogfood examples.
