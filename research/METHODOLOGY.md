# Research methodology

## Which sites are likely to be active?

The seasonal baseline takes the median of earlier winters near the target winter week. The previous-week benchmark uses the most recent eligible count within 21 days. Momentum combines recent levels and a bounded trend with the seasonal baseline. Stale observations lose their influence.

The adaptive ensemble compares seasonal, persistence and momentum combinations using past outcomes available by the issue date. It retains persistence unless a candidate clears the training improvement threshold. Temperature, freezing and river scenarios are separate comparisons. Climate and migration studies remain exploratory.

## How is performance measured?

Walk-forward evaluation predicts later surveys using earlier evidence. Comparisons use common eligible observations at each horizon. Missing counts stay missing.

- **Top-three overlap** measures how many of the observed top three sites appeared in the predicted top three, divided by three and averaged across eligible dates.
- **Mean absolute error** averages the absolute difference between predicted and reported counts.
- **Interval coverage** measures how often an observed count falls within its estimated range. Read it alongside interval width.

For supported models and targets 1–28 days ahead, the studio can estimate empirical intervals from earlier errors at comparable horizons. Sparse local history can require pooling. Historical percentiles summarize seasonal variation and have a different meaning from calibrated intervals.

## How is a photography score different?

The score combines activity, reliability, lighting, weather, wind and travel. Activity credit stops increasing at the selected target. The score uses available factors only and requires at least 80% of the selected weight. That threshold measures evidence availability. It says nothing about the probability of getting a photograph.

## Limits

Survey counts are snapshots. Some historical experiments use observed weather that would have been uncertain when a trip was planned. Selection on past winters can overstate future gains. The [archived evaluation](VALIDATION.md) used a different historical dataset. A fresh comparison requires rerunning the models on the same records.
