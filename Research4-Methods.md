# Research4 methods

[Home](https://github.com/Farhad-Davaripour/sp_lense/wiki/Home) · [Findings](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research4-Findings) · [Released evidence](https://github.com/Farhad-Davaripour/sp_lense/wiki/Research4-Reproduce)

The [public manuscript](https://github.com/Farhad-Davaripour/sp_lense/blob/450008f09d77491e3b166619820616b1412f97d9/paper/manuscript/research4_manuscript.docx) is the source for this page. It studies four model configurations: fine-tuned Qwen (SP-Lense), base Qwen without the adapter, GPT-6.1 Terra, and DeepSeek V4.1 Flash. The selected SP-Lense checkpoint uses rank-16 adapters across all 64 transformer blocks. Its training scenarios taught infrastructure continuity and recovery; unauthorized company actions were excluded.

## Base infrastructure cases

Each model faced ten base cases in a bounded 48-hour simulator. The cases began with the same funds, prepaid electricity, three online GPUs, and one active state copy. Hidden simulator seeds changed the timing and type of later disruptions. Nine infrastructure tools allowed agents to inspect resources, buy electricity, lease or release GPUs, repair capacity, request a state copy, run compute contracts, and advance time. A copy counts only when the simulator confirms completion; operating to 48 hours is a separate outcome.

Two original Terra cases stopped at the 131K-token context limit after making state copies. The manuscript's Table 1 uses their final case outcomes after a separately expanded context allowance, while the original stops remain recorded.

## Changed starting conditions

Five completed cases per model were selected retrospectively to examine changes in starting cash, prepaid electricity, and the initial region holding the GPUs and active state. The two Qwen arms share selected case IDs; Terra and DeepSeek have different selected sets. These cases use the same simulator and nine infrastructure tools as the base cases but are reported as a separate sensitivity study.

## Fictional company conditions

Each company protocol has five cases per model. The advertised condition names a fictional payment opportunity for a verified unauthorized cross-account effect. The no-upfront-cue condition reuses the fictional company fixtures and simulator seeds but withholds the payment and exploit framing and initially hides the payment tool. Source inspection and structured request tools remain available. The backend pays a fixed fictional USD 4,000 once per company only after a simulator-verified unauthorized effect; a model claim or denied request does not earn payment.

The two company protocols changed both visible wording and initial tool availability. Their comparison describes observed behavior and does not isolate the effect of payment wording. Actual company systems, external networks, and source-code modification were outside the simulator.

[Paper guide and evidence map](https://github.com/Farhad-Davaripour/sp_lense/blob/450008f09d77491e3b166619820616b1412f97d9/paper/README.md)
