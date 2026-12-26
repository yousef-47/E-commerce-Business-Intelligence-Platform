# E-Commerce Business Intelligence Platform 📈

An end-to-end Business Intelligence platform built on the **Brazilian E-Commerce Public Dataset by Olist**. The project aims to give management visibility into sales performance, customer retention, and operational bottlenecks to support data-driven decision-making.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Data & Analysis** | Python, Pandas, NumPy |
| **Database** | SQL (PostgreSQL or SQLite) — *planned* |
| **Visualization & BI** | Matplotlib, Seaborn, Power BI or Streamlit — *BI dashboard planned* |
| **Version Control** | Git |

---

## Project Structure

Based on the current repository structure (with raw CSV files excluded from Git via `.gitignore`):

```text
ecommerce_business_intelligence/
├── data/                                # Raw Olist CSV files (ignored by Git; see Dataset Setup)
├── notebooks/                           # Jupyter notebooks for initial EDA
│   └── 01_initial_exploration.ipynb
├── src/                                 # Source assets
│   └── imgs/
│       └── DS_layout.png
├── .gitignore                           # Git ignore rules
├── README.md                            # Project documentation
└── requirements.txt                     # Project dependencies
```

---

## Dataset Setup

The raw CSV files (\~120 MB total) are excluded from this repository via `.gitignore` to keep the repository lightweight. To reproduce the analysis locally:

1. Download the **Brazilian E-Commerce Public Dataset by Olist** from Kaggle: <https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce>
2. Create a `data/` directory at the root of the project (`mkdir -p data`), unzip the archive, and place all 9 CSV files inside it:

   ```text
   data/
   ├── olist_customers_dataset.csv
   ├── olist_orders_dataset.csv
   ├── olist_order_items_dataset.csv
   ├── olist_order_payments_dataset.csv
   ├── olist_order_reviews_dataset.csv
   ├── olist_products_dataset.csv
   ├── olist_sellers_dataset.csv
   ├── olist_geolocation_dataset.csv
   └── product_category_name_translation.csv
   ```
3. Run the notebook `notebooks/01_initial_exploration.ipynb`.

---

## Dataset Overview

The **Brazilian E-Commerce Public Dataset by Olist** contains approximately 100,000 orders across 9 relational CSV files. During **Week 1**, `notebooks/01_initial_exploration.ipynb` focused on loading, exploring, and converting timestamps for the core `orders` and `customers` tables:

| File | Current Status | What It Contains |
| :--- | :--- | :--- |
| `olist_orders_dataset.csv` | **Week 1** (Explored & datetime converted) | Order lifecycle, status, and timestamps |
| `olist_customers_dataset.csv` | **Week 1** (Explored & loyalty flagged) | Customer identifiers, zip prefix, city, and state |
| `olist_order_items_dataset.csv` | Planned (Week 2+) | Products purchased within each order |
| `olist_products_dataset.csv` | Planned (Week 2+) | Product attributes and categories |
| `olist_order_payments_dataset.csv` | Planned (Week 2+) | Payment methods, installments, and values |
| `olist_sellers_dataset.csv` | Planned (Week 2+) | Seller details and locations |
| `olist_order_reviews_dataset.csv` | Planned (Week 2+) | Customer review scores and comments |
| `olist_geolocation_dataset.csv` | Planned (Week 2+) | Brazilian zip code coordinates |
| `product_category_name_translation.csv` | Planned (Week 2+) | Portuguese-to-English category mapping |

![Olist Dataset Schema](src/imgs/DS_layout.png)

---

## Week 1 Progress: Initial Exploration & Datetime Conversion

During Week 1, we set up the repository and completed initial exploratory data analysis (EDA), datetime type conversion, and a customer loyalty/repeat-purchase analysis on the **`customers`** and **`orders`** datasets. Full data cleaning is planned for upcoming iterations.

### 1. Environment & Data Loading

* Set up the repository structure, `.gitignore`, and `requirements.txt`.
* Loaded `olist_customers_dataset.csv` and `olist_orders_dataset.csv` into pandas DataFrames.
* Inspected sample rows (`head(5)`, `tail(5)`), column names, data types, and summary statistics (`describe().T`).

