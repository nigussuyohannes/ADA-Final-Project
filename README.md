# Childhood Neuroblastoma survival analysis using SEER data

## Project Description
This repository contains R Markdown code for the Advanced Data Analysis final 
project using data from the National Cancer institute's Surveillance, Epidemiology,
and End Results Program (SEER). The studyexamines the association between county-level 
median household income and mortality after a 36-month survival landmark among
children diagnosed with neuroblastoma in 2010-2915.

The analysis includes descriptive statistics, Kaplan-Meier survival curves, 
Cox proportional hazards regression, model diagnostics, and restricted mean survival time 
(RMST) analysis.

## Files Included
- 'README.md': this is the project overview and instructions for reproducibility.
- 'Neuroblastoma_survival_data_management.Rmd': this file imports and cleans the SEER
export. It also applies eligibility criteria, creates and recodes analysis variables and
prepares the study cohort.
- 'scripts/Neuroblastoma_survival_analysis.Rmd': this file performs the statistical analysis
and generates tables and figures.
- 'Neuroblastoma_survival_DAG.png': this is the Directed Acyclic Graph of the hypothesized 
relationship among variables.
- 'SEER_Neuroblastoma.Rproj': RStudio project file.
- 'outputs/': Directory for tables, figures, and results generated.

## What The Code Does
- The analysis has two R markdown scripts.

### 1. Data Management
- 'Neuroblastoma_survival_data_management.Rmd' script: imports the original SEER dataset and
applies study inclusion criteria, cleans, recodes and prepares the dataset for
the final analysis.

### 2. Statistical Analysis
- 'Neuroblastoma_survival_analysis.Rmd' script: generates the statistical results 
of the analysis.

## How to Run the Code
1. Download and clone the repository
2. Obtain the original SEER dataset
3. Open and run the data management script
4. Open and run the statistical analysis script
5. Review the results









