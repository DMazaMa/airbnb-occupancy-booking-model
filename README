# Airbnb Booking & Occupancy Prediction (Machine Learning)

## Overview
This project analyzes **booking and occupancy patterns in the Airbnb market** using large-scale, multi-city data from the **Inside Airbnb** initiative.  
The goal is to build predictive models capable of estimating whether a listing is likely to be booked, combining **data preprocessing, feature engineering, and supervised machine learning**.

The project was developed as a **team-based academic project**, with clearly defined individual responsibilities.  
This repository highlights the **full project context** while explicitly detailing **individual contributions**.

---

## Dataset
The analysis is based on data from **Inside Airbnb**, including:
- Listings data (property characteristics, amenities, location, host information)
- Calendar data (availability and booking status over time)

The raw datasets are **large and not included** in this repository.  
Processed datasets and scripts are provided to ensure **reproducibility**.

---

## Project Objectives
- Integrate Airbnb listings and calendar data across multiple cities
- Engineer features suitable for large-scale modeling
- Handle **high-dimensional and sparse data** (amenities)
- Address **class imbalance** in booking prediction
- Compare baseline and regularized machine learning models
- Evaluate performance using **ROC curves and AUC**

---

## Methodology

### Data Preprocessing
- Merged multi-city listings and calendar data into unified tables
- Filtered and cleaned inconsistent or incomplete records
- Generated booking labels from calendar availability
- Encoded amenities into a **high-dimensional sparse feature matrix**
- Produced modeling-ready datasets stored as `.rds` objects

### Modeling Approach
- Baseline **logistic regression** for booking prediction
- **Logistic regression with LASSO regularization** to handle:
  - High-dimensional feature space
  - Multicollinearity
  - Feature selection
- Hyperparameter (λ) selection via **cross-validation**
- Performance evaluation using **ROC curves and AUC**

---

## Results
- The **regularized logistic (LASSO) model** outperformed the baseline model
- Test-set performance achieved an **AUC of approximately 0.66**
- Amenities, prior booking behavior, and listing characteristics were among the most informative predictors
- Results demonstrate the effectiveness of regularization for sparse, high-dimensional Airbnb data

---

## Individual Contributions

### Diego Luis de Mazarredo
- Designed and implemented the **full data preprocessing pipeline**
- Integrated listings and calendar data across cities
- Built the **sparse amenities feature matrix**
- Developed and evaluated booking prediction models:
  - Baseline logistic regression
  - Logistic regression with **LASSO regularization**
- Performed **cross-validation** and **ROC/AUC evaluation**
- Authored the modeling and preprocessing code included in this repository

### Other Team Members
- Exploratory data analysis and descriptive statistics
- Additional market insights and visual analysis
- Report writing and result interpretation

*(This repository focuses on the preprocessing and modeling components developed by Diego Luis de Mazarredo.)*

---

## Technologies & Tools
- **R**
- R Markdown
- `glmnet`
- Sparse matrix representations
- Supervised machine learning
- Regularization techniques (LASSO)
- Model evaluation (ROC, AUC)
- Reproducible data analysis workflows

---

## How to Run

The full preprocessing pipeline has **already been executed**, and the resulting **modeling-ready datasets (`.rds`) are included** in this repository.

### Important Note
- Running the preprocessing script (`01_preprocessing.R`) is **not required** to reproduce the results.
- The preprocessing step generates intermediate datasets needed for modeling and was executed offline due to data size and computational cost.
- Users can directly run the booking model using the provided `.rds` files.

### Reproducing the Results
To reproduce the results reported in the final project PDF:

1. Open the project in R or RStudio.
2. Run the booking model:
   ```r
   rmarkdown::render("src/02_booking_model.Rmd")
3. The script will load the preprocessed .rds datasets and generate the modeling results, figures, and performance metrics presented in the report.



