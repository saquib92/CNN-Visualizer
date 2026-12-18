# CNN Visualizer – Image Classification Experiments

An academic computer-vision notebook containing introductory image-classification experiments with convolutional neural networks and transfer learning.

## What is in the notebook

The main notebook is [`CNN3.ipynb`](./CNN3.ipynb). It includes:

- A cats-versus-dogs image-classification experiment.
- An InceptionV3-based transfer-learning workflow with a new classification head.
- Image augmentation using Keras `ImageDataGenerator`.
- Model checkpointing and training-accuracy/loss plots.
- A second two-class image-classification experiment using InceptionV3.
- A separate Grad-CAM demonstration built with a pretrained Xception model.

The Grad-CAM demonstration uses Xception; it should not be interpreted as a visualization of the separately trained InceptionV3 classifiers.

## Main technologies

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Jupyter / Google Colab

## Running the notebook

The notebook was authored for Google Colab and uses paths such as `/content/`. It expects image datasets and sample images to be available in the locations referenced by the cells.

1. Open the notebook in GitHub or use the Colab link at the top of the notebook.
2. Obtain the relevant datasets from a legitimate source and review their terms of use.
3. Update the dataset download and extraction cells. The saved output for the initial cats-versus-dogs Dropbox download shows that the response was HTML rather than a usable ZIP archive.
4. Update local dataset and image paths to match your environment.
5. Install compatible TensorFlow/Keras and supporting packages, then execute the notebook from the beginning.

## Evaluation status and limitations

The notebook contains training logs and training-accuracy plots. These are **not equivalent to independently measured validation or test performance**. The recorded training workflows use a limited number of steps per epoch, and the callbacks monitor training accuracy. The notebook therefore does not currently establish generalization performance or a production-ready model.

Before using this as a portfolio-quality ML project, the experiments should be updated to include:

- Reproducible dataset acquisition and documented data provenance.
- Explicit train, validation and test splits.
- Appropriate preprocessing and leakage checks.
- Validation-based checkpointing and early stopping.
- Accuracy, precision, recall, F1-score and confusion matrix on held-out data.
- Clear class definitions, ethical considerations and limitations.
- Reproducible dependency versions and execution instructions.

## Academic context

This repository preserves an academic learning project. The README documents what is present in the notebook and identifies work needed to make the experiments easier to reproduce and evaluate.


## Additional notebook: TensorFlow learning rebuild

A separate educational rebuild is available in [`tensorflow_rebuild/`](./tensorflow_rebuild/). It trains compact CNNs for Cats vs. Dogs and for the UTKFace dataset's binary labels, with explicit training/validation/test splits and held-out evaluation.

This rebuild is **not the original 2022 team implementation**. Its notebook is committed without training outputs, so no accuracy claim is made for this version until it is run and evaluated. The historical paper-reported 95% and 87% figures belong to the original project report, not this rebuild. The UTKFace task predicts dataset labels only and is not a measure of gender identity.
