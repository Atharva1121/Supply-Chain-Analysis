# Supply Chain Delivery Performance Analysis

## Executive Summary
An end-to-end operational analysis of **180,519 order records** from the *DataCo Smart Supply Chain* dataset, conducted to evaluate fulfillment velocity, shipping mode volume distribution, and early vs. on-time delivery performance. By transforming raw transactional logs into structured delivery metrics, this analysis highlights how conservative shipping estimates create high early-delivery rates across nearly all tiers—offering opportunities to optimize customer delivery promises and carrier allocation.

---

## Business Problem & Objective
Accurate delivery lead-time estimation is critical for balancing customer expectations with logistics costs. The objective of this project was to audit historical fulfillment records to:
* Measure total shipment volume and delivery punctuality across all four shipping modes.
* Evaluate the split between exact on-time deliveries and early deliveries.
* Deliver a clean, stakeholder-ready summary report (`Project 1 DataCoClean.pdf`) to guide lead-time calibration and fulfillment strategy.

---

## Methodology & Technical Execution

| Stage | Action Taken | Tools & Techniques |
| :--- | :--- | :--- |
| **1. Data Cleaning & Standardization** | Audited 180,519 rows for structural integrity, standardized inconsistent date fields, and verified order/shipping timelines to ensure accurate transit calculations. | Microsoft Excel (Data Auditing, Custom Date Formatting) |
| **2. Feature Engineering** | Engineered a dynamic delivery-status classification column by comparing scheduled shipping windows against actual transit days. | Nested `IF` Logical Formulas |
| **3. Aggregation & KPI Modeling** | Aggregated total shipment volumes and calculated proportional On-Time and Early delivery rates across all four shipping tiers. | Dynamic PivotTables, Percentage Calculations |
| **4. Stakeholder Reporting** | Synthesized granular analytical outputs into a concise executive summary table with key operational takeaways. | Excel Reporting, PDF Export |

---

## Key Analytical Findings
* **High Volume Concentration in Standard Class:** **Standard Class** accounts for the highest shipment volume at **107,752 orders** (nearly 60% of total volume), recording **19.99% on-time** and **80.01% early** deliveries.
* **100% Early Punctuality in First Class:** **First Class** (**27,814 shipments**) achieved **100.00% early delivery** (0.00% strictly on-time), demonstrating maximum speed relative to scheduled delivery windows.
* **Second Class Performance:** **Second Class** (**35,216 shipments**) closely mirrored Standard Class, with **79.73% early** and **20.27% on-time** deliveries.
* **Balanced Same-Day Execution:** **Same Day** shipping (**9,737 shipments**) showed the most balanced split between **52.17% on-time** and **47.83% early** deliveries, reflecting tighter same-day fulfillment windows.

---

## Strategic Recommendations
1. **Recalibrate Customer Delivery Estimates:** Because *First Class* (100.00% early) and *Standard Class* (80.01% early) consistently beat scheduled timelines, tightening estimated delivery windows at checkout can boost conversion rates without straining warehouse operations.
2. **Optimize Shipping Tier Positioning:** Evaluate whether customers paying for *Second Class* receive meaningful speed advantages over *Standard Class*, given their nearly identical early-delivery percentages (79.73% vs. 80.01%).
3. **Maintain High-Volume Standard Class Throughput:** Protect warehouse dispatch workflows supporting *Standard Class* orders, as this tier carries the bulk of network volume while maintaining consistent early and on-time performance.

---

## Repository Contents
* `Project 1 DataCoClean.pdf` — Executive summary report containing the aggregated PivotTable metrics and key takeaways.
* `README.md` — Project documentation, methodology, and strategic findings.
