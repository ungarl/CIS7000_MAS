---
layout: default
title: Final Project
---

## Overview

The final project is the course's main deliverable and 50% of the grade. Teams of 2–3 students
take one of the course's ideas and test it in depth. Teams propose and get feedback partway
through the semester, build over the final weeks, and present in week 13. Most build work happens
outside class. The week 12 in-class work session is a check-in, not the only time you have to
build.

## Timeline

Deliverables are due **Tuesday at midnight**, the night before class.

| Week | Milestone | Deliverable | Due |
|------|-----------|-------------|-----|
| Week 6 | Team Formation | Team members, team name, and the track you're considering | Tue Feb 23 |
| Week 8 | Proposal | 1–2 page proposal; design review in class | Tue Mar 16 |
| Week 11 | Midpoint Check-in | Meet with the instructor/TA; preliminary results | during Week 11 |
| Week 12 | Work Session + Peer Critique | In-class check-in and critique | Wed Apr 14 |
| Week 13 | Presentations | In-class presentation | Wed Apr 21 |
| Finals | Final Report | Written report and code | TBD |

## Project Tracks

You may propose your own project. The tracks below come with a ready-made research question.

1. **Extend the synthetic decomposition study.** Move from PS1 to the variant with dependent
   subtasks, or to a real benchmark. Connect the result to a specific organizational theory's
   prediction.
2. **An architecture motivated by organizational theory.** Build and evaluate one against a naive
   baseline. Examples: dynamic structure switching based on contingency theory, or a
   communication topology optimized for Burt's network constraint.
3. **Theory of the firm.** Design and test a "spot-contracted" MAS, where agents are instantiated
   and discarded per task rather than assigned persistent roles. Compare it to a fixed-role
   baseline. This track follows directly from week 11's argument that hiring costs are near zero.
4. **Failure analysis.** Measure failure correlation in a layered MAS. Does adding a critic or
   verifier agent reduce end-to-end error as much as an independence assumption predicts, and
   does a verifier on a *different* base model help more than one on the same model? Include a
   CAST-style causal analysis of representative failures. This track follows from week 10.
5. **Digital twins.** Implement the five-condition grid (monolithic, compute-matched, and
   specialized-and-gated variants) on [Twin-2K-500](https://arxiv.org/abs/2505.17479). Test
   whether specializing into System 1 and System 2 reduces the hyper-rationality gap on the
   mega-study out-of-sample set. The full pipeline runs manipulation check → estimation →
   out-of-sample A/B test. This is an open research question, and a strong team could make a
   genuine contribution.

## Proposal

The proposal (1–2 pages) should cover:

1. **Question**: What claim about multi-agent architecture are you testing?
2. **Theory**: Which reading motivates it, and what does that theory predict?
3. **Design**: Conditions, baselines, and how you will match compute across them
4. **Evaluation**: Tasks, metrics, and what result would count as support vs. refutation
5. **Plan and budget**: Milestones and estimated API cost

## Final Report

The report should be written as a short research paper: introduction and motivation, related
work, experimental design, results, and discussion. The discussion should state what the result
implies for MAS design and for the organizational theory you tested.

## Evaluation

Projects are evaluated on:
- Clarity and importance of the question
- Quality of the experimental design, especially compute matching and baselines
- Validity of the inferences drawn from the results
- Connection to the course readings
- Quality of the presentation and the write-up
