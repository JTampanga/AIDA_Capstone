# Predicting Pesticide Detection in Saskatchewan Surface Water Using Machine Learning

## Project Overview

This project investigates the application of machine learning to predict pesticide detection in Saskatchewan surface water using publicly available water-monitoring, weather and land-use data.

It was developed as part of the Artificial Intelligence and Data Analytics Capstone project at Saskatchewan Polytechnic.

## Research Question

Can publicly available water-monitoring and environmental data be used to estimate the probability of detecting specific pesticides in Saskatchewan surface water using machine learning?

## Dataset

- Study period: 2022–2024
- Monitoring sites: 63
- Water samples: 530
- Pesticide test records: 95,405
- Pesticides investigated: 230
- Selected pesticides: 30
- Input features: 21

## Methodology

The project applies multilabel classification using Binary Relevance, a problem transformation technique that converts the prediction task into 30 independent binary classification problems.

Two machine learning algorithms were implemented and compared:

- Random Forest
- Gradient Boosting

The dataset was divided by monitoring site into approximately 80% development and 20% testing, with no overlapping monitoring sites.

## Model Performance

Random Forest performed better overall. The saved Random Forest model used in the interactive dashboard achieved:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 72.4% |
| Precision | 50.4% |
| Recall | 82.7% |
| F1-score | 62.6% |

The dashboard uses an earlier saved model run with pesticide-specific decision thresholds. The latest notebook contains a separate model comparison.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Streamlit
- Jupyter Notebook
- Google Colab

## How to Run the Project

Download or clone the repository. Python 3.12 is recommended.

Install the required libraries:

`python -m pip install -r requirements.txt`

Prepare the datasets:

`python prepare_data.py`

Open the following notebook in Jupyter Notebook or Google Colab:

`Capstone_Saskatchewan_Pesticide_Prediction_Multilabel_Classification.ipynb`

For Google Colab, upload the notebook, `datasets.zip` and `prepare_data.py` into the runtime. Run the data preparation script before executing the remaining notebook cells.

## Interactive Dashboard

The Streamlit dashboard allows users to estimate pesticide detection probabilities, explore historical monitoring records, visualize monitoring locations and examine model performance.

To launch the dashboard, navigate to the dashboard folder and run:

`python -m streamlit run app.py`

Open http://localhost:8501 in your browser.

## Limitations

Model predictions are intended to support environmental monitoring and pesticide screening, not replace laboratory testing. Missing environmental data, incomplete land-use coverage and limited monitoring locations remain important limitations.

## Data Sources

- [Health Canada — Canadian Water Monitoring Program for Pesticides](https://open.canada.ca/data/en/dataset/b426d8e9-9d77-478b-ba2c-d25eb34ea228)
- [Environment and Climate Change Canada — Historical Climate Data](https://climate.weather.gc.ca/)
- Project land-use datasets included in the data archive.

## Published Article

[Predicting Pesticide Detection in Saskatchewan Surface Water Using Machine Learning — Medium](https://medium.com/@jamestampanga/predicting-pesticide-detection-in-saskatchewan-surface-water-using-machine-learning-1d3f5c673083)

## Project Team

- James Tampanga
- Charles Adibe
- Nnamuchi Wilfred

**Institution:** Saskatchewan Polytechnic

**Program:** Artificial Intelligence and Data Analytics

**Year:** 2026
