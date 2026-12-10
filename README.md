
# QSAR Modeling of p53-MDM2 Inhibitors

A complete, reproducible workflow for classifying p53-MDM2 inhibitors as active or inactive from their chemical structure, in a single notebook: data download, cleaning, fingerprints and descriptors, machine learning, and clustering.

## Workflow

1. **Data collection.** IC50 values for the MDM2 target (ChEMBL ID CHEMBL5023) are downloaded from the ChEMBL REST API, or loaded from a saved export.
2. **Cleaning and labelling.** Only IC50 values in nM and above zero are kept. Values are averaged per molecule. Compounds below 32 nM are labelled active, above 64 nM inactive, and the gray zone is excluded. Structures are standardised (cleanup, largest fragment).
3. **Features.** Morgan fingerprints (radius 2, 2048 bits), Lipinski properties and RDKit 2D descriptors.
4. **Data split.** Stratified 64/16/20 train, validation and holdout split (seed 42), made before any learned step.
5. **Modeling.** Random Forest and RBF Support Vector Machine on the fingerprints, and a Random Forest on descriptors. Variance (0.01) and correlation (0.7) filters are fitted inside each cross-validation fold. Hyperparameters are tuned by 5-fold CV on the training set only, scored by ROC-AUC.
6. **Evaluation.** Accuracy, balanced accuracy, precision, recall, F1, MCC, ROC-AUC and average precision on validation and holdout.
7. **Clustering.** Butina clustering (Tanimoto distance), K-Means on PCA-reduced fingerprints, a PCA plot, and a Random Forest check on held-out clusters.

## Reproduced results (fingerprint models, holdout, n = 822)

| Model | Accuracy | ROC-AUC |
|---|---|---|
| Random Forest | 0.8771 | 0.9247 |
| SVM (C=10, gamma=0.01) | 0.8844 | 0.9167 |

The notebook prints these next to the values from earlier runs of this project.

## How to run

1. Open `p53_mdm2_qsar_full_pipeline.ipynb` in Google Colab or Jupyter.
2. Run all cells in order.
3. By default the data are downloaded from ChEMBL. To reuse a saved export, set `ARGS = ['--raw-csv', 'Data/a_P53_bioactivity_data_raw.csv']` in the last cell. For a quick test, add `'--quick'`.

## Outputs

Results are written to `outputs/`: metrics, predictions, split manifest, search results, cluster assignments and the PCA plot.

## Repository structure

- `p53_mdm2_qsar_full_pipeline.ipynb`: the full pipeline
- `Data/`: saved ChEMBL export
- `outputs/`: results of a run

## Limitations

- The split is random, so similar compounds can fall on both sides. The cluster-held-out check is a stricter test, but a full scaffold-split study is still needed before claiming generalisation to new chemical series.
- IC50 values are averaged per molecule, and assay type and measurement relation are not used.
- The descriptor model and the clustering are exploratory additions.

## Tools and libraries

Python, RDKit, scikit-learn, pandas, NumPy, Matplotlib
