# Food Delivery Data Analysis

A four-week exploratory data analysis of food-delivery operations, completed for the Kagnus Data Analytics Internship. The project takes a raw delivery dataset from understanding and cleaning, through exploration and visualisation, to findings and operational ideas to investigate.

## Project overview
**Objective:** understand how delivery duration varies across operational factors (traffic, weather, distance, vehicle type, number of concurrent deliveries and partner characteristics), using only the fields actually present in the dataset.

**Dataset:** food delivery dataset supplied by Kagnus (45,584 orders, 20 columns). The raw file is **not** included in this repository because its licence is not stated. See `data/raw/README.md` for the source and access instructions.

**Tools:** Python, Jupyter Notebook, pandas, NumPy, matplotlib, seaborn.

## Folder structure
```
food-delivery-data-analysis/
├── data/
│   ├── raw/
│   │   └── README.md                  # source and access instructions (raw CSV not uploaded)
│   └── processed/
│       └── cleaned_food_delivery.csv  # cleaned dataset (Week 1 output)
├── notebooks/
│   ├── 01_data_understanding_and_cleaning.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_visualization.ipynb
│   └── 04_final_analysis.ipynb
├── visualizations/
│   ├── initial_distance_vs_duration.png      # Week 2 initial scatter plot
│   ├── 01_delivery_duration_distribution.png
│   ├── 02_traffic_comparison.png
│   ├── 03_weather_comparison.png
│   ├── 04_distance_vs_duration.png
│   └── 05_vehicle_comparison.png
├── docs/
│   └── cleaning_log.csv               # issue, affected column, affected rows, action, reason
├── README.md
└── requirements.txt
```

## Setup and how to run
1. Download the dataset from the link in `data/raw/README.md` and save it as `data/raw/Food delivery Dataset.csv`.
2. Install the packages: `pip install -r requirements.txt`
3. Start Jupyter and run the notebooks **in order**, each from the first cell to the last:
   1. `01_data_understanding_and_cleaning.ipynb`: creates `data/processed/cleaned_food_delivery.csv` and `docs/cleaning_log.csv`
   2. `02_exploratory_data_analysis.ipynb`: baseline, comparisons and the initial scatter plot
   3. `03_visualization.ipynb`: exports the five final charts to `visualizations/`
   4. `04_final_analysis.ipynb`: verifies the project, recalculates every key number, and presents the findings and recommendations

Notebooks 2 to 4 read only the cleaned CSV, so they run without the raw file once notebook 1 has been run.

## What each week covered
- **Week 1, understanding and cleaning:** profiled the dataset, checked quality (missing values, duplicates, labels, ranges, coordinates, dates and times), and cleaned a separate copy with every decision recorded in `docs/cleaning_log.csv`. The raw data was left unchanged. Raw: 45,584 rows x 20 columns; cleaned: 45,584 rows x 21 columns (the extra column is `has_valid_coordinates`). 4,071 rows (8.9%) with coordinates outside India's range were flagged and kept; 53 ratings outside the assumed 0 to 5 scale were set to missing; missing values were not imputed.
- **Week 2, exploratory analysis:** delivery-duration baseline, comparison tables by traffic, weather and vehicle type, distance analysis with a correlation and scatter plot, and additional analysis of concurrent deliveries, ratings and partner age, with nine written observations.
- **Week 3, visualisation:** five exported charts, each with a 2 to 3 sentence interpretation and a limitation.
- **Week 4, final analysis:** project verification, a robustness check that holds distance roughly constant, seven key findings and three recommendations.

## Visualisations
| Chart | File |
|---|---|
| Delivery-duration distribution (histogram) | [01_delivery_duration_distribution.png](visualizations/01_delivery_duration_distribution.png) |
| Median duration by traffic level (bar chart) | [02_traffic_comparison.png](visualizations/02_traffic_comparison.png) |
| Average duration by weather (bar chart) | [03_weather_comparison.png](visualizations/03_weather_comparison.png) |
| Distance vs. duration (scatter plot) | [04_distance_vs_duration.png](visualizations/04_distance_vs_duration.png) |
| Duration by vehicle type (box plot) | [05_vehicle_comparison.png](visualizations/05_vehicle_comparison.png) |

![Traffic comparison](visualizations/02_traffic_comparison.png)
![Distance vs duration](visualizations/04_distance_vs_duration.png)

## Key findings
All numbers come from the cleaned dataset. These are **associations, not proven causes**.

