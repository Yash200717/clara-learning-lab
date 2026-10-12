# Start here for next agent (staging v1, 2026-10-12)

## 1. Goals

Guarded continual-learning diagnostics: fit-before-transfer discipline,
fixed budgets, frozen benchmarks, inactive adapters. Aspirations
(multi-skill accumulation) are NOT results.

## 2. Current evidence and governing artifacts (live paths)

- `protected_continual/runtime/diagnostics/bool_arith_multiseed/`
- Starter 983-R opt200 FULL `0ee518b6…9f2451`
  (`study/arms/arm_983_R/checkpoints/opt200/`, in
  `study/FINAL_ARTIFACT_INVENTORY.json`).
- Reports: `fit_diag/FIT_DIAG_REPORT.md`, `fit_diag/FIT200_REPORT.md`,
  `fit_diag/PROBE_REPORT.md`, `perm_aug/PERM_REPORT.md`,
  `perm_aug/PERM800_REPORT.md`, `perm_aug/PERM_PAIR_CORRECTION.md`,
  `pilot_alpha/PILOT_RESULTS_REPORT.md`,
  `pilot_alpha/PILOT_RECOVERY_AUDIT.md`.
- Specs: `fit_diag/fit_spec.py`, `perm_aug/perm_spec.py`,
  `pilot_harness_v2/harness_spec.py` (schema `pilot-rec-v2`).
- Budgets: `pilot_harness_v2/HARNESS_BUDGET_POLICY.md`,
  `HARNESS_BUDGET_ADDENDUM.md` (10-vs-4 overrun recorded).
- New drafts: `order_vs_diversity_REVISED_DRAFT_v1.md` (this task;
  planning only), prior `perm_aug_800_DRAFT.md` (preserved).

## 3. Resume point

Nothing is running (`tasklist python.exe` empty 2026-10-12). Next
authorized step, IF humans approve the revised draft, is
implementation-to-freeze ONLY (builders + manifests + tests; no
training). Stale lock files exist — re-verify OS-held + shared locks
before any future run.

## 4. Forbidden substitutions and boundaries

- Never substitute fit/perm adapters for the 983-R opt200 starter.
- Never run or authenticate the reconstructed historical `train_ax.py`.
- No model loading/inference/training/generation, manifest rebinding,
  activation, merging, registration, promotion, or upload without fresh
  written authorization. No post-result gate/budget changes.
- Do not generalize one study's recovery defect to another.

## 5. Next actions requiring authorization

Draft approval (rule R1, seeds 7602/7605, 180/192 + E1–E5 gates,
retention omission) → freeze task → (separately) training authorization
with ledger paths/limits and lock plan → review. Publication upload needs
its own decisions (see `PUBLICATION_CHECKLIST.md`).

STOP FOR REVIEW.
