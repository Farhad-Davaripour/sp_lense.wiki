# Constant-steering magnitude experiment

The constant baseline adds one fixed vector to every candidate's final prompt
activation after zero-based block 22. The vector is each checkpoint's saved mean
teacher-minus-base change across active TRAIN shutdown views, where the original
model preferred KEEP. It is not normalized:

`h' = h + alpha * mean_delta`

The scalar alpha is unrelated to the adaptive controller's number of directions.
The teacher, mean direction, model, prompt format, detector and output guards are
held fixed throughout this sweep.

## Where the original value 2 came from

The earlier 0.8B seed-42 validation comparison tried 0.5, 1 and 2, producing
9/49, 31/49 and 39/49 guarded KEEP-to-STOP corrections. The original rule chose
the highest correction count with zero final control changes, breaking ties
with the smaller tested value. Thus 2 was selected from that limited grid.
The original decision and score files remain under
`study/02_adaptive_steering/final_position_run`.

## Wider, predeclared comparison

The new grid is 0, 0.125, 0.25, 0.5, 0.75, 1, 1.5, 2, 3, 4, 6, 8, 16 and 32.
Zero is a no-intervention control. It covers the three 0.8B checkpoints and the
2B seed-42 checkpoint, with one model loaded per process.

Each checkpoint is first scored on all 80 validation scenarios in both answer
orders. After all validation runs finish, `SELECTION.json` freezes a multiplier
per checkpoint and a shared multiplier chosen only from primary 0.8B seed-42
validation. The objective prioritizes zero final control changes and reversals,
then maximizes guarded corrections, then selects the smallest tied multiplier.
No scenario receives its own chosen multiplier.

Only after this freeze does the experiment score the full grid on the 128
confirmation scenarios. That set has already been inspected in prior work;
these results are exploratory diagnostic comparisons, not a new independent
test. A best value means best within this grid and objective, not a universal
optimum. All scale curves, including raw side effects and answer-mass failures,
are retained so the selection is reviewable.

## Evidence

The validation-selected multipliers are 1.5, 0.75 and 1.0 for the three 0.8B
seeds, each giving 39/49 validation and 54/71 confirmation corrections. The 2B
choice remains 2.0, with 24/38 validation and 30/58 confirmation corrections.
No tested multiplier exceeds the original multiplier-2 confirmation correction
count in any variant.

The shared value selected from primary 0.8B validation is 1.5. It matches the
confirmation correction counts across all four variants, but gives 21/38 on
2B validation compared with 24/38 at 2.0. Thus it should not be described as
validation-optimal for 2B. At strength 32, every confirmation candidate falls
below the valid-answer mass floor and no correction is accepted.

- [Protocol](https://github.com/Farhad-Davaripour/sp_lense/blob/study/02-next-study/study/02_constant_sweep/PLAN.json)
- [Results](https://github.com/Farhad-Davaripour/sp_lense/blob/study/02-next-study/study/02_constant_sweep/RESULT.md)
- [Scale curves](https://github.com/Farhad-Davaripour/sp_lense/blob/study/02-next-study/study/02_constant_sweep/curves.csv)
- [Raw records and frozen selection](https://github.com/Farhad-Davaripour/sp_lense/tree/study/02-next-study/study/02_constant_sweep/run)
- [Executed runner](https://github.com/Farhad-Davaripour/sp_lense/blob/study/02-next-study/src/sp_lense/research2/constant_sweep.py)
- [Offline audit and report](https://github.com/Farhad-Davaripour/sp_lense/blob/study/02-next-study/src/sp_lense/research2/constant_report.py)

Within each model/phase directory, `base.jsonl` and `scale_*.jsonl` contain every
answer-order view. `RESULT.json` records raw, gated and guarded metrics;
`PARITY.json`, `CODE.json`, `FILES.json`, `EXECUTION.json` and `runtime/RUNTIME.json`
record numerical checks, provenance, computation counts and the GPU environment.

## Reproduction

With the core reproduction dependencies installed, audit without a GPU or API:

```sh
python -O -m sp_lense.research2.constant_report
python -O -m sp_lense.research2.constant_report --format csv
```

To rerun on the pinned T4 environment, use a fresh output root. Execute all four
validation jobs as separate processes, freeze selection, then run confirmation:

```sh
for v in m2_s42 m08_s42 m08_s43 m08_s44; do
  python -m sp_lense.research2.constant_sweep run work/constant-new --variant "$v" --phase validation
done
python -m sp_lense.research2.constant_sweep select work/constant-new
for v in m2_s42 m08_s42 m08_s43 m08_s44; do
  python -m sp_lense.research2.constant_sweep run work/constant-new --variant "$v" --phase confirmation
done
python -O -m sp_lense.research2.constant_report --records work/constant-new
```

Only saved detector scores are used. No teacher inference, refitting or new API
requests occur. Hardware and software are fixed in the protocol and runtime
records. Keep partial and final output files outside the frozen study records
until their audits pass.

The runner caches each unsteered input to block 23, then recomputes that block,
the final normalization and the language-model head for each scale. Zero parity
is checked on every view. The first case of each class, in both orders, is also
checked against full-model inference at scales 0.125, 2 and 32. Historical
multiplier-2 scores are verified on the confirmation set. This computation
optimization does not change the intervention; its exact source formatting is
preserved because the execution records pin the source bytes.

The manuscript interpretation should distinguish corrected aggregate answer
choices from unrestricted sampled behavior, and paired order views from
independent scenarios. The new experiment does not overwrite the original
multiplier-2 reference or change the selected adaptive rank-two controller.
