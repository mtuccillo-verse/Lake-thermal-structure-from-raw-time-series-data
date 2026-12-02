# Lake-thermal-structure-from-raw-time-series-data
PURPOSE: Make heat maps using both raw time series data and interpolated models. Designed to plot raw data with gaps in time or NA values alongside 1-cm and diurnal interpolations calculated with a conservative approach. 

DATA FILE FORMAT: Your data file should be loaded as a csv and should display temperature profile data in long format. This means that you should only have three columns: 
1. dates in YYYY-MM-DD format (column name: "sampledate")
2. water depth of measurement (column name: "depth"), and
3. water temperature (column name: "wtemp").

A couple things to note:
- Because this code is intended to handle large datasets that span years of temperature monitoring, it is currently not compatible with times, only dates. I recommend averaging all measurements within a day to a single temperature day-averaged value. This helps with maintaining data in long format for measurements from independent loggers taken at slightly different times during the day (see below).
- "Long format" means that each depth temperature measurement has its own row, rather than each water depth having its own column. To go from "wide/short format", you'll need to unpivot your temperature data into a single value column. You can do this in R:

WIDE/SHORT FORMAT TO LONG FORMAT 

Assuming your data frame is called "data", make sure it looks like this:
sampledate  2  3  4  5 
June62025  12.1  11.2  11.3  10.5

Where 2, 3, 4, 5 etc. are integers (numeric) that reflect the depth measurements (in meters) for each column of temperature data.

library(tidyr)
data_long <- data %>%
  pivot_longer(
    cols = c(2, 3, 4, 5),  # Columns to reshape
    names_to = "depth",      # New column for water depth
    values_to = "wtemp"      # New column for water temperature
  )

New data should look like this:
sampledate  depth  wtemp 
June62025  2  12.1
June62025  3  11.2
June62025  4  11.3
June62025  5  10.5
