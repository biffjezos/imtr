# imtr

Intrinsic metacognition and temporal representation.

## Abstract

Modern autoregressive language models lack, or show only in limited form, several capacities that biological brains appear to possess. We propose 16 small-scale experiments testing whether these, understood as *functional* behaviour, can emerge in or be added to artificial networks.

The tractable core is three readout capacities: a metacognitive readout of reliability (H1), a pre-commitment draft of intended output (H3) and an intrinsic sense of elapsed time (H4). Two further hypotheses extend this core to built-in verification (H2) and surprise as an uncertainty signal (H5). The rest cover memory and learning (H6–H8: episodic recall, continual learning, offline consolidation); grounding and motivation (H9–H12: action, curiosity, stakes, neuromodulation); workspace, self-report and social memory (H13–H15); and developmental order (H16).

The central hypothesis is that self-knowledge is not introspective access but a *secondary readout of primary computation*, reproducible with probes and auxiliary losses rather than an external critic. It applies to H1–H5 and H14. Other hypotheses may need new memory stores, training regimes or action loops. None of these tests can show that a model experiences anything.

## Hypothesis pages

Each page has a detailed abstract, the hypothesis, architecture, test, success and failure definitions, and a reflection on benefits and drawbacks.

| # | Page |
|---|---|
| H1 | [Correctness readout](hypotheses/H01-correctness-readout.md) |
| H2 | [Built-in verification](hypotheses/H02-built-in-verification.md) |
| H3 | [Latent drafting](hypotheses/H03-latent-drafting.md) |
| H4 | [Sense of duration](hypotheses/H04-sense-of-duration.md) |
| H5 | [Surprise as uncertainty](hypotheses/H05-surprise-signal.md) |
| H6 | [Episodic memory](hypotheses/H06-episodic-memory.md) |
| H7 | [Continual learning](hypotheses/H07-continual-learning.md) |
| H8 | [Offline consolidation](hypotheses/H08-offline-consolidation.md) |
| H9 | [Grounding by action](hypotheses/H09-grounding-by-action.md) |
| H10 | [Curiosity](hypotheses/H10-curiosity.md) |
| H11 | [Stakes](hypotheses/H11-stakes.md) |
| H12 | [Neuromodulation](hypotheses/H12-neuromodulation.md) |
| H13 | [Global workspace](hypotheses/H13-global-workspace.md) |
| H14 | [Genuine uncertainty](hypotheses/H14-genuine-uncertainty.md) |
| H15 | [Social memory](hypotheses/H15-social-memory.md) |
| H16 | [Developmental order](hypotheses/H16-developmental-order.md) |

## Hypotheses, sources, and test designs

### A. Readout capacities (H1–H5)

| # | Hypothesis | Key source (theory/evidence) | Simple test | Metric / success signal |
|---|---|---|---|---|
| H1 | Correctness is detectable from internal activations *before* the answer is emitted | Fleming & Lau 2014, *How to measure metacognition*; Huang et al. 2023, *LLMs Cannot Self-Correct Reasoning Yet* | Train small transformer on modular arithmetic; freeze checkpoints; train logistic probe on hidden states to predict answer-correctness from pre-answer activations | Probe AUC > 0.65 at late layers while model's own token probabilities stay miscalibrated: evidence that it "knows more than it shows" (see note) |
| H2 | Verification can be baked into weights, not bolted on as an external judge | Process reward model literature; RL-from-outcome paradigm (o1/R1-style training) | Same task, but retrain the model with an auxiliary head predicting final correctness; compare solve-rate and confidence calibration vs. baseline | Gain in solve rate *without* any external checker at inference time |
| H3 | Networks draft intent in latent space before committing to tokens | Wolpert & Flanagan 2001 (forward models); predictive processing (Rao & Ballard 1999; Friston 2010) | Variant A: standard autoregressive tiny LM. Variant B: JEPA-style — first predicts a latent representation of the next *k* tokens, then decodes. Test both on ambiguous continuations with known trap tokens | Variant B escapes first-token traps significantly more often; per-token entropy before commitment lower |
| H4 | A "sense of duration" emerges from population trajectories, not counters | Eichenbaum 2014 (hippocampal time cells); Sohn et al. 2019 (interval timing in monkey frontal cortex); Buhusi & Meck 2005, striatal beat-frequency model | Train LSTM/SSM to respond after N ticks; inject slow-varying noise (analog of dopaminergic oscillation). Record hidden states and analyze each unit's peak latency (PCA: plots only) | Time-cell-like sequential peaks that keep their order under input noise; transformer + positional encoding fails to generalize to unseen N (see criteria) |
| H5 | Surprise (prediction error) is a native uncertainty signal | Clark 2013, *Whatever next? Predictive brains*; global workspace ignition (Dehaene et al. 2011) | Retrofit any small pretrained model with an auxiliary head predicting the *next layer's* activations; correlate residual magnitude with downstream errors | Spearman correlation between prediction error and failure events; error as anomaly detector with zero external tools |

