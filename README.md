# decision_tree_implementation_in_ml_.py
This project demonstrates the implementation of a Decision Tree Classifier using Machine Learning in Python. It uses the Diabetes dataset to train and evaluate a decision tree model. The project covers data loading, feature selection, train-test splitting, model training, evaluation, optimization, and visualization of decision trees.
# 🌳 Decision Tree Implementation in Machine Learning

This project demonstrates the implementation of a **Decision Tree Classifier** using Python and Scikit-learn.  
The model is trained on the **Diabetes dataset** to predict whether a person is diabetic based on medical attributes.

---

## 📌 Project Overview

Decision Trees are supervised machine learning algorithms used for **classification and regression tasks**.  
They work by splitting the dataset into branches based on feature values, making the model easy to understand and visualize.

This project walks through the complete process of:
- Data loading
- Feature selection
- Model training
- Evaluation
- Optimization
- Tree visualization

---

## 📂 Project File

decision_tree_implementation_in_ml_.py


---

## 🔍 Steps Covered in the Project

### 1️⃣ Data Loading
- Loaded diabetes dataset using Pandas
- Assigned column names manually
- Previewed dataset structure

### 2️⃣ Feature Selection
- Selected relevant medical features such as:
  - Glucose
  - BMI
  - Age
  - Insulin
  - Blood Pressure
  - Pedigree function

### 3️⃣ Train-Test Split
- Split data into:
  - 70% training data
  - 30% testing data

### 4️⃣ Model Training
- Trained a Decision Tree Classifier
- Used default Gini index initially

### 5️⃣ Model Evaluation
- Evaluated model using **accuracy score**
- Printed classification accuracy

### 6️⃣ Decision Tree Visualization
- Visualized the trained decision tree
- Exported tree as a PNG image

### 7️⃣ Model Optimization
- Used **Entropy** as criterion
- Limited tree depth to avoid overfitting
- Re-trained and evaluated optimized model

---

## 🛠️ Technologies Used

- Python
- Pandas
- Scikit-learn
- Matplotlib
- pydotplus
- Graphviz

---

## 🚀 How to Run the Project

1. Install required libraries:
   ```bash
   pip install pandas scikit-learn matplotlib pydotplus graphviz
2. Run the script:
   ```bash
   python decision_tree_implementation_in_ml_.py

---

## 📊 Output
- Accuracy score of Decision Tree model
- Decision tree visualization saved as:
    ```bash
    diabetes.png

---

## Concepts Learned
- Decision Tree algorithm
- Feature selection
- Train-test splitting
- Model evaluation
- Overfitting control
- Tree visualization
