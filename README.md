# DecodeLabs-internship---Task-1

DecodeLabs Data Analytics Internship
Project 1 — Data Preprocessing
Goal: Clean and prepare a raw e-commerce dataset for analysis.
Dataset: 1,200 rows × 14 columns covering customer orders including products, prices, payment methods, and referral sources.
What was done:

Handled missing values in the CouponCode column by filling nulls with 'No Coupon'
Converted low-cardinality columns (OrderStatus, Product, PaymentMethod, ReferralSource, CouponCode) to category dtype for better performance
Rounded UnitPrice and TotalPrice to 2 decimal places to fix floating point noise
Stripped leading/trailing whitespace from all string columns
Extracted Year and Month from the Date column as new features
Cleaned ShippingAddress by removing the redundant ' Main St' suffix
Verified no duplicate rows existed
Exported the cleaned dataset as cleaned_dataset.csv
