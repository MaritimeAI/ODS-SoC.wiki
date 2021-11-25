# DeepLabV3

## Description

[DeepLabV3](https://arxiv.org/abs/1706.05587v3) is a semantic segmentation architecture that improves upon DeepLabV2 with several modifications. To handle the problem of segmenting objects at multiple scales, modules are designed which employ atrous convolution in cascade or in parallel to capture multi-scale context by adopting multiple atrous rates. Furthermore, the Atrous Spatial Pyramid Pooling module from DeepLabv2 augmented with image-level features encoding global context and further boost performance.

The changes to the ASSP module are that the authors apply global average pooling on the last feature map of the model, feed the resulting image-level features to a 1 × 1 convolution with 256 filters (and batch normalization), and then bilinearly upsample the feature to the desired spatial dimension. In the end, the improved ASPP consists of (a) one 1×1 convolution and three 3 × 3 convolutions with rates = (6, 12, 18) when output stride = 16 (all with 256 filters and batch normalization), and (b) the image-level features.


## Experiments

### Resnet34

Hyperparameters for the experiment:

* Optimizer: Adam
* Learning Rate: 2e-4
* Epoch: 30
* Scheduler: `LR = LR - LR * 5%` at each step (epoch)

| Split | IoU train | IoU valid |
|---|---|---|
| Fold 1 | 0.7391 | 0.4724 |
| Fold 2 | 0.7688 | 0.4492 |
| Fold 3 | 0.707 | 0.5129 |
| Fold 4 | 0.7397 | 0.4857 |
| Fold 5 | 0.7454 | 0.5597 |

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