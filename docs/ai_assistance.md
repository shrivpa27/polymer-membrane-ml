# AI-assistance disclosure
CHEM 452 / CHBE 594, Spring 2026. Tool: Google Antigravity.

## What was AI-assisted
Skeleton code for the synthetic-screening pipeline: loading the hypothetical libraries,
RDKit SMILES validation, Morgan featurization + gas-descriptor merging, and the
pre-trained-XGBoost prediction / top-20 ranking loop.

## What I did
Chose the feature set and gas descriptors, set the validation rules, ran the screening on
libraries B/C/D, interpreted the rankings, and wrote the report sections for this part.

## How I verified it
- RDKit rejected invalid SMILES (logged to invalid_smiles_datasetB.csv).
- Confirmed zero polymer overlap between train and test (GroupShuffleSplit by SMILES).
- Reproduced identical outputs at seed 42.
- Sanity-checked the top-20 rankings against known high-free-volume motifs.
