# H16: Developmental order

[← Main README](../README.md) · [← H15](H15-social-memory.md)

*Status: proposed, not yet run.*

## Abstract

Children learn in a rough order, and some abilities depend on early experience. This experiment asks whether the order in which a network sees the same data changes how well it generalizes, and whether a period of corrupted input early on does more lasting harm than one later.

## Hypothesis

The order of experience shapes later generalization.

**Sources:** Elman 1993; Rohde & Plaut 1999 (dispute it); Bengio et al. 2009; Achille et al. 2019. Full entries are in the [reference list](../README.md#reference-list).

## Suggested model architecture

```mermaid
flowchart TB
  D["Same token budget"] --> S["Shuffled order"]
  D --> G["Simple to complex"]
  C["Corrupted window: early or late"] -.-> G
  S --> E["Test on deeper nesting"]
  G --> E
```

## Test

On a synthetic grammar with equal total tokens compare shuffled and simple-to-complex order. Add a corrupted window early or late, then continue on clean data.

## Success and failure

| Verdict | Definition |
|---|---|
| **Successful** | Staged training generalizes better to deeper nesting (CI excludes zero) and early corruption leaves more lasting damage than late. |
| **Failed** | No difference from order or timing. |
| **Unresolved** | One of the two effects appears without the other: report each separately. |

Verdicts follow the [statistical policy](../README.md#statistical-policy): 5 seeds screen, at least 20 fresh seeds confirm. Letters such as X or K are placeholders, fixed from pilot runs before screening. A miss at screening means "not detected".

## What it would mean if an LLM could do this

A successful toy test would not show this for large models. The points below assume the capability has been carried over and works.

### The good

- Better generalization from the same data.
- Possibly less data and energy.
- Guidance on when data quality matters most.

### The bad

- Whoever sets the curriculum shapes what the model finds natural.
- Early bad data may be impossible to repair.
- Toy curricula may not transfer to web-scale training.

### Reflection

If early experience has lasting effects in a model, choosing that experience is a responsibility closer to upbringing than to data cleaning. It should be documented and open to review.
