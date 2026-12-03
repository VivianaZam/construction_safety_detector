# SafeSight PPE – Construction Safety Detector

**Author:** Viviana Zamora  
**Course:** ITAI 1378 – Computer Vision  
**Institution:** Houston Community College  
**Semester:** Fall 2026  
**Project:** Final Capstone

## Project Overview

SafeSight PPE is a computer vision prototype designed to identify construction workers, personal protective equipment (PPE), and visible safety violations using deep learning and object detection.

## Problem Statement

Construction workers may enter hazardous work areas without the required protective equipment. Manual safety monitoring can be challenging, particularly on large construction sites.

This project explores how artificial intelligence can assist safety personnel by automatically identifying visible protective equipment and potential safety violations.

## Project Objectives

- Detect construction workers and protective equipment.
- Identify visible missing protective equipment.
- Apply transfer learning using a pretrained YOLO model.
- Evaluate object detection performance.
- Generate annotated demonstration images.
- Measure image processing speed.

## System Workflow

Input Image → YOLO11n Model → Object Detection → Bounding Boxes and Class Labels → Annotated Output Image

## Technologies Used

- Python
- Ultralytics YOLO11n
- PyTorch
- Google Colab
- NVIDIA Tesla T4 GPU
- Jupyter Notebook
- GitHub

## Dataset

The project uses the publicly available Ultralytics Construction-PPE dataset.

Dataset source:
https://docs.ultralytics.com/datasets/detect/construction-ppe/

The dataset contains 12 object classes:

- Helmet
- Gloves
- Vest
- Boots
- Goggles
- Person
- No helmet
- No goggles
- No gloves
- No boots
- Forklift
- No vest

The dataset is downloaded automatically through Ultralytics using `construction-ppe.yaml`.

The complete dataset is not stored in this repository.

## Model Training

Transfer learning was performed using pretrained YOLO11n weights.

| Configuration | Value |
|---|---|
| Model | YOLO11n |
| Epochs | 20 |
| Image size | 640 × 640 |
| Batch size | 16 |
| Hardware | NVIDIA Tesla T4 GPU |
| Training time | Approximately 7.8 minutes |
| Validation images | 200 |
| Validation object instances | 2,961 |

## Final Evaluation Results

| Metric | Result |
|---|---:|
| Precision | 86.6% |
| Recall | 68.5% |
| mAP@50 | 75.1% |
| mAP@50–95 | 52.8% |
| Inference time per image | 21.8 ms |
| Preprocessing time | 0.4 ms |
| Postprocessing time | 2.9 ms |

## Class-Level Performance

| Object Class | mAP@50 |
|---|---:|
| Goggles | 95.8% |
| Person | 92.5% |
| Vest | 91.3% |
| Helmet | 82.4% |
| Forklift | 80.7% |
| Gloves | 79.1% |
| Boots | 75.2% |
| No boots | 74.0% |
| No vest | 70.1% |
| No helmet | 63.9% |
| No gloves | 63.6% |
| No goggles | 33.2% |

## Training Visualizations

### Training Performance

![Training Results](results/results.png)

### Confusion Matrix

![Confusion Matrix](results/confusion_matrix.png)

### Precision-Recall Curve

![Precision Recall Curve](results/BoxPR_curve.png)

## Detection Demonstration

### Ground Truth Labels

![Ground Truth](results/val_batch0_labels.jpg)

### Model Predictions

![Model Predictions](results/val_batch0_pred.jpg)

Additional annotated images are available in the [demo_predictions](demo_predictions/) folder.

## Findings and Discussion

The trained model demonstrated strong performance in detecting people, safety vests, helmets, and goggles.

The model achieved an overall precision of 86.6% and an mAP@50 of 75.1%.

Although precision exceeded 80%, the overall mAP@50 did not reach the original 80% performance target.

The model achieved an inference time of 21.8 milliseconds per image on the Tesla T4 GPU, meeting the original processing-speed objective under the validation conditions.

Detection of missing protective equipment remains more challenging, particularly the no-goggles class.

## Repository Structure

- `data/` – Dataset documentation and original proposal.
- `models/` – Trained model weights and configuration documentation.
- `results/` – Evaluation metrics, charts, and validation images.
- `demo_predictions/` – Annotated demonstration images.
- `SafeSight_PPE_Final_Capstone.ipynb` – Executed capstone notebook.
- `README.md` – Project documentation.

## How to Run the Project

1. Download the capstone notebook from this repository.
2. Open the notebook in Google Colab.
3. Select a GPU runtime.
4. Install the required dependencies.
5. Run the notebook cells in order.

The notebook downloads the dataset, initializes the model, performs training, and evaluates model performance.

## Using the Trained Model

Download `models/best.pt` and install Ultralytics.

```bash
pip install ultralytics
```

Run object detection using Python:

```python
from ultralytics import YOLO

model = YOLO("models/best.pt")

results = model.predict(
    source="your_image.jpg",
    conf=0.25,
    save=True
)
```

Replace `your_image.jpg` with the path to your input image.

## Limitations

- Performance may decrease in poor lighting conditions.
- Small or partially obstructed objects can be difficult to detect.
- Missing protective equipment is more challenging to identify.
- Additional training and independent testing are needed before real-world deployment.

This project is an educational prototype and is not a replacement for professional construction safety inspections.

## Future Improvements

- Increase training epochs.
- Improve representation of underperforming classes.
- Evaluate additional construction-site images.
- Implement real-time video detection.
- Develop a safety monitoring dashboard.
- Explore automated safety alerts.

## Conclusion

SafeSight PPE demonstrates the potential of computer vision and transfer learning to assist construction safety monitoring.

The project successfully trained and evaluated a YOLO11n object detection model, generated visual predictions, and identified areas for future improvement.

## References

- [Ultralytics YOLO Documentation](https://docs.ultralytics.com/)
- [Construction-PPE Dataset](https://docs.ultralytics.com/datasets/detect/construction-ppe/)
- [Google Colab](https://colab.research.google.com/)

## Author

Viviana Zamora  
Houston Community College  
Artificial Intelligence Program
