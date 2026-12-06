# Paper analysis: mid-month dating

- Tracker data through: 2026-12-06
- Latest official observation placed on: 2026-11-15
- Official series rebased to July 2024 = 100; synthetic inflation is a 30-day change.

## Correlation and mean absolute difference

| Region | Metric | N | Correlation | MAD |
|---|---|---|---|---|
| National | Index | 28 | 0.942 | 4.185 |
| National Overall | Index | 28 | 0.887 | 5.343 |
| LaPaz | Index | 28 | 0.905 | 5.632 |
| Cochabamba | Index | 28 | 0.942 | 3.297 |
| SantaCruz | Index | 28 | 0.968 | 2.980 |
| National | Inflation | 27 | 0.670 | 1.316 |
| National Overall | Inflation | 27 | 0.662 | 1.309 |
| LaPaz | Inflation | 27 | 0.368 | 1.967 |
| Cochabamba | Inflation | 27 | 0.618 | 1.535 |
| SantaCruz | Inflation | 27 | 0.770 | 1.183 |

## Lag regressions (official MoM inflation on lagged synthetic inflation)

| Dependent | Lag | Method | N | Slope | SE | p | Intercept |
|---|---|---|---|---|---|---|---|
| Core-5 | 0 | OLS | 27 | 0.696 | 0.154 | 0.0001 | 0.702 |
| Core-5 | 0 | OLS (HC1 SEs) | 27 | 0.696 | 0.157 | 0.0000 | 0.702 |
| Core-5 | 0 | Huber RLM | 27 | 0.763 | 0.122 | 0.0000 | 0.725 |
| Core-5 | 15 | OLS | 27 | 0.605 | 0.150 | 0.0005 | 0.787 |
| Core-5 | 15 | OLS (HC1 SEs) | 27 | 0.605 | 0.165 | 0.0002 | 0.787 |
| Core-5 | 15 | Huber RLM | 27 | 0.635 | 0.128 | 0.0000 | 0.813 |
| Core-5 | 20 | OLS | 26 | 0.610 | 0.172 | 0.0016 | 0.765 |
| Core-5 | 20 | OLS (HC1 SEs) | 26 | 0.610 | 0.222 | 0.0061 | 0.765 |
| Core-5 | 20 | Huber RLM | 26 | 0.692 | 0.143 | 0.0000 | 0.771 |
| Overall | 0 | OLS | 27 | 0.419 | 0.095 | 0.0002 | 0.762 |
| Overall | 0 | OLS (HC1 SEs) | 27 | 0.419 | 0.099 | 0.0000 | 0.762 |
| Overall | 0 | Huber RLM | 27 | 0.425 | 0.078 | 0.0000 | 0.803 |
| Overall | 15 | OLS | 27 | 0.365 | 0.092 | 0.0006 | 0.813 |
| Overall | 15 | OLS (HC1 SEs) | 27 | 0.365 | 0.107 | 0.0007 | 0.813 |
| Overall | 15 | Huber RLM | 27 | 0.374 | 0.083 | 0.0000 | 0.857 |
| Overall | 20 | OLS | 26 | 0.370 | 0.105 | 0.0017 | 0.807 |
| Overall | 20 | OLS (HC1 SEs) | 26 | 0.370 | 0.137 | 0.0071 | 0.807 |
| Overall | 20 | Huber RLM | 26 | 0.404 | 0.092 | 0.0000 | 0.845 |
