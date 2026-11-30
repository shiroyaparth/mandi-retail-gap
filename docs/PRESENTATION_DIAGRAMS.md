# 🌾 KrishiPulse — Slide-by-Slide Presentation Guide & Simplified Diagrams

This guide is specifically designed for **project presentations, slide decks, and viva defense**. Each figure from the report's List of Figures has been streamlined into a **clean, high-impact diagram** accompanied by a **30-second speaking script (What to Say)** and **Key Takeaway** to make explaining your project straightforward, clear, and confident.

---

## Slide Deck Overview

| Slide # | Report Figure | Topic | Core Message |
|---|---|---|---|
| **Slide 1** | Figure 1.1 (p. 7) | **Technology Stack** | 100% Serverless, zero-maintenance, explainable analytics |
| **Slide 2** | Figure 2.2 (p. 11) | **Automated GitHub Actions Workflow** | Twice-daily autonomous execution & freshness quality gate |
| **Slide 3** | Figure 2.3 (p. 13) | **KrishiPulse Dashboard** | 4-tab user experience with cached geospatial analytics |
| **Slide 4** | Figure 3.1 (p. 18) | **Deployment Architecture** | Multi-cloud topology (GitHub + Neon + Streamlit + Telegram) |
| **Slide 5** | Figure 4.1 (p. 23) | **Overall System Architecture** | 5-tier pipeline from agricultural APIs to end-user UI |
| **Slide 6** | Figure 4.2 (p. 26) | **Entity Relationship Diagram (ERD)** | Star-like relational model linking master and transactional facts |
| **Slide 7** | Figure 4.3 (p. 29) | **Data Flow Diagram (DFD)** | How mandi and retail prices transform into anomaly signals |
| **Slide 8** | Figure 5.1 (p. 36) | **Relationship Between Database Tables** | Relational constraints ensuring idempotent upserts & integrity |
| **Slide 9** | Figure 6.1 (p. 40) | **Wholesale Data Collection Pipeline** | Dual-route ingestion (API + CSV) with 3 quality hygiene gates |
| **Slide 10** | Figure 6.2 (p. 42) | **Sample Anomaly Detection Result** | Explainable 30-day rolling z-score logic with real market cases |
| **Slide 11** | Figure 6.3 (p. 43) | **Dashboard Visualization** | Interactive choropleth heat-map, trends, and alert tables |

---

## Slide 1: Technology Stack of KrishiPulse (Page 7)

### Simplified Slide Diagram
```mermaid
flowchart LR
    subgraph Ingest["1. Data Ingestion"]
        A["Python 3.11\nRequests & Pandas\nGoogle Sheets API"]
    end
    subgraph DB["2. Cloud Storage"]
        B[("Neon PostgreSQL\nServerless Database\nSSL / Port 5432")]
    end
    subgraph Analytics["3. Statistical Engine"]
        C["PostgreSQL Window Functions\nTrailing 30-Day Z-Score\nRetail Wedge %"]
    end
    subgraph UI["4. Presentation & Alerts"]
        D["Streamlit Cloud\nPlotly Choropleth GIS\nTelegram Alert Bot"]
    end

    Ingest -->|"Automated Upsert"| DB
    DB -->|"In-Database Scoring"| Analytics
    Analytics -->|"Store Flags"| DB
    DB -->|"Cached Queries"| UI
```

### 🗣️ What to Say (30-Second Speaking Script)
> *"KrishiPulse runs on a 100% serverless, zero-maintenance modern stack. We use Python to automate data collection from government agricultural portals and quick-commerce retail. Instead of running expensive machine learning servers, all statistical processing happens directly inside Neon PostgreSQL using native SQL window functions. Finally, the user interface is served globally via Streamlit Community Cloud with interactive Plotly maps."*

### 💡 Slide Takeaway
- **Zero Cost & Zero Maintenance:** Serverless architecture eliminates server management.
- **Explainable Analytics:** Uses database-native window functions rather than opaque black-box models.

---

## Slide 2: Automated GitHub Actions Workflow (Figure 2.2, Page 11)

