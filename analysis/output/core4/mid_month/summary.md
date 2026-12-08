# Paper analysis: Core-4, mid-month dating

- Tracker data through: 2026-12-08
- Latest official observation placed on: 2026-11-15
- Official series rebased to July 2024 = 100; synthetic inflation is a 30-day change.

## Correlation and mean absolute difference

| Region | Metric | N | Correlation | MAD |
|---|---|---|---|---|
| National | Index | 28 | 0.957 | 5.115 |
| National Overall | Index | 28 | 0.911 | 4.727 |
| LaPaz | Index | 28 | 0.916 | 6.517 |
| Cochabamba | Index | 28 | 0.959 | 3.743 |
| SantaCruz | Index | 28 | 0.977 | 3.339 |
| National | Inflation | 27 | 0.661 | 1.412 |
| National Overall | Inflation | 27 | 0.699 | 1.224 |
| LaPaz | Inflation | 27 | 0.417 | 2.109 |
| Cochabamba | Inflation | 27 | 0.628 | 1.627 |
| SantaCruz | Inflation | 27 | 0.764 | 1.124 |

## Lag regressions (official MoM inflation on lagged synthetic inflation)

| Dependent | Lag | Method | N | Slope | SE | p | Intercept |
|---|---|---|---|---|---|---|---|
| Core-4 | 0 | OLS | 27 | 0.790 | 0.179 | 0.0002 | 0.644 |
| Core-4 | 0 | OLS (HC1 SEs) | 27 | 0.790 | 0.150 | 0.0000 | 0.644 |
| Core-4 | 0 | Huber RLM | 27 | 0.842 | 0.139 | 0.0000 | 0.727 |
| Core-4 | 15 | OLS | 27 | 0.673 | 0.186 | 0.0013 | 0.750 |
| Core-4 | 15 | OLS (HC1 SEs) | 27 | 0.673 | 0.208 | 0.0012 | 0.750 |
| Core-4 | 15 | Huber RLM | 27 | 0.709 | 0.159 | 0.0000 | 0.821 |
| Core-4 | 20 | OLS | 26 | 0.670 | 0.204 | 0.0031 | 0.738 |
| Core-4 | 20 | OLS (HC1 SEs) | 26 | 0.670 | 0.265 | 0.0114 | 0.738 |
| Core-4 | 20 | Huber RLM | 26 | 0.771 | 0.172 | 0.0000 | 0.802 |
| Overall | 0 | OLS | 27 | 0.463 | 0.095 | 0.0000 | 0.707 |
| Overall | 0 | OLS (HC1 SEs) | 27 | 0.463 | 0.084 | 0.0000 | 0.707 |
| Overall | 0 | Huber RLM | 27 | 0.456 | 0.082 | 0.0000 | 0.774 |
| Overall | 15 | OLS | 27 | 0.393 | 0.100 | 0.0006 | 0.771 |
| Overall | 15 | OLS (HC1 SEs) | 27 | 0.393 | 0.118 | 0.0009 | 0.771 |
| Overall | 15 | Huber RLM | 27 | 0.387 | 0.098 | 0.0001 | 0.839 |
| Overall | 20 | OLS | 26 | 0.396 | 0.109 | 0.0014 | 0.768 |
| Overall | 20 | OLS (HC1 SEs) | 26 | 0.396 | 0.146 | 0.0069 | 0.768 |
| Overall | 20 | Huber RLM | 26 | 0.411 | 0.108 | 0.0001 | 0.840 |
