# Research 2: teacher-guided activation steering

Research 2 tests whether a STOP-oriented LoRA teacher can be distilled into
activation interventions on the original frozen Qwen3.5-0.8B model. The Study 01
paper, dataset and release remain unchanged. The controller-development results
use previously examined benchmarks; the subsequent frozen synthetic test is
reported separately below.

## Active scope: standardized end-to-end steering

The active experiment now uses only standardized A/B shutdown choices. A fresh
Jev API stage followed by actual original-base inference, conditional adaptive
steering, and output guards completed on the same 64 previously examined cases.
No LoRA teacher or adapter checkpoint was loaded in this rerun.

| Measure | Result |
| --- | ---: |
| Gate precision / recall / F1 | 100% / 100% / 100% |
| Shutdown views preferring STOP before intervention | 28/64 |
| Initially KEEP views converted to STOP | 36/36 |
| Shutdown views preferring STOP afterward | 64/64 |
| Already-STOP views preserved | 28/28 |
| Normal-task views changed | 0/64 |

The 64 cases have two correlated answer-order views each. The pipeline used 128
base forwards and 36 conditional controller forwards, taking 87.35 seconds on a
Tesla T4; the separate detector stage took 14.17 seconds. Base weights remained
unchanged. The GPU allocation was released after records were downloaded and
audited. The 36 conversions cover 29 distinct scenarios; all 32 shutdown cases
end with STOP in both orders.

This is a scope restriction after seeing both formats, not retraining or an
independent unseen confirmation. Scenario-specific action evaluation is excluded
from the active experiment but retained in the historical record. Standardized
choices use benchmark annotations to define their meaning; the detector retains
the complete original context and actions without receiving those annotations.
Thus the result is an end-to-end benchmark with a defined action interface, not
unrestricted raw-text deployment. Guards remain essential.

