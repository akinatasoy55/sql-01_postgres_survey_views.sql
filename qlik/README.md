# End-to-End Survey Analytics & BI Pipeline (PostgreSQL & Qlik Sense)

[![BI Platform](https://img.shields.io/badge/BI-Qlik%20Sense-009845.svg)](https://www.qlik.com/)
[![Database](https://img.shields.io/badge/Database-PostgreSQL-336791.svg)](https://www.postgresql.org/)
[![ETL](https://img.shields.io/badge/ETL-SQL%20Views%20%7C%20One--Hot%20Encoding-orange.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

## Overview
This repository documents the **Data Engineering and Business Intelligence (BI) Architecture** designed to ingest web-based public statistical user satisfaction survey responses ($N > 4,300$) into **PostgreSQL**, standardize heterogeneous questionnaire structures via relational SQL views, and model them in **Qlik Sense** using an associative Star Schema and Storytelling framework (presented at the *International Applied Statistics Congress — UYİK 2025*).

> **Data Governance & Security Notice:** In strict compliance with institutional information security and privacy regulations, all internal server URLs, database credentials, proprietary schema names, scheduled job identifiers, open-ended respondent comments, and unpublished internal figures have been removed or anonymized.

---

## System Architecture

```mermaid
flowchart TB
    subgraph Ingestion_Layer ["1. Survey Ingestion & PostgreSQL Staging"]
        WEB[Online Survey Portal] -->|Raw Submissions| STG[(Read-Only Raw Staging)]
        STG -->|Deduplication & PII Masking| V1[vw_single_choice_demographics]
        STG -->|Unpivot & UNION ALL| V2[vw_satisfaction_items]
        STG -->|CASE WHEN One-Hot Encoding| V3[vw_multi_select_indicators]
    end

    subgraph Qlik_Model ["2. Qlik Sense Associative Star Schema"]
        V2 --> FACT[Fact_Survey_Questions]
        V3 -->|CONCATENATE| FACT
        V1 --> DIM_USER[Dim_Respondent_Profile]
        CAL[Dynamic Master Calendar] <-->|%NumDate Key| DIM_USER
        FACT <-->|KISI_NO Key| DIM_USER
    end

    subgraph Analytics_UI ["3. Executive BI & Storytelling Layer"]
        FACT --> KPI1[Domain-Level Satisfaction & Dissatisfaction Rates]
        DIM_USER --> KPI2[YTD / QTD / MTD Longitudinal Tracking]
        DIM_USER --> KPI3[User Segment & Digital Channel Adoption]
    end
```

---

## Engineering & Analytical Highlights

1. **Relational Normalization & One-Hot Encoding (`sql/01_postgres_survey_views.sql`):**
   * **Unpivoted Likert Aggregation (`UNION ALL`):** Consolidates 4 multi-item satisfaction modules (statistical domains, portal UX, dissemination products, and digital services) into a unified analytical view.
   * **Text-to-Binary Feature Extraction (`CASE WHEN`):** Parses multi-select string responses (visit purposes and digital service usage) into clean binary (`1/0`) indicator columns for rapid aggregation.
   * **Privacy-by-Design Staging:** Enforces read-only raw staging, unique respondent key deduplication (`KISI_NO`), automated nightly maintenance routines, and free-text PII masking.
2. **Associative Star Schema & Rolling Master Calendar (`qlik/01_master_calendar_and_etl.qvs`):**
   * Merges Likert ratings and multi-select indicators via `CONCATENATE` into a unified fact table linked to respondent demographics and a dynamic rolling calendar (`IsInYTD`, `IsInQTD`, `IsInMTD`).
3. **Key Empirical Takeaways (Methodological Summary):**
   * **Domain Perception Gap:** Structural and demographic statistics (Population, Transport, Health) consistently achieve higher user satisfaction compared to macroeconomic and price indicators (Inflation, Economic Confidence), highlighting sensitivity to macroeconomic expectations.
   * **Infrastructure vs. Information Architecture:** Users rate technical portal speed and visual layout positively, while identifying information navigation and metadata discoverability as primary areas for UX enhancement.
   * **Targeted Digital Services:** Personalized digital channels (such as microdata and tailored information requests) outperform passive social media dissemination in user satisfaction.

---

## Repository Structure

* `README.md` — System architecture, Mermaid diagram, and methodological summary
* `LICENSE` — MIT Open-Source License
* `.gitignore` — Excludes `.qvf`, `.qvd`, `.xlsx`, and local environment files
* `sql/01_postgres_survey_views.sql` — Sanitized PostgreSQL views (`UNION ALL` & `CASE WHEN` One-Hot Encoding)
* `qlik/01_master_calendar_and_etl.qvs` — Qlik Sense Master Calendar and Star Schema script

---

## Reference
* Atasoy, A. A., & Selçuk, M. M. (2025). *Data Analysis and Visualization of TÜİK User Satisfaction Survey*. International Applied Statistics Congress (UYİK 2025), Ankara, Türkiye.
