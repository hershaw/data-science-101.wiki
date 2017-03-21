Data Science 101 - Part 2 Data Cleaning

## Detecting data problems

### Defining data problems
- Missing data - over x% missing
- Outliers - data that the analist considers not representation of the population
- Repeated data

### Finding data problems

- Missing data
    - count nulls
    - plot the % nulls in each feature
- Outliers
    - histograms
    - scatter plots (punting on this for now)
    - 2 or 3 sigma rules
    - p01, p99
    - Hugo's algorithm
- Repeated data
    - `df.duplicate`

## Dealing with Data problems

The correct ways to do this depends, here are some of the things you can do

- Kill outliers
    - masks
    - drops
- Impute missing
    - Differences between numerical and categorical
    - median, mean, value
    - Drop column if too many are missing
