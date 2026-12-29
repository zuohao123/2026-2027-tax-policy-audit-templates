# 2026–2027 Statutory Tax & Policy Audit Templates (US • UK • Canada • Australia)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Privacy: 100% Local](https://img.shields.io/badge/Privacy-100%25%20Local%20%2F%20Zero%20Login-blue.svg)](#why-contemporaneous-local-records-matter)

Free, open-source, **formula-driven Excel / Google Sheets audit workbooks (`.xlsx`)**, **statutory checklists**, and **100% browser-local calculators** built for the major 2026–2027 personal & small-business tax and statutory compliance rules across the **United States, United Kingdom, Canada, and Australia**.

> **Zero macros. Zero email walls. Zero bank/FSA/payroll logins.** Every spreadsheet uses transparent native Excel formulas (`IF`, `MIN`, `MAX`, `SUM`, `SUMIF`, `COUNTIF`) and conditional formatting that open cleanly in Microsoft Excel, Google Sheets, LibreOffice Calc, and Apple Numbers.

---

## Complete 2026–2027 Audit Toolkit Directory

| Jurisdiction | Statutory Scope | 3-Tab Formula Workbook | Markdown Checklist | Browser-Local Web Tools & 2027 Form Mappers | 30-Sec Policy Video |
| :--- | :--- | :---: | :---: | :--- | :---: |
| **US Federal Student Loans** | **PSLF Vault** (120-Payment Matrix • PSLF Buyback • 2027 OBBBA RAP vs. IBR) | [Download `.xlsx`](workbooks/01_US_PSLF_Buyback_2027_RAP_IBR_Model.xlsx) | [Checklist](checklists/01_us_pslf_buyback_2027_rap.md) | [Calculator](https://pslfvault-site.745791315.workers.dev/calculator) • [2027 Form Map](https://pslfvault-site.745791315.workers.dev/tax-season-2027) • [Guides](https://pslfvault-site.745791315.workers.dev/guides) | [Watch Short](https://youtube.com/shorts/DNR-xgR_W7w) |
| **US • UK • Canada • Australia** | **LabProof R&D** (US IRS Form 6765 Sec. G • UK HMRC AIF • CA CRA T661 • AU R&DTI) | [Download `.xlsx`](workbooks/02_4Country_RD_Tax_Credit_Form6765_ERIS_SRED_RDTI.xlsx) | [Checklist](checklists/02_4country_rd_tax_credit_audit.md) | [Calculator](https://labproof-site.745791315.workers.dev/calculator) • [2027 Form Map](https://labproof-site.745791315.workers.dev/tax-season-2027) • [Guides](https://labproof-site.745791315.workers.dev/guides) | [Watch Short](https://youtube.com/shorts/TFN9OPDtk84) |
| **Australia & Canada** | **HolidayShield** (ATO TR 2026/1 • PCG 2026/D1 • CRA Form T776 s.67.7) | [Download `.xlsx`](workbooks/03_AU_ATO_PCG2026_CA_CRA_s67_7_Holiday_Home_Audit.xlsx) | [Checklist](checklists/03_au_ato_pcg2026_ca_cra_s67_7.md) | [Calculator](https://holidayshield-site.745791315.workers.dev/calculator) • [2027 Form Map](https://holidayshield-site.745791315.workers.dev/tax-season-2027) • [Guides](https://holidayshield-site.745791315.workers.dev/guides) | [Watch Short](https://youtube.com/shorts/YP1H6g2rm5U) |
| **United Kingdom HMRC IHT** | **GiftVault UK** (HMRC Form IHT403 Page 8 • IHTA 1984 s.21 • Apr 2027 Pension IHT) | [Download `.xlsx`](workbooks/04_UK_HMRC_IHT403_Page8_Apr2027_Pension_IHT_Model.xlsx) | [Checklist](checklists/04_uk_hmrc_iht403_apr2027_pension_iht.md) | [Calculator](https://giftvault-site.745791315.workers.dev/calculator) • [2027 Form Map](https://giftvault-site.745791315.workers.dev/tax-season-2027) • [Guides](https://giftvault-site.745791315.workers.dev/guides) | [Watch Short](https://youtube.com/shorts/cDwvIHUfgys) |
| **US S-Corporation Tax** | **CorpVault S-Corp** (IRC § 280A(g) • IRC § 62(c) • Form 1120-S • Heavy SUV § 280F) | [Download `.xlsx`](workbooks/05_US_SCorp_Augusta_Rule_280Ag_Accountable_Plan.xlsx) | [Checklist](checklists/05_us_scorp_augusta_rule_sinopoli.md) | [Calculator](https://corpvault-site.745791315.workers.dev/calculator) • [2027 Form Map](https://corpvault-site.745791315.workers.dev/tax-season-2027) • [Guides](https://corpvault-site.745791315.workers.dev/guides) | [Watch Short](https://youtube.com/shorts/4Cacd43vjc8) |
| **US Real Estate & Airbnb Tax** | **REPS & STR Vault** (IRC § 469 • 100h STR Loophole • 750h REPS • Schedule E / 8582) | [Download `.xlsx`](workbooks/06_US_STR_100h_Cleaner_Outrank_REPS_Section469_Log.xlsx) | [Checklist](checklists/06_us_str_100h_cleaner_outrank_reps.md) | [Calculator](https://repsvault-site.745791315.workers.dev/calculator) • [2027 Form Map](https://repsvault-site.745791315.workers.dev/tax-season-2027) • [Guides](https://repsvault-site.745791315.workers.dev/guides) | [Watch Short](https://youtube.com/shorts/1qdHhxI0noY) |
| **US Overtime Tax & Pay Audit** | **TrueStub** (2025–2028 OBBBA • W-2 Box 12 Code TT • Schedule 1-A • FLSA) | [Download `.xlsx`](workbooks/07_US_W2_Code_TT_Overtime_FLSA_Shift_Paystub_Audit.xlsx) | [Checklist](checklists/07_us_w2_code_tt_overtime_flsa.md) | [Calculator](https://truestub-site.745791315.workers.dev/calculator) • [2027 Form Map](https://truestub-site.745791315.workers.dev/tax-season-2027) • [Guides](https://truestub-site.745791315.workers.dev/guides) | [Watch Short](https://youtube.com/shorts/4IlE5ePN63o) |

---

## Free 1-Line Embeddable Calculators for CPA Firms, Tax Blogs & Newsletters

Every statutory calculator above also ships a clean, headerless `/embed` endpoint (100% browser-local math, zero cookies, zero client financial data ever transmitted) that CPA firms, Enrolled Agents, UK IFAs, and personal-finance publishers can drop into any client portal or tax-season guide:

```html
<!-- Example: US S-Corp 14-Day Augusta Rule & Accountable Plan Calculator -->
<iframe
  src="https://corpvault-site.745791315.workers.dev/embed"
  width="100%" height="640"
  style="border:0;border-radius:18px;overflow:hidden;"
  loading="lazy"
  title="S-Corp Augusta Rule & Accountable Plan Statutory Calculator">
</iframe>
```

Replace the `src` host with any of the 7 endpoints (`pslfvault-site`, `labproof-site`, `holidayshield-site`, `giftvault-site`, `corpvault-site`, `repsvault-site`, or `truestub-site`) + `/embed`.

---

## What Is Inside Every `.xlsx` Workbook?

Each workbook in [`workbooks/`](workbooks/) contains **3 synchronized worksheets**:
1. **Tab 1 — Live Statutory Cliff Calculator**: Edit the green input cells to stress-test statutory cliffs in real time (e.g., *STR 100-hour cleaner outranking*, *S-Corp 14-day Augusta Rule cliff*, *ATO PCG 2026/3 Red Zone*, *CRA s.67.7 unlicensed days*, *UK £2M RNRB pension taper*, *PSLF 120-month Buyback gate*, *W-2 Box 12 Code TT 0.5× FLSA premium*, and *4-country R&D QRE caps*).
2. **Tab 2 — Contemporaneous Audit Ledger**: Structured row-by-row log with auto-summing totals (`SUM` / `SUMIF`) aligned to tax-authority periods (e.g., UK 6 April–5 April tax years on HMRC Form IHT403 Page 8, 26 biweekly pay periods for W-2 Code TT, per-person vendor hours for §469).
3. **Tab 3 — Interactive Audit Readiness Checklist**: Dropdown `YES`/`NO` gates with live `COUNTIF` audit-readiness scoring and print-to-1-page setup.

---

## Why Contemporaneous Local Records Matter

Across the **IRS (US)**, **HMRC (UK)**, **CRA (Canada)**, and **ATO (Australia)**, taxpayers rarely lose deductions because the underlying law changed — they lose because records were reconstructed from memory at tax time rather than sealed when the event occurred (see *Sinopoli v. Commissioner* T.C. Memo 2023-105 on Augusta Rule comps, Temp. Reg. §1.469-5T(a)(3) on STR cleaner hours, HMRC IHTM14250 on Form IHT403 Page 8, and ATO PCG 2026/3 on holiday-home peak availability).

If you prefer automating receipt/paystub OCR (on-device Apple Vision) and tamper-evident SHA-256 hash-chain PDF exports natively on iPhone, iPad, and Mac with zero third-party cloud storage, companion offline vaults are linked inside each checklist and calculator.

---

## Contributing & Corrections

Tax thresholds, statutory mileage rates, and administrative rulings evolve every fiscal year. Pull requests correcting formula edge cases, adding regional examples, or citing updated IRS/HMRC/CRA/ATO/FSA guidance are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Disclaimer

All spreadsheets, calculators, and checklists in this repository are educational record-keeping utilities and **do not constitute tax, legal, accounting, financial, or probate advice**. See [DISCLAIMER.md](DISCLAIMER.md) and verify your specific facts with a qualified CPA, Enrolled Agent, Chartered Tax Adviser, Registered Tax Agent, or solicitor.
