# Air Pollution Analysis and Prediction Using Machine Learning

## Project Overview

Air Pollution Analysis and Prediction is a Machine Learning project developed to analyze air pollution levels and predict average pollutant concentrations using real-world air quality data.

The project uses historical pollution data to identify patterns, understand pollution trends, and predict pollutant levels based on different parameters such as state, city, pollutant type, minimum pollutant level, and maximum pollutant level.

## Objectives

- Analyze air pollution data across different states and cities.
- Identify pollution patterns and trends.
- Understand the distribution of different pollutants.
- Perform data cleaning and preprocessing.
- Apply Machine Learning regression algorithms.
- Predict average pollutant concentrations.
- Evaluate the performance of the prediction model.

## Dataset

The dataset is collected from the National Data and Analytics Platform (NDAP).

### Dataset Features

| Feature | Description |
|---|---|
| State | Name of the state |
| City | Name of the city |
| Pollutant_ID | Type of pollutant |
| Pollutant_Min | Minimum pollutant concentration |
| Pollutant_Max | Maximum pollutant concentration |
| Pollutant_Avg | Average pollutant concentration (Target) |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Data Collection
2. Data Loading
3. Data Cleaning and Preprocessing
4. Exploratory Data Analysis (EDA)
5. Data Visualization
6. Label Encoding
7. Train-Test Splitting (80:20)
8. Machine Learning Model Training
9. Model Evaluation
10. Pollution Level Prediction

## Data Visualization

The project uses different visualizations to understand air pollution patterns:

- Line Plot
- Bar Plot
- Distribution Plot
- Heatmap
- Scatter Plot

These visualizations help identify relationships and trends in pollution data.

## Machine Learning Algorithm

**Random Forest Regression**

Random Forest Regression is used to predict the average pollutant concentration based on the input features.

The target variable is:

`Pollutant_Avg`

Input features include:

- State
- City
- Pollutant_ID
- Pollutant_Min
- Pollutant_Max

## Model Evaluation

The model performance can be evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared Score (R²)

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## How to Run

1. Download or clone the repository.
2. Open the project folder in Jupyter Notebook or VS Code.
3. Install the required libraries.
4. Open the project notebook or Python file.
5. Run the code to analyze the dataset and generate predictions.

## Expected Outcome

The project helps analyze air pollution patterns and predict average pollutant concentrations using Machine Learning. It provides insights into pollution trends across different cities and states.

## Future Scope

- Include more historical air quality data.
- Compare multiple regression algorithms.
- Improve prediction accuracy.
- Develop an interactive web application.
- Extend the analysis to more locations and pollutants.

## Author

**Yuvraj Singh**

B.Tech – Computer Science Engineering  
Minor in Data Science

