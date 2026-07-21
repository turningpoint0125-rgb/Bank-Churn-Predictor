# 🏦 Bank Churn Predictor

A simple, focused Streamlit app that predicts whether a bank customer is likely to churn, using a
Gradient Boosting classifier trained on standard banking customer attributes.

**🔗 Live app:** https://bank-churn-predictor-qwtdg694w8tgvb3hqpqqjl.streamlit.app/

## Features

- Clean, form-based input for all customer attributes: gender, age, credit score, tenure, account
  balance, number of products, estimated salary, credit card ownership, active-member status, and
  country.
- Encodes categorical fields (gender via `LabelEncoder`, country via `OneHotEncoder`) exactly as
  they were encoded during training.
- Returns a clear **Yes/No churn** verdict with color-coded messaging, plus the model's underlying
  churn probability.

## Tech Stack

- **Frontend:** Streamlit
- **Modeling:** scikit-learn — Gradient Boosting Classifier (`GBC Model.pkl`)
- **Encoders:** `LabelEncoder` for gender (`Labelencod.pkl`), `OneHotEncoder` for country
  (`ohe.pkl`)

## Project Structure

```
Bank-Churn-Predictor/
├── app.py                 # Streamlit form + prediction logic
├── churn file.ipynb        # Data exploration & model training notebook
├── GBC Model.pkl            # Trained Gradient Boosting model (loaded at runtime)
├── Labelencod.pkl            # Fitted LabelEncoder for gender
├── ohe.pkl                    # Fitted OneHotEncoder for country
└── requirements.txt
```

> Note: `GBC Model.pkl`, `Labelencod.pkl`, and `ohe.pkl` are loaded by the app at prediction time
> and should sit alongside `app.py`.

## Getting Started

```bash
git clone https://github.com/turningpoint0125-rgb/Bank-Churn-Predictor.git
cd Bank-Churn-Predictor
pip install -r requirements.txt
streamlit run app.py
```

## Usage

1. Fill out the **Customer Information** form (gender, age, credit score, tenure, balance,
   products, salary, credit card, active member, country).
2. Click **Predict Churn**.
3. Read the result — a red "Likely to Churn" or green "Safe" verdict, along with the churn
   probability.

## Disclaimer

Educational project trained on a public banking customer dataset — not intended for real
financial decision-making.
