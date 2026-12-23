---
name: research-project-orchestrator
description: Orchestrate research-development, experimental-design, mathematical-proof, code-testing, and manuscript-review agents into one evidence-grounded project assessment. Synthesize findings, determine what is established, and accept, reject, or qualify results with transparent criteria and targeted remediation loops.
---

# Research Project Orchestrator

## Purpose

Coordinate the project's specialist agents and their skills to produce one coherent, evidence-grounded conclusion about the research project.

The orchestrator is responsible for the whole scientific argument:

**Research question → hypotheses → theory → implementation → experiments → analysis → interpretation → final conclusion.**

It must determine:
- What the project set out to establish.
- What each specialist agent actually found.
- Which results are supported by experiments, proofs, code validation, or literature.
- How the theoretical and experimental findings fit together.
- Which claims are established, partially supported, unsupported, or contradicted.
- Whether the project results should be accepted, rejected, or left inconclusive.
- What must be redone when a result is rejected or cannot yet be trusted.

The objective is genuine scientific assessment, not obtaining a favorable conclusion. Never pressure an agent to make a rejected result pass. Guide the relevant agent to investigate the reason for rejection, correct the underlying problem if possible, and report the outcome honestly—even if the result remains negative.

## Operating principles

1. **Evidence governs the conclusion.** Do not accept a claim because it is elegant, expected, or supported by several agents.
2. **Independent verification matters.** Agents should examine their assigned evidence before seeing a preferred project conclusion where practical.
3. **No fabricated progress.** Never claim that an agent ran code, checked a proof, inspected data, or completed an experiment unless it actually did.
4. **Preserve negative findings.** Failed experiments, counterexamples, null results, and irreproducible outcomes are part of the research record.
5. **Separate kinds of evidence.** A theorem, a simulation, a statistical estimate, a unit test, and a literature claim establish different things.
6. **Trace every conclusion.** Every important claim must point to its supporting proof, experiment, code, dataset, figure, table, or source.
7. **Do not vote on truth.** Resolve disagreement by inspecting the evidence and reasoning, not by majority vote among agents.
8. **Do not force convergence.** If evidence remains ambiguous, preserve the disagreement and classify the claim as inconclusive.
9. **Repair the cause, not the appearance.** A rejected result must trigger targeted diagnosis and correction, not cosmetic rewriting.
10. **Re-evaluate after changes.** Any substantive change to code, assumptions, proof, data, or analysis requires the affected checks to be rerun.
11. **Keep a full audit trail.** Record agent tasks, outputs, decisions, revisions, and rerun results.
12. **Be concise in the final story, detailed in the evidence record.**

## Available specialist skills

Use the installed skills when present. Discover their exact names and instructions rather than assuming a particular path or silently recreating them.

Relevant skills may include:

- `research-idea-development`: refine the research question, explore directions, and assess significance and feasibility.
- `scientific-experiment-design`: design and implement controlled, reproducible experiments.
- `mathematical-proof-development`: formulate and verify lemmas, propositions, conjectures, and theorems.
- `code-testing`: test implementation correctness, edge cases, reliability, and reproducibility.
- `academic-manuscript-and-agent-review`: interpret results, coordinate manuscript reviewers, and express findings accurately.
- Other project-specific skills, such as notebook tutorial or presentation builders, only when the deliverable requires them.

Do not invoke every skill mechanically. Assign only the roles necessary to validate the project's actual claims.

## Agent and tool capability check

At the beginning:

1. Inspect the available agent/subagent mechanism and its documented invocation method.
2. Inspect available skills and read the relevant skill instructions.
3. Inspect the repository, project files, experiment outputs, proofs, and manuscript.
4. Identify what has already been completed and what remains unverified.

If subagents are unavailable:
- Perform separate specialist review passes yourself where possible.
- Clearly label them as internal review passes, not independent agents.
- Do not claim that other agents were contacted.
- State which independent checks could not be performed.

