---
layout: default
title: OM 620 Assignments 1 and 2
permalink: /om620/
---
# OM 620 Assignments 1 and 2 — Safety Stock Calculation

## Project Overview

Throughout Assignments 1 and 2 of OM 620, we worked with manufacturing transaction data to calculate safety stock for make-to-stock inventory. The original dataset contained 799,037 transactions and included information on order quantities, lead times, unit prices, manufacturing sites, and inventory types.

The main goal of Assignment 1 was to examine and clean the data before using it to calculate safety stock in Assignment 2. Since the second assignment builds directly on the first, I have combined both assignments into a single Jupyter Notebook.

[**View the Assignments 1 and 2 GitHub Repository**](https://github.com/AdamSchroeder27/OM_620_Assignments)

The combined notebook is located in the notebooks folder, and the transaction data and metadata are located in the data folder.

## Assignment 1 — Data Cleaning and Exploration

### Step 1: Formatting the Data

The first thing we noticed after importing the transaction data was that three of the column names did not match the names provided in the metadata. We renamed these columns so that all column names followed the same format and would be easier to reference throughout the assignments.

### Step 2: Examining the Numerical Data

We used the `.describe()` function to get a better understanding of the numerical values within our dataset. From this, we found negative order quantities, negative unit prices, and unusually high lead times.
After looking further into the lead times, we found 10 transactions with lead times of either 2,100 or 2,800 days. Considering that most of the lead times were between 14 and 28 days, we assumed these values were incorrect.

Our original approach was to remove these 10 transactions. We later changed how we handled these values in Assignment 2. Since lead time is used directly in the safety stock formula, leaving these values uncorrected could have greatly affected our calculations.

### Step 3: Addressing Missing Values

We used `.isna().sum()` to find how many missing values were in each column. The manufacturing site column had the most missing values, with 155,044 missing entries.

Our first approach was to remove rows containing missing values using `.dropna()` because we did not want to assign information to transactions that may not accurately represent the original data.

This brought our dataset from 799,027 transactions down to 572,753. Although this removed all missing values, it also removed a large amount of data that could still be useful when calculating safety stock. We revisited this approach in Assignment 2.

### Step 4: Creating a Country Column

The first two characters of each manufacturing site code represented the country where the site was located. We used `.str.startswith()` to create a separate country column using this information.

The four countries we found throughout the dataset were:

- United States
- Canada
- Japan
- Poland

Having a separate country column makes it easier to break down the data geographically if we want to compare inventory across different countries later on.

### Step 5: Examining SKUs and Transaction Values

Before moving into the safety stock calculations, we wanted to get a better idea of how many SKUs, manufacturing sites, and divisions we were working with.

Using `.unique()` and `.nunique()`, we found that our initial cleaned dataset contained 599 unique SKUs, 18 manufacturing sites, and 54 divisions.

We also used `.sort_values()` to locate the 10 largest and smallest transactions by order quantity.

Since the original dataset did not include total sales values, we created a new column by multiplying the unit price by the order quantity. We then sorted this column to find the 10 largest and smallest transactions by sales value.

## Assignment 2 — Safety Stock Calculation

### Step 6: Revisiting Our Data Cleaning

Before starting our safety stock calculations, we went back and made several changes to our data cleaning process based on the feedback we received from Assignment 1.

- Instead of removing transactions with unusually high lead times, we divided those lead times by 100 to bring them down to 21 or 28 days.
- We used `.abs()` to convert negative order quantities and unit prices to positive values, under the assumption that they were errors in the data.
- Rather than removing rows with missing categorical values, we used `.fillna()` to replace those values with `unknown`.
- We replaced the country abbreviations with the full country names.

Changing how we handled missing values allowed us to keep transactions that still contained the order quantity and lead time information needed for our calculations.

### Step 7: Grouping the Data by SKU

Once we finished cleaning the data, we filtered the dataset to only include make-to-stock (MTS) inventory and removed transactions where the SKU number was unknown.

We then used `.groupby()` and `.agg()` to calculate the following for each SKU:

- Minimum order quantity
- Maximum order quantity
- Average order quantity
- Median order quantity
- Variance of order quantity
- Standard deviation of order quantity
- Average lead time

After grouping the data, we were left with 486 unique SKUs.

Grouping the data by SKU was necessary because each SKU has its own order quantity patterns and lead times. We would not want to calculate the same amount of safety stock for every item when some items have much more variation in their order quantities than others.

### Step 8: Calculating Safety Stock

Using the standard deviation of order quantity and the average lead time that we calculated in the previous step, we were able to calculate safety stock for each SKU.

We calculated safety stock at three different service levels. The z-scores we used for each service level were:

- 75% service level: 0.6745
- 90% service level: 1.2816
- 95% service level: 1.6449

We broke the safety stock formula down into two steps. First, we multiplied the standard deviation of order quantity by the square root of the average lead time. We then multiplied that value by each of the three z-scores.

As the service level increases, so does the amount of safety stock that needs to be held. While keeping more inventory can help prevent stockouts, it also increases the cost of holding inventory.

### Step 9: Examining Our Safety Stock Values

After calculating safety stock for each SKU, we focused on the values calculated at the 95% service level.

We sorted the safety stock column to find which SKUs had the highest and lowest safety stock requirements. We also used `.mean()` to calculate the average safety stock across all 486 SKUs.
At the 95% service level, SKU E46FB532 had the highest safety stock value of 365.25, while SKU 5971C01E had the lowest value of 32.10. The average safety stock across all 486 SKUs was 119.85.

I found it interesting how much safety stock could vary between SKUs even when using the same service level. This shows why it is important to consider the demand variability and lead time of each individual SKU when making inventory decisions.

### Step 10: Calculating Safety Stock Using a Non-Parametric Approach

For the additional portion of Assignment 2, we calculated safety stock using a non-parametric approach.

One of the limitations of the original safety stock formula is that it assumes demand follows a normal distribution. Since this may not be the case for every SKU, we wanted to see how our safety stock values would change if we used the historical distribution of order quantities instead.

Using `mquantiles()` from SciPy, we found the 95th percentile of historical order quantities for each SKU. We then subtracted the average order quantity from the 95th percentile and multiplied the difference by the square root of the average lead time.

When comparing the two methods at a 95% service level, we found that:

- The highest safety stock decreased from 365.25 to 301.54.
- The lowest safety stock decreased from 32.10 to 30.27.
- The average safety stock decreased from 119.85 to 112.02.

Both methods found that SKU E46FB532 had the highest safety stock requirement. However, the SKU with the lowest safety stock requirement changed from 5971C01E to 4A6D52B8 when using the non-parametric approach.

Although we used the same transaction data and service level, changing the method resulted in different safety stock values. This is something worth considering when deciding which method to use for an actual inventory management problem.

## What I Took Away from These Assignments

Throughout these assignments, I became more comfortable working with large datasets in Python and applying some of the inventory management concepts we have covered in our other supply chain courses.

One of my biggest takeaways was how much the way we clean our data can affect the rest of our analysis. In Assignment 1, we removed over 200,000 transactions because they contained missing values. After revisiting this in Assignment 2, we were able to keep much of that data without having to assign information that we did not have access to.

I also gained a better understanding of how Python could be used in an actual inventory management setting. Rather than having to calculate safety stock individually for hundreds of SKUs, we were able to perform the calculations across an entire dataset and compare the results using different service levels and statistical methods.

## Tools Used

- Python
- Jupyter Notebook
- pandas
- NumPy
- SciPy

## References

- OM 620 Assignment 1 and Assignment 2 course materials.
- [pandas Documentation — str.startswith()](https://pandas.pydata.org/docs/reference/api/pandas.Series.str.startswith.html)
- [pandas Documentation — sort_values()](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.sort_values.html)
- [SciPy — Empirical Quantiles](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.mstats.mquantiles.html)
- [Databricks — How a Fresh Approach to Safety Stock Analysis Can Optimize Inventory](https://www.databricks.com/blog/2020/04/22/how-a-fresh-approach-to-safety-stock-analysis-can-optimize-inventory.html)
- OpenAI. (2026). ChatGPT. Used to assist with proof reading the markdown layout.



[**View the GitHub Repository**](https://github.com/AdamSchroeder27/OM_620_Assignments)

[Return to My E-Portfolio](../)