<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/banner-light.svg" />
  <img alt="ENVEDA CASMI26 — Neo-Pharaonic Cyber-Cartouche" src="./.github/assets/banner-dark.svg" width="100%" />
</picture>

<br />

![Python](https://img.shields.io/badge/Python-Cheminformatics-0d1017?style=for-the-badge&labelColor=d4a843&logoColor=0d1017&logo=python)
![MS/MS](https://img.shields.io/badge/MS/MS-Mass%20Spectra-0d1017?style=for-the-badge&labelColor=d4a843&logoColor=0d1017&logo=jupyter)
[![Kaggle](https://img.shields.io/badge/Kaggle-CASMI%202026-0d1017?style=for-the-badge&labelColor=d4a843&logoColor=0d1017&logo=kaggle)](https://www.kaggle.com/basselashraf)
[![Portfolio](https://img.shields.io/badge/Portfolio-bassel1000.github.io-0d1017?style=for-the-badge&labelColor=d4a843&logoColor=0d1017&logo=google-chrome)](https://bassel1000.github.io/)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/plaque-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/plaque-light.svg" />
  <img alt="Machine learning pipeline for de novo small-molecule identification from tandem mass spectrometry (MS/MS) spectra." src="./.github/assets/plaque-dark.svg" width="100%" />
</picture>

<p>
  <a href="#overview"><b>I · Overview</b></a> ·
  <a href="#links"><b>II · Links</b></a> ·
  <a href="#approach-overview-v18-ka"><b>III · Approach</b></a> ·
  <a href="#final-submissions-summar"><b>IV · Final</b></a> ·
  <a href="#files"><b>V · Files</b></a>
</p>

</div>

<br />

<a id="overview"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-overview-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-overview-light.svg" />
  <img alt="I · Overview" src="./.github/assets/sec-overview-dark.svg" width="100%" />
</picture>

Solution repository for the [Enveda CASMI26 Molecule ID From Mass Spectra](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra) Kaggle competition (Metric: **MRR@25**).

This repository publishes **Version 28 (V18)** — our best Private Leaderboard submission (**0.379 Private / 0.529 Public**, submission ref `59883097`).

<br />

<a id="links"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-links-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-links-light.svg" />
  <img alt="II · Links" src="./.github/assets/sec-links-dark.svg" width="100%" />
</picture>

- **Public Kaggle Notebook:** [basselashraf/enveda-casmi26-molecule-id-mass-spectra](https://www.kaggle.com/code/basselashraf/enveda-casmi26-molecule-id-mass-spectra)
- **Competition:** [Enveda CASMI26 Molecule ID From Mass Spectra](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra)

<br />

<a id="approach-overview-v18-ka"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-approach-overview-v18-ka-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-approach-overview-v18-ka-light.svg" />
  <img alt="III · Approach Overview (V18 / Kaggle Kernel..." src="./.github/assets/sec-approach-overview-v18-ka-dark.svg" width="100%" />
</picture>

1. **Candidate Generation & Base Stack (`e160` + `NB12`)**:
   - Multi-source candidate retrieval (spectral library, COCONUT, ChEBI/LIPID MAPS/PubChemLite, PubChem screening) with analog propagation (`TOP_NEIGHBOURS=12`) and 6-scorer physical/neural base (`ICEBERG`, `GLACIER`, `V10`, `V9`, `V7-CrossPhys`, `V11-IsomerCross`, plus `V7-XInst`).
2. **4-Family Reliability-Weighted Z-RRF (Ranks 2–25, `lib < 0.80`)**:
   - Fuses 4 orthogonal model families: `cosmorin-8` (`0.34`), `e160-4P` (`0.32`), `DreaMSFP` (`0.20`), and `PhysBreak-IsomerNet + NPX` (`0.14`) with `w_log = 0.31`.
3. **Super-Consensus Rank-1 Unlock (Ranks 2–5, `lib < 0.80`)**:
   - **Track A (`blind_vetoed`, cap 15):** ICE-blind 4/4 `e160-4P` agreement with cross-family veto (`cosmorin-8`, `DreaMSFP`, `PhysBreak`).
   - **Track B (`super_consensus`, cap 12, total ≤ 25):** Unanimous 4-family agreement above calibrated margins with `ICEBERG`/`GLACIER` non-veto.
4. **Diagnostic-Gated Biotransform Tail**:
   - Injects up to 4 PhysBreak+NPX ranked `<= 4.5 ppm` 1-step SMARTS regioisomers into tail slots `22–25` for weak-group molecules while preserving Ranks `1–21`.

<br />

<a id="final-submissions-summar"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-final-submissions-summar-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-final-submissions-summar-light.svg" />
  <img alt="IV · Final Submissions Summary" src="./.github/assets/sec-final-submissions-summar-dark.svg" width="100%" />
</picture>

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

<br />

<a id="files"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-files-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-files-light.svg" />
  <img alt="V · Files" src="./.github/assets/sec-files-dark.svg" width="100%" />
</picture>

- `Enveda-CASMI26-Molecule-ID-Mass-Spectra.ipynb` — Final V18 (Kaggle kernel v28) notebook.
- `kernel-metadata.json` — Kaggle kernel metadata and attached dataset/kernel sources.
- `progress.md` — Full experiment log and competition notes.
- `sample_submission.csv` — Competition sample submission schema.

<br />

<div align="center">

<a href="https://bassel1000.github.io/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/footer-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./.github/assets/footer-light.svg" />
    <img alt="Crafted in Egypt · bassel1000.github.io" src="./.github/assets/footer-dark.svg" width="100%" />
  </picture>
</a>

</div>
