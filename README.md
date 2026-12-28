# NORTHMERE — Banking Simulator

**Banking, made dependable.**

NORTHMERE is a fictional banking simulator built for demonstration and learning. It is not a bank or financial services provider.

## Hosting
The static website is published with **GitHub Pages** from the `main` branch using the GitHub Actions workflow in `.github/workflows/pages.yml`.

Project site: https://jacobswevans-png.github.io/northmere-financial/

## Current features
- Responsive desktop and mobile dashboard
- Mobile bottom navigation
- Installable Progressive Web App with manifest and app icon
- Service worker for caching static demo pages
- Android and iPhone/iPad installation guide
- Fictional balance, sample transactions and savings goal
- Simulated balance additions and deductions
- Clear demo-mode and no-real-money notices

## Future banking-partner planning
A provider-neutral architecture plan is available in [docs/banking-partner-architecture.md](docs/banking-partner-architecture.md). It covers a future secured backend, partner adapter, ledger, webhooks, security controls and UK readiness gates. This is planning documentation only; no banking partner is connected and no live financial features are implemented.

## Run locally
Open `index.html` in a modern browser. GitHub Pages is static hosting and does not provide server-side API routes.

## Important
All balances and transactions are fictional and run only in the browser. This project does not accept deposits, send payments, connect to real bank accounts, or handle customer money. Do not enter real financial or personal information.

A real financial service would require appropriate UK regulatory permissions or a properly authorised partner, plus suitable legal, security, privacy, safeguarding and operational arrangements. This repository does not implement those capabilities.
