

# SQL E-Commerce Analytics

A simple e-commerce data analysis project using SQL and PostgreSQL.

## About

The project uses a sample e-commerce database to analyze sales, products, and customer behavior.

## Tools

- PostgreSQL
- SQL
- Python
- SQLite
- Jupyter Notebook
- Pandas

## Database

The database contains four tables:

- `customers` — customer information
- `products` — product details
- `orders` — order information
- `order_items` — products included in each order

## Analysis

The SQL queries cover:

- Revenue analysis
- Sales by region
- Product performance
- Customer lifetime value (CLV)
- Repeat purchases
- Customer retention
- Cohort analysis
- Customer segmentation
- Churn risk

## Project Structure

```text
01-sql-ecommerce-analytics/
├── data/
├── schema.sql
├── queries.sql
├── notebook.ipynb
├── _build_db.py
├── requirements.txt
└── README.md
```

## How to Run

1. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Build the SQLite database:

   ```bash
   python _build_db.py
   ```

3. Open the notebook:

   ```bash
   jupyter notebook notebook.ipynb
   ```

For PostgreSQL, use `schema.sql` to create the database structure and `queries.sql` to run the analysis.

