# EDA - Student Academic Performance Dataset

**IBM - Exploratory Data Analysis for Machine Learning** | Final Project

## Overview

Exploratory data analysis of the [Student Academic Performance Dataset](https://www.kaggle.com/datasets/therohithanand/student-academic-performance-dataset) (1000 students, 14 features). The analysis covers data cleaning, feature engineering, visual exploration, and statistical hypothesis testing.

For the comprehensive report, see the [full PDF report](Finalproject___EDA_Student_academic_performence-1.pdf).

## Key Findings

- No single feature shows strong predictive power for the target variable (`final_result`)
- Passing students show slightly higher median scores, but distributions overlap substantially
- Study hours and attendance rate show limited discriminative power
- All three statistical hypotheses (Mann-Whitney U, Spearman correlation, one-way ANOVA) failed to reject the null

## Setup

```bash
pip install -r requirements.txt
```

Then open the notebook:

```bash
jupyter notebook Finalproject_EDA_of_Student_academic_performance.ipynb
```

The dataset is downloaded automatically via `kagglehub` when the notebook runs.

## Project Structure

```
├── Finalproject_EDA_of_Student_academic_performance.ipynb  # Main analysis
├── Finalproject___EDA_Student_academic_performence-1.pdf    # Written report
├── requirements.txt
└── README.md
```
