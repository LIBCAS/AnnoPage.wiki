Detection of non-textual elements in documents is performed in AnnoPage using trained YOLO models.
If you want to train a custom detector for your own data, the process consists of two main steps:
1. Preparing a dataset
2. Training the model

## Dataset

To train a YOLO model, you need to prepare your dataset in the following structure:
```
dataset/
 ├─ images/
 │   ├─ train/
 │   ├─ val/
 │   └─ test/
 ├─ labels/
 │   ├─ train/
 │   ├─ val/
 │   └─ test/
 └─ dataset.yaml
```
* The `images/` directory contains input images for training, validation, and testing.
* The `labels/` directory contains corresponding annotation files in [YOLO dataset format](https://docs.ultralytics.com/datasets/detect/).
* The `dataset.yaml` file specifies dataset paths and class names.

Each annotation file corresponds to a single image and contains one line per detected object in the format:
```
class x_center y_center width height
```
All coordinates are **normalized (0–1)** with respect to image width and height.

The file `dataset.yaml` should follow this structure:
```
path: /absolute/path/to/dataset   # root directory
train: images/train
val: images/val
test: images/test

names:
  0: name of class #1
  1: name of class #2
  2: name of class #3
  ...
```

### AnnoPage Dataset

If you do not want to create a dataset from scratch, you can use the AnnoPage Dataset, available on [Zenodo](https://doi.org/10.5281/zenodo.12788419).
* The dataset already follows the required directory structure.
* It includes images and labels for all pages from the [Digital Library](https://www.digitalniknihovna.cz/).
* It also contains label files for additional pages sourced from other datasets. These extra images must be downloaded manually (links are provided on Zenodo).
* Training can still be performed using only the digital library subset if preferred.

## Train YOLO detector

Training a YOLO model is performed using the [Ultralytics](https://www.ultralytics.com/) package ([GitHub](https://github.com/ultralytics), [pip](https://pypi.org/project/ultralytics/), [documentation](https://docs.ultralytics.com/)).
To install the package in python environment, run `pip install ultralytics`.
You can then train a model in two ways: using command line interface or using a python script.

### Command Line

You can start training directly from the command line:

```bash
yolo detect train data=/path/to/dataset.yaml model=yolov11n epochs=100 imgsz=640
```

* `yolov11n` – the model variant (n = nano, s = small, m = medium, l = large, x = extra-large)
* `epochs=100` – number of training epochs
* `imgsz=640` – target image resolution

For all configurable parameters, see the [official training settings](https://docs.ultralytics.com/modes/train/#train-settings).

### Python

Alternatively, training can be launched from Python:

```python
from ultralytics import YOLO

model = YOLO("yolo11n")
model.train(data="/path/to/dataset.yaml", epochs=100, imgsz=640)
```

The training parameters are the same as in the command-line interface.
Refer to the [Ultralytics training documentation](https://docs.ultralytics.com/modes/train/#train-settings) for the full list of options.

### Training outputs and model evaluation

During training, the model is automatically evaluated on the validation set after each epoch. Key metrics include:
* **mAP50** – mean Average Precision at 0.5 IoU
* **mAP50-95** – mAP across IoU thresholds
* **Precision** – proportion of correct detections among all detections
* **Recall** – proportion of detected objects among all ground truth objects

After training, a results directory (e.g., runs/detect/trainX/) is created containing:
* **weights/best.pt** – best model checkpoint (recommended for inference)
* **weights/last.pt** – last checkpoint
* **results.csv** – training log with metrics per epoch
* **confusion_matrix.png** – confusion matrix visualization
* **PR_curve.png** – precision–recall curve
* **F1_curve.png** – F1-confidence curve

### Inference with custom models
To use a trained model in AnnoPage, it is necessary to edit configuration file and set:
1. the path to the chosen checkpoint (usually `runs/detect/trainX/weights/best.pt`),
2. the confidence threshold.

The threshold can be determined from the F1-Confidence curve (`F1_curve.png`).
In the legend, the text `all classes X at T` indicates the optimal confidence threshold `T`.

