# COVID-19 CT Scan Classification

A deep learning project that classifies chest CT scan images into three categories using PyTorch and a pretrained MobileNetV3-Large model.

The project covers the complete image classification workflow, including data exploration, image preprocessing, model training, evaluation, single-image prediction, and genetic algorithm-based hyperparameter optimization.

## Dataset

The dataset was obtained from Kaggle:

[Preprocessed CT Scans for COVID-19](https://www.kaggle.com/datasets/azaemon/preprocessed-ct-scans-for-covid19)

It contains CT scan images organized into three classes:

- `NiCT`
- `nCT`
- `pCT`

The dataset contains **19,685 images** in total.

The original images are stored locally and are not included in this repository because of their size.

Please refer to the original Kaggle page for the dataset description, license, and usage conditions.

## Exploratory Data Analysis

The dataset was explored to understand its structure and identify potential issues.

The EDA included:

- Counting images in each class and examining class distribution.
- Checking images for loading errors or corrupted files.
- Examining image dimensions and comparing image sizes.
- Displaying sample images from each class.

The dataset contains an unequal number of images across the three classes.

## Model

The project uses **MobileNetV3-Large with Transfer Learning**.

The model classifies CT scan images into the three dataset categories:

- `NiCT`
- `nCT`
- `pCT`

Images are resized to `224 × 224` before being passed to the model.

Training and validation loss and accuracy are recorded to monitor model performance across epochs.

## Model Evaluation

The model is evaluated on a separate test set.

The evaluation includes:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Training and Validation Curves

### Test Results

| Metric | Score |
|---|---:|
| Accuracy | 98.44% |
| Macro F1-score | 98.44% |
| Weighted F1-score | 98.44% |

### Per-Class Results

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| `NiCT` | 97.12% | 98.36% | 97.74% |
| `nCT` | 99.26% | 98.06% | 98.66% |
| `pCT` | 98.35% | 99.50% | 98.92% |

These results describe the model's performance on this dataset and should not be interpreted as evidence of clinical effectiveness.

## Prediction

The model supports single-image prediction and evaluation on multiple test images.

Prediction outputs include:

- Predicted Class
- Actual Class
- Confidence Score
- Correctness of Prediction

The notebook also visualizes predictions across multiple images from the test set to demonstrate model performance on different CT scans.

**Confidence** represents the model's probability score for its predicted class, while **Accuracy** measures the percentage of correctly classified images across the evaluated dataset.

## Genetic Algorithm Optimization

A dedicated notebook was added for Genetic Algorithm-based hyperparameter optimization.

The optimization notebook includes:

- Dataset loading and preprocessing.
- Training and validation dataset splitting.
- Genetic Algorithm setup.
- Hyperparameter optimization workflow.

The objective is to explore suitable training hyperparameters to improve model performance.

## Technologies

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Pillow
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
COVID-CT-Classification/
├── models/
│   └── mobilenet_v3_ct.pth
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_model_training.ipynb
│   └── 03_genetic_algorithm_optimization.ipynb
├── scans/                 # Excluded from GitHub
├── .gitignore
└── README.md
```

The dataset is stored locally and excluded from the repository.

## Running the Project

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install the required dependencies.
4. Download the dataset from Kaggle.
5. Place the dataset in the expected directory structure.
6. Open the notebooks in Jupyter Notebook or VS Code.

### Notebooks

- `01_data_exploration.ipynb`: Dataset exploration and image analysis.
- `02_model_training.ipynb`: Model training, evaluation, and image prediction.
- `03_genetic_algorithm_optimization.ipynb`: Genetic Algorithm-based hyperparameter optimization.

The notebooks contain the implementation and analysis for each stage of the project.