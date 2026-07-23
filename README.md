# 📦 Brz Ecommerce — Power BI Analytics

> **Analysis of +100,000 orders from a Brazilian marketplace (2016–2018) with interactive visualizations and dynamic dashboards**  
> Tools: Power BI · Power Query · DAX · SQL Server

**Author:** My Project

*Minor update: Project cloned and customized.*

---

## 🏷️ Technologies

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power_Query-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-009688?style=for-the-badge)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)

---

## 🔗 Report Access

| Resource | Link |
|---|---|
| 📊 **Interactive Report** | [View report on Power BI Service](https://app.powerbi.com/view?r=eyJrIjoiYWRkZDZmNWQtZmM1Ni00OTlhLTllMmMtMzMwMjBlYjRkMTg2IiwidCI6IjE4YzQ0ODRlLWFmYjctNGFjYS04NDM1LWZmYzQwOGY0YjE3NiJ9&pageName=7a6c62f682e264b660a5) |
| 📦 **Original Dataset** | [Brazilian E-Commerce — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) |

---

## 📊 Dashboard View

### 💰 Sales Overview — Revenue, Average Ticket, and Key KPIs
![Dashboard Sales](screenshots/Sales_2.jpg)

### 🗺️ Geographic Distribution and Sales Segmentation by Region
![Dashboard Sales 2](screenshots/Sales.jpg)

### 📊 Operational Performance — Satisfaction, Logistics, and Seller Efficiency
![Dashboard Performance](screenshots/Performance.png)

### 🏆 Seller Ranking and Market Concentration Analysis
![Dashboard Performance 2](screenshots/Performance_2.png)

### 📈 Sales Evolution Over Time — Trends, Seasonality, and November Effect
![Historical Sales](screenshots/Sales_History.png)

### 🛍️ Profitability Analysis by Product Category
![Product Category Table](screenshots/Product_Category_Table.png)

### 📦 Product Details — Volume, Price, and Sales Behavior
![Products Table](screenshots/Products_Table.png)

---

### 💰 Sales Overview — Dark Mode
![Dashboard Sales Dark Mode](screenshots/Sales_Dark_Mode.jpg)

### 🗺️ Geographic Distribution and Sales Segmentation — Dark Mode
![Dashboard Sales 2 Dark Mode](screenshots/Sales2_Dark_Mode.jpg)

### 📊 Operational Performance — Dark Mode
![Dashboard Performance Dark Mode](screenshots/Performance_Dark_Mode.jpg)

### 🏆 Seller Ranking and Market Concentration — Dark Mode
![Dashboard Performance 2 Dark Mode](screenshots/Performance_2_Dark_Mode.jpg)

### 📈 Sales Evolution Over Time — Dark Mode
![Historical Sales Dark Mode](screenshots/Sales_History_Dark_Mode.jpg)

### 🛍️ Profitability by Product Category — Dark Mode
![Categories Table Dark Mode](screenshots/Product_Category_Table_Dark_Mode.jpg)

### 📦 Product Details — Dark Mode
![Products Table Dark Mode](screenshots/Products_Table_Dark_Mode.jpg)
---

## 📌 Project Description

This project originates from previous work done in **SQL Server**, where key business questions were resolved through optimized queries and views. That analysis allowed validating data quality, verifying business logic, and ensuring that metrics properly responded to the stated objectives.

Now the project evolves towards **Power BI**, taking advantage of the already designed data model and the queries previously resolved in SQL. The intention is not to repeat the work, but to **enhance it with interactive visualizations and dynamic dashboards** that make the information more accessible to business users.

> 📁 The technical analysis in SQL Server is documented in the complementary repository:  
> **[Brz Ecommerce — SQL Server Analysis](./README_SQL.md)**

### What makes this project special?

The direct connection between **SQL Server and Power BI via ODBC** guarantees that data arrives clean and optimized, avoiding unnecessary transformations. The hybrid star model — with `dim_ordenes_detalles` as the central hub — allows navigating between order metrics and item metrics without duplicating results, while inactive relationships with `USERELATIONSHIP` add flexibility for temporal analysis from multiple date perspectives.

---

## 📑 Table of Contents

### 🧭 Navigation Instructions

- The sections follow the complete flow of the project: **Load → Cleaning → Modeling → Analysis → Conclusions**.
- You can return to the index using `Ctrl+F` and typing **"📑 Table of Contents"**.

---

- [1 — Main KPIs](#1--main-kpis)
- [2 — Project Architecture](#2--project-architecture)
  - [2.1 — Data Load](#21--data-load)
  - [2.2 — Power Query Cleaning](#22--power-query-cleaning)
  - [2.3 — Power BI Modeling](#23--power-bi-modeling)
    - [Model Tables](#model-tables)
    - [Relationships](#relationships)
    - [Calendar Table](#calendar-table)
    - [Adjustments to Reviews and Order Statuses](#adjustments-to-reviews-and-order-statuses)
- [3 — Business Analysis](#3--business-analysis)
  - [3.1 — Customers and Market](#31--customers-and-market)
  - [3.2 — Sales and Products](#32--sales-and-products)
  - [3.3 — Sellers](#33--sellers)
  - [3.4 — Logistics and Deliveries](#34--logistics-and-deliveries)
  - [3.5 — Payments and Billing](#35--payments-and-billing)
  - [3.6 — Customer Satisfaction](#36--customer-satisfaction)
- [4 — Next Steps](#4--next-steps)
- [5 — Final Conclusions](#5--final-conclusions)
- [6 — Repository Structure](#6--repository-structure)
- [7 — Dataset](#7--dataset)
- [Contact](#contact)

---

## 1 — Main KPIs

| Metric | Value |
|---|---|
| 💰 Total Sales | $8,700,000 |
| 👥 Unique Customers | 53,000 |
| 📦 Order Volume | 54,000 |
| 🎫 Average Ticket | $161.07 |
| ✅ SLA Delivery Met | 90.8% (89,944 / 99,000 orders) |
| ⭐ Average Review Score | 4.09 / 5.00 |
| 🏪 Top 10 Seller Concentration | 7.28% of the market |

---

## 2 — Project Architecture

```
SQL Server (Brz_Ecommerce)
        │
        ▼ ODBC Connection + Native SQL
┌─────────────────────────┐
│   POWER QUERY (ETL)     │  ← Cleaning, normalization, and Calendar table
│  dim_ordenes_detalles   │
│  dim_cliente            │
│  dim_vendedores         │
│  dim_productos          │
│  dim_ordenes_pago       │
│  fact_orders_items      │
│  Tabla_Calendario       │
└──────────┬──────────────┘
           │
           ▼
┌─────────────────────────┐
│  DATA MODEL             │  ← Hybrid star model + DAX measures
│  VertiPaq Engine        │  ← Internal analytical engine of Power BI
│  Hub: dim_ord_detalles  │
│  Active relationships   │
│  Inactive relationships │
└──────────┬──────────────┘
           │
           ▼
┌─────────────────────────┐
│  DASHBOARDS             │  ← Interactive visualizations
│  Sales Dashboard        │
│  Performance Dashboard  │
│  Historical Sales       │
│  Product Details        │
│  Category Details       │
└─────────────────────────┘
```

---

### 2.1 — Data Load

- Data was loaded using an **ODBC connection** to SQL Server from the **Brz_Ecommerce** database.
- Data was extracted directly with **pre-optimized SQL queries** (the 6 analytical views from the SQL project), which allowed:
  - Reducing the amount of processing steps in Power BI.
  - Avoiding unnecessary transformations in Power Query.
  - Ensuring data arrives clean and ready for modeling.
- This strategy ensures a more efficient workflow and better model performance.

---

### 2.2 — Power Query Cleaning

- Unnecessary columns were removed to optimize model performance.
- State, city, and product category names were normalized.
- Null values in `seller_id`, product categories, and reviews were reviewed and treated.
- Data types were adjusted:
  - **Dates:** `order_purchase_timestamp`, `order_delivered_customer_date`
  - **Numeric:** `payment_value`, `freight_value`
  - **Text:** `estado`, `ciudad`, `categoria_producto`

---

### 2.3 — Power BI Modeling

The model evolved from a classic star schema to a **hybrid architecture** centered on `dim_ordenes_detalles` as the main hub. This table concentrates customers, sellers, dates, status, and review metrics, avoiding duplications and simplifying the analysis.

#### Model Tables

**🟦 Fact Table — `fact_orders_items`**  
Fact table with granularity per item sold in each order.
- `order_item_id`
- `order_id`
- `customer_id`
- `product_id`
- `seller_id`
- `price`
- `freight_value`
- `shipping_limit_date`

---

**🟩 Central Dimension — `dim_ordenes_detalles`**  
Central hub of the model. Concentrates information on orders, dates, status, and review metrics.
- `order_id`
- `customer_id`
- `seller_id`
- `order_status`
- `fecha_compra`
- `fecha_aprobacion`
- `fecha_entrega_cliente`
- `fecha_entrega_estimada`
- `fecha_envio_transportista`
- `fecha_limite_envio`
- `AvgReviewScore`
- `CountReviews`
- `MaxReviewScore`
- `MinReviewScore`

---

**🟩 Dimension — `dim_cliente`**  
Geographic and demographic customer information.
- `customer_id`
- `customer_unique_id`
- `customer_city`
- `customer_state`
- `customer_zip_code_prefix`
- `geolocation_lat`
- `geolocation_lng`

---

**🟩 Dimension — `dim_vendedores`**  
Seller information.
- `seller_id`
- `seller_city`
- `seller_state`
- `seller_zip_code`

---

**🟩 Dimension — `dim_productos`**  
Product catalog.
- `product_id`
- `product_category`

---

**🟩 Payments — `dim_ordenes_pago`**  
Payment details per order.
- `order_id`
- `payment_sequential`
- `payment_type`
- `payment_value`

---

**📅 Table — `Tabla_Calendario`**  
Date table for temporal analysis and time intelligence.
- `fecha` / `fechask`
- `año` / `mes` / `mescorto`
- `añomes` / `añomescorto`
- `trimestre` / `añotrimestre`
- `semanaAño` / `SemanaMes`
- `cierresemana` / `iniciomes` / `finmes`
- `dia` / `diacorto` / `diaaño` / `diasemana`

---

#### Relationships

**Active relationships (all 1:N):**

- **dim_cliente (1)** → **dim_ordenes_detalles (N)**
- **dim_vendedores (1)** → **dim_ordenes_detalles (N)**
- **dim_productos (1)** → **fact_orders_items (N)**
- **dim_ordenes_detalles (1)** → **fact_orders_items (N)**
- **dim_ordenes_pago (N)** → **dim_ordenes_detalles (1)**
- **Tabla_Calendario (1)** → **dim_ordenes_detalles (N)** — via `fecha_compra`

**Inactive relationships** *(activated with `USERELATIONSHIP` in specific measures)*:
- **dim_cliente (1)** → **fact_orders_items (N)**
- **dim_vendedores (1)** → **fact_orders_items (N)**
- **Tabla_Calendario (1)** → **dim_ordenes_detalles (N)** — via `order_delivered_customer_date`
- **Tabla_Calendario (1)** → **dim_ordenes_detalles (N)** — via `order_approved_at`

---

#### Calendar Table

To enable time intelligence functions (YTD, YoY, MTD), the `Tabla_Calendario` was created in Power Query based on the `fecha_compra` column.

- **Active relationship:** `Tabla_Calendario[Fecha]` → `dim_ordenes_detalles[fecha_compra]`
- Inactive relationships to `order_delivered_customer_date` and `order_approved_at` allow analysis from the delivery or approval perspective using `USERELATIONSHIP`.
- Includes full hierarchies: Year, Quarter, Month, Week, Day, and auxiliary start/end of month columns.

---

#### Adjustments to Reviews and Order Statuses

During modeling, important changes were made to simplify the model and improve readability:

**Centralization of reviews in `dim_ordenes_detalles`:**
- Direct loading of the `db_ordenes_reviews` table was disabled.
- Reviews were grouped by `order_id` and aggregated metrics were calculated:
  - `AvgReviewScore` → Average review score per order.
  - `CountReviews` → Number of reviews per order.
  - `MinReviewScore` / `MaxReviewScore` → Minimum and maximum review per order.
- These columns were integrated into `dim_ordenes_detalles`, avoiding additional relationships and reducing the model's cardinality.

**Handling null values:**
- `null` values were maintained in review metrics so as not to distort averages and sums.
- `null` values allow identifying canceled orders or orders without a review when combined with `order_status`.

**Translation of order statuses (`order_status`):**

| Original Value | Translation |
|---|---|
| `approved` | Approved |
| `canceled` | Canceled |
| `created` | Created |
| `delivered` | Delivered |
| `invoiced` | Invoiced |
| `processing` | Processing |
| `shipped` | Shipped |
| `unavailable` | Unavailable |

---

## 3 — Business Analysis

### 3.1 — Customers and Market

*Analysis of geographic reach and user base expansion.*

**3.1.1 — Concentration by state:**

| State | Unique Customers |
|---|---|
| SP | 40,300 |
| RJ | 12,380 |
| MG | 11,259 |

> **Insight:** The market is strongly led by the southeast region 
> of Brazil. SP concentrates ~42% of total unique customers, followed 
> by RJ and MG. Opportunity for expansion in the north and northeast, regions 
> with low penetration and high potential population.

**3.1.2 — Growth of new customers:**

- 🚀 **Period 2016–2017:** Explosive growth of **13,308.9%** — scaling phase of the marketplace.
- 📈 **Period 2017–2018:** Sustained growth of **20.7%** — sign of market consolidation.

**3.1.3 — Cities with highest sales volume:**

| City | Sales Volume |
|---|---|
| São Paulo | $2,200,000 |
| Rio de Janeiro | $1,160,000 |
| Belo Horizonte | $421,770 |
| Brasília | $354,422 |
| Curitiba | $247,390 |

---

### 3.2 — Sales and Products

*Identification of revenue drivers and consumer preferences.*

**3.2.1 — Categories with highest turnover (Top 5):**

| Category | Units Sold |
|---|---|
| bed_bath_table | 11,115 |
| health_beauty | 9,670 |
| sports_leisure | 8,641 |
| furniture_decor | 8,334 |
| computers_accessories | 7,827 |

**3.2.2 — Average ticket per customer:** $161.07

**3.2.3 — Highest sales value products:**

| Product SKU | Total Sales |
|---|---|
| `bb50f2e236e5eea0100680137654686c` | $63,885.00 |
| `6cdd53843498f92890544667809f1595` | $54,730.20 |
| `d6160fb7873f184099d9bc95e30376af` | $48,899.34 |

**3.2.4 — Seasonality and temporal behavior:**

- **Annual sales peaks:** March to June concentrates the highest transaction volume.
- **Weekly dynamics:** the busiest trading days are Monday through Thursday.
- **The "November Effect":** Fridays in November become the highest sales days and acquire the most new customers, attributed to the impact of **Black Friday**.

> **Operational implication:** Black Friday requires differentiated logistics planning. It is recommended to pre-position inventory and expand capacity the 2 weeks prior to the last Friday of November.

---

### 3.3 — Sellers

*Evaluation of the partner ecosystem and operational efficiency.*

**3.3.1 — Order ranking by seller:**

The leading seller (`id:6560211a19b47992c3666cc44a7e94c0`) manages **1,841 orders**, followed by the second place (`id:4a3ca9315b744ce9f8e9374361493884`) with 1,754.

**3.3.2 — Market concentration level:**

The Top 10 sellers concentrate only **7.28%** of the market.

> **Insight:** Being under 10%, the marketplace demonstrates healthy competitiveness and low dependence on individual sellers. This reduces operational risk and benefits the end consumer.

**3.3.3 — Delivery time performance:**

- **Best seller:** `d13e50eaa47b4cbe9eb81465865d8cfc` with an average delivery of **5 days**.
- **Efficient average:** the best sellers average **6.49 days**, compared to the general average of **12.5 days**.

---

### 3.4 — Logistics and Deliveries

*Analysis of timeline fulfillment and geographic distribution.*

**3.4.1 — Average delivery time by state:**

- **Minimum:** 8.70 days — State **SP**
- **Maximum:** 29.34 days — State **RR**

**3.4.2 — Orders within estimated time (SLA):**

Out of 99,000 total orders, **89,944 (90.8%)** were delivered on time.

**3.4.3 — States with highest delay rate:**

| State | Delay Rate |
|---|---|
| AL | 21.41% |
| MA | 17.43% |
| SE | 15.22% |

> **Focus area:** Northeast states present delay rates well above the national average (9.2%). It is recommended to evaluate alliances with regional logistics operators or establish intermediate distribution centers in that area.

---

### 3.5 — Payments and Billing

*Analysis of financial preferences and payment methods.*

**3.5.1 — Most used payment methods:**

The payment system is dominated by electronic means.
- **Credit Card:** preferred method by the vast majority of users.
- **Boleto Bancario:** second most relevant option.

**3.5.2 — Average transaction value by payment type:**

| Payment Method | Average Ticket |
|---|---|
| Credit Card | $163.32 |
| Debit Card | $142.57 |
| Boleto | $142.57 |
| Voucher | $65.70 |

> **Insight:** customers who use credit cards make higher value purchases than other methods, opening an opportunity for personalized offers by payment method.

**3.5.3 — Modality: Single payment vs. installments:**

| Modality | % of Orders |
|---|---|
| Single Payment | 96.94% |
| Installments | 3.06% |

---

### 3.6 — Customer Satisfaction

*Correlation between logistics operability and user perception.*

**3.6.1 — Negative reviews by order status:**

A critical volume of negative reviews was identified in orders with a **"Processing"** status.

> **Key insight:** the real dissatisfaction issue occurs during internal order processing, even **before** the package is handed over to the carrier. This indicates an internal operational flaw, not external logistics.

**3.6.2 — Relationship: delivery time vs. satisfaction:**

| State | Average Delivery Days | Average Score |
|---|---|---|
| AM | 26.36 days | 4.21 ⭐ |
| RR | 29.34 days | 3.61 ⭐ |

> **Conclusion:** delivery time matters, but **the quality of service during the wait can mitigate the impact of a late delivery**. AM delivers late but with good service; RR delivers late and is poorly managed.

**3.6.3 — Overall satisfaction performance:**

The average score in delivered transactions is **4.09 / 5.00**, with 57% of reviews at the maximum score (5 stars). There are clear opportunities for improvement in logistics centers in the North and Northeast.

---

## 4 — Next Steps

*Strategic roadmap to scale the project.*

- **🛡️ Implement RLS (Row Level Security):** configure row-level security so each seller can access only their own metrics in a multi-user environment.
- **⚡ Alert automation:** create flows in Power Automate to notify the logistics team when the SLA in critical states (AL, MA) drops below 85%.
- **📈 Expand the model:** incorporate Customer Acquisition Cost (CAC) and marketing data to calculate the real ROI per product category.
- **📊 Executive Summary Page:** a single screen with the 5 most important findings in business language, without complex charts, aimed at a managerial audience.
- **🔧 Reclassify `dim_ordenes_pago`:** move to fact table to improve dimensional model integrity.

---

## 5 — Final Conclusions

The **Brz Ecommerce** project demonstrates a successful integration between data engineering in SQL Server and strategic visualization in Power BI. By processing over **100,000 records**, the following was achieved:

1. **Identify seasonality patterns:** purchasing behavior changes drastically in November, requiring differentiated logistics for Fridays that month.
2. **Detect internal inefficiencies:** customer dissatisfaction in the North/Northeast is not just about transportation — the "Processing" status is the largest source of negative reviews.
3. **Validate marketplace health:** the low concentration of the Top 10 sellers (7.28%) confirms a competitive and stable ecosystem with a low risk of dependence.

---

## 🛠️ Technology Stack

| Tool | Application in the Project |
|---|---|
| **SQL Server** | ETL, cleaning, analytical views, and business logic validation |
| **Power BI** | Hybrid dimensional modeling, advanced DAX, and UI/UX design |
| **Power Query (M)** | Cleaning, normalization, Calendar table, and review centralization |
| **DAX** | KPIs, YoY, YTD, market concentration, USERELATIONSHIP |
| **Markdown** | Technical documentation and findings communication |

---

## 6 — Repository Structure

```
📁 Proyecto2-BrzEcommerce/
│
├── 📝 README_SQL.md                      ← This file (SQL Server)
├── 📝 README_BRZ_PowerBI.md              ← Power BI Documentation
├── 📋 BRZ_Ecommerce_Documentation.pdf        ← Complete executive documentation
│
├── 🗄️ 01_Brz_Ecommerce_Database_Setup.sql
├── 🗄️ 02_Brz_Ecommerce_Data_Model_Views.sql
├── 🗄️ 03_Brz_Ecommerce_Business_Analysis.sql
│
└── 📁 screenshots/
    ├── Ventas.png
    ├── Ventas_2.png
    ├── Ventas_Dark_mode.png
    ├── Ventas_2_Dark_Mode.png
    ├── Performance.png
    ├── Performance_2.png
    ├── Desempeno_Dark_Mode.png
    ├── Desempeno_2_Dark_Mode.png
    ├── Sales_History.png
    ├── Historico_de_ventas_Dark_Mode.png
    ├── Product_Category_Table.png
    ├── Tabla_Categorias_Productos_Dark_Mode.png
    ├── Products_Table.png
    └── Tabla_Productos_Dark_Mode.png
```

---

## 7 — Dataset

- **Source:** [Brazilian E-Commerce Public Dataset by Olist — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Period:** September 2016 – October 2018
- **Records:** 99,441 orders / 112,650 items
- **Original Tables:** orders, customers, order_items, order_payments, order_reviews, products, sellers, geolocation, product_category_name_translation.

---

## 📬 Contact

If you are looking for an analyst focused on solving business problems through clean data and strategic visualizations, let's talk!

<div align="center">

[![LinkedIn](https://img.shields.io/badge/💼_LinkedIn-0A66C2?style=for-the-badge)](https://linkedin.com/in/joseph-velasco)
[![Portfolio](https://img.shields.io/badge/🌐_Portfolio-0B2545?style=for-the-badge)](https://sites.google.com/view/joseph-velasco-data-analyst/inicio)
[![GitHub](https://img.shields.io/badge/🐙_GitHub-181717?style=for-the-badge)](https://github.com/DatajosephVe)
[![Email](https://img.shields.io/badge/📧_Email-D14836?style=for-the-badge)](mailto:josephvelasco2223@gmail.com)
[![CV](https://img.shields.io/badge/📄_Download_CV-134074?style=for-the-badge)](https://drive.google.com/file/d/12b6fu9ykucFDR12LD1fb1w6snUsg3mf5/view?usp=drive_link)

📍 Venezuela 🇻🇪 · Available for remote work

</div>

---

> **"Transforming complex data into business clarity."**

---
