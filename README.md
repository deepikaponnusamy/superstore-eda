# Superstore Sales: Exploratory Data Analysis

**Question:** What drives sales and profit for this retailer, and where is it losing money?

**Tools:** Python, Pandas, NumPy, Matplotlib, Jupyter

## Dataset
- Public "Superstore" retail dataset (Kaggle). 9,994 order lines, 21 columns, orders from 3 Jan 2014 to 30 Dec 2017.
- Data quality: no missing values and no duplicate rows. Order and ship dates were stored as text and converted to dates. Ship time ranges from 0 to 7 days, with no negative values.
- Each row is an order line (one product within an order), not a whole order.

## Headline numbers
- Total sales about 2.30 million and total profit about 286 thousand, an overall margin of about 12.5%.
- 1,871 order lines (18.7%) lose money.
- Sales are strongly right-skewed: the median line is 54.49 but the largest is 22,638, so medians and log scales are used when describing sales.

## Findings

### 1. Discounts of 30% or more are where money is lost
| Discount level | Order lines | Total profit | Average profit per line |
|---|---|---|---|
| Below 30% | 8,601 (86%) | +421,773 | +49 |
| 30% or more | 1,393 (14%) | -135,376 | -97 |

- Average profit per line turns from positive at a 20% discount (+24.70) to negative at 30% (-45.68).
- The 14% of lines discounted 30% or more lose an amount equal to about 47% of the total net profit.
- The share of deep-discount lines stayed at about 14% in every year (2014 to 2017), so this is a lasting pattern and not a one-year event.
- Correlation between discount and profit is only -0.22 because the effect is a sharp drop and not a straight line. The scatter plot shows it clearly.
- Discount has almost no relationship with quantity (correlation 0.01), so in this data deeper discounts do not show larger quantities per line.

### 2. The losses are concentrated in a few sub-categories, and discounts explain them
Profit on lines below 30% discount compared with lines at 30% or more:

| Sub-category | Below 30% discount | 30% or more |
|---|---|---|
| Binders | +68,732 | -38,510 |
| Tables | +12,973 | -30,698 |
| Machines | +32,940 | -29,555 |
| Bookcases | +7,625 | -11,098 |
| Appliances | +26,768 | -8,630 |

- Binders, Tables and Machines together lose 98,763 on deeply discounted lines, about 73% of the 135,376 net loss on those lines.
- Tables and Bookcases lose money overall (-17,725 and -3,473), but both are profitable at lower discounts. Their losses come from discounting and not from the products themselves.
- Machines look weak overall (margin 1.8%) for the same reason.
- Accessories, Art, Envelopes, Fasteners, Labels, Paper and Storage never receive discounts of 30% or more, and all are profitable. Copiers is the only sub-category that stays profitable at deep discounts (+2,183).
- Supplies is the only sub-category that loses money without any deep discounts (-1,189, a small amount).
- Furniture's overall margin is 2.5%, against 17.0% for Office Supplies and 17.4% for Technology.
- Copiers (55,618 profit, margin 37%), Phones, Accessories and Paper are the largest profit sources.

### 3. Regions: the one with the most discounting has the lowest margin
| Region | Sales | Profit | Margin | Average discount | Share of lines at 30% or more |
|---|---|---|---|---|---|
| West | 725,458 | 108,418 | 14.9% | 10.9% | 3.7% |
| East | 678,781 | 91,523 | 13.5% | 14.5% | 16.2% |
| South | 391,722 | 46,749 | 11.9% | 14.7% | 10.6% |
| Central | 501,240 | 39,706 | 7.9% | 24.0% | 27.7% |

- Central discounts the most and earns the lowest margin. West discounts the least and earns the highest. This is consistent with discounting explaining the gap.
- The pattern is not perfect: East has a higher deep-discount share than South but a higher margin, so other factors such as product mix probably also matter.

### 4. Sales and profit grow, with strong seasonality
| Year | Sales | Profit | Margin |
|---|---|---|---|
| 2014 | 484,247 | 49,544 | 10.2% |
| 2015 | 470,533 | 61,619 | 13.1% |
| 2016 | 609,206 | 81,795 | 13.4% |
| 2017 | 733,215 | 93,439 | 12.7% |

- From 2014 to 2017, sales rose about 51% and profit about 89%. The margin improved from 10.2% to 12.7%, although it slipped from 13.4% in 2016. That dip is not explained by the discount share, which stayed flat.
- September, November and December account for about 43% of sales and about 40% of profit. January and February are the weakest months. March is consistently strong. The pattern repeats in all four years.
- The peak months are profitable, but November (the biggest sales month) has a below-average margin of 10.1%.
- The share of deep-discount lines in the peak months (13.1%, 14.5% and 12.9%) is no higher than in other months (12.2% to 15.5%), so the peaks are not explained by extra discounting. Monthly margins vary between 8.4% and 17.2%, so something other than discounting drives that variation.

## Recommendations
These are suggestions to test, not proven causes.
1. Review discounts of 30% or more, starting with Binders, Tables and Machines, which account for most of the loss. A discount cap or an approval rule for these sub-categories could be tried.
2. Review discount practice in the Central region, which has the highest discounts and the lowest margin.
3. Keep discounting low on the sub-categories that do not need it. Seven sub-categories are already profitable without deep discounts.
4. Plan stock and staff ahead of September and November to December, and look at why November's margin is below average.

## Limitations
- The data is at order-line level and has no cost breakdown, so the reasons behind product margins cannot be fully explained.
- Findings are descriptive. They show where profit and loss occur, not that discounts cause them. The 30% threshold was chosen by reading the discount table and was not estimated by a model.
- No statistical significance tests were run.
- A deep discount may be given to products or customers that were already less profitable. The sub-category comparison reduces this concern but does not remove it.
- The causes of the 2017 margin dip, the November margin and the differences between East and South were not investigated.

## Figures
![Sales distribution](figures/sales_distribution.png)

Sales per order line are strongly right-skewed. On a log scale they look roughly bell-shaped.

![Profit by discount level](figures/profit_by_discount_level.png)

Average profit per line is positive up to a 20% discount and turns negative from 30% onwards. The worst level is 50%.

![Discount vs profit](figures/discount_vs_profit.png)

Every order line's discount against its profit. Large losses appear only at higher discounts.

![Profit by sub-category and discount](figures/profit_by_subcategory_discount.png)

Total profit for each sub-category, split at 30% discount. Binders, Tables and Machines lose the most on deeply discounted lines.

![Monthly sales by year](figures/monthly_sales_by_year.png)

Monthly sales for 2014 to 2017. The same seasonal pattern repeats each year, with peaks in March, September, November and December.

## How to run
1. Download the Superstore CSV from [Kaggle](https://www.kaggle.com/datasets/konstantinognev/sample-superstorecsv) and place it next to the notebook as `Sample - Superstore.csv`.
2. Install the libraries: `pip install pandas numpy matplotlib`.
3. Open `eda_superstore_clean.ipynb` and run all cells.
