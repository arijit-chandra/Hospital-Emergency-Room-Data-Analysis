# 🏥 Hospital Emergency Room Data Analysis Dashboard (Excel)

## 📌 Project Overview

This project demonstrates an **End-to-End Data Analysis workflow using Microsoft Excel** to analyze **Hospital Emergency Room (ER) operations**. The objective is to transform raw patient data into **meaningful insights through data modeling, DAX calculations, and an interactive dashboard**.

The dashboard helps stakeholders **monitor patient flow, evaluate service efficiency, and understand referral patterns**, enabling **data-driven decision-making in healthcare operations**.

This project showcases the **complete analytics lifecycle** — from **business requirement gathering and data preparation to data modeling, visualization, and insights generation**.

---

# 🎯 Project Purpose

Emergency departments often experience challenges such as:

* Long patient wait times
* High patient volume
* Inefficient resource allocation
* Limited visibility into operational performance

The purpose of this project is to build an **Emergency Room Analysis Dashboard** that helps hospital administrators:

* Monitor **patient volume**
* Analyze **average wait times**
* Track **admission rates**
* Identify **department referrals**
* Measure **service time compliance**

This enables **data-driven operational improvements and better patient care**.

---

# 🔄 Project Workflow

The project follows a structured **data analytics workflow**:

### 1️⃣ Business Requirement Gathering

Understanding the key hospital metrics and defining the **KPIs required for the dashboard**.

### 2️⃣ Understanding the Data

Exploring the dataset to understand:

* Available fields
* Data structure
* Data quality issues

### 3️⃣ Data Connection (Power Query)

Importing the dataset into Excel using **Power Query**.

### 4️⃣ Data Cleaning & Data Quality Checks

Using Power Query to:

* Remove inconsistencies
* Handle missing values
* Format data types
* Prepare the dataset for analysis

### 5️⃣ Creating Calendar Table

A **Calendar Table** was created to support **time-based analysis**.

```PowerQuery
= List.Dates(#date(2023,01,01),731,#duration(1,0,0,0))
```

### 6️⃣ Data Modeling – Power Pivot

A **simple star schema structure** was implemented consisting of:

* **Fact Table:** Emergency room patient records
* **Calendar Table:** Date dimension for time analysis

The tables are connected through the **Visit Date field** to enable **month and year analysis**.

### 7️⃣ Adding Required Columns (DAX Calculations)

DAX was used to create calculated columns for segmentation and KPI measurement.

### 8️⃣ Creating Pivot Tables

Pivot Tables were created to generate **aggregated reports and metrics**.

### 9️⃣ Charts Development & Formatting

Charts were designed to visually represent **patient patterns and operational KPIs**.

### 🔟 Dashboard Development

An **interactive Excel dashboard** was created using:

* Pivot Charts
* KPI Cards
* Slicers
* Custom formatting

### 1️⃣1️⃣ Insights Generation

Final insights were derived to understand **hospital performance and operational trends**.

---

# 🧠 Data Model Structure

The project uses a **simple star schema**.

```
            Calendar Table
                  │
                  │ (Date Relationship)
                  │
          Fact_ER_Patient_Data
```

* **Fact Table:** Contains patient visit records and operational metrics.
* **Calendar Table:** Enables time-based filtering (Year and Month).

---

# 🧮 DAX Calculations

### Age Group Segmentation

Patients were categorized into age groups using the following **DAX formula**:

```DAX
Age Group =
SWITCH(
    TRUE(),
    [Patient Age] >= 70, "70-79",
    [Patient Age] >= 60, "60-69",
    [Patient Age] >= 45, "45-59",
    [Patient Age] >= 30, "30-44",
    [Patient Age] >= 15, "15-29",
    [Patient Age] >= 5, "05-14",
    "0-4"
)
```

This enables analysis of **patient distribution across different age segments**.

---

### Patient Service Time Status

Patients were classified based on whether they were attended within **30 minutes**.

```DAX
Patient Attend Status =
IF([Patient Waittime] < 30, "Within Time", "Delay")
```

This metric helps evaluate **emergency room service efficiency**.

---

# 📊 Dashboard KPIs

The dashboard tracks the following key performance indicators:

* **Total Number of Patients**
* **Average Wait Time**
* **Average Satisfaction Score**
* **Patient Admission Status**
* **Age Group Distribution**
* **Gender Distribution**
* **Department Referrals**
* **Percentage of Patients Seen Within 30 Minutes**

---

# 📈 Visualizations Included

### Patient Admission Status

Shows the percentage of patients **admitted vs not admitted**.

### Patient Age Distribution

Displays **age group trends** of ER visitors.

### Gender Distribution

Analyzes **male vs female patient counts**.

### Department Referrals

Shows which departments receive the **highest number of referrals**.

### Service Time Compliance

Measures the **percentage of patients attended within 30 minutes**.

---

# 📷 Dashboard Preview

<img width="1635" height="657" alt="HospitalEmergency" src="https://github.com/user-attachments/assets/a214200a-e5a2-430c-97b6-607183b44c2d" />


---

# 🛠️ Tools & Technologies Used

### Microsoft Excel

Primary platform for building the project.

### Power Query

* Data extraction
* Data cleaning
* Data transformation
* Data preparation

### Power Pivot

* Data modeling
* Relationship creation
* Star schema implementation

### DAX (Data Analysis Expressions)

* Calculated columns
* KPI calculations
* Business logic implementation

### Pivot Tables

* Data aggregation
* KPI reporting

### Excel Dashboard

* Interactive charts
* Slicers
* KPI cards
* Data visualization

---

# 💡 Key Insights from the Analysis

* The **15–59 age group represents the majority of ER visits**.
* A large number of patients are **not admitted**, indicating many non-critical cases.
* **General Practice receives the highest number of referrals**.
* Approximately **60%+ of patients are attended within 30 minutes**, indicating moderate service efficiency.

---

# 🧩 Skills Demonstrated

### Data Analytics

* Exploratory Data Analysis (EDA)
* KPI development
* Insight generation

### Data Preparation

* Data cleaning
* Data transformation
* Data quality validation

### Data Modeling

* Power Pivot modeling
* Simple Star Schema design
* Relationship building

### Data Visualization

* Interactive dashboard design
* Chart formatting
* Analytical storytelling

### Domain Knowledge

* Healthcare analytics
* Emergency room performance metrics
* Patient flow analysis

---

# 🚀 Business Impact

This dashboard can help hospitals:

* Monitor **patient flow in real time**
* Improve **wait time management**
* Identify **high-demand departments**
* Optimize **resource allocation**
* Support **data-driven healthcare decisions**

---


⭐ If you found this project helpful, feel free to **star the repository** and connect with me on LinkedIn!
