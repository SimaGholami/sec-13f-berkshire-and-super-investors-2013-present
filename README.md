# SEC 13F: Berkshire & Super Investors 2013–Present

Explore what leading investors are holding, buying and selling through historical SEC Form 13F disclosures.

This repository provides structured, analysis-ready historical holdings datasets for financial analysis, investment research, data visualisation and machine learning.

## Available Datasets

| Dataset | Historical Coverage | Records | Format |
|---|---|---:|---|
| Berkshire Hathaway | 2013 Q3 – 2026 Q3 | 2,500 | CSV |

[Download Berkshire Hathaway Holdings (CSV)](https://github.com/SimaGholami/sec-13f-berkshire-and-super-investors-2013-present/releases/download/v2026.Q3.0/Berkshire_Hathaway_13F_Holdings_2013Q3_2026Q3.csv)

Additional Super Investors datasets are planned for future releases.

## Berkshire Hathaway Dataset

| Attribute | Details |
|---|---|
| Historical coverage | 2013 Q3 – 2026 Q3 |
| Quarters | 53 |
| Records | 2,500 |
| Columns | 19 |
| File format | CSV (UTF-8) |

For detailed column definitions, see the [Data Dictionary](DATA_DICTIONARY.md).

## Key Features

- Historical quarterly holdings covering more than 13 years.
- Security identification using CUSIPs and ticker symbols.
- Actual SEC filing disclosure dates.
- Starting and ending share quantities and holding values.
- Quarterly changes in shares, holding values and portfolio weights.
- Tracking of new, increased, decreased and closed positions.
- Structured data suitable for Python, R, SQL, Excel and Power BI.

## Data Sources

- [SEC EDGAR](https://www.sec.gov/edgar/search/) — Form 13F filings.
- [SEC Fails-to-Deliver Data](https://www.sec.gov/data-research/sec-markets-data/fails-deliver-data) — CUSIP-to-ticker mapping.

## Potential Applications

- Historical portfolio analysis
- Portfolio composition and concentration analysis
- Investment activity tracking
- Financial data visualisation
- Quantitative research and machine learning

## Related Projects

[Berkshire Hathaway Portfolio Analytics](https://github.com/SimaGholami/berkshire-hathaway-portfolio-analytics) — Interactive Power BI dashboard analysing Berkshire Hathaway's historical portfolio holdings, concentration and investment activity.

## Important Notes

- Form 13F holdings are reported quarterly, with filings generally due within 45 days of quarter-end.
- Form 13F disclosures represent reportable holdings rather than an investor's entire portfolio.
- The dataset includes share-based holdings and excludes options and principal-amount securities.
- The dataset uses the first Form 13F-HR filing for each investor and reporting quarter, excluding subsequent amendments.
- Changes in shares may reflect corporate actions or security identifier changes rather than actual purchases or sales.
- Ticker symbols are standardised using the latest usable observed mapping and may differ from historical trading symbols.

## Updates

Quarterly dataset updates and expansion to additional investors are planned.

**Latest holdings quarter:** 2026 Q3

## Licence

The published datasets are licensed under the [Creative Commons Attribution 4.0 International Licence (CC BY 4.0)](LICENSE), to the extent that the relevant rights are held by the dataset creator.

## Citation

If you use this dataset in your research, analysis or projects, please provide appropriate attribution:

Sima Gholami. SEC 13F: Berkshire & Super Investors 2013–Present. GitHub.
https://github.com/SimaGholami/sec-13f-berkshire-and-super-investors-2013-present

## Author

**Sima Gholami**

Data Scientist | Financial Data Analytics

[Kaggle](https://www.kaggle.com/simagholamiunsw) | [LinkedIn](https://www.linkedin.com/in/sima-gholami-718618263/)

If you find this dataset useful, consider starring the repository to support its continued development.
