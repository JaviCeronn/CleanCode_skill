# Quality Tooling

Principles are enforced cheaply and consistently by automation. Style and many smells should
be caught by tools, not humans, so reviews focus on design and correctness. Everything here
is configured in a single `pyproject.toml` and run automatically via `pre-commit` and CI.

**Contents**
1. [The toolchain at a glance](#the-toolchain-at-a-glance)
2. [Formatter — black / ruff format](#formatter)
3. [Linter — ruff](#linter--ruff)
4. [Type checker — mypy](#type-checker--mypy)
5. [Tests — pytest](#tests--pytest)
6. [Security & complexity](#security--complexity)
7. [pyproject.toml (ready to paste)](#pyprojecttoml-ready-to-paste)
8. [pre-commit (ready to paste)](#pre-commit-ready-to-paste)
9. [CI](#ci)

---

## The toolchain at a glance

| Concern | Tool | One-liner |
|---------|------|-----------|
| Formatting | **black** or `ruff format` | Deterministic style; ends all style debates. |
| Linting / imports | **ruff** | Extremely fast; replaces flake8 + isort + pyupgrade + many plugins. |
| Type checking | **mypy** (or **pyright**) | Catches type errors before runtime. |
| Tests | **pytest** (+ `pytest-cov`) | Tests and coverage. |
| Property tests | **hypothesis** | Generates edge cases automatically. |
| Security | **bandit**, **pip-audit** | Insecure code patterns; vulnerable dependencies. |
| Complexity | **radon**, ruff `C901` | Flags over-complex functions. |
| Automation | **pre-commit** | Runs all of the above on every commit. |
| Packaging/env | **uv** or **poetry** | Fast installs; locked, reproducible environments. |

> Modern default: **ruff** (lint + format) + **mypy** + **pytest** + **pre-commit**. Ruff
> alone subsumes most legacy linters, so a typical 2024+ setup is just ruff + mypy.

---

## Formatter

```bash
ruff format .          # or: black .
```
A formatter removes style from code review entirely — there is one canonical layout and the
tool applies it. Never hand-format; never argue about it.

## Linter — ruff

```bash
ruff check .           # report issues
ruff check --fix .     # auto-fix the safe ones (imports, unused vars, modern syntax)
```
Ruff bundles hundreds of rules from flake8, isort, pyupgrade, pep8-naming, bugbear, comprehensions,
and more — fast enough to run on every save. Select rule families in config (below).

## Type checker — mypy

```bash
mypy src/
```
Static typing catches whole classes of bugs (wrong argument types, `None` handling, attribute
typos) before you run anything, and makes type hints trustworthy. Start lenient, then ratchet
strictness up per module. `pyright` is a fast alternative (and powers Pylance in VS Code).

## Tests — pytest

```bash
pytest                         # run tests
pytest --cov=src --cov-report=term-missing    # with coverage
```
Use small fixtures, `parametrize` for table-driven cases, and keep tests fast and
deterministic. See [ml-code-quality.md](ml-code-quality.md#8-testing-ml-code) for *what* to
test in ML code. Treat coverage as a guide, not a target — 100% of trivial getters proves
little; cover the logic that can break.

## Security & complexity

```bash
bandit -r src/         # insecure patterns (eval, hardcoded secrets, unsafe yaml.load, ...)
pip-audit              # known CVEs in your dependencies
radon cc src/ -s       # cyclomatic complexity per function
```
High complexity (`ruff` rule `C901`, `radon` grade D+) is a refactor signal: the function
likely does more than one thing.

---

## pyproject.toml (ready to paste)

```toml
[project]
name = "your-project"
version = "0.1.0"
requires-python = ">=3.11"

# ---------------------------------------------------------------- Ruff (lint + format)
[tool.ruff]
line-length = 100
target-version = "py311"
src = ["src", "tests"]

[tool.ruff.lint]
select = [
    "E", "W",   # pycodestyle
    "F",        # pyflakes
    "I",        # isort (import ordering)
    "N",        # pep8-naming
    "UP",       # pyupgrade (modern syntax)
    "B",        # flake8-bugbear (likely bugs)
    "C4",       # flake8-comprehensions
    "SIM",      # flake8-simplify
    "C90",      # mccabe complexity
    "RUF",      # ruff-specific rules
]
ignore = ["E501"]            # line length handled by the formatter

[tool.ruff.lint.mccabe]
max-complexity = 10

[tool.ruff.format]
docstring-code-format = true

# ---------------------------------------------------------------- mypy (typing)
[tool.mypy]
python_version = "3.11"
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true
no_implicit_optional = true
warn_redundant_casts = true
# Third-party libs without stubs: silence per-module rather than globally.
[[tool.mypy.overrides]]
module = ["sklearn.*", "pandas.*", "torch.*"]
ignore_missing_imports = true

# ---------------------------------------------------------------- pytest
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-q --strict-markers"

# ---------------------------------------------------------------- coverage
[tool.coverage.report]
show_missing = true
skip_covered = true
```

---

## pre-commit (ready to paste)

`pre-commit` runs the checks automatically before each commit, so bad code never lands.

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.6.9
    hooks:
      - id: ruff            # lint
        args: [--fix]
      - id: ruff-format     # format

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.11.2
    hooks:
      - id: mypy
        additional_dependencies: [types-PyYAML]

  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files          # block accidental data/model commits
      - id: detect-private-key

  # For notebooks: strip outputs so diffs stay clean (see ml-code-quality.md).
  - repo: https://github.com/kynan/nbstripout
    rev: 0.7.1
    hooks:
      - id: nbstripout
```

Set it up once:
```bash
pip install pre-commit
pre-commit install                 # enable the git hook
pre-commit run --all-files         # run on the whole repo the first time
```
*(Pin `rev:` to the latest released versions when you set this up.)*

---

## CI

Run the same checks in CI so they're enforced for everyone, not just locally:

```yaml
# .github/workflows/quality.yml
name: quality
on: [push, pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v3        # or actions/setup-python
        with: { python-version: "3.11" }
      - run: uv pip install --system -e ".[dev]"
      - run: ruff check .
      - run: ruff format --check .
      - run: mypy src/
      - run: pytest --cov=src
```

> The payoff: style and many smells are caught automatically, every commit is consistent, and
> human review can concentrate on what tools can't judge — design, correctness, and clarity.
