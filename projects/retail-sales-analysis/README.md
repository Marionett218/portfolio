# Retail Sales Data Cleaning and Analysis

A compact Excel analysis completed in about 3.5 hours as part of an Upwork Data Analyst skills test. The supplied 2025 consumer-products dataset was used to assess data quality, summarize completed-order performance, and prepare practical follow-up recommendations.

## Analysis workflow

- Preserved the source data on its own worksheet and worked on a separate cleaned-data worksheet.
- Used sorting and filters to inspect the records. Applied conditional formatting to highlight empty cells in red, and `TRIM` to remove trailing whitespace.
- Removed one duplicate order. Used `XLOOKUP` to locate the `complete` status label and standardized it to `Completed`; corrected the `Face Serum` category from `personal care` to `Beauty`.
- Kept four missing values blank because the available records did not support reliable recovery. Documented the affected fields and the reasoning.
- Added formula checks for reported revenue and total cost. Corrected three revenue discrepancies, documenting where a value was recalculated and where an assumption was needed. No total-cost errors were found.
- Calculated revenue, total cost, gross profit, and gross margin for `Completed` orders; used PivotTables to compare category performance, gross profit, sales channels by region, and order status.

## Results

Completed orders generated **$35,893.87** in revenue, **$17,323.65** in total cost, and **$18,570.22** in gross profit, for a **51.7%** gross margin. May had the highest revenue; August was notably below the monthly averages for revenue and gross profit. Beauty led in revenue and gross profit, while the leading sales channel varied by region. The source data also contained 20 pending orders, flagged for follow-up.

These findings describe the supplied dataset and do not establish why sales varied. The unresolved missing values and documented assumptions should be considered when using the results.

## Files

- [Excel workbook](assets/sales_analysis_workbook.xlsx) — source and cleaned data, calculation checks, and PivotTables.
- [Short presentation](assets/sales_analysis_presentation.pptx) — summary of cleaning, results, and recommendations.
- [Data processing and analysis report](assets/data_processing_and_analysis_report.docx) — detail on data-quality issues, corrections, assumptions, and recommendations.
