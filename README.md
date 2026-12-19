# Sales Data Analysis Using Python

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) of a sales dataset using Python. The objective is to analyze sales records, identify trends, and extract meaningful insights about revenue, products, cities, and purchasing patterns.

## Objectives
- Analyze overall sales performance.
- Identify the month with the highest revenue.
- Find the best-performing city.
- Identify the most frequently sold products.
- Analyze purchasing patterns based on time.
- Discover frequently purchased product combinations.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib

## Analysis Performed
- Data loading and merging of monthly CSV files.
- Data cleaning and preprocessing.
- Monthly sales analysis.
- City-wise sales analysis.
- Product-wise sales analysis.
- Hourly purchasing pattern analysis.
- Frequently purchased product combination analysis.
- Data visualization using Matplotlib.

## Key Findings
- **Total Revenue:** $34,465,537.94
- **Best Sales Month:** December
- **Best Performing City:** San Francisco
- **Peak Purchasing Hour:** 7 PM
- **Most Sold Product:** AAA Batteries (4-pack)
- **Highest Revenue Product:** MacBook Pro Laptop

## Project Structure
```text
Sales-Data-Analysis/
│
├── Sales_Data/
│   ├── Sales_January_2019.csv
│   ├── Sales_February_2019.csv
│   └── ... (monthly sales files)
│
├── Project_Output/
│   └── Sales_Analysis_Result.png
│
├── sales_data.ipynb
└── README.md
```

## How to Run the Project
1. Open the `sales_data.ipynb` notebook in Google Colab.
2. Download or clone this repository.
3. Upload the `Sales_Data` folder to the Colab environment.
4. Make sure the dataset folder path in the notebook points to the uploaded folder.
5. Run all notebook cells sequentially.
6. View the analysis results and visualizations.

## Output
The project generates sales summaries and visualizations that help understand sales trends, product performance, and customer purchasing patterns.

## Conclusion
This project demonstrates how Python libraries can be used to perform exploratory data analysis and extract useful insights from real-world sales data.
