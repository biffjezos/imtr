# H6: Episodic memory

[← Main README](../README.md) · [← H5](H05-surprise-signal.md) · [H7 →](H07-continual-learning.md)

*Status: proposed, not yet run.*

## Abstract

A model knows many facts but does not remember particular events. Its context window holds the current conversation and retrieval finds similar text, but neither records what happened when. This experiment tests a fast one-shot store that binds content to a slowly drifting time signal, on streams of near-identical events.

## Hypothesis

Episodic recall needs a fast one-shot store that binds content to temporal context; similarity retrieval alone is not enough. Complementary learning systems theory pairs such a fast store with slow general learning.

**Sources:** Tulving 2002; Kumaran, Hassabis & McClelland 2016. Full entries are in the [reference list](../README.md#reference-list).

## Suggested model architecture

```mermaid
flowchart TB
  EV["Event: who, what, where"] --> K["Key: content plus time vector"]
  TV["Drifting time vector"] --> K
  K --> ST[(Key-value store)]
  Q[Question] --> ST
  ST --> M[Model] --> A[Answer]
```

## Test

Generate an event stream with many near-duplicates. Compare a long-context transformer, plain vector retrieval and the time-keyed store on before/after and which-occasion questions, at 10 times the training history length.

## Success and failure

| Verdict | Definition |
|---|---|
| **Successful** | The time-keyed store beats plain retrieval by at least X points on before/after questions and confuses similar episodes less. |
| **Failed** | Plain retrieval matches it. |
| **Unresolved** | All arms score near ceiling or near chance. |

Verdicts follow the [statistical policy](../README.md#statistical-policy): 5 seeds screen, at least 20 fresh seeds confirm. Letters such as X or K are placeholders, fixed from pilot runs before screening. A miss at screening means "not detected".

## What it would mean if an LLM could do this

A successful toy test would not show this for large models. The points below assume the capability has been carried over and works.

### The good

- No need to repeat your history every time.
- Can say when and where it learned something.
- Fewer mix-ups between similar events.

### The bad

- Permanent records of private conversations.
- Wrong or planted memories persist and look authentic.
- Forgetting on request becomes a hard engineering and legal matter.

### Reflection

Being remembered can feel like being cared for. It also means nothing said is simply gone. People should be able to see, correct and delete what is stored, and that should be designed in from the start.
