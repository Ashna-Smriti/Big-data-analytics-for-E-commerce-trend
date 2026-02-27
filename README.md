# Product Performance Dashboard 🛍️

A Streamlit-based dashboard for analyzing Amazon product data, pricing, and performance metrics.

## Features
- **KPI Metrics:** Estimated Revenue, Total Units Sold, Average Rating, and Best Seller count.
- **Visualizations:**
    - Top 10 Products by Revenue.
    - Category-wise Revenue Distribution.
    - Rating vs. Total Reviews (interactive scatter plot).
    - Sponsored vs. Non-Sponsored product performance.
- **Filters:** Dynamic filtering by product category.

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the app:
   ```bash
   streamlit run app.py
   ```

## Data Source
The dashboard uses `amazon_products_sales_data_cleaned.csv` as the primary data source.
