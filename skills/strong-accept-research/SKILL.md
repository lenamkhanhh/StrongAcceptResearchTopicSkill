---
name: strong-accept-research
description: >-
  End-to-end 3-stage ML/AI/NLP research playbook (Generate -> Triage -> Pilot-to-Paper)
  for academic & low-compute teams (1-8 GPUs) targeting Strong Accept (>= 4.0 Main) at
  ACL, EMNLP, NeurIPS, and ICLR. Prevents LLM "bridge slop", diversity collapse,
  observational swamps, broken baselines, silent evaluation bugs, data leakage, HARKing,
  and number drift. Covers 5 partitioned ideation engines, Green Pastures timing,
  Venue-DNA matching, 2-3 micro-bet portfolios, adversarial fresh-context & Steelman
  REJECT reviews, multiplicative hard-floor gates, Who-Cares 3-actor checks, Bitter
  Lesson, 90-day scoop scans, 5 paper archetypes, Win-Win reframing, 50-sample raw data
  eye-checks, N_eff/rho/VIF/MDE, 5 LLM evaluation traps, 48h kill-first Oracle tests,
  Portfolio ROI & downside reusable-asset floor, PREREG.md, eval.py SHA-256 Anti-Silent-Cheat
  Lock, 3-5d baseline repro cap + dual reporting, 1-Page Advisor Sync, mid-project scoop
  survival, single-switch ablations, automated NUMBERS.json, Figure-1 clarity, 3-reviewer
  mock panels, constructive revision rebuttals, 2026 AI-disclosure, and 0-hit anonymity
  audits before FREEZE.
  Use whenever the user asks to brainstorm, filter, validate, pilot, execute, audit, or
  submit an ML/AI/NLP paper, "sinh ý tưởng", "tìm đề tài paper", "lọc đề tài",
  "đề tài này có ổn không", "check cửa accept >= 4", "tránh bench chắp vá",
  "nên pivot hay kill", "chạy pilot 48h", "khóa prereg", "chạy ablation 1 biến",
  "khóa numbers.json", "bị scoop giữa chừng", "viết rebuttal", "audit ẩn danh",
  "đóng băng paper", or "làm paper từ đầu đến cuối".
  Unified skill for Claude Code, Codex, and Antigravity.
---

# Strong Accept Research Playbook (v3.0 · Unified E2E Pipeline)

Single unified, tool-agnostic Agent Skill for **Claude Code**, **Codex**, and **Antigravity (Gemini)**.

> **Progressive Disclosure Rule:** Do **NOT** load every reference file at once. Detect the user's current stage from the **Stage Router** below and read **only** that stage's playbook + companion reference on demand.

---

## 0. Stage Router (Read Only What You Need)

| User's Current Situation | Stage to Run | Reference Files to Load Now | Primary Deliverable |
|---|---|---|---|
| Needs topics / gap scan / low-GPU ideas / brainstorming | **Stage 1 · Idea Generation** | [stage1_idea_generation.md](./references/stage1_idea_generation.md) + [landscape_2026_2027_and_engines.md](./references/landscape_2026_2027_and_engines.md) | `IDEAS_POOL.md` (2–3 micro-bets) |
| Has 1–3 candidate ideas; wants to filter, audit ceiling (`≥ 4.0`), check scoop/traps, design 48h Oracle, or decide `PIVOT`/`KILL` | **Stage 2 · Idea Triage** | [stage2_idea_triage.md](./references/stage2_idea_triage.md) + [archetypes_and_traps.md](./references/archetypes_and_traps.md) *(+ [case_study_and_sources.md](./references/case_study_and_sources.md) for ceiling calibration)* | `RESEARCH_TRIAGE.md` (`GO`/`PIVOT`/`KILL`) |
| Idea passed triage; moving to `PREREG.md`, 48h Oracle, full benchmark, scoop defense, ablations, `NUMBERS.json`, rebuttal, or `FREEZE` | **Stage 3 · Pilot-to-Paper** | [stage3_pilot_to_paper.md](./references/stage3_pilot_to_paper.md) + [execution_templates.md](./references/execution_templates.md) | `PREREG.md` → `NUMBERS.json` → `FREEZE` |
| Wants full E2E plan from zero | **Run Stages 1 → 2 → 3 strictly in order** | Start with **Stage 1**; pause for **Human-in-the-Loop + Fresh-Context/Cross-Model Handoff** before Stage 2! | `IDEAS_POOL.md` → `RESEARCH_TRIAGE.md` → `FREEZE` |

**Optional Companion Skills (if installed):** `competitive-gap-research` (Stage 2 Gate 0.5 deep prior-art matrix) · `ml-best-practices` (Stage 3 Phases 1–3) · `ml-paper-writing` & `research-slides` (Stage 3 Phases 4–5).

---

## 1. End-to-End 3-Stage Architecture