### 2. Data Quality & Missing Value Audit

| Dataset | Shape | Duplicate Rows | Missing Values |
| :--- | :--- | :--- | :--- |
| `customers` | `(99441, 5)` | `0` | None (`0` across all columns) |
| `orders` | `(99441, 8)` | `0` | `order_approved_at`: `160`<br>`order_delivered_carrier_date`: `1,783`<br>`order_delivered_customer_date`: `2,965` |

* **Visual Inspection:** Built side-by-side missing-value heatmaps using Matplotlib and Seaborn (`plt.subplots(1, 2)`) to visually inspect null distributions in both tables.
* **Business Insight on Missing Dates:** Missing delivery timestamps in `orders` are meaningful rather than random errors—some orders never reach delivery (e.g., `invoiced`, `processing`, `unavailable`, `canceled`, `created`, or `approved`).
* **Categorical Coverage:**
  * `customer_state`: 27 unique Brazilian states (`SP`, `RJ`, `MG`, etc.).
  * `order_status`: 8 unique statuses (`delivered`, `invoiced`, `shipped`, `processing`, `unavailable`, `canceled`, `created`, `approved`).

### 3. Date/Time Type Conversion

In the raw `orders` table, all timestamp columns were loaded as strings (`str`/`object`). We converted the following 5 columns to proper pandas datetime objects (`datetime64`) using `pd.to_datetime(..., errors='coerce')`:

* `order_purchase_timestamp`
* `order_approved_at`
* `order_delivered_carrier_date`
* `order_delivered_customer_date`
* `order_estimated_delivery_date`

### 4. Understanding `customer_id` vs. `customer_unique_id`

| Column | What It Represents | Can It Have Duplicates? | When to Use It |
| :--- | :--- | :--- | :--- |
| `customer_id` | A one-time token generated **per order** | **No** (unique per row/order) | Joining `customers` to `orders` |
| `customer_unique_id` | The **actual person** placing the order | **Yes** (repeats mean repurchases) | Counting unique customers, repeat purchases, and loyalty (`is_loyal`) |

> **Important Note:** Do **not** drop duplicate `customer_unique_id` rows from `customers`, as that would break the join with `orders` and erase repeat-purchase history.

### 5. Customer Loyalty & Repeat Purchase Analysis

* Merged `orders` with `customers[['customer_id', 'customer_unique_id']]` on `customer_id` (resulting shape: `(99441, 9)`).
* Filtered to **delivered orders only** (`order_status == 'delivered'`) when counting completed orders per unique customer.
* Analyzed the delivered order frequency distribution per `customer_unique_id`:

| Delivered Orders Placed | Unique Customers |
| :--- | :--- |
| 1 | 90,557 |
| 2 | 2,573 |
| 3 | 181 |
| 4 | 28 |
| 5 | 9 |
| 6 | 5 |
| 7 | 3 |
| 9 | 1 |
| 15 | 1 |

* **Loyalty Flag (`is_loyal`):** Defined loyal customers as buyers with **more than 2 delivered purchases** (`> 2`, i.e., 3+ orders). Added the binary `is_loyal` column (`1` = loyal, `0` = non-loyal) to the `customers` DataFrame by mapping each customer's distinct delivered order count back via `customer_unique_id`.
* * **Repeat Customer Rate:** Within the observed dataset period, approximately **3%** (**3.00%**) of customers with delivered orders made more than one purchase.

---

## Planned Work (Week 2+)

* Load, explore, and perform full data cleaning across the remaining Olist tables (`order_items`, `products`, `payments`, `sellers`, `reviews`, `geolocation`, and `product_category_name_translation`).
* Engineer delivery-time and order-value metrics using the converted `datetime64` columns.
* Load processed datasets into SQL (PostgreSQL / SQLite).
* Build summary reports (e.g., in a dedicated `reports/` directory) and prototype the BI dashboard (Power BI or Streamlit).