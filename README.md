# Gradient Boosting Regression using Scikit-learn

This project demonstrates the implementation of the **Gradient Boosting Regressor** algorithm using the Diabetes dataset available in Scikit-learn. It covers the complete machine learning workflow, including data loading, preprocessing checks, train-test splitting, model training, prediction, evaluation, feature importance analysis, and deviance visualization.

## Project Overview

Gradient Boosting is an ensemble learning technique that builds models sequentially, where each new model attempts to correct the errors made by the previous one. In this project, the algorithm is applied to a regression problem using the Diabetes dataset from Scikit-learn.

The notebook focuses on:

- Loading and understanding the dataset
- Performing basic preprocessing checks
- Training a `GradientBoostingRegressor`
- Evaluating model performance using Mean Absolute Error (MAE)
- Visualizing feature importance
- Plotting training and testing deviance curves

## Dataset

The project uses the built-in **Diabetes dataset** from Scikit-learn.

### Features included:
- age
- sex
- bmi
- bp
- s1
- s2
- s3
- s4
- s5
- s6

### Target:
- Disease progression measure

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## Workflow

1. Import required libraries
2. Load the Diabetes dataset
3. Convert the dataset into a Pandas DataFrame
4. Check for missing values and duplicates
5. Split data into training and testing sets
6. Train the Gradient Boosting Regressor
7. Make predictions on test data
8. Evaluate model using Mean Absolute Error
9. Analyze feature importance
10. Plot deviance curves for training and testing performance

## Model Used

```python
GradientBoostingRegressor(n_estimators=500, learning_rate=0.1, random_state=0)
```

## Evaluation Metric

The model is evaluated using **Mean Absolute Error (MAE)**.

MAE measures the average absolute difference between actual and predicted values. Lower MAE indicates better model performance.

## Visualizations

This project includes the following visualizations:

- Feature Importance Bar Plot
- Training vs Testing Deviance Curve

These plots help in understanding which features contribute most to the model and how the model behaves across boosting iterations.

## Project Structure

```bash
day_9-ml-_Gradient_Boosting/
│── gradient_boosting.ipynb
│── README.md
```

> Update the notebook filename above if your actual file name is different.

## How to Run

1. Clone the repository:
```bash
git clone https://github.com/arvind14322/day_9-ml-_Gradient_Boosting.git
```

2. Navigate to the project folder:
```bash
cd day_9-ml-_Gradient_Boosting
```

3. Install dependencies:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

4. Open the notebook in Jupyter Notebook or Google Colab.

## Learning Outcome

By working through this project, you can understand:

- How Gradient Boosting works for regression tasks
- How to use Scikit-learn ensemble models
- How to evaluate regression models properly
- How to interpret feature importance
- How to diagnose model performance using deviance curves

## Future Improvements

- Hyperparameter tuning using GridSearchCV or RandomizedSearchCV
- Cross-validation for more robust evaluation
- Trying the algorithm on larger real-world regression datasets
- Comparing Gradient Boosting with Random Forest and XGBoost

## Repository Link

[GitHub Repository](https://github.com/arvind14322/day_9-ml-_Gradient_Boosting)

## Author

**Arvind**

---

If you found this project useful, consider 
