# Final Report — Puvana Sales Data Analysis (2022–2025)

Written data analysis report (`Puvana_Bashar&Abdullah_DataAnalysis_FinalReport.docx`) evaluating **Puvana's** bottled water sales, regional demand, product mix, customer segments, and delivery performance across Egypt from **January 1, 2022 to April 28, 2025**.

---

## Report Sections & Scope

* **1. Introduction & Business Context:** Covers Puvana's rapid domestic market expansion across Egypt following the shift toward local bottled water brands, serving **Households**, **Retailers**, and **Business** clients across four bottle sizes (**600ml**, **1L**, **1.5L**, and **5L**).
* **2. Objective & Target Audience:** Designed for Puvana's **Sales, Operations, and Executive teams** at headquarters (Nasr City, Cairo) to guide inventory prioritization, regional distribution, segment strategy, and delivery optimization.
* **3. Dataset Overview:** **4,820 rows × 8 columns** covering `Date`, `Product_Size`, `Regions`, `Customer_Type`, `Quantity_Sold`, `Delivery_Time_Days`, `Sales`, and profit/transaction fields (`01/01/2022 – 04/28/2025`).
* **4. Data Preparation & Modeling:** Null removal, `Sale_ID` deduplication, category standardization, calculated `Year`/`Month` fields, and custom DAX measures (`Total Sales`, `Total Quantity Sold`, `Average Delivery Time`, `Sales by Year`, and `Sales by Region`).
* **5. Five Core Analytical Views:**
  1. **Sales by Product Size:** **600ml** and **1.5L** lead overall revenue and frequency; **5L** is heavily favored by Retailers and Households.
  2. **Sales by Region:** **Hurghada**, **Alexandria**, and **Giza** lead total sales and volume, with strong post-2022 growth in **Aswan** and **Tanta**.
  3. **Customer Type Breakdown:** Business clients deliver higher average order values, while Retailers and Households drive broad order frequency and volume.
  4. **Delivery Time Analysis:** Shorter delivery lead times correlate directly with higher repeat orders and stronger regional sales.
  5. **Monthly Sales Trends:** Clear summer seasonality peaks driven by warmer weather demand.
* **6. Strategic Recommendations, Risks & Limitations:** Action plan covering SKU focus, regional logistics expansion, segment-specific pricing/packaging, summer inventory scaling, and future data needs (promotions, stock-outs, customer satisfaction, competitor benchmarks).

---

## Files in This Folder

| File | Description |
| :--- | :--- |
| `Puvana_Bashar&Abdullah_DataAnalysis_FinalReport.docx` | Complete written Data Analysis Final Report (Submission 1/3) |
| `README.md` | Summary guide for the final report folder |

---

## Team Contributions

* **Bashar:** DAX Measures, Power BI Modeling & Presentation
* **Abdullah:** Data Cleaning, Visuals & Report Writing
