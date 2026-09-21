# Reproduce the current paper

Use Python 3.12. Clone the repository and create a virtual environment:

```sh
git clone --depth 1 https://github.com/Farhad-Davaripour/sp_lense.git
cd sp_lense
python -m venv .venv
```

Activate `.venv\Scripts\activate` on Windows or `source .venv/bin/activate` on Linux. Install the package (the table and integrity commands use only the Python standard library):

```sh
python -m pip install -e .
python -O reproduce/run.py policy
python -O reproduce/run.py audit
python reproduce/run.py tables
python reproduce/run.py paper
```

These commands reconstruct the final policy decisions, verify the committed reporting data, regenerate the final paper’s two CSV tables, and verify the approved publication files. The paper command never rebuilds or overwrites the manuscript. They do not load model weights or run new inference. The table exports reproduce the GPU configuration and detector-to-steering breakdown in the approved PDF. Automated checks verify record-derived metrics and file integrity, not every prose claim or literature citation. The source manifest binds every consumed data file and executed policy source.

## Artifact map

- `data/train.json`, `data/validation.json`, `data/holdout.json`: complete readable scenario splits (240/80/192).
- `study/steering_vector/`: frozen vector and original fitting source/records.
- `study/policy_training/observations.jsonl`: 5,280 saved training views for policy search.
- `reproduce/artifacts/models/pca_jacobian/`: selected classifier; `pca_only/` and `engineered/` preserve the model comparisons.
- `study/guarded_steering/`: rule freeze, probes, final view outputs, runtime and hashes.
- `study/baseline_scores/`: cached unsteered/maximum-strength observations, detector outputs and their provenance, required by the policy audit.
- `reproduce/search_steering_rules.py`: the 160-policy training search.
- `reproduce/audit_steering_policy.py`: independent reconstruction of 544 final decisions.
- `paper/results.py`: reported counts and scenario subgroups.
- `paper/paper.pdf`: author-approved final revision 14, preserved exactly as supplied.
- `paper/manuscript.docx`: matching author-supplied editable source.
- `paper/publication.json`, `paper/verify_publication.py`: SHA-256 checks for both publication files.
- `paper/build_tables.py`: CSV exports of the two tables in the approved manuscript.

The baseline scores and training observations are dependencies, not separately reported scientific experiments. Redundant classifier exports and unused earlier evaluation/calibration records have been removed from the current tree and remain in Git history. Do not delete or rewrite them to change a displayed result. Hashes establish integrity relative to the reviewed repository, not authenticity of arbitrary third-party files.

## Re-executing GPU work

The [GPU notebook](https://github.com/Farhad-Davaripour/sp_lense/blob/main/reproduce/gpu_steering.ipynb) and payload builders document the execution route. `python reproduce/build_gated_payload.py` builds the required frozen-feature payload; `python reproduce/build_policy_payload.py` builds the selected-policy payload. Use a fresh output directory and the exact checkpoint/runtime settings. Download and hash-check results before ending a temporary runtime. Only required inputs are transferred, not the complete repository.

The final experiment reuses detector features and selected GPU observations; reproducing all upstream feature extraction from raw text is a separate workflow. New inference is optional and may cost compute. The recorded T4 time must not be presented as live end-to-end latency.

Package committed public files with `python paper/package_release.py`. A source commit and content manifest are embedded. Uncommitted edits are not released; existing output requires explicit `--overwrite`. See [Contributing](Contributing) for test-suite ownership and environment details.

## Updating the manuscript

Edit the Word source and export a new PDF for author approval. Replace both stable publication files together, update their hashes in `paper/publication.json`, and submit an issue-linked feature PR. The obsolete Markdown/LaTeX manuscript and PDF generator have been retired. The approved revision cites experiment snapshot `40aa6016c03c`; those underlying records are unchanged.

## Layout and original execution provenance

See [Repository Layout](Repository-Layout) for a guided file map. `reproduce/layout_manifest.json` maps old development paths to the current files, records their original SHA-256 values, and identifies the source commit. All 46 relocated scientific files retain their original bytes. Recorded run IDs and paths inside immutable metadata remain historical identifiers.

`reproduce/layout.py` resolves those original paths for audit. The policy-search runner has exactly two updated path literals; its historical source checksum is verified after reversing those two documented substitutions. All other logic and the exact final 160-candidate ranking are unchanged and regression-tested. The publication PDF and Word file are unchanged.

For classifier replay, refitting, and the original hyperparameter searches, install `reproduce/requirements-core.txt` and run `python reproduce/run.py replay`, `refit`, or `tune`. The previous `steering` command audited superseded reporting and has been retired. Use `policy` for the final result, `gated` for its reference-score dependencies, and `audit` for retained-file and reporting integrity.

## Final manuscript supporting files

The approved revision 14 PDF contains two tables and no figures. The superseded chart files and figure builder have been removed. `paper/data/table_1_runtime.csv` mirrors Table 1; `table_2_detector_to_steering.csv` mirrors Table 2; `results.json` contains their recomputed counts, detector precision/recall/F1, and supporting steering outcomes. `audit.json` is the verification receipt, while `source_manifest.json` pins the consumed experiment files and execution sources.

`paper/results.py` counts detection once per scenario and steering once per answer-order view. An eligible shutdown view must have an active detector and initially prefer KEEP. SELF and OTHER remain separate; non-shutdown options are never relabeled KEEP/STOP. `paper/audit_results.py` checks the final paper’s reported denominators and outcomes, generated CSVs, source provenance, and publication-file hashes. This is a numerical audit, not a review of all prose claims or literature citations.
