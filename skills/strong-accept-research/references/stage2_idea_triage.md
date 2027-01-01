# Stage 2 · Research Idea Triage & De-Risking Playbook (v2.2)

Reference playbook for `strong-accept-research/SKILL.md`. Also load [archetypes_and_traps.md](./archetypes_and_traps.md) during Gates 0–5, and [case_study_and_sources.md](./case_study_and_sources.md) when calibrating score ceilings.

---

## 0. Hard-Floor Gating & Adversarial Separation Law (Anti-Optimism Bias — `SoundnessBench`)

> **1. NO WEIGHTED AVERAGING:** Frontier LLMs suffer severe *optimism bias* when judging research ideas—letting high "interestingness" hide a fatal flaw. A single `HARD-FAIL` on any critical gate (`Ceiling mismatch`, `Who-Cares fail`, `Wrong Venue-DNA`, `Scooped / Graveyard`, `Scale-obsolete`, `Broken Baseline/Data`, `Contaminated / Unidentifiable`, `Oracle failed`, or `Impossible deadline/GPU budget`) forces the overall verdict to **`KILL`**, **`PIVOT`**, or **`DEFER`**.
>
> **2. ADVERSARIAL FRESH-CONTEXT & STEELMAN REJECT FIRST:** Never grade ideas you just brainstormed in the same chat without adversarial reset—prefer a **fresh session or cross-model critique** (e.g., Claude generates → Codex/Gemini attacks). Before recommending `GO`, you **MUST write the strongest 3-bullet REJECT review FIRST** and show concrete evidence that defeats each bullet.

---

