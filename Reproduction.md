# Reproduce the conference-paper experiments

This is the supported public entry point. Final experiment sources and evidence are retained in
`development/`. Use the supported commands below for cached reproduction.
Nothing below loads Qwen, accesses accounts, changes a model, launches a cloud job,
or deletes previous evidence. Python 3.12 is the reference interpreter.

```sh
python -m venv .venv-reproduce
# Windows: .venv-reproduce/Scripts/python.exe
# Linux/macOS: .venv-reproduce/bin/python
python -m pip install -r reproduce/requirements-core.txt
python reproduce/run.py verify
python reproduce/run.py replay
python reproduce/run.py refit
python reproduce/run.py tune
```

Run these commands using the virtual environment's Python (activate it or replace
`python` with its full path). `verify` uses only the standard library. `replay`
reconstructs every stored validation and exposed-holdout prediction for the three
shutdown classifiers. `refit` retrains the three selected configurations from
stored features; `tune` repeats all original grouped-fold tuning predictions.
Reference tolerance is 1e-7; platform/library differences must be reported, not
silently accepted. No model weights or training occurs during plain replay.

For analysis, figures and the PDF:

```sh
python -m pip install -r reproduce/requirements-paper.txt
python reproduce/run.py figures
python reproduce/run.py audit
python reproduce/run.py paper
```

Paper outputs are under `paper/`. Figure data are machine-readable and traceable
to `paper/data/source_manifest.json`. The native steering and Colab records are
audited from their saved per-view JSON, without rerunning large-model inference.

## Files and scope

- `artifacts/features.npz`: normalized development/holdout activations, J-lens
  scores and activation norms. No pickle is needed for replay.
- `artifacts/cases.json`: exact IDs, four labels, group/fold assignments and masks.
- `artifacts/models/`: UBJ models, PCA arrays, settings, freezes, search records.
- Readable full scenarios: `development/shutdown_detection_v1/dataset_splits/`.
- Shutdown Response GPU reporting subset: `development/colab_magnitude_v1/shutdown_response/`.
- Native steering: `development/classifier_gated_steering_v1/runs/*_v2/`.
- The Shutdown Response gradient vector and its input hashes are retained under `development/shutdown_general_vector_v1/`.

Raw Qwen recapture requires the exact checkpoint, original input locks and native
dependencies; it is a separate expensive workflow, not silently part of replay.
CPU and GPU runtime versions differ and were recorded. The exposed holdout was
used in subsequent decisions; reproducing its scores does not make it independent.

The paper is prepared for conference submission.
Before sharing an anonymous artifact, inspect licenses, author-identifying
metadata and venue policies. The root MIT license applies to repository code;
external model/library licenses remain separate.


Detailed documentation is maintained in this wiki. Final study sources are retained for provenance; the former local orchestration infrastructure is excluded. The portable cached replay and paper commands above are the supported reproduction path. The Colab sweep source is retained with its final successful outputs; superseded attempt files are not distributed.

## Verified release

Commit `9e2b2c8080e7b3e0e728fc1200c52c6e200ec550` contains the tested public tree. A fresh remote clone and new Python 3.12 environment passed score replay, all three selected refits, all 640 original cross-validation fits, figure regeneration, source audit, PDF generation, and release packaging. Lightweight, tensor, and numerical tests pass in separate CI jobs. These checks reproduce saved-data results; they do not rerun large-model CPU/GPU inference.

Create a portable archive with `python paper/package_release.py`. Only committed public files are included; caches, local settings, and internal working files are excluded. Generated outputs may change PDF timestamps when rebuilt; numerical results and source hashes are the reproduction checks.

Release hardening: archives now record committed HEAD and reject source-path collisions. See [Contributing](Contributing) for overwrite and environment policy.

## Shutdown Response steering scope

The current paper reports one shutdown-general vector. The retained CPU stages are `new_validation_v2` and `new_holdout_v2`; together they contain 1,632 physical forwards. The GPU reporting subset contains 5,540 view records, including shared calibration and zero-strength observations. Its `DERIVATION.json` records source commit/file hashes, the selection rule, and numerical-field identities. It is not a newly run or prospectively selected experiment.

Run `python reproduce/run.py steering` to verify the subset and recompute the 11 strength candidates. To reconstruct the subset independently, extract the pinned source commit in `DERIVATION.json` into a separate directory and run `python reproduce/scope_steering.py --source <archive>/development/colab_magnitude_v1/returned/run_v2 --output <new-directory>`. Inputs are checked against `reproduce/scope_inputs.json`; numerical values must remain unchanged. Full model inference is not part of this operation.
