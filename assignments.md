---
layout: default
title: Assignments
---

## Problem Sets

The course has two problem sets, together worth 30% of the grade. Both involve running LLM
experiments that are **compute-matched**. "We built X and it seemed to work" is not a result. A
result compares conditions at equal compute and draws only the inferences the design supports.
See the [Schedule](schedule.html) for release and due dates.

### Problem Set 1 (individual): The Synthetic Decomposition Harness

Run the synthetic decomposition harness (conditions A–E) on a provided library of transforms,
and produce the plot of accuracy vs. *k* and confusability. Scoring is by exact match, so no LLM
judge is needed.

This problem set puts weeks 2–4 into practice: when does splitting a task across agents help,
and is the gain due to compute, orchestration, or specialization?

### Problem Set 2 (pairs): Testing an Organizational-Theory Claim

Pick one organizational-theory paper from weeks 5–9. Implement and test the specific
architectural claim it makes, for example:

- a broker agent (Burt; Obstfeld)
- a mechanistic vs. organic pipeline (Burns & Stalker)
- transactive-memory routing (Wegner)

Write it up as a compute-matched A/B comparison. Grading is on the quality of the experimental
design and the inferences drawn, not on exact match.

## Using LLMs

You are expected to use coding assistants to build harnesses and agents. You are responsible for
the experimental design, for confirming that comparisons really are compute-matched, and for
every claim in your write-up.
