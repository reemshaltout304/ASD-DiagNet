# ASD-DiagNet
### Autism Spectrum Disorder Classification using Functional Brain Connectivity and Multi-Task Autoencoders

## Project Overview

This project explores the classification of Autism Spectrum Disorder (ASD) using functional brain connectivity data from the ABIDE dataset.

The implementation extracts functional connectivity features from brain-region time series, applies eigenvector-based similarity analysis for data augmentation, and uses a Multi-Task Autoencoder for classification and feature reconstruction.

The project also includes traditional machine learning baselines such as Support Vector Machine (SVM) and Random Forest.

## Dataset

The project uses data from the **ABIDE (Autism Brain Imaging Data Exchange)** dataset.

The notebook expects:
- Functional time-series data from the ABIDE dataset.
- Phenotypic information from `Phenotypic_V1_0b_preprocessed1.csv`.
- Functional data organized using the CPAC preprocessing pipeline.

The notebook maps the diagnosis labels as follows:
- `DX_GROUP = 1`: Autism Spectrum Disorder (ASD).
- `DX_GROUP = 2`: Typically Developing (Control).

**Note:** The dataset is not included in this repository. Users must obtain the data separately and configure the paths in the notebook.

## Methodology

### 1. Functional Connectivity Extraction
- Loads regional brain time-series data.
- Calculates correlation matrices using NumPy.
- Extracts the lower-triangular correlation values as feature vectors.
- Saves computed correlation features using Pickle for reuse.

### 2. Eigenvalue and Eigenvector Analysis
For the ASD-DiagNet method, the notebook:
- Computes eigenvalues and eigenvectors from correlation matrices.
- Normalizes eigenvalue weights.
- Calculates similarity between samples using eigenvector-based representations.

### 3. Data Augmentation
The `CC200Dataset` class implements an augmentation approach based on EROS similarity.

The implementation uses:
- Similarity between samples.
- Same-class neighboring samples.
- Interpolation-based augmentation.

### 4. Multi-Task Autoencoder
The notebook defines an `MTAutoEncoder` model with two learning objectives:

- **Reconstruction:** Reconstructs the input connectivity features.
- **Classification:** Predicts the binary diagnostic label.

The training process combines reconstruction loss and binary classification loss.

### 5. Machine Learning Baselines
The notebook also includes:
- Support Vector Machine (SVM).
- Random Forest Classifier.

These models are used as baseline approaches for comparison.

### 6. Evaluation Strategy
The implementation includes:
- Stratified K-Fold cross-validation.
- Repeated evaluation runs.
- Accuracy.
- Sensitivity.
- Specificity.

The ASD-DiagNet configuration uses 10 folds, with training configured for 25 epochs.

## Technologies Used

- Python
- NumPy
- Pandas
- PyTorch
- Scikit-learn
- SciPy
- Matplotlib
- Pickle

## Project Structure

```text
ASD-DiagNet/
│
├── ASD-DiagNet.ipynb
└── README.md
```

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/reemshaltout304/ASD-DiagNet.git
```

2. Install the required libraries:

```bash
pip install numpy pandas matplotlib scipy scikit-learn torch pyprind
```

3. Download and prepare the ABIDE dataset and its phenotypic information.

4. Update the dataset paths in the notebook to match your local environment.

5. Open the notebook using Jupyter Notebook or Google Colab and run the cells.

## Important Notes and Limitations

- The notebook uses hard-coded local file paths that must be updated before running in another environment.
- The ABIDE dataset and phenotypic CSV file are not included in this repository.
- The default functional connectivity atlas is CC200. Other atlas options are mentioned in the notebook.
- The notebook requires the functional time-series files to follow the expected directory and naming structure.
- Training and evaluation depend on the availability and correct preparation of the original dataset.
- The notebook's training loop skips batches that do not match the configured batch size.
- The reported evaluation metrics should be verified by running the notebook in a properly configured environment.
- This project is an experimental research implementation and is not a clinically validated diagnostic tool.

## Future Improvements

- Make dataset paths configurable instead of hard-coded.
- Improve data loading and preprocessing.
- Review training behavior for incomplete batches.
- Add systematic model evaluation and result visualization.
- Explore additional feature selection and classification approaches.
- Validate performance on independent data.

## Disclaimer

This project is intended for educational and research purposes only. It should not be used as a substitute for professional medical diagnosis or clinical decision-making.
