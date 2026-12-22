# CIFAR-10 Image Classification (PyTorch)

A learning project: classifying CIFAR-10 images with a small CNN,
built in Google Colab (T4 GPU), based on the official PyTorch tutorial.

## How to run
Open cifar10_classifier.ipynb in Colab, choose a T4 GPU, then Run all.

## Results
| Experiment | Model | Training | Test accuracy |
|---|---|---|---|
| Baseline | Tutorial CNN | 2 epochs, batch 4, SGD | 53% |
| A | Tutorial CNN | 10 epochs, batch 128, Adam | 62.47% |
| B | Deeper CNN | same as A | 75.54% |
| C | Deeper CNN + augmentation | same as A | 76.69% |

B shows signs of overfitting. The gap between B and C is small
and comes from a single run.

## AI assistance
I followed the official tutorial with AI tutoring. The comparison
experiments (A, B, C) were written by AI.

## Next steps: towards 3D and world models
- Depth estimation: predict a depth value for every pixel, not one label
- 3D classification: classify point clouds (e.g. ModelNet10)
- World models: predict the next video frame from previous frames
