# MNIST Dataset Card

## 1. General Information

- Student: Asel Ysmanova
- Date: 10 December 2026
- Dataset: MNIST
- Project: Generative Models for Images
- Research Topic: Observing Mode Collapse in GAN Training

## 2. Dataset Source

MNIST is a dataset of handwritten digits derived
from the original NIST datasets.

Copyright holders: Yann LeCun and Corinna Cortes.

The dataset was downloaded using torchvision.datasets.MNIST.

Source:
https://keras.io/api/datasets/mnist/

PyTorch documentation:
https://docs.pytorch.org/vision/main/generated/torchvision.datasets.MNIST.html

## 3. Licence

Creative Commons Attribution-ShareAlike 3.0
(CC BY-SA 3.0), as documented by Keras.

https://creativecommons.org/licenses/by-sa/3.0/

## 4. Dataset Size and Splits

- Total images: 70,000
- Training images: 60,000
- Testing images: 10,000
- Validation split: Not provided by default
- Image dimensions: 28 x 28 pixels
- Color channels: 1 (grayscale)
- Number of classes: 10
- Class labels: 0-9

## 5. Data Preprocessing

Images are converted into PyTorch tensors
using transforms.ToTensor().

Pixel values are scaled from 0-255 to 0-1.

Additional normalization may be applied
during GAN training.

## 6. Exploratory Data Analysis

- Dataset size inspection
- Image shape inspection
- Sample image visualization
- Class distribution analysis
- Pixel intensity analysis

## 7. Intended Use

The MNIST dataset will be used to train
a baseline Generative Adversarial Network
and investigate mode collapse.

The diversity of generated images will be
compared with the original dataset.

## 8. Limitations

- Low image resolution.
- Grayscale images only.
- Limited to ten digit classes.
- Slightly unequal class distribution.
- Limited visual complexity.
- Results may not generalize to complex images.
- Class coverage alone cannot detect all forms
  of mode collapse.

## 9. Ethical Considerations

The dataset is publicly available for research
and educational purposes under its stated licence.

The original dataset creators must be credited.

## 10. Conclusion

MNIST provides a suitable starting point
for controlled experiments on GAN training
and mode collapse.
