---
layout: default
title: OM 620 Assignments 1 and 2
permalink: /om620/
---

# OM 620 Assignments 1 and 2

**The combined Jupyter Notebook containing both assignments is located in the notebooks folder. Both datasets used throughout the assignments are included in the data folder.**

This repository contains Assignments 1 and 2 from OM 620. In this, we worked with manufacturing transaction data using Python in Jupyter Notebook. The goal of these assignments was to become more familiar with working with large data and using Python for supply chain problems. I have combined both assignments into a single notebook since the second assignment builds on the work completed in the first.

## Assignment 1

In this assignment our main goal was examining and cleaning the data. We started by renaming the columns to make the data easier to work with in Python. We then used **.describe()** to get a better understanding of the numerical data and find values that seemed unusual. This helped us see negative order quantities and unit prices. We also found unusually high lead times that needed to be addressed before diving deeper. We used **.isna().sum()** to find ntify how many missing values were in each column. Our first approach was to remove these records using **.dropna()** instead of assigning values that may not accurately represent the original data. Although, we changed this approach in Assignment 2. After we cleaned the data, we created a country column based on the manufacturing site information. We also used **.unique()** and **.nunique()** to find and count the different SKUs and manufacturing sites throughout the dataset. Toward the end of the assignment, we calculated total sales values by multiplying the unit price by the order quantity. We then used **.sort_values()** to see transactions with the highest and lowest values.

## Assignment 2

For the second assignment, we revised some of the data cleaning decisions we made in Assignment 1 based on the feedback we received. Instead of removing entire rows with missing values, we used **.fillna()** to replace missing categorical values with “unknown”. This allowed us to keep more of the original dataset. We also made adjustments to unusually high lead times and used **.abs()** to change negative order quantities and unit prices to positive values. Once the data was cleaned, we filtered it to focus on make-to-stock inventory. We then used **.groupby()** and **.agg()** to group transactions by SKU and calculate the values needed for our safety stock calculations. An important part of this assignment was calculating  safety stock at service levels of 75%, 90%, and 95%. We also completed the optional portion of the assignment, which involved using a non-parametric approach to calculate safety stock. For this portion, we used **mquantiles()** from SciPy as part of our calculations. When we were  comparing the two methods at a 95% service level, we found that the non-parametric approach resulted in a slightly lower average safety stock. Both methods identified the same SKU as having the highest safety stock requirement. I found this interesting because it showed how different methods of calculating safety stock can create different results all while using the same dataset.

### Key Takeaways

These assignments helped me become more comfortable working with larger datasets in Python. I gained a better understanding of how to use pandas to manipulate data and perform calculations on grouped data. One of the more important things I took away from these assignments was how much data cleaning can influence the results of an analysis. Looking at our original cleaning methods in Assignment 2 helped show this. It also helped me understand why removing data is not always the best approach when dealing with missing or unusual values. I found it helpful to apply what we have been learning in Python to supply chain concepts covered in our other courses. Calculating safety stock using a larger dataset gave me a better understanding of how Python can be used in inventory management and how it can make performing calculations on large data sets of SKUs easier.

[Assignments 1 & 2 Repository](https://github.com/AdamSchroeder27/OM_620_Assignments_1&2)
