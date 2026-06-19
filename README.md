# 🏨 Hotel Booking Data Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-orange)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-red)
![Seaborn](https://img.shields.io/badge/Seaborn-EDA-purple)
![GitHub](https://img.shields.io/badge/GitHub-Portfolio-black)

Analyzing hotel booking behavior, reservation cancellations, pricing trends, and customer booking patterns using Python and Exploratory Data Analysis (EDA).

---

## 📌 Table of Contents

- [Overview](#overview)
- [Business Problem](#business-problem)
- [Dataset Information](#dataset-information)
- [Tools & Technologies](#tools--technologies)
- [Project Objectives](#project-objectives)
- [Data Cleaning & Preprocessing](#data-cleaning--preprocessing)
- [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
- [Key Visualizations](#key-visualizations)
- [Key Findings & Insights](#key-findings--insights)
- [Business Recommendations](#business-recommendations)
- [Project Structure](#project-structure)
- [How to Run This Project](#how-to-run-this-project)
- [Future Scope](#future-scope)
- [Author & Contact](#author--contact)

---

## Overview

This project focuses on analyzing hotel booking data to identify booking trends, cancellation patterns, pricing behavior, and customer insights. The analysis helps understand factors affecting hotel revenue and reservation management.

---

## Business Problem

Hotel booking cancellations negatively impact occupancy rates, revenue forecasting, and operational planning. This project investigates the causes of cancellations and provides recommendations to improve booking retention and business performance.

---

## Dataset Information

The dataset contains hotel booking records including:

- Hotel Type
- Reservation Status
- Average Daily Rate (ADR)
- Customer Country
- Arrival Date Information
- Booking Cancellation Information
- Reservation Details

---

## Tools & Technologies

### Programming Language

- Python

### Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn

### Development Environment

- Jupyter Notebook
- VS Code

### Version Control

- Git
- GitHub

---

## Project Objectives

- Analyze hotel booking trends.
- Identify factors affecting reservation cancellations.
- Compare City Hotels and Resort Hotels.
- Study the impact of ADR on cancellations.
- Analyze monthly reservation patterns.
- Discover country-wise cancellation trends.
- Generate business recommendations.

---

## Data Cleaning & Preprocessing

The following preprocessing steps were performed before analysis:

- Explored dataset structure.
- Checked data types and missing values.
- Cleaned and prepared data for analysis.
- Removed inconsistencies where necessary.
- Converted variables into suitable formats.

---

## Exploratory Data Analysis (EDA)

The analysis focused on identifying meaningful business insights through visualizations and statistical exploration.

### Reservation Analysis

- Cancellation vs non-cancellation trends.
- Overall booking behavior.

### Hotel Type Analysis

- City Hotel vs Resort Hotel comparison.

### ADR Analysis

- Average Daily Rate trends.
- Impact of pricing on cancellations.

### Monthly Trend Analysis

- Reservation trends across months.
- Seasonal demand patterns.

### Country-wise Analysis

- Countries contributing most to cancellations.

---

## Key Visualizations

### Reservation Status by Hotel Type

![Reservation Status](screenshots/reservation_status_by_hotel.png)

### Average Daily Rate by Hotel Type

![ADR by Hotel Type](screenshots/average_daily_rate_by_hotel_type.png)

### Monthly Reservation Status

![Monthly Reservation Status](screenshots/monthly_reservation_status.png)

### Monthly ADR Analysis

![Monthly ADR Analysis](screenshots/monthly_adr_analysis.png)

### Top 10 Countries Cancellation Analysis

![Country Cancellation Analysis](screenshots/top_10_countries_cancellation_analysis.png)

### ADR: Cancelled vs Not Cancelled

![ADR Cancelled vs Not Cancelled](screenshots/adr_cancelled_vs_not_cancelled.png)

---

## Key Findings & Insights

### Reservation Cancellations

- A significant percentage of reservations were canceled.
- Booking cancellations directly affect revenue generation and occupancy planning.

### City Hotels Experienced Higher Cancellations

- City Hotels experienced more cancellations than Resort Hotels.

### Pricing Influences Customer Decisions

- Higher ADR values were associated with higher cancellation rates.

### Seasonal Booking Patterns Exist

- Reservation activity varied across different months.

### Country-wise Cancellation Concentration

- Certain countries contributed disproportionately to cancellations.

---

## Business Recommendations

### Pricing Optimization

- Implement dynamic pricing strategies.
- Monitor ADR fluctuations regularly.

### Cancellation Reduction

- Introduce flexible cancellation policies.
- Offer incentives for confirmed bookings.

### Customer Retention

- Develop targeted campaigns for high-risk customer segments.

### Operational Planning

- Use seasonal trends for better staffing and occupancy planning.

---

## Project Structure

```text
hotel-booking-data-analysis/
│
├── data/
│   └── hotel_bookings.csv
│
├── notebook/
│   └── hotel_booking_analysis.ipynb
│
├── scripts/
│   └── hotel_booking_analysis.py
│
├── screenshots/
│   ├── reservation_status_by_hotel.png
│   ├── average_daily_rate_by_hotel_type.png
│   ├── monthly_reservation_status.png
│   ├── monthly_adr_analysis.png
│   ├── top_10_countries_cancellation_analysis.png
│   └── adr_cancelled_vs_not_cancelled.png
│
├── hotel_booking_analysis_report.pdf
└── README.md
```

---

## How to Run This Project

### 1. Clone the Repository

```bash
git clone https://github.com/itsdanishansari/hotel-booking-data-analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd hotel-booking-data-analysis
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Analysis

Open:

```text
notebook/hotel_booking_analysis.ipynb
```

Run all cells sequentially to reproduce the analysis and visualizations.

---

## Future Scope

- Machine Learning based cancellation prediction.
- Customer segmentation analysis.
- Revenue forecasting.
- Interactive Power BI dashboard.
- Real-time booking analytics.
- Revenue optimization models.

---

## Author & Contact

**Danish Ansari**

📧 Email: danish.ansari76@gmail.com

🔗 LinkedIn: https://www.linkedin.com/in/itsdanishansari/

---

⭐ If you found this project interesting, consider giving it a star on GitHub.
