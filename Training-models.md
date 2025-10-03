Detection of non-textual elements in documents is performed using trained YOLO detection models.
If you want to train a detector to your own data, you need to first prepare a dataset and then train the model.

## Dataset

To train a YOLO model, you need a dataset with a particular structure.
**TODO**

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
List of all possible training parameters that can be configured is in the [official Ultralytics documentation](https://docs.ultralytics.com/modes/train/#train-settings).

### Python

If you want to train a model using python, the script should contain:

```python
from ultralytics import YOLO

model = YOLO("yolo11m")
model.train(data="/path/to/dataset.yaml", epochs=100, imgsz=640)
```

Here, the training parameters are the same as described in the previous section.
Again, list of all possible training parameters that can be configured is in the [official Ultralytics documentation](https://docs.ultralytics.com/modes/train/#train-settings).

### Training outputs and model evaluation

During training, the model is evaluated on the validation set after each epoch.
Within evaluation, several metrics are reported, mainly mAP50, mAP50-95, precision, and recall.
Also, a directory is created and it contains usefull visualizations, results in csv, and checkpoints.
After the training, this directory also contains various graphs and confusion matrices.

### Inference with custom models
To use the trained model within AnnoPage, it is necessary to edit configuration file (`config.ini`).
In the relevant section, you need to specify path to a checkpoint - typically, the best checkpoint is in the directory-with-outputs/weights/best.pt - and confidence threshold.
The confidence threshold can be taken from from the F1-Confidence curve (`F1_curve.png`), where it says in the legend "`all classes X at T`" where `T` is the best confidence threshold.

