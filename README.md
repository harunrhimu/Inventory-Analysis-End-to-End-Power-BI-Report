<div align="center">

# Inventory Analysis — End-to-End Power BI Report

**6 raw CSVs → Power Query star schema → 89 documented DAX measures → a 4-page executive report**

[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=flat-square&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![PBIP](https://img.shields.io/badge/format-PBIP%20%2F%20PBIR-205072?style=flat-square)](https://learn.microsoft.com/power-bi/developer/projects/projects-overview)
[![TMDL](https://img.shields.io/badge/model-TMDL-329D9C?style=flat-square)](https://learn.microsoft.com/analysis-services/tmdl/tmdl-overview)
[![DAX](https://img.shields.io/badge/DAX-89%20measures-56C596?style=flat-square)](https://learn.microsoft.com/dax/)
[![Power Query](https://img.shields.io/badge/Power%20Query-M-2A7C8C?style=flat-square)](https://learn.microsoft.com/powerquery-m/)
[![Star schema](https://img.shields.io/badge/schema-4%20dim%20%C2%B7%205%20fact-205072?style=flat-square)](#6--the-model)
[![Rows](https://img.shields.io/badge/source-3.87M%20rows%20%C2%B7%20570%20MB-7BE495?style=flat-square)](#1--the-problem)
![Numbers verified](https://img.shields.io/badge/every%20number-recomputed%20from%20source-00B53F?style=flat-square)

</div>

![Inventory Health — the landing page](assets/01-inventory-health.png)

> ### Inventory turns 4.20x a year. That headline hides $30,223,350 — 37.9% of closing stock value — that is not turning at all.
>
> $26.8M sits past 180 days of supply and a further $3.5M showed zero depletion across the whole of 2016. The average is healthy; the tail is where the money is.

### At a glance

| | | | |
|---|---|---|---|
| **$79,704,851**<br>closing inventory value | **4.20x**<br>annual turnover | **54.2 days**<br>of supply | **87.1%**<br>sell-through |
| **$30,223,350**<br>capital at risk (37.9%) | **276,389**<br>SKU-stores modelled | **3,869,871**<br>source rows across 6 files | **80 · 132 · 12,261**<br>stores · vendors · brands |

### What this demonstrates

**Data modelling** &nbsp;`star schema` `conformed dimensions` `fact grain design` `role-playing dates` `inactive relationships` `deliberate non-relationships`

**Power Query (M)** &nbsp;`shared queries` `parameterised source` `union key spine` `left-join fallback chains` `derived measures at row grain` `partition filters`

**DAX** &nbsp;`calculation groups` `format-string expressions` `RANKX over the right grain` `polarity-aware variance` `ratio vs percentage discipline` `89 documented measures`

**Data quality forensics** &nbsp;`truncation detection` `coverage profiling` `key-spine reconstruction` `identity-based derivation` `counterfactual validation`

**Report engineering** &nbsp;`PBIP / PBIR source control` `pixel-grid chassis` `custom theme layering` `conditional formatting rules` `WCAG-aware palette`

**Judgement** &nbsp;`stating what a number cannot support` `refusing a plausible-but-wrong metric` `documenting the trap in the artifact`

<details>
<summary><b>The same thing in prose</b></summary>

<br>

The interesting part of this project is not that it produced a four-page dashboard. It is that the source data was broken in a way that would have produced a confident, wrong answer, and the fix was a modelling decision rather than a data-cleaning one.

The sales file was truncated at exactly the Excel worksheet row ceiling — 1,048,575 rows — and stops on 24 February 2016, while purchases and the inventory snapshots cover all twelve months. Dividing two months of cost of goods by twelve months of average inventory gives an inventory turnover of roughly 0.3 and a days-of-supply figure in the hundreds. Both numbers look like precise measurements. Both are artifacts of a file someone re-saved in Excel.

The obvious response is to go and find the untruncated file. That was not available, so the model instead derives full-year movement from the inventory identity — opening stock plus receipts minus closing stock — which uses only the two complete sources and never touches the sales file at all. That single decision is what makes the report's headline figures trustworthy, and it carries its own trade: the resulting number is *depletion*, which absorbs shrinkage and adjustments alongside genuine sales. That trade is stated on the measure itself, not buried in a document.

The second decision of consequence is the key spine of the pre-aggregated fact. Keying it off the closing snapshot alone — the intuitive choice — silently drops 51,900 SKU-stores, $21.1M of cost of goods and 50,368 stockouts, because a SKU that sells out completely has no closing row at all rather than a closing row of zero. The fix is a three-way union.

Everything else — the calculation group, the pixel-grid chassis, the polarity-aware variance badges — is craft. These two decisions are the project.

</details>

### Contents

1. [**The problem**](#1--the-problem) — the eight business questions, what was wrong with the data, and the "missing" rows that turned out to be real
2. [**Tools**](#2--tools) — what each layer is built with, and why the file format matters more than it looks
3. [**Architecture**](#3--architecture) — the full pipeline from six flat files to sixty visuals
4. [**Findings**](#4--findings) — the causal chain from a broken input to a recommendation · **start here if you read one section**
5. [**Transformations**](#5--transformations) — the six Power Query steps that decide every number downstream
6. [**The model**](#6--the-model) — the star schema before, after, and what changed between them
7. [**The logic layer**](#7--the-logic-layer) — one calculation group instead of twenty-four copied measures
8. [**Design system**](#8--design-system) — the chassis, the palette, and three colour bugs found while applying it
9. [**The output, page by page**](#9--the-output-page-by-page) — what each of the four pages answers and how

---

## 1 · The problem

An inventory business wants to know whether its working capital is working. That decomposes into eight questions, each of which needs a different fact table at a different grain.

| # | Question | Answered on | Built from |
|---|---|---|---|
| 1 | What is stock worth, and how fast does it turn? | Inventory Health | `Ending Inventory Value` · `Inventory Turnover` |
| 2 | How long would today's stock last at the current run rate? | Inventory Health | `Days of Supply` |
| 3 | Is the business selling what it buys? | Inventory Health | `Sell-Through %` |
| 4 | What margin does the stock earn? | Inventory Health | `Gross Margin %` · `Gross Profit` |
| 5 | Where is capital trapped — dead, slow, or overstocked? | Where Capital Is Trapped | `Dead Stock Value` · `Overstock Value` · `Capital at Risk` |
| 6 | Which SKUs stocked out while still selling? | Where Capital Is Trapped | `Stockout SKUs` |
| 7 | Which stores and vendors turn stock best, and at what freight cost? | Store &amp; Vendor Scorecard | `Store Turnover Rank` · `Freight % of Spend` |
| 8 | What is the full profile of one SKU? | Product Detail | the drillthrough set |

### What was wrong with the data

Every one of these was found by profiling the CSVs, not by being told.

| | Problem | Evidence | What it does if you ignore it |
|---|---|---|---|
| 🔴 | **The sales file is truncated** | Exactly **1,048,575** data rows — the Excel worksheet ceiling — and the last `SalesDate` is 2016-02-24 | Two months of COGS divided by twelve months of average inventory. Turnover reads ≈0.3 instead of 4.20x and days of supply reads in the hundreds. Both look like measurements. |
| 🔴 | **February is a biased fragment, not a partial month** | 110,979 February rows, but only **11 of 79 stores** | Any store or vendor comparison including February is wrong by roughly a factor of seven, and nothing on the page would say so |
| 🔴 | **The closing snapshot is not the population** | **51,900** SKU-stores appear in the opening snapshot or the purchase ledger but have **no closing row** | $21.1M of cost of goods disappears and 50,368 stockouts become invisible |
| 🟠 | **No 2016 cost file exists** | The only price source is `2017PurchasePricesDec.csv`, a December **2017** list | COGS must be approximated with next-year list prices. Margin is directional, not exact |
| 🟠 | **City is not unique per store** | 7 cities hold 2–4 stores each — HORNSEY and MOUNTMEND have 4, EANVERNESS 3 | Grouping or ranking on City merges **12 of 80** stores into their neighbours |
| 🟡 | **`VendorName` is padded** | Trailing spaces throughout both source files | The vendor dimension splits into duplicate rows for the same vendor |
| 🟡 | **Purchases carry four dates** | `PODate`, `ReceivingDate`, `InvoiceDate`, `PayDate` | Choosing the wrong one shifts spend by 7.6 days on average, or 52.2 if you pick `PayDate` |
| 🟡 | **There is no prior year** | The data spans Dec-2015 to Dec-2016 only | Every year-over-year comparison returns blank. The report compares H1 to H2 instead, and says so |

### The "missing" data that was real data

The most expensive mistake available here is treating absence as nothing. It is not — it is a *specific* something.

| What it looked like | What it actually was | Rows | The proof |
|---|---|---|---|
| SKU-stores missing from the closing snapshot | Stock bought during 2016 and **sold out completely** before 31 December | **32,906** | They carry 2016 purchase lines totalling **$13,725,050** |
| SKU-stores in the opening snapshot but not the closing, never repurchased | Stock held at the open and **fully depleted** through the year | **18,994** | Their `BegInv` on-hand is greater than zero |
| A stockout count that looked reassuringly small | **50,368 stockouts** hidden by the key spine | 5,713 visible vs **56,081** real | A SKU that sells out has *no closing row*, not a closing row of `0` — so the "on hand = 0" test never fires |
| Cost of goods that reconciled to nothing | **$21,057,553** of COGS dropped on the floor | — | Counterfactual: rebuild the fact on the closing snapshot alone and COGS falls from $310,344,546 to $289,286,993 |

The last row is the argument for the union key spine in one line: the intuitive design does not fail loudly, it fails by 6.8%, in a direction that flatters every ratio built on top of it.

> **About the data.** A public retail inventory case study — a wine and spirits retailer across 80 stores for calendar 2016, with store, city and vendor names pseudonymised at source. No client or proprietary data is involved. The six CSVs total 570 MB and are not included in this repository; the model reads them through a `SourceFolder` parameter.

---

## 2 · Tools

![The stack](assets/tools.svg)

**Why the format choice matters more than it looks.** A `.pbix` is a zip you cannot diff. This project is stored as **PBIP** — the model as TMDL, the report as PBIR — so every table, measure and visual is a text file. That means a measure change shows up in a pull request as three changed lines instead of "binary file modified", a colleague can review DAX without opening Power BI Desktop, and a broken visual can be fixed in a text editor.

The cost is real and worth naming: PBIR is stricter than the Desktop UI. Formatting objects are per-visual-type, so applying an axis property to a donut fails validation with `FORMATTING_OBJECT_UNKNOWN` rather than being quietly ignored. Several visuals in this report were rebuilt because of that. You trade forgiveness for reviewability.

<details>
<summary><b>What each layer actually does</b></summary>

<br>

| Layer | Job |
|---|---|
| **Power Query (M)** | 11 queries — one text parameter, one shared query, nine table queries. All shaping happens here, not in DAX: the SKU-store aggregation, the union key spine, the inventory identity and the price fallback chain are all resolved at load time |
| **TMDL** | 11 tables, 17 relationships, 89 measures and 1 calculation group as plain text, one file per table. Every measure carries a description, several of which encode the trap that was hit while writing it |
| **DAX** | 38 base measures + 51 thin wrappers + 11 calculation items. The wrappers hold no logic of their own — they exist only because a card reference label binds to a measure, not to a calculation item |
| **PBIR** | 4 pages, 60 visuals, one JSON file per visual, on a fixed 1920 × 1080 pixel grid |
| **JSON theme** | `CY26SU05` as the base with `Inventory-Palette.json` layered over it, so legend-driven multi-series charts cycle the project palette instead of the stock blues |
| **Python** | Reimplements the Power Query logic independently and recomputes every figure in this README straight from the CSVs, so the documentation cannot drift from the data |

</details>

---

## 3 · Architecture

![Pipeline architecture](assets/architecture.svg)

Six flat files totalling 570 MB and 3,869,871 rows reduce to a star schema whose largest analytical fact is only 276,389 rows, because the SKU-store aggregation happens in Power Query rather than in DAX. The one asymmetry that shapes everything downstream is at the far left: purchases and inventory snapshots cover all twelve months of 2016, and sales cover one.

---

## 4 · Findings

![The causal chain](assets/findings.svg)

| Finding | Evidence | So what |
|---|---|---|
| The sales file cannot measure the year | Exactly 1,048,575 rows — the Excel ceiling — ending 24 Feb 2016; February holds 11 of 79 stores | Every full-year figure must come from somewhere else, or be wrong |
| Full-year movement is recoverable without it | 4,219,275 + 33,584,377 − 4,885,776 = **32,917,876 units** depleted, from two complete sources | Turnover, days of supply and sell-through become trustworthy; the cost is that the figure is depletion, not sales |
| The headline is healthy | COGS $310,344,546 ÷ average inventory $73,926,741 = **4.20x**; 54.2 days; 87.1% sell-through | On these three numbers the business turns its stock every eight weeks |
| The average conceals the tail | SKU-store days of supply: median 59 · p90 431 · p99 3,285 · max 43,435; 2,508 hold over ten years of cover | The mean is not the message. A single turnover KPI would have ended the analysis here |
| $30.2M is not turning | Overstock $26,764,857 (33.6%) + dead $3,458,493 (4.3%) = **37.9% of closing value** | More than a third of the money on the shelf is idle |
| It is concentrated, not spread | 5 of 80 stores hold 40.7% of dead stock; 5,788 dead and 62,665 overstocked SKU-stores out of 276,389 | This is a short list to act on, not a portfolio-wide problem |
| Wine is disproportionately responsible | Wine is **42.6%** of closing stock value but **65.9%** of dead stock — $2,278,048 vs $1,180,445 for spirits | The highest-yield place to cut buying is identifiable by product class alone |
| Freight cannot discriminate between vendors | 0.457%–0.536% across all 126 active vendors — an 0.08pp spread | Freight is allocated proportionally at the header. Do not build a vendor negotiation on it |
| The key spine is the hinge of the whole model | Closing-snapshot-only spine: COGS $289,286,993 vs $310,344,546 — a **6.8%** understatement, plus 50,368 hidden stockouts | The intuitive design fails quietly and in a flattering direction. This is the finding a reviewer should test first |

**Recommendation.** Manage the tail, not the headline. Clearing 20% of the 365+ day band alone releases **$2.9M** of working capital against a 2016 purchase spend of $321.9M — and the wine book is where to start, being 43% of the money on the shelf and 66% of the money that never moved.

---

## 5 · Transformations

![Six transformations](assets/transformations.svg)

Six steps. Three of them (3, 5 and 6) are load-bearing for each other — remove any one and the headline turnover figure changes.

### Step 1 — Two snapshots become one dated fact

| | |
|---|---|
| **Problem** | The opening and closing inventory files were joined on a text column built by concatenating `startDate` and `endDate`. A text date cannot join a date dimension, so the original report's date slicer filtered strings. |
| **Action** | Append both files in a single shared query, tagging each with a real `SnapshotDate` (date type) and a `SnapshotType` of `Beginning` or `Ending`. |
| **Result** | **431,018 rows** — 206,529 opening at 1 Jan, 224,489 closing at 31 Dec — with a genuine date key. One query now feeds `Fact_Inventory`, `Dim_Store` and `Fact_StockItem`, so the files are read once instead of three times. |

<details>
<summary><b>The M</b></summary>

```m
let
    BegSrc = Csv.Document(File.Contents(SourceFolder & "\BegInvFINAL12312016.csv"), [Delimiter=",", Columns=9, Encoding=1252, QuoteStyle=QuoteStyle.Csv]),
    BegHdr = Table.PromoteHeaders(BegSrc, [PromoteAllScalars=true]),
    BegTyp = Table.TransformColumnTypes(BegHdr, {{"InventoryId", type text}, {"Store", Int64.Type}, {"City", type text}, {"Brand", Int64.Type}, {"Description", type text}, {"Size", type text}, {"onHand", Int64.Type}, {"Price", type number}, {"startDate", type date}}),
    BegRen = Table.RenameColumns(BegTyp, {{"startDate", "SnapshotDate"}}),
    BegTag = Table.AddColumn(BegRen, "SnapshotType", each "Beginning", type text),
    // ... the Ending snapshot is read identically, renaming endDate -> SnapshotDate
    Combined = Table.Combine({BegTag, EndTag})
in
    Combined
```

</details>

### Step 2 — Purchases move from invoice header to purchase line

| | |
|---|---|
| **Problem** | The original model loaded `InvoicePurchases12312016.csv` — 5,543 invoice headers — as its purchase table. Headers carry a vendor and a total but no product and no store, so $321,900,766 of spend could not be attributed to anything. |
| **Action** | Load `PurchasesFINAL12312016.csv` at line level as `Fact_Purchases`. Retain the headers as `Fact_InvoiceHeader` for exactly one column: `Freight`, which has no line-level equivalent. |
| **Result** | **2,372,474 purchase lines** carrying the identical **$321,900,765.53** — the two files reconcile to the cent — but now sliceable by store, brand and vendor. The stated cost: freight remains at header grain forever and can never be split by product or store. That is disclosed on the `Freight % of Spend` measure. |

### Step 3 — The key spine becomes a three-way union

| | |
|---|---|
| **Problem** | Building the SKU-store fact off the closing snapshot gives 224,489 rows and feels complete. It is not. A SKU that sold out entirely during 2016 has **no closing row at all** — not a closing row of zero — so it vanishes, taking its cost of goods and its stockout with it. |
| **Action** | Build the key spine as the distinct union of `InventoryId` across the closing snapshot, the opening snapshot **and** the purchase ledger, then left-join every source onto that spine. |
| **Result** | **276,389 SKU-stores.** Recovers 51,900 rows, **$21,057,553** of COGS and **50,368** previously invisible stockouts. Of the recovered rows, 32,906 were bought and fully depleted within the year; 18,994 opened with stock and sold through without being repurchased. |

<details>
<summary><b>The M</b></summary>

```m
// ---- key spine: the union of every SKU-store seen in ANY source, not just the closing
// snapshot. 32,906 SKU-stores were purchased during 2016 and fully depleted before 31 Dec,
// so they have no closing row. Starting from EndInv alone dropped them, losing $13.7M of
// COGS and - worse - hiding the true stockouts, since a SKU that sells out entirely has no
// closing row at all rather than a closing row of zero.
KeyEnd = Table.SelectColumns(EndRows, {"InventoryId", "Store", "Brand"}),
KeyBeg = Table.SelectColumns(BegRows, {"InventoryId", "Store", "Brand"}),
KeyPur = Table.SelectColumns(PurTyp,  {"InventoryId", "Store", "Brand"}),
Keys   = Table.Distinct(Table.Combine({KeyEnd, KeyBeg, KeyPur}), {"InventoryId"}),

J0 = Table.ExpandTableColumn(Table.NestedJoin(Keys, {"InventoryId"}, EndSel,   {"InventoryId"}, "e", JoinKind.LeftOuter), "e", {"EndOnHand", "EndPrice"}),
J1 = Table.ExpandTableColumn(Table.NestedJoin(J0,   {"InventoryId"}, BegSel,   {"InventoryId"}, "b", JoinKind.LeftOuter), "b", {"BegOnHand", "BegPrice"}),
J2 = Table.ExpandTableColumn(Table.NestedJoin(J1,   {"InventoryId"}, SalesAgg, {"InventoryId"}, "s", JoinKind.LeftOuter), "s", {"UnitsSold", "SalesDollars"}),
J3 = Table.ExpandTableColumn(Table.NestedJoin(J2,   {"InventoryId"}, PurAgg,   {"InventoryId"}, "p", JoinKind.LeftOuter), "p", {"UnitsPurchased", "PurchaseDollars"}),
```

Every join is `LeftOuter` onto the spine, never `Inner`. An inner join at `J0` would reintroduce exactly the 51,900 rows this step exists to keep.

</details>

### Step 4 — The truncation is quarantined, not patched

| | |
|---|---|
| **Problem** | `SalesFINAL12312016.csv` holds exactly 1,048,575 data rows and stops on 24 February 2016. January is complete — 31 of 31 days, 79 of 79 stores. February holds 110,979 rows from **11 stores of 79**. |
| **Action** | Filter the partition to January 2016 only, and label every sales-derived measure as a single-month figure in its description. |
| **Result** | **937,596 rows kept, 110,979 dropped.** One clean month beats two dirty ones: keeping the February fragment would have skewed every store and vendor comparison by roughly seven-fold, invisibly. The cost is that `Total Sales $`, `Units Sold`, `Gross Profit` and `Gross Margin %` are all one-month figures and can never be compared with the full-year measures beside them. |

<details>
<summary><b>The M</b></summary>

```m
// The source file is truncated at the Excel row ceiling (1,048,575 rows). January is
// complete - 31 days, all 79 stores - but February holds only 11 of 79 stores, so any
// store or vendor comparison including it is silently biased. Restrict to January and
// treat every sales-derived measure as a single-month figure.
JanuaryOnly = Table.SelectRows(Typed, each Date.Year([SalesDate]) = 2016 and Date.Month([SalesDate]) = 1)
```

</details>

### Step 5 — Movement comes from the inventory identity, not the sales file

| | |
|---|---|
| **Problem** | Turnover, days of supply and sell-through all need a full-year movement figure. The only movement source in the data is the sales file, and it covers one month. |
| **Action** | Derive movement at SKU-store grain from the inventory identity — opening on hand **+** units received **−** closing on hand — using only the two complete sources. Floor it at zero, because a handful of SKUs close higher than opening plus receipts (source noise) and would otherwise read as negative movement. |
| **Result** | **32,917,876 units depleted** across all twelve months (4,219,275 + 33,584,377 − 4,885,776), and **$310,344,546** of cost of goods. The cost, stated on the measure in capitals: *this is depletion, not units sold.* It absorbs shrinkage, wastage and stock adjustments alongside genuine sales. It is the honest full-year figure this dataset can support, and it is not the same thing as sales. |

<details>
<summary><b>The M and the DAX it feeds</b></summary>

```m
// ---- inventory identity: units that left the shelf across the whole of 2016.
// opening + received - closing. Complete-data only: it never touches the
// truncated sales file. Floored at 0.
Implied = Table.AddColumn(BegVal, "ImpliedUnitsDepleted",
    each let r = [BegOnHand] + [UnitsPurchased] - [EndOnHand] in if r < 0 then 0 else r, Int64.Type),
ImpCOGS = Table.AddColumn(Implied, "ImpliedCOGS", each [BegInventoryValue] + [PurchaseDollars] - [EndInventoryValue], type number),
DOS     = Table.AddColumn(ImpCOGS, "DaysOfSupply", each if [ImpliedUnitsDepleted] <= 0 then null else [EndOnHand] * 365 / [ImpliedUnitsDepleted], type number),
```

Computing `ImpliedCOGS` at row grain rather than as a DAX expression is what makes it aggregate correctly by store, vendor, product class and brand — the identity is not additive if you apply it to already-summed totals.

```dax
Inventory Turnover = DIVIDE ( [COGS], [Average Inventory Value] )       // 4.20x
Days of Supply     = DIVIDE ( [Total On Hand] * 365, [Implied Units Depleted] )   // 54.2
Sell-Through %     = DIVIDE ( [Implied Units Depleted], [Beginning Units] + [Units Received] )  // 87.1%
```

</details>

### Step 6 — Price resolution gets a fallback chain

| | |
|---|---|
| **Problem** | Step 3 recovers 32,906 SKU-stores that have no closing row — and therefore no closing price. Valued at the closing price alone, their opening stock and their cost of goods both collapse to zero, so step 3 would recover the rows but not the dollars. |
| **Action** | Resolve unit price down a chain: closing snapshot price → opening snapshot price → the Dec-2017 list price → 0. |
| **Result** | **0 of 276,389 rows left unvalued.** Verified by counting rows where all three sources are null: zero. |

<details>
<summary><b>The M</b></summary>

```m
// unit price: closing snapshot first, then opening, then the list price. A SKU that fully
// depleted has no closing price, so without the fallback its opening stock would value at zero.
Filled = Table.AddColumn(Zeroed, "Price",
    each if [EndPrice] <> null then [EndPrice]
    else if [BegPrice] <> null then [BegPrice]
    else if [ListPrice] <> null then [ListPrice]
    else 0, type number),
```

</details>

---

## 6 · The model

### Before

![The model before the rebuild](assets/data-model-before.svg)

Two real tables, four auto-generated date tables, three relationships — all three pointing at auto-date tables rather than a dimension. The two largest source files, holding 3.3M rows of transactional detail, were never loaded at all.

### After

![The star schema](assets/data-model.svg)

The one thing worth pausing on is the table with **no** line to `Dim_Date`. `Fact_StockItem` holds whole-year quantities by construction. Joining it to a date and letting a slicer cut it would return a smaller number that still looks like an annual figure — so the relationship is deliberately absent, which makes that mistake impossible rather than merely discouraged.

That choice has a price, and it is worth naming: nine measures built on that table — days of supply, dead stock, overstock, stockouts, capital at risk and the rest — cannot carry a period-over-period comparison, because an annual fact has no prior month to compare against. They are whole-year positions, and the report reads them as such.

### What changed

![Before and after](assets/before-after.svg)

The last five rows are the ones that matter. The original report was not merely thin — four of its five KPI cards were confidently wrong. `Inventory Turnover` was defined as purchase spend divided by stock value, which is a buy-to-hold ratio, not turns. `Inventory Value` and `Total On Hand` summed the opening and closing snapshots together. `Total Price` added up 431,018 unit prices. Nothing on the page indicated any of this.

---

## 7 · The logic layer

![The logic layer](assets/logic-layer.svg)

<details>
<summary><b>Representative DAX</b></summary>

<br>

**The calculation group.** One definition serves every measure in the model.

```dax
/// Current minus prior month. For ratio measures this is a percentage-POINT delta.
calculationItem 'MoM Var' =
        VAR __Cur   = SELECTEDMEASURE ()
        VAR __Prior = CALCULATE ( SELECTEDMEASURE (), DATEADD ( 'Dim_Date'[Date], -1, MONTH ) )
        RETURN
            IF ( NOT ISBLANK ( __Cur ) || NOT ISBLANK ( __Prior ), __Cur - __Prior )
    formatStringDefinition = SELECTEDMEASUREFORMATSTRING()

/// Arrow + percent as text, for the card reference-label badge. BLANK when there is no
/// prior value, so the badge disappears rather than showing a fake 0%.
calculationItem 'MoM Var % Label' =
        VAR __Pct = DIVIDE ( __Cur - __Prior, ABS ( __Prior ) )
        RETURN
            IF ( ISBLANK ( __Pct ), BLANK (),
                 IF ( __Pct >= 0, UNICHAR ( 9650 ), UNICHAR ( 9660 ) ) & " " & FORMAT ( ABS ( __Pct ), "0.0%" ) )
```

`ABS` in the denominator is not decoration — without it a negative base flips the sign of the variance and the arrow points the wrong way.

**Ranking at the right grain.** The comment is half the measure.

```dax
/// Store rank by full-year inventory turnover, best = 1. Ranks over [Store Name], NOT [City]:
/// 7 cities hold more than one store, and ranking on City silently merged 12 stores into 5
/// rank slots. This is a whole-year figure - StockItem is not date-related, so it cannot be
/// split by half-year.
Store Turnover Rank =
    IF ( NOT ISBLANK ( [COGS] ),
         RANKX ( ALLSELECTED ( Dim_Store[Store Name] ), [Inventory Turnover], , DESC, DENSE ) )
```

**Retargeting a measure when the data will not support it.** The H1-vs-H2 slope needs a metric that is genuinely date-sliceable. Turnover is not, because it comes from the date-blind fact. Purchases are.

```dax
/// Positive means the store climbed the purchase-spend ranking between the first and second
/// half of 2016. Retargeted from turnover to purchasing: turnover is now a whole-year figure
/// that cannot be halved, whereas purchases carry a real monthly grain.
Rank Shift H1 to H2 =
    VAR RankH1 = CALCULATE ( [Store Purchase Rank], 'Dim_Date'[Half] = "H1" )
    VAR RankH2 = CALCULATE ( [Store Purchase Rank], 'Dim_Date'[Half] = "H2" )
    RETURN IF ( NOT ISBLANK ( RankH1 ) && NOT ISBLANK ( RankH2 ), RankH1 - RankH2 )
```

Verified output: **WINTERVALE #19 climbed from #58 to #26 on purchase spend between H1 and H2 (+32 places)**.

**Matching the cost basis to the revenue period.** Two COGS measures exist deliberately.

```dax
/// FULL-YEAR cost of goods depleted, from the inventory identity. Complete data - it never
/// touches the truncated sales file. Do NOT use it against January revenue.
COGS = SUM ( Fact_StockItem[ImpliedCOGS] )                                    // $310,344,546

/// JANUARY-ONLY cost of goods sold, matched to January revenue so margin is like-for-like.
COGS (Jan Actual) = SUMX ( Fact_Sales, Fact_Sales[SalesQuantity] * RELATED ( Dim_Product[Purchase Price] ) )   // $20,049,588

/// Deliberately built on [COGS (Jan Actual)], never on the full-year [COGS] - pairing January
/// revenue with twelve months of cost would understate margin by roughly an order of magnitude.
Gross Margin % = DIVIDE ( [Gross Profit], [Total Sales $] )                    // 32.8%
```

Using the full-year `COGS` here would have produced a gross margin of roughly −940%. It would also have been a single-character mistake.

</details>

---

## 8 · Design system

![The design system](assets/design-system.svg)

---

## 9 · The output, page by page

### 1 · Inventory Health

![Inventory Health](assets/01-inventory-health.png)

> ### "Is our working capital working?"

**Yes, on the average — 4.20x turnover and 54.2 days of supply — but $3,458,493 of stock showed zero depletion across the entire year**, which the KPI strip alone would never surface.

`5-up KPI band` `polarity-aware variance badges` `sequential severity ramp` `top-N ranking` `synced slicers`

<details>
<summary><b>KPIs, charts and the reasoning</b></summary>

<br>

| Visual | Shows | Verified value |
|---|---|---|
| KPI card 1 | `Ending Inventory Value` | $79,704,851 |
| KPI card 2 | `Inventory Turnover` | 4.20x |
| KPI card 3 | `Days of Supply` | 54.2 |
| KPI card 4 | `Gross Margin %` | 32.8% *(January only)* |
| KPI card 5 | `Dead Stock Value` | $3,458,493 |
| Donut | Stock value by days-of-supply band | 31–90 days holds $25,975,491 (32.6%), the largest band |
| Bar | Top 10 brands by gross profit | Capt Morgan Spiced Rum $142,836 on $542,733 of January sales |
| Bar | Dead stock by store | MOUNTMEND #50 $440,321 leads; the top 5 stores hold 40.7% of all dead stock |
| Bar | Gross margin by product class | Wine 39.6%, Spirits 28.6% |

**Why the donut, and why it is coloured that way.** Days of supply is a severity scale, not a set of categories, so the slices run a sequential ramp from pale `#CFF4D2` (healthy) to navy `#1A3F5C` (dead). Red is deliberately excluded — it is reserved entirely for variance badges. A red bar on a stock chart reads as an error rather than as a holding.

**The "Out of stock" slice has no area, and that is correct.** 59,130 SKU-stores ended the year at zero on hand. Zero units times any price is zero value, so the slice is real but invisible on a value chart. The count appears on page 2 instead, where it is measured in SKUs rather than dollars.

**Why `Gross Margin %` sits beside full-year figures.** It is a January measure, deliberately built on `[COGS (Jan Actual)]` rather than the full-year `[COGS]`, so both sides of the ratio come from the same month. Pairing January revenue with twelve months of cost would have understated margin by roughly an order of magnitude.

</details>

### 2 · Where Capital Is Trapped

![Where Capital Is Trapped](assets/02-where-capital-is-trapped.png)

> ### "Which stock is not turning, and where is it?"

**$30,223,350 — 37.9% of closing stock value — is either dead or beyond 180 days of supply, and 40.7% of the dead portion sits in just five stores**, which turns a portfolio-wide number into a short, actionable list.

`quadrant scatter` `banded distribution` `drillthrough table` `pivotTable over tableEx` `three-way slicer header`

<details>
<summary><b>KPIs, charts and the reasoning</b></summary>

<br>

| Visual | Shows | Verified value |
|---|---|---|
| KPI card 1 | `Dead Stock Value` | $3,458,493 — 4.3% of closing value, 5,788 SKU-stores |
| KPI card 2 | `Overstock Value` | $26,764,857 — 33.6%, 62,665 SKU-stores |
| KPI card 3 | `Stockout SKUs` | 56,081 |
| KPI card 4 | `Capital at Risk` | $30,223,350 |
| Column | Stock value by supply band | 31–90d $26.0M · 91–180d $15.6M · 365+d $14.7M · 181–365d $12.1M · 0–30d $7.9M · dead $3.5M |
| Bar | Dead stock by class | Wine $2,278,048 · Spirits $1,180,445 |
| Table | Trapped SKUs, ranked | Total row reconciles to $79,704,851 and 54.2 days |

**The definitions, because thresholds are choices.** *Dead* is on-hand greater than zero with **zero** depletion across the whole of 2016 — held all year, never moved. *Overstock* is stock that did move but still carries more than **180 days** of cover at year end. *Stockout* is a SKU-store that ended at zero on hand **despite having moved stock** during the year — demand that outran replenishment, not a discontinued line. All three are annual by construction and cannot be sliced by date.

**Why `pivotTable` and not `tableEx`.** A `tableEx` with mixed dimensions and measures renders its headers and then no rows — a documented PBIR failure mode. Dimensions in Rows and measures in Values on a `pivotTable` renders correctly.

**The quadrant scatter's long tail is the data, not a scaling error.** Its x-axis reaches 140,000 days of supply because 2,508 SKU-stores genuinely hold over ten years of cover — the p99 is 3,285 days and the maximum is 43,435. The distribution is that skewed, which is itself the page's argument.

</details>

### 3 · Store &amp; Vendor Scorecard

![Store and Vendor Scorecard](assets/03-store-vendor-scorecard.png)

> ### "Who turns stock, who earns margin, and who moved?"

**Turnover ranges from 6.73x at HARTLEPOOL #58 to 0.21x at PEMBROKE #81 — a 32-fold spread across 80 stores** — but the bottom of that range is an artifact worth knowing about, not a performance failure.

`RANKX over the correct grain` `H1→H2 slope` `vendor matrix` `freight attribution` `derived narrative measure`

<details>
<summary><b>KPIs, charts and the reasoning</b></summary>

<br>

| Visual | Shows | Verified value |
|---|---|---|
| KPI card 1 | `Inventory Turnover` | 4.20x |
| KPI card 2 | `Gross Margin %` | 32.8% *(January only)* |
| KPI card 3 | `Sell-Through %` | 87.1% |
| KPI card 4 | `Freight % of Spend` | 0.5% — $1,640,475 on $321,900,766 |
| Bar | Turnover by store | HARTLEPOOL #58 6.73x · BROMWICH #14 6.38x · GOULCREST #6 6.13x |
| Matrix | Vendor scorecard | MANGO BOTTLING INC 16.44x · ADAMBA IMPORTS 11.25x |

**PEMBROKE #81 is not a badly-run store.** It has **zero** rows in the opening snapshot — it did not exist on 1 January 2016 — and 3,589 rows holding 93,734 units at the close. A store that spent the year building stock rather than turning it will always rank last on an annual turnover measure. This is also why the store dimension holds **80** stores while every sales-derived figure sees 79: PEMBROKE has no sales rows in the January file.

**Freight carries almost no signal, and that is a finding.** Across all 126 active vendors the freight share ranges from 0.457% to 0.536% — a spread of 0.08 percentage points. Freight in this dataset is evidently allocated proportionally at the header, so the vendor freight chart cannot discriminate between suppliers. Worth knowing before anyone builds a negotiation strategy on it.

**Ranking has to happen on `[Store Name]`, never `[City]`.** Seven cities hold between two and four stores, so a City-grained ranking silently merges 12 of the 80 stores into their neighbours — GOULCREST reads 5.77x merged against 6.13x for GOULCREST #6 alone. `[Store Turnover Rank]` therefore ranks over `ALLSELECTED(Dim_Store[Store Name])`, and the measure description says so in capitals.

</details>

### 4 · Product Detail

![Product Detail](assets/04-product-detail.png)

> ### "What is the full profile of one SKU?"

**Purchases run at 2.2–3.4M units a month across the year while measurable sales exist only for January** — which is the truncation made visible as a shape rather than as a footnote.

`SKU identity panel` `purchased-vs-sold flow` `store-level comparison` `price vs cost` `dynamic title measure`

<details>
<summary><b>KPIs, charts and the reasoning</b></summary>

<br>

| Visual | Shows | Verified value (unfiltered) |
|---|---|---|
| KPI card 1 | `Total On Hand` | 4,885,776 units |
| KPI card 2 | `Units Sold` | 2,194,959 *(January only)* |
| KPI card 3 | `Gross Margin %` | 32.8% *(January only)* |
| KPI card 4 | `Days of Supply` | 54.2 |
| Combo | Units purchased vs sold by month | Purchases 2.2M (Jan) rising to 3.4M (Dec); sales exist for January only |
| Bar | On hand vs sold by store | — |
| Bar | Realised sales price by store | $13.60 volume-weighted across January |

**The flow chart is the most honest visual in the report.** Twelve purchase columns and one sales column is exactly what the data is. A reader sees the coverage gap in one glance, without reading a caveat.

**Why this chart shows realised price alone, and not realised price against cost.** The obvious version of this visual puts `[Realised Sales Price]` beside `[Purchase Price]` and calls the gap a margin. It isn't one. Realised price is January revenue divided by January units — volume-weighted, so it tracks what actually sold: high-volume, low-price lines, landing at **$13.60**. `[Purchase Price]` is an unweighted `AVERAGE` across the 12,261-row product dimension, dominated by low-volume premium SKUs, and it does not vary by store at all — every bar would read **$26.49**. Charted together they say "we sell below cost in every store", which is a weighting artefact, not a finding. Until a volume-weighted unit cost exists, the honest chart is the one measure that means what it says.

**The page reads at two grains.** With a brand selected it is a single-SKU profile; unfiltered it shows the portfolio totals — 4,885,776 units on hand, 54.2 days of supply — which is why the KPI values match the landing page exactly.

</details>

---

## Running it

**Prerequisites** — Power BI Desktop, with *File → Options → Preview features → Power BI Project (.pbip) save option* enabled. Then open `Inventory Analysis.pbip`.

```
Inventory Analysis.pbip             open this
Inventory Analysis.SemanticModel/   TMDL  — 11 tables, 17 relationships, 89 measures
Inventory Analysis.Report/          PBIR  — 4 pages, 60 visuals, theme and background
assets/                             diagrams and page captures
```

The six source CSVs total 570 MB and are not in this repository — four of them exceed GitHub's 100 MB per-file limit. Point the model at your own copy by editing one line in `Inventory Analysis.SemanticModel/definition/expressions.tmdl`:

```m
expression SourceFolder = "H:\Data Analyst\inventory Dataset"
    meta [IsParameterQuery=true, Type="Text", IsParameterQueryRequired=true]
```

Set that string to the folder holding `PurchasesFINAL12312016.csv`, `SalesFINAL12312016.csv`, `EndInvFINAL12312016.csv`, `BegInvFINAL12312016.csv`, `2017PurchasePricesDec.csv` and `InvoicePurchases12312016.csv`, then run a full refresh. There are no other hard-coded paths in the model.

One warning worth repeating: **do not open `SalesFINAL12312016.csv` in Excel.** That is how it came to be truncated at 1,048,575 rows in the first place.

---

<div align="center">

Built by **[harunrhimu](https://github.com/harunrhimu)** · Microsoft Certified: Fabric Analytics Engineer · Power BI Data Analyst

Open to remote BI and analytics engineering work.

</div>
