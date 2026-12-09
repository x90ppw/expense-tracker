# Expense Tracker

A single-file, zero-dependency expense tracker that runs entirely in your browser. Add income and expenses, see your balance at a glance, break spending down by category, and filter or delete transactions. All data is stored in `localStorage` — nothing leaves your device.

## Features

- Add income / expense transactions with description, amount, category, and date
- Live totals: income, expenses, and balance
- Spending breakdown by category with bar chart
- Filter by income / expenses, delete individual entries, or clear all
- No build step, no dependencies, no server

## Usage

Open `index.html` in any modern browser — or serve it statically:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Data

Transactions are saved under the `expense-tracker-v1` key in `localStorage`. Clearing browser data removes them; there is no cloud sync by design.
