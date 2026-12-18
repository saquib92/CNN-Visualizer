# TensorFlow CNN Rebuild

This notebook is a **separate educational rebuild** of the image-classification workflow associated with the original CNN Algorithm Visualizer project. It is not a byte-for-byte reproduction of the 2022 team implementation.

## Experiments

1. **Cats vs. Dogs** — loads the public dataset with TensorFlow Datasets, creates training/validation/test splits, trains a compact CNN from scratch, and evaluates it on the held-out test split.
2. **UTKFace dataset labels** — downloads the UTKFace dataset using KaggleHub, balances the two dataset labels by downsampling (up to 5,000 images per label), creates stratified training/validation/test splits, trains a CNN, and evaluates it on the held-out test split.

The second task predicts the dataset's male/female label from a face image. It does not determine a person's gender identity and should not be used for consequential decisions about people.

## Model workflow

- Resize images to 224 × 224 and scale pixel values to the 0–1 range.
- Apply training-time random flip, rotation and zoom augmentation.
- Train a sequential CNN with convolution, max-pooling, global-average-pooling, dense and dropout layers.
- Use Adam, binary cross-entropy and early stopping based on validation loss.
- Evaluate with held-out test data and plot training/validation curves.

## Run in Google Colab

1. Open [the notebook](./CNN_Algorithm_Visualizer_Rebuild.ipynb) in GitHub.
2. Open it in Google Colab.
3. Choose a GPU runtime where available (for example, T4).
4. Run cells from top to bottom.
5. For UTKFace, authenticate with Kaggle and accept the dataset's terms before downloading.

The notebook uses TensorFlow Datasets for Cats vs. Dogs and KaggleHub for UTKFace. The face-image loader accepts JPEG and PNG images.

## Dependencies

The notebook installs `tensorflow-datasets` and `kagglehub` in its Colab setup cell. The other dependencies are listed in [requirements.txt](./requirements.txt). Google Colab already provides TensorFlow in its standard runtime, but a local environment needs a compatible TensorFlow installation.

## Results and reproducibility

**No training outputs or measured accuracy values are included in this committed notebook yet.** Run the notebook to generate fresh metrics for these exact train/validation/test splits. Do not copy the original paper's reported 95% and 87% results into this rebuild, and do not treat a result from another experiment as if it came from this notebook.

The saved model files are written to the Colab `/content` directory and are not committed to this repository. For a reproducible report, record the TensorFlow version, dataset counts, split sizes, test accuracy, precision, recall, F1-score and confusion matrix from the completed run.

## Relationship to the original project

- [Original 2022 notebook](../CNN3.ipynb) — the archived team-project notebook.
- [Main repository README](../README.md) — overview and limitations of both notebooks.

