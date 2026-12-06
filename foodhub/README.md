# FoodHub — Food Delivery Data Analysis

**Project:** FoodHub data analysis, Python Foundations
**Course:** Python Foundations, Post Graduate Program in AI/ML, UT Austin McCombs
**Dates:** Dec 2025 – Jan 2026
**Grade:** 60/60
**Notebook:** [FoodHub_Full_Code.ipynb](./FoodHub_Full_Code.ipynb) — 115 cells, run in Google Colab

## Problem

FoodHub is a food delivery service. The task was to analyse its orders data and answer 17 business questions — from basic data checks, through univariate and multivariate exploration, to conclusions and recommendations to improve the business.

## Data

**1,898 orders, 9 columns** — each row is one food order, with restaurant details, customer details, and order cost. Columns: order ID, customer ID, restaurant name, cuisine type, cost of the order, day of the week, rating, food preparation time, and delivery time.

- 4 integer columns, 1 float column, 4 categorical columns
- No direct missing values, but the rating column contained `'not given'` — 736 orders (out of 1,898) were not rated. Since rating is ordinal data, the missing values were treated with the median rather than dropping 736 rows.
- 698 repeated orders by customer ID — several customers placed multiple orders.

## Key findings

- **Food preparation time:** minimum 20 minutes, average **27.37 minutes**, maximum 35 minutes
- **Mean delivery time:** **24.16 minutes** from pickup
- **10.54% of orders** took more than 60 minutes from order placement to delivery
- **Delivery is faster on weekends** than on weekdays
- **Most popular cuisine:** American, including on weekends, followed by Japanese, Italian, and Chinese
- **Top 3 restaurants by orders:** Shake Shack, The Meatball Shop, Blue Ribbon Sushi
- **Most frequent rating:** 5 — high customer satisfaction
- **~29% of orders cost more than $20**
- **Top 3 most frequent customers** placed 13, 10, and 9 orders — these were identified for 20% discount vouchers
- **7 restaurants** had more than 50 ratings with an average rating above 4 — candidates for promotion
- **Net revenue from commission:** **$6,166.30** — $3,688.73 from orders over $20 (25% charge) plus $2,477.58 from orders between $5 and $20 (15% charge)

## Conclusions

- Order cost does not strongly affect customer ratings — customers value factors beyond price
- Food preparation time directly influences delivery time
- Weekend deliveries are on average faster than weekday deliveries
- Japanese, Mediterranean, Italian, and Chinese cuisines take longer to deliver, due to preparation complexity and popularity
- Cuisine type alone does not determine customer satisfaction — ratings are spread across all cuisines

## Recommendations

- Focus on food preparation time, especially for cuisines with longer preparation cycles
- Improve weekday operational efficiency with better staff allocation and delivery logistics
- Promote high-rated restaurants with many ratings to attract and retain customers
- Introduce pre-preparation for cuisines that consistently take longer
- Monitor orders over 60 minutes and act to reduce delays
- Encourage customers to rate consistently, for more accurate satisfaction insights

## How to run

Open `FoodHub_Full_Code.ipynb` in Google Colab or Jupyter. It imports the libraries, loads the FoodHub orders dataset, and works through all 17 questions with Pandas, NumPy, Matplotlib, and Seaborn. The dataset is not included in this repository — it was provided for the course project.

## Skills

Python, Pandas, NumPy, Data Analysis, EDA, Data Cleaning, Data Visualization, Matplotlib, Seaborn, SQL

LinkedIn project: https://www.linkedin.com/in/akanksha-n-4006852a4/details/projects/
