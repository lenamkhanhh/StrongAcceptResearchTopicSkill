---
name: research-pilot-to-paper
description: >-
  Execute an approved ML/AI/NLP research idea end-to-end from 48h Oracle pilot to
  submission-ready paper, rebuttal, & anonymous supplement without falling into
  patching swamps, baseline-repro hell, silent evaluation bugs, data leakage,
  HARKing, or number drift. Enforces PREREG.md, 50-sample raw data eye-checks,
  Predict-Before-Run logging, eval.py SHA-256 Anti-Silent-Cheat Lock, 4-Point
  Sanity Checks, 3-5 day baseline repro time-box + dual reporting, 1-Page Advisor
  Sync before Phase 2 GPU burn, mid-project scoop survival protocol, matched-budget
  multi-seed runs, single-variable ablations with VIF, automated NUMBERS.json,
  Figure-1 clarity, fresh-context 3-reviewer mock panels, constructive revision
  rebuttals, 2026 AI-disclosure checks, and 0-hit anonymity audits before FREEZE.
  Use whenever moving from triage into implementation, "chạy pilot 48h", "chạy oracle test",
  "khóa prereg", "chạy bench chuẩn", "chạy ablation 1 biến", "khóa numbers.json",
  "bị scoop giữa chừng", "viết rebuttal", "audit ẩn danh", "đóng băng paper", or
  "từ ý tưởng sang paper". Shared skill for Claude Code, Codex, and Antigravity.
---

# Research Pilot-to-Paper Execution Playbook (v1.2 · Stage 3 of 3)

Tool-agnostic Agent Skill for **Claude Code**, **Codex**, and **Antigravity (Gemini)**.

**3-Skill E2E Research Pipeline:**
1. **`research-idea-generation`** — Generate 5–8 grounded, diverse candidates → `IDEAS_POOL.md` (pick 2–3 micro-bets)
2. **`research-idea-triage`** — Filter with 7 Hard-Floor Gates + design 48h Oracle → `RESEARCH_TRIAGE.md`
3. **`research-pilot-to-paper` (THIS SKILL)** — Execute Oracle → PREREG → Full Bench → Scoop/Rebuttal Shield → `NUMBERS.json` → Freeze

**Companion Reference:** Read [execution_templates.md](./references/execution_templates.md) for copy-ready `PREREG.md`, `NUMBERS.json` schema, `STATUS_LIVE.md` (with Predict-Before-Run), 1-Page Advisor Sync Brief, Mid-Project Scoop Survival Audit, Constructive Rebuttal Template, and Pre-Freeze Anonymity & AI-Policy Checklist.

**Companion Skills:** `ml-best-practices` (Phases 1–3) · `ml-paper-writing` & `research-slides` (Phases 4–5).

---

## 0. End-to-End 6-Phase Execution Flow (`Phase 0 → Phase 5`)

