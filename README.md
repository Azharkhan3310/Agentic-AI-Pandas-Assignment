# 🛒 Pandas Assignment: DukaanDost Online Store

An assignment covering everything from **Classes 19-22**: loading, exploring, cleaning, joining, groupby, `agg`, `transform`,
`pivot_table`, `melt`, `crosstab`, `cut` and exploratory data analysis (**no visualization**).

| | |
|---|---|
| **Notebook** | [pandas_assignment.ipynb](pandas_assignment.ipynb) |
| **Data** | [data/](data/): 8 CSV files |
| **Questions** | 50 + 1 bonus |
| **Marks** | 150 (+5 bonus) |
| **Tools** | pandas only: no charts, no AI tools |

## 🚀 How to Start
1. Get the latest course files (`git fetch upstream` + `git merge upstream/main`, see the main [README](../../../README.md)).
2. Open **`pandas_assignment.ipynb`** in VS Code (or Jupyter) **from this folder**, so `data/` is found.
3. Run the **Setup** cell, then solve the questions **in order**. Each one has a **💡 Hint** and most have a **✅ Check** value.
4. Save as `pandas_assignment_<roll_number>.ipynb` and submit as your instructor explains.

## 📁 Files

| File | What it contains |
|---|---|
| `customers.csv` | One row per registered customer. |
| `products.csv` | One row per product the store sells. |
| `orders_2024.csv / orders_2025.csv` | One row per order. The orders are split into **two files by year** (same columns). |
| `order_items.csv` | One row per **product inside an order** (an order can have several products). |
| `promotions.csv` | One row per discount code. |
| `reviews.csv` | One row per product review left by a customer after delivery. |
| `monthly_targets_2025.csv` | Revenue **targets** for 2025, one row per city in a **wide** layout (one column per month). |

## 📖 Data Dictionary

**DukaanDost** is a **fictional** Pakistani online store (like the shopping apps you use). It sells electronics, fashion,
groceries, sports gear and more, and delivers to 10 cities. The data covers **2 years: January 2024 to December 2025**.

### How the tables connect

```
                    promotions                     products
                  ┌─────────────┐              ┌──────────────┐
                  │ code        │              │ product_id   │◄──────────────┐
                  │ discount_pct│              │ product_name │               │
                  └─────────────┘              │ category     │               │
                        ▲                      └──────────────┘               │
                        │ promo_code = code             ▲                     │
   customers            │                               │                     │
 ┌──────────────┐   ┌───┴─────────────┐     ┌───────────┴────┐     ┌──────────┴───┐
 │ customer_id  │◄──│ customer_id     │     │ order_id       │     │ review_id    │
 │ customer_name│   │ order_id        │◄────│ product_id     │     │ order_id ────┼──► orders
 │ city         │   │ order_date      │     │ quantity       │     │ product_id   │
 └──────────────┘   │ status          │     │ unit_price     │     │ rating       │
                    └─────────────────┘     └────────────────┘     └──────────────┘
                     orders (2024 + 2025)       order_items              reviews
```

### `customers.csv`
One row per registered customer.

| Column | Type | Description | Example |
|---|---|---|---|
| `customer_id` | text | Unique customer ID (primary key) | `C0001` |
| `customer_name` | text | Full name of the customer | `Usman Iqbal` |
| `gender` | text | Male / Female | `Male` |
| `age` | number | Age in years (**some values are missing**) | `29` |
| `city` | text | City the customer lives in (**spelled in many different ways!**) | `Karachi` |
| `signup_date` | date (as text) | Date the customer created their account | `2024-04-22` |
| `is_premium` | text | Yes / No: has a paid DukaanDost Plus membership | `No` |

### `products.csv`
One row per product the store sells.

