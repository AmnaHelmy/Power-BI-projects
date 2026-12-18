# 🚗 Turning Car Sales Data into Business Insights with Power BI
This project aims at transforming raw vehicle sales data into an interactive dashboard that answers practical business questions:  
💡How much are we selling? How many vehicles are we selling?  
💡What is the average selling price?  
💡How are sales changing over time?  
💡Which manufacturers contribute the most?  
💡Where are sales concentrated?  
💡What does the detailed transaction data tell us?  

## 🛠️ Tools & Skills Used

![ Car Sales Analysis]( Car_Sales_DataModel.jpg)


### 1️⃣ Data Modeling  
•	Built a dedicated Calendar/Date table  
•	Created a relationship between the Calendar table and Fact table using Date  
•	Structured the model to support time-based analysis such as MTD, YTD, PYTD and YoY  
•	Organized the data to make the dashboard responsive to filters and slicers  

### 2️⃣ DAX Measures & KPI Calculations  
The following measures were created to calculate and compare:  
•	YTD Total Sales  
•	YTD Cars Sold  
•	YTD Average Price  
•	MTD Total Sales  
•	MTD Cars Sold  
•	MTD Average Price  
•	PYTD Sales / Cars Sold / Average Price  
•	Sales Difference  
•	Average Price Difference  
•	YoY Sales Growth  
•	YoY Cars Sold Growth  
•	YoY Average Price Growth  

This allowed the dashboard to show current performance and growth and variance against previous periods.


![ Car Sales Analysis]( Car_Sales_1.jpg)

![ Car Sales Analysis]( Car_Sales_2.jpg)


## 📊 Key Dashboard Insights
The overview dashboard highlights:  
💰 YTD Total Sales: $371.2M  
🚘 YTD Cars Sold: 13.3K  
💵 YTD Average Vehicle Price: $28.0K  
📅 MTD Total Sales: $54.28M  
📈 MTD Cars Sold: 1.92K  

The dashboard also reveals several interesting business patterns:  
🔹 Sales performance is highly dynamic throughout the year, with several strong weekly peaks reaching approximately $15M in weekly sales.  
🔹 Chevrolet is one of the strongest contributors, generating approximately $27.1M in YTD sales from 1,043 vehicles.  
🔹 Dodge and Ford are also major contributors, with approximately $25.0M and $25.4M in YTD sales respectively.  
🔹 The dashboard provides a clear view of how vehicle body style and color contribute to the overall sales mix.  
🔹 Sales can be analyzed geographically through the Dealer Region map, making it easier to identify high-performing markets.  
🔹 The detailed page allows users to drill into individual transactions by customer, dealer, company, model, color, date and sales value.  

## Interactive Analysis
The dashboard includes slicers for:  
•	Dealer Name  
•	Body Style  
•	Engine  
•	Transmission  
Users can move from a high-level management view to a much more granular analysis.  

## 🙏 Credits: 
The analysis, dashboard design, and presentation were developed as part of my own learning and practice from Data Tutorials Youtube Channel.

