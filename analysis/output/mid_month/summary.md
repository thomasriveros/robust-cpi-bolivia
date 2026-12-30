# Paper analysis: mid-month dating

- Tracker data through: 2026-04-26
- Latest official observation placed on: 2026-11-15
- Official series rebased to July 2024 = 100; synthetic inflation is a 30-day change.

## Correlation and mean absolute difference

| Region | Metric | N | Correlation | MAD |
|---|---|---|---|---|
| National | Index | 21 | 0.991 | 1.876 |
| National Overall | Index | 21 | 0.971 | 5.716 |
| LaPaz | Index | 21 | 0.992 | 2.308 |
| Cochabamba | Index | 21 | 0.991 | 1.448 |
| SantaCruz | Index | 21 | 0.982 | 2.085 |
| National | Inflation | 20 | 0.884 | 0.927 |
| National Overall | Inflation | 20 | 0.860 | 1.209 |
| LaPaz | Inflation | 20 | 0.783 | 1.216 |
| Cochabamba | Inflation | 20 | 0.829 | 1.022 |
| SantaCruz | Inflation | 20 | 0.793 | 1.311 |

## Lag regressions (official MoM inflation on lagged synthetic inflation)

| Dependent | Lag | Method | N | Slope | SE | p | Intercept |
|---|---|---|---|---|---|---|---|
| Core-5 | 0 | OLS | 20 | 0.775 | 0.097 | 0.0000 | 0.495 |
| Core-5 | 0 | OLS (HC1 SEs) | 20 | 0.775 | 0.095 | 0.0000 | 0.495 |
| Core-5 | 0 | Huber RLM | 20 | 0.824 | 0.093 | 0.0000 | 0.536 |
| Core-5 | 15 | OLS | 20 | 0.665 | 0.114 | 0.0000 | 0.579 |
| Core-5 | 15 | OLS (HC1 SEs) | 20 | 0.665 | 0.131 | 0.0000 | 0.579 |
| Core-5 | 15 | Huber RLM | 20 | 0.724 | 0.094 | 0.0000 | 0.576 |
| Core-5 | 20 | OLS | 20 | 0.635 | 0.148 | 0.0004 | 0.771 |
| Core-5 | 20 | OLS (HC1 SEs) | 20 | 0.635 | 0.212 | 0.0028 | 0.771 |
| Core-5 | 20 | Huber RLM | 20 | 0.753 | 0.142 | 0.0000 | 0.649 |
| Overall | 0 | OLS | 20 | 0.458 | 0.064 | 0.0000 | 0.665 |
| Overall | 0 | OLS (HC1 SEs) | 20 | 0.458 | 0.070 | 0.0000 | 0.665 |
| Overall | 0 | Huber RLM | 20 | 0.479 | 0.065 | 0.0000 | 0.697 |
| Overall | 15 | OLS | 20 | 0.396 | 0.072 | 0.0000 | 0.710 |
| Overall | 15 | OLS (HC1 SEs) | 20 | 0.396 | 0.088 | 0.0000 | 0.710 |
| Overall | 15 | Huber RLM | 20 | 0.433 | 0.064 | 0.0000 | 0.712 |
| Overall | 20 | OLS | 20 | 0.384 | 0.088 | 0.0004 | 0.819 |
| Overall | 20 | OLS (HC1 SEs) | 20 | 0.384 | 0.131 | 0.0033 | 0.819 |
| Overall | 20 | Huber RLM | 20 | 0.435 | 0.088 | 0.0000 | 0.780 |
