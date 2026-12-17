# Zomato Bangalore Market Analysis

A Power BI dashboard on Zomato listings in Bangalore, with data cleaning in Python (Pandas).

![Dashboard](dashboard.png.png)

## Data
Public Zomato Bangalore dataset: 51,717 raw rows, 41,665 listings after cleaning.

## Cleaning
- Removed exact duplicate rows
- Dropped columns with more than 50% missing values, and columns not needed for analysis
- Removed rows without a usable rating and converted ratings to numbers
- Converted cost to numbers and Yes/No fields to 1/0

## Dashboard
Rating, cost and online-order cards, top locations and cuisines, cost vs rating, restaurant types, and location and cuisine filters.

## Findings (per listing)
- Average rating: 3.7
- Online ordering: 65.3%
- Average cost for two: Rs. 603
- Most listings by location: BTM (3,930)
- Most common cuisine entry: North Indian (2,158)
- Quick Bites: 33.5%

## Limitations
The figures count listings, not unique restaurants. The same outlet can appear under several listing types and areas, so the dashboard's "Total Restaurants" card overstates the number of restaurants, and location rankings change when repeats are removed.

## Files
- `zomato_cleaning.ipynb`: data cleaning
- `powerbi_project.pbix`: dashboard
