---
# Project page → /projects/next-token-paradox/
# Field reference: see the comment at the top of i-think-therefore-it-is.md.
# Updated November 2026: the project is now a study of how a model's
# reasoning is organized (chain of thought vs. dialogue, proposer–evaluator,
# information sharing). The title predates this; consider renaming.
title: "The Next-Token Paradox: From Language Prediction to Autonomous Agency"
short_title: "The Next-Token Paradox"
order: 3
status: "Protocol complete · pilot under way"
question: "Could the same base model make better decisions, for the same compute, if its reasoning were organized differently?"
blurb: "Whether one base model makes better decisions, for the same compute, when its reasoning is organized like human argument."
summary: "Language models now decide by writing a private chain of thought before they answer. Psychology suggests this may not be the best design: human reasoning works poorly alone and well in argument, and people judge others’ reasoning more strictly than their own. This study asks whether one base model can make better decisions, for the same compute, by organizing its reasoning differently: as two voices in dialogue, as a proposer with a separate evaluator, or as agents who must share private facts before deciding."
researchers: []
description: "Research at the Center for Intelligence and Human Affairs on whether organizing a language model's reasoning like human argument yields better decisions for the same compute."
---

## Motivation

Asked to make a decision, such as choosing a tool, a language model usually writes a private paragraph of reasoning before it answers. This solitary scratchpad, chain of thought, has become the default way models decide.

Research in psychology suggests it may not be the best design. Human reasoning works poorly alone and well in argument, and people judge someone else’s reasoning more strictly than their own. The study asks whether the same holds for models: whether a company with one base model could get better decisions from the same compute by organizing that model’s reasoning differently.

## Design

The study compares reasoning designs grounded in psychology and neuroscience, including:

- two voices in dialogue;
- a proposer with a separate evaluator; and
- agents who must share private facts before they decide.

Every design is matched in inference compute and compared against plain majority voting. Scaling trends are fitted over model size and compute within a single model family (Qwen3).

## Theory

The project proposes a theory of computational complementarity, which predicts when an organization of the same model can outperform majority voting. The protocol sets out seven hypotheses derived from this framework.

<p class="note">The full protocol is complete. A pilot study is under way and its results are pending.</p>
