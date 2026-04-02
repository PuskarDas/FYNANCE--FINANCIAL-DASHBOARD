# Fynance — Finance Dashboard

A clean, interactive finance dashboard built with vanilla HTML/CSS/JavaScript and Chart.js.

## Live Preview
Open `index.html` in any modern browser — no build step required.

## Features

### Dashboard Overview
- **4 summary cards** — Total Balance, Income, Expenses, Transaction count
- **Balance Trend chart** — Line chart showing net balance over last 6 months
- **Spending Breakdown** — Doughnut chart by category
- **Monthly Income vs Expenses** — Side-by-side bar chart
- **Category Spend Distribution** — Animated horizontal bar breakdown

### Transactions
- Full filterable/sortable transaction table
- Filter by type (income/expense), category, and free-text search
- Sort by date (newest/oldest) or amount (highest/lowest)

### Role-Based UI
Switch between **Viewer** and **Admin** using the sidebar dropdown:
- **Viewer** — Read-only; no add/delete options visible
- **Admin** — "Add Transaction" button appears; Delete buttons shown per row

### Insights
- Top spending category
- Savings rate (%)
- Average expense transaction size
- Month-over-Month expense change (Mar → Apr)
- MoM expense bar chart with current month highlighted
- Income sources doughnut chart

### Extra Touches
- **Data persistence** via localStorage (survives page refresh)
- **CSV export** — one-click download of all transactions
- **Dark theme** throughout
- **Responsive** — collapses sidebar on mobile/tablet
- **Toast notifications** for user actions
- Graceful empty state when filters return no results

## Tech Stack
- Plain HTML5, CSS3, vanilla JavaScript (no framework)
- [Chart.js 4.4](https://www.chartjs.org/) for all visualisations
- Google Fonts — DM Serif Display + DM Sans
- No npm, no build tools

## Running Locally
```bash
# Just open the file — no server needed
open index.html
# or
python -m http.server 3000
```

## Project Structure
```
finance-dashboard/
├── index.html   # All UI, styles, and logic in one file
└── README.md
```

## Design Decisions
- Single-file approach keeps it zero-dependency and instantly runnable
- Role simulation is frontend-only as specified (no auth backend)
- localStorage used for persistence so state survives refreshes
- Chart.js chosen for its clean API and responsive canvas handling
- Currency formatted in Indian locale (en-IN, Rs) to match target market