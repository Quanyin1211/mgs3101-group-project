# MGS 3101 Group Project: Nonprofit Lead Conversion Analysis

## Project Overview

This project examines first-time donor conversion and donation amounts using a synthetic nonprofit outreach dataset from 2025. The goal is to identify potential donors, predict donation amounts, and develop practical recommendations for outreach decisions.

## Analysis Methods

- Parts 1–2: Data preparation, quality checks, exploratory data analysis, and visualization.
- Part 3: Linear regression and donation amount prediction.
- Part 4: Logistic regression and donor conversion prediction.
- Part 5: Combined business analysis and donor prioritization.
- Part 6: Model stability checks, recommendations, and limitations.

## Repository Files

- `GroupProject_Business_Analysis_Choose_Your_Dataset.ipynb`: Complete project analysis, Python code, visualizations, and written answers.
- `Nonprofit_Lead_Conversion_2025.csv`: Dataset used in the analysis.
- `CONTRIBUTIONS.md`: Team responsibilities and GitHub collaboration records.
- `README.md`: Project overview and execution instructions.

## How to Run

1. Clone or download this repository.
2. Install Python and the required libraries: pandas, numpy, matplotlib, and scikit-learn.
3. Open the notebook in Jupyter Notebook or VS Code.
4. Keep the CSV file in the same directory as the notebook.
5. Restart the kernel and run all cells in order.

## Main Findings

The linear regression model provides a modest improvement over the baseline under the original random split. The logistic regression model supports donor prioritization, but its predictive performance varies across data splits.

Based on these findings, we recommend a small-scale outreach pilot before implementing the model more broadly.

## Team Collaboration

The team used individual branches, commits, pull requests, and peer reviews to complete and integrate the project. Individual contributions are documented in `CONTRIBUTIONS.md`.

## Course Information

- Course: MGS 3101
- Team: Nonprofit Analytics Team
- Due date: December 15, 2026