### Simplified Slide Diagram
```mermaid
flowchart LR
    Cron["⏰ Scheduled Cron\n(9:00 AM & 2:30 PM IST)"] --> R1["1. Retail Ingestion\n(Fetch Blinkit Google Sheet)"]
    R1 --> R2["2. Retail Margin Model\n(Calculate 5 City Prices)"]
    R2 --> R3["3. Anomaly Detection\n(SQL Rolling 30-Day Z-Scores)"]
    R3 --> R4{"4. Freshness Gate\n(Wholesale <= 8d?\nRetail <= 4d?)"}
    R4 -->|"✅ PASS"| OK["Success (Green)"]
    R4 -->|"❌ FAIL"| Fail["Fail Run & Alert Admin"]
```

### 🗣️ What to Say (30-Second Speaking Script)
> *"Our data pipeline is completely hands-off. Twice a day—at 9:00 AM and 2:30 PM IST—GitHub Actions spins up a runner. It pulls fresh retail entries from Google Sheets, generates modeled prices for 5 Gujarat cities, executes our rolling z-score SQL query, and concludes with an automated freshness quality gate. If data is ever older than 8 days, the workflow deliberately fails to alert our team."*

### 💡 Slide Takeaway
- **Autonomous Twice-Daily Sync:** Keeps retail and wholesale anomalies synchronized.
- **Automated Quality Gate:** Guarantees stale data never silently enters production.

---

## Slide 3: KrishiPulse Dashboard (Figure 2.3, Page 13)

### Simplified Slide Diagram
```mermaid
flowchart TD
    Sidebar["Sidebar Controls: Crop Multiselect (5 Crops) + Date Range Slider"] --> Main
    subgraph Main["4-Tab Analytical Interface"]
        T1["Tab 1: 📊 Overview\nKPI Metrics & Crop Summary Table"]
        T2["Tab 2: 📈 Price Trends\nPlotly Dual-Line: Wholesale vs. Retail"]
        T3["Tab 3: 🗺️ District Heat-Map\nGujarat Choropleth of Retail Markup %"]
        T4["Tab 4: 🚨 Anomaly Table\nAuditable List of Flagged Spikes & Crashes"]
    end
```

### 🗣️ What to Say (30-Second Speaking Script)
> *"The KrishiPulse dashboard is structured into four intuitive tabs. A user selects crops and dates from the sidebar, and the application instantly updates. Tab 1 gives executive KPIs; Tab 2 compares wholesale trends against retail quick-commerce prices; Tab 3 renders a Gujarat district heat-map showing where retail markups are steepest; and Tab 4 provides an auditable table of flagged price anomalies."*

### 💡 Slide Takeaway
- **High Performance:** Queries cached for 1 hour via `@st.cache_data(ttl=3600)`.
- **Actionable Visuals:** Translates 8,000+ price points into geographic heatmaps and dual-axis trends.

---

## Slide 4: Deployment Architecture (Figure 3.1, Page 18)

### Simplified Slide Diagram
```mermaid
flowchart LR
    subgraph Ext["Data Sources"]
        E1["data.gov.in / Agmarknet"]
        E2["Blinkit / Google Sheet"]
    end

    subgraph Compute["Serverless Compute"]
        GHA["GitHub Actions Runner\n(Ubuntu Environment)"]
    end

    subgraph Data["Database Tier"]
        DB[("Neon Serverless\nPostgreSQL 16")]
    end

    subgraph Users["End-User Clients"]
        Web["Streamlit Cloud App\n(mandi-retail-gap.streamlit.app)"]
        Tele["Telegram Channel\n(@KrishiPulse Alert Bot)"]
    end

    Ext --> GHA
    GHA -->|"psycopg2 (SSL)"| DB
    GHA -->|"Push Notification"| Tele
    DB -->|"Cached Reads"| Web
```

### 🗣️ What to Say (30-Second Speaking Script)
> *"This deployment diagram demonstrates our multi-cloud decoupled topology. External sources feed our GitHub Actions runner, which securely communicates with Neon Serverless PostgreSQL over encrypted SSL. Streamlit Community Cloud continuously serves our dashboard with zero web-server hosting fees, while Telegram handles push alerts for abnormal price moves."*

### 💡 Slide Takeaway
- **100% Cloud-Native & Free Tier:** Operates entirely within production-grade free tiers.
- **Decoupled Security:** Credentials and database connection strings are isolated in GitHub Secrets.

