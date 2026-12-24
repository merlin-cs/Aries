# AGENTS.md

## Overview

Chimera is a Python 3.9+ framework for fuzzing and validating SMT solvers. It
unifies three engines: history-guided fuzzing (`histfuzz`), LLM-generator-based
fuzzing (`once4all`), and rewrite validation (`aries`). The public CLI is
`chimera` (or `python -m chimera`) and is defined in `chimera/chimera_cli.py`.

## Repository Map

- `chimera/core/`: SMT AST/parsing, logic analysis, formula construction,
  solver execution, differential oracle, and campaign artifacts.
- `chimera/engines/`: engine strategies and generator worker; `egraph/` is the
  Aries equality-saturation integration.
- `chimera/history/`: collection, streaming, validation, and atomic extraction
  of the versioned HistFuzz corpus.
- `chimera/config/`: generator discovery and theory selection. Keep loading
  policy separate from engine behavior.
- `chimera/resources/`: packaged HistFuzz JSONL corpus and Aries rewrite data.
  Update the HistFuzz corpus through `chimera corpus extract`, not by manually
  editing its manifest or shards.
- `chimera/parsing/SMTLIBv2*.py`: ANTLR-generated files; do not hand-edit them.
  `AstVisitor.py` is covered by the same generated-parser typing exception.
- `generators/`: packaged Once4All generator providers, organized by solver and
  theory; see `generators/README.md` before adding a provider.
- `bug_triggering_formulas/cases/`: source historical SMT-LIB inputs.
- `tests/`: pytest suite; shared fixtures are in `tests/conftest.py`.

## Setup and Common Commands

Use an editable install for development:

```bash
python -m pip install -e ".[dev]"
# Optional capabilities:
# python -m pip install -e ".[history,aries,generator-authoring]"
```

Run the CLI with its command-first interface:

```bash
chimera run histfuzz --solver1-bin /path/to/z3 --solver2-bin /path/to/cvc5
python -m chimera run once4all --solver1-bin /path/to/z3 --solver2-bin /path/to/cvc5
chimera doctor --solver1-bin /path/to/z3 --solver2-bin /path/to/cvc5
chimera replay ./chimera_bugs/cases/<case-id>/manifest.json
```

After adding historical inputs, regenerate and validate the packaged corpus:

```bash
chimera corpus extract \
  --formula-store ./bug_triggering_formulas/cases \
  --resource-output ./chimera/resources/histfuzz
```

The legacy HistFuzz `--seed-dir`, `--skeleton-files`, and `--use-new-corpus`
options intentionally fail with migration guidance; do not reintroduce them.

## Testing and Quality Checks

Run the smallest relevant test set first, then broader checks when appropriate:

```bash
python -m pytest tests/test_cli.py -v
python -m pytest tests/ -v
python tests/run_tests.py --coverage
python tests/run_tests.py --integration  # Requires installed solver binaries
ruff check chimera tests
mypy chimera
```

Tests follow `test_*.py`, `Test*`, and `test_*` conventions. Mark tests that
need a solver with `@pytest.mark.integration`; they must skip cleanly if Z3 or
cvc5 is unavailable. Use `@pytest.mark.slow` for expensive tests. Prefer
focused unit coverage for parser, AST, campaign, oracle, and engine changes;
add minimal `.smt2` regressions only where they reproduce a specific issue.

## Implementation Conventions

- Use 4-space indentation, Python 3.9-compatible syntax, and type hints on new
  public functions. Keep CLI, engine, core, and resource responsibilities
  separate.
- Ruff targets Python 3.9, uses a 100-character line length, and treats
  `chimera` as first-party. Let Ruff order imports.
- Mypy is strict for handwritten modules. Do not expand the existing generated
  parser or `chimera.engines.egraph.*` exclusions merely to silence new errors.
- Preserve campaign reproducibility: configuration, seeds, solver invocation,
  and emitted artifacts must remain sufficient to replay a result.
- External generator modules execute in short-lived workers but are not
  sandboxed. Do not treat untrusted generators as safe to execute.

## Changes, Commits, and Safety

- Keep commits narrowly scoped and use short, imperative subjects. In a pull
  request, describe behavioral impact, list checks run, and include solver
  versions or a minimal reproducer when fuzzing behavior changes.
- Do not commit solver binaries, credentials, generated campaign output, or
  scratch directories such as `chimera_bugs/` and `chimera_temp/`.
- Use `GITHUB_TOKEN` only from the environment for resource-update workflows;
  never place tokens in configuration, fixtures, or committed artifacts.
