# Project 2: Exploratory Data Analysis (EDA) Report
## Topic: Bahrain Imports (2021 - 2025)

---

## 1. Executive Summary & Problem Statement

### 1.1 Selected Problem Statement
**"Sourcing Diversity, Commodity Concentration, and Global Vulnerability of Bahrain’s Non-Oil Imports"**

As an open economy heavily integrated into global trade networks, the Kingdom of Bahrain relies significantly on importing vital commodities to sustain its manufacturing, infrastructure, and retail sectors. However, global supply chains are subject to ongoing volatility driven by geopolitical shifts, inflationary shocks, and logistical disruptions. 

This project analyzes Bahrain's historical trade flows (2021–2025), encompassing over **1.6 million transactions**, to evaluate:
* The growth trajectory of non-oil imports across five distinct economic cycles.
* The concentration of import values within specific sourcing corridors and trade partners.
* Sourcing risks where critical commodity groups rely heavily on a singular country of origin.

---

## 2. Introduction & Objectives

### 2.1 Context & Background
The Kingdom of Bahrain serves as a crucial financial and logistical hub within the Gulf Cooperation Council (GCC). While its economy historically relied on crude oil imports for its refining sector, the non-oil economy—driven by aluminum smelting (ALBA), heavy industrial manufacturing, infrastructure expansion, and consumer goods—is the primary engine behind national economic diversification initiatives. 

Understanding where Bahrain sources its goods, what categories dominate its trade profile, and how trade values fluctuate annually provides critical strategic intelligence for trade policymakers, customs authorities, and industrial stakeholders to secure national supply chains.

### 2.2 Core Analytical Objectives
This EDA aims to address the selected problem statement by exploring the following targeted questions:
1. **Temporal Trends:** What is the overarching annual trend of import values (BHD) from 2021 to 2025, and how does it align with Bahrain's post-pandemic recovery and development plans?
2. **Geographical Concentration:** Who are Bahrain's top 10 trade partners by value? To what extent does the economy rely on specific sourcing channels (e.g., China, UAE, and Saudi Arabia)?
3. **Sourcing Risks:** Are certain commodity groups highly centralized within single jurisdictions, exposing the Kingdom to maritime or logistical bottlenecks?
4. **Data Reliability & Pipeline:** How can we construct a clean, consolidated, and standardized dataset from raw, language-heterogeneous, and date-corrupted yearly customs databases?

---

## 3. Data Engineering & Cleaning Process

The raw datasets spanned five separate files (`import-2021.csv` through `import-2025.csv`). To ensure analytical reliability, our data processing pipeline performed the following structural repairs:

1. **Header Harmonization:** Stripped whitespace and resolved bilingual header inconsistencies (Arabic/English). For instance, the column `'قيمة الواردات (دينار بحريني)'` in the 2024 dataset was mapped to the standardized name `'Import Value (BD)'`.
2. **Temporal Standardization (The Month Bug):** The month columns in several years contained double-digit prefixes (e.g., "12 December" or "01 January"). We built a custom regular expression `r'^\d+[- ]'` to strip these numeric prefixes, successfully parsing the date fields using `pd.to_datetime()` with the format `%Y-%B` without producing NaT errors.
3. **Value Filtering:** Isolated actual trade operations by filtering out null entries, negative costs, and zero-weights, keeping entries where: `Import Value (BD) >= 0` and `Import Weight / Quantity > 0`.
4. **Commodity Mapping:** Imputed missing values in `Commodity` names by building an automated mapping dictionary using the unique code keys (`Commodity No`).

---

## 4. Key Findings & Insights

### 4.1 Overall Annual Import Values
Aggregating clean customs transaction data per year reveals a strong, upward economic trajectory for the Kingdom:
* **2021:** 5.32 Billion BHD — Post-pandemic baseline recovery.
* **2022:** 5.84 Billion BHD — Surge driven by global inflationary pressures and commodity price peaks.
* **2023:** 5.78 Billion BHD — Slight consolidation and stabilization (-1.1%) as global supply chains normalized.
* **2024:** 5.87 Billion BHD — Rebound and steady expansion driven by domestic infrastructure projects.
* **2025:** **6.19 Billion BHD** — Historical peak reflecting massive industrial consumption and capital investments.

### 4.2 Top 10 Sourcing Partners & Concentration Risk
The geographic distribution of import values highlights significant concentration:
* **China** remains Bahrain's primary sourcing partner, driving close to **15%** of all non-oil imports, focusing heavily on machinery, electronics, and textiles.
* **UAE** and **Saudi Arabia** dominate as regional logistics and sourcing gateways, signifying highly integrated GCC supply chains.
* **Brazil** (Iron ore) and **Australia** (Alumina) are major industrial inputs suppliers, which directly feed Bahrain's core metal and aluminum processing sectors (ALBA).
* **Italy** sits at the lower end of the top 10 partners, providing specialized European manufacturing machinery.
* **Concentration Risk:** The top 10 countries account for **70%** of Bahrain's total imports, indicating high systemic vulnerability to global shipping bottlenecks or geopolitical disruptions along these key maritime lanes.

---

## 5. Strategic Recommendations

1. **Trade Corridor Diversification:** Establish bilateral trade frameworks with emerging markets in Southeast Asia and South America to mitigate the 70% concentration risk in current top channels.
2. **Strategic Resource Buffering:** Maintain localized physical stockpiles of core industrial inputs (such as alumina and iron ore) to buffer against maritime delays along long-haul routes from Australia or South America.
3. **Local Capacity Building:** Incentivize domestic production of secondary manufactured items and food imports to bolster local resilience, aligning with Bahrain's Economic Vision.