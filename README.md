# Student Performance Analysis (Mathematics)

Data analysis project completed for the **Maincrafts Technology — Data Science / Analysis with Python Internship (Task 1)**.

The project explores the `student-mat.csv` dataset (Mathematics course) using Python to follow the standard end-to-end data science workflow:

**Load → Explore & Clean → Analyze → Visualize → Conclude**

---

## Project Structure

```text
.
├── student_analysis.ipynb          # Main Jupyter Notebook with code, charts, and explanations
├── student-mat.csv                 # Raw input dataset (place in repo root or upload in Colab)
├── student-mat-cleaned.csv         # Cleaned dataset exported by the notebook
├── hist_final_grades.png           # Histogram of final grades (G3)
├── scatter_studytime_vs_g3.png     # Scatter plot: study time vs. final grade (G3)
├── bar_gender_avg_g3.png           # Bar chart: female vs. male average G3
├── heatmap_correlations.png        # Bonus: correlation heatmap of numeric features
└── README.md
```

---

## Dataset Overview

* **Source file:** `student-mat.csv` (UCI Machine Learning Repository — Student Performance Dataset, Mathematics course)
* **Delimiter handling:** Automatically detects both `;` (standard UCI format) and `,` (some Kaggle mirrors) when loading the CSV.
* **Key columns analyzed:**

| Column | Description | Values / Range |
| :--- | :--- | :--- |
| `sex` | Student's gender | `F` (Female), `M` (Male) |
| `age` | Student's age | `15` to `22` |
| `studytime` | Weekly study time category | `1` (<2 hrs), `2` (2–5 hrs), `3` (5–10 hrs), `4` (>10 hrs) |
| `failures` | Past class failures | `n` if `1 <= n < 3`, else `4` |
| `absences` | School absences | `0` to `93` |
| `G1`, `G2` | First- and second-period grades | `0` to `20` |
| `G3` | **Final grade (target variable)** | `0` to `20` |

---

## What the Notebook Does

### 1. Data Loading & Cleaning
* Inspects shape, data types (`.dtypes`), `.info()`, and numerical/categorical summaries.
* Trims stray whitespace from column headers and text columns.
* Checks missing values with `.isnull()` (applies median imputation for numeric columns and mode imputation for categorical columns if any are found).
* Detects and removes duplicate rows with `.duplicated()` and `.drop_duplicates()`.
* Validates grade ranges (`0–20`), `studytime` categories (`1–4`), and `sex` values.
* Flags `G3 == 0` entries as valid records (retained rather than dropped) and exports `student-mat-cleaned.csv`.

### 2. Analysis Questions
1. **Average Final Grade (`G3`)** — Computes mean, median, mode, standard deviation, min/max, pass rate (`G3 >= 10`), and mean excluding zero scores.
2. **Students Scoring Above 15** — Counts students with strictly `G3 > 15` (scores 16–20), includes a score-by-score breakdown, and reports `G3 >= 15` for reference.
3. **Study Time vs. Performance** — Calculates both Pearson (`r`) and Spearman (`ρ`) correlations with `G3` (plus p-values if `scipy` is installed), summarizes average `G3` per study-time tier, and lists top numeric correlations with `G3`.
4. **Gender Performance Comparison** — Compares Female vs. Male count, mean, median, spread, and min/max `G3`, with an optional Welch's two-sample t-test (`α = 0.05`) when `scipy` is available.

### 3. Visualizations (150 DPI PNGs)
* **`hist_final_grades.png`** — Histogram of `G3` across 10 equal-width bins (`0–20`) with bar counts plus mean and median reference lines.
* **`scatter_studytime_vs_g3.png`** — Study time vs. `G3` scatter plot using horizontal jitter for readability, with the regression trend line and correlation fitted on the original unjittered data and diamond markers for group means.
* **`bar_gender_avg_g3.png`** — Side-by-side bar chart of Female vs. Male average `G3` with sample sizes, exact value labels, and an overall class mean line.
* **`heatmap_correlations.png`** — Lower-triangle correlation heatmap covering `G1`, `G2`, `G3`, `studytime`, `failures`, `absences`, `age`, `Medu`, `Fedu`, `goout`, `Dalc`, and `Walc`.

---

## Results Summary

> Run `student_analysis.ipynb` with your `student-mat.csv` file and fill in the exact output values from Section 5 (**Summary & Key Conclusions**).

| Metric | Value |
| :--- | :--- |
| Cleaned dataset shape | `_rows × cols_` |
| Missing values (after cleaning) | `_value_` |
| Duplicate rows removed | `_value_` |
| Average final grade (`G3`) | `_x.xx / 20_` |
| Median final grade (`G3`) | `_x.xx / 20_` |
| Students scoring `> 15` (`G3 > 15`) | `_count (x.xx%)_` |
| Study time vs. `G3` (Pearson `r`) | `_r (interpretation)_` |
| Study time vs. `G3` (Spearman `ρ`) | `_rho_` |
| Higher-performing gender (avg `G3`) | `_Gender (x.xx vs y.yy)_` |

---

## Visual Previews

Add these image embeds after running the notebook and committing the generated PNG files:

![Distribution of Final Grades](hist_final_grades.png)
![Study Time vs Final Grade](scatter_studytime_vs_g3.png)
![Average Final Grade by Gender](bar_gender_avg_g3.png)
![Correlation Heatmap](heatmap_correlations.png)

---

## How to Run

### Option 1: Local (Jupyter / VS Code)
1. Clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Install dependencies (Python 3.11+ recommended; `scipy` is optional for p-values and Welch's t-test):
   ```bash
   pip install numpy pandas matplotlib seaborn scipy jupyter
   ```
3. Place `student-mat.csv` in the project root directory.
4. Open and run `student_analysis.ipynb`:
   ```bash
   jupyter notebook student_analysis.ipynb
   ```
   Choose **Kernel → Restart & Run All** to execute all cells and generate the cleaned CSV and PNG charts.

### Option 2: Google Colab
1. Open [Google Colab](https://colab.research.google.com/) and upload `student_analysis.ipynb`.
2. In the left **Files** sidebar, upload `student-mat.csv`.
3. Select **Runtime → Run all**.

---

## Skills & Tools Used

* **Python (3.11)**, **Jupyter Notebook** / **Google Colab**
* **Pandas** — Data loading, cleaning, grouping, and aggregation
* **NumPy** — Numerical and statistical calculations
* **Matplotlib & Seaborn** — Data visualization and styling
* **SciPy** *(optional)* — Correlation p-values and Welch's t-test

---

## Resources Referenced

* Pandas Crash Course — Corey Schafer
* Data Science Crash Course — freeCodeCamp
* Official Documentation: Pandas, Matplotlib, and Seaborn
* Practice platforms: Kaggle, Google Colab

---

## Author & Internship Info

* **Author:** `<Your Name>` (`@<your-username>`)
* **Organization:** Maincrafts Technology (`www.maincrafts.com` · `hr@maincrafts.com`)
* **Track:** Data Science / Analysis with Python Internship — Task 1
