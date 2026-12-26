# cafe Sales Data Cleaning and Analysis (2023)
1. Objective
This project cleans a cafe sales dataset for 2023 and summarises its
sales. It checks data quality, handles missing values, corrects data
types, reviews outliers, and charts the results.
2. Dataset
The input file is dirty_cafe_sales.csv, containing 10,000 rows and 8
columns. Every column initially loads as text.

  Column             Meaning                               Type after cleaning
  Transaction ID     Unique sale identifier                string
Item               Product sold                          category
Quantity           Units sold                            int64
Price Per Unit     Price of one unit                     float64
Total Spent        Value of the sale                     float64
Payment Method     Cash, Credit Card or Digital Wallet   category
Location           In-store or Takeaway                  category
Transaction Date   Date of sale                          datetime
3. Tools and How to Run
The notebook uses Python with pandas, NumPy and Matplotlib.
1. Keep the CSV file in the same folder as the notebook.
2. The code expects the filename dirty_cafe_sales.csv. Rename the
   file if it has a suffix such as _1.
3. Open the notebook in Jupyter.
4. Choose Restart Kernel and Run All.
4. Data Quality Findings
Missing data appears as blank cells, ERROR or UNKNOWN.

  Column               Missing or invalid   Share of rows
  Location                          3,961           39.6%
Payment Method                    3,178           31.8%
Item                                969            9.7%
Price Per Unit                      533            5.3%
Total Spent                         502            5.0%
Quantity                            479            4.8%
Transaction Date                    460            4.6%
Transaction ID                        0              0%

There are no fully duplicated rows and no repeated Transaction IDs, so
no rows were removed as duplicates. There are 141 rows that match an
earlier row in everything except the ID. They are kept because two
customers can make the same purchase on the same day.
5. Cleaning Method
Text is trimmed, ERROR and UNKNOWN become missing values, and
numbers and dates are converted to proper types. Category spellings were
already consistent.
  Column                  How missing values are  Reason
handled                 
  Price Per Unit          Menu price, otherwise   Each item has one price
Total ÷ Quantity        

  Quantity                Total ÷ Price           Exact calculation

  Total Spent             Quantity × Price        Exact calculation

  Item                    Inferred from a unique  Prices 3 and 4 each
price, otherwise        match two items
Unknown               

  Payment Method,         Unknown               Filling with the mode
Location                                        would distort results
Transaction Date        Left empty              Dates cannot be
reliably inferred
Menu Prices
  Item         Price
  Cookie           1
Tea            1.5
Coffee           2
Cake             3
Juice            3
Sandwich         4
Smoothie         4
Salad            5

Rows whose numbers still could not be recovered were deleted: 26
rows.
6. Outliers
The IQR method flags values more than 1.5 × IQR outside the middle half
of the data.
- Quantity and Price Per Unit have no outliers.
- Total Spent has 268 values above the limit of 24.
- These are sales of 25 (5 salads at 5 each).
- They are retained because they are valid sales.
7. Before and After Cleaning
  Measure                         Before    After
  Rows                            10,000    9,974
Blank values                     6,826      460
ERROR or UNKNOWN values      3,256        0
Duplicate rows                       0        0
Columns with correct type       4 of 8   8 of 8

The 460 remaining blanks are all missing dates. The text label Unknown
is used on purpose and is not counted as blank.
8. Results
  Measure                    Value
  Total revenue             89,042
Transactions               9,974
Units sold                30,170
Average order value         8.93
Median order value             8
Units per transaction       3.02

Note: The dataset does not state a currency.
Revenue by Item
  Item         Revenue   Units   Revenue share
  Salad         19,095   3,819           21.4%
Sandwich      13,716   3,429           15.4%
Smoothie      13,344   3,336           15.0%
Juice         10,515   3,505           11.8%
Cake          10,404   3,468           11.7%
Coffee         7,808   3,904            8.8%
Tea            5,475   3,650            6.1%
Unknown        5,087   1,461            5.7%
Cookie         3,598   3,598            4.0%
Order Size
  Order value                Share of transactions   Share of revenue
  Small (below 5)                            31.6%              10.6%
Medium (5 to below 10)                     30.0%              23.4%
Large (10 and above)                       38.4%              66.0%
9. Charts in the Notebook
The notebook includes:
- Box plots for the three numeric columns
- Monthly sales and monthly transactions, as two separate charts
- A six-chart summary covering:
  - Item revenue
  - Item units
  - Monthly revenue
  - Payment method
  - Location
  - Missing values before cleaning
10. Key Insights
- Salad earns the most revenue, while Coffee sells the most units.
- Salad, Sandwich and Smoothie contribute about 52% of revenue.
- Large orders bring in about two thirds of revenue.
- Monthly revenue stays between about 6,600 and 7,400.
11. Limitations
- Sales without a date are left out of the monthly charts.
- About 40% of revenue has an unknown location, so location
  comparisons are weak.
- Some items remain Unknown, so item totals may be understated.
- There is no cost or customer data, so profit and repeat visits
  cannot be measured.
12. Recommendations
- Test a Salad and drink combo to raise order value.
- Make payment method and location compulsory at billing.
- Fix the source of ERROR and UNKNOWN entries.
- Record item costs so profit can be analysed.