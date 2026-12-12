# COVID-19 Data Analysis: Did Happier Countries Fare Better?

Analysis of global COVID-19 confirmed cases (22 Jan to 30 Apr 2020) combined with the World Happiness Report (2019) to see how pandemic impact relates to GDP, social support, life expectancy and other well-being indicators.

## Datasets
- `covid19_Confirmed_dataset.csv`: cumulative confirmed cases by province/country per day (266 rows, 100 dates).
- `worldwide_happiness_report.csv`: happiness score and six factors for 156 countries.

## Methodology
1. **Load and inspect:** shapes, dtypes, missing values, duplicates.
2. **Clean:** dropped Lat/Long/Province, summed provinces to one row per country (187 countries). Clipped 25 negative daily changes (reporting corrections) to 0.
3. **COVID EDA:** global cumulative and daily trends, top 10 countries, growth curves (log scale).
4. **Outcome metric:** maximum daily new cases per country (a "max infection rate" proxy) and total confirmed cases. Both are log10-transformed because they are heavily right-skewed.
5. **Happiness EDA:** score distribution, happiest and least happy countries, correlation between factors.
6. **Merge:** harmonised 9 country-name mismatches (e.g. United States to US) and inner-joined. 152 countries matched. Unmatched: Hong Kong, Lesotho, Northern Cyprus, Turkmenistan.
7. **Correlation analysis:** heatmaps, Pearson and Spearman with p-values, regression plots, happiness-quartile boxplots.

## Key findings
- About 3.26 million confirmed cases worldwide by 30 Apr 2020; daily new cases peaked at about 99,000 on 12 Apr.
- **Happier, richer countries recorded more confirmed cases, not fewer.** Correlation with log max daily cases: GDP per capita 0.58, happiness score 0.54, healthy life expectancy 0.54, social support 0.40, freedom 0.24; generosity is not significant.
- Median max daily cases rise from about 20 (least happy quartile) to about 884 (happiest quartile).
- This most likely reflects testing capacity, international travel exposure and timing (data ends 30 Apr 2020), not an effect of happiness. There is no population adjustment and no deaths or recoveries in the data, so severity cannot be judged.

## Files
- `covid19_analysis.ipynb`: full notebook with outputs (run top to bottom).
- `summary.html`: single-page summary with charts.
- the two CSV files above and `requirements.txt`.

## Run
```bash
pip install -r requirements.txt
jupyter notebook covid19_analysis.ipynb
```
