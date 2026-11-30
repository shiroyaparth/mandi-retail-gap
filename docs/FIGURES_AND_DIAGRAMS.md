# 🌾 KrishiPulse — Project Figures & Technical Architecture Diagrams

This document contains all 11 technical diagrams, architecture schemas, database entity-relationship models, and data pipeline flows corresponding to the **List of Figures** of the **KrishiPulse: Agri-Mandi Price Anomaly Radar (Gujarat)** project report and thesis.

---

## Table of Figures

| Figure # | Title | Report Page | Diagram Type |
|---|---|---|---|
| **Figure 1.1** | **Technology Stack of KrishiPulse** | 7 | Component Layer Architecture |
| **Figure 2.2** | **Automated GitHub Actions Workflow** | 11 | Execution & Pipeline Flowchart |
| **Figure 2.3** | **KrishiPulse Dashboard** | 13 | UI Architecture & Interaction Flow |
| **Figure 3.1** | **Deployment Architecture** | 18 | Infrastructure & Cloud Topology |
| **Figure 4.1** | **Overall System Architecture of KrishiPulse** | 23 | Multi-Tier End-to-End Architecture |
| **Figure 4.2** | **Entity Relationship Diagram (ERD)** | 26 | Crow's Foot Relational ERD |
| **Figure 4.3** | **Data Flow Diagram (DFD Level 0 & Level 1)** | 29 | Context & Process Decomposition |
| **Figure 5.1** | **Relationship Between Database Tables** | 36 | Relational Schema & Foreign Key Map |
| **Figure 6.1** | **Wholesale Data Collection Pipeline** | 40 | ETL Ingestion & Data Hygiene Flow |
| **Figure 6.2** | **Sample Anomaly Detection Result** | 42 | Statistical Logic & Case Analysis |
| **Figure 6.3** | **Dashboard Visualization** | 43 | UI Wireframe & Component Layout |

---

## 1. Technology Stack of KrishiPulse (Page 7)

### Description
KrishiPulse employs a modern, lightweight, and serverless data engineering stack designed for zero-cost operation, high reliability, and explainable statistical analysis. The stack spans automated ingestion from governmental open data APIs and manual fallback pipelines, managed relational storage on Neon Serverless PostgreSQL, explainable in-database statistical analytics, and interactive geospatial visualization using Streamlit and Plotly Express.

### Diagram: Technology Stack
```mermaid
flowchart TD
    subgraph S1["1. Data Sources Layer"]
        DS1["data.gov.in API\n(Agmarknet Daily Mandi Prices)"]
        DS2["Agmarknet 2.0 Web Portal\n(Manual Weekly CSV Reports)"]
        DS3["Blinkit Quick-Commerce\n(Manually Logged Ahmedabad Prices)"]
        DS4["Spatial Open Data\n(Gujarat District Boundary GeoJSON)"]
    end

    subgraph S2["2. Data Ingestion & Preprocessing"]
        IP1["Python 3.11 Runtime\n(Core execution environment)"]
        IP2["HTTP Client (requests)\n(Browser User-Agent, retry logic)"]
        IP3["Data Hygiene (pandas & csv_import)\n(Date parsing, price bounds validation)"]
        IP4["City Margin Multiplier Model\n(Distance/logistics factor engine)"]
    end

    subgraph S3["3. Database & Storage Layer"]
        DB1[("Neon Serverless PostgreSQL\n(AWS Cloud DB, SSL/TLS)")]
        DB2["Master Tables\n(crop_master, mandi_master, crop_alias_map)"]
        DB3["Transactional Tables\n(wholesale_price, retail_price)"]
        DB4["Analytical & Audit Tables\n(price_anomaly, ingestion_log)"]
    end

    subgraph S4["4. Analytical & Anomaly Engine"]
        AN1["SQL Window Functions\n(Trailing 30-day AVG & STDDEV)"]
        AN2["Z-Score Statistical Engine\n(Z = (X - μ) / σ, min 7 records)"]
        AN3["Retail Margin Wedge Calculator\n(Wedge% = (Retail - Wholesale)/Wholesale * 100)"]
        AN4["Dual-Threshold Anomaly Classifier\n(|Z| > 2.0 & |Δ| >= 20%)"]
    end

    subgraph S5["5. Automation & Quality Monitoring"]
        AU1["GitHub Actions CI/CD\n(Twice-daily scheduled cron: 9:00 AM & 2:30 PM IST)"]
        AU2["Data Freshness Gate\n(Wholesale <= 8 days, Retail <= 4 days)"]
        AU3["Telegram Bot Dispatcher\n(Automated anomaly alerts to channel)"]
        AU4["Systemd Service & Timer\n(Local Linux background runner)"]
    end

    subgraph S6["6. Presentation & GIS Layer"]
        PR1["Streamlit Framework\n(Interactive multi-tab dashboard)"]
        PR2["Plotly Express Choropleth\n(Gujarat district heat-map)"]
        PR3["Plotly Time-Series Visualizer\n(Mandi wholesale vs. retail trendlines)"]
        PR4["Streamlit Community Cloud\n(Global cloud web hosting)"]
    end

    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 --> S3
    AU1 --> S2
    AU1 --> S4
    AU1 --> AU2
    AU2 --> AU3
    S3 --> S6
```

---

## 2.2 Automated GitHub Actions Workflow (Page 11)

### Description
The daily synchronization workflow is executed via GitHub Actions on a serverless Ubuntu runner. Triggered twice daily (at 03:30 UTC / 9:00 AM IST and 09:00 UTC / 2:30 PM IST), the workflow automates retail data fetching from Google Sheets, modeled city retail estimation, SQL anomaly recomputation, and strict freshness testing. The wholesale API step runs in a non-blocking configuration to accommodate upstream data.gov.in outages without stalling retail and anomaly updates.

