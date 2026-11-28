<div align="center">

<img src="res/thumbnail.png" alt="Supply and Demand Gap in Transportation Network" width="100%">

# Supply and Demand Gap in Transportation Network

**Where and when do ride requests go unfulfilled, and what can be done about it?**
An end-to-end data analytics project on 6,744 ride requests, built with Python and Excel.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-data%20analysis-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-PivotTables-217346?logo=microsoftexcel&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

[Notebook](src/python/supply-and-demand-gap-in-transportation-network-analysis.ipynb) · [Excel analysis](src/excel/uber-dataset-analysis.pdf) · [Project report](doc/booklet.pdf)

</div>

## At a Glance

Only **42%** of ride requests were completed. The other **3,914 requests (58%)** were either cancelled by drivers or had no cars available.

The gap is not spread evenly. **Two time slots make up half of all requests but 62% of the unfulfilled ones:**

| Hotspot | Requests | What went wrong | Completed |
|---|---|---|---|
| **Airport, evening** | 1,773 | 1,242 (70%) had **no cars available** | 25% |
| **City, morning** | 1,599 | 711 (45%) were **cancelled** | 31% |

- Airport evenings account for **47%** of all "No Cars Available" requests.
- City mornings account for **56%** of all cancellations.

This is a supply problem at specific places and times, not a general shortage, so targeted fixes should work better than adding cars everywhere.

<p align="center"><img src="res/7-requests-by-status-pickup-period.png" alt="Request outcomes by pickup point and period of day" width="90%"></p>

## Key Numbers

| Metric | Value |
|---|---|
| Total requests (demand) | 6,744 |
| Trips completed (supply) | 2,830 (42%) |
| **Supply-demand gap** | **3,914 (58%)** |
| Cancelled | 1,264 |
| No cars available | 2,650 |

## Insights

<table>
<tr>
<td width="50%"><img src="res/1-trip-status-distribution.png" alt="Trip status counts"><br><sub>More requests ended with no car (2,650) than with a cancellation (1,264).</sub></td>
<td width="50%"><img src="res/8-cancelled-requests-by-pickup-timing.png" alt="Cancellations heatmap"><br><sub>711 of 1,264 cancellations happen in the City in the morning.</sub></td>
</tr>
</table>

1. **Airport pickups fail because of availability.** 53% of Airport requests (1,713 of 3,237) had no car available, mostly in the evening.
2. **City pickups fail because of cancellations.** 30% of City requests (1,066 of 3,507) were cancelled, mostly in the morning.
3. **Demand is peaky.** Requests concentrate in the morning (about 5 to 10 AM) and evening (about 6 to 10 PM) hours, peaking around 6 PM ([chart](res/4-requests-by-hour.png)).

Likely explanations from the project report (hypotheses, not proven by this data): drivers log off early in the evening just as flights arrive, and morning trips to the Airport are long and may leave drivers returning empty, so they prefer shorter City trips.

## Recommendations

| Problem | Proposed action |
|---|---|
| No cars at the Airport in the evening | Encourage drivers to stay online at peak, sign-on bonuses for new drivers, a dedicated Airport cab stand, surge pricing or cab-pooling at peak |
| Cancellations of City-to-Airport trips in the morning | Performance bonuses or incentives for drivers who accept these trips |
| Drivers unaware of demand | Orientation sessions and demand heat maps in the driver app |

These are proposed actions from the analysis. This repository does not claim that the company implemented them.

## What I Did

1. **Defined the problem** and framed demand vs. supply as requests vs. completed trips.
2. **Cleaned and prepared the data**: checked for missing values and data types, parsed timestamps, and engineered a time-of-day feature (morning, afternoon, evening, night).
3. **Explored the data** with univariate and bivariate analysis of status, pickup point and period.
4. **Quantified the gap** with pivot tables by pickup point and period.
5. **Visualised the results** with 8 charts in Python (matplotlib, seaborn) and 7 figures in Excel.
6. **Turned findings into recommendations** in a written project report.

**Skills shown:** data cleaning, feature engineering, exploratory data analysis, pivot tables, data visualisation, business problem-solving, and report writing.

## Tech Stack

| Tool | Used for |
|---|---|
| Python, pandas | Data preparation, grouping and pivot tables |
| matplotlib, seaborn | Charts and heatmap |
| Jupyter Notebook | Reproducible analysis |
| Microsoft Excel | PivotTables, tables and charts |
| Git and GitHub | Version control and hosting |

## Repository Structure

```text
supply-and-demand-gap-in-transportation-network/
├── src/
│   ├── python/     # Jupyter Notebook (supply-and-demand-gap-in-transportation-network-analysis.ipynb) + README
│   └── excel/      # Excel analysis (PDF export) + README
├── doc/            # Internship project report (PDF) + README
├── res/            # Charts from the notebook + repo thumbnail
├── requirements.txt
├── LICENSE
└── README.md
```

## Run It Yourself

```bash
git clone https://github.com/balam-mamatha/supply-and-demand-gap-in-transportation-network.git
cd supply-and-demand-gap-in-transportation-network
pip install -r requirements.txt
```

1. Download the dataset from Kaggle and save it as `src/python/UberDataSet.xlsx` (the dataset is not included in this repository).
2. Run `jupyter notebook src/python/supply-and-demand-gap-in-transportation-network-analysis.ipynb`, then run all cells.

Expected totals to check your run: 6,744 requests, 2,830 completed, 1,264 cancelled, 2,650 no cars available, 3,914 not completed.

## Limitations

- The timestamp holds time of day only, so the analysis cannot show day-of-week or seasonal trends.
- The data shows **where and when** requests fail, not **why**. The explanations above are hypotheses.
- The editable Excel workbook and the raw dataset are not included. Check the dataset's licence on Kaggle before redistributing it.

## About

Built by **Balam Mamatha** during an internship in **Data Analytics using Python** at **Germany360** (10 Feb to 29 May 2024). This followed an earlier Germany360 internship in **Oracle PL/SQL** (1 Sep to 31 Oct 2023), for 6 months of internship experience at Germany360 in total.

- LinkedIn: [Balam Mamatha](https://www.linkedin.com/in/balam-mamatha)
- GitHub: [@balam-mamatha](https://github.com/balam-mamatha)
- Email: mamatha.balam26@gmail.com

## License

MIT License. See [LICENSE](LICENSE). The licence covers original project materials only; the dataset and third-party materials remain under their own terms.

## Acknowledgements

Thanks to **Germany360** and my internship mentor for the project and guidance, to **Kaggle** for the dataset, and to the developers of Python, pandas, matplotlib, seaborn and Microsoft Excel.
