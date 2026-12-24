# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Chimera is a production-grade SMT solver fuzzing framework that unifies three research publications:

1. **Once4All** (ASPLOS 2026) — LLM-synthesized formula generators
2. **Aries** (OOPSLA 2025) — Mimetic mutation + equality saturation rewrites
3. **HistFuzz** (ICSE 2023) — Skeleton enumeration with historical bug-triggering seeds

The framework performs differential testing: it generates SMT-LIB formulas and runs them through two solvers, detecting discrepancies (soundness bugs, crashes, invalid models).

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt
pip install -e .  # Install as package

# Run HistFuzz (history-based fuzzing)
chimera --mode histfuzz \
  --solver1-bin /path/to/z3 \
  --solver2-bin /path/to/cvc5 \
  --seed-dir ./bug_triggering_formulas/cases

# Run Once4All (LLM-generator based)
chimera --mode once4all \
  --solver1-bin /path/to/z3 \
  --solver2-bin /path/to/cvc5 \
  --generator-dir ./generators

# Run Aries (rewrite-based)
chimera --mode aries \
  --solver1-bin /path/to/z3 \
  --solver2-bin /path/to/cvc5 \
  --seed-dir ./bug_triggering_formulas/cases \
  --rules-csv ./chimera/resources/RewriteRule.csv

# Update HistFuzz resource corpus (collect from GitHub + extract)
chimera --mode update-resources \
  --github-token $GITHUB_TOKEN \
  --formula-store ./bug_triggering_formulas \
  --resource-output ./chimera/resources

# Only extract corpus from existing formulas (no GitHub collection)
chimera --mode update-resources \
  --skip-collection \
  --formula-store ./bug_triggering_formulas \
  --resource-output ./chimera/resources
```

## Development Commands

```bash
# Run all unit tests
python -m pytest tests/ -v

# Run specific test file
python -m pytest tests/test_core_fuzzer.py -v

# Run with coverage
python tests/run_tests.py --coverage

# Run integration tests (requires z3 and cvc5 installed)
python tests/run_tests.py --integration

# Lint and type check
ruff check chimera/
mypy chimera/

# Run a single fuzzing iteration (for debugging)
python -m chimera.chimera_cli --mode histfuzz --solver1-bin $(which z3) --solver2-bin $(which cvc5) --seed-dir ./bug_triggering_formulas/cases --iterations 1 -v
```

## Architecture

```
chimera/
├── chimera_cli.py           # CLI entry point, argument parsing
├── core/
│   ├── solver_manager.py    # SolverConfig, run_solver() with timeout handling
│   ├── differential_oracle.py  # Bug classification (soundness, crash, invalid model)
│   ├── smt_parser.py        # SMT-LIB2 parser (ANTLR4-based)
│   ├── smt_ast.py           # Script, Term, Assert AST nodes + skeleton extraction
│   ├── logic_analyzer.py    # SMT-LIB logic compatibility checking
│   ├── formula_builder.py   # SMT-LIB script construction utilities
│   ├── types.py             # SMT type constants
│   └── timeout.py           # Timeout utilities
├── engines/
│   ├── base.py              # FuzzingStrategy abstract base class
│   ├── histfuzz_engine.py   # HistFuzz: skeleton + building block enumeration
│   ├── once4all_engine.py   # Once4All: LLM-generator orchestration
│   ├── aries_engine.py      # Aries: mimetic mutation + equality saturation
│   └── egraph/              # Equality saturation (snake_egg integration)
├── history/
│   ├── corpus.py            # Logic-classified skeleton/building-block storage
│   ├── extractor.py         # Logic-aware extraction from .smt2 files
│   ├── extract.py           # CLI for extraction
│   ├── collector.py         # GitHub issue scraping + corpus extraction pipeline
│   └── __main__.py          # python -m chimera.history
├── config/
│   ├── generator_config.py  # Generator configuration
│   ├── generator_loader.py  # LLM generator loading
│   └── theory_selection.py  # Solver-compatible theory selection
├── utils/
│   └── (file_handlers, smt_handlers)  # Utility functions
├── parsing/                  # ANTLR4-generated parser (SMTLIBv2*)
└── resources/                # RewriteRule.csv and config files

