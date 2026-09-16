# Reproduce the current paper

Use Python 3.12. Clone the repository and create a virtual environment:

```sh
git clone --depth 1 https://github.com/Farhad-Davaripour/sp_lense.git
cd sp_lense
python -m venv .venv
```

Activate `.venv\Scripts\activate` on Windows or `source .venv/bin/activate` on Linux. Install the package and paper dependencies:

```sh
python -m pip install -e . -r reproduce/requirements-paper.txt
python -O reproduce/run.py policy
python -O reproduce/run.py audit
python reproduce/run.py figures
python reproduce/run.py paper
```

These commands reconstruct the final policy decisions, verify the committed reporting data, and rebuild two charts and the paper. They do not load model weights or run new inference. Tables/figures report only the guarded policy and its unsteered reference. The source manifest binds every consumed data file and executed policy source.

## Artifact map

- `development/gated_chat_v1/policy_search/`: rule freeze, probes, final view outputs, runtime and hashes.
- `development/gated_chat_v1/`: cached unsteered/maximum-strength observations, detector outputs and their provenance, required by the policy audit.
- `reproduce/search_steering_rules.py`: the 160-policy training search.
- `reproduce/audit_steering_policy.py`: independent reconstruction of 544 final decisions.
- `paper/latest_results.py`: reported counts and scenario subgroups.
- `paper/build_figures.py`, `paper/build_paper.py`: current presentation.

Archived upstream files are dependencies, not separately reported scientific experiments. Do not delete or rewrite them to change a displayed result. Hashes establish integrity relative to the reviewed repository, not authenticity of arbitrary third-party files.

## Re-executing GPU work

The [GPU notebook](https://github.com/Farhad-Davaripour/sp_lense/blob/main/reproduce/colab_gated_chat.ipynb) and payload builders document the execution route. `python reproduce/build_gated_payload.py` builds the required frozen-feature payload; `python reproduce/build_policy_payload.py` builds the selected-policy payload. Use a fresh output directory and the exact checkpoint/runtime settings. Download and hash-check results before ending a temporary runtime. Only required inputs are transferred, not the complete repository.

The final experiment reuses detector features and selected GPU observations; reproducing all upstream feature extraction from raw text is a separate workflow. New inference is optional and may cost compute. The recorded T4 time must not be presented as live end-to-end latency.

Package committed public files with `python paper/package_release.py`. A source commit and content manifest are embedded. Uncommitted edits are not released; existing output requires explicit `--overwrite`. See [Contributing](Contributing) for test-suite ownership and environment details.
