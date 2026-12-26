# H4: Sense of duration

[← Main README](../README.md) · [← H3](H03-latent-drafting.md) · [H5 →](H05-surprise-signal.md)

*Status: proposed, not yet run.*

## Abstract

A language model has no clock. It computes when prompted and cannot tell a pause of a second from one of a month unless told. This experiment asks whether a sense of elapsed time can emerge from the changing state of a recurrent network, as sequences of time cells do in animals, and not from a counter.

## Hypothesis

A sense of duration emerges from population trajectories, not counters. If units peak one after another across an interval, the pattern of activity itself tells how much time has passed.

**Sources:** Eichenbaum 2014 (time cells); Sohn et al. 2019 (interval timing); Buhusi & Meck 2005 (striatal beat frequency). Full entries are in the [reference list](../README.md#reference-list).

## Suggested model architecture

```mermaid
flowchart TB
  CK["Ticks plus slow noise"] --> CORE["Recurrent core (LSTM or SSM)"]
  CORE --> R["Respond after N ticks"]
  CORE -. recorded .-> AN["Peak latency per unit"]
```

## Test

Train an LSTM or SSM to respond after N ticks with slowly varying noise. Compare with a transformer using positional encoding on unseen N. Analyse the peak latency of single units; use PCA for plots only.

## Success and failure

| Verdict | Definition |
|---|---|
| **Successful** | The core solves trained N; unit peaks keep their order on held-out noisy trials (rank correlation at least R, in at least P% of units, at least D above an untrained network); and the transformer's error on unseen N is at least F times its error on trained N. |
| **Failed** | No sequential peaks **and** the transformer generalizes to unseen N. |
| **Unresolved** | No peaks but the transformer fails anyway. Peaks with a transformer that generalizes counts as partial support. |

Verdicts follow the [statistical policy](../README.md#statistical-policy): 5 seeds screen, at least 20 fresh seeds confirm. Letters such as X or K are placeholders, fixed from pilot runs before screening. A miss at screening means "not detected".

## What it would mean if an LLM could do this

A successful toy test would not show this for large models. The points below assume the capability has been carried over and works.

### The good

- An assistant could notice that a deadline has passed or a talk resumed after weeks.
- Better pacing in control and monitoring tasks.
- Less reliance on users stating the date.

### The bad

- A learned sense of time will drift and can be confidently wrong.
- Knowing when someone replies reveals habits.
- Timed nudges could be used to keep people engaged.

### Reflection

Knowing that time has passed changes what is polite and what is useful: yesterday's worry may be settled today. For most products a timestamp is simpler and more reliable, so the learned version has to earn its place.
