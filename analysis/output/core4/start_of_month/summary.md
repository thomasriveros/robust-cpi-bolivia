# Paper analysis: Core-4, start-of-month dating

- Tracker data through: 2026-12-11
- Latest official observation placed on: 2026-11-01
- Official series rebased to July 2024 = 100; synthetic inflation is a 30-day change.

## Correlation and mean absolute difference

| Region | Metric | N | Correlation | MAD |
|---|---|---|---|---|
| National | Index | 28 | 0.955 | 5.440 |
| National Overall | Index | 28 | 0.917 | 4.299 |
| LaPaz | Index | 28 | 0.921 | 6.891 |
| Cochabamba | Index | 28 | 0.951 | 4.289 |
| SantaCruz | Index | 28 | 0.970 | 3.634 |
| National | Inflation | 27 | 0.604 | 1.652 |
| National Overall | Inflation | 27 | 0.647 | 1.274 |
| LaPaz | Inflation | 27 | 0.419 | 2.304 |
| Cochabamba | Inflation | 27 | 0.519 | 1.932 |
| SantaCruz | Inflation | 27 | 0.672 | 1.324 |

## Lag regressions (official MoM inflation on lagged synthetic inflation)

| Dependent | Lag | Method | N | Slope | SE | p | Intercept |
|---|---|---|---|---|---|---|---|
| Core-4 | 0 | OLS | 27 | 0.693 | 0.183 | 0.0008 | 0.761 |
| Core-4 | 0 | OLS (HC1 SEs) | 27 | 0.693 | 0.189 | 0.0002 | 0.761 |
| Core-4 | 0 | Huber RLM | 27 | 0.715 | 0.162 | 0.0000 | 0.855 |
| Core-4 | 15 | OLS | 26 | 0.508 | 0.224 | 0.0324 | 0.882 |
| Core-4 | 15 | OLS (HC1 SEs) | 26 | 0.508 | 0.344 | 0.1390 | 0.882 |
| Core-4 | 15 | Huber RLM | 26 | 0.403 | 0.214 | 0.0592 | 1.011 |
| Core-4 | 20 | OLS | 26 | 0.428 | 0.223 | 0.0669 | 0.964 |
| Core-4 | 20 | OLS (HC1 SEs) | 26 | 0.428 | 0.320 | 0.1814 | 0.964 |
| Core-4 | 20 | Huber RLM | 26 | 0.259 | 0.198 | 0.1894 | 1.105 |
| Overall | 0 | OLS | 27 | 0.411 | 0.097 | 0.0003 | 0.772 |
| Overall | 0 | OLS (HC1 SEs) | 27 | 0.411 | 0.106 | 0.0001 | 0.772 |
| Overall | 0 | Huber RLM | 27 | 0.419 | 0.090 | 0.0000 | 0.843 |
| Overall | 15 | OLS | 26 | 0.302 | 0.122 | 0.0208 | 0.852 |
| Overall | 15 | OLS (HC1 SEs) | 26 | 0.302 | 0.190 | 0.1133 | 0.852 |
| Overall | 15 | Huber RLM | 26 | 0.171 | 0.099 | 0.0847 | 0.961 |
| Overall | 20 | OLS | 26 | 0.258 | 0.122 | 0.0446 | 0.896 |
| Overall | 20 | OLS (HC1 SEs) | 26 | 0.258 | 0.178 | 0.1473 | 0.896 |
| Overall | 20 | Huber RLM | 26 | 0.138 | 0.100 | 0.1703 | 0.989 |
