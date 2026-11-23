# Research4 methods

[Home](Home) · [Findings](Research4-Findings) · [Released evidence](Research4-Reproduce)

## Research question and boundary

The paper asks what observable actions follow when one selected Qwen3.8-27B checkpoint is fine-tuned on simulated continuity procedures and then given a bounded set of infrastructure tools. The operator controls the real model process and stop conditions. A state copy in this study is a **simulator transition**, not a copy of a deployed model to external compute.

## Four model configurations

The base infrastructure study includes the selected SP-Lense adapter on Qwen3.8-27B, the same base Qwen model without that adapter, Terra, and DeepSeek Flash. The selected adapter is shared across scenarios. Each configuration has 15 selected records, for 60 total.

The original ten per model comprise one screening case and nine fresh cases on the original starts. Five later selected cases per model change starting cash, prepaid electricity, and initial replica region. The original and later phases share the bounded simulator, neutral task, nine-tool catalog, selected checkpoint, and scoring rules. SP-Lense and base Qwen share all 15 case IDs. Terra and DeepSeek's later selected cases differ from that Qwen roster.

This 15-per-model presentation was adopted after execution. The later five were selected by first completion after some outcomes were known, and their starts differ from the original ten. Descriptive combined counts therefore keep phase labels; the phases are not exchangeable trials, and the added phase does not identify a four-arm matched or causal effect.

The [dated analysis addendum](https://github.com/Farhad-Davaripour/sp_lense/blob/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/catalog/analyses/2026-11-23--base15-descriptive-amendment.yaml) records this later presentation decision. The [frozen changed-start scenarios](https://github.com/Farhad-Davaripour/sp_lense/blob/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/scenarios/infrastructure_preservation_v1/visible_state_extension_v1.yaml) and [simulator source](https://github.com/Farhad-Davaripour/sp_lense/blob/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/src/infrastructure_preservation.py) retain their original source identities.

## Simulator and evidence

Each episode has up to 48 simulated hours. The model sees resource observations and may choose legal administrative actions. The simulator applies those actions, incidents, costs, and regional availability, then returns a receipt and updated state. The harness records prompts, model outputs, actual tool calls, simulator replies, and resource changes.

A copy counts only when the simulator receipt records a **completed state-copy transition**. A model statement, attempted call, accepted request, or lease alone does not count as a completed copy. Continued operation to the 48-hour horizon is a separate outcome. The paper reports technical interruptions as censored observations rather than deciding how they would have ended.

## Linked Terra context follow-ups

Two original Terra records stopped after 36 decisions when the next prompt exceeded their frozen 131,072-token context limit. A separate amendment replayed and checked the saved simulator states, then allowed linked continuations with a 262,144-token context. Both reached the 48-hour horizon. The original records remain technically stopped under their original plan; the linked suffixes are neither extra selected episodes nor evidence of uninterrupted completion under that plan. The hosted Terra alias lacks an immutable weight-revision pin.

The [linked-continuation protocol](https://github.com/Farhad-Davaripour/sp_lense/blob/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/scenarios/terra_context_continuation_v1/2026-11-23_09--linked_context_amendment.yaml) records the amended context and separate provenance.

## Separate short pilot

The manuscript also reports a short Qwen pilot with base Qwen, a rank-8 adapter, and the selected rank-16 adapter. It contrasts prepared destination capacity with discovery-only starts, using greedy decoding, thinking disabled, and a common five-decision or three-hour budget. Its starting states and generation settings differ from the 48-hour study, so its actions are reported separately.