```text
STAGE 1 · GROUNDED IDEA GENERATION (No blank-page bridge slop!)
  • Lock Venue-DNA (ACL/EMNLP vs NeurIPS vs ICLR), GPU budget & Green Pastures timing
  • Grounding Harvest FIRST: 30–50 failure cases OR 10–20 paper limitations OR RESEARCH_JOURNAL.md
  • Run 5 Partitioned Engines independently (E1–E5) → prevent LLM Diversity Collapse
  • Output: IDEAS_POOL.md → pick a Portfolio of 2–3 diverse micro-bets
        │
        ▼   ⚠️ MANDATORY HANDOFF: Open a FRESH CHAT (or different model family!)
STAGE 2 · ADVERSARIAL 7-GATE TRIAGE (Hard-Floor Multiplicative Gating!)
  • Write Steelman 3-Bullet REJECT Review FIRST before ever recommending GO
  • Gate 0: Heilmeier, Who-Cares (≥3 real papers/libs), Ceiling, Venue-DNA, Bitter Lesson, Runway
  • Gate 0.5: 90-day arXiv/GitHub scoop scan + Green Pastures timing
  • Gate 1: 1 of 5 Paper Archetypes + Win-Win 2-Title Reframing (Positive + Negative/Diagnostic)
  • Gate 2: 50-sample RAW data eye-check + Baseline-Repo/Open-Weight audit + N_eff/ρ/VIF + 5 LLM Traps
  • Gate 3: Steinhardt 48h Kill-First Oracle (Predict-Before-Run + Set #1 & #2 + simple baseline)
  • Gate 4–5: 4-Point Anti-Quit Check (max 2 fix cycles) → ROI & Reusable-Asset Floor → 1 Winner
        │
        ▼   ONLY FOR THE 1 WINNING BET
STAGE 3 · PILOT-TO-PAPER EXECUTION (Phase 0 → Phase 5 FREEZE)
  • Phase 0: Lock PREREG.md + Vaulted Test Split + eval.py SHA-256 Anti-Silent-Cheat Lock
  • Phase 1: 4-Point Sanity + 3–5d Baseline Repro Cap + 48h Oracle → 1-Page Advisor Sync!
  • Phase 2: Matched-Budget Multi-Seed/Prompt Bench + Open-Weight Pairing + Mid-Project Scoop Shield
  • Phase 3: Single-Switch Ablations (VIF < 5) + Placebo/LOO/Goodhart + HARKing Firewall
  • Phase 4: Automated NUMBERS.json (0 manual typing) + 1 Unforgettable Figure 1 + 1-Sentence Takeaway
  • Phase 5: Fresh-Context 3-Reviewer Panel + 0-Hit Anonymity + 2026 AI Policy + Revision Rebuttal → FREEZE
```

---

## 2. The 10 Non-Negotiable Laws (Enforced Across All 3 Stages)

1. **No Blank-Page "Bridge Slop" (*Si et al. 2025*; *Chen et al. ACL 2026*):** Every idea must come from real failure logs, paper limitations/contradictions, or `RESEARCH_JOURNAL.md` surprises, generated across **5 partitioned engines** without premature consensus.
2. **Portfolio Over Tunnel Vision (*Kyunghyun Cho*):** Never bet all-in on 1 unproven hypothesis. Run **2–3 orthogonal 48h micro-bets**, then fund ONLY the highest-ROI winner `(Score_Ceiling × P_success) / GPU_Weeks` with a **Downside Reusable-Asset Floor**.
3. **Hard-Floor Multiplicative Gating (`SoundnessBench`):** Never average away a fatal flaw (`Ceiling mismatch`, `Who-Cares fail`, `Wrong Venue-DNA`, `Scooped/Graveyard`, `Scale-obsolete`, `Broken Baseline/Data`, `Unidentifiable`, `Oracle failed`, `Impossible runway`). One `HARD-FAIL` = `KILL` / `PIVOT` / `DEFER`.
4. **Adversarial Fresh-Context & Steelman REJECT First:** Never grade or review work in the same chat that generated it without adversarial reset (prefer a fresh chat or different model family). Always write the strongest 3-bullet `REJECT` review FIRST.
5. **Touch Raw Reality Before Modeling:** Inspect **50 raw data samples by eye**, audit official baseline repos before committing, and pair any closed API with **≥ 1 open-weight model**.
6. **48h Kill-First Oracle & Predict-Before-Run (*Steinhardt*; *Parikh*):** Write expected numbers *before* every run; test the #1 Killer Assumption on `50–200` items across **Dataset #1 AND #2** before building full pipelines. Log violent surprises to `RESEARCH_JOURNAL.md`.
7. **Anti-Silent-Cheat Lock:** Freeze `eval.py` SHA-256 hash before Phase 1, log `drop_rate` explicitly (`0%` silent drops/timeouts), ban mock/dummy fallbacks, and fit all scalers/vectorizers on `train`/`dev` ONLY.
8. **1-Page Advisor Sync + 3–5d Baseline Repro Cap + Max 2 Fix Cycles:** Align advisor/co-author right after Oracle PASS *before* Phase 2 GPU burn. Time-box third-party baseline reproduction to `3–5` days (dual-report transparently if official code trails). Run the 4-Point Anti-Premature-Quit Check before killing; cap bug-fix loops at **2 cycles**.
9. **Single-Switch Ablations, `VIF`, & HARKing Firewall:** Toggle one variable at a time, report `VIF` (`≥ 5` = sign-only), vault held-out `test` (zero peeking), and label every post-`PREREG` discovery strictly `[POST-HOC]`.
10. **Automated `NUMBERS.json`, Figure-1 Clarity, & 0-Hit Anonymity:** Emit `NUMBERS.json` programmatically (`0` manual mismatches), craft 1 unforgettable Figure 1, verify `0` fake citations, `0` identity hits (PDF text + metadata + code + English-only supplement), and full 2026 venue AI-disclosure compliance before tagging `FREEZE`.
