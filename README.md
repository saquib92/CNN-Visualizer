# CNN Visualizer

A computer-vision portfolio repository for image-classification experiments using convolutional neural networks, transfer learning and Grad-CAM.

## Repository Overview

| Area | Contents |
|---|---|
| `CNN3.ipynb` | Original academic experiment notebook using InceptionV3 and a separate Grad-CAM demonstration |
| `tensorflow_rebuild/` | Rebuilt Cats vs. Dogs and UTKFace binary-classification workflows with explicit data splits |

## Original Academic Notebook

The main [`CNN3.ipynb`](./CNN3.ipynb) notebook contains:

- Cats-versus-dogs image classification
- InceptionV3 transfer learning with a new classification head
- Image augmentation with `ImageDataGenerator`
- Model checkpointing and training-loss/accuracy plots
- A separate Grad-CAM demonstration with pretrained Xception

The Grad-CAM Xception visualization is separate from the InceptionV3 classifiers and should not be presented as an explanation of those trained models.

## TensorFlow Rebuild

The [`tensorflow_rebuild/`](./tensorflow_rebuild/) notebooks add a clearer, smaller-scale implementation for:

- Cats versus Dogs binary classification
- UTKFace binary labels
- Explicit train, validation and test partitioning
- Reproducible model and evaluation structure

The notebooks are currently committed without training outputs. Repository documentation does not claim a final accuracy until the workflows are run with recorded results.

## Evaluation Status

The original notebook includes training logs and training-metric plots. Those outputs do not by themselves establish validation or test generalization.

Before publication of strong benchmark claims, this repository should include:

- Reproducible dataset acquisition and provenance
- Leakage checks and fixed train/validation/test splits
- Validation-based checkpointing and early stopping
- Accuracy, precision, recall, F1 and confusion matrix on held-out data
- Complete dependency versions and seed configuration
- Dataset license, consent and ethical limitations

## Run Locally or in Colab

1. Open the notebook in Jupyter or Google Colab.
2. Install TensorFlow/Keras and supporting libraries for your environment.
3. Obtain datasets only from legitimate sources and record their licenses.
4. Update dataset paths and run every setup cell from the beginning.
5. Do not reuse historical accuracy claims from the original project report for the rebuilt notebooks.

## Main Technologies

Python, TensorFlow, Keras, NumPy, Matplotlib, Jupyter Notebook

## Scope and Limitations

This repository preserves an academic learning project and is being improved toward portfolio-quality experimentation. The UTKFace workflow predicts dataset labels; it is not a measure of gender identity.
