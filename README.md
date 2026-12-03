# Childhood Neuroblastoma survival analysis using SEER data

## Project Description
This repository contains R Markdown code for the Advanced Data Analysis final 
project using data from the National Cancer institute's Surveillance, Epidemiology,
and End Results Program (SEER). The study examines the association between county-level 
median household income and mortality after a 36-month survival landmark among
children diagnosed with neuroblastoma in 2010-2015.

The analysis includes descriptive statistics, Kaplan-Meier survival curves, 
Cox proportional hazards regression, model diagnostics, and restricted mean survival time 
(RMST) analysis.

## Files Included
- 'README.md': this is the project overview and instructions for reproducibility.

- 'Neuroblastoma_survival_data_management.Rmd': this file imports and cleans the SEER
export. It also applies eligibility criteria, creates and recodes analysis variables and
prepares the study cohort.

-- 'Neuroblastoma_survival_data_management.html': Knitted HTML report documenting the data
cleaning and cohort selection process

- 'Neuroblastoma_survival_analysis.Rmd': this file performs the statistical analysis
and generates tables and figures.

- 'Neuroblastoma_survival_analysis.html': Knitted HTML report presenting the statistical
analysis steps and results.

- 'Neuroblastoma_survival_DAG.png': this is the Directed Acyclic Graph of the hypothesized 
relationship among variables.

- 'SEER_Neuroblastoma.Rproj': RStudio project configuration file.

- '.gitignore': Excludes original and cleaned individual-level SEER datasets from 
Git tracking.

## What The Code Does
- The analysis has two R markdown scripts.

### 1. Data Management
- 'Neuroblastoma_survival_data_management.Rmd' script: imports the original SEER dataset and
applies study inclusion criteria, cleans, recodes and prepares the dataset for
the final analysis.

### 2. Statistical Analysis
- 'Neuroblastoma_survival_analysis.Rmd' script: generates the statistical results 
of the analysis.

## SEER*Stat Data Extraction
The original study dataset was extracted using SEER*Stat software through a Case
Listing Session. Data was obtained from the SEER Research Data, 17 Registries, 
November 2025 submission.

### Extraction Documentation
Screenshots documenting the SEER*Stat case selection criteria and selected output
variables are available in the [SEER_Stat_extraction_documentation](SEER_stat_extraction_documentation/)

## How to Run the Code
1. Download and clone the repository.
2. Obtain authorized access to the SEER Research Data, 17 Registries, November
2025 submission.
3. Obtain the original SEER dataset using the selection criteria documented in 
the [SEER_stat_extraction_documentation](SEER_stat_extraction_documentation/)
4. Export the case listing dataset and place it in the input directory specified 
in the data management script
5. Open and run the data management script
6. Open and run the statistical analysis script
7. Review the results







