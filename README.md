# AccountantAbility Buddy

> budget · track · survive · [ijneb.dev](https://ijneb.dev)

A personal finance tracker built for people with too many income streams, too many side projects, and not enough time to open a spreadsheet. Single HTML file. No server. No subscription. No bullshit.

---

## What is this?

A mobile-first budgeting tool that lives entirely in your browser. Your data stays in `localStorage`. The AI uses your own Anthropic API key and talks directly to their servers — nothing routes through here.

It knows about your salary, your freelance work, your side projects, and your questionable recurring charges. It will tell you exactly what the numbers mean. It will not be gentle about it.

---

## Features

| Section | What it does |
|---|---|
| **Overview** | Income / expenses / net / savings rate. 6-month trend. Recurring detection. Goals snapshot. |
| **Transactions** | Full history. Filter by type, category, source, tag. Add or delete. |
| **Budgets** | Per-category spend vs limit. Over-budget alerts. Conservative mode (+10% buffer). |
| **Goals** | Circular progress trackers. Monthly contribution estimates. Time-to-target. |
| **Reports** | Spend by category (bar). Income mix (donut). Net flow trend. ATO tax estimator with bracket visualiser. Recurring audit. |
| **CSV Import** | Drag & drop. Supports CommBank, ANZ, Westpac, Up Bank, NAB. Auto-maps columns. Dedup on re-import. |
| **AI Buddy** | Floating assistant with full financial context. Scope-aware (month / all time / ijneb / podcast / freelance). Powered by `claude-haiku-4-5`. |

---

## Setup

```bash
# Option 1: just open it
open index.html

# Option 2: deploy to GitHub Pages
# Push to a repo → Settings → Pages → Deploy from branch: main

# Option 3: instant deploy
# Drag the folder to app.netlify.com/drop
```

To enable the AI: **More → Settings → enter your Anthropic API key** (`sk-ant-...`).  
Cost: ~$0.001 per conversation. Set a spend cap at [console.anthropic.com](https://console.anthropic.com).

---

## Architecture

```
index.html          ← entire app. one file.
├── CSS             ← ijneb.dev design system (JetBrains Mono + Syne, cyan/green/orange on near-black)
├── HTML            ← shell + persistent overlays (buddy panel, drawer, sheets)
└── JS
    ├── State       ← localStorage with sample data fallback
    ├── Views       ← dashboard, transactions, budgets, goals, reports, import, settings
    ├── Charts      ← Chart.js (CDN)
    ├── Tax calc    ← ATO FY2025 brackets + LITO + Medicare levy
    ├── CSV parser  ← multi-bank format detection, column mapping, dedup
    └── AI Buddy    ← direct Anthropic API call, scope-filtered context injection
```

No build step. No framework. No dependencies beyond Chart.js and Google Fonts (both CDN).

---

## Data & Privacy

- All data lives in your browser's `localStorage` under key `buddy_v3`
- Nothing is sent anywhere except: AI queries go directly to `api.anthropic.com` using your key
- Export anytime: **More → Export JSON**
- Nuke anytime: **More → Clear all data**

---

## Roadmap

| Status | Thing |
|---|---|
| ✅ Live | Core budgeting (overview, transactions, budgets, goals, reports) |
| ✅ Live | CSV import with multi-bank support |
| ✅ Live | AI Buddy with scope filtering |
| ✅ Live | ATO tax estimator + bracket visualiser |
| 🔨 Building | Multi-month import reconciliation |
| 🔨 Building | Recurring charge management (edit/cancel workflows) |
| ⏭ Next | Budget editing UI (currently hardcoded limits) |
| ⏭ Next | Custom categories |
| 📋 Planned | ijneb.dev sub-site deployment |
| 📋 Planned | PWA offline mode + service worker |

---

## Part of ijneb.dev

Built by [Benji Zorella](https://ijneb.dev) — Product Owner, security nerd, AIthropologist, unreasonable number of side projects.

Brought to life with 🧠 and ❤️ by [Claude](https://anthropic.com).

> "Sleep is optional. Curiosity is not."

---

MIT licensed. Fork it. Break it. Send PRs.
