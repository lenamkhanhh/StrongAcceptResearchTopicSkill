---
name: research-idea-triage
description: >-
  Comprehensive ML/AI/NLP research idea triage, de-risking, and anti-swamp governance
  before running full benchmarks. Covers adversarial fresh-context & Steelman REJECT
  reviews, Who-Cares 3-actor adoption checks, all 5 paper archetypes (Method,
  Empirical/Audit, Benchmark/Dataset, Theory/Scaling, Systems/Efficiency), Venue-DNA
  matching (ACL vs NeurIPS vs ICLR), Bitter Lesson scale-resilience, Green Pastures
  timing, 90-day scoop scans, Win-Win reframing, 50-sample raw data eye-checks,
  baseline-repo & open-weight dependency audits, 4 Validities, Statistical
  Power/VIF/Upper Bounds, 5 LLM evaluation traps (contamination, peeking,
  prompt/seed/budget bias, Goodhart), Steinhardt's 48h kill-first Oracle test,
  anti-premature-quit checks, Portfolio ROI & downside reusable-asset floor,
  HARKing firewall, multiplicative anti-optimism-bias gating, and post-review decisions.
  Use whenever the user asks to choose, filter, validate, or audit a paper topic,
  "lọc đề tài", "đề tài này có ổn không", "check cửa accept >= 4", "tránh bench chắp vá",
  "nên pivot hay kill", "thiết kế oracle test 48h", or before spending GPU/weeks on a
  new paper or major pivot. Shared skill for Claude Code, Codex, and Antigravity.
---

# Research Idea Triage & De-Risking Playbook (v2.2 · Stage 2 of 3)

Tool-agnostic Agent Skill for **Claude Code**, **Codex**, and **Antigravity (Gemini)**. Use whatever web search, file, and compute tools the active agent provides.

**3-Skill E2E Research Pipeline:**
1. **`research-idea-generation`** — Generate 5–8 grounded, diverse candidates → `IDEAS_POOL.md` (pick 2–3 micro-bets)
2. **`research-idea-triage` (THIS SKILL)** — Filter with 7 Hard-Floor Gates + design 48h Oracle → `RESEARCH_TRIAGE.md`
3. **`research-pilot-to-paper`** — Execute 48h Oracle → PREREG → Full Bench → `NUMBERS.json` → Freeze

**Companion References (read on demand):**
- [archetypes_and_traps.md](./references/archetypes_and_traps.md) — 5 Paper Archetypes Kill-Test Matrix, 5 Modern LLM Evaluation Traps, 4-Point Anti-Premature-Quit Checklist, Venue-DNA Matrix (`ACL/EMNLP` vs `NeurIPS` vs `ICLR`), Baseline-Repo/API Dependency Audit, and Post-Review Playbook.
- [case_study_and_sources.md](./references/case_study_and_sources.md) — Anonymized Real-World Observational Post-Mortem, Score `≥ 4.0` Main Paper Blueprint, and annotated primary meta-research sources.

**Companion Skills (invoke when needed):**
- `competitive-gap-research` — deep multi-category prior-art scan in **Gate 0.5**.
- `ml-best-practices` & `ml-paper-writing` — clean execution & camera-ready writing in **Gate 5**.

---

## 0. Hard-Floor Gating & Adversarial Separation Law (Anti-Optimism Bias — `SoundnessBench`)

> **1. NO WEIGHTED AVERAGING:** Frontier LLMs suffer severe *optimism bias* when judging research ideas—letting high "interestingness" hide a fatal flaw. A single `HARD-FAIL` on any critical gate (`Ceiling mismatch`, `Who-Cares fail`, `Wrong Venue-DNA`, `Scooped / Graveyard`, `Scale-obsolete`, `Broken Baseline/Data`, `Contaminated / Unidentifiable`, `Oracle failed`, or `Impossible deadline/GPU budget`) forces the overall verdict to **`KILL`**, **`PIVOT`**, or **`DEFER`**.
>
> **2. ADVERSARIAL FRESH-CONTEXT & STEELMAN REJECT FIRST:** Never grade ideas you just brainstormed in the same chat without adversarial reset—prefer a **fresh session or cross-model critique** (e.g., Claude generates → Codex/Gemini attacks). Before recommending `GO`, you **MUST write the strongest 3-bullet REJECT review FIRST** and show concrete evidence that defeats each bullet.

