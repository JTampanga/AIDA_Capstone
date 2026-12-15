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

### Local setup

1. Download [the project notebook](./Capstone_Saskatchewan_Pesticide_Prediction_Multilabel_Classification_Project.ipynb) and [Capstone_Data.zip](./Capstone_Data.zip).
2. Extract the ZIP and place the notebook inside the extracted `Capstone_Data` folder, next to the CSV files.
3. Open a terminal in that folder. Python 3.12 is recommended. Install the dependencies and start JupyterLab:

```sh
python -m pip install jupyterlab numpy pandas matplotlib scikit-learn
python -m jupyterlab
```

4. Open the notebook in JupyterLab and run the cells in order.

### Google Colab

Open the same notebook in Colab. Extract the data ZIP and upload the CSV files directly into `/content` rather than leaving them inside a subfolder. Run the notebook cells in order.

## Interactive Dashboard

The Streamlit dashboard allows users to estimate pesticide detection probabilities, explore historical monitoring records, visualize monitoring locations and examine model performance.

1. Inside the extracted `Capstone_Data` folder, find and extract `Saskatchewan_Pesticide_Dashboard_FINAL.zip`.
2. Open a terminal in the resulting `Saskatchewan_Pesticide_Dashboard_Final` folder, where `app.py` and `requirements.txt` are located. Run:

```sh
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

3. Open [localhost:8501](http://localhost:8501) in your browser.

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
