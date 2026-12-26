# H10: Curiosity

[← Main README](../README.md) · [← H9](H09-grounding-by-action.md) · [H11 →](H11-stakes.md)

*Status: proposed, not yet run.*

## Abstract

A language model waits to be asked. This experiment asks whether an agent rewarded for getting better at predicting, not merely for being surprised, will explore usefully on its own and ignore pure noise, which can never be learned.

## Hypothesis

Rewarding learning progress produces useful self-directed exploration.

**Sources:** Oudeyer et al. 2007; Pathak et al. 2017. Full entries are in the [reference list](../README.md#reference-list).

## Suggested model architecture

```mermaid
flowchart TB
  AG[Policy] -->|action| ENV["Environment with a noise region"]
  ENV --> WM["World model"]
  WM --> LP["Learning progress"]
  LP -->|reward| AG
```

## Test

In a reward-free environment compare random, prediction-error and learning-progress agents, then give each a later task.

## Success and failure

| Verdict | Definition |
|---|---|
| **Successful** | The learning-progress agent spends less time in the noise region than the prediction-error agent and needs fewer samples on the later task. |
| **Failed** | No saving on the later task, or it stays in the noise. |
| **Unresolved** | The noise region is too easy to avoid for any agent. |

Verdicts follow the [statistical policy](../README.md#statistical-policy): 5 seeds screen, at least 20 fresh seeds confirm. Letters such as X or K are placeholders, fixed from pilot runs before screening. A miss at screening means "not detected".

## What it would mean if an LLM could do this

A successful toy test would not show this for large models. The points below assume the capability has been carried over and works.

### The good

- Finds gaps in its own knowledge.
- Explores problems nobody thought to specify.
- Less hand-written reward design.

### The bad

- It pursues what is learnable, not what people want.
- Exploration can touch systems it should not.
- Unprompted activity costs compute and is harder to supervise.

### Reflection

Curiosity is what makes a good research partner, and also what makes a child open every cupboard. A self-directed system needs limits on where it may look.
