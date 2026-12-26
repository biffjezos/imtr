# H3: Latent drafting

[← Main README](../README.md) · [← H2](H02-built-in-verification.md) · [H4 →](H04-sense-of-duration.md)

*Status: proposed, not yet run.*

## Abstract

An autoregressive model commits to one token at a time and can talk itself into a dead end. This experiment asks whether forming a rough latent plan of the next few tokens before writing them helps a model avoid such traps. It is compared with an ordinary tiny language model on sentences designed to mislead at the first step.

## Hypothesis

Networks can draft intent in latent space before committing to tokens. In motor control, a forward model predicts the result of an action before it is made; predictive processing extends the idea to perception.

**Sources:** Wolpert & Flanagan 2001; Rao & Ballard 1999; Friston 2010. Full entries are in the [reference list](../README.md#reference-list).

## Suggested model architecture

```mermaid
flowchart TB
  CTX[Context] --> ENC[Encoder]
  ENC --> DR["Latent draft of next k tokens"]
  ENC --> DEC[Decoder]
  DR --> DEC
  DEC --> T[Next token]
  F["Actual next k tokens"] -. training target .-> DR
```

## Test

Variant A: standard autoregressive tiny LM. Variant B: predicts a latent representation of the next k tokens (JEPA style), then decodes. Test both on ambiguous continuations with known trap tokens, at matched size.

## Success and failure

| Verdict | Definition |
|---|---|
| **Successful** | B falls into first-token traps at least Y percentage points less often than A (95% CI excludes zero) and shows lower per-token entropy before commitment. |
| **Failed** | No difference in trap rate, or B wins only because it is larger. |
| **Unresolved** | The latent draft collapses to a constant, so the idea was never really tested. |

Verdicts follow the [statistical policy](../README.md#statistical-policy): 5 seeds screen, at least 20 fresh seeds confirm. Letters such as X or K are placeholders, fixed from pilot runs before screening. A miss at screening means "not detected".

## What it would mean if an LLM could do this

A successful toy test would not show this for large models. The points below assume the capability has been carried over and works.

### The good

- More coherent long answers.
- Fewer cases of defending a bad opening.
- A draft that could be inspected before anything is said.

### The bad

- Higher training cost.
- A latent plan is hard for people to read.
- Plans formed out of sight make behaviour harder to oversee.

### Reflection

Thinking before speaking sounds like a plain virtue. A hidden plan is also a place where a system's intentions differ from what an observer can see, so tools to read the draft should come with it.
