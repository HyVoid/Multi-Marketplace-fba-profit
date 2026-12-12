# Amazon FBA Profit Calculator & Multi-Marketplace SKU Landed Cost Excel Template (US, CA, UK, AU)

<img width="1920" height="790" alt="image" src="https://github.com/user-attachments/assets/258029bb-20ff-44d7-9d10-507e8333eaf3" />

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
![Format: Excel Workbook + Browser Trial](https://img.shields.io/badge/Format-Excel%20Workbook%20%2B%20Browser%20Trial-217346)
![Tool Type: SKU Landed Cost & FBA Profitability](https://img.shields.io/badge/Tool-SKU%20Landed%20Cost%20%26%20FBA%20Profitability-2251FF)
![Marketplaces](https://img.shields.io/badge/Amazon%20Marketplaces-US%20%7C%20CA%20%7C%20UK%20%7C%20AU-orange)

An **Amazon FBA Profit Calculator and Multi-Marketplace SKU Landed Cost Excel Workbook (`.xlsx`)** built for Amazon sellers, brand operators, e-commerce bookkeepers, and Fractional CFOs managing catalogs across **Amazon US, Canada, UK, and Australia**. It connects supplier purchase orders, shared international freight invoices, monthly foreign exchange rates, Seller Central sales and refunds, and deduplicated Amazon operating expenses (referral fees, FBA fulfillment, PPC advertising, and storage) into one consolidated SKU-level gross and operating profitability model.

**Try the workflow:** [Open the Interactive Browser Trial Experience](https://hyvoid.github.io/Multi-Marketplace-fba-profit/) — Explore a representative Amazon landed-cost and SKU profitability calculation flow in your browser with sample inputs. This browser trial demonstrates the problem-solving logic; it does not include the full nine-worksheet Excel architecture, multi-batch historical COGS matching, multi-marketplace expense deduplication, or offline monthly archiving.

**Use the Excel workbench:** [Get the Amazon FBA Profit & Multi-Marketplace SKU Landed Cost Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/itnjmp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=amazon-fba-profit-calculator) — Run recurring multi-marketplace profitability reviews locally on your own supplier invoices, freight bills, and Seller Central exports while keeping sensitive unit costs and P&L records offline.

---

## Browser Demo vs. Excel Workbook at a Glance

The **Browser Demo** (hosted via GitHub Pages) is a lightweight trial experience that walks through how landed cost, freight allocation, and Amazon fees affect unit profitability before you adopt the spreadsheet. The **Excel Workbook (`.xlsx`)** is the complete offline operational model spanning nine coordinated worksheets (`01_Control_Panel` through `09_Profitability_Dashboard`).

| Capability / Component | Browser Demo (Trial Experience) | Excel Workbook (`.xlsx`) |
| :--- | :---: | :---: |
| **Best For** | Exploring the landed-cost and FBA net-margin logic on sample SKUs | Running recurring monthly SKU profitability and multi-marketplace accounting locally |
| **Access & Format** | Free browser walkthrough (no installation or account required) | Local Microsoft Excel `.xlsx` workbook (available via [Theseus Workshop](https://theseusworkshop.com/l/itnjmp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=amazon-fba-profit-calculator)) |
| **Privacy & Offline Use** | Runs in a web browser; use synthetic test figures only | Runs fully offline on your local computer; supplier costs, POs, and settlements stay in your own files |
| **Save & Multi-Month Archiving** | Session-based trial only | Append monthly batches, sales, and expense records locally to preserve full historical trends |
| **Multi-Marketplace SKU Consolidation (US, CA, UK, AU)** | Simplified sample view | Full `02_Product_Master` mapping regional SKUs to a unified Master SKU with USD, CAD, GBP, and AUD conversion |
| **Batch-Level Landed Cost & Freight Allocation** | Representative calculation preview | Dedicated `03_Procurement_Landed_Cost` and `06_FX_Allocation` allocating shared freight by CBM, chargeable weight, or unit quantity |
| **Historical Weighted-Average vs. Latest COGS** | Single-cost illustration | Configurable COGS engine (`07_COGS_Profit_Engine`) matching monthly sales to prior procurement batches without overwriting history |
| **Authoritative Expense Source & Deduplication** | Basic fee deduction | Automated `05_Amazon_Expense_Data` rejecting duplicate expense IDs and non-authoritative report overlaps across settlement, PPC, and storage exports |
| **Automated Data Quality & Exception Monitoring** | — | Dedicated `08_Data_Validation` monitoring freshness, unmapped SKUs, missing COGS, rejected expenses, low margins, and cost swings |
| **Consolidated Dashboard & Formula Transparency** | Fixed web interface | Interactive `09_Profitability_Dashboard` with marketplace/category filters and inspectable native Excel dynamic-array formulas |

*Note: Current pricing, licensing, and delivery details for the Excel workbook are listed on the [official product page](https://theseusworkshop.com/l/itnjmp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=amazon-fba-profit-calculator).*

---

## What It Helps You Track

Seller Central reports focus on platform payouts rather than your full supply chain, leaving off-Amazon factory costs, shared shipping invoices, and cross-currency settlements disconnected. This workbook addresses six recurring Amazon FBA profitability and cost-accounting questions:

| User Question / Seller Pain Point | What the Workbook Handles | Result or Decision Supported |
| :--- | :--- | :--- |
| **What is our true unit landed cost from supplier to FBA?** | Combines factory invoice price, custom packaging, import duties, FBA prep fees, and allocated international freight inside `03_Procurement_Landed_Cost`. | Establishes an auditable **Unit Landed Cost (COGS)** per procurement batch rather than relying on bare FOB factory prices. |
| **How do we split one shared freight invoice across mixed SKUs?** | Allocates shipment-level ocean or air freight across batches in `06_FX_Allocation` using product **CBM volume**, **chargeable weight (kg)**, or **received quantity** (with shipment-level overrides). | Prevents small, lightweight items from subsidizing bulky SKUs on consolidated forwarder bills. |
| **How do we track changing supplier prices without corrupting past months?** | Matches monthly sales to procurement batches received on or before the reporting month in `07_COGS_Profit_Engine` (or switches centrally to Latest Batch Standard Cost). | Preserves accurate **historical COGS and monthly margin trends** while flagging recent procurement cost spikes separately. |
| **How do we consolidate Amazon US, CA, UK, and AU into one P&L?** | Maps regional marketplace SKUs to a single **Master SKU** (`02_Product_Master`) and translates USD, CAD, GBP, and AUD transactions using monthly FX rates (`06_FX_Allocation`). | Delivers unified brand-wide and cross-marketplace SKU profitability in one chosen reporting currency. |
| **How do we avoid double-counting overlapping FBA, PPC, and storage fees?** | Validates every row in `05_Amazon_Expense_Data` against both **unique expense IDs** and **configured authoritative report sources** per expense category. | Ensures referral commissions, FBA fulfillment, Sponsored Ads, and storage fees are counted once before calculating operating profit. |
| **Which SKUs are losing money or missing critical cost data?** | Separates **Gross Margin** from **Operating Margin** (`07_COGS_Profit_Engine`) and runs six automated checks in `08_Data_Validation`. | Flags unmapped SKUs, missing COGS, duplicate expenses, low-margin items, and negative operating profit before you scale ads or reorder stock. |

---

## Quick Start Workflow

The workbook follows a single-direction accounting pipeline—**Control & Master Data -> Raw Inputs -> FX & Cost Allocation -> COGS & Profitability -> Validation -> Dashboard**—so you can maintain monthly reporting in four steps:

### Step 1: Configure Accounting Policies & Master SKU Mapping (`01_Control_Panel` & `02_Product_Master`)
Set your 12 global parameters in `01_Control_Panel`: reporting start/end months (`YYYY-MM`), group reporting currency and display symbol, default freight allocation method (volume CBM, chargeable weight, or quantity), COGS costing method (Historical Cumulative Weighted Average or Latest Batch Standard Cost), authoritative report sources for fees/ads/storage, and profitability/cost-variation warning thresholds. Then register your US, CA, UK, and AU marketplace SKUs under their common **Master SKU** in `02_Product_Master`, including product category, unit CBM, and chargeable weight.

### Step 2: Enter Procurement Batches, FX Rates, Freight & Amazon Exports (`03` through `06`)
Append your operational records into the designated input tables:
- **`06_FX_Allocation`:** Monthly exchange rates (`YYYY-MM` and currency) and consolidated international freight invoices with shipment IDs.
- **`03_Procurement_Landed_Cost`:** Supplier purchase batches (quantity, manufacturing unit price, packaging, import duties, FBA prep, shipment ID, and currency).
- **`04_Amazon_Sales_Data`:** Monthly SKU-level gross units, gross revenue, returned units, and customer refund amounts.
- **`05_Amazon_Expense_Data`:** Amazon referral/FBA fees, Sponsored Ads spend, and FBA storage/miscellaneous records with unique expense IDs and source report labels.

### Step 3: Clear Data Quality Exceptions (`08_Data_Validation`)
Before making pricing or restocking decisions, inspect the six automated monitoring areas in `08_Data_Validation` to resolve stale data refreshes, unmapped marketplace SKUs (`UNMAPPED_SKU`), active SKUs missing procurement costs, rejected duplicate expenses, low-margin warnings, and abnormal procurement cost swings.

### Step 4: Review Consolidated Profitability & Repeat Monthly (`09_Profitability_Dashboard`)
Filter `09_Profitability_Dashboard` by marketplace (`ALL`, `US`, `CA`, `UK`, `AU`) and product category to review the five consolidated KPI cards, marketplace profitability comparison, monthly trend table, and cross-marketplace Master SKU ranking. Each following month, extend the reporting window in `01_Control_Panel` and append new records to the input sheets so dynamic-array formulas update automatically.

> **Browser Demo vs. Full Excel Scope:** You can test a simplified single-SKU landed-cost and margin calculation in the [Interactive Browser Trial Experience](https://hyvoid.github.io/Multi-Marketplace-fba-profit/). Multi-marketplace SKU mapping, shipment freight pooling, historical batch COGS matching, expense deduplication, six-point data validation, and monthly trend archiving require the [Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/itnjmp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=amazon-fba-profit-calculator).

---

## The Business Logic & Methodology

### The Industry Logic Behind Multi-Marketplace Amazon Accounting (and 4 Costly Blind Spots)

> **Core Principle:** Marketplace payout dashboards measure cash transferred by Amazon—not product profitability. True SKU economics only become visible when **full landed inventory cost**, **period-accurate batch COGS**, **activity-based freight allocation**, and **deduplicated operating expenses** are evaluated in one common reporting currency.

Amazon sellers frequently see strong revenue in Seller Central while running short of cash for inventory reorders because of four structural blind spots:

#### 1. The "FOB Factory Price" Blind Spot (Incomplete Landed Cost & Flat Freight Splitting)
- **What happens in practice:** A seller evaluates unit profitability using an Alibaba unit price of $\$8.00$, or divides a $\$3,000$ consolidated forwarder invoice equally across $500$ bulky yoga mats and $2,000$ small resistance bands.
- **Why the common approach fails:** Before stock reaches FBA, each unit absorbs packaging, FNSKU prep, import duties, and international shipping (for example, turning an $\$8.00$ factory price into an $\$11.00$ landed cost). Splitting mixed-container freight equally per unit understates bulky-item costs and overcharges compact accessories.
- **The consequence:** Bulky SKUs look artificially profitable while compact high-margin items appear over-costed, distorting pricing and restock budgets.
- **How this workbook addresses it:** `03_Procurement_Landed_Cost` and `06_FX_Allocation` combine direct procurement, packaging, duties, prep, and shipment freight allocated by **CBM volume**, **chargeable weight**, or **unit count** (with per-shipment overrides).

#### 2. The "Retroactive Price Overwrite" Blind Spot (Using Today's Cost for Yesterday's Sales)
- **What happens in practice:** Batch A arrives in January at $\text{CA}\$10.00$/unit ($500$ units), and raw material increases push Batch B in March to $\text{CA}\$13.00$/unit ($500$ units). Updating one cost cell to $\text{CA}\$13.00$ recalculates January's $100$ units sold as $\text{CA}\$1,300$ in COGS instead of $\text{CA}\$1,000$.
- **Why the common approach fails:** Applying the latest purchase order price retrospectively rewrites historical P&L statements and overstates past cost of goods sold.
- **The consequence:** Historical margin trends lose credibility, making it hard to tell when profitability actually shifted.
- **How this workbook addresses it:** `07_COGS_Profit_Engine` computes **Historical Cumulative Weighted-Average Landed Cost** using only procurement batches received on or before each reporting month, while surfacing recent supplier cost jumps separately via the procurement cost variation threshold.

#### 3. The "Overlapping Report" Blind Spot (Double-Counting Amazon Expenses)
- **What happens in practice:** An operator imports a Seller Central Settlement report alongside a Sponsored Ads report and an FBA Storage report, summing all expense rows by SKU. Because $\text{CA}\$1,000$ of advertising spend appears in both exports, total ad cost records as $\text{CA}\$2,000$.
- **Why the common approach fails:** Treating every exported Amazon report row as an independent transaction counts overlapping fees twice.
- **The consequence:** Profitable SKUs appear to lose money, prompting premature ad cuts that reduce sales volume unnecessarily.
- **How this workbook addresses it:** `05_Amazon_Expense_Data` applies an authoritative report whitelist configured in `01_Control_Panel` plus a unique expense ID check (`COUNTIF(...) = 1`), assigning an effective validity coefficient of `1` to valid records and `0` to duplicates or non-authoritative overlaps.

#### 4. The "Gross Margin Illusion" Blind Spot (Ignoring Full Platform Operating Drag)
- **What happens in practice:** A SKU generates $\text{CA}\$5,000$ in net sales with $\text{CA}\$2,000$ in landed COGS ($60\%$ gross margin), so the team increases ad spend and inventory orders.
- **Why the common approach fails:** Once $\text{CA}\$1,200$ in referral and FBA fulfillment fees, $\text{CA}\$1,000$ in PPC spend, and $\text{CA}\$500$ in storage and miscellaneous charges are deducted, operating profit falls to $\text{CA}\$300$ ($6\%$ operating margin).
- **The consequence:** High gross margins mask thin or negative net operating returns after Amazon's full fee stack.
- **How this workbook addresses it:** `07_COGS_Profit_Engine` reports **Gross Profit / Gross Margin** and **Operating Profit / Operating Margin** separately, ranking diagnostic status strictly so missing COGS or operating losses are never mistaken for healthy margin.

---

### Why Understanding Amazon Cost Accounting Is Easy — But Applying It Yourself Breaks Down

Individually, unit landed cost, currency conversion, and operating margin are straightforward arithmetic. Maintaining them accurately across four Amazon marketplaces in a homemade spreadsheet breaks down because six operational dimensions constantly interact:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Multi-Marketplace SKU Identity & Currencies** | The same physical product carries different SKUs and currencies across US (USD), CA (CAD), UK (GBP), and AU (AUD), making brand-level consolidation tedious and error-prone. | Maps every regional SKU to a unified Master SKU in `02_Product_Master` and resolves period-specific exchange rates via composite `YYYY-MM|Currency` keys in `06_FX_Allocation`. |
| **Mixed Shipment Freight Allocation** | Adding a new shipment with a different allocation rule (air weight vs. ocean CBM) forces manual formula edits inside individual batch rows. | Inherits the global allocation policy from `01_Control_Panel` automatically while allowing per-shipment overrides in `06_FX_Allocation`. |
| **Time-Bounded Batch COGS Matching** | Simple `VLOOKUP`/`XLOOKUP` formulas pull the first or last PO price rather than weighting only batches received on or before each sales month. | Uses `LET()` and date-bounded `SUMIFS()` (`<= Reporting Month`) in `07_COGS_Profit_Engine`, with a central toggle between Historical Weighted Average and Latest Batch Standard Cost. |
| **Overlapping Amazon Expense Exports** | Importing settlement, advertising, and storage files into one expense sheet silently double-counts overlapping fees or breaks manual filters. | Enforces dual validation (authoritative report source + unique ID check) in `05_Amazon_Expense_Data` before expenses enter the profit engine. |
| **Silent Data Gaps Inflating Profit** | An unmapped regional SKU or a missing procurement batch silently evaluates to zero COGS, turning a low-margin SKU into an apparent $100\%$ margin winner. | Runs six dedicated checks in `08_Data_Validation` and applies prioritized diagnostic labels (`Unmapped SKU` and `Missing COGS` checked before profitability ratings). |
| **Expanding Monthly Combinations** | Adding new months, marketplaces, or SKUs requires manually extending pivot tables and dragging formulas down across thousands of rows. | Dynamically generates sorted unique `Month|Marketplace|SKU` keys via `FILTER()`, `UNIQUE()`, and `SORT()` inside the formula-only `07_COGS_Profit_Engine`. |

---

### Everyday DIY Spreadsheets vs. This Workbook

Experienced e-commerce accountants can build custom landed-cost models from scratch given enough setup time. The practical difference is consistency, error visibility, and auditability across recurring monthly closes:

| Real-World Challenge | Common DIY / Manual Spreadsheet Approach | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Landed Cost & Freight Allocation** | Factory unit prices kept separate from forwarder invoices, or freight split manually per unit on ad-hoc tabs. | Consolidates PO items, packaging, duties, prep, and CBM/weight/unit-allocated shipment freight inside `03_Procurement_Landed_Cost` and `06_FX_Allocation`. |
| **Historical Margin Integrity** | Editing a single SKU cost table overwrites prior months' COGS and distorts historical profit trends. | Preserves batch-level receipt history and matches monthly sales to cumulative historical weighted-average cost automatically. |
| **Cross-Country Consolidation** | Separate files or tabs for US, CA, UK, and AU settlements with manual FX multiplication. | Standardizes all four marketplaces into one group reporting currency and rolls regional SKUs up to Master SKU rankings in `09_Profitability_Dashboard`. |
| **Expense Hygiene & Data Auditing** | Manual checking for duplicate ad/settlement rows and missing SKU costs after summary numbers look suspicious. | Runs automated expense deduplication (`05_Amazon_Expense_Data`) and six-category exception tracking (`08_Data_Validation`)—while keeping source data verification and commercial judgment under user control. |

---

## Who Uses It & Supported Scenarios

### Intended Users
- **Multi-Marketplace Amazon FBA Brand Owners (US, CA, UK, AU):** Consolidate USD, CAD, GBP, and AUD settlements, landed costs, and advertising spend into one Master SKU profitability view.
- **Growing & First-Time Amazon FBA Sellers:** Move beyond Seller Central revenue snapshots to understand true unit landed cost, shared shipping allocation, and net operating margin per SKU.
- **Amazon Operations & PPC Managers:** Evaluate SKU-level operating margin alongside ad spend to decide which products can absorb higher bids and which need repricing or cost cuts.
- **E-Commerce Bookkeepers, CPAs & Fractional CFOs:** Maintain an auditable, offline landed-cost and batch-COGS workbook with explicit expense deduplication and validation checks.
- **Wholesale & Multi-SKU Batch Importers:** Allocate consolidated sea or air forwarder invoices accurately across mixed SKUs by CBM volume, chargeable weight, or unit count.

### Supported Scenarios
- **Consolidated Forwarder Shipment Allocation:** Distributing one multi-SKU ocean or air freight invoice across purchase batches using volume, chargeable weight, or unit quantity.
- **Multi-Marketplace Margin Comparison:** Comparing US, CA, UK, and AU operating margins side by side in a single reporting currency (e.g., CAD or USD) to guide inventory allocation.
- **Historical Batch Cost Tracking:** Evaluating monthly SKU profitability accurately when supplier prices or exchange rates shift between Q1 and Q4 reorders.
- **Monthly Pre-Reorder Profitability Audits:** Identifying negative-margin SKUs, low-gross-margin products, and supplier cost increases (`>10%` default) before funding the next inventory PO.

### Scope Boundaries & Limitations
This workbook is an **offline monthly operational profitability and landed-cost model** for Amazon US, CA, UK, and AU. Out of the box, it is **not** intended as:
- A live Amazon SP-API / Seller Central automated data sync pipeline or cloud SaaS dashboard (records are pasted or entered manually into the designated input tabs).
- A statutory general ledger (GL), sales tax / VAT / GST filing system, or full corporate income-statement accounting suite (corporate overhead outside Amazon fees, payroll, and income taxes are not modeled in the default scope).
- A real-time FIFO inventory valuation sub-ledger tracking exact physical lot depletion per individual order (it uses configurable Historical Cumulative Weighted Average or Latest Batch Standard Cost).
- **FX Fallback Caution:** Under the documented lookup formulas, missing monthly exchange rates return `0`, which can silently zero out converted amounts unless verified through `08_Data_Validation` before relying on dashboard outputs.

---

## Technical Details

<details>
<summary><strong>Click to inspect the 9-worksheet architecture, data flow, worked CAD example, formula reference, validation rules, and Excel compatibility notes</strong></summary>

### Workbook Architecture

The workbook follows a four-layer, single-direction architecture across **9 interconnected worksheets**:

#### 1. Global Control & Master Data Layer

| Worksheet | Responsibility | Key Business Logic |
| :--- | :--- | :--- |
| `01_Control_Panel` | Global accounting parameters | 12 parameters (`C3:C14`): reporting period, reporting currency, display symbol, freight allocation policy, COGS method, authoritative expense sources, and profitability/cost-variance thresholds. |
| `02_Product_Master` | Marketplace SKU mapping | Connects US, CA, UK, and AU marketplace SKUs to a common internal Master SKU with product category, unit CBM volume, chargeable weight, batch count, and latest landed cost. |

#### 2. Raw Data Collection & Standardization Layer

| Worksheet | Responsibility | Key Business Logic |
| :--- | :--- | :--- |
| `03_Procurement_Landed_Cost` | Procurement batch records | Captures manufacturing cost, packaging, import duties, FBA prep, FX conversion, allocated shipment freight, and unit landed cost. |
| `04_Amazon_Sales_Data` | Marketplace sales & refunds | Standardizes monthly SKU-level gross units, returns, gross revenue, refunds, net units, net revenue, and reporting-currency conversion. |
| `05_Amazon_Expense_Data` | Amazon operating expenses | Standardizes commissions/fulfillment, advertising, and storage/miscellaneous expenses while filtering duplicate IDs and non-authoritative report sources. |

#### 3. Cost Allocation & Profitability Calculation Layer

| Worksheet | Responsibility | Key Business Logic |
| :--- | :--- | :--- |
| `06_FX_Allocation` | Exchange rates & shared freight | Generates monthly `YYYY-MM|Currency` FX keys, resolves global vs. shipment-specific allocation rules, and pools shipment allocation bases. |
| `07_COGS_Profit_Engine` | Formula-only profit engine | Dynamically generates `Month|Marketplace|SKU` combinations, matches historical COGS, aggregates valid expenses, and outputs gross/operating profit and diagnostic labels. |

#### 4. Data Validation & Management Reporting Layer

| Worksheet | Responsibility | Key Business Logic |
| :--- | :--- | :--- |
| `08_Data_Validation` | Exception monitoring & refresh log | Tracks six monitoring categories: data freshness, unmapped SKUs, missing COGS, duplicate/rejected expenses, negative/low margins, and procurement cost volatility. |
| `09_Profitability_Dashboard` | Management decision support | Five KPI cards, marketplace comparison, monthly profitability trends, and cross-marketplace Master SKU ranking with marketplace (`C3`) and category (`F3`) filters. |

#### End-to-End Data Flow

```text
GLOBAL ACCOUNTING POLICIES
        |
        v
01_Control_Panel
        |
        v
02_Product_Master
        |
        +-------------------------------+
        |                               |
        v                               v
PROCUREMENT & LOGISTICS          AMAZON OPERATIONS
        |                               |
06_FX_Allocation                 04_Amazon_Sales_Data
        |                        05_Amazon_Expense_Data
        v                               |
03_Procurement_Landed_Cost              |
        |                               |
        +---------------+---------------+
                        |
                        v
               07_COGS_Profit_Engine
                        |
                +-------+-------+
                |               |
                v               v
        08_Data_Validation  09_Profitability_Dashboard
                |               |
                v               v
          Data Integrity   Management Decisions
```

#### Input & Output Scope Summary

The specification covers **56 independent manually maintained input fields** (when currency, shipment allocation, and refresh-log subfields are expanded) and **61 key calculated output fields**:

| Worksheet | Input Responsibility | Output Responsibility |
| :--- | :--- | :--- |
| `01_Control_Panel` | 12 global parameters | Data health status and active accounting-period summary |
| `02_Product_Master` | Marketplace SKU & product master data | Marketplace currency, procurement batch count, latest landed cost |
| `03_Procurement_Landed_Cost` | Procurement batch invoices | Batch volume, weight, FX conversion, freight allocation, unit landed cost |
| `04_Amazon_Sales_Data` | Marketplace sales & refund records | Master SKU mapping, net sales units, net revenue |
| `05_Amazon_Expense_Data` | Amazon expense records | Expense classification, duplicate filtering, reporting-currency expenses |
| `06_FX_Allocation` | Monthly FX rates & shipment freight bills | Currency lookup keys, effective allocation rules, shipment allocation bases |
| `07_COGS_Profit_Engine` | No manual input | Monthly SKU COGS, gross profit, operating profit, margins, diagnostic labels |
| `08_Data_Validation` | Data refresh log | Six categories of data-quality and profitability monitoring |
| `09_Profitability_Dashboard` | Marketplace & category filters | Five KPI cards, marketplace comparison, monthly trends, Master SKU ranking |

---

### Browser Trial Architecture vs. Excel Workbook

The GitHub Pages trial (`https://hyvoid.github.io/Multi-Marketplace-fba-profit/`) provides a lightweight client-side walkthrough of the unit landed-cost and FBA margin calculation logic. It does not replicate the nine-worksheet relational Excel structure, monthly `YYYY-MM|Currency` FX pooling, multi-batch historical COGS weighting, authoritative expense deduplication, `08_Data_Validation` monitoring, or offline `.xlsx` archiving.

---

### Illustrative Worked Example (CAD Reporting Currency)

*The following worked example uses illustrative figures (not actual company results) to show how procurement, freight, FX, sales, and Amazon expenses combine across US, CA, UK, and AU:*

#### 1. Batch Procurement & Freight Landed Cost
- **Direct procurement ($100$ units):** Manufacturing ($100 \times \text{US}\$8.00 = \text{US}\$800$), custom packaging ($100 \times \text{US}\$0.50 = \text{US}\$50$), import duties ($\text{US}\$120$), and FBA prep ($\text{US}\$80$) = $\text{US}\$1,050$.
- **FX conversion (at $1.35$ USD/CAD):** $\text{US}\$1,050 \times 1.35 = \text{CA}\$1,417.50$.
- **Allocated shared freight (assuming full shipment allocation of $\text{US}\$400$):** $\text{US}\$400 \times 1.35 = \text{CA}\$540.00$.
- **Total & Unit Landed Cost:** $\text{CA}\$1,417.50 + \text{CA}\$540.00 = \text{CA}\$1,957.50 \implies \text{CA}\$19.575/\text{unit}$.

#### 2. Consolidated Monthly Sales & Historical COGS
- **Net Sales (after refunds, converted to CAD):** Amazon US ($\text{CA}\$2,000$) + Amazon CA ($\text{CA}\$1,200$) + Amazon UK ($\text{CA}\$1,300$) + Amazon AU ($\text{CA}\$900$) = **$\text{CA}\$5,400$** across $50$ net units sold.
- **Matched Historical COGS:** $50 \times \text{CA}\$19.575 = \text{CA}\$978.75$.
- **Gross Profit:** $\text{CA}\$5,400 - \text{CA}\$978.75 = \text{CA}\$4,421.25$.

#### 3. Deduplicated Amazon Operating Expenses & Net Operating Result
- **Operating Expenses:** Commissions & fulfillment ($\text{CA}\$1,600$) + Advertising ($\text{CA}\$900$) + Storage & miscellaneous ($\text{CA}\$250$) = **$\text{CA}\$2,750$**.
- **Operating Profit:** $\text{CA}\$4,421.25 - \text{CA}\$2,750 = \mathbf{\text{CA}\$1,671.25}$ (**$30.95\%$ operating margin**).

---

### Formula Reference

The workbook uses modern Excel dynamic-array formulas. *(Note: Certain configuration option labels in the documented reference formulas below—such as freight allocation defaults or expense categories—use their implementation string literals and should match `01_Control_Panel` in the delivered file.)*

#### 1. Global Parameters (`01_Control_Panel!C3:C14`) & Marketplace Currency (`02_Product_Master`)

| Parameter | Illustrative Default | Purpose |
| :--- | :--- | :--- |
| Reporting Start / End Month | `2026-01` to `2026-12` | Defines active analysis window |
| Group Reporting Currency / Symbol | `CAD` / `CA$` | Consolidated reporting currency and display label |
| Default Freight Allocation | `按体积CBM` (Volume CBM) | Default shipment allocation basis (Volume, Weight, or Quantity) |
| Historical COGS Method | `历史累计加权平均法` | Selects Historical Cumulative Weighted Average or Latest Batch Cost |
| Authoritative Report Sources | `Settlement_Report`, `Sponsored_Ads_Report`, `FBA_Storage_Report` | Whitelist preventing cross-report expense duplication |
| Minimum Gross Margin / Target Operating Margin | `15%` / `20%` | Profitability warning and target benchmarks |
| Procurement Cost Variation Threshold | `10%` | Triggers abnormal supplier cost change alerts |

```excel
=LET(
    Mkt,FILTER(B6:B2000,A6:A2000<>"",""),
    IFS(
        Mkt="US","USD",
        Mkt="CA","CAD",
        Mkt="UK","GBP",
        Mkt="AU","AUD",
        TRUE,"UNKNOWN"
    )
)
```

#### 2. Batch Landed Cost & Freight Allocation (`03_Procurement_Landed_Cost` & `06_FX_Allocation`)

```excel
' Batch Total CBM
=LET(
    ValidRows,A6:A5000<>"",
    MasterSKU,FILTER(D6:D5000,ValidRows,""),
    Qty,FILTER(F6:F5000,ValidRows,0),
    UnitCBM,XLOOKUP(MasterSKU,'02_Product_Master'!C6:C2000,'02_Product_Master'!F6:F2000,0),
    Qty*UnitCBM
)

' Direct Procurement Cost in Reporting Currency
=((Manufacturing + Packaging) * Quantity + Import_Duties + Preparation_Fees) * Applicable_FX_Rate

' Allocated Shipment Freight
=Shipment_Freight_Reporting_Currency * (Batch_Allocation_Basis / Total_Shipment_Allocation_Basis)

' Unit Landed Cost
=LET(Qty,FILTER(F6:F5000,A6:A5000<>"",0), IF(Qty>0, (Direct_Cost + Allocated_Freight)/Qty, 0))
```

Composite monthly FX lookup key (`YYYY-MM|Currency`) and shipment allocation override logic:

```excel
=LET(ValidFX,B6:B500<>"", FILTER(B6:B500,ValidFX,"") & "|" & FILTER(C6:C500,ValidFX,""))

=LET(
    ValidShip,G6:G1000<>"",
    Override,FILTER(K6:K1000,ValidShip,""),
    GlobalRule,'01_Control_Panel'!$C$7,
    IF((Override="")+(Override="默认全局")>0, GlobalRule, Override)
)
```

#### 3. Sales Netting & Expense Deduplication (`04_Amazon_Sales_Data` & `05_Amazon_Expense_Data`)

- **Net Sales Units:** `Gross_Units - Returned_Units`
- **Net Sales Revenue:** `(Gross_Revenue - Refund_Amount) * Applicable_FX_Rate` *(refunds reduce net revenue rather than double-booking as operating expenses)*
- **Expense Validity Coefficient:**

```excel
=LET(
    RecID,FILTER(A6:A50000,A6:A50000<>"",""),
    ReportSrc,FILTER(E6:E50000,A6:A50000<>"",""),
    FeeCat,J6#,
    SourceMatch,
        IFS(
            FeeCat="平台佣金与配送费", ReportSrc='01_Control_Panel'!$C$9,
            FeeCat="广告推广费", ReportSrc='01_Control_Panel'!$C$10,
            FeeCat="仓储与杂项费", ReportSrc='01_Control_Panel'!$C$11,
            TRUE, FALSE
        ),
    UniqueCheck,COUNTIF(A6:A50000,RecID)=1,
    --(SourceMatch*UniqueCheck)
)
```

- **Valid Expense in Reporting Currency:** `Raw_Expense_Amount * Expense_Validity_Coefficient * Applicable_FX_Rate`

#### 4. Historical COGS & Profitability Engine (`07_COGS_Profit_Engine`)

Dynamic calculation grain (`Month|Marketplace|SKU`) and period-bounded weighted-average COGS:

```excel
=LET(
    SalesMonth,'04_Amazon_Sales_Data'!B6:B50000,
    SalesMkt,'04_Amazon_Sales_Data'!C6:C50000,
    SalesSKU,'04_Amazon_Sales_Data'!D6:D50000,
    StartM,'01_Control_Panel'!$C$3,
    EndM,'01_Control_Panel'!$C$4,
    ValidFilter,(SalesMonth<>"")*(SalesMonth>=StartM)*(SalesMonth<=EndM),
    RawKeys,FILTER(SalesMonth&"|"&SalesMkt&"|"&SalesSKU,ValidFilter,"No matching records"),
    SORT(UNIQUE(RawKeys))
)
```

```excel
=LET(
    HistCostSum,
        SUMIFS(
            '03_Procurement_Landed_Cost'!P6#,
            '03_Procurement_Landed_Cost'!D6:D5000,E6#,
            '03_Procurement_Landed_Cost'!C6:C5000,"<="&B6#
        ),
    HistQtySum,
        SUMIFS(
            '03_Procurement_Landed_Cost'!F6:F5000,
            '03_Procurement_Landed_Cost'!D6:D5000,E6#,
            '03_Procurement_Landed_Cost'!C6:C5000,"<="&B6#
        ),
    IF(HistQtySum>0,HistCostSum/HistQtySum,0)
)
```

**Diagnostic Evaluation Priority:**
1. `Unmapped SKU` (Marketplace SKU missing from `02_Product_Master`)
2. `Missing COGS` (No eligible procurement cost)
3. `Severe Operating Loss` (Operating profit $< 0$)
4. `Low Gross Margin` (Gross margin $<$ configured minimum threshold)
5. `Procurement Cost Change` (Latest landed cost deviates beyond configured threshold)
6. `High-Performing SKU` (Operating margin $\ge$ configured target)
7. `Normal Profitability` (All other qualifying records)

---

### Validation Rules & Exception Monitoring (`08_Data_Validation`)

| Monitoring Location | Validation Category | Detection Logic |
| :--- | :--- | :--- |
| `D6#` | Data Source Freshness | Flags sources older than 31 days or unconfirmed in the refresh log |
| `F6#` | Unmapped Marketplace SKUs | Identifies sales rows returning `UNMAPPED_SKU` *(verify expense-side orphan coverage separately)* |
| `H6#` | Missing Procurement Costs | Identifies active Master SKUs lacking eligible procurement batches |
| `J6#` | Duplicate or Rejected Expenses | Lists expense records with validity coefficient $= 0$ |
| `L6#` | Negative & Low-Margin Products | Flags negative operating profit or gross margin below threshold |
| `N6#` | Procurement Cost Volatility | Flags Master SKUs whose latest landed cost deviates beyond threshold (default $\pm 10\%$) |

**Key Input Integrity Rules:**
- Reporting months must follow `YYYY-MM`; supported marketplace codes are `US`, `CA`, `UK`, and `AU`.
- Returns, refund principals, and expenses are entered as positive amounts (sign conventions handled by formulas).
- Batch IDs, Sales IDs, and unique Expense IDs must be populated for rows to enter dynamic valid-row filters.
- Dynamic-array spill ranges must remain clear of manually entered values to avoid `#SPILL!` errors, and Excel calculation mode must stay set to **Automatic**.

### Software Compatibility Note

Because the workbook relies on modern Excel dynamic-array functions (`LET()`, `FILTER()`, `UNIQUE()`, `SORT()`, `XLOOKUP()`, `IFS()`), **Microsoft 365** is recommended, with **Excel 2021+ / Excel 2024** (or Excel for the Web) as the minimum desktop version supporting these functions. Excel 2016, Excel 2019, and earlier versions are not supported.

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the tool, you can ask questions, suggest improvements, report issues, or follow product updates through the links below:

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the Amazon FBA Profit & Multi-Marketplace SKU Calculator bug report](https://github.com/HyVoid/amazon-fba-profit-calculator/issues/new?template=bug-report.yml) *(include your workbook version, Excel version, affected worksheet or workflow, expected vs. actual result, and reproducible steps)*
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy & data handling reminder: Share synthetic or adequately de-identified examples only. Do not publish raw workbooks, Seller Central settlement exports, supplier invoices, freight bills, bank statements, customer or supplier identifiers, credentials, or confidential operational datasets in public GitHub issues or discussions. For any browser-based demo, do not upload production data without independently verifying its current data-handling behavior—use synthetic sample rows whenever uncertain.*

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Amazon FBA Profit & Multi-Marketplace SKU Landed Cost Excel Workbook](https://theseusworkshop.com/l/itnjmp?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=amazon-fba-profit-calculator)
- **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)

### Companion Tools

If you are managing weekly Amazon diagnostics, cross-channel order margins, retail deductions, or multi-currency cash flow alongside SKU landed-cost accounting, these adjacent tools cover related workflows:

- **[amazon-wbr-sqp-analytics-template](https://github.com/HyVoid/amazon-wbr-sqp-analytics-template)** — Connects Seller Central Business Reports, Search Query Performance (SQP), and Sellerboard P&L exports into a weekly profit and keyword funnel review.
- **[ecommerce-profit-calculator-excel](https://github.com/HyVoid/ecommerce-profit-calculator-excel)** — Reconciles multi-channel e-commerce payouts, shipping costs, payment fees, and marketplace commissions into true order-level profitability.
- **[landed-cost-calculator-retail-deduction-excel](https://github.com/HyVoid/landed-cost-calculator-retail-deduction-excel)** — Reconciles PO-estimated landed costs against actual freight, duties, FX, drayage, and retailer deductions to expose SKU-level net margin.
- **[rolling-cashflow-forecast](https://github.com/HyVoid/rolling-cashflow-forecast)** — Forecasts short- and medium-term cash liquidity under changing inventory reorder, freight, and payout assumptions.
- **[Multi-Currency-Trade-Financial-Analyzer](https://github.com/HyVoid/Multi-Currency-Trade-Financial-Analyzer)** — Measures cross-border trade profitability after foreign exchange conversion across multi-currency operations.

---

## License

The files in this repository are licensed under the **Apache License 2.0**.

You are free to use, modify, distribute, and build upon repository materials covered by this license in accordance with the terms of the Apache License 2.0. See the [LICENSE](LICENSE) file for the complete license text. If packaged Excel deliverables downloaded via external store listings specify additional or separate terms, refer to the license documentation included with that package.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your e-commerce profitability reviews clearer, smoother, and more rewarding.
