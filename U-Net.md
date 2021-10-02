# U-Net

## Description

Classic U-like encoder-decoder architecture with skip-connection between scale-levels of features.

## Experiments

### EfficientNet-B2

U-Net with EfficientNet-B2 backbone (**baseline experiment**). Hyperparameters for the experiment:

* Optimizer: Adam
* Learning Rate: 2e-4
* Scheduler: `LR = LR - LR * 5%` at each step (epoch)

| Split | IoU train | IoU valid |
|---|---|---|
| Fold 1 | 0.746 | 0.5161 |
| Fold 2 | 0.772 | 0.4454 |
| Fold 3 | 0.7585 | 0.5388 |
| Fold 4 | 0.767 | 0.5087 |
| Fold 5 | 0.7447 | 0.5735 |

## Conversion and optimization

### ONNX

Some precision is being lost during conversion.

### OpenVINO

WIP
