# Metal Classification using K-Nearest Neighbors (KNN)

A Machine Learning project that classifies different types of metals based on their physical and electrical properties using the **K-Nearest Neighbors (KNN)** algorithm.

## Overview

This project uses supervised machine learning to identify four different types of metals based on two numerical features:

- **Density (g/cm³)**
- **Electrical Conductivity (MS/m)**

The goal is to explore how machine learning can distinguish between metals using their measurable properties.

## Supported Classes

The model is designed to classify the following metals:

| Metal | Class Label |
|---|---|
| Gold | Gold |
| Silver | Silver |
| Copper | Copper |
| Brass | Brass |

## Dataset

The dataset contains **448 samples** with three columns:

- `Density_g_cm3`: Metal density.
- `Conductivity_MS_m`: Electrical conductivity.
- `Class`: Metal category (target variable).

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Machine Learning Workflow

1. **Data Loading:** Importing the dataset using Pandas.
2. **Data Splitting:** Splitting the dataset into training (80%) and testing (20%) sets.
3. **Data Visualization:** Visualizing the training data using Matplotlib.
4. **Model Training:** Training a K-Nearest Neighbors classifier.
5. **Classification:** Using density and electrical conductivity as input features.

## Project Structure

```text
Metal-Classification-KNN/
│
├── main.ipynb
├── knn_jewelry_metals.xlsx
└── README.md
```

## Installation & Usage

### 1. Clone the repository

```bash
git clone https://github.com/amirhoseinkamali/Metal-Classification-using-K-Nearest-Neighbors-KNN-.git
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib scikit-learn openpyxl jupyter
```

### 3. Run the notebook

```bash
jupyter notebook main.ipynb
```

Make sure `knn_jewelry_metals.xlsx` is in the same directory as the notebook.

## Future Improvements

- Hyperparameter tuning for KNN.
- Model evaluation using accuracy and other classification metrics.
- Feature scaling and normalization.
- Confusion matrix visualization.
- Testing the model with new metal samples.

## Author

**Amirhosein Kamali**

Student & Programmer | Interested in Artificial Intelligence and Machine Learning

- GitHub: [@amirhoseinkamali](https://github.com/amirhoseinkamali)

---

*This project is part of my journey in learning and exploring Machine Learning.*
