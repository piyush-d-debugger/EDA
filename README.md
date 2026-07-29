# Flight Price Prediction - Feature Engineering Practice

This notebook is a practice project focused on preprocessing and feature engineering for a flight price dataset.

## What I worked on

- Loaded the dataset from an Excel file
- Extracted day, month, and year from the journey date
- Split departure and arrival times into separate hour and minute columns
- Converted object columns into integer values where required
- Handled missing values
- Mapped the `Total_Stops` column to numerical values
- Extracted duration hours and minutes
- Removed unnecessary columns
- Applied One-Hot Encoding to categorical features (`Airline`, `Source`, and `Destination`)

## Libraries Used

- pandas
- openpyxl
- scikit-learn

## Dataset

The notebook uses a flight price dataset stored as:

```
flight_price.xlsx
```

## Learning Outcomes

Through this project I practiced:

- Data cleaning
- Feature engineering
- Handling missing values
- Working with date and time features
- Categorical encoding using One-Hot Encoding
- Preparing data for machine learning models

## Future Improvements

- Perform Exploratory Data Analysis (EDA)
- Train regression models
- Compare model performance
- Hyperparameter tuning
- Deploy the model using Streamlit or Flask

## Note

This project was created for learning purposes while practicing data preprocessing techniques for machine learning.
