---
layout: default
title: Home
---

# CIS 7000-001: Designing Multi-agent Systems

**Spring 2027 · University of Pennsylvania · Preliminary**

Instructor: Professor Lyle Ungar

Wednesdays, 1:45–4:45 PM · Towne 337 · Office hours: Wednesdays 11 AM–12 PM, 420C AGH

## Course Overview

This PhD-level seminar asks when a coordinated multi-agent LLM system beats a strong single-agent system, and how to predict the right architecture for a new task. Both systems may use tools, iterative execution, memory management, and revision. We distinguish gains from compute, orchestration, specialization, and information allocation. Organizational theory is a central source of mechanisms and testable hypotheses: how interdependence shapes coordination, how networks distribute information, how teams learn who knows what, and how structure should change with uncertainty. We translate those ideas into architectural interventions, identify competing explanations, and test predictions on held-out tasks. We close by examining where the human analogy breaks, including which transaction costs disappear or persist when agents are cheap to instantiate. Final projects develop and test an architecture-selection claim, with informative negative results valued alongside positive ones.

## Prerequisites and Learning Goals

CIS 7000 special-topics seminar for PhD students and research-oriented MS students. Assume comfort with LLM APIs or agent frameworks, basic algorithms and probability, and statistical reasoning about paired experiments and uncertainty. No organizational-theory background is assumed.

By the end of the course, students should be able to:

- Represent a MAS through its task dependencies, local information, communication protocol, and decision rights.
- Translate an organizational mechanism into an architectural intervention and a falsifiable prediction, stating which assumptions transfer from people to agents.
- Derive and critique simple models of coordination cost, information loss, routing, and correlated failure.
- Compare architectures against strong baselines under explicit resource constraints and evaluate generalization to held-out tasks.
- Produce a reproducible research artifact and explain what its results change about the motivating theory.

## Course Structure

Fourteen three-hour meetings: 13 content classes and final presentations on April 28. Organizational theory supplies mechanisms that we operationalize and test through weekly experiments. Meeting 13 (April 21) is a full content class on organizational design synthesis and architecture selection; project feedback happens outside class.

**mechanism → operationalization → prediction → competing explanation → discriminating experiment**

## Grading

| Component | Weight |
|---|---:|
| Advance reading responses | 20% |
| Weekly vibe-coded experiments / project checkpoints | 30% |
| Final project | 40% |
| Seminar participation and peer critique | 8% |
| Weekly survey participation | 2% |

Each assignment receives one holistic score out of **10 points**, without criterion-level point allocations. Project checkpoints replace that week's homework. The final project receives one integrated score, including the presentation and final report. **No midterm or final exam.**

**Attendance:** You may miss up to two of the 14 class meetings without an attendance penalty; no explanation is required or expected.

Attendance is recorded in A-plus. Participation reflects preparation, engagement with evidence, constructive peer critique, and listening—not frequency of speaking.

## Weekly Cadence and Infrastructure

Reading responses are due Tuesday at **midnight (11:59 PM) ET** before meetings 1–13; the preceding meeting's homework and weekly survey are due at the same time. No class or deadline during spring break. Final project preparation replaces standalone homework after meeting 13.

This webpage holds the syllabus, schedule, reading links, slides, and assignment specifications; GitHub holds code. Ed Discussion (linked from the Canvas course menu) handles course questions and discussion. Canvas handles submissions, grades, announcements, A-plus attendance, and restricted readings through Course Materials @ Penn Libraries. **Hand in all homework and final-project deliverables on Canvas.** A course Google Drive holds handouts and sign-up sheets; its link is shared with enrolled students. Canvas and code links will be added when available.

Before the first class, read Lattimer et al., [Agent Management Science](https://agent-sciences.org/blog/ams/); Mollick's [The Organizational AI Gap](https://www.oneusefulthing.org/p/the-organizational-ai-gap), [Kim et al. (2025)](https://arxiv.org/abs/2512.08296), and [Tran & Kiela (2026)](https://arxiv.org/abs/2604.02460) are optional. Submit RR01 by January 19 at midnight (11:59 PM) ET.

See [Schedule](schedule.html), [Topics & Readings](topics.html), [Assignments](assignments.html), [Final Project](project.html), and [Resources](resources.html).
