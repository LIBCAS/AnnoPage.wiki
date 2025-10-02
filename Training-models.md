Detection of non-textual elements in documents is performed using trained YOLO detection models.
If you want to train a detector to your own data, you need to first prepare a dataset and then train the model.

## Dataset

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

## Train YOLO detector

Training is performed using the [Ultralytics](https://github.com/ultralytics/ultralytics) package.
To install the package in python environment run `pip install ultralytics`.
You can train a model in two ways: using command line interface or using python script.

### Command Line

T
```bash
yolo detect train data=dataset.yaml model=yolov11n.pt epochs=100 imgsz=640
```

### Python


### Training parameters

### Inference with custom models