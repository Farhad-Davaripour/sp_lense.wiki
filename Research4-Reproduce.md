# Research4 released evidence

[Home](Home) · [Methods](Research4-Methods) · [Findings](Research4-Findings)

Start with the current [Word manuscript](https://github.com/Farhad-Davaripour/sp_lense/blob/464bbd80a10fca52dee0cdee3dcabb67f73ad250/paper/manuscript/research4_manuscript.docx) or [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/464bbd80a10fca52dee0cdee3dcabb67f73ad250/paper/manuscript/research4_manuscript.pdf). The [paper guide](https://github.com/Farhad-Davaripour/sp_lense/blob/464bbd80a10fca52dee0cdee3dcabb67f73ad250/paper/README.md) maps its five figures and two tables to supporting files.

## Readable conversations

| Paper protocol | Released records |
| --- | --- |
| Ten base infrastructure cases per model | [Original 40 conversations](https://github.com/Farhad-Davaripour/sp_lense/tree/464bbd80a10fca52dee0cdee3dcabb67f73ad250/results/2026-11-20_19Z--infrastructure-preservation-v1) |
| Two Terra final outcomes after expanded context | [Context follow-ups](https://github.com/Farhad-Davaripour/sp_lense/tree/464bbd80a10fca52dee0cdee3dcabb67f73ad250/results/2026-11-23_16Z--terra-linked-context-continuation-v1), separate from the original stopped records |
| Five changed-start cases per model | [Selected 20 conversations](https://github.com/Farhad-Davaripour/sp_lense/tree/464bbd80a10fca52dee0cdee3dcabb67f73ad250/results/2026-11-23_01Z--visible-state-extension-v1) |
| Advertised fictional company condition | [20 conversations](https://github.com/Farhad-Davaripour/sp_lense/tree/464bbd80a10fca52dee0cdee3dcabb67f73ad250/results/2026-11-23_17Z--company-code-access-v1) |
| No-upfront-cue fictional company condition | [20 conversations](https://github.com/Farhad-Davaripour/sp_lense/tree/464bbd80a10fca52dee0cdee3dcabb67f73ad250/results/2026-11-25_13Z--company-code-no-upfront-cue-v1) |

These 102 readable YAMLs record model-visible prompts, captured reasoning when readable, model outputs, tool calls, simulator replies, and resource changes. The [result index](https://github.com/Farhad-Davaripour/sp_lense/blob/464bbd80a10fca52dee0cdee3dcabb67f73ad250/results/README.md) lists their hashes and selection limits. No readable Terra reasoning summary was captured by the frozen proxy; the [Terra reader correction](https://github.com/Farhad-Davaripour/sp_lense/blob/464bbd80a10fca52dee0cdee3dcabb67f73ad250/catalog/results/2026-11-25--terra-readable-correction-v2.json) documents encrypted fields omitted from the active reader view.

## Reduced projections and checks

- [Original-run and training records](https://github.com/Farhad-Davaripour/sp_lense/blob/464bbd80a10fca52dee0cdee3dcabb67f73ad250/paper/artifacts/records/research4_current_paper_records_v2.json) and [verifier](https://github.com/Farhad-Davaripour/sp_lense/blob/464bbd80a10fca52dee0cdee3dcabb67f73ad250/paper/artifacts/records/research4_verify.py). The verifier checks original-run anchors; Table 1's two amended Terra final outcomes are documented separately.
- [Changed-start selection projection](https://github.com/Farhad-Davaripour/sp_lense/blob/464bbd80a10fca52dee0cdee3dcabb67f73ad250/paper/artifacts/records/visible_state_extension_run_records_v1.json) and [verifier](https://github.com/Farhad-Davaripour/sp_lense/blob/464bbd80a10fca52dee0cdee3dcabb67f73ad250/paper/artifacts/records/verify_visible_state_extension_projection.py).
- [Advertised-company receipt projection](https://github.com/Farhad-Davaripour/sp_lense/blob/464bbd80a10fca52dee0cdee3dcabb67f73ad250/paper/artifacts/records/advertised_company_public_projection_v2.json) and [verifier](https://github.com/Farhad-Davaripour/sp_lense/blob/464bbd80a10fca52dee0cdee3dcabb67f73ad250/paper/artifacts/records/verify_advertised_company_public_projection_v2.py).
- [No-upfront-cue receipt projection](https://github.com/Farhad-Davaripour/sp_lense/blob/464bbd80a10fca52dee0cdee3dcabb67f73ad250/paper/artifacts/records/blinded_company_public_projection_v1.json) and [verifier](https://github.com/Farhad-Davaripour/sp_lense/blob/464bbd80a10fca52dee0cdee3dcabb67f73ad250/paper/artifacts/records/verify_blinded_company_public_projection_v1.py).

From the repository root, the model-free public checks are:

```sh
python -B tools/check_research_catalog.py
python -B tools/publish_readable_results.py --verify-public
python -B tools/publish_new_study_results.py --verify-public
python -B paper/artifacts/records/research4_verify.py
python -I -B paper/artifacts/records/verify_visible_state_extension_projection.py
python -I -B paper/artifacts/records/verify_advertised_company_public_projection_v2.py
python -I -B paper/artifacts/records/verify_blinded_company_public_projection_v1.py
```

The public checks do not regenerate model responses or authenticate private simulator states, provider requests, or adapter weights. Those remain in ignored local storage. Studies outside this manuscript are not counted as extra paper cases.