---

## Slide 5: Overall System Architecture of KrishiPulse (Figure 4.1, Page 23)

### Simplified Slide Diagram
```mermaid
flowchart TD
    L1["1. Data Acquisition\n(Agmarknet API, CSV Reports, Blinkit Google Sheet)"] --> L2["2. Ingestion & Preprocessing\n(Convert Quintal -> kg, Price Bound Outlier Filtering)"]
    L2 --> L3[("3. Relational Database\n(PostgreSQL on Neon Cloud)")]
    L3 --> L4["4. Anomaly Engine\n(Rolling 30-Day AVG, STDDEV, Z-Score, Wedge %)"]
    L4 --> L3
    L3 --> L5["5. Dashboard & Delivery\n(Streamlit Choropleth UI & Telegram Alerts)"]
```

### 🗣️ What to Say (30-Second Speaking Script)
> *"Our system architecture follows five clean stages. In Stage 1, we acquire daily mandi prices and retail values. In Stage 2, our ETL pipeline standardizes units to rupees per kilogram and rejects noisy outlier records. In Stage 3, clean data lands in PostgreSQL. In Stage 4, SQL window functions compute rolling statistical baselines and flag anomalies. Finally, Stage 5 serves the findings through our interactive web app."*

### 💡 Slide Takeaway
- **End-to-End Traceability:** Every price point on the dashboard traces back to raw, auditable records.
- **Separation of Concerns:** Ingestion, storage, analytics, and visualization are strictly modularized.

---

## Slide 6: Entity Relationship Diagram (ERD) (Figure 4.2, Page 26)

### Simplified Slide Diagram
```mermaid
erDiagram
    CROP_MASTER ||--o{ WHOLESALE_PRICE : categorizes
    MANDI_MASTER ||--o{ WHOLESALE_PRICE : records
    CROP_MASTER ||--o{ RETAIL_PRICE : prices
    CROP_MASTER ||--o{ PRICE_ANOMALY : evaluates
    MANDI_MASTER ||--o{ PRICE_ANOMALY : locates

    CROP_MASTER {
        int crop_id PK
        string crop_name UK
    }
    MANDI_MASTER {
        int mandi_id PK
        string mandi_name
        string district
    }
    WHOLESALE_PRICE {
        int price_id PK
        int crop_id FK
        int mandi_id FK
        date price_date
        numeric modal_price
        boolean is_provisional
    }
    RETAIL_PRICE {
        int retail_id PK
        int crop_id FK
        string city
        numeric price
        string data_type
    }
    PRICE_ANOMALY {
        int anomaly_id PK
        int crop_id FK
        int mandi_id FK
        numeric wholesale_zscore
        numeric wedge_pct
        boolean anomaly_flag
    }
```

### 🗣️ What to Say (30-Second Speaking Script)
> *"Our database uses a normalized 3NF relational schema. At the center are two dimension tables: Crop Master and Mandi Master. These define the 5 staple crops and 45 APMC mandis. They link directly to our transaction fact tables: Wholesale Price and Retail Price. Our Price Anomaly table stores the precalculated statistical metrics, allowing sub-second querying on the dashboard."*

### 💡 Slide Takeaway
- **Normalized & Scalable:** Clean separation between canonical master entities and daily price observations.
- **Optimized for Analytics:** Anomaly scores are stored in a dedicated fact table for instant dashboard rendering.

---

## Slide 7: Data Flow Diagram (DFD) (Figure 4.3, Page 29)

### Simplified Slide Diagram
```mermaid
flowchart LR
    Mandi["APMC Mandis\n(Wholesale Feeds)"] -->|"₹/Quintal"| P1["1.0 Standardize Units\n(Convert to ₹/kg)"]
    Blinkit["Blinkit Logger\n(Google Sheet)"] -->|"Retail Prices"| P2["2.0 Ingest Retail &\nModel 5 Cities"]

    P1 --> D1[("D1: Wholesale Table")]
    P2 --> D2[("D2: Retail Table")]

    D1 & D2 --> P3["3.0 SQL Anomaly Engine\n(Rolling 30-Day Z-Score)"]
    P3 --> D3[("D3: Anomaly Table")]

    D3 --> P4["4.0 Render Dashboard\n& Visual Heatmaps"]
    P4 --> Users(["End Users / Farmers\n(Streamlit Web App)"])
```

