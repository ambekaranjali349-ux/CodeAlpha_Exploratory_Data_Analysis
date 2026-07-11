# CodeAlpha_Exploratory_Data_Analysis
Exploratory Data Analysis (EDA) on a custom dataset for CodeAlpha Internship.
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import seaborn as sns

# 1. Create a dummy dataset mimicking the scraped data
data = {
    "Title": [
        "A Light in the Attic",
        "Tipping the Velvet",
        "Soumission",
        "Sharp Objects",
        "Sapiens",
        "The Requiem Red",
        "The Dirty Little Secrets",
        "The Coming Woman",
        "The Boys in the Boat",
        "The Black Maria",
    ],
    "Price_£": [51.77, 53.74, 50.10, 47.82, 54.23, 22.65, 33.34, 17.93, 22.60, 52.15],
    "Rating": [
        "Three",
        "One",
        "One",
        "Four",
        "Five",
        "One",
        "Four",
        "Three",
        "Four",
        "One",
    ],
}

df = pd.DataFrame(data)

# 2. Explore the structure
print("--- Data Structure Exploration ---")
print(df.info())

# 3. Clean & Map Categorical Ratings to Numbers
rating_map = {"One": 1, "Two": 2, "Three": 3, "Four": 4, "Five": 5}
df["Rating_Numeric"] = df["Rating"].map(rating_map)

print("\n--- Statistical Summary ---")
print(df.describe())

print("\n--- Checking for Missing Values ---")
print(df.isnull().sum())

# 4. Identify Trends: Average price by rating
avg_price_by_rating = (
    df.groupby("Rating_Numeric")["Price_£"].mean().reset_index()
)
print("\n--- Trend Analysis (Avg Price by Rating) ---")
print(avg_price_by_rating)

print("\n✅ EDA Finished Successfully.")