### Diagram: GitHub Actions CI/CD Pipeline
```mermaid
flowchart TD
    Start(["Trigger: Cron Schedule (30 3 * * * & 0 9 * * *)\nor Manual workflow_dispatch"]) --> Init["Initialize Runner:\nubuntu-latest, Python 3.11"]
    Init --> Deps["Checkout Code & Install Dependencies\n(pip install -r requirements.txt)"]
    
    Deps --> WStep{"Wholesale API Ingestion\n(load_wholesale_data.py)"}
    WStep -->|"API Success"| WSuccess["Upsert Wholesale Records\n(Write raw response to pipeline/raw/)"]
    WStep -->|"API Downtime / Empty"| WFail["Log Non-Blocking Warning\n(Weekly CSV Fallback retained)"]
    
    WSuccess --> RStep["Step 1: Retail Manual Ingestion\n(load_retail_manual.py)"]
    WFail --> RStep
    
    RStep --> RProc["Read Google Sheet CSV (Blinkit Ahmedabad)\nValidate Bounds & Format -> Upsert 'scraped'"]
    RProc --> MStep["Step 2: Generate Retail Margin Model\n(generate_retail_model.py)"]
    
    MStep --> MProc["Multiply Ahmedabad Price by City Factors:\nSurat (1.05), Vadodara (1.03), Rajkot (1.08),\nGandhinagar (1.02), Bhavnagar (1.10)\n-> Upsert 'modeled' Records"]
    
    MProc --> AStep["Step 3: Run Anomaly Detection\n(run_anomaly_detection.py)"]
    AStep --> AProc["1. Unflag provisional records (> 3 days old)\n2. Wipe price_anomaly table\n3. Execute anomaly_detection.sql\n4. Recompute 30-day Z-scores & Wedge %"]
    
    AProc --> FStep["Step 4: Check Data Freshness Quality Gate\n(check_freshness.py)"]
    FStep --> FCheck{"Freshness Verification:\nWholesale Age <= 8 Days AND\nRetail Age <= 4 Days?"}
    
    FCheck -->|"PASS"| PassNode(["Workflow Completed Successfully\n(Status: Green / Exit Code 0)"])
    FCheck -->|"FAIL"| FailNode(["Workflow Failed\n(Status: Red / Exit Code 1 -> Alert Admin)"])
```

---

## 2.3 KrishiPulse Dashboard (Page 13)

### Description
The dashboard is built on Streamlit with a wide layout, structured into four dedicated analytical tabs and governed by global sidebar filters. Query results are cached for one hour using `@st.cache_data(ttl=3600)` to ensure rapid page response and minimize load on the Neon PostgreSQL database.

### Diagram: Dashboard UI Flow & Architecture
```mermaid
flowchart TD
    subgraph UI_Header["Top Banner & Global Controls"]
        T_Title["🌾 KrishiPulse: Agri-Mandi Price Anomaly Radar (Gujarat)"]
        T_Fresh["Data Freshness Subheader: Wholesale, Retail & Anomaly Coverage Dates"]
        T_Side["Sidebar Filters:\n• Crop Multiselect (Onion, Potato, Tomato, Garlic, Green Chilli)\n• Date Range Slider (Min Date to Today)"]
    end

    subgraph Tab_Group["Tabbed Exploration Interface"]
        Tab1["Tab 1: 📊 Overview"]
        Tab2["Tab 2: 📈 Price Trends"]
        Tab3["Tab 3: 🗺️ District Heat-Map"]
        Tab4["Tab 4: 🚨 Anomaly Table"]
    end

    subgraph Tab1_Body["Overview Tab Content"]
        T1_M["4 KPI Metric Cards:\n• Wholesale Records (non-provisional)\n• Districts Covered (23 Mandi Districts)\n• Anomalies Flagged (8.1% of scored rows)\n• Days of Data Accumulated (130 days)"]
        T1_T["Crop Summary Table:\nCrop Name | Total Records | Min Price | Max Price | Avg Price"]
    end

    subgraph Tab2_Body["Price Trends Tab Content"]
        T2_C["Interactive Plotly Time-Series Chart:\n• Solid Lines: Wholesale Mandi Average (₹/kg)\n• Dashed Lines: Blinkit Ahmedabad Retail (₹/kg)"]
        T2_N["Methodology Note: Manually logged retail since 18 Jul 2026"]
    end

    subgraph Tab3_Body["District Heat-Map Tab Content"]
        T3_M["Plotly Choropleth Map (GeoJSON):\nDistricts colored Green -> Yellow -> Red by Avg Retail Wedge %"]
        T3_T["Top 5 Districts Table by Retail Premium:\nDistrict | Avg Wedge % | Record Count"]
    end

    subgraph Tab4_Body["Anomaly Table Tab Content"]
        T4_G["Interactive Data Table of Flagged Anomalies:\nCrop | Date | District | Mandi | Wholesale | Baseline | Z-Score | Retail | Wedge%"]
        T4_C["Visual Highlighting: Orange for Price Spikes, Red for Price Drops"]
    end

    UI_Header --> Tab_Group
    Tab1 --> Tab1_Body
    Tab2 --> Tab2_Body
    Tab3 --> Tab3_Body
    Tab4 --> Tab4_Body
```

---

## 3.1 Deployment Architecture (Page 18)

### Description
KrishiPulse employs a decoupled, multi-cloud deployment architecture. Serverless compute (GitHub Actions) handles scheduled daily orchestration; Neon Serverless PostgreSQL manages ACID-compliant transactional and analytical data; Streamlit Community Cloud hosts the frontend interface; and the Telegram Cloud API provides push notifications.

