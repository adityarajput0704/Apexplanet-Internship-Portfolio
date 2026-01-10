# Task 3: Deep-Dive Analysis & Interactive Dashboarding

## Objective
The objective of this task is to perform a deep-dive business analysis and translate analytical insights into an **interactive, stakeholder-ready dashboard**. This task builds upon insights from exploratory analysis and focuses on KPI definition, customer segmentation, and performance monitoring through interactive visualizations.

---

## Dataset Overview
The analysis is based on a retail sales transaction dataset containing information on:
- Transaction details
- Product categories
- Customer identifiers
- Sales channels
- Payment methods
- Discounts
- Transaction dates
- Revenue and quantity metrics

The dataset was previously cleaned and prepared in earlier tasks and directly consumed for analysis and dashboarding.

---

## Step 1: Core KPI Definition

The following Key Performance Indicators (KPIs) were defined to measure business performance:

- **Total Revenue**  
  Total sales generated across all transactions.

- **Total Transactions**  
  Total number of completed transactions.

- **Average Order Value (AOV)**  
  Average revenue generated per transaction.

- **Revenue per Customer**  
  Average revenue contributed by each unique customer.

These KPIs provide a high-level overview of business health and are dynamically responsive to filters within the dashboard.

---

## Step 2: Deep-Dive Analysis – Customer Segmentation

A customer-level deep-dive analysis was conducted to understand revenue contribution patterns.

### Segmentation Approach
Customers were segmented into three groups based on their total revenue contribution:
- **Low Value**
- **Mid Value**
- **High Value**

This segmentation enables comparison of customer behavior, spending patterns, and revenue contribution.

### Key Insight
A relatively small group of high-value customers contributes a disproportionate share of total revenue, highlighting the importance of targeted retention and engagement strategies.

---

## Step 3: Interactive Dashboard Development

An interactive dashboard titled  
**“Retail Sales Performance & Customer Segmentation”**  
was developed to surface key insights and allow dynamic exploration.

### Dashboard Components

#### KPI Section
- Total Revenue
- Total Transactions
- Average Order Value
- Revenue per Customer

#### Performance Analysis
- Revenue by Product Category
- Monthly Revenue Trend
- Year-wise Revenue Distribution
- Transaction Count by Category

#### Customer & Payment Insights
- Customer Segment Distribution
- Revenue Contribution by Customer Segment
- Payment Method Distribution
- Customer Segment vs Payment Method Analysis

#### Value Analysis
- Average Order Value by Category
- Revenue trends across time and segments

### Filters & Interactivity
- Discount Applied (Yes / No)
- Category
- Payment Method
- Time-based filtering (Month / Year)

All visuals dynamically respond to applied filters, enabling focused business exploration.

---
  ![Dashboard](/3.%20Deep%20Dive%20analysis/assets/Power_bi_Dashboard.png)
## Key Business Insights

- Revenue performance is driven by transaction volume rather than exceptionally high order values.
- Certain product categories consistently outperform others in revenue contribution.
- High-value customers form a smaller segment but contribute significantly to total revenue.
- Digital payment methods show strong adoption across customer segments.
- Discounts influence transaction behavior but require targeted application for optimal impact.

---

## Outcome
This task successfully demonstrates the ability to:
- Define meaningful business KPIs
- Perform customer segmentation for strategic insights
- Build an interactive dashboard for real-world decision-making
- Communicate insights effectively through visual analytics

The dashboard serves as a foundation for deeper storytelling and advanced analysis in subsequent tasks.

