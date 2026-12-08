# Verdant Commerce Intelligence
## Growth Diagnostic & Strategic Action Plan

**Marketing & E-commerce Performance Analysis | Graduation Project**

A full-funnel marketing and e-commerce analysis focused on campaign effectiveness, customer value, retention, conversion friction, category performance, and a prioritized 90-day growth action plan.

> **Project context:** Verdant Commerce Intelligence is a fictional project identity created for this portfolio case study. The dataset and analytical results are simulated and should not be interpreted as the performance of a real company.

## Executive Overview

The analysis evaluates marketing and e-commerce performance across customer, campaign, channel, funnel, seasonal, and product dimensions. The executive review highlights five strategic opportunities: rebuild new-customer acquisition, improve repeat purchasing, reduce product-page-to-cart friction, smooth seasonal demand, and reduce refunds.

| KPI | Reported result |
|---|---:|
| Gross revenue | **$8.63M** |
| Net revenue | **$8.37M** |
| Total orders | **93K** |
| Average order value | **$93.12** |
| Active buyers | **60K** |
| Total customers | **100K** |
| Campaign revenue share | **79.8%** |
| Total tracked events | **2M** |

*Figures are reproduced from the project dashboard and executive presentation. Definitions and filters should be interpreted in the context of the report.*

## Project Objectives

- Evaluate campaign and channel contribution to revenue and customer acquisition.
- Understand customer purchasing behavior, retention, repeat orders, and churn risk.
- Identify drop-off across the digital customer journey.
- Compare product-category revenue, discounts, and refunds.
- Translate findings into prioritized, measurable business actions.

## Analytical Workflow

The project follows a three-stage workflow:

1. **SQL — Data preparation and querying:** clean and prepare the source data, structure the analytical data model, and build reusable queries and summary datasets.
2. **Python — Deeper analysis:** perform exploratory and statistical analysis, complex calculations, feature engineering, customer segmentation, funnel analysis, and campaign evaluation.
3. **Power BI + DAX — Reporting and visualization:** create the interactive analytical report, build report-level measures in DAX, and communicate findings through executive and diagnostic pages.

DAX is used within Power BI; it is not a separate platform in the workflow.

## Report Preview

The landing page is shown first, followed by the report pages in a visual gallery. The screenshots are embedded below so visitors can scan the report directly in the README without opening each image separately.

<p align="center">
  <img src="screenshots/Screenshot%202026-12-08%20042605.png" alt="Verdant Commerce Intelligence — Landing Page" width="100%">
</p>

| Executive Overview | Trends & Seasonality |
|---|---|
| <img src="screenshots/Screenshot%202026-12-08%20042621.png" alt="Executive Overview" width="100%"> | <img src="screenshots/Screenshot%202026-12-08%20042720.png" alt="Trends and Seasonality" width="100%"> |

| Campaign & Channel Performance | Funnel, Traffic & Experiment |
|---|---|
| <img src="screenshots/Screenshot%202026-12-08%20042734.png" alt="Campaign and Channel Performance" width="100%"> | <img src="screenshots/Screenshot%202026-12-08%20042753.png" alt="Funnel, Traffic and Experiment" width="100%"> |

| Customer Profile | Customer Value & Retention |
|---|---|
| <img src="screenshots/Screenshot%202026-12-08%20042808.png" alt="Customer Profile" width="100%"> | <img src="screenshots/Screenshot%202026-12-08%20042826.png" alt="Customer Value and Retention" width="100%"> |

| Category Performance & Refunds | Recommendations |
|---|---|
| <img src="screenshots/Screenshot%202026-12-08%20042845.png" alt="Category Performance and Refunds" width="100%"> | <img src="screenshots/Screenshot%202026-12-08%20042900.png" alt="Strategic Recommendations" width="100%"> |

## Key Findings

### 1. Acquisition needs rebalancing
New buyers declined by **40%**, from 25K to 15K. New-customer campaigns generated $1.3M compared with $2.1M from retention campaigns.

### 2. Retention is a major growth opportunity
The analysis identifies 40K registered customers with no orders, 37K single-purchase buyers, and 45K customers inactive for more than 180 days. Repeat buyers show a reported customer lifetime value of $139 compared with the $93.12 average order value. The Lost and Can't Lose segments contain 8.5K buyers associated with $954K.

### 3. The funnel has a significant pre-checkout drop
The executive analysis highlights a **56% drop before checkout**, making product-page and cart progression a priority for investigation and testing.

### 4. Revenue is seasonal
Q4 revenue reached **$2.95M**, compared with an average of $2.1M across Q1–Q3. November and December recorded approximately 9.5K–10K orders per month, while February and June showed recurring demand troughs.

### 5. Electronics is the largest revenue and refund contributor
Electronics generated $3.55M in gross revenue and $102K in refunded revenue. The report identifies Electronics as approximately 41% of revenue and 40% of refunds. The overall refund rate increased from 2.75% in 2021 to 3.08% in 2023, with 2,704 refunded orders.

## Strategic Recommendations

| Priority | Recommended action | Intended outcome |
|---|---|---|
| Acquisition | Rebalance campaign investment toward new-customer acquisition; review the proposed shift from Social toward Affiliate | Recover new-buyer growth |
| Retention | Trigger welcome and cart reminders, introduce a 14-day second-order incentive, and win back At-Risk and Can't Lose customers | Increase repeat purchasing |
| Conversion | Test a sticky add-to-cart CTA, surface reviews and delivery information earlier, and prioritize mobile UX | Reduce product-page-to-cart friction |
| Seasonality | Prepare Q4 campaigns earlier and create targeted February and June promotions | Smooth demand across the year |
| Refunds | Improve Electronics compatibility information, add Fashion size guidance, and capture return reasons | Reduce avoidable refunds |

## 90-Day Execution Roadmap

- **Days 1–30 — Immediate:** shift campaign mix toward Affiliate where justified by performance, and launch a sticky mobile product-page CTA test.
- **Days 31–60 — Lifecycle:** deploy 14-day repeat-purchase offers and targeted win-back email campaigns.
- **Days 61–90 — Structural:** improve Electronics product information and schedule February/June promotional activity.

These are proposed actions from the analysis, not measured post-implementation results.

## Deliverables

- [Interactive Power BI report (.pbix)](Verdant-Commerce-Intelligence-Power-BI-Report.pbix)
- [Executive Report & Action Plan (PowerPoint)](deliverables/Verdant-Commerce-Intelligence-Executive-Report-and-Action-Plan.pptx)
- [Report walkthrough recording (MP4)](Verdant-Commerce-Intelligence-Report-Walkthrough.mp4)
- [Original project brief (PDF)](deliverables/Original-Project-Brief.pdf)
- Report-page screenshots in the `screenshots/` folder

The SQL scripts and Python notebooks are part of the analytical workflow description; they are not listed as downloadable deliverables because they were not included in the supplied project files.

## Tools & Skills

**SQL** · **Python** · **Microsoft Power BI** · **DAX**

Data preparation, relational data modeling, exploratory analysis, statistical analysis, customer segmentation, campaign analysis, funnel analysis, KPI development, data visualization, and business recommendations.

## About Me

**Claudia Al-Amir** | Data Analyst  
[LinkedIn](https://www.linkedin.com/in/claudia-al-amir-131199424) · [Email](mailto:claudiaalamir21@gmail.com)
