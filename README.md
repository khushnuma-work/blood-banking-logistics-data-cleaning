Blood Banking Logistics Data Cleaning & Exploration
​Project Overview
​This project cleans and explores district-level blood banking infrastructure and collection data across India (ASAR_blood_banking_district_dataset-1 (2).csv). The goal is to prepare a reliable, analysis-ready dataset for healthcare supply chain and logistics assessment—identifying regional facility distribution, high-capacity states, and zero-support district gaps.
​Repository Contents
​ASAR_blood_banking_district_dataset-1 (2).csv — Original raw district-level dataset (616 districts, 39 columns).
​Project3_Blood_Banking_Data_Cleaning.ipynb — Google Colab / Jupyter Notebook containing data inspection, cleaning, type conversion, and summary analysis.
​cleaned_blood_banking_district.csv — Cleaned and standardized output dataset ready for downstream analysis and visualization.
​Data Cleaning Steps Performed
​1. Structural & Missing-Value Inspection: Audited all 616 district records across 35 states/UTs and 39 attributes to identify formatting inconsistencies and missing values (NaN / "NA").
​2. Text & State Name Standardization: Trimmed leading and trailing whitespace across district_name and state_name, and standardized "Chattisgarh" to "Chhattisgarh".
​3. Numeric Conversion of Formatted Text Columns: Removed thousand-separator commas (e.g., "1,02,061") and whitespace from numeric fields stored as object (NACO_supported, bb_own_priv, district_voluntary_collection, district_annual_collection, district_collection_total, and bcsu_collection_total), converting them into proper numeric types (pd.to_numeric(..., errors="coerce")).
​4. Preserving Zero-Activity Districts: Retained all 15 districts with Total_Support == 0 rather than dropping them, as zero-support rows represent critical healthcare access and logistics gaps.
​5. Data Export: Exported the verified 616 × 39 dataset to cleaned_blood_banking_district.csv.
​Key Summary Findings
​Total Supported Blood Banks: 2,617 supported blood banks across 616 districts.
​Top 5 States by Total Supported Blood Banks:
​1. Maharashtra — 309
​2. Tamil Nadu — 264
​3. Uttar Pradesh — 248
​4. Karnataka — 185
​5. Kerala — 166
​District-Level Distribution (Total_Support): Mean = 4.25, Median = 2.0, Standard Deviation = 6.35, Min = 0, Max = 68.
​Service & Access Gaps: 15 districts recorded 0 supported blood banks—located in Meghalaya (8 districts), Manipur (5 districts), and Sikkim (2 districts).
​Tools Used
​Python (pandas) in Google Colab
​GitHub for version control and project documentation 
