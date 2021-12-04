Quick script(s) for consolidating various stock metrics into a single convenient file. 

# Requirements
* Python 3
* pandas
* numpy

# Usage
* Download data from https://www.morningstar.ca/ca/
* Place financial data in `\financialsData`: Morning star (select stock) -> financials -> quote -> all financials data -> balance sheet -> export to .csv
* Place key ratio data in `\keyRatiosData`: Morning star (select stock) -> performance -> key ratios -> full key ratios data -> export to .csv
* Run `python3 financialsData.py` and `python3 keyRatiosData.py` which will create two `.csv` files. 
* Analyze from there. 