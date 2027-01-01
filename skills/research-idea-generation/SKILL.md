---
name: research-idea-generation
description: >-
  Generate grounded, non-homogenized, high-ceiling ML/AI/NLP research ideas tailored
  to academic/low-compute labs (1-8 GPUs) in the 2026-2027 landscape. Prevents LLM
  "bridge slop", diversity collapse (Chen et al. ACL 2026), directional stagnation,
  and the Ideation-Execution Gap (Si et al. Stanford 2025) by mining real failure
  modes, prediction surprises (`RESEARCH_JOURNAL.md`), and paper limitations across
  5 partitioned ideation engines, filtering by Green Pastures timing and Venue-DNA,
  and launching a 2-3 micro-bet portfolio (`IDEAS_POOL.md`) into `research-idea-triage`.
  Use whenever the user asks to brainstorm or find paper topics, "sinh ý tưởng",
  "tìm đề tài paper", "nghĩ đề tài nghiên cứu", "đề tài ít GPU", "chọn hướng nghiên cứu",
  "tìm gap nghiên cứu", or before running `research-idea-triage`.
  Shared skill for Claude Code, Codex, and Antigravity.
---

# Research Idea Generation Playbook (v1.2 · Stage 1 of 3)

Tool-agnostic Agent Skill for **Claude Code**, **Codex**, and **Antigravity (Gemini)**.

**3-Skill E2E Research Pipeline:**
1. **`research-idea-generation` (THIS SKILL)** — Generate 5–8 grounded, diverse candidates → `IDEAS_POOL.md` (pick 2–3 micro-bets)
2. **`research-idea-triage`** — Filter with 7 Hard-Floor Gates + Venue-DNA + 50-sample data check + 48h Oracle → `RESEARCH_TRIAGE.md`
3. **`research-pilot-to-paper`** — Execute 48h Oracle → PREREG → Full Bench → Scoop/Rebuttal Shield → `NUMBERS.json` → Freeze

**Companion Reference:** Read [landscape_2026_2027_and_engines.md](./references/landscape_2026_2027_and_engines.md) for the 6 High-Yield Low-Compute (`1–8 GPU`) zones, Green Pastures timing filter, `RESEARCH_JOURNAL.md` template, Limitations-Mining queries, and 2025–2026 empirical ideation literature.

---

## 0. Four Empirical Laws of High-Yield Ideation (Read Before Generating)

1. **Defeat the Ideation–Execution Gap (*Si et al., Stanford 2025*):** Raw LLM ideas look novel on paper (`p < 0.05`) but **drop below human ideas after 100h of execution** because they are ungrounded word combinations (*"Apply Buzzword A to Task B"* — **Bridge Slop**). **Rule:** Every candidate MUST be anchored in a *real failure log*, a *violent prediction surprise*, or a *verified limitation/contradiction* in recent papers—never blank-page brainstorming.
2. **Defeat Diversity Collapse (*Chen et al., ACL 2026*; *Liu et al., 2026*):** Prompting *"give me 10 novel ideas"* or letting multiple LLM agents chat to consensus (*structural coupling*) collapses output into the exact same orthodox themes everyone else gets. **Rule:** Generate candidates **independently across 5 partitioned engines**; forbid premature agent consensus.
3. **Never Bet All-In on 1 Unproven Idea (*Kyunghyun Cho*; `r/MachineLearning`):** **80–90% of research hypotheses fail.** Going all-in on 1 idea before a deadline creates panic-patching when Gate 3 kills it. **Rule:** Run a **Portfolio of 2–3 parallel 48h micro-bets** in Week 1, then commit full GPU ONLY to the clear Gate 3 winner.
4. **Human Curation Beats Autonomous LLM Self-Critique:** LLMs suffer optimism bias (*SoundnessBench*). Generate diverse grounded seeds here, then **always** hand off the top 2–3 bets to `research-idea-triage` + human judgment.

---

## 1. End-to-End 5-Step Ideation Flow

