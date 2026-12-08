# Paper analysis: start-of-month dating

- Tracker data through: 2026-12-08
- Latest official observation placed on: 2026-11-01
- Official series rebased to July 2024 = 100; synthetic inflation is a 30-day change.

## Correlation and mean absolute difference

| Region | Metric | N | Correlation | MAD |
|---|---|---|---|---|
| National | Index | 28 | 0.943 | 4.416 |
| National Overall | Index | 28 | 0.895 | 4.855 |
| LaPaz | Index | 28 | 0.915 | 5.923 |
| Cochabamba | Index | 28 | 0.936 | 3.777 |
| SantaCruz | Index | 28 | 0.965 | 3.188 |
| National | Inflation | 27 | 0.628 | 1.569 |
| National Overall | Inflation | 27 | 0.629 | 1.368 |
| LaPaz | Inflation | 27 | 0.425 | 2.067 |
| Cochabamba | Inflation | 27 | 0.487 | 1.834 |
| SantaCruz | Inflation | 27 | 0.729 | 1.369 |

## Lag regressions (official MoM inflation on lagged synthetic inflation)

| Dependent | Lag | Method | N | Slope | SE | p | Intercept |
|---|---|---|---|---|---|---|---|
| Core-5 | 0 | OLS | 27 | 0.591 | 0.146 | 0.0005 | 0.810 |
| Core-5 | 0 | OLS (HC1 SEs) | 27 | 0.591 | 0.156 | 0.0002 | 0.810 |
| Core-5 | 0 | Huber RLM | 27 | 0.621 | 0.127 | 0.0000 | 0.853 |
| Core-5 | 15 | OLS | 26 | 0.463 | 0.192 | 0.0237 | 0.892 |
| Core-5 | 15 | OLS (HC1 SEs) | 26 | 0.463 | 0.295 | 0.1165 | 0.892 |
| Core-5 | 15 | Huber RLM | 26 | 0.322 | 0.185 | 0.0811 | 0.986 |
| Core-5 | 20 | OLS | 26 | 0.405 | 0.192 | 0.0457 | 0.950 |
| Core-5 | 20 | OLS (HC1 SEs) | 26 | 0.405 | 0.276 | 0.1429 | 0.950 |
| Core-5 | 20 | Huber RLM | 26 | 0.253 | 0.170 | 0.1376 | 1.036 |
| Overall | 0 | OLS | 27 | 0.361 | 0.089 | 0.0004 | 0.823 |
| Overall | 0 | OLS (HC1 SEs) | 27 | 0.361 | 0.102 | 0.0004 | 0.823 |
| Overall | 0 | Huber RLM | 27 | 0.399 | 0.070 | 0.0000 | 0.859 |
| Overall | 15 | OLS | 26 | 0.278 | 0.117 | 0.0256 | 0.887 |
| Overall | 15 | OLS (HC1 SEs) | 26 | 0.278 | 0.178 | 0.1184 | 0.887 |
| Overall | 15 | Huber RLM | 26 | 0.162 | 0.093 | 0.0834 | 0.970 |
| Overall | 20 | OLS | 26 | 0.245 | 0.117 | 0.0468 | 0.920 |
| Overall | 20 | OLS (HC1 SEs) | 26 | 0.245 | 0.167 | 0.1429 | 0.920 |
| Overall | 20 | Huber RLM | 26 | 0.139 | 0.093 | 0.1317 | 0.991 |
