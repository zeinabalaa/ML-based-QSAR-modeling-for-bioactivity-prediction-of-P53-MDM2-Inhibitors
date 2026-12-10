# QSAR Modeling of p53-MDM2 Inhibitors

A complete, reproducible workflow for classifying p53-MDM2 inhibitors as active or inactive from their chemical structure, in a single notebook: data download, cleaning, fingerprints and descriptors, machine learning, and clustering.

## Background: p53, MDM2 and drug design

p53 is a transcription factor that responds to DNA damage and oncogenic stress by arresting the cell cycle, triggering repair, or driving the cell into apoptosis or senescence. Loss of p53 function is one of the most common events in human cancer.

MDM2 controls p53 by binding its transactivation domain and acting as an E3 ubiquitin ligase that targets p53 for proteasomal degradation. In many tumours p53 itself is wild type but MDM2 is amplified or overexpressed, so p53 is present but functionally suppressed.

This makes the p53-MDM2 interaction a drug-design target. A small molecule that occupies the p53-binding pocket of MDM2 displaces p53, stabilises it, and restores its tumour-suppressive activity. The Nutlins, a class of cis-imidazoline inhibitors of this interaction, showed that the pocket is druggable, and MDM2 inhibitors have since moved into clinical evaluation.

Ranking compounds for synthesis in this area needs a way to prioritise structures before they are made. This project builds a reproducible QSAR classifier that predicts, from structure alone, whether a compound reaches the potency threshold defined below, so that it can serve as a design filter.

## Workflow

1. **Data collection.** IC50 values for the MDM2 target (ChEMBL ID CHEMBL5023) are downloaded from the ChEMBL REST API, or loaded from a saved export.
2. **Cleaning and labelling.** Only IC50 values in nM and above zero are kept. Values are averaged per molecule. Compounds below 32 nM are labelled active, above 64 nM inactive, and the gray zone is excluded. Structures are standardised (cleanup, largest fragment).
3. **Features.** Morgan fingerprints (radius 2, 2048 bits), Lipinski properties and RDKit 2D descriptors.
4. **Data split.** Stratified 64/16/20 train, validation and holdout split (seed 42), made before any learned step.
5. **Modeling.** Random Forest and RBF Support Vector Machine on the fingerprints, and a Random Forest on descriptors. Variance (0.01) and correlation (0.7) filters are fitted inside each cross-validation fold. Hyperparameters are tuned by 5-fold CV on the training set only, scored by ROC-AUC.
6. **Evaluation.** Accuracy, balanced accuracy, precision, recall, F1, MCC, ROC-AUC and average precision on validation and holdout.
7. **Clustering.** Butina clustering (Tanimoto distance), K-Means on PCA-reduced fingerprints, a PCA plot, and a Random Forest check on held-out clusters.

## Reproduced results (fingerprint models, holdout, n = 822)

| Model | Accuracy | Balanced accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|---|
| Random Forest | 0.8771 | 0.8546 | 0.8692 | 0.9454 | 0.9057 | 0.9247 |
| SVM (C=10, gamma=0.01) | 0.8844 | 0.8637 | 0.8773 | 0.9474 | 0.9110 | 0.9167 |

Both models recover about 95% of the active compounds, while flagging 22-24% of the inactive ones as active. That trade-off is deliberate for virtual screening, where missing an active compound costs more than carrying an extra candidate forward.

A Random Forest on the physicochemical descriptors alone reaches ROC-AUC 0.9252 on the same holdout, comparable to the fingerprint models.

The notebook prints these values next to the ones from earlier runs of this project.

## Figures

![PCA of the chemical space](images/pca_overview.png)

![Functional groups and Murcko scaffolds](images/functional_groups.png)

![Clustering overview](images/clustering_overview.png)

![Model performance](images/model_performance.png)

## How to run

1. Open `p53_mdm2_qsar_full_pipeline.ipynb` in Google Colab or Jupyter.
2. Run all cells in order.
3. By default the data are downloaded from ChEMBL. For a quick test, add `'--quick'` to the arguments in the last cell.

## Outputs

Metrics, predictions, split manifest, cluster assignments and search results are written to `outputs/`. Figures are written to `images/`.

## Repository structure

- `p53_mdm2_qsar_full_pipeline.ipynb`: the full pipeline
- `images/`: figures produced by the notebook
- `outputs/`: results of a run

## Limitations

- The split is random, so similar compounds can fall on both sides. The cluster-held-out check is a stricter test, but a full scaffold-split study is still needed before claiming generalisation to new chemical series.
- IC50 values are averaged per molecule, and assay type and measurement relation are not used.
- The descriptor model and the clustering are exploratory additions.

## Tools and libraries

Python, RDKit, scikit-learn, pandas, NumPy, Matplotlib
