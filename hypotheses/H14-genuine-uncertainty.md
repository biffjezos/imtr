# H14: Genuine uncertainty

[← Main README](../README.md) · [← H13](H13-global-workspace.md) · [H15 →](H15-social-memory.md)

*Status: proposed, not yet run.*

## Abstract

"I am not sure" can be a learned phrase with no link to what is going on inside. This experiment asks whether a model's report of doubt can be made to depend causally on its own internal state, so that changing the state changes the report and an outside observer cannot do as well.

## Hypothesis

An uncertainty report is genuine only if it depends causally on the model's own internal state.

**Sources:** Kadavath et al. 2022; Song, Hu & Mahowald 2025. Full entries are in the [reference list](../README.md#reference-list).

## Suggested model architecture

```mermaid
flowchart TB
  M["Model"] --> H[Hidden state]
  H --> P["H1 probe direction"]
  H --> REP["Report: sure or unsure"]
  I["Intervention along direction"] -.-> H
  M --> OUTS["Inputs and answers"] --> EXT["Outside model"]
```

## Test

(a) Train the model to say sure or unsure, then push activations along the H1 probe direction. (b) Train a second model only on the first model's inputs and answers to predict its errors.

## Success and failure

| Verdict | Definition |
|---|---|
| **Successful** | Reports shift with the intervention **and** the model predicts its own errors better than the outside model (CI excludes zero). |
| **Failed** | Reports do not move, or the outside model does as well. |
| **Unresolved** | Pushing activations also damages the answers, so cause and side effect cannot be separated. |

Verdicts follow the [statistical policy](../README.md#statistical-policy): 5 seeds screen, at least 20 fresh seeds confirm. Letters such as X or K are placeholders, fixed from pilot runs before screening. A miss at screening means "not detected".

## What it would mean if an LLM could do this

A successful toy test would not show this for large models. The points below assume the capability has been carried over and works.

### The good

- "I don't know" would carry information.
- Better grounds for deciding when to rely on the model.
- A method for testing other self-reports.

### The bad

- Honest doubt may be trained away because users prefer confidence.
- A true report about one thing may make all self-reports seem trustworthy.
- Internal access could in principle be used to report selectively.

### Reflection

Trust between people rests partly on someone admitting what they do not know. A model that could do this truthfully would be a real gain, as long as nobody takes it as proof that it knows itself in general.
