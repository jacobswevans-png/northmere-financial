# NORTHMERE — Banking Simulator

**Banking, made dependable.**

NORTHMERE is a fictional banking simulator built for demonstration and learning. It is not a bank or financial services provider.

## Current features
- Responsive desktop and mobile dashboard
- Mobile bottom navigation for Home, Activity, Savings, Profile and Install
- Installable Progressive Web App (PWA) with app manifest and NORTHMERE icon
- Lightweight service worker for caching demo pages for repeat/offline viewing
- Mobile installation guide for Android and iPhone/iPad
- Fictional starting balance of £5,000
- Sample transaction history
- Simulated balance additions and deductions
- Fictional savings goal
- Clear demo-mode and no-real-money notices
- Demo-only service status API at `/api/status`

## Installing the demo app

Open the deployed website and use the browser's install option, or visit `/install.html` for Android and iPhone/iPad steps. PWA installation support varies by browser and device. The service worker caches static demo pages; it does not provide secure storage or financial functionality.

## Service status API
A `GET /api/status` request returns basic deployment information:
- Service name and operational status
- Demo mode enabled
- Real-money functionality disabled
- Financial integrations disabled

The endpoint does not accept customer data, authenticate users, store records, or perform financial operations. It is not an account or payment API.

## Run locally
Open `index.html` in a modern web browser to use the front-end demo. The API route is hosted by Vercel and is not available when opening the HTML file directly.

## Important
All balances and transactions shown in the dashboard are fictional and run only in the browser. This project does not accept deposits, send payments, connect to real bank accounts, or handle customer money. Do not enter real financial or personal information.

A real financial service would require appropriate UK regulatory permissions or a properly authorised partner, plus suitable legal, security, privacy, safeguarding and operational arrangements. This repository does not implement those capabilities.

## Next steps
- Add a dedicated virtual card illustration (demo only)
- Improve navigation and accessibility
- Add optional local demo profiles without collecting real personal data
- Plan security and privacy requirements before any customer-data features
