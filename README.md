# Enveda CASMI26: Molecule ID From Mass Spectra

Solution repository for the [Enveda CASMI26 Molecule ID From Mass Spectra](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra) Kaggle competition (Metric: **MRR@25**).

This repository publishes **Version 28 (V18)** — our best Private Leaderboard submission (**0.379 Private / 0.529 Public**, submission ref `59883097`).

## Links

- **Public Kaggle Notebook:** [basselashraf/enveda-casmi26-molecule-id-mass-spectra](https://www.kaggle.com/code/basselashraf/enveda-casmi26-molecule-id-mass-spectra)
- **Competition:** [Enveda CASMI26 Molecule ID From Mass Spectra](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra)

## Approach Overview (V18 / Kaggle Kernel v28)

1. **Candidate Generation & Base Stack (`e160` + `NB12`)**:
   - Multi-source candidate retrieval (spectral library, COCONUT, ChEBI/LIPID MAPS/PubChemLite, PubChem screening) with analog propagation (`TOP_NEIGHBOURS=12`) and 6-scorer physical/neural base (`ICEBERG`, `GLACIER`, `V10`, `V9`, `V7-CrossPhys`, `V11-IsomerCross`, plus `V7-XInst`).
2. **4-Family Reliability-Weighted Z-RRF (Ranks 2–25, `lib < 0.80`)**:
   - Fuses 4 orthogonal model families: `cosmorin-8` (`0.34`), `e160-4P` (`0.32`), `DreaMSFP` (`0.20`), and `PhysBreak-IsomerNet + NPX` (`0.14`) with `w_log = 0.31`.
3. **Super-Consensus Rank-1 Unlock (Ranks 2–5, `lib < 0.80`)**:
   - **Track A (`blind_vetoed`, cap 15):** ICE-blind 4/4 `e160-4P` agreement with cross-family veto (`cosmorin-8`, `DreaMSFP`, `PhysBreak`).
   - **Track B (`super_consensus`, cap 12, total ≤ 25):** Unanimous 4-family agreement above calibrated margins with `ICEBERG`/`GLACIER` non-veto.
4. **Diagnostic-Gated Biotransform Tail**:
   - Injects up to 4 PhysBreak+NPX ranked `<= 4.5 ppm` 1-step SMARTS regioisomers into tail slots `22–25` for weak-group molecules while preserving Ranks `1–21`.

## Final Submissions Summary

| Run | Kernel | Description | Public MRR@25 | Private MRR@25 |
|---|---:|---|---:|---:|
| **V18 (Best Private)** | **v28** | 4-Family Z-RRF + Super-Consensus Rank-1 Unlock + 4.5 ppm SMARTS tail | **0.529** | **0.379** |
| V19 | v30 | Calibrated 4-Family Z-RRF (`0.51/0.41/0.04/0.04`) + Soft-Tanimoto DreaMSFP + Pure PhysBreak | 0.532 | 0.378 |
| V15 | v23 | Stratum-aware Dual-Arm Rank-1 Unlock + score-key dedup tail | 0.531 | 0.373 |
| V17 | v27 | 4-Family reliability-weighted Z-RRF (`KEEP1`) | 0.529 | 0.372 |
| V16 | v24 | 12-Architecture `neon17_12arch_fdb` Ranks 2–25 `KEEP1` fusion | 0.532 | 0.370 |
| V12 | v20 | 6-scorer `e160` + `NB12` + Neural Rank-1 Swap (`c2a`) | 0.531 | 0.364 |
| V5 | v5 | First mass-filter NN retrieval baseline | 0.140 | 0.154 |

See [progress.md](./progress.md) for the full experiment log.

## Files

- `Enveda-CASMI26-Molecule-ID-Mass-Spectra.ipynb` — Final V18 (Kaggle kernel v28) notebook.
- `kernel-metadata.json` — Kaggle kernel metadata and attached dataset/kernel sources.
- `progress.md` — Full experiment log and competition notes.
- `sample_submission.csv` — Competition sample submission schema.
