Data Science 101 - Part 2 Data Cleaning

## organizers TODO

### For Sam

- split up Pedro's notebook into the `missing-and-repeated` and `outliers` notebooks.
- create the READMEs in each of the directories
  - explain what the directory is for
  - provide a few code snippets to get them started
- make sure that the data is easy to import 

## Class structure

- We will work in the branch `class2`
- The directory structure will be as follows:
```
└── class2
    ├── 00-detection
    │   ├── examples
    │   │   ├── 00-pandas-masks.ipynb
    │   │   ├── 01-missing-and-repeated.ipynb
    │   │   └── 02-outliers.ipynb
    │   └── titanic
    └── 01-clean
        ├── examples
        │   ├── 01-kill.ipynb
        │   └── 02-impute.ipynb
        └── titanic
```

## Detecting data problems

### Defining data problems
- Missing data - over x% missing
- Outliers - data that the analist considers not representation of the population
- Repeated data

### Finding data problems

- Missing / repeated data
    - count nulls
    - plot the % nulls in each feature
    - `df.duplicate`
- Outliers
    - histograms
    - 2 or 3 sigma rules
    - p01, p99
    - [Hugo's algorithm](http://stackoverflow.com/questions/22354094/pythonic-way-of-detecting-outliers-in-one-dimensional-observation-data)
    - scatter plots (punting on this for now)

## Dealing with Data problems

The correct ways to do this depends, here are some of the things you can do

- Kill outliers
    - masks
    - drops
- Impute missing
    - Differences between numerical and categorical
    - median, mean, value
    - Drop column if too many are missing

## Datasets

### for examples

A Dataframe with 3 columns and 100 rows

- `age`
  - not normally distrubuted
  - 5% nulls
  - 3% ambiguous outliers
  - 5% clear outliers (outside of p01, p99)
- `gender`
  - 40% 'male'
  - 55% 'female'
  - 2% 'MALE'
  - 3% `null`
- `height`
  - normally distributed
  - 3% 2-sigma outliers
  - 2% 3-sigma outliers

### real-world (titanic)

There are some nulls that already exist in the data but we will need to introduce some outliers / problems ourselves.


## presentations

1. Intro / agenda (Sam)
    - Motivation
    - Describe schedule
1. Detecting data problems (Pedro)
    - definition of data problems
    - what is a null
    - what is an outlier
        - sigma rules, percentiles, etc.
        - Hugo's algorithm when using percentiles becomes problematic
1. Cleaning data (Hugo)
    - creating and subsetting data with pandas masks
        - array of bools that are created with regular python inequalities or equalities
        - subset data on series, dataframes
    - using the masks to clean data
        - dropping rows / columns
        - imputing data in the series

## notebooks

TODO



