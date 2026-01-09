# DA-MINOR-2
PRODUCT PRICE COMPARISON
from google.colab import files
uploaded = files.upload()
import os
os.listdir()
# ================================
# PRODUCT PRICE COMPARISON PROJECT
# ================================

import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# -------------------------------
# 1. LOAD CSV FILE
# -------------------------------

# Replace with your uploaded file name
file_name = "Big Mart Sale Data (1).csv"

df = pd.read_csv(file_name)

print("Dataset Preview:")
print(df.head())
print("\nColumns in dataset:")
print(df.columns)

# -------------------------------
# 2. SELECT REQUIRED COLUMNS
# -------------------------------
# 🔴 CHANGE THESE COLUMN NAMES BASED ON YOUR CSV

PRODUCT_COL = "Item_Type"   # e.g. Item, ProductName
SHOP_COL = "Outlet_Identifier"         # e.g. Store, Seller
PRICE_COL = "Item_MRP"       # e.g. Price, Cost, Selling_Price

df = df[[PRODUCT_COL, SHOP_COL, PRICE_COL]]
df.dropna(inplace=True)

# -------------------------------
# 3. FILTER BY PRODUCT
# -------------------------------

product_name = df[PRODUCT_COL].unique()[0]  # automatically picks first product
product_df = df[df[PRODUCT_COL] == product_name]

print(f"\nPrice comparison for product: {product_name}")
print(product_df)

# -------------------------------
# 4. BASIC STATISTICS
# -------------------------------

cheapest = product_df.loc[product_df[PRICE_COL].idxmin()]
costliest = product_df.loc[product_df[PRICE_COL].idxmax()]
average_price = product_df[PRICE_COL].mean()

print("\nPrice Analysis")
print(f"Cheapest Seller: {cheapest[SHOP_COL]} - ₹{cheapest[PRICE_COL]}")
print(f"Most Expensive Seller: {costliest[SHOP_COL]} - ₹{costliest[PRICE_COL]}")
print(f"Average Price: ₹{average_price:.2f}")

# -------------------------------
# 5. VISUALIZATION (SINGLE PRODUCT)
# -------------------------------

plt.figure(figsize=(8,5))
sns.barplot(x=SHOP_COL, y=PRICE_COL, data=product_df)
plt.title(f"Price Comparison of {product_name}")
plt.xlabel("Shop")
plt.ylabel("Price")
plt.show()

# -------------------------------
# 6. VISUALIZATION (ALL PRODUCTS)
# -------------------------------

plt.figure(figsize=(12,6))
sns.barplot(x=PRODUCT_COL, y=PRICE_COL, hue=SHOP_COL, data=df)
plt.xticks(rotation=45)
plt.title("Product Price Comparison Across Shops")
plt.xlabel("Product")
plt.ylabel("Price")
plt.show()