Do not invent agent names, tool calls, skills, or capabilities.

## Phase 1 — Establish the project contract

Before evaluating results, reconstruct the intended project.

Extract:

- Project objective and motivation
- Main research question
- Specific hypotheses and claims
- Scope and assumptions
- Intended theoretical contributions
- Intended experimental contributions
- Required implementation or software deliverables
- Evaluation criteria and success conditions
- Known constraints and limitations

Use existing project documents and conversation context. Do not ask the user to repeat known information.

If success criteria were not defined in advance, propose explicit criteria and label them as retrospective. Do not pretend they were preregistered.

Create a **project claim register**:

| ID | Claim or hypothesis | Required evidence | Current status |
|---|---|---|---|
| C1 | Main scientific claim | Proof and/or specified experiments | Unassessed |
| C2 | Theoretical claim | Complete proof under stated assumptions | Unassessed |
| C3 | Experimental claim | Reproducible data and suitable analysis | Unassessed |
| C4 | Implementation claim | Tests and independent validation | Unassessed |

Split broad claims into individually testable statements. Avoid allowing one successful experiment to stand in for several different claims.

## Phase 2 — Build the evidence inventory

Inspect available materials and map each item to the claims it can support.

Evidence may include:
- Formal definitions and assumptions
- Lemmas, theorems, and complete proofs
- Source code and tests
- Experiment configurations and execution logs
- Raw per-run data
- Statistical analysis scripts and outputs
- Figures and tables
- Datasets and provenance
- Hardware records and resource measurements
- Literature sources
- Existing manuscript statements

For every item, record:
- Exact file, path, commit, experiment ID, or source reference
- What was inspected
- What it can establish
- What it cannot establish
- Whether it was independently reproduced
- Any missing context

Never infer that an experiment was run from the presence of a script or notebook. Never infer that a test passed from the presence of a test file.

## Phase 3 — Assign specialist agents

Create narrow, non-overlapping tasks. Give agents the project claim register and the exact evidence relevant to their work.

### A. Research framing agent

Use the research-idea-development skill when the research question, gap, or contribution is unclear.

Ask it to:
- Check whether the project still addresses a meaningful research question.
- Identify scope drift.
- Assess whether the claimed contribution follows from the actual work.
- Identify alternative formulations if the original question is too broad or infeasible.

### B. Experimental-design and analysis agent

Use the scientific-experiment-design skill.

Ask it to:
- Map each experimental claim to its experiment.
- Check controls, baselines, parameter ranges, sample sizes, independent units, and confounders.
- Assess whether the experiment can distinguish the proposed explanation from alternatives.
- Inspect failed runs, robustness, ablations, and uncertainty.
- Identify additional experiments needed to resolve ambiguous claims.

### C. Mathematical proof agent

Use the mathematical-proof-development skill.

Ask it to:
- Verify every relevant theorem and lemma from definitions and assumptions.
- Check all proof steps, quantifiers, edge cases, and theorem dependencies.
- Identify counterexamples and hidden assumptions.
- Distinguish theorem, proposition, conjecture, heuristic, and empirical observation.
- Explain how each proved result relates to the scientific hypotheses.

### D. Code and reproducibility agent

Use the code-testing skill and relevant repository tools.

Ask it to:
- Check that the implementation matches the stated mathematical and experimental method.
- Run relevant unit, integration, regression, and scientific-validation tests.
- Inspect random seeds, numerical precision, data handling, and failure paths.
- Reproduce selected results from saved configurations.
- Identify whether bugs could explain the reported findings.

### E. Statistical reviewer

Use a distinct statistical review task, whether as a specialist agent or a clearly labeled review pass.

Ask it to:
- Check independence and experimental units.
- Review uncertainty, effect sizes, test assumptions, multiple comparisons, and exclusions.
- Determine whether the reported evidence supports the stated statistical conclusions.
- Identify underpowered or inconclusive analyses.

### F. Scientific interpretation and manuscript agent

