This project is created to host the necessary software and documentations to analyze and answer the questions proposed in our final project.

To find a topic worth of study, we set out to explore the relationship among the usage of pesticide and whether the deployment of such substance would have affected the honey bee population and the honey price.

# Abstract

Honey bees are a significant contributors to ecology and agriculture within the United States. Since the early 2000s, the slogan “Save the Bees” has been spreading rapidly across America, and it has been evident that bees are dying at a swift pace. Many of
these campaigns focus on harmful pesticides that kill much of the bee populations. There is also a huge astigmatism against honey as it is their main production, and bees can be harmed to produce honey. This project aims to determine the correlation, if at all, between the population of bees in the United States, the use of bee-killing pesticides, and the sale of honey.

To make an informed analysis, multiple datasets have been derived from different sources. The first dataset looks at the number of bee colonies in different states, and was found on the website for the U.S. Department of Agriculture National Agricultural Statistics Service Quick Stats Dataset.

The second dataset looks at the pounds of honey and the prices of honey for different states, and was retrieved from the website of the National Agricultural Statistics Service (NASS) of the U.S.

Department of Agriculture. Finally, the third dataset, created by the Department of the Interior’s US Geological Surveyor Nancy T Baker, looks into the use of pesticides in the United States.

This poster focuses on the various aspects of the project itself. We begin by stating our hypotheses about the given topics of bees population, honey production sales, and pesticide usage sales. We, then, highlight our process for analyzing the datasets for potential patterns as well as initial analysis. Furthermore, a deeper analysis is provided through given code and data visualization. Finally, our conclusion summarizes the findings of this project as well as whether our hypotheses were supported or not.

# Questions and Hypothesis

The following states the two questions that drove
this project.

1. What is the relationship between the national honey production and the honey bee colony population in the United States between the years of 1998 and 2014 and how does this relationship affect the average honey production prices? We hypothesize that the declining bee population has lowered honey production sales.

2. How has the use of harmful bee killing pesticides correlated with the number of honey bee colonies in the United States between the years 1998 and 2014? We hypothesize that the number of honey bee colonies will increase as the amount of harmful bee killing pesticides decreases and vice versa.

# Analyzing Datasets and Driving Conclusions

## Workflow for Data analysis

![workflow_for_data_analysis](Visualization/workflow-for-data-analysis.png)

## Exploratory Data Analysis

Initial data patterns within the individual datasets are plotted using Tableau and Google Sheets.

The graphs in Fig. 1 reflect the bee colony populations in both 1998 and 2014, which highlights the changes in populations between those years.

![honey_bee_population_in_1998_and_2014](Visualization/honey_population_first_last.png)

Fig. 1 The honey bee population in both 1998 and 2014.

![honey_bee_populations_between_1998_to_2004](Visualization/ezgif.com-apng-to-gif.gif)

Fig. 2 depicts the honey bee colonies over the years between 1998 to 2014.

There is also a video of the same gif. Please click the picture below to link to the video.

[![bee population over the years](media/1998.png)](https://vimeo.com/379460628)

## Model Application

Multiple graphing techniques programmed in R are used to inspect and aggregate the datasets.

### Question 1

The graph in Fig. 3 demonstrates the correlation between honey production and bee colony population for all states from 1998 to 2014. However, the second graph shows that there is no correlation when honey price data is accounted for.

![Final_correlation](Visualization/Final_Correlation.png)

Fig 3 The correlation between Honey bee colonies and the honey production.

![bee_population_and_production_vs_honey_price](Visualization/newplot.png)

Fig. 4 Honey bee population and production's effect on honey price.

### Question 2

The graph in Fig. 5 shows that there is not a correlation between bee colony population and pesticide usage for all states from 1998 to 2014. Our model is the blue line.

![correlation_between_bee_population_and_pesticide_usage](Visualization/Final_CN.png)

Fig. 5 Correlation between Honey bee colonies and pesticide usage.

## Honey Price in cents between 1998 ~ 2014

The grah in Fig. 6 demonstrates the change in the price of honey from 1998 to 2014 for each state.

![Honey_Prices_per_state_over_1998-2014_Visualizations](Visualization/Honey_Prices_per_state_over_1998-2014_Visualizations.png)

Fig. 6 Change in honey price from 1998 to 2014.

# Conclusion

We found the data analysis to be inconclusive. There is a relationship between bee colony population and honey production, however, there is no direct linear relationship with the price of honey. Additionally, the number of unique types of pesticides used within a given state does not correlate with the bee colony population within that state.