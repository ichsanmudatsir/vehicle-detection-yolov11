# Vehicle Detection Using YOLOv11 on Makassar Traffic Images

## Overview

Code for detecting cars and motorcycles in traffic images from Makassar, Indonesia, with YOLO11n. The notebook covers training, validation, detection on video with an FPS counter, and a simple traffic density count per lane.

---

## Methodology

- Model: YOLO11n (Ultralytics 8.3.208), 2.58M parameters, 6.3 GFLOPs
- Classes: car, motorcycle
- Training: 50 epochs, 640 × 640 images, batch size 32, AdamW (chosen by Ultralytics)
- Hardware used: Kaggle, Tesla P100

---

## Dataset

Traffic images from roads in Makassar, in YOLO format. The dataset, the test video and the trained weights are **not included** in this repository.

```
data/
├── dataset/
│   ├── images/{train,val}/
│   └── labels/{train,val}/
└── test.mp4
```

---

## Results

On the validation set, with the best epoch:

| Class | Precision | Recall | mAP@0.5 | mAP@0.5:0.95 |
|---|---|---|---|---|
| All | 86.9% | 80.0% | 88.9% | 71.5% |
| Car | 86.4% | 82.2% | 89.8% | 74.9% |
| Motorcycle | 87.4% | 77.7% | 88.0% | 68.1% |

The best epoch was chosen on this same set, so these are validation scores, not scores on a separate test set. The paper reports 9.22 FPS on video.

---

## How to Run

1. Install the dependencies: `pip install -r requirements.txt`
2. Set `DATASET_DIR` and `VIDEO_PATH` in the notebook. [`config/vehicle_detection.yaml`](config/vehicle_detection.yaml) shows the dataset file it writes.
3. Run [`notebooks/vehicle_detection_yolov11.ipynb`](notebooks/vehicle_detection_yolov11.ipynb). A GPU is recommended.

The lane polygons in the density step are set for the original project's video. Change them for another camera.

---

## Associated Paper

Muhammad Abdillah Rahmat, Indrabayu, Arliyanti Nurdin, and A. Ichsan Mudatsir Lukman, "Real Time Vehicle Detection and Tracking for Intelligent Traffic Surveillance," *ICESD 2025*.

---

## Credits

The notebook is adapted from [YOLOv8 Traffic Density Estimation](https://github.com/FarzadNekouee/YOLOv8_Traffic_Density_Estimation) by Farzad Nekouei (MIT License, see [its license](third_party/yolov8-traffic-density-estimation/LICENSE.txt)). The main changes are the YOLOv11 model, the Makassar data with two classes, and the FPS measurement.

---

## Contact

**A. Ichsan Mudatsir Lukman**: [LinkedIn](https://www.linkedin.com/in/ichsan-mudatsir-0a2302284) · [ORCID](https://orcid.org/0009-0002-9658-6634) · [GitHub](https://github.com/ichsanmudatsir)
