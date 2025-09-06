# Pusula Talent Academy — Data Science Intern Case Study

**Name:** Fatma Özgül Alkan  
**Email:** fatmaozgulalkan@outlook.com  
**Date:** September 6, 2025  

---

##  Project Overview
This repository contains my solution for the **Pusula Talent Academy — Data Science Intern Case Study**.  
The dataset includes **2235 anonymized patient records with 13 features** from the field of physical medicine & rehabilitation.  
The main task was to conduct **Exploratory Data Analysis (EDA)** and prepare the dataset to be **model-ready** with a focus on the target variable:

** Target Variable: `TedaviSuresi` (treatment duration in sessions)**

>  Note: The task does **not** require building a predictive model.  
> The focus is on cleaning, standardizing, and making the data ready for future modeling.

---

##  Dataset
- **Rows:** 2235  
- **Columns:** 13  
- **Features include:** patient demographics (age, gender, blood type, nationality), clinical information (chronic conditions, diagnoses, allergies), treatment name, treatment duration, and application details.  

---

##  Exploratory Data Analysis (EDA)
Key steps performed:
- **Variable type identification:** numeric, categorical, multi-label, and free-text.  
- **Missing values analysis:**  
  - High missingness → `Alerji` (~42%), `KanGrubu` (~30%), `KronikHastalik` (~27%).  
  - Moderate → `Cinsiyet` (~7.5%), `UygulamaYerleri` (~10%).  
- **Target distribution (`TedaviSuresi`):**  
  - Strong concentration at **15 sessions**.  
  - Next common values → 10, 20 sessions.  
  - Rare outliers → ≤3 or ≥30 sessions.  
- **Visualizations produced:**  
  - Histograms (age, session counts, durations)  
  - Boxplots (outliers)  
  - Scatter plots (age vs. session count)  
  - Correlation heatmap (weak correlations overall)  
  - Missingness heatmap (strong in Alerji, KanGrubu, KronikHastalik)

---

##  Data Pre-Processing
A reusable pipeline was implemented for preprocessing. Main steps:

1. **Numeric conversion**  
   - Extracted integers from `TedaviSuresi` and `UygulamaSuresi` (e.g., “15 Seans” → 15).  
2. **Text normalization**  
   - Lowercasing, trimming, removing multiple spaces, fixing Turkish “İ/ı” issue.  
   - Unified duplicates like `Polen` vs. `POLEN`.  
3. **Missing value handling**  
   - Dropped rows with missing target (`TedaviSuresi`).  
   - Filled categorical fields (`Cinsiyet`, `KanGrubu`, `UygulamaYerleri`, `Alerji`, `KronikHastalik`, `Tanilar`) with mode or “bilinmiyor”.  
4. **Duplicate removal**  
   - Removed **967 fully duplicated rows**.  
5. **Multi-label encoding**  
   - Top-10 most frequent labels extracted for `Alerji`, `KronikHastalik`, `Tanilar`.  
6. **One-Hot Encoding**  
   - Applied to single-label categoricals (`Cinsiyet`, `KanGrubu`, `Uyruk`, `Bolum`, `UygulamaYerleri`).  
7. **Finalization**  
   - Dropped ID/text fields (`HastaNo`, raw strings).  
   - Created `X` (features) and `y` (target = `TedaviSuresi_num`).  
   - Saved final dataset → **`model_ready_dataset.csv`**

 **Sanity checks:**  
- Final shape: `X (1268, 95)`, `y (1268,)`.  
- Median of y = 15 (consistent with EDA).  
- No critical missingness left in features.

---

## Repository Structure
Pusula_FatmaÖzgül_Alkan/
│
├── Pusula_FatmaOzgulAlkanipynb # EDA with visualizations & preprocessing steps
├── model_ready_dataset.csv # Final cleaned dataset (ready for modeling)
├── report.md # Detailed summary of findings
└── README.md # This file