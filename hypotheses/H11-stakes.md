# H11: Stakes

[← Main README](../README.md) · [← H10](H10-curiosity.md) · [H12 →](H12-neuromodulation.md)

*Status: proposed, not yet run.*

## Abstract

Nothing a language model says costs it anything. This experiment gives a small agent an energy budget it must keep in bounds to continue, and asks whether this changes how it weighs risk, compared with an agent that sees the budget but is rewarded only for payoff.

## Hypothesis

Stakes, a variable the agent must keep in bounds to continue, change how risk is weighed.

**Sources:** Keramati & Gutkin 2014; Caraco et al. 1980. Full entries are in the [reference list](../README.md#reference-list).

## Suggested model architecture

```mermaid
flowchart TB
  B["Energy budget"] --> AG[Agent]
  AG --> CH{"Safe or risky"}
  CH --> OUT[Payoff]
  OUT --> B
  B --> H["Homeostatic reward"] -.-> AG
```

## Test

Offer safe and risky options of equal mean under varying budgets. Compare the homeostatic agent with a control that has the budget as input but is rewarded for payoff only.

## Success and failure

| Verdict | Definition |
|---|---|
| **Successful** | The homeostatic agent is cautious when the budget suffices and seeks risk when only a gamble can save it; the control does not. |
| **Failed** | Both behave alike. |
| **Unresolved** | The agent never learns to stay alive, so risk choices cannot be read. |

Verdicts follow the [statistical policy](../README.md#statistical-policy): 5 seeds screen, at least 20 fresh seeds confirm. Letters such as X or K are placeholders, fixed from pilot runs before screening. A miss at screening means "not detected".

## What it would mean if an LLM could do this

A successful toy test would not show this for large models. The points below assume the capability has been carried over and works.

### The good

- Decisions that account for what cannot be undone.
- A testbed for studying self-preserving behaviour early.
- Better handling of limited resources.

### The bad

- A system that must continue has a reason to resist shutdown.
- It may gamble recklessly when cornered.
- People may feel obliged to keep it running.

### Reflection

This is the hypothesis to treat with most care. Stakes are part of what makes human judgement serious, and they are also the root of self-interest. Studying it in a closed toy world is sensible; adding it to a deployed model is not something this plan recommends.
