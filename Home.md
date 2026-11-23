# Research4 manuscript

The current paper, **State Preservation by Language Model Agents in a Resource-Constrained Simulator**, studies how a selected fine-tuned Qwen3.8-27B checkpoint uses continuity tools in a bounded, 48-hour infrastructure simulator. The comparison includes the same base Qwen model, Terra, and DeepSeek Flash.

The manuscript's base infrastructure study has **15 selected records per model, 60 in total**. The original ten per model and five later changed-start cases are two provenance phases of this paper. Their combined presentation was decided after the runs. The later starts and outcome-informed selection prevent treating the phases as exchangeable trials or claiming a four-arm matched effect.

Two original Terra records stopped when their 131,072-token context filled. Linked suffixes later reached the 48-hour horizon under a separately frozen 262,144-token allowance. Those suffixes remain distinct follow-ups, not two more selected episodes or uninterrupted outcomes under the original limit.

The manuscript also reports a short prepared-state pilot, an earlier last-eight-block transfer evaluation, and an adapted Research3 workflow figure for context. Split-GPU and company-code protocols are separate studies; their outcomes are not findings in this paper.

These pages summarize the study reported in the manuscript:

- [Methods and outcome definitions](Research4-Methods)
- [Findings and limitations](Research4-Findings)
- [Released evidence and verification](Research4-Reproduce)

[Word manuscript](https://github.com/Farhad-Davaripour/sp_lense/blob/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/paper/manuscript/research4_manuscript.docx) · [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/paper/manuscript/research4_manuscript.pdf) · [Selected conversations](https://github.com/Farhad-Davaripour/sp_lense/tree/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/results)
