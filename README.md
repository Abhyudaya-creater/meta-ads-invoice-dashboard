<div align="center">

# 🧾 Meta Ads Invoice Dashboard

**An offline Windows desktop app that turns hundreds of Meta Ads GST tax-invoice PDFs into a clean, searchable register and audit-ready Excel reports in minutes.**

[![Download](https://img.shields.io/badge/Download-Windows%20Installer-2563EB?style=for-the-badge&logo=windows)](https://github.com/Abhyudaya-creater/meta-ads-invoice-dashboard/releases/latest)
![Version](https://img.shields.io/badge/version-1.0.0-10B981?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6?style=for-the-badge)
![Offline](https://img.shields.io/badge/100%25-Offline-F97316?style=for-the-badge)

</div>

---

## 📌 Overview

Agencies and Chartered Accountant (CA) firms managing Meta (Facebook/Instagram) ad accounts receive **hundreds to thousands of GST tax-invoice PDFs every month**, one per ad charge. Reconciling these by hand (opening each PDF, copying invoice IDs, GSTINs, subtotals and IGST into Excel) takes days and is error-prone.

**Meta Ads Invoice Dashboard** automates the whole workflow:

> **Import PDFs → Auto-extract 25 fields → Validate & de-duplicate → Analyse on a dashboard → Export formatted Excel**

It processes **1,000+ invoices in ~3 minutes**, fully offline, with no cloud, no login, and no data ever leaving the machine.

---

## 🚀 Key Benefits

| | Benefit | Impact |
|---|---|---|
| ⚡ | **Massive time savings** | 1,000+ invoices parsed in ~3 minutes vs. days of manual data entry |
| 🎯 | **Accuracy** | Schema validation blocks incomplete records; no copy-paste errors |
| 🔁 | **Zero duplicates** | Unique Tax Invoice ID enforcement; re-importing the same PDFs is safe |
| 💰 | **GST ITC-ready** | Dedicated IGST Summary sheet (client × month) for Input Tax Credit claims |
| 🔒 | **Private by design** | 100% offline; client financial data stays on the local machine |
| 🖱️ | **Non-technical friendly** | One-click installer, no admin rights, no Python, no command line |

---

## ✨ Features

### 📊 Dashboard
- KPI cards: **Total Invoices, Total Spend, IGST Recoverable, Active Clients**
- Monthly spend bar chart and client-wise spend donut chart
- Recent-invoices table with colour-coded payment status

### 🧾 Invoice Register
- All invoices with **25 structured fields**
- Filter by month, year, company, payment status and document type
- Double-click for full invoice details; bulk select & delete

### 👥 Client View
- One row per advertiser account with invoice count, total spend, IGST and last invoice date
- Click any client to drill into their full invoice history

### ⬆️ Smart PDF Import
- Bulk-select hundreds of PDFs at once
- **Parallel multi-core parsing** with a live progress bar
- **Preview before saving**; nothing touches the database until you confirm
- Automatic handling of **multi-page invoices** and **bundled credit memos**
- Import log tracking inserted vs. skipped records per batch

### ⬇️ Excel Export
- Professionally formatted `.xlsx` workbook:
  - **All Invoices** sheet
  - **One sheet per month** (optional)
  - **IGST Summary** grouped by client × month × year with grand totals
- Colour-coded rows (Paid / Failed / Credit Memo), frozen headers, live `SUM` formulas
- Filter exports by month range, year, company and status

### ⚙️ Settings
- Firm name branding on exports
- One-click **database backup & restore**
- Export defaults and clear-all-data option

---

## 📑 Extracted Fields (25)

| Category | Fields |
|---|---|
| **Account** | Account Name, Account ID |
| **Customer (tax)** | Customer GSTIN, Customer PAN, Place of Supply, State Code, Customer State |
| **Document** | Tax Invoice ID, Document Date, Transaction ID, Payment Method, Payment Status |
| **Biller** | Biller Entity, Biller GSTIN, Biller PAN, Biller Address |
| **Product** | Product Type, HSN/SAC Code |
| **Campaign** | Campaign Name, Ad Set Details, Campaign Date Range, Impressions |
| **Amounts** | Subtotal, IGST (18%), Total Paid Amount |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A["Meta Ads Invoice PDFs"] --> B["Parallel PDF Parser<br/>pdfplumber + regex<br/>multi-process"]
    B --> C["Validation Layer<br/>Pydantic schema"]
    C -->|valid & unique| D[("SQLite Database<br/>local, offline")]
    C -->|invalid / duplicate| E["Skipped + logged"]
    D --> F["Dashboard & Analytics<br/>CustomTkinter + Matplotlib"]
    D --> G["Excel Exporter<br/>openpyxl"]
    G --> H["Formatted .xlsx<br/>All / Monthly / IGST Summary"]
```

**Engineering highlights**
- **True parallelism:** PDF parsing runs in a `ProcessPoolExecutor` across CPU cores (thread pools gave ~1.0× speedup due to the GIL), keeping the UI responsive.
- **Validation gate:** every parsed record passes a Pydantic schema before insertion, so malformed extractions never corrupt the register.
- **Robust parsing:** separates tax-invoice pages, continuation pages and credit-memo pages; normalises template variations across Meta invoice formats.
- **Relational storage:** normalised SQLite schema (companies, invoices, line items, import log, settings) with foreign keys and unique constraints.
- **Safe data location:** the installed app stores data under `%LOCALAPPDATA%`, so it works without admin rights and data survives reinstalls/upgrades.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.10+ |
| GUI | CustomTkinter, Tkinter `ttk` |
| PDF extraction | pdfplumber |
| Validation | Pydantic v2 |
| Database | SQLite |
| Charts | Matplotlib |
| Excel | openpyxl, pandas |
| Packaging | PyInstaller (single `.exe`) + Inno Setup (Windows installer) |

---

## 💻 System Requirements

| Requirement | Specification |
|---|---|
| OS | Windows 10 / 11 (64-bit) |
| RAM | 4 GB minimum (8 GB recommended for large batches) |
| Disk | ~250 MB for the app + space for your database |
| Admin rights | **Not required** (per-user install) |
| Internet | **Not required** |
| Input | Text-based Meta Ads tax-invoice PDFs (scanned images are not supported) |

---

## 📥 Installation

1. Go to the [**Releases**](https://github.com/Abhyudaya-creater/meta-ads-invoice-dashboard/releases/latest) page.
2. Download **`MetaAdsInvoiceDashboard_Setup.exe`**.
3. Double-click it and follow the install wizard.
4. Launch **Meta Ads Invoice Dashboard** from the Start Menu or Desktop.

> [!NOTE]
> The installer is not code-signed, so Windows SmartScreen may show *"Windows protected your PC"*. Click **More info → Run anyway** to continue.

**Verify your download (optional):**
```powershell
Get-FileHash .\MetaAdsInvoiceDashboard_Setup.exe -Algorithm SHA256
# Expected: 03D6970B0C2CF8EF13E5A470945ECCBA548014025EEB97D177A23D1713F90985
```

**Uninstall:** Start Menu → *Uninstall Meta Ads Invoice Dashboard*, or Windows Settings → Apps.
Your invoice database is kept in `%LOCALAPPDATA%\MetaAdsInvoiceDashboard\` so it is not lost on uninstall.

---

## 📖 Quick Start

1. **Import PDFs**: open *Import PDFs*, select your invoice PDFs, click **Parse Selected Files**.
2. **Review**: check the preview table, then click **Confirm & Save to DB**.
3. **Analyse**: explore the *Dashboard*, *Invoices* and *Clients* screens.
4. **Export**: open *Export*, choose filters, click **Export Excel**.

> [!TIP]
> Credit memos bundled inside an invoice PDF share the original Tax Invoice ID and are intentionally skipped as duplicates, so only the original paid invoice is counted.

---

## 🗺️ Roadmap

- [ ] Drag-and-drop PDF import
- [ ] Dark mode
- [ ] Campaign-level line-item analytics
- [ ] Support for Google Ads invoices
- [ ] Auto-update checker

---

## 👤 Author

**Amit Desai**: built to eliminate manual finance effort in Meta Ads invoice reconciliation.

---

<div align="center">
<sub>© 2026 Amit Desai. All rights reserved. Free to download and use; see <a href="LICENSE">LICENSE</a>.</sub>
</div>
