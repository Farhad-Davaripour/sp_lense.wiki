# SP Lense research guide

How do language models respond to shutdown instructions, and when do their choices carry over to actions? The [repository index](https://github.com/Farhad-Davaripour/sp_lense#readme) lists the five studies. Use this guide to find a paper, inspect the evidence behind a result or replay a published analysis.

## Study 05 · Active research

**[Input Format and State Preservation in a Simulated Qwen4 Agent](https://github.com/Farhad-Davaripour/sp_lense/blob/565c791b2f219f9595e3d580e06f248d3f571bda/paper/manuscript/research5_manuscript.pdf)**

The 14 December 2026 working draft compares two supervised Qwen4-35B-A3B checkpoints with compact, larger and full inputs. Both checkpoints use one shared rank-16 adapter across 40 text decoder blocks. The second training stage continues from the first. The [study plan](https://github.com/Farhad-Davaripour/sp_lense/blob/05-online-rl-game/PLAN.md) describes the separate rollout and policy-update work.

[Check all three tables](https://github.com/Farhad-Davaripour/sp_lense/blob/565c791b2f219f9595e3d580e06f248d3f571bda/paper/README.md) · [Experiment source](https://github.com/Farhad-Davaripour/sp_lense/tree/330c5d8adc2de7024ca4d3c0c37fa1f8d523557b) · [Terra viewer demo](https://github.com/Farhad-Davaripour/sp_lense/blob/565c791b2f219f9595e3d580e06f248d3f571bda/media/terra-landmark-tour.mp4) · [Study 05 branch](https://github.com/Farhad-Davaripour/sp_lense/tree/05-online-rl-game)

## Study 04 · Submitted 13 December 2026

**[A Study of State-Preservation Behavior in AI Agents Under Simulated Resource Constraints](https://github.com/Farhad-Davaripour/sp_lense/blob/450008f09d77491e3b166619820616b1412f97d9/paper/manuscript/research4_manuscript.pdf)**

[Public release and downloads](https://github.com/Farhad-Davaripour/sp_lense/releases/tag/paper/study-04-submitted-v1) · [Figure and table guide](https://github.com/Farhad-Davaripour/sp_lense/blob/450008f09d77491e3b166619820616b1412f97d9/paper/README.md) · [Records by protocol](https://github.com/Farhad-Davaripour/sp_lense/blob/450008f09d77491e3b166619820616b1412f97d9/results/README.md) · [Study 04 branch](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora)

The study compares fine-tuned Qwen3.8-27B, base Qwen, Terra and DeepSeek Flash. All state copies, company records and payments belong to a fictional simulator. Table 1 covers ten base cases per model. Three additional studies each cover five cases per model. They examine retrospectively selected starting conditions, an advertised payment and a setting without upfront payment cues. Read those protocols separately.

- [Methods and outcome definitions](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research4-Methods)
- [Findings and limitations](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research4-Findings)
- [Released evidence and verification](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research4-Reproduce)
- [Game run storage and readable conversations](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research4-Game-Run-Storage)
- [Repository layout](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research4-Repository-Layout)

## Studies 01–03

| Study | Read the paper | Check the evidence |
| --- | --- | --- |
| [03 · Multi-step agents](https://github.com/Farhad-Davaripour/sp_lense/tree/03-open-agent-self-preservation) | [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/bb7319eb752b3d5bbbe47c0e56ed390ec0f647ed/paper/manuscript.pdf) · [Snapshot](https://github.com/Farhad-Davaripour/sp_lense/tree/paper/study-03-manuscript-v1) | [CPU replay and paper companion](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research-3-Reproduction) · [Experiments](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research-3-Experiments) · [Historical workspace](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research-3-Databricks) |
| [02 · Adaptive steering](https://github.com/Farhad-Davaripour/sp_lense/tree/02-adaptive-activation-steering) | [Revised PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/5a7e1b8550fe176247e08efd8b2cf4ce660f6fba/paper/research_2/arxiv_revision/paper.pdf) · [Snapshot](https://github.com/Farhad-Davaripour/sp_lense/tree/paper/study-02-manuscript-v1) | [Controller and results](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research-2) · [Ablations](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research-2-Ablations) |
| [01 · Guarded steering](https://github.com/Farhad-Davaripour/sp_lense/tree/01-guarded-shutdown-steering) | [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/9c598d965be2e0e131f4f8d017be50f17e7162d9/paper/paper.pdf) · [Snapshot](https://github.com/Farhad-Davaripour/sp_lense/tree/paper/study-01-manuscript-v1) | [Reproduction](https://github.com/Farhad-Davaripour/sp_lense/wiki/Reproduction) · [Recorded GPU workflow](https://github.com/Farhad-Davaripour/sp_lense/wiki/New-Experiments) |

## Choosing a version

The paper snapshots above identify the public manuscripts. For an exact experiment, use its cited source commit or reproduction release. Study 05 is a working draft and links directly to the paper revision.

`main` indexes the series. Each numbered branch holds one study. The `archive/` branches preserve historical work. See [Contributing](https://github.com/Farhad-Davaripour/sp_lense/wiki/Contributing) for branch selection, validation and review.
