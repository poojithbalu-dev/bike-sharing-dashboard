
# Bike-Sharing Demand Analysis & Forecasting

An interactive **Streamlit** dashboard and regression workflow built on two years (2011–2012) of hourly Capital Bikeshare data to explore ridership patterns and forecast hourly rental demand for operations planning.

## Business Context & Milestones Covered
Operations teams need to anticipate hourly demand to:
- **Rebalance bikes** before rush-hour peaks so stations neither run empty nor fill up.
- **Schedule maintenance** during quieter hours and off-peak periods.
- **Target casual riders** (non-members) with timely membership offers.

This project covers **Milestones 1–5**: data loading and cleaning (`bikes_clean.csv`), exploratory analysis, time-aware model training and evaluation, saving the trained model (`bike_model.joblib`), and building an interactive Streamlit dashboard (`app.py`).

## Project Structure

```text
bike-sharing-dashboard/
├── app.py              # Interactive Streamlit dashboard & what-if predictor
├── bikes_clean.csv     # Cleaned dataset with readable labels & real units
├── bike_model.joblib   # Saved scikit-learn demand forecasting model
├── requirements.txt    # Python dependencies for local & cloud deployment
├── .gitignore          # Ignored local/cache files
└── README.md           # Project documentation
