# Next-agent notes (Research Preview v0.1, corrected revision 2026-10-13, unpushed)

## 1. Goals

Guarded continual-learning diagnostics: fit-before-transfer discipline,
fixed budgets, frozen benchmarks, inactive adapters. Multi-skill
accumulation is an aspiration, NOT a result.

## 2. Evidence index (private archive references — not included here)

- Study root: `protected_continual/runtime/diagnostics/bool_arith_multiseed/`
  (private archive reference).
- Starter 983-R opt200: full SHA-256 in
  [reproduction status](REPRODUCIBILITY.md) §1; bound in the study
  inventory (tag `multiseed-complete`).
- Sequential single-seed report: `bool_arith_sequential/
  experiment_completion_report_983.md` (N retention 386/500; R 489/500).
- Three-seed report: `bool_arith_multiseed/study/reports/STUDY_REPORT.md`
  (acquisition/retention tables; pattern `label_applies=false`).
- BOOL establishment: `bool_only_skill/final_report_boolonly.md` plus
  `final_report_boolonly_replication_982_983.md` (1.000 × 3, base 0.308).
- Fit/perm diagnostics and pair correction: `fit_diag/` and `perm_aug/`
  reports (see [results and limitations](RESULTS_AND_LIMITATIONS.md)).
- Pilot audit: `pilot_alpha/PILOT_RECOVERY_AUDIT.md` (metadata-only
  recovery). Harness policy: `pilot_harness_v2/HARNESS_BUDGET_POLICY.md`
  and addendum (10-vs-4 overrun).
- Proposed Order-vs-Diversity draft: private planning draft (unapproved,
  unimplemented — the only study without an implementation).

## 3. Safety boundaries

- Never substitute fit/perm adapters for the 983-R opt200 starter.
- Never run or authenticate the reconstructed historical `train_ax.py`.
- No model loading, inference, training, generation, manifest rebinding,
  activation, merging, registration, promotion, or upload without fresh
  written authorization. No post-result gate or budget changes.
- Do not generalize one study's recovery defect to another.
- Symbolic `/logic` canary (explicit, no auto-routing, no model load)
  is tooling with fail-closed gates — never evidence for a model claim.

## 4. Next actions needing authorization

Approval of the Order-vs-Diversity draft (rule, seeds, gates, retention
omission) → implementation-to-freeze only (builders, manifests, tests;
no training) → separate training authorization with ledger and lock
plan → review. Any future publication push needs its own approval, a
fresh content scan, and re-verification of hashes.

*Nothing in this file authorizes execution. The pushed v0.1 preview is
unchanged by this draft.*
