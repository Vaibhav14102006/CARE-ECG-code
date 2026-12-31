# CARE-ECG

Code for “CARE-ECG: A Cell-Adaptive Robust Ensemble with Group-Aware Conformal Uncertainty for Reduced-Lead ECG Diagnosis”.

## Data

PTB-XL v1.0.3 (CC BY 4.0), 100 Hz signals.

- Dataset record: https://doi.org/10.13026/kfzx-aw45
- Download path used by the notebook: `https://physionet-open.s3.amazonaws.com/ptb-xl/1.0.3/`

The notebook downloads the data automatically, so no manual download is needed.

## How to run

1. Open the notebook (`.ipynb`) in Google Colab or Kaggle.
2. Select a GPU (for example, a T4). On Kaggle, also turn Internet on.
3. Run all cells.

## Task and splits

- Five diagnostic superclasses (multilabel): NORM, MI, STTC, CD, HYP.
- Folds 1–7: training. Fold 8, split by patient: model selection and mixture fitting. Fold 9: calibration. Fold 10: test.
- Lead settings: 12, 6 (limb leads), 3 (I, II, V2), 2 (I, II) and 1 (I).
