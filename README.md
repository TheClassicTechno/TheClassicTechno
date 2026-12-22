# Hi, I'm Juli Huang 👋

Stanford Computer Science (AI) · Undergraduate and coterminal master’s student · Music minor

I study **AI reliability, safety, and trustworthiness**. I design experiments to find out when a model’s apparent success depends on how we test it, from the information an agent can access to the way we intervene on a transformer.

Examples of my AI safety works:
- MACS: Can we **trust** the methods we use to evaluate AI agents?
- Moyamoya: Can we **trust** image reconstruction metrics to reflect medically meaningful accuracy?
- Mechanistic interpretability: Can we **trust** the experiments we use to explain what's happening inside an LLM?

[Personal Website](https://juli-huang.github.io/)

[Google Scholar](https://scholar.google.com/citations?user=RNblwp0AAAAJ) · [OpenReview](https://openreview.net/profile?id=~Juli_Huang1) · [LinkedIn](https://www.linkedin.com/in/juliahuang-/) · [Substack](https://julihuang.substack.com/) ·
[Medium](https://medium.com/@technojules)

## Selected research

### When Do Attention-Head Ablations Support Causal Claims?

Sole author · NeurIPS 2026 Interpretability as a Science Workshop · [Paper](https://arxiv.org/abs/2610.00373) · [Poster](https://github.com/TheClassicTechno/InterpretabilityNLPProject/blob/main/neurips/poster/poster.pdf) · [Code](https://github.com/TheClassicTechno/InterpretabilityNLPProject)

In my [December 2026 experiments](https://github.com/TheClassicTechno/InterpretabilityNLPProject#revision-experiments-dec-2026), the target head’s median share of the contribution removed by naive post-projection ablation was just **5–6%** across GPT-2, DistilGPT2 and Qwen2.5. On GPT-2, replacing heads with position-specific means selected the same five heads as resampling. Zero ablation selected a different set.

### What Should an Agent Remember?

Sole author · 2026 preprint · [Paper](https://arxiv.org/abs/2610.00366) · [Code](https://github.com/TheClassicTechno/MemoryLLMAgentProject)

Does a memory system retrieve evidence better, or does it keep more history? On 470 LongMemEval-S questions, the advantage over recency fell from **33.2 to 4.0 percentage points** in evidence recall when both methods read the same 50 most recent turns. [December 2026 results](https://github.com/TheClassicTechno/MemoryLLMAgentProject#headline-results)

### Predicting cerebral blood flow in Moyamoya disease

First author · MLHC 2026, PMLR 340 · [Paper](https://proceedings.mlr.press/v340/huang26b.html) · [Code and results](https://github.com/TheClassicTechno/cae3d-moyamoya-cbf-synthesis)

Our 3D conditional autoencoder predicted post-acetazolamide blood flow from baseline MRI. It had the lowest whole-brain mean absolute error in our comparison, yet underestimated the average regional increase in blood flow.

### Do Reasoning-Quality Metrics Predict Better Decisions?

First author · NeurIPS 2026 Verify-Agents Workshop · [Paper](https://github.com/TheClassicTechno/cs372research/blob/main/neuripsworkshoppaper.pdf) · [Poster](https://github.com/TheClassicTechno/cs372research/blob/main/neurips_poster_template_for_agentic_financial_one/poster.pdf) · [Code and data](https://github.com/TheClassicTechno/cs372research)

Across 210 runs on 35 simulated portfolio scenarios, we found no detectable association between reasoning scores and Sharpe ratios (pooled *r* = 0.07, scenario-clustered 95% CI −0.13 to 0.25).

### Verifying Persistent Constraint Compliance in Multi-Turn LLM Agents

First author · NeurIPS 2026 Verify-Agents Workshop · [MACS](https://github.com/interactive-decision-support-system/idss-backend) · [Audit code and stored outputs](https://github.com/interactive-decision-support-system/idss-backend/tree/main/neurips/release/macs_verifier_audit)

We tested whether shopping agents respected constraints across turns. The final-turn checker gave its maximum score on 149 of 150 runs, leaving the LLM judge to drive most of the variation in scores.

## Additional research and engineering

- [Medical LLM sycophancy](https://github.com/TheClassicTechno/cs224nresearch) — We evaluated SFT, DPO and GRPO. With a consistent judge and a larger generation budget, most of the SFT accuracy gain disappeared and the GRPO effect was unreliable.
- [VisionGuard](https://github.com/TheClassicTechno/VisionGuard-AI-for-Safer-Driving) — A driving-video question answering prototype that won a Tesla Grand Prize at TreeHacks.
- [Search-based planning](https://github.com/TheClassicTechno/SearchBasedAutonomousAgent) — Comparing A*, BFS and MCTS under compute limits.

Outside research, I enjoy classical piano, composing, mentoring, chess and hiking.
