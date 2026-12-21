# PizzaBun Business Analytics Dashboard (Microsoft Excel)

An end-to-end **Microsoft Excel** business dashboard analyzing **794 customer orders, support interactions, and regional sales** for **PizzaBun** between **June 13, 2022 and September 6, 2022**.

![PizzaBun Final Dashboard](images/final-dashboard.png)

---

## Project Overview

This workbook consolidates three operational datasets into an interactive reporting suite featuring **Pivot Tables, KPI scorecards, bucket analysis, and executive summaries** across three core business functions:
- **Customer Service** (`CS_Dashboard`)
- **Finance & Sales** (`Finance_Dashboard`)
- **Orders & Product Performance** (`Order_Dashboard`)
- **Unified Executive View** (`FINAL DASHBOARD`)

---

## Key Metrics at a Glance

| Domain | Metric | Value |
| :--- | :--- | :--- |
| **Customer Service** | Total Tickets Handled | **794** |
| **Customer Service** | Average Customer Rating | **7.03 / 10** |
| **Finance** | Total Sales Amount | **₹4,38,968** |
| **Finance** | Average Sale Value | **₹552.86** |
| **Finance** | Total Discounted Value | **₹1,96,620.68** |
| **Orders** | Total Revenue | **₹4,38,268** |
| **Orders** | Total Units Sold | **4,728** |
| **Orders** | Average Discount % | **46.97%** |

---

## Key Business Insights

### 1. Customer Service Performance
- **Agent Comparison:**
  - **Adrien Martin** achieved the highest average rating (**7.30 / 10**, 255 tickets).
  - **Roch Cousineau** handled the highest ticket volume (**285 tickets**, 6.91 avg rating).
  - **Albain Forestier** handled **254 tickets** with a **6.90** average rating.
- **Contact Types:** **Requests** accounted for the majority of interactions (**422**, avg rating **7.18**), followed by **Queries** (**300**, avg rating **6.91**) and **Complaints** (**72**, avg rating **6.63**).

### 2. Finance & Regional Sales
- **Regional Split (Balanced):**
  - **North:** ₹1,12,129 (199 orders, ₹563.46 avg)
  - **South:** ₹1,11,354 (199 orders, ₹559.57 avg)
  - **West:** ₹1,08,434 (198 orders, ₹547.65 avg)
  - **East:** ₹1,07,051 (198 orders, ₹540.66 avg)
- **Sales Buckets (₹):**
  - **₹700–₹900:** ₹1,86,171 (232 orders — highest revenue bucket)
  - **₹500–₹700:** ₹1,32,315 (221 orders)
  - **₹300–₹500:** ₹1,20,482 (341 orders — highest order count)
- Includes **nearest-₹5 rounded sales value** (`Rounded Amount`) for pricing comparison against actual sale amounts.

### 3. Orders & Product Mix
- **Order Channels:** **Online** generated **₹2,21,496** (403 orders) vs. **Physical Visit** at **₹2,16,772** (391 orders).
- **Top-Selling Products (by Units Sold):**
  1. **Crispy Chole Pizzabun** — 1,422 units
  2. **Paneer Tikka Pizzabun** — 1,334 units
  3. **Medium Crispy Chole Pizzabun** — 708 units
  4. **Minty Pizzabun** — 673 units
  5. **Large Paneer Tikka Pizzabun** — 395 units
  6. **Aloo Shots Pizzabun** — 196 units

---

## Workbook Structure

| Sheet Name | Description |
| :--- | :--- |
| `Dashboard Questions` | Business questions answered by each dashboard |
| `Customer Service` | Raw ticket-level data (794 rows) |
| `Finance` | Raw sales, discount, region, and ₹ bucket data (794 rows) |
| `Orders` | Raw order, product, channel, and revenue data (794 rows) |
| `c_sat_pivots` | Supporting Pivot Tables for customer satisfaction |
| `CS_Dashboard` | Customer Service KPIs and breakdown |
| `Finance_Dashboard` | Daily/regional sales and bucket analysis |
| `Order_Dashboard` | Product performance and channel analysis |
| `FINAL DASHBOARD` | Combined executive overview |

---

## Tools & Skills Used
- **Microsoft Excel** (Pivot Tables, Calculated Columns, Rounding & Bucketing, Conditional Formatting, Dashboard Design)
- **Data Cleaning & Modeling** (Multi-table structuring across Customer Service, Finance, and Orders)

---

## How to Explore
1. Download `Pizzabun Dashboard.xlsx` from this repository.
2. Open it in **Microsoft Excel** (desktop recommended for full chart/pivot interactivity).
3. Start on the **`FINAL DASHBOARD`** tab for the high-level summary, then explore the individual dashboard sheets.
