# Paper Archetypes, 5 LLM Traps, Venue-DNA Matrix, Baseline-Repo Audit & Post-Review Playbook

Reference companion to `strong-accept-research` (**Stage 2**). Load when running Gate 0 (Venue-DNA), Gate 1 (Archetype routing), Gate 2 (Baseline/API audit & 5 LLM traps), Gate 4 (Anti-Premature-Quit check), or Gate 5 (Post-Review decisions).

---

## 1. The 5 Paper Archetypes — Fatal Flaws & 48h Kill-First Oracle Tests

| Archetype | #1 Fatal Flaw | Dead-Simple Baseline to Beat | 48h Kill-First Oracle Test | Instant `KILL` / `PIVOT` Trigger |
|---|---|---|---|---|
| **1. Method / Algorithm** | Doesn't beat a properly-tuned simple baseline under equal budget; fails Schulman Complexity-to-Gain; dies when base model scales `10×`. | Tuned vanilla baseline, strong zero/few-shot prompt, or linear probe (matched HPO budget!). | **Oracle / Toy Test:** Plug ground-truth intermediate signals (perfect labels/retrieval/routing) on `50–100` items, OR run a single-GPU nano loop on 2 datasets. | Oracle gain `< 2×` target bar, OR method loses to matched simple baseline, OR gain vanishes across `3` seeds/prompts. |
| **2. Empirical / Analysis / Audit** | Observational confounding (cannot separate cause from house style/length/quality), low `ρ`/`N_eff`, high `VIF ≥ 5`, fails on Dataset #2. | Trivial proxy (length, TF-IDF, perplexity, model quality) + placebo null check. | **Cross-Dataset Slice:** Run core metric + top confound control on `200–500` stratified items across **BOTH Dataset #1 and Dataset #2** on Day 2. | Signal collapses under top confound with no mechanistic story, OR flips across datasets without a clear explainable shift. |
| **3. Benchmark / Dataset** | Annotation artifacts/shortcuts (solvable without reading full context), low IAA (`κ < 0.6`), data contamination, or frontier LLMs already hit `>90%`. | Majority class, hypothesis-only/no-context classifier, TF-IDF, and 2 frontier LLMs zero-shot. | **100-Item Pilot Annotation + Shortcut Probe:** Annotate 100 items with `≥ 2` raters, compute `κ`, run shortcut baselines & frontier LLM zero-shot. | `κ < 0.6`, shortcut baseline beats random heavily, OR frontier LLM already saturates (`>85–90%`) on the pilot. |
| **4. Theory / Scaling Law** | Toy assumptions break on real neural networks; **"Mathiness"** (*Lipton & Steinhardt*) with zero out-of-sample predictive power. | Simple power-law / linear extrapolation baseline. | **Held-Out Scale Prediction:** Fit law/bound on tiny scales (`N_1, N_2`) and predict a held-out larger scale (`N_3`) *before* looking at `N_3`. | Bound is vacuously loose (`>10×` off) or fails to predict held-out scale better than naive extrapolation. |
| **5. Systems / Efficiency** | Theoretical FLOPs drop, but real **wall-clock latency / VRAM** worsens due to memory I/O, kernel launch, or communication overhead; or accuracy drops steeply. | Compiled PyTorch / FlashAttention / vLLM / standard quantization baseline. | **Micro-Kernel Wall-Clock Benchmark:** Profile end-to-end wall-clock throughput + peak VRAM on target hardware for a minimal realistic batch/seq-len. | Real wall-clock speedup `< 1.2×` at matched accuracy, or memory overhead cancels FLOP savings. |

---

## 2. The 5 Modern LLM / NLP Evaluation Traps (REFORMS, Dodge 2019, Bouthillier 2021, Lones)

1. **Data Contamination / Memorization:** Always include at least one **fresh, perturbed, or post-cutoff OOD split**; check verbatim overlap when possible.
2. **Sequential Overfitting / Test-Set Peeking (*Lones / REFORMS*):** Lock a **strictly untouched held-out test set** (evaluated *once* at freeze); iterate only on `dev`.
3. **Prompt & Formatting Sensitivity:** Evaluate across **≥ 3 semantically equivalent prompt templates** and report mean ± std (never cherry-pick the "golden prompt").
4. **Hyperparameter Budget & Seed Variance Bias (*Dodge 2019; Bouthillier 2021*):** Enforce **matched tuning budget** for baseline and proposed method; report multi-seed mean ± CI (`≥ 3` seeds for training, cluster bootstrap for correlated evals).
5. **Goodhart's Law / Proxy-vs-Target Drift (Construct Validity):** Inspect `30–50` high-scoring outputs by eye in Gate 3 to verify metric gains reflect real quality, not verbosity/sycophancy/homogenization.

*Plus Lipton & Steinhardt (2018):* Enforce the **HARKing Firewall** (strictly separate *Pre-registered* vs *Post-hoc*) and ban **Mathiness** (decorative equations).

---

## 3. Venue-DNA Matching Matrix (`ACL/EMNLP` vs. `NeurIPS` vs. `ICLR`)

| Venue | What Reviewers Love (High-Accept DNA) | Instant Rejection Triggers | Required Evidence Bar |
|---|---|---|---|
| **ACL / EMNLP (ARR)** | Linguistic & task grounding, human evaluation, multi-dataset error analysis, dataset/metric audits, honest limitations. | Thin *"we prompted GPT-X"* wrappers; pure math with zero language insight; single-dataset claims without error analysis. | `≥ 2` datasets, linguistic/qualitative error breakdown, human spot-check/eval where appropriate, Responsible NLP checklist. |
| **NeurIPS** | First-principles algorithmic/theoretical novelty, strong contemporary baselines (last 3–6m), broad domain generality, crisp ablations. | *"Pipeline papers"* gluing 3 existing open-source blocks; missing contemporary baselines; narrow task-only tweaks. | Contemporary baselines (`≤ 6` months), matched compute/HPO budget, strong ablations isolating the exact source of gain. |
| **ICLR** | Representation learning mechanics, architecture/scaling/training dynamics, latent-space probing, cross-architecture generalization. | Toy-only claims that don't generalize across architectures/scales; unverified intuition without representation/dynamics evidence. | Multiple model families/scales, clear hypothesis on *why* representations/dynamics behave that way, open-weight reproducibility. |

---

## 4. Baseline-Repo & Closed-API Dependency Risk Checklist (Gate 2)

Before committing to an idea that builds on Paper X or Dataset Y (`r/MachineLearning` & HN survival rule):
- [ ] **Official Repo Health:** Code exists, checkpoints/weights are publicly downloadable, environment installs cleanly, and open GitHub Issues do not scream *"cannot reproduce paper numbers."*
- [ ] **Community Fallback Identified:** If official repo looks fragile, identify a clean, widely-used community implementation (`TRL`, `vLLM`, `lm-eval-harness`, `transformers`) as baseline.
- [ ] **No Closed-API-Only Lock:** Pair any closed API (`gpt-*`, `claude-*`) with **≥ 1 open-weight model family** so silent API drift/deprecation cannot invalidate your paper.
- [ ] **License, Privacy & AI-Policy Check:** Dataset license allows research use + redistribution/derivative eval; no PII/IRB blockers; check venue's current AI-assistance disclosure policy.

---

## 5. The 4-Point Anti-Premature-Quit Checklist (Gate 4)

Before declaring a **Premise Failure** and killing an idea (*John Schulman* & `r/MachineLearning`):
1. **Overfit-1-Batch Test:** Can the pipeline fit `8–16` samples to near-zero loss / exact target?
2. **Raw Input/Output Inspection:** Print 5 raw prompts, tokenized inputs, raw generations, and parsed scores end-to-end.
3. **Synthetic Guaranteed-Signal Check:** Inject a mathematically guaranteed artificial effect; if your code/metric misses it, fix the code—not the hypothesis!
4. **Baseline Reproduction Check:** Verify your baseline matches published reference within normal variance (time-box to `3–5` days max).

- Any of ①–④ fails → **Engineering/Tuning Bug** (fix cleanly, max 2 cycles).
- All of ①–④ pass and signal still dies → **Confirmed Premise Failure** → **PIVOT or KILL**.

---

## 6. Post-Review Decision Playbook (Mock Panel / ARR / OpenReview)

| Review Profile | Reality Check | Recommended Action |
|---|---|---|
| **Strong consensus (`≥ 4.0`, no fatal flaw)** | High Main Paper odds. | Execute constructive revision rebuttal; commit to Main. |
| **Solid borderline (`3.5 / 3.5 / 3.0`, honest scope)** | ~45–60% Findings, ~5–15% Main (typical solid observational short-paper zone). | **Two-way decision with advisor:** (A) Commit for Findings/Main + real reviews, OR (B) Hold and add a true causal lever to upgrade into an 8-page Main paper at next top venue. |
| **Polarized with 1 fatal fixable flaw (`4 / 2 / 3`)** | Hard to flip a confident `2` in short rebuttal if major new runs are needed. | Consider **withdrawing before public decision lock** (OpenReview), fix the flaw cleanly, and resubmit strong next cycle. |
| **Consensus low (`≤ 2.5`, Premise Failure)** | Premise rejected by community. | Do **not** patch endlessly; log lessons in `RESEARCH_JOURNAL.md` and start fresh at Gate 0. |
