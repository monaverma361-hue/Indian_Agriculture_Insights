# Indian Agriculture Insights - Project Summary

## Project Overview

This project analyzes Indian crop-wise agricultural data across recent years, focusing on area, production, and yield patterns. The goal is to understand which crops dominate total production, how production and yield change over time, and where agricultural growth appears to come from: expanded cultivation area, improved productivity, or both.

## Dataset

The analysis uses the All-India crop-wise area, production, and yield dataset located in the `Data` folder. The original dataset is in wide format, with separate columns for each metric-year combination, such as `Area-2021-22`, `Production-2021-22`, and `Yield-2021-22`.

Key fields after cleaning and reshaping:

- `Crop`: crop or crop group name
- `Season`: agricultural season such as Kharif, Rabi, Summer, or Total
- `Year`: agricultural year
- `Area`: cultivated area
- `Production`: total crop production
- `Yield`: production efficiency per hectare

## Data Preparation

The notebook first loads the raw crop dataset and inspects the structure, missing values, and column types. Since the original dataset is wide, it is reshaped into a long-format table using `pd.wide_to_long()`.

This transformation makes the data easier to analyze because each row represents one crop-season-year observation with its corresponding area, production, and yield values.

Missing rows where `Area`, `Production`, and `Yield` are all unavailable are removed to create a cleaner analytical dataset.

## Exploratory Data Analysis

The EDA focuses on the following questions:

- Which crops have the highest total production?
- How does production change year by year?
- How does yield change year by year?
- Which crops are increasing or decreasing over time?
- Are high-production crops also improving in yield?

## Key Findings

### Top Crops by Production

Sugarcane is the dominant crop by total production volume. Its production scale is much larger than most other crops, which can visually distort charts if plotted together with smaller crops.

Other major categories such as Total Food Grains, Cereals, Rice, Wheat, Maize, Cotton, Total Oil Seeds, and Total Pulses also appear among the top production contributors.

### Production vs. Yield

Production and yield do not always move together. Some crops may show rising production because of increased cultivated area, while yield remains stable or grows slowly. This distinction is important because production growth does not always mean improved farming efficiency.

### Sugarcane Scale Effect

When Sugarcane is included in trend plots, it dominates the y-axis and makes other crop trends harder to see. Excluding Sugarcane gives a clearer view of the remaining top crops and their year-wise movement.

### Trend Analysis

The project calculates crop-wise trends for both production and yield using year-wise values. Crops are classified as increasing, decreasing, or stable based on the slope of their trend line.

This helps identify:

- Crops with increasing production and increasing yield
- Crops where production is increasing but yield is not improving
- Crops showing decline across production or yield

## Visualizations Created

The project includes both static and interactive visualizations:

- Top 10 crops by total production
- Year-wise production trend
- Year-wise yield trend
- Production and yield trends excluding Sugarcane where needed
- Log-scale boxplots for production and yield distribution across crops
- Interactive Plotly charts saved as HTML files

Generated visual assets are stored in the `images` and `interactive_plots` folders.

## Project Outcome

This analysis provides a clear view of India's crop production landscape, highlighting dominant crops, productivity patterns, and changing agricultural trajectories. It also shows why production volume and yield should be studied together: production explains total output, while yield reveals efficiency.