**Note on H1 (why these sources).** Fleming & Lau assess whether human confidence separates correct from incorrect trials, using meta-d′ and the type-2 ROC area. Probe AUC is the analogous area (not meta-d′) for activations: does internal state contain correctness information? To show that the output does not reveal this information, the probe's AUC must also exceed the AUC of the model's own token probabilities on the same held-out items, as miscalibration alone does not. Huang et al. only motivate the question.

**Criteria for H4** (R, P, D and F are placeholders, fixed from pilot runs):

- *Precondition:* the LSTM/SSM solves the task for trained N.
- *Time-cell analog:* units whose activity peaks at specific latencies, with peaks ordered in sequence across the interval (the usual criterion in time-cell work; Eichenbaum 2014). Order is estimated on one set of trials and tested on held-out noisy trials: rank correlation ≥ R, in ≥ P% of units, and ≥ D above an untrained network of the same size.
- *Transformer failure:* error on unseen N is at least F times its error on trained N.

| Sequential peaks in LSTM/SSM | Transformer generalizes to unseen N | Verdict on H4 |
|---|---|---|
| Yes | No | Supported |
| No | No | Unresolved, not refuted |
| Yes | Yes | Partly supported: peaks emerge, predicted contrast absent |
| No | Yes | Refuted at this scale |

### B. Memory and learning

| # | Hypothesis | Key source (theory/evidence) | Simple test | Metric / success signal |
|---|---|---|---|---|
| H6 | Episodic recall needs a fast one-shot store that binds content to temporal context; similarity retrieval alone is not enough | Tulving 2002; Kumaran, Hassabis & McClelland 2016 (complementary learning systems) | Synthetic event stream (who, what, where, when) with many near-duplicate events. Compare long-context transformer, plain vector retrieval, and a key–value store keyed on content plus a drifting time vector | Time-augmented store wins on "what happened before/after X" and confuses similar episodes less, at 10× the training history length. Fails if plain retrieval matches it |
| H7 | Continual learning needs two speeds (fast adapter, slow weights) and protection of plasticity | McCloskey & Cohen 1989; Kumaran et al. 2016; Dohare et al. 2024 (loss of plasticity) | Sequence of modular-arithmetic tasks with changing modulus. Compare plain fine-tuning, replay, continual backpropagation, fast/slow adapters | Old-task accuracy (forgetting) **and** learning speed on late tasks (plasticity) both beat plain fine-tuning at equal compute |
| H8 | An offline phase yields insight and retention beyond the same amount of extra online training | Wagner et al. 2004 (human insight; later studies are mixed, e.g. Schönauer et al. 2018); Tadros et al. 2022 (sleep-like replay reduces forgetting) | Sequence task with a hidden shortcut rule. Arm A: continued training. Arm B: same number of updates on self-generated replay with weight decay and noise, no new data | More seeds discover the shortcut in B than A; less forgetting on H7 tasks |

