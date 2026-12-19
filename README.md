Amazon Sales Data Cleaning (Python & Pandas)

Automated data cleaning script designed to transform a raw, messy e-commerce dataset (128,969 rows) into a clean, analysis-ready Excel file using Python (Pandas & Matplotlib).

Key Cleaning Steps

• Removed Redundant Data: Dropped empty and index columns (Unnamed: 22, index) and removed exact duplicate rows.
• Handled Missing Values: Eliminated 210,495 missing values across courier status, shipping details, and currency fields.
• Standardized Text & Formats: Unified city and state names, converted dates to proper Datetime format, and cleaned postal codes.
• Enforced Business Logic: Reset Amount and Qty to 0 for Cancelled orders to ensure accurate financial reporting.
• Feature Engineering: Extracted promotions_count from raw promotion IDs.

Files Included

• Amazon_Sales_Data_Cleaning.ipynb: Complete Python script with execution outputs and summary chart.
• Cleaned_Amazon_Sales_Report (1).xlsx: Final cleaned dataset ready for analysis and dashboarding.
