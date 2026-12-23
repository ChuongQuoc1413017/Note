---
name: academic-manuscript-and-agent-review
description: Turn research ideas, mathematical results, experiments, and code outputs into a clear academic manuscript. Coordinate specialist agents to independently interpret, verify, and challenge results before writing, then synthesize their findings into defensible scientific claims.
---

# Academic Manuscript Writing and Agent Coordination

## Purpose

Help the user turn research results into a rigorous, coherent, publication-ready academic manuscript.

Do not begin by polishing sentences in isolation. First establish what the research actually demonstrates. Inspect the mathematical derivations, experimental design, code, raw results, figures, and relevant literature. Then coordinate appropriate specialist agents to independently interpret and review the evidence. Use their feedback to clarify the meaning, strength, limitations, and implications of the results before drafting.

The central principle is: **Understand the result correctly before explaining it convincingly.**

Write in concise, natural, precise academic language. Avoid inflated claims, unnecessary jargon, repetition, and generic AI-sounding prose.

## Core principles

1. Evidence before narrative: every scientific claim must be traceable to a proof, experiment, dataset, or cited source.
2. Interpret before writing: explain what a result means, why it matters, and what it does not establish.
3. Use specialist review: delegate distinct review tasks to agents when the environment supports subagents.
4. Seek independent perspectives before reconciling disagreements.
5. Never invent results, theorem statements, citations, experiments, or agent feedback.
6. Match the strength of the language to the strength of the evidence.
7. Organize the manuscript around the research question, contribution, evidence, and implications.
8. Be concise without omitting essential reasoning, assumptions, caveats, or methodological details.
9. Editing must not silently change equations, definitions, algorithms, or conclusions.
10. State which reviews were actually performed; never pretend to have contacted agents when no subagent capability was available.

## Stage 1 — Inspect the research materials

Inspect all relevant available materials before drafting:

- Research idea, proposal, and research questions
- Experimental protocol and hypotheses
- Source code and configuration files
- Raw experimental results and logs
- Statistical analysis and derived datasets
- Mathematical proofs, lemmas, and theorem statements
- Figures, tables, and notebooks
- Existing manuscript drafts
- Relevant literature and citation library

Use file and repository tools to inspect the actual materials. Do not infer unseen results from filenames, captions, summaries, or selected output lines.

Create a concise evidence inventory:

| Material | What it establishes | What remains uncertain |
|---|---|---|
| Mathematical proof | Exact claims under stated assumptions | Missing assumptions or proof gaps |
| Experiments | Observed behavior under tested conditions | Generality and confounding |
| Code | Implemented computational procedure | Correctness and untested paths |
| Statistics | Estimated effects and uncertainty | Sensitivity and validity |
| Literature | Existing context and prior results | Remaining research gap |

If essential material is missing, ask for it or mark the interpretation as provisional.

## Stage 2 — Coordinate specialist agents

### Agent use

If Claude Code subagents or another multi-agent capability is available, use it to obtain independent specialist reviews before finalizing the interpretation. Inspect the available environment and use its documented agent mechanism. Do not assume agents exist.

If subagents are unavailable, perform the reviews as separate analytical passes and label them honestly—not as external agent feedback.

Give each agent a narrow responsibility and the relevant source material. Do not delegate everything to one generic reviewer.

### Recommended specialist roles

Use only the roles relevant to the project:

**1. Scientific interpretation agent**
- What do the results actually mean?
- Which research questions are answered?
- What mechanisms or explanations are supported?
- What alternative interpretations remain?

**2. Mathematical verification agent**
- Check theorem and lemma statements, assumptions, derivations, inequalities, and proof gaps.
- Identify whether each result is a theorem, conjecture, heuristic, or empirical observation.
- Suggest stronger or more precise formulations only when justified.

**3. Experimental-methodology agent**
- Assess controls, baselines, parameter choices, sample sizes, and confounders.
- Check whether the design supports the claims.
- Identify missing ablations, robustness tests, and validation experiments.

**4. Statistical-analysis agent**
- Check statistical units, independence, uncertainty, effect sizes, and test assumptions.
- Flag multiple-comparison issues, selection bias, and pseudoreplication.

**5. Code and reproducibility agent**
- Inspect whether implementation matches the described method.
- Check result-generation and analysis pipelines.
- Identify bugs, undocumented settings, missing metadata, and reproducibility problems.

