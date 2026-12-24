# Batch norm vs layer norm — 2026-12-24

Follow-up from [Batch normalisation](2026-12-22-batch-normalisation.md): answering my two open questions.

## Why small batches break batch norm
Batch norm calculates the mean and standard deviation **across the batch**.
- With a batch of 64, those statistics are a decent estimate of the whole dataset
- With a batch of 2–4, they're very noisy — each step normalises with a different, unreliable mean/std
- Result: unstable training, and a big gap between training (batch stats) and testing (running averages)

Rule of thumb: batch norm works well from roughly batch size 16–32 upwards.

## Layer normalisation
Instead of normalising across the batch, layer norm normalises **across the features of each single sample**.
- Doesn't depend on batch size at all — works even with batch size 1
- Behaves exactly the same in training and testing (no running averages needed)

## Side by side
| | Batch norm | Layer norm |
|---|---|---|
| Normalises across | the batch (per feature) | the features (per sample) |
| Depends on batch size | yes | no |
| Train vs test behaviour | different | same |
| Typically used in | CNNs | Transformers, RNNs |

## In PyTorch

    import torch.nn as nn

    bn = nn.BatchNorm2d(32)          # CNN feature maps: (N, 32, H, W)
    ln = nn.LayerNorm(512)           # e.g. transformer embeddings: (N, seq_len, 512)

## Easy way to remember
- **Batch norm** → "compare this image's feature with the same feature in other images"
- **Layer norm** → "compare this image's features with each other"

## Still need to understand
- [ ] Group normalisation (seems to sit between the two)
- [ ] Why transformers prefer layer norm over batch norm
