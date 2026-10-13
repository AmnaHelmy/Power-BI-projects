# 🏥 Turning Hospital ER Data into Actionable Insights with Power BI
I recently completed a Hospital Emergency Room Analytics Dashboard in Power BI, transforming patient-level ER data into an interactive reporting solution focused on patient volume, operational efficiency, admissions, referrals, demographics, and patient experience.

# 🎯 Why this dashboard matters?
The objective was to answer questions:
When are we busiest? Are patients being seen within the expected timeframe? Which age groups generate the most ER activity? How are admissions and referrals distributed? Where might staffing or resource allocation need attention?

# 🛠️ Data Modeling & DAX
created Date Table and established a one-to-many relationship with the Hospital ER fact table to support reliable time-based analysis.
created calculated columns/fields for analysis, including:
•	Age Groups
•	Admission Hour
•	Admission Status
•	Wait Time Status
•	Time/interval classifications
•	Date attributes such as Month, Year, Weekday, and Month-Year

Key measures were developed for:
•	No. of Patients
•	Average Wait Time
•	Patient Satisfaction Score
•	No. of Patients Referred
•	Admission and wait-time performance analysis

# 📊 📈 Dashboard includes four main analytical perspectives:
1️⃣ Monthly View Provides a focused view of ER activity by month, including patient volume, average wait time, satisfaction, referrals, admission status, age, gender, race, department referrals, and day/hour patterns.
2️⃣ Consolidated View Provides an overall view across the selected period with interactive date filtering.
3️⃣ Patient Details Allows users to drill into individual patient records and examine demographic, admission, wait-time, referral, and status information.
4️⃣ Key Takeaways Designed to translate the analysis into management-level insights and actionable observations.

![Hospital ER Analysis](Hospital_ER_Analysis_1.jpg)
![Hospital ER Analysis](Hospital_ER_Analysis_2.jpg)
![Hospital ER Analysis](Hospital_ER_Analysis_3.jpg)
![Hospital ER Analysis](Hospital_ER_Analysis_4.jpg)

# 💡 Key Insights 
The emergency room dataset, covering a period of 19 months, records a total of 9,216 ER patients.
## ⏰ Patient Wait Time & Satisfaction:
The average wait time was approximately 35.3 minutes, 40.7% of patients were seen within 30 minutes, while 59.3% exceeded the 30-minute, indicating a need for improvement of patient flow. 
The average satisfaction score was 4.99 out of 10, suggesting moderate satisfaction and highlighting areas for improving patient experiences.
## 🏨 Departmental Referrals:
A significant number of Patients (5400) did not require referrals. Among those referred, the most common were General Practice (1840 cases) and Orthopedics (995 Cases), followed by Physiotherapy (276 Cases) and Cardiology (248 Cases).
## 📅 Peak busy Periods:
The busiest day were Saturdays (1377 Patients), Thursdays (1332 Patients), and Sundays (1318 Patients). The busiest hours were 7 AM, 7 PM, 01 PM, and 11 PM, indicating need of ample staffing during these periods.
## 👨👩👧👦 Patient Demographics:
Age Groups: Adults (30 - 39 Years) formed a large group (1200 Patients), followed by young adults (20 - 29 Years) with 1188 Patients. Other significant group included teenagers (10 - 19 Years).
## 🌎 Race Distribution:
The largest racial group was White (2571), followed by African American (1951), multi racial (1557), and Asian (1060) patients. A significant number of patients (1030) declined to identify their race.
## 🏨 Admission Patterns:
Neatly half of the patients (4612) were admitted, while the rest (4404) were treated and released.

# 🙏 Credits: 
The analysis, dashboard design, and presentation were developed as part of my own learning and practice from Data Tutorials Youtube Channel.
