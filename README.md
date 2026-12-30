# Which Italian wines should Slurpini look at first?

Power BI portfolio project by Marcello de Freitas, made as a school assignment. Slurpini, an importer of sustainable Italian wine, wants to pre-select producers before travelling to meet them. The analysis uses Vivino reviews by Dutch consumers.

## Recommendation

Start with **Primitivo** producers: strongest market presence and joint-highest average rating (4.1/5). For a premium range, explore **Bolgheri**.

## Tools

Power BI, Power Query, DAX

## What I did

- Combined 16 country tables into one.
- Fixed rows where commas had split values into the wrong columns.
- Corrected inconsistent characters and set data types.
- Derived grape varieties from wine names.
- Compared market presence, ratings and value for money.

## How the scores are calculated

**Market Presence Score** (Power Query)

```powerquery
Log_Reviews = Number.Log10([Total_Reviews])

Market Presence Score =
([Wine_Count] * 0.3) + ([Log_Reviews] * 0.5) + ([Avg_Rating] * 0.2)
```

Popularity is approximated by market presence. Wine count has the widest range, so it mainly drives this score. Only grapes with more than 10 wines are included.

**Value-for-Money Score** (DAX)

```dax
Value_Score_Log = DIVIDE(
    VFM_Grape_Region_Aggregated[Avg_Rating],
    LOG(VFM_Grape_Region_Aggregated[Avg_Price])
)
```

The base-10 logarithm softens large price differences. Only grape–region combinations with more than 5 wines are included.

**Weighted Consumer Rating** (Power Query)

```powerquery
Weighted_Part = [Rating_Fixed] * [Rating_Count_Fixed]

Weighted_Rating = [Weighted_Sum] / [Total_Reviews]
```

`Weighted_Sum` and `Total_Reviews` are the sums of `Weighted_Part` and `Rating_Count_Fixed` per region, so wines with more reviews count for more.

## Limitations

- The reviews come from Dutch consumers only.
- Grapes are identified from wine names, so some may be misclassified.
- Prices may reflect different bottle sizes, multi-packs or general regional prices.
- The data does not cover sustainability.

## What I would do next

I would standardise prices to a 750 ml bottle and use the median price per grape–region combination, so that multi-packs, large bottles and a few expensive wines distort the results less. I would also join the data with organic and sustainability certifications, so producers can be pre-selected on Slurpini's sustainability focus as well as ratings.

## Full portfolio

Includes the Power BI report (`.pbix`) and a PDF walkthrough.

[View the full portfolio (PDF)](Slurpini-portfolio.pdf)

![Overview](01-overview.png)
![Data preparation](02-data-preparation.png)
![Grape market presence](03-market-presence.png)
![Consumer ratings by grape](04-grape-ratings.png)
![Region consumer preference](05-region-preference.png)
![Regional market performance](06-regional-performance.png)
![Value for money](07-value-for-money.png)
![Price and quality](08-price-quality.png)
![Recommendations](09-recommendations.png)
