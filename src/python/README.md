# Python Analysis

**Supply and Demand Gap in Transportation Network** | Germany360 internship project
**Tools:** Python, pandas, matplotlib, seaborn, Jupyter

This folder holds the notebook [`supply-and-demand-gap-in-transportation-network-analysis.ipynb`](supply-and-demand-gap-in-transportation-network-analysis.ipynb), which cleans 6,744 ride requests, builds a time-of-day feature, and measures where demand is not met.

## Result in One Line

2,830 of 6,744 requests were completed, a gap of **3,914**. Most of it comes from **Airport evenings (no cars available)** and **City mornings (cancellations)**.

## Dataset

Sourced from Kaggle. It is **not included** in this repository.

| Column | Description |
|---|---|
| `Request id` | Identifier for a ride request |
| `Pickup point` | `City` or `Airport` |
| `Status` | `Trip Completed`, `Cancelled` or `No Cars Available` |
| `Trip Status` | `Trip Completed` or `Trip Not Completed` |
| `timestamp` | Time of the request |
| `period` | Time-of-day category **derived in the notebook** |

## Workflow

### 1. Load and inspect

```python
df = pd.read_excel('UberDataSet.xlsx')
df.isnull().sum()   # no null values
df.dtypes
```

### 2. Clean and engineer features

Timestamps are parsed, then each request is assigned a period of the day:

```python
df['timestamp'] = pd.to_datetime(df['timestamp'], format='%H:%M:%S')

def categorize_period(timestamp):
    hour = timestamp.hour
    if 6 <= hour < 12:
        return 'morning'
    elif 12 <= hour < 18:
        return 'afternoon'
    elif 18 <= hour < 24:
        return 'evening'
    else:
        return 'night'

df['period'] = df['timestamp'].apply(categorize_period)
```

### 3. Quantify the gap

```python
pivot_table = df.pivot_table(
    index=['Pickup point', 'period'],
    columns='Status',
    values='Request id',
    aggfunc='count'
)
pivot_table.fillna(0, inplace=True)
```

| Pickup point | Period | Cancelled | No Cars Available | Trip Completed | Total |
|---|---|---:|---:|---:|---:|
| Airport | Afternoon | 69 | 279 | 299 | 647 |
| Airport | **Evening** | 90 | **1,242** | 441 | 1,773 |
| Airport | Morning | 33 | 41 | 398 | 472 |
| Airport | Night | 6 | 151 | 188 | 345 |
| City | Afternoon | 57 | 181 | 343 | 581 |
| City | Evening | 63 | 137 | 449 | 649 |
| City | **Morning** | **711** | 387 | 501 | 1,599 |
| City | Night | 235 | 232 | 211 | 678 |
| **Total** | | **1,264** | **2,650** | **2,830** | **6,744** |

```text
Supply-Demand Gap = Total Requests - Completed Trips = 6,744 - 2,830 = 3,914
```

## Visualisations

| # | Chart | What it shows |
|---|---|---|
| 1 | [Trip status counts](../../res/1-trip-status-distribution.png) | 2,830 completed, 2,650 no cars, 1,264 cancelled |
| 2 | [Trips by pickup point](../../res/2-trip-distribution-by-pickup-point.png) | City has slightly more requests than the Airport |
| 3 | [Trips by time of day](../../res/3-trip-distribution-by-time-of-day.png) | Evening and morning are the busiest periods |
| 4 | [Requests by hour of the day](../../res/4-requests-by-hour.png) | Peaks in the morning (5 to 10 AM) and evening (6 to 10 PM) |
| 5 | [Trip status distribution](../../res/5-trip-status-distribution-pie.png) | 42% completed, 58% not completed |
| 6 | [Trip status by pickup point](../../res/6-trip-status-by-pickup-point.png) | Completed vs. not completed for Airport and City |
| 7 | [Requests by status, pickup point and period](../../res/7-requests-by-status-pickup-period.png) | The two hotspots stand out |
| 8 | [Cancelled requests heatmap](../../res/8-cancelled-requests-by-pickup-timing.png) | 711 of 1,264 cancellations are City mornings |

<img src="../../res/8-cancelled-requests-by-pickup-timing.png" alt="Cancelled requests heatmap" width="70%">

> **Note on chart 4:** timestamps are rounded to the nearest hour before grouping, so each hour bucket covers about 30 minutes either side. The chart counts **all requests**, not only completed trips.

## Findings and Recommendations

- **Airport, evening:** 1,773 requests, 1,242 with no cars available, the largest no-car count in the table.
- **City, morning:** 1,599 requests, 711 cancellations and 387 with no cars available.
- **Overall:** 1,264 cancelled and 2,650 with no cars, against 2,830 completed.

Proposed actions (from the analysis and the project report): keep drivers available in busy evening hours with incentives or sign-on bonuses, reward drivers who accept morning City-to-Airport trips, set route-based goals with rewards, and share demand heat maps with drivers. These are proposals; this repository does not claim they were implemented.

## Run the Notebook

```bash
pip install -r requirements.txt
jupyter notebook src/python/supply-and-demand-gap-in-transportation-network-analysis.ipynb   # run from the repository root
```

Place your local copy of `UberDataSet.xlsx` in this folder first.

## Data Source and Licence

Dataset from Kaggle. Check the original page for attribution and licence terms, and do not redistribute it unless allowed. Project code and documents are under the MIT License ([`LICENSE`](../../LICENSE)); the dataset and third-party materials remain under their own terms.

## Acknowledgements

Thanks to **Germany360** and my internship mentor for the project and guidance, to **Kaggle** for the dataset, and to the developers of Python, pandas, matplotlib, seaborn and Microsoft Excel.
