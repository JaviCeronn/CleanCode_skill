# Code Quality Skill (Clean Code for Python & ML/MLOps)

A [Claude Code](https://docs.claude.com/en/docs/claude-code) **skill** that makes Claude apply
Clean Code and code-quality best practices when writing, refactoring, or reviewing Python —
with a Machine Learning / MLOps slant.


## What's inside

| File | Purpose |
|------|---------|
| [SKILL.md](SKILL.md) | Entry point: when to use it, how to apply it, golden-rule cheat sheet, and a full **code-review checklist**. Claude reads this first. |
| [references/solid.md](references/solid.md) | The five **SOLID** principles with Python before/after — including the **LSP** and **ISP** examples the source slides leave out. |
| [references/clean-code.md](references/clean-code.md) | 16 **Clean Code** rules with smell → fix examples (single-purpose functions, naming, few args, no flags, no side effects, polymorphism over conditionals, DRY/KISS/YAGNI, guard clauses, magic numbers, error handling, Python gotchas…). |
| [references/design-patterns.md](references/design-patterns.md) | **Factory, Strategy, Adapter, Dependency Injection, Template Method, Builder, Singleton** — and when *not* to use a pattern. |
| [references/ml-code-quality.md](references/ml-code-quality.md) | **ML/MLOps-specific** quality: separation of concerns, **no data leakage**, reproducibility, configuration management, logging & experiment tracking, data validation, efficiency, testing ML code, notebooks vs. production. |
| [references/tooling.md](references/tooling.md) | **ruff, black, mypy, pytest, pre-commit, bandit** — with a ready-to-paste `pyproject.toml`, `.pre-commit-config.yaml`, and CI workflow. |

The skill uses **progressive disclosure**: `SKILL.md` is concise; the detailed `references/`
files are pulled in only when depth is needed.

## How to use it

### As a Claude Code skill
Copy this folder into a skills location and invoke it:

```bash
# Personal (all your projects):
cp -r CleanCode_skill ~/.claude/skills/code-quality

# Or per-project (committed with the repo):
cp -r CleanCode_skill <your-project>/.claude/skills/code-quality
```

Claude auto-loads the skill when a task matches its description (writing/refactoring/reviewing
Python or ML code, questions about SOLID/clean code/patterns/quality tooling). You can also
trigger it explicitly:

```
/code-quality review this module
```

> The folder you install into becomes the skill name. The frontmatter `name:` is
> `code-quality`; installing as `~/.claude/skills/code-quality` keeps them aligned.

### As a plain reference
The Markdown files stand alone — read them directly as a Clean Code / code-quality handbook,
or paste a single reference file into any chat as context for a review.

## Scope

- **Language:** English.
- **Focus:** Python, with Machine Learning / MLOps examples (scikit-learn, pandas, numpy,
  PyTorch). The principles are general; the examples are ML-flavoured.

## Sources & further reading

- Robert C. Martin — *Clean Code* and *Agile Software Development: Principles, Patterns, and Practices* (SOLID).
- Gamma, Helm, Johnson, Vlissides — *Design Patterns* (GoF).
- [refactoring.guru](https://refactoring.guru/) — patterns & refactoring catalogue.
- [PEP 8](https://peps.python.org/pep-0008/) · [PEP 20 — Zen of Python](https://peps.python.org/pep-0020/).
- scikit-learn `Pipeline` / `ColumnTransformer`; Ruff, mypy, pytest, pre-commit docs.


