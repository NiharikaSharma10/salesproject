# salesproject
#Sales Data Analysis Using Excel & Python

"""
Project Objective:
Analyze a fictional e-commerce sales dataset to identify monthly trends, top-selling categories,
and customer buying behavior using Excel and Python.

Tools Used:
- Microsoft Excel
- Python (Pandas, Matplotlib)

Expected Output:
- Cleaned dataset
- Monthly sales trends visualization
- Category-wise sales analysis
- Insights and recommendations
"""

import pandas as pd
import matplotlib.pyplot as plt

# Load dataset (example: 'sales_data.csv')
data = pd.read_csv('sales_data.csv')

# Display basic info
data.info()
print(data.head())

# --- Data Cleaning ---
# Convert 'Order Date' to datetime
data['Order Date'] = pd.to_datetime(data['Order Date'])

# Extract month
data['Month'] = data['Order Date'].dt.month

# Drop rows with missing values
data.dropna(inplace=True)

# --- Monthly Sales Trend ---
monthly_sales = data.groupby('Month')['Sales'].sum()
plt.figure(figsize=(10, 5))
monthly_sales.plot(kind='line', marker='o', color='blue')
plt.title('Monthly Sales Trend')
plt.xlabel('Month')
plt.ylabel('Total Sales')
plt.grid(True)
plt.tight_layout()
plt.savefig('monthly_sales_trend.png')
plt.show()

# --- Category-wise Sales Analysis ---
category_sales = data.groupby('Category')['Sales'].sum().sort_values(ascending=False)
plt.figure(figsize=(8, 5))
category_sales.plot(kind='bar', color='green')
plt.title('Sales by Category')
plt.xlabel('Category')
plt.ylabel('Total Sales')
plt.tight_layout()
plt.savefig('category_sales.png')
plt.show()

# --- Insights ---
print("\nTop 3 Categories by Sales:\n", category_sales.head(3))
print("\nRecommendations:")
print("- Focus marketing efforts on top-selling categories.")
print("- Consider seasonal promotions based on monthly trends.")
print("- Investigate reasons behind low-performing categories.")
