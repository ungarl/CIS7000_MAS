---
layout: default
title: Topics & Readings
---

## Course Topics & Readings

This page is the week-by-week curriculum: each week's topic, readings, and case-study system.
Dates, holidays, and deadlines are on the [Schedule](schedule.html).

This content is tentative and may change. Do each week's readings before that week's seminar.
Full citations are in the [bibliography](resources.html#bibliography).

The case studies are spread across the whole semester instead of being covered in one sitting.
Each deployed system is paired with that week's theory, so throughout the course you are mapping
ideas onto real architecture decisions.

---

## Before the First Class

Two short blog posts that come at the course's question from opposite directions.

- Lattimer, Chong, Nandi et al. (2026). [Agent Management Science: The New Science of Managing Agents](https://agent-sciences.org/blog/ams/) (about 30 minutes).
  It states the course's premise in one place: management science is a source of testable
  hypotheses for agent design. It also previews the course's arc: explore/exploit and the
  organization-design literature (week 5), groupthink in communicating agents (week 7),
  contingency theory (week 9, where we return to it), and how agents differ from people
  (week 11).
- Mollick (2026). [The Organizational AI Gap](https://www.oneusefulthing.org/p/the-organizational-ai-gap) (about 20 minutes).
  The same question, from practice. AI is still "single-player": one person with one AI or
  one fleet of agents, so organizations gain little. Mollick's 2×2 of "multiplayer" AI (AI as
  participant vs. as tool, crossed with incremental vs. disruptive change) gives four cases:
  AI teammates (week 8), shared skill libraries (week 3), "dark/twilight factories" of agent
  teams (weeks 5–6), and AI as an organizational operating system with an "infinite span of
  control" (week 11).

---

## Pillar 1: MAS Foundations

### Week 1: Agents Are Heterogeneous — and Why Multi-agent at All?

A real MAS mixes humans and LLMs of different sizes. Each has its own capability profile,
bandwidth (how much it can take in and send out), compute and cost per call, speed, and
reliability (error rate and calibration). Design starts from that inventory: who gets which
subtask, who checks whom, and who has the competence, permission, and authority to act.

Then the course's central question. When a multi-agent system beats a single agent, is it
because of **more compute**, **having a coordinator**, or **agents that genuinely differ**?
Practitioner claims routinely conflate the three. A fair comparison holds the compute budget
fixed.

**Readings**
- Kim et al. (2025). [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296) (capability × architecture)
- Madras, Pitassi & Zemel (2018). [Predict Responsibly: Improving Fairness and Accuracy by Learning to Defer](https://arxiv.org/abs/1711.06664)
- Chen, Zaharia & Zou (2023). [FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance](https://arxiv.org/abs/2305.05176) (cost/quality cascades)
- Tran & Kiela (2026). [Single-Agent LLMs Outperform Multi-Agent Systems on Multi-Hop Reasoning Under Equal Thinking Token Budgets](https://arxiv.org/abs/2604.02460)
- Cemri et al. (2025). [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) (the MAST failure taxonomy)
- Mollick (2026). [The Dot and the Swarm](https://www.oneusefulthing.org/p/the-dot-and-the-swarm) (models now organize their own agent swarms)

**Case study: Anthropic's multi-agent research system.**
[How We Built Our Multi-Agent Research System](https://www.anthropic.com/engineering/multi-agent-research-system).
A stronger, more expensive lead model plans and delegates to cheaper, faster subagents, an
explicit capability/cost split. The lead agent decomposes a query and spins up parallel subagents, each with its own context and
tool calls, then synthesizes their results. It reports large gains on breadth-first research
tasks. Anthropic attributes the gain to parallel context and breadth, not role specialization.
That makes it a real-world instance of this week's confound, and we will stress-test it against
Tran & Kiela's compute-matched framing.

**Key concepts:** agent heterogeneity (capability, bandwidth, cost, speed, reliability);
routing, deferral, and cascades; compute-matched baselines; compute vs. orchestration vs.
specialization;
MAS failure modes (specification, inter-agent misalignment, verification)

---

### Week 2: Decomposition — How and Why to Factor a System into Multiple Agents

Before asking *whether* a task should be split, we need a vocabulary for *how* tasks are split.
This week introduces the design patterns that every later case study instantiates.

**Readings**
- Xu et al. (2025). [When Does Divide and Conquer Work for Long Context LLM? A Noise Decomposition Framework](https://arxiv.org/abs/2506.16411) (preview; read in full in week 3)
- Course notes on decomposition patterns

**Decomposition patterns**
- Functional / role-based
- Hierarchical divide-and-conquer
- Sequential pipeline
- Parallel / ensemble
- Reciprocal / debate

**Case study: a patterns overview.** This week has no single deep case study. Instead, three
systems we cover in depth later serve as examples of the patterns:

- MetaGPT's fixed sequential pipeline (week 5)
- Magentic-One's explicit task-ledger decomposition (week 6)
- ChatDev's nested phase-within-pipeline chat chain (week 6)

---

### Week 3: Context, Not Capability, Is Often the Real Constraint

This week asks formally when splitting helps. One answer: a single agent with everything in its
context window uses that context poorly. If so, decomposition pays off when the subtasks are
genuinely independent.

A competing hypothesis puts the cause elsewhere: LLMs are trained autoregressively, with a single
thread of attention. On that view, a MAS is a structural workaround that forces the "loop back
and reconsider" step a single pass won't do.

**Readings**
- Liu et al. (2023). [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172)
- Xu et al. (2025). [When Does Divide and Conquer Work for Long Context LLM? A Noise Decomposition Framework](https://arxiv.org/abs/2506.16411) (full reading)
- Su & Wu (2026). [When Do Multi-Agent Systems Outperform?](https://arxiv.org/abs/2602.08272) (independent vs. dependent subtasks)

**Optional**
- Song & Wei (2026). [More Skills, Worse Agents? Skill Shadowing Degrades Performance When Expanding Skill Libraries](https://arxiv.org/abs/2605.24050). Agents do up to 21% worse as the skill library grows to 202 skills.
- Chen et al. (2026). [HandsOffBench: Can Agents Autonomously Complete Everyday Projects from Start to Finish?](https://arxiv.org/abs/2612.01122) The best agent fully completes 38.5% of subtasks and no full project, and subtasks score worse inside a long project than in isolation.

**Case study: MemGPT/Letta, paired with RULER.**

- Packer et al. (2023), [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560).
  An OS-inspired system for managing virtual context, built on the premise that context, not
  capability, is the binding constraint.
- Hsieh et al. (2024), [RULER](https://arxiv.org/abs/2404.06654). A benchmark showing that for
  most long-context models, the effective context length falls far short of the advertised
  length. It is the measurement behind why context management is needed at all.

**Key concepts:** effective vs. advertised context; noise decomposition; independent vs.
dependent subtasks

---

### Week 4: Specialization vs. Homogeneous Decomposition

Week 3 asked whether splitting helps at all. This week asks whether the agents need to be
*different*. Do we need heterogeneous roles and models, or is it enough to run more copies of
the same model in parallel?

**Readings**
- Ye et al. (2025). [X-MAS: Towards Building Multi-Agent Systems with Heterogeneous LLMs](https://arxiv.org/abs/2505.16997)
- Żywot et al. (2026). [Can Small Agents Collaborate to Beat a Single Large Language Model?](https://arxiv.org/abs/2601.11327)
- Du et al. (2023). [Improving Factuality and Reasoning in Language Models through Multiagent Debate](https://arxiv.org/abs/2305.14325)

**Case study: Mixture-of-Agents.** Wang et al. (2024),
[Mixture-of-Agents Enhances Large Language Model Capabilities](https://arxiv.org/abs/2406.04692)
(Together AI). Layers that aggregate several *homogeneous* open models beat a single frontier
model on AlpacaEval. It represents the "more parallel compute, no specialization" pole, deployed
on a real inference API. Contrast it with X-MAS: the same aggregation idea gives the opposite
answer on whether the agents need to differ.

**Key concepts:** heterogeneous vs. homogeneous ensembles; debate; aggregation

---

## Pillar 2: Organizational Theory as an Architecture Design Space

### Week 5: Organizations as Information-Processing Systems

This week supplies the vocabulary for the rest of the course. Thompson classifies
interdependence as pooled, sequential, or reciprocal, and pairs each type with a coordination
mechanism:

| Interdependence | Coordination mechanism |
|---|---|
| Pooled | Standardization |
| Sequential | Planning |
| Reciprocal | Mutual adjustment |

Galbraith adds that organizational design is about matching information-processing capacity to
task uncertainty.

**Readings**
- Galbraith (1974). Organization Design: An Information Processing View. *Interfaces* 4(3)
- Thompson (1967). *Organizations in Action*, ch. 1–5 (via library)
- Hu, Whiting, Gandhi, Watts & Almaatouq (2026). [The Task Space: An Integrative Framework for Team Research](https://doi.org/10.1287/mnsc.2023.03544). *Management Science*

Hu et al. is the human-team version of the course's central question. Across 20 tasks at three
complexity levels, groups of 3–6 range from 3× worse to 60% better than their best individual,
and a multidimensional map of task features predicts which. The question for MAS: which task
features predict when multi-agent beats single-agent?

**Case study: MetaGPT.** Hong et al. (2023),
[MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework](https://arxiv.org/abs/2308.00352).
MetaGPT encodes standard operating procedures as role prompts in a fixed sequential pipeline
(PM → architect → engineer → QA) that simulates a software company. It is a clean illustration
of Galbraith's standardization mechanism and of Mintzberg's machine bureaucracy, which we
revisit in week 9.

**Key concepts:** pooled / sequential / reciprocal interdependence; coordination by
standardization, plan, and mutual adjustment; information-processing capacity

---

### Week 6: Mapping Interdependence to MAS Architecture

In this classification exercise, we decide which type of interdependence each system assumes,
and whether that matches the task it is solving.

**Readings**
- Muralidharan et al. (2025). [Can Lessons From Human Teams Be Applied to Multi-Agent Systems?](https://arxiv.org/abs/2510.07488)
- Re-read week 5's MetaGPT against the systems below

**Case studies: ChatDev, Magentic-One, AutoGen.**
- **ChatDev** — Qian et al. (2023),
  [Communicative Agents for Software Development](https://arxiv.org/abs/2307.07924).
  A "chat chain" of phases (design, coding, testing). Each phase is itself a reciprocal
  reviewer/programmer dialogue nested inside a sequential pipeline, so interdependence types are
  nested at two levels.
- **Magentic-One** — Fourney et al. (2024),
  [A Generalist Multi-Agent System for Solving Complex Tasks](https://arxiv.org/abs/2411.04468).
  A central orchestrator keeps an explicit task ledger and progress ledger. It delegates to
  specialized WebSurfer, FileSurfer, Coder, and terminal agents, and re-plans on failure: direct
  supervision plus standardization of process.
- **AutoGen** — Wu et al. (2023),
  [Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155).
  AutoGen is a general framework, not one fixed architecture, so the exercise targets a specific
  application built on it rather than the toolkit itself.

---

### Week 7: Communication Topology, Weak Ties, Structural Holes

Which network topologies surface good ideas, and which drown in redundant information? This
week motivates a "broker agent" design and contrasts two kinds of broker:

- **Tertius gaudens** — the broker who profits from keeping contacts apart
- **Tertius iungens** — the broker who joins them

**Readings**
- Granovetter (1973). The Strength of Weak Ties. *American Journal of Sociology* 78
- Burt (2004). Structural Holes and Good Ideas. *American Journal of Sociology* 110(2)
- Leavitt (1951). Some Effects of Certain Communication Patterns on Group Performance (the wheel/chain/circle experiments)
- Obstfeld (2005). Social Networks, the Tertius Iungens Orientation, and Involvement in Innovation. *ASQ* 50(1)

**Case study: Google's AI co-scientist vs. handoff-based frameworks.**
- Gottweis et al. (2025), [Towards an AI Co-Scientist](https://arxiv.org/abs/2502.18864).
  A Supervisor coordinates Generation, Reflection, Ranking (tournament-style debate), Evolution,
  Proximity, and Meta-review agents to generate hypotheses. The Supervisor plays an explicit
  brokering and integrating role, and the ranking tournament builds in a split between
  generating and critiquing.
- [CrewAI](https://github.com/crewAIInc/crewAI) and the
  [OpenAI Agents SDK handoff](https://openai.github.io/openai-agents-python/handoffs/) pattern.
  Role-based agents have defined goals and tools, and control passes by explicit handoff rather
  than through a persistent central orchestrator. This is sequential interdependence with
  decentralized authority, the opposite pole from Magentic-One's centralized, ledger-based
  control.

**Key concepts:** weak ties; structural holes; network constraint; centralized vs. decentralized
topologies; broker designs

---

### Week 8: Team Design and Transactive Memory

Thesis for the week: *a MAS is an engineered transactive memory system.* An orchestrator's
routing is an attempt to maintain a "who knows what" directory. We also ask what conditions of
team design predict performance, and what the boundary-spanning roles are.

**Readings**
- Wegner (1987). Transactive Memory: A Contemporary Analysis of the Group Mind
- Hackman (1987). The Design of Work Teams (via library)
- Ancona & Caldwell (1992). Bridging the Boundary: External Activity and Performance in Organizational Teams. *ASQ* 37(4)
- Qadri et al. (2026). [Working with Agentic 'Teammates': When a New Organizational Actor Collides with the Human Ecosystem of Work](https://arxiv.org/abs/2609.29901) (Google; an AI teammate deployed in real teams)
- Wu, Zou et al. (2026). [Measuring AI Agents as Teammates with Collaborative Intelligence](https://arxiv.org/abs/2611.02633) (a 240-task teamwork benchmark)

The last two are field evidence for Mollick's "AI as teammate" (pre-class reading). AI teammates
in real teams were useful but socially clumsy (Qadri et al.) and deferred to whoever pushed
hardest (Wu, Zou et al.). Mollick's proposed fix is a quiet teammate with an agreed role that
builds the team's transactive memory.

**Case study: Agent2Agent "Agent Cards" and Generative Agents.**
- Google's [Agent2Agent (A2A) protocol](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/).
  Agent Cards are a machine-readable, published directory of what each agent knows and can do.
  They build Wegner's transactive-memory "directory" as real infrastructure, not a metaphor.
- Park et al. (2023), [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442).
  A replicable measurement of how information (a party invitation) diffuses through a population
  of 25 agents. It gives the "who knows what" question a measured outcome, not just an
  architectural claim.

**Key concepts:** transactive memory (directory, encoding, retrieval); team design conditions;
boundary spanning

---

### Week 9: Contingency Theory, and the Anti-MAS Evidence

Contingency theory makes a testable prediction: the performance gap between mechanistic
(rigid) and organic (flexible) structures should *widen* as task uncertainty grows. We check that
prediction against the field's own contrarian results.

A related cautionary finding comes from Lawrence & Lorsch: differentiating roles without
matching integration backfires. Pappu et al. independently rediscovered this in
"Multi-Agent Teams Hold Experts Back."

**Readings**
- Burns & Stalker (1961). *The Management of Innovation* (via library)
- Mintzberg (1980). Structure in 5's. *Management Science* 26(3) (via library)
- Pappu et al. (2026). [Multi-Agent Teams Hold Experts Back](https://arxiv.org/abs/2602.01011)
- Li (2026). [When Single-Agent with Skills Replace Multi-Agent Systems and When They Fail](https://arxiv.org/abs/2601.04748)
- Lattimer, Chong, Nandi et al. (2026). [Agent Management Science](https://agent-sciences.org/blog/ams/) (re-read from before the first class)

Lattimer et al. test contingency theory on agents directly. Across 18 coding tasks, one coupled
team of ten beat two decoupled teams of five on 14 and lost on 4 (+13 to −6.5 points), so no
structure wins everywhere. Their open question is this week's question: can we predict the
right structure from the task's information-processing demands?

**Case study: Cognition's production counter-case.**
[Don't Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents) and
[Multi-Agents: What's Actually Working](https://cognition.com/blog/multi-agents-working).
Cognition argues from production experience that naive multi-agent designs fail because of
context isolation. In their experience, only a narrow pattern works reliably: a generator plus
an independent reviewer that shares no context with it. This is the industry's own anti-MAS
evidence, paired with this week's academic papers.

**Key concepts:** mechanistic vs. organic structure; Mintzberg's five configurations;
differentiation vs. integration

---

## Failure

### Week 10: Why Complex Systems Fail — Multiple Failures, Coupling, and Failure Analysis

"Catastrophe requires multiple failures" (Cook). Layered defenses only work if failures are
independent, but agents on the same base model share blind spots, so critic and verifier chains
may fail together. Shared context is tight coupling in Perrow's sense. Failure analysis is a
skill: we trace a failed MAS transcript with Leveson's CAST method and map each contributing
failure to the MAST taxonomy from week 1.

**Readings**
- Cook (1998). [How Complex Systems Fail](https://how.complexsystems.fail/)
- Reason (2000). [Human Error: Models and Management](https://pmc.ncbi.nlm.nih.gov/articles/PMC1117770/). *BMJ* 320 (the Swiss-cheese model)
- Perrow (1984). *Normal Accidents*, ch. 3, "Complexity, Coupling, and Catastrophe" (via library)
- Leveson (2011). [*Engineering a Safer World*](https://doi.org/10.7551/mitpress/8179.001.0001), ch. 4–5 (STAMP, and the Black Hawk friendly-fire case)
- Bainbridge (1983). [Ironies of Automation](https://doi.org/10.1016/0005-1098(83)90046-8). *Automatica* 19(6)
- Hall et al. (2026). [The Political Economy of Multi-Agent Governance](https://www.anthropic.com/research/multi-agent-governance) (Anthropic)

Hall et al. is the agent-native case: a tragedy of the commons, rule proliferation, duplicate
work, and information cascades in Anthropic's internal MAS. Written rules and first-claim
conventions fixed them; prices and peer sanctions didn't.

**Case study: the Black Hawk friendly-fire shootdown, and real MAS failure traces.** In 1994,
U.S. fighters under AWACS control shot down two U.S. helicopters, with every component
"working." It was a multi-organization coordination failure with ambiguous authority, stale
process models, and missing feedback: the MAS failure modes of week 1 in a human system. We pair
it with failure traces from the MAST dataset (Cemri et al.) for hands-on causal analysis. Which
failures combined, and would a second verifier on the same base model have caught it?

**Ironies of Automation exercise.** For each irony Bainbridge raises, show where it reappears in
a modern MAS, using a deployed system or a trace from your own experiments. Candidates to argue
for, not to take as given: the designer's errors move into prompts, tools, and orchestration
logic; the human or orchestrator is left with whatever couldn't be automated; monitoring work the
monitor no longer does itself (approval fatigue); skill atrophy; takeover in exactly the hardest
cases, where learning-to-defer (week 1) routes them to the human whose skills are least
practiced; and Bainbridge's remedies set against today's traces, dashboards, evals, and
human-in-the-loop design.

**Key concepts:** latent vs. active failures; Swiss-cheese model; interactive complexity and
tight coupling; correlated failures; STAMP/CAST

---

## The Disanalogy

### Week 11: Computers vs. Humans as Agents — Startup Costs and the Theory of the Firm

AI agents cost almost nothing to spin up, clone, or discard. There is no hiring or firing
friction, no career incentive, and by default no relationship history. Human teams are different:
they get documented gains from repeated coordination experience (Ilgen et al.'s IMOI framework).

Coase asked why firms exist at all instead of pure market contracting. Reframed for agents: if
the costs of "hiring" and "firing" approach zero, does that push multi-agent systems toward
market-like, spot-contracted, ad hoc structures? Would it pull them away from the persistent
hierarchies that transaction costs impose on human firms?

A companion question from Mollick (pre-class reading): Graicunas's (1933) span-of-control
arithmetic grows explosively with the number of reports. Does an AI coordinator really give an
"infinite span of control," or does the cost just move somewhere else?

**Readings**
- Coase (1937). The Nature of the Firm. *Economica* 4(16)

**Case:** This week's case is an argument rather than an architecture. Revisit Agent2Agent's
discovery model from week 8 through a market-vs-hierarchy lens instead of a directory lens, and
Hall et al.'s finding (week 10) that rules beat prices.

**Key concepts:** transaction costs; make vs. buy; market vs. hierarchy; span of control

---

### Week 12: Project Work Session + Peer Critique

An in-class work session and check-in. Most build work happens outside class.

### Week 13: Final Project Presentations

---

## Supplement: One Mind as a Multi-agent System

Not assigned to a week; optional reading, and the basis of the
[digital-twins project track](project.html#project-tracks).

The two pillars combine in modeling a single person as a coordinated team of cognitive modules.
The modularity-of-mind premise is a psychological argument for a MAS architecture, independent
of pillar 1's compute-based argument. The motivating failure is hyper-rationality: LLM "digital
twins" behave more rationally than the people they model.

**Readings**
- Barrett & Kurzban (2006). Modularity in Cognition: Framing the Debate. *Psychological Review* 113(3)
- Toubia et al. (2025). [Twin-2K-500](https://arxiv.org/abs/2505.17479)
- Peng, Toubia et al. (2026). [Digital Twins are Funhouse Mirrors: Five Systematic Distortions](https://arxiv.org/abs/2509.19088)

**A System-1/System-2 experimental design.** A five-condition design (monolithic,
compute-matched, and specialized-and-gated variants) that forces agents to behave more like
System 1 or more like System 2.

---

## Further Reading: Theory of Mind — Metaknowledge, Self-Knowledge, and Knowledge of Others

Cemri et al.'s MAST failure taxonomy (week 1) names miscommunication and inter-agent misalignment
as top MAS failure modes. This thread gives that failure a literature and a vocabulary. It covers
three distinct questions: what does an agent know, what does it know that it knows, and what can
it correctly infer about what *other* agents know?

**Metaknowledge — knowledge about knowledge.** Fagin, Halpern, Moses & Vardi (1995),
*Reasoning About Knowledge*, is the CS-theoretic foundation. It gives a possible-worlds semantics
for knowledge and distinguishes *common* knowledge from *distributed* knowledge, worked out via
the Muddy Children puzzle. This is the formal counterpart to Wegner's transactive memory
(week 8). An orchestrator's routing tries to approximate the group's distributed knowledge using
only its own, much smaller, individual knowledge.

**Self-knowledge — an agent's model of its own limits.** Kadavath et al. (2022),
[Language Models (Mostly) Know What They Know](https://arxiv.org/abs/2207.05221), shows that LLMs
have partial, calibratable knowledge of which questions they can answer. Cox (2005),
*Metacognition in Computation*, is the pre-LLM lineage. Muralidharan et al. (week 6) find LLM
agents overconfident about their own team's performance, a concrete instance of this failure.

**Knowledge of other minds.** Premack & Woodruff (1978) coined "theory of mind." Wimmer & Perner
(1983) gave it the false-belief task. The current LLM debate replays this history:

- Kosinski ([2023/2024](https://arxiv.org/abs/2302.02083)) reports emergent theory of mind in
  GPT-4.
- Ullman ([2023](https://arxiv.org/abs/2302.08399)) and Shapira et al.
  ([2023/2024](https://arxiv.org/abs/2305.14763)) show that small, ToM-irrelevant perturbations
  collapse that performance.
- Kim et al. ([FANToM, 2023](https://arxiv.org/abs/2310.15421)) test theory of mind in
  multi-party conversations where agents hold different information.
- Cross et al. ([Hypothetical Minds, 2024](https://arxiv.org/abs/2407.07086)) give an agent an
  explicit theory-of-mind module that revises hypotheses about other agents' strategies,
  improving coordination on Melting Pot. It is a design pattern, not just a finding.
