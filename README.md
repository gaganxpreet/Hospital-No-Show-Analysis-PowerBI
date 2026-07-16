<img width="1323" height="733" alt="WhatsApp Image 2026-07-14 at 20 04 39" src="https://github.com/user-attachments/assets/70f6bd41-7f66-4633-993c-eb2f22355be1" />


# 🏥 Hospital No-Show Analysis — Power BI Dashboard

> An interactive Power BI dashboard analyzing patient appointment no-shows to uncover trends, reduce missed appointments, and improve hospital resource planning.

---

## 📊 Project Overview

Patient no-shows are a significant challenge in healthcare management — they waste medical resources, increase costs, and negatively impact patient care quality. This project leverages **Power BI** to perform an in-depth analysis of appointment no-show patterns using real-world hospital data.

The dashboard enables hospital administrators and analysts to:
- Identify the key factors driving no-shows
- Spot high-risk patient segments
- Make data-driven decisions to reduce appointment drop-off rates

---

## 🔍 Key Insights Explored

- 📅 **No-show rates by day of week and time of day**
- 🗓️ **Lead time analysis** — how far in advance appointments are booked vs. attended
- 👥 **Demographics breakdown** — age, gender, neighbourhood
- 💊 **Chronic conditions impact** — diabetes, hypertension, alcoholism
- 📬 **SMS reminder effectiveness**
- 🏛️ **Neighbourhood-level no-show heatmaps**
- ♿ **Scholarship & disability influence on attendance**

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Power BI Desktop** | Dashboard creation & data visualization |
| **Power Query (M)** | Data cleaning & transformation |
| **DAX** | Custom measures & calculated columns |
| **Excel / CSV** | Raw data source |

---

## 📁 File Structure

```
Hospital-No-Show-Analysis-PowerBI/
│
├── POWER BI - NO SHOW PROJECT.pbix   # Main Power BI report file
└── README.md                          # Project documentation
```

---

## 📈 Dashboard Features

- **Executive Summary Page** — KPIs: total appointments, no-show rate, SMS response rate
- **Demographic Analysis** — Slicers for age group, gender, neighbourhood
- **Time Intelligence** — Trend lines by month, weekday patterns
- **Risk Factor Matrix** — Correlation between conditions and no-show behavior
- **Geo Map** — Neighbourhood-wise no-show distribution
- **What-If Parameters** — Simulate impact of SMS reminders on show rates

---

## 🚀 Getting Started

### Prerequisites
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free download)

### Steps
1. **Clone the repository**
   ```bash
   git clone https://github.com/gaganxpreet/Hospital-No-Show-Analysis-PowerBI.git
   ```
2. **Open the report**
   - Launch **Power BI Desktop**
   - Open `POWER BI - NO SHOW PROJECT.pbix`
3. **Explore the dashboard**
   - Use slicers and filters to interact with the data
   - Hover over visuals for detailed tooltips

---

## 📌 Dataset Details

The analysis is based on the **Medical Appointment No Shows** dataset, which contains:

| Column | Description |
|--------|-------------|
| `PatientId` | Unique patient identifier |
| `AppointmentID` | Unique appointment identifier |
| `Gender` | Patient gender |
| `ScheduledDay` | Date the appointment was scheduled |
| `AppointmentDay` | Date of the actual appointment |
| `Age` | Patient age |
| `Neighbourhood` | Location of the hospital |
| `Scholarship` | Enrolled in Bolsa Família welfare program |
| `Hipertension` | Patient has hypertension |
| `Diabetes` | Patient has diabetes |
| `Alcoholism` | Patient has alcoholism |
| `Handcap` | Patient has a disability |
| `SMS_received` | Whether an SMS reminder was sent |
| `No-show` | Target variable — `Yes` = did not attend |

> Dataset Source: [Kaggle — Medical Appointment No Shows](https://www.kaggle.com/datasets/joniarroba/noshowappointments)

---

## 💡 Key Findings (Summary)

- **~20%** of all appointments result in no-shows
- Patients who received **SMS reminders** paradoxically showed higher no-show rates — suggesting reminders reach high-risk groups
- **Younger patients (18–30)** have the highest no-show rates
- Longer **lead times** between scheduling and appointment strongly correlate with no-shows
- Certain **neighbourhoods** consistently exhibit 30%+ no-show rates

---

## 👤 Author

**Gaganpreet Singh**  
📧 [GitHub Profile](https://github.com/gaganxpreet)  
🔗 [LinkedIn](https://linkedin.com/in/gaganxpreet)

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

> ⭐ If you found this project useful, please consider giving it a star on GitHub!
