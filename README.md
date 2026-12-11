# SWYNEX – Advanced Excel MIS Internship

## Task 01: Clean Workbook

### 1. Project Overview

The objective of this project is to clean, organize, and validate the provided dataset using Microsoft Excel and Power Query.

The project focuses on improving data quality, identifying missing values, checking invalid records, and preparing a clean workbook for analysis.

### 2. Dataset Details

- Total Records: 160
- Original Fields: 6
- Fields: record_id, date, team, target, actual, cost

### 3. Tools Used

- Microsoft Excel
- Power Query
- Excel Formulas
- Windows Snipping Tool

### 4. Data Cleaning Process

The following steps were performed:

1. Imported the original CSV dataset into Excel.
2. Preserved the original data in the Raw_Data sheet.
3. Created a separate Clean_Data query for cleaning.
4. Converted the date column into Date data type.
5. Converted target, actual, and cost into numeric data types.
6. Removed extra spaces and standardized team names.
7. Identified and flagged missing values.
8. Applied validation checks to identify invalid records.
9. Checked record IDs for duplicates.

### 5. Assumptions and Notes

- The original dataset was preserved without modifying it.
- Dates were converted according to the source date format.
- Numeric fields were expected to contain valid numeric values.
- Missing values were flagged instead of being silently replaced.
- Duplicate record IDs were checked.
- Negative values should be reviewed according to the applicable business rules.

### 6. Data Validation Summary

| Metric | Result |
|---|---:|
| Total Records | 160 |
| Missing Records | 0 |
| Valid Records | 160 |
| Invalid Records | 0 |
| Duplicate Record IDs | 0 |
| Total Fields | 6 |

### 7. Test Cases and Validation Results

Three test cases were performed using separate test data.

| Test ID | Test Case | Expected | Observed | Pass_Fail | Evidence |
|---|---|---|---|---|---|
| TC01 | Normal Record | OK / Valid | OK / Valid | Pass | TC01_Normal_Record.png |
| TC02 | Missing or Empty Input | Missing Value | Missing Value | Pass | TC02_Missing_Value.png |
| TC03 | Invalid Date | Invalid Date | Invalid Date | Pass | TC03_Invalid_Date.png |

The validation tests were performed separately from the original cleaned dataset.

The expected and observed results were recorded using the provided validation template. Supporting screenshots were saved in the Evidence folder.

### 8. Deliverables

The following deliverables were prepared:

- Clean Excel Workbook
- Raw_Data and Clean_Data sheets
- Assumptions_Notes sheet
- Summary sheet
- Validation_Evidence sheet
- Test_Data sheet
- Validation test results
- Evidence screenshots
- README project documentation

### 9. Input Files

The following input files were used for this project:

1. `practice-data.csv` – Original practice dataset containing 160 records and 6 fields.
2. `data-dictionary.csv` – Reference file describing dataset fields.
3. `validation-template.csv` – Template used to document validation test results.

The dataset is synthetic practice data provided for internship learning and validation purposes.

### 10. Setup and Reproduction Steps

1. Keep all original input CSV files in the Original_Files folder.
2. Open the Excel working workbook.
3. Import the practice dataset using Excel Power Query.
4. Preserve the original data in the Raw_Data sheet.
5. Apply the documented cleaning and data type conversion rules.
6. Load the cleaned data into the Clean_Data sheet.
7. Review the Summary and validation flags.
8. Execute the three validation test cases using separate test data.
9. Record expected and observed results in Validation_Evidence.
10. Save screenshots in the Evidence folder.

### 11. Assumptions

- Each record should have a unique record_id.
- Dates should follow the documented date format.
- Target, actual and cost should contain numeric values.
- Team names should be consistent.
- Missing values should be flagged instead of silently replaced.
- Duplicate IDs should be checked.
- Negative values should be reviewed according to business rules.

### 12. Limitations

- Validation results depend on the defined rules and assumptions.
- Negative values require business rule confirmation.
- Test cases were performed separately from the original cleaned dataset.
- Validation is limited to the checks documented in this workbook.

### 13. Conclusion

The dataset was cleaned and validated using Microsoft Excel and Power Query. The final workbook contains organized data, validation flags, a summary report, and supporting test evidence.

**Project Status: Completed**