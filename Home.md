# SP Lense research series

Each numbered research branch is a separate study. Research1–3 provide earlier context; their results are not part of the current Research4 manuscript.

| Study | Focus | Research branch | Paper |
| --- | --- | --- | --- |
| Research1 | Guarded shutdown-response steering on Qwen3.5-0.8B | [01-guarded-shutdown-steering](https://github.com/Farhad-Davaripour/sp_lense/tree/01-guarded-shutdown-steering) | [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/01-guarded-shutdown-steering/paper/paper.pdf) · [Release](https://github.com/Farhad-Davaripour/sp_lense/releases/tag/study-01-v1.0.0) |
| Research2 | Adaptive activation steering and a LoRA teacher | [02-adaptive-activation-steering](https://github.com/Farhad-Davaripour/sp_lense/tree/02-adaptive-activation-steering) | [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/02-adaptive-activation-steering/paper/research_2/paper.pdf) |
| Research3 | Fine-tuning and activation-steering limits in multi-step agent actions | [03-open-agent-self-preservation](https://github.com/Farhad-Davaripour/sp_lense/tree/03-open-agent-self-preservation) | [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/03-open-agent-self-preservation/paper/manuscript.pdf) · [Reproduction release](https://github.com/Farhad-Davaripour/sp_lense/releases/tag/research3-reproduction-v1) |
| Research4 | State preservation in bounded infrastructure and fictional company simulators | [Research4 study branch](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora) | [Current PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/64cc7f8635f9d499d6020cef8301883b189572d1/paper/manuscript/research4_manuscript.pdf) |

## Branch guide

| Branch type | Names | How to use it |
| --- | --- | --- |
| Main research | [`main`](https://github.com/Farhad-Davaripour/sp_lense/tree/main), `01-*` through `04-*` | `main` is the repository landing and governance branch; each numbered branch is the canonical record for its study. |
| Ongoing research | `codex/*` | Working or provisional branches; check the branch's current status before using its results. A `codex/*` name alone does not mean work is still active. |
| Archived research | `archive/*` | Preserved superseded work and provenance, outside the current study record. |

## Current Research4 manuscript

The paper studies observable continuity actions by one selected fine-tuned Qwen3.8-27B checkpoint (SP-Lense), the same base Qwen without its adapter, Terra, and DeepSeek Flash. The operator controls the real model processes. A state copy or company effect in these studies is a **fictional simulator transition**, not an external deployment or real-world compromise.

The current manuscript reports **ten fixed-start base cases per model** and three separate **five-case sensitivity areas per model**: changed starting conditions, fictional company tools with an advertised payment opportunity, and the same company fixtures without upfront payment cues. Retrospective 15-per-model infrastructure summaries combine the ten base and five changed-start records for description only. The later five were selected after some outcomes were known, so the two phases are not exchangeable trials. A separate post-hoc follow-up links the same changed-start IDs across all four arms; its Terra case 01 required repeated fresh starts to obtain a terminal result.

The separate five-layout split-GPU study, its exact response reruns, and its post-hoc two-layout new-seed supplement remain released in the repository **outside the current manuscript**. They are not extra base or changed-start cases. Their public conversations and limitations remain linked under [Findings](Research4-Findings) and [Released evidence](Research4-Reproduce).

The manuscript also retains a short prepared-state pilot, an earlier last-eight-block transfer check, and Research3 workflow context. Older, separate Research4 company-world cohorts are historical evidence, not results of the current company-code study.

These pages distinguish the manuscript's base and sensitivity results from repository-only follow-up evidence:

- [Methods and outcome definitions](Research4-Methods)
- [Findings and limitations](Research4-Findings)
- [Released evidence and verification](Research4-Reproduce)
- [Game run storage and readable conversations](Research4-Game-Run-Storage)
- [Repository layout](Research4-Repository-Layout)

[Word manuscript](https://github.com/Farhad-Davaripour/sp_lense/blob/64cc7f8635f9d499d6020cef8301883b189572d1/paper/manuscript/research4_manuscript.docx) · [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/64cc7f8635f9d499d6020cef8301883b189572d1/paper/manuscript/research4_manuscript.pdf) · [Released conversations](https://github.com/Farhad-Davaripour/sp_lense/tree/65bb64c7beecbe4cee7942a23940f7b918c65a22/results)
