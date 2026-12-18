# Experimental Results

This directory contains the visual results and evaluation outputs generated during the object detection experiments.

## YOLOv8n Results

### Performance Curves

- `BoxF1_curve.png` – F1-Confidence curve.
- `BoxPR_curve.png` – Precision-Recall curve.
- `BoxR_curve.png` – Recall-Confidence curve.

### Confusion Matrices

- `confusion_matrix.png` – Confusion matrix.
- `confusion_matrix_normalized.png` – Normalized confusion matrix.

### Validation Images

The following files show ground-truth labels and model predictions:

- `val_batch0_labels.jpg`
- `val_batch0_pred.jpg`
- `val_batch1_labels.jpg`
- `val_batch1_pred.jpg`
- `val_batch2_labels.jpg`
- `val_batch2_pred.jpg`

## Model Performance Comparison

The numerical evaluation results for YOLOv8n, SSD300, and RetinaNet are documented in:

`evaluation/README.md`

## Notes

The visual outputs currently included in this directory are from YOLOv8n validation. Separate visual evaluation outputs for SSD300 and RetinaNet are not included.
