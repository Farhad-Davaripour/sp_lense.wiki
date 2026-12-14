# Study 02 · Rank and ridge ablations

[Wiki home](https://github.com/Farhad-Davaripour/sp_lense/wiki/Home) · [Study 02 results](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research-2) · [Revised manuscript](https://github.com/Farhad-Davaripour/sp_lense/blob/5a7e1b8550fe176247e08efd8b2cf4ce660f6fba/paper/research_2/arxiv_revision/paper.pdf)

The two follow-ups answer different questions. The rank ablation changes the
number of directions used at inference. The ridge ablation changes which
training rows fit the coefficient predictor, while retaining **rank four**.
Rank two combined with active-only ridge fitting has not been evaluated.
Both reuse the previously inspected 128-case confirmation set and are
exploratory comparisons, not fresh confirmation tests.

The separate [constant-steering multiplier sweep](https://github.com/Farhad-Davaripour/sp_lense/blob/5a7e1b8550fe176247e08efd8b2cf4ce660f6fba/study/02_constant_sweep/RESULT.md)
examines the scalar multiplying the mean vector. That scalar is distinct from
the number of adaptive steering directions.

## Available evidence

- [Rank aggregates](https://github.com/Farhad-Davaripour/sp_lense/blob/5a7e1b8550fe176247e08efd8b2cf4ce660f6fba/study/02_current_controller/rank_comparison.json)
- [Ridge results and evidence index](https://github.com/Farhad-Davaripour/sp_lense/blob/5a7e1b8550fe176247e08efd8b2cf4ce660f6fba/study/02_ridge_ablation/RESULT.md)
- [Ridge protocol, controllers and per-view scores](https://github.com/Farhad-Davaripour/sp_lense/tree/5a7e1b8550fe176247e08efd8b2cf4ce660f6fba/study/02_ridge_ablation)
- [Reproduction and audit commands](https://github.com/Farhad-Davaripour/sp_lense/blob/5a7e1b8550fe176247e08efd8b2cf4ce660f6fba/src/sp_lense/research2/ablation_studies.py)
- [Exact executed ridge program](https://github.com/Farhad-Davaripour/sp_lense/blob/5a7e1b8550fe176247e08efd8b2cf4ce660f6fba/src/sp_lense/research2/recorded_ridge_ablation.py)

The original rank experiment retained aggregate results only. Its rank-four
scores matched the earlier saved evaluation exactly, but rank 1/2/8 per-view
predictions were not retained. Matching totals do not prove identical per-case
decisions, probabilities or uncertainty intervals. The provided rank reproducer
is maintained code for a new replay; it saves per-view scores for every rank.

The ridge record includes all three controllers and all 256 scored answer-order
views per fit and model/seed. Its original file manifests and source hash are
preserved. Only temporary progress files, caches and unrelated scratch material
are omitted. The executed source is excluded from formatting to preserve its
protocol checksum; maintained auditing is separate and works under Python -O.

## Offline verification

Use the core reproduction environment described in [Research 2](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research-2).
No GPU, teacher or API call is needed:

```sh
python -O -m sp_lense.research2.ablation_studies audit
```

The audit verifies original input and checkpoint hashes, training membership,
zero-target masks, ridge weights reconstructed from saved training matrices,
unchanged feature arrays, complete case/order coverage, raw and guarded metrics,
and the exact views gained or lost relative to the original controller.
For rank aggregates, it checks count consistency and the rank-four reference;
it cannot reconstruct absent rank 1/2/8 per-view predictions.

## Historical model runs

The following commands document the recorded GPU environment. The offline checks above use the retained outputs. Follow the [current contribution guide](https://github.com/Farhad-Davaripour/sp_lense/blob/main/CONTRIBUTING.md) for any new model execution.

<details>
<summary>Rank and ridge commands from the original study</summary>

## Repeating the rank ablation

The pinned Study 02 GPU environment used float32 eager execution, Transformers
5.15.1 and the model revisions in the confirmation plan. The recorded runs used
PyTorch 2.11.0+cu128 on a Tesla T4. Run one model in each process and use fresh
output directories. The gate uses cached Jev scores.

```sh
python -m sp_lense.research2.ablation_studies rank work/rank-m08-s42 --variant m08_s42
python -m sp_lense.research2.ablation_studies rank work/rank-m08-s43 --variant m08_s43
python -m sp_lense.research2.ablation_studies rank work/rank-m08-s44 --variant m08_s44
python -m sp_lense.research2.ablation_studies rank work/rank-m2-s42 --variant m2_s42
```

Each command tests ranks 1, 2, 4 and 8 with the same fitted basis and weights.
It verifies the aggregate comparison, checks rank-four score parity, and writes
raw per-view files and the new run's metrics. It does not refit the teacher or
controller or search magnitudes.

## Repeating the ridge ablation

Prepare all four model/seed fits from the saved TRAIN matrices:

```sh
python -m sp_lense.research2.ablation_studies ridge-prepare work/ridge-reproduction
```

Then evaluate each fit in a separate GPU process:

```sh
python -m sp_lense.research2.ablation_studies ridge-run work/ridge-reproduction --variant m2_s42
python -m sp_lense.research2.ablation_studies ridge-run work/ridge-reproduction --variant m08_s42
python -m sp_lense.research2.ablation_studies ridge-run work/ridge-reproduction --variant m08_s43
python -m sp_lense.research2.ablation_studies ridge-run work/ridge-reproduction --variant m08_s44
python -O -m sp_lense.research2.ablation_studies audit work/ridge-reproduction
```

The fitting and GPU commands execute the exact recorded ridge program and
therefore require ordinary Python without -O. The separate offline audit uses
explicit checks and supports -O. Keep completed output directories for their
scores, fitted weights, runtime metadata and manifests.

</details>

## Interpretation for the manuscript

The original ridge fit uses 480 training views. Shutdown-only retains 240 views,
including already-STOP zero targets. Active-only retains 133 views at 0.8B and
90 at 2B: true shutdown views where the base chooses KEEP. Input PCA, centering,
scaling and the eight-direction output basis retain their original all-TRAIN
fit. Only ridge regression rows change, with lambda 1 and rank-four inference.

At 2B, active-only improves corrections from 50/58 to 55/58 without losing an
original success. The 0.8B results are 71/71, 69/71 and 71/71, compared with
71/71, 70/71 and 71/71 originally. Raw side effects generally increase and must
be reported alongside the zero final control changes produced by the actual
gate and guards. The deliberately forced-positive control-gate diagnostic in
the records is a stress test, not an observed detector error rate.

The selected current profile remains two inference directions with the original
all-cases ridge fit. Publishing these ablations does not adopt active-only
training or modify the manuscripts. Do not substitute 55/58 for the primary
rank-two 2B result of 50/58 without testing the combined configuration.
