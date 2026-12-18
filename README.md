# diabetes-readmission-powerbi-dashboard
Power BI dashboard analyzing diabetes patient readmission
# 🏥 Diabetes Readmission Analysis Dashboard

An interactive **Power BI dashboard** that analyzes hospital encounters of diabetic patients to understand readmission patterns by age, gender, admission type, admission source and discharge type.

## 📸 Dashboard Preview
![Dashboard](dashboard.png)

## 🎯 Objective
To help hospital teams see **which patient groups are readmitted most often** and which admission and discharge factors are linked to it.

## ❓ Business Questions
- How many total and readmitted encounters are there?
- Which age group and gender have the most readmissions?
- Which admission source and admission type bring the most encounters?
- What is the average hospital stay?
- How do emergency visits differ by gender?

## 🛠️ Tools & Skills
- Power BI Desktop
- Power Query (data cleaning and transformation)
- Data Modelling (star schema with dimension tables)
- DAX (11 custom measures)

## 🧹 Data Cleaning (Power Query)
- Promoted headers and renamed columns in mapping tables
- Cleaned admission source, admission type and discharge type mappings
- Handled NULL, Not Available and Unknown values
- Fixed data types and removed unnecessary columns

## 🗂️ Data Model
![Data Model](data_model.png)

The fact table `diabetic_data` is connected to the dimension tables `dim_admission_type`, `dim_discharge` and `Admission_SOURCE` through one-to-many relationships.

## 📊 Key Metrics
| Metric | Value |
|---|---|
| Total Encounters | 146 |
| Readmitted Encounters | 66 |
| Average Hospital Stay | 5 days |

## 💡 Key Insights
- Out of **146 encounters**, **66 were readmitted**.
- Among readmitted encounters, **66.7% were female** and **33.3% male**.
- The **70-80 age group** has the highest number of encounters.
- Encounters vary a lot by admission source and admission type, so these are useful areas to focus on for reducing readmissions.
- Emergency visits can be compared by gender using the dashboard filters.

## 🎛️ Interactive Features
Slicers for **Discharge Type, Admission Type, Age Group and Gender** let users filter the whole dashboard.

## ▶️ How to Open
1. Download `Diabetes_Readmission_Analysis.pbix`
2. Open it in **Power BI Desktop**

## 👩‍💻 Author
**Nashrah Anjum**
Aspiring Data Analyst | Kolkata, India
🔗 [LinkedIn](https://www.linkedin.com/in/YOUR-USERNAME)
