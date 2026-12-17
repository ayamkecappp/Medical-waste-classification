# Medical Waste Image Classification Using Variants of Convolutional Neural Network Models

Source code and results for the paper *"Medical Waste Image Classification Using Variants of Convolutional Neural Network Models"* (2026 3rd BTS-I2C). The study compares a baseline CNN, GoogLeNet (InceptionV3 with ImageNet transfer learning), and a Convolutional Kolmogorov-Arnold Network (CKAN) on 23 medical waste classes.

## Results (test set, 1,446 images)

| Model | Accuracy | Loss | Macro-Precision | Macro-Recall | Macro-F1 | Weighted-F1 |
|---|---|---|---|---|---|---|
| CNN | 92.19% | 0.1924 | 0.92 | 0.91 | 0.91 | 0.92 |
| GoogLeNet (InceptionV3) | **95.92%** | **0.1102** | 0.95 | 0.95 | 0.95 | 0.96 |
| CKAN | 76.83% | 1.6186 | 0.80 | 0.75 | 0.74 | 0.75 |

## Data

- Dataset: [sumn2u/medical-waste](https://www.kaggle.com/datasets/sumn2u/medical-waste) (9,635 files, 9,634 readable images, 23 classes).
- Stratified split 70:15:15 with `random_state=42`: 6,743 train / 1,445 validation / 1,446 test.
- Offline oversampling of the training set only, to 420 images per class (6,743 to 9,831 images; imbalance ratio 2.81:1 to 1.41:1). No original image was discarded.
- 24 of the 1,446 test images (1.7%) have exact duplicates in the training or validation set.

## Training protocol

All models use Adam, categorical cross-entropy, batch size 16, up to 100 epochs, and EarlyStopping on validation loss (patience 10, best weights restored).

| Model | Learning rate | Initialization | Epochs run |
|---|---|---|---|
| CNN | 1e-3 | from scratch | 44 |
| GoogLeNet | 1e-3 | ImageNet (frozen backbone, trained head) | 44 |
| CKAN | 3e-5 | from scratch | 25 |

The learning rates were not tuned per model, so the comparison reflects each model under its own configuration rather than a controlled architectural comparison.

## Repository structure

- `medical-waste-image-classification.ipynb`: full notebook with outputs (data split, oversampling, training, evaluation).
- `results/`: training logs, test predictions, confusion matrices, training curves, and summary tables.
- `legacy/MedicalWaste.ipynb`: original exploratory Colab notebook from the first submission. It requires a private Google Drive copy of the dataset and is not used for the reported results.

## Reproducing

1. Open the notebook on Kaggle with a GPU and add the dataset `sumn2u/medical-waste` as input.
2. Run all cells. The split ID and the random seed are fixed, so the split is reproducible. Exact numbers may vary slightly with hardware and library versions.
