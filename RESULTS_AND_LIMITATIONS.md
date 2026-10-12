# Results and limitations (Research Preview v0.1, corrected revision 2026-10-13, unpushed)

All counts are from saved artifacts in the private lab archive
(referenced paths below are archive-relative and **not included** in
this release). Prior-preview misattributions are corrected here; all
original verdicts and artifacts stand unchanged.

## 1. Two sequential experiments, kept separate (correction)

CORRECTION: the v0.1 preview placed the 0.772 retention figure inside
the three-seed study. It belongs to the earlier **single-seed
BOOL→arithmetic experiment** (`bool_arith_sequential`,
`experiment_completion_report_983.md`): 983-N retention FAILED at
386/500 (0.772); 983-R retention PASSED 500/500 with acquisition PASSED
489/500 (+83.2pp from starter 73/500); 983-N acquisition FAILED with its
arithmetic eval sealed. Unequal exposure (1200 vs 1600) and 50 archived
aborted updates travel with every contrast. The superiority pattern
rule cannot fire on one seed; no label was used.

The later **three-seed matched-opt200 study** (`bool_arith_multiseed`,
`study/reports/STUDY_REPORT.md`) has its own numbers: acquisition
981-N 291/300 (+113), 981-R 295/300 (+117), 982-N/R 295/300 (+42,
A2 failed), 983-N 294/300 (+252), 983-R 293/300 (+251); retention
981-N 402/500 FAILED, 981-R 500/500 PASSED, 982-N 500/500 PASSED, 982-R
497/500 PASSED, 983-N 428/500 FAILED, 983-R 500/500 PASSED; paired R−N
+19.6/−0.6/+14.4pp with the combined pattern rule returning
`label_applies=false` (`acquisition-not-swept`) — "not reliably", no
averaging, no majority vote.

CORRECTION: "arithmetic starters 293+/300" was wrong (293/300 is 983-R's
multiseed *final*, also reused as a retention comparator). Same-row eval
starters were 178/178 (981), 253/253 (982), 42/42 (983); selection
baselines 133/189/12 of 250.

## 2. Schedule persistence and checkpoint selection, scoped per experiment

- Checkpoint **selection was used** in BOOL establishment (opt175
  selected per seed by frozen tie-break, selection rows only) and in the
  single-seed sequential study (R opt50 selected; N null). It was
  **not used** in the multiseed study (selection diagnostic only;
  primary fixed at opt200), the pilot (fixed opt200 primary), or the
  fit/perm diagnostics (final reads only).
- Flat schedule files are persisted for BOOL establishment
  (`schedule_981/982/983.json`), fit (`schedule_200.json`), and perm
  (`schedule_800.json`, plus per-row exposure counts). The multiseed,
  pilot, and sequential studies persist schedule positions and exact
  exposure counters (reconstructible from frozen seeds and pools) but
  no flat schedule files. Earlier limitation stands: not every run has
  a flat schedule artifact.

## 3. Alphabetical diagnostics (unchanged)

Fit 16/32 at 50 updates → 32/32 at 200 (held-out 14/48, pairs 2/24);
probes 7/32 permutations, 16/32 recombined vocab; perm-augmentation
78/128 at 200 (withheld 26/64, triples 3/20/9) → 128/128 at 800
(withheld 41/64, triples 14/13/5, fresh-vocab 21/48 results-known).
No post-result gate or budget changes; diagnostic adapters inactive.

## 4. Incidents and corrections (preserved)

Pilot recovery is non-compliant as exact resume (metadata-only payloads;
progress provenance only) while later fit/perm runs use the full-state
caller path — one study's defect was never generalized to another.
Withheld stored pair IDs are vacuous (unique per row); the authoritative
reading groups by parent triple. The harness-v2 development overrun
(10 updates vs 4 authorized, discarded copies, verified cleanup) and
the frozen cumulative-ledger policy stand recorded. The multiseed
reporting-pipeline fix regenerated four acquisition verdicts from the
same measurements with a new regression test. A reconstructed
historical `train_ax.py` exists in working notes, was never run or
authenticated, and is not byte-equivalent to any frozen entry.

## 5. No broad claims

No general continual-learning, AGI, or world-first claim is supported.
All verdicts are bound to tested rows, seeds, and budgets. Hashes shown
truncated below are abbreviated (full values in
[reproduction status](REPRODUCIBILITY.md)).
