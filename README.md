# Sepsis ICU Phenotype Analysis

## Overview
This project applies unsupervised machine learning to ICU clinical and laboratory data to identify distinct patient phenotypes and evaluate their association with in-hospital mortality.

Understanding patient heterogeneity in critical care settings is essential for risk stratification and personalized management, particularly in conditions such as sepsis.

## Objective
To identify ICU patient phenotypes using clustering techniques and assess whether these phenotypes are associated with differences in mortality risk.

## Dataset
- Source: PhysioNet Sepsis Challenge 2019 Dataset  
- Data type: Time-series ICU clinical and laboratory measurements  
- Structure: Hourly observations per patient  

## Methods

### Data Processing
- Removed variables with high missingness (>80%)
- Aggregated time-series data into patient-level features using:
  - Mean  
  - Maximum  
  - Minimum  
  - Last observed value  

### Modeling
- Standardized features using z-score normalization  
- Applied K-means clustering  
- Selected optimal number of clusters using the elbow method  

### Evaluation
- Compared in-hospital mortality across clusters  
- Performed chi-square test to assess statistical significance  

## Key Findings

- Four distinct patient phenotypes were identified:
  - **Cluster 1 (High-risk)**: Older patients with prolonged ICU stays and extremely high mortality (~97%), consistent with severe disease.
  - **Cluster 0 (Low-risk)**: Younger patients with stable clinical profiles and low mortality (~7%).
  - **Cluster 2 (Elderly stable)**: Older patients with low mortality (~6%), suggesting age alone does not determine risk.
  - **Cluster 3 (Intermediate)**: Patients with moderate mortality (~9%) and mixed clinical features.

- There was a statistically significant association between cluster membership and mortality.

## Tools and Technologies
- Python  
- pandas  
- scikit-learn  
- matplotlib  

## How to Run

1. Install the required Python packages using:
   pip install -r requirements.txt

2. Open the notebook file:
   notebooks/analysis.ipynb
