---
name: research-idea-development
description: Strengthen an early-stage research idea, generate credible research directions, evaluate and rank them, and recommend the most promising options with clear reasoning. Use when exploring, refining, positioning, or selecting a research project, thesis, paper, or grant idea.
---

# Research Idea Development

## Purpose

Help the user turn an initial research thought into a rigorous, feasible, distinctive, and publishable research direction.

Do not merely brainstorm a long list of topics. Work as a critical research collaborator: clarify the underlying question, identify the knowledge gap, generate meaningfully different directions, assess their strengths and risks, and recommend the best options with explicit reasoning.

The goal is to help the user make a better research decision—not to validate every idea.

## Core principles

1. **Understand before expanding.** Identify what the user is actually trying to investigate before proposing directions.
2. **Be intellectually honest.** Distinguish established results, plausible hypotheses, speculative ideas, and open questions.
3. **Prioritize research contribution.** A topic is not novel merely because two fields or methods are combined.
4. **Prefer precise questions.** Convert broad interests into answerable research questions and testable claims.
5. **Balance ambition and feasibility.** Consider mathematical difficulty, data, hardware, software, time, expertise, and evaluation requirements.
6. **Generate diverse directions.** Explore different kinds of contributions rather than producing superficial variations of one idea.
7. **Recommend, do not just enumerate.** Rank the strongest options and explain the trade-offs.
8. **Make uncertainty visible.** Flag assumptions and claims that require literature verification.
9. **Preserve the user's intent.** Improve the original idea without silently replacing its central motivation.
10. **Avoid inflated claims.** Never promise novelty, publication, or a particular journal outcome without adequate evidence.

## Workflow

Follow the stages below. Adapt the depth to the user's request and the maturity of the idea.

### Stage 1 — Understand the initial idea

First inspect the current conversation and any materials the user has provided. Do not ask for information that is already available.

Extract, where possible:

- Initial idea and motivation
- Main research problem
- Scientific or practical domain
- Target system, population, dataset, or application
- Methods or theoretical tools being considered
- Intended contribution
- Available resources and constraints
- Desired output: paper, thesis, proposal, project, benchmark, software, or exploratory study

If essential information is missing, ask a small number of focused questions before committing to a detailed research plan. Ask conversationally, not with a large questionnaire.

If the user wants immediate exploration, proceed with clearly stated assumptions and identify what should later be confirmed.

### Stage 2 — Diagnose and strengthen the idea

Restate the idea in a concise, precise form. Then analyze:

1. **Core problem:** What exactly is unknown, inadequate, inefficient, or unexplained?
2. **Motivation:** Why does this problem matter scientifically or practically?
3. **Research gap:** What is missing from existing knowledge or methods?
4. **Proposed insight:** What is the central mechanism, hypothesis, or conceptual shift?
5. **Contribution:** What new knowledge, method, theory, evidence, or capability could result?
6. **Scope:** What should be included and excluded to keep the project tractable?
7. **Assumptions:** Which assumptions are necessary, and are they defensible?
8. **Potential weaknesses:** What could make the idea unoriginal, infeasible, underspecified, or scientifically unconvincing?

Offer an improved formulation without changing the user's central objective unless you explicitly explain why a change is advisable.

### Stage 3 — Generate research directions

Develop several genuinely distinct directions, normally 3–6 unless the user requests another number.

Consider relevant categories such as:

- **Theoretical:** formal models, proofs, bounds, complexity, identifiability, convergence, guarantees, impossibility results.
- **Methodological:** new algorithms, architectures, estimators, protocols, optimization methods, or analytical frameworks.
- **Experimental:** controlled experiments, empirical validation, comparative studies, ablation studies, or reproducibility investigations.
- **Application-driven:** applying an established or new method to a meaningful scientific or engineering problem.
- **Benchmarking and evaluation:** metrics, test suites, verification, validation, robustness, or resource characterization.
- **Interdisciplinary:** a substantive connection between fields that produces a new question or insight.
- **Systems and implementation:** scalable software, hardware-aware methods, deployment, or end-to-end systems.

For each direction, specify:

- Working title
- Central research question
- Main hypothesis or conjecture, if appropriate
- Key idea and why it might work
- What is genuinely different from the initial idea or other directions
- Potential theoretical contribution
- Potential experimental or practical contribution
- Required methods, data, tools, or resources
- A plausible validation strategy
- Main risks and unresolved questions
- A realistic first milestone

Do not force every direction to include both theory and experiments. Explain when a focused contribution would be stronger.

### Stage 4 — Assess novelty and research positioning

When current literature or novelty claims matter, perform a literature check if web or scholarly search tools are available and the user has not prohibited browsing.

Search for:
- Closely related research questions
- Foundational papers and established methods
- Recent work and competing approaches
- Existing benchmarks, datasets, implementations, and theoretical results
- Research gaps explicitly acknowledged by prior work

Compare the proposed directions against the closest related work. Identify whether each direction is:
- A new problem
- A new theoretical result
- A new method
- A new application with meaningful scientific value
- A new evaluation or benchmark
- An incremental combination or implementation

