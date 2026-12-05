# Linear Regression on Improved Programs Dataset

## Project Overview

This project applies **Linear Regression**, a supervised machine learning algorithm, to analyze the `improved_programs.csv` dataset.

The main objective is to explore the relationship between program characteristics and the number of instructions in each program, using feature engineering, data visualization, model training, and evaluation.

## Dataset

The dataset contains 1,000 records and two original columns:

- `id`: A unique identifier for each program.
- `program`: A JSON-encoded sequence of arithmetic instructions.

Since the original dataset does not contain a numerical target variable, a target was engineered for this educational regression task.

### Target Variable

`instruction_count`: The total number of instructions in each program.

## Feature Engineering

The original program sequences were processed to extract numerical features, including:

- `add_ratio`: Proportion of addition instructions.
- `subtract_ratio`: Proportion of subtraction instructions.
- `multiply_ratio`: Proportion of multiplication instructions.
- `divide_ratio`: Proportion of division instructions.
- `unique_registers`: Number of unique registers used.
- `max_register`: Maximum register index.
- `mean_source_register`: Average source register index.
- `mean_destination_register`: Average destination register index.
- `max_destination_register`: Maximum destination register index.
- `reused_destination_ratio`: Ratio of reused destination registers.

These features were used as inputs to the regression model.

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Import the required libraries.
2. Load and inspect the dataset.
3. Explore the dataset structure and check for missing or duplicated values.
4. Parse the JSON-encoded program instructions.
5. Perform feature engineering.
6. Define the input features (X) and target variable (y).
7. Perform Exploratory Data Analysis (EDA).
8. Split the dataset into training and testing sets (80% training, 20% testing).
9. Train a Linear Regression model.
10. Generate predictions.
11. Evaluate model performance.
12. Visualize actual vs. predicted values.

## Model Evaluation

The model was evaluated using the following metrics:

| Metric | Result |
|---|---:|
| Mean Squared Error (MSE) | 610.70 |
| Root Mean Squared Error (RMSE) | 24.71 |
| Mean Absolute Error (MAE) | 18.28 |
| R² Score | 0.8214 |

The model achieved an R² score of approximately **82.14%** on the test set.

## Visualizations

The notebook includes visualizations for:

- Distribution of instruction counts.
- Relationships between selected features and the target.
- Correlation heatmap.
- Actual vs. predicted values.
- A simple linear regression relationship.

## Important Note

The target variable (`instruction_count`) is derived directly from the program sequences, and the input features are also extracted from those sequences.

Therefore, this project is an educational demonstration of Linear Regression, feature engineering, and model evaluation. It should not be interpreted as a real-world system for predicting the length of an unseen program before its instructions are available.

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_LINK
   ```

2. Navigate to the project folder:

   ```bash
   cd YOUR_PROJECT_FOLDER
   ```

3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Run `Linear_Regression_Improved_Programs.ipynb`.

## Project Structure

```text
Linear-Regression-Project/
│
├── improved_programs.csv
├── Linear_Regression_Improved_Programs.ipynb
├── requirements.txt
└── README.md
```

## Conclusion

This project provided practical experience with the complete basic machine learning workflow, from data exploration and preprocessing to feature engineering, model training, evaluation, and visualization.

It also demonstrated how Linear Regression can be implemented and evaluated using Python and Scikit-learn.

