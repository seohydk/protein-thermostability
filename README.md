# ESM-2 embeddings predict protein thermostability nearly three times better than amino acid composition

Predicting measured melting temperature from protein sequence, comparing ESM-2 embeddings against an amino acid composition baseline on FLIP's meltome benchmark,

## Results

All four rows share one test set (~330 proteins from a subsample of 3000 proteins), so they are directly comparable to one another. 

| Model | MAE (°C) | R² | alpha |
| --- | --- | --- | --- |
| Mean Prediction (floor) | 7.6993 | -0.000 | - |
| Composition + ridge | 7.3426 | 0.2462 | 100.0 |
| ESM-2 35M + ridge | 5.4718 | 0.5945 | 1000.0 |
| ESM-2 650M + ridge | 4.5414 | 0.7116 | 1000.0 |

Composition improves on guessing the average by 0.36 °C. ESM-2 650M embeddings improve on it by 2.23 °C, roughly six times as much, and explains 71% of the variance compared to composition's 25%.

On the full dataset (27951 sequences), the composition baseline gives an MAE of 7.5553 and an R² value of 0.2988 against a floor MAE of 8.1365 and R² value of -0.0008. MAE is not comparable across the two dataset sizes because the test proteins differ. 

## The Question

I compared ESM-2 embeddings against amino acid composition for predicting protein melting temperature.

The experiment has three levels of information about each protein:

1. **Nothing** - predict the training average for each protein
2. **Composition only** - the fraction of each of the 20 amino acids, with order discarded entirely.
3. **Sequence in context** - ESM-2's embeddings, which reads the amino acid residues in order

Composition is the right comparison because it is the cheapest featurization that still uses the sequence. The gap between it and ESM-2 therefore isolates the value of contextual information.

## Data

[FLIP](https://github.com/J-SNACKKB/FLIP), `splits.meltome`, mixed split. The underlying measurements are the Meltome Atlast (Jarzab et al., *Nature Methods* 2020), which determined melting temperatures across 13 species by heating proteomes and using mass spectrometry to detect what proteins unfolded at various temperatures. Species include mesophiles, thermophiles, etc., so the target range is wide. 

```bash
curl -L -o splits.zip \
  https://github.com/J-SNACKKB/FLIP/raw/main/splits/meltome/splits.zip
unzip splits.zip
```

Columns: `sequence`, `target` (melting temperature in °C), `set`
(train/test), `validation` (flag marking a held-out subset of train).

**Why this split.** Protein datasets often contain homologues that can land on opposite sides of a split. This can cause the model to essentially memorize one and grade on its homologue, which can artificially inflate scores. FLIP clusters sequences at 20% identity with MMseqs2 and splits the *clusters* 80/20 rather than splitting the sequences individually. Furthermore, since protein family sizes vary greatly, the mixed split assigns only the single most typical sequence from the clusters chosen for testing into the test set and places the rest in the training set, preventing one large protein family from dominating the test set. FLIP recommends this split as it mimics real-world biological discovery where scientists want a model to be able to predict on distantly related proteins given a model trained on known proteins. FLIP also includes weaker splits for contrast. 

Set sizes after cleaning: 22335 train, 2482 validation, 3134 test, totaling 27951. Embedding runs used a random 3000-protein subsample (`random_state=0`), resulting in 330 test proteins. 

## Method

**Composition features.** For each sequence, the fraction of residues that are each of the 20 standard amino acids (20 features per protein). Order is not considered under this featurization. 

**Embeddings.** ESM-2 was used. Each sequence was tokenized, truncated at 1022 residues (`max_length=1024` including the start and end tokens), and passed through the model. The final hidden states were mean-pooled over real residue positions only, excluding padding and the start and end tokens using an attention mask.

Two models were used:

- `facebook/esm_t12_35M_UR50D` --> 480 dimensions
- `facebook/esm2_t33_650M_UR50D` --> 1280 dimensions

**Regression.** Features were standardized with `StandardScaler`. `RidgeCV` was used for the composition features because the 20 composition fractions sum to 1. This means that the features are multicollinear, which destabilizes ordinary least squares. `RidgeCV` was also used for the embedding models because they either have 480 or 1280 features against ~2700 training rows, which can lead to overfitting and destabilizes OLS. 

**Protocol.** Variants (composition with and without sequence length, ridge against plain linear regression) were compared on the validation split. The chosen variant was then refit on train plus validation and scored once on test. Test was not used for any selection decision. 

## What I found 

**Information beyond composition carries most of the signal.** Composition explains about a quarter of the variance in melting temperature, whereas the ESM-2 650M model explains over 70%. 

**Model scale helps.** Moving from ESM-2 35M to 650M added 0.12 to R². 

**Sequence length is not useful on top of composition.** Adding sequence length as a 21st feature made validation performance worse.

## Limitations 

- Embedding runs use 3000 proteins, which is only a tenth of the available training data.
- Sequences are truncated at 1022 residues, discarding information from larger proteins.
- Non-standard residues (e.g. X and U) were not filtered, so composition fractions do not always sum to exactly 1.
- These numbers are internally comparable but not comparable to published FLIP benchmark results, which use the full training set and the complete test split.

## Reproducing

| File | What it does |
| --- | --- |
| [`Baseline.ipynb`](Baseline.ipynb) | Composition features, variant comparison on validation, final test score, floor |
| [`35M.ipynb`](35M.ipynb) | ESM-2 35M embeddings and ridge comparison |
| [`650M.ipynb`](650M.ipynb) | ESM-2 650M embeddings and ridge comparison |

Embedding arrays must be regenerated by running the notebooks.

## Citation

Jarzab, A., Kurzawa, N., Hopf, T. et al. Meltome atlas — thermal proteome
  stability across the tree of life. *Nature Methods* 17, 495–503 (2020).

