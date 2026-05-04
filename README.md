# ⚡ Global Model for Analyzing Environmental and Economic Impacts of Electric Vehicle Adoption

A data-driven research project that builds a **globally applicable hybrid model** to assess the environmental and economic impacts of Electric Vehicle (EV) adoption, featuring scenario forecasting, emissions modeling, and an interactive Streamlit web app.

> Published as an IEEE-format research paper by General Sir John Kotelawala Defence University.

---

## 📌 Project Overview

While much EV research is region-specific, this project develops a **unified global model** integrating vehicle registration data, energy mix data, and lifecycle emission factors. It forecasts EV adoption through 2030 under three scenarios and quantifies CO₂ savings and economic benefits.

---

## 🔍 Key Results

- **5 million+ tons** of CO₂ avoided by EV adoption as of 2024
- Each EV saves approximately **1.95 tons of CO₂/year** vs. an ICE vehicle
- Norway's EV market share surpassed **80%** of new registrations by 2025
- Three adoption scenarios modeled to 2030:
  - 🟢 **Aggressive Adoption** — >30% emissions reduction achievable
  - 🟡 **Business-as-Usual** — moderate gains with mixed energy grid
  - 🔴 **Slow Adoption** — minimal impact, fossil-fuel-dominated grid

---

## 🧮 Model Components

### 1. EV Adoption Forecasting
Uses a **logistic growth function** + **Facebook Prophet** algorithm for short-term trend modeling.

### 2. Emissions Estimation
```
CO2_ICE = ICE_vehicles × Annual_Mileage × 0.21 kg CO₂/km
CO2_EV  = EV_vehicles  × Annual_Mileage × 0.08 kg CO₂/km
CO2_avoided = CO2_baseline − (CO2_ICE + CO2_EV)
```

### 3. Economic Impact Assessment
```
Cost_ICE = ICE_vehicles × Avg_Annual_Fuel_Cost
Cost_EV  = EV_vehicles  × Avg_Annual_Electricity_Cost
Money_Saved = Cost_ICE_baseline − (Cost_ICE + Cost_EV)
```

---

## 🛠️ Tech Stack

- **Language:** Python
- **Forecasting:** Prophet (Meta), logistic growth modeling
- **Data Processing:** pandas, numpy
- **Visualization:** matplotlib, seaborn
- **Web App:** Streamlit (`app_p1.py`)
- **Datasets:** `bilsalg_data.csv`, `energy_data.xlsx`, `emission_data.xlsx`
- **Validation:** IEA & Ember grid emission intensities

---

## 📁 Repository Structure

```
ev-adoption-global-model/
├── data/
│   ├── bilsalg_data.csv          # Vehicle registration data
│   ├── energy_data.xlsx          # Energy generation mix data
│   └── emission_data.xlsx        # Emission factors data
├── app_p1.py                     # Streamlit interactive web app
├── notebooks/
│   └── ev_analysis.ipynb
├── report/
│   └── EV_Adoption_Global_Model.pdf
└── README.md
```

---

## 🚀 How to Run

```bash
# 1. Clone the repository
git clone https://github.com/your-username/ev-adoption-global-model.git
cd ev-adoption-global-model

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the Streamlit app
streamlit run app_p1.py
```

---

## 📦 Requirements

```
pandas
numpy
matplotlib
seaborn
prophet
streamlit
openpyxl
```

---

## 👥 Authors

- MN Mohamed — KDU (41-ADC-0047)
- RL Hewanayaka — KDU (41-ADC-0036)
- MZM Hussein — KDU (41-ADC-0007)
- WACI Abeysekara — KDU (41-ADC-0008)
