# FinanceTracker V9

A responsive, browser-based personal finance tracker with a dark dashboard and local-first data storage.

## Features
- Record, edit, search, filter and delete income and expense transactions
- Balance, income, expenses and savings-rate summary
- Expense category breakdown
- Monthly category budgets
- CSV transaction export and JSON backup/restore
- Currency display options: USD, PKR, EUR, GBP, AED, INR, CAD and AUD
- Dark/light theme
- Progressive Web App manifest and basic offline cache

## Run locally
Open `index.html` in a modern browser, or serve this folder using any static web server. For installation/offline service-worker support, serve it over HTTPS or localhost.

## Deploy
Upload the complete folder to a static host such as GitHub Pages. Keep all filenames and relative paths unchanged.

## Important limitations
This is a client-side demonstration and personal tracking tool. Data is stored in the current browser using localStorage. There are no accounts, server database, cloud backups or cross-device sync. Clearing browser/site data may erase records, so export JSON backups regularly. Currency selection changes display formatting only; it does not convert exchange rates. Do not enter bank passwords, card numbers or other sensitive credentials. This is not banking, accounting, tax or investment software.

## QA portfolio note
The app has syntax-checked JavaScript and valid JSON configuration. Perform manual functional, responsive, accessibility and browser compatibility testing before treating it as production software.
