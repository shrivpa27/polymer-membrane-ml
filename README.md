# polymer-membrane-ml

**Can physics-guided machine learning predict CO₂/CH₄ membrane selectivity, and rank
virtual polymer candidates?**

Final project for CHEM 452 / CHBE 594(Data Science for Chemistry and Engineering), UIUC, Spring 2026

## Final result

XGBoost on Morgan fingerprints (RDKit) plus physics descriptors (kinetic diameter, critical
temperature, polarizability) predicts log-selectivity with **test R² = 0.937**
(RF baseline 0.935), using **GroupShuffleSplit by polymer SMILES**. Performed over 1,513 training samples
across 545 unique polymers and 383 test samples, with a **verified zero polymer overlap**.
Per gas pair: CO₂/CH₄ with 0.857, CH₄/N₂ with 0.710, CO₂/N₂ with 0.624.

A fingerprint-only ablation reaches just test R² = 0.048 (XGBoost) / 0.055 (RF). 
Adding gas-physics descriptors lifts the physics-guided train/test model to R² = 0.828
(CV 0.79 ± 0.10), and the whole-dataset refit to 0.937.

Partial Spearman correlations with bootstrap CIs give **mixed** diffusion/solubility
attribution for all three pairs (overlapping CIs): see results/mechanism_summary.csv.

The trained model screens virtual libraries B/C/D. The top-20 candidates per gas pair are stored in the results directory.

![parity](figures/parity_plot_xgb_tuned.png)

## Results at a glance

| configuration | model | test R² | CV R² |
|---|---|---|---|
| fingerprint-only (ablation) | XGBoost | 0.048 | -- |
| fingerprint-only (ablation) | RF | 0.055 | -- |
| physics-guided (train/test) | XGBoost | 0.828 | 0.792 ± 0.095 |
| physics-guided (train/test) | RF | 0.820 | 0.788 ± 0.089 |
| physics-guided (whole-dataset refit) | XGB tuned | 0.937 | 0.938 ± 0.015 |


## Data (not stored in this repo)

See docs/data_sources.md and data/README.md. Only gas_properties.csv is committed.

## Methods

Morgan fingerprints + per-gas physical descriptors; XGBoost vs random forest;
GroupShuffleSplit by SMILES (leakage check asserted); RandomizedSearchCV tuning on training
only; partial Spearman with bootstrap CIs; whole-dataset refit → virtual screening. Seed = 42.

## Run it

```bash
conda create -n membranes python=3.11 -y && conda activate membranes
pip install -r requirements.txt
# place data files per data/README.md, then run notebooks 01 → 04 in order
```

## Repo map

| path | contents |
|---|---|
| notebooks/01–04 | dataset build → fingerprint baseline → physics model + screening → mechanism |
| results/ | metrics, CV folds, top-20 candidates, mechanism summary |
| figures/ | parity, model comparison, feature importance |
| report/final_report.pdf | written report |
| docs/ | data provenance, team contributions, AI disclosure |

## Caveats

- Selectivity is easier to predict than absolute permeability
- Screening hits are in silico predictions; synthesizability, membrane processability, and physical aging require experimental validation
- Mechanism attribution is correlational; CIs overlap for all pairs

## License

Code: MIT. Data not included; remains under original sources' terms.
