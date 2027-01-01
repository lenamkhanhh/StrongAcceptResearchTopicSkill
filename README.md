# StrongAcceptResearchTopicSkill

End-to-end **3-stage Agent Skill Suite** for ML / AI / NLP research — built for academic & low-compute teams (`1–8 GPUs`) targeting **Strong Accept (`≥ 4.0` Main)** at **ACL / EMNLP / NeurIPS / ICLR** without falling into *"bridge slop"*, observational swamps, broken baselines, or silent evaluation bugs.

Single source of truth under [`skills/`](./skills/) — works out of the box on **Claude Code**, **Codex**, and **Antigravity (Gemini)**.

---

## 3-Stage Pipeline Overview

```text
Stage 1 · research-idea-generation (v1.2)
  ├─ 5 Partitioned Ideation Engines (prevents LLM diversity collapse)
  ├─ Grounded in real failure logs, paper limitations & RESEARCH_JOURNAL.md
  ├─ Green Pastures timing + Venue-DNA + 2–3 Micro-Bet Portfolio
  └─ Output: IDEAS_POOL.md
        │
        ▼  (Open a FRESH chat or switch model family!)
Stage 2 · research-idea-triage (v2.2)
  ├─ Adversarial Steelman REJECT Review FIRST + Multiplicative Hard-Floor Gates
  ├─ Who-Cares 3-Actor Check, Bitter Lesson, 90-day Scoop Scan, 5 Archetypes
  ├─ 50-sample raw data eye-check, Baseline-Repo audit, N_eff / ρ / VIF, 5 LLM Traps
  ├─ 48h Kill-First Oracle + Portfolio ROI + Downside Reusable-Asset Floor
  └─ Output: RESEARCH_TRIAGE.md (GO / CONDITIONAL GO / PIVOT / DEFER / KILL)
        │
        ▼  (Only for the 1 winning bet!)
Stage 3 · research-pilot-to-paper (v1.2)
  ├─ Phase 0: PREREG.md + Vaulted Test Split + eval.py SHA-256 Anti-Silent-Cheat Lock
  ├─ Phase 1: 4-Point Sanity + 3–5d Baseline Repro Cap + 48h Oracle + 1-Page Advisor Sync
  ├─ Phase 2: Matched-Budget Full Bench + Mid-Project Scoop Survival Protocol
  ├─ Phase 3: Single-Switch Ablations + VIF + Placebo/LOO/Goodhart + HARKing Firewall
  ├─ Phase 4: Automated NUMBERS.json + Figure-1 Clarity (Borderline → Strong Accept)
  └─ Phase 5: Fresh-Context 3-Reviewer Panel + 0-Hit Anonymity + AI Policy + Rebuttal → FREEZE
```

---

## Quick Install (1 Command)

### Option A — Recommended (`npx skills`)
Works automatically across Claude Code, Codex, Antigravity, Cursor, and any Agent Skills-compatible client:

```bash
npx skills add lenamkhanhh/StrongAcceptResearchTopicSkill
```

### Option B — Manual Copy (No Node / `npx` Required)
Clone the repo once, then copy the 3 folders inside `skills/` into your agent's skills directory:

- **Claude Code:** `~/.claude/skills/`
- **Codex:** `~/.codex/skills/`
- **Antigravity (Gemini):** `~/.gemini/config/skills/`

**PowerShell (Windows):**
```powershell
git clone https://github.com/lenamkhanhh/StrongAcceptResearchTopicSkill.git
# Pick the destination for the agent you use (example: Claude Code):
Copy-Item -Recurse -Force .\StrongAcceptResearchTopicSkill\skills\* "$HOME\.claude\skills\"
# Or Codex:       "$HOME\.codex\skills\"
# Or Antigravity: "$HOME\.gemini\config\skills\"
```

**macOS / Linux:**
```bash
git clone https://github.com/lenamkhanhh/StrongAcceptResearchTopicSkill.git
# Pick the destination for the agent you use (example: Claude Code):
mkdir -p ~/.claude/skills && cp -r StrongAcceptResearchTopicSkill/skills/* ~/.claude/skills/
# Or Codex:       mkdir -p ~/.codex/skills && cp -r StrongAcceptResearchTopicSkill/skills/* ~/.codex/skills/
# Or Antigravity: mkdir -p ~/.gemini/config/skills && cp -r StrongAcceptResearchTopicSkill/skills/* ~/.gemini/config/skills/
```

---

## How to Use (Recommended Team Workflow)

1. **Stage 1 — Generate 2–3 Grounded Bets (Chat 1):**
   > *"Dùng skill `research-idea-generation` tìm 2–3 hướng đề tài cho [ACL/NeurIPS/ICLR], ngân sách [X GPU], deadline [Y tuần]."*
2. **Stage 2 — Adversarial Triage (OPEN A FRESH CHAT or different model!):**
   > *"Dùng skill `research-idea-triage` chạy Steelman REJECT + 7 Hard-Floor Gates cho đề tài này và thiết kế 48h Oracle test."*
3. **Stage 3 — Execute Pilot → Paper → Freeze (Only for the surviving winner):**
   > *"Dùng skill `research-pilot-to-paper` khóa `PREREG.md`, lock `eval.py`, chạy 48h Oracle và xuất 1-Page Advisor Sync."*

---

## Repository Structure

```text
StrongAcceptResearchTopicSkill/
├── README.md
└── skills/
    ├── research-idea-generation/
    │   ├── SKILL.md
    │   └── references/
    │       └── landscape_2026_2027_and_engines.md
    ├── research-idea-triage/
    │   ├── SKILL.md
    │   └── references/
    │       ├── archetypes_and_traps.md
    │       └── case_study_and_sources.md
    └── research-pilot-to-paper/
        ├── SKILL.md
        └── references/
            └── execution_templates.md
```
