# Execution Templates (`PREREG`, `NUMBERS.json`, `STATUS_LIVE`, Scoop Shield, Rebuttal & Freeze)

Reference companion to `strong-accept-research` (**Stage 3**). Copy and adapt at Phases 0, 1, 2, 4, and 5.

---

## 1. `PREREG.md` Template (Lock in Phase 0 BEFORE Full Runs)

```markdown
# Pre-Registration — <Project Short Name>
**Locked Date:** YYYY-MM-DD | **Git Commit:** `<sha>` | **Linked Triage:** `RESEARCH_TRIAGE.md`

## 1. Hypotheses & Scope
- **H1 (Primary Confirmatory):** `<exact directional or boundary hypothesis>`
- **H2 (Secondary Confirmatory):** `<optional mechanism/control hypothesis>`
- **Win-Win Escape Hatch:** If H1 is NULL/reversed, diagnostic claim = `<exact mechanism>`

## 2. Datasets, 50-Sample Eye-Check & Vaulted Test Split
- **Dataset #1 (Primary):** `<name, version, N_eff independent unit, dev/test hash, 50-sample check notes>`
- **Dataset #2 (External Check):** `<name, version, N_eff independent unit, dev/test hash, 50-sample check notes>`
- **Held-Out Test Policy:** All prompt/HPO iteration happens on `dev` ONLY; `test` run once at freeze.

## 3. Primary Metrics, Baselines & Statistical Protocol
- **Primary Metric(s):** `<exact formulas>`
- **Matched Baselines (3–5d repro cap):** `<simple baseline + contemporary SOTA baseline, matched HPO/prompt budget, >=1 open-weight>`
- **Controls / Ablation Switches (`x_k`):** `<ordered list; check VIF < 5 for each>`
- **Inference:** `<seeds >= 3 | prompts >= 3 | cluster unit = ... | bootstrap draws >= 5000 | Holm/FDR>`

## 4. Pre-Locked Phase 1 (48h Oracle) Decision Rules
- **GO to Phase 2 if:** `<exact numeric bar on Set #1 AND non-collapse on Set #2>`
- **FIX-ONCE (max 2 cycles) if:** `<fails 4-Point Sanity Harness>`
- **PIVOT to `<diagnostic story>` if:** `<passes 4-Point Sanity, H1 null/reverses with clear mechanism>`
- **KILL if:** `<Oracle fails < MDE or requires >= 3 post-hoc caveats>`
```

---

## 2. `STATUS_LIVE.md` (With Mandatory Predict-Before-Run Column)

```markdown
# STATUS_LIVE — <Project Name>
**Current Phase:** `Phase 1 (Oracle)` | **Budget Spent:** `$X / $Y` | **Fix Cycles Used:** `0 / 2` | **Baseline Repro Days:** `1 / 5`

| Run ID | Date | Phase | Dataset | Git SHA | Prediction (BEFORE Run) | Actual Result | Surprise? | Decision |
|---|---|---|---|---|---|---|---|---|
| R01 | YYYY-MM-DD | P1-Sanity | Set1-50 | `abc123` | Loss → 0 on 16 items | 4/4 sanity PASS | No | Proceed |
| R02 | YYYY-MM-DD | P1-Oracle | Set1+2 | `abc123` | Set1 +.25, Set2 +.20 | Set1 +.28, Set2 -.05 | **YES → Journal!** | Inspect Set2 |
```
*Rule:* Every `Surprise = YES` gets a 5-line entry in `RESEARCH_JOURNAL.md` (trains long-term research taste & seeds future papers).

---

## 3. Mid-Project Scoop Survival Audit Template (Phase 2 Emergency Protocol)

When a rival paper drops on arXiv mid-project, fill this within 24 hours *before* deciding to pivot or kill:

```markdown
# Scoop Survival Audit — <Rival Paper Title & arXiv ID / Date>
**Contemporaneous Window Check:** Posted within 2–3 months of our deadline? `YES / NO`
1. **Exact Overlap:** What did they already prove convincingly? (Drop claiming novelty here.)
2. **Blind Spots They Missed:** Missing datasets, confounds (`VIF`/`ρ*`), open-weight models, OOD/edge cases, or failure modes?
3. **Simplicity / Efficiency Edge:** Is our method cleaner, faster (wall-clock), lower-compute, or more general?
4. **Reframed Orthogonal Positioning:** "Concurrent work [X] shows A; we independently verify A AND demonstrate B / explain mechanism C / fix limitation D."
**Verdict:** `CONTINUE WITH DIFFERENTIATED FRAMING` | `PIVOT TO ORTHOGONAL EXTENSION` | `KILL (100% subsumed)`
```

---

## 4. `NUMBERS.json` Schema (Phase 4 Single Source of Truth)

```json
{
  "meta": {
    "project": "<name>",
    "freeze_version": "v1.0",
    "git_sha": "<commit>",
    "generated_at": "YYYY-MM-DDTHH:MM:SSZ",
    "prereg_sha": "<prereg_commit>"
  },
  "datasets": {
    "dataset_1": { "n_rows": 0, "n_eff": 0, "unit": "model", "human_rho": 0.0, "tie_rate": 0.0 },
    "dataset_2": { "n_rows": 0, "n_eff": 0, "unit": "model", "human_rho": 0.0, "tie_rate": 0.0 }
  },
  "confirmatory": {
    "primary_table": {
      "metric_a": { "estimate": 0.0, "ci_low": 0.0, "ci_high": 0.0, "p_holm": 0.0, "vif": 0.0, "n_eff": 0 }
    }
  },
  "ablations_single_switch": {
    "switch_1_name": { "off": 0.0, "on": 0.0, "delta": 0.0, "vif_max": 0.0 }
  },
  "post_hoc_exploratory": {
    "finding_tag": { "label": "POST-HOC", "estimate": 0.0, "ci_low": 0.0, "ci_high": 0.0, "note": "" }
  },
  "baseline_dual_report": {
    "baseline_name": { "paper_claimed": 0.0, "our_faithful_repro": 0.0, "repo_sha": "", "note": "" }
  },
  "sanity_checks": {
    "eval_script_sha256": "<locked_before_phase1>",
    "silent_drop_rate": 0.0,
    "train_only_scaler_verified": true,
    "no_mock_fallback_verified": true,
    "raw_data_eye_check_n": 50,
    "overfit_1_batch_pass": true,
    "synthetic_signal_pass": true,
    "placebo_null_estimate": 0.0,
    "goodhart_human_spotcheck_n": 30
  }
}
```

---

## 5. 1-Page Advisor Sync Brief (Right After Phase 1 Oracle PASS, BEFORE Phase 2 GPU Burn)

```markdown
# 1-Page Advisor Sync — <Project Title>
**Target Venue & Deadline:** `<Venue, Date>` | **Archetype:** `<1 of 5>` | **Ceiling:** `<≥4.0 Main / 3.5 Findings>`
1. **1-Sentence Core Claim (Win-Win):** `<Positive outcome AND Negative diagnostic fallback>`
2. **Who Cares (3 Affected Works):** `<3 real papers/libraries whose practice changes>`
3. **48h Oracle Evidence (Just Ran):**
   - Dataset #1 slice (`N=200`): Proposed = `X` vs Matched Simple Baseline = `Y` (`eval.py` locked, `0%` drops)
   - Dataset #2 slice (`N=200`): Signal holds (`Z`), no reversal.
