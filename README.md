# Military Object Detection

A comparative deep learning project for detecting five military-related object categories using three object detection models: **YOLOv8n, SSD300, and RetinaNet**.

## Project Overview

This project implements and evaluates three deep learning object detection models using a labelled image dataset. The objective is to compare their detection performance using standard evaluation metrics.

## Object Categories

The dataset contains five classes:

1. camouflage_soldier
2. military_tank
3. soldier
4. military_aircraft
5. military_warship

## Dataset

The dataset was obtained from Kaggle:

[Military Assets Dataset - 12 Classes YOLOv8 Format](https://www.kaggle.com/datasets/rawsi18/military-assets-dataset-12-classes-yolo8-format)

The project uses a filtered version containing five classes.

| Dataset Split | Number of Images |
|---|---:|
| Training | 11,567 |
| Validation | 1,183 |
| Testing | 1,185 |
| **Total** | **13,935** |

The complete dataset is not included in this repository. Refer to `dataset/README.md` for download instructions.

## Models Implemented

### 1. YOLOv8n
A lightweight object detection model used for training, validation, and testing.

### 2. SSD300
A Single Shot MultiBox Detector model used for object detection and performance comparison.

### 3. RetinaNet
A one-stage object detection model using a ResNet-50 FPN backbone.

## Performance Comparison

The following table summarizes the recorded test evaluation results.

| Metric | YOLOv8n | SSD300 | RetinaNet |
|---|---:|---:|---:|
| Precision | 92.49% | 0.08% | 85.71% |
| Recall | 85.41% | 8.54% | 53.37% |
| mAP@50 | 90.32% | 0.08% | 66.60% |
| mAP@50:95 | 68.49% | 0.02% | 33.21% |
| Inference Time | 3.4 ms/image | 27.99 ms/image | Not recorded |

### Performance Analysis

YOLOv8n achieved the highest overall performance among the three models based on the recorded evaluation metrics.

RetinaNet achieved the second-best overall results, while SSD300 recorded significantly lower detection performance.

## Repository Structure

```text
Military-Object-Detection/
│
├── dataset/
│   ├── README.md
│   └── fixed_data.yaml
│
├── evaluation/
│   └── README.md
│
├── models/
│   ├── README.md
│   └── best.pt
│
├── results/
│   ├── README.md
│   ├── BoxF1_curve.png
│   ├── BoxPR_curve.png
│   ├── BoxR_curve.png
│   ├── confusion_matrix.png
│   ├── confusion_matrix_normalized.png
│   └── Validation result images
│
├── src/
│   ├── README.md
│   ├── yolov8_training.ipynb
│   └── ssd300_retinanet_training.ipynb
│
└── README.md
```

## Installation and Requirements

The project uses Python and deep learning libraries.

Main dependencies:

- PyTorch
- Torchvision
- Ultralytics
- OpenCV
- NumPy
- Matplotlib

Install the main libraries using:

```bash
pip install torch torchvision ultralytics opencv-python numpy matplotlib
```

## How to Run

1. Clone or download this repository.
2. Download the dataset from the Kaggle source.
3. Follow the dataset organization instructions in `dataset/README.md`.
4. Open the required notebook inside the `src/` directory using Kaggle or Jupyter Notebook.
5. Configure the dataset paths in the notebook.
6. Run the notebook cells in order.

## Trained Model Weights

- **YOLOv8n:** Available in `models/best.pt`.
- **SSD300:** Download link available in `models/README.md`.
- **RetinaNet:** Download link available in `models/README.md`.

## Results

Visual results, training curves, confusion matrices, and validation predictions are available in the `results/` directory.

## Evaluation

The evaluation metrics and model comparison are documented in `evaluation/README.md`.

## Notes

- The complete dataset is hosted externally on Kaggle.
- Large trained model files are provided through external download links when necessary.
- Evaluation results represent the recorded experiments and their respective configurations.

## Author

**Aseel Saleh**