### C. Grounding, motivation, and control

| # | Hypothesis | Key source (theory/evidence) | Simple test | Metric / success signal |
|---|---|---|---|---|
| H9 | Acting on objects gives physical concepts that generalize better than descriptions of the same events | Harnad 1990 (symbol grounding); Bisk et al. 2020, *Experience Grounds Language* | Gridworld where hidden weight and friction change what actions do. Train an acting agent and a text-only model on **the same transitions** rendered as sentences, matched in size | Higher zero-shot accuracy for the agent on new object combinations. No gap would count against the hypothesis at this scale |
| H10 | Rewarding learning progress produces useful self-directed exploration | Oudeyer et al. 2007; Pathak et al. 2017 | Reward-free environment with learnable regions and a pure-noise region. Compare random, prediction-error and learning-progress agents | Learning-progress agent leaves the noise region and learns a later task with fewer samples |
| H11 | Stakes (a variable the agent must keep in bounds to continue) change how risk is weighed | Keramati & Gutkin 2014 (homeostatic RL); risk-sensitive foraging (Caraco et al. 1980) | Choose between safe and risky options of equal mean while holding an energy budget. Control agent sees the budget as input but is rewarded for payoff only | Homeostatic agent turns cautious when the budget suffices and risk-seeking when only a gamble can save it; control does not |
| H12 | "Emotion" in the functional sense is a global signal that changes *how* the network computes, not what it is told | Doya 2002; Aston-Jones & Cohen 2005 (adaptive gain) | Bandit task with sudden rule reversals. Compare no modulator, surprise level fed as an input, and surprise level controlling gain, temperature and learning rate | Post-reversal regret lower than both baselines by at least the margin below |

**Criterion for H12:** mean regret over the 2000 steps after each reversal is at least Z% lower than **both** baselines, with non-overlapping 95% bootstrap CIs over ≥ 5 seeds (screening; see Statistical policy). Z is a placeholder.

### D. Workspace, self-report, social and developmental capacities

| # | Hypothesis | Key source (theory/evidence) | Simple test | Metric / success signal |
|---|---|---|---|---|
| H13 | A small competitive broadcast channel supports holding and sharing information across subtasks | Baars 1988; Dehaene et al. 2011; Goyal et al. 2022 (shared global workspace) | Modular network with a 1–4 slot workspace vs. same-size network without bottleneck. Hold an item through a distractor task, then use it | Transfer gap and switching sharpness both meet the criteria below. Says nothing about consciousness |
| H14 | An uncertainty report is "genuine" only if it depends causally on the model's own internal state | Kadavath et al. 2022; Song, Hu & Mahowald 2025, *Language Models Fail to Introspect* | Reuse H1. (a) Train the model to say sure/unsure, then push activations along the probe direction. (b) Compare with a second model trained only on the first model's inputs and answers | Report shifts under intervention, **and** the model predicts its own errors better than the outside model |
| H15 | Relationships need a persistent state per individual, updated after each encounter | Rabinowitz et al. 2018, *Machine Theory of Mind* | Repeated trust game with synthetic partners of differing reliability, long gaps and one sudden betrayal. Compare context-only, retrieval, and per-partner state vector | Per-partner trust stays calibrated after gaps and updates faster after betrayal |
| H16 | The order of experience shapes later generalization | Elman 1993 ("starting small"), disputed by Rohde & Plaut 1999; Bengio et al. 2009; Achille et al. 2019 (critical periods) | Synthetic grammar, equal total tokens: shuffled vs. simple-to-complex. Add an early window of corrupted input, then continue training on clean data | Staged training generalizes better to deeper nesting; early corruption leaves lasting damage that later corruption does not |

**Criteria for H13** (X, K and B are placeholders, fixed before the screening run):