1. **A typical delivery takes about 26 minutes, with wide spread and few extremes.** Median 26 min, mean 26.3 min, standard deviation 9.4 min across 45,584 deliveries; the middle 50% took 19 to 32 min (range 10 to 54); skewness 0.49; only 270 deliveries (0.6%) are statistical outliers.
2. **Median delivery time rises with traffic level.** Low 20 min (n = 15,476), Medium 27 (n = 10,945), High 27 (n = 4,423), Jam 31 (n = 14,139), an 11-minute gap between Jam and Low. High and Jam together cover 41.3% of deliveries with a traffic value. Jam deliveries also travel farther on average (12.0 vs 8.1 km), so Section 5 of notebook 4 repeats the comparison within distance bands.
3. **Delivery time differs by weather, and distance does not explain it.** Mean duration is 28.9 min in Cloudy and Fog, 26.1 in Windy, 25.9 in Sandstorms and Stormy, and 21.9 in Sunny (each group about 7,300 to 7,700 deliveries). Average distance is similar across weather groups (9.6 to 9.8 km). It is odd that the stormier conditions are not the slowest.
4. **Longer distances go with longer deliveries, but distance explains only part of the variation.** Pearson r = 0.321 (n = 41,513), so distance accounts for about 10% of the variation. Median duration rises from 21 min in the shortest-distance quarter to 29 min in the longest.
5. **Deliveries carried together with other orders are much slower.** Median 22 min with value 0 (n = 14,094), 26 with 1 (n = 28,151), 40 with 2 (n = 1,985) and 48 with 3 (n = 361): the largest gap of any factor examined. Values of 2 or more cover 5.3% of deliveries with this field, and mean distance also rises with the value.
6. **Lower-rated partners and older partners are associated with longer deliveries.** The lowest-rated quarter has a median of 33 min against 23 to 24 min for the others (Spearman rho = -0.294, n = 43,623). Median duration is 22 min for ages 15 to 30 and 29 min for ages 30 to 50 (rho = 0.312, n = 43,730).
7. **Vehicle type shows only small differences.** Medians are 26 min for motorcycles (n = 26,429), 24 for scooters (n = 15,273), 24 for electric scooters (n = 3,814) and 26 for bicycles (n = 68, too small to compare reliably).

## Recommendations (ideas to investigate, not guaranteed improvements)
1. **Investigate traffic-aware delivery estimates and dispatch.** *Evidence:* median 31 min in Jam vs 20 min in Low traffic; High and Jam cover 41.3% of deliveries. *Proposed action:* test a traffic-based adjustment to delivery-time estimates and a small pilot of dispatch rules for heavy-traffic periods. *Area:* delivery-time estimation, customer experience, dispatch. *Validation needed:* add time of day and city, check how traffic was recorded, compare estimated with actual times, and run a controlled pilot.
2. **Review how many orders are batched together.** *Evidence:* median 22 min with no other orders vs 48 min with three; values of 2 or more cover 5.3% of deliveries. *Proposed action:* investigate limiting batch size or batching only nearby orders. *Area:* dispatch and batching rules, delivery reliability. *Validation needed:* confirm what `multiple_deliveries` measures, check how far apart batched orders are, and weigh any time saved against batching's cost and throughput benefits.
3. **Explore weather-aware estimates and check the weather data.** *Evidence:* mean 28.9 min in Cloudy and Fog vs 21.9 min in Sunny, with similar average distances. *Proposed action:* first verify how weather was recorded, then investigate weather-adjusted estimates for slower conditions. *Area:* estimate accuracy and operational planning. *Validation needed:* check the weather data source and timing, compare within the same city and period, and explain why stormier conditions are not the slowest.

## Limitations
- **Association, not causation.** The analysis does not control for city, time of day, order type or other overlapping factors. The within-distance-band check in notebook 4 reduces, but does not remove, this problem.
- **No data dictionary.** The meanings of `multiple_deliveries`, ratings and the vehicle-condition field are inferred from column names, so results using them are tentative. The assumed rating scale (0 to 5), plausible age range (18 to 65) and India coordinate bounds are assumptions that affected cleaning decisions.
- **Distance is straight-line**, not road distance, and is available only for rows with valid coordinates (8.9% excluded).
- **Missing values were not imputed.** Each comparison excludes rows missing the relevant field, and the counts are shown in the notebooks.
- **Partner experience could not be analysed**, because the dataset has no experience field. Age is not a substitute.
- **Unexplained patterns** in the weather data (stormier conditions are not the slowest; some groups share identical averages) should be checked against how the data was collected.
- **Unequal group sizes.** Small groups (for example 68 bicycle deliveries) give less reliable results.

## Possible next steps
- Add time of day and day of week to test whether traffic and weather effects hold across the day.
- Compare patterns within each city type.
- Obtain a data dictionary and a measured partner-experience field.
- Use road distance instead of straight-line distance.
- Test the recommendations with small pilots before any wider change.
