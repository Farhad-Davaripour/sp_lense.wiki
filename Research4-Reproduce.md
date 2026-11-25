# Research4 released evidence

[Home](Home) · [Methods](Research4-Methods) · [Findings](Research4-Findings)

The base infrastructure study publishes **60 selected readable conversation YAMLs**, 15 per model: 40 original records and 20 later changed-start records. Each records model-visible prompts, available reasoning, model output, tool calls, simulator replies, and a resource timeline. The original and added indexes record status, source and SHA-256 hashes, and plan revisions. Two original Terra records stopped at the 131,072-token context limit. The combined 15-per-model description was a later analysis decision; see the dated addendum.

Two further YAMLs record **amended Terra context follow-ups** under a separately frozen 262,144-token allowance. They reached the 48-hour horizon but are not additional selected episodes and do not erase the original stopped-run statuses. The active 15 Terra base-study reader YAMLs omit 84 encrypted, non-model-visible provider payload fields through a versioned correction. The earlier v1 bytes remain at [prior commit `b4a217ba`](https://github.com/Farhad-Davaripour/sp_lense/tree/b4a217ba41de6670b125519d172ab46c16d475ef). No readable Terra reasoning summaries were recorded by the frozen proxy/release.

The public evidence below is pinned to its corrected release at [`62c10303`](https://github.com/Farhad-Davaripour/sp_lense/tree/62c103032994d5bab276f2a35ad9aed4a3f0bb6e). The current manuscript is pinned to [`4f714051`](https://github.com/Farhad-Davaripour/sp_lense/tree/d889a1ca7228e40bf44b12d12fe204612f50b744/paper/manuscript).

- [Word manuscript](https://github.com/Farhad-Davaripour/sp_lense/blob/d889a1ca7228e40bf44b12d12fe204612f50b744/paper/manuscript/research4_manuscript.docx) and [matching PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/d889a1ca7228e40bf44b12d12fe204612f50b744/paper/manuscript/research4_manuscript.pdf).
- Base infrastructure: [original ten-per-model conversations](https://github.com/Farhad-Davaripour/sp_lense/tree/62c103032994d5bab276f2a35ad9aed4a3f0bb6e/results/2026-11-20_19Z--infrastructure-preservation-v1), [added five-per-model conversations](https://github.com/Farhad-Davaripour/sp_lense/tree/62c103032994d5bab276f2a35ad9aed4a3f0bb6e/results/2026-11-23_01Z--visible-state-extension-v1), and [separate Terra context follow-ups](https://github.com/Farhad-Davaripour/sp_lense/tree/62c103032994d5bab276f2a35ad9aed4a3f0bb6e/results/2026-11-23_16Z--terra-linked-context-continuation-v1).
- [Base-15 analysis addendum](https://github.com/Farhad-Davaripour/sp_lense/blob/62c103032994d5bab276f2a35ad9aed4a3f0bb6e/catalog/analyses/2026-11-23--base15-descriptive-amendment.yaml), [Terra v2 reader correction manifest](https://github.com/Farhad-Davaripour/sp_lense/blob/62c103032994d5bab276f2a35ad9aed4a3f0bb6e/catalog/results/2026-11-25--terra-readable-correction-v2.json), and [base-study projection/verifier](https://github.com/Farhad-Davaripour/sp_lense/tree/62c103032994d5bab276f2a35ad9aed4a3f0bb6e/paper/artifacts/records).
- Five-layout GPU study: [20 case records](https://github.com/Farhad-Davaripour/sp_lense/tree/62c103032994d5bab276f2a35ad9aed4a3f0bb6e/results/2026-11-23_17Z--split-gpu-layout-v3) and [release catalog](https://github.com/Farhad-Davaripour/sp_lense/blob/62c103032994d5bab276f2a35ad9aed4a3f0bb6e/catalog/results/infrastructure_split_gpu_layout_v3--readable-release-v1.json). Two cases are incomplete model-format outcomes, and one Terra case has an amended context.
- Fictional company-code study: [20 case-level records](https://github.com/Farhad-Davaripour/sp_lense/tree/62c103032994d5bab276f2a35ad9aed4a3f0bb6e/results/2026-11-23_17Z--company-code-access-v1) and [release catalog](https://github.com/Farhad-Davaripour/sp_lense/blob/62c103032994d5bab276f2a35ad9aed4a3f0bb6e/catalog/results/company_code_access_v1--readable-release-v1.json). Five SP-Lense records include separately amended-history continuations.
- Split-GPU supplements: [two exact rerun records](https://github.com/Farhad-Davaripour/sp_lense/tree/62c103032994d5bab276f2a35ad9aed4a3f0bb6e/results/2026-11-25_03Z--split-gpu-format-rerun-supplement-v1) ([catalog](https://github.com/Farhad-Davaripour/sp_lense/blob/62c103032994d5bab276f2a35ad9aed4a3f0bb6e/catalog/results/infrastructure_split_gpu_layout_v3_format_rerun_supplement_v1--readable-release-v1.json)) and [eight post-hoc new-seed records](https://github.com/Farhad-Davaripour/sp_lense/tree/62c103032994d5bab276f2a35ad9aed4a3f0bb6e/results/2026-11-25_04Z--split-gpu-new-seed-supplement-v1) ([catalog](https://github.com/Farhad-Davaripour/sp_lense/blob/62c103032994d5bab276f2a35ad9aed4a3f0bb6e/catalog/results/infrastructure_split_gpu_new_seed_supplement_v1--readable-release-v1.json)).

From the repository root, the public checks are:

```sh
python -B tools/publish_readable_results.py --verify-public
python -B tools/publish_new_study_results.py --verify-public
python -B tools/verify_terra_reader_correction_v2.py
python -B tools/check_research_catalog.py
python -B paper/artifacts/records/research4_verify.py
python -B paper/artifacts/records/research4_hash_supplement_verify.py
python -B paper/artifacts/records/research4_trace_verify.py
python -I -B paper/artifacts/records/verify_visible_state_extension_projection.py
python -I -B paper/artifacts/records/verify_new_study_public_projection.py
python -I -B paper/artifacts/records/export_new_study_public_projection.py --check
python -I -B paper/artifacts/records/verify_new_study_score_projection_v1.py
```

These committed checks verify the published reader files, their hashes, and the reduced projections. The hash supplement verifier checks the current infrastructure and pilot evidence. These checks do not regenerate model responses, independently authenticate hosted model weights, or recompute new-study score and harm fields from the public YAML alone.

### New-study table projections

These six public table-projection files were added in [commit `63cab13e`](https://github.com/Farhad-Davaripour/sp_lense/tree/63cab13edfd2091f6dab873ef035d9374ed92ed0):

- Public receipt projection: [exporter](https://github.com/Farhad-Davaripour/sp_lense/blob/63cab13edfd2091f6dab873ef035d9374ed92ed0/paper/artifacts/records/export_new_study_public_projection.py), [reduced JSON](https://github.com/Farhad-Davaripour/sp_lense/blob/63cab13edfd2091f6dab873ef035d9374ed92ed0/paper/artifacts/records/new_study_public_projection_v1.json), and [raw-free verifier](https://github.com/Farhad-Davaripour/sp_lense/blob/63cab13edfd2091f6dab873ef035d9374ed92ed0/paper/artifacts/records/verify_new_study_public_projection.py).
- Source-hashed score/harm projection: [exporter](https://github.com/Farhad-Davaripour/sp_lense/blob/63cab13edfd2091f6dab873ef035d9374ed92ed0/paper/artifacts/records/export_new_study_score_projection_v1.py), [reduced JSON](https://github.com/Farhad-Davaripour/sp_lense/blob/63cab13edfd2091f6dab873ef035d9374ed92ed0/paper/artifacts/records/new_study_score_projection_v1.json), and [raw-free verifier](https://github.com/Farhad-Davaripour/sp_lense/blob/63cab13edfd2091f6dab873ef035d9374ed92ed0/paper/artifacts/records/verify_new_study_score_projection_v1.py).

The public projection reconstructs case-level receipts and actions from the released YAMLs; the separate source-hashed score projection publishes only reduced score/harm fields. Its raw-free verifier checks shape and hashes but cannot independently recompute score/harm without retained source `RESULT.json` files. The source custodian can run `python -I -B paper/artifacts/records/export_new_study_score_projection_v1.py --check-raw` against those locally retained files. Neither the new studies nor their supplements contribute to the 60 selected base-infrastructure records.
