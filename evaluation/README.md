# Model Evaluation

This directory contains the evaluation results and performance analysis of the three object detection models.

## Models Evaluated

- YOLOv8n
- SSD300
- RetinaNet

## Performance Comparison

| Metric | YOLOv8n | SSD300 | RetinaNet |
|---|---:|---:|---:|
| Precision | 92.49% | 0.08% | 85.71% |
| Recall | 85.41% | 8.54% | 53.37% |
| mAP@50 | 90.32% | 0.08% | 66.60% |
| mAP@50:95 | 68.49% | 0.02% | 33.21% |
| Inference Time | 3.4 ms/image | 27.99 ms/image | Not recorded |

## Evaluation Summary

YOLOv8n achieved the best overall detection performance among the three evaluated models.

RetinaNet achieved the second-best overall performance, while SSD300 showed significantly lower detection performance.

## Evaluation Metrics

- **Precision:** Measures the proportion of correct positive predictions.
- **Recall:** Measures the proportion of actual objects detected.
- **mAP@50:** Mean Average Precision at IoU threshold 0.50.
- **mAP@50:95:** Mean Average Precision across IoU thresholds from 0.50 to 0.95.
- **Inference Time:** Average time required to process one image.

## Notes

The reported values are based on the recorded test evaluation results. RetinaNet inference time was not recorded.
