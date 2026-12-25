# Sickle Cell Classification from Blood Smear Images

Classifies single red blood cell images as **sickle** or **non-sickle**, comparing
a small CNN, ResNet-50 and Swin-Base in PyTorch.

## Data
[erythrocytesIDB](https://zenodo.org/records/18299474): 625 expert-labelled images
after cleaning (210 sickle, 415 non-sickle). `elongated` = sickle;
`circular` and `other` = non-sickle. The dataset is not included in this repo.

## Method
- MD5 check for exact duplicates, plus a rotation-aware similarity check that found
  one near-duplicate shared by train and test (removed)
- Stratified split: 438 train / 94 validation / 93 test
- ImageNet-pretrained models, fine-tuned with flips, 90° rotations and colour jitter
- 15-trial Optuna search for Swin (the initial settings remained the best)
- Decision threshold (0.65) chosen on validation data with recall >= 95%

## Results
**5-fold cross-validation (625 images, threshold 0.5)**

| Model | Accuracy | Recall |
|---|---|---|
| ResNet-50 | 97.4% ± 1.2 | 99.0% ± 1.3 |
| Swin-Base | 97.6% ± 1.0 | 97.1% ± 2.6 |

The accuracy difference is not significant (exact McNemar test, p = 1.0).

**Held-out test set (93 images)**

| Model | Accuracy | Recall | Precision |
|---|---|---|---|
| Simple CNN | 89.2% | 87.1% | 81.8% |
| ResNet-50 | 98.9% | 96.8% | 100% |
| Swin-Base (threshold 0.65) | 98.9% | 96.8% | 100% |

## Limitations
- Small, single-source dataset; the test set has only 31 sickle cells
- No patient IDs, so cells from one patient may be in both train and test
- Classifies individual cells; it is not a diagnostic tool

## Citation
Dataset: erythrocytesIDB, https://doi.org/10.5281/zenodo.18299474
(CC BY-NC-ND 4.0)
