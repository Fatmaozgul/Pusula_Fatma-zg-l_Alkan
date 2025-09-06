# Data Science Intern Case Study — Report

**Name:** Fatma Özgül Alkan
**Email:** [Fatmaozgulalkan@outlook.com](mailto:Fatmaozgulalkan@outlook.com)
**Date:** September 6, 2025

---

## 1) Dataset Overview

* **Rows:** 2235
* **Columns:** 13
* **Target Variable:** `TedaviSuresi` (treatment duration in sessions)

The dataset contains anonymized patient information, demographics, clinical details, treatment names, application sites, and durations.
The goal is to perform in-depth EDA and prepare the data for potential predictive modeling, focusing on `TedaviSuresi`.

---

## 2) EDA — Key Findings

### 2.1 Variable Types Identified

* **Numeric:** `HastaNo` (ID), `Yas`
* **Categorical (single-label):** `Cinsiyet`, `KanGrubu`, `Uyruk`, `Bolum`, `UygulamaYerleri`
* **Categorical (multi-label):** `Alerji`, `KronikHastalik`, `Tanilar` (comma-separated)
* **Text (free-form):** `TedaviAdi`
* **Duration (string → numeric needed):** `TedaviSuresi`, `UygulamaSuresi`

### 2.2 Missingness

* **High:** `Alerji` (\~42%), `KanGrubu` (\~30%), `KronikHastalik` (\~27%)
* **Moderate/Low:** `Cinsiyet` (\~7.5%), `UygulamaYerleri` (\~10%), `Tanilar` (\~3.3%)
* **No missing:** `Yas`, `Uyruk`, `TedaviAdi`, `TedaviSuresi`, `UygulamaSuresi`

### 2.3 Target Distribution (`TedaviSuresi`)

* **Dominant modal value:** 15 Seans (by far the most frequent)
* **Next common values:** 10 Seans, 20 Seans
* **Rare outliers:** very small (≤3) and large (≥30) session counts
* **Implication:** the target is discrete, heavily concentrated around 15.

### 2.4 Visuals Produced (in Notebook)

* **Histograms:** `Yas`, `TedaviSuresi_num`, `UygulamaSuresi_num`
* **Boxplots:** numeric outliers
* **Scatterplots:** `Yas` vs `TedaviSuresi_num` (no strong linear relation)
* **Correlation heatmap:** weak correlations among numeric variables
* **Missingness heatmap:** concentration in `Alerji`, `KanGrubu`, `KronikHastalik`


All visuals are embedded in the notebook. This report summarizes the main insights.

---

## 3) Data Pre-Processing

The following preprocessing steps were applied inside **eda\_case.ipynb** in a structured, pipeline-like order:

1. **Numeric conversion**

   * `TedaviSuresi` → `TedaviSuresi_num` (int)
   * `UygulamaSuresi` → `UygulamaSuresi_num` (int)

2. **Text normalization**

   * Lowercasing, trimming, collapsing spaces
   * Merging variants like *Polen / POLEN*, *Toz / TOZ*

3. **Missing value handling**

   * Rows with missing target dropped
   * `Cinsiyet` filled with mode
   * `KanGrubu`, `UygulamaYerleri`, and multi-label fields (`Alerji`, `KronikHastalik`, `Tanilar`) filled as `"bilinmiyor"`

4. **Exact duplicate removal**

   * 967 fully duplicated rows removed

5. **Multi-label encoding (Top-N)**

   * Top-10 frequent labels expanded into 0/1 dummy columns for `Alerji`, `KronikHastalik`, `Tanilar`

6. **One-Hot Encoding**

   * Applied on single-label categoricals (`Cinsiyet`, `KanGrubu`, `Uyruk`, `Bolum`, `UygulamaYerleri`)

7. **Finalization**

   * Dropped ID/raw text fields (`HastaNo`, original string duration columns)
   * X (features) = numeric only
   * y = `TedaviSuresi_num`

8. **Sanity checks**

   * Shapes: X = (1268, 95), y = (1268,)
   * Median of y = 15 (matches EDA)
   * No critical missingness left in X

---

## 4) Files in the Repository

* `Pusula_FatmaozgulAlkan.ipynb` — EDA & preprocessing with visuals and notes
* `model_ready_dataset.csv` — Final model-ready dataset
* `report.md` — This document
* `README.md` — How to run the notebook and summary info

---

## 5) Conclusion

The dataset has been cleaned and standardized.
Major data quality issues (missingness, duplicates, inconsistent text) were addressed.
The final deliverable `model_ready_dataset.csv` is consistent and ready for modeling around the target `TedaviSuresi`.
