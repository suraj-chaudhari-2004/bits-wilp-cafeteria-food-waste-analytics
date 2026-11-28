# Cafeteria Food Waste Analytics (Introduction to Data Science - Assignment 1)

**Course:** Introduction to Data Science (S1-26_DSECLZG532)  
**Program:** BITS WILP Program, MTech Data Science and Engineering  
**Group Members:** CHAUDHARI SURAJ ANIL ., DARSHIL SURESH POKAR ., DEODHE VAIBHAV KANHU .

This repository contains the notebook and dataset for **Assignment 1: Data Preprocessing and Data Analytics** on the case study **Cafeteria Food Waste**.

## Repository Contents

- `data\cafeteria_service_batches.csv`: Raw synthetic cafeteria batch-level data (Jan-May 2026).
- `code\assignment1_cafeteria_food_waste.ipynb`: End-to-end solution notebook for tasks A-G.

## Problem Statement

Goal: Help a campus dining team identify drivers of high food waste and decide where to intervene.

Each row in the dataset represents one service batch with fields such as:

- `batch_id`
- `record_date`
- `outlet`
- `meal_slot`
- `planned_portions`
- `expected_covers`
- `leftover_portions`

## Notebook Coverage (A-G)

The notebook is structured to match assignment requirements:

- **A. Data audit**
- **B. Data preprocessing**
- **C. Descriptive analytics**
- **D. Diagnostic analytics**
- **E. Predictive analytics**
- **F. Prescriptive analytics**
- **G. Prayogshala evidence note**

## Preprocessing Highlights

- Parses mixed date formats and numeric fields.
- Standardizes `outlet` and `meal_slot` labels.
- Handles missing values and invalid values (for example, negative leftovers).
- Removes exact duplicate rows.
- Creates target variable:
	- `high_waste = 1` if `leftover_portions > 10`
	- `high_waste = 0` if `leftover_portions <= 10`
	- missing when leftover outcome is unknown
- Creates `planned_portions` bands for analysis.
- Encodes categorical predictors for modeling.

## Modeling Approach

- Uses a **time-based split** (earlier records for training, later records for testing).
- Compares:
	- Majority-class baseline (from training data)
	- Decision tree classifier
- Reports:
	- Accuracy
	- Confusion matrix
	- Positive-class recall

## How to Run

## Option 1: Jupyter Notebook

1. Open terminal in repo folder.
2. Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Start Jupyter:

```bash
jupyter notebook
```

4. Open `assignment1_cafeteria_food_waste.ipynb`.
5. Run all cells from top to bottom.

## Option 2: Google Colab

1. Upload both files:
	 - `assignment1_cafeteria_food_waste.ipynb`
	 - `cafeteria_service_batches.csv`
2. Ensure CSV path in notebook matches the uploaded filename.
3. Run all cells.