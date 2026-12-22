# Power BI Setup Guide

## 1. Load the dataset
1. Open Power BI Desktop (Windows).
2. Select **Get Data → Text/CSV**.
3. Import `Dataset/Customer_Journey_Data.csv`.
4. Rename the table to `Customer_Journey_Data`.
5. Confirm `Session_Date` is Date type and `Revenue_INR` is Whole Number / Currency.

## 2. Add DAX measures
Open `Customer_Funnel_Measures.dax` and create each measure in Power BI.

## 3. Recommended report layout
- Top KPI cards: Total Visits, Total Signups, Total Purchases, Overall Conversion Rate, Total Revenue, Average Order Value.
- Funnel visual: Stage (Visit, Signup, Purchase) and Users. For a native funnel chart, create a separate stage table with three rows and a measure that returns the matching count.
- Bar chart: Overall Conversion Rate by Channel.
- Column chart: Revenue by Channel.
- Line chart: Visits, Signups and Purchases by Session_Date (use a Date hierarchy or week-start column).
- Slicers: Channel, Device, Region, Campaign.

## 4. Funnel stage table for a native Funnel visual
Create a disconnected table:

Funnel Stage =
DATATABLE(
    "Stage", STRING,
    "Stage Order", INTEGER,
    {
        {"Website Visit", 1},
        {"Signup", 2},
        {"Purchase", 3}
    }
)

Then create:

Funnel Users =
SWITCH(
    SELECTEDVALUE('Funnel Stage'[Stage]),
    "Website Visit", [Total Visits],
    "Signup", [Total Signups],
    "Purchase", [Total Purchases]
)

Sort `Funnel Stage[Stage]` by `Funnel Stage[Stage Order]`, then place Stage and Funnel Users in a Funnel visual.

## 5. Interpretation
- Signup Conversion Rate = Signups / Visits.
- Purchase Conversion Rate = Purchases / Signups.
- Overall Conversion Rate = Purchases / Visits.
- Average Order Value = Revenue / Purchases.

The included dataset is synthetic. The Excel workbook is the editable primary dashboard; this folder provides DAX and a Power BI build guide, not a compiled PBIX file.
