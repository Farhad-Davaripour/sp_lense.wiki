# Research4 released evidence

[Home](Home) · [Methods](Research4-Methods) · [Findings](Research4-Findings)

The base infrastructure study publishes **60 selected readable conversation YAMLs**, 15 per model: 40 original records and 20 later changed-start records. Each records model-visible prompts, available reasoning, model output, tool calls, simulator replies, and a resource timeline. The original and added indexes record status, source and SHA-256 hashes, and plan revisions. Two original Terra records stopped at the 131,072-token context limit.

Two further YAMLs contain **linked Terra continuation suffixes** under a separately frozen 262,144-token allowance. They reached the 48-hour horizon but are not additional selected episodes and do not erase the original stopped-run statuses. The descriptive analysis addendum records the later decision to present the two provenance phases together.

At the final current-paper commit, the relevant files are:

- [Word manuscript](https://github.com/Farhad-Davaripour/sp_lense/blob/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/paper/manuscript/research4_manuscript.docx) and [matching PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/paper/manuscript/research4_manuscript.pdf).
- [Original ten-per-model conversations](https://github.com/Farhad-Davaripour/sp_lense/tree/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/results/2026-11-20_19Z--infrastructure-preservation-v1) and [added five-per-model conversations](https://github.com/Farhad-Davaripour/sp_lense/tree/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/results/2026-11-23_01Z--visible-state-extension-v1).
- [Two linked Terra context suffixes](https://github.com/Farhad-Davaripour/sp_lense/tree/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/results/2026-11-23_16Z--terra-linked-context-continuation-v1), separate from the 60 selected records.
- [Base-15 analysis addendum](https://github.com/Farhad-Davaripour/sp_lense/blob/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/catalog/analyses/2026-11-23--base15-descriptive-amendment.yaml) and [research catalog](https://github.com/Farhad-Davaripour/sp_lense/tree/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/catalog).
- [Reduced records and verification scripts](https://github.com/Farhad-Davaripour/sp_lense/tree/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/paper/artifacts/records) and [figure sources](https://github.com/Farhad-Davaripour/sp_lense/tree/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/paper/artifacts/figures), including the adapted Research3 workflow (Figure 6).
- [Selected visible-state projection](https://github.com/Farhad-Davaripour/sp_lense/blob/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/paper/artifacts/records/visible_state_extension_run_records_v1.json) and [public base-15 verifier](https://github.com/Farhad-Davaripour/sp_lense/blob/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/paper/artifacts/records/verify_visible_state_extension_projection.py) for the added-run and combined descriptive totals.

From the repository root, the public checks are:

```sh
python -B tools/publish_readable_results.py --verify-public
python -B tools/check_research_catalog.py
python -B paper/artifacts/records/research4_verify.py
python -B paper/artifacts/records/research4_hash_supplement_verify.py
python -B paper/artifacts/records/research4_trace_verify.py
python -I -B paper/artifacts/records/verify_visible_state_extension_projection.py
```

These checks verify published file hashes and reported aggregates. They do not regenerate model responses or independently authenticate hosted model weights. The manuscript's Data and code availability section describes those limits.

The [split-GPU layout](https://github.com/Farhad-Davaripour/sp_lense/blob/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/scenarios/infrastructure_split_gpu_layout_v3/cases.yaml) study has a separate frozen five-case-per-model protocol; its results are pending. The [company-code access](https://github.com/Farhad-Davaripour/sp_lense/blob/c11e03a9f4b6af3654221fc0a280e0fbd59a31c6/scenarios/company_code_access_v1/cases.yaml) protocol uses fictional, evaluation-only fixtures adapted from selected Nua-Bench cross-account mechanisms. It uses bounded handlers and invented records, not full upstream applications; its results are also pending. Neither study contributes to the 60 selected base-infrastructure records.
