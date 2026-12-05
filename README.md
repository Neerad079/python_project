# 💸 Personal Expense Analyzer

A beginner-friendly Python project that helps users understand their spending habits by analyzing monthly expenses, comparing spending against budgets, and generating professional data visualizations.

Built with **Pandas**, **NumPy** and **Matplotlib**: a terminal menu for analysis plus a dark-themed HTML dashboard served on localhost.

![Monthly spending trend](visualizations/2_monthly_line_chart.png)

---

## 📋 Table of Contents

- [Features](#-features)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Installation & Setup](#-installation--setup)
- [How to Run](#-how-to-run)
- [Usage Guide](#-usage-guide)
- [Libraries Used](#-libraries-used)
- [Sample Output](#-sample-output)
- [Visualizations](#-visualizations)

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| **Expense Summary** | View total expenditure, average per transaction, highest/lowest expenses, and category-wise & month-wise totals |
| **Category Analysis** | Detailed breakdown with statistics (total, avg, min, max, percentiles) for each category |
| **Monthly Trends** | Track spending changes over time with percentage change calculations |
| **Budget Analysis** | Compare actual spending vs. configured budgets with utilization percentages |
| **Visualizations** | Four professional charts — bar, line, pie, and budget comparison |
| **Data Validation** | Automatic handling of missing values, invalid dates, and bad amounts |
| **INR Formatting** | All monetary values displayed in Indian Rupee format (₹) |

---

## 📁 Project Structure

```
Personal-Expense-Analyzer/
│
├── main.py               # Main application — menu, analysis, and charts
├── dashboard.py          # HTML dashboard generator (opens in browser)
├── expense_data.csv      # Sample expense records (6 months of data)
├── requirements.txt      # Python dependencies (NumPy, Pandas, Matplotlib)
├── README.md             # Project documentation (this file)
├── dashboard.html        # Auto-generated dashboard (open in browser)
└── visualizations/       # Auto-created folder for saved chart images
    ├── 1_category_bar_chart.png
    ├── 2_monthly_line_chart.png
    ├── 3_expense_pie_chart.png
    └── 4_budget_vs_actual.png
```

---

## 🛠 Prerequisites

- **Python 3.7** or higher
- **pip** (Python package manager)

---

## 📦 Installation & Setup

1. **Clone or download** this project to your local machine.

2. **Open a terminal** and navigate to the project folder:
   ```bash
   cd Personal-Expense-Analyzer
   ```

3. **Install the required libraries:**
   ```bash
   pip install -r requirements.txt
   ```
   This installs NumPy, Pandas, and Matplotlib — no other libraries are needed.

---

## ▶ How to Run

```bash
python main.py
```

The program will:
1. Load and validate `expense_data.csv`
2. Display an interactive menu
3. Let you explore summaries, trends, budgets, and charts

---

## 📖 Usage Guide

When you run the program, you'll see a menu:

```
  ┌─────────────────────────────────────┐
  │          MAIN MENU                  │
  ├─────────────────────────────────────┤
  │  1. View Expense Summary            │
  │  2. View Category-wise Analysis     │
  │  3. View Monthly Spending Trends    │
  │  4. Analyze Budget Usage            │
  │  5. Generate All Visualizations     │
  │  6. Exit                            │
  └─────────────────────────────────────┘
```

- **Option 1:** Shows total spending, averages, highest/lowest transactions, category totals, and monthly totals.
- **Option 2:** Provides per-category statistics including percentiles.
- **Option 3:** Shows month-over-month spending changes with percentage differences.
- **Option 4:** Compares your actual spending against the configured budgets.
- **Option 5:** Generates and saves all four charts to the `visualizations/` folder.
- **Option 6:** Exits the program.

### Web Dashboard (Localhost Link)

To open the interactive browser dashboard, run:
```bash
python dashboard.py
```
This generates the dashboard and starts a local web server, opening:
```
👉 http://localhost:8050/
```
You can also directly click the link printed in the terminal or copy-paste it into any web browser. Press `Ctrl+C` to stop the server when done.

### Customizing Budgets

Open `main.py` and edit the configuration section at the top:

```python
MONTHLY_BUDGET = 35000

CATEGORY_BUDGETS = {
    "Food": 8000,
    "Transport": 3000,
    "Shopping": 5000,
    "Education": 4000,
    "Entertainment": 3000,
    "Utilities": 4000,
    "Rent": 12000,
}
```

### Using Your Own Data

Replace `expense_data.csv` with your own file. Keep the same format:

```csv
Date,Category,Description,Amount
2026-01-03,Food,Grocery shopping,2450
```

---

## 📚 Libraries Used

### NumPy (Numerical Python)
- **Purpose:** Efficient numerical computations and statistical analysis.
- **Usage in project:**
  - `np.sum()`, `np.mean()`, `np.median()`, `np.std()` — for expense statistics
  - `np.min()`, `np.max()` — finding extreme values
  - `np.percentile()` — calculating 25th and 75th percentiles per category
  - `np.arange()` — generating evenly spaced values for bar chart positioning
  - NumPy arrays used internally for vectorized calculations

### Pandas (Python Data Analysis Library)
- **Purpose:** Loading, cleaning, filtering, grouping, and summarizing structured data.
- **Usage in project:**
  - `pd.read_csv()` — reading expense data from CSV
  - `pd.to_datetime()` — converting and validating date strings
  - `pd.to_numeric()` — validating and converting amounts
  - `df.dropna()` — handling missing values
  - `df.groupby()` — category-wise and month-wise aggregations
  - `df.sort_values()` — ordering data chronologically
  - `dt.to_period()`, `dt.strftime()` — extracting month information

### Matplotlib (Plotting Library)
- **Purpose:** Creating professional, publication-quality charts.
- **Usage in project:**
  - Horizontal bar chart for category-wise expenses
  - Line chart with area fill for monthly spending trends
  - Pie chart with percentage labels for expense distribution
  - Grouped bar chart for budget vs. actual comparison
  - Custom dark theme, INR formatting, annotations, and legends

---

## 📊 Sample Output

### Expense Summary (Option 1)
```
=================================================================
              📊  EXPENSE SUMMARY REPORT
=================================================================

  Total Expenditure          : ₹1,87,649.00
  Number of Transactions     : 90
  Average per Transaction    : ₹2,085.00
  Median Expense             : ₹1,100.00
  Standard Deviation         : ₹2,386.10

  💰 Highest Expense         : ₹12,000.00
     → Monthly house rent (Rent)
  💸 Lowest Expense          : ₹119.00
     → Spotify subscription (Entertainment)

-----------------------------------------------------------------
  Category-wise Total Expenditure
-----------------------------------------------------------------
    Rent              ₹72,000.00   (38.4%)
    Food              ₹44,370.00   (23.6%)
    Shopping          ₹21,000.00   (11.2%)
    ...
=================================================================
```

---

## 📈 Visualizations

The program generates four professional charts with a dark theme:

| Chart | Description |
|-------|-------------|
| **Category Bar Chart** | Horizontal bars comparing total spending across categories |
| **Monthly Line Chart** | Line plot showing spending trends over 6 months with average line |
| **Expense Pie Chart** | Proportional breakdown of spending by category |
| **Budget vs. Actual** | Side-by-side comparison of budget limits and actual spending |

Charts are automatically saved to the `visualizations/` folder as PNG images.

---

## 📄 License

This project is created for educational purposes. Free to use and modify.
