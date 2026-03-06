# Glass Type Classification using Random Forest

This repository contains a machine learning project focused on classifying different types of glass based on their chemical composition. This is a classic multi-class classification problem frequently used in forensic science to identify glass fragments found at crime scenes.

## 📁 Project Structure

* `Random Forest.ipynb`: The main Jupyter Notebook containing Exploratory Data Analysis (EDA), model training, and performance evaluation.
* `glass.xlsx - glass.csv`: The primary dataset containing chemical features and glass labels.
* `glass.xlsx - Description.csv`: Detailed documentation of the features and glass type mappings.

## 📊 Dataset Overview

The dataset includes 214 observations with 9 chemical attributes (features) and 1 target variable (`Type`):

| Attribute | Description |
| :--- | :--- |
| **RI** | Refractive Index |
| **Na, Mg, Al, Si, K, Ca, Ba, Fe** | Weight percent of corresponding oxides (Sodium, Magnesium, etc.) |
| **Type** | Glass class (e.g., Building windows, Vehicle windows, Tableware, Headlamps) |

## 🚀 Machine Learning Workflow

1.  **Exploratory Data Analysis (EDA)**: Analyzed feature distributions and checked for class imbalance (crucial for this dataset).
2.  **Preprocessing**: Handled any missing data and performed feature scaling where necessary.
3.  **Ensemble Modeling**: Implemented the **Random Forest Classifier** to leverage bagging techniques and reduce overfitting.
4.  **Evaluation**: Assessed the model using Accuracy, Precision, Recall, and F1-score to ensure reliable classification across all 7 glass types.



## 🛠️ Requirements

To run the notebook, ensure you have the following Python libraries installed:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
