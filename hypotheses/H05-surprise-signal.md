# H5: Surprise as uncertainty

[← Main README](../README.md) · [← H4](H04-sense-of-duration.md) · [H6 →](H06-episodic-memory.md)

*Status: proposed, not yet run.*

## Abstract

Predictive theories of the brain treat surprise, the gap between what was expected and what arrived, as central. This experiment asks whether a similar internal gap in a network marks the places where it is about to fail. An auxiliary head learns to predict the next layer's activity; large misses are compared with later errors.

## Hypothesis

Surprise (prediction error) is a native uncertainty signal. Inputs that the network processes in an unexpected way should be the ones it handles badly.

**Sources:** Clark 2013; Dehaene et al. 2011. Full entries are in the [reference list](../README.md#reference-list).

## Suggested model architecture

```mermaid
flowchart TB
  L1["Layer n activations"] --> PH["Prediction head"]
  PH --> E["Residual against layer n+1"]
  L2["Layer n+1 activations"] --> E
  E --> FL["Anomaly flag"]
```

## Test

Attach a next-layer prediction head to a small pretrained model, leaving the model frozen. Correlate residual size with downstream errors on held-out data, including inputs unlike the training data.

## Success and failure

| Verdict | Definition |
|---|---|
| **Successful** | Spearman correlation with failures of at least ρ, and it adds information beyond token probabilities. |
| **Failed** | Correlation near zero, or nothing beyond what token probabilities already give. |
| **Unresolved** | The residual mainly tracks rare words or input length, not errors. |

Verdicts follow the [statistical policy](../README.md#statistical-policy): 5 seeds screen, at least 20 fresh seeds confirm. Letters such as X or K are placeholders, fixed from pilot runs before screening. A miss at screening means "not detected".

## What it would mean if an LLM could do this

A successful toy test would not show this for large models. The points below assume the capability has been carried over and works.

### The good

- Cheap warning with no external tool.
- Detects unfamiliar or manipulated inputs.
- Gives H12 its modulating signal.

### The bad

- Novel is not the same as wrong.
- Unusual dialects or writing styles may be flagged more often.
- Attackers may craft inputs that stay unsurprising.

### Reflection

A system that notices "this is not what I expected" could slow down at the right moment. It could also treat unfamiliar people as anomalies, so the flag needs checking across user groups.
