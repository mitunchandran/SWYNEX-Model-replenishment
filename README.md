# SWYNEX-Model-replenishment
# SWYNEX TASK 3 – MODEL REPLENISHMENT
### Supply Chain Operations Internship

**Project Title:** SKU-Level Inventory Replenishment Planning Model  
**Task:** Task 3 – Model Replenishment  
**Tool Used:** Google Sheets

---

## 1. Project Overview

This project focuses on developing a structured inventory replenishment model to support inventory planning and purchasing decisions. The objective is to estimate the Reorder Point (ROP) for individual Stock Keeping Units (SKUs) based on historical demand patterns and supplier lead-time information.

The model uses the supplied fictional practice dataset containing inventory and demand information across eight SKUs over a 40-week planning horizon.

The completed workbook provides SKU-level demand analysis, lead-time demand calculations, reorder point estimates, inventory status identification, and an executive replenishment dashboard.

## 2. Project Objectives

- Develop a SKU-level inventory replenishment model.
- Calculate average weekly and daily demand.
- Estimate lead-time demand for each SKU.
- Calculate reorder points using documented assumptions.
- Compare reorder points against available inventory.
- Identify SKUs that require replenishment.
- Implement formula-based validation tests.
- Document assumptions, methodology, and limitations.

## 3. Dataset Description

The analysis uses the practice dataset supplied by SWYNEX.

**Dataset characteristics:**
- Total records: 160
- Number of SKUs: 8
- Planning horizon: Weeks 1–40
- Observed demand records: 20 per SKU

**Input fields:**

| Field | Description |
|---|---|
| sku | Unique stock keeping unit identifier |
| week | Planning week |
| demand | Weekly demand quantity |
| on_hand | Recorded inventory quantity |
| lead_time_days | Supplier lead time in days |
| unit_cost | Unit cost of the inventory item |

The original dataset is preserved separately to maintain data integrity and traceability.

## 4. Tools and Technologies

The project was developed entirely using Google Sheets.

Key functions and features include:

- COUNTIF and COUNTUNIQUE
- SUMIF and AVERAGEIF
- MINIFS and MAXIFS
- IF and IFERROR
- ROUNDUP
- INDEX and MATCH
- Conditional formatting
- Data filtering and sorting
- KPI dashboards and charts

## 5. Workbook Structure

The completed workbook consists of six worksheets:

**1. Raw_Data**

Contains the original practice dataset imported from the supplied CSV file. The source data is preserved without modification.

**2. Replenishment_Model**

Contains SKU-level calculations, including total demand, average weekly demand, average daily demand, average lead time, lead-time demand, reorder point, and replenishment status.

**3. Replenishment_Summary**

Provides an executive dashboard presenting important inventory KPIs, SKU comparisons, replenishment indicators, and analytical charts.

**4. Validation_Tests**

Contains formula-based test cases to verify normal inputs, missing inputs, and invalid input conditions.

**5. Assumptions**

Documents the business rules, calculation methodology, lead-time assumptions, data handling rules, and model limitations.

**6. README**

Provides project documentation, calculation methodology, validation information, and instructions for reproducing the analysis.

## 6. Replenishment Methodology

The model estimates the Reorder Point using average daily demand and average supplier lead time.

**Average Weekly Demand**

Average Weekly Demand = Total Observed Demand / Observed Weeks

**Average Daily Demand**

Average Daily Demand = Average Weekly Demand / 7

**Average Lead-Time Demand**

Average Lead-Time Demand = Average Daily Demand × Average Lead Time

**Reorder Point (ROP)**

Reorder Point = ROUNDUP(Average Lead-Time Demand, 0)

The calculated reorder point represents the estimated inventory level at which replenishment should be initiated under the documented assumptions.

## 7. Replenishment Decision Logic

The model compares average on-hand inventory against the calculated reorder point.

- REORDER REQUIRED: Average on-hand inventory is less than or equal to the reorder point.
- SUFFICIENT STOCK: Average on-hand inventory is greater than the reorder point.
- NO DATA: Required inputs are missing or insufficient for a reliable calculation.

These indicators help identify SKUs that may require replenishment attention.

## 8. Validation and Quality Assurance

Formula-based validation tests are implemented to verify the reliability of the replenishment calculations.

The validation framework includes:

**TC01 – Normal Input Validation**

Verifies that valid source records produce accurate SKU-level demand, lead-time demand, and reorder point calculations.

**TC02 – Missing Input Validation**

Checks how the model handles missing demand or lead-time information and ensures that incomplete inputs are not silently treated as zero.

**TC03 – Invalid Input Validation**

Tests invalid conditions such as negative demand or non-positive lead time and verifies that such inputs are appropriately flagged.

Expected results, observed results, validation status, and supporting evidence are documented in the Validation_Tests worksheet.

## 9. Business Assumptions

The following assumptions are used:

- A seven-day week is used to convert weekly demand into daily demand.
- Replenishment calculations use observed demand records.
- Missing weeks are not automatically treated as zero-demand weeks.
- Average supplier lead time is used as the baseline planning assumption.
- Safety stock is not included because no safety-stock policy or target was supplied.
- The reorder point is rounded up to the next whole unit.
- Replenishment value is not estimated without a defined ordering policy.

## 10. Limitations

- The dataset represents a simulated inventory planning scenario.
- Demand seasonality and demand variability are not explicitly modelled.
- Safety stock and service-level targets are not provided.
- Supplier lead-time uncertainty is not modelled.
- Purchase order quantities and minimum order quantities are not provided.
- The model is a planning aid and does not connect to live procurement or inventory systems.

## 11. Project Outcome

The project establishes a structured and formula-driven inventory replenishment framework using Google Sheets.

It provides visibility into SKU-level demand, supplier lead-time requirements, estimated reorder points, and inventory replenishment status.

The executive dashboard supports inventory monitoring, while automated validation tests and documented assumptions improve transparency, reliability, and reproducibility.

## 12. Conclusion

The SWYNEX Task 3 project demonstrates the application of spreadsheet-based analytics to inventory replenishment planning.

By combining demand analysis, lead-time calculations, reorder point estimation, validation procedures, and dashboard reporting, the model provides a practical foundation for data-driven inventory management and supply chain decision-making.

---

**Project:** SWYNEX Supply Chain Operations Internship  
**Task:** 3 – Model Replenishment  
**Platform:** Google Sheets  
**Project Type:** Simulated Inventory Planning and Replenishment Analysis
