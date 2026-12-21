# Order Fulfillment Bottleneck Analysis: AdventureWorks 2022 (Tableau + Power BI)

> **Business question:** How can AdventureWorks optimize its order fulfillment process to protect revenue, margins, and delivery reliability?

Group final project for **Data Visualization (M.S. Business Analytics, Stony Brook University), Fall 2026**.
**Authors:** Jessica, Xueqian (Allen) Liu, Blaise, Hao Li.
**My role:** production-bottleneck analysis and the Power BI dashboard.

**Audience:** Operations Management & Supply Chain leadership
**Stack:** Tableau · Power BI · AdventureWorks 2022 sample database (11 tables)

---

## Executive summary
AdventureWorks is losing sales and missing delivery dates because of **internal operational bottlenecks, not shipping costs or vendor delays**.

| Area | Finding |
|---|---|
| **Inventory** | Top-selling bikes drive **31.8% of revenue** but hold only 1–3 months of stock, while slow movers sit for 3+ months |
| **Production** | Vendors and customer shipping run **5 days ahead of plan**, but production takes **15.5 days vs. an 11-day plan** (49% of total cycle time). Subassembly and Final Assembly run **at or above 100% capacity**, and **42%** of top-seller work orders finish late |
| **Quality** | All 10 highest-scrap parts go into top-selling bikes, scrapping at up to **0.80%**, nearly 3× the 0.28% company average |
| **Delivery** | Freight is flat as a share of revenue across regions (**~3% cargo, 2.5% truck**), so shipping isn't where margin leaks |

**Recommendation: a phased 180-day plan.** Rebalance safety stock toward top sellers (0–60 days), audit high-scrap parts and suppliers (0–90 days), fix assembly scheduling and capacity (90–180 days), and keep current carrier contracts.

---

## Tableau executive dashboard
One screen, organized like the order lifecycle (**Inventory → Production → Quality → Delivery**). Top sellers are red on every chart, and every title states the finding. Clicking a product filters the production and delivery charts.

![Tableau executive dashboard](images/01_tableau_executive_dashboard.png)

## Power BI operations review (my component)
A drill-down that complements the Tableau story on the production side:
- **KPI tiles:** late work orders, assembly utilization, units rejected, pending POs
- **Inventory risk:** days of stock on hand vs. vendor lead time for top bought items
- **Manufacturing bottleneck:** station utilization heatmap (red = over 100% of available hours) and assembly volume vs. capacity by month
- A month slicer and cross-filtering for self-service investigation

![Power BI operations review](images/02_powerbi_operations_review.png)

## Design iteration
The first drafts answered "what" but not "so what". The redesign:
- Turned chart titles into **insight statements** ("Subassembly and Final Assembly are the constraint…")
- Reserved **red for exceptions only**, with blue/neutral for normal
- Replaced 100%-stacked bars with **zero-baseline bars** and added reference lines (plan, company average)
- Grouped content into tiers: KPIs → inventory & vendor risk → manufacturing bottleneck

| First draft | Final |
|---|---|
| ![Power BI first draft](images/03_powerbi_first_draft.png) | ![Power BI final](images/02_powerbi_operations_review.png) |
| ![Tableau first draft](images/04_tableau_first_draft.png) | ![Tableau final](images/01_tableau_executive_dashboard.png) |

## Exploratory analysis
| Stage delay vs. plan | Top sellers vs. stock | Freight by region |
|---|---|---|
| ![](images/05_explore_stage_delay_vs_plan.png) | ![](images/05_explore_top_sellers_vs_stock.png) | ![](images/05_explore_freight_by_region.png) |

## Data & method
- **11 tables** across Sales & Territory, Inventory, Production (WorkOrder, WorkOrderRouting) and Purchasing & Shipping
- **12-month window** (mid-2013 to mid-2014) for a consistent comparison
- **Top-10 sellers** scoped to manufactured bikes, so sales link directly to work orders and scrap
- **Normalized metrics:** freight as % of revenue, station load as % of available hours, vendor rejects kept separate from internal scrap

**Limitations:** the schema doesn't link individual late work orders to specific scrap events, inventory is a single snapshot rather than daily movement, and the data covers 2012–2014 only.
