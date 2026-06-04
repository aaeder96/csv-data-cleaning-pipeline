# CSV Data Cleaning and Validation Pipeline

A data cleaning and validation pipeline for large multi-column CSV datasets containing device sales records. The pipeline validates format correctness, standardises text casing, normalises currency fields, and exports a clean UTF-8 encoded output file ready for downstream analysis.

---

## Business Context

Raw market research datasets frequently arrive with inconsistent formatting — mixed category spellings, malformed date fields, stray currency symbols, and incorrect brand name casing. Manually cleaning these issues across tens of thousands of rows is time-consuming and error-prone.

This pipeline automates that process end-to-end, reducing manual data preparation time significantly while producing a structured validation report that identifies every problematic row by number and reason.

---

## Project Structure

```
csv-data-cleaning-pipeline/
│
├── README.md
├── CSV_Data_Cleaning_Pipeline.ipynb
│
└── data/
    └── synthetic_device_data.csv
```

The cleaned output file `cleaned_device_data.csv` is generated at runtime and saved to the `data/` folder. It is not included in the repository.

---

## Dataset Overview

| Field | Details |
|---|---|
| File | `synthetic_device_data.csv` |
| Rows | 500 |
| Columns | 46 |
| Encoding | UTF-8 |
| Content | Synthetically generated device sales records |

The dataset reflects the structure and validation challenges of real-world market research CSV exports, including intentionally injected dirty rows to demonstrate the validation logic:

| Row | Injected Error |
|---|---|
| 3 | Invalid Device Category (`smart phone`) |
| 7 | Invalid Device Category (`No Device`) |
| 19 | Invalid Quarter format (`201 Q1`) |
| 25 | Empty Unit Sales value |

---

## What the Pipeline Does

### Validation (Cell 3–4)
Four validation checks are applied to every row. Rows that fail any check are logged and excluded from the output:

| Column | Valid Format | Example |
|---|---|---|
| Quarter | `YYYY Q[1-4]` | `2023 Q1` |
| Month | `YY-Mon` | `23-Jan` |
| Device Category | `Smartphone` or `Feature Phone` (any case variant) | `smartphone` → `Smartphone` |
| Unit Sales (M) | Parseable float | `0.123456` |

### Text Formatting (Cell 2–4)
Applied to all string columns:
- Title Case applied to all words
- Brand-specific overrides correct acronyms that Title Case breaks — `iOS`, `LCD`, `OLED`, `GB`, `LG`, `HMD`, `ZTE`, `RTOS`, `NA`
- Multiple spaces collapsed, leading/trailing whitespace stripped

### Currency Normalisation (Cell 2–4)
Non-numeric characters stripped from price columns — `$`, `,`, spaces — leaving clean numeric strings suitable for analysis.

### Numeric Precision (Cell 4)
Unit Sales values rounded to 6 decimal places for consistency.

---

## Outputs

| File | Description |
|---|---|
| `data/cleaned_device_data.csv` | Clean, UTF-8 encoded output — validated and formatted rows only |
| Console validation report | Row counts, invalid row numbers, and failure reasons per column |

### Validation Report Format
```
=======================================================
VALIDATION REPORT
=======================================================
Total rows read:          500
Rows passed validation:   496
Rows failed validation:   4

Invalid Unit Sales rows:  1  [25]
Invalid Month rows:       0
Invalid Quarter rows:     1  [19]
Invalid Category rows:    2  [3, 7]
=======================================================
```

---

## How to Run

**1. Clone the repository**
```bash
git clone https://github.com/aaeder96/csv-data-cleaning-pipeline.git
cd csv-data-cleaning-pipeline
```

**2. Install dependencies**
```bash
pip install pandas
```

All other libraries (`csv`, `re`, `os`) are part of the Python standard library.

**3. Run the notebook**
```bash
jupyter notebook CSV_Data_Cleaning_Pipeline.ipynb
```

In Jupyter: **Kernel → Restart & Run All**

The pipeline reads `data/synthetic_device_data.csv`, applies all validations and formatting, prints the validation report, and saves the clean output to `data/cleaned_device_data.csv`.

---

## Configuration

All pipeline settings are defined at the top of Cell 1 and can be adjusted without touching the core logic:

```python
# Columns to apply Title Case + brand override formatting
TEXT_COLUMNS = ['Sales Region', 'Brand', 'Model Name', ...]

# Columns to strip non-numeric characters from
CURRENCY_COLUMNS = ['Avg Selling Price (USD)', 'List Price (USD)', ...]

# Maps any valid category spelling to the canonical form
CATEGORY_MAP = {
    'smartphone':    'Smartphone',
    'feature phone': 'Feature Phone',
}

# Brand name and acronym corrections applied after Title Case
BRAND_OVERRIDES = [
    (r'iphone',  'iPhone'),
    (r'\bios\b', 'iOS'),
    (r'\bgb\b',  'GB'),
    ...
]
```

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.10+ | Core language |
| csv (stdlib) | Row-by-row CSV reading and writing |
| re (stdlib) | Regex-based format validation and text correction |
| os (stdlib) | Output directory creation |
| Pandas | Output verification and summary statistics |

---

## Key Design Decisions

- **Row-by-row processing with `csv.DictReader`** — avoids loading the full dataset into memory, making the pipeline suitable for very large files
- **Configuration at the top** — all column lists, validation rules, and overrides are defined in Cell 1; adding a new column or category requires one line, not a code change
- **Partial failure safety** — invalid rows are logged and skipped rather than raising exceptions, ensuring the pipeline always completes and returns whatever valid data exists
- **Separate validation functions per column type** — each validation is independently testable and reusable across datasets with different column names
- **Brand overrides as a configurable list** — new brand name corrections can be added without modifying the `apply_brand_overrides()` function itself

---

## Author

**Sanat Pataskar**
Data Analyst | MSc Data Science (Distinction), Cardiff Metropolitan University
[LinkedIn](https://www.linkedin.com/in/sanatpataskar) | sanatspataskar@gmail.com