### 🗣️ What to Say (30-Second Speaking Script)
> *"This Data Flow Diagram illustrates how information moves through KrishiPulse. Raw mandi prices in rupees per quintal enter Process 1, where they are converted to rupees per kilogram. Process 2 ingests Ahmedabad retail data and applies distance margin multipliers for other cities. Process 3 executes our rolling z-score logic against both tables. Finally, Process 4 translates those statistical tables into visual choropleth maps and trendlines for users."*

### 💡 Slide Takeaway
- **Clear Transformation Pipeline:** Transparent conversion from raw governmental reports to consumer-facing metrics.
- **Two Separate Streams:** Wholesale and retail data streams merge cleanly at the anomaly calculation stage.

---

## Slide 8: Relationship Between Database Tables (Figure 5.1, Page 36)

### Simplified Slide Diagram
```mermaid
flowchart TD
    subgraph Master["Master Dimension Tables"]
        CM["crop_master\nPK: crop_id\nUK: crop_name"]
        MM["mandi_master\nPK: mandi_id\nUK: (mandi_name, district)"]
    end

    subgraph Facts["Pricing & Anomaly Fact Tables"]
        WP["wholesale_price\nFK: crop_id, FK: mandi_id\nUK: (crop, mandi, variety, date)"]
        RP["retail_price\nFK: crop_id\nCHECK: data_type IN ('scraped','modeled')"]
        PA["price_anomaly\nFK: crop_id, FK: mandi_id\nComputed: z-scores & wedge %"]
    end

    CM -->|1 to Many| WP
    MM -->|1 to Many| WP
    CM -->|1 to Many| RP
    CM -->|1 to Many| PA
    MM -->|1 to Many| PA
```

### 🗣️ What to Say (30-Second Speaking Script)
> *"To ensure bulletproof data hygiene, data integrity is enforced by relational constraints. A composite unique key on crop, mandi, variety, and date in the Wholesale Price table enables idempotent upserts—meaning we can rerun imports without creating duplicate rows. Furthermore, a check constraint in the Retail Price table guarantees that real Blinkit data and distance-modeled estimates are never conflated."*

### 💡 Slide Takeaway
- **Idempotent Upserts:** `ON CONFLICT DO UPDATE` allows safe re-runs and historical backfills.
- **Strict Data Segregation:** `CHECK (data_type IN ('scraped', 'modeled'))` preserves provenance.

---

## Slide 9: Wholesale Data Collection Pipeline (Figure 6.1, Page 40)

### Simplified Slide Diagram
```mermaid
flowchart TD
    subgraph Ingest["1. Dual Ingestion Channels"]
        A1["Automated API (data.gov.in)\n(Daily Scheduled Pulls)"]
        A2["Manual CSV (Agmarknet 2.0)\n(Weekly Resilient Fallback)"]
    end

    subgraph Cleaning["2. Data Cleaning & Hygiene Gates"]
        B1["Gate 1: Unit Normalization (Quintal ÷ 100 -> ₹/kg)"]
        B2["Gate 2: Bound Outlier Rejection (e.g., Tomato ₹5-₹150)"]
        B3["Gate 3: 3-Day Provisional Tagging (Holding period for late data)"]
    end

    subgraph Storage["3. Idempotent Storage"]
        C1[("Neon PostgreSQL\nUPSERT: ON CONFLICT DO UPDATE")]
    end

    Ingest --> Cleaning --> Storage
```

### 🗣️ What to Say (30-Second Speaking Script)
> *"Public data feeds can occasionally experience outages, as occurred with data.gov.in after late September. To make KrishiPulse resilient, we engineered a dual-channel architecture. If the API is offline, our weekly Agmarknet CSV importer takes over seamlessly. Every record passes three validation gates: normalizing quintals to kilograms, filtering price outliers, and tagging recent records as provisional so late reports don't distort our baseline."*

### 💡 Slide Takeaway
- **Resilient Fallback Design:** Outages in government APIs do not halt system operations.
- **Rigorous Data Hygiene:** Only verified, bounded, and normalized prices enter the analytics store.

---

