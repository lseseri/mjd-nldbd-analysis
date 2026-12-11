# DSC 291 Final Project: Majorana Neutrinoless Double-Beta Decay Analysis

This repository contains the statistical analysis and prediction artifacts for our DSC 291 final project searching for neutrinoless double-beta decay ($\text{NLDBD}$) using Majorana Demonstrator waveform data.

## Repository Contents

* **`MJD_analysis.ipynb`** — Main analysis notebook covering reconstructed energy spectra, classification threshold evaluation, energy peak calibration and $\text{NLDBD}$ signal PDF modeling ($2039\,\text{keV}$), component template fitting, Frequentist profile likelihood and Bayesian MCMC upper limits, and background-only Monte Carlo sensitivity studies.
* **`DSC291_Final_Project.md`** — Project notes/documentation for the final project.
* **`final_cohort_indices.npz`** — Saved index arrays defining the event cohorts (`A`, `B`, `C`, and `Target`) used in the statistical analysis.
* **`final_project_predictions.npy`** — Combined prediction array (`(2, N)` format: row 0 classification scores, row 1 reconstructed energies in $\text{keV}$).
* **`final_project_predictions_cla.npy`** — Best classification score predictions array.
* **`final_project_predictions_reg.npy`** — Best reconstructed energy ($\text{keV}$) predictions array.
* **`DSC291_Midterm_Project.ipynb`** - Waveform classification and energy reconstruction notebook producing predictions used in `MJD_analysis.ipynb`.  

## Pipeline Overview

1. **Energy Spectra & Calibration:** Inspect reconstructed energy distributions across cohorts and calibrate peak position/resolution using reference peaks ($\text{DEP}$ at $\sim 1592\,\text{keV}$, $\text{SEP}$ at $\sim 2103\,\text{keV}$, and $\text{FEP}$ at $\sim 2615\,\text{keV}$) to parameterize the $2039\,\text{keV}$ signal model.
2. **Classification & Filtering:** Evaluate $\text{TPR}$ and $\text{FPR}$ across score thresholds using calibration proxies and apply the selection cut and energy window to construct post-cut component PDFs and target histograms.
3. **Template Fit & Limits:** Fit component templates via Poisson maximum likelihood to estimate pre- and post-cut event counts, and compute $90\%$ upper limits and expected sensitivities via Frequentist profile likelihood and Bayesian posterior sampling.

## Authors

* Jas Sandhu
* Leah Seseri
* Katelyn Wong