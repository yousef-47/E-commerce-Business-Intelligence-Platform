# E-Commerce Business Intelligence Platform 📈

An end-to-end Business Intelligence platform built on the **Brazilian E-Commerce Public Dataset by Olist**. The project aims to give management visibility into sales performance, customer retention, and operational bottlenecks to support data-driven decision-making.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Data & Analysis** | Python, Pandas, NumPy |
| **Database** | SQL (PostgreSQL or SQLite) |
| **Visualization & BI** | Matplotlib, Seaborn, Power BI or Streamlit |
| **Version Control** | Git |

---

## Project Structure

Based on the current workspace layout:

```text
ecommerce_business_intelligence/
├── .venv/                               # Python virtual environment
├── data/                                # Full Olist Brazilian E-Commerce Dataset (CSV files)
│   ├── olist_customers_dataset.csv
│   ├── olist_geolocation_dataset.csv
│   ├── olist_order_items_dataset.csv
│   ├── olist_order_payments_dataset.csv
│   ├── olist_order_reviews_dataset.csv
│   ├── olist_orders_dataset.csv
│   ├── olist_products_dataset.csv
│   ├── olist_sellers_dataset.csv
│   └── product_category_name_translation.csv
├── notebooks/                           # Jupyter notebooks for EDA and data cleaning
├── reports/                             # Generated reports and analysis outputs
├── src/                                 # Source scripts and visual assets
│   └── imgs/
│       └── DS_layout.png
├── .gitignore                           # Git ignore rules
├── README.md                            # Project documentation
└── requirements.txt                     # Project dependencies
```

---

## Dataset Overview

The `data/` directory contains the full **Brazilian E-Commerce Public Dataset by Olist** (\~100,000 orders across 9 relational CSV files). During **Week 1**, `notebooks/01_initial_exploration.ipynb` focused on loading, auditing, and cleaning the core `orders` and `customers` tables:

| File | Scope | What It Contains |
| :--- | :--- | :--- |
| `olist_orders_dataset.csv` | **Week 1** (Loaded & cleaned) | Order lifecycle, status, and timestamps |
| `olist_customers_dataset.csv` | **Week 1** (Loaded & cleaned) | Customer identifiers, zip prefix, city, and state |
| `olist_order_items_dataset.csv` | Present in `data/` (Week 2+) | Products purchased within each order |
| `olist_products_dataset.csv` | Present in `data/` (Week 2+) | Product attributes and categories |
| `olist_order_payments_dataset.csv` | Present in `data/` (Week 2+) | Payment methods, installments, and values |
| `olist_sellers_dataset.csv` | Present in `data/` (Week 2+) | Seller details and locations |
| `olist_order_reviews_dataset.csv` | Present in `data/` (Week 2+) | Customer review scores and comments |
| `olist_geolocation_dataset.csv` | Present in `data/` (Week 2+) | Brazilian zip code coordinates |
| `product_category_name_translation.csv` | Present in `data/` (Week 2+) | Portuguese-to-English category mapping |

![Olist Dataset Schema](src/imgs/DS_layout.png)

---

## Week 1 Progress: Data Exploration & Cleaning

During Week 1, we set up the repository and completed initial exploratory data analysis (EDA) and cleaning on the **`customers`** and **`orders`** datasets.

### 1. Environment & Data Loading

* Configured the project workspace, virtual environment (`.venv`), and `requirements.txt`.
* Loaded `olist_customers_dataset.csv` and `olist_orders_dataset.csv` into pandas DataFrames.
* Inspected sample rows (`head(5)`, `tail(5)`), column names, data types, and summary statistics (`describe().T`).

### 2. Data Quality & Missing Value Audit

| Dataset | Shape | Duplicate Rows | Missing Values |
| :--- | :--- | :--- | :--- |
| `customers` | `(99441, 5)` | `0` | None (`0` across all columns) |
| `orders` | `(99441, 8)` | `0` | `order_approved_at`: `160`<br>`order_delivered_carrier_date`: `1,783`<br>`order_delivered_customer_date`: `2,965` |

* **Visual Inspection:** Built side-by-side missing-value heatmaps using Matplotlib and Seaborn (`plt.subplots(1, 2)`) to visually inspect null distributions in both tables.
* **Business Insight on Missing Dates:** Missing delivery timestamps in `orders` are meaningful rather than random errors—some orders are never delivered (e.g., `invoiced`, `processing`, `unavailable`, `canceled`, `created`, or `approved`).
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

> **Cleaning Rule:** Do **not** drop duplicate `customer_unique_id` rows from `customers`, as that would break the join with `orders` and erase repeat-purchase history.

### 5. Customer Loyalty Engineering (`is_loyal`)

* Merged `orders` with `customers[['customer_id', 'customer_unique_id']]` on `customer_id`.
* Excluded non-completed orders (`unavailable`, `canceled` / `cancelled`) when counting orders per unique customer.
* Analyzed the order frequency distribution per `customer_unique_id`:

| Orders Placed | Unique Customers |
| :--- | :--- |
| 1 | 92,565 |
| 2 | 2,709 |
| 3 | 204 |
| 4 | 29 |
| 5 | 9 |
| 6 | 5 |
| 7 | 3 |
| 9 | 1 |
| 16 | 1 |

* **Loyalty Flag:** Added the `is_loyal` binary column (`1` = loyal, `0` = non-loyal) to the `customers` DataFrame by mapping each customer's distinct order count back via `customer_unique_id`.

---

## Notes & Next Steps (Minor Fixes to Apply)

Before moving into Week 2, double-check two small details in the Week 1 notebook:

1. **Spelling of `canceled`:** The Olist dataset uses American spelling (`'canceled'`). Update `['cancelled', 'unavailable']` to `['canceled', 'unavailable']` so canceled orders are properly excluded.
2. **Loyalty threshold consistency:** The Markdown documents **more than 3 purchases** (`> 3`, i.e., 4+ orders), while the code cell currently uses `(order_counts > 2)`. Align the code to `> 3` to match the documented rule.

### Planned for Week 2

* Load and explore the remaining Olist tables (`order_items`, `products`, `payments`, `sellers`, `reviews`, `geolocation`, and `product_category_name_translation`).
* Build delivery-time and order-value metrics using the cleaned `datetime64` columns.
* Load cleaned datasets into SQL (PostgreSQL / SQLite) and begin dashboard prototyping.