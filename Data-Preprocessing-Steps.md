 # Data Cleaning and Transformation

The data cleaning and transformation steps are crucial for ensuring that the dataset is accurate, consistent, and suitable for analysis. Proper data cleaning helps to avoid errors, ensures better model performance, and improves the reliability of the results. The following steps are applied to clean and prepare the data:

- **Drop Unnecessary Columns**: Irrelevant columns such as "Order," "Property Id," and "BBL - 10 digits" are removed to focus on meaningful variables.
- **Replace Missing Entries**: Entries labeled "Not Available" are converted to NaN to indicate missing data, making it easier to handle during analysis.
- **Convert Columns to Numeric**: Columns that contain numerical values (e.g., in square feet, kBtu, Metric Tons CO2e, kWh, therms, etc.) are converted to float for consistent data types, allowing for accurate calculations.
- **Replace Negative Values**: Any negative values in fields that logically should be non-negative (e.g., emissions and usage data) are replaced with NaN to prevent incorrect analysis results.
- **Identify and Handle Missing Values**: The script calculates missing values per column and displays them, providing insights into data completeness and helping us decide on appropriate imputation methods if necessary.
- **Rename Columns**: Certain columns are renamed for clarity, including "Total GHG Emissions," "Direct GHG Emissions," and "Indirect GHG Emissions," ensuring better understanding of the dataset.

# Code Overview

Brief description of key functions in `data_processing.py`:

- `load_data(file_path, sheet_name)`: Loads data from an Excel file.
- `drop_unnecessary_columns(df, columns)`: Drops specified columns from the DataFrame.
- `replace_not_available(df)`: Replaces "Not Available" entries with NaN.
- `convert_columns_to_numeric(df)`: Converts columns containing numerical values to float type.
- `replace_negative_values(df, features)`: Replaces negative values in specified columns with NaN.
- `missing_values(df)`: Calculates missing values per column and displays the results.
- `rename_columns(df)`: Renames specific columns for improved clarity.
