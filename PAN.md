# PAN

## Description

Pyramid Attention Network was designed for semantic segmentation. Two main modules of PAN architecture are Feature Pyramid Attention (FPA) module and decoder module Global Attention (GAU) Upsample.

FRA increases receptive field and can classify small objects whereas GAU can extract global context of high-level features as guidence to weght low-level feature inforamtion and combine both.


## Experiments

### Resnet34

Hyperparameters for the experiment:

* Optimizer: Adam
* Learning Rate: 2e-4
* Epoch: 30
* Scheduler: `LR = LR - LR * 5%` at each step (epoch)

| Split | IoU train | IoU valid |
|---|---|---|
| Fold 1 | 0.7305 | 0.5838 |
| Fold 2 | 0.765 | 0.4483 |
| Fold 3 | 0.7585 | 0.5296 |
| Fold 4 | 0.7611 | 0.3951 |
| Fold 5 | 0.7148 | 0.4779 |
## Conversion and optimization

### ONNX

Source PyTorch models converted to ONNX format with _PyTorch_ framework itself in [segmentation pipeline](https://github.com/MaritimeAI/ODS-SoC/blob/master/segmentation.ipynb). Models in ONNX format can be run with _ONNX Runtime_ with no _PyTorch_ dependencies.

### OpenVINO

ONNX models converted to OpenVINO models with _OpenVINO Model Optimizer_. Model inference speed can be measured with _ONNX Runtime_ and _OpenVINO Inference Engine_ since both can run models in ONNX format.

### Comparison

Difference of converted models (both ONNX and OpenVINO) are compared against source PyTorch models. Difference is a loss of precision because of conversion. Table of main inference characteristics: speed, precision, size:

| Model | Speed | IoU | Difference | Size |
|---|---|---|---|---|
| PyTorch (source model) | - | 1.0 | 0.0 | - |
| ONNX (ONNX Runtime) | - | - | - | - |
| ONNX (OpenVINO IE) | - | - | - | - |
| OpenVINO (default\*) | - | - | - | - |
| OpenVINO (FP16) | - | - | - | - |
| OpenVINO (concat) | - | - | - | - |
| OpenVINO (concat, FP16) | - | - | - | - |
| OpenVINO (nofuse) | - | - | - | - |
| OpenVINO (nofuse, FP16) | - | - | - | - |
| OpenVINO (nogfuse) | - | - | - | - |
| OpenVINO (nogfuse, FP16) | - | - | - | - |
| OpenVINO (noresnet) | - | - | - | - |
| OpenVINO (noresnet, FP16) | - | - | - | - |
| OpenVINO (nofuse, nogfuse, noresnet) | - | - | - | - |
| OpenVINO (nofuse, nogfuse, noresnet, FP16) | - | - | - | - |

\* OpenVINO model with default optimization options.

Options for optimized OpenVINO models:

* FP16, half (`--data_type {FP16, half}`);
* concat (`--enable_concat_optimization`);
* nofuse (`--disable_fusing`);
* nogfuse (`--disable_gfusing`);
* noresnet (`--disable_gfusing`).