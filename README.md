# ⚡ Indian Power Supply Positions: Energy and Peak Demand Analysis Using Excel and Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Topic](https://img.shields.io/badge/Topic-Energy%20%26%20Peak%20Demand-2E7D32?style=for-the-badge)
![Region](https://img.shields.io/badge/Geography-India-FF9933?style=for-the-badge)

A Power BI dashboard that analyses India's electricity supply position — comparing **power requirement with power supplied**, tracking **peak demand vs. peak met**, and highlighting **regional and state-level shortfalls** in both energy and peak capacity.

---

## 📌 Overview

Electricity systems must balance two different obligations:

1. **Energy (MU):** enough total electricity over a period to meet requirement.
2. **Peak demand (MW):** enough capacity at the moment of highest demand.

A system can meet most of its energy requirement on average and still fail at peak hours — or meet peak demand in one region while another faces a deficit. This dashboard puts both lenses side by side so decision-makers can see *where*, *when*, and *by how much* supply falls short of demand.

**Key questions answered:**

- How much power was required, how much was supplied, and how much was **not supplied**?
- Is the gap between requirement and supply narrowing or widening over the long term?
- How does peak demand compare with peak met — and how much peak demand is **not met**, by region?
- Which states are the **worst-performing** in terms of power not supplied?
- How do regions compare in total power requirement?

---

## 🎯 Objectives

- Analyse the **long-term trend** of requirement, supply, and deficit by year
- Total Power Requirement by **Region**
- Identify the **worst-performing states** on a map for targeted attention
- Compare **regions** on demand and supply
- Monitor **peak demand management** — demand, met, and not met

---

## 📊 Dashboard

### KPI Cards

| Card | Meaning |
|---|---|
| **Total power requirement** | Total electricity demanded (energy requirement) |
| **Total power supplied** | Total electricity actually supplied |
| **Total power not supplied** | Requirement that went unmet — the headline shortfall |

### Visuals

| Visual | Title / Purpose | What it shows |
|---|---|---|
| Cards | Requirement · Supplied · Not supplied | Headline totals, reacting to slicers |
| Line chart | *Analyse the long-term trend* | By **Year**: requirement, supplied, and **Power Deficit** |
| Donut chart | Requirement share by region | **Total power requirement** broken down by **region** |
| Map | *Worst-performing states* | Bubble size = **Total power not supplied**, by `state_name` |
| Clustered bar chart | *Compare regions* | **Total peak demand** vs. **Total power supplied**, by region |
| Area chart | *Monitor peak demand management* | By region: `peak_demand`, `peak_met`, and `peak_not_met` |
| Slicers | **State Name**, **Region** | Filter every visual; *Clear all slicers* button resets the page |

### Interactivity

- **State Name** and **Region** slicers filter all visuals on the page.
- Hover/click a region or state to cross-filter the cards and charts.
- Use **Clear all slicers** to reset filters to the national view.

> 📸 **Screenshot:**
>
> <img width="759" height="431" alt="Dashboard" src="https://github.com/user-attachments/assets/e64c00f8-b862-4597-98cb-7c0bbbef426b" />



---

## 🧮 Measures & Data Definitions

### DAX Measures (`Measures_table`)

| Measure | Definition |
|---|---|
| `Total power requirement` | Sum of power/energy requirement for the selected period, states, and regions |
| `Total power supplied` | Sum of power/energy actually supplied for the same selection |
| `Total power not supplied` | Requirement that was not met — the energy shortfall |
| `Total peak demand` | Sum of peak demand (MW) for the selection |
| `Power Deficit` | Requirement minus supplied — used in the long-term trend chart |

### Source Table (`power-supply-position-energy-and-peak`)

| Field | Description |
|---|---|
| `state_name` | Indian state the record belongs to |
| `region` | Power region the state belongs to |
| `peak_demand` | Peak demand (MW) |
| `peak_met` | Peak demand actually met (MW) |
| `peak_not_met` | Peak demand not met (MW) |

A **Calendar** table (`Calendar.Year`) drives the long-term trend view.

---

## 🔍 Key Insights

- **The deficit is the story:** comparing *requirement* against *supplied* — and isolating *not supplied* — turns a large national total into an actionable shortfall number.
- **Regions are not equal:** the donut and bar charts show requirement and peak demand are concentrated in specific regions, so national averages hide regional stress.
- **Geography pinpoints action:** the *Worst-performing states* map sizes bubbles by power not supplied, directing attention to the states where intervention matters most.
- **The long-term trend matters:** the year-wise line chart (*Analyse the long-term trend*) lets you judge whether the Power Deficit is shrinking over time or merely moving around.
- **Peak is a separate risk:** the area chart (*Monitor peak demand management*) shows that unmet demand (`peak_not_met`) can persist even when overall energy supply looks healthier, region by region.

---

## 🛠️ Tech Stack

- **Microsoft Excel** — used for cleaning data 
- **Power BI Desktop** — report authoring (single-page dashboard, Fluent 2 theme)
- **DAX** — measures in `Measures_table`
- **Power Query / data model** — source table `power-supply-position-energy-and-peak` + `Calendar`
- **Visuals** — cards, donut, area, clustered bar, line chart, filled map, slicers, action button

---

## 🚀 How to Open / Run

**Requirements:** Microsoft Power BI Desktop (Windows) — free from the Microsoft Store / Power BI website.

1. Clone or download this repository.
2. Download / open the report file:
   ```text  
   Power supply position energy and peak.pbix  
   ```
3. Open it in **Power BI Desktop**.
4. (If prompted to refresh) Go to **Home → Refresh** so the model reloads from the data source. Check the data-source settings under **File → Options and settings → Data source settings** if your path differs.
5. Use the **State Name** and **Region** slicers to explore; click **Clear all slicers** to reset.

---

## 📁 Project Structure

```text  
.  
├── README.md                                               # Readme File
├── Power supply position energy and peak.pbix              # Power BI Report
├── power-supply-position-energy-and-peak.csv               # Raw CSV File
└── Images/  
    └── Dashboard.png                                       # Dashboard Screenshot
└── Documentation/  
    └──Power_Supply_Position_Project_Documentation.pdf      # Project Documentation
```

To refresh with newer data, keep the same table and column names (`state_name`, `region`, `peak_demand`, `peak_met`, `peak_not_met`, plus the energy requirement/supply fields) and the existing visuals and measures will update automatically.

---

## 🔮 Future Enhancements

- [ ] Add month/season view to expose seasonal peak stress (e.g. summer peaks)
- [ ] Add deficit **%** measures (deficit ÷ requirement) alongside absolute values
- [ ] Drill-down from region → state table with ranked shortfall
- [ ] Overlay installed capacity / renewable share to explain *why* peaks are missed
- [ ] Export the dashboard page as a screenshot and add it under `images/`

---

## 📚 Data Source

Power-supply-position data for India (state/region-wise energy requirement, supply, and peak demand-met position), loaded into Power BI as `power-supply-position-energy-and-peak`. 
power-supply-position-energy-and-peak.csv

---

## 👤 Author

- **Name:** Lakshmana Narayanan A
- **GitHub:** https://github.com/lachuayyadhurai3
- **Portfolio / LinkedIn:** www.linkedin.com/in/lakshmanan3