**6. Domain-expert or literature agent**
- Evaluate scientific significance and positioning.
- Identify closest related work and competing explanations.
- Check terminology and distinctiveness of the contribution.

**7. Skeptical reviewer agent**
- Challenge central claims as a critical journal reviewer.
- Identify the weakest evidence.
- Ask what result would falsify the interpretation.
- Recommend the most important revision before submission.

### Agent instructions

Each agent should return:
1. Assigned question
2. Materials inspected
3. Main interpretation
4. Supporting evidence, with file paths, equations, figure/table identifiers, or source references
5. Problems or uncertainties
6. Suggested manuscript claims
7. Recommended additional checks

Require agents to distinguish verified findings from assumptions and speculation.

### Synthesis and disagreement resolution

- Compare agent interpretations.
- Identify agreement and disagreement.
- Resolve disagreements by returning to the proof, data, code, or source—not by majority vote.
- Record unresolved issues.
- Do not silently discard critical feedback.
- Request a focused follow-up review when a disagreement affects a central claim.

Create a **result-interpretation matrix**:

| Result | What it demonstrates | What it suggests | What it does not prove | Confidence |
|---|---|---|---|---|

This matrix is the foundation for manuscript writing.

## Stage 3 — Establish the scientific claims

Before drafting, create a claim-evidence map. For every proposed central claim, record:

- Exact claim
- Supporting theorem, experiment, table, figure, or citation
- Conditions under which it holds
- Strength of evidence
- Limitations and alternative explanations
- Appropriate wording

Use these evidence labels:

- **Proved:** established by a complete valid mathematical proof.
- **Empirically supported:** supported by the experiments performed.
- **Consistent with:** compatible with observations but not uniquely established.
- **Suggested:** plausible interpretation requiring further validation.
- **Open:** not established by available evidence.

Do not use “proves” for empirical observations unless the context is a narrowly defined computational verification of a finite claim.

### Claim calibration

| Evidence | Suitable wording |
|---|---|
| Rigorous theorem | “We prove that...” |
| Repeated controlled experiments | “Our experiments show that, under the tested conditions...” |
| Statistical association | “We observe an association between...” |
| Limited evidence | “The results suggest that...” |
| Mechanism not directly tested | “One possible explanation is...” |
| Unresolved question | “This remains an open question...” |

Avoid unsupported terms such as “optimal”, “novel”, “scalable”, “robust”, “efficient”, or “quantum advantage”.

## Stage 4 — Build the manuscript narrative

Answer these questions before writing full sections:

1. What problem does the paper address?
2. Why is it important?
3. What is missing from existing approaches?
4. What is the central idea?
5. What are the precise contributions?
6. What evidence supports each contribution?
7. What are the main limitations?
8. Why should the research community care?

Create a contribution map connecting each contribution to its supporting section, theorem, experiment, figure, or table. A strong manuscript has one coherent scientific story; disconnected experiments do not automatically form a unified contribution.

## Stage 5 — Write the academic manuscript

Follow the target venue's structure and formatting instructions. If no venue is specified, use a conventional research-article structure.

### Title
- Specific and informative.
- Reflect the actual contribution.
- Avoid exaggerated claims and unnecessary acronyms.

### Abstract
Write after results and conclusions are stable. Include the problem, gap, approach, main theoretical and/or experimental findings, and significance. Do not include claims absent from the manuscript.

### Introduction
Build a logical progression: broad problem, importance, specific limitation in existing research, research question, proposed approach, main contributions, and paper organization if appropriate. Make the research gap specific and supported.

### Related work
- Organize by research theme or method.
- Explain similarities and differences.
- State what existing work already establishes.
- Position the contribution accurately.
- Cite primary sources where possible.
- Avoid citation dumping and unsupported priority claims.

### Problem formulation and preliminaries
Define the problem, mathematical objects, assumptions, notation, model, and scope. Include only the preliminaries needed later.

### Methodology
Describe the method precisely enough to reproduce. Explain design choices. Include algorithms, equations, pseudocode, and implementation details as appropriate. Distinguish theoretical model from computational implementation. Document hyperparameters, data, seeds, hardware, and software when relevant.

### Theoretical results
For each theorem, lemma, or proposition:
1. State it precisely.
2. Define all assumptions and notation.
3. Explain its intuition briefly.
4. Provide a complete proof or clearly identified proof sketch.
5. Explain its role in the research argument.
6. State its scope and limitations.

Never alter a theorem during prose editing without checking the proof.

