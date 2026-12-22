# Multiscale Connectome-Based Modeling of CPEB3 and CPEB4 Dysregulation in Autism

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Complete, self-contained, and deterministic computational reproducibility package for multiscale connectome-based modeling of **CPEB3** and **CPEB4** post-transcriptional dysregulation across non-epileptic and epileptic autism spectrum disorder (ASD) phenotypes.

> **Peer-Review Notice:** This repository contains all code, processed empirical data, verified simulation outputs, and publication figures. Manuscript files are intentionally excluded while the article is under peer review.

---

## Scientific Framework Overview

The pipeline integrates four coupled biological scales:
1. **Molecular Scale**: Empirical Fisher's exact enrichment of curated *CPEB3* and *CPEB4* mRNA targets across excitatory ($G_E$), inhibitory ($G_I$), and structural/trophic ($G_S$) ASD/DEE gene modules, yielding data-derived synaptic transfer weights ($\gamma_S = 0.4316$, $\kappa_E = 0.4500$, $\kappa_I = 0.4529$, $\delta_E = 0.1130$, $\delta_I = 0.0640$).
2. **Anatomical & Transcriptomic Scale**: 70-node human corticothalamic structural connectome (Hagmann/TVB 68-region Desikan–Killiany DTI + bilateral thalamus) weighted by empirical *CPEB3* and *CPEB4* gradients from **3,702 Allen Human Brain Atlas (AHBA) samples** across 6 adult human donors.
3. **Mesoscopic Delay-Coupled Dynamics**: 4-population Jansen–Rit / Wendling neural mass model with empirical axonal conduction delays ($v = 8.0\text{ m s}^{-1}$), sweeping a $35 \times 35$ ($1{,}225$-state) bifurcation plane over $(\alpha_{\text{CPEB4}}, \beta_{\text{CPEB3}}) \in [0, 1]^2$.
4. **Macroscopic EEG, Bayesian Digital Twin & *In Silico* Trials**: 64-channel 3-shell forward EEG lead-field projection, FOOOF-style aperiodic $1/f$ exponent ($\chi$), alpha wPLI, structure–function coupling ($\rho_{\text{SF}}$), amortized Simulation-Based Inference (SBI) inversion on an independent held-out cohort ($n = 135$), and paired *in silico* precision clinical trials ($n = 45$ per phenotype across 4 therapeutic arms).

---

## Repository Structure

```text
cpeb3-cpeb4-multiscale-connectome/
├── README.md
├── LICENSE
├── CITATION.cff
├── .zenodo.json
├── requirements.txt
├── environment.yml
├── data/
│   ├── DATA_PROVENANCE.md
│   └── processed/
│       ├── ahba_cpeb3_cpeb4_70nodes.csv
│       ├── connectome_70nodes.npz
│       ├── target_enrichment.csv
│       └── transfer_weights.json
├── src/
│   ├── 01_prepare_real_data.py
│   ├── 02_run_full_pipeline.py
│   ├── 03_postprocess_and_verify.py
│   └── 04_generate_figures.py
├── results/
│   ├── bifurcation_grid_35x35.csv
│   ├── cohort_qeeg_signatures.csv
│   ├── cohort_group_statistics.csv
│   ├── robustness_controls.csv
│   ├── sbi_digital_twin_inversion.csv
│   ├── insilico_clinical_trials.csv
│   ├── trial_efficacy_summary_v2.csv
│   ├── master_summary.json
│   └── forward_eeg_headmodel.npz
├── figures/
│   ├── Figure1_Multiscale_Framework_Data.{png,pdf}
│   ├── Figure2_Bifurcation_Phase_Diagram.{png,pdf}
│   ├── Figure3_Cohort_qEEG_Validation.{png,pdf}
│   ├── Figure4_Bayesian_Digital_Twin_SBI.{png,pdf}
│   └── Figure5_InSilico_Precision_Trials.{png,pdf}
└── scripts/
    └── verify_reproducibility.py
```

---

## Installation

### Option A: `pip`
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Option B: `conda`
```bash
conda env create -f environment.yml
conda activate cpeb3-cpeb4-connectome
```

---

## Quick Verification (< 2 seconds)

Verify data integrity, numerical consistency with `results/master_summary.json`, deterministic seed policy, and figure completeness:

```bash
python3 scripts/verify_reproducibility.py
```

---

## Full End-to-End Reproduction

To re-fetch public databases, re-run all five simulation modules (~6 minutes on 1 CPU core), and regenerate all five publication figures:

```bash
python3 src/01_prepare_real_data.py
python3 src/02_run_full_pipeline.py
python3 src/03_postprocess_and_verify.py
python3 src/04_generate_figures.py
```

---

## Deterministic Random Seed Policy

All stochastic modules use explicit, documented prime- and year-derived seeds for bitwise reproducibility:
- `MASTER_SEED = 202607`
- `ENSEMBLE_SEEDS = [1009, 1013, 1019, 1021, 1031]`
- `TEST_SEED = 314159` (independent SBI held-out cohort)
- `TRIAL_SEED = 271828` (*in silico* precision clinical trials)
- `BOOT_SEED = 1729` (1,000-bootstrap ROC-AUC and spatial permutation nulls)

---

## License

Released under the [MIT License](LICENSE).
