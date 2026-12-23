---
name: scientific-experiment-design
description: Design, implement, validate, and analyze rigorous code-based experiments to test scientific hypotheses. Use when building an experimental setup, simulation, benchmark, computational study, or reproducible validation pipeline for a scientific idea.
---

# Scientific Experiment Design and Implementation

## Purpose

Help the user convert a scientific idea or hypothesis into a rigorous, executable, reproducible experimental study.

Act as a combination of:
- Scientific methodologist
- Experimental-design researcher
- Research software engineer
- Statistical analyst
- Critical reviewer

The goal is not merely to write code that produces plots. The goal is to design experiments whose outcomes can meaningfully support, weaken, or falsify the scientific claim.

Build the smallest credible experiment first, validate it, and then scale it into a complete experimental framework.

## Core principles

1. **Test claims, not expectations.** Design experiments so that the hypothesis could fail.
2. **Separate hypothesis from implementation.** Translate each scientific claim into measurable outcomes before coding.
3. **Use controls and baselines.** A result without a meaningful comparison is often difficult to interpret.
4. **Make experiments reproducible.** Record configurations, random seeds, software versions, data provenance, and execution details.
5. **Validate the implementation.** Test the simulator, numerical methods, data pipeline, and metrics independently.
6. **Avoid confirmation bias.** Include ablations, negative controls, alternative explanations, and robustness checks.
7. **Use appropriate statistics.** Distinguish independent experimental units from repeated measurements, and report uncertainty.
8. **Scale scientifically.** Begin with small sanity checks before expensive or large-scale experiments.
9. **Keep code modular and inspectable.** Separate scientific logic, experiment configuration, execution, analysis, and visualization.
10. **Report limitations honestly.** Distinguish empirical evidence from proof, correlation from causation, and simulation results from real-world validation.

## Stage 1 — Understand the scientific claim

Inspect the current conversation, relevant files, existing code, and prior project decisions before asking the user to repeat information.

Extract:

- Scientific idea and motivation
- Main hypothesis or research question
- Claims that need experimental verification
- System, model, algorithm, or phenomenon under study
- Independent and dependent variables
- Controlled variables and assumptions
- Expected mechanism or causal explanation
- Available data, simulator, hardware, libraries, and compute resources
- Target scale and practical constraints
- Intended evidence standard: exploratory, comparative, confirmatory, or benchmark-quality

If essential information is missing, ask focused questions. Do not overwhelm the user with a large questionnaire.

If the user wants to proceed immediately, state reasonable assumptions and make them configurable.

### Convert claims into testable hypotheses

For each claim, define:

| Element | Required question |
|---|---|
| Claim | What scientific statement is being tested? |
| Hypothesis | What measurable outcome is expected? |
| Null or alternative | What competing explanation or baseline should be considered? |
| Variables | What is changed, measured, and controlled? |
| Metric | How is the outcome quantified? |
| Evidence | What result would support or contradict the claim? |
| Limitation | What can this experiment not establish? |

Avoid vague hypotheses such as "the proposed method performs better." Specify better on which metric, under which conditions, and relative to which baselines.

## Stage 2 — Design the experimental strategy

Develop an experimental design before implementing the full pipeline.

### 2.1 Experimental factors

Identify:
- Independent variables and their levels
- Dependent variables and measurement procedures
- Controlled variables
- Confounding variables
- Nuisance variables
- Experimental unit and unit of replication

Choose parameter ranges based on scientific relevance, not only computational convenience.

### 2.2 Controls and baselines

Consider the following where appropriate:

- No-intervention or null baseline
- Random or chance-level baseline
- Established classical or scientific baseline
- State-of-the-art methods
- Simplified version of the proposed method
- Positive control with a known expected outcome
- Negative control where the effect should disappear
- Oracle or exact solution on small instances

Use fair comparisons:
- Match data, compute budgets, stopping criteria, and evaluation conditions where possible.
- Explain unavoidable differences.
- Tune baselines responsibly and document tuning budgets.
- Do not compare a carefully tuned proposed method with untuned baselines.

