# Project 4 — Output folder

This folder holds **proof of work** for Facial Expression Recognition (Coding Samurai AI internship).

## Included files

| File | Description |
|------|-------------|
| `training_curves.jpg` | Training & validation **accuracy** and **loss** vs epoch (from notebook) |
| `sample_prediction.jpg` | Test face image with predicted label **happy** |
| `training_summary.txt` | Key training metrics and milestones |
| `sample_prediction_log.txt` | Sample inference console output |

### Preview

**Training curves**

![Training accuracy and loss curves](training_curves.jpg)

**Sample prediction**

![Predicted emotion on test image](sample_prediction.jpg)

## Optional extras for demo video

| File | Description |
|------|-------------|
| `model_architecture.png` | Screenshot of `model.summary()` from the notebook |

## What reviewers should see

1. Dataset loaded (FER-2013 train/test structure).  
2. CNN built and trained with improving validation accuracy.  
3. Curves showing learning over epochs.  
4. At least one **correct or reasonable** prediction on a held-out test image (e.g. happy face → `happy`).

## Large files (do not commit unless required)

- `fer2013.zip`, `train/`, `test/` folders  
- `kaggle.json`  
- `facial_expression_model.keras` (optional; mention in README if hosted elsewhere)
