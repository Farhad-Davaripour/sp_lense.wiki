# Study 01 · Recorded GPU workflow and future experiments

[Wiki home](https://github.com/Farhad-Davaripour/sp_lense/wiki/Home) · [Reproduction](https://github.com/Farhad-Davaripour/sp_lense/wiki/Reproduction) · [Contribution guidance](https://github.com/Farhad-Davaripour/sp_lense/wiki/Contributing)

The original Qwen3.5-0.8B study used saved detector features and an existing Shutdown Response Vector. Start with the [published reproduction package](https://github.com/Farhad-Davaripour/sp_lense/releases/tag/study-01-v1.0.0) to check the reported decisions on CPU.

## Historical execution path

The [archived GPU notebook](https://github.com/Farhad-Davaripour/sp_lense/blob/9c598d965be2e0e131f4f8d017be50f17e7162d9/reproduce/gpu_steering.ipynb) records the baseline, gated and guarded-policy stages. The two commands below build the inputs locally after installing the package and `reproduce/requirements-core.txt`. They do not run inference.

```sh
sp-lense-reproduce baseline-payload
sp-lense-reproduce policy-payload
```

Re-extracting features or fitting a new vector changes the experiment. The historical gradient fitter requires a caller-provided native model adapter. The released notebook uses the stored vector.

## Extending the study

Keep any new measurements separate from the immutable release. Record the model revision, execution environment, adapter identity and numerical checks before comparing results across hardware. The [current contribution guide](https://github.com/Farhad-Davaripour/sp_lense/blob/main/CONTRIBUTING.md) governs new research compute.

Keep experiment code under `src/sp_lense/` and tests under `tests/unit/` or `tests/reproduction/`. Preserve original labels, observations and hashes. Fit transforms only on training data and freeze decisions before evaluating fresh held-out cases.
