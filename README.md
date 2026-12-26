# 🏥 Hospital Emergency Room Analysis Dashboard | Excel

## 📌 Project Overview

This project focuses on developing an interactive **Hospital Emergency Room (ER) Analysis Dashboard using Microsoft Excel** to analyze patient visits, waiting times, patient satisfaction, admission status, gender distribution, age groups, and department referrals.

The main objective is to help hospital management understand emergency room performance, identify operational challenges, monitor patient flow, and make data-driven decisions to improve healthcare services.

## 🎯 Project Objectives

- Analyze the total number of patients visiting the emergency room.
- Monitor average patient waiting time.
- Evaluate patient satisfaction scores.
- Analyze admitted vs. non-admitted patients.
- Understand patient demographics through age and gender analysis.
- Identify the most frequently referred hospital departments.
- Track patient attendance and service timeliness.

## 🛠️ Tools & Technologies Used

- **Microsoft Excel**
- Power Query – Data Import, Cleaning & Transformation
- Power Pivot – Data Modeling
- DAX – Calculated Columns and Measures
- Pivot Tables – Data Summarization
- Pivot Charts – Data Visualization
- Slicers – Interactive Dashboard Filtering
- Conditional Formatting – Dashboard Presentation

## 🔄 Project Workflow

The project follows an end-to-end data analysis process:

1. Business Requirement Gathering
2. Understanding of Data
3. Data Connection – Importing Data Using Power Query
4. Data Cleaning and Data Quality Checks
5. Creating a Calendar Table Using Power Query
6. Data Modeling Using Power Pivot
7. Creating Required Columns Using DAX
8. Creating Pivot Tables
9. Charts Development and Formatting
10. Dashboard Development
11. Generating Business Insights

## 📊 Key Performance Indicators (KPIs)

The dashboard tracks three major performance indicators:

| KPI | Description |
|---|---|
| Number of Patients | Total number of patients visiting the emergency room |
| Average Wait Time | Average time patients wait to see a medical professional |
| Patient Satisfaction Score | Average patient satisfaction rating |

Daily trends are displayed using area sparklines to monitor changes over time.

## 📈 Dashboard Visualizations

The dashboard includes the following visualizations:

**1. Patient Admission Status**
- Admitted patients
- Non-admitted patients
- Percentage distribution of admission status

**2. Patient Age Distribution**
- Patient distribution across different age groups.
- Identification of age groups with higher emergency room visits.

**3. Patient Attendance Status (Timeliness)**
- Patients attended within 30 minutes.
- Patients experiencing delays.
- Percentage distribution of on-time and delayed patients.

**4. Gender-wise Analysis**
- Female patient distribution.
- Male patient distribution.
- Gender-based comparison.

**5. Department Referral Analysis**
- General Practice
- Orthopedics
- Cardiology
- Physiotherapy
- Gastroenterology
- Neurology
- Renal
- Other / No Referral

## ❓ Business Questions Answered

This project aims to answer the following important business questions:

1. How many patients visited the emergency room?
2. What is the average waiting time for patients?
3. What is the average patient satisfaction score?
4. How many patients were admitted and not admitted?
5. What percentage of patients were attended within 30 minutes?
6. How many patients experienced delays?
7. Which gender has the highest number of emergency room visits?
8. Which age group visits the emergency room most frequently?
9. Which department receives the highest number of patient referrals?
10. How does patient volume change monthly?
11. How does average waiting time change over time?
12. How does patient satisfaction change over time?
13. Are there any patterns between patient volume and waiting time?
14. Which areas may require improvement to enhance emergency room efficiency?

## 🔍 Key Insights

Based on the dashboard view for March 2023, the following observations can be made:

- **Total Patients:** 506 patients.
- **Average Wait Time:** 35.88.
- **Patient Satisfaction Score:** 5.33.
- **Admission Status:** 253 patients admitted and 253 not admitted.
- **Patient Attendance:** 62% delay and 38% on time.
- **Gender Distribution:** 54% male and 46% female.
- **Department Referrals:** No referral has the highest count, followed by General Practice and Orthopedics.
- **Age Distribution:** The 60–69 age group has the highest displayed patient count among the age groups shown.

