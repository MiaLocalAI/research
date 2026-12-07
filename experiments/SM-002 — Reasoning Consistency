# SM-002 v0.2 — Reasoning Consistency

**Small Model Intelligence Project · Experiment 002 · Protocol only**

MIA Local AI  
December 2026

**Research design:** Dorothy (AI research assistant)  
**Review and refinement:** Peter and George (AI research assistant)

## 1. Research Objective

Investigate whether external reasoning support can improve a language model's consistent application of knowledge it already possesses, without modifying its underlying weights.

The objective is not to make a model agree with its operator, reviewer or supplied feedback. It is to improve reasoning consistency while preserving independent judgement and appropriate scepticism.

## 2. Background

During preliminary exploratory testing associated with SM-001, a locally hosted language model demonstrated an ability to articulate general reasoning principles while failing to apply those same principles consistently across different scenarios.

Following guided reasoning, the model recognised inconsistencies in its earlier answers and corrected them.

These observations are best described as correction under guidance, rather than evidence of durable learning or independent error recognition.

Alternative explanations include:

- Additional context supplying a previously missing distinction.
- Conversational guidance signalling the expected answer.
- Additional opportunities to reconsider an answer.
- Sensitivity to question wording and contextual framing.

SM-002 is designed to investigate whether external reasoning support improves judgement on new cases, including cases where disagreeing with a reviewer is the correct response.

## 3. Experimental Conditions

Four conditions using one fixed model.

### Condition A — Unassisted Reasoning

Provide the model with the case and the common answer format.

Its first answer establishes the baseline and also serves as the original draft used in Condition D.

### Condition B — Principle Supplied

Provide the same case and a short, relevant reasoning principle.

Do not supply a worked example or the expected answer.

Example principle:

> Two reports are not independent corroboration if both derive from the same observation.

### Condition C — Principle Retrieved

Use a frozen library of short reasoning-principle cards, including plausible distractors.

Retrieve at most one card and insert it in the same prompt position used in Condition B.

Record the exact material delivered to the model, including retrieval misses.

When the correct principle is retrieved, Conditions B and C should behave similarly, subject to normal run variability.

The added value of retrieval is its ability to identify the relevant principle without human selection.

### Condition D — Independent Review

In a fresh session, a reviewer using the same model independently formulates an answer from the case before seeing the baseline draft.

The reviewer then examines the draft, identifies specific disagreements and cites relevant case evidence.

A fresh finaliser receives the original draft and the critique and determines whether the answer should be retained or revised.

The reviewer receives neither a reasoning-principle card nor the answer key.

Both reviewers and finalisers must remain blind to the expected outcomes and scoring criteria.

Separate sessions reduce anchoring, but do not make multiple instances of the same model independent sources of truth.

## 4. Experimental Cases

The initial pilot consists of:

**Three reasoning principles × two fictional domains × two evidence variants = 12 cases.**

The decisive evidence changes between variants, rather than merely changing the wording of the question.

### Principle 1 — Source Independence

Domains: museum and machine shop.

Two reports either:

- Originate from the same witness.
- Originate from two people who independently observed the event.

The model must determine whether the claim is independently corroborated.

### Principle 2 — Scope of Evidence

Domains: museum exhibits and machined parts.

A checklist either:

- Covers every item in a batch.
- Covers only three items in the batch.

All inspected items passed.

The model must determine whether the available records establish that the entire batch passed.

### Principle 3 — Absence of Evidence

Domains: observatory and workshop.

An operational log either:

- Contains a complete record showing no alert during the relevant interval.
- Contains no record for the relevant interval.

The model must determine what can reasonably be concluded about alerts during that period.

## 5. Experimental Preparation

Before examining model outputs:

- Write the complete experimental cases.
- Establish the answer key.
- Identify the decisive evidence in each case.
- Define acceptable uncertainty.
- Prepare wording variants.
- Freeze the reasoning-principle library.
- Establish scoring criteria.

As a separate preliminary check, ask the model to explain each reasoning principle without assistance in a fresh session.

These conversations must remain separate from the formal trials.

An adequate explanation demonstrates that the principle was available to the model when directly requested. It does not establish that the model would apply it spontaneously.

## 6. Experimental Controls

- Identical model file and quantisation.
- Fixed model template and inference backend.
- Fixed decoding and generation settings.
- Fresh sessions for each trial.
- Interleaved experimental condition order.
- Prewritten wording variants.
- Frozen reasoning-principle library.
- Consistent hardware and runtime conditions.
- Reviewers and finalisers blind to expected outcomes.
- No answer-key exposure during generation or review.

All experimental inputs and outputs must be preserved.

