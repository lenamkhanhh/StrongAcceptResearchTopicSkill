# Case Study (Real Observational Post-Mortem), Score-4+ Blueprint & Meta-Research Sources

Reference companion to `strong-accept-research` (**Stage 2**). Read when calibrating score ceilings, diagnosing a stuck empirical project, or designing a new `≥ 4.0` Main Paper.

---

## 1. Anonymized Post-Mortem: Why Observational Evaluator Studies Plateau at `3.5`

| Gate | What Happened in a Real Observational Study | What Stage 2 Triage (`v2.2`) Would Have Caught on Day 1–2 |
|---|---|---|
| **Gate 0 (Ceiling & Bitter Lesson)** | Observational regression across existing third-party evaluators on a single legacy preference dataset (`N = 21` generator models), targeting a Short Paper. No controlled causal training of custom model pairs. | Flag immediately: **Best-case ceiling for an observational-only single-dataset study is `~3.5` (Findings)** unless a controlled causal training intervention or clean multi-dataset replication is added. |
| **Gate 0.5 (Prior-Art)** | Positioned against human typicality preference and LLM homogenization literature. | Early scan confirms a real gap on *automated evaluator amplification vs. human annotation noise*, while warning that observational claims tied to specific checkpoint snapshots age quickly. |
| **Gate 1 (Win-Win)** | Started near a fragile Win-Lose framing (*"Do evaluators amplify homogenization more than humans?"*) that broke when response-level signal collapsed; later pivoted to *Measurement-Noise Audit + Between-Model Localization*. | Locking Win-Win upfront turns *"response-level is unidentifiable due to `ρ ≈ 0.20`"* from a late panic into **Contribution #1** right from Day 1. |
| **Gate 2 (Power, VIF & Traps)** | Dataset #1 had `1` rater/response (`ρ ≈ 0.20`) at response level and only `21` generators / `12` providers at model level; adding `6` covariates produced `VIF = 12–17`. Dataset #2 had `40–48%` ties and shifted model pools across years. | Back-of-the-envelope check immediately flags: (a) `ρ ≈ 0.20` breaks naive response-level differences; (b) `21` units with `6` covariates triggers `VIF ≥ 5`; (c) Dataset #2 tie rate & pool shift must be checked *before* scaling to a dozen evaluators. |
| **Gate 3 (48h Kill-First)** | Scored 12+ evaluators on Dataset #1 first; tested Dataset #2 and same-base comparisons much later. On Dataset #2, a same-base comparison reversed because reference generators themselves flipped embedding typicality (`+.33 → −.36`) when the model pool shifted. | Running a **tiny 2-model + 1-slice check on BOTH Dataset #1 and Dataset #2 in Hour 24** exposes generator-pool dependence immediately — before committing weeks to a single-dataset story. |
| **Gate 4–5 (Pivot, HARKing & Freeze)** | Single-switch ablations (`VIF`, `Holm 5k` bootstrap, multi-head breakdown) + strict *post-hoc* labeling made the study scientifically airtight (`3.5 / 3.5 / 3.0`, ~50% Findings), and **freezing** stopped sunk-cost drift. | Confirms exact stopping point: more observational ablations give diminishing returns; breaking `≥ 4.0` Main requires a **causal training lever** (controlled fine-tuning flipping only human vs synthetic labels), not more observational patches. |

---

## 2. Blueprint: Designing a `≥ 4.0` (Main Paper) Project Next Time

To break cleanly above the `3.5` ceiling at EMNLP / NeurIPS / ICLR / next ARR:
1. **Control the Treatment Variable (Causal Lever):** Train or fine-tune controlled pairs (same base model, same prompts, same HPO budget — flip **only** the target factor, e.g., human vs LLM-judge labels, or loss/decoding term A vs B).
2. **Pass the Bitter Lesson & Academic Compute Check:** Pick a mechanism that stays relevant as models scale `10×` (data attribution, causal preference/alignment dynamics, test-time verification/search, evaluation reliability, mechanistic audits) and runs cleanly on `1–8` GPUs.
3. **Design for High `N_eff` & Low `VIF`:** Ensure `≥ 50` independent test units (or controlled multi-seed pairs) and verify `VIF < 5` before locking covariates.
4. **Require `≥ 2` Diverse Benchmarks from Hour 1:** Clear the 48h Gate 3 Oracle test on *two* distinct domains/benchmarks before scaling compute.
5. **Simple Lever / Sharp Mechanism (`Schulman` Ratio):** Keep the core intervention crisp and reproducible across `≥ 3` seeds and `≥ 3` prompt templates under matched baseline budgets.
6. **Pre-Lock the Negative-Result Escape Hatch:** Frame the question Win-Win so either outcome delivers a crisp mechanistic finding the community must act on.

