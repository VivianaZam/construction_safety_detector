# SafeSight PPE – Dataset Documentation

## Dataset Overview

This project uses the Ultralytics Construction-PPE dataset to train and evaluate a YOLO11n object detection model for construction safety monitoring.

## Data Source

- Dataset: Ultralytics Construction-PPE
- Format: YOLO object detection
- Configuration: construction-ppe.yaml
- [Official Dataset Documentation](https://docs.ultralytics.com/datasets/detect/construction-ppe/)
- [Dataset Download](https://ultralytics.com/assets/construction-ppe.zip)

## Object Classes

The dataset contains 12 object detection classes:

| Class ID | Class Name |
|---|---|
| 0 | Helmet |
| 1 | Gloves |
| 2 | Vest |
| 3 | Boots |
| 4 | Goggles |
| 5 | Person |
| 6 | No Helmet |
| 7 | No Goggles |
| 8 | No Gloves |
| 9 | No Boots |
| 10 | Forklift |
| 11 | No Vest |

## Dataset Loading

The dataset is automatically downloaded and verified using the Ultralytics Python library.

```python
from ultralytics.data.utils import check_det_dataset

dataset = check_det_dataset("construction-ppe.yaml")
```

## Validation Data

The model was evaluated using:

- 200 validation images
- 2,961 annotated object instances
- 12 object classes

## Data Preparation

- YOLO-format bounding box annotations
- Training and validation data splits
- Input image size of 640 x 640 pixels
- Automatic preprocessing through Ultralytics

## Dataset Limitations

Detection performance may be affected by:

- Poor lighting conditions
- Obstructed workers or equipment
- Small protective equipment
- Different camera angles
- Class imbalance

The model demonstrated lower performance in detecting certain missing PPE categories, particularly missing goggles.

## Data Availability and Attribution

The complete dataset is not uploaded to this repository because it is publicly available through Ultralytics.

Dataset credit belongs to its original creators and contributors. Users should follow the applicable dataset licensing requirements.

## Responsible Use

SafeSight PPE is an educational computer vision prototype intended to assist safety monitoring. It is not a replacement for professional safety inspections or human supervision.
