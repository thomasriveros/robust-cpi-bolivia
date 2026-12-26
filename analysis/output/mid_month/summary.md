# Paper analysis: mid-month dating

- Tracker data through: 2026-12-26
- Latest official observation placed on: 2026-11-15
- Official series rebased to July 2024 = 100; synthetic inflation is a 30-day change.

## Correlation and mean absolute difference

| Region | Metric | N | Correlation | MAD |
|---|---|---|---|---|
| National | Index | 28 | 0.941 | 4.266 |
| National Overall | Index | 28 | 0.884 | 5.354 |
| LaPaz | Index | 28 | 0.905 | 5.632 |
| Cochabamba | Index | 28 | 0.942 | 3.297 |
| SantaCruz | Index | 28 | 0.966 | 3.100 |
| National | Inflation | 27 | 0.671 | 1.309 |
| National Overall | Inflation | 27 | 0.662 | 1.314 |
| LaPaz | Inflation | 27 | 0.368 | 1.967 |
| Cochabamba | Inflation | 27 | 0.618 | 1.535 |
| SantaCruz | Inflation | 27 | 0.780 | 1.168 |

## Lag regressions (official MoM inflation on lagged synthetic inflation)

| Dependent | Lag | Method | N | Slope | SE | p | Intercept |
|---|---|---|---|---|---|---|---|
| Core-5 | 0 | OLS | 27 | 0.696 | 0.154 | 0.0001 | 0.706 |
| Core-5 | 0 | OLS (HC1 SEs) | 27 | 0.696 | 0.157 | 0.0000 | 0.706 |
| Core-5 | 0 | Huber RLM | 27 | 0.765 | 0.114 | 0.0000 | 0.728 |
| Core-5 | 15 | OLS | 27 | 0.606 | 0.150 | 0.0005 | 0.790 |
| Core-5 | 15 | OLS (HC1 SEs) | 27 | 0.606 | 0.165 | 0.0002 | 0.790 |
| Core-5 | 15 | Huber RLM | 27 | 0.636 | 0.122 | 0.0000 | 0.815 |
| Core-5 | 20 | OLS | 26 | 0.609 | 0.171 | 0.0016 | 0.769 |
| Core-5 | 20 | OLS (HC1 SEs) | 26 | 0.609 | 0.221 | 0.0059 | 0.769 |
| Core-5 | 20 | Huber RLM | 26 | 0.695 | 0.148 | 0.0000 | 0.779 |
| Overall | 0 | OLS | 27 | 0.418 | 0.095 | 0.0002 | 0.765 |
| Overall | 0 | OLS (HC1 SEs) | 27 | 0.418 | 0.099 | 0.0000 | 0.765 |
| Overall | 0 | Huber RLM | 27 | 0.423 | 0.078 | 0.0000 | 0.807 |
| Overall | 15 | OLS | 27 | 0.364 | 0.092 | 0.0006 | 0.816 |
| Overall | 15 | OLS (HC1 SEs) | 27 | 0.364 | 0.107 | 0.0007 | 0.816 |
| Overall | 15 | Huber RLM | 27 | 0.370 | 0.085 | 0.0000 | 0.863 |
| Overall | 20 | OLS | 26 | 0.369 | 0.105 | 0.0017 | 0.811 |
| Overall | 20 | OLS (HC1 SEs) | 26 | 0.369 | 0.137 | 0.0073 | 0.811 |
| Overall | 20 | Huber RLM | 26 | 0.401 | 0.092 | 0.0000 | 0.851 |
