# imtr

Intrinsic metacognition and temporal representation.

## Abstract

Modern autoregressive language models lack three capacities that biological brains appear to possess: a metacognitive readout of their own reliability, a pre-commitment draft of intended output, and an intrinsic sense of elapsed time. Drawing on predictive processing, global workspace theory, hippocampal "time cell" recordings, and forward-model theories of motor control, we propose a set of small-scale experiments in which simple neural networks (small transformers, LSTMs, and recurrent memory models) are instrumented to test whether these capacities can emerge from or be grafted onto artificial networks. The central hypothesis is that self-knowledge in the brain is not introspective access but a *secondary readout of primary computation* — and therefore reproducible in silico by attaching probe networks and auxiliary losses to an existing model, rather than by building an external critic.

A second set of hypotheses (H6–H16) extends the programme to memory, continual learning, grounding, motivation, stakes, global broadcast, uncertainty reports, neuromodulation, social memory, development and offline consolidation. Several of these cannot be reached by attaching a probe to a frozen model: they need a new memory store, training regime or action loop. The "secondary readout" thesis therefore applies to H1–H5 and H14, and is not assumed for the rest. All tests target *functional* behaviour; none of them can show that a model experiences anything.

## Hypotheses, sources, and test designs

### A. Readout capacities (H1–H5)

| # | Hypothesis | Key source (theory/evidence) | Simple test | Metric / success signal |
|---|---|---|---|---|
| H1 | Correctness is detectable from internal activations *before* the answer is emitted | Fleming & Lau 2014, *How to measure metacognition*; Huang et al. 2023, *LLMs Cannot Self-Correct Reasoning Yet* | Train small transformer on modular arithmetic; freeze checkpoints; train logistic probe on hidden states to predict answer-correctness from pre-answer activations | Probe AUC > 0.65 at late layers while model's own token probabilities stay miscalibrated — proves "knows more than it shows" |
| H2 | Verification can be baked into weights, not bolted on as an external judge | Process reward model literature; RL-from-outcome paradigm (o1/R1-style training) | Same task, but retrain the model with an auxiliary head predicting final correctness; compare solve-rate and confidence calibration vs. baseline | Gain in solve rate *without* any external checker at inference time |
| H3 | Networks draft intent in latent space before committing to tokens | Wolpert & Flanagan 2001 (forward models); predictive processing (Rao & Ballard 1999; Friston 2010) | Variant A: standard autoregressive tiny LM. Variant B: JEPA-style — first predicts a latent representation of the next *k* tokens, then decodes. Test both on ambiguous continuations with known trap tokens | Variant B escapes first-token traps significantly more often; per-token entropy before commitment lower |
| H4 | A "sense of duration" emerges from population trajectories, not counters | Eichenbaum 2014 (hippocampal time cells); Sohn et al. 2019 (interval timing in monkey frontal cortex); Buhusi & Meck 2005, striatal beat-frequency model | Train LSTM/SSM to respond after N ticks; inject slow-varying noise (analog of dopaminergic oscillation). Record hidden states, run PCA | PCA reveals trajectories tiling the interval (time-cell analog) even under input noise; transformer + positional encoding fails to generalize to unseen N |
| H5 | Surprise (prediction error) is a native uncertainty signal | Clark 2013, *Whatever next? Predictive brains*; global workspace ignition (Dehaene et al. 2011) | Retrofit any small pretrained model with an auxiliary head predicting the *next layer's* activations; correlate residual magnitude with downstream errors | Spearman correlation between prediction error and failure events; error as anomaly detector with zero external tools |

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
| H12 | "Emotion" in the functional sense is a global signal that changes *how* the network computes, not what it is told | Doya 2002; Aston-Jones & Cohen 2005 (adaptive gain) | Bandit task with sudden rule reversals. Compare no modulator, surprise level fed as an input, and surprise level controlling gain, temperature and learning rate | Lower regret after reversals for the gain-controlling version than for both others |

### D. Workspace, self-report, social and developmental capacities

| # | Hypothesis | Key source (theory/evidence) | Simple test | Metric / success signal |
|---|---|---|---|---|
| H13 | A small competitive broadcast channel supports holding and sharing information across subtasks | Baars 1988; Dehaene et al. 2011; Goyal et al. 2022 (shared global workspace) | Modular network with a 1–4 slot workspace vs. same-size network without bottleneck. Hold an item through a distractor task, then use it | Better transfer to new task combinations; workspace entry switches sharply (ignition-like) as signal strength rises. Says nothing about consciousness |
| H14 | An uncertainty report is "genuine" only if it depends causally on the model's own internal state | Kadavath et al. 2022; Song, Hu & Mahowald 2025, *Language Models Fail to Introspect* | Reuse H1. (a) Train the model to say sure/unsure, then push activations along the probe direction. (b) Compare with a second model trained only on the first model's inputs and answers | Report shifts under intervention, **and** the model predicts its own errors better than the outside model |
| H15 | Relationships need a persistent state per individual, updated after each encounter | Rabinowitz et al. 2018, *Machine Theory of Mind* | Repeated trust game with synthetic partners of differing reliability, long gaps and one sudden betrayal. Compare context-only, retrieval, and per-partner state vector | Per-partner trust stays calibrated after gaps and updates faster after betrayal |
| H16 | The order of experience shapes later generalization | Elman 1993 ("starting small"), disputed by Rohde & Plaut 1999; Bengio et al. 2009; Achille et al. 2019 (critical periods) | Synthetic grammar, equal total tokens: shuffled vs. simple-to-complex. Add an early window of corrupted input, then continue training on clean data | Staged training generalizes better to deeper nesting; early corruption leaves lasting damage that later corruption does not |

## Practical notes for a solo/small-scale setup

- **Compute**: H1 and H4 run comfortably on a single consumer GPU or even CPU for models under ~10M parameters; H3 doubles training cost but stays trivial at that scale.
- **Order of attack**: H1 → H4 → H3 gives the best signal-per-hour; H2 and H5 reuse artifacts from H1/H4.
- **Order for H6–H16**: H14 (reuses H1) → H7 + H8 (shared task sequence) → H6 + H15 (shared memory store) → H12 → H13, H16 → H9, H10, H11 (need an environment).
- **Compute for H6–H16**: all are designed as toy problems; this is an estimate, not a benchmark. Run at least 5 seeds per arm, since several effects (H16, H8) are disputed or may be small.
- **Overlaps**: H14 extends H1/H5; H8 and H6 share the replay machinery of H7; H15 is H6 indexed by person.
- **Safety**: H10 and H11 give agents goals of their own, including keeping a budget alive. Keep them in closed toy environments.
- **Shared evaluation set**: build one small dataset family (modular arithmetic, synthetic grammar, timed-response tasks) so results across hypotheses are comparable.
- **The falsifiable core**: if probes can't extract correctness information (H1 fails) and no architecture develops trajectory-based timing (H4 fails), the "readout" theory of machine metacognition loses ground — which is itself a publishable negative result.
- **What would not transfer**: a positive toy result shows a mechanism can work, not that large language models lack it or would gain from it.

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
