# H13: Global workspace

[← Main README](../README.md) · [← H12](H12-neuromodulation.md) · [H14 →](H14-genuine-uncertainty.md)

*Status: proposed, not yet run.*

## Abstract

Global workspace theory holds that specialised processes compete for a small channel whose content is then shared with all of them. This experiment asks whether such a bottleneck helps a modular network hold information through a distraction and combine skills in new ways.

## Hypothesis

A small competitive broadcast channel supports holding and sharing information across subtasks.

**Sources:** Baars 1988; Dehaene et al. 2011; Goyal et al. 2022. Full entries are in the [reference list](../README.md#reference-list).

## Suggested model architecture

```mermaid
flowchart TB
  A[Module A] --> C{"Competition"}
  B[Module B] --> C
  D[Module C] --> C
  C --> W["Workspace, 1 to 4 slots"]
  W --> A
  W --> B
  W --> D
```

## Test

Compare a modular network with a workspace to a same-size network without the bottleneck. Hold an item through a distractor task, then use it; test new task combinations.

## Success and failure

| Verdict | Definition |
|---|---|
| **Successful** | Held-out combination accuracy at least X points higher (CI excludes zero) and a logistic fit of entry probability against signal strength (split into B bins) with slope at least K, using a soft gate and steeper than in the untrained model. |
| **Failed** | Neither criterion met. |
| **Unresolved** | Only one criterion met counts as partial support. |

Verdicts follow the [statistical policy](../README.md#statistical-policy): 5 seeds screen, at least 20 fresh seeds confirm. Letters such as X or K are placeholders, fixed from pilot runs before screening. A miss at screening means "not detected".

## What it would mean if an LLM could do this

A successful toy test would not show this for large models. The points below assume the capability has been carried over and works.

### The good

- Side modules can share information cleanly.
- The slots can be inspected to see what the system is working with.
- Better combination of known skills.

### The bad

- The bottleneck can drop something important.
- Whatever wins the competition steers everything.
- Public claims of machine consciousness would likely follow, which this test cannot support.

### Reflection

A visible workspace could make a model easier to understand. It would not show that anyone is home. Saying so clearly, before results arrive, is part of doing this honestly.
