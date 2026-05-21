# Project 4: Facial Expression Recognition

**Internship:** Coding Samurai — Artificial Intelligence  
**Level:** 2 — Intermediate (Slightly More Involved)  
**Status:** Completed  

---

## Project description (per internship brief)

Develop a program that uses a **machine learning model** to recognize facial expressions (e.g., happy, sad, angry) from image data.

**Skills demonstrated:** computer vision, image preprocessing, classification (CNN), model training and evaluation.

**Reference video:** [Facial Expression Recognition](https://www.youtube.com/results?search_query=facial+expression+recognition+python)

---

## What this project does

End-to-end pipeline in `Facial Expression Recognition.ipynb`:

1. **Data** — FER-2013 dataset (7 emotion classes) via Kaggle API  
2. **Preprocessing** — `ImageDataGenerator` (rescale, augmentation on train)  
3. **Model** — Keras **CNN** (Conv2D → MaxPooling → Dense → Softmax)  
4. **Training** — `ModelCheckpoint`, `EarlyStopping`, `ReduceLROnPlateau`  
5. **Evaluation** — Training/validation accuracy & loss plots  
6. **Inference** — Predict emotion on a random test image and display result  

**Emotion classes:** angry, disgust, fear, happy, neutral, sad, surprise  

---

## Files

| File | Purpose |
|------|---------|
| `Facial Expression Recognition.ipynb` | Full pipeline (Colab-ready; includes executed outputs) |
| `output/` | Training summary, plot screenshots, sample prediction proof |

---

## Requirements

- Python 3.10+  
- `tensorflow`, `keras`, `opencv-python`, `scikit-learn`, `matplotlib`, `seaborn`  
- **Kaggle account** and `kaggle.json` API token (for dataset download)  
- GPU recommended for training (Google Colab is supported in the notebook)

Install dependencies:

```bash
pip install tensorflow keras opencv-python scikit-learn matplotlib seaborn kaggle
```

---

## How to run

### Google Colab (recommended)

1. Upload `Facial Expression Recognition.ipynb` to Colab.  
2. Upload `kaggle.json` when prompted in the data-download section.  
3. Run all cells in order (dataset download may take several minutes).  
4. Training saves the best model as `facial_expression_model.keras`.  

### Local Jupyter

1. Place `kaggle.json` in `~/.kaggle/` (or follow notebook paths).  
2. Run all cells.  
3. Ensure `train/` and `test/` folders exist after unzip.

---

## Model architecture (summary)

- Input: 48×48 grayscale images  
- Blocks: Conv2D (32/64 filters) + MaxPooling + Dropout  
- Head: Flatten → Dense(128) → Dropout → Dense(7, softmax)  
- Optimizer: Adam; loss: categorical crossentropy; metric: accuracy  

---

## Results (from completed notebook run)

| Metric | Value |
|--------|--------|
| Epochs trained | 50 |
| Best validation accuracy | **~55.6%** (epoch 50) |
| Saved model | `facial_expression_model.keras` |
| Sample test prediction | `happy` on `test/happy/PrivateTest_89947622.jpg` |

See `output/training_summary.txt` for epoch milestones and `output/README.md` for screenshot exports.

---

## Outputs and demonstration

Exported outputs (in `output/`):

- `training_curves.jpg` — accuracy & loss vs epoch  
- `sample_prediction.jpg` — test face with predicted label **happy**  
- `training_summary.txt` — text log for reviewers  

Use these images in your **LinkedIn demo video** together with a short explanation of the CNN and FER-2013 dataset.

---

## Notes

- FER-2013 is imbalanced and noisy; ~50–60% validation accuracy is typical for a small CNN without transfer learning.  
- Do **not** commit `kaggle.json` or the full dataset to GitHub (large size + credentials).  
- Optional: add `facial_expression_model.keras` to `.gitignore` if the file is too large for GitHub.

---

## Author

Azfar — Coding Samurai AI Internship