| Column | Type | Description | Example |
|---|---|---|---|
| `product_id` | text | Unique product ID (primary key) | `P001` |
| `product_name` | text | Name of the product | `Wireless Earbuds` |
| `category` | text | Product category (**has a couple of typos**) | `Electronics` |
| `brand` | text | Brand name | `SoundPro` |
| `cost_price` | number | What the store pays the supplier for 1 unit (Rs.) | `2600` |
| `sale_price` | number | Current selling price of 1 unit in 2025 (Rs.) | `3999` |
| `stock` | number | Units currently in the warehouse | `120` |

### `orders_2024.csv / orders_2025.csv`
One row per order. The orders are split into **two files by year** (same columns).

| Column | Type | Description | Example |
|---|---|---|---|
| `order_id` | text | Unique order ID (primary key) | `ORD00001` |
| `customer_id` | text | Who placed the order (links to `customers`) | `C0035` |
| `order_date` | date-time (as text) | When the order was placed | `2024-01-01 14:17:44` |
| `city` | text | City the order was **delivered to** (usually, but not always, the customer's own city) | `Karachi` |
| `payment_method` | text | Cash on Delivery, Credit/Debit Card, JazzCash, EasyPaisa, Bank Transfer | `Cash on Delivery` |
| `promo_code` | text | Discount code used (**empty = no code used**). Links to `promotions` | `WELCOME10` |
| `shipping_fee` | number | Delivery charge in Rs. (free for orders of Rs. 3,000 or more) | `199` |
| `status` | text | `Delivered`, `Cancelled`, `Returned` (delivered then sent back), `Shipped` (still on the way) | `Delivered` |
| `delivery_date` | date-time (as text) | When the order reached the customer (**empty if not delivered**) | `2024-01-04 19:45:00` |

### `order_items.csv`
One row per **product inside an order** (an order can have several products).

| Column | Type | Description | Example |
|---|---|---|---|
| `order_id` | text | Which order (links to `orders`) | `ORD00001` |
| `product_id` | text | Which product (links to `products`) | `P022` |
| `quantity` | number | How many units were bought | `2` |
| `unit_price` | number | Price of 1 unit **at the time of the order** (Rs.) | `599` |

### `promotions.csv`
One row per discount code.

| Column | Type | Description | Example |
|---|---|---|---|
| `code` | text | The discount code (links to `orders.promo_code`, **note the different column name!**) | `EID15` |
| `discount_pct` | number | Discount on the order subtotal, in % | `15` |
| `campaign` | text | Name of the sale campaign | `Eid ul Fitr sale` |

### `reviews.csv`
One row per product review left by a customer after delivery.

| Column | Type | Description | Example |
|---|---|---|---|
| `review_id` | text | Unique review ID | `R0001` |
| `order_id` | text | Which order was reviewed (links to `orders`) | `ORD00004` |
| `product_id` | text | Which product was reviewed (links to `products`) | `P036` |
| `rating` | number | Stars from 1 (worst) to 5 (best) | `5` |
| `review_date` | date (as text) | When the review was written | `2024-01-06` |

### `monthly_targets_2025.csv`
Revenue **targets** for 2025, one row per city in a **wide** layout (one column per month).

| Column | Type | Description | Example |
|---|---|---|---|
| `city` | text | City name | `Karachi` |
| `Jan ... Dec` | number | Revenue target for that month in Rs. (12 columns) | `143000` |

### 📏 Business definitions (use these in your answers!)

| Term | Meaning |
|---|---|
| **Line total** | `quantity × unit_price` for one row of `order_items` |
| **Revenue** | Sum of **line totals** of **Delivered** orders only (cancelled, returned and in-transit orders don't earn money) |
| **Cost** | `quantity × cost_price` |
| **Profit** | Line total − cost |
| **Order subtotal** | Sum of all line totals in one order |
| **Order total** | Subtotal − discount + shipping fee (what the customer pays) |
| **Rs.** | Pakistani Rupees: all money values are in Rs. |


## 🧹 Heads-up: The Data Is Messy on Purpose
Just like real company data, you'll find **duplicate rows**, **cities spelled in many ways**, **typos**, **missing values**,
**dates stored as text** and a **product that no longer exists**. Finding and fixing these is part of the assignment!
