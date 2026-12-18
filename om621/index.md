---
layout: default
title: OM 621 Assignments
permalink: /om621/
---

## Accessing the Project

To explore the Python analysis, open the notebook located in the notebooks folder. The notebook uses Pandas and Plotnine, and the corresponding dataset is located in the data folder.

To interact with the dashboard and its slicers, download the Power BI report from the pbi folder and open it in Power BI Desktop. If refreshing the report, the data source paths may need to be updated to match the location of the downloaded datasets.

# OM 621 Assignments: Transportation Cost Estimation and Forecasting

## Executive Summary

For my OM 621 assignments at California State University San Marcos, I worked on a transportation cost estimation and forecasting project using Taylor Guitars as the company for a hypothetical consulting case study.

The main problem I focused on was the delay between when a shipment takes place and when the transportation invoice is received. Without knowing how much money has already been spent on transportation, departments may have difficulty tracking current expenses and planning future budgets.

Each of the three assignments focused on a different part of the problem:

- **Assignment 1:** Understanding the business problem, writing a three-minute story, and creating a storyboard.
- **Assignment 2:** Using Python to analyze historical transportation data and create refined visualizations.
- **Assignment 3:** Creating an interactive Power BI dashboard to analyze transportation costs, invoice delays, and forecast future spending.

Looking at the data, I found that invoice delays varied by transportation mode, higher invoice amounts were generally associated with longer delays, and transportation spending appeared to follow a similar seasonal pattern each year. I used what I learned from the data analysis to create a Power BI dashboard that displays historical transportation costs and provides a 12-month forecast.

### Project Resources

### Project Resources

