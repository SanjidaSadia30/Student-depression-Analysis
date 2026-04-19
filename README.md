# Student Depression Analysis

![TABLEAU](https://img.shields.io/badge/TABLEAU-E97627?style=for-the-badge&logoColor=white)
![EXCEL](https://img.shields.io/badge/EXCEL-217346?style=for-the-badge&logoColor=white)

A data analysis project exploring mental health patterns among university students using Tableau. The dashboard examines how academic pressure, financial stress, sleep habits, and study behavior relate to depression among students.

---

## Dataset Overview

| Detail | Value |
|---|---|
| Total Records | **502** |
| Age Range | **18 – 34** years |
| Depressed Students | **252** |
| Non-Depressed Students | **250** |
| Male Students | **267** |
| Female Students | **235** |

### Columns

| Column | Description |
|---|---|
| `Gender` | M / F |
| `Age` | Student age (18–34) |
| `Academic_Pressure` | Pressure level (scale 1–5) |
| `Study_Satisfaction` | Satisfaction level (scale 1–5) |
| `Sleep_Duration` | Less than 5 hrs / 5–6 hrs / 7–8 hrs / More than 8 hrs |
| `Dietary_Habits` | Healthy / Moderate / Unhealthy |
| `Have_you_ever_had_suicidal_thoughts` | 0 = No, 1 = Yes |
| `Study_Hours` | Daily study hours (0–12) |
| `Financial_Stress` | Stress level (scale 1–5) |
| `Family_History_of_Mental_Illness` | 0 = No, 1 = Yes |
| `Depression` | Yes / No (target variable) |
| `Age_Group` | A1 / A2 / A3 (added column) |
| `Index_Column` | Row index (added column) |

> `Age_Group` and `Index_Column` were added during data preparation on top of the raw dataset.

---

## Dashboard Preview

![Student Count Analysis Dashboard](Screenshot/dashboard.png)

The dashboard is divided into **5 sheets**, all combined in one **Student Count Analysis** view:

- **AP & SC** — Academic Pressure vs Student Count: highest concentration at pressure level **3 (125 students)**
- **FS & SC** — Financial Stress vs Student Count: most students fall under stress level **1 (110 students)**
- **SS & SC** — Study Satisfaction vs Student Count: peak satisfaction at level **4 (116 students)**
- **SD & SC** — Sleep Duration vs Student Count: fairly even distribution across all sleep categories (**~123–128 students** each)
- **SH & SC** — Study Hours vs Student Count: student count peaks at **10 study hours (53 students)**

---

## How to Open the Dashboard

1. Download and install [Tableau Desktop](https://www.tableau.com/products/desktop) (free 14-day trial available)
2. Clone or download this repository
3. Open `Dashboard-Student Depression Analysis.twbx` directly in Tableau Desktop

---

## Tools Used

| Tool | Purpose |
|---|---|
| Tableau Desktop | Dashboard creation & visualization |
| Microsoft Excel / CSV | Data storage and preparation |