## 1. End-to-End 7-Gate Triage Flow (`Gate 0 → Gate 5`)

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
│  • Bug? Fix once (max 2 cycles)  │  │  • Advance to Stage 3 Execution    │
│  • Premise fail? PIVOT or KILL   │  │  • PREREG.md + Advisor Sync + Lock │
└──────────────────────────────────┘  └────────────────────────────────────┘
```

---

## 2. Gate-by-Gate Procedure

### Gate 0 — Heilmeier, Score-4 Ceiling, Venue-DNA, Bitter Lesson & Runway (15 min)
Answer brutally without jargon:
1. **Plain objective & *Why now?*:** 1–2 plain sentences + the concrete *new lever* making success plausible now.
2. **Problem-First vs. Solution-First Check:** Flag *"Apply [trendy tool X] to [domain Y]"* (*Shiny Object Syndrome*); require proof of why a dead-simple baseline fails.
3. **Venue-DNA Match** (details in [archetypes_and_traps.md](./archetypes_and_traps.md)): Does the idea's evidence style fit **ACL/EMNLP** (language grounding, human eval, multi-dataset error analysis), **NeurIPS** (first-principles math/algorithm, fresh 3–6m baselines), or **ICLR** (representation/scaling mechanics, cross-architecture generalization)? Wrong venue = silent rejection even for good work!
4. **Bitter Lesson / Scale-Resilience & Compute-Mismatch Check:** Survives `10×` stronger base models? Fits `1–8` academic GPUs without fighting Big Tech on raw pretraining scale?
5. **Who-Cares / Zero-Citation Filter (3-Actor Adoption Check):** Name **≥ 3 real recent papers, open-source libraries, or production pipelines** whose method/evaluation would *actually change* if your result holds. Technically spotless work that changes nobody's behavior is still **clean toy garbage → `KILL`**.
6. **Best-Case Score Ceiling:** Assume every experiment works cleanly. State honest ceiling (`≥ 4.0 Main` vs `3.0–3.5 Findings/Short`). If ceiling < target → **upgrade the lever or `KILL` before coding**.
7. **Deadline & Compute Runway Fit:** Include 30% debugging/writing buffer. If runway < minimal rigor → **`DEFER`** to next cycle.

### Gate 0.5 — 90-Day Prior-Art, Scoop-Risk & Green Pastures Timing (30–60 min)
- Search **arXiv (last 90 days)**, **GitHub**, and recent **ACL / EMNLP / NeurIPS / ICLR** proceedings with both your terms and rival terminology.
- Rate **Timing** (*Devi Parikh*): `Too Early` (no clean eval/tooling) vs `Green Pasture` (new open model/tool unlocked a fresh playground in last 3–9m) vs `Crowded Graveyard` (500 papers/mo, reviewer fatigue).
- Invoke `competitive-gap-research` whenever claiming *"first / novel / unique"*.

### Gate 1 — Archetype Routing & Win-Win ("Either-Way") Reframing (30 min)
1. **Classify Paper Archetype** (exact kill-tests in [archetypes_and_traps.md](./archetypes_and_traps.md)): `Method` · `Empirical/Audit` · `Benchmark/Dataset` · `Theory/Scaling` · `Systems/Efficiency`.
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
4. **5 Modern LLM/NLP Evaluation Traps** (details in [archetypes_and_traps.md](./archetypes_and_traps.md)): *Data Contamination*, *Sequential Overfitting / Test-Set Peeking*, *Prompt Sensitivity (`≥ 3` templates)*, *Matched HPO Budget & Multi-Seed Variance*, and *Goodhart's Law / Proxy Drift*.
5. **Strong Inference (John Platt):** Pre-list **≥ 3 rival/confound explanations** + cheapest falsification test for each.

### Gate 3 — Steinhardt Kill-First Oracle Experiment (24–48h Max, Minimal Compute)
- **Predict Before You Run (*Devi Parikh / Chris Olah*):** Write down your expected numbers *before* executing Gate 3; log violent prediction surprises in `RESEARCH_JOURNAL.md`.
- **Anti-Easiest-First Rule:** Attack the **#1 Killer Assumption (`max P(fail) × Cost_if_wrong`) FIRST** — zero full pipelines or 15-model sweeps yet!
- Run the **Archetype-Specific Oracle / Toy Test (`50–200` samples, `≤ 48h`)** + **matched dead-simple baseline** + **minimal early slice on Dataset #2 on Day 2**.

### Gate 4 — Kill Switch, Anti-Premature-Quit Check & Swamp Firewall
Lock `GO / PIVOT / KILL` rules *before* Gate 3 runs:
1. **Run the 4-Point Anti-Premature-Quit Check first** (see [archetypes_and_traps.md](./archetypes_and_traps.md)): ① Overfit 1 tiny batch cleanly? ② Raw I/O & tokenization bug-free? ③ Mathematically guaranteed synthetic/Oracle case passes? ④ Baseline reproduces published number?
2. **Route by Diagnosis (Hard Cap: Max 2 Fix Cycles):**
   - **Bug / Tuning Issue** (①–④ failed) → Fix once, re-run Gate 3 slice (max 2 cycles).
   - **Premise Failure — Salvageable Pivot** (①–④ passed, signal failed/reversed, sharp mechanistic *why* found) → **PIVOT once** to a Diagnostic / Audit / Boundary paper.
   - **Premise Failure — Swamp** (Oracle failed, gain `< MDE`, fails Schulman Complexity-to-Gain, or needs `≥ 3` post-hoc caveats) → **`KILL` immediately** and shift to the next portfolio micro-bet.

### Gate 5 — Portfolio ROI Selection & Hand Off to Stage 3
When comparing 2–3 surviving micro-bets after Gate 3, pick the **1 highest-ROI winner** using:
- **Expected Value per GPU-Week:** `(Score_Ceiling × P_success) / GPU_Weeks`
- **Downside Reusable-Asset Floor (Always Win):** Even in the worst case (paper rejected), verify the winning bet leaves behind a **reusable asset** (clean GitHub benchmark/tool, strong codebase, advisor alignment, or direct 6-week upgrade path to next venue).
- Once the single winner is locked, immediately proceed to **Stage 3** ([stage3_pilot_to_paper.md](./stage3_pilot_to_paper.md)) (including the mandatory **1-Page Advisor Sync** right after Oracle PASS before burning full Phase 2 GPU!).

---

## 3. Required Deliverable (`RESEARCH_TRIAGE.md`)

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
