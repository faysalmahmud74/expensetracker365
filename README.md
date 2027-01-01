<div align="center">

<img src="assets/logo.png" alt="Expense Tracker 365" width="260" />

# Expense Tracker 365

**Track. Budget. Sync. — your money, beautifully.**

[![Latest Release](https://img.shields.io/github/v/release/faysalmahmud74/expensetracker365?label=Release&color=5b55e0&style=for-the-badge)](https://github.com/faysalmahmud74/expensetracker365/releases/latest)
[![Web App](https://img.shields.io/badge/Web%20App-exp365.vercel.app-0b1220?style=for-the-badge&logo=vercel&logoColor=white)](https://exp365.vercel.app)
[![License](https://img.shields.io/badge/License-MIT-16a34a?style=for-the-badge)](LICENSE)

*Offline-first expense tracker with budgets, savings goals, recurring transactions and automatic cloud backup — on the **web**, as a **PWA**, and on **Android**. In English &amp; বাংলা, light &amp; dark.*

[🌐 Open the Web App](https://exp365.vercel.app) · [📱 Download APK](https://github.com/faysalmahmud74/expensetracker365/releases/latest) · [💻 Source Code](https://github.com/faysalmahmud74/expense-tracker) · [🖥️ Landing Page](https://faysalmahmud74.github.io/expensetracker365/)

</div>

---

## 📸 Screenshots — v2.0.0

| Dashboard · Light | Dashboard · Dark | Login &amp; Cloud Sync |
|:---:|:---:|:---:|
| <img src="assets/dashboard-light.png" width="280" /> | <img src="assets/dashboard-dark.png" width="280" /> | <img src="assets/login.png" width="280" /> |

| Android · Phone | Android · Dark | Android · বাংলা | Android · Wallet |
|:---:|:---:|:---:|:---:|
| <img src="assets/dashboard-mobile.png" width="180" /> | <img src="assets/dashboard-mobile-dark.png" width="180" /> | <img src="assets/dashboard-bn-mobile.png" width="180" /> | <img src="assets/accounts-mobile.png" width="180" /> |

## ✨ Features

| | | |
|---|---|---|
| 💰 **Income & expenses** — suggestion chips, category icons, undo-delete | 🎯 **Budgets** — monthly limits, progress bars, 80%/100% overspend alerts | 🏆 **Savings goals** — targets, deadlines, quick contributions |
| 🔁 **Recurring rules** — auto-posted salary/rent/bills + Android reminders | 📊 **Trendy charts** — gradient areas, donuts, MoM insights, savings rate | ☁️ **Cloud sync** — Google/email sign-in, automatic cross-device backup |
| 📴 **Offline-first** — everything works with zero internet; changes queue &amp; sync later | 🔒 **App lock** — PIN + fingerprint/face unlock | 🌐 **One codebase** — web, installable PWA, and Android APK |
| 🇧🇩 **English &amp; বাংলা** — Bengali digits &amp; dates, currency of your choice | 📄 **Export** — CSV, Bengali PDF, JSON backup with merge/replace restore | 🧮 **Floating calculator** — premium dark keypad, physical keyboard support |
| 💳 **Accounts** — banks &amp; credit/debit cards, balance tracking | 🪪 **Real card UI** — Visa/Mastercard/Amex designs, EMV chip, only the last 4 digits ever stored | 🎠 **Card carousel** — fanned bundle opens a floating swipe carousel with per-card details |

## 🚀 Installation

**Option A — Android APK**
1. Download `Expense-Tracker-365-v2.2.3.apk` from the [Releases page](https://github.com/faysalmahmud74/expensetracker365/releases/latest)
2. Allow *"install from unknown sources"* for your file manager
3. Tap the APK → install → done

**Option B — Web app (no install)**
Open **[exp365.vercel.app](https://exp365.vercel.app)** on any device. Sign in with email or Google to sync across phone and laptop.

**Option C — PWA**
On the web app, use your browser's *"Install app"* option for a full-screen, offline-capable install.

## 🆕 What's new in v2.2.4

- **Updater fix** — reliable in-app APK download, and if anything ever fails the app opens the download page in your browser so you're never stuck

<details>
<summary>📜 What was new in v2.2.3</summary>

- **The updater is live** — from this version on, the app detects new GitHub releases and updates itself: popup → download → install, no browser needed

</details>

<details>
<summary>📜 What was new in v2.2.2</summary>

- **In-app updates** — the app checks GitHub once a day and pops up an update card with release notes; download and install the new APK without leaving the app (Settings → About also has a manual "Check for updates")
- **Delete all data** — a Danger Zone in Settings wipes every transaction, account, budget, goal and setting from the device *and* the cloud, so a sync can never bring old data back
- **New toast notifications** — compact, theme-aware pills at the bottom of the screen with colored icons
- Full English &amp; বাংলা for every new screen

</details>

<details>
<summary>📜 What was new in v2.2.1</summary>

- **Compact desktop wallet** — banks and summary on the left, your cards on the right (mobile unchanged)
- **Fresh screenshots** — full name on cards, Mastercard on top, dark-mode dashboard in the mobile gallery

</details>

<details>
<summary>📜 What was new in v2.2.0</summary>

- **Smart categories** — type a title like "bike fuel" and the app suggests the right category from your history; a move-transactions tool merges categories without losing history
- **Dashboard wallet snapshot** — bank &amp; debit balances and credit card dues with a smart insight line (after-dues amount, shortfall warning, largest due)
- **Card drawer on the dashboard** — your fanned cards open the same floating swipe carousel as the Accounts tab; banks show as full-width cards
- **Month-over-month trend** — see how this month's net compares to last month's right on the hero
- Full mobile UI audit &amp; polish, complete English &amp; বাংলা

</details>

<details>
<summary>📜 What was new in v2.1.0</summary>

- **Accounts (Wallet) tab** — add banks and credit/debit cards, track every balance in one place
- **Realistic card UI** — Visa / Mastercard / Amex designs with EMV chip and contactless mark; only the last 4 digits are ever stored, shown as `XXXX XXXX XXXX 1365`
- **Card bundle &amp; carousel** — multiple cards fan into a bundle; tap to open a floating swipe carousel with per-card details
- **Total balance hero** — banks + debit cards − credit card dues, with a live breakdown
- Accounts sync to the cloud and are included in JSON backups · new User Guide section · full English &amp; বাংলা

</details>

<details>
<summary>📜 What was new in v2.0.4</summary>

- Chart page: **Top Incomes &amp; Top Expenses** — the top 5 categories of any month, ranked with share bars and percentages
- Chart cards polished to match the app's design language

</details>

<details>
<summary>📜 What was new in v2.0.3</summary>

- Monthly expense limit (total) with 80%/100% warnings — set it on the Budgets page, track it on the dashboard hero
- Reports page redesign: icon header with live count, filter toolbar with reset, modern rows, proper desktop fit

</details>

<details>
<summary>📜 What was new in v2.0.2</summary>

- Page content no longer slides under the fixed header on edge-to-edge Android phones

</details>

<details>
<summary>📜 What was new in v2.0.1</summary>

- Fullscreen edge-to-edge display on Android (header/footer respect the notch &amp; system bars)
- Google sign-in button shown but inactive with a clear note (email &amp; guest work fully)

</details>

<details>
<summary>📜 What was new in v2.0.0</summary>

- Complete redesign: deep-indigo premium UI, light/dark themes, modern hero card &amp; charts
- Cloud sync &amp; backup (Firebase) — data follows you across devices
- Budgets, savings goals, recurring transactions with reminders
- Search, insights, category management with icons &amp; colors
- App lock with PIN + biometrics, onboarding walkthrough, in-app user guide
- Full বাংলা localization with Bengali numerals
- PWA support + 57 automated tests + end-to-end test suite

</details>

<details>
<summary>📜 Older releases</summary>

**v1.1.1** — UI Enhancements &amp; Bug Fix (25 May 2025)
**v1.0.0** — Initial release

</details>

---

<div align="center">

Made with 💜 by [Faysal Mahmud](https://github.com/faysalmahmud74) · [MIT License](LICENSE)

⭐ Found it useful? **Star this repo!**

</div>
