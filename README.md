
# Protein Family Feature Matrix and Collinearity Analysis

## Biological Question
Before building a machine learning model for protein family classification or enzyme function prediction, what is the collinearity structure among sequence-derived physicochemical features, and how do homologs cluster in feature space?

## Dataset
- **20 cytochrome c protein sequences** across diverse eukaryotic species (vertebrates, insects, plants, fungi).
- **25 sequence-derived features** per protein:
  - 5 global physicochemical properties: molecular weight, theoretical pI, instability index, GRAVY, aromaticity.
  - 20 amino acid percentage frequencies (`pct_A` to `pct_Y`).

## Method
1. Extracted 25 features from FASTA sequences using Biopython (`ProteinAnalysis`).
2. Computed the pairwise Pearson correlation matrix across all 25 features using NumPy (`np.corrcoef`).
3. Visualized collinearity using a `matplotlib` heatmap (`RdBu_r` colormap).
4. Standardized the features (`StandardScaler`) and performed Principal Component Analysis (PCA) into 2D space using `scikit-learn`.

## Key Findings
### 1. Strong Feature Collinearity (Redundancy)
Many amino acid frequencies and physicochemical properties are strongly correlated (|r| > 0.7):
- `pct_A` vs `pct_K`: **r = -0.89** (strong negative correlation)
- `pct_I` vs `pct_K`: **r = +0.85** (strong positive correlation)
- `pct_A` vs `pct_P`: **r = +0.79**
- `instability_index` vs `pct_S`: **r = +0.76**
- `molecular_weight` vs `pct_G`: **r = -0.76**
- `pI` vs `pct_V`: **r = +0.67**; `pI` vs `pct_D`: **r = -0.65**

### 2. Dimensionality Reduction & Clustering (PCA)
- **PC1 explains 34.5%** of the variance; **PC2 explains 16.3%** (cumulative **50.8%**).
- **Vertebrates** (Human, Rhesus monkey, Dog, Whale, Rabbit, Pig/cow/sheep, Chicken/turkey, Penguin, Pekin duck, Snapping turtle) cluster tightly on the right side (positive PC1, near-zero PC2).
- **Fungi** (*Candida*, *Bakers yeast*, *Neurospora*) cluster at the bottom-left (negative PC1 and negative PC2).
- **Plant** (*Wheat*) is an outlier far to the left (PC1 ~ -7.5).
- **Insects** (*Screwworm fly*, *Silkworm moth*) and **Tuna** separate upward along positive PC2.

## Takeaway
Because multiple sequence-derived features carry redundant information (e.g., amino acid percentages strongly anti-correlated with one another), **feature selection or dimensionality reduction is necessary** before training an enzyme function or protein family prediction model to avoid multicollinearity and improve interpretability.

## Repository Files
- `family_features.py` — Python script for feature extraction, correlation matrix, and PCA plotting.
- `family_features_analysis.ipynb` — Jupyter notebook version of the analysis.
- `feature_matrix.csv` — 20 sequences × 25 features table.
- `results/correlation_heatmap.png` — Heatmap of pairwise Pearson correlations.
- `results/pca_scatter.png` — 2D PCA projection of the 20 sequences.