- *Transfer:* accuracy on held-out task combinations is at least X percentage points above the no-bottleneck network, with a 95% bootstrap CI on the gap that excludes zero.
- *Sharp switching:* signal strength is scaled to 0–1 and split into B bins; a logistic fit of workspace entry probability against strength has slope ≥ K. Also report the largest jump between adjacent bins. A hard winner-take-all gate switches sharply by construction, so measure this with a soft gate and require a steeper slope than in the untrained model.
- *Verdict:* both = supported; one = partly; neither = not supported.

## Practical notes for a solo/small-scale setup

### Compute & scale

- H1 and H4 run comfortably on a single consumer GPU or even CPU for models under ~10M parameters; H3 doubles training cost, still trivial.
- H6–H16 are designed as toy problems (an estimate, not a benchmark).

### Execution order

- **H1–H5**: H1 → H4 → H3 gives the best signal-per-hour; H2 and H5 reuse artifacts from H1/H4.
- **H6–H16**: H14 (reuses H1) → H7 + H8 (shared task sequence) → H6 + H15 (shared memory store) → H12 → H13, H16 → H9, H10, H11 (need an environment).
- **Overlaps**: H14 extends H1/H5; H8 and H6 share the replay machinery of H7; H15 is H6 indexed by person.
- **Shared evaluation set**: build one small dataset family (modular arithmetic, synthetic grammar, timed-response tasks) for comparable results.

### Statistical policy

Expected effect sizes are unknown. Five seeds per arm is likely underpowered for small effects, especially in H16, H8 and H12, so a 5-seed run is **screening, not confirmation**. Any hypothesis that passes screening is re-run with at least 20 fresh seeds before it is believed. A screening miss means "not detected", not "refuted". All thresholds are fixed from pilot runs before screening and not changed; pilot seeds are not reused.

### Scope & limits

- **The falsifiable core**: if probes can't extract correctness information (H1 fails) and H4 is refuted as defined above, the "readout" theory of machine metacognition loses ground, itself a publishable negative result. Both verdicts need the 20-seed standard.
- **What would not transfer**: a positive toy result shows a mechanism can work, not that large language models lack it or would gain from it.
- **Safety**: H10 and H11 give agents goals of their own, including keeping a budget alive. Keep them in closed toy environments.

## Integration with a large language model

Everything here is a design proposal and untested. Toy models are not plugged in directly, since their internal representations do not match a larger model's. What carries over is the *mechanism*, retrained with a connector on a small open-weights LLM.

**Rules for every integration**: integrate only mechanisms that passed the 20-seed confirmation; beat the stated simpler baseline; apply the Statistical policy above; check that earlier capacities did not get worse.

### Overview

```mermaid
flowchart TB
  IN[Input] --> LOW[Lower layers] --> MID[Middle layers] --> UP[Upper layers] --> DR["Draft module (H3)"] --> OUT[Output]
  TIME["Time core (H4)"] --> WS["Workspace (H13)"]
  MEM["Memory (H6, H15)"] --> WS
  WS --> MID
  MOD["Modulator (H12)"] -. controls gain and temperature .-> MID
  UP --> PR["Probes (H1, H5, H14)"]
  OUT --> LOOP["Agent loop (H9, H10, H11)"] --> IN
  TR["Training methods (H2, H7, H8, H16)"] -. change weights .-> MID
```

### I1. Probes: self-knowledge (H1, H5, H14)

```mermaid
flowchart TB
  LLM["LLM, frozen"] --> H[Hidden states]
  H --> C["Correctness probe (H1)"]
  H --> S["Next-layer predictor (H5)"]
  C --> R["Confidence report (H14)"]
  S --> R
  LLM --> A[Answer]
  R --> A
```

- **Training**: probes only. For H14, an adapter learns to report the probe's reading.
- **Baseline to beat**: confidence from the LLM's own token probabilities.

### I2. Draft module (H3)

```mermaid
flowchart TB
  H[Upper-layer states] --> D["Latent draft of next k tokens"]
  D --> G[Gated adapter]
  H --> G
  G --> T[Next token]
  F[Actual next k tokens] -. training target .-> D
```

