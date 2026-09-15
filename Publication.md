# Publication options — checked September 14, 2026

**Recommended path:** an interpretability workshop paper, with an arXiv preprint
if compatible with the selected venue. This is an exploratory, single-model,
partly negative case study. No acceptance probability is claimed.

| Route | Status and timing | Fit and tradeoff |
|---|---|---|
| ICLR 2027 interpretability-related workshop, once accepted workshops announce CFPs | Workshop proposals are being solicited; workshop acceptance notification is Nov29,2026. Suggested paper deadline is Feb1,2027, but individual CFPs govern. | Best near-term research-community fit for a short empirical/negative-result paper. No specific workshop acceptance or open paper call is assumed yet. |
| ACL Rolling Review → NAACL 2027 or COLING 2027 | ARR lists Oct12,2026 submission and Dec23,2026 commitment for both venues. | Concrete upcoming review route. ARR is a reviewing service, not publication by itself. Main-conference acceptance will require strong novelty, clear limitations and sound evidence. |
| BlackboxNLP, a future edition | 2026 direct deadline July17 and camera-ready Sept10 have passed. Future edition dates not announced in the checked source. | Strong thematic fit; target a future call rather than submit to the closed2026 cycle. |
| ICLR 2027 main conference | Abstract Sept18,2026; full paper Sept25,2026, AoE. | Open but a stretch for the present scope; do not rush just to meet the imminent deadline. Anonymous submission and author/AI policies apply. |
| arXiv (cs.CL/cs.LG) | Submission service available; endorsement/moderation and source requirements apply. | Useful dissemination alongside a workshop plan. It is a preprint server, **not peer-reviewed conference acceptance**. Several literature sources were found here. |

The Jacobian-lens report also appears on Transformer Circuits, an author-run
research-report series, not an open conference submission venue. ACL Anthology
hosts proceedings after venue acceptance; it is not where one independently
submits an unreviewed paper.

## Official sources

- ICLR CFP: https://iclr.cc/Conferences/2027/CallForPapers
- Workshop schedule/short-track guidance: https://iclr.cc/Conferences/2027/WorkshopGuidelines
- Author instructions: https://iclr.cc/Conferences/2027/AuthorGuidelines
- AI disclosure policy: https://iclr.cc/Conferences/2027/AIPolicyForAuthors
- ARR dates and linked venues: https://aclrollingreview.org/dates
- BlackboxNLP2026: https://blackboxnlp.github.io/2026/
- arXiv submission overview: https://info.arxiv.org/help/submit/index.html

Dates should be rechecked immediately before submission. The ICLR workshop page
contains an inconsistent event-year string elsewhere; use its explicit paper
timeline and the eventual individual workshop CFP rather than guessing event dates.
All listed routes require human author approval before submission. Authors,
affiliations, author accounts, venue formatting and release/license details remain
submission decisions; this package has not been submitted or published.


# Submission notes

The paper is a complete anonymous of the recorded exploratory experiments,
with literature review, methods, results, discussion, limitations,
references and appendices. It is not submitted, accepted or venue-formatted yet.

Before the user approves submission:

1. Confirm human authors, affiliations and contact/author accounts. No authorship
   has been invented in the. The repository license names its copyright
   holder but does not decide conference authorship.
2. Select a venue and apply its exact template/page limit and AI-use policy.
   The generic PDF/LaTeX is not claimed to meet an unchosen venue's format.
3. Review synthetic labels and mechanism grouping, especially the lack of measured
   independent human agreement. Do not call the exposed holdout confirmatory.
4. Review the release for anonymity and third-party asset licenses. The code has
   a root MIT license; model weights and external libraries retain their licenses.
   Do not publish private account metadata, notebook credentials or provenance
   paths containing identity in an anonymous submission.
5. The absence of a matched random-vector baseline, a gated chat-format test,
   multiple model checkpoints and fresh confirmation must remain explicit.

No new inference was run to obtain a more favorable paper result. Figures and
post-hoc family-bootstrap sensitivity were derived from frozen saved records.
The stronger title/claim is about the detection-to-control gap, not a successful
or novel general-purpose shutdown controller. Publication remains the user's
decision and requires approval of the concrete manuscript and destination.
