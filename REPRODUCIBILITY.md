# Reproducibility (staging v1, 2026-10-12)

## 1. Verified environment and model identity

- OS/shell in use: Windows, PowerShell 5.1 (verification commands only;
  no experiment code executed in this task).
- Live `requirements.txt` pins `httpx, keyring, numpy, torch` only —
  PARTIAL: PEFT/transformers/safetensors/tokenizers used at runtime are
  NOT pinned there. GAP: full environment lockfile unverified.
- Base model: `Qwen/Qwen2.5-0.5B-Instruct` rev `7ae557604adf67be50417f59c2c2f167def9a775`
  (live `study/ms_spec.py:28-29`); base sha recorded in specs/manifests.
- Starter: 983-R opt200 FULL sha256 `0ee518b6…9f2451`, re-hashed from the
  live file on 2026-10-12 (match). Peft/transformers versions that wrote
  the checkpoints are NOT recorded here — GAP before byte-reproduction
  claims.

## 2. Authenticated entry points and dependencies

- Frozen specs/manifests/inventories + receipts: `study/`,
  `fit_diag/FIT_INVENTORY_v4.json`, `perm_aug/PERM800_INVENTORY_v4.json`,
  `pilot_harness_v2/HARNESS_INVENTORY_v2.json` (two-layer verification:
  file hashes, then receipt `inventory_sha256`).
- Historical dependency note: `perm_aug/perm_run800.py` carries a
  PYTHONPATH workaround (inserts study/harness/project paths at import).
  Future work needs isolated dependency resolution; do NOT rerun with the
  workaround as if it were clean packaging.

## 3. Which stages are presently reproducible

- Dataset builds/audits from frozen specs (given the same source tree).
- CPU test suites (reported green at freeze; not re-executed here).
- Completed training runs are NOT claimed reproducible: dropout RNG was
  unseeded in places, GPU determinism shown on one shared start only, and
  flat schedules of early runs were not all persisted.

## 4. Missing / unapproved source and readiness gaps

Missing or unapproved: recreated historical `train_ax.py` (unauthenticated,
never run); new-study builders for Order-vs-Diversity (draft only);
eval-300 rows (not generated); ledger/lock setup for any future run;
full caller-level recovery re-verification; license/ownership clearance
for publication. No experiment implementation exists beyond drafts.

## 5. Commands (only verified interfaces; nothing executed here)

- `git status --short --branch`, `git log --oneline -12`, `git tag --list`
- `Get-FileHash -Algorithm SHA256 <path>` (read-only verification)
- `Test-Path -LiteralPath <path>`; `Get-ChildItem <dir>`
- No training/inference/generation command is authorized by this document.

## 6. Byte-equivalence

The recreated historical code is NOT claimed byte-equivalent to any
frozen artifact. Do not publish it as such.

STOP FOR REVIEW.
