#  Data Preprocessing using Pandas and NumPy

This repository contains a Jupyter Notebook that demonstrates **data cleaning and preprocessing** steps using the Python libraries **pandas** and **NumPy**.  
The notebook focuses on understanding the structure of raw data, identifying missing or duplicated entries, and performing essential transformations before analysis or modeling.

---

##  Overview

Preprocessing is one of the most critical steps in any data science project.  
This notebook shows how to:
- Load and inspect datasets using pandas  
- Detect and handle missing values (`isnull`, `fillna`, `dropna`)  
- Remove duplicate records (`duplicated`)  
- Perform exploratory data summaries (`describe`, `info`, `value_counts`)  
- Group and analyze data using `groupby`

---

##  Tech Stack

- **Language:** Python 3  
- **Libraries Used:**
  - pandas  
  - numpy  
  - re (for regex-based text cleaning)

---

##  Notebook Contents

| Step | Operation | Description |
|------|------------|-------------|
| 1️⃣ | Data Import | Load dataset(s) using pandas |
| 2️⃣ | Inspection | Use `.info()`, `.describe()`, and `.value_counts()` to explore the data |
| 3️⃣ | Missing Values | Handle NaNs using `fillna()` and `dropna()` |
| 4️⃣ | Duplicates | Detect and remove duplicate rows |
| 5️⃣ | Grouping | Summarize data using `groupby()` |
| 6️⃣ | Data Cleaning | Apply string replacements or regex operations with `re` |
| 7️⃣ | Export (optional) | Save the cleaned dataset to CSV |

---


