# AML Transaction Monitoring and Sanctions Screening in Excel

This is a practice project. I made it in Excel and Power Query to understand how an AML analyst checks transactions. All customers and amounts are sample data, they are not real.

## Why I made it

A compliance team gets new transaction files every day. It takes a lot of time to check them by hand, and it is easy to miss something. That's why I wanted one Excel file which collects the daily files and shows which transactions a person should check first.

## How it works

1. Power Query takes all CSV files from the `Transactions` folder and puts them in one table.
2. It cleans the names, countries and dates.
3. It compares every customer with the sanctions list, firstly by customer ID and secondly by name.
4. It checks the amounts.
5. Every transaction gets one status.

| Status | When |
|---|---|
| SANCTIONS REVIEW | The customer ID is in the sanctions list |
| POTENTIAL MATCH - MANUAL REVIEW | The ID is different, but the name is in the sanctions list |
| TRANSACTION REVIEW | The amount is above 10,000 and the customer is high risk, or the customer made small transactions which are above 10,000 together in 7 days |
| NORMAL | Nothing was found |

The order is important. A customer from the sanctions list is always shown as SANCTIONS REVIEW, even if the amount is small.

## Why I check the name too

The first version compared only the customer ID. This was a mistake, because a real sanctions list does not know the IDs of my customers. In the sample data David Miller and Robert Taylor are in the list with another ID, so the first version showed them as NORMAL.

The same name does not always mean the same person. That's why the file does not say that it is a match. It only asks a person to check the date of birth, country and documents.

## Result with the sample data

There are 21 transactions and 11 of them need a check: 6 for sanctions, 2 for the name and 3 for the amount. One of the last three is Alex Brown. He took out 7,500 on 1 August and 6,800 on 5 August. Each amount is below 10,000, but together it is 14,300.

![Dashboard](images/dashboard.png)

![Review report](images/review_report.png)

## Files

- `AML_Monitoring_Model.xlsx` - main file with Power Query, dashboard and review report
- `Transactions/` - daily transaction files
- `Reference_Data/Sanctions.csv` - sample sanctions list
- `Output/AML_Review_Report.xlsx` - only the transactions which need a check

## How to use it

1. Download the whole folder.
2. Open `AML_Monitoring_Model.xlsx`, go to Data > Queries & Connections and open `ProjectFolder`. Write the path of the folder on your computer.
3. Press Data > Refresh All and save the file.
4. For a new day, put the new CSV file in the `Transactions` folder and press Refresh All again.

`AML_Review_Report.xlsx` has its own path in the `Source` step of the query, so it should be changed there too. The files need Excel 365, because I used the FILTER and VSTACK functions.

## Limitations

- The name must be written in the same way. For example, Ahmed Khan and Akhmed Khan will not match.
- The limit of 10,000 is my example. It is not taken from a law.
- Customers with medium risk are not flagged when the amount is above 10,000.
- The files do not have a currency column.
- The sanctions list has only four sample names. It is not the EU or UN list.

This is a learning project and it should not be used for real compliance decisions.

Zafarbek Ergashov
