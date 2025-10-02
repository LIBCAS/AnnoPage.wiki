Detection of non-textual elements in documents is performed using trained YOLO detection models.
If you want to train a detector to your own data, you need to first prepare a dataset and then train the model.

## Dataset

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

## Train YOLO detector

Training is performed using the [Ultralytics](https://www.ultralytics.com/) package ([GitHub](https://github.com/ultralytics), [pip](https://pypi.org/project/ultralytics/), [documentation](https://docs.ultralytics.com/)).
To install the package in python environment, run `pip install ultralytics`.
You can then train a model in two ways: using command line interface or using a python script.

### Command Line

To train a YOLO model from the command line, run:

```bash
yolo detect train data=/path/to/dataset.yaml model=yolov11n epochs=100 imgsz=640
```

Using this line, the `YOLO11n` model is trained for 100 epochs on images with a resolution of `640x640` pixels.
Options for training parameters are described below.

### Python

If you want to train a model using python, the script shoudl contain:

```python
from ultralytics import YOLO

model = YOLO("yolo11m")
model.train(data="/path/to/dataset.yaml", epochs=100, imgsz=640)
```

Here, the training parameters are the same as described in the previous Command Line section.
Options for training parameters are described below.

### Training parameters


### Training outputs and model evaluation

During training, the model is evaluated on the training set and the validation set after each epoch.
When the model is evaluated after an epoch, several metrics are reported, mainly mAP50, mAP50-95, precision, and recall.



### Inference with custom models