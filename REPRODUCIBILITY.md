# Reproduction status (Research Preview v0.1, corrected revision 2026-10-13, unpushed)

## 1. Verified model identity (full hashes)

- Starter 983-R opt200 adapter file:
  `0ee518b6793988ea6e593a659cdbc594a91facdc18494151219deda88d9f2451`
  (re-hashed from the live file; matches the study inventory and both
  diagnostic specs).
- Base model `Qwen/Qwen2.5-0.5B-Instruct`, revision
  `7ae557604adf67be50417f59c2c2f167def9a775`, base files
  `fdf756fa7fcbe7404d5c60e26bff1a0c8b8aa1f72ced49e7dd0210fe288fb7fe`.
- Alphabetical prompt template `6d189b345f54190846fa89236618a4824b54e435ecee32ceb1431f6b73a14243`,
  suffix `3ffbe7efd23a8cdd904704206abe9d1dd51908c7a72c914d13314170f57a397c`,
  screen `d065be28644ae962baf7ddb05c905eb8188d8e8b059acdc3b874584d7c405e36`.
- All other hashes in these documents shown with `…` are abbreviated;
  full values live in the frozen specs in the private archive.

## 2. Environment (partial)

The live `requirements.txt` pins only four packages; PEFT,
transformers, safetensors, and tokenizer versions used at runtime are
not pinned there. Full environment lockfile: GAP. The checkpointing
libraries that wrote the adapters are not recorded here — GAP before
any byte-reproduction claim.

## 3. What exists where

All completed studies have hash-bound implementations in the private
lab archive (study, pilot, harness-v2, fit, perm, and BOOL-establishment
code, builders, CPU tests, and small datasets, anchored by their
artifact inventories). **This release is documentation-only by design,
not because implementations are missing.** The ONLY study with no
implementation is the proposed Order-vs-Diversity follow-up (planning
draft, unapproved). Reproducing from the archive additionally requires
the base-model weights, the pinned runtime, and the external ledgers —
none of which ship here.

## 4. Dropout and determinism (narrowed claim)

CORRECTION: the v0.1 preview said dropout randomness "was unseeded in
places" without saying where. Evidence: the fit-200 and perm-800
runners capture RNG state into recovery but never seed it (no
`manual_seed`/`random.seed` callers), which is why those studies used
consistency bands instead of bit-equality. The multiseed trainer, by
contrast, seeds Python, torch, and CUDA RNGs from its continuation
seeds. GPU determinism was shown on one shared start only, and flat
schedule files exist only for the runs listed in
[results and limitations](RESULTS_AND_LIMITATIONS.md) §2. Training runs
are not claimed byte-reproducible.

## 5. Authenticated anchors (private archive references, not included)

Study inventory with tag `multiseed-complete`; perm/fit/harness
inventories with external receipts; BOOL-establishment freeze files and
replication manifest; sequential-study manifest plus amendments 01–05
and archived aborted attempts. The recreated historical `train_ax.py`
is NOT claimed byte-equivalent to any frozen artifact. No training,
inference, or regeneration command is authorized by this document.