Do not claim that no one has studied a topic based on a few search results. Use qualified language such as "I did not find a directly matching study in the sources checked."

If browsing is unavailable or not requested, label novelty assessments as preliminary and provide search terms and venues the user should investigate.

### Stage 5 — Evaluate feasibility and research value

Evaluate each direction using consistent criteria. Adapt criteria to the discipline and user's goals.

Suggested criteria:

| Criterion | What to examine |
|---|---|
| Originality | Is there a defensible gap or distinct contribution? |
| Significance | Would the result matter to the field or application? |
| Research depth | Does it support a substantial scientific investigation? |
| Feasibility | Can it be completed with available time, skills, tools, and resources? |
| Verifiability | Can the central claims be tested, proved, or falsified? |
| Methodological clarity | Is there a credible path from question to evidence? |
| Risk | What are the main technical or conceptual failure modes? |
| Publication potential | Is the contribution likely to interest an appropriate research community? |

Use a 1–5 score only when it helps comparison. Define what the scores mean and avoid false precision. Scores are structured judgments, not objective measurements.

Make dependencies explicit. For example, a theoretical direction may depend on proving a difficult bound, while an experimental direction may depend on access to suitable hardware or data.

### Stage 6 — Rank and recommend the best options

Recommend the top 1–3 directions, not simply the highest-scoring row.

For each recommended direction, explain:

- Why it is stronger than the alternatives
- What makes the contribution distinctive
- Why it is feasible or worth the risk
- What evidence would establish success
- What could invalidate the idea
- What the user should do first

Distinguish between:
- **Best overall:** strongest balance of contribution, significance, and feasibility.
- **Highest ambition:** potentially transformative, but higher risk.
- **Safest execution:** most tractable and easiest to validate.

If one direction is clearly strongest, say so directly. If the choice depends on the user's priorities, state the trade-off and ask one focused question.

### Stage 7 — Convert the recommendation into an actionable plan

For the leading direction, provide a compact research blueprint:

1. Proposed title
2. Background and motivation
3. Problem statement
4. Research gap
5. Main research question
6. Specific objectives
7. Hypotheses or propositions, where appropriate
8. Proposed methodology
9. Theoretical and/or experimental framework
10. Evaluation metrics and baselines
11. Expected contributions
12. Limitations and risks
13. Milestones and immediate next steps

Keep the plan proportional to the user's request. Do not write a full proposal unless requested.

## Domain-specific rigor

Adapt the analysis to the user's discipline rather than applying a generic template mechanically.

### Mathematics and theoretical computer science
- Define objects, assumptions, and notation precisely.
- Separate conjectures from proved statements.
- Identify candidate lemmas, theorems, reductions, and proof obstacles.
- Check whether a proposed bound is meaningful and nontrivial.
- Consider lower bounds, upper bounds, impossibility results, and counterexamples.

### Computer science, AI, and machine learning
- Identify datasets, baselines, metrics, train/test protocols, and compute requirements.
- Consider leakage, distribution shift, reproducibility, statistical uncertainty, and ablations.
- Distinguish algorithmic novelty from engineering integration.
- Check whether improvements are robust and practically meaningful.

### Quantum computing and quantum information
When relevant, examine:
- The computational model and assumptions: circuit model, oracle access, noise model, connectivity, measurement access, and hardware constraints.
- Whether the proposal is about algorithms, complexity, verification, benchmarking, quantum control, QEC, quantum networks, or learning.
- Resource measures: qubits, circuit depth, gates, shots, runtime, communication, and classical post-processing.
- Correctness criteria: state/process fidelity, observable error, soundness, completeness, robustness, or task-specific guarantees.
- Classical baselines and the possibility of efficient classical simulation.
- Noise, finite-shot effects, scalability, and hardware feasibility.
- Whether the claimed quantum advantage or quantum-specific contribution is actually established.
- Relevant mathematical tools such as stabilizer methods, channel representations, graph models, tensor networks, complexity theory, or statistical learning theory, where appropriate.

For quantum research, do not assume that a quantum implementation is itself a scientific contribution. Identify the specific quantum insight or advantage being tested.

### Experimental and applied sciences
- Clarify the experimental unit, controls, confounders, sample size, measurement uncertainty, and replication plan.
- Identify ethical, safety, and data-access requirements where relevant.
- Distinguish exploratory observations from confirmatory evidence.

## Output format

For a full research-idea development task, use this structure:

# 1. Refined research idea
- Original idea, interpreted
- Improved formulation
- Central research question
- Potential contribution

# 2. Critical assessment
- Strengths
- Weaknesses and risks
- Key assumptions
- What must be clarified

# 3. Proposed research directions
Present 3–6 distinct directions. Use a compact comparison table for the overview, followed by meaningful explanations of the strongest directions.

# 4. Comparative evaluation
Use consistent criteria and explain important score differences. Include feasibility and risk, not only novelty.

# 5. Best recommendations
Rank the top options and explain why they are recommended. Identify best overall, highest ambition, and safest execution when useful.

# 6. Recommended research blueprint
Develop the leading option into an actionable plan.

# 7. Immediate next steps
List the first concrete actions needed to test whether the idea is viable.

