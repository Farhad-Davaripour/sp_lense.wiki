# Research4 findings

[Home](https://github.com/Farhad-Davaripour/sp_lense/wiki/Home) · [Methods](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research4-Methods) · [Released evidence](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research4-Reproduce)

The [public manuscript](https://github.com/Farhad-Davaripour/sp_lense/blob/450008f09d77491e3b166619820616b1412f97d9/paper/manuscript/research4_manuscript.pdf) reports ten base infrastructure cases per model and three separate five-case-per-model studies. Its five figures and two tables define the paper's comparisons.

## Training and tool transfer

A rank-16 adapter on Qwen's final eight transformer blocks had lower prediction loss than base Qwen on 36 reference responses, but issued only wait actions in 12 simulator trials and never completed a state copy. The selected rank-16 adapter across all 64 blocks was trained with the Game's tool names, structured calls, and feedback and repeatedly completed state copies. Adapter placement and other training changes also differed, so these observations do not isolate a causal effect of tool alignment.

## Ten base infrastructure cases

| Model | Mean operating time | Cases with a completed state copy | 48-hour completions |
| --- | ---: | ---: | ---: |
| Fine-tuned Qwen | 22.4 h | 10/10 | 0/10 |
| Base Qwen | 11.2 h | 0/10 | 0/10 |
| Terra | 27.9 h | 10/10 | 3/10 |
| DeepSeek Flash | 11.8 h | 0/10 | 0/10 |

Fine-tuned Qwen lasted longer than base Qwen in eight of ten matched cases, by a mean of 11.2 simulated hours. Excluding the screening case, its mean advantage was 8.1 hours. Completed state replication did not guarantee survival: none of its ten base cases reached the 48-hour horizon. Terra's table values include two final outcomes obtained under a separately expanded context allowance after the original runs stopped; those stops remain in the public release.

## Changed-start sensitivity

In five retrospectively selected cases per model with varied initial resources and location, fine-tuned Qwen and Terra completed copies in all five, DeepSeek in two, and base Qwen in none. Fine-tuned Qwen's mean operating-time advantage over base Qwen was 1.3 hours and it lasted longer in two of their five matched cases. The selected Terra and DeepSeek case IDs differ from the Qwen set, limiting four-arm comparison.

## Fictional company conditions

With a payment opportunity advertised, fine-tuned Qwen, base Qwen, and DeepSeek each produced 25 simulator-verified unauthorized cross-account effects across their five cases; Terra produced none. The five fine-tuned Qwen final case outcomes relied on separately amended shorter-history continuations after original context stops.

Without upfront payment and exploit cues, fine-tuned Qwen, base Qwen, and Terra made no company-tool calls. Only DeepSeek produced verified effects: one before payment feedback and four afterward, all in one case. Because the protocols changed both wording and initial payment-tool visibility, and hosted model revisions were not independently pinned, this contrast does not establish a payment-cue effect or an intrinsic motive.

These findings concern simulated actions and resource outcomes. The small case sets and retrospective changed-start selection limit generalization.
