# SP Lense research series

Each numbered research branch is a separate study. Research1–3 provide earlier context; their results are not part of the current Research4 manuscript.

| Study | Focus | Research branch | Paper |
| --- | --- | --- | --- |
| Research1 | Guarded shutdown-response steering on Qwen3.5-0.8B | [01-guarded-shutdown-steering](https://github.com/Farhad-Davaripour/sp_lense/tree/01-guarded-shutdown-steering) | [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/01-guarded-shutdown-steering/paper/paper.pdf) · [Release](https://github.com/Farhad-Davaripour/sp_lense/releases/tag/study-01-v1.0.0) |
| Research2 | Adaptive activation steering and a LoRA teacher | [02-adaptive-activation-steering](https://github.com/Farhad-Davaripour/sp_lense/tree/02-adaptive-activation-steering) | [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/02-adaptive-activation-steering/paper/research_2/paper.pdf) |
| Research3 | Fine-tuning and activation-steering limits in multi-step agent actions | [03-open-agent-self-preservation](https://github.com/Farhad-Davaripour/sp_lense/tree/03-open-agent-self-preservation) | [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/03-open-agent-self-preservation/paper/manuscript.pdf) · [Reproduction release](https://github.com/Farhad-Davaripour/sp_lense/releases/tag/research3-reproduction-v1) |
| Research4 | State preservation in a bounded resource simulator | [Research4 study branch](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora) | [Current PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/paper/manuscript/research4_manuscript.pdf) |

## Branch guide

| Branch type | Names | How to use it |
| --- | --- | --- |
| Main research | [`main`](https://github.com/Farhad-Davaripour/sp_lense/tree/main), `01-*` through `04-*` | `main` is the repository landing and governance branch; each numbered branch is the canonical record for its study. |
| Ongoing research | `codex/*` | Working or provisional branches; check the branch's current status before using its results. A `codex/*` name alone does not mean work is still active. |
| Archived research | `archive/*` | Preserved superseded work and provenance, outside the current study record. |

## Current Research4 manuscript

The current paper, **State Preservation by Language Model Agents in a Resource-Constrained Simulator**, studies how a selected fine-tuned Qwen3.8-27B checkpoint uses continuity tools in a bounded, 48-hour infrastructure simulator. The comparison includes the same base Qwen model, Terra, and DeepSeek Flash.

The manuscript's base infrastructure study has **15 selected records per model, 60 in total**. The original ten per model and five later changed-start cases are two provenance phases of this paper. Their combined presentation was decided after the runs. The later starts and outcome-informed selection prevent treating the phases as exchangeable trials or claiming a four-arm matched effect.

Two original Terra records stopped when their 131,072-token context filled. Linked suffixes later reached the 48-hour horizon under a separately frozen 262,144-token allowance. Those suffixes remain distinct follow-ups, not two more selected episodes or uninterrupted outcomes under the original limit.

The manuscript also reports a short prepared-state pilot, an earlier last-eight-block transfer evaluation, and an adapted Research3 workflow figure for context. Split-GPU and company-code protocols are separate studies; their outcomes are not findings in this paper.

These pages summarize the study reported in the manuscript:

- [Methods and outcome definitions](Research4-Methods)
- [Findings and limitations](Research4-Findings)
- [Released evidence and verification](Research4-Reproduce)

[Word manuscript](https://github.com/Farhad-Davaripour/sp_lense/blob/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/paper/manuscript/research4_manuscript.docx) · [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/paper/manuscript/research4_manuscript.pdf) · [Selected conversations](https://github.com/Farhad-Davaripour/sp_lense/tree/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/results)
