# Customer Journey & Funnel Analysis Dashboard

![Excel](https://img.shields.io/badge/Excel-Interactive%20Dashboard-217346?logo=microsoftexcel)
![Power%20BI](https://img.shields.io/badge/Power%20BI-DAX%20Measures-F2C811?logo=powerbi)
![Dataset](https://img.shields.io/badge/Sessions-10%2C000-blue)
![Data](https://img.shields.io/badge/Data-Synthetic-lightgrey)

## Project Overview

The **Customer Journey & Funnel Analysis Dashboard** analyzes how website visitors progress through the customer journey — from visit to signup to purchase. It helps visualize conversion rates, stage-level drop-offs, channel performance, device behavior and revenue.

The project is designed as a portfolio demonstration for marketing analytics, e-commerce and SaaS funnel analysis.

## Objectives

- Measure conversion at each funnel stage.
- Identify where visitors drop off.
- Compare conversion and revenue across acquisition channels.
- Evaluate device-level conversion patterns.
- Track weekly traffic and purchase trends.
- Translate observed patterns into testable optimization ideas.

## Dataset

The repository includes **10,000 synthetic website sessions** with fields for session date, channel, campaign, device, region, landing page, session duration, pages viewed, signup, purchase and revenue.

The generated sample is calibrated to match the example funnel:
- Website visits: **10,000**
- Signups: **3,000**
- Purchases: **600**
- Revenue: **₹300,000**

## Key KPIs

| KPI | Formula |
|---|---|
| Signup Conversion Rate | Signups / Visits |
| Purchase Conversion Rate | Purchases / Signups |
| Overall Conversion Rate | Purchases / Visits |
| Average Order Value | Revenue / Purchases |
| Revenue per Visit | Revenue / Visits |
| Visit-to-Signup Drop-off | Visits - Signups |
| Signup-to-Purchase Drop-off | Signups - Purchases |

## Dashboard Features

- KPI cards for visits, signups, purchases and revenue.
- Funnel stage analysis and drop-off metrics.
- Interactive Excel filters for Channel, Device and Region.
- Channel-level conversion comparison.
- Weekly visits, signups and purchase trend.
- Revenue and average order value analysis.
- Insights, data dictionary and interview preparation notes.

## Tools & Technologies

- Microsoft Excel / OpenPyXL
- CSV and Python-generated sample data
- Power BI DAX measures and setup guide
- GitHub

## Repository Structure

```text
Customer-Journey-Funnel-Analysis/
├── Dataset/
│   └── Customer_Journey_Data.csv
├── Dashboard/
│   └── Customer_Journey_Funnel_Dashboard.xlsx
├── PowerBI/
│   ├── Customer_Funnel_Measures.dax
│   └── Power_BI_Setup.md
├── Documentation/
│   ├── Data_Dictionary.md
│   ├── Insights_and_Recommendations.md
│   ├── Interview_QA.md
│   └── Validation.md
└── README.md
```

## How to Use

1. Download or clone this repository.
2. Open `Dashboard/Customer_Journey_Funnel_Dashboard.xlsx` in Microsoft Excel.
3. Go to the **Dashboard** sheet.
4. Use the Channel, Device and Region dropdown filters to explore the results.
5. Open `PowerBI/Power_BI_Setup.md` to recreate the report in Power BI Desktop.
6. Use the DAX measures in `PowerBI/Customer_Funnel_Measures.dax`.

## Sample Insights

The generated sample indicates:
- Signup conversion: **30.0%**
- Purchase conversion from signup: **20.0%**
- Overall visit-to-purchase conversion: **6.0%**
- Average order value: **₹500.00**

Channel and device observations are documented in `Documentation/Insights_and_Recommendations.md`.

## Limitations

- The dataset is synthetic and does not represent actual customer behavior.
- No real advertising spend or customer acquisition cost is included, so campaign ROI cannot be calculated.
- The Excel workbook is the editable primary dashboard.
- Power BI DAX and setup instructions are included; a compiled `.pbix` file is not included.
- Recommendations are hypotheses to test, not causal conclusions.

## Author

**Dakshata Patil**

- GitHub: [dakshh-23](https://github.com/dakshh-23)
- LinkedIn: [Connect on LinkedIn](https://linkedin.com/in/dakshata-patil-333870269)

---

If you find this project useful, feel free to explore the repository.
