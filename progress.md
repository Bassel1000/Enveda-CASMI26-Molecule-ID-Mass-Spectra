# Enveda CASMI26 Molecule ID From Mass Spectra

## Status

- Workspace created: `Enveda-CASMI26-Molecule-ID-Mass-Spectra/`
- Official Kaggle file listing inspected with the Kaggle CLI.
- Downloaded [sample_submission.csv](./sample_submission.csv).
- Kaggle notebook published: [Enveda CASMI26 Molecule ID Mass Spectra](https://www.kaggle.com/code/basselashraf/enveda-casmi26-molecule-id-mass-spectra)
- Local notebook source: [Enveda-CASMI26-Molecule-ID-Mass-Spectra.ipynb](./Enveda-CASMI26-Molecule-ID-Mass-Spectra.ipynb)
- Train parquet: 3.0 GB, 2,539,608 spectra, 272,007 distinct inchikey14 (after excluding dimers). Test: 400 molecules, 1,213 spectra. Both inspected on Kaggle without downloading train locally.
- First notebook COMPLETE (v5), first submission SUBMITTED ref **58034277 PUBLIC 0.140** — retrieval baseline. Notebook: https://www.kaggle.com/code/basselashraf/enveda-casmi26-molecule-id-mass-spectra
- **V6 COMPLETE** ref **58103928** (2026-11-07, kernel v11, **PUBLIC 0.459**): public 0.465 candidate engine + Gold Apex v22 neural consensus + timsTOF mass prior + isomer reranker (`V8='BOTH'`) + fragment check. Archived at [refs/v6-0459-notebook.ipynb](./refs/v6-0459-notebook.ipynb).
- **V7 COMPLETE** (2026-12-06, kernel v14 CPU, 137s): Leakage-free 500-molecule `inchikey14`-disjoint CV diagnostic + shift audit complete. Key findings: `test.parquet` is 100% `timsTOF` (400 mols: 69% `pos_only`, 24.3% `dual_mode`, 6.8% `neg_only`, zero dimers, tight 269–393 Da 5th–95th pct). Median same-formula isomers in ±10 ppm window is 32 (38 in `pos_only`), making `RANK_2_TO_25_SAME_FORMULA` (45.8% of mols, +0.317 MRR headroom) the #1 ranking bottleneck. Verified `casmi26-natural-product-panel-benchmark` (250 timsTOF NP mols + 5 identity-disjoint folds) and 4 compatible 11.32 MB PyTorch neural scorers (`v1`, `v2`, `x1full`, `v80`).

## Competition snapshot

Predict up to 25 candidate molecular structures (SMILES) for each `molecule_id` from tandem MS/MS spectra. Test molecules can have multiple spectra and can be known, database-only, or novel. The required submission has one row per molecule and semicolon-separated ranked candidates:

```text
molecule_id,smiles
m_005e53,SMILES_1;SMILES_2;...
```

The reported metric is MRR@25 after structure canonicalization (stereo ignored). Candidate rank therefore matters, duplicates waste slots, and spectra must be aggregated by molecule rather than predicted independently.

## Start here

1. Download `test.parquet` first and inspect schema, spectrum representation, adducts, precursor mass, and the number of spectra per molecule.
2. Download `train.parquet` only when storage and memory are planned; stream columns/partitions rather than loading all rows at once.
3. Build a valid submission writer from the sample file and add:
   - one output row per unique test `molecule_id`;
   - at most 25 candidates;
   - canonicalization and deduplication;
   - deterministic ordering.
4. Establish a retrieval baseline:
   - group training spectra by molecule;
   - use precursor mass/adduct filtering;
   - rank candidates by spectrum similarity;
   - aggregate scores across all spectra for a molecule.
5. Add a stronger fingerprint/embedding reranker, then evaluate by molecule-level cross-validation that mimics the hidden split.
6. Reserve a separate path for novel structures: train or adapt a de novo structure generator and use chemistry validity plus mass consistency as filters.
7. Validate every generated SMILES with RDKit and confirm the final CSV exactly matches the sample schema.

## Recommended first baseline

Use an instrument-aware nearest-neighbor retrieval baseline. Split molecules, not rows, into validation folds. For each query molecule, retrieve candidates by precursor mass, compare normalized peak vectors, sum or rank-fuse scores across its spectra, canonicalize candidates, and compute MRR@25.

## Experiment log

| Run | Candidate source | Molecule-level split | MRR@25 | Notes |
|---|---|---|---:|---|
| 0 | — | — | — | Initial inspection by progress.md |
| 3-4 | Mass-filter NN (0.04 Da, linear cosine) | Not run | — | v3/v4 COMPLETE; top cosine mean 0.99 suspicious; no RDKit fallback. |
| **5** | Mass-filter NN (15 ppm +0.002 Da, sqrt cosine greedy 0.01 Da, MAX 120 cands) | Not run (probe window recall 20/20, mean 95 cands/molecule) | **0.140 PUBLIC** | First SUBMITTED baseline ref 58034277, v5 COMPLETE, 400x25 valid, no RDKit fallback, anomaly: mean top 0.999 (min 0.997) despite random 0.028 suggests best-of-many inflation; needs holdout diagnosis. Learnings: tutorial de novo (768-dim, 200k spectra ~22min/T4) and best-public 0.482 (0.465 pipeline + neural RRF w_top 0.25/w_mid 0.50 + reranker overlays) summarized in prior run log. |
| **6** | Public 0.465 candidate engine (0.71M train+COCONUT pool, 10 ppm, analog propagation, ChEBI/LIPID MAPS/PubChemLite, 105.9M PubChem screen, GLACIER/ICEBERG) + neural consensus (Gold Apex v22 + timsTOF mass prior + isomer reranker + fragment check) | Not run (public pipeline, no local holdout) | **0.459 PUBLIC** | v6 kernel v11 pushed 2026-11-07, ref 58103928 COMPLETE. Underperformed ~0.480 ref likely due to `V8='BOTH'` (RR8) and/or scoring-rerun time guards. Archived in `refs/v6-0459-notebook.ipynb`. |
| **7** | CV-first diagnostic harness (500-mol `inchikey14`-disjoint holdout + shift audit + dataset/checkpoint audit) | 500 mols `inchikey14`-disjoint (masked spectral lib) | CV diagnostic only | v7 kernel v14 COMPLETE (137s CPU, no GPU used). Confirmed 100% timsTOF test, 24.3% dual-mode, 32 median same-formula isomers (38 `pos_only`), and 4 compatible 11.32 MB neural checkpoints (`v1`, `v2`, `x1full`, `v80`) + 250-mol timsTOF NP panel. |
| **8** | Multi-scorer & aggregation CV benchmark (`v1`, `v2`, `x1full`, `v80` + peak-wt/LSE + dual-mode + 5-fold LGBM) | 500 mols (audit caught 2 leaks: `final_model.pt` refit on full train, `ppm_err==0` on self-median) | CV diagnostic (538s CPU) | v8 kernel v15 COMPLETE. **Key catches:** (1) `v2` and `v80` are bit-for-bit identical (both 0.8023); (2) `final_model.pt` checkpoints memorize train (esp. `x1full` 210ep) and self-median `ppm_err==0` leaks to LGBM. **Real signals:** (a) peak-weighted+LSE beats unweighted `mean(0)` (+0.0181 `neg_only`, +0.0025 `pos_only`); (b) all neural scorers are 0.13–0.27 MRR weaker on `neg_only`; (c) naive `min(z_pos, z_neg)` slightly hurt `dual_mode` (-0.009). |
| **9** | Strict zero-leakage OOF CV (`best_validation_model.pt` for `v1` & `v80` + RDKit `ExactMolWt` ppm error) | 600 strictly unseen timsTOF val mols (`split=='validation'`, 27,383 pool) | **0.7959 OOF** (+0.0520 vs 0.524 base `0.7439`) | v9 kernel v17 COMPLETE (404s CPU, true median `ppm_err = -2.075`). **Major findings:** (1) 0.524's `0.5*v1+0.5*v80` (`0.7439`) *underperforms* `v80` alone (`0.7695`) by -0.0256 because `v1` (`0.6412`) is far weaker; (2) heuristic `wmean`/`lse` did not beat `mean` overall (only `confw`/`hybrid` helped `dual_mode` +0.011); (3) 5-fold OOF leak-free LGBM LambdaRank (`v80_cos`, `v80_fp`, `abs_ppm_err`, `v1`, `pos_z`, `timstof_ppm_err`) hit **0.7959** (+0.0520 vs 0.524 base, +0.0264 vs `v80`, +0.1152 on `neg_only`, `form_r1` 0.953→0.985). |
| **10** | Scaled 3,000-mol OOF meta-reranker (`v1` & `v80` `best_validation_model.pt` + `delta_to_form_max` + `ExactMolWt` + 5-fold LGBM LambdaRank & Binary) | 3,000 strictly unseen timsTOF val mols (238,217 cands, 0% overlap) | **0.7975 OOF** (Rank) / **0.7915 OOF** (Binary) vs `0.7514` 0.524 base | v10 kernel v18 COMPLETE (853s CPU, true median `ppm_err = -2.040`). Confirmed monotonic `w80` sweep (`0.5→0.7514`, `0.8→0.7761`, `0.9→0.7775`, `1.0→0.7785`). `delta_to_form_max` (within-formula isomer margin) was #1 feature in both models. Binary beat `v80` on all 3 polarity groups (`dual_mode` 0.8569, `form_r1` 0.984); LambdaRank hit 0.7975 (`pos_only` 0.7977, `neg_only` 0.6819). Saved 5-fold `.pkl` ensembles in v18 output. |
| **11** | Public 0.524 gated stack (`V66AG + VT0 + ICEBERG/GLACIER AS355 + STRAT`) + CV-verified `0.15*z(v1) + 0.85*z(v80)` neural reweight + `form_top3_z` + RDKit `ExactMolWt` timsTOF mass refinement | Validated by V10 (3,000 unseen timsTOF mols) | **0.508 PUBLIC** (ref `59448993`, rank 2483) | Kernel **v19** COMPLETE (~54 min smoke commit on T4 GPU). Regressed -0.016 vs 0.524 base (overriding `v1+v80` neural weights broke calibrated downstream thresholds, and stack lacked the 5 new `jnliang` neural scorers). Archived at [refs/v11-0508-notebook.ipynb](./refs/v11-0508-notebook.ipynb). |
| **12** | Clean SOTA base upgrade: 6-scorer `e160` (`ICEBERG + GLACIER + V10 + V9 + V7-CrossPhys + V11-IsomerCross`, plus `V7-XInst`) + Analog `TOP_NEIGHBOURS=12` (NB12) + Neural Rank-1 Swap (`C2_ARM='a'`, ICE-blind lists, 4/4 agreement, cap 15) | Verified 0.531 public benchmark | **0.531 PUBLIC** (ref `59495336`, rank 408 / 7,144) | Kernel **v20** COMPLETE (~53 min T4 GPU `smoke` commit) and scored **0.531** (+0.023, +2,075 places into Bronze / top 5.7%). |
| **13** | **Dual-Arm Neural Rank-1 Swap (`C2_ARM='ab'`)**: exact V12 Arm `a` (ICE-blind, 4/4 neural, cap 15) + **strict unanimous Arm `b`** (ICE-covered, all 4 neural scorers + every available physical simulator `ICEBERG`/`GLACIER` strictly agree `chal > lead`, `agreed >= 0.15`, `fused >= 0.40`, cap 10, disjoint from Arm `a`, safe fallback to Arm `a`) | Unit-tested locally (strict simulator-disagreement blocking verified) | **0.531 PUBLIC** (ref `59560685`) | Kernel **v21** COMPLETE (2026-12-08). Tied V12 (`0.531`): `C2_CAPS['b']=10` affected at most ~3–5 Public LB molecules, too small a blast radius to clear the 3-decimal rounding bucket (`±0.0005`). |
| **14** | **V13 + De Novo Novel-Structure & Consensus Overlay (`aideesis/casmi26-dn-model-v1`)**: Transformer MS/MS→SMILES generator (`n_samples=24`, deterministic seed, T4-safe AMP, ±10 ppm RDKit `ExactMolWt` filter, tautomer-canonical InChIKey-14 dedup, posterior `(count, max_logp)` ranking). `weak` (`restpos`): Rank 1 locked, consensus/novel hits inserted at Ranks 2–4. Non-weak (`lib < 0.825`): Ranks 1–2 locked, consensus promoted to Rank 3, up to 2 novel hits at Ranks 24–25. | Unit-tested locally (3 strata + mass filter + consensus promo verified) | **0.531 PUBLIC** (ref `59563328`) | Kernel **v22** COMPLETE (2026-12-08). Tied V12/V13 (`0.531`). Commit log diagnosis: took 329.2s for 400 mols at `n_samples=8` (high risk of hitting `DN_ABORT_H=8.85` all-or-nothing abort at `n_samples=24` on hidden rerun), and even in commit dry-run had `consensus_promoted=0` and only `52/400` (13%) ±10 ppm mass-valid hits. Drop in V15. |
| **15** | **Stratum-Aware Dual-Arm Rank-1 Unlock (`C2_ARM='ab'`) + Score-Key Dedup (dropped `dn_v14`)**: Arm `a` (ICE-blind, 4/4 neural, top-15 exact V12 + #16–25 with `agreed >= 0.05`, cap 25) + **non-weak-only unanimous Arm `b`** (ICE-covered, excludes `weak`/`restpos`, 4/4 neural `agreed >= 0.12` + all available `ICEBERG`/`GLACIER` `sim_agreed >= 0.05` + `fused >= 0.45`, cap 45) + mathematically-dominant tautomer-canonical InChIKey-14 duplicate demotion to tail. | Unit-tested locally (`weak_skipped`, simulator disagreement blocking, tail dedup verified) | **0.531 PUBLIC** (ref `59613811`) | Kernel **v23** COMPLETE (2026-12-09). Tied V12/V13/V14 (`0.531` for 4th straight sub). Commit dry-run: `would swap 3, dedup_lists 0, weak 270/400`. Post-processing swap-only tweaks have too small a Public LB blast radius (and `dedup_lists=0` because upstream already dedups) to move off 0.531. |
| **16** | **12-Architecture Orthogonal Neural-Physical Fusion (`neon17_12arch_fdb`) on 0.531 `c2a` Stack**: Exact `e160` + `NB12` + `c2a` (ICE-blind, 4/4 neural, cap 15) + `neon17_12arch_fdb` Ranks 2–25 `KEEP1` Hybrid Z-RRF (`0.75*z + 0.25*RRF_k4`, `w_log=0.31`, `alpha_jn=0.45`, `lib_shield_tau=0.80`) fusing 8 independent self-trained neural architectures (`cosmorin/casmi26-neon-3neural-scorers`: `EM-FPFormer`, `SpecConvResNet`, `CrossAttn-SpecMol v3`, `IsoSet-CrossAttn v2`, `MolGraph-2D v2`, `AtomPeak-Bridge v1`, `FragDiff-EMFormer v2`, `FragDiff-Bridge v1`) with the 4 cached `e160` neural scorers (`V10`, `V9`, `CP`, `V11`) across all `lib < 0.80` molecules. | Verified 100% code-cell SHA256 parity + 4-mol CUDA self-test (`all_eight_self_ok=true`, `n_jn4_full4=4`, `reranked=4`, `top5_changed=2`, `r1_moved=0`, `rdkit_fail=0`, `graph_fail=0`, `11.18s`) | **0.532 PUBLIC** (ref `59662182`, rank 998 / 7,333) | Kernel **v24** COMPLETE (~50 min T4 GPU commit dry-run) and scored **0.532** (+0.001 over V12–V15 `0.531`). Sits inside 1,164-team `0.532` tie wall (ranks 523–1,686) as of 2026-12-13 (~29h before Dec 14 23:59 UTC deadline; Bronze cutoff ~rank 733 / `0.533` safe, Silver `0.535`, Gold `0.554`). Next: V17 to break out of `0.532` tie wall. |
| **17** | **4-Family Reliability-Weighted Z-RRF (`KEEP1`)**: Attached `zjzdgrzh/casmi26-physbreak-isomer-v1` (`PhysBreak-IsomerNet` + `NPX`) and `saiprakashnayak/casmi26-dreamsfp-d3-full` (`DreaMSFP` with `_WinSafeUnpickler`) to V16 `c2a` stack; upgraded Cell 41 to 4-family fusion (`cosmorin-8=0.34`, `e160-4P=0.32`, `DreaMSFP=0.20`, `PhysBreak+NPX=0.14`) on Ranks 2–25 (`lib < 0.80`, `KEEP1` locked). | Passed 4-mol CUDA self-test (`r1_moved=0`) + 400-row `submission.csv` schema validation | **0.529 PUBLIC** (ref `59828117`, -0.003 vs V16) | Kernel **v27** COMPLETE and scored **0.529** (-0.003 vs V16 `0.532`). Root cause: over-diluted the proven `0.532` 12-model stack by 34% (`cosmorin-8` 0.55→0.34, `e160-4P` 0.45→0.32), gave `PhysBreak+NPX` `0.14` (3.5× higher than `verify_sub2_design.py`'s `0.04` and included spectrum-blind `NPX`), and scored `DreaMSFP` with raw unnormalized `cfp @ mol_z` at `0.20` weight. |
| **18** | **4-Family Super-Consensus Rank-1 Unlock + `PhysBreak`/`DreaMSFP` Fusion**: Promoted verified V18 (same V17 `0.34/0.32/0.20/0.14` Ranks 2–25 weights + Super-Consensus Rank-1 Unlock `cap_blind=15, cap_super=12, max_total=25` with `ICE/GL` veto + `<= 4.5 ppm` SMARTS Biotransform tail Ranks 22–25) into main notebook (`Enveda-CASMI26-Molecule-ID-Mass-Spectra.ipynb`). | Passed 7/7 acceptance checks + staging commit run (~49.6 min T4 GPU) | **0.529 PUBLIC / 0.379 PRIVATE** (best private, ref `59883097`, kernel v28) | Kernel **v28** COMPLETE and submitted `2026-12-14` (`ref 59883097`). **Best private LB score (0.379)** across all submissions; promoted as the final public version on Kaggle and GitHub. |
| **19** | **Calibrated 4-Family Z-RRF (`0.51/0.41/0.04/0.04`) + Soft-Tanimoto `DreaMSFP` + Pure `PhysBreak` + Super-Consensus Rank-1 Unlock**: Restored V16 `0.532` core weights (`cosmorin-8=0.51`, `e160-4P=0.41`), capped `DreaMSFP=0.04` (fixed with `0.50*z(fz) + 0.50*z(soft_Tanimoto)` to remove bit-density bias) and pure `PhysBreak=0.04` (dropped spectrum-blind `NPX` dilution, matching `verify_sub2_design.py`), keeping V18's Super-Consensus Rank-1 Unlock + `<= 4.5 ppm` SMARTS tail. | Cell 41 AST-verified locally; full 4-mol CUDA self-test ran on Kaggle | **0.532 PUBLIC / 0.378 PRIVATE** (ref `59889432`, kernel v30) | Kernel **v30** COMPLETE (`ref 59889432`). Matched best public LB (`0.532`) and scored `0.378` private (`-0.001` behind kernel v28's `0.379`). |

## Constraints and risks

- The test includes novel molecules, so library search alone cannot solve all cases.
- Public external data/pretrained models may be allowed but must be uploaded because Kaggle notebooks run without internet; verify the current rules first.
- Keep molecule grouping and candidate deduplication explicit; row-level validation can give misleading results.

## Sources

- [Official competition overview](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra)
- [Kaggle data/file listing](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra/data)
- Local [sample_submission.csv](./sample_submission.csv)
