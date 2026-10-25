<h1 align="center">💰 Personal Expense Tracker</h1>

<p align="center">A small desktop app to log spending, watch your balance and keep a to-buy list — Tkinter + SQLite, fully offline.</p>

<p align="center">
  <img src="https://img.shields.io/badge/GUI-Tkinter-3776ab" alt="Tkinter">
  <img src="https://img.shields.io/badge/DB-SQLite-003b57" alt="SQLite">
  <img src="https://img.shields.io/badge/status-working-brightgreen" alt="Working">
</p>

<p align="center"><img src="https://github.com/user-attachments/assets/a5a83406-cef9-47b2-994a-e7e3f0410f67" width="760" alt="Expense Tracker"></p>

## Features

| | |
|---|---|
| 🧾 **Expenses** | Date picker, item, amount, payment mode (cash, card, Paytm…); edit and delete |
| 🏦 **Balance** | Set it once; each expense deducts automatically |
| 🛒 **To-buy list** | Add and remove planned purchases |
| 🗑️ **Reset** | Clear all data in one click |

## How it works

```mermaid
flowchart LR
    U["Tkinter form"] --> DB[("PersonalExpenseTracker.db")]
    DB --> T1["ExpenseTracker<br/>date · item · amount · mode"]
    DB --> T2["BankBalance<br/>single row"]
    DB --> T3["ToBuyList"]
```

## Run it

```bash
pip install tkcalendar
jupyter nbconvert --to script main.ipynb && python main.py   # or run the notebook cells
```

The database file is created next to the script on first run.

## Status & known issues

| Issue | Effect |
|---|---|
| App lives in a Jupyter notebook | Awkward to launch as a desktop app; convert to `main.py` |
| Single user, no password | Anyone with the file can read your spending |
| No categories, charts or monthly budget | Hard to see where money goes |
| Currency symbol (₹) is hard-coded | Not configurable |

## Roadmap

- [ ] Export to `main.py` with a launcher
- [ ] Categories, monthly budget and charts
- [ ] CSV export and import
