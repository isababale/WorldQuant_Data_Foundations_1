# Data Foundation

A structured, hands-on collection of 16 Jupyter notebooks covering core data engineering and data analysis workflows in Python. Organized into four progressive phases, the workbooks walk through loading messy files, handling missing sensor data, writing reusable transformation functions, and building clear, honest visualizations and data quality reports.

---

## Repository Structure

```text
Data-Foundation/
├── P1_FILE_LOADING/
│   ├── workbook_1.1.ipynb
│   ├── workbook_1.2.ipynb
│   ├── worbook_1.3.ipynb
│   └── workbook_1.4.ipynb
├── P2_MISING_DATA/
│   ├── workbook_2.1.ipynb
│   ├── workbook_2.2.ipynb
│   ├── workbook_2.3.ipynb
│   └── workbook_2.4.ipynb
├── P3_FUNCTION/
│   ├── workbook_3.1.ipynb
│   ├── workbook_3.2.ipynb
│   ├── workbook_3.3.ipynb
│   └── workbook_3.4.ipynb
└── P4_VISUALIZATION/
    ├── workbook_4.1.ipynb
    ├── workbook_4.2.ipynb
    ├── workbook_4.3.ipynb
    └── workbook_4.4.ipynb
```

---

## Curriculum Overview

### Phase 1: File Loading & Standardization (`P1_FILE_LOADING`)
Focuses on ingesting real-world files, diagnosing encoding/delimiter issues, optimizing memory usage, and standardizing records.

| Workbook | Title | Key Topics |
| :--- | :--- | :--- |
| [workbook_1.1.ipynb](P1_FILE_LOADING/workbook_1.1.ipynb) | **The Handover: Loading the Client's Files** | DataFrame anatomy, inspection rituals, CSV loading, encodings, delimiters, and reading tracebacks |
| [workbook_1.2.ipynb](P1_FILE_LOADING/workbook_1.2.ipynb) | **Scaling Up: Controlling Memory with dtypes** | Measuring memory, `dtype` costs, `category` dtype, specifying types in `read_csv`, and Parquet format |
| [worbook_1.3.ipynb](P1_FILE_LOADING/worbook_1.3.ipynb) | **Making It Trustworthy: Standardizing the Records** | Data cleaning mindset, standardizing labels/column names, parsing numbers stored as text, and handling edge cases |
| [workbook_1.4.ipynb](P1_FILE_LOADING/workbook_1.4.ipynb) | **Deliver and Generalize: A New Market, Same Workflow** | End-to-end pipeline execution, sourcing external data, generalizing workflows, and documenting breakage |

---

### Phase 2: Missing Data & Data Guards (`P2_MISING_DATA`)
Focuses on time-indexed sensor feeds, diagnosing gaps, evaluating imputation strategies, and implementing validation guards.

| Workbook | Title | Key Topics |
| :--- | :--- | :--- |
| [workbook_2.1.ipynb](P2_MISING_DATA/workbook_2.1.ipynb) | **Mapping the Silence: Finding Missing Data in a Sensor Feed** | Trimming edges, DatetimeIndex, sentinel values, characterizing missingness, and visualizing gaps |
| [workbook_2.2.ipynb](P2_MISING_DATA/workbook_2.2.ipynb) | **Filling the Gaps: Imputation and When It Lies** | Resampling hours to days, mean/median imputation, forward/backward fill, testing methods, and defining an imputation policy |
| [workbook_2.3.ipynb](P2_MISING_DATA/workbook_2.3.ipynb) | **Guarding the Feed: Duplicates, Filters and Range Checks** | Deduplication, criteria filtering, physical/domain range checks, and validating data guards |
| [workbook_2.4.ipynb](P2_MISING_DATA/workbook_2.4.ipynb) | **Deliver and Generalize: A New City, Same Checks** | End-to-end sensor pipeline, sourcing new city data, rerunning checks, and reporting failures |

---

### Phase 3: Functions, Aggregation & Merging (`P3_FUNCTION`)
Focuses on writing reusable Python functions, feature engineering, group aggregations, and joining multi-source datasets.

| Workbook | Title | Key Topics |
| :--- | :--- | :--- |
| [workbook_3.1.ipynb](P3_FUNCTION/workbook_3.1.ipynb) | **Taming the Library Files: Functions, Lambdas and Comprehensions** | List/dict comprehensions, reusable loader functions, date/numeric parsing, and `lambda` expressions |
| [workbook_3.2.ipynb](P3_FUNCTION/workbook_3.2.ipynb) | **From Daily Moves to the Big Picture: Derived Features and Aggregation** | Cumulative returns, drawdowns, split-apply-combine over time, and aggregating by category |
| [workbook_3.3.ipynb](P3_FUNCTION/workbook_3.3.ipynb) | **Lining Up Rates and Returns: Reshaping and Merging** | Reshaping tables, key-based merges, aligning daily and monthly frequencies across multiple sources |
| [workbook_3.4.ipynb](P3_FUNCTION/workbook_3.4.ipynb) | **Deliver and Generalize: Same Question, European Data** | Functional workflows, sourcing European market/rate data, cross-market comparability, and failure analysis |

---

### Phase 4: Visualization & Data Quality Reporting (`P4_VISUALIZATION`)
Focuses on exploratory and stakeholder-ready charts, honest visual encoding, and formal data quality documentation.

| Workbook | Title | Key Topics |
| :--- | :--- | :--- |
| [workbook_4.1.ipynb](P4_VISUALIZATION/workbook_4.1.ipynb) | **First Look: Exploring Sales with pandas and matplotlib** | `Figure` and `Axes` anatomy, choosing chart types per question, and `pandas` vs. `matplotlib` plotting |
| [workbook_4.2.ipynb](P4_VISUALIZATION/workbook_4.2.ipynb) | **Charts for the Manager: Exploratory Charts That Communicate** | Defining metrics, clarifying monthly charts, honest scales, year-over-year comparisons, and category ordering |
| [workbook_4.3.ipynb](P4_VISUALIZATION/workbook_4.3.ipynb) | **Can I Trust It? Documenting Cleaning and a Data Quality Report** | Cleaning logs, removing vs. flagging records, completeness metrics, and writing a Data Quality Report |
| [workbook_4.4.ipynb](P4_VISUALIZATION/workbook_4.4.ipynb) | **Deliver and Generalize: Another Shop, Same Questions** | End-to-end behavioral data analysis, rerunning the playbook, and spotting misleading true charts |

---

## Requirements & Getting Started

### Prerequisites
- **Python 3.x**
- **Jupyter Notebook** or **JupyterLab** (or VS Code with the Jupyter extension)
- Core Python libraries used across the notebooks:
  - `pandas`
  - `numpy`
  - `matplotlib`

### Installation
Install the required packages if they are not already available in your environment:

```bash
pip install pandas numpy matplotlib jupyter
```

### Running the Notebooks
1. Clone or navigate to the `Data-Foundation` directory:
   ```bash
   cd Data-Foundation
   ```
2. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
3. Open any workbook in order, starting from `P1_FILE_LOADING/workbook_1.1.ipynb`.
