# Swiggy-powerbi-Dashboard
This project analyses Swiggy restaurant and delivery data to uncover key market trends and customer preferences. The goal is to provide actionable insights for optimizing restaurant offerings, improving service efficiency, and identifying top-performing locations.
Swiggy Data Analysis Dashboard
Project Objective
This project analyzes Swiggy restaurant and delivery data to uncover key market trends and customer preferences. The goal is to provide actionable insights for optimizing restaurant offerings, improving service efficiency, and identifying top-performing locations to enhance profitability.

Data Source
The project uses a raw, uncleaned dataset sourced from Swiggy, containing information on restaurants, ratings, delivery times, food types, locations, and offers.

Tools Used
Microsoft Excel: Used for data cleaning, exploratory data analysis (EDA), and dashboard creation.

Power Query: A powerful Excel tool for data transformation and cleaning.

PivotTables: Used to summarize data and create key metrics and visualizations.

PivotCharts & Slicers: Used to build a dynamic and interactive dashboard.

Project Steps
The analysis was performed in a structured, four-step process.

Step 1: Data Cleaning
This phase focused on preparing the raw data for analysis. The key tasks included:

Removing Duplicates: Ensuring each unique restaurant entry was preserved.

Handling Missing Values: Filling or removing null values where appropriate.

Formatting Data Types: Correctly formatting columns like Order Date and Sales to ensure accurate calculations.

Splitting Columns: Separating the combined rating_and_delivery_time column into distinct Rating and Delivery Time columns.

Unpivoting Data: Transforming the food_type column to a more useful Cuisine column for individual cuisine analysis.

Conditional Columns: Creating a Has Offer column to easily filter for restaurants with active promotions.

Step 2: Exploratory Data Analysis (EDA)
Key metrics and insights were calculated using PivotTables and formulas:

Measures (KPIs):

Total Restaurants: The total count of unique restaurants in the dataset.

Average Rating: The average customer rating across all restaurants.

Average Delivery Time: The average delivery time in minutes.

Restaurants with Offers: The total number of restaurants offering discounts.

Calculated Columns:

Rating Category: A new column categorizing ratings as "Excellent," "Good," "Average," or "Low" for easier filtering and analysis.

Step 3: Dashboard Creation
A dynamic, single-page dashboard was created in Excel to present the findings visually. The dashboard layout includes:

Key Performance Indicators (KPIs): High-level metrics like Total Sales, Average Rating, and Average Delivery Time.

Visualizations:

Bar Chart: Top 5 Cuisines by the number of restaurants.

Donut Chart: Distribution of restaurants with and without offers.

Pie Chart: Breakdown of restaurants by Rating Category.

Interactive Slicers: Filters for Location, Cuisine, and Rating allow users to dynamically explore the data.

Key Findings
Restaurant and Cuisine Distribution: The dashboard highlights the top-performing locations and most common cuisines, providing insights into market saturation and customer preferences.

Rating vs. Delivery Time: The analysis shows a relationship between average delivery time and customer ratings.

Offer Impact: The data reveals the percentage of restaurants using offers, which can be further analyzed to understand its impact on ratings or business volume.

Feel free to reach out if you have any questions or would like to explore this project further!
