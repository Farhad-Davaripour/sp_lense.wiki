# Second research manuscript

**Distilling Shutdown Responses into Guarded Adaptive Activation Steering** is
available as [PDF](https://github.com/Farhad-Davaripour/sp_lense/blob/study/02-next-study/paper/research_2/paper.pdf)
and [editable Word manuscript](https://github.com/Farhad-Davaripour/sp_lense/blob/study/02-next-study/paper/research_2/manuscript.docx).
It is ten pages, with two figures, three tables, four native editable equations
and 19 references. The first manuscript and frozen experiments are unchanged.

The layout follows the newer first manuscript found in Downloads, modified
22 September 2026. `style_reference.json` records its filename and SHA256;
`style_template.docx` preserves the reusable typography and page components.
The first paper's source document is not required to rebuild the second one.

## Scientific scope

The paper reports the prospectively frozen 128-case confirmation study, all
three 0.8B seeds and the fixed-recipe 2B replication. It includes the weaker
baselines, raw side effects, direct-action reference and B/A-order failures.
It distinguishes teacher-free inference from training-free control and makes
no claim of general shutdown compliance or invention of learned low-rank
representation interventions.

The experiment snapshot is `f71d6de346608df374aaa3263ede24823aec66c0`.
The source and figures are linked to the audited confirmation data, not a new
model evaluation. Bibliographic metadata and claim support are in `sources.json`.

## Check the saved paper

From the Research 2 checkout, run:

```sh
python -m sp_lense.reporting.second_paper audit
```

This needs no GPU, API key, document editor or authoring libraries. It checks
artifact hashes, input hashes, the numerical result tables, reference usage,
native equation count, section geometry and preserved template parts. It does
not replace scientific peer review or visual inspection after new edits.

## Edit and rebuild

The editable text source is `paper/research_2/manuscript.md`. References live in
`sources.json`; the four native equation constructions live in `equation()` in
`src/sp_lense/reporting/second_paper.py`. If changing an equation, update its
Markdown source and native construction together. Figures are generated from
the saved comparison data with ReportLab and Poppler.

Use Python 3.12 and install the optional authoring dependencies:

```sh
python -m pip install -e . -r reproduce/requirements-paper.txt
python -m sp_lense.reporting.second_paper build
```

Poppler must be on PATH, or its binary directory can be supplied through
`SP_LENSE_POPPLER_BIN`, documented in `.env.example`. The CLI does not load `.env`
automatically. The build produces the DOCX and figure PNGs; it does not rewrite
the original publication or run any model/API evaluation.

For the verified Windows export path, use Microsoft Word:

```powershell
./src/sp_lense/reporting/render_manuscript.ps1 -InputDocx paper/research_2/manuscript.docx -OutputPdf paper/research_2/paper.pdf
```

The reference and final manuscript were exported with Word 16.0. The helper opens
only its own read-only document, exports the PDF, and closes its Word instance.
Other office engines or substituted fonts may paginate differently.

Render the PDF into page images with Poppler or pdf2image and inspect every page,
including equations, table wrapping and figure captions. Keep QA images in an
ignored work directory. Only after the new files pass review, update their
manifest and recheck it:

```sh
python -m sp_lense.reporting.second_paper seal
python -m sp_lense.reporting.second_paper audit
```

The seal records artifact identity and the checks performed; it does not indicate
conference acceptance or submission. Native result records remain unchanged.

Implementation and review: [PR #52](https://github.com/Farhad-Davaripour/sp_lense/pull/52).
The completed manuscript snapshot is `51114ea7c31ad1eabfd4821281acd9ed17005f5f`.
All CI checks passed, and a clean clone passed the manuscript audit. The merged
remote feature branch was removed after verification; the study branch remains.
