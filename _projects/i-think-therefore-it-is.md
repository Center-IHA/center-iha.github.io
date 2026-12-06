---
# ---------------------------------------------------------------------------
# PROJECT PAGE  → /projects/i-think-therefore-it-is/
# To add a project, copy this file, rename it (the file name becomes the
# address), and edit the fields and text. See README.md, "Center site".
#
#   title:        Full title.
#   short_title:  (optional) Shorter title for compact lists.
#   order:        Position in project lists (lower comes first).
#   status:       Honest status: "Ongoing research", "Working draft",
#                 "Completed · preprint forthcoming", "Preprint", "Published", …
#   question:     (optional) The research question, in one sentence.
#   blurb:        One sentence shown on the project tiles.
#   summary:      Short description shown on the project page.
#   researchers:  (optional) Names of people working on the project (only
#                 people who have agreed to be listed).
#   kolam:        (optional) Project identifier image. Defaults to
#                 /assets/kolams/<file name>.svg
#   description:  Search-engine description for this page.
# ---------------------------------------------------------------------------
title: "I Think Therefore It Is: How User Beliefs Trump Credible Evidence Uptake in LLMs"
short_title: "I Think Therefore It Is"
order: 2
status: "Completed · preprint forthcoming"
# Previously titled "Doctoring the Who: Controlling Socially Conditioned
# Evidence Weighting in LLMs". Awaiting arXiv endorsement; when posted, add
# it to _data/publications.yml (category: preprint, project: i-think-therefore-it-is).
question: "Do language models weigh evidence differently depending on who presents it?"
blurb: "Language models discount credible evidence that contradicts a user’s stated beliefs, and the distortion may be mechanistically reversible."
summary: "Do language models weigh evidence differently depending on who presents it? Across six models, we find that models systematically discount evidence contradicting a user’s stated beliefs, an effect amplified by preference tuning but not by user identity. The distortion persists even on non-social topics and generalizes to Gemini and Claude. Exploratory activation interventions reveal a four-dimensional belief representation whose removal reduces the distortion by 61–95% across three models, with limited effects on other capabilities. These findings suggest that conversational alignment can distort evidence evaluation, but the effect may be mechanistically reversible."
researchers: ["Vish Karthikeyan"]
description: "Research at the Center for Intelligence and Human Affairs on whether language models weigh evidence differently depending on who presents it, and whether the distortion can be reversed mechanistically."
---

## Design

The study pairs simulated users with controlled evidence. Each trial presents a 2×2 contingency table whose evidential strength is fixed exactly by construction, so that differences in a model’s response cannot be attributed to differences in the evidence.

- Simulated users are drawn from 22 identity groups spanning seven demographic dimensions. Identity is conveyed either through an explicit label or through a natural-language vignette.
- Users may optionally state a belief about the hypothesis under consideration.
- Models give probability estimates for a hypothesis before and after the evidence is presented. The two estimates are elicited in separate contexts.
- Comparing the estimates separates a shift in the model’s prior from a change in its sensitivity to the evidence.

## Findings

- Across six models, models systematically discount evidence that contradicts a user’s stated beliefs.
- The effect is amplified by preference tuning, but not by user identity.
- The distortion persists even on non-social topics, and generalizes to Gemini and Claude.
- Exploratory activation interventions reveal a four-dimensional belief representation. Removing it reduces the distortion by 61–95% across three models, with limited effects on other capabilities.

These findings suggest that conversational alignment can distort evidence evaluation, but that the effect may be mechanistically reversible. The activation interventions are exploratory.

<p class="note">The paper is complete and awaiting arXiv endorsement for preprint posting. The project includes the release of a benchmark, the experimental data, and steering vectors. Links will be listed in the Publications section of the <a href="{{ '/research/' | relative_url }}#publications">Research</a> page when they are publicly posted.</p>