These observations are based on the selected dashboard view and can change with the applied filters.

## 🧮 DAX Calculations

**1. Patient Age Group**

```dax
=IF([Patient Age]>=70,"70-79",
IF([Patient Age]>=60,"60-69",
IF([Patient Age]>=45,"45-59",
IF([Patient Age]>=30,"30-44",
IF([Patient Age]>=15,"15-29",
IF([Patient Age]>=5,"05-14","0-4"))))))
```

**2. Patient Attendance Status**

```dax
=IF([Patient Waittime]<30,"Within Time","Delay")
```

## 📅 Calendar Table

A calendar table was created using Power Query to support date-based analysis.

```powerquery
= List.Dates(#date(2023,01,01),731,#duration(1,0,0,0))
```

## 💡 Business Value

This dashboard helps hospital stakeholders:

- Monitor emergency room performance.
- Identify patient waiting time issues.
- Understand patient admission patterns.
- Analyze patient demographics.
- Monitor department referral trends.
- Improve operational planning.
- Make informed, data-driven decisions.

## 📌 Conclusion

The Hospital Emergency Room Analysis Dashboard provides an interactive view of important hospital performance metrics.

By combining data cleaning, transformation, data modeling, DAX calculations, Pivot Tables, and visualizations, this project demonstrates an end-to-end Excel data analytics workflow.

It also highlights how Excel can be used to convert raw data into meaningful business insights and support better decision-making.

---

**Project Name:** Hospital Emergency Room Analysis Dashboard

**Domain:** Healthcare Analytics

**Tool:** Microsoft Excel

**Project Type:** End-to-End Data Analytics & Dashboard Development

# 🏥 Hospital Emergency Room Analysis Dashboard | Excel

## 📌 Project Overview

This project focuses on developing an interactive **Hospital Emergency Room (ER) Analysis Dashboard using Microsoft Excel** to analyze patient visits, waiting times, patient satisfaction, admission status, gender distribution, age groups, and department referrals.

The main objective is to help hospital management understand emergency room performance, identify operational challenges, monitor patient flow, and make data-driven decisions to improve healthcare services.

## 🎯 Project Objectives

- Analyze the total number of patients visiting the emergency room.
- Monitor average patient waiting time.
- Evaluate patient satisfaction scores.
- Analyze admitted vs. non-admitted patients.
- Understand patient demographics through age and gender analysis.
- Identify the most frequently referred hospital departments.
- Track patient attendance and service timeliness.

## 🛠️ Tools & Technologies Used

- **Microsoft Excel**
- Power Query – Data Import, Cleaning & Transformation
- Power Pivot – Data Modeling
- DAX – Calculated Columns and Measures
- Pivot Tables – Data Summarization
- Pivot Charts – Data Visualization
- Slicers – Interactive Dashboard Filtering
- Conditional Formatting – Dashboard Presentation

## 🔄 Project Workflow

The project follows an end-to-end data analysis process:

1. Business Requirement Gathering
2. Understanding of Data
3. Data Connection – Importing Data Using Power Query
4. Data Cleaning and Data Quality Checks
5. Creating a Calendar Table Using Power Query
6. Data Modeling Using Power Pivot
7. Creating Required Columns Using DAX
8. Creating Pivot Tables
9. Charts Development and Formatting
10. Dashboard Development
11. Generating Business Insights

## 📊 Key Performance Indicators (KPIs)

The dashboard tracks three major performance indicators:

| KPI | Description |
|---|---|
| Number of Patients | Total number of patients visiting the emergency room |
| Average Wait Time | Average time patients wait to see a medical professional |
| Patient Satisfaction Score | Average patient satisfaction rating |

Daily trends are displayed using area sparklines to monitor changes over time.

