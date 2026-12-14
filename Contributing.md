# Contributing to SP Lense

[Wiki home](https://github.com/Farhad-Davaripour/sp_lense/wiki/Home) · [Contribution guide](https://github.com/Farhad-Davaripour/sp_lense/blob/main/CONTRIBUTING.md) · [Security](https://github.com/Farhad-Davaripour/sp_lense/blob/main/SECURITY.md)

Choose the branch that owns the work. The [study index](https://github.com/Farhad-Davaripour/sp_lense#readme) identifies the numbered branches. Use `main` for navigation and repository-wide guidance. Changes to a paper, simulator, protocol or result belong on that study’s branch.

1. Open an issue describing the change. Create a short-lived `fd/<issue-number>_<description>` branch from the intended target.
2. Keep inputs, output records and paper versions traceable. Preserve earlier tags and frozen evidence. Keep credentials, private traces and model weights out of Git.
3. Run the target study’s checks and open a pull request to that same branch. Include the validation results and identify any checks that need private artifacts.
4. After review, squash-merge and verify the result. Remove the remote feature branch only when its tip still matches the merged PR and it has no other active work, open PR or dependent worktree.

## Branch protection

The [main rules](https://github.com/Farhad-Davaripour/sp_lense/rules/23782751) and [study rules](https://github.com/Farhad-Davaripour/sp_lense/rules/29493424) cover `main` and the five numbered study branches. They block deletion and force pushes, require a pull request, require a code-owner approval and dismiss stale approvals. Review conversations must be resolved. The repository owner has a pull-request-only exception.

## Study 01 development checks

The original development workflow below is specific to [Study 01](https://github.com/Farhad-Davaripour/sp_lense/tree/9c598d965be2e0e131f4f8d017be50f17e7162d9). It uses Python 3.12. The other studies document their own dependencies and tests.

```sh
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux: source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
python -m pytest -q
python -m ruff check src tests
python -m ruff format --check src tests
```

Bare pytest runs **light** tests. Put new tests in `tests/unit/` (no tensor
packages), `tests/reproduction/` (NumPy/XGBoost).
Tests outside these directories fail collection. `--suite all` requires all test dependencies.

- Reproduction: install `reproduce/requirements-core.txt`; run `pytest --suite reproduction`,
  then `python -m sp_lense.reproduction verify` and `python -m sp_lense.reproduction replay`.
- Paper: no additional dependencies; run `python -m sp_lense.reproduction tables`,
  `audit`, and `paper`.
- Security: install `bandit pip-audit`; run `bandit -r src -ll` and `pip-audit`.

Maintain reusable code in the reproduction, steering, and reporting packages
under `src/sp_lense/`. Saved replay inputs stay in `reproduce/`. New modules, configs, docs and
tests must be visible to Git without force-add. Keep longer guidance in the wiki.

For cached policy checks and the correspondence between manuscript tables and source files, see [Reproduction](https://github.com/Farhad-Davaripour/sp_lense/wiki/Reproduction).
