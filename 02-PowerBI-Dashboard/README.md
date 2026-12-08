# Power BI Dashboard — Puvana Sales & Operations Analysis

Interactive Power BI workbook (`Puvana_BasharAlawamleh,AbdullahDwid_DataAnalysisFinalPBIX (1).pbix`, Submission 2/3) analyzing **4,820 sales records** for **Puvana** (`01/01/2022 – 04/28/2025`) across product sizes, Egyptian governorates, customer types, delivery times, and monthly seasonality.

---

## Data Model & Preparation

* **Source Schema (8 Columns):** `Date`, `Product_Size` (`600ml`, `1L`, `1.5L`, `5L`), `Regions` (`Hurghada`, `Alexandria`, `Giza`, `Mansoura`, `Cairo`, `Aswan`, `Tanta`, and other), `Customer_Type` (`Household`, `Retailer`, `Business`), `Quantity_Sold`, `Delivery_Time_Days`, `Sales_$`, and `Sale_ID`.
* **Power Query Transformations:** Removed rows with missing dates/sales/product sizes, deduplicated transactions on `Sale_ID`, standardized category labels (`retail` → `Retailer`), and extracted `Year` and `Month` columns for time-series slicing.
* **Interactive Slicers:** Year, Month, Region, Product Size, and Customer Type.

---

## Key DAX Measures Implemented

```dax
Total Sales = SUM('Powerbi (2)'[Sales_$])

Total Quantity Sold = SUM('Powerbi (2)'[Quantity_Sold])

Average Delivery Time = AVERAGE('Powerbi (2)'[Delivery_Time_Days])

Sales by Year = CALCULATE(SUM('Powerbi (2)'[Sales_$]), YEAR('Powerbi (2)'[Date]))

Sales by Region = SUMMARIZE('Powerbi (2)', 'Powerbi (2)'[Region], "Sales", SUM('Powerbi (2)'[Sales_$]))
