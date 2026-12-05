# ATN — Arthur Trading Network

**Invest Smart. Grow Together.**

Arthur Trading Network (ATN) is a pooled-capital investment web platform connecting African investors to global financial markets (Forex, cryptocurrencies, and stocks). Instead of fixed-interest tiers, member contributions are combined into a shared trading pool where both profits and losses are distributed strictly in proportion to each investor's ownership share.

---

## Project Structure

```text
├── index.html          # Complete responsive frontend application (Public, Investor & Admin portals)
└── README.md           # Project documentation, setup guide, and architecture overview
```

*(Note: `index.html` references `./locales/i18n.js` for optional multi-language localization support across English, Luganda, Swahili, and French.)*

---

## Core Features

### 1. Public Platform & Pooled Capital Model
- **Landing & Market Overview:** Live market ticker (`BTC/USD`, `XAU/USD`, `XAG/USD`, `EUR/USD`), platform metrics, and trust indicators.
- **Proportional Profit/Loss Model:** Transparent explanation of how capital shares (`Member Contribution ÷ Total Active Pool`) determine pro-rata profit and drawdown allocation, paired with clear market variability and risk disclosures.
- **Authentication:** Investor and Admin login/registration interface with quick workspace switching.

### 2. Investor Portal
- **Dashboard & Portfolio (`My Investments`):** Tracks initial contribution, current equity value, profit/loss, pool ownership percentage, and interactive SVG performance charts (`7D`, `30D`, `90D`, `1Y`).
- **Deposits & Withdrawals:** Dedicated submission forms for Mobile Money (`MTN MoMo`, `Airtel Money`) and `Bank Transfer` with duplicate payment-reference validation and minimum/maximum threshold enforcement.
- **Trading Performance & Reports:** Equity curve vs. pool growth visualization, win-rate breakdown, recent trade logs, and downloadable/printable period statements.
- **Transaction History & Support:** Searchable and filterable ledger history plus an integrated support ticket creation and tracking desk.

### 3. Administrative Console
- **Admin Dashboard:** Platform-wide KPIs, balance vs. profit growth charts, recent activity feed, and ticket overview.
- **Deposit & Withdrawal Management:** Queue verification, receipt inspection, approval/rejection workflows, and separate payout confirmation events.
- **Investor Management:** Searchable investor directory, profile inspector, status management, and share adjustments.
- **Simulated Ledger & API Bridge:** Built-in `localStorage` state persistence for standalone offline usage, plus an automatic `/api/health` bridge that connects to a Node.js/Express + PostgreSQL backend when hosted with an API server.

---

## Quick Start

1. **Standalone / Static Hosting (GitHub Pages, Netlify, or Local Browser):**
   - Open `index.html` directly in any modern web browser, or serve the folder with any static HTTP server:
     ```bash
     npx serve .
     ```
   - All interactions persist locally in your browser via `localStorage` (`ATN_CONNECTED_PROTOTYPE_STATE_V1`).

2. **Full-Stack Mode (Optional Backend Integration):**
   - When served behind a Node.js/Express backend exposing `/api/health`, `/api/auth/login`, `/api/investor/portfolio`, `/api/deposits`, and `/api/withdrawals`, the frontend automatically switches from local simulation to live PostgreSQL API calls.

---

## Risk & Transparency Notice

ATN does **not** offer fixed or guaranteed returns. Financial markets fluctuate continuously, and outcomes depend on live market conditions and trading strategies executed—meaning member balances can rise or fall proportionally with the master trading pool.