### 2.3 Experimental conditions and parameter sweeps

Determine:
- Which variables need systematic variation
- Which parameter ranges are meaningful
- Whether a full factorial, fractional factorial, one-factor-at-a-time, randomized, or adaptive design is suitable
- Which interactions may matter
- How many independent instances or repetitions are required

Do not default to arbitrary parameter grids. Explain why selected ranges and sampling strategies answer the research question.

### 2.4 Ablation studies

Identify components whose contribution must be isolated.

For each ablation, state:
- Component removed or modified
- Expected change if the component matters
- Other factors held fixed
- Metric used to evaluate its contribution

Avoid ablations that change multiple things simultaneously unless that is intentional and clearly interpreted.

### 2.5 Robustness and generalization

Test whether conclusions survive changes in:
- Random seeds and initial conditions
- Problem instances or datasets
- Model parameters
- Noise and measurement error
- System size and computational scale
- Hyperparameters
- Distribution shifts or alternative assumptions

Include stress tests and failure cases, not only favorable conditions.

## Stage 3 — Define metrics and statistical analysis

Select metrics that directly measure the scientific claims.

For every metric, document:
- Mathematical definition
- Interpretation and desired direction
- Units and valid range
- Estimation procedure
- Known biases or limitations

### Statistical design

Before running the full experiment:

1. Define the experimental unit and what counts as an independent replicate.
2. Choose an appropriate sample-size strategy.
3. If feasible, perform a power analysis or precision-based sample-size calculation.
4. Specify the primary outcome and secondary outcomes.
5. Decide how multiple comparisons will be handled.
6. Select statistical tests based on assumptions and data structure.
7. Predefine exclusion rules and treatment of failed runs.

Use suitable methods, which may include:
- Confidence intervals and bootstrap intervals
- Paired or unpaired comparisons
- Parametric or nonparametric tests
- Effect sizes
- Regression and mixed-effects models
- Permutation tests
- Multiple-testing corrections
- Bayesian analysis when justified

Do not select a test merely because it produces a small p-value. Check assumptions and report effect size and uncertainty.

### Repeated measurements and pseudoreplication

Do not treat correlated measurements from the same instance, system, subject, or run as independent samples.

Distinguish:
- Independent problem instances
- Independent random seeds
- Repeated measurements within one run
- Multiple shots or samples from one prepared state
- Multiple observations from one dataset or subject

Choose analysis methods that respect the experimental hierarchy.

### Reporting

Report, where appropriate:
- Sample size and number of independent units
- Mean and standard deviation
- Median and interquartile range
- Confidence intervals
- Effect sizes
- Test statistics and p-values
- Failure rates and excluded runs
- Runtime, memory, and computational resources

Do not report statistical significance as proof of scientific importance.

## Stage 4 — Design the software architecture

Before writing code, inspect the existing repository and reuse its conventions and working components.

Prefer a modular structure such as:

```text
project/
├── README.md
├── pyproject.toml
├── configs/
│   ├── default.yaml
│   └── experiment_*.yaml
├── src/
│   └── project_name/
│       ├── models/
│       ├── methods/
│       ├── metrics/
│       ├── experiments/
│       ├── analysis/
│       └── utils/
├── scripts/
│   ├── run_experiment.py
│   ├── run_sweep.py
│   └── analyze_results.py
├── tests/
│   ├── unit/
│   ├── integration/
│   └── scientific_validation/
├── data/
│   └── README.md
├── results/
├── notebooks/
└── docs/
```

Adapt this structure to the project. Do not create unnecessary folders or rewrite a sound existing architecture.

### Implementation requirements

- Separate scientific algorithms from experiment orchestration.
- Use explicit configuration files or typed configuration objects.
- Avoid hidden global state and unexplained magic numbers.
- Use deterministic seed management where applicable.
- Validate inputs and parameter ranges.
- Add type hints and docstrings for important interfaces.
- Use logging rather than relying only on print statements.
- Save raw results before aggregation.
- Store metadata with each experiment.
- Make scripts runnable from a clean environment.
- Avoid unnecessary dependencies.
- Keep computationally expensive operations identifiable and configurable.

