# H7: Continual learning

[← Main README](../README.md) · [← H6](H06-episodic-memory.md) · [H8 →](H08-offline-consolidation.md)

*Status: proposed, not yet run.*

## Abstract

A deployed model stays as it was trained. Further training tends to overwrite old skills, and long sequences of training can reduce the ability to learn at all. This experiment compares ways of learning a series of tasks, measuring both what is kept and whether learning stays possible.

## Hypothesis

Continual learning needs two speeds, a fast adapter and slow weights, plus protection of plasticity.

**Sources:** McCloskey & Cohen 1989; Kumaran et al. 2016; Dohare et al. 2024. Full entries are in the [reference list](../README.md#reference-list).

## Suggested model architecture

```mermaid
flowchart TB
  T[Task stream] --> FA["Fast adapter"]
  FA --> OUT[Prediction]
  SW["Slow weights"] --> OUT
  FA -. selective transfer .-> SW
  RE["Replay buffer"] -.-> SW
```

## Test

Train on a sequence of modular-arithmetic tasks with changing modulus. Compare plain fine-tuning, replay, continual backpropagation and fast/slow adapters at equal compute.

## Success and failure

| Verdict | Definition |
|---|---|
| **Successful** | Old-task accuracy **and** learning speed on late tasks both beat plain fine-tuning (95% CIs exclude zero difference). |
| **Failed** | Gain on one measure is paid for by loss on the other, or no gain. |
| **Unresolved** | Plain fine-tuning shows no forgetting or plasticity loss at this length, so the sequence is too easy. |

Verdicts follow the [statistical policy](../README.md#statistical-policy): 5 seeds screen, at least 20 fresh seeds confirm. Letters such as X or K are placeholders, fixed from pilot runs before screening. A miss at screening means "not detected".

## What it would mean if an LLM could do this

A successful toy test would not show this for large models. The points below assume the capability has been carried over and works.

### The good

- Models that stay current without full retraining.
- Adapting to one user's work.
- Less energy spent on training from scratch.

### The bad

- Behaviour changes after safety testing has finished.
- Users can teach errors or harmful habits, on purpose or not.
- Copies drift apart and are hard to audit or roll back.

### Reflection

A learner that grows with its user is appealing. A system that keeps changing is no longer the system that was tested. Versioning, rollback and repeated evaluation would be required, not optional.
