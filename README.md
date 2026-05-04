# 🚗 Car Recommendation Dashboard — Power BI

An interactive Power BI dashboard that goes beyond basic visualization — featuring a **custom DAX scoring engine** to help users make data-driven car purchase decisions based on safety, comfort, technology, and cost.

---

## 🖼️ Dashboard Preview

| Cars Overview | Cost & Performance |
|---|---|
| ![Cars Overview](dashboard_overview.png) | ![Cost & Performance](performance_analysi.png) |

| Safety & Features | Recommendation Engine |
|---|---|
| ![Safety](safety_features.png) | ![Recommendation](recommendation_dashboard.png) |

---

## ⚡ Key Highlights

- 🧠 **Custom scoring model** — Safety, Comfort, and Technology scores built entirely in DAX
- 🎯 **Real-time recommendation engine** — filter by budget, fuel type, transmission, and body type
- 📊 **596 cars** across 4 fully interactive dashboard pages
- 📈 KPIs: Avg Price 3.11M | Safety Rating 4.67 | Maintenance Cost 15.30K | Resale Value 67.36%

---

## 🧠 Scoring System (DAX)

Cars are ranked using a **multi-dimensional scoring model**:

```dax
-- Overall Score (average of 3 dimensions)
Overall Score = DIVIDE(Cars[Safety] + Cars[Comfort] + Cars[Technology], 3)

-- Safety Score (airbags, ABS, ADAS, child lock, dashcam → scaled to 10)
Safety = DIVIDE(Cars[Airbags] + Cars[ABS EBD] + Cars[ADAS Level] + Cars[Child Lock]
 + Cars[Dashcam], 18) * 10

-- Comfort Score (climate, rear AC, seats, sunroof → scaled to 10)
Comfort = DIVIDE(Cars[ClimateScore] + Cars[Rear AC] + Cars[Ventilated Seats]
+ Cars[SeatMaterialScore] + Cars[SeatAdjustmentScore]
+ Cars[SunroofScore], 16) * 10

-- Technology Score (screen, voice, wireless charging, navigation,
 parking assist + more → scaled to 10)
Technology = DIVIDE(Cars[Screen] + Cars[Voice Control] + Cars[Wireless Charging]
+ Cars[Smart_Features] + Cars[NavigationScore] + Cars[ConnectivityScore]
+ Cars[CruiseControlScore]+ Cars[ParkingAssistScore] +
Cars[LightingScore] + Cars[Keyless Entry], 17) * 10
```

---

## 📊 Dashboard Pages

| Page | What It Shows |
|---|---|
| 🏠 Cars Overview | Brand distribution, fuel type breakdown, price comparison |
| 💰 Cost & Performance | Maintenance trends, mileage vs engine analysis, budget segmentation |
| 🛡️ Safety & Features | Safety/comfort scores by fuel type and budget, feature availability |
| 🎯 Recommendation Engine | Fully filterable car table with Overall Score for instant comparison |

---

## 🚀 Getting Started

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
2. Clone this repo and open `Car_Recommendation_Dashboard.pbix`
3. Use the slicers to filter by your preferences and explore the recommendation page

---

## 🛠️ Tech Stack

`Power BI Desktop` &nbsp;|&nbsp; `DAX` &nbsp;|&nbsp; `Power Query (M)`
