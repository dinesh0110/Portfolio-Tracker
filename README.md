# Portfolio Tracker

A Python-based portfolio tracking application that reads stock holdings or transaction history from a CSV/JSON file, fetches live market prices using Yahoo Finance, calculates portfolio performance metrics, and generates a professional console report.

---

# Project Objective

The goal of this project is to build an efficient and reliable portfolio tracker that can:

* Parse portfolio data from CSV or JSON files.
* Fetch current stock prices from a free market data source.
* Calculate portfolio metrics such as current value, profit & loss (P&L), percentage return, and portfolio allocation.
* Display the results in a clean tabular format.
* Handle invalid inputs and API failures gracefully.
* Improve performance by using concurrent API requests.

---

# 🧠 Approach to Solving the Task

## Step 1: Understand the Input Data

The provided sample file contains stock transaction records with fields such as:

* Symbol (Ticker)
* Trade Type (Buy/Sell)
* Quantity
* Price
* Trade Date

Instead of assuming that the file already contains current holdings, the script first reconstructs the active portfolio by processing all buy and sell transactions.

## Step 2: Data Ingestion

The program accepts either:

* CSV files (`.csv`)
* JSON files (`.json`)

The data is loaded into a Pandas DataFrame for efficient in-memory processing.

## Step 3: Build Current Holdings

For every transaction:

* Buy orders increase the quantity and invested amount.
* Sell orders reduce the current quantity.
* A weighted average buy price is maintained.

The output of this stage is a compact holdings structure containing:

* Ticker
* Current Quantity
* Average Buy Price

## Step 4: Fetch Live Prices

The script extracts all unique tickers and fetches their latest market prices using the `yfinance` library.

To improve speed, multiple API requests are executed concurrently using Python's `ThreadPoolExecutor`.

Error handling is implemented to manage:

* Missing tickers.
* Network issues.
* Yahoo Finance temporary failures.
* Empty API responses.

## Step 5: Portfolio Calculations

For each holding, the following metrics are computed:

### Current Value

```
Current Value = Quantity × Current Market Price
```

### Absolute Profit & Loss

```
P&L = Current Value − (Quantity × Average Buy Price)
```

### Percentage Profit & Loss

```
P&L % = ((Current Price − Buy Price) / Buy Price) × 100
```

### Portfolio Allocation

```
Allocation % = (Current Value / Total Portfolio Value) × 100
```

Currency values are rounded to two decimal places, while percentage values are rounded to four decimal places.

## Step 6: Generate Report

The final results are presented as a professional console table using the `tabulate` package, displaying:

* Ticker
* Quantity
* Average Buy Price
* Current Price
* Current Value
* Absolute P&L
* Percentage P&L
* Portfolio Allocation %

A summary line displays the total portfolio value.

---

# 🤖 Prompt Used to Design the Solution

The implementation was designed using the following engineering-oriented prompt:

> "Act as a senior financial software engineer. I need you to design and implement a portfolio tracking script with the following strict requirements:
Input:

A sample portfolio file (CSV or JSON format) containing:(sample file attached)

    ticker
    quantity 
    buy_price 
    buy_date 

Core Functionality:

    Data Ingestion: Parse the portfolio file (CSV or JSON) into a structured data structure.
    Price Fetching: For each unique ticker, fetch the current market price using a free API/library (e.g., yfinance, or similar). Handle API rate limits and network errors gracefully.
    Calculations: For each holding, compute:
        Current value = quantity × current_price
        Absolute P&L = current_value - (quantity × buy_price)
        Percentage P&L = (current_price - buy_price) / buy_price × 100
        Allocation % = (current_value / total_portfolio_value) × 100
    Output: Generate a clear, professional report. Choose ONE output format from these options:
        Console table (using tabulate or prettytable)
        CSV file export
        Simple HTML web page (inline CSS, no external dependencies)

Constraints & Preferences:

    Accuracy: Use Decimal or float with proper rounding (2 decimal places for currency, 4 for percentages).
    Performance: Optimize for time complexity (O(n) for calculations) and space complexity (process data in memory efficiently).
    Error Handling: Handle missing tickers, API failures, and malformed input gracefully with clear error messages.
    Concurrency: If managing multiple API calls, use async/await or threading to reduce total fetch time.

Deliverable:

Provide:

    Comparison of at least 3 approaches (e.g., yfinance or any one) with pros/cons for each.
    Your recommended best approach with justification based on accuracy, speed, and ease of use.
    Complete, runnable Python code implementing the recommended approach, including:
        Requirements.txt or pip install instructions
        Clear comments explaining each section
        Example usage with a sample portfolio