### Diagram: System Deployment Topology
```mermaid
flowchart LR
    subgraph ExtSources["External Data Producers"]
        OGD["data.gov.in API\n(Government Mandi Feed)"]
        AGM["Agmarknet 2.0 Web Portal\n(Manual Weekly CSV Downloads)"]
        GS["Google Sheets Cloud\n(Blinkit Ahmedabad Daily Log)"]
    end

    subgraph PipelineHost["Orchestration & Compute Layer"]
        subgraph GHA["GitHub Actions Runner (Cloud)"]
            Cron["Twice-Daily Cron / Dispatch"]
            Secrets["Encrypted Secrets\n(DATABASE_URL, RETAIL_SHEET_URL)"]
            PyRun["Python 3.11 Execution Engine\n(Ingestion, Modeling, Anomaly SQL, Freshness)"]
            Cron --> PyRun
            Secrets --> PyRun
        end
        subgraph LocalHost["Local Server (Secondary/Fallback)"]
            Timer["systemd.timer\n(10:00 & 18:00)"]
            Service["systemd.service\n(load_wholesale_variety.py)"]
            Timer --> Service
        end
    end

    subgraph DBTier["Database Cloud Tier (Neon Serverless)"]
        NeonPool["Neon Connection Pooler\n(SSL / TLS 1.3 encrypted on Port 5432)"]
        PostgresDB[("PostgreSQL 16 Engine\n(Branch: ep-mute-smoke)")]
        Tables["Tables:\n• crop_master\n• mandi_master\n• crop_alias_map\n• wholesale_price\n• retail_price\n• price_anomaly\n• ingestion_log"]
        NeonPool --> PostgresDB
        PostgresDB --> Tables
    end

    subgraph PresentationTier["Presentation & Client Tier"]
        StreamlitCloud["Streamlit Community Cloud\n(Auto-deployed from commit-dhruv/mandi-retail-gap)"]
        App["dashboard/app.py\n(@st.cache_data ttl=3600)"]
        StreamlitCloud --> App
        Users(["End-User Browsers\n(https://mandi-retail-gap.streamlit.app)"])
        App --> Users
    end

    subgraph AlertTier["Notification Channel"]
        TeleAPI["Telegram Cloud API"]
        TeleChan["Telegram Alert Channel\n(@KrishiPulse Spikes/Drops)"]
        TeleAPI --> TeleChan
    end

    OGD -->|"HTTPS REST API"| PyRun
    AGM -->|"Manual Drop data_inbox/"| Service
    GS -->|"HTTPS CSV Export"| PyRun
    PyRun -->|"psycopg2 TCP 5432"| NeonPool
    Service -->|"psycopg2 TCP 5432"| NeonPool
    PyRun -->|"HTTPS Webhook"| TeleAPI
    App -->|"psycopg2 Read Only"| NeonPool
```

---

## 4.1 Overall System Architecture of KrishiPulse (Page 23)

### Description
The overall system architecture follows a clean 5-tier pattern: Data Acquisition, Ingestion & Preprocessing, Relational Persistence, Statistical Anomaly Engine, and Serving & Delivery.

### Diagram: End-to-End System Architecture
```mermaid
flowchart TD
    subgraph Tier1["Tier 1: Data Acquisition"]
        src_api["data.gov.in API\n(Daily Mandi Arrivals & Prices)"]
        src_csv["Agmarknet 2.0 Reports\n(Weekly Vegetable CSV Files)"]
        src_sheet["Google Sheets\n(Blinkit Ahmedabad Daily Log)"]
        src_geo["GitHub Open Maps\n(Gujarat District GeoJSON)"]
    end

    subgraph Tier2["Tier 2: Ingestion & Preprocessing"]
        ing_w_api["Wholesale API Crawler\n(requests, User-Agent, pagination)"]
        ing_w_csv["Agmarknet CSV Importer\n(Header detection, DD-MM-YYYY parser)"]
        ing_clean["Data Cleaning & Normalization\n(Quintal -> kg, Bounds Filtering)"]
        ing_r_man["Retail Sheet Loader\n(Bounds checking, deduplication)"]
        ing_r_mod["City Margin Estimator\n(Ahmedabad × City Factors)"]
        
        src_api --> ing_w_api --> ing_clean
        src_csv --> ing_w_csv --> ing_clean
        src_sheet --> ing_r_man
        ing_r_man --> ing_r_mod
    end

    subgraph Tier3["Tier 3: Relational Persistence (Neon PostgreSQL)"]
        t_master["Master Tables:\ncrop_master, mandi_master, crop_alias_map"]
        t_wholesale["wholesale_price\n(mandi_id, crop_id, modal_price, is_provisional, source)"]
        t_retail["retail_price\n(crop_id, city, price, data_type, confidence_note)"]
        t_anomaly["price_anomaly\n(baselines, z-scores, wedge_pct, anomaly_flag)"]
        t_audit["ingestion_log\n(records_fetched, inserted, updated, rejected)"]
        
        ing_clean --> t_wholesale
        ing_clean --> t_audit
        ing_r_man & ing_r_mod --> t_retail
    end

    subgraph Tier4["Tier 4: Statistical Anomaly Engine (SQL Window Functions)"]
        an_prov["Provisional Guard:\nExclude records < 3 days old"]
        an_variety["Dominant Variety Filter:\nSelect modal variety per mandi"]
        an_stats["30-Day Trailing Baseline:\nAVG & STDDEV (ROWS BETWEEN 30 PRECEDING AND 1 PRECEDING)"]
        an_score["Statistical Scoring:\nZ = (Price - Baseline) / StdDev\nWedge% = (Retail - Wholesale)/Wholesale * 100"]
        an_flag["Dual-Threshold Anomaly Classification:\nFlag if (|Z| > 2 AND |Δ| >= 20%) OR (|Z_retail| > 2)"]
        
        t_wholesale & t_retail --> an_prov --> an_variety --> an_stats --> an_score --> an_flag --> t_anomaly
    end

    subgraph Tier5["Tier 5: Serving, Monitoring & Presentation"]
        mon_fresh["Freshness Check\n(Wholesale <= 8d, Retail <= 4d)"]
        mon_alert["Telegram Alert Bot\n(Automated anomaly broadcasts)"]
        srv_dash["Streamlit Web App\n(Cached database queries, TTL=1h)"]
        srv_map["Choropleth Visualizer\n(District-level margin heatmaps)"]
        srv_trend["Time-Series Analyzer\n(Mandi vs. Retail comparative plots)"]
        
        t_wholesale & t_retail & t_anomaly --> mon_fresh
        t_anomaly --> mon_alert
        t_anomaly & t_wholesale & t_retail --> srv_dash
        src_geo --> srv_map
        srv_dash --> srv_map & srv_trend
    end
```

