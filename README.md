# DecodeLabs-internship---Task-1

# Project 1 — Data Preprocessing
Raw e-commerce dataset, 1,200 rows, 14 columns. Before any analysis could happen it needed cleaning.
CouponCode had nulls for about a quarter of the rows — filled with 'No Coupon' since missing meant no coupon was used, not an error. Converted the obvious categorical columns (OrderStatus, Product, PaymentMethod, etc.) to category dtype. Rounded UnitPrice and TotalPrice to fix floating point noise. Stripped whitespace from strings. Extracted Year and Month from Date. Dropped the ' Main St' suffix from every address since it added nothing. No duplicates found.
Tools: Python, pandas
