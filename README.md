# Diffrat

**Diffrat** is a local **review triage** CLI. Point it at a git diff and it
tells you what to look at first — offline by default, with an optional LLM
layer only when you configure it.

Use it before opening a PR, or when reviewing a branch, to get a ranked file
list, Focus/Risk hints, and bounded hunks without leaving the terminal.

**Python 3.11+ · offline by default · [Published on PyPI](https://pypi.org/project/diffrat/) · JSON and scriptable review gates.**

## Setup

Requires Python 3.11+ and git on PATH.

```bash
pip install diffrat
diffrat --version
diffrat review --base main
```

`diffrat review` needs a **real diff**. On a clean `main` with no local changes,
`--base main` returns exit code `2` (`no changes on branch since main`) — that
is expected. Use a feature branch with commits, or use `diffrat review` for unstaged edits and `diffrat review --staged` for staged edits.

From source (development):

```bash
git clone https://github.com/szymoniwacz/diffrat.git
cd diffrat
pip install -e .
diffrat --version
```

For local tests, lint, typecheck, and `diffrat review --check`, install extras:

```bash
pip install -e ".[dev]"
```

External dogfood sessions: [`docs/feedback-checklist.md`](https://github.com/szymoniwacz/diffrat/blob/main/docs/feedback-checklist.md).

## Sample report

Actual output of Diffrat 1.1.2 on a disposable, synthetic Git repository with a small feature branch (no LLM configuration). The example adds non-negative input validation, a test, and related documentation.

```text
Review Report
=============

Git context
-----------
Branch: feature/validate-inputs
Base: main
Commits since base: 1
Recent commits:
  67eb075 Validate non-negative inputs

Summary
-------
Files changed: 3
Lines added: 8
Lines deleted: 0
Total lines changed: 8

Review quality
--------------
- Understand in seconds: ok
- One thing well: ok
- Safe to change in six months: warn (tests_touched)

Files
-----
source
  src/calc.py  [source]  risk=12  +2 -0
tests
  tests/test_calc.py  [tests]  risk=31  +5 -0
docs
  README.md  [docs]  risk=6  +1 -0

Review order
------------
1. tests/test_calc.py  [tests]  (+5 -0 lines)
2. src/calc.py  [source]  (+2 -0 lines)
3. README.md  [docs]  (+1 -0 lines)

Focus / Risk
------------
- [warn] [tests_touched] Tests touched — confirm coverage matches behavior changes
```

[Reproduce this sample](https://github.com/szymoniwacz/diffrat/blob/main/docs/cli-reference.md#reproduce-the-readme-sample). The report orders changed files for human review; it does not approve changes or replace the test suite. Use `--brief` to omit hunks, or omit `--brief` for the detailed report.

## Demo

Five-minute presenter runbook (install → real diff → `--brief` → `--fail-on`,
triage not auto-approve): [`docs/demo/runbook.md`](https://github.com/szymoniwacz/diffrat/blob/main/docs/demo/runbook.md).
Includes a labeled sample brief report under `docs/demo/`.

## Common commands

Run from inside a git repository:

```bash
# Unstaged changes (working tree vs index) — default
diffrat review

# Staged changes
diffrat review --staged

# Branch vs base (merge-base through HEAD; default base is main)
diffrat review --base main

# Two-dot range
diffrat review --range main..feature

# Structured JSON for scripting
diffrat review --base main --json

# Triage-first report (omit Changes / hunk payloads)
diffrat review --base main --brief
diffrat review --base main --brief --json

# Path-scoped local validators/tests for touched files
diffrat review --base main --check

diffrat review --help
```

`--json` writes a structured document to stdout (`schema_version` identifies the
format). When LLM analysis is enabled, JSON includes additive `llm_status` and
`llm_findings` on success or `llm_status` and `llm_error` on failure; all
`llm_*` keys are omitted when LLM is disabled.
Errors and empty-diff messages go to stderr with the same exit codes as the
text report.

`--brief` keeps Git context (when applicable), Summary, Files, Review order, and
Focus/Risk, but omits the text **Changes** section. With `--json`, `changes.files`
is empty while `changes.limits` remains. `--brief` works with `--staged`,
`--base`, and `--range`. It is mutually exclusive with `--hunks-for`.

## Status

**1.1.2** is the version documented here, published on PyPI as
[`diffrat`](https://pypi.org/project/diffrat/). **1.0.0** was the first product release:

- `diffrat review` with unstaged, `--staged`, `--base`, and `--range`; optional
  `--json` and `--brief` (triage without hunks)
- Bounded hunks, git context, file categories, deterministic Focus/Risk hints
- Optional `--check` for path-scoped local validators and tests
- Optional LLM analysis when `DIFFRAT_LLM_*` is set (ADR-0001 / D-005);
  heuristics-only remains the default without API keys

Phase 4 (CI bots / GitHub App) is deferred. See `.ai/project/roadmap.md`.

## Focus / Risk, categories, and ordering

Deterministic path, size, composition and content signals rank files and explain why they deserve attention. See the [scoring weights and hint contract](https://github.com/szymoniwacz/diffrat/blob/main/docs/cli-reference.md#focus--risk-categories-and-ordering).

## Review quality

Three review pillars surface understandability, scope and maintainability signals. See the [pillar definitions](https://github.com/szymoniwacz/diffrat/blob/main/docs/review-quality.md).

## Changes section (diff hunks)

By default the report includes bounded hunks (20 files, 100 lines per file); use `--brief` for triage only.

### Single-file deep diff (`--hunks-for`)

Inspect one file's hunks (up to 500 lines) without losing whole-diff signals. See [hunk contract](https://github.com/szymoniwacz/diffrat/blob/main/docs/cli-reference.md#changes-section-diff-hunks).

## Optional local checks (`--check`)

Run path-scoped validators and tests when tools are available. See [local checks and exit behavior](https://github.com/szymoniwacz/diffrat/blob/main/docs/cli-reference.md#optional-local-checks---check).

## Scriptable gate (`--fail-on`)

Return exit code 4 when any requested hint code is present. See [exit code contract](https://github.com/szymoniwacz/diffrat/blob/main/docs/cli-reference.md#scriptable-gate---fail-on).

## Configuration

Offline and deterministic by default. Per-repository TOML can configure checks and content rules; see [configuration reference](https://github.com/szymoniwacz/diffrat/blob/main/docs/cli-reference.md#configuration).

### Optional LLM analysis (Phase 3)

The optional LLM layer sends diff-scoped prompts to a configured OpenAI-compatible endpoint only when enabled. See [provider setup and JSON schema](https://github.com/szymoniwacz/diffrat/blob/main/docs/llm.md).

### `[tool.diffrat.checks]`

See [configured validators](https://github.com/szymoniwacz/diffrat/blob/main/docs/cli-reference.md#tooldiffratchecks).

### `[tool.diffrat.content_rules]`

See [repository-local content rules](https://github.com/szymoniwacz/diffrat/blob/main/docs/cli-reference.md#tooldiffratcontent_rules).

## Tests and quality

Local (same gates as CI on pull requests and `main`). CI runs that set on
**Python 3.11, 3.12, and 3.13**:

```bash
pytest
ruff format --check src tests
ruff check .
mypy .
bandit -r src/diffrat/checks.py src/diffrat/review_quality.py src/diffrat/scoring.py
```

## Architecture and context

- `.ai/project/product-context.md` — product identity and workflows
- `.ai/project/scope.md` — in-scope and deferred work
- `.ai/docs/architecture-direction.md` — CLI component boundaries

## How this project is built

Developed with a documentation-first AI delivery workflow. That system is
private and not part of the installable CLI — Setup above is enough to run
`diffrat`. Maintainer setup: [`docs/ai-workflow-setup.md`](https://github.com/szymoniwacz/diffrat/blob/main/docs/ai-workflow-setup.md).

## Limitations

- No CI integration or GitHub App (Phase 4 deferred)
- LLM analysis needs explicit env configuration; non-OpenAI-shaped APIs need a
  compatibility layer or future adapter (ADR-0001)
- The CLI provides heuristic review signals, not automatic approval or a security certification

## License

MIT — see [`LICENSE`](https://github.com/szymoniwacz/diffrat/blob/main/LICENSE).

## Contact and contributions

Maintained by Szymon Iwacz. Contributions via pull request; see the [repository guidelines](https://github.com/szymoniwacz/diffrat/blob/main/AGENTS.md).