---

## 4.2 Entity Relationship Diagram (ERD) (Page 26)

### Description
The KrishiPulse relational schema is normalized to 3NF, linking crop and mandi entities with daily wholesale and retail pricing facts. Composite unique constraints ensure idempotent data upserts without data duplication.

### Diagram: Entity Relationship Diagram
```mermaid
erDiagram
    CROP_MASTER ||--o{ CROP_ALIAS_MAP : "has alternative names"
    CROP_MASTER ||--o{ WHOLESALE_PRICE : "classifies"
    MANDI_MASTER ||--o{ WHOLESALE_PRICE : "locates"
    CROP_MASTER ||--o{ RETAIL_PRICE : "priced in"
    CROP_MASTER ||--o{ PRICE_ANOMALY : "evaluated for"
    MANDI_MASTER ||--o{ PRICE_ANOMALY : "recorded at"

    CROP_MASTER {
        integer crop_id PK "SERIAL, Primary Key"
        varchar crop_name UK "NOT NULL, Unique (Onion, Potato, Tomato, Garlic, Green Chilli)"
    }

    CROP_ALIAS_MAP {
        integer alias_id PK "SERIAL, Primary Key"
        varchar raw_string UK "NOT NULL, Raw commodity name from API/CSV"
        integer crop_id FK "NOT NULL, References crop_master(crop_id)"
    }

    MANDI_MASTER {
        integer mandi_id PK "SERIAL, Primary Key"
        varchar mandi_name "NOT NULL, Market yard name (e.g., Rajkot, Surat)"
        varchar district "District name (e.g., Rajkot, Surat, Ahmedabad)"
        varchar state "NOT NULL, Default 'Gujarat'"
    }

    WHOLESALE_PRICE {
        integer price_id PK "SERIAL, Primary Key"
        integer crop_id FK "NOT NULL, References crop_master(crop_id)"
        integer mandi_id FK "NOT NULL, References mandi_master(mandi_id)"
        varchar variety "Crop variety (e.g., Local, Medium, Nasik)"
        date price_date "NOT NULL, Date of market transaction"
        numeric min_price "Minimum price recorded (Rs/kg)"
        numeric max_price "Maximum price recorded (Rs/kg)"
        numeric modal_price "Most frequent wholesale price (Rs/kg)"
        varchar unit "NOT NULL, Default 'quintal' or 'kg'"
        boolean is_provisional "NOT NULL, Default FALSE (TRUE if < 3 days old)"
        varchar source "NOT NULL, Source tag ('datagov' or 'agmarknet_csv')"
    }

    RETAIL_PRICE {
        integer retail_id PK "SERIAL, Primary Key"
        integer crop_id FK "NOT NULL, References crop_master(crop_id)"
        varchar city "NOT NULL, City name (Ahmedabad, Surat, etc.)"
        varchar platform "Platform name (e.g., Blinkit)"
        date price_date "NOT NULL, Date of recorded retail price"
        numeric price "Retail price (Rs/kg)"
        varchar unit "NOT NULL, Default 'kg'"
        varchar data_type "NOT NULL, CHECK (data_type IN ('scraped', 'modeled'))"
        text confidence_note "Source explanation or margin factor rationale"
    }

    PRICE_ANOMALY {
        integer anomaly_id PK "SERIAL, Primary Key"
        integer crop_id FK "NOT NULL, References crop_master(crop_id)"
        integer mandi_id FK "Nullable, References mandi_master(mandi_id)"
        varchar district "Mandi district"
        varchar city "Reference retail comparison city"
        date price_date "NOT NULL, Date of evaluation"
        numeric wholesale_price "Mandi modal price (Rs/kg)"
        numeric wholesale_baseline "Trailing 30-day baseline mean (Rs/kg)"
        numeric wholesale_zscore "Wholesale Z-score ((Price - Baseline)/StdDev)"
        numeric retail_price "Retail price in reference city (Rs/kg)"
        numeric retail_baseline "Trailing 30-day retail baseline mean (Rs/kg)"
        numeric retail_zscore "Retail Z-score"
        numeric wedge_pct "Retail markup wedge % ((Retail - Wholesale)/Wholesale * 100)"
        boolean anomaly_flag "NOT NULL, Default FALSE (TRUE if flagged anomalous)"
    }

    INGESTION_LOG {
        integer log_id PK "SERIAL, Primary Key"
        varchar source "NOT NULL, Source tag ('datagov', 'agmarknet_csv')"
        varchar status "NOT NULL, CHECK (status IN ('success', 'failure', 'skipped', 'empty'))"
        integer records_fetched "NOT NULL, Total rows retrieved"
        integer records_inserted "NOT NULL, New rows stored"
        integer records_updated "NOT NULL, Existing rows updated"
        integer records_rejected "NOT NULL, Rows failing bounds or validation"
        text error_message "Error stack trace or diagnostics"
        timestamp started_at "NOT NULL, Default NOW()"
        timestamp completed_at "Completion timestamp"
    }
```

