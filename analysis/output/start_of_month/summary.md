# Paper analysis: start-of-month dating

- Tracker data through: 2026-04-26
- Latest official observation placed on: 2026-11-01
- Official series rebased to July 2024 = 100; synthetic inflation is a 30-day change.

## Correlation and mean absolute difference

| Region | Metric | N | Correlation | MAD |
|---|---|---|---|---|
| National | Index | 21 | 0.986 | 2.223 |
| National Overall | Index | 21 | 0.974 | 5.115 |
| LaPaz | Index | 21 | 0.986 | 2.826 |
| Cochabamba | Index | 21 | 0.979 | 2.224 |
| SantaCruz | Index | 21 | 0.979 | 2.297 |
| National | Inflation | 20 | 0.802 | 1.247 |
| National Overall | Inflation | 20 | 0.796 | 1.266 |
| LaPaz | Inflation | 20 | 0.716 | 1.370 |
| Cochabamba | Inflation | 20 | 0.713 | 1.441 |
| SantaCruz | Inflation | 20 | 0.735 | 1.519 |

## Lag regressions (official MoM inflation on lagged synthetic inflation)

| Dependent | Lag | Method | N | Slope | SE | p | Intercept |
|---|---|---|---|---|---|---|---|
| Core-5 | 0 | OLS | 20 | 0.639 | 0.112 | 0.0000 | 0.633 |
| Core-5 | 0 | OLS (HC1 SEs) | 20 | 0.639 | 0.127 | 0.0000 | 0.633 |
| Core-5 | 0 | Huber RLM | 20 | 0.683 | 0.101 | 0.0000 | 0.639 |
| Core-5 | 15 | OLS | 20 | 0.476 | 0.181 | 0.0170 | 0.941 |
| Core-5 | 15 | OLS (HC1 SEs) | 20 | 0.476 | 0.307 | 0.1209 | 0.941 |
| Core-5 | 15 | Huber RLM | 20 | 0.462 | 0.156 | 0.0031 | 0.781 |
| Core-5 | 20 | OLS | 20 | 0.420 | 0.183 | 0.0341 | 1.013 |
| Core-5 | 20 | OLS (HC1 SEs) | 20 | 0.420 | 0.292 | 0.1503 | 1.013 |
| Core-5 | 20 | Huber RLM | 20 | 0.340 | 0.179 | 0.0573 | 0.846 |
| Overall | 0 | OLS | 20 | 0.385 | 0.069 | 0.0000 | 0.737 |
| Overall | 0 | OLS (HC1 SEs) | 20 | 0.385 | 0.086 | 0.0000 | 0.737 |
| Overall | 0 | Huber RLM | 20 | 0.430 | 0.062 | 0.0000 | 0.752 |
| Overall | 15 | OLS | 20 | 0.284 | 0.109 | 0.0178 | 0.927 |
| Overall | 15 | OLS (HC1 SEs) | 20 | 0.284 | 0.184 | 0.1229 | 0.927 |
| Overall | 15 | Huber RLM | 20 | 0.208 | 0.106 | 0.0503 | 0.892 |
| Overall | 20 | OLS | 20 | 0.252 | 0.110 | 0.0338 | 0.967 |
| Overall | 20 | OLS (HC1 SEs) | 20 | 0.252 | 0.175 | 0.1501 | 0.967 |
| Overall | 20 | Huber RLM | 20 | 0.163 | 0.093 | 0.0799 | 0.910 |
