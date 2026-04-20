Electric Vehicles (EV) Data Analysis Dashboard
Project Overview

This project focuses on analyzing Electric Vehicle (EV) data using Power BI to uncover trends, patterns, and 
insights related to EV adoption, performance, and policy eligibility.

The dashboard provides an interactive way to explore EV growth, distribution, and key performance indicators.

-----------------------------------------------------------------------------------------------------------------------
Objectives
* Analyze the growth of Electric Vehicles over time
* Understand EV distribution by state and region
* Compare types of EVs (BEV vs PHEV)
* Evaluate electric range across vehicles
* Identify top manufacturers and popular models
* Study CAFV (Clean Alternative Fuel Vehicle) eligibility
* Examine utility service coverage
* Provide insights for future EV planning

-----------------------------------------------------------------------------------------------------------------------

Dataset Information
The dataset includes the following key fields:
* Make – Vehicle manufacturer
* Model – Vehicle model name
* Model Year – Year of manufacture
* Electric Range – Range of EV (in miles/km)
* State – Registration location
* CAFV Eligibility – Eligibility for clean fuel incentives

-----------------------------------------------------------------------------------------------------------------------

Dashboard Features
Key KPIs
* Total Vehicles: 140,409
* CAFV Eligible Vehicles: 52,878
* Average Electric Range: 52.2
* Total States Covered: 40

-----------------------------------------------------------------------------------------------------------------------

Visualizations
* Vehicles by Model Year (trend analysis)
* Top 10 Vehicles by Manufacturer
* CAFV Eligibility Distribution
* Vehicles by State (Map visualization)
* EV Data Table (detailed view)

-----------------------------------------------------------------------------------------------------------------------

Tools & Technologies
* Python – Data cleaning 
* Power BI Desktop – Data visualization
* Excel / CSV – Data source
* DAX (Data Analysis Expressions) – Calculations and measures

-----------------------------------------------------------------------------------------------------------------------

Key Insights
* EV adoption has significantly increased in recent years
* Certain manufacturers dominate the EV market (e.g., Tesla, Nissan)
* CAFV eligibility is strongly linked to electric range
* EV distribution varies significantly across states
* Battery Electric Vehicles (BEVs) are more dominant than PHEVs

-----------------------------------------------------------------------------------------------------------------------

Example Measures (DAX)

Total Vehicles = COUNT(cleaned_ev_data[vin_1-10])

CAFV Eligible = 
CALCULATE(
    COUNT(cleaned_ev_data[vin_1-10]),
    EV_Data[cafv_eligibility] = "Clean Alternative Fuel Vehicle Eligible"
)

Average Electric Range = AVERAGE(EV_Data[electric_range])

-----------------------------------------------------------------------------------------------------------------------

How to Use
1. Open the .pbix file in Power BI Desktop
2. Load the dataset if required
3. Explore filters like:
 * Model Year
 * State
4. Interact with visuals for insights

-----------------------------------------------------------------------------------------------------------------------

Future Improvements
* Add forecasting for EV growth
* Integrate real-time data sources
* Include charging station analysis
* Enhance UI/UX of dashboard

-----------------------------------------------------------------------------------------------------------------------
                                                      Author
                                                   Sajid Ansari






