suggest me best optimizations approach


---

# 🏗️ System Architecture

```text
+-----------------------+
| Portfolio CSV / JSON  |
+-----------+-----------+
            |
            v
+-----------------------+
| Data Ingestion Layer  |
| (Pandas Parser)       |
+-----------+-----------+
            |
            v
+-----------------------+
| Holdings Aggregation  |
| (Buy/Sell Processing) |
+-----------+-----------+
            |
            v
+-----------------------+
| Concurrent Price      |
| Fetcher (yfinance)    |
+-----------+-----------+
            |
            v
+-----------------------+
| Portfolio Calculator  |
| - Current Value       |
| - P&L                 |
| - Allocation          |
+-----------+-----------+
            |
            v
+-----------------------+
| Console Report        |
| (tabulate)            |
+-----------------------+
```

---

# ⚙️ How the Code Works

## 1. Load Portfolio

The program reads the input file and validates its format.

## 2. Aggregate Holdings

Transaction history is converted into active holdings by calculating net quantities and average purchase prices.

## 3. Fetch Market Prices

Current stock prices are downloaded from Yahoo Finance using concurrent threads to reduce waiting time.

## 4. Perform Calculations

The script computes:

* Current value.
* Absolute profit/loss.
* Percentage return.
* Allocation percentage.

## 5. Generate Output

The final report is displayed as a formatted console table with a total portfolio summary.

---

# 📊 Expected Output
Output:

```text
=================================================================================
                         PORTFOLIO SUMMARY
=================================================================================

+-------------+-------+-----------+-----------+-----------------+------------+---------+----------------+
| Ticker      |   Qty |   Avg Buy |   Current |   Current Value |        P&L |   P&L % |   Allocation % |
+=============+=======+===========+===========+=================+============+=========+================+
| APARINDS.NS |  7.00 |  22714.29 |  15221.00 |       106547.00 |  -52453.00 |  -32.99 |          44.29 |
+-------------+-------+-----------+-----------+-----------------+------------+---------+----------------+
| MEDANTA.NS  | 30.00 |   2000.00 |   1235.10 |        37053.00 |  -22947.00 |  -38.24 |          15.40 |
+-------------+-------+-----------+-----------+-----------------+------------+---------+----------------+
| RELIANCE.NS | 75.00 |   4733.33 |   1293.00 |        96975.00 | -258025.00 |  -72.68 |          40.31 |
+-------------+-------+-----------+-----------+-----------------+------------+---------+----------------+

Total Portfolio Value: ₹240,575.00


```

---

# 📦 Project Structure

```text
portfolio-tracker/
│
├── portfolio_tracker.ipynb      # Main application
├── Sample Trade file.csv             # Sample portfolio input
└── README.md                 # Project documentation
```

---

# 📥 Installation

Install dependencies:

```bash
pip install yfinance pandas tabulate
```

---

# ▶️ Running the Project

```bash
python portfolio_tracker.py
```

The script will:

1. Load the portfolio file.
2. Build current holdings.
3. Fetch live stock prices.
4. Calculate portfolio metrics.
5. Display the final report.

---

# 🛡️ Error Handling

The application gracefully handles:

* Invalid or missing input files.
* Malformed CSV or JSON formats.
* Invalid ticker symbols.
* API/network failures.
* Empty market data responses.
* Unsupported file extensions.

Meaningful error messages are displayed without crashing the application.

---

# ⚡ Performance Considerations

* File parsing: **O(n)**
* Holdings aggregation: **O(n)**
* Portfolio calculations: **O(n)**
* Memory usage: Linear with respect to the number of holdings.
* Concurrent API requests reduce overall waiting time compared to sequential fetching.

---

# 🛠️ Technologies Used

| Component         | Technology         |
| ----------------- | ------------------ |
| Language          | Python 3.x         |
| Data Processing   | Pandas             |
| Market Data API   | yfinance           |
| Concurrency       | ThreadPoolExecutor |
| Table Formatting  | tabulate           |
| Numeric Precision | Decimal            |

---

# ✅ Why This Approach Was Chosen

The combination of **Python + Pandas + yfinance + ThreadPoolExecutor + tabulate** was selected because it provides:

* No API key requirement.
* Good support for Indian stock market tickers.
* Fast concurrent data retrieval.
* Clean and maintainable code structure.
* Excellent balance between accuracy, speed, and simplicity.

This makes it well-suited for academic projects, personal finance dashboards, and small-scale production portfolio tracking systems.
