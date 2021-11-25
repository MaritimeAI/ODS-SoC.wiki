# MA-Net

## Description

<b>Multi-scale Attention Net(MA-Net)</b> based on the Unet architecture with a dualattention mechanism. There are two self-attention blocks in this model: <b>Position-wise Attention Block (PAB)</b> that allowed to captures the spatial dependencies between pixels in a global view, and <b>Multi-scale Fusion Attention Block (MFAB)</b>, which captures the channel dependencies between any feature map by multi-scale semantic feature fusion.

## Experiments

### Resnet 34

Hyperparameters for the experiment:

* Optimizer: Adam
* Learning Rate: 2e-4
* Scheduler: `LR = LR - LR * 5%` at each step (epoch)

| Split | IoU train | IoU valid |
|---|---|---|
| Fold 1 | 0.7583 | 0.4377 |
| Fold 2 | 0.7567 | 0.4799 |
| Fold 3 | 0.7389 | 0.4861 |
| Fold 4 | 0.7483 | 0.4993 |
| Fold 5 | 0.7547 | 0.5336 |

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