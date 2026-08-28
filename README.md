# DGA Domain Detection

Binary classifier that separates benign domain names from domains produced by malware domain-generation algorithms (DGAs), using only the domain string itself. Includes security-style operating points (recall at fixed false-positive rate), a hold-out-a-family generalization test, and error analysis by malware family.

## Data

[harpomaxx/dga-detection](https://huggingface.co/datasets/harpomaxx/dga-detection) on Hugging Face: ~2.9M labeled domains covering benign Alexa/Bambenek names and 51 malware families. Training uses a stratified 300K-row sample (65.6% DGA). The dataset is downloaded automatically by the `datasets` library; nothing needs to be placed in the repo.

## Approach

**Features (5,013 total)**

- 13 hand-crafted lexical features: length, digit count/ratio, vowel and consonant ratios, unique-character ratio, hyphen and dot counts, Shannon entropy, longest consonant run, and a digits-and-letters flag.
- 5,000 character bigram/trigram TF-IDF features, which capture the "looks random" pattern of most DGAs.

**Models**: Logistic Regression (baseline), Random Forest, and XGBoost (grid-searched over depth with 5-fold stratified cross-validation). Class imbalance is handled with `class_weight="balanced"` / `scale_pos_weight`.

## Results

Held-out 20% test set (60,000 domains):

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|---|
| Logistic Regression | 0.9685 | 0.9864 | 0.9653 | 0.9757 | 0.9952 | 0.9975 |
| Random Forest | 0.9479 | 0.9869 | 0.9331 | 0.9592 | 0.9888 | 0.9947 |
| XGBoost | 0.9672 | 0.9865 | 0.9633 | 0.9747 | 0.9957 | 0.9978 |

Logistic regression and XGBoost are effectively tied on the random split; XGBoost has the best ROC/PR-AUC and is used for the analyses below.

**Operating points (XGBoost).** In a DNS-monitoring setting the false-positive rate matters more than raw accuracy:

| Max FPR | Recall |
|---|---|
| 0.1% | 78.2% |
| 0.5% | 90.5% |
| 1.0% | 93.5% |

A probability threshold of 0.828 gives 0.49% FPR at 90.5% recall on the test set.

**Generalization to unseen malware families.** Each of the three largest families is removed from training entirely and then used as the test set (balanced with an equal number of benign domains):

| Family held out | Recall | ROC-AUC |
|---|---|---|
| banjori | 0.309 | 0.797 |
| post | 0.9999 | 0.9999 |
| tinba | 0.934 | 0.994 |

Random-looking families transfer well; banjori (which mutates a seed word) does not.

**Error analysis.** The hardest families are dictionary-based DGAs that concatenate real words: suppobox (89% of test samples missed) and virut (64%). False positives are dominated by long multi-word benign domains such as `medicalsupplysupermarket.com`, which score high on length and consonant-run features.

## Running it

```bash
pip install -r requirements.txt
jupyter notebook dga_detection.ipynb
```

Run all cells top to bottom. The full run (including the XGBoost grid search) takes roughly an hour on a laptop; lower `SAMPLE_SIZE` in section 3 for a quicker pass.

## Layout

```
dga_detection.ipynb   full pipeline: loading, features, EDA, CV, test eval, operating points, hold-out test, error analysis
requirements.txt
```
