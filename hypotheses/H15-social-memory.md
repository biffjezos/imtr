# H15: Social memory

[← Main README](../README.md) · [← H14](H14-genuine-uncertainty.md) · [H16 →](H16-developmental-order.md)

*Status: proposed, not yet run.*

## Abstract

A model meets each person as a stranger unless earlier text is supplied. This experiment asks whether keeping a persistent state for each individual, updated after each encounter, lets a system judge reliability correctly after long gaps and after a betrayal of trust.

## Hypothesis

Relationships need a persistent state per individual, updated after each encounter.

**Sources:** Rabinowitz et al. 2018. Full entries are in the [reference list](../README.md#reference-list).

## Suggested model architecture

```mermaid
flowchart TB
  ID[Partner identity] --> ST[(State per partner)]
  ENC[Encounter outcome] --> UP["Update"] --> ST
  ST --> POL[Policy] --> ACT["Trust or withhold"]
```

## Test

Play a repeated trust game with synthetic partners of differing reliability, long gaps and one sudden betrayal. Compare context only, retrieval and a per-partner state vector.

## Success and failure

| Verdict | Definition |
|---|---|
| **Successful** | The state-vector agent stays better calibrated per partner after gaps and updates faster after betrayal than both others. |
| **Failed** | Context or retrieval does as well. |
| **Unresolved** | Partners are so predictable that every arm succeeds. |

Verdicts follow the [statistical policy](../README.md#statistical-policy): 5 seeds screen, at least 20 fresh seeds confirm. Letters such as X or K are placeholders, fixed from pilot runs before screening. A miss at screening means "not detected".

## What it would mean if an LLM could do this

A successful toy test would not show this for large models. The points below assume the capability has been carried over and works.

### The good

- Continuity: it remembers what matters to you.
- Help fitted to the person.
- Notices when a pattern of behaviour changes.

### The bad

- A profile of each person, including judgements about their reliability.
- A bad first impression can persist unfairly.
- Familiarity can be used to persuade, sell or create dependence.

### Reflection

Remembering a person is the start of a relationship, and a relationship with a product run by someone else is unequal. People should know what is remembered and judged about them, and be able to start again.