generators/                   # LLM-synthesized formula generators (Once4All)
    ├── ints_generator.py
    ├── fixedsizebitvectors_generator.py
    ├── strings_generator.py
    └── ...
```

### Core Flow

1. **FuzzingStrategy.generate()** → produces SMT-LIB formula string
2. **run_solver()** → invokes each solver with strict timeout, classifies outcome
3. **compare()** → differential oracle detects bugs between solver results
4. **save_bug()** → writes bug artifacts to `./chimera_bugs/<kind>/<index>/`

### Fuzzing Strategies

| Mode | Engine | Generation Method |
|------|--------|-------------------|
| `histfuzz` | HistFuzzStrategy | Fill skeleton holes with type-compatible building blocks from historical bugs |
| `once4all` | Once4AllStrategy | Invoke LLM-synthesized generators; optional skeleton extraction for diversity |
| `aries` | AriesStrategy | Parse seed → mimetic mutation (CSV rules) → equality saturation (snake_egg) |

### Bug Detection Categories

- **SOUNDNESS** — sat vs unsat mismatch (most critical)
- **CRASH** — segfault, assertion violation, non-zero exit
- **INVALID_MODEL** — solver's own model validation failed
- **PERFORMANCE** — one solver much slower than the other (off by default)

## Key Modules

### `chimera/core/solver_manager.py`

Safe subprocess wrapper for solver execution:
- Creates process groups for clean timeout termination
- Classifies outcomes: SAT, UNSAT, UNKNOWN, TIMEOUT, CRASH, SEGFAULT, PARSE_ERROR
- Default args for Z3 (`model_validate=true`, `-T:timeout`) and cvc5 (`--check-models`, `--strings-exp`)

### `chimera/core/smt_ast.py`

AST representation and skeleton extraction:
- `Script` — full SMT-LIB script (set-logic, declarations, asserts, check-sat)
- `Term` — expression tree with type tracking
- `SkeletonExtractor` — replaces atomic subterms with `HOLE` placeholders
- `HoleCollector` — finds holes for filling

### `chimera/engines/base.py`

Abstract `FuzzingStrategy` class:
- Subclasses implement `name` and `generate()`
- Base class provides `run_iteration()` and `run_campaign()`
- Tracks `FuzzStats` (iterations, formulas, bugs, crashes, etc.)

### `chimera/history/extractor.py`

Logic-aware corpus extraction:
- Parses `.smt2` files, extracts skeletons and building blocks
- Infers SMT-LIB logic from formula structure (QF_LIA, AUFBV, etc.)
- Preserves variable/function declarations for each extracted item

### `chimera/history/collector.py`

Unified resource update pipeline (used by `--mode update-resources`):
- Collects bug-triggering formulas from solver GitHub issue trackers (Z3, cvc5, Yices2, OpenSMT)
- Standardises formulas using the SMT parser and classifies them by logic
- Extracts the full HistFuzz corpus (skeletons + building blocks)
- Can be run with `--skip-collection` to only extract from existing files

## Testing

Unit tests use `pytest` with fixtures in `tests/conftest.py`:

```python
# Example test pattern
class TestMyFeature:
    def test_basic_functionality(self, temp_dir):
        result = function_under_test("input")
        assert result == "expected"
```

Integration tests require actual solvers installed (`which z3`, `which cvc5`).

## Environment Variables

| Variable | Description |
|----------|-------------|
| `GITHUB_TOKEN` | For bug collection from solver issue trackers |

## Key Resource Locations

| Resource | Path |
|----------|------|
| Historical bug formulas | `bug_triggering_formulas/cases/` |
| Formula generators (Once4All) | `generators/` |
| Rewrite rules (Aries) | `chimera/resources/RewriteRule.csv` |
| Operator configs (Aries) | `chimera/resources/rewrite_config/` |

## Notes

- The project uses a single `chimera/` package structure. Legacy `src/` has been removed.
- Generated formulas are written to temp files, deleted unless a bug is found
- ANTLR4 parser files (`chimera/parsing/SMTLIBv2*.py`) are auto-generated — do not edit
