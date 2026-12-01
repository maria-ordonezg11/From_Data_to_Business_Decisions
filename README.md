# 📊 RappiPlus Business Analytics Project: From Data to Business Decisions
### Business Analytics End-to-End Project using Python, SQL, A/B Testing, and Dashboarding

## 🧩 Introduction
RappiPlus is a subscription service within the Rappi ecosystem designed to increase purchase frequency and customer lifetime value.

However, several key business questions require further analysis:

- Are users actually purchasing more?
- Is the business model generating profits?
- Are there missed opportunities within the purchasing journey?

To answer these questions, we will work with order, catalog, and marketing data.

This analysis will help evaluate the service's performance and uncover actionable opportunities for improvement.

---

## 🎯 Project Objective
Throughout this project, we will answer the following business questions:

- Can we trust the data?
- Are we making money?
- Where are users dropping off?
- Are users coming back?
- Do product changes generate measurable impact?
- How can we communicate these insights effectively?

---

## 🔄 Analysis Workflow

Each stage builds upon the previous one and addresses a different business question.

### 📌 Analysis Steps

| Step | Key Question                         | Expected Outcome                     |
|------|--------------------------------------|--------------------------------------|
| 1    | Can we trust the data?               | Clean dataset                        |
| 2    | Is the business profitable?          | KPIs (Revenue, Cost, Profit)         |
| 3    | Where are users being lost?          | Conversion Funnel                    |
| 4    | Are users returning?                 | Cohort Analysis                      |
| 5    | Are the changes working?             | Statistical Testing                  |
| 6    | How do we communicate insights?	    | Dashboard                            |

---

## 🔹 Step 1: Data Preparation and Quality Assessment (Python)

### 🎯 Objective
- Assess data quality
- Detect inconsistencies
- Clean and structure datasets
- Generate analysis-ready data

### 📦 Deliverable
- 3 cleaned datasets

### 📂 Project Datasets

The analysis starts with three primary data sources:

- `rappiplus_orders_raw.csv`
- `rappiplus_catalog.csv`
- `rappiplus_marketing_spend.csv`

#### 📄 rappiplus_orders_raw.csv
Each row represents an order placed on the platform.

#### 📄 rappiplus_catalog.csv
Each row represents a product available on the platform.

#### 📄 rappiplus_marketing_spend.csv
Each row represents a marketing investment by country and acquisition channel.

---

## 🔹 Step 2: Business Profitability Analysis (Python)

### 🎯 Objective
- Calculate key business KPIs:
    - Revenue
    - Cost
    - Profit
- Identify profitable customer segments

---

## 🔹 Step 3: Conversion Funnel Analysis (SQL)

### 🎯 Objective
- Analyze the customer journey
- Build the complete conversion funnel
- Detect drop-off points
- Identify the largest drop-off stage

### 🗂️ Data Source
- `events` table

---

## 🔹 Step 4: Cohort Retention Analysis (SQL)

### 🎯 Objective
- Analyze customer behavior over time
- Build retention cohorts
- Generate retention insights

### 🗂️ Data Sources
- `users` table → User registration information  
- `user_activity` table → Post-registration user activity

---

## 🔹 Step 5: Impact Evaluation (A/B Testing with Python)

### 🎯 Objective
- Analyze experiment results
- Generate data-driven recommendations

### 🗂️ Data Source
- `/datasets/experiment_checkout_ui.csv`  
Each row represents a user's participation in an A/B experiment.

---

## 🔹 Step 6: Dashboard Development and Insight Communication

### 🎯 Objective
- Transform analysis into visualizations
- Communicate insights clearly
- Leverage the cleaned datasets generated in Step 1

### 📦 Deliverable
- Final interactive dashboard

---

## 🚀 Expected Outcome

By the end of this project, we will have:

- Reliable and clean datasets
- Clear business metrics
- Identified opportunities for improvement
- Statistical evidence for decision-making
- Stakeholder-ready visualizations

<p align="center">
  <img src="Vista_General_.PNG" width="700">
</p>

<p align="center">
  <img src="Vista_Detalle_.PNG" width="700">
</p>
