# Gold Recovery – Industrial Process Optimization

## Project Description

This project focuses on analyzing an industrial gold recovery process and developing machine learning models to predict gold recovery rates at different processing stages.

The objective is to support process monitoring and operational analysis by estimating gold recovery during the rougher flotation stage and the final purification stage.

## Business Problem

An industrial mining company needs to improve its understanding of gold recovery performance throughout its production process.

Accurately predicting recovery rates can help support operational monitoring, identify potential variations in process performance, and provide additional information for evaluating production efficiency.

The challenge is to develop reliable predictive models using available process measurements and operational data.

## Project Objectives

- Explore and understand the industrial gold recovery datasets.
- Verify the accuracy of the provided recovery calculations.
- Identify missing values and anomalous measurements.
- Analyze changes in metal concentrations across processing stages.
- Prepare relevant features for predictive modeling.
- Train and compare regression models.
- Evaluate model performance using the weighted sMAPE metric.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Methodology

### 1. Data Exploration and Validation

- Examined the training, test, and full datasets.
- Analyzed missing values and dataset structure.
- Verified the rougher recovery calculation using Mean Absolute Error (MAE).
- Identified 34 columns unavailable in the test dataset and excluded them from the model features.

### 2. Data Preprocessing

- Applied forward fill to handle missing values.
- Compared metal concentrations across different processing stages.
- Analyzed particle size distributions between training and test datasets.
- Identified anomalous records with zero total metal concentration.
- Removed 1,732 anomalous training records and 371 test records.

### 3. Exploratory Process Analysis

Analyzed the concentration of gold (Au), silver (Ag), and lead (Pb) throughout the processing stages:

- Raw material feed.
- Rougher flotation.
- Primary cleaning.
- Final concentrate.

This analysis helped examine how metal concentrations changed throughout the industrial process.

### 4. Model Development

Developed and evaluated two regression algorithms:

- Linear Regression
- Random Forest Regressor

Both models were evaluated using 5-fold cross-validation.

Separate models were trained to predict rougher recovery and final recovery.

### 5. Model Evaluation

The weighted sMAPE metric was used to compare model performance.

The final metric assigns:

- 25% weight to rougher recovery sMAPE.
- 75% weight to final recovery sMAPE.

## Key Results

### Cross-Validation Results

| Model             | Weighted sMAPE |
| ----------------- | -------------: |
| Linear Regression |           8.87 |
| Random Forest     |           5.62 |

Random Forest achieved the lowest weighted sMAPE and was selected as the final model.

### Final Test Results

| Metric                 | Result |
| ---------------------- | -----: |
| Rougher Recovery sMAPE |  11.09 |
| Final Recovery sMAPE   |  12.11 |
| Weighted sMAPE         |  11.86 |

The final models were trained using the complete cleaned training dataset and evaluated on the test dataset.

## Business Insights & Applications

This project demonstrates how predictive analytics can support industrial process monitoring and performance evaluation.

Potential business applications include:

- Monitoring expected gold recovery rates across processing stages.
- Supporting operational analysis through predictive estimates.
- Identifying potential variations in recovery performance.
- Providing quantitative information to support process evaluation.
- Helping industrial teams make more informed operational decisions.

## Project Structure

```text
gold-recovery-process-optimization/
│
├── goldrecovery_sprint13.ipynb
└── README.md
```

## Local Execution

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/gold-recovery-process-optimization.git
```

2. Install the required libraries:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

3. Download the original datasets and place them in the expected directory:

```text
/datasets/
├── gold_recovery_train.csv
├── gold_recovery_test.csv
└── gold_recovery_full.csv
```

4. Open the notebook using Jupyter:

```bash
jupyter notebook
```

5. Run the notebook cells sequentially.

**Note:** The original datasets are not included in this repository.

## Project Outcome

Developed a predictive modeling workflow to estimate gold recovery rates at different stages of an industrial process.

The project combines data validation, exploratory analysis, anomaly detection, preprocessing, and regression modeling to demonstrate how machine learning can contribute to industrial performance monitoring and operational decision-making.