## 📈 Dashboard Visualizations

The dashboard includes the following visualizations:

**1. Patient Admission Status**
- Admitted patients
- Non-admitted patients
- Percentage distribution of admission status

**2. Patient Age Distribution**
- Patient distribution across different age groups.
- Identification of age groups with higher emergency room visits.

**3. Patient Attendance Status (Timeliness)**
- Patients attended within 30 minutes.
- Patients experiencing delays.
- Percentage distribution of on-time and delayed patients.

**4. Gender-wise Analysis**
- Female patient distribution.
- Male patient distribution.
- Gender-based comparison.

**5. Department Referral Analysis**
- General Practice
- Orthopedics
- Cardiology
- Physiotherapy
- Gastroenterology
- Neurology
- Renal
- Other / No Referral

## ❓ Business Questions Answered

This project aims to answer the following important business questions:

1. How many patients visited the emergency room?
2. What is the average waiting time for patients?
3. What is the average patient satisfaction score?
4. How many patients were admitted and not admitted?
5. What percentage of patients were attended within 30 minutes?
6. How many patients experienced delays?
7. Which gender has the highest number of emergency room visits?
8. Which age group visits the emergency room most frequently?
9. Which department receives the highest number of patient referrals?
10. How does patient volume change monthly?
11. How does average waiting time change over time?
12. How does patient satisfaction change over time?
13. Are there any patterns between patient volume and waiting time?
14. Which areas may require improvement to enhance emergency room efficiency?

## 🔍 Key Insights

Based on the dashboard view for March 2023, the following observations can be made:

- **Total Patients:** 506 patients.
- **Average Wait Time:** 35.88.
- **Patient Satisfaction Score:** 5.33.
- **Admission Status:** 253 patients admitted and 253 not admitted.
- **Patient Attendance:** 62% delay and 38% on time.
- **Gender Distribution:** 54% male and 46% female.
- **Department Referrals:** No referral has the highest count, followed by General Practice and Orthopedics.
- **Age Distribution:** The 60–69 age group has the highest displayed patient count among the age groups shown.

These observations are based on the selected dashboard view and can change with the applied filters.

## 🧮 DAX Calculations

**1. Patient Age Group**

```dax
=IF([Patient Age]>=70,"70-79",
IF([Patient Age]>=60,"60-69",
IF([Patient Age]>=45,"45-59",
IF([Patient Age]>=30,"30-44",
IF([Patient Age]>=15,"15-29",
IF([Patient Age]>=5,"05-14","0-4"))))))
```

**2. Patient Attendance Status**

```dax
=IF([Patient Waittime]<30,"Within Time","Delay")
```

## 📅 Calendar Table

A calendar table was created using Power Query to support date-based analysis.

```powerquery
= List.Dates(#date(2023,01,01),731,#duration(1,0,0,0))
```

## 💡 Business Value

This dashboard helps hospital stakeholders:

- Monitor emergency room performance.
- Identify patient waiting time issues.
- Understand patient admission patterns.
- Analyze patient demographics.
- Monitor department referral trends.
- Improve operational planning.
- Make informed, data-driven decisions.

## 📌 Conclusion

The Hospital Emergency Room Analysis Dashboard provides an interactive view of important hospital performance metrics.

By combining data cleaning, transformation, data modeling, DAX calculations, Pivot Tables, and visualizations, this project demonstrates an end-to-end Excel data analytics workflow.

It also highlights how Excel can be used to convert raw data into meaningful business insights and support better decision-making.

---

**Project Name:** Hospital Emergency Room Analysis Dashboard

**Domain:** Healthcare Analytics

**Tool:** Microsoft Excel

**Project Type:** End-to-End Data Analytics & Dashboard Development

<img width="1916" height="1012" alt="Final dashborad of Hospital Emergency Room" src="https://github.com/user-attachments/assets/43bc3b91-8459-4fcf-b148-8cdd57b7054c" />
