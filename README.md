# 🏥 MediTrack – Healthcare Analytics Dashboard  

A **Power BI project** built to analyze and visualize **healthcare patient data**, focusing on **admissions, referrals, demographics, wait times, and satisfaction scores**.  
The dashboard enables hospital administrators to **track KPIs, identify bottlenecks, and make data-driven decisions** to improve patient care.  

---

## 📌 Project Overview  
Healthcare systems generate large amounts of patient data daily. Without proper analytics, decision-makers struggle with:  
- Long **wait times** leading to poor patient experience  
- Uneven **workload distribution across departments**  
- Limited insights into **demographics and admission trends**  

This project provides an **interactive Power BI dashboard** to:  
✅ Monitor patient flow  
✅ Optimize resource allocation  
✅ Improve patient satisfaction  
✅ Identify peak load times  

---

## 🎯 Objectives  
- Analyze **patient demographics** (age, gender, race)  
- Track **admission vs non-admission rates**  
- Measure **average wait times** and link to satisfaction levels  
- Identify **most common department referrals**  
- Detect **peak busy days and hours** for staffing decisions  
- Provide **executive-level KPIs** for quick decision-making  

---

## 📊 Dataset  
- **Source**: Emergency room dataset (simulated)  
- **Time Period**: April 2023 – October 2024 (19 months)  
- **Size**: ~250K patient records  
- **Key Fields**:  
  - Patient ID, Name, Gender, Age, Race  
  - Admission Status (Admitted / Not Admitted)  
  - Wait Time (minutes)  
  - Satisfaction Score (0–10)  
  - Department Referral (Cardiology, Orthopedics, etc.)  
  - Visit Date & Time  

---

## ⚙️ Tools & Technologies  
- **Power BI Desktop** – Dashboarding & visualization  
- **Power Query (M)** – Data cleaning & ETL  
- **DAX (Data Analysis Expressions)** – KPI calculations  
- **Excel/CSV** – Dataset source  

---

## 🛠️ Data Preparation Steps  
1. **Imported dataset** into Power BI from CSV/Excel  
2. **Cleaned data** using Power Query:  
   - Removed duplicates & nulls  
   - Standardized date/time columns  
   - Corrected inconsistent category labels (e.g., race, department)  
3. **Created calculated columns & measures** in DAX:  
   - Total Patients, Admission Rate %  
   - Average Wait Time  
   - Patient Satisfaction Index  
   - % Patients Seen Within 30 Minutes  
4. **Built relationships** between tables (if multiple sources used)  
5. **Published KPIs & charts** in Power BI dashboards  

---

## 📈 Key KPIs  
- **Total Patients (Monthly & Overall)**  
- **Admission Rate (%)**  
- **Average Wait Time (minutes)**  
- **Patient Satisfaction Score (0–10)**  
- **% Patients Seen Within 30 Minutes**  
- **Referrals by Department**  
- **Patients by Age, Gender, Race**  
- **Peak Hours & Busy Days**  

---

## 🔍 Insights & Findings  
- 📌 **Patient Volume**: 250K patients over 19 months  
- 📌 **Wait Time**: Avg ~35.4 mins → signals operational bottlenecks  
- 📌 **Satisfaction**: Avg score ~5/10 → moderate satisfaction  
- 📌 **Admissions**: Only ~2% admitted; most treated & released  
- 📌 **Referrals**: Top → General Practice (114K), Orthopedics (62K)  
- 📌 **Peak Hours**: 8 AM, 3 PM, 4 PM, 11 PM → staffing must be adjusted  
- 📌 **Peak Days**: Mondays, Tuesdays, Saturdays busiest  
- 📌 **Demographics**:  
  - Largest age group → Children (0–9 yrs, 45K patients)  
  - Race → White (68K), African American (51K), Multi-racial (41K), Asian (28K)  
