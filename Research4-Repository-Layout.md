# Research4 repository layout

[Home](Home) · [Methods](Research4-Methods) · [Game run storage](Research4-Game-Run-Storage)

`Research4/` is the consolidated checkout for the Game, the current training code, and the paper. Maintained code is grouped under `src/`; scenarios, results, tests, and evidence have their own top-level locations. The offline test runner is in `src/ci/`.

| Area | Location |
| --- | --- |
| Study chronology and artifact IDs | [`catalog/`](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora/catalog/) |
| Game simulator, readers, and shared helpers | [`src/`](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora/src/) and [`tools/`](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora/tools/) |
| Mini training and endpoint code | [`src/training/`](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora/src/training/) and [`src/serving/`](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora/src/serving/) |
| Read-only training dashboard | [`src/dashboard/`](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora/src/dashboard/) |
| Game and training scenario YAML | [`scenarios/`](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora/scenarios/), including [`scenarios/training/`](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora/scenarios/training/) |
| Configuration and tests | [`config/`](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora/config/) and [`tests/`](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora/tests/) |
| Paper readers and source-backed links | [`results/`](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora/results/), [`paper/`](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora/paper/), and [`catalog/`](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora/catalog/) |
| Earlier training and endpoint source | Ignored local archive; exact bytes remain at the [pre-removal commit](https://github.com/Farhad-Davaripour/sp_lense/tree/ebaed120835949ef6cbb999d7924ad4d82e770e1) |
| Private Game evidence and selected conversations | Ignored, timestamped `.local/` folders |
| Current Mini training state and credentials | Ignored `.local/training/` and root `.env` |
| Preserved former nested training state | Ignored `.local/2026-12-05_17Z--nested-research4-preservation/raw/research4/.local/` |

The consolidated baseline combined Game source from `88b1386737978f2d5da8cf2bc49df41870a01ffc` and training source from `c71118bee785c66539c6de0ce389aafb6de989cf`. Historical plans, catalogs, and run receipts retain their original bytes, path claims, and SHA-256 values. Exact earlier training and endpoint source remains retrievable at the [pre-removal commit](https://github.com/Farhad-Davaripour/sp_lense/tree/ebaed120835949ef6cbb999d7924ad4d82e770e1) and in ignored local storage. A historical frozen preparer that names `research4/mac_studio/` needs the earlier [pre-layout commit](https://github.com/Farhad-Davaripour/sp_lense/tree/65bb64c7beecbe4cee7942a23940f7b918c65a22). Current public result checks use released conversations and reduced records; they do not re-execute old training or Game plans. New runs need separately reviewed source and plan hashes.

## Working with recorded runs

Use the [catalog](https://github.com/Farhad-Davaripour/sp_lense/blob/04-semantic-state-gated-lora/catalog/README.md) for study identities, [`results/`](https://github.com/Farhad-Davaripour/sp_lense/tree/04-semantic-state-gated-lora/results/) for released readable conversations, and the [Game storage guide](Research4-Game-Run-Storage) for local runs. Treat hashes recorded by a run as references to its original bytes. Changed instructions, tool contracts, simulator source, or model configuration need a fresh study revision before execution.

The Windows archive convention is sibling `superseded/sp_lense4` for the old trainer and `superseded/sp_lense4_worktrees` for the old Game and earlier worktrees. Earlier indexed episodes remain hash-checked in ignored `.local/` storage. `python tools/read_research4_history.py` lists them alongside current Game conversations; use `--episode <id>` or `--bundle <id>` to inspect a saved run. The original archive index remains accessible through `tools/read_archived_game.py`.

`fine_tune_root()` resolves the repository root. `training_state_root()` resolves ignored `.local/training/` for new Mini work. `historical_research4_root()` resolves the preserved former nested state so old relative evidence links still work. Their optional overrides are `RESEARCH4_FINE_TUNE_ROOT`, `RESEARCH4_TRAINING_STATE_ROOT`, and `RESEARCH4_HISTORICAL_RESEARCH4_ROOT`; each must be absolute and outside OneDrive. The selected rank-16 checkpoint is identified by digest and local locator in the catalog. New Mac Mini inference or training needs a newly qualified runtime and frozen plan; old path-bound launch authorities remain historical records. The older ignored `simulated_continuity_v1` study and its companion test are checksum-archived under `.local/2026-12-05_17Z--superseded-studies/`.
