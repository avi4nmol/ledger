# LEDGER

*Know where every rupee goes.* A local-first personal accounting and budgeting app. Single user, no account, no server: all data lives in your browser's IndexedDB.

## Run
```bash
npm install
npm run dev      # development
npm run build    # type-check + production build
```

## What works in v0.1
- Dashboard: balance, income, expenses, net savings, savings rate, income-vs-expenses chart, spending by category, date-range filter
- Transactions: add / edit / delete, search, filter by type and category, sort, pagination, CSV export
- Budgets: monthly per-category limits with spent / remaining / % used and warning colours
- Accounting: amounts stored as integer paise; every transaction posts a balanced double-entry journal (`src/lib/ledger.ts`) and the dashboard shows a trial-balance check
- Demo dataset (Jul–Dec 2026, fixed values) via "Load demo"

## Not yet built
Analytics page, savings goals, recurring transactions, formal reports, CSV import, backup/restore, custom date range, multi-currency, tests.

## Structure
`src/lib` accounting, money, storage, demo data · `src/types.ts` models · `src/App.tsx` pages and UI

## Data and limitations
Clearing browser data deletes your records, and there is no sync between devices. No bank connections, AI features or authentication exist.
