# Batch normalisation — 2026-12-22

Follow-up from [CNN basics](2026-12-20-cnn-basics.md), where this was on my "still need to understand" list.

## The problem it solves
While a network trains, the outputs of each layer keep shifting as the weights before it change. Each layer has to keep re-adapting to a moving target, which makes training slow and unstable.

## What batch norm does
For each mini-batch, it takes a layer's outputs and:
1. **Normalises** them — subtract the batch mean, divide by the batch standard deviation → values centred around 0 with spread 1
2. **Scales and shifts** them with two learnable parameters, γ (scale) and β (shift), so the network can still learn the best range for each layer

## Why it helps
- Faster training — can use higher learning rates
- More stable — less sensitive to how weights are initialised
- Slight regularisation effect (batch statistics add a little noise), so sometimes less need for dropout

## Training vs testing
- **Training:** uses the mean and std of the current mini-batch
- **Testing:** uses running averages collected during training (a single test image has no "batch" to average over)

## Where it goes in a CNN
Usually: `Conv → BatchNorm → ReLU → Pooling`

In PyTorch:

    import torch.nn as nn

    block = nn.Sequential(
        nn.Conv2d(in_channels=3, out_channels=32, kernel_size=3, padding=1),
        nn.BatchNorm2d(32),   # must match out_channels of the conv layer
        nn.ReLU(),
        nn.MaxPool2d(2),
    )

- `BatchNorm2d` is for conv layers (images); `BatchNorm1d` is for fully connected layers
- The conv layer can use `bias=False` when followed by batch norm, since β already does the shifting

## Train vs eval mode in PyTorch
- `model.train()` → batch norm uses the current mini-batch's mean and std
- `model.eval()` → batch norm uses the running averages saved during training
- Forgetting `model.eval()` before testing is a common bug that gives weird, inconsistent test accuracy
## Still need to understand
- [ ] Why very small batch sizes make batch norm work badly
- [ ] Layer normalisation vs batch normalisation
