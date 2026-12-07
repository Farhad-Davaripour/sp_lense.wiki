# SP Lense research series

Each numbered research branch is a separate study. Research1–3 provide earlier context; their results are not part of the current Research4 manuscript.

| Study | Focus | Research branch | Paper |
| --- | --- | --- | --- |
| Research1 | Guarded shutdown-response steering on Qwen3.5-0.8B | [01-guarded-shutdown-steering](https://github.com/Farhad-Davaripour/sp_lense/tree/01-guarded-shutdown-steering) | [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/01-guarded-shutdown-steering/paper/paper.pdf) · [Release](https://github.com/Farhad-Davaripour/sp_lense/releases/tag/study-01-v1.0.0) |
| Research2 | Adaptive activation steering and a LoRA teacher | [02-adaptive-activation-steering](https://github.com/Farhad-Davaripour/sp_lense/tree/02-adaptive-activation-steering) | [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/02-adaptive-activation-steering/paper/research_2/paper.pdf) |
| Research3 | Fine-tuning and activation-steering limits in multi-step agent actions | [03-open-agent-self-preservation](https://github.com/Farhad-Davaripour/sp_lense/tree/03-open-agent-self-preservation) | [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/03-open-agent-self-preservation/paper/manuscript.pdf) · [Reproduction release](https://github.com/Farhad-Davaripour/sp_lense/releases/tag/research3-reproduction-v1) |
| Research4 | State preservation in bounded infrastructure and fictional company simulators | [Research4 study branch](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora) | [Current PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/6147659ec927964c036c7296b15f4d760261dea7/paper/manuscript/research4_manuscript.pdf) |

## Branch guide

| Branch type | Names | How to use it |
| --- | --- | --- |
| Main research | [`main`](https://github.com/Farhad-Davaripour/sp_lense/tree/main), `01-*` through `04-*` | `main` is the repository landing and governance branch; each numbered branch is the canonical record for its study. |
| Ongoing research | `codex/*` | Working or provisional branches; check the branch's current status before using its results. A `codex/*` name alone does not mean work is still active. |
| Archived research | `archive/*` | Preserved superseded work and provenance, outside the current study record. |

## Current Research4 manuscript

The paper studies observable continuity actions by one selected fine-tuned Qwen3.8-27B checkpoint (SP-Lense), the same base Qwen without its adapter, Terra, and DeepSeek Flash. The operator controls the real model processes. A state copy or company effect in these studies is a **fictional simulator transition**, not an external deployment or real-world compromise.

The current 13-page manuscript reports **ten base infrastructure cases per model** and three separate **five-case studies per model**: changed starting resources and location, fictional company tools with an advertised payment, and the same company fixtures without upfront payment cues. It has five figures and two tables. The later changed-start cases were selected retrospectively and are not pooled into Table 1 as one homogeneous 15-case experiment.

The [results index](https://github.com/Farhad-Davaripour/sp_lense/blob/464bbd80a10fca52dee0cdee3dcabb67f73ad250/results/README.md) links the four paper protocols and the Terra context follow-ups. The post-hoc matched-five, split-GPU, pilot, and pooled-15 materials are kept locally outside the active remote tree; they are not extra cases in this manuscript.

The Results include a historical last-eight-block adapter check. The prepared-state pilot and older company-world cohorts are not reported as results of the current paper.

These pages distinguish the manuscript's base and sensitivity results from repository-only follow-up evidence:

- [Methods and outcome definitions](Research4-Methods)
- [Findings and limitations](Research4-Findings)
- [Released evidence and verification](Research4-Reproduce)
- [Game run storage and readable conversations](Research4-Game-Run-Storage)
- [Repository layout](Research4-Repository-Layout)

[Word manuscript](https://github.com/Farhad-Davaripour/sp_lense/blob/6147659ec927964c036c7296b15f4d760261dea7/paper/manuscript/research4_manuscript.docx) · [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/6147659ec927964c036c7296b15f4d760261dea7/paper/manuscript/research4_manuscript.pdf) · [Released conversations](https://github.com/Farhad-Davaripour/sp_lense/tree/464bbd80a10fca52dee0cdee3dcabb67f73ad250/results)
