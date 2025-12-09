# Power Compensation Using Artificial Intelligence

This project applies machine-learning techniques to improve power compensation in electrical power systems. The main objective is to predict the power factor (PF) using real electrical measurements and demonstrate how AI-based prediction can help reduce electrical losses and improve overall system efficiency.

The project was developed as part of the **CSE 301 – Artificial Intelligence** course.

## Dataset

The dataset used in this project is publicly available on Kaggle:

Electrical Power Quality Meter Dataset  
https://www.kaggle.com/datasets/atechnohazard/electrical-power-quality-meter-dataset

The dataset contains real measurements from a power quality meter, including voltage, current, active power, reactive power, apparent power, and power factor.

> Note: The dataset is not included in this repository. Please download the CSV file from Kaggle and place it in the same directory as the notebook before running the code.

## Tools and Libraries

The project is implemented in Python using Jupyter Notebook and the following libraries:

- pandas  
- numpy  
- scikit-learn  
- matplotlib  
- seaborn  

Install all required libraries using:

```bash
pip install -r requirements.txt
How to Run the Project
Clone this repository:

bash
Copy code
git clone https://github.com/MohammedAljuhani1/power-compensation-ai.git
Download the dataset from Kaggle and place the CSV file in the project folder.

Open Jupyter Notebook:

bash
Copy code
jupyter notebook
Open the notebook file and run all cells in order.

The notebook performs the following steps:

Data loading and cleaning

Feature selection and normalization

Training of machine-learning models

Model evaluation and comparison

Power factor prediction

Estimation of loss reduction and energy savings

Machine Learning Models Used
Linear Regression

Random Forest Regressor (best performing model)

Support Vector Regression (SVR)

The Random Forest model was selected because it achieved the highest accuracy and lowest prediction error compared to other models.

Results Summary
The AI model predicts power factor values with high accuracy

Random Forest achieved the best performance among all models

Slight improvement in power factor stability was observed

Estimated reduction in electrical losses using AI-based compensation

License
This project is open source and released under the MIT License.



