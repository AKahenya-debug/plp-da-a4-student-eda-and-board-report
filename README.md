
# PLP Data Analysis Assignment 4: Student EDA and Board Report

## Project Overview

This project contains two data analysis engagements using Python, Pandas, NumPy, Matplotlib and Seaborn.

### Engagement 1: Student Performance Analysis

The first engagement explores a synthetic dataset of 1,200 students across six Kenyan counties. The analysis investigates academic performance, attendance, study hours, school type and differences between counties.

**Key questions:**
- What is the distribution of student performance?
- How does attendance relate to academic results?
- Are there differences between public and private schools?
- Is there a relationship between study hours and average scores?

### Engagement 2: Duka Electronics Sales Analysis

The second engagement analyses 1,000 synthetic sales orders from five branches between January and June 2026.

The analysis examines revenue by branch, product, sales channel, month and product price band.


## Engagement 1: Five Key Student Performance Findings

1. The overall average student score was 72.01 out of 100.
2. 56% of students were Meeting expectations, 35.75% were Exceeding expectations, and 8.25% were At Risk.
3. Kisumu recorded the highest county average score at 73.07, while Turkana recorded the lowest at 70.97.
4. Private schools averaged 76.01 compared with 70.46 in public schools, a difference of 5.55 points.
5. Study hours had a stronger positive correlation with average scores (0.70) than attendance rate (0.36).

## Engagement 2: Five Key Duka Sales Insights

1. Total revenue was KES 71,792,500 across 1,000 orders.
2. Nairobi was the leading branch, contributing 36.36% of revenue.
3. Laptops generated 57.85% of total revenue.
4. In-store sales contributed 57.07% of revenue.
5. Premium products generated 97.17% of total revenue, while April recorded the highest monthly revenue.


## Project Files

| File or Folder | Description |
|---|---|
| `generate_data.py` | Original student and Duka dataset generators |
| `student_eda.ipynb` | Student performance exploratory data analysis |
| `board_report.ipynb` | Duka sales analysis and board report |
| `figures/` | EDA charts and before-and-after chart comparison |
| `reports/` | One-page Duka board report |
| `requirements.txt` | Python dependencies |
| `dashboard.md` | Looker Studio dashboard link and screenshots |

## How to Run the Project

1. Clone or download this repository.
2. Install the dependencies:

   `pip install -r requirements.txt`

3. Run the data generators:

   `python generate_data.py`

4. Open `student_eda.ipynb` and `board_report.ipynb` in Google Colab or Jupyter Notebook.
5. Run each notebook from top to bottom.

## Board Summary

The Duka Electronics analysis recorded KES 71.79 million in revenue from 1,000 orders and 3,012 units sold between January and June 2026. Nairobi contributed the largest branch share at 36.36%, while laptops generated 57.85% of total revenue. In-store sales remained the leading channel, contributing 57.07%. Premium products accounted for 97.17% of revenue, showing a strong concentration in higher-priced products. April recorded the highest monthly revenue at KES 13.52 million, followed by a decline through June. Management should prioritize laptop stock availability, support the Nairobi branch, investigate the post-April slowdown and explore opportunities to grow online sales. These findings describe revenue rather than profitability because product costs and operating expenses are not included. The dataset is synthetic and the findings should be validated against actual business records before operational decisions are made.

## Board Report

![Duka Electronics Board Report](reports/duka_board_report.png)

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub
- Looker Studio