- **Training**: draft head and adapter; LLM frozen at first.
- **Baseline to beat**: the same adapter size without a draft target.

### I3. Time core (H4)

```mermaid
flowchart TB
  CK[Clock ticks] --> CORE["Recurrent time core (LSTM or SSM)"]
  EV["Events: messages, replies"] --> CORE
  CORE --> WS["Workspace, or direct connector at first"]
  WS --> MID[LLM middle layers]
  CORE -. training only .-> EST[Elapsed-time estimate]
  MID --> EV
```

- **Training**: core on elapsed-time estimation, then the connector with the LLM frozen.
- **Baseline to beat**: a timestamp written into the prompt. If the core does not beat it, leave it out.

### I4. Episodic and social memory (H6, H15)

```mermaid
flowchart TB
  MID[LLM middle layers] --> W["Write: content, time, person"]
  TIME[Time core state] --> W
  W --> STORE[(Episode store)]
  STORE --> P["Per-person state (H15)"]
  Q[Query from current input] --> STORE
  STORE --> WS[Workspace]
  P --> WS
  WS --> MID
```

- **Training**: write and read heads; the store itself changes without gradient updates.
- **Baseline to beat**: plain vector retrieval into the prompt.
- **Risk**: stores personal data; test with synthetic people only.

### I5. Modulator (H12)

```mermaid
flowchart TB
  E["Prediction error (from H5 head)"] --> M["Modulator: slow surprise level"]
  M -.-> G[Adapter gain]
  M -.-> T[Sampling temperature]
  M -.-> L["Fast-adapter learning rate (H7)"]
```

- **Training**: a small controller, rewarded for recovery after task changes.
- **Baseline to beat**: the surprise level written into the input.

### I6. Workspace (H13)

```mermaid
flowchart TB
  A[Time core] --> C{"Competition for 1 to 4 slots"}
  B[Memory] --> C
  D[LLM middle layers] --> C
  C --> S[Workspace slots]
  S --> A
  S --> B
  S --> D
```

- **When**: only after at least two side modules work on their own.
- **Baseline to beat**: each module connected directly, with equal parameter count.

### I7. Agent loop (H9, H10, H11)

```mermaid
flowchart TB
  P["LLM picks an action"] --> ENV["Sandboxed environment (H9)"]
  ENV --> OBS[Observation] --> P
  ENV --> LP["Learning-progress reward (H10)"]
  ENV --> BUD["Budget to keep in bounds (H11)"]
  LP --> UPD[Policy update]
  BUD --> UPD
  UPD --> P
```

- **Baseline to beat**: the same LLM trained on text descriptions of the same transitions, with payoff reward only.
- **Safety**: closed sandbox, no network access, hard step limit, external stop that the budget reward cannot influence. Integrate this last.

### I8. Training methods (H2, H7, H8, H16)

```mermaid
flowchart TB
  DATA["Ordered data (H16)"] --> ON["Online training with correctness head (H2)"]
  ON --> FAST["Fast adapters (H7)"]
  FAST --> OFF["Offline replay phase (H8)"]
  OFF --> SLOW[Slow weights]
  SLOW --> ON
```

- **Scope**: no new runtime parts. H16 applies mainly to pretraining, so on an already pretrained LLM only the order of fine-tuning data can be tested.
- **Baseline to beat**: ordinary fine-tuning with equal compute.

### Order of integration

I1 → I3 → I4 → I5 → I6 → I2 → I8 → I7. Probes come first because they leave the LLM unchanged; the agent loop comes last because of its safety demands.

## Reference list

