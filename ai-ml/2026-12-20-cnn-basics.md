# CNN basics — 2026-12-20

## What is a CNN?
A Convolutional Neural Network is a neural network designed for images. Instead of connecting every pixel to every neuron (like an MLP), it slides small filters over the image to detect patterns.

## Main layers
- **Convolution layer** — small filters (e.g. 3×3) slide across the image and produce *feature maps*. Early layers detect edges; deeper layers detect shapes and objects.
- **Activation (ReLU)** — sets negative values to 0, adding non-linearity.
- **Pooling (max pooling)** — shrinks feature maps (e.g. 2×2 → keep the max), reducing computation and making the model less sensitive to small shifts.
- **Flatten + dense layers** — turn the feature maps into a vector and classify.
- **Softmax output** — gives a probability for each class.

## Why CNN over MLP for images?
- Far fewer parameters (filters are shared across the image)
- Keeps spatial structure (nearby pixels stay related)
- Recognises a pattern wherever it appears in the image

## Key terms
- **Stride** — how many pixels the filter moves each step
- **Padding** — adding zeros around the edges so the output keeps its size
- **Dropout** — randomly switching off neurons during training to reduce overfitting

## Still need to understand
- [ ] How to choose the number of filters per layer
- [ ] Batch normalisation — what it actually does
