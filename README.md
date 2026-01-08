# Zillow-Predictive-Power-House-Price-Prediction-Model
Created a house price prediction model using Zillow data, incorporating advanced machine learning techniques to analyze factors like location, square footage, number of bedrooms, and market conditions.The model aims to predict home prices with high accuracy, offering valuable insights for real estate investors, buyers, and sellers.
*This project was originally completed as part of a Data Analytics & AI Bootcamp and later curated for portfolio presentation.*
## Project Overview

The traditional method of valuing homes is often influenced by subjective opinions and market sentiments. This project uses **supervised machine learning** to create a more objective and data-driven approach to estimate housing prices.

---

## Dataset

- **Source:** [Kaggle - Ames Housing Dataset](https://www.kaggle.com/datasets/prevek18/ames-housing-dataset)
- **Format:** CSV
- **Features:** 82 original features (reduced to 4 selected for modeling)
- **Target:** `SalePrice` (House sale price)

---

## Objectives

- Load, explore, and clean the dataset.
- Visualize relationships between key features and target variable.
- Select meaningful features based on correlation and data quality.
- Train and evaluate a **Linear Regression** model.
- Analyze model performance using standard metrics.

---

## Tools & Technologies

- Python
- pandas
- matplotlib & seaborn
- scikit-learn

---

## Methodology

1. **Data Loading & Inspection**
   - Used `pandas` to load the CSV and inspect the structure and missing values.

2. **Exploratory Data Analysis (EDA)**
   - Used visualizations to understand patterns and relationships.
   - Handled missing data (`Garage Cars` filled with 0).

3. **Feature Selection**
   - Chose 4 features based on domain relevance and correlation with sale price:
     - `Year Built`
     - `Garage Cars`
     - `Overall Qual`
     - `Gr Liv Area`

4. **Data Visualization**
   - Histograms, boxplots, scatter plots, and correlation heatmaps.

5. **Model Development**
   - Split dataset into train/test (80/20).
   - Trained a Linear Regression model using `scikit-learn`.

6. **Model Evaluation**
   - Used **R-squared**, **MSE**, and **RMSE**.
   - Achieved **R² ≈ 0.77**, RMSE ≈ \$41,000.

---

## Results

- Cleaned and reduced dataset from 82 to 4 meaningful features.
- Achieved an R² score of **0.77**, indicating decent prediction performance.
- Learned the importance of **EDA, feature selection**, and **linear regression fundamentals**.

---

## Challenges

| Challenge | Solution |
|----------|----------|
| Too many features (82) | Used EDA and correlation heatmap to reduce features |
| Used irrelevant feature (`Lot Area`) | Dropped after correlation analysis |
| Choosing a suitable model | Chose Linear Regression based on data patterns |

---

## Conclusion

This beginner-friendly project helped solidify key concepts in:
- **Linear regression modeling**
- **Data preprocessing**
- **Feature selection**
- **Model evaluation**
