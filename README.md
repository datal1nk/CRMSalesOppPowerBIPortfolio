# CRM Sales & Opportunities Dashboard
A Power BI dashboard designed to analyze CRM sales performance, opportunity pipeline health, sales team effectiveness, and product performance. This report transforms raw CRM opportunity data into actionable insights through interactive visualizations, custom DAX measures, and a dimensional data model.
<img width="1552" height="877" alt="CRM Dashboard Home Page Screenshot" src="https://github.com/user-attachments/assets/9e062a9c-8160-4559-96f0-7f0ed98042fd" />

# Project Overview
Sales organizations rely on CRM systems to understand how opportunities progress through the sales pipeline and identify the factors that drive revenue growth.
This project analyzes opportunity-level sales data to answer questions such as:
*	How much revenue has been generated from closed-won opportunities?
*	What is the organization's closed-deal win rate?
*	Which sales agents generate the most revenue?
*	Which products perform best?
*	How many opportunities remain open in the pipeline?
*	What is the estimated value of the open pipeline?
*	Which regions contribute the most revenue?
*	Where do bottlenecks exist within the sales process?

The report was developed in Power BI Desktop using a combination of Power Query, Data Modeling, and DAX.

# 📊 Dashboard Pages
Executive Summary
The Executive Summary page provides a high-level view of organizational sales performance.
Key KPIs
*	Total Won Revenue
*	Closed-Deal Win Rate
*	Won Opportunities Count
*	Average Won Deal Amount
*	Estimated Open Pipeline Value
*	Open Opportunities Count
  
Key Insights
*	Track quarterly revenue trends
*	Identify top-performing sales representatives
*	Compare regional revenue contributions
*	Evaluate product performance and win rates
*	Monitor the balance between open and closed opportunities

<img width="1552" height="877" alt="CRM Dashboard Home Page Screenshot" src="https://github.com/user-attachments/assets/9e062a9c-8160-4559-96f0-7f0ed98042fd" />


# 🎯 Pipeline Analytics
The Pipeline Analytics page focuses on sales funnel performance and open opportunity management.
Key Insights
*	Opportunity distribution by sales stage
*	Pipeline conversion analysis
*	Identification of open opportunities requiring attention
*	Product demand within the active pipeline
*	Open opportunities by: 
   1. Product
   2.	Sales Agent
   3.	Regional Office
Interactive Features
*	Dynamic field parameters
*	Interactive filtering
*	Detailed opportunity drill-down table
*	Dynamic visual titles
<img width="1680" height="947" alt="CRM Dashboard Pipeline Analytics Page Screenshot" src="https://github.com/user-attachments/assets/672b7880-0ff4-4311-8423-05b01ed6b2b3" />

# 🏗️ Data Model
The report follows a star-schema design to improve performance and simplify analysis.
<img width="1477" height="973" alt="Semantic Data Model Screenshot" src="https://github.com/user-attachments/assets/e0c6395f-ca41-445f-abfe-4e88b44ca260" />


Fact Table
sales_pipeline

Contains individual opportunity records including:
*	Opportunity ID
*	Deal Stage
*	Product
*	Sales Agent
*	Opportunity Dates
*	Close Value

Dimension Tables
sales_teams
Provides organizational hierarchy information.
*	Sales Agent
*	Manager
*	Regional Office
products
Contains product information.
*	Product Name
*	Product Series
*	List Price
accounts
Contains customer account information.
*	Industry Sector
*	Revenue
*	Employee Count
*	Geographic Location

# ⚙️ Data Preparation
Power Query was used to perform data cleansing and transformation tasks including:
*	Data type validation
*	Null value handling
*	Relationship creation
*	Opportunity age calculations
*	Standardization of source data
*	Creation of custom columns for Date Calculations

# 📈 Standout Measures
## Measures Table
<img width="347" height="812" alt="Measures Table Screenshot" src="https://github.com/user-attachments/assets/8ba1b582-24b5-44b4-aef3-f76e3d2aeaf7" />

### Top Sales Agent Measure (showing name)
```
Sales Agent with Highest Total Sales = 
VAR TopSaleAgent = TOPN(1,
                     SUMMARIZE(
                      FILTER(sales_pipeline,sales_pipeline[deal_stage]="Won"),
                      sales_pipeline[sales_agent],"Total Won Amount",
                      SUM(sales_pipeline[close_value])
                     ),
                   [Total Won Amount],
                   DESC
                    )

RETURN
MAXX(TopSaleAgent,sales_pipeline[sales_agent])
```

### Revenue Metrics
DAX
```
Total Won Amount =
  CALCULATE(
    SUM(sales_pipeline[close_value]),
        sales_pipeline[deal_stage] = "Won"
  )
```
DAX
```
Average Won Deal Amounts =
  CALCULATE(
    [Average Closing Amount],
    sales_pipeline[deal_stage] = "Won"
  )
```

### Sales Performance Metrics
Closed-Deal Win Rate
Measures the percentage of won opportunities from all completed opportunities.
DAX
```
Closed-Deal Win Rate =
  DIVIDE(
    [Won Opportunities Count],
    [Won and Lost Count],
    0
  )
```
Won Opportunities Count
DAX
```
Won Opportunities Count =
  CALCULATE(
    [Opportunity Count],
    sales_pipeline[deal_stage] = "Won"
  )
```
### Pipeline Metrics
Open Opportunities
DAX
```
Open Opportunities Count =
  CALCULATE(
    [Opportunity Count],
    sales_pipeline[deal_stage] IN {"Prospecting","Engaging"}
  )
```
### Estimated Open Pipeline Value
Calculates the estimated value of active opportunities based on product pricing.
DAX
```
Estimated Open Pipeline Value =
  SUMX(
    FILTER(
      sales_pipeline,
      sales_pipeline[deal_stage] IN {"Prospecting","Engaging"}
    ),
    RELATED(products[sales_price])
  )
```

# 💡 Business Insights
Some notable findings from the analysis include:
*	More than $10M in closed-won revenue was generated during the reporting period.
*	The organization achieved a 63.15% closed-deal win rate.
*	Over 2,000 opportunities remain active in the sales pipeline.
*	Significant revenue concentration exists among the top-performing sales representatives.
*	Revenue contribution is relatively balanced across regional offices.
*	Product-level win rates vary, creating opportunities for targeted sales strategies.

# 🛠️ Tools Used
*	Power BI Desktop
*	Power Query
*	DAX
*	Microsoft Excel

# 🚀 Advanced Power BI Features Demonstrated
This project showcases several advanced Power BI techniques:
## DAX
* ✅ Context Transition
* ✅ CALCULATE
* ✅ DIVIDE
* ✅ SUMX
* ✅ FILTER
* ✅ RELATED
* ✅ TOPN
* ✅ SUMMARIZE
* ✅ Dynamic Titles
* ✅ Reusable Measures
  
## Report Features
* ✅ Field Parameters
* ✅ Dynamic Visual Switching
* ✅ Custom KPI Cards
* ✅ Interactive Filtering
* ✅ Drill-Through Ready Design
* ✅ Cross-Filtering Visuals
* ✅ Responsive Dashboard Layout

## Data Modeling
* ✅ Star Schema Design
* ✅ One-to-Many Relationships
* ✅ Measures Table
* ✅ Business Logic in DAX
* ✅ Dimensional Modeling
