# 🌸 Iris Classification Project

## 📌 Overview
This project demonstrates **Iris flower classification** using **Machine Learning**.  
The Iris dataset is one of the most famous datasets in pattern recognition, consisting of 150 samples of iris flowers, each described by four features:

- 🌱 Sepal length  
- 🌱 Sepal width  
- 🌸 Petal length  
- 🌸 Petal width  

The goal is to classify the flowers into one of three species:  
- **Setosa**  
- **Versicolor**  
- **Virginica**  

---

## 📂 Dataset
The dataset used is the **Iris dataset** from `sklearn.datasets`.  
It contains **150 rows** and **4 features** with labels for each species.

---

## ⚙️ Installation & Requirements
Make sure you have Python installed (>=3.7). Install the required libraries using:

```bash
pip install -r requirements.txt
```

**requirements.txt**
```
numpy
pandas
matplotlib
seaborn
scikit-learn
```

---

## 🚀 Project Workflow
1. **Data Loading** – Import dataset from sklearn.  
2. **Data Exploration** – Check distribution, correlations, and visualization.  
3. **Data Preprocessing** – Split dataset into train/test sets.  
4. **Model Training** – Train models such as:  
   - Logistic Regression  
   - Decision Tree  
   - Random Forest  
   - Support Vector Machine (SVM)  
   - K-Nearest Neighbors (KNN)  
5. **Model Evaluation** – Compare accuracy, confusion matrix, and classification report.  
6. **Visualization** – Plot confusion matrices, decision boundaries, and feature importance.  

---

## 📊 Results
- Achieved **high classification accuracy (>95%)** using most classifiers.  
- Best performing model: **Random Forest Classifier / SVM** (depending on hyperparameters).  

---

## 🖼️ Visualizations
- Pair plots of features  
- Correlation heatmap  
- Confusion matrix for model performance  

---

## ▶️ Usage
Run the Jupyter notebook to train and evaluate models:

```bash
jupyter notebook IrisClassification.ipynb
```

Or run as a Python script (if converted):

```bash
python iris_classification.py
```

---

## 🔮 Future Improvements
- Hyperparameter tuning with GridSearchCV  
- Deployment using Flask/Django  
- Interactive dashboard with Streamlit  

---

## 🙌 Acknowledgements
- [Scikit-learn](https://scikit-learn.org/stable/datasets/toy_dataset.html#iris-plants-dataset)  
- [Iris Dataset (Fisher, 1936)](https://en.wikipedia.org/wiki/Iris_flower_data_set)  

---

✨ Built with ❤️ for learning Machine Learning basics.
