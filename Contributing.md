# Contributing

Use Python 3.12 in a virtual environment, from the repository root. Install the package rather than adding scripts to `PYTHONPATH`.

| Work | Install | Verification |
| --- | --- | --- |
| Lightweight development | `python -m pip install -e ".[dev]"` | `python -m pytest -q --suite light` |
| Synthetic tensor tests | Add `-r requirements-research-tests.txt` | `python -m pytest -q --suite research` |
| Classifier reproduction | Add `-r reproduce/requirements-core.txt` | `python -m pytest -q --suite reproduction` and `python reproduce/run.py replay` |
| Paper generation | Add `-r reproduce/requirements-paper.txt` | `python reproduce/run.py figures`, `audit`, and `paper` |
| Native model experiments | Add `-r requirements-research.txt` | Separate explicit model runs; never part of lightweight CI |

The requirement files above are the environment contracts. Core installation has no tensor dependencies. The research extra is a convenience dependency range; exact native reproduction uses the recorded pins. Do not install a moving library branch to reproduce results.

## Changes and checks

1. Implement reusable code in `src/sp_lense/`. Keep frozen replay independent of new feature strategies.
2. Add synthetic tests in `tests/unit/` (standard library only) or `tests/reproduction/` (numerical dependencies). Existing tensor tests are listed in `tests/suites.json`.
3. Run the affected suite and `python -m ruff check src reproduce paper tests/conftest.py tests/unit tests/reproduction`.
4. For replay changes, also run `python -O reproduce/run.py verify` and `python -O reproduce/run.py replay`. Corrupt-input checks must fail with a nonzero exit status even under optimization.
5. Describe the behavior change and actual validation in the pull request. Do not claim new performance without a separately recorded experiment.

CI runs lightweight, synthetic tensor, and reproduction jobs separately. It does not load language-model weights. Tests import the installed package; internal runner scripts are outside the public test boundary.

## Repository boundary

`src/` holds maintained reusable components; `reproduce/` holds supported replay and immutable classifier artifacts; `paper/` holds the manuscript, figures, and traceable numerical sources. The retained `development/` files are final study evidence and original experiment sources, not general contribution entry points. The Qwen3.5-0.8B example configuration is for new experiments and is not a replacement for the paper's frozen protocol.

Internal coordination, accounts, caches, dashboards, exploratory runs, and superseded copies stay ignored locally. Final model variants and Legacy/Simplified conditions are distinct scientific comparisons. Never regenerate frozen evidence in place. Use a new ignored output directory for new experiments.
