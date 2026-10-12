# Clara Lab: Controlled Skill Learning and Retention

**Status: Research Preview v0.1 — corrected documentation (revision prepared
2026-10-13, not yet pushed; the pushed v0.1 documents are unchanged).**

This repository contains research notes only. **It does not include a
runnable implementation** — no code, no model weights, no datasets, and
no training or evaluation scripts. Those exist, hash-bound, in the
private lab archive; only the proposed Order-vs-Diversity follow-up has
no implementation (it is a planning draft).

## 1. BOOL skill establishment (three seeds, selection-chosen)

Three independent adapters (seeds 981/982/983) learned container-boolean
judgments from the frozen 0.5B base. Each trained 200 updates × 8 rows
(1600 exposures) and each had its checkpoint **selected** from eight
checkpoints by a frozen selection tie-break (all three selected opt175):

| Seed | Selection → chosen | Independent eval (adapter / base / gain) |
|---|---|---|
| 981 | 0.984 → opt175 | 500/500 / 154/500 (0.308) / +69.2pp |
| 982 | 1.000 → opt175 | 500/500 / 154/500 (0.308) / +69.2pp |
| 983 | 1.000 → opt175 | 500/500 / 154/500 (0.308) / +69.2pp |

Verdict: `BOOL_ONLY_THREE_SEED_REPLICATION_PASSED`. Confound disclosed at
the source: the 500-row eval set was reused with results known (fixed
benchmark, not blind). The selected adapters became the inactive
starting points for every later study.

## 2. Sequential replay, single seed 983 (replay vs no-replay)

From the 983 BOOL adapter, two arms continued with new seed 7101: N
(1600 arithmetic exposures, no replay) and R (1200 arithmetic + 400 BOOL
replay). R's checkpoint was **selected** (opt50); N had no eligible
checkpoint so its arithmetic eval stayed sealed:

| Arm | Acquisition (500-row arith) | Retention (500-row BOOL) |
|---|---|---|
| 983-N | FAILED (sealed; no eligible checkpoint) | FAILED 386/500 (0.772) |
| 983-R | PASSED 489/500, +83.2pp from starter 73/500 | PASSED 500/500 |

Reading (single seed only): 25% BOOL replay preserved retention fully
while permitting strong arithmetic acquisition — with the permanent
footnote that R received 25% fewer arithmetic exposures (1200 vs 1600),
plus 50 aborted-attempt updates archived separately. The frozen
superiority pattern rule **cannot fire on one paired seed** (fewer than
three); no label was used. No continual-learning claim follows from one
pair.

## 3. Matched three-seed study (new 300-row arithmetic eval, fixed opt200)

All three BOOL adapters continued with matched seeds 7200/7201/7202
(200 updates / 1600 exposures per arm; R arms 1200+400). Selection
checkpoints were measured but **diagnostic only — the primary
checkpoint was fixed at opt200 for every arm, so no checkpoint
selection occurred here**. Selection baselines (250 rows):
981: 133 (0.532), 982: 189 (0.756), 983: 12 (0.048).

| Arm | Acquisition /300 (starter → final, gain) | Retention /500 |
|---|---|---|
| 981-N | PASSED 291 (+113 from 178) | FAILED 402 |
| 981-R | PASSED 295 (+117 from 178) | PASSED 500 |
| 982-N | FAILED 295 (+42 from 253; +60 unreachable) | PASSED 500 |
| 982-R | FAILED 295 (+42 from 253; +60 unreachable) | PASSED 497 |
| 983-N | PASSED 294 (+252 from 42) | FAILED 428 |
| 983-R | PASSED 293 (+251 from 42) | PASSED 500 |

Paired R−N BOOL differences: 981 +19.6pp, 982 −0.6pp, 983 +14.4pp. The
frozen combined pattern rule returned `label_applies=false`
(`acquisition-not-swept`: 982 fails acquisition on both arms), so **no
superiority label of any kind is used** — the replay question is
answered "not reliably", with no averaging across seeds and no
majority vote. Design limitation on record: the 982 starter already
scored 253/300, making the required +60-row gain arithmetically
impossible (the headroom rule screened on selection rows, which did not
guarantee eval headroom). All verdicts stand unchanged.

## 4. Alphabetical fit and generalization diagnostics (single starter)

From the 983-R opt200 adapter (`0ee518…9f2451`, abbreviated; full hash
in [reproduction status](REPRODUCIBILITY.md)):

- 32-row fit: NO FIT at 50 updates (16/32) → FIT 32/32 at 200 updates
  (budget effect); held-out 14/48, pairs 2/24.
- Probes: 7/32 on novel permutations of trained triples (order-specific
  fitting); 16/32 on recombined vocabulary.
- Permutation augmentation: NO FIT 78/128 at 200 updates (withheld
  26/64) → FIT 128/128 at 800 updates (withheld 41/64; same-triple
  both-correct 14/32; fresh-vocabulary 21/48, results-known secondary).
- Flat training schedules are persisted for these diagnostics (and for
  BOOL establishment); the multiseed, pilot, and sequential studies
  record schedule positions and exposure counters instead of flat
  schedule files. No post-result gate or budget changes anywhere.

## Approach and safety

Frozen Qwen2.5-0.5B-Instruct base (revision `7ae55760…`, abbreviated;
full values in [reproduction status](REPRODUCIBILITY.md)), LoRA-only
adapters, frozen specs and execution manifests before running, fixed
budgets, inactive adapters (never merged, registered, or promoted).
Separate from the adapters, an explicit symbolic logic canary exists:
an opt-in `/logic` command running a frozen parser plus truth-table
verifier with no model loading, no network, and no automatic routing —
a symbolic tool with fail-closed gates, not a learned capability, and
no evidence for any model claim.

## Limitations (preserved confounds)

Unequal arithmetic exposure in every N-vs-R comparison; fixed-benchmark
reuse (BOOL-500; 300-row arith comparator); results-known 48-row
fresh-vocabulary diagnostic; reused seed-7103 train/selection rows;
982 eval-headroom impossibility; archived aborted attempts; one
reporting-pipeline fix that regenerated four acquisition verdicts from
unchanged measurements (981-N/R, 983-N/R FAILED→PASSED); vacuous stored
withheld pair IDs (authoritative reading groups by parent triple);
dropout-driven numerical variation reported, never gated. Details in
[results and limitations](RESULTS_AND_LIMITATIONS.md).

Long-term ambitions (assistants that accumulate skills without
regression) are goals, explicitly separated from demonstrated results.
No general continual-learning, AGI, or world-first claim is supported.

## Documents

- [results and limitations](RESULTS_AND_LIMITATIONS.md) — exact counts,
  disclosures, and corrections.
- [reproduction status](REPRODUCIBILITY.md) — verified identities, what
  reproduces, and remaining gaps.
- [next-agent notes](START_HERE_FOR_NEXT_AGENT.md) — evidence index,
  safety boundaries, and actions needing authorization.

## License

**No code/model/data redistribution license has been granted.** This
preview ships no code, weights, or datasets, and no license is asserted
here. Any runnable release needs an explicit license decision plus
upstream license review.
