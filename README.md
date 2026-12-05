# imtr

Intrinsic metacognition and temporal representation.

## Abstract

Modern autoregressive language models lack three capacities that biological brains appear to possess: a metacognitive readout of their own reliability, a pre-commitment draft of intended output, and an intrinsic sense of elapsed time. Drawing on predictive processing, global workspace theory, hippocampal "time cell" recordings, and forward-model theories of motor control, we propose a set of small-scale experiments in which simple neural networks (small transformers, LSTMs, and recurrent memory models) are instrumented to test whether these capacities can emerge from or be grafted onto artificial networks. The central hypothesis is that self-knowledge in the brain is not introspective access but a *secondary readout of primary computation* — and therefore reproducible in silico by attaching probe networks and auxiliary losses to an existing model, rather than by building an external critic.

## Hypotheses, sources, and test designs

| # | Hypothesis | Key source (theory/evidence) | Simple test | Metric / success signal |
|---|---|---|---|---|
| H1 | Correctness is detectable from internal activations *before* the answer is emitted | Fleming & Lau 2014, *How to get beyond attentional biases in metacognition*; Huang et al. 2023, *LLMs Cannot Self-Correct Reasoning Yet* | Train small transformer on modular arithmetic; freeze checkpoints; train logistic probe on hidden states to predict answer-correctness from pre-answer activations | Probe AUC > 0.65 at late layers while model's own token probabilities stay miscalibrated — proves "knows more than it shows" |
| H2 | Verification can be baked into weights, not bolted on as an external judge | Process reward model literature; RL-from-outcome paradigm (o1/R1-style training) | Same task, but retrain the model with an auxiliary head predicting final correctness; compare solve-rate and confidence calibration vs. baseline | Gain in solve rate *without* any external checker at inference time |
| H3 | Networks draft intent in latent space before committing to tokens | Wolpert & Flanagan 2001 (forward models); predictive processing (Rao & Ballard 1999; Friston 2010) | Variant A: standard autoregressive tiny LM. Variant B: JEPA-style — first predicts a latent representation of the next *k* tokens, then decodes. Test both on ambiguous continuations with known trap tokens | Variant B escapes first-token traps significantly more often; per-token entropy before commitment lower |
| H4 | A "sense of duration" emerges from population trajectories, not counters | Sohn et al. 2019, *Time cells in hippocampus*; Buhusi & Meck 2005, striatal beat-frequency model | Train LSTM/SSM to respond after N ticks; inject slow-varying noise (analog of dopaminergic oscillation). Record hidden states, run PCA | PCA reveals trajectories tiling the interval (time-cell analog) even under input noise; transformer + positional encoding fails to generalize to unseen N |
| H5 | Surprise (prediction error) is a native uncertainty signal | Clark 2013, *Whatever next? Predictive brains*; global workspace ignition (Dehaene et al. 2011) | Retrofit any small pretrained model with an auxiliary head predicting the *next layer's* activations; correlate residual magnitude with downstream errors | Spearman correlation between prediction error and failure events; error as anomaly detector with zero external tools |

## Practical notes for a solo/small-scale setup

- **Compute**: H1 and H4 run comfortably on a single consumer GPU or even CPU for models under ~10M parameters; H3 doubles training cost but stays trivial at that scale.
- **Order of attack**: H1 → H4 → H3 gives the best signal-per-hour; H2 and H5 reuse artifacts from H1/H4.
- **Shared evaluation set**: build one small dataset family (modular arithmetic, synthetic grammar, timed-response tasks) so results across hypotheses are comparable.
- **The falsifiable core**: if probes can't extract correctness information (H1 fails) and no architecture develops trajectory-based timing (H4 fails), the "readout" theory of machine metacognition loses ground — which is itself a publishable negative result.

## Reference list

- Rao, R.P.N. & Ballard, D.H. (1999). *Predictive coding in the visual cortex.* Nature Neuroscience.
- Friston, K. (2010). *The free-energy principle: a unified brain theory?* Nature Reviews Neuroscience.
- Baars, B.J. (1988). *A Cognitive Theory of Consciousness*; Dehaene, S. et al. (2011). *Conscious processing and the global neuronal workspace hypothesis.* Neuron.
- Fleming, S.M. (2024). *Metacognition* — Fleming, S.M. & Lau, H. (2014). Frontiers in Human Neuroscience.
- Huang, J. et al. (2023). *Large Language Models Cannot Self-Correct Reasoning Yet.* ICLR 2024.
- Buhusi, C.V. & Meck, W.H. (2005). *What makes us tick? Functional and neural mechanisms of interval timing.* Nature Reviews Neuroscience.
- Sohn, H. et al. (2019). *Diverse movement-related representations of past, present, and future.* / hippocampal time-cell work by Eichenbaum (2014). *Time cells in the hippocampus.* Nature Reviews Neuroscience.
- Wolpert, D.M. & Flanagan, J.R. (2001). *Motor prediction.* Current Biology.
- Clark, A. (2013). *Whatever next? Predictive brains, situated agents, and the future of cognitive science.* Behavioral and Brain Sciences.
- Buonomano, D. (2017). *Your Brain Is a Time Machine.*

One caveat: verify the exact citations before formal publication — the list reflects well-known works, but you should confirm volume/page details against the originals rather than treating this as a formatted bibliography. If you want, I can next sketch the PyTorch skeleton for H1 (the metacognition probe), since it's the cheapest to run and anchors most of the rest.