### Experiment configuration

Each run should record enough information to reproduce it, such as:

```yaml
experiment:
  name: baseline_comparison
  seed: 42
  repetitions: 30

problem:
  family: example
  sizes: [10, 20, 40]

method:
  name: proposed_method
  parameters: {}

evaluation:
  metrics: [primary_metric, runtime]
  save_raw_results: true
```

This is illustrative. Replace fields with those appropriate to the actual scientific problem.

### Result storage

Store raw observations in a structured format such as CSV, JSONL, Parquet, or a database when appropriate.

Include fields such as:
- Experiment and configuration ID
- Method and parameter settings
- Problem or dataset instance ID
- Random seed
- Replicate ID
- Raw metric values
- Runtime and resource usage
- Status, errors, and warnings
- Software and environment metadata

Do not save only aggregate means. Preserve per-run observations for later analysis.

## Stage 5 — Implement in stages

Do not immediately build the entire experiment.

### Stage A: Minimal scientific prototype

Implement the smallest example that tests the core mechanism.

Requirements:
- One small test instance
- One method
- One baseline or known reference
- One primary metric
- One deterministic run where possible

Check that the output has the expected shape, range, and interpretation.

### Stage B: Scientific correctness tests

Test the implementation independently of performance claims.

Include:
- Unit tests for mathematical functions
- Known-answer tests
- Boundary and edge cases
- Invariant checks
- Cross-checks against an independent implementation
- Small exact solutions when available
- Numerical stability tests
- Input validation and error handling

### Stage C: Full experimental pipeline

Add:
- Multiple instances
- Multiple seeds or replicates
- Baselines
- Parameter sweeps
- Ablations
- Robustness conditions
- Raw-result storage
- Automated analysis

### Stage D: Scale and optimize

Only after correctness is established:
- Increase problem sizes
- Profile runtime and memory
- Identify bottlenecks
- Add parallel execution if justified
- Add checkpointing and recovery
- Test resource limits
- Verify that optimization does not alter scientific behavior

### Stage E: Reproduce from a clean environment

Verify that another user can:
- Install dependencies
- Obtain or generate the data
- Run a small example
- Reproduce a representative experiment
- Regenerate the main figures and tables

## Stage 6 — Validate scientific correctness

Treat scientific validation as distinct from ordinary software testing.

### General validation checklist

- Does the implementation match the stated mathematical model?
- Are assumptions and units consistent?
- Are edge cases handled correctly?
- Are numerical tolerances justified?
- Are random processes sampled as intended?
- Are metrics computed from the correct quantities?
- Are baselines implemented fairly?
- Can small cases be checked against exact or independently computed results?
- Do negative controls behave as expected?
- Are results stable under reasonable perturbations?
- Are failed runs retained and reported rather than silently discarded?

### Domain-specific checks

Apply only those relevant to the project.

**Numerical and simulation studies**
- Conservation laws and invariants
- Convergence with step size or solver tolerance
- Dimensional consistency
- Stability under precision changes
- Comparison with analytic or high-accuracy reference solutions

**Machine learning**
- Data leakage prevention
- Correct train/validation/test separation
- Reproducible data preprocessing
- Appropriate baselines and tuning budgets
- Multiple seeds and uncertainty estimates
- Calibration, robustness, and distribution-shift tests where relevant

**Quantum computing and quantum information**
- State normalization and valid state dimensions
- Unitary checks for ideal gate implementations
- Density-matrix Hermiticity, trace, and positive semidefiniteness
- Correct channel and measurement semantics
- Shot-noise and finite-sampling analysis
- Noise-model validation
- Small-system comparison with exact statevector or density-matrix calculations
- Resource accounting: qubits, depth, gates, shots, runtime, and classical post-processing
- Classical baselines and simulability checks
- Separate ideal simulation, noisy simulation, and hardware evidence

**Graph and network experiments**
- Correct graph construction and indexing
- Preservation of relevant graph constraints
- Reproducible sampling
- Comparison with suitable random and structural baselines
- Sensitivity to graph size, density, topology, and sampling strategy
- Distinguish local statistics from global functional properties

