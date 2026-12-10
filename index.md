---
layout: default
title: Home
---

<div class="course-header">
  <h1>CIS 7000: Designing Multi-agent Systems</h1>
  <p class="subtitle">Spring 2027 | University of Pennsylvania | <strong>PRELIMINARY</strong></p>
  <p class="instructor">Instructor: Professor Lyle Ungar</p>
</div>

## Course Overview

This seminar addresses the design of multi-agent LLM systems: when does splitting a task across
coordinated agents beat a single well-prompted, compute-matched call, and how do you factor the
task in the first place? Today, decisions like task decomposition, agent roles, and
communication topology are made largely by intuition. We'll read the current
multi-agent-systems literature — both theory and deployed systems — then turn to organizational
theory, which has spent sixty years solving the analogous coordination problem for human
organizations, treating its results as testable hypotheses about agent architecture. We close by
examining where the analogy breaks: AI agents' near-zero cost to instantiate or discard has no
human-hiring equivalent, and may push multi-agent systems toward structures transaction costs
never allowed in human firms. Final team projects test these ideas in depth.

## Learning Goals

- Design around **agent heterogeneity**: humans and LLMs of different sizes differ in
  capability, bandwidth, cost, speed, and reliability, so routing, deferral, verification, and
  authority are design decisions
- Separate the three effects that get conflated in multi-agent claims — **compute** (more
  calls/ensembling), **orchestration** (having a coordinator at all), and **specialization**
  (agents that actually differ in role, viewpoint, or access)
- Know the core **decomposition patterns** (functional/role-based, hierarchical, sequential
  pipeline, parallel/ensemble, reciprocal/debate) and their characteristic failure modes
- Use organizational theory — interdependence, network topology, transactive memory,
  contingency theory, the theory of the firm — to generate testable hypotheses about agent
  architecture
- Analyze how multi-agent systems **fail**: correlated failures, tight coupling, and causal
  analysis of failure traces
- Design and run compute-matched experiments that support real inferences about when
  multi-agent systems help

## Course Structure

A weekly three-hour seminar built around discussion of the readings (mandatory attendance), two
problem sets, and a substantial team final project.

## Prerequisites

PhD/MS students. Assumes comfort with LLM APIs and agent frameworks (LangGraph, AutoGen, or
similar) and enough statistics to read a compute-matched experimental design. No
organizational-theory background assumed.

## Grading

| Component | Weight |
|-----------|--------|
| Attendance and Participation | 20% |
| Problem Sets (2) | 30% |
| Final Project | 50% |

- **Attendance and participation.** Attendance is mandatory. Seminars only work if you've done
  the reading and are ready to argue a position, not just listen.
- **Problem sets.** PS1 is individual and scored by exact match. PS2 is done in pairs and graded
  on the quality of the experimental design and the inferences drawn, not on exact match. See
  [Assignments](assignments.html).
- **Final project.** A team project (2–3 students) that is proposed and reviewed partway through
  the semester and presented in week 13. See [Final Project](project.html).

## The Two Pillars (plus a Closing Disanalogy)

1. **MAS foundations (weeks 1–4).** Agents differ: humans and LLMs of different sizes vary in
   capability, bandwidth, cost, speed, and reliability. Given that, when does splitting a task across coordinated agents beat a
   single compute-matched call, and how do you factor the task in the first place?
2. **Organizational theory as an architecture design space (weeks 5–9).** Each idea is chosen
   because it answers, for human teams, a design question that MAS papers currently answer by
   intuition. Which task structures need which coordination mechanisms? Which network
   topologies surface good ideas? What team design predicts performance? When does a rigid
   structure beat a flexible one?
3. **Failure (week 10).** Both pillars turned toward failure: why complex systems, human and
   MAS alike, fail through combinations of small failures rather than single faults, and how
   to analyze a failure after the fact.
4. **The disanalogy (week 11).** AI agents cost almost nothing to "hire" or "fire," a
   structural difference from human organizations that both pillars otherwise treat as
   analogous.

An optional supplement applies both pillars to modeling one mind as a coordinated team of
cognitive modules (digital twins).

## Framing Questions

- **Why use multiple agents instead of a single one?** First, because the agents available are
  not one kind: a cheap fast model, a strong expensive one, a tool, and a human expert call for
  routing work to match them. Beyond that, does the task split into genuinely
  independent pieces, or does bundling it degrade a single agent's effective use of its context?
- **What can MAS learn from organizational theory?** Matching coordination to the type of task,
  brokerage and network topology, transactive memory, and contingency theory.
- **What are the main MAS architectures, and their pros and cons?** Flat, star, pipeline,
  hierarchical, debate, and broker designs, plus dynamic ones that switch structure. Each maps to
  an organizational analog and has a characteristic failure mode.
- **How are MAS similar to and different from human teams?** Coordination costs and the
  advantage of flat structures carry over. Persistent memory, career incentives, and the cost of
  hiring and firing do not.
- **How do multi-agent systems fail?** When are layered safeguards really independent, and when
  do a shared base model or shared context line up the holes?

## Course Logistics

- **Time**: Wednesday, 1:45–4:45 PM
- **Location**: Towne 337
- **Office Hours**: TBD
- **Compute**: Problem sets and the final project require running compute-matched LLM
  experiments. Details on API access will be posted on Canvas.

## Course Policies

- **Readings**: Do the readings before class, starting with two short
  [pre-class readings](topics.html#before-the-first-class) before the first session. Several of
  them (Thompson 1967, Burns & Stalker 1961, Mintzberg 1980, Hackman 1987, Perrow 1984) have no freely available PDF and will come through the
  library or the course Drive.

See the [Schedule](schedule.html) for dates and deadlines,
[Topics & Readings](topics.html) for weekly content, readings, and case studies,
[Assignments](assignments.html) for the problem sets,
[Resources](resources.html) for course infrastructure and the full bibliography, and
[Final Project](project.html) for project tracks and deliverables.
