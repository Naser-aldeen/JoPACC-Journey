# JoPACC DA&BI Internship Journey

A unified repository bringing together the two stages of the **Data Analytics & Business Intelligence (DA&BI)** internship work for the **Jordan Payments and Clearing Company (JoPACC)** — from the initial warm-up study of JoPACC's public payment-system reports to the end-to-end **Executive Monthly Report (EMR)** solution.

---

## Projects Overview

| Project Folder | Phase & Scope | Key Deliverables | Original Repository |
| --- | --- | --- | --- |
| [`EMR_Warmup_Exercise_JoPACC/`](EMR_Warmup_Exercise_JoPACC/) | **Phase 1 — Warm-Up & Public Data Study**<br>Collect, structure, and analyze JoPACC's public payment-system reports (Sep 2024 – Sep 2026) prior to EMR requirements. | Analysis-ready Monthly, Quarterly & Yearly Excel datasets, Python/OCR ETL pipeline, data dictionary, gap analysis, report redesigns, and stakeholder slide decks. | [`0Emam0/EMR_Warmup_Exercise_JoPACC`](https://github.com/0Emam0/EMR_Warmup_Exercise_JoPACC) |
| [`EMR-Task/`](EMR-Task/) | **Phase 2 — Executive Monthly Report (EMR)**<br>End-to-end automated reporting pipeline for Finance and KMBA teams using SQL Server, Database Mail, HTML templates, and Power BI. | Custom Star-Schema SQL Server DWH (`EMR_Data`), audited T-SQL KPI queries & Power BI semantic views, stored procedures for automated HTML executive emails, Power BI PBIP reports, and handover docs. | [`Naser-aldeen/EMR-Task`](https://github.com/Naser-aldeen/EMR-Task) |

---

## Key Highlights & Contributions (Naser Aldeen)

- **Phase 1 Ownership:** Owned the **24 Monthly Payment Reports** (Sep 2024 – Aug 2026) end-to-end — from OCR extraction & schema standardization to formula-driven Excel modeling, gap analysis, and presenting redesign recommendations to JoPACC's Data Team, Knowledge Management, and CEO.
- **Data Warehouse Built from Scratch:** Because live production data was not accessible to interns, designed and built the **`EMR_Data` Data Warehouse from scratch using realistic, internally consistent dummy data** (daily granularity, Star Schema, loaded via SSIS) so the entire reporting stack works end-to-end and can be repointed directly to live tables.
- **End-to-End Automated BI Pipeline:** Delivered centralized T-SQL reporting views, automated reconciliation checks, SQL Server Database Mail HTML executive digests, and PBIP/TMDL Power BI dashboards for Finance and KMBA.

---

## Repository Structure

```text
JoPACC-Journey/
├── README.md
├── EMR_Warmup_Exercise_JoPACC/
│   ├── README.md
│   ├── assets/                     # Report banner & slide visuals
│   ├── dataset/                    # Final structured Monthly, Quarterly & Yearly Excel workbooks
│   ├── docs/                       # Documentation, gap analysis, redesigns, prototypes & brand assets
│   ├── etl/                        # First-pass Python + Tesseract OCR extraction pipeline
│   └── workbooks/                  # Per-report Excel outputs from first-pass extraction
└── EMR-Task/
    ├── README.md                   # Full EMR architecture, DWH schema, email previews & run guide
    ├── assets/                     # Rendered Finance & KMBA executive email preview PNGs
    ├── docs/                       # EMR documentation, Go-Live handover & presentation HTML
    └── EMR Task/
        ├── Data BackUp/            # SQL Server database backup (EMRBackupData.bak)
        ├── EMR HTML Templet/       # HTML email templates (Finance, KMBA, Summary)
        ├── EMR Project Plan/       # Project plan, stakeholder requirements & matrix
        ├── Power BI Files/         # PBIP/TMDL Power BI reports (Finance & KMBA) + theme
        ├── SQLQuery/               # Audited Finance & KPI SQL queries
        ├── store procedure/        # T-SQL email builder stored procedures & HTML outputs
        └── views/                  # Power BI views & validation check scripts
```

---

## Project 1: [`EMR_Warmup_Exercise_JoPACC`](EMR_Warmup_Exercise_JoPACC/)

> **Objective:** Build fluency in JoPACC's public payment-system reports covering **CliQ**, **JoMoPay**, **eFAWATEERcom**, **ACH**, **ECCU**, and **Instant Payments (IPS)** across **September 2024 – September 2026**.

See the full project guide in [`EMR_Warmup_Exercise_JoPACC/README.md`](EMR_Warmup_Exercise_JoPACC/README.md).

### Key Contents
- **Final Datasets** — [`EMR_Warmup_Exercise_JoPACC/dataset/`](EMR_Warmup_Exercise_JoPACC/dataset/)
  - [`JoPACC_Monthly_Reports.xlsx`](EMR_Warmup_Exercise_JoPACC/dataset/JoPACC_Monthly_Reports.xlsx) (24 monthly reports, Sep 2024 – Aug 2026)
  - [`JoPACC_Quarterly_Report.xlsx`](EMR_Warmup_Exercise_JoPACC/dataset/JoPACC_Quarterly_Report.xlsx) (8 quarterly reports, Q3 2024 – Q2 2026)
  - [`JOPACC_Yearly_Structured.xlsx`](EMR_Warmup_Exercise_JoPACC/dataset/JOPACC_Yearly_Structured.xlsx) (2024 & 2025 yearly figures)
- **Documentation & Analysis** — [`EMR_Warmup_Exercise_JoPACC/docs/`](EMR_Warmup_Exercise_JoPACC/docs/)
  - [`project/`](EMR_Warmup_Exercise_JoPACC/docs/project/) — Project documentation (`Map_to_EMR_Project_Documentation_v8.docx`), check-in decks, and presentation script
  - [`data-documentation/`](EMR_Warmup_Exercise_JoPACC/docs/data-documentation/) — Data dictionary (`jopacc_data_dictionary.pdf`), deliverable inventory, and data model
  - [`report-analysis/`](EMR_Warmup_Exercise_JoPACC/docs/report-analysis/) — 2024–2025 gap analysis, insights, and recommendations
  - [`report-redesign/`](EMR_Warmup_Exercise_JoPACC/docs/report-redesign/) — Proposed report layouts and stakeholder meeting slides
  - [`gender-gap/`](EMR_Warmup_Exercise_JoPACC/docs/gender-gap/) — Gender gap study on Jordan's instant payments (CliQ vs. JoMoPay)
  - [`portal-and-prototypes/`](EMR_Warmup_Exercise_JoPACC/docs/portal-and-prototypes/) — Portal enhancement planning and interactive HTML filter prototypes
  - [`brand/`](EMR_Warmup_Exercise_JoPACC/docs/brand/) — JoPACC typography and color guidelines
- **ETL & Per-Report Workbooks**
  - [`EMR_Warmup_Exercise_JoPACC/etl/`](EMR_Warmup_Exercise_JoPACC/etl/) — Python OCR extraction pipeline (`jopacc_etl`), configuration, and test suite
  - [`EMR_Warmup_Exercise_JoPACC/workbooks/`](EMR_Warmup_Exercise_JoPACC/workbooks/) — First-pass monthly, quarterly, and yearly workbooks

---

## Project 2: [`EMR-Task`](EMR-Task/)

> **Objective:** Deliver the automated **Executive Monthly Report (EMR)** solution for JoPACC's **Finance** and **KMBA** teams, combining a custom Star-Schema SQL Server Data Warehouse (`EMR_Data`), Database Mail HTML executive digests, and Power BI dashboards.

See the full project guide, architecture diagram, and rendered email previews in [`EMR-Task/README.md`](EMR-Task/README.md).

### Key Contents
- **Documentation & Presentation** — [`EMR-Task/docs/`](EMR-Task/docs/)
  - [`JoPACC_EMR_Documentation.docx`](EMR-Task/docs/JoPACC_EMR_Documentation.docx) — Technical and functional EMR documentation
  - [`JoPACC_EMR_GoLive_Handover.docx`](EMR-Task/docs/JoPACC_EMR_GoLive_Handover.docx) — Go-Live handover guide
  - [`ERM Presentation.html`](EMR-Task/docs/ERM%20Presentation.html) — Interactive EMR presentation
- **Project Planning & Requirements** — [`EMR-Task/EMR Task/EMR Project Plan/`](EMR-Task/EMR%20Task/EMR%20Project%20Plan/)
  - Project plan (`EMR_Project_Plan.docx` / `.pdf`), stakeholder requirements sample, and requirements traceability matrix
- **Database Backup** — [`EMR-Task/EMR Task/Data BackUp/`](EMR-Task/EMR%20Task/Data%20BackUp/)
  - [`EMRBackupData.bak`](EMR-Task/EMR%20Task/Data%20BackUp/EMRBackupData.bak) — SQL Server `EMR_Data` database backup
- **SQL Views, Queries & Validation**
  - [`EMR-Task/EMR Task/views/`](EMR-Task/EMR%20Task/views/) — [`EMR_PowerBI_Views.sql`](EMR-Task/EMR%20Task/views/EMR_PowerBI_Views.sql) (`dw.vw_PBI_*` reporting layer and parameter tables) and [`EMR_PowerBI_Checks.sql`](EMR-Task/EMR%20Task/views/EMR_PowerBI_Checks.sql) (reconciliation checks)
  - [`EMR-Task/EMR Task/SQLQuery/`](EMR-Task/EMR%20Task/SQLQuery/) — [`Finance_KPIs_SQL_audited.sql`](EMR-Task/EMR%20Task/SQLQuery/Finance_KPIs_SQL_audited.sql) and [`KPI's Query.sql`](EMR-Task/EMR%20Task/SQLQuery/KPI's%20Query.sql)
- **Stored Procedures & Email Templates**
  - [`EMR-Task/EMR Task/store procedure/`](EMR-Task/EMR%20Task/store%20procedure/) — [`JoPACC_Executive_Report.sql`](EMR-Task/EMR%20Task/store%20procedure/JoPACC_Executive_Report.sql) (shared core builder + Finance & KAMBA email stored procedures using SQL Server Database Mail), plus rendered previews [`Finance.html`](EMR-Task/EMR%20Task/store%20procedure/Finance.html) and [`Kamba.html`](EMR-Task/EMR%20Task/store%20procedure/Kamba.html)
  - [`EMR-Task/EMR Task/EMR HTML Templet/`](EMR-Task/EMR%20Task/EMR%20HTML%20Templet/) — Standalone HTML templates (`Finance_Team.html`, `KMBA_Monthly_Performance.html`, `Summary_system.html`)
- **Power BI Reports (PBIP / TMDL)** — [`EMR-Task/EMR Task/Power BI Files/`](EMR-Task/EMR%20Task/Power%20BI%20Files/)
  - [`FINANCE_POWER_BI_REPORT/`](EMR-Task/EMR%20Task/Power%20BI%20Files/FINANCE_POWER_BI_REPORT/) — Finance Power BI report and semantic model
  - [`KMBA_POWER_BI_REPORT/`](EMR-Task/EMR%20Task/Power%20BI%20Files/KMBA_POWER_BI_REPORT/) — KMBA Power BI report and semantic model
  - [`KMBA_Theme.json`](EMR-Task/EMR%20Task/Power%20BI%20Files/KMBA_Theme.json) — Custom Power BI theme

---

## Tech Stack

- **Data Engineering & Extraction:** Python 3, PyYAML, Tesseract OCR, OpenPyXL / Pandas, SSIS
- **Spreadsheets & Reporting:** Microsoft Excel (`SUMIFS`-driven structured workbooks)
- **Database & Automation:** Microsoft SQL Server (2017+), Star-Schema Data Warehousing, T-SQL Views, Stored Procedures, Database Mail
- **Business Intelligence & Presentation:** Power BI (`.pbip`, `.SemanticModel` TMDL, `.Report`), HTML/CSS email & slide templates

---

## Team & Acknowledgements

Developed during the **JoPACC DA&BI Internship** by:
- **Naser Aldeen Almagarbi**
- **Emam Abu Haifa**


### Source Repositories
- [`0Emam0/EMR_Warmup_Exercise_JoPACC`](https://github.com/0Emam0/EMR_Warmup_Exercise_JoPACC)
- [`Naser-aldeen/EMR-Task`](https://github.com/Naser-aldeen/EMR-Task)
