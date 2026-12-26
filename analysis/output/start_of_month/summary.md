# Paper analysis: start-of-month dating

- Tracker data through: 2026-12-26
- Latest official observation placed on: 2026-11-01
- Official series rebased to July 2024 = 100; synthetic inflation is a 30-day change.

## Correlation and mean absolute difference

| Region | Metric | N | Correlation | MAD |
|---|---|---|---|---|
| National | Index | 28 | 0.942 | 4.492 |
| National Overall | Index | 28 | 0.893 | 4.869 |
| LaPaz | Index | 28 | 0.915 | 5.923 |
| Cochabamba | Index | 28 | 0.936 | 3.777 |
| SantaCruz | Index | 28 | 0.963 | 3.319 |
| National | Inflation | 27 | 0.629 | 1.562 |
| National Overall | Inflation | 27 | 0.629 | 1.372 |
| LaPaz | Inflation | 27 | 0.425 | 2.067 |
| Cochabamba | Inflation | 27 | 0.487 | 1.834 |
| SantaCruz | Inflation | 27 | 0.736 | 1.352 |

## Lag regressions (official MoM inflation on lagged synthetic inflation)

| Dependent | Lag | Method | N | Slope | SE | p | Intercept |
|---|---|---|---|---|---|---|---|
| Core-5 | 0 | OLS | 27 | 0.591 | 0.146 | 0.0004 | 0.812 |
| Core-5 | 0 | OLS (HC1 SEs) | 27 | 0.591 | 0.156 | 0.0002 | 0.812 |
| Core-5 | 0 | Huber RLM | 27 | 0.623 | 0.119 | 0.0000 | 0.855 |
| Core-5 | 15 | OLS | 26 | 0.463 | 0.191 | 0.0234 | 0.895 |
| Core-5 | 15 | OLS (HC1 SEs) | 26 | 0.463 | 0.294 | 0.1152 | 0.895 |
| Core-5 | 15 | Huber RLM | 26 | 0.324 | 0.184 | 0.0787 | 0.987 |
| Core-5 | 20 | OLS | 26 | 0.405 | 0.192 | 0.0455 | 0.950 |
| Core-5 | 20 | OLS (HC1 SEs) | 26 | 0.405 | 0.276 | 0.1426 | 0.950 |
| Core-5 | 20 | Huber RLM | 26 | 0.253 | 0.170 | 0.1369 | 1.036 |
| Overall | 0 | OLS | 27 | 0.360 | 0.089 | 0.0004 | 0.825 |
| Overall | 0 | OLS (HC1 SEs) | 27 | 0.360 | 0.102 | 0.0004 | 0.825 |
| Overall | 0 | Huber RLM | 27 | 0.396 | 0.071 | 0.0000 | 0.862 |
| Overall | 15 | OLS | 26 | 0.277 | 0.117 | 0.0261 | 0.890 |
| Overall | 15 | OLS (HC1 SEs) | 26 | 0.277 | 0.178 | 0.1187 | 0.890 |
| Overall | 15 | Huber RLM | 26 | 0.160 | 0.093 | 0.0860 | 0.973 |
| Overall | 20 | OLS | 26 | 0.245 | 0.117 | 0.0472 | 0.921 |
| Overall | 20 | OLS (HC1 SEs) | 26 | 0.245 | 0.167 | 0.1431 | 0.921 |
| Overall | 20 | Huber RLM | 26 | 0.139 | 0.093 | 0.1331 | 0.992 |