---

## 1. Classic Failure Modes This Skill Exists to Prevent (Real-World Post-Mortem)

In a real observational evaluator-audit short paper (which plateaued in the borderline `3.5 / 3.5 / 3.0` Findings zone), four avoidable traps cost weeks of patching:
1. **Observational Ceiling Trap:** Comparing third-party evaluators on a single legacy dataset (`N = 21` generator models, `1` rater/response with reliability `ρ ≈ 0.20`) without training controlled model pairs capped best-case score around `3.5` (Findings) rather than `≥ 4.0` (Main).
2. **Low `N_eff` & Multicollinearity:** Fitting `6` covariates on `21` independent generator units yielded `VIF = 12–17` on multi-control regressions.
3. **Late Cross-Dataset Reversal:** Testing a second public preference benchmark (`40–48%` ties) late revealed a `NULL` split, a `PARTIAL` split, and a **same-base reversal** because the reference models' relative embedding typicality flipped (`+.33 → −.36`) when the underlying generator pool shifted across years.
4. **Swamp vs. Saving Pivot:** Extra observational ablations could not break the causal ceiling; what saved the paper was pivoting to a **Win-Win framing** (*Measurement-Noise Audit `ρ*` + Between-Model Localization*).

---

## 2. End-to-End 7-Gate Triage Flow (`Gate 0 → Gate 5`)

Run gates **strictly in order** (ideally across a **2–3 micro-bet portfolio** so killing 1 never creates panic!). Never build full pipelines or run multi-model sweeps before Gate 3 passes.

```text
[Candidate Idea (or 2–3 Portfolio Bets from IDEAS_POOL.md)]
    │
    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ GATE 0 · Heilmeier, Who-Cares, Ceiling, Venue-DNA, Bitter Lesson & Runway│
│  • Problem-First vs Solution-First? Scale-resilient (10x base model)?    │
│  • Who-Cares (≥3 real papers/libs affected)? Matches target Venue-DNA?   │
│  • Best-case ceiling matches goal (≥4.0 Main vs 3.5 Findings)? Runway OK?│
└───────────────────────────────┬──────────────────────────────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ GATE 0.5 · 90-Day Prior-Art, Scoop Risk & Green Pastures Timing (30-60m) │
│  • Scan arXiv (90d), GitHub, proceedings; Timing: Green vs Graveyard?    │
│  • Run `competitive-gap-research` whenever novelty is the primary claim  │
└───────────────────────────────┬──────────────────────────────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ GATE 1 · Archetype Routing & Win-Win Reframing (30 min, 0 code)          │
│  • Pick 1 of 5 archetypes (Method | Empirical | Benchmark | Theory | Sys)│
│  • Draft BOTH Positive Title AND Negative/Null Diagnostic Title upfront  │
└───────────────────────────────┬──────────────────────────────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ GATE 2 · Paper & Reality Audit (1–2h, 0 GPU)                             │
│  • Look at 50 RAW dataset samples by eye BEFORE modeling!                │
│  • Baseline-Repo & Open-Weight Dependency Audit (avoid broken repos/APIs)│
│  • 4 Validities, ρ/IAA, N_eff ≥ 5×covariates, MDE, 5 LLM Traps, ≥3 Rivals│
└───────────────────────────────┬──────────────────────────────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ GATE 3 · Steinhardt Kill-First Oracle Test (24–48h, minimal compute)     │
│  • Write Prediction BEFORE running! Attack #1 Killer Assumption first!   │
│  • Run 50–200 sample Oracle/toy test + matched simple baseline + Set #2  │
└───────────────────────────────┬──────────────────────────────────────────┘
                                │
                  ┌─────────────┴─────────────┐
                  ▼ (FAIL / Weak Signal)      ▼ (CLEAR PASS)
┌──────────────────────────────────┐  ┌────────────────────────────────────┐
│ GATE 4 · Kill Switch / Pivot     │  │ GATE 5 · ROI Pick & Hand Off       │
│  • Run 4-Point Anti-Quit Check   │  │  • Rank by ROI & Reusable Floor    │
│  • Bug? Fix once (max 2 cycles)  │  │  • Launch `research-pilot-to-paper`│
│  • Premise fail? PIVOT or KILL   │  │  • PREREG.md + Advisor Sync + Lock │
└──────────────────────────────────┘  └────────────────────────────────────┘
```

