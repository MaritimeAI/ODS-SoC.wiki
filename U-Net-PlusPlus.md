# U-Net++

## Description

U-Net++ is a fully convolutional network for semantic and instance segmentation. It is a variant of U-Net architecture that starts with an encoder sub-network and is followed by a decoder sub-network and is based on both nested and dense skip connections. 
As opposed to U-Net there are re-designed skip pathways that connect both sub-network. The main idea behind this is to bridge the semantic gap between the feature maps of the encoder and decoder before fusion.
U-Net++ uses deep supervision that enables model pruning and improves performance. The presence of dense skip connections on skip pathways enhances gradient flow. 
U-Net++ can effectively capture fine-grained details of 2D images. However, the number of parameters and the time to train the model is higher than U-Net.

## Experiments

### Resnet 34

Hyperparameters for the experiment:

* Optimizer: Adam
* Learning Rate: 2e-4
* Scheduler: `LR = LR - LR * 5%` at each step (epoch)

| Split | IoU train | IoU valid |
|---|---|---|
| Fold 1 | 0.768 | 0.5337 |
| Fold 2 | 0.7797 | 0.4719 |
| Fold 3 | 0.7278 | 0.543 |
| Fold 4 | 0.7917 | 0.5253 |
| Fold 5 | 0.7692 | 0.5838 |

## Conversion and optimization

### ONNX

Some precision is being lost during conversion.

### OpenVINO

WIP