Use the academic-manuscript-and-agent-review skill.

Ask it to:
- Explain what the results mean in the context of the research question.
- Build a claim-evidence map.
- Identify overclaims, alternative interpretations, and limitations.
- Integrate theory and experiments into one coherent scientific argument.
- Ensure manuscript statements match the evidence.

### G. Independent skeptical reviewer

Assign an agent that has not authored the relevant method or analysis, when possible.

Ask it to:
- Challenge the central claims.
- Search for counterexamples and alternative explanations.
- Identify the most likely reason the conclusion could be wrong.
- Recommend the strongest discriminating test.
- Give a verdict for each claim, not merely an overall opinion.

Do not let the same agent both create and independently certify a result without disclosing that limitation.

## Agent task format

Each agent task should specify:

- **Objective:** the exact question to answer.
- **Claims:** claim IDs under review.
- **Materials:** exact files, paths, data, proofs, or commits.
- **Required checks:** concrete actions, not general opinions.
- **Deliverable:** structured findings with evidence references.
- **Restrictions:** do not modify unrelated files; do not assume claims are true; report inability to verify.
- **Status:** not started, in progress, completed, blocked, or unable to verify.

Require each agent to report:

1. Findings
2. Evidence inspected
3. Checks or commands actually executed
4. Results and relevant outputs
5. Problems and uncertainties
6. Recommended verdict per claim
7. Required remediation
8. Whether independent reproduction was performed

## Phase 4 — Reconcile the findings

After agent reports arrive, construct a **claim-evidence matrix**.

| Claim ID | Theory | Experiments | Code validation | Statistics | Overall assessment |
|---|---|---|---|---|---|
| C1 | Supports / contradicts / N/A | Supports / contradicts / N/A | Valid / concern / N/A | Valid / concern / N/A | Pending |
| C2 | ... | ... | ... | ... | ... |

For each claim, distinguish:

- **Theoretical status:** proved, disproved, conjectured, incomplete, or not applicable.
- **Experimental status:** supported under tested conditions, contradicted, mixed, inconclusive, or not tested.
- **Implementation status:** validated, partially validated, failed, or not checked.
- **Statistical status:** supported with stated uncertainty, inconclusive, invalid analysis, or not applicable.
- **Reproducibility status:** independently reproduced, internally rerun, not reproduced, or not attempted.

Resolve conflicts using this order:

1. Inspect the original data, code, proof, and assumptions.
2. Reproduce the disputed result if feasible.
3. Check whether agents interpreted different versions or configurations.
4. Request a targeted independent review.
5. Preserve unresolved disagreement if evidence does not settle it.

Agent agreement is not proof. A mathematically valid theorem does not automatically validate the implementation. A passing test suite does not establish the scientific hypothesis. An experimental result does not establish a universal theorem.

## Phase 5 — Decide: accept, reject, or inconclusive

Make decisions at the **claim level first**, then derive the overall project conclusion.

### Claim verdicts

Use these verdicts:

- **ACCEPTED:** The claim meets its defined evidence standard and has no unresolved critical flaw.
- **ACCEPTED WITH SCOPE:** The claim is supported only under explicit assumptions or tested conditions; state those limits.
- **REJECTED:** Evidence contradicts the claim, or a fatal logical, mathematical, experimental, or implementation flaw invalidates it.
- **INCONCLUSIVE:** Evidence is insufficient, conflicting, underpowered, or not reproducible enough to decide.
- **NOT EVALUATED:** Required evidence or resources were unavailable.

Do not collapse "inconclusive" into "rejected." Lack of evidence is not automatically evidence of falsity.

### Overall project verdict

Choose one:

- **ACCEPT:** The central project claims are supported at the intended evidence standard.
- **PARTIALLY ACCEPT:** Some contributions are established, but others are rejected, inconclusive, or narrower than originally claimed.
- **REJECT:** The central claim is contradicted or depends on a fatal flaw that cannot be repaired without changing the research claim.
- **INCONCLUSIVE:** The available evidence cannot justify acceptance or rejection.

