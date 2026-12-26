# H2: Built-in verification

[← Main README](../README.md) · [← H1](H01-correctness-readout.md) · [H3 →](H03-latent-drafting.md)

*Status: proposed, not yet run.*

## Abstract

Models are often checked by a second model or an external tool. This experiment asks whether the judgement of correctness can be trained into the same network, so that it solves tasks better with no checker at inference time. It builds on H1: where H1 only reads the signal, H2 uses it to reshape the weights.

## Hypothesis

Verification can be baked into weights, not bolted on as an external judge. An auxiliary objective that predicts final correctness may push the shared layers to represent what makes a solution right.

**Sources:** Process reward model literature; RL-from-outcome training (o1/R1 style). Full entries are in the [reference list](../README.md#reference-list).

## Suggested model architecture

```mermaid
flowchart TB
  IN[Task] --> SH["Shared transformer layers"]
  SH --> ANS["Answer head"]
  SH --> VER["Auxiliary correctness head"]
  VER -. loss during training .-> SH
```

## Test

Retrain the H1 model with an auxiliary head predicting final correctness. Compare solve rate and calibration with a baseline of equal size and compute, with no external checker at inference.

## Success and failure

| Verdict | Definition |
|---|---|
| **Successful** | Solve rate rises by at least X percentage points (bootstrap 95% CI excludes zero) and calibration is no worse. |
| **Failed** | No gain in solve rate, or the gain disappears when compute is matched. |
| **Unresolved** | Calibration improves but solve rate does not: the head learned to judge but did not help solve. |

Verdicts follow the [statistical policy](../README.md#statistical-policy): 5 seeds screen, at least 20 fresh seeds confirm. Letters such as X or K are placeholders, fixed from pilot runs before screening. A miss at screening means "not detected".

## What it would mean if an LLM could do this

A successful toy test would not show this for large models. The points below assume the capability has been carried over and works.

### The good

- Fewer errors without running a second model.
- Lower cost and delay than external checking.
- Verification is available offline.

### The bad

- The judge and the solver share blind spots.
- An outside audit becomes easy to skip.
- Training on self-judgement can reward answers that merely look checkable.

### Reflection

Building the check into the model is convenient, and that is also the worry. People do not mark their own exams for good reason. External verification should remain where mistakes are costly.
