# Customer Churn Prediction

## About

A machine learning project for predicting customer churn in a telecommunications company.

The project includes data analysis, model training, customer churn prediction and a Streamlit web application.

## Tools

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Streamlit
- Jupyter Notebook
- Joblib
- SQL

## Project Structure

- `app/` — Streamlit application and trained model
- `data/` — raw, cleaned and processed data
- `notebooks/` — data analysis and model training
- `powerbi/` — Power BI dashboard
- `screenshots/` — application and dashboard screenshots
- `sql/` — SQL queries
- `requirements.txt` — project dependencies

## Model

A Random Forest Classifier was trained to predict whether a customer will leave the company.

The dataset contains 7,032 customer records and 19 input features.

### Model Results

| Metric | Score |
|---|---:|
| Accuracy | 79.25% |
| Precision | 0.64 |
| Recall | 0.49 |
| F1-score | 0.56 |

The model achieved 79.25% accuracy on the test dataset.

## Streamlit Application

The application allows users to enter customer information and receive:

- Churn probability
- Stay probability
- Predicted customer status
- Customer risk level

## How to Run

Python 3.12 is recommended.

1. Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
cd customer-churn-prediction
```

2. Create a virtual environment:

```bash
python -m venv .venv
```

3. Activate the environment:

Windows:

```powershell
.venv\Scripts\activate
```

4. Install dependencies:

```bash
pip install -r requirements.txt
pip install scikit-learn==1.6.1
```

5. Run the application:

```bash
streamlit run app/app.py
```

Open the local URL displayed in the terminal.