4. **Proposed Phase 2 Plan & Budget:** `<exact GPU hours, weeks, open-weight models, ablations>`
5. **1 Question for Advisor:** Does this framing & experiment table fit a `<Main / Short>` target for your lab, or should we adjust Axis X before running Phase 2?
```

---

## 6. Constructive Rebuttal Template ("Revision, NOT Debate" — Phase 5)

Never argue defensively. Answer every reviewer point using this exact 4-part structure:
1. **Thank & Validate:** *"Thank you for raising [specific point]—this directly strengthens our evaluation/clarity."*
2. **Direct Answer + New Evidence:** Give the exact new ablation number / CI / control run immediately (no hedging).
3. **Honest Scope Concession (if valid):** If a limitation is real, state clearly how we tightened our claim rather than hand-waving.
4. **Exact Manuscript Revision:** *"We have updated Section X.Y (lines L1–L2, highlighted in blue) to state: `<exact quoted revision>`."*

---

## 7. Phase 5 Pre-Freeze, Anti-Silent-Cheat, Anonymity & 2026 Venue Policy Checklist

Verify EVERY item before tagging `FREEZE` (distilled from real conference freezes + 2026 OpenReview desk-reject rules):

- [ ] **Eval-Integrity (Anti-Silent-Cheat):** `eval.py` SHA-256 unchanged since Phase 0; `drop_rate` logged explicitly; `0` mock/dummy fallbacks; scalers/vectorizers fit on `train`/`dev` only.
- [ ] **Numbers Synced:** Automated script verified `paper/main.tex` tables & prose against `NUMBERS.json` (`0` mismatches).
- [ ] **Presentation Bar (Borderline → Strong Accept):** Main text has **1 self-explanatory Figure 1** + **1-sentence takeaway**; dense proofs/tables moved cleanly to Appendix.
- [ ] **HARKing & Dual-Report Audit:** Post-hoc results explicitly labeled *post-hoc*; any diverging baseline reproduction reported transparently with both claimed & reproduced numbers.
- [ ] **Page & Format Compliance:** Exact content page limit (`4.00` Short / `8.00` Long); mandatory Limitations & Ethics sections present; template/margins untouched (avoid automated desk-reject!).
- [ ] **Citation Verification:** 100% of BibTeX entries verified against real records (`0` hallucinated/mangled refs).
- [ ] **Anonymity Scan (`0` Identity Hits):**
  - Scanned `main.pdf` text AND PDF metadata (`Author`, `Creator`, `Title`, `Subject`),
  - Scanned all supplement code, configs, JSONs, logs, and markdown files for author names, emails, affiliations, GitHub handles/URLs, local paths (`C:\Users\...`, `/Users/...`), and grant strings,
  - Translated or removed all non-English internal comments/notes in the supplement zip.
- [ ] **2026 AI-Policy, License & Portal Prep:** AI-assistance disclosure accurately matches target venue rules; dataset licenses/IRB verified; all co-authors' OpenReview + ORCID + DBLP profiles updated; Responsible NLP / Reproducibility checklist completed; submit `≥ 24h` before AoE deadline.