---

## 4.3 Data Flow Diagram (DFD) (Page 29)

### Description
The Data Flow Diagram is provided at two levels:
- **Level 0 (Context Diagram):** Depicts KrishiPulse as a single central entity interacting with external environment actors (data providers, system administrators, and public end-users).
- **Level 1 (Functional Decomposition):** Breaks down the system into its five constituent operational processes, data stores (D1 to D5), and internal data flows.

### DFD Level 0: Context Diagram
```mermaid
flowchart TD
    E1["APMC Mandis / data.gov.in & Agmarknet\n(Wholesale Data Providers)"] -->|"Wholesale Daily Arrival & Price Reports"| P0["0.0\nKrishiPulse\nAgri-Mandi Price Anomaly\nRadar System"]
    E2["Quick-Commerce (Blinkit)\n(Manual Retail Price Logger)"] -->|"Daily Retail Prices (Google Sheet)"| P0
    E3["Open Spatial Data Repository\n(India Maps / GitHub)"] -->|"Gujarat District Boundary GeoJSON"| P0
    
    P0 -->|"Interactive District Heat-Maps & Price Trends"| E4["End Users\n(Farmers, Kirana Stores, Consumers, Traders)"]
    P0 -->|"Automated Spikes/Drops Anomaly Broadcasts"| E5["Telegram Alert Subscribers\n(@KrishiPulse Channel)"]
    P0 -->|"Ingestion Logs & Freshness Health Warnings"| E6["System Administrators\n(Maintenance & Pipeline Ops)"]
```

### DFD Level 1: Functional Decomposition Diagram
```mermaid
flowchart TD
    Ext_W["Wholesale Feeds\n(data.gov.in / Agmarknet CSV)"] -->|"Raw arrival & price records"| P1["1.0 Wholesale Data Ingestion\n& Standardization"]
    Ext_R["Google Sheet\n(Blinkit Ahmedabad)"] -->|"Logged daily retail prices"| P2["2.0 Retail Ingestion &\nCity Margin Modeling"]
    
    P1 <-->|"Lookup & seed crop/mandi IDs"| D1[("D1: Master Store\n(crop_master, mandi_master)")]
    P1 -->|"Standardized Rs/kg records"| D2[("D2: Wholesale Store\n(wholesale_price)")]
    P1 -->|"Ingestion audit metrics"| D5[("D5: Audit Log\n(ingestion_log)")]
    
    P2 <-->|"Lookup crop IDs"| D1
    P2 -->|"Scraped & modeled retail records"| D3[("D3: Retail Store\n(retail_price)")]
    
    D2 -->|"Non-provisional wholesale prices"| P3["3.0 Rolling Z-Score\nAnomaly Engine"]
    D3 -->|"Reference retail prices"| P3
    D1 -->|"Mandi-district-city linkages"| P3
    
    P3 -->|"Baselines, Z-scores & Wedge %"| D4[("D4: Anomaly Store\n(price_anomaly)")]
    
    D2 & D3 & D4 -->|"Latest record timestamps"| P4["4.0 Data Freshness &\nHealth Monitor"]
    P4 -->|"Freshness pass/fail status"| Out_Admin["Admin / GitHub Actions Exit Code"]
    D4 -->|"Flagged price spikes & drops"| Out_Tele["Telegram Channel Alerts"]
    
    D4 & D2 & D3 -->|"Cached tabular & spatial queries"| P5["5.0 Dashboard Serving &\nVisual Engine"]
    Ext_Geo["Gujarat District GeoJSON"] --> P5
    P5 -->|"Interactive UI, heatmaps & charts"| Out_User["End Users (Streamlit Web App)"]
```

---

## 5.1 Relationship Between Database Tables (Page 36)

### Description
This relational diagram details primary and foreign keys, column data types, unique composite constraints, check constraints, and cascade relationships between the seven PostgreSQL tables in the database.