```text
[RESEARCH_TRIAGE.md = GO / CONDITIONAL GO]
    │
    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ PHASE 0 · Pre-Flight Lock, 50-Sample Eye-Check & Eval-Integrity Lock     │
│  • Inspect 50 raw samples by eye + vault untouched held-out test split   │
│  • Lock `PREREG.md`, `STATUS_LIVE.md`, & SHA-256 hash of `eval.py`!      │
│  • Time-box third-party baseline repo reproduction to MAX 3–5 days       │
└───────────────────────────────┬──────────────────────────────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ PHASE 1 · 48h Kill-First Oracle, Anti-Silent-Cheat & 1-Page Advisor Sync │
│  • Run 4-Point Sanity + assert 0% silent drops / no mock / train-only fit│
│  • Execute 50–200 sample Oracle + simple baseline + Dataset #2 slice     │
│  • Gate 4 Decision: GO | FIX-ONCE (max 2) | PIVOT | KILL → Advisor Sync! │
└───────────────────────────────┬──────────────────────────────────────────┘
                                │ ONLY IF PHASE 1 = GO + ADVISOR ALIGNED
                                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ PHASE 2 · Controlled Full Benchmark (+ Mid-Project Scoop Shield)         │
│  • Matched HPO/prompt budget (Dodge 2019); ≥ 3 seeds / ≥ 3 prompts       │
│  • Always pair closed API with ≥ 1 open-weight model; log SHA + cost     │
│  • If scooped midway → run 3-Axis Scoop Survival Protocol (DO NOT panic!)│
└───────────────────────────────┬──────────────────────────────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ PHASE 3 · Single-Variable Ablations ("Tắt/Mở") & Confound Stress-Tests   │
│  • Toggle ONE switch x_k at a time; report VIF (< 5 vs ≥ 5)              │
│  • Run placebo/null, LOO, & 30–50 Goodhart spot-check by eye             │
│  • HARKing Firewall: tag any post-PREREG discovery as [POST-HOC]         │
└───────────────────────────────┬──────────────────────────────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ PHASE 4 · `NUMBERS.json` Sync & Borderline → Strong Accept Narrative     │
│  • Auto-generate `NUMBERS.json` from raw results (ZERO manual typing!)   │
│  • Build 1 unforgettable Figure 1 + 1-sentence takeaway; proofs→Appendix │
└───────────────────────────────┬──────────────────────────────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ PHASE 5 · 3-Reviewer Panel, 0-Hit Anonymity, AI Policy, FREEZE & Rebuttal│
│  • 3-persona mock review → exact page limit, 0 fake refs, 0 identity hits│
│  • Verify venue AI-disclosure & licenses → FREEZE → Revision Rebuttal    │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 1. Phase-by-Phase Execution Runbook

### Phase 0 — Pre-Flight Lock, 50-Sample Eye-Check & Workspace Hygiene
**Prerequisite:** Completed `RESEARCH_TRIAGE.md` (`GO` or `CONDITIONAL GO`). Never code blind!
1. **50-Sample Raw Data Eye-Check (*Karpathy / LessWrong*):** Before writing modeling code, inspect `50` raw items of Dataset #1 (and #2) by eye to catch broken labels, truncation, boilerplate, or language artifacts.
2. **Lock `PREREG.md` & Test-Set Vault:** Lock Dataset #1 & #2, metrics, controls, `N_eff` unit, Holm/FDR rules, and exact Phase 1 `GO/PIVOT/KILL` thresholds. Freeze the held-out `test` split (iterate on `dev` ONLY!).
3. **Predict-Before-Run Ledger (`STATUS_LIVE.md`) & Eval-Integrity Lock (Anti-Silent-Cheat):**
   - Keep `data/`, `src/`, `runs/`, `results/`, `paper/` strictly separated. Record **Prediction BEFORE running** vs **Actual** for every run (log violent surprises to `RESEARCH_JOURNAL.md`).
   - **Lock `eval.py` SHA-256 hash BEFORE Phase 1** so coding agents cannot accidentally drift evaluation logic mid-project; assert explicit `drop_rate` logging (`0%` silent skips/NaNs/timeouts), strictly ban mock/dummy/cached fallback on error, and verify all scalers/vectorizers (`TF-IDF`, `z-score`) fit on `train`/`dev` ONLY.

### Phase 1 — 48h Kill-First Oracle, 4-Point Sanity & Baseline Time-Box
Do **NOT** launch full sweeps yet.
1. **4-Point Anti-Premature-Quit Sanity Harness FIRST:**
   - ① *Overfit 1 batch* (`8–16` samples → near-zero loss / exact expected scores),
   - ② *Inspect 5 raw I/O traces* (prompt, tokens, raw output, parsed metric),
   - ③ *Synthetic guaranteed-signal check* (inject known artificial signal → verify detection),
   - ④ *Baseline reproduction* — **Time-Box Rule (`r/MachineLearning`):** spend **at most 3–5 days** reproducing a third-party baseline repo. If official code faithfully run still trails published claims by `2–4%`, **stop debugging** → **Dual-Report transparently** (*published claimed number* + *our faithfully reproduced number* with a neutral footnote) OR swap to a clean community standard (`TRL`/`vLLM`/`lm-eval-harness`).
2. **Execute 48h Oracle Slice:** Run `50–200` stratified items across **BOTH Dataset #1 and Dataset #2** against the matched simple baseline + inspect `30` outputs by eye.
3. **Enforce Phase 1 Decision Gate + 1-Page Advisor Sync (BEFORE Full GPU Burn):**
   - **PASS →** send a crisp **1-Page Advisor Sync** (`RESEARCH_TRIAGE.md` + 48h Oracle numbers + Phase 2 plan, template in [execution_templates.md](./references/execution_templates.md)) to lock advisor/co-author alignment *before* spending Phase 2 weeks/GPU!
   - **FAIL due to Bug (①–④ failed) →** fix cleanly (**Hard Cap: max 2 fix cycles!**).
   - **FAIL with ①–④ passing →** confirmed **Premise Failure** → **`PIVOT`** once (update `PREREG.md` for sharp diagnostic story) or **`KILL`** (log in `RESEARCH_JOURNAL.md` and switch to your next portfolio micro-bet—zero Cycle 3–8 swamp patching!).

### Phase 2 — Controlled Full Benchmark & Mid-Project Scoop Survival Protocol
1. **Equal-Budget Rule (*Dodge 2019; Bouthillier 2021*):** Match HPO/prompt tuning budgets identically across baseline and proposed method.
2. **Variance & Open-Weight Pairing:** Minimum `≥ 3` random seeds (training) and/or `≥ 3` prompt paraphrases (LLM evals); cluster bootstrap at true `N_eff` (`≥ 5,000` draws for Holm across `≥ 20` cells). Always include **≥ 1 open-weight model** alongside any closed API.
3. **Mid-Project Scoop Survival Protocol (`r/MachineLearning` / HN):** If a competitor posts a similar arXiv paper midway through Phase 2, **DO NOT panic-kill**:
   - Getting scooped validates problem value. Within 24h, run the **3-Axis Differentiation Audit** (template in [execution_templates.md](./references/execution_templates.md)):
     - *(a) Blind spots:* datasets, controls, failure regimes, or confounds they missed,
     - *(b) Simplicity / Efficiency:* cleaner mechanism, lower compute, better wall-clock,
     - *(c) Contemporaneous Confirmation + Extension:* cite transparently as concurrent work (ACL/NeurIPS/ICLR treat preprints within ~2–3 months of deadline as contemporaneous) and highlight your orthogonal insight.

### Phase 3 — Single-Variable Ablations ("Tắt / Mở") & Confound Stress-Tests
1. **One Switch at a Time (`y = α + βc + γ_k x_k + ε`):** Toggle each control/component `x_k` individually and compute **`VIF = 1/(1 − R_j²)`** (`VIF ≥ 5` → explicitly restrict regression readout to sign-only!).
2. **Mandatory Stress-Tests:** Placebo/null control (`≈ 0`), Leave-One-Group-Out (`LOO`), and `30–50` Goodhart output spot-check by eye.
3. **HARKing Firewall:** Tag every post-PREREG discovery strictly as `[POST-HOC / EXPLORATORY]` in `STATUS_LIVE.md`, `NUMBERS.json`, and the manuscript.

### Phase 4 — Single Source of Truth (`NUMBERS.json`) & Borderline → Strong Accept Narrative
1. **Automated `NUMBERS.json` Sync:** Emit `NUMBERS.json` programmatically from `results/` (`confirmatory` vs `post_hoc` blocks) and run an automated checker ensuring every table & prose number in `paper/main.tex` matches `NUMBERS.json`.
2. **Presentation = 50% of Crossing Borderline → Strong Accept (`r/ResearchML`):**
   - Design **1 unforgettable Figure 1** (understandable in 10 seconds without reading the text) + **1 crisp 1-sentence takeaway** in Abstract & Intro.
   - Keep main text crisp, accessible, and free of *mathiness*; push dense proofs and auxiliary tables to the Appendix.
   - Invoke `ml-paper-writing` + `research-slides` reading directly from `NUMBERS.json`.

### Phase 5 — 3-Reviewer Panel, 0-Hit Anonymity, AI Policy, FREEZE & Constructive Rebuttal
1. **Adversarial 3-Persona Mock Review (Fresh Context / Cross-Model):** Run in a **fresh session or different model family** (never let the drafting chat self-approve!) simulating *R1 (Methodology/Stats Skeptic)*, *R2 (Novelty/Domain Critic)*, and *R3 (Clarity/Ethics/Scope Auditor)* independently. Fix concrete must-fix gaps only—no speculative last-minute sweeps.
2. **Pre-Freeze Desk-Reject Shield (checklist in [execution_templates.md](./references/execution_templates.md)):**
   - Exact page budget (`4.00` Short / `8.00` Long) + mandatory Limitations & Ethics sections,
   - `0` hallucinated/mangled BibTeX citations,
   - **`0` Identity Hits** across `main.pdf` (text + PDF metadata), code, logs, and English-only supplement archive,
   - **2026 Venue AI-Disclosure & License Audit:** Follow the target venue's exact AI-assistance disclosure policy, formatting guardrails, and dataset licenses/IRB requirements.
3. **FREEZE & Constructive Rebuttal Protocol ("Revision, NOT Debate" — OpenReview):**
   - Never write defensive rebuttals (*"Reviewer X misread Section 3"*).
   - Follow the 4-step winning response: **Thank → Acknowledge limitation honestly → Provide exact new number/ablation/clarification → Quote the exact updated text added to the PDF**.
   - Apply the Post-Review Decision Playbook (*Commit / Withdraw-before-lock / Upgrade to Long Paper*).

---

## 2. Non-Negotiable Execution Rules

1. **No `PREREG.md` + 50-Sample Eye-Check → No Full Runs.**
2. **Write Quantitative Prediction BEFORE Every Run** (log violent surprises in `RESEARCH_JOURNAL.md`).
3. **Time-Box Baseline Reproduction to `3–5` Days Max** (dual-report transparently if official code underperforms).
4. **Anti-Silent-Cheat Lock:** Freeze `eval.py` hash before Phase 1, log `drop_rate` explicitly, ban mock fallbacks, and fit scalers on `train`/`dev` ONLY.
5. **1-Page Advisor Sync After Oracle PASS:** Align advisor/co-author before burning full Phase 2 GPU.
6. **Zero Test-Set Peeking & Max 2 Fix Cycles After Phase 1 Failure.**
7. **One Switch per Ablation + Always Report `VIF` + Single Source of Truth (`NUMBERS.json`).**
8. **Zero Identity Hits, Zero Fake Citations, & Full Venue AI-Disclosure Compliance Before Submission.**
