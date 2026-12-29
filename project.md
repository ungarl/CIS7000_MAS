---
layout: default
title: Final Project
---

## Overview

Teams of 2–3 students test an organizational mechanism in depth. The final project is **40%** of the course grade, assessed with one holistic score out of **10 points**, including the presentation and final report. Informative negative results are welcome.

Use the CIS6220 checkpoint sequence: team formation, scoping meeting, proposal, midpoint check-in, draft report, presentations, and revised final report. Checkpoint hand-ins replace weekly homework and receive homework credit; they are not additional final-project grades. Each member supplies a short contribution and interpretation note with team milestone submissions.

**Submit all project deliverables on Canvas**, including checkpoint hand-ins, presentation slides, and the final report and artifact. For code hosted on GitHub, submit the repository link and exact revision in Canvas.

## Timeline

All submission times are ET; "midnight" means 11:59 PM on the listed date.

| Checkpoint | Date | Deliverable |
|---|---|---|
| Team formation | Feb 16, midnight | HW04: team name, members, and 1–2 paragraphs of initial interests |
| Scoping meeting | Feb 24–Mar 2 | 15-minute meeting with the instructor before writing the proposal; no extra graded hand-in |
| Proposal | Mar 16, midnight | HW07: one-page proposal |
| Midpoint check-in | Mar 29–30, 10 AM–noon; record due Mar 30, midnight | HW09: 15-minute team meeting with the instructor (Zoom or 420C AGH), results so far, main uncertainty, and agreed next steps |
| Draft report | Apr 20, midnight | HW12: coherent draft and runnable artifact; receive written feedback outside class |
| Presentations | Apr 28, in class | Slides due 1:45 PM; time slots depend on team count |
| Final report and artifact | **May 4, midnight** | Revised report, reproducible code, and response to feedback |
| Final survey | May 4, midnight | Short course survey; counts toward weekly survey participation |

Meeting 13 on April 21 remains a normal content class. Project feedback and team meetings take place outside class. The final report follows presentations so teams can incorporate feedback.

## Project Tracks

You may propose your own project. The tracks below come with a ready-made research question.

1. **Extend the synthetic decomposition study.** Extend a weekly decomposition experiment to the variant with dependent
   subtasks, or to a real benchmark. Connect the result to a specific organizational theory's
   prediction.
2. **An architecture motivated by organizational theory.** Build and evaluate one against a strong single-agent system and relevant fixed architecture. Examples: dynamic structure switching based on contingency theory, or a
   communication topology optimized for Burt's network constraint.
3. **Theory of the firm.** Design and test a "spot-contracted" MAS, where agents are instantiated
   and discarded per task rather than assigned persistent roles. Compare it to a fixed-role
   baseline. This track follows directly from meeting 12's argument that hiring costs are near zero.
4. **Failure analysis.** Measure failure correlation in a layered MAS. Does adding a critic or
   verifier agent reduce end-to-end error as much as an independence assumption predicts, and
   does a verifier on a *different* base model help more than one on the same model? Include a
   CAST-style causal analysis of representative failures. This track follows from meeting 11.
5. **Digital twins.** Implement the five-condition grid (monolithic, compute-matched, and
   specialized-and-gated variants) on [Twin-2K-500](https://arxiv.org/abs/2505.17479). Test
   whether specializing into System 1 and System 2 reduces the hyper-rationality gap on the
   mega-study out-of-sample set. The full pipeline runs manipulation check → estimation →
   out-of-sample A/B test. This is an open research question, and a strong team could make a
   genuine contribution.

## Proposal

One page covering the question, motivation, related work, organizational mechanism, approach, evaluation, and compute/data needs. State the prediction, strongest single-agent baseline, competing explanation, and discriminating control. Consult late-semester readings early if they motivate your project.

## Final Report and Artifact

Write a short research paper: abstract, introduction, related work, methods, experiments, discussion and limitations, and conclusion. Explain what the evidence changes about the motivating organizational theory and the architecture-selection claim. Report length will be specified in the final prompt.

Include runnable code, fixed configurations, model identifiers, run dates, prompts, benchmark versions, cost logs, and permitted traces. State contributions and substantial AI assistance. Freeze evaluation choices before held-out testing; distinguish pilot evidence from generalization claims.

## Evaluation

One holistic score out of 10 considers the clarity of the question, connection to organizational theory, strength of baselines and controls, validity and scope of the conclusions, reproducibility, response to feedback, and communication. There are no criterion-level point allocations. Follow the [evaluation protocol](assignments.html#evaluation-expectations).