### Diagram: Relational Database Schema & Foreign Key Map
```mermaid
erDiagram
    crop_master ||--o{ crop_alias_map : "1:N (crop_id)"
    crop_master ||--o{ wholesale_price : "1:N (crop_id)"
    mandi_master ||--o{ wholesale_price : "1:N (mandi_id)"
    crop_master ||--o{ retail_price : "1:N (crop_id)"
    crop_master ||--o{ price_anomaly : "1:N (crop_id)"
    mandi_master ||--o{ price_anomaly : "1:N (mandi_id)"

    crop_master {
        SERIAL crop_id PK "Primary Key"
        VARCHAR_50 crop_name "UNIQUE, NOT NULL"
    }

    crop_alias_map {
        SERIAL alias_id PK "Primary Key"
        VARCHAR_100 raw_string "UNIQUE, NOT NULL"
        INTEGER crop_id FK "NOT NULL, REFERENCES crop_master(crop_id)"
    }

    mandi_master {
        SERIAL mandi_id PK "Primary Key"
        VARCHAR_150 mandi_name "NOT NULL"
        VARCHAR_100 district "District name"
        VARCHAR_50 state "NOT NULL, DEFAULT 'Gujarat'"
    }

    wholesale_price {
        SERIAL price_id PK "Primary Key"
        INTEGER crop_id FK "NOT NULL, REFERENCES crop_master(crop_id)"
        INTEGER mandi_id FK "NOT NULL, REFERENCES mandi_master(mandi_id)"
        VARCHAR_100 variety "Crop variety"
        DATE price_date "NOT NULL, Transaction date"
        NUMERIC_10_2 min_price "Minimum price (Rs/kg)"
        NUMERIC_10_2 max_price "Maximum price (Rs/kg)"
        NUMERIC_10_2 modal_price "Modal price (Rs/kg)"
        VARCHAR_20 unit "NOT NULL, DEFAULT 'quintal'"
        BOOLEAN is_provisional "NOT NULL, DEFAULT FALSE"
        VARCHAR_50 source "NOT NULL, DEFAULT 'datagov'"
    }

    retail_price {
        SERIAL retail_id PK "Primary Key"
        INTEGER crop_id FK "NOT NULL, REFERENCES crop_master(crop_id)"
        VARCHAR_100 city "NOT NULL, City name"
        VARCHAR_50 platform "Platform (Blinkit)"
        DATE price_date "NOT NULL, Retail date"
        NUMERIC_10_2 price "Price (Rs/kg)"
        VARCHAR_20 unit "NOT NULL, DEFAULT 'kg'"
        VARCHAR_20 data_type "NOT NULL, CHECK IN ('scraped', 'modeled')"
        TEXT confidence_note "Provenance / factor details"
    }

    price_anomaly {
        SERIAL anomaly_id PK "Primary Key"
        INTEGER crop_id FK "NOT NULL, REFERENCES crop_master(crop_id)"
        INTEGER mandi_id FK "REFERENCES mandi_master(mandi_id)"
        VARCHAR_100 district "Mandi district"
        VARCHAR_100 city "Comparison city"
        DATE price_date "NOT NULL, Date"
        NUMERIC_10_2 wholesale_price "Wholesale price (Rs/kg)"
        NUMERIC_10_2 wholesale_baseline "Rolling 30-day mean (Rs/kg)"
        NUMERIC_6_2 wholesale_zscore "Wholesale Z-Score"
        NUMERIC_10_2 retail_price "Retail price (Rs/kg)"
        NUMERIC_10_2 retail_baseline "Rolling 30-day retail mean"
        NUMERIC_6_2 retail_zscore "Retail Z-Score"
        NUMERIC_6_2 wedge_pct "Markup %: (Retail-Wholesale)/Wholesale*100"
        BOOLEAN anomaly_flag "NOT NULL, DEFAULT FALSE"
    }

    ingestion_log {
        SERIAL log_id PK "Primary Key"
        VARCHAR_50 source "Source name"
        VARCHAR_20 status "CHECK IN ('success','failure','skipped','empty')"
        INTEGER records_fetched "Total rows retrieved"
        INTEGER records_inserted "Rows inserted"
        INTEGER records_updated "Rows updated"
        INTEGER records_rejected "Rows rejected"
        TEXT error_message "Diagnostic log"
        TIMESTAMPTZ started_at "DEFAULT NOW()"
        TIMESTAMPTZ completed_at "End timestamp"
    }
```

### Table Integrity Constraints & Keys
1. **`wholesale_price` Unique Constraint:** `UNIQUE (crop_id, mandi_id, variety, price_date)` ensures idempotent daily ingestion and transparent overwrites of provisional data.
2. **`mandi_master` Unique Constraint:** `UNIQUE (mandi_name, district)` avoids duplicate market yard entries across districts.
3. **`retail_price` Check Constraint:** `CHECK (data_type IN ('scraped', 'modeled'))` enforces clear demarcation between empirical Blinkit data and distance-modeled estimates.
4. **`ingestion_log` Index:** `idx_ingestion_log_source_started ON (source, started_at DESC)` optimizes audit querying.

---

## 6.1 Wholesale Data Collection Pipeline (Page 40)

### Description
The wholesale data pipeline incorporates a dual-route ingest architecture:
1. **Primary Route (Automated API):** Queries the `data.gov.in` Agmarknet API daily using a dedicated browser User-Agent and pagination offset.
2. **Fallback Route (Manual CSV Import):** Imports weekly vegetable reports downloaded from Agmarknet 2.0 (`agmarknet.gov.in`), performing automated column header matching, date parsing, unit normalization, and outlier bound checks.

### Diagram: Wholesale Ingestion Pipeline Flow
```mermaid
flowchart TD
    subgraph RouteA["Route A: Automated API Pull (data.gov.in)"]
        A1["Daily GitHub Actions Cron / Variety Loader"]
        A2["HTTP GET with Browser User-Agent &\ncommodity/state filters"]
        A3["Pagination loop (100-500 records per page)"]
        A4["Save raw JSON payload to pipeline/raw/"]
    end

    subgraph RouteB["Route B: Manual CSV Import (Agmarknet 2.0)"]
        B1["Download Agmarknet 2.0 Vegetable Reports"]
        B2["Drop CSV files into data_inbox/"]
        B3["Auto-detect header line & parse column aliases"]
        B4["Strict date parsing (explicit DD-MM-YYYY formats)"]
    end

    subgraph Normalization["Data Hygiene & Validation Engine"]
        C1["Unit Normalization:\nConvert Rs/Quintal to Rs/kg (Price / 100)"]
        C2{"Per-Crop Price Bound Verification:\n• Onion: ₹2 - ₹100\n• Potato: ₹3 - ₹80\n• Tomato: ₹5 - ₹150\n• Garlic: ₹20 - ₹500\n• Green Chilli: ₹10 - ₹300"}
        C3["Reject Outlier Rows (e.g., 32 rejected Agmarknet records)\nIncrement records_rejected counter"]
        C4["Resolve Entity IDs:\nFetch/Create crop_id and mandi_id"]
        C5["Aggregate Multiple Grades for same variety\n(Arithmetic average of modal prices)"]
    end

    subgraph ProvisionalGate["Temporal Provisional Window"]
        D1{"Is price_date >= CURRENT_DATE - 3 Days?"}
        D2["Mark is_provisional = TRUE\n(Excluded from rolling anomaly calculation)"]
        D3["Mark is_provisional = FALSE\n(Included in baseline and scoring)"]
        D4["Daily SQL Job:\nUPDATE wholesale_price SET is_provisional = FALSE\nWHERE price_date < CURRENT_DATE - 3"]
    end

    subgraph StorageStage["Idempotent Persistence & Audit"]
        E1["PostgreSQL Upsert:\nINSERT INTO wholesale_price ...\nON CONFLICT (crop_id, mandi_id, variety, price_date)\nDO UPDATE SET modal_price=EXCLUDED.modal_price, is_provisional=EXCLUDED.is_provisional"]
        E2["Audit Logging:\nWrite summary to ingestion_log\n(source, status, fetched, inserted, updated, rejected)"]
        E3["File Archival:\nMove processed CSV from data_inbox/ to data_inbox/processed/"]
    end

    RouteA --> A4 --> C1
    RouteB --> B4 --> C1
    C1 --> C2
    C2 -->|"Violates Bounds"| C3 --> E2
    C2 -->|"Within Bounds"| C4 --> C5 --> D1
    D1 -->|"Yes (Recent)"| D2 --> E1
    D1 -->|"No (Settled)"| D3 --> E1
    D4 --> E1
    E1 --> E2
    E1 --> E3
```

---

## 6.2 Sample Anomaly Detection Result (Page 42)

### Description
Anomaly detection in KrishiPulse uses transparent, explainable SQL window functions without black-box machine learning. A mandi price is flagged as anomalous when its rolling z-score satisfies $|Z| > 2.0$ (exceeding 2 standard deviations from its trailing 30-day baseline) and represents a minimum 20% absolute price shift from baseline.

### Mathematical Formulation
$$\mu = \text{wholesale\_baseline} = \frac{1}{N} \sum_{i=1}^{N} P_{t-i} \quad (7 \le N \le 30)$$
$$\sigma = \text{wholesale\_stddev} = \sqrt{\frac{1}{N-1} \sum_{i=1}^{N} (P_{t-i} - \mu)^2}$$
$$Z_{\text{wholesale}} = \frac{P_t - \mu}{\sigma}$$
$$\text{Wedge } \% = \frac{P_{\text{retail}} - P_{\text{wholesale}}}{P_{\text{wholesale}}} \times 100$$

### Diagram: Anomaly Detection Decision & Scoring Flow
```mermaid
flowchart TD
    subgraph DataPrep["1. Isolation & Filtering"]
        S1["Filter settled records: is_provisional = FALSE"]
        S2["Isolate dominant variety per mandi:\nSELECT DISTINCT ON (crop_id, mandi_id) ORDER BY count DESC"]
        S3["Join Mandi District with Reference Retail City:\nAhmedabad, Surat, Vadodara, Rajkot, Gandhinagar, Bhavnagar"]
    end

    subgraph WindowCalc["2. Rolling Window Aggregation"]
        W1["Window Partition: PARTITION BY crop_id, mandi_id ORDER BY price_date"]
        W2["Window Frame: ROWS BETWEEN 30 PRECEDING AND 1 PRECEDING\n(Strictly excludes current day)"]
        W3["Calculate Baseline: wholesale_baseline = AVG(modal_price)"]
        W4["Calculate Volatility: wholesale_stddev = STDDEV(modal_price)"]
        W5["Guard Condition: preceding_count >= 7 records"]
    end

    subgraph Scoring["3. Statistical Metrics Computation"]
        SC1["Z-Score: (modal_price - wholesale_baseline) / wholesale_stddev"]
        SC2["Wedge %: (retail_price - wholesale_price) / wholesale_price * 100"]
    end

    subgraph DecisionTree["4. Dual-Threshold Classification"]
        D1{"Condition 1 (Wholesale Move):\n|Z_wholesale| > 2.0 AND\n|Wholesale - Baseline| >= 0.20 * Baseline?"}
        D2{"Condition 2 (Retail Move):\n|Z_retail| > 2.0?"}
        FlagTrue["anomaly_flag = TRUE\n(🚨 Flagged Anomaly)"]
        FlagFalse["anomaly_flag = FALSE\n(Normal Market Variance)"]
    end

    DataPrep --> WindowCalc --> Scoring --> D1
    D1 -->|"Yes"| FlagTrue
    D1 -->|"No"| D2
    D2 -->|"Yes"| FlagTrue
    D2 -->|"No"| FlagFalse
```

### Concrete Project Benchmark Cases

| Case Type | Crop | Mandi & District | Date | Wholesale Price (₹/kg) | 30-Day Baseline (₹/kg) | Z-Score ($Z$) | Retail Price (₹/kg) | Wedge % | Status & Interpretation |
|---|---|---|---|---|---|---|---|---|---|
| **Sudden Price Spike** | **Green Chilli** | Gandhinagar (Gandhinagar) | 25 Jul 2026 | ₹65.00 | ₹24.20 | **+4.68** | ₹132.60 | **+104.0%** | 🚨 **FLAGGED SPIKE:** Wholesale price surged 168% above baseline due to supply constraint. |
| **Sharp Price Drop** | **Tomato** | Rajkot Yard (Rajkot) | 23 Jul 2026 | ₹12.00 | ₹34.50 | **-4.29** | ₹48.60 | **+305.0%** | 🚨 **FLAGGED DROP:** Wholesale crashed 65% below baseline during glut; retail price remained high. |
| **Extreme Margin Wedge** | **Green Chilli** | Navsari (Navsari) | 18 Oct 2026 | ₹18.00 | ₹19.50 | -0.65 | ₹75.00 | **+316.7%** | ℹ️ **HIGH WEDGE:** Normal wholesale volatility, but retail price exceeds wholesale by >4x. |
| **Reporting Artifact** | **Potato** | Rajkot Sub Yard (Rajkot) | 14 Oct 2026 | ₹16.00 | ₹10.20 | **+3.10** | ₹32.40 | **+102.5%** | 🚨 **DATA ARTIFACT:** Reporting shift at mandi where price range narrowed from ₹10 to ₹1.5. |

---

## 6.3 Dashboard Visualization (Page 43)

### Description
The visualization architecture coordinates user interaction across filter widgets and the four analytical tabs. The interface emphasizes responsive data rendering via Plotly Express, spatial visualization of district retail wedges, and clear tabular summaries.

### Diagram: Dashboard UI Layout & Component Wireframe
```mermaid
flowchart TD
    subgraph Browser["Streamlit Web Client (https://mandi-retail-gap.streamlit.app)"]
        HeaderBar["Header: 🌾 KrishiPulse — Agri-Mandi Price Anomaly Radar (Gujarat)"]
        FreshnessBar["Data Status: Wholesale through 09 Nov | Retail through 10 Nov | Anomalies through 06 Nov"]
        
        subgraph LayoutGrid["Wide Grid Layout"]
            subgraph Sidebar["Sidebar Navigation & Filters"]
                F_Crop["Crop Multiselect:\n☑ Onion  ☑ Potato  ☑ Tomato\n☑ Garlic ☑ Green Chilli"]
                F_Date["Date Slider:\n[ 20 Jun 2026 ] ══════●══════ [ 10 Nov 2026 ]"]
                F_Note["Informational caption on provisional exclusion"]
            end
            
            subgraph MainArea["Tabbed Visual Workspace"]
                subgraph Tab1["Tab 1: 📊 Overview"]
                    Card1["Metric: Wholesale Records\n7,981"]
                    Card2["Metric: Districts Covered\n23"]
                    Card3["Metric: Anomalies Flagged\n608 (8.1%)"]
                    Card4["Metric: Days Accumulated\n130"]
                    SumTable["Crop Summary Table:\nCrop | Records | Min (₹) | Max (₹) | Avg (₹)"]
                end
                
                subgraph Tab2["Tab 2: 📈 Price Trends"]
                    TrendChart["Plotly Dual Line Chart:\n• Solid colored line: Average Mandi Wholesale (₹/kg)\n• Dashed line: Blinkit Ahmedabad Retail (₹/kg)\n• Unified hover tooltip across dates"]
                end
                
                subgraph Tab3["Tab 3: 🗺️ District Heat-Map"]
                    Choropleth["Plotly Choropleth Map (Gujarat GeoJSON):\n• Color scale: Green (Low wedge) to Red (High wedge)\n• Center: Lat 22.65, Lon 71.8 (Zoom 6.1)\n• Hover: District Name, Average Wedge %"]
                    Top5Table["Top 5 Districts Table:\nDistrict | Avg Wedge % | Records"]
                end
                
                subgraph Tab4["Tab 4: 🚨 Anomaly Table"]
                    AnomalyGrid["Interactive AgGrid/DataFrame:\nCrop | Date | District | Mandi | Wholesale | Baseline | Z-Score | Retail | Wedge%\n• Styled: Orange (Spike Z > 0), Red (Drop Z < 0)"]
                end
            end
        end
    end

    HeaderBar --> FreshnessBar --> LayoutGrid
    Sidebar --> MainArea
    Tab1 -.-> Tab2 -.-> Tab3 -.-> Tab4
```

---

## Summary of Diagram Mapping

| Diagram # | Report Section | Core Project File Referenced |
|---|---|---|
| **Tech Stack** | Chapter 1 & 2 (p. 7) | `README.md`, `requirements.txt` |
| **Figure 2.2** | Chapter 2 (p. 11) | `.github/workflows/daily_ingestion.yml` |
| **Figure 2.3** | Chapter 2 (p. 13) | `dashboard/app.py` |
| **Figure 3.1** | Chapter 3 (p. 18) | `deploy/systemd/`, `README.md`, `METHODOLOGY.md` |
| **Figure 4.1** | Chapter 4 (p. 23) | `pipeline/`, `ingestion/`, `db/schema.sql` |
| **Figure 4.2** | Chapter 4 (p. 26) | `db/schema.sql`, `migrations/002_multisource.sql` |
| **Figure 4.3** | Chapter 4 (p. 29) | Entire pipeline data flow |
| **Figure 5.1** | Chapter 5 (p. 36) | `db/schema.sql`, `migrations/002_multisource.sql` |
| **Figure 6.1** | Chapter 6 (p. 40) | `pipeline/load_wholesale_data.py`, `pipeline/sources/csv_import.py` |
| **Figure 6.2** | Chapter 6 (p. 42) | `pipeline/anomaly_detection.sql`, `METHODOLOGY.md` |
| **Figure 6.3** | Chapter 6 (p. 43) | `dashboard/app.py` |
