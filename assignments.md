---
layout: default
title: Assignments
---

## Reading Responses — 20%

Thirteen individual responses, RR01–RR13, each worth **10 points**, due Tuesday at **midnight (11:59 PM) ET** before the corresponding content meeting. Aim for 300–500 words total across the required readings. Use the instructor's prompts and anchor your response to a specific section, figure, or argument. Include an independently reasoned critique, question, or testable extension; a summary alone is insufficient. Each response ends with a high-level thought question that we will discuss in class.

## Weekly Experiments — 30%

**Submit all homework on Canvas**, including project checkpoints that replace weekly homework. For code hosted on GitHub, submit the repository link and exact revision in the Canvas assignment.

Twelve weekly assignments, HW01–HW12, each worth **10 points**. Use LLM coding assistance to run a small experiment requiring a few hours beyond reading. Submit a one-page interpretation, code, and plots; repository submissions must identify the code revision. Homework is individual unless a prompt allows pairs or specifies a team project checkpoint.

Project hand-ins replace that week's standalone experiment; do not submit both. Each member includes a short contribution and interpretation note with team milestone work. After meeting 13, prepare the final project instead of completing an additional experiment. Exact dates and replacement assignments are on the [Schedule](schedule.html).

1. **Think first.** Record your mechanism, operationalization, and prediction
   before coding or asking an LLM to solve the problem. The assigned reading
   can motivate the idea; distinguish your initial reasoning from later revisions.
2. **Compare with prior work.** Explain what the reading already establishes,
   what you are extending or challenging, and one competing explanation.
3. **Vibe-code a discriminating experiment.** Implement a cheap test with a
   baseline and one useful control. Inspect the generated code and scorer.
4. **Diagnose.** Report what happened, why it bears on the mechanism, what remains
   unresolved, and what you would test next.

Submit a one-page write-up, code or a notebook pinned to a revision, a small
result table/plot, and basic cost/run metadata. Plots and code do not count
against the page limit. Reuse and extend a common harness across weeks.

Grade each submission holistically, with no criterion-level point breakdown. A negative result can earn full credit. A diagnosed implementation failure can earn substantial credit if accompanied by a smaller valid test; an unexamined failure does not test the hypothesis. Scientific judgment matters more than code volume or polish.

## Research Method

Use this sequence in class discussion, advance reading responses, weekly experiments, and project reports:

**mechanism → operationalization → prediction → competing explanation → discriminating experiment**

1. **Mechanism:** What process produces the proposed effect? Name the organizational theory and the assumptions that must transfer to agents.
2. **Operationalization:** Which architectural intervention and measured task properties represent that process? Specify what stays fixed.
3. **Prediction:** State a directional or conditional result before seeing the evaluation data. Include a boundary condition or observation that would count against the claim.
4. **Competing explanation:** Identify another mechanism that could produce the same apparent success, such as extra inference, better evidence, or a stronger coordinator.
5. **Discriminating experiment:** Choose a control, ablation, or factorial comparison on which the explanations predict different outcomes. An overall win alone does not identify the mechanism.

| Organizational idea | Architectural hypothesis | Discriminating test |
|---|---|---|
| Thompson: reciprocal interdependence | Adaptive communication helps more as cross-subtask dependencies increase. | Vary dependency density and compare adaptive vs. fixed handoffs at matched resources. Include equal-budget local revision to distinguish coordination from extra attempts. |
| Burt: brokerage | A broker helps by connecting otherwise separated information sources. | Cross low/high information overlap with broker/direct exchange, holding accessible evidence, model capability, and total inference budget fixed. Measure useful information transfer as well as outcome quality. |
| Wegner: transactive memory | Accurate knowledge of expertise improves task routing. | Compare accurate vs. shuffled expertise directories with the same experts, directory length, and routing budget. Measure routing regret against the best available assignment. |
| Burns & Stalker: contingency | Flexible coordination gains relative to fixed procedures as task uncertainty increases. | Test the architecture × uncertainty interaction on held-out tasks, charging for adaptation and comparing with the best fixed architecture selected on development data. |

**Worked example (Wegner).** The proposed mechanism is routing work to the agent that has the relevant expertise. Operationalize it with heterogeneous experts and an expertise directory. Predict that an accurate directory improves routing and task success, particularly when experts differ substantially. A competing explanation is that the routing scaffold merely buys additional inference. Compare accurate and shuffled directories with identical routing calls, directory lengths, experts, and budgets, and include a no-directory baseline. If directory accuracy changes routing regret and downstream success, the result supports the expertise-matching mechanism; a gain shared by both directory conditions does not establish it. This is a proposed experiment, not an established finding.

## Evaluation Expectations

Every empirical assignment and final project must state the question it estimates and follow an appropriately scaled version of this protocol:

1. **Strong baseline.** Give the single-agent system comparable tools, accessible evidence, memory management, iterative execution, and revision. Include a relevant strong fixed architecture or published approach when testing an architectural innovation. Match tuning opportunities and use development data for selection.
2. **Resource accounting.** Compare quality across several budget levels. Report dollars and wall-clock latency separately, plus token counts, model identities, tool calls, and concurrency. Equal tokens are a useful within-model control, not equal compute across heterogeneous models. Charge all workers, coordinators, critics, retries, and failed runs; report both allowed and actual resource use.
3. **Mechanism identification.** Separate roles/models from evidence allocation, and orchestration from extra inference. Use targeted ablations and interactions where feasible. An association between token use and performance does not assign a causal fraction of gains to compute or leave a causal remainder for orchestration.
4. **Evaluation design.** Use paired task instances across conditions, report uncertainty, and distinguish variation across tasks from stochastic repeats of the same task. Freeze prompts and selection rules before held-out evaluation. State the population of tasks to which a claim is intended to generalize. Small pilots establish feasibility, not broad superiority.
5. **Outcome validity.** Prefer mechanically verifiable outcomes and check that the scorer measures task completion. If an LLM judge is necessary, inspect representative judgments and assess relevant biases. Record timeouts and failures rather than silently dropping them.
6. **Reproducibility and failure analysis.** Provide runnable code, fixed configurations, cost logs, and permitted traces. Analyze a documented sample of failures, including evidence against the favored mechanism. A second task family is desirable for broad claims; a tightly scoped claim with a convincing controlled test is acceptable.

Weekly pilots need uncertainty appropriate to their size. Budget curves and multiple task families are not mandatory for every weekly exercise; the final project requires fuller evaluation. Each prompt will specify starter materials and budget limits.

## AI Assistance and Ownership

Write down your initial reasoning before consulting an LLM. Read the assigned material yourself. Tools may clarify terms and help implement experiments; disclose substantial assistance, verify generated code and cited evidence, and be ready to explain the design and results. Reading responses must express your own analysis.
