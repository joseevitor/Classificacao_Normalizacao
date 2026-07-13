# #  Music Genre Classification with Data Preprocessing

This project demonstrates a complete Machine Learning workflow using a Spotify songs dataset, covering data preprocessing, normalization, train-test splitting, classification, and model evaluation.

##  Project Overview

The notebook explores essential stages of a supervised machine learning pipeline:

* Data loading and exploration
* Missing value treatment
* Categorical data encoding
* Feature normalization
* Train-test split
* Genre classification using machine learning algorithms
* Performance evaluation with accuracy, F1-score, and confusion matrices

The objective is to predict the musical genre of a song based on its characteristics.

---

##  Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

---

##  Dataset

The project uses a Spotify songs dataset containing information such as:

* Duration
* Popularity
* Number of streams
* Language
* Genre
* Other song metadata

Several descriptive analyses are performed before the preprocessing stage.

---

##  Data Preprocessing

### Handling Missing Values

Missing values are treated using:

* Mean imputation for numerical features
* `"Unknown"` category for missing language values

### Feature Encoding

Categorical variables are converted into numerical representations using:

* `LabelEncoder`

Applied to:

* Genre
* Language

### Feature Normalization

Numerical attributes are normalized using:

* `MinMaxScaler`

Normalized features:

* Duration
* Popularity
* Stream count

This step ensures that all numerical variables are on a similar scale, improving model performance.

---

##  Machine Learning Models

### K-Nearest Neighbors (KNN)

A KNN classifier is trained using:

```python
KNeighborsClassifier(n_neighbors=5)
```

### Decision Tree

A Decision Tree classifier is trained using:

```python
DecisionTreeClassifier(random_state=42)
```

---

##  Model Evaluation

The models are evaluated using:

* Accuracy
* F1-Score
* Classification Report
* Confusion Matrix

Visualization includes:

* Confusion matrices for each classifier
* Comparative bar chart between models

---

##  Project Structure

```text
Classificacao_Normalizacao_Treino_Teste.ipynb
README.md
spotify_songs_dataset.csv
```

---

##  Learning Objectives

This notebook was developed to practice fundamental concepts of Machine Learning:

* Data cleaning
* Feature engineering
* Data normalization
* Dataset splitting
* Classification algorithms
* Model evaluation metrics
* Result visualization

---

##  Results

The notebook compares the performance of KNN and Decision Tree classifiers, providing insights into how different algorithms behave when applied to music genre prediction.


