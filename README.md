# TaxiPay Jimma — Open Payments & Offline USSD Transit Fare Platform

[![Live Demo](https://img.shields.io/badge/Live_Demo-Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://taxipay-jimma.taxipay-jimma.workers.dev)
[![USSD Simulator](https://img.shields.io/badge/Offline_USSD-*789%23_Simulator-0A7B3E?style=for-the-badge)](https://taxipay-jimma.taxipay-jimma.workers.dev/ussd)
[![Tech Stack](https://img.shields.io/badge/Stack-React_19_%7C_TypeScript_%7C_Vite_%7C_Cloudflare_D1-2563EB?style=for-the-badge)](#technology-stack)

**TaxiPay Jimma** is an interoperable digital taxi and bajaj fare payment prototype built for commuters and drivers in **Jimma, Ethiopia**. Developed for the **Jimma University Students’ Career Development Club (JUSCDC)** & **Interledger Foundation Open Payments & Digital Financial Inclusion Program**, TaxiPay reduces small-change friction without holding customer custody funds—coordinating direct peer-to-peer **Wallet A (Passenger)** to **Wallet B (Driver)** settlement grants alongside a zero-data **`*789#` USSD simulator** for feature-phone accessibility.

---

## Live Deployment & Demo Access

| Endpoint | URL / Code | Purpose |
| :--- | :--- | :--- |
| **Web Application** | [https://taxipay-jimma.taxipay-jimma.workers.dev](https://taxipay-jimma.taxipay-jimma.workers.dev) | Passenger & driver web portal (QR scan, taxi code entry, driver QR sticker generator) |
| **Offline USSD Simulator** | [https://taxipay-jimma.taxipay-jimma.workers.dev/ussd](https://taxipay-jimma.taxipay-jimma.workers.dev/ussd) | Interactive `*789#` dialer menu for no-internet / feature-phone fare payments |
| **Demo Driver / Vehicle ID** | `TX-8980` (also `TX-2148`) | Pre-configured verified taxi profile for instant judge & audience testing |

---

## Key Capabilities

* **Non-Custodial Interledger / Open Payments Flow:** TaxiPay acts strictly as a payment initiation and consent layer—passenger funds move directly from **Wallet A** to **Wallet B** via explicit GNAP grant authorization, with verifiable transaction receipts.
* **Offline `*789#` USSD Simulator (`/ussd`):** Full multi-step USSD session engine allowing passengers without mobile data or smartphones to enter a taxi code (`TX-8980`), review the fare, authorize payment, and receive instant confirmation.
* **Driver Onboarding & Printable QR Stickers:** Drivers register vehicle and wallet details to generate high-contrast, scannable in-cabin QR/code stickers (`TX-8980`) for bajaj and minibus taxis.
* **Trilingual Localization (`en` / `om` / `am`):** Instant switching across **English**, **Afaan Oromoo**, and **Amharic** (with bundled Noto Sans & Noto Serif Ethiopic typography) to serve Jimma's multilingual commuter base.
* **Edge-First Serverless Architecture:** Deployed globally on **Cloudflare Workers** backed by **Cloudflare D1** relational storage for low-latency performance on mobile networks.

---

## System Architecture & Payment Lifecycle

    +-----------------------+        1. Scan QR / Enter TX-8980        +------------------------+
    |  Passenger (Wallet A) | ---------------------------------------> |   TaxiPay Jimma Edge   |
    |  Web App or *789#     | <--------------------------------------- |  (Cloudflare Worker)   |
    +-----------------------+        2. Fare & Driver Verification     +------------------------+
                |                                                                  |
                | 3. Explicit GNAP Consent Grant                                   | 4. Record Settlement
                v                                                                  v
    +-----------------------+        Direct Interledger Settlement     +------------------------+
    |  Passenger Wallet A   | =======================================> |    Driver Wallet B     |
    +-----------------------+                                          +------------------------+

1. **Discovery & Lookup:** Passenger scans the in-vehicle QR code, enters a 6-character taxi code (`TX-8980`), or dials `*789#`.
2. **Fare Review & Consent:** The system resolves the registered driver profile and displays the exact ETB fare before requesting explicit payment grant consent.
3. **Direct Settlement & Receipt:** Upon authorization, settlement executes directly from Wallet A to Wallet B and generates a timestamped digital receipt for both passenger and driver.

---

## Application Routes

| Route | Component | Description |
| :--- | :--- | :--- |
| `/` | `Landing.tsx` | Platform overview, language switcher (`EN` / `OM` / `AM`), and quick entry for passengers & drivers |
| `/pay/scan` | `Scan.tsx` | QR scanner & manual taxi code lookup (`TX-8980`) |
| `/pay/review` | `Review.tsx` | Fare breakdown and driver verification prior to authorization |
| `/pay/consent` | `Consent.tsx` | Open Payments / GNAP grant consent confirmation |
| `/pay/processing` & `/pay/result` | `Processing.tsx`, `Result.tsx` | Real-time settlement execution and downloadable payment receipt |
| `/driver/register` & `/driver/qr` | `Register.tsx`, `StickerPage.tsx` | Driver registration and printable vehicle QR sticker generator |
| `/ussd` | `UssdSimulator.tsx` | Interactive `*789#` offline mobile USSD payment simulator |
| `/system` | `DesignSystem.tsx` | UI tokens, typography, and component showcase |

---

## Repository Structure

    TaxiPay-Jimma/
    ├── src/
    │   ├── components/          # Reusable UI primitives, QR generators, stickers, and chrome
    │   ├── i18n/                # Localization dictionaries (en.ts, om.ts, am.ts)
    │   ├── lib/                 # Open Payments client, payment state machine, QR domain & tests
    │   │   └── __tests__/       # Automated unit tests (money, openPayments, paymentFlow, qr-domain)
    │   ├── pages/
    │   │   ├── driver/          # Driver home, registration, QR & printable sticker views
    │   │   ├── landing/         # Trilingual landing experience
    │   │   ├── pay/             # Scan, review, consent, processing, verify & receipt views
    │   │   ├── system/          # Design system documentation view
    │   │   └── ussd/            # Offline *789# USSD simulator
    │   ├── styles/              # Modular CSS tokens, base, layout, landing & component styles
    │   ├── main.tsx             # React application entrypoint
    │   └── worker.ts            # Cloudflare Worker edge API & D1 database handler
    ├── index.html               # HTML shell & metadata
    ├── vite.config.ts           # Vite build configuration
    ├── wrangler.json            # Cloudflare Workers & D1 binding configuration (taxipay-db)
    └── package.json             # Scripts and dependencies

---

## Technology Stack

* **Frontend:** React 19, TypeScript, Vite, Modular CSS Custom Properties, Self-Hosted Ethiopic & Latin Web Fonts
* **Backend & Edge Runtime:** Cloudflare Workers (`src/worker.ts`)
* **Database:** Cloudflare D1 (`taxipay-db`)
* **Payments Protocol:** Interledger / Open Payments (GNAP Consent & Non-Custodial Wallet-to-Wallet Grants)
* **Testing:** Vitest unit test suite covering currency math, QR validation, i18n examples, and payment state transitions

---

## Local Development & Deployment

### 1. Clone & Install
    git clone [https://github.com/MuaztAli/TaxiPay-Jimma.git](https://github.com/MuaztAli/TaxiPay-Jimma.git)
    cd TaxiPay-Jimma
    npm install

### 2. Run Locally & Test
    npm run dev
    npm test

### 3. Build & Deploy to Cloudflare Workers
    npm run build
    npx wrangler deploy

---

## Team — Group 6 (Jimma University)

Built by **Group 6** for the **JUSCDC & Interledger Foundation Open Payments & Digital Financial Inclusion Program** at Jimma University (Main Campus):

* **Muaz Tahir Aliyi** (`@MuaztAli`)
* **Salahadin Hassen**
* **Finihas Melese**
* **Misgan Melkamu**
* **Daniel Teshome**
* **Ibtisam Abdu**
* **Sagne Mieso**
* **Nebiyu Eliyas**
* **Ana Mohammed** (`@Annamoh198`)
* **Jemal Nuri**