---

## 3. Gate-by-Gate Procedure

### Gate 0 — Heilmeier, Score-4 Ceiling, Venue-DNA, Bitter Lesson & Runway (15 min)
Answer brutally without jargon:
1. **Plain objective & *Why now?*:** 1–2 plain sentences + the concrete *new lever* making success plausible now.
2. **Problem-First vs. Solution-First Check:** Flag *"Apply [trendy tool X] to [domain Y]"* (*Shiny Object Syndrome*); require proof of why a dead-simple baseline fails.
3. **Venue-DNA Match** (details in [archetypes_and_traps.md](./references/archetypes_and_traps.md)): Does the idea's evidence style fit **ACL/EMNLP** (language grounding, human eval, multi-dataset error analysis), **NeurIPS** (first-principles math/algorithm, fresh 3–6m baselines), or **ICLR** (representation/scaling mechanics, cross-architecture generalization)? Wrong venue = silent rejection even for good work!
4. **Bitter Lesson / Scale-Resilience & Compute-Mismatch Check:** Survives `10×` stronger base models? Fits `1–8` academic GPUs without fighting Big Tech on raw pretraining scale?
5. **Who-Cares / Zero-Citation Filter (3-Actor Adoption Check):** Name **≥ 3 real recent papers, open-source libraries, or production pipelines** whose method/evaluation would *actually change* if your result holds. Technically spotless work that changes nobody's behavior is still **clean toy garbage → `KILL`**.
6. **Best-Case Score Ceiling:** Assume every experiment works cleanly. State honest ceiling (`≥ 4.0 Main` vs `3.0–3.5 Findings/Short`). If ceiling < target → **upgrade the lever or `KILL` before coding**.
7. **Deadline & Compute Runway Fit:** Include 30% debugging/writing buffer. If runway < minimal rigor → **`DEFER`** to next cycle.

### Gate 0.5 — 90-Day Prior-Art, Scoop-Risk & Green Pastures Timing (30–60 min)
- Search **arXiv (last 90 days)**, **GitHub**, and recent **ACL / EMNLP / NeurIPS / ICLR** proceedings with both your terms and rival terminology.
- Rate **Timing** (*Devi Parikh*): `Too Early` (no clean eval/tooling) vs `Green Pasture` (new open model/tool unlocked a fresh playground in last 3–9m) vs `Crowded Graveyard` (500 papers/mo, reviewer fatigue).
- Invoke `competitive-gap-research` whenever claiming *"first / novel / unique"*.

### Gate 1 — Archetype Routing & Win-Win ("Either-Way") Reframing (30 min)
1. **Classify Paper Archetype** (exact kill-tests in [archetypes_and_traps.md](./references/archetypes_and_traps.md)): `Method` · `Empirical/Audit` · `Benchmark/Dataset` · `Theory/Scaling` · `Systems/Efficiency`.
2. **Force Two Titles Before Coding:**
   - **Positive Title:** *"X causes/improves Y across Benchmarks A & B."*
   - **Negative/Null Title:** *"Why Popular Assumption/Method X Fails Under Condition Z: Mechanism & Actionable Rule."*
   - If the Negative Title is boring → mark **Fragile Win-Lose** and enforce an ultra-strict 48h Gate 3 cut-off.

