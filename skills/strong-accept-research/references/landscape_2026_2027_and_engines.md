# 2026–2027 Low-Compute Landscape, Green Pastures Timing, Portfolio & Ideation Science

Reference companion to `strong-accept-research` (**Stage 1**). Read during Step 1 (zone & timing selection) and Step 2 (grounding harvest).

---

## 1. 2026–2027 Venue Landscape (NeurIPS 2025 · ICLR 2026 · ACL 2026): Where `1–8 GPU` Labs Win `≥ 4.0`

| Zone | Why Academic Labs Win Here | Concrete High-Ceiling Levers | What Reviewers Reject Here |
|---|---|---|---|
| **1. Test-Time Compute & Inference Search** | Uses inference compute on open SLMs (`1B–14B`) instead of 100k-GPU pretraining. | Adaptive Best-of-N, verifier-guided decoding, Test-Time Training (TTT), budget-aware self-correction/search. | Brittle prompt chains without budget-matched comparison against simple majority voting (`BoN`). |
| **2. RLVR & GRPO (Verifiable Rewards)** | Objective programmatic verifiers (Python tests, Lean 4, math/logic checkers) replace noisy human RLHF (`ρ ≈ 0.20`). | Advantage shaping, reward hacking diagnostics, curriculum/data mixing in GRPO, small-model reasoning transfer. | Single-seed math gains on contaminated `GSM8K`/`MATH` without OOD/fresh splits. |
| **3. Data-Centric & Subspace Tuning** | `10%` curated data beating `100%` random data requires clever algorithms, not giant clusters. | Gradient/activation-based data selection, synthetic data collapse/curation laws, causal data-mix pairs (flipping 1 label source). | Arbitrary heuristic filtering with no mechanism or matched-token baseline. |
| **4. Mechanistic & Causal Interpretability** | Inference-only or tiny controlled models → 1-day feedback loops (*Neel Nanda*). | Minimal circuit discovery, causal steering/ablation, probing deceptive/eval-aware behavior, phase transitions. | Purely descriptive plots with no causal intervention or losing to a dead-simple linear probe. |
| **5. Agent Reliability, Safety & Eval Audits** | Real multi-step agents fail constantly in the wild; Big Tech under-publishes audits. | Long-horizon memory/error recovery, prompt-injection defenses, uncontaminated dynamic evals, metric-failure audits (`ρ*`, Goodhart). | Single-dataset observational correlation without multi-benchmark check or actionable fix. |
| **6. True Wall-Clock Efficiency** | Real hardware bottlenecks (memory bandwidth, KV-cache, SSMs/hybrid attention) are testable on `1–4` GPUs (*Tim Dettmers* ethos). | Hardware-aware sparsity, KV-cache eviction/compression, speculative decoding, quantization with verified throughput + accuracy. | Claiming theoretical FLOP reduction while actual wall-clock latency is slower. |

---

## 2. Devi Parikh's "Green Pastures" Timing Filter

| Timing Regime | Signals | Action |
|---|---|---|
| **Too Early** | No clean open models, datasets, or agreed evaluation metrics exist yet; requires 6+ months of pure infra plumbing before 1 testable result. | **DEFER** unless you have a multi-year PhD runway and want to build the foundational benchmark itself. |
| **Green Pasture (Sweet Spot)** | A new open-weight model family, verifier, dataset, or capability dropped in the last `3–9` months, creating clear unanswered failure modes with clean tooling. | **TARGET HERE** — high novelty, low scoop density, fast 48h feedback loops. |
| **Crowded Graveyard** | Hundreds of near-identical arXiv preprints/month; SOTA moves `+0.3%` weekly; severe reviewer fatigue. | **AVOID** unless you have a sharp *Assumption Inversion* or *Audit* that overturns the entire sub-area. |

---

## 3. Grounding Harvest Search Templates & `RESEARCH_JOURNAL.md`

### Path A — Bottom-Up Failure-Mode Mining (30–50 Real Cases)
1. Pick 1 strong open model (`Qwen2.5/3-7B`, `Llama-3.1-8B`) + 1 challenging, non-contaminated task.
2. Run a simple baseline on `30–50` diverse hard examples; save raw inputs, traces, and outputs.
3. Read the **worst 15 failures by eye** and cluster into 3–4 concrete failure patterns.
4. Ask: *"What minimal controlled test isolates Cause A vs Cause B?"*

### Path B — Literature Limitations & Contradictions Mining (10–20 Recent Papers)
- `site:arxiv.org "<niche>" ("limitations" OR "fails when" OR "negative result" OR "does not generalize") 2025 OR 2026`
- `site:openreview.net "<niche>" ("weakness" OR "confound" OR "assumption") 2025 OR 2026`
- `"<popular method>" ("fails" OR "revisited" OR "rethinking" OR "audit" OR "pitfall") 2025 OR 2026`

### Path C — Persistent `RESEARCH_JOURNAL.md` (Predict-Before-Run & Anomalies Log)
Maintain a living journal across projects so failed bets compound into future papers (*Devi Parikh*, *Chris Olah*, *Neel Nanda*):
```markdown
## YYYY-MM-DD · <Experiment / Observation>
- **Prediction (written BEFORE running):** `<exact number or behavior expected>`
- **Actual Result:** `<what happened>`
- **Violent Surprise / Anomaly?** `YES / NO` — `<why my mental model broke>`
- **Verdict / Follow-up Seed:** `<archive dead end OR promote to IDEAS_POOL.md>`
```

---

## 4. Portfolio Rule (2–3 Parallel Micro-Bets)

Because **80–90% of ML hypotheses fail** (*Kyunghyun Cho*), avoid single-idea tunnel vision:
1. Pick **2–3 orthogonal bets** from `IDEAS_POOL.md` (different engines or mechanisms).
2. Spend **Week 1** running cheap 48h Gate 3 Oracle tests on all 2–3 bets (`< 10%` of total GPU budget).
3. **Kill** losers immediately without emotional attachment; commit `90%` of your remaining runway to the **1 clear winner** with the sharpest signal and cleanest story.

---

## 5. Empirical Science & Veteran Sources Behind This Stage

1. **Si, Yang & Hashimoto (Stanford, 2024 & 2025) — *The Ideation–Execution Gap*:** LLM ideas score higher in initial novelty (`p < 0.05`) but drop below human ideas after `>100h` of execution due to ungrounded assumptions; hybrid LLM generation + human filtering wins.
2. **Chen et al. (ACL 2026) — *Structural Coupling & Diversity Collapse*:** Dense multi-agent discussion loops contract exploration into consensus → partition across **5 independent engines**.
3. **Liu et al. (Edinburgh, Oct 2026):** LLM hypotheses lag humans by `15–23%` on *Direction* and over-produce "bridge" combinations → ban *"Apply X to Y"* bridge slop.
4. **Devi Parikh (*Doing Good Research*), Kyunghyun Cho, Chelsea Finn, Tim Dettmers, Neel Nanda, Richard Hamming, John Schulman, `r/MachineLearning`, `LessWrong`:** Predict-before-run, Green Pastures timing, bottom-up probing, real-world friction, efficiency democratization, and 2–3 micro-bet portfolios.
