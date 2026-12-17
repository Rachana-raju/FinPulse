# FinPulse — Daily Expense Tracker & Budget Analyzer

**Live Demo:** [https://rachana-raju.github.io/FinPulse/](https://rachana-raju.github.io/FinPulse/)

FinPulse is a daily expense tracking and monthly budget limit analyzer built as a single-file web application. It separates spending across categories such as **Food & Dining**, **Travel & Commute**, **Fuel**, **Things & Shopping**, **Bills & Utilities**, **Health & Personal Care**, **Entertainment**, and **Other**, while alerting you when category or overall monthly limits are approached or exceeded.

---

## Key Features

- **Category-Wise Expense Tracking:** Log daily expenses with amount, date, category, payment method (`UPI`, `Cash`, `Credit Card`, `Debit Card`, `Bank Transfer`), and optional merchant/note details.
- **Monthly Budget Limits & Real-Time Warnings:**
  - Set an overall monthly spending limit and individual monthly limits per category.
  - Get real-time alerts when spending reaches your configured warning threshold (default `80%`) or exceeds `100%`—with dedicated focus on **Food & Dining** limits.
  - View **Month-End Pace Projections** and **Daily Safe Allowance** to see if current spending habits will stay within budget.
- **Exact Minor-Unit Arithmetic:** All monetary values are parsed and computed in integer minor units (paise/cents) to avoid floating-point rounding drift, backed by a **Reconciliation Audit** table in the analytics view.
- **Interactive Charts & Ledger Filters:**
  - Visualize category breakdown (donut chart), budget limit vs. actual spend (bar chart), and daily spending trends (line chart).
  - Search, filter by category or payment method, sort, edit, or delete transactions in the ledger.
- **Cloud Sync & Backup/Restore:**
  - Syncs expenses, custom categories, budget limits, and preferences when connected to Firebase (or falls back to local session storage).
  - Export records to **CSV** or **JSON**, import **JSON** backups, load optional sample data to preview alerts and charts, or clear expenses to start fresh.
- **Currency & Display Options:** Switch display currency (`INR`, `USD`, `EUR`, `GBP`), adjust the warning threshold slider (`50%`–`99%`), browse by month or `All Time`, and toggle light/dark mode.

---

## Usage Guide

1. **Open the App:** Visit [https://rachana-raju.github.io/FinPulse/](https://rachana-raju.github.io/FinPulse/).
2. **Add Expenses:** In **Overview & Add**, enter the amount, date, category, payment method, and optional note, then click **+ Record Expense**. *(If starting with no expenses, you can click **Try with Sample Data** to explore the charts and limit alerts.)*
3. **Configure Budgets & Alerts:** Open **Budgets & Alerts** to update your overall monthly limit, edit category caps, add custom categories, and check month-end pace projections.
4. **Inspect Analytics & Ledger:** Use **Transactions** to search, edit, or remove entries, and **Analytics & Insights** to review charts and category-to-overall reconciliation.
5. **Back Up Your Data:** In **Settings & Backup**, switch currencies, tune the warning threshold, or export **CSV** / **JSON** backups.

---

## Project Structure

- `expense_tracker.html` (or `index.html` on GitHub Pages): Self-contained application containing the markup, styling (Tailwind CSS), UI logic, Chart.js visualizations, and Firebase persistence integration.

---

## Deployment

Hosted on **GitHub Pages** at `https://rachana-raju.github.io/FinPulse/`. Any updates pushed to the configured GitHub Pages branch/source will automatically update the live site.
