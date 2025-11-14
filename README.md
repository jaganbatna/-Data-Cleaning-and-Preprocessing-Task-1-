Task 1 – Data Cleaning and Preprocessing

Overview
Cleaned the raw Netflix dataset by removing duplicates, handling missing values,
standardizing text formats, fixing data types, and creating a clean output dataset.

Steps Performed
- Loaded raw dataset (Pandas)
- Identified missing values and filled them (director, cast, country → “Unknown”)
- Converted date_added to datetime format
- Removed 50 duplicate records
- Standardized column names to lowercase with underscores
- Cleaned and split duration into numeric value + type
- Exported final cleaned CSV