### Gate 2 — Back-of-the-Envelope & Reality Audit (1–2h, 0 GPU)
1. **Look at 50 Raw Data Samples by Eye FIRST (*Karpathy / LessWrong*):** Before designing metrics or models, inspect `50` raw rows of Dataset #1 (and Dataset #2) directly. Catch mislabeled items, truncation, boilerplate, language mismatch, or broken formatting that aggregate stats hide!
2. **Baseline-Code & Dependency Risk Audit (`r/MachineLearning` / HN):**
   - Check official baseline GitHub repos *before committing*: Do scripts/checkpoints exist, are dependencies non-bitrotted, do GitHub Issues report un-reproducible numbers? Prefer clean, widely-adopted community baselines over fragile one-off repos.
   - **Closed-API Lock Rule:** Never base core conclusions solely on a closed API snapshot that can silently drift or deprecate—always pair with **≥ 1 open-weight model** and verify dataset licenses/IRB upfront.
3. **4 Validities + Signal Ceiling + `N_eff` + `VIF` + MDE:**
   - Check *Internal / External / Construct / Statistical Conclusion* validity.
   - Check human reliability (`ρ` / `κ`; warn if `ρ < 0.30`), tie rate (`≥ 40%` crushes power), and trivial baseline headroom.
   - Count **`N_eff` at the true independent unit** (models, providers, users, prompts — NEVER raw rows). Enforce `N_eff ≥ 5 × (# covariates)` to prevent `VIF ≥ 5`. Lock **≥ 2 independent datasets** upfront.
4. **5 Modern LLM/NLP Evaluation Traps** (details in [archetypes_and_traps.md](./references/archetypes_and_traps.md)): *Data Contamination*, *Sequential Overfitting / Test-Set Peeking*, *Prompt Sensitivity (`≥ 3` templates)*, *Matched HPO Budget & Multi-Seed Variance*, and *Goodhart's Law / Proxy Drift*.
5. **Strong Inference (John Platt):** Pre-list **≥ 3 rival/confound explanations** + cheapest falsification test for each.

### Gate 3 — Steinhardt Kill-First Oracle Experiment (24–48h Max, Minimal Compute)
- **Predict Before You Run (*Devi Parikh / Chris Olah*):** Write down your expected numbers *before* executing Gate 3; log violent prediction surprises in `RESEARCH_JOURNAL.md`.
- **Anti-Easiest-First Rule:** Attack the **#1 Killer Assumption (`max P(fail) × Cost_if_wrong`) FIRST** — zero full pipelines or 15-model sweeps yet!
- Run the **Archetype-Specific Oracle / Toy Test (`50–200` samples, `≤ 48h`)** + **matched dead-simple baseline** + **minimal early slice on Dataset #2 on Day 2**.

### Gate 4 — Kill Switch, Anti-Premature-Quit Check & Swamp Firewall
Lock `GO / PIVOT / KILL` rules *before* Gate 3 runs:
1. **Run the 4-Point Anti-Premature-Quit Check first** (see [archetypes_and_traps.md](./references/archetypes_and_traps.md)): ① Overfit 1 tiny batch cleanly? ② Raw I/O & tokenization bug-free? ③ Mathematically guaranteed synthetic/Oracle case passes? ④ Baseline reproduces published number?
2. **Route by Diagnosis (Hard Cap: Max 2 Fix Cycles):**
   - **Bug / Tuning Issue** (①–④ failed) → Fix once, re-run Gate 3 slice (max 2 cycles).
   - **Premise Failure — Salvageable Pivot** (①–④ passed, signal failed/reversed, sharp mechanistic *why* found) → **PIVOT once** to a Diagnostic / Audit / Boundary paper.
   - **Premise Failure — Swamp** (Oracle failed, gain `< MDE`, fails Schulman Complexity-to-Gain, or needs `≥ 3` post-hoc caveats) → **`KILL` immediately** and shift to the next portfolio micro-bet.

### Gate 5 — Portfolio ROI Selection & Hand Off to `research-pilot-to-paper`
When comparing 2–3 surviving micro-bets after Gate 3, pick the **1 highest-ROI winner** using:
- **Expected Value per GPU-Week:** `(Score_Ceiling × P_success) / GPU_Weeks`
- **Downside Reusable-Asset Floor (Always Win):** Even in the worst case (paper rejected), verify the winning bet leaves behind a **reusable asset** (clean GitHub benchmark/tool, strong codebase, advisor alignment, or direct 6-week upgrade path to next venue).
- Once the single winner is locked, immediately invoke **`research-pilot-to-paper`** (including the mandatory **1-Page Advisor Sync** right after Oracle PASS before burning full Phase 2 GPU!).

