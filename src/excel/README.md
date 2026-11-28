# Excel Analysis

**Supply and Demand Gap in Transportation Network**
**Tools:** Microsoft Excel (formulas, PivotTables, bar and pie charts)

[`uber-dataset-analysis.pdf`](uber-dataset-analysis.pdf) is the PDF export of the Excel analysis: summary tables and seven figures built from 6,744 ride requests. The editable workbook and the raw dataset are not included.

## What the Analysis Covers

| Figure | Content |
|---|---|
| 1 | Request status distribution (Cancelled, No Cars Available, Trip Completed) |
| 2 | Requests by pickup point (Airport vs. City) |
| 3 | Status by pickup point |
| 4 | Requests by period of day for each pickup point |
| 5 | Completed vs. not completed trips by pickup point and period |
| 6 | Airport (evening) breakdown |
| 7 | City (morning) breakdown |

## Key Results

| Status | Requests |
|---|---:|
| Cancelled | 1,264 |
| No Cars Available | 2,650 |
| Trip Completed | 2,830 |
| **Total** | **6,744** |

Not completed = 6,744 - 2,830 = **3,914**.

| Hotspot | Cancelled | No Cars Available | Trip Completed | Total |
|---|---:|---:|---:|---:|
| Airport, evening | 90 | **1,242** | 441 | 1,773 |
| City, morning | **711** | 387 | 501 | 1,599 |

## Data

| Column | Description |
|---|---|
| `Request id` | Identifier for each ride request |
| `Pickup point` | Airport or City |
| `Status` | Cancelled, No Cars Available or Trip Completed |
| `Trip Status` | Completed or not completed grouping |
| `timestamp` | Time of the request |
| `Period` | Night, morning, afternoon or evening, derived from `timestamp` |

## Limitations

- `Period` is derived from the time of day only, so no calendar-date trends can be shown.
- The results show what happened, not why. Recommendations are proposed actions, not evidence of implementation.
- The dataset came from Kaggle. Preserve its attribution and follow its licence; do not redistribute it unless allowed.

## Related Files

- [Python notebook](../python/supply-and-demand-gap-in-transportation-network-analysis.ipynb)
- [Project report](../../doc/booklet.pdf)
- [Charts](../../res/)

## Acknowledgements

Thanks to **Germany360** and my internship mentor for the project and guidance, to **Kaggle** for the dataset, and to Microsoft Excel and the Python community for the tools.
