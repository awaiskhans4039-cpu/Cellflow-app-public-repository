# 🚀 CellFlow Android Release Notes — Version 3.5.3

**Release Tag:** `v3.5.3-production` (`versionCode 30503`)  
**Target Platform:** Android (Smartphones & Tablets)  
**APK Build:** `CellFlow-v3.5.3.apk`  
**Direct Official Download:** [Download CellFlow v3.5.3 APK (cellflow.shop)](https://cellflow.shop/CellFlow-v3.5.3.apk)  
**Official Portal:** [https://cellflow.shop](https://cellflow.shop)  
**WhatsApp Support:** [+92 331 7581533](https://wa.me/923317581533)

---

## 🌟 What's New in v3.5.3

**CellFlow v3.5.3** is a major enterprise upgrade covering **12-Sheet Styled Excel Business Intelligence Exports**, **Forensic Staff Activity Auditing with Expected Cash in Drawer (Galla) Reconciliation**, a **redesigned 1-Tap Mobile Repair Lab Pipeline**, **75% smaller initial startup bundle**, and **0ms offline cold-start hydration**.

### ✨ Key Upgrades in v3.5.3
* **📊 12-Sheet OpenXML Styled Excel Export Studio:**
  * Replaced basic spreadsheets with a rich 12-sheet styled `.xlsx` workbook covering 12-month sales, net profit ledger, unified Phone Register handset stock, accessories inventory, Digital Khata, Qist EMI schedules, Repair Lab history, and shop expenses.
* **💵 Expected Cash in Drawer (Galla) & Forensic Staff Audit:**
  * Added an **Expected Cash in Drawer (Galla)** reconciliation strip directly inside Staff Activity Logs.
  * Redesigned audit entries into scannable Fintech ledger rows with old-vs-new forensic diffs, financial scorecard, red-flag anomaly filter, 30-day automatic retention, and **1-tap A4 PDF audit report export**.
* **🔧 Redesigned Mobile Repair Lab:**
  * Upgraded the Repair tab with an Executive Command Banner, **1-tap pipeline stage stepper**, universal search, and status-driven cards linked directly to customer live tracking (`track.cellflow.shop`).
* **📒 Khata UX & A4 PDF Statements:**
  * Upgraded Digital Khata with clean A4 PDF account statements and smooth toggleable multi-select quick-note chips.
* **⚡ 75% Smaller Bundle & 0ms Offline Cold-Start:**
  * Eliminated re-render storms and heavy GPU shader overhead, cut initial JS bundle size by ~75%, and guaranteed instant 0ms offline local hydration when opening the app in basement mobile plazas without internet.
* **🛡️ Progressive Login Rate Limiting & Official Staff Access Branding:**
  * Added progressive brute-force login rate limiting alongside clean **Staff Access** terminology across all English and Urdu screens.

### 📲 How to Update to v3.5.3
1. Download the official APK directly from `cellflow.shop`:  
   👉 **[Download CellFlow-v3.5.3.apk](https://cellflow.shop/CellFlow-v3.5.3.apk)**
2. Open the downloaded file on your Android phone and select **Update / Install**.
3. All existing shop inventory, Phone Register (IMEI/barcode) records, Digital Khata ledgers, Qist schedules, and repair tickets remain **100% intact and automatically preserved**.

---

## 📜 Previous Release Archive — Version 3.5.1

**Release Tag:** `v3.5.1-production`  

### ✨ 1. Features & UI Improvements (v3.5.1)
* **💡 Press & Hold Metric Guides (English & Urdu):** Long-press summary cards across Dashboard, Inventory, Khata Book, Products, Payments, and Sales History to view plain-language explanations in pure English or Urdu.
* **📊 Smart Month-over-Month Dashboard Insights:** Added Dashboard comparison pill alongside True Net Profit and Revenue.
* **🎨 Redesigned System Settings, Inventory & Khata UI:** Upgraded Settings Drawer, Inventory Analytics, Khata Ledger, and expanded Urdu translations.
* **📱 Responsive Mobile Screen Fit & Overflow Guards:** Fixed horizontal overflow on narrow mobile viewports with automated overflow checks.
* **⚡ Live OTA Update Readiness:** Integrated `SHA-256` verified in-app OTA bundle architecture with offline caching.

### 🔒 2. Security & Privacy Hardening (v3.5.1)
* **🔐 Brute-Force PIN Lockout & PBKDF2 Cryptography:** Progressive rate limiting (`5s` up to `5 min`) backed by `120,000`-iteration salted PBKDF2 hashing.
* **🛡️ Scoped Staff Access Pairing & Admin Lock Guard:** Isolated scoped staff authentication with automatic rollback on pairing errors.
* **🧱 Strict Multi-Tenant Row-Level Security (`RLS`):** PostgreSQL tenant isolation across shop invoices, stock, Khata, and repairs.
* **📦 Android Data Backup Extraction Disabled:** `android:allowBackup="false"` configured to prevent unauthorized ADB/cloud data extraction.

---
*Developed by Awais Khan (AK Softech) · WhatsApp [+92 331 7581533](https://wa.me/923317581533) · [support@cellflow.shop](mailto:support@cellflow.shop) · [https://cellflow.shop](https://cellflow.shop)*