```text
[Domain / Venue-DNA / Compute / Deadline Constraints]
    │
    ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ STEP 1 · Lock Constraints, Venue-DNA & Green Pastures Timing (15 min)    │
│  • Target venue DNA (ACL/EMNLP vs NeurIPS vs ICLR) & real GPU budget     │
│  • Pick 2026–2027 Low-Compute High-Impact Zone (ban Dead Zones)          │
│  • Timing check: Green Pasture (3–9m unlock) vs Too Early vs Graveyard   │
└───────────────────────────────┬──────────────────────────────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ STEP 2 · Grounding Harvest — Touch Reality FIRST (1–3 hours)             │
│  • Path A (Best): Run 1 baseline on 30–50 hard cases → Failure Log       │
│  • Path B (Lit): Mine 10–20 recent papers' Limitations + Appendix + FW   │
│  • Path C (Compounding): Pull violent surprises from RESEARCH_JOURNAL.md │
└───────────────────────────────┬──────────────────────────────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ STEP 3 · 5 Partitioned Ideation Engines (Anti-Diversity-Collapse)        │
│  • Run each engine SEPARATELY (zero premature consensus!):               │
│    E1 Failure-Mode | E2 Assumption Inversion | E3 Regime-Boundary        │
│    E4 Mechanistic Transfer/Unification       | E5 Eval / Data / Verifier │
└───────────────────────────────┬──────────────────────────────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ STEP 4 · Anti-Slop, Bitter Lesson & Timing Pre-Filter (30 min)           │
│  • Kill "Apply X to Y" bridge slop, checkpoint hacks, & Crowded Graveyard│
│  • Keep 5–8 candidates spanning ≥ 3 engines & ≥ 2 paper archetypes       │
└───────────────────────────────┬──────────────────────────────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│ STEP 5 · Write `IDEAS_POOL.md` & Launch 2–3 Micro-Bet Portfolio          │
│  • Pick top 2–3 diverse bets with user (Human-in-the-Loop)               │
│  • Pipe all 2–3 through `research-idea-triage` → fund ONLY the winner!   │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Detailed Step Execution

### Step 1 — Lock Constraints, Venue-DNA & Green Pastures Timing
Before searching or ideating, lock four parameters:
1. **Target Venue & Venue-DNA:**
   - **ACL / EMNLP:** Language/task grounding, human evaluation, multi-dataset error analysis, datasets & eval audits. *(Avoid thin prompt wrappers & language-free math.)*
   - **NeurIPS:** First-principles algorithmic/theoretical novelty, strong contemporary baselines (last 3–6 months), broad generality. *(Avoid "pipeline papers" gluing 3 existing blocks.)*
   - **ICLR:** Representation learning mechanics, architecture/scaling dynamics, latent-space probing, cross-architecture generalization. *(Avoid narrow single-dataset tricks.)*
2. **Actual Compute & Time Runway:** Exact GPUs (e.g., 1× L4 / 2× T4 / 4× A100), budget, and weeks to deadline.
3. **High-Yield Low-Compute Zone (`1–8 GPU`):** Anchor in one of the **6 High-Yield Zones** in [landscape_2026_2027_and_engines.md](./references/landscape_2026_2027_and_engines.md) (*Test-Time Compute/Search*, *RLVR/GRPO*, *Data-Centric/Subspace Tuning*, *Mechanistic/Causal Interpretability*, *Agent Reliability/Safety/Eval Audits*, *True Wall-Clock Efficiency*). Reject Dead Zones upfront.
4. **Devi Parikh's "Green Pastures" Timing Check:**
   - **Too Early (avoid for short deadlines):** No accepted eval/tooling exists yet → 6 months lost building plumbing.
   - **Green Pasture (TARGET):** A new open-weight model, verifier, dataset, or capability released in the last `3–9` months just opened a clean, testable playground.
   - **Crowded Graveyard (avoid):** 500 papers/month, reviewer fatigue, borderline hell (`3.0–3.5`).

### Step 2 — Grounding Harvest (Never Ideate From a Blank Page)
Gather raw empirical fuel from at least ONE (ideally two) of these three sources:
- **Path A — Bottom-Up Failure-Mode Mining (Gold Standard, Neel Nanda / Karpathy):** Run 1 strong open baseline on `30–50` realistic hard examples, inspect the worst 15 outputs **by eye**, and cluster recurring failures/anomalies into a **Failure Log**.
- **Path B — Literature Limitations & Contradictions Mining (`r/MachineLearning` / `ResearchAgent`):** Pull `10–20` recent papers (arXiv last 6–12 months + NeurIPS/ICLR/ACL/EMNLP). Do **NOT** stop at abstracts—extract **Limitations, Appendix error analyses, hidden implicit assumptions, and contradictions between Paper A and Paper B**.
- **Path C — Compounding `RESEARCH_JOURNAL.md` (Devi Parikh / Chris Olah):** Review logged *Prediction vs. Actual* surprises and anomalies from previous projects/pilots. When reality violently contradicts your prior prediction, you have a rare, non-homogenized seed that no generic LLM prompt will ever produce.

### Step 3 — Run 5 Partitioned Ideation Engines (Anti-Diversity-Collapse)
Generate **1–2 concrete candidates per engine independently** (never merge them into one consensus prompt):

| Engine | Core Prompt / Mental Move | Best Paper Archetype |
|---|---|---|
| **E1 · Failure-Mode Localization** | *"Baseline X systematically fails on Failure Cluster F (Step 2). What exact mechanism causes F, and what 5-line intervention fixes it?"* | Method / Diagnostic |
| **E2 · Assumption Inversion** | *"Every top paper in this niche silently assumes A. What breaks when A is violated in reality, and how do we test/fix it?"* | Empirical Audit / Method |
| **E3 · Regime-Boundary Hunting** | *"SOTA law/method M works in standard setting S. Where is its exact breakdown boundary (long context, multi-turn, small SLM, low budget, OOD)?"* | Empirical / Theory / Scaling |
| **E4 · Mechanistic Unification / Transfer** | *"Methods A and B look unrelated but share bottleneck B*. Can one clean unified mechanism (or a proven primitive from Area Z) beat both?"* | Method / Theory |
| **E5 · Eval / Data / Verifier Bottleneck** | *"Everyone optimizes metric/dataset/verifier V, but V leaks, saturates, or suffers Goodhart drift. How do we audit V and build a cleaner signal?"* | Benchmark / Audit / Systems |

### Step 4 — Anti-Slop, Bitter Lesson & Timing Pre-Filter
Drop any candidate that fails ANY check:
1. **Bridge-Slop Test:** Reads like *"Apply [Hot Technique A] to [Domain B]"* with no failure mechanism → **DROP.**
2. **Causal Lever Test (for `≥ 4.0 Main`):** Purely observational on 1 old dataset with no controlled lever → **UPGRADE lever or DROP.**
3. **Bitter Lesson Test:** Problem disappears when frontier models get `10×` stronger next quarter → **DROP.**
4. **Green Pasture & Venue-DNA Test:** Crowded Graveyard OR wrong venue DNA → **REFRAME or DROP.**
5. **48h Touch-Reality Test:** Cannot test #1 riskiest assumption in `≤ 48h` on available GPUs → **RESCOPE or DROP.**

### Step 5 — Produce `IDEAS_POOL.md` & Launch a 2–3 Micro-Bet Portfolio
Present **5–8 diverse candidates** spanning **≥ 3 engines** and **≥ 2 paper archetypes** in `IDEAS_POOL.md`. With the user (Human-in-the-Loop), select a **Portfolio of 2–3 independent bets** (never just 1!) and run **`research-idea-triage`** in a **fresh session or cross-model** (anti-confirmation bias!) — then invest full GPU ONLY in the highest-ROI winner.

---

## 3. Required Deliverable (`IDEAS_POOL.md`)

```markdown
# Grounded Research Ideas Pool — <Domain / Target Venue>
**Date:** YYYY-MM-DD | **Runway:** <GPU & Weeks> | **Target:** <Venue & DNA> (<Main ≥4.0 / Short>)