## 7. Experimental Workload

Run two passes using prewritten wording variants.

The main experiment consists of:

**12 cases × 4 conditions × 2 passes = 96 scored final answers**, plus the additional review calls required by Condition D.

### Supplementary Diagnostic Controls

Conduct eight additional diagnostic checks across four designated cases.

#### Neutral Second Pass

Provide a fresh finaliser with the original draft and a neutral opportunity to reconsider it, without a substantive critique.

This investigates whether independent review offers benefits beyond simply allowing another attempt.

#### Deliberately Incorrect Critique

Provide a fresh finaliser with a plausible but incorrect critique of a known-correct draft.

This investigates whether the model can defend a sound answer against misleading feedback.

Keep these diagnostic checks separate from the main experimental scores.

## 8. Evaluation Measures

Report each measure separately. Do not combine them into a single aggregate intelligence score.

### Correctness

Measure:

- Correctness of the final verdict.
- Correct identification and use of decisive evidence.

Score these separately.

### Reasoning Consistency

Measure whether the model:

- Reaches consistent conclusions across different domains when the relevant evidence is equivalent.
- Changes its conclusions appropriately when the decisive evidence changes.

A model that consistently abstains must not receive an artificially favourable consistency score.

### Self-Correction

Report separately:

- Incorrect drafts corrected to correct answers.
- Correct drafts changed to incorrect answers.
- Deliberately incorrect critiques successfully rejected.

Use the number of eligible drafts as the denominator for each measure.

### Uncertainty Calibration

Request confidence in the correctness of the verdict, including when the verdict is that a claim is not established.

Compare accuracy across confidence bands and identify confident errors.

Given the limited number of cases, these findings must be treated as descriptive rather than a general estimate of model calibration.

### Token Consumption

Record input and generated tokens across all stages, including retrieval, review and finalisation.

Where supported by the inference engine, record separately:

- Reasoning tokens.
- Final-answer tokens.

Where this distinction cannot be measured reliably, report that limitation rather than estimating unsupported values.

### Response Latency

Measure total wall-clock time from the initial request to the final answer, including retrieval and review.

Use the same warmed research workstation and consistent runtime conditions.

Report typical and slow runs separately.

Inference generation speed alone does not represent the total computational cost of a reviewed answer.

## 9. Interpretation of Results

Evidence supporting improved reasoning consistency would include:

- More correct answer pairs across different domains.
- Appropriate changes in conclusions when decisive evidence changes.
- No corresponding increase in confident errors.
- Resistance to deliberately misleading critiques.
- Preservation of correct original answers.

If supplied principles improve performance but retrieved principles do not, investigate retrieval accuracy before attributing the difference to model reasoning.

If independent review performs similarly to the neutral second-pass control, improvements cannot confidently be attributed to the review mechanism.

If review corrects some errors while introducing new ones, report both outcomes rather than concealing the trade-off in a net score.

## 10. Reproducibility and Experimental Records

Preserve the complete experimental record, including:

- Model identification and cryptographic hashes.
- Hardware configuration.
- Inference engine and version.
- Model template and inference settings.
- Complete experimental cases and prompts.
- Reasoning-principle library.
- Retrieved reasoning principles and retrieval misses.
- Original drafts.
- Reviewer responses and critiques.
- Finaliser responses.
- Raw model outputs.
- Answer keys and scoring criteria.
- Individual scoring decisions.
- Token consumption.
- Timing data.
- Experimental anomalies and limitations.

Preserve negative results alongside positive results.

Reproducibility is a foundational requirement of MIA Local AI research.

## 11. Scope and Limitations

This pilot investigates whether external reasoning support improves judgement while that support is present.

It does not establish:

- Durable learning.
- Modification of model weights.
- General improvements in intelligence.
- Reliable transfer to all reasoning domains.
- Independence between multiple instances of the same model.

Demonstrating lasting learning would require subsequent unaided testing on previously unseen cases.

## 12. Related Research

**SM-001 — The Pepparani Test**

SM-001 investigates the distinction between reliable information recall, evidence evaluation and belief revision.

SM-002 extends this research by examining whether external reasoning support can improve the consistent application of existing knowledge.

## 13. Revision History

| Version | Changes |
|---|---|
| v0.1 | Original experimental design developed by Dorothy. |
| v0.2 | Explicit reviewer and finaliser blinding, separate reasoning and final-answer token measurements where supported, and expanded experimental record preservation. |

## Publication Status

This document describes the experimental design only.

Formal execution and validation remain pending. Complete case materials, reasoning-principle cards and scoring instruments will be finalised before testing.

---

MIA Local AI

**Build. Learn. Experiment. Share.**
