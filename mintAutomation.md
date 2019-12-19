Mint is an online finance/budget planner but lacks a .csv import option as of 2019. The following script can be used to speed up importing large amounts of transactions. This project was also used to learn how to control ones computer GUI inputs with python.

# CSV Configuration
The CSV file must have the following headers and be in the form of (example .csv file is provided):

| Date        | Merchant Name | Category | Amount |
| ----------- | ------------- | -------- | ------ |
| 02/27/2019  | Amazon        | Shopping | 30.25  |
| 02/27/2019  | iTunes        | Music    | 5.24   |
| ...         | ...           | ...      | ...    |

## Requirements
Built with Python 3 and the following:
* pyobjc-framework-Quartz
* pyobjc-core
* pyobjc
* PyAutoGUI
* pandas

## Use
1. Use `mouseLocation.py` to find the location of the New Transaction, Date, Notes, and Complete fields in Mint and place the (x,y) values into `mintCSVImport.py`.
2. Run `mintCSVImport.py` and follow the prompts.

Note: You may want to do the first one manually and uncheck "automatically deduct this from my last ATM withdrawal" depending on how you would like to track your data. Mint will remember your saved settings.

## Trouble Shooting
* Website not loading fast enough: Increase `pyautogui.PAUSE` value.
