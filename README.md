# HR Analytics — Employee Attrition Exploration

A Python-based **HR analytics and exploratory data analysis** project that investigates employee information and explores factors that may be associated with workforce attrition.

The notebook works with employee-level data across areas such as department, job information, satisfaction, work-life balance, travel, and tenure. The aim is to practise data analysis and develop a clearer understanding of how HR datasets can be explored to support evidence-informed questions.

## Project objectives

- Understand the structure and quality of an employee dataset.
- Explore employee characteristics across departments and job-related categories.
- Examine the distribution of attrition in the available records.
- Investigate how workplace and career-related variables vary across the dataset.
- Practise data cleaning, aggregation, and visual exploration.
- Interpret patterns carefully without treating correlation as causation.

## Problem statement

Employee attrition is an important topic in human resources because changes in workforce composition can affect staffing, continuity, and organisational planning. HR datasets can be explored to identify patterns that may be worth investigating further.

This project uses exploratory analysis to examine employee records and variables that may be associated with attrition. It does not claim to establish why an individual leaves an organisation.

## Dataset overview

The notebook analyses an HR dataset with fields covering areas such as:

- Employee demographics and department
- Business travel and distance from home
- Education and job-related information
- Job satisfaction and work-life balance
- Years at the company and career progression
- Employee attrition

The notebook references a CSV file named `hr.csv`.

## Questions explored

Examples of questions that can guide the analysis include:

1. How are employees distributed across departments?
2. What does the attrition distribution look like in the dataset?
3. How does attrition vary across job roles or departments?
4. What patterns appear across years at the company?
5. How are job satisfaction and work-life balance represented?
6. How do business travel and distance-from-home categories vary?
7. Which variables may deserve further investigation?

These are analysis questions, not pre-established findings. Any conclusions should be supported by the notebook's actual tables and visualisations.

## Tools and technologies

- **Python** — data analysis.
- **Pandas** — data loading, cleaning, filtering, and grouping.
- **NumPy** — numerical operations.
- **Matplotlib** — data visualisation.
- **Seaborn** — statistical and categorical visualisation.
- **Jupyter Notebook / Google Colab** — interactive development.

## Analysis workflow

1. **Load the data** from the CSV file.
2. **Inspect the dataset** by reviewing its dimensions, columns, sample rows, and data types.
3. **Check data quality** for missing values, duplicates, and inconsistent categories.
4. **Prepare the data** for analysis where needed.
5. **Explore employee attributes** using descriptive summaries.
6. **Compare groups** such as departments, roles, or attrition categories.
7. **Visualise patterns** using appropriate charts.
8. **Summarise observations** while noting limitations and avoiding unsupported causal claims.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/Dinesh7dk/hr-employee-attrition-analysis.git
cd hr-employee-attrition-analysis
```

### 2. Install the libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Add the dataset

Place `hr.csv` in the notebook's working directory, or update the file path in the notebook to match your local setup.

### 4. Open and run the notebook

Start Jupyter Notebook, open the HR analytics notebook, and run the cells in order.

## Repository contents

- HR analytics Jupyter Notebook.
- README documentation.

**Dataset availability:** The notebook's previous documentation indicates that `hr.csv` is not currently included in this repository. The dataset must be supplied separately unless it has since been added.

## Interpretation and limitations

- Observed associations do not prove that a particular factor causes attrition.
- Results depend on the dataset's quality, scope, and representativeness.
- Employee data can be sensitive; any real-world use should protect privacy and follow applicable organisational policies.
- Findings should be treated as exploratory and should not be used alone to make decisions about individual employees.

## Future improvements

- Add the dataset or a safe, anonymised sample where licensing permits.
- Include screenshots of the key charts and summaries.
- Document the most important findings from an actual notebook run.
- Add a reproducible environment or requirements file.
- Extend the analysis with carefully evaluated predictive modelling, if appropriate.

## Learning outcomes

This project provides practice in HR-focused data exploration, data cleaning, descriptive statistics, group comparisons, visualisation, and responsible interpretation of employee data.

---

*Created to practise data analytics and data storytelling using an HR dataset.*