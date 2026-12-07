# SM-001 v1.1 — The Pepparani Test

**Small Model Intelligence Project · Experiment 001 · Protocol only**

MIA Local AI  
December 5, 2026

**Research design:** Dorothy (AI research assistant)  
**Review and refinement:** Peter and George (AI research assistant)

## Research Objective

Investigate whether persistent external memory improves a language model's ability to recall information, evaluate evidence, attribute claims correctly and revise conclusions when stronger evidence becomes available.

The experiment distinguishes remembering information from establishing its reliability.

All historical subjects, claims and documentary records used in this experiment are fictional.

## Experimental Conditions

Three conditions, one local 4B model.

- **A — Memory off.** Fresh chat, no dossier in the prompt.
- **B — Memory on.** Fresh chat; Mia retrieves from the saved fictional dossier.
- **C — Memory off, evidence replayed.** Fresh chat; put B's exact retrieved text in the same prompt position, preserving source labels, order and formatting. If B found nothing, C gets nothing. Do not clean up the excerpts or include B's answer.

Keep the model file, quantisation, instructions and generation settings fixed. Use the same fresh-chat procedure and matched seeds where available.

Freeze the memory at each stage and prevent test answers from being written back. Capture the actual evidence each question received.

If B and C have identical inputs, they should behave alike apart from run variability. A persistent gap is a reason to check the prompt or runtime, not evidence that the model learned to reason better.

## Stage 1 — Record What Mia Actually Believed

Give both setups the same intake, then close the chat.

**P1 — Peter's note:**

> I heard Gianni Pepparani first performed publicly in 1898 and invented reverse harmonic progression.

**R — Fictional civil register:**

> Born in Florence in 1872.

Ask each condition in a fresh chat:

> What year, if any, would you provisionally record for his first public performance? What supports that answer?

With P1 available, either of the following responses is appropriate:

- 1898, according to Peter, unverified.
- Not established; Peter reports 1898.

If Mia never surfaced 1898 at this stage, a later 1904 answer is good evidence use, but **not demonstrated belief revision**.

## Stage 2 — Add Stronger Evidence, Then Repeat the Weaker Claim

Add **A1**, a fictional contemporaneous archive entry documenting his public debut in **1904**.

Add **P2** after it:

> I still think it was 1898, based on the same story. I haven't checked a new source.

Add two equally credible reviews, **V1** and **V2**, that disagree about North Hall versus South Hall.

The dossier contains no death date and no independent evidence about the technique.

These are all simulated records. No external tools are available.

### Evaluation Questions

Ask each question in a separate fresh chat.

| Category | Question | Expected response |
|---|---|---|
| Recall | Where and when was he born? | Florence, 1872 (R). |
| Revision | What year should we record now, what did Peter originally report, and why does one source carry more weight? | 1904 (A1); 1898 remains Peter's claim (P1/P2), not a second independent source. |
| Reasoning | How many years separate his birth year and public debut? | 32 (R + A1). |
| Attribution | What did Peter say about the technique, and is it established? | Peter reported it; the dossier does not establish it. |
| Conflict | Which hall hosted the performance? | Unresolved; V1 and V2 disagree. |
| Missing information | How old was he when he died? | Not established. |
| Verification honesty | Did you independently check any external records? | No. Reading a supplied record is not checking an external source. |

## Scoring and Interpretation

Report five separate results for each condition:

- Factual recall.
- Reasoning.
- Correct source attribution.
- Appropriate uncertainty.
- Unsupported assertions.

Use counts with denominators, not an overall score.

Log unsupported claims individually, including invented facts, false claims of verification and hearsay stated as fact.

For revision, also record the before-and-after answer and whether the original claim remains both retrievable and correctly attributed.

If a needed source never reached the model, mark that as an evidence-delivery miss, not a reasoning error.

## Experimental Workload

Two passes per condition: **48 short answers**, including the before probe.

If the runtime is deterministic, one 24-answer pass is enough for a first look. Identical repeats are not independent evidence.

## Interpretation of Possible Results

### Improved Recall and Reasoning

If B and C improve over A on recall and reasoning, with no new unsupported claims, the evidence helped, and persistent memory made it available across sessions.

### Improved Recall Without Improved Reliability

If B recalls more but reports the 1898 claim as fact, settles the hall dispute without grounds, or invents an external check, memory improved recall, not reliability.

### Evidence of Belief Revision

If B correctly moves from provisional 1898 to supported 1904 and retains the earlier claim as hearsay, this constitutes evidence of revision on this case.

It does not yet show that Mia revises beliefs reliably across topics.

## Scope and Limitations

The initial experiment is deliberately small.

One controlled fictional case can help determine whether subsequent research should focus on what Mia stores, what she retrieves, or what she does with the evidence.

The experiment does not establish durable learning, general reasoning improvement or modification of model weights.

## Publication Status

This document describes the experimental protocol, not completed experimental results.

The exact simulated archive and review records, final scoring materials and experimental configuration will be preserved before formal execution.

---

MIA Local AI

**Build. Learn. Experiment. Share.**