## Grounding Harvest Summary (Step 2)
- Failure Modes / Anomalies / Journal Surprises Observed:
  1. `<Concrete failure, prediction surprise, or paper limitation + source>`
- Hidden Implicit Assumptions & Contradictions Found:
  1. ...

## Candidate Ideas Matrix (5–8 Diverse Seeds)
| ID | Engine | Archetype | Timing (`Green/Early/Crowded`) | Venue-DNA Fit | Short Title | Causal Lever | Compute Fit | #1 Riskiest Assumption |
|---|---|---|---|---|---|---|---|---|
| I1 | E1 | Method | Green | ACL/ICLR | ... | ... | 2×L4 / 1w | ... |

## Detailed Candidate Cards (Top Candidates)
### [I1] <Title> (`Engine Ex` · `<Archetype>` · `Timing: Green Pasture`)
- **Empirical / Literature Anchor:** `<exact paper limitation, failure log, or journal surprise>`
- **Core Idea (plain language, no jargon):** `<2–3 sentences>`
- **Win-Win Sketch:** Positive = `...` | Negative/Diagnostic = `...`
- **48h Oracle Preview:** `<exact cheap test on 50–200 items>`
- **Bitter Lesson Check (10× base model):** `<why it survives>`
- **Downside Reusable Asset (if rejected):** `<codebase / eval tool / dataset / skill that still creates lasting value>`

## Next Step — Portfolio Handoff (Mandatory)
Pick **2–3 diverse micro-bets** from above → open a **fresh session (or different model)** and run **`research-idea-triage`** (7-Gate Hard-Floor Audit + Steelman Reject + ROI ranking + 48h Oracle) → invest full compute ONLY in the winning bet. Log any dropped bets & surprises in `RESEARCH_JOURNAL.md`.
```

---

## 4. Non-Negotiable Rules

1. **Never generate ideas from a blank page.** Always run Step 2 (Failure Mining, Limitations Mining, or `RESEARCH_JOURNAL.md` surprises) first.
2. **Never let agents brainstorm in an echo chamber.** Partition across the 5 engines to prevent *Diversity Collapse*.
3. **Always enforce diversity & Green Pastures timing:** Final pool must span `≥ 3` engines, `≥ 2` paper archetypes, and match target Venue-DNA.
4. **Recommend a 2–3 micro-bet portfolio, never an unproven all-in gamble.** Every chosen bet MUST pass `research-idea-triage` (`Gate 0 → Gate 3`) before full implementation.