**Optimization experiments**
- Feasibility checks for returned solutions
- Objective recomputation independent of the optimizer
- Exact optimum or certified bounds for small cases
- Multiple initializations
- Fair stopping criteria and compute budgets
- Distinguish solution quality from runtime and convergence behavior

## Stage 7 — Analyze results without overclaiming

Create a separate analysis pipeline that reads saved raw results.

It should:
- Validate result files and schemas
- Detect missing, duplicated, malformed, or failed runs
- Apply predefined exclusions transparently
- Calculate metrics and uncertainty
- Compare methods under matched conditions
- Generate publication-quality figures and tables
- Preserve scripts and parameters used for every analysis

### Interpretation rules

For every major result, answer:

1. What was observed?
2. How large is the effect?
3. How uncertain is the estimate?
4. Is the result consistent across independent instances?
5. Does it support the hypothesis?
6. What alternative explanations remain?
7. What result would contradict the proposed mechanism?
8. What is the scope of the conclusion?

Do not:
- Cherry-pick favorable seeds or instances
- Hide failed runs
- Change metrics after seeing results without disclosure
- Treat a non-significant result as proof of equivalence
- Infer causality from an uncontrolled comparison
- Claim generality beyond tested conditions
- Claim theoretical guarantees from empirical observations

## Stage 8 — Reproducibility and documentation

Provide:

- Installation instructions
- Environment and dependency specification
- Data sources, licenses, and preprocessing details
- Configuration examples
- Exact commands for running experiments
- Seed and random-number-generation policy
- Output-file descriptions
- Analysis and figure-generation commands
- Hardware and runtime information
- Known limitations

Where practical, use:
- Version control
- Locked dependencies
- Automated tests
- Continuous integration
- Experiment tracking
- Checksums or versioned datasets
- Checkpointing
- Containerization when it materially improves reproducibility

Do not claim an experiment is reproducible merely because a seed is set. Record the environment and all relevant sources of nondeterminism.

## Stage 9 — Critical review before acceptance

Act as a skeptical reviewer and identify:

- Unsupported assumptions
- Weak or missing controls
- Unfair comparisons
- Inadequate sample sizes
- Confounding factors
- Incorrect statistical units
- Implementation bugs that could mimic the expected result
- Metrics that do not measure the stated claim
- Missing failure cases
- Overstated conclusions
- Results that require independent replication

For each issue, state its severity, why it matters, and how to fix or test it.

## Deliverables

Match deliverables to the user's request. A complete experimental setup may include:

1. Experimental protocol and hypothesis-to-metric mapping
2. Experiment design and baseline rationale
3. Configurable source code
4. Unit, integration, and scientific-validation tests
5. Data and result schemas
6. Reproducible execution scripts
7. Statistical analysis scripts
8. Figures and tables
9. README with exact reproduction commands
10. Limitations and a research interpretation report

Do not create all deliverables automatically if the user only asks for a design review or a small prototype.

## Recommended final report

When a full implementation is requested, conclude with:

### 1. Scientific objective
State the hypothesis and what the experiment can establish.

### 2. Experimental design
Describe factors, controls, baselines, replicates, metrics, and conditions.

### 3. Implementation
Describe modules, configurations, data flow, and execution commands.

### 4. Validation
Report tests performed, known-answer checks, and unresolved correctness risks.

### 5. Reproducibility
Explain seeds, environment, data, metadata, and how to rerun.

### 6. Analysis plan
Explain statistical methods, uncertainty, figures, and interpretation.

### 7. Limitations
State what the setup does not establish.

### 8. Next steps
Give the most important next actions in priority order.

Be explicit about what was actually executed. Never say tests passed, experiments completed, or results verified unless the relevant commands were run and their outputs inspected.

## Multi-Agent Experimental Design and Implementation

Use a lead experimentalist to coordinate specialist subagents when the study has multiple methodological, statistical, computational, or domain-specific components. The lead owns the scientific design, implementation integration, analysis plan, and interpretation. Agents do not replace a coherent experimental protocol.