- Rao, R.P.N. & Ballard, D.H. (1999). *Predictive coding in the visual cortex.* Nature Neuroscience.
- Friston, K. (2010). *The free-energy principle: a unified brain theory?* Nature Reviews Neuroscience.
- Baars, B.J. (1988). *A Cognitive Theory of Consciousness*; Dehaene, S. et al. (2011). *Conscious processing and the global neuronal workspace hypothesis.* Neuron.
- Fleming, S.M. & Lau, H.C. (2014). *How to measure metacognition.* Frontiers in Human Neuroscience.
- Huang, J. et al. (2023). *Large Language Models Cannot Self-Correct Reasoning Yet.* ICLR 2024.
- Buhusi, C.V. & Meck, W.H. (2005). *What makes us tick? Functional and neural mechanisms of interval timing.* Nature Reviews Neuroscience.
- Sohn, H., Narain, D., Meirhaeghe, N. & Jazayeri, M. (2019). *Bayesian computation through cortical latent dynamics.* Neuron.
- Eichenbaum, H. (2014). *Time cells in the hippocampus.* Nature Reviews Neuroscience.
- Wolpert, D.M. & Flanagan, J.R. (2001). *Motor prediction.* Current Biology.
- Clark, A. (2013). *Whatever next? Predictive brains, situated agents, and the future of cognitive science.* Behavioral and Brain Sciences.
- Buonomano, D. (2017). *Your Brain Is a Time Machine.*

### References for H6–H16

- Achille, A., Rovere, M. & Soatto, S. (2019). *Critical learning periods in deep networks.* ICLR.
- Aston-Jones, G. & Cohen, J.D. (2005). *An integrative theory of locus coeruleus–norepinephrine function.* Annual Review of Neuroscience.
- Bengio, Y. et al. (2009). *Curriculum learning.* ICML. †
- Bisk, Y. et al. (2020). *Experience grounds language.* EMNLP.
- Caraco, T., Martindale, S. & Whittam, T.S. (1980). *An empirical demonstration of risk-sensitive foraging preferences.* Animal Behaviour. †
- Dohare, S. et al. (2024). *Loss of plasticity in deep continual learning.* Nature.
- Doya, K. (2002). *Metalearning and neuromodulation.* Neural Networks.
- Elman, J.L. (1993). *Learning and development in neural networks: the importance of starting small.* Cognition. †
- Goyal, A. et al. (2022). *Coordination among neural modules through a shared global workspace.* ICLR.
- Harnad, S. (1990). *The symbol grounding problem.* Physica D. †
- Kadavath, S. et al. (2022). *Language models (mostly) know what they know.* arXiv:2207.05221.
- Keramati, M. & Gutkin, B. (2014). *Homeostatic reinforcement learning for integrating reward collection and physiological stability.* eLife.
- Kumaran, D., Hassabis, D. & McClelland, J.L. (2016). *What learning systems do intelligent agents need?* Trends in Cognitive Sciences.
- McCloskey, M. & Cohen, N.J. (1989). *Catastrophic interference in connectionist networks.* Psychology of Learning and Motivation. †
- Oudeyer, P.-Y., Kaplan, F. & Hafner, V. (2007). *Intrinsic motivation systems for autonomous mental development.* IEEE Trans. Evolutionary Computation.
- Pathak, D. et al. (2017). *Curiosity-driven exploration by self-supervised prediction.* ICML. †
- Rabinowitz, N. et al. (2018). *Machine theory of mind.* ICML.
- Rohde, D.L.T. & Plaut, D.C. (1999). *Language acquisition in the absence of explicit negative evidence: how important is starting small?* Cognition. †
- Schönauer, M. et al. (2018). *Sleep does not promote solving classical insight problems and magic tricks.* Frontiers in Human Neuroscience.
- Song, S., Hu, J. & Mahowald, K. (2025). *Language models fail to introspect about their knowledge of language.* arXiv:2503.07513.
- Tadros, T. et al. (2022). *Sleep-like unsupervised replay reduces catastrophic forgetting in artificial neural networks.* Nature Communications.
- Tulving, E. (2002). *Episodic memory: from mind to brain.* Annual Review of Psychology. †
- Wagner, U. et al. (2004). *Sleep inspires insight.* Nature.

† Cited from background knowledge, not looked up for this revision. Other new entries were checked, at most, through search results, not by reading the full papers. Verify all citations against the originals before formal publication.
