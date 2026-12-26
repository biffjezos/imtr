# H1: Correctness readout

[← Main README](../README.md) · [H2 →](H02-built-in-verification.md)

*Status: proposed, not yet run.*

## Abstract

A language model can produce a wrong answer in the same fluent tone as a right one. This experiment asks whether the network already holds information about its own correctness before it answers, and whether a small probe can read it out. It is the cheapest test in the programme and the base for H5 and H14. A positive result would mean the model's internal state separates right from wrong better than its stated token probabilities do.

## Hypothesis

Correctness is detectable from internal activations before the answer is emitted. If computing an answer leaves traces of how well that computation went, a second, much simpler network should be able to decode them without any introspection by the model itself.

**Sources:** Fleming & Lau 2014 (how to measure metacognition in humans); Huang et al. 2023 (motivation from LLM self-correction). Full entries are in the [reference list](../README.md#reference-list).

## Suggested model architecture

```mermaid
flowchart TB
  LLM["Small transformer, frozen"] --> H["Hidden states before the answer"]
  H --> PR["Logistic probe"]
  PR --> C["Estimated chance of being correct"]
  LLM --> A[Answer]
```

## Test

Train a small transformer on modular arithmetic and freeze checkpoints. Train a logistic probe per layer on pre-answer activations to predict whether the answer will be correct. Evaluate on held-out items against the confidence given by the model's own token probabilities.

## Success and failure

| Verdict | Definition |
|---|---|
| **Successful** | Probe AUC above 0.65 at late layers **and** above the AUC of the token probabilities on the same items, while those probabilities stay miscalibrated. |
| **Failed** | Probe AUC at or below 0.65, or no better than the token probabilities. |
| **Unresolved** | The model solves nearly everything or nearly nothing, so there are too few errors or successes to separate. |

Verdicts follow the [statistical policy](../README.md#statistical-policy): 5 seeds screen, at least 20 fresh seeds confirm. Letters such as X or K are placeholders, fixed from pilot runs before screening. A miss at screening means "not detected".

## What it would mean if an LLM could do this

A successful toy test would not show this for large models. The points below assume the capability has been carried over and works.

### The good

- Answers could carry a warning when the internal signal is weak.
- Hard cases could be sent to a person or a tool only when needed.
- Researchers get a measurable handle on what a model holds but does not say.

### The bad

- A probe is often right, not always; users may trust its green light too much.
- The probe can break on topics unlike its training data.
- If the signal is used as a training target, the model may learn to look confident to the probe.

### Reflection

A model that could signal doubt would be easier to work with, much as a colleague who says "check this one". It would not mean the model feels unsure. The practical danger is that a number looks more authoritative than it is.
