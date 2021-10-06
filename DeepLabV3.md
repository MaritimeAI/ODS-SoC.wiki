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

Some precision is being lost during conversion.

### OpenVINO

WIP