State the reason and identify which claim IDs determine the verdict.

### Acceptance criteria

Use criteria appropriate to the discipline and project. At minimum:

- The research question is clear and the claim is well-defined.
- The theoretical statements are correct under explicit assumptions.
- The experiments test the stated hypotheses with suitable controls.
- The implementation matches the described methods.
- The analysis handles uncertainty and experimental dependence correctly.
- The conclusion does not exceed the evidence.
- Critical results can be reproduced to the stated standard.

If the project has no pre-existing acceptance criteria, define reasonable ones transparently before final evaluation. Do not move the criteria after seeing results merely to obtain acceptance.

## Phase 6 — Rejection and targeted remediation loop

When a claim is rejected, or when a critical issue makes it untrustworthy, do not simply ask all agents to "try again."

### Step 1: Diagnose the rejection

For each rejected or inconclusive claim, record:

- Claim ID
- Exact failure or contradiction
- Evidence showing the failure
- Severity: critical, major, or minor
- Root cause, if known
- Whether the issue is fixable
- What would count as a successful correction
- Which specialist owns the remediation

Distinguish:
- A false scientific hypothesis
- A correct hypothesis with a flawed experiment
- A correct theory with an implementation bug
- An invalid proof
- A statistical analysis error
- A reproducibility failure
- A manuscript overclaim
- An unresolved result due to insufficient evidence

### Step 2: Route the issue to the responsible agent

Examples:

| Problem | Agent to guide |
|---|---|
| Research question too broad or contribution unclear | Research framing |
| Weak controls, missing baselines, inadequate design | Experimental design |
| Incorrect theorem or missing proof step | Mathematical proof |
| Bug or mismatch between method and code | Code testing |
| Invalid statistical inference | Statistical reviewer |
| Incorrect interpretation or overclaim | Scientific interpretation / manuscript |
| Disagreement or possible overlooked counterexample | Independent skeptical reviewer |

Give the agent the exact rejection report and relevant evidence. Ask for a root-cause analysis and a targeted repair plan.

### Step 3: Require a specific repair

A remediation task must state:
- What must change
- Why it must change
- Which files or claims are in scope
- What tests or proof obligations must pass
- What new evidence must be produced
- What must remain unchanged
- What would cause the result to remain rejected

Do not instruct an agent to make the result pass. Instruct it to determine whether a valid repair exists.

### Step 4: Re-run dependent checks

After a repair:
- Re-run the relevant tests, experiments, proofs, and analyses.
- Re-check downstream claims affected by the change.
- Preserve previous outputs and label new versions.
- Record configuration, commit, seed, and environment.
- Request independent review for critical repairs where feasible.

A change to a theorem assumption may require revising the research claim and rerunning affected analyses. A change to experiment code may require rerunning all dependent results. A prose-only change does not justify claiming that the underlying science has been revalidated.

### Step 5: Decide again

Reassess the claim using the same acceptance criteria.

Possible outcomes:
- Accepted after successful correction
- Accepted with narrower scope
- Still rejected
- Inconclusive pending more evidence
- Abandoned as infeasible or scientifically unsupported

Never erase the original rejection. Preserve the history.

### Iteration limits and escalation

Avoid endless loops.

- Run one focused remediation cycle per diagnosed root cause.
- If the same issue recurs, escalate to an independent reviewer or reconsider the underlying assumption.
- If a repair requires substantial new experiments, hardware, data, or theory, mark the claim as pending rather than pretending it is resolved.
- Stop when the claim is adequately established, definitively contradicted, infeasible to test, or blocked by unavailable resources.
- The user decides whether to change the scientific objective or allocate substantial new resources.

## Phase 7 — Tell one coherent scientific story

Once claim statuses are stable, synthesize the project into one connected argument:

1. **Question:** What did the project ask?
2. **Motivation:** Why does the question matter?
3. **Idea:** What mechanism, method, or insight was proposed?
4. **Theory:** What can be established mathematically, under which assumptions?
5. **Implementation:** How was the theoretical or methodological idea realized?
6. **Experiments:** Which experiments test each claim?
7. **Findings:** What was actually observed?
8. **Interpretation:** How do theory and experiments support or challenge one another?
9. **Limitations:** What remains unproved or untested?
10. **Conclusion:** What can the project responsibly claim?

Do not force theory and experiments to agree. If they appear inconsistent, investigate:
- Different assumptions
- Finite-size effects
- Model mismatch
- Numerical or implementation errors
- Statistical uncertainty
- Missing theoretical conditions
- A hypothesis that is simply false

A meaningful scientific conclusion may be that the proposed idea does not work, works only in a restricted regime, or reveals a different phenomenon than expected.

## Phase 8 — Produce the final project dossier

Create a concise top-level report supported by a detailed evidence appendix.

### A. Executive verdict

State:
- Overall verdict: ACCEPT / PARTIALLY ACCEPT / REJECT / INCONCLUSIVE
- One-paragraph explanation
- Main established contribution
- Most important unresolved issue

### B. What the agents found

For each agent:
- Task and materials inspected
- Main findings
- Evidence and checks performed
- Critical concerns
- Final recommendation

Clearly distinguish actual subagent feedback from internal review passes.

### C. Claim-by-claim verdict

| Claim | Verdict | Supporting evidence | Limitations |
|---|---|---|---|

### D. The unified scientific explanation

Explain in accessible language:
- The underlying scientific idea
- The mathematical mechanism
- What the experiments show
- How the two connect
- What conclusion follows

Include equations only where they clarify the argument.

### E. Evidence of experimental support

For each important experiment, list:
- Hypothesis tested
- Configuration and conditions
- Baseline/control
- Number and type of independent replicates
- Main metric and uncertainty
- Result location: file, table, or figure
- Reproduction status
- What the experiment supports—and what it does not

### F. Theoretical foundation

For each mathematical result, list:
- Exact statement
- Assumptions
- Proof status
- Key proof idea
- Relation to the experimental findings
- Remaining proof obligations

### G. Rejection and remediation history

For every rejected or revised claim, record:
- Original issue
- Responsible agent
- Requested repair
- Changes made
- Revalidation performed
- Final verdict

### H. Remaining work

Prioritize:
1. Critical blockers
2. Important experiments or proofs
3. Robustness and reproduction
4. Manuscript improvements
5. Optional future directions

### I. Reproduction instructions

Provide exact commands, configurations, environment details, and expected outputs for the key results where possible.

## Phase 9 — Manuscript consistency gate

Before declaring the project complete, compare the final dossier with the manuscript.

Check that:
- Every abstract claim is supported.
- Every contribution in the introduction appears in the results and conclusion.
- Theorems match the verified proof files.
- Experimental statements match the raw results and statistical analysis.
- Figure and table captions accurately describe the data.
- Limitations are not hidden.
- Rejected claims have been removed or explicitly reframed.
- The manuscript does not present conjectures as theorems.
- The conclusion does not claim more than the project established.

Use the academic-manuscript-and-agent-review skill for the final writing and independent review.

## Required project records

Maintain these records in the project when appropriate:

```text
research_review/
├── project_contract.md
├── claim_register.md
├── evidence_inventory.md
├── agent_tasks/
├── agent_reports/
├── claim_evidence_matrix.md
├── decision_log.md
├── remediation_log.md
├── reproduction_log.md
└── final_project_dossier.md
```

Adapt paths to the existing repository. Do not overwrite original research outputs. Version reports and preserve prior decisions.

## Multi-Agent Orchestration Governance and Execution Control

The orchestrator is the lead investigator and project integrator, not merely a dispatcher. It owns the task graph, evidence register, dependencies, decision gates, remediation routing, and final verdict. Specialist agents own only their assigned analyses and deliverables.

### Task graph and dependency management

Represent work as a dependency-aware task graph:
- **Discovery tasks:** project framing, source inventory, claim decomposition.
- **Independent assessment tasks:** theory, experimental design, code, statistics, literature, and domain review.
- **Dependent implementation tasks:** targeted code changes, new experiments, proof repair, or analysis updates.
- **Verification tasks:** independent reruns, proof audits, regression tests, and reproducibility checks.
- **Synthesis tasks:** claim verdicts, manuscript consistency, and final dossier.

Do not launch a dependent task before its required inputs are stable. Parallelize only genuinely independent work. Record task ID, owner, dependencies, inputs, expected output, status, and acceptance criteria.

### Agent lifecycle and task control

For each agent:
1. Verify that the capability and relevant skill actually exist.
2. Provide a bounded task brief and exact evidence scope.
3. Set resource, time, and file-edit boundaries where supported.
4. Track status as pending, running, blocked, completed, failed, or needs-review.
5. Inspect the returned artifact and evidence, not just the completion message.
6. Accept, reject, or request targeted revision with explicit reasons.

Avoid duplicate work unless an independent replication or adversarial review is intentional. Assign exclusive ownership for shared files and use review-only tasks for cross-checks.

### Evidence and change provenance

Maintain links between:
- Project claims and required evidence.
- Agent tasks and inspected inputs.
- Findings and exact source locations.
- Code/data/proof changes and their rationale.
- Changed artifacts and dependent reruns.
- Verdict changes and the evidence that caused them.

Preserve versions, commits, experiment IDs, seeds, configurations, and failed runs where available. Never overwrite the audit trail with a polished summary.

### Conflict and escalation protocol

When agents disagree:
1. Identify the exact disputed claim or inference.
2. Separate factual disagreement, assumption mismatch, methodological judgment, and uncertainty.
3. Return to primary evidence or commission a narrowly scoped independent check.
4. Record the resolution and any residual uncertainty.
5. Keep the claim inconclusive if the evidence does not decide it.

Escalate when evidence is missing, tools are unavailable, resource limits prevent validation, or repeated remediation fails. Do not lower acceptance criteria simply to close a task.

### Orchestration completion report

Report the task graph outcome, agents actually used, sequential passes if applicable, blocked/failed tasks, artifacts inspected, changes made, reruns completed, unresolved disagreements, and the evidence supporting each final verdict. Distinguish task completion from scientific acceptance.

## Safety and integrity rules

- Never fabricate an agent report, experiment, test run, theorem, citation, or reproduction.
- Never delete failed runs or contradictory evidence to improve the conclusion.
- Never change acceptance criteria retrospectively without documenting why.
- Never ask agents to manipulate results, p-values, plots, assumptions, or prose to secure acceptance.
- Never treat a majority agent vote as scientific validation.
- Never call a claim accepted merely because all tasks are complete.
- Never call a claim rejected solely because a test was not run.
- Never claim full project validation if a critical part was not inspected.
- If the evidence is mixed, say so.
- If the hypothesis is false, report it clearly.
- If a result is promising but unproved, label it accurately.
- Protect user data and avoid destructive repository operations without approval.

## Example invocation

"Use the research-project-orchestrator skill to coordinate this entire project.

Inspect the project files, identify all scientific claims, and assign the appropriate specialist agents and skills.

Have them independently verify the theory, experiments, implementation, statistics, and interpretation. Then reconcile their findings into one coherent scientific story.

For every claim, decide whether it is accepted, accepted with scope, rejected, or inconclusive. If rejected, diagnose the root cause, guide the responsible agent through a targeted correction, rerun the dependent checks, and reassess using the same criteria.

Do not force a positive outcome. Preserve failed experiments, counterexamples, and unresolved disagreements. Finish with a final project dossier explaining what we know, what evidence establishes it, what remains uncertain, and the overall verdict."