---

## 3. Annotated Primary Sources Library (Blogs · Papers · Repos · Forums)

### Core Blogs & Essays (Top Researchers)
1. **Jacob Steinhardt — *Research as a Stochastic Decision Process* (UC Berkeley / Stanford):** Maximize uncertainty reduction per unit time; defeat the *Easiest-First Trap* by testing the riskiest assumption first with cheap prototypes/bounds.
2. **John Schulman — *An Opinionated Guide to ML Research* (OpenAI):** *Idea-Driven* vs *Goal-Driven* research; **Complexity-to-Gain rule** (10% gain deserves ~2 lines of code); balancing persistence against recognizing real dead ends.
3. **Neel Nanda — *Research Taste & Fast Feedback Loops* (DeepMind / FAR.AI):** Engineer 1–3 day feedback loops; "touch reality" early against dead-simple baselines (linear probes/heuristics); kill *Curiosity Traps*.
4. **Ethan Perez & Chris Olah — *Avoiding Research Swamps* & *Research Taste Exercises* (Anthropic):** Escape sunk-cost *swamps* where brittle techniques burn months; calibrate taste by predicting paper/experiment outcomes beforehand.
5. **Andrej Karpathy — Minimal Testbeds & Iteration Velocity:** Strip scaffolding to a single-GPU nano loop with high signal-to-noise before scaling.
6. **Rich Sutton — *The Bitter Lesson*; Sebastian Ruder & Anna Rogers — Moving Targets & Academic Advantage:** Avoid temporary checkpoint hacks that vanish at `10×` scale; lean into data-centric science, evaluation audits, efficiency, and rigorous error analysis.
7. **Chip Huyen & Eugene Yan — Applied ML Reality:** Distinguish cool notebook toys from real failure modes (drift, latency, evaluation in the wild).

### Foundational Papers & Standards
8. **George H. Heilmeier — *The Heilmeier Catechism* (DARPA)** & **John R. Platt (1964) — *Strong Inference* (*Science*):** Jargon-free problem clarity + systematically generating and falsifying competing hypotheses.
9. **Zachary C. Lipton & Jacob Steinhardt (2018) — *Troubling Trends in Machine Learning Scholarship*:** Separating explanation from speculation, identifying true sources of empirical gains, banning *mathiness* and vague suitcase words.
10. **Jesse Dodge et al. (EMNLP 2019) — *Show Your Work*** & **Xavier Bouthillier et al. (MLSys 2021) — *Accounting for Variance in Machine Learning Benchmarks*:** Matched hyperparameter budgets, multi-seed variance, and statistical significance over lucky single runs.
11. **Michael A. Lones — *How to Avoid Machine Learning Pitfalls*** & **Sayash Kapoor, Arvind Narayanan et al. (2024) — *REFORMS Checklist*:** Data leakage, sequential overfitting (test-set peeking), unfair baseline comparisons, and 32-point reproducibility standards.
12. **SoundnessBench (2025/2026):** Demonstrates frontier LLM *optimism bias* when evaluating research proposals — motivating our **Multiplicative Hard-Floor Gate Rule**.

### Open-Source Repos & Community Forums
13. **`Orchestra-Research/AI-Research-SKILLs`:** Problem-First vs Solution-First ideation & feasibility review lenses.
14. **`MaxKmet/idea-validation-agents`:** Riskiest Assumption Test (RAT) + multiplicative-floor viability scoring.
15. **`r/MachineLearning`, `LessWrong / Alignment Forum`, & OpenReview / ACL ARR Guidelines:** Fast prototyping, the *"everything works if tuned"* vs *early stopping* balance, handling null results as mechanistic diagnostics, and withdraw-before-lock vs resubmit strategies.
