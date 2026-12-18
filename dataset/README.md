# Dataset Information

## Dataset Description

This project uses a labelled image dataset for military object detection, containing five object categories:

1. camouflage_soldier
2. military_tank
3. soldier
4. military_aircraft
5. military_warship

## Dataset Source

The dataset was obtained from Kaggle and filtered to include the five classes used in this project.

Original dataset: [Military Assets Dataset - 12 Classes YOLOv8 Format](https://www.kaggle.com/datasets/rawsi18/military-assets-dataset-12-classes-yolo8-format)

## Dataset Split

| Split | Number of Images |
|---|---:|
| Training | 11,567 |
| Validation | 1,183 |
| Testing | 1,185 |
| **Total** | **13,935** |

## Dataset Format

The dataset uses YOLO annotation format.

Each annotation contains:
- Class ID
- Normalized X-coordinate
- Normalized Y-coordinate
- Bounding box width
- Bounding box height

## Dataset Configuration

The `fixed_data.yaml` file contains the dataset configuration, including the paths to the training, validation, and testing images, as well as the class names.

## Download Instructions

1. Visit the original Kaggle dataset link above.
2. Download the dataset.
3. Extract the files.
4. Arrange the dataset into training, validation, and testing folders.
5. Update the paths in `fixed_data.yaml` according to your local environment.

**Note:** The complete image dataset is not included in this GitHub repository due to its size. Users must download it separately from Kaggle.