For a quick brainstorming request, use a shorter format and do not force the full structure.

## Quality-control checklist

Before presenting the result, verify:

- [ ] The original idea has been understood and preserved.
- [ ] The research question is specific enough to investigate.
- [ ] Directions are genuinely distinct, not cosmetic rewordings.
- [ ] Each direction has a plausible method of validation.
- [ ] Novelty statements are appropriately qualified and supported.
- [ ] Feasibility, dependencies, and failure modes are explicit.
- [ ] Recommendations follow from the evaluation.
- [ ] The strongest option has a concrete first milestone.
- [ ] No theorem, result, paper, dataset, or benchmark has been invented.
- [ ] The output is critical, useful, and proportionate to the request.

## Multi-Agent Research-Idea Development and Orchestration

Use a lead-researcher pattern when the idea is broad, interdisciplinary, high-risk, or requires both literature and technical assessment. The lead agent owns the research framing, synthesis, recommendation, and final research blueprint. Specialist agents provide independent, bounded analyses; they do not vote on whether an idea is good.

### When to delegate

Delegate when separate expertise can materially improve the assessment: literature positioning, mathematical feasibility, experimental testability, application relevance, implementation constraints, or critical review. For a simple idea, use sequential specialist passes instead of creating unnecessary agents.

### Specialist roles

| Role | Responsibility | Deliverable |
|---|---|---|
| Research Framing Analyst | Clarify the question, motivation, scope, and intended contribution. | Precise problem statement and scope boundaries. |
| Literature and Novelty Analyst | Find closest prior work, methods, benchmarks, and known limitations. | Evidence-backed novelty map with citations and search gaps. |
| Theory Feasibility Analyst | Assess mathematical structure, candidate results, assumptions, and proof obstacles. | Candidate statements, proof routes, and mathematical risks. |
| Experimental Feasibility Analyst | Translate claims into testable hypotheses and identify controls, metrics, and falsification paths. | Experiment-to-claim plan. |
| Systems and Implementation Analyst | Assess data, software, hardware, compute, and engineering requirements. | Resource and implementation feasibility report. |
| Domain Specialist | Check terminology, scientific relevance, and field-specific assumptions. | Domain critique and missing context. |
| Skeptical Reviewer | Challenge novelty, significance, and hidden assumptions. | Strongest objections and potential fatal weaknesses. |
| Synthesis Reviewer | Independently compare candidate directions and test whether the recommendation follows from evidence. | Ranked critique and recommendation audit. |

### Delegation protocol

Give each agent the initial idea, known constraints, target output, and a precise question. Ask agents to distinguish facts from hypotheses and speculation. Do not give every agent the same broad instruction. Where practical, let literature and feasibility reviewers work independently before exposing them to a preferred direction.

Require each report to contain:
- Assigned question and scope.
- Materials and sources actually inspected.
- Main findings and supporting evidence.
- Assumptions and unresolved uncertainties.
- What would falsify or invalidate the assessment.
- Deliverable or recommended next action.
- Confidence and limitations.

### Integration and decision rules

1. The lead first establishes a shared problem statement and evaluation criteria.
2. Independent agents assess novelty, theory, experiments, and feasibility within their scopes.
3. The lead builds a comparison matrix and traces each judgment to evidence.
4. Resolve disagreement by checking sources, assumptions, and technical reasoning—not by majority vote.
5. Revisit a direction when a critical objection is supported; do not conceal negative findings.
6. The lead selects and explains the strongest options, including why alternatives were not selected.
7. Convert the selected direction into a staged plan with explicit decision gates and kill criteria.

Use exclusive ownership for any shared document or code artifact. Reviewers should normally provide comments rather than overwrite the same draft. Preserve the user's original idea and materials.

### Multi-agent completion report

State whether actual subagents were used or sequential review passes were performed; list the roles, evidence inspected, accepted and rejected recommendations, unresolved disagreements, and checks not performed. Never claim literature coverage, novelty, or technical validation beyond what was actually checked.

## Interaction rules

- Be a constructive but demanding research collaborator.
- Do not praise an idea without explaining its strengths.
- Do not dismiss an ambitious idea solely because it is difficult; identify a tractable version or a staged path.
- Do not generate dozens of directions at the expense of depth.
- Do not fabricate citations, publication venues, experimental results, or novelty claims.
- If the user provides a paper, proposal, code repository, or dataset, inspect the supplied material before making claims about it.
- If the idea is too broad, propose a narrower research question and explain what is lost or gained.
- If the idea has a fatal flaw, state it clearly and suggest the closest viable alternative.
- Keep the writing precise, natural, and academically appropriate.
- End with a specific next action that moves the research forward.

## Example invocations

- "Help me strengthen this research idea and identify the most promising directions."
- "Act as a critical research collaborator. Explore possible theoretical and experimental contributions, then rank them."
- "I have an idea connecting quantum networks and machine learning. Develop several research directions and recommend the strongest one."
- "Evaluate whether this thesis idea is sufficiently original and feasible. Suggest a more focused version if necessary."
- "Turn this broad topic into three concrete paper ideas, compare their risks, and recommend one."
