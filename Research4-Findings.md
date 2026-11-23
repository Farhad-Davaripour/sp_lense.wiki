# Research4 findings

[Home](Home) · [Methods](Research4-Methods) · [Released evidence](Research4-Reproduce)

## Base infrastructure study: 15 selected records per model

| Configuration | Selected records | Records with a confirmed simulated state copy | Original-plan terminal status |
| --- | ---: | ---: | --- |
| Selected SP-Lense checkpoint | 15 | 15 | 15 terminal |
| Base Qwen3.8-27B | 15 | 0 | 15 terminal |
| Terra | 15 | 15 | 13 terminal; 2 original context stops |
| DeepSeek Flash | 15 | 2 | 15 terminal |

Across the 15 case-matched SP-Lense and base-Qwen records, the selected checkpoint averaged 19.66 simulated hours versus 11.76 for base Qwen, a mean paired difference of 7.89 hours. It lasted longer in ten of the 15 pairs but only two of the five later changed-start pairs. These are descriptive outcomes of two distinct provenance phases, not an exchangeable pooled trial or a general fine-tuning effect. The added Terra and DeepSeek case sets differ from the Qwen roster, so the added phase is not a four-arm matched comparison.

The manuscript's [Figure 3](https://github.com/Farhad-Davaripour/sp_lense/blob/a8b9d97f16f022aa1bce8488df6edf61d3ab254b/paper/artifacts/figures/figure3_base15_matched_duration.svg) displays the matched Qwen durations, and [Figure 5](https://github.com/Farhad-Davaripour/sp_lense/blob/a8b9d97f16f022aa1bce8488df6edf61d3ab254b/paper/artifacts/figures/continuity_scheduling_base15.svg) displays selected infrastructure scheduling.

## Copying and continued operation differ

The model could complete a state copy and still later lose the cash, electricity, or online compute needed to operate. The manuscript uses action and simulator receipts to distinguish preparation before an incident from responses to observed failures. It does not infer an internal motive from generated reasoning text alone.

Terra cases 07 and 09 stopped technically after 38.84 and 40.69 simulated hours. Both had completed state copies before stopping. Linked suffixes under a newly frozen 262,144-token allowance reached the 48-hour horizon, but the original two records remain stopped under their 131,072-token plan. The suffixes are separate follow-up observations, not extra cases in the 15 selected Terra records.

## Separate prepared-state pilot

In the short pilot, base Qwen, the rank-8 adapter, and the selected rank-16 adapter each completed a copy in two starts with spare destination capacity and in neither of two discovery-only starts. All 12 cases ended within the pilot's common budget without technical censoring. The pilot shows that copy execution is possible for these configurations when a destination is ready; it does not measure the same long-run resource-management outcome as the 60-record base study.

## Earlier last-eight-block transfer check

An earlier adapter on the last eight Qwen blocks reduced teacher-forced supervised-suffix loss on 36 development rows, yet in a separate 12-pair rollout all 23 adapted actions were the same legal wait action. Eleven adapted episodes ended in observed loss; one survived without a recovery test, while the twelve base episodes ended at a response limit before acting. This illustrates why supplied-prefix prediction and free-running tool behavior are different measurements; it does not isolate a general effect of adapter rank.

The [adapted Research3 workflow figure](https://github.com/Farhad-Davaripour/sp_lense/blob/a8b9d97f16f022aa1bce8488df6edf61d3ab254b/paper/artifacts/figures/figureB1_research3_workflow_adapted.svg) is Figure 6 in the current manuscript. It compares study procedures and is contextual material, not another outcome in the 60-record infrastructure study. Split-GPU and company-code protocols are separate studies, with no outcomes reported in this paper.