---

## 4. Required Deliverable (`RESEARCH_TRIAGE.md`)

```markdown
# Research Triage Scorecard — <Topic Name>
**Date:** YYYY-MM-DD | **Target Venue & DNA:** <ACL/EMNLP/NeurIPS/ICLR> | **Archetype:** <1 of 5>
**Overall Verdict:** `GO` | `CONDITIONAL GO (Run 48h Oracle)` | `PIVOT` | `DEFER` | `KILL`
**Best-Case Score Ceiling:** `<4.0+ Main | 3.5 Findings | <=3.0 Reject>`

## Multiplicative Gate Summary (Any HARD-FAIL Blocks GO)
| Gate | Status (`PASS / WARN / HARD-FAIL`) | One-Line Evidence |
|---|---|---|
| 0. Heilmeier, Who-Cares, Ceiling, Venue-DNA, Bitter Lesson & Runway | | |
| 0.5. 90-Day Scoop Risk & Green Pastures Timing | | |
| 1. Win-Win Reframing | | |
| 2. 50-Sample Data Check, Baseline/API Risk, Power (`N_eff`/`ρ`/`VIF`) & 5 LLM Traps | | |
| 3. 48h Kill-First Oracle Plan / Result | | |

## Steelman REJECT Review First (Mandatory Anti-Sycophancy Check)
1. Strongest fatal objection #1: `<why a strict reviewer rejects this>` → Defeated by: `<evidence or UNDEFEATED>`
2. Strongest fatal objection #2: ...
3. Strongest fatal objection #3: ...

## Gate 0–1 · Framing, Who-Cares, Venue-DNA & Win-Win Titles
- Plain objective & new lever (Problem-First?):
- 3 real papers/libraries/pipelines whose workflow changes (Who-Cares check):
- Venue-DNA fit & Bitter Lesson (10× stronger base model?):
- Timing (`Green Pasture / Too Early / Crowded Graveyard`):
- Downside Reusable Asset (if paper is rejected):
- Positive Title:
- Negative/Null Diagnostic Title:

## Gate 2 · Reality & Quantitative Audit
- 50-sample raw data eye-check findings:
- Baseline repo health & open-weight pairing (no closed-API-only lock):
- Dataset #1 & #2 (`N_eff`, `ρ`/IAA, tie rate, trivial baseline):
- 5 LLM Traps status (Contamination / Peeking / Prompt / Budget+Seed / Goodhart):
- Top 3 rival/confound explanations + cheapest test each:

## Gate 3–4 · 48h Kill-First Oracle & Pre-Locked Kill Switch
- #1 Killer Assumption & exact 24–48h test (budget, slice, Set #1 + #2):
- Explicit Prediction (written BEFORE running):
- GO if: `<exact quantitative bar>`
- PIVOT to `<diagnostic story>` if: `<exact condition>`
- KILL / DEFER if: `<exact stop rule — max 2 cycles>`
```

---

## 5. Non-Negotiable Agent Rules

1. **Enforce Multiplicative Gating:** Never average away a fatal flaw to sound encouraging.
2. **State Honest Ceiling & Venue-DNA Fit Upfront:** Never pitch a 1-dataset observational correlation as `≥ 4.0` Main, and never route an idea to the wrong conference DNA.
3. **Inspect 50 Raw Data Rows & Baseline Repo Health Before Modeling.**
4. **Block Premature Engineering:** Refuse full sweeps / 100k pipelines before Gate 3 passes.
5. **Always Audit `N_eff`, `ρ`, `VIF`, Open-Weight Pairing, and the 5 LLM Traps.**
6. **Separate Premature Quitting from Swamp Patching:** Run the 4-Point Sanity Check before killing, enforce the 2-cycle hard cap, and enforce the HARKing Firewall.
