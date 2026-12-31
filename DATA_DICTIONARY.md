# Data Dictionary

This document describes the 19 columns included in the **SEC 13F: Berkshire & Super Investors 2013–Present** datasets.

## Column Definitions

| Column Name | Data Type | Description |
|---|---|---|
| Investor CIK | Text | The unique Central Index Key (CIK) assigned to the investor by the SEC. |
| Investor Name | Text | The name of the investor as reported in the SEC filing. |
| Investor Portfolio Value ($) | Integer | The total holding value reported in the investor's Form 13F filing for the quarter, in US dollars, before filtering excluded securities. |
| Holdings Quarter | Text | The quarter for which the data is reported (e.g., 2026Q3). |
| Holdings Quarter End Date | Date | The last calendar date of the holdings quarter. |
| Disclosure Date | Date | The actual date when the Form 13F-HR was filed. |
| CUSIP | Text | The unique nine-character identifier assigned to a security. |
| Ticker | Text | The ticker symbol used to identify the security associated with each reported holding. |
| Issuer Name | Text | The name of the company issuing the security. |
| Security Class | Text | The class of the security (e.g., common stock, Class A shares). |
| Number of Shares at Start | Integer | The number of shares of the security held at the beginning of the quarter. |
| Number of Shares at End | Integer | The number of shares of the security held at the end of the quarter. |
| Change in Number of Shares | Integer | The change in the number of shares of the security from the beginning to the end of the quarter. |
| Holding Value at Start ($) | Integer | The market value of the security held at the beginning of the quarter, in US dollars. |
| Holding Value at End ($) | Integer | The market value of the security held at the end of the quarter, in US dollars. |
| Change in Holding Value ($) | Integer | The difference in the holding value from the start to the end of the quarter, in US dollars. |
| Holding Fraction at Start | Decimal | The proportion of the security's holding value relative to the total value of included holdings at the beginning of the quarter. |
| Holding Fraction at End | Decimal | The proportion of the security's holding value relative to the total value of included holdings at the end of the quarter. |
| Change in Holding Fraction | Decimal | The difference between the holding fractions at the end and beginning of the quarter. |

## Data Interpretation

- Each record represents a security holding for a specific investor and holdings quarter.
- The combination of `Investor CIK`, `Holdings Quarter` and `CUSIP` uniquely identifies each record.
- Dates are expressed in `YYYY-MM-DD` format.
- Holding fractions are expressed as decimals (e.g., 0.25 represents 25%).
- All change columns are calculated as the ending value minus the starting value.

For dataset coverage, data sources, limitations and licensing information, see the [README](README.md).