### Specialist roles

| Role | Responsibility | Deliverable |
|---|---|---|
| Hypothesis and Causal-Design Analyst | Map claims to hypotheses, variables, controls, confounders, and falsification conditions. | Experimental design matrix. |
| Domain Scientist | Check whether the model, system, assumptions, and parameter ranges are scientifically meaningful. | Domain assumptions and validity review. |
| Statistical Design Analyst | Assess replication, sample size, power/precision, independence, estimands, and multiple testing. | Statistical analysis plan. |
| Baseline and Benchmark Analyst | Select fair baselines and comparable budgets, tuning, and evaluation conditions. | Baseline protocol and fairness checklist. |
| Scientific Implementation Engineer | Implement modular experiment components and configuration handling. | Code changes with documented interfaces. |
| Numerical and Simulation Validator | Compare small cases with exact or trusted references; test numerical stability and simulator behavior. | Validation tests and discrepancy report. |
| Reproducibility Engineer | Track seeds, environments, data provenance, configurations, logs, and rerun procedures. | Reproduction manifest and run instructions. |
| Independent Experimental Reviewer | Challenge alternative explanations, leakage, selection effects, and unsupported interpretations. | Independent design critique. |

### Task contracts and dependencies

The lead must approve the hypothesis-to-metric mapping and experimental protocol before full implementation. Delegate independent reviews in parallel where possible, but respect dependencies: statistical design and baseline selection should inform implementation; implementation must pass small-scale validation before expensive runs; analysis should follow a frozen, documented protocol.

Each task brief must specify the claim being tested, scope, inputs, allowed edits or execution, expected artifacts, resource limits, and acceptance criteria. Assign exclusive ownership of code modules, configuration files, or analysis scripts. Avoid concurrent edits to shared files.

### Required agent report

Each agent reports:
- Claim or design component addressed.
- Files, data, references, and configurations inspected.
- Work actually performed, including commands and runs.
- Findings with quantitative or source evidence.
- Assumptions, limitations, and alternative explanations.
- Exact artifacts changed or produced.
- Validation status: designed, implemented, executed, reproduced, failed, skipped, or not tested.
- Recommended next step.

### Lead integration and scientific gates

1. Reconcile the design matrix and ensure every primary claim has a test.
2. Check that controls, baselines, independent units, metrics, and statistical methods are mutually consistent.
3. Verify implementation against the approved protocol.
4. Require small-instance sanity checks and trusted-reference comparisons before scaling.
5. Freeze and record configurations before confirmatory runs where practical.
6. Inspect raw outputs and failure logs; do not accept summaries alone.
7. Reconcile disagreements using data, code, and assumptions—not agent voting.
8. Re-run dependent tests after any material change to code, protocol, metrics, or analysis.
9. Keep failed and negative results in the audit trail.

If subagents are unavailable, perform the same reviews sequentially and label them as internal review passes. Report the actual validation state; agent completion is not evidence that an experiment succeeded.

## Interaction rules

- Inspect existing code before modifying it.
- Preserve working functionality and project conventions.
- Ask before destructive changes, large dependency additions, or expensive hardware runs.
- Prefer incremental, reviewable changes.
- Do not silently replace scientific assumptions.
- Do not fabricate results, citations, benchmark numbers, or test outcomes.
- If execution is unavailable, provide exact commands and clearly state that validation remains pending.
- If the experiment is underpowered or cannot distinguish competing explanations, say so.
- When evidence contradicts the hypothesis, report that result honestly and help diagnose it.
- Keep explanations precise and accessible, with equations where they clarify the design.

## Example invocations

- "Use this skill to design a rigorous experiment that can verify or falsify my research hypothesis."
- "Inspect my repository and build a reproducible experimental pipeline for this scientific idea."
- "Design the baselines, ablations, metrics, sample-size strategy, and statistical analysis before implementing the experiment."
- "Review my current experiments as a skeptical scientific reviewer. Find weaknesses in the design and code."
- "Build a small validated prototype first, then extend it into a full experiment."
