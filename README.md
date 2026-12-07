# ✍️ Writer Identification System

A deep learning project that identifies a writer from handwriting samples, using a convolutional neural network built with PyTorch Lightning, with an interactive GUI for inference.

## 🚀 Features
- **Framework:** PyTorch Lightning for clean, scalable deep learning code.
- **Model:** Custom CNN architecture optimized for feature extraction from handwriting samples.
- **UI:** User-friendly GUI for real-time prediction/inference.

## 📊 Results

| Metric | Value |
| --- | --- |
| Validation Accuracy | 84.25% |

Validation accuracy is measured on 876 held-out images across 24 writer classes.

## 🛠️ How to run

```bash
pip install -r requirements.txt
jupyter notebook writer-identify-pytorch-lightning-cnn-GUI.ipynb
# run the cells in order: training, evaluation, then the GUI cell
```
