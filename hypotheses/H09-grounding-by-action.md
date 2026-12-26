# H9: Grounding by action

[← Main README](../README.md) · [← H8](H08-offline-consolidation.md) · [H10 →](H10-curiosity.md)

*Status: proposed, not yet run.*

## Abstract

Words like heavy or slippery come to a language model only through other words. This experiment asks whether an agent that acts on objects learns physical concepts that carry over better to new situations than a model that reads descriptions of exactly the same events.

## Hypothesis

Acting on objects gives physical concepts that generalize better than descriptions of the same events.

**Sources:** Harnad 1990; Bisk et al. 2020. Full entries are in the [reference list](../README.md#reference-list).

## Suggested model architecture

```mermaid
flowchart TB
  AG[Agent] -->|action| W["Gridworld: hidden weight and friction"]
  W -->|observation| AG
  W --> LOG["Same transitions as sentences"]
  LOG --> TX["Text-only model"]
```

## Test

Train an acting agent and a text-only model of matched size on the same transitions. Test both zero-shot on new object combinations.

## Success and failure

| Verdict | Definition |
|---|---|
| **Successful** | The agent's accuracy is at least X points higher (95% CI excludes zero). |
| **Failed** | No gap at this scale. |
| **Unresolved** | The agent sees information the sentences lack, which makes the comparison unfair. |

Verdicts follow the [statistical policy](../README.md#statistical-policy): 5 seeds screen, at least 20 fresh seeds confirm. Letters such as X or K are placeholders, fixed from pilot runs before screening. A miss at screening means "not detected".

## What it would mean if an LLM could do this

A successful toy test would not show this for large models. The points below assume the capability has been carried over and works.

### The good

- Better physical common sense.
- A bridge to robotics.
- Fewer plans that ignore how objects behave.

### The bad

- A grid is not a world; transfer may be poor.
- Systems that act can cause damage that text cannot.
- Embodied language may invite people to assume a body and feelings.

### Reflection

A model that had learned by doing might give better practical advice. Once it can act, mistakes have physical consequences, and the standard for testing has to rise accordingly.
