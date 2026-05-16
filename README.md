# Instacart Grocery Delivery: Advanced Data Manipulation Pipeline

## Objective
The objective of this project was to perform an extensive data cleansing, restructuring, and preprocessing pipeline on a dataset from the Instacart e-commerce platform. The challenge involved processing 5 large relational tables engineered with intentional systemic inconsistencies (duplicates and missing values), perfectly mimicking real-world, unmapped corporate raw data.

## Key Results
The data pipeline successfully sanitized and unified the database while keeping the original probability distributions fully intact. Hidden duplicates were removed, and missing values were imputed using smart conditional logic. The resulting clean dataset unlocked immediate business insights, identifying peak order hours (10 AM to 3 PM), weekly reorder patterns, and the platform's most frequently reordered products.

## Tools & Technologies Used
- **Python** (Pandas, NumPy, Matplotlib)
- **Data Manipulation Techniques** (Advanced merging with `merge` and `concat`, boolean masking, and conditional imputation)

## What I Learned
- Building robust data engineering and sanitation workflows to prevent statistical distortion during value imputation.
- Executing memory-efficient merges of multiple relational tables using primary/foreign key IDs.
- Analytically identifying anomalies or operational inconsistencies in transactional e-commerce data.

## Future Improvements
- Optimize memory usage by downcasting primitive data types (`float64`/`int64`) to categories or smaller integers (`category`/`int32`) to speed up script performance.
- Utilize this clean data foundation to build a market basket analysis and product recommendation system.

---

## Methodology
1. **Initial Investigation:** Conducted descriptive statistics and evaluated the data dictionary across all 5 tables.
2. **Data Cleansing:** Implemented targeted duplicate removal and step-by-step missing value imputation.
3. **Insight Aggregation:** Solved business questions relating to customer reorder frequency and chronological purchase behaviors.

## How to Run
1. Clone this repository.
2. Install the required dependencies: `pip install pandas numpy matplotlib`
3. Run the notebook script to process the entire end-to-end transformation pipeline.
