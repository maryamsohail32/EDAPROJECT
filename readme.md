# EDA Project: Diamonds

**Course:** Python for AI, Ashri Tech (NASTP)
**Question:** What makes a diamond expensive?

## About the project
This is an Exploratory Data Analysis (EDA) project on the diamonds dataset.
The data has 53,940 diamonds with carat, cut, color, clarity, size (x, y, z)
and price.

## What I did
1. **Load** the data with pandas and look at the first rows.
2. **Inspect** the shape, column types, summary statistics and missing values.
3. **Clean** the data: removed rows where a size (x, y or z) is 0, because a
   diamond cannot have size 0, and removed rows with impossible sizes
   (y or z above 20). 53,917 rows were left.
4. **Explore** with groupby tables, a correlation, and 4 charts:
   price distribution, carat vs price, average price by cut, and
   average carat by cut.
5. **Conclude** the findings below.

## Key findings
- Carat is the strongest thing linked to price (correlation 0.92).
- Ideal cut has the lowest average price, because Ideal diamonds in this
  data are smaller on average.
- Size and cut are mixed together, so we cannot say cut alone sets the price.

## Files
- `Project-1-diamonds.ipynb` - the full analysis notebook with outputs
- `diamonds.csv` - the dataset

## How to run
Open the notebook in Jupyter or Google Colab, keep `diamonds.csv` in the
same folder, and run all cells from top to bottom.