## Slide 10: Sample Anomaly Detection Result (Figure 6.2, Page 42)

### Simplified Slide Diagram
```mermaid
flowchart LR
    Price["Today's Price (P)"] --> Base["Compare to Trailing 30-Day Window\nBaseline (μ) & StdDev (σ)"]
    Base --> ZScore["Z-Score = (P - μ) / σ"]
    ZScore --> Rule{"Is |Z| > 2.0\nAND Move >= 20%?"}
    Rule -->|"YES"| Flag["🚨 ANOMALY FLAGGED\n(Spike or Crash)"]
    Rule -->|"NO"| Normal["Normal Market Noise"]
```

### Real Project Case Studies Table

| Case Type | Crop & Mandi | Date | Wholesale Price | 30-Day Baseline | Z-Score ($Z$) | Retail Price | Wedge % | Market Interpretation |
|---|---|---|---|---|---|---|---|---|
| **Price Spike** | **Green Chilli** (Gandhinagar) | 25 Jul 2026 | ₹65.00/kg | ₹24.20/kg | **+4.68** | ₹132.60 | **+104%** | Wholesale surged 168% above baseline due to supply disruption. |
| **Price Crash** | **Tomato** (Rajkot Yard) | 23 Jul 2026 | ₹12.00/kg | ₹34.50/kg | **-4.29** | ₹48.60 | **+305%** | Wholesale crashed 65% during glut; retail price stayed elevated. |
| **High Wedge** | **Green Chilli** (Navsari) | 18 Oct 2026 | ₹18.00/kg | ₹19.50/kg | -0.65 | ₹75.00 | **+317%** | Normal wholesale price, but retail quick-commerce charges 4x. |

### 🗣️ What to Say (30-Second Speaking Script)
> *"Our anomaly engine is explainable and fully auditable. For each crop and mandi, we compute a 30-day rolling baseline and standard deviation. An anomaly is flagged only if the price is more than 2 standard deviations away and moves by at least 20%. In our live results, we caught a massive Green Chilli spike in Gandhinagar with a z-score of +4.68, and a severe Tomato price crash in Rajkot at -4.29 where wholesale plummeted to ₹12 while retail remained at ₹48."*

### 💡 Slide Takeaway
- **Statistically Grounded:** Transparent z-score mathematics with guard conditions against false positives.
- **Identifies Real Phenomena:** Distinguishes genuine agricultural supply shocks from intermediary markups.

---

## Slide 11: Dashboard Visualization (Figure 6.3, Page 43)

### Simplified Slide Diagram
```mermaid
flowchart TD
    subgraph Top["Global Header & Sidebar Controls"]
        H["🌾 KrishiPulse — Agri-Mandi Price Anomaly Radar (Gujarat)"]
        F["Sidebar: 5 Staple Crops Multiselect + Date Range Slider"]
    end

    subgraph Tabs["Visualized Analytical Tabs"]
        T1["📊 Tab 1: Overview\n7,981 Wholesale Records | 23 Districts | 608 Flagged Anomalies (8.1%)"]
        T2["📈 Tab 2: Price Trends\nPlotly Dual-Line: Mandi Average (Solid) vs. Blinkit Retail (Dashed)"]
        T3["🗺️ Tab 3: District Heat-Map\nPlotly Choropleth: Gujarat Districts colored Green -> Yellow -> Red by Retail Markup %"]
        T4["🚨 Tab 4: Anomaly Table\nStyled Table: Orange Spikes (Z > 0) & Red Drops (Z < 0)"]
    end

    Top --> Tabs
```

### 🗣️ What to Say (30-Second Speaking Script)
> *"This final slide illustrates the dashboard presentation. Across 130 days of data, KrishiPulse processed 7,981 wholesale records across 23 Gujarat districts, identifying 608 flagged anomalies—an 8.1% flag rate. The district heat-map highlights geographic disparity, showing how retail markups can reach up to 400% on staples like Green Chilli. The application is live today at mandi-retail-gap.streamlit.app."*

### 💡 Slide Takeaway
- **Intuitive Visual Analytics:** Transforms tabular agricultural data into geospatial intelligence.
- **Empowers Stakeholders:** Gives farmers, small retailers, and consumers clear visibility into farm-to-fork price wedges.
