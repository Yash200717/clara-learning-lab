# Clara Lab: Controlled Skill Learning and Retention

**Status: Research Preview v0.1 — documentation-only.**

This repository contains research notes only. **It does not include a
runnable implementation** — no code, no model weights, no datasets, and
no training or evaluation scripts.

## Research question

Can small LoRA adapters acquire a new skill while retaining old skills,
under frozen benchmarks, fixed update budgets, and audited recovery —
and where exactly does that break?

## Approach

- Frozen base model: `Qwen/Qwen2.5-0.5B-Instruct` (revision `7ae5576…`).
- LoRA-only adapters (rank 4 / alpha 8 / dropout 0.05; 540672 trainable
  of 494573440 parameters), fresh optimizer per study, fixed budgets.
- Every study froze its specification and execution manifest *before*
  running; reports and measurements are preserved byte-identical,
  including negative results and corrections.
- All neural adapters remain **inactive** — never merged, registered, or
  promoted. No system here is deployed or acting in the world.

## Main findings

Positive (on tested rows, seeds, and budgets only):

- A 32-row alphabetical-ranking task that failed to fit in 50 updates
  (16/32) fit fully with a larger budget (32/32 at 200 updates) — a
  budget effect, not a capacity proof.
- Broader permutation exposure (128 presentations, 800 updates) reached
  full training fit (128/128) with partial order transfer (withheld
  41/64; same-triple both-correct 14/32).

Negative:

- The same augmentation failed to fit at 200 updates (78/128).
- Novel-permutation probe: 7/32 on the same strings answered 32/32 in
  trained orders — consistent with order-specific fitting.
- Fresh-vocabulary ranking stayed near chance (21/48) across runs.
- A development budget overrun (10 updates executed vs 4 authorized, on
  discarded temporary copies) is recorded, not minimized.

## Known limitations and reproducibility gaps

- Source/recovery incidents are documented, not hidden: pilot recovery
  payloads are non-compliant as exact resume (progress records only);
  a withheld pair metric shipped with vacuous IDs (corrected alongside,
  never silently replaced); a reconstructed historical training script
  is unauthenticated and must not be treated as the original source.
- Reproducibility is partial: runtime dependencies are incompletely
  pinned, dropout randomness was unseeded in places, and training runs
  are not claimed byte-reproducible. See `REPRODUCIBILITY.md`.
- No general continual-learning, AGI, or world-first claim is supported.
  Long-term ambitions (assistants that accumulate skills without
  regression) are goals, explicitly separated from demonstrated results.

## Documents

- `RESULTS_AND_LIMITATIONS.md` — exact saved counts, disclosures,
  confounds, incidents, and corrections.
- `REPRODUCIBILITY.md` — verified environment/model identity, what is
  and is not reproducible, and remaining gaps.
- `START_HERE_FOR_NEXT_AGENT.md` — evidence index, safety boundaries,
  and next actions requiring authorization.

## License

**No code/model/data redistribution license has been granted by this
task.** This preview ships no code, weights, or datasets, and no license
is asserted here. Any future runnable release needs an explicit license
decision plus upstream (model/data/library) license review.

*Prepared 2026-10-12 from hash-verified lab artifacts. Neural adapters
stay inactive; nothing here trains, infers, or activates anything.*
