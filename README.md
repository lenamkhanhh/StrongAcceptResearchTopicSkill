# StrongAcceptResearchTopicSkill

One unified, end-to-end **Agent Skill (`strong-accept-research`)** for ML / AI / NLP research — built for academic & low-compute teams (`1–8 GPUs`) targeting **Strong Accept (`≥ 4.0` Main)** at **ACL / EMNLP / NeurIPS / ICLR** without falling into *"bridge slop"*, observational swamps, broken baselines, or silent evaluation bugs.

Single skill, single source of truth under [`skills/strong-accept-research/`](./skills/strong-accept-research/) — works out of the box on **Claude Code**, **Codex**, and **Antigravity (Gemini)**. Uses Progressive Disclosure (`SKILL.md` routes on demand to each stage's reference playbook so context stays lean).

---

## 3-Stage E2E Pipeline (Inside 1 Skill: `strong-accept-research`)

```text
Stage 1 · Idea Generation (references/stage1_idea_generation.md)
  ├─ 5 Partitioned Ideation Engines (prevents LLM diversity collapse)
  ├─ Grounded in real failure logs, paper limitations & RESEARCH_JOURNAL.md
  ├─ Green Pastures timing + Venue-DNA + 2–3 Micro-Bet Portfolio
  └─ Output: IDEAS_POOL.md
        │
        ▼  (Open a FRESH chat or switch model family!)
Stage 2 · Adversarial 7-Gate Triage (references/stage2_idea_triage.md)
  ├─ Steelman 3-Bullet REJECT Review FIRST + Multiplicative Hard-Floor Gates
  ├─ Who-Cares 3-Actor Check, Bitter Lesson, 90-day Scoop Scan, 5 Archetypes
  ├─ 50-sample raw data eye-check, Baseline-Repo audit, N_eff / ρ / VIF, 5 LLM Traps
  ├─ 48h Kill-First Oracle + Portfolio ROI + Downside Reusable-Asset Floor
  └─ Output: RESEARCH_TRIAGE.md (GO / CONDITIONAL GO / PIVOT / DEFER / KILL)
        │
        ▼  (Only for the 1 winning bet!)
Stage 3 · Pilot-to-Paper Execution (references/stage3_pilot_to_paper.md)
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
Clone the repo once, then copy `skills/strong-accept-research` into your agent's skills directory:

- **Claude Code:** `~/.claude/skills/`
- **Codex:** `~/.codex/skills/`
- **Antigravity (Gemini):** `~/.gemini/config/skills/`

**PowerShell (Windows):**
```powershell
git clone https://github.com/lenamkhanhh/StrongAcceptResearchTopicSkill.git
# Pick the destination for the agent you use (example: Claude Code):
Copy-Item -Recurse -Force .\StrongAcceptResearchTopicSkill\skills\strong-accept-research "$HOME\.claude\skills\"
# Or Codex:       "$HOME\.codex\skills\"
# Or Antigravity: "$HOME\.gemini\config\skills\"
```

**macOS / Linux:**
```bash
git clone https://github.com/lenamkhanhh/StrongAcceptResearchTopicSkill.git
# Pick the destination for the agent you use (example: Claude Code):
mkdir -p ~/.claude/skills && cp -r StrongAcceptResearchTopicSkill/skills/strong-accept-research ~/.claude/skills/
# Or Codex:       mkdir -p ~/.codex/skills && cp -r StrongAcceptResearchTopicSkill/skills/strong-accept-research ~/.codex/skills/
# Or Antigravity: mkdir -p ~/.gemini/config/skills && cp -r StrongAcceptResearchTopicSkill/skills/strong-accept-research ~/.gemini/config/skills/
```

---

## How to Use (Just 1 Skill Name: `strong-accept-research`)

1. **Sinh ý tưởng (Chat 1):**
   > *"Dùng skill `strong-accept-research` (Chặng 1) tìm 2–3 hướng đề tài cho [ACL/NeurIPS/ICLR], ngân sách [X GPU], deadline [Y tuần]."*
2. **Lọc & phản biện độc lập (MỞ CHAT MỚI hoặc đổi model!):**
   > *"Dùng skill `strong-accept-research` (Chặng 2) chạy Steelman REJECT + 7 Hard-Floor Gates cho đề tài này và thiết kế 48h Oracle test."*
3. **Chạy pilot → paper → freeze (Chỉ cho 1 bet thắng cuộc):**
   > *"Dùng skill `strong-accept-research` (Chặng 3) khóa `PREREG.md`, lock `eval.py`, chạy 48h Oracle và xuất 1-Page Advisor Sync."*

---

## Repository Structure

```text
StrongAcceptResearchTopicSkill/
├── README.md
└── skills/
    └── strong-accept-research/
        ├── SKILL.md
        └── references/
            ├── stage1_idea_generation.md
            ├── landscape_2026_2027_and_engines.md
            ├── stage2_idea_triage.md
            ├── archetypes_and_traps.md
            ├── case_study_and_sources.md
            ├── stage3_pilot_to_paper.md
            └── execution_templates.md
```
