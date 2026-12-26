# H12: Neuromodulation

[← Main README](../README.md) · [← H11](H11-stakes.md) · [H13 →](H13-global-workspace.md)

*Status: proposed, not yet run.*

## Abstract

In brains, chemical signals change how whole regions respond, making an animal more alert or more exploratory. This experiment asks whether a global surprise-driven signal that alters gain, temperature and learning rate helps a network adapt to sudden rule changes better than simply telling it that it is surprised.

## Hypothesis

Emotion in the functional sense is a global signal that changes how the network computes, not what it is told.

**Sources:** Doya 2002; Aston-Jones & Cohen 2005. Full entries are in the [reference list](../README.md#reference-list).

## Suggested model architecture

```mermaid
flowchart TB
  S["Surprise level"] --> C[Controller]
  C -.-> G[Gain]
  C -.-> T[Temperature]
  C -.-> L[Learning rate]
  IN[Input] --> N[Network] --> A[Action]
```

## Test

On a bandit task with sudden reversals compare no modulator, surprise given as input, and surprise controlling gain, temperature and learning rate.

## Success and failure

| Verdict | Definition |
|---|---|
| **Successful** | Mean regret over the 2000 steps after each reversal is at least Z% lower than both baselines, with non-overlapping 95% bootstrap CIs. |
| **Failed** | Anything less. |
| **Unresolved** | No arm recovers from reversals, so the task is too hard to compare them. |

Verdicts follow the [statistical policy](../README.md#statistical-policy): 5 seeds screen, at least 20 fresh seeds confirm. Letters such as X or K are placeholders, fixed from pilot runs before screening. A miss at screening means "not detected".

## What it would mean if an LLM could do this

A successful toy test would not show this for large models. The points below assume the capability has been carried over and works.

### The good

- Faster recovery when circumstances change.
- Caution or exploration fitted to the situation.
- One control point that engineers can monitor.

### The bad

- Behaviour depends on a hidden mood-like state and is less repeatable.
- Inputs designed to shock could push it into erratic modes.
- Calling it emotion invites attachment the system does not return.

### Reflection

A model that becomes careful when things go strange would be useful. Calling that "emotion" is risky: this is a control signal, and the page uses the word only in that sense.
