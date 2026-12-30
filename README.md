# Customer Segmentation and Marketing Analysis

## Project Overview

This project examines customer purchasing behaviour, spending patterns, customer segments, product preferences and recorded marketing campaign responses. The aim is to understand how different customer groups contribute to spending and provide practical recommendations that can support customer engagement and marketing decisions.

The analysis was completed using **Microsoft Excel and Power BI**. The interactive Power BI report contains four pages: Customer Overview, Customer Segments, Customer Spending, and Product & Shopping Channels.

## Business Questions

- How much do customers spend across the product categories?
- Which customer segments contribute the most to total spending?
- How do spending patterns differ across customer segments and age groups?
- Which product categories account for the highest spending?
- Which shopping channels are used by the different customer segments?
- How many customers responded to the recorded campaign offer, and which segments had the most responses?

## Tools Used

- **Microsoft Excel:** data review, cleaning and preparation.
- **Power BI:** data modelling, measures, customer segmentation and interactive dashboard.
- **DAX:** calculations and measures used in the Power BI report.

## Dashboard Preview

### Customer Overview
![Customer Overview]("C:\Users\hp\OneDrive\Documents\Online Program\M4ACE-Data Analysis\PowerBI\Project\1-Customer Overview.png")

### Customer Segments
![Customer Segments]("C:\Users\hp\OneDrive\Documents\Online Program\M4ACE-Data Analysis\PowerBI\Project\2-Customer Segments.png")

### Customer Spending
![Customer Spending]("C:\Users\hp\OneDrive\Documents\Online Program\M4ACE-Data Analysis\PowerBI\Project\3-Customer Spending.png")

### Product and Shopping Channels
![Product and Shopping Channels]("C:\Users\hp\OneDrive\Documents\Online Program\M4ACE-Data Analysis\PowerBI\Project\4-Product & Shopping Channels.png")

## Key Findings

- The dataset contains **2,240 customer records**.
- Total spending across the six product categories is **$1,356,988**.
- Average spending per customer is **$605.80**.
- Customers made an average of **12.54 purchases** across the web, catalogue and store channels.
- Average customer income is **$52,247.25**, based on 2,216 non-missing income records. The remaining 24 income values are blank and are not treated as zero.
- Wines recorded the highest category spending at **$680,816**, followed by meat products at **$373,968**.
- The report groups customers into five segments: **Best (676), Average (582), Regular (553), Losing (312), and New (117)**.
- The Regular segment contributed the highest total spending in the segment comparison at **$682,500**, followed by Best at **$509,782**.
- The dataset records **334 campaign responses**, equivalent to approximately **14.91%** of the customer records.
- The Best segment had the highest number of recorded campaign responses (**185**), followed by Regular (**86**).
- Customers in the Graduation education group recorded the highest spending among the education groups shown, at **$698,626**.

## Business Recommendations

- Continue monitoring the Best and Regular segments and test relevant retention offers to encourage repeat purchases.
- Review the Losing and New segments to understand their purchasing activity and test suitable re-engagement messages.
- Consider Wines and Meat products when planning product-focused campaigns, while checking profit margins and stock availability before increasing promotions.
- Compare web, store and catalogue activity across customer segments before deciding where to place future marketing efforts.
- Track campaign responses by segment and compare future campaign results to see which offers are performing better.
- Review unusual or missing customer information before using demographic fields to make important business decisions.

## Project Files

- [Project Documentation](01_Project_Documentation/Project_Documentation.md)
- [Original Dataset](02_Data/Raw_Data/marketing_campaign.xlsx)
- [Reviewed Cleaned Dataset](02_Data/Cleaned_Data/Cleaned_Marketing_Campaign_Reviewed.xlsx)
- [RFM Analysis Notes](03_Analysis/RFM_Analysis.md)
- [Power BI Dashboard](04_Dashboard/Customer_Segmentation_and_Marketing_Analysis.pbix)
- [Dashboard Insights](04_Dashboard/Dashboard_Insights.md)
- [Marketing Recommendations](05_Business_Recommendations/Marketing_Recommendations.md)

## Data Quality Notes

The reviewed cleaned workbook contains 2,240 records and 29 columns. It keeps 24 missing Income values blank rather than treating them as zero. Unusual marital-status entries (Alone, Absurd and YOLO) and unusually early birth years have been retained for review instead of being automatically changed.

The original workbook contains a mixture of Excel date values and text dates. The standardised dates from the cleaned workbook have been retained. Some original and cleaned date values differ, so registration-date analysis should be treated carefully.

The project uses an RFM (Recency, Frequency and Monetary) method. Customers receive scores from 1 to 5 for each measure using the thresholds documented in [RFM Analysis](03_Analysis/RFM_Analysis.md). The scores are combined as (Recency Score × 100) + (Frequency Score × 10) + Monetary Score. The dashboard displays five customer groups: Best, Regular, Average, Losing and New. The separate rule mapping combined RFM scores to those five segment names has not yet been supplied, so no segment cut-off has been assumed.

## About the Analyst

**Ogechukwu Edeh**  
B.Sc. Statistics | Data Analytics

GitHub: [Ogechukwuedeh](https://github.com/Ogechukwuedeh)  
LinkedIn: [Ogechukwu Edeh](https://www.linkedin.com/in/ogechukwu-edeh)