- [OM 621 GitHub Repository](https://github.com/AdamSchroeder27/OM_621_Assignments)
- [Python Analysis Notebook](https://github.com/AdamSchroeder27/OM_621_Assignments/blob/main/notebooks/assignment_2.ipynb)
- [Python Visualizations](https://github.com/AdamSchroeder27/OM_621_Assignments/tree/main/plots)
- [Power BI Dashboard](https://github.com/AdamSchroeder27/OM_621_Assignments/blob/main/pbi/Assignment%203.pbix)
- [Transportation Datasets](https://github.com/AdamSchroeder27/OM_621_Assignments/tree/main/data)

## Assignment 1 — Storytelling with Data

### Business Problem

For this assignment, I chose Taylor Guitars, a company based in El Cajon, California. My goal was to look at how delayed transportation invoices could affect the company's ability to track expenses and make decisions regarding future supply chain budgets.

### Who, What, and How

**Who:** The Director of Supply Chain Management, along with leaders in finance, sourcing, manufacturing, operations, and warehousing.

**What:** Help decision makers better understand how outstanding transportation invoices can affect their current spending and future budgets.

**How:** Compare historical transportation costs and invoice delays, explore different forecasting methods, and present the findings using visualizations that are relevant to the audience.

### Three-Minute Story

Taylor Guitars uses several modes of transportation to move materials and finished products through its supply chain. A large portion of this transportation is done by third-party global logistics and transportation companies. One of the main problems that Taylor is facing is that the final transportation invoice may not arrive until weeks or even months after the shipment has already taken place. This can make it difficult for decision makers to know exactly how much money has already been allocated to transportation. When these costs are not invoiced right away, Taylor Guitars may be making budgeting decisions with incomplete information.

Transportation costs can also change depending on the mode of transportation as well as which third-party company is being used. To better understand the problem, I would compare the original transportation quote from the companies with the forecasted cost and the final invoiced amount. I would also track how long it takes each company to send an invoice after a shipment occurs.

A possible solution to this would be to use Taylor Guitars' SYSPRO ERP system to track an estimated transportation cost when a shipment takes place. The estimate could first be based on the carrier quote and then fine-tuned using the historical transportation data that is already stored in SYSPRO. I would also use the reporting functions in the system to compare past estimates with actual invoiced costs to look for patterns and trends that could improve future forecasts.

This would allow the forecasting method to become more accurate over time as more data is accumulated. My ultimate goal will be to assist the key decision makers at Taylor in having a better understanding of the delayed invoices by fine-tuning their forecasting so it more accurately reflects the actual price. If Taylor can estimate transportation expenses earlier, department would have a better idea of their current spending and could make more informed decisions when planning future supply chain budgets.

### Storyboard

Before working with the data, I created a storyboard to organize how I wanted to present the business problem and my proposed solution to the decision makers at Taylor Guitars.

![Assignment 1 Storyboard](plots/storyboard.png)

## Assignment 2 — Transportation Data Analysis Using Python

For the second assignment, I received a dataset containing transportation records from 2022 through 2024. I used Pandas to work with the data and Plotnine to create visualizations. The dataset was provided as part of the course and is not actual Taylor Guitars transportation data.

### Step 1: Reviewing the Available Data

The first thing I did was compare the information provided in the dataset with the information I had requested in Assignment 1. While the dataset contained shipping dates, invoice dates, transportation modes, and invoice amounts, it was missing several pieces of information that I wanted to use, including carrier quotes, previous forecasts, shipment weights, and historical fuel prices.

I also found 8,250 records with missing manufacturing site information and 642 records with missing transportation mode information. These missing values could affect the results when comparing activity across different manufacturing sites and transportation modes.

### Step 2: Exploring Transportation Activity

To become more familiar with the data, I looked at which manufacturing sites placed the most transportation tasks and which modes of transportation were used most often.

Manufacturing site US77 had the most transportation tasks by a large margin. This was still the case when separating the manufacturing sites by region. Less than truckload was the most frequently used transportation mode, followed closely by full truckload.

I chose to use horizontal bar graphs because some of the transportation mode names were relatively long and difficult to read when displayed along the x-axis.

![Transportation Tasks by Mode](plots/Transportation%20Tasks%20by%20Mode.png)

### Step 3: Calculating and Analyzing Invoice Delays

Since the dataset did not include an invoice delay column, I converted the shipping and invoice dates into datetime format and calculated the difference between the two dates.

I then created histograms and density plots to compare delays across regions and manufacturing sites. I used facets to separate the graphs because having all the data on one graph made it difficult to compare the different distributions.

Looking at the graphs, the delays appeared to be relatively similar across the three regions, with most invoices received within approximately five weeks. There were more noticeable differences between manufacturing sites, with some sites having longer delays than others.

I also created scatterplots to see whether there was a relationship between invoice amounts and delays. From the graphs, I found that higher invoice amounts were generally associated with longer delays. This relationship appeared across the different regions and manufacturing sites, although it does not necessarily mean that one causes the other.

### Step 4: Comparing Delays by Transportation Mode

After looking at delays across regions and manufacturing sites, I wanted to see how much they differed depending on the mode of transportation.

I created separate histograms for each transportation mode and added a frequency polygon to make it easier to see the overall shape of each distribution.

One of the main differences I found was that container shipments generally had longer delays that were more spread out, while air and parcel shipments generally had shorter delays.

![Invoice Delay Distribution by Transportation Mode](plots/Invoice%20Delay%20Distribution%20by%20Transportation%20Mode.png)

### Step 5: Exploring Transportation Spending Over Time

The first line graph I created showed individual invoice amounts over time. Since there were so many transactions in the dataset, the graph was cluttered and made it difficult to see any trends or seasonal patterns.

To make these patterns easier to see, I grouped the invoice amounts by month based on the shipping date and created a separate line graph for each transportation mode.

Looking at the graphs, there appeared to be a similar seasonal pattern each year from 2022 through 2024. However, there were still differences between transportation modes. For example, expedited air, less than container load, and less than truckload appeared to have increases in spending over time, while other modes remained more consistent.

I think these differences are important when forecasting transportation costs because it may make more sense to forecast each mode separately rather than using one overall forecast.

![Monthly Invoice Amounts by Transportation Mode](plots/Monthly%20Invoice%20Amounts%20by%20Transportation%20Mode.png)

## Assignment 3 — Microsoft Power BI Dashboard

For the third assignment, I used what I had learned from the previous two assignments to create an interactive dashboard in Microsoft Power BI.

Along with the transportation dataset, I received two additional datasets containing manufacturing site and division information. I used Power Query to make changes to the data, created relationships between the tables, and used DAX to calculate the number of days between when a shipment took place and when the invoice was received.

### Transportation Cost Overview

The purpose of the overview page is to give the audience a general understanding of how much money is being spent on transportation.

I included total transportation costs broken down by transportation mode and region, along with total costs and average invoice delays for each manufacturing site. I also added a slicer so users can view the information for specific years.

![Transportation Cost Overview](pbi/overview.png)

### Delay Analysis

The delay analysis page focuses on how long it takes to receive invoices depending on the mode of transportation.

I included standard deviation error bars because looking at the average delay alone does not show how much individual delays differ from each other. I also included histograms to make it easier to compare the distribution of delays across the different transportation modes.

Users can filter the data by manufacturing site, division, and year.

![Delay Analysis](pbi/delay_analysis.png)

### Forecasting by Mode

Since I found that seasonal patterns appeared to play a role in transportation spending in Assignment 2, I created a line graph showing historical monthly transportation costs and a 12-month forecast.

I set the forecast to account for a 12-month seasonal pattern. I also included slicers for manufacturing site, division, and transportation mode so users can see how the forecast changes depending on what part of the business they are looking at.

![Forecasting by Mode](pbi/forecasting_by_mode.png)

### Data, Terms, and Definitions

The last page of my dashboard provides information about the project, where the data came from, the resources I used, and definitions of terms that users may not be familiar with.

![Data, Terms, and Definitions](pbi/data_terms_and_definitions.png)

[Download the Power BI Report](https://github.com/AdamSchroeder27/OM_621_Assignments/blob/main/pbi/Assignment%203.pbix) to interact with the dashboard in Power BI Desktop.

## Conclusion

Throughout these three assignments, I went from trying to understand the business problem and what information I would need to solve it, to working with the data and creating an interactive dashboard.

One of the things that stood out to me was how similar the seasonal patterns were from year to year, even though the different transportation modes had different costs and invoice delays. I think having a better understanding of these patterns could help supply chain and finance departments prepare for periods when transportation spending is likely to increase or decrease.

If I were to continue working on this project, I would like to use some of the information I originally requested in Assignment 1, especially carrier quotes and previous forecasts. This would help me compare estimated transportation costs with actual invoiced amounts and see whether a new forecasting method is giving more accurate estimates.

## Repository Structure

- `data/` — Transportation, manufacturing site, and division datasets.
- `notebooks/` — Python notebook containing the analysis and visualizations.
- `plots/` — Refined Python visualizations and Assignment 1 storyboard.
- `pbi/` — Power BI report and dashboard screenshots.

## References

- OM 621 course materials, Professor Majid Karimi, California State University San Marcos.
- Transportation datasets provided as part of OM 621.
- Additional references are included in the original assignment notebook and Power BI report.
- ChatGPT assisted with organizing proofreading the markdown and converting the dashboard screenshots to PNG.