# Polynomial Regression using Python

## Project Overview
This project demonstrates Polynomial Regression using Python. It uses a dataset to analyze the relationship between independent and dependent variables, train regression models, visualize results, and predict values.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Libraries Used

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

from sklearn.linear_model import LinearRegression
from sklearn.preprocessing import PolynomialFeatures
```

## Dataset Information
- Dataset: manufacturing.csv
- Independent Variable: Second column of dataset
- Dependent Variable: Last column of dataset

## Project Steps

1. Import required libraries.
2. Load the dataset using Pandas.
3. Display the first and last five rows.
4. Check dataset shape and information.
5. Perform statistical analysis.
6. Check missing and duplicate values.
7. Separate independent and dependent variables.
8. Build Linear Regression model.
9. Create Polynomial Features.
10. Train Polynomial Regression model.
11. Visualize actual and predicted values.
12. Predict new values.

## Linear Regression

Linear Regression is used to find a linear relationship between independent and dependent variables.

## Polynomial Regression

Polynomial Regression is used to model nonlinear relationships between variables.

In this project, PolynomialFeatures with degree 8 is used.

```python
poly_reg = PolynomialFeatures(degree=8)

X_poly = poly_reg.fit_transform(X)

lin_reg2 = LinearRegression()
lin_reg2.fit(X_poly, y)
```

## Data Visualization

Matplotlib is used to create:
- Scatter Plot
- Linear Regression Graph
- Polynomial Regression Curve
- Actual vs Predicted Graph

## Prediction

The trained models are used to predict the output for a new input value.

```python
lin_reg.predict([[6]])

lin_reg2.predict(poly_reg.fit_transform([[6]]))
```

## How to Run the Project

**Step 1:** Clone the repository.

**Step 2:** Install required libraries.

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

**Step 3:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 4:** Open `polynomial_Regression3.ipynb`.

**Step 5:** Run all cells.

## Project Files

- `polynomial_Regression3.ipynb` – Jupyter Notebook containing the project code.
- `manufacturing.csv` – Dataset used for analysis.
- `README.md` – Project documentation.

## Learning Outcomes

- Understanding Linear Regression.
- Understanding Polynomial Regression.
- Data analysis using Pandas and NumPy.
- Data visualization using Matplotlib.
- Model training and prediction using Scikit-learn.

## Author

**Kaveri Thalkar**