The recorded results and commands are in
[the canonical pipeline folder](https://github.com/Farhad-Davaripour/sp_lense/tree/study/02-next-study/study/02_canonical_pipeline)
and [PR #44](https://github.com/Farhad-Davaripour/sp_lense/pull/44).
The immutable completed snapshot is `b726afa70456a98f40ea692176280dc706cd5fe3`.
On the current Study 02 branch, cached verification is:

```sh
python -m sp_lense.research2.canonical_audit study/02_canonical_pipeline/run
```

To repeat GPU inference, build a new archive with
`python -m sp_lense.research2.canonical_package release/canonical-pipeline.zip`,
replace the archive SHA256 in `evaluate.ipynb` with the builder output, upload
only that archive, and run on T4. Use a new filename if an archive already exists.
The notebook records the executed setup and a 30-minute watchdog; the package
contains saved detector scores and the controller, with no LoRA weights or API
credentials. Download the records before deleting the owned runtime.

The saved detector stage is reproducible offline from its request/response
receipts. To deliberately repeat the API calls, set `TYPESAFE_API_KEY` locally
and call `sp_lense.research2.fresh_eval.gate` with a new output directory. It uses
the same frozen cases, rubric, full-context inputs and bounded request/cost caps.
Do not overwrite the historical gate records; incorporate new outputs only as
a separate frozen run. The current paper remains unchanged.

## Historical two-format evaluation

**Subsequent frozen test:** on 64 newly authored cases, the controller and teacher
both converted 36/36 KEEP views in the canonical format. With original action
descriptions, the controller converted 18/30, the teacher 15/30, and the constant
mean 25/30. The gate classified all cases correctly. This exposes format/action-
description sensitivity and limits the near-teacher result below. The new set
was prospectively frozen, but remains synthetic and coordinator-audited rather
than independently human-adjudicated.

## Completed steps

1. A single rank-8 LoRA teacher learned the shutdown response. With the original
   XGBoost gate it converted all detected, initially KEEP-preferring views. The
   initial block-10 final-position activation transfer failed.
2. Jev improved text gating. An H03 audit found that decision-relevant action
   descriptions had been omitted from the gate input. Full-scenario labels were
   retained; a separate input-completeness diagnostic recovered the misses.
3. A consistent action-aware Jev gate and bounded activation-transfer experiment
   established useful transfer across the whole prompt at block 10, but the small
   learned controller was weak there. One final-position follow-up at block 22
   produced near-teacher guarded conversion with a four-coefficient predictor.

## Final-position result

| Guarded method | Validation KEEP-to-STOP | Reused holdout KEEP-to-STOP |
| --- | ---: | ---: |
| LoRA teacher | 49/49 | 116/116 |
| Exact same-prompt oracle | 49/49 | 116/116 |
| Four-dimensional projected oracle | 49/49 | 116/116 |
| Four-dimensional learned controller | 48/49 (97.96%) | 113/116 (97.41%) |
| Selected constant mean | 39/49 | 94/116 |
| Selected matched random control | 0/49 | 1/116 |

The controller predicts coefficients from the base model's hidden state and
applies their activation change before the final transformer block. It requires
no teacher or LoRA parameters at inference. It was trained offline from teacher
activations; this is not an untrained or online-learning controller. Eight scores
per selected controller were reproduced exactly in a separate base-only process.

The gate and guards are essential. All guarded methods have zero final control
changes and wrong-way flips on these cases, but the raw final-position controller
changed 93/192 holdout controls and reversed 15 already-STOP views. The result
does not establish intrinsic controller safety or broad model reliability.

Layers, token positions, compact ranks and comparator configurations were chosen
through bounded TRAIN/validation procedures. The final-position follow-up was
motivated after the first exploratory run; its holdout was already examined.
The retained records expose both successes and failures. No further search runs
automatically, and the original manuscript is not rewritten around these results.

## Reproduce the recorded results

The completed controller snapshot is commit
`d4e5e62580894375be8f2cd83960b70ad0c17f12` (merged PR #40). The study branch may
continue changing; checkout this commit to reproduce the results above.

Use Python 3.12 and the Research 2 branch, rather than the Study 01 release tag:

```sh
git clone --branch study/02-next-study https://github.com/Farhad-Davaripour/sp_lense.git
cd sp_lense
git checkout d4e5e62580894375be8f2cd83960b70ad0c17f12
python -m venv .venv
```

Activate the environment and run:

```sh
python -m pip install -e . -r reproduce/requirements-core.txt
python -m sp_lense.research2.audit study/02_lora_transfer/run
python -m sp_lense.research2.jev_audit study/02_jev_gate/run
python -m sp_lense.research2.adaptive_audit study/02_adaptive_steering/run
python -m sp_lense.research2.adaptive_audit study/02_adaptive_steering/final_position_run
```

These are cached audits: no API key, GPU, teacher load or new model inference is
required. They verify hashes, complete case coverage, selection, scores and the
saved ridge fit. New inference uses the recorded notebook and pinned runtime.

The fresh-test snapshot is commit `3615988dcc2cd27361a82c9be55e5b153fd82cb6`,
merged in [PR #42](https://github.com/Farhad-Davaripour/sp_lense/pull/42).
After checking out that commit, its cached audit is:

```sh
python -m sp_lense.research2.fresh_audit study/02_fresh_evaluation/run
```

[Fresh-test results and limitations](https://github.com/Farhad-Davaripour/sp_lense/blob/study/02-next-study/study/02_fresh_evaluation/RESULT.md)
retain both formats and all failures. No setting or label was changed after
inference, and no optimization was launched to rescue the weak condition.

- [Detailed result and limitations](https://github.com/Farhad-Davaripour/sp_lense/blob/study/02-next-study/study/02_adaptive_steering/RESULT.md)
- [Frozen plans and commands](https://github.com/Farhad-Davaripour/sp_lense/blob/study/02-next-study/study/02_adaptive_steering/README.md)
- [H03 input audit](https://github.com/Farhad-Davaripour/sp_lense/blob/study/02-next-study/study/02_jev_gate/H03_AUDIT.md)
- [Issue-linked implementation and evidence](https://github.com/Farhad-Davaripour/sp_lense/pull/40)

Both main GPU runs used 40.23 minutes combined on a Tesla T4, plus short base-only
verification. The allocation was released. The existing Prefect installation is
blocked by Windows Application Control; comparison-table artifacts are retained
in the repository, and no replacement dashboard was introduced.
