# Physics-Guided Gaussian Process Surrogate Modeling for Cryogenic Dielectric Deep Trench Etching
 [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yimingz96/AI4Semi-course-project/blob/main/notebooks/cryo_etch_surrogate.ipynb)

**Course Project — AI for Semiconductors (Georgia Institute of Technology)**  
**Author:** Yiming (`yimingz96`)

## Overview
High-aspect-ratio (HAR) cryogenic SiO2 deep trench etching requires tight control between competing **pinch-off** (over-passivation) and **barrel bowing** (under-passivation / grazing-ion scattering) failure modes. Feature-scale 2D ViennaPS ray-tracing takes ~15 s/run (~35 s on refined meshes), making dense 6D process-window mapping and inverse optimization impractical.

This repository implements an end-to-end **continuous-first ARD Gaussian Process + Monte Carlo surrogate**, **Kriging Believer active learning**, and an interactive **two-tab Gradio v3 studio** (`11.4 ms` forward screening, `1.15 s` fixed-CD inverse recipe design) with on-demand live ViennaPS verification.

## Key Results
* **Unseen ID Classification (`n = 64`):** `0.947` Macro-F1 (`v3`, `n = 152` train) vs. `0.222` (1D physics rule) and `0.844` (ExtraTrees); **13/13 pinch-offs caught** at the 5% asymmetric risk screen with **0 false alarms** (`Pinch-AUC = 1.000`).
* **Sub-Grid Continuous Fidelity:** `final_depth` $R^2 = 0.9955$ (`12.1 nm` MAE vs. `25 nm` grid spacing), `cd_bias_ratio` $R^2 = 0.9711$, `necking_ratio` $R^2 = 0.9196$, `bowing_ratio` $R^2 = 0.9054$, nominal `taper_angle_deg` MAE = `0.40°`.
* **Active Learning (`v2 -> v3`, +24 Kriging Believer runs):** Reduced frozen HAR/deep OOD MAE by **39.2%** (depth), **35.7%** (CD bias), and **24.0%** (bowing).
* **Closed-Loop Inverse Design (Live ViennaPS Verified):** Nominal vertical channels verified at `CD = 0.36 µm` (`1.319 µm`, `90.74°`), `0.22 µm` (`AR = 5.65`, `91.18°`, `bow = 1.143`), and `0.18 µm` (`AR = 4.89`, `91.6°`, `bow = 1.14`).
* **Cryo Process Insights:** Above ~450 V RF bias, depth decouples (ion-limited) from sidewalls (passivation-limited along a diagonal `T_sub`–passivant corridor). Cooling `-25 °C -> -90 °C` at `CD = 0.26 µm` reduces optimal passivant demand by **50.5%** with `0%` pinch-off risk and `89.8%–93.6%` yield under realistic tool drift.

## Repository Structure
```text
├── notebooks/
│   └── cryo_etch_surrogate.ipynb          # Full ViennaPS, GP-MC, active learning & Gradio v3 pipeline
├── data/                                  # 248 ViennaPS simulation runs + ablation/Pareto CSVs
├── models/                                # Trained v2 (n=128) & v3 (n=152) ARD GP joblib bundles
├── figures/                               # Exported 300-DPI benchmark, process window & audit figures
├── reports/                               # Final 3-page report & presentation slides
├── requirements.txt
└── README.md
```

## Quick Start (Google Colab)
1. Open `notebooks/cryo_etch_surrogate.ipynb` in Google Colab.
2. Install dependencies (`pip install -r requirements.txt`) and load `models/cryo_etch_surrogate_v3.joblib` to launch the two-tab Gradio screener and fixed-CD inverse designer immediately without regenerating the 248 simulations.
