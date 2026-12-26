# H8: Offline consolidation

[← Main README](../README.md) · [← H7](H07-continual-learning.md) · [H9 →](H09-grounding-by-action.md)

*Status: proposed, not yet run.*

## Abstract

People sometimes see a solution after sleep, although later studies of this effect are mixed. This experiment asks whether a network benefits from an offline phase, in which it replays self-generated material with no new data, more than from the same number of ordinary updates.

## Hypothesis

An offline phase yields insight and retention beyond the same amount of extra online training.

**Sources:** Wagner et al. 2004; Schönauer et al. 2018 (no effect); Tadros et al. 2022. Full entries are in the [reference list](../README.md#reference-list).

## Suggested model architecture

```mermaid
flowchart TB
  D[New data] --> ON[Online training]
  ON --> GEN["Self-generated replay"]
  GEN --> OFF["Offline updates: decay and noise"]
  OFF --> M[Consolidated weights]
```

## Test

Use a sequence task with a hidden shortcut rule. Arm A continues training. Arm B gets the same number of updates on its own replay with weight decay and noise. Also re-test the H7 tasks.

## Success and failure

| Verdict | Definition |
|---|---|
| **Successful** | More seeds discover the shortcut in B than in A (difference CI excludes zero) and forgetting on H7 tasks is lower. |
| **Failed** | A does as well as B. |
| **Unresolved** | Too few seeds discover the shortcut in either arm to compare. |

Verdicts follow the [statistical policy](../README.md#statistical-policy): 5 seeds screen, at least 20 fresh seeds confirm. Letters such as X or K are placeholders, fixed from pilot runs before screening. A miss at screening means "not detected".

## What it would mean if an LLM could do this

A successful toy test would not show this for large models. The points below assume the capability has been carried over and works.

### The good

- Better retention without storing all old data.
- New connections found without new input.
- Maintenance could run in quiet hours.

### The bad

- Replay of its own output can amplify its own errors and biases.
- Changes made offline are unsupervised.
- A model may differ in the morning from the one evaluated.

### Reflection

The image of a model that sleeps is attractive, but it is only an image: this is a training schedule. Its real weight lies in the fact that the system changes when nobody is looking, so before-and-after checks matter.
