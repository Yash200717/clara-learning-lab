# Results and limitations (staging v1, 2026-10-12)

All counts are from SAVED artifacts in the live tree (paths below are
live-repo-relative). Handoff conclusions were re-checked against these
files; gaps are marked GAP rather than guessed.

## 1. Exact saved results

- Multiseed study CLOSED (`study/FINAL_ARTIFACT_INVENTORY.json`,
  tag `multiseed-complete`): 983-R passed all; 983-N retention failed
  (0.772); arithmetic starters 293+/300. Verdicts preserved.
- Fit diagnostics: 50-update NO FIT 16/32 (`fit_diag/FIT_DIAG_REPORT.md`);
  200-update FIT 32/32, held-out 14/48, pairs 2/24
  (`fit_diag/FIT200_REPORT.md`); probe A 7/32 novel-permutation, B 16/32
  recombined-vocab (`fit_diag/PROBE_REPORT.md`).
- Perm augmentation: 200-update 78/128 NO FIT, withheld 26/64, triples
  3/20/9, fresh-vocab 21/48 (`perm_aug/PERM_REPORT.md`); 800-update FIT
  128/128, withheld 41/64, triples 14/13/5, fresh-vocab 21/48
  (`perm_aug/PERM800_REPORT.md`, `elapsed_s = 8530` in
  `perm_aug/arms/perm_C0_800/train_summary.json`).
- Pilot: C0 96/300, CBR 103/300 acquisition FAILED; retentions PASSED on
  tested rows; C0 bool-eval interrupted at 371/500 rows, completed
  separately (`pilot_alpha/PILOT_RESULTS_REPORT.md`,
  `PILOT_C0_BOOL_COMPLETION_ADDENDUM.md`).

## 2. Fixed-benchmark / data-reuse disclosures

BOOL-500 (`ed3ff000…`) and arith-300 (`cc275eb0…`) are results-known and
reused as retention anchors with disclosure — never as fresh evidence.
Known 48-row fresh-vocab diagnostic is secondary and results-known
(14/48 → 21/48 band). Old withheld-64 orders become training rows in any
order-heavy follow-up and cannot stay held-out claims.

## 3. Unequal-exposure and checkpoint-selection confounds

Per-presentation exposure counts vary under choice-with-replacement
(prior 800-run: 29–65 around mean 50 on the 128-pool). All studies report
persisted schedules + `exposure_counts.json`; no uniformity is claimed.
No checkpoint selection was performed (fixed-budget runs, final reads
only); any future study must keep that rule.

## 4. Source-destruction incident and authentication limits

A reconstructed historical `train_ax.py` exists in working notes but was
NEVER run or authenticated in this task and is NOT byte-equivalent to any
frozen manifest entry. It must not be presented as the historical source.
GAP: byte-level provenance of that reconstruction is unverified.

## 5. Pilot recovery vs later harness evidence

Pilot recovery is NON-COMPLIANT as exact resume (metadata-only payloads;
no adapter/optimizer/RNG state; no resume path) but COMPLIANT as progress
provenance (`pilot_alpha/PILOT_RECOVERY_AUDIT.md`). Later fit/perm runs
use the harness-v2 full-state caller path (80/80 and 20/20 COMPLETE with
full v2 state). One study's defect was not generalized to another.

## 6. Budget overrun

Harness-v2 dev check executed 10 cumulative updates against a 4-update
authorization (6 excess on discarded temp copies; verified cleanup), then
froze the mandatory cumulative-ledger policy
(`pilot_harness_v2/HARNESS_BUDGET_ADDENDUM.md`,
`HARNESS_BUDGET_POLICY.md`). Recorded, not repeatable.

## 7. Reporting corrections

Withheld pair metric: stored `pair_id`s are unique per row, so stored
`pairs:{complete:0,ok:0}` is VACUOUS; authoritative reading groups by
dataset `check.src` (3/20/9 at 200; 14/13/5 at 800)
(`perm_aug/PERM_PAIR_CORRECTION.md`). Originals preserved, defect not
silently replaced. Dropout/loss numerical differences reported as
expected variation, never gated, never claimed as proven drift.

## 8. No broad claims

No general continual-learning, AGI, or world-first claim is supported.
All verdicts are bound to tested rows, seeds, and budgets.

STOP FOR REVIEW.
