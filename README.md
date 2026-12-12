# TaxiPay Jimma — Open Payments & Offline USSD Transit Fare Platform

[![Live Demo](https://img.shields.io/badge/Live_Demo-Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://taxipay-jimma.taxipay-jimma.workers.dev)
[![USSD Simulator](https://img.shields.io/badge/Offline_USSD-*789%23_Simulator-0A7B3E?style=for-the-badge)](https://taxipay-jimma.taxipay-jimma.workers.dev/ussd)
[![Tech Stack](https://img.shields.io/badge/Stack-React_19_%7C_TypeScript_%7C_Vite_%7C_Cloudflare_D1-2563EB?style=for-the-badge)](#technology-stack)

**TaxiPay Jimma** is an interoperable digital taxi and bajaj fare payment prototype built for commuters and drivers in **Jimma, Ethiopia**. Developed for the **Jimma University Students’ Career Development Club (JUSCDC)** & **Interledger Foundation Open Payments & Digital Financial Inclusion Program**, TaxiPay eliminates small-change friction without holding customer custody funds—coordinating direct peer-to-peer **Wallet A (Passenger)** to **Wallet B (Driver)** settlement grants alongside a zero-data **`*789#` USSD simulator** for feature-phone accessibility.

---

## Live Deployment & Demo Access

| Endpoint | URL / Code | Purpose |
| :--- | :--- | :--- |
| **Web Application** | https://taxipay-jimma.taxipay-jimma.workers.dev | Passenger & driver web portal (QR scan, taxi code entry, driver QR sticker generator) |
| **Offline USSD Simulator** | https://taxipay-jimma.taxipay-jimma.workers.dev/ussd | Interactive `*789#` dialer menu for no-internet / feature-phone fare payments |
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

```text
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
```
