

# Yelp Data Analysis using Spark SQL

## Overview

This project analyzes Yelp’s open dataset to uncover insights at both the business and user levels. Using Spark SQL, large-scale data was processed to understand restaurant trends, customer satisfaction, and user behavior patterns.

The analysis is divided into two phases:

* Business-Level Analysis
* User-Level Analysis

---

## Objectives

* Analyze restaurant distribution, ratings, and categories across Arizona
* Understand customer satisfaction trends and key influencing factors
* Examine user behavior, engagement, and contribution patterns
* Identify insights that help businesses improve visibility and performance

---

## Dataset

* Source: Yelp Open Dataset (https://business.yelp.com/data/resources/open-dataset/)
* Domain: Restaurant and user review data
* Note: Dataset is large and not included in this repository

---

## Project Structure

```
yelp-data-analysis/
│
├── notebooks/
│   ├── business_analysis.ipynb
│   └── user_analysis.ipynb
│
├── reports/
│   ├── milestone_1_business_analysis.pdf
│   └── milestone_2_user_analysis.pdf
│
├── requirements.txt
└── README.md
```

---

## Business-Level Analysis

Focus:

* Restaurant distribution across cities
* Customer satisfaction trends
* Top-performing restaurant categories
* Review activity by location

### Key Insights

* Tucson dominates the restaurant market with the highest number of businesses
* Smaller cities show higher average ratings, indicating stronger customer satisfaction
* Food trucks and niche cuisines (e.g., Mexican food trucks) achieve top ratings
* High review activity is concentrated in urban areas, especially near central hubs

---

## User-Level Analysis

Focus:

* User activity and engagement
* Review patterns and sentiment trends
* Influence of highly active users
* Interaction between users and businesses

### Key Insights

* A small group of highly active users contributes significantly to platform engagement
* Urban areas act as hubs for user activity and influence
* Users with detailed reviews provide more valuable insights
* Sentiment trends align with business performance and customer satisfaction

---

## Technologies Used

* Python
* Apache Spark (Spark SQL)
* Pandas
* Jupyter Notebook

---

## How to Run

1. Clone the repository

2. Install dependencies

```
pip install -r requirements.txt
```

3. Open and run notebooks

```
jupyter notebook
```

4. Execute:

* `business_analysis.ipynb`
* `user_analysis.ipynb`

---

## Key Learnings

* Large-scale data processing using Spark SQL
* Translating data into business insights
* Understanding user behavior and engagement patterns
* Working with real-world, high-volume datasets

---

## Conclusion

This project highlights how data analytics can be used to understand both business performance and user behavior in a competitive environment like Yelp.

By combining business-level and user-level insights, organizations can improve decision-making, optimize customer engagement, and enhance overall performance.

---

## Future Improvements

* Build dashboards for visualization
* Perform deeper sentiment analysis using NLP
* Extend analysis to other states or categories
* Integrate real-time data processing