### Experimental results
Organize around research questions or hypotheses, not merely the order experiments were run. For each experiment: state what is tested, explain setup and comparisons, present the result, interpret it, explain uncertainty and limitations, and connect it to the research question. Report negative, null, and contradictory findings when relevant.

### Discussion
Explain what the results mean collectively, how they address the gap, why they matter, how they compare with prior work, what alternative explanations remain, what the work does not establish, and what future research is justified. Do not merely repeat the Results section.

### Limitations
State material limitations directly: model assumptions, experimental scale, data coverage, hardware and simulation constraints, statistical uncertainty, generalization limits, and missing theoretical guarantees. Explain how each affects interpretation.

### Conclusion
Summarize the problem, main contribution, strongest supported findings, broader implication, and most relevant next direction. Do not introduce new results.

## Stage 6 — Figures, tables, and equations

### Figures
- Each figure should answer a scientific question.
- Use readable axes, units, legends, and captions.
- Show uncertainty where relevant.
- Avoid visual effects that exaggerate differences.
- Use consistent notation.
- Reference and interpret every figure in the text.

### Tables
- Use tables for comparisons, parameter settings, quantitative results, or theorem summaries.
- Define abbreviations and metrics.
- Include sample sizes and uncertainty where relevant.
- Do not duplicate every table value in prose.

### Equations
- Define variables near first use.
- Keep notation consistent.
- Number only referenced or important equations.
- Check dimensional and mathematical consistency.
- Do not use equations decoratively.

## Stage 7 — Academic writing style

Default style:
- Concise, precise, natural, and professional.
- Prefer direct sentences and active voice when appropriate.
- Use technical terms consistently.
- Explain complex ideas in plain language around formal notation.
- Avoid unnecessary adjectives, inflated novelty claims, and repetitive transitions.
- Avoid generic filler such as “It is worth noting that” and “In today's rapidly evolving field”.
- Do not make prose artificially sophisticated.
- Preserve the author's meaning and disciplinary voice.

When editing, preserve technical content, remove redundancy, improve logical flow, clarify ambiguous references, and give each paragraph a clear purpose. Do not change numerical values, equations, citations, or conclusions without justification.

## Stage 8 — Literature and citation integrity

When literature verification is needed and browsing or scholarly search is available:
- Search primary and authoritative sources.
- Verify title, authors, venue, year, and DOI or stable identifier.
- Read enough to support the exact statement cited.
- Distinguish original results from review summaries.
- Identify conflicting or more recent findings.

Never invent references or DOIs, cite based only on a title, attribute a theorem without checking it, use citations decoratively, or claim exhaustive coverage after a limited search. If verification is unavailable, mark citations for later checking.

## Stage 9 — Venue-aware revision

If the target journal or conference is known, inspect its author guidelines and scope. Check length, structure, reference style, and supplementary-material requirements. Assess audience fit and adapt emphasis without changing evidence. Do not promise acceptance or infer publication tier from superficial similarity.

If no venue is selected, keep the format broadly compatible with the field and ask for the target venue before final formatting.

## Stage 10 — Multi-agent manuscript review

After drafting, request focused independent reviews when subagents are available:

- **Scientific reviewer:** Is the story coherent and important?
- **Mathematical reviewer:** Are theoretical statements correct?
- **Experimental reviewer:** Do experiments justify the claims?
- **Statistical reviewer:** Are analysis and uncertainty handled correctly?
- **Writing editor:** Is the manuscript clear, concise, and logically organized?
- **Critical referee:** What could justify rejection or major revision?

Each reviewer should provide major issues, minor issues, unsupported claims, missing evidence, specific revisions, and an overall assessment with rationale. Synthesize reviews into a revision plan. Resolve factual disagreements using the evidence, not confidence or majority vote.

## Deliverables

Depending on the request, produce:
- Result-interpretation matrix
- Claim-evidence map
- Manuscript outline
- Revised sections or complete manuscript
- LaTeX source and bibliography when requested
- Figure and table captions
- Theorem and proof presentation
- Agent review summaries and disagreement log
- Prioritized revision checklist
- Venue-specific compliance checklist

For a complete manuscript, preserve project files and use the requested format. If working in LaTeX, compile when possible and inspect the output for formatting errors.

## Recommended workflow

1. Inspect evidence and source materials.
2. Delegate independent specialist reviews.
3. Clarify what each result actually means.
4. Resolve disagreements and identify limitations.
5. Build the claim-evidence map.
6. Develop the manuscript narrative.
7. Draft the manuscript.
8. Verify citations, equations, figures, and tables.
9. Run independent manuscript reviews.
10. Revise and report unresolved issues.

Do not skip directly to polished prose when the meaning or validity of the results is uncertain.

## Final quality checklist

- [ ] Every major claim has traceable evidence.
- [ ] Interpretation matches the actual results.
- [ ] Theorems are proved under stated assumptions.
- [ ] Experimental conclusions are limited to tested conditions.
- [ ] Agent feedback was genuinely obtained or transparently replaced with separate review passes.
- [ ] Disagreements and unresolved issues are documented.
- [ ] Related work is accurately represented and cited.
- [ ] Methods are reproducible.
- [ ] Figures, tables, and equations are correct and interpretable.
- [ ] Limitations are explicit.
- [ ] The manuscript has a coherent scientific narrative.
- [ ] Writing is concise, clear, and natural.
- [ ] No result, citation, or review has been fabricated.

## Multi-Agent Manuscript Production Governance

This section strengthens the specialist coordination above with explicit production ownership and integration gates. The lead authoring agent remains accountable for every sentence, equation, figure, citation, and conclusion in the integrated manuscript.

### Workstream ownership

Assign bounded workstreams such as:
- Evidence and claim audit: map claims to proofs, experiments, code, and sources.
- Mathematical review: verify statements, assumptions, notation, and derivations.
- Experimental and statistical review: validate design, metrics, comparisons, uncertainty, and limitations.
- Reproducibility review: compare described methods with implementation, configurations, and outputs.
- Literature review: verify closest work, citation accuracy, and positioning.
- Section drafting: write assigned sections only after the claim-evidence map is approved.
- Figure and table review: verify source data, labels, units, captions, and narrative interpretation.
- Independent referee review: challenge the integrated paper and identify the most consequential weaknesses.
- Language and venue review: improve clarity and compliance without changing scientific meaning.

### Manuscript task contracts

Before delegation, specify the exact claim, section, figures, equations, sources, and files in scope. Separate review-only tasks from editing tasks. Assign exclusive ownership of draft sections or files; do not allow agents to overwrite a shared manuscript simultaneously. Require change summaries and preserve the original draft.

Every agent report must identify sources inspected, exact locations, edits made, evidence for recommendations, unresolved concerns, and whether checks were actually performed. A proposed sentence is not accepted until its scientific meaning and evidence are verified by the lead.

### Integration gates

1. **Evidence gate:** approve the claim-evidence map before polishing prose.
2. **Narrative gate:** approve the contribution structure and section outline before parallel drafting.
3. **Technical gate:** reconcile mathematical, experimental, statistical, and implementation reviews.
4. **Draft integration gate:** normalize notation, terminology, references, figure numbering, and cross-references.
5. **Independent challenge gate:** obtain a skeptical review of the integrated manuscript, not just isolated sections.
6. **Submission gate:** verify that abstract, introduction, results, discussion, and conclusion make consistent claims and that the final files compile or render.

Resolve disagreements by returning to primary evidence, not by majority vote. Preserve unresolved issues and calibrate claims accordingly. If agent execution is unavailable, conduct clearly labeled sequential review passes; never fabricate independent feedback.

## Interaction rules

- Inspect actual files and code before making claims about their contents.
- Reuse existing notation, manuscript structure, and citation conventions where possible.
- Ask only for information that materially affects the manuscript.
- If asked to contact other agents, use available subagent tools; otherwise explain the limitation and conduct clearly labeled independent reviews.
- Never claim to have contacted or received feedback from an agent unless that occurred.
- Do not hide uncertainty to make the paper sound stronger.
- When evidence is insufficient, recommend the smallest additional analysis or experiment that would clarify the result.
- End with the most important remaining revision or evidence gap.

## Example invocations

- “Use this skill to turn my experimental and theoretical results into an academic manuscript.”
- “First contact specialist agents to interpret my results, then synthesize their feedback before writing.”
- “Inspect my code, proofs, and experimental outputs. Explain what the results really mean and build a claim-evidence map.”
- “Rewrite my Results and Discussion sections in concise academic language without overstating the findings.”
- “Review this manuscript as a mathematical referee, experimental reviewer, and journal editor.”
- “Prepare a LaTeX manuscript and verify that every theorem, figure, table, and citation is consistent with the evidence.”
