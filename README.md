# Biodiversity in U.S. National Parks  
**Exploratory Data Analysis & Interpretable Machine Learning**

## Project Overview

This project analyzes biodiversity data from U.S. National Parks to explore patterns in species diversity, conservation status, and ecological risk. Using exploratory data analysis (EDA) and an interpretable machine learning model, the project examines how observable species characteristics relate to conservation concern.

The goal is not to maximize predictive accuracy, but to demonstrate **analytical reasoning, interpretability, and structured storytelling** using real-world ecological data.

---

## Research Questions

- How does species diversity vary across national parks?
- Which biological categories exhibit higher conservation concern?
- Are species category and observation frequency associated with conservation risk?

---

## Data Sources

- **`species_info.csv`**  
  Contains species-level information including category and conservation status.

- **`observations.csv`**  
  Contains observation counts for species across different national parks.

These datasets were merged using scientific names to enable park-level and species-level analysis.

---

## Methods & Approach

### 1. Exploratory Data Analysis
- Analyzed species distribution by biological category
- Examined conservation status across categories
- Compared biodiversity levels across national parks
- Identified class imbalance and dataset limitations

### 2. Feature Engineering
- Created a binary target variable indicating conservation risk
- Encoded categorical features for modeling
- Used observation frequency as a proxy for species rarity

### 3. Machine Learning (Interpretability-Focused)
- Framed the task as a binary classification problem
- Trained a **Logistic Regression** model with class balancing
- Evaluated model behavior using a confusion matrix
- Interpreted coefficients and odds ratios to explain predictions

The model emphasizes **explainability over performance**, aligning with conservation-focused decision-making contexts.

---

## Key Findings

- Biodiversity is unevenly distributed across national parks, with plant species dominating total counts.
- Animal categories, particularly birds and mammals, show higher relative levels of conservation concern.
- Lower observation frequency is associated with increased conservation risk.
- Species category provides meaningful signal for identifying at-risk species, even in a simple model.

---

## Tools & Technologies

- Python  
- Pandas / NumPy  
- Matplotlib / Seaborn  
- Scikit-learn  
- Jupyter Notebook  

---

## Project Structure

├── biodiversity.ipynb
├── species_info.csv
├── observations.csv
└── README.md

---

## Limitations & Future Work

- Strong class imbalance limits predictive performance
- Ecological complexity is not fully captured by the available features
- Future extensions could include:
  - Time-series analysis of observations
  - Geographic and environmental features
  - Additional modeling approaches for comparison

---

## Why This Project Matters

This project demonstrates:
- Structured exploratory analysis
- Thoughtful handling of imbalanced data
- Clear communication of model behavior
- Practical use of interpretable machine learning

It reflects how data science can support conservation insight without relying on opaque or overly complex models.