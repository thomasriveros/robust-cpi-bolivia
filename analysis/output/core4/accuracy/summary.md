# Tracking accuracy: Core-4

- Official data through: 2026-11
- Errors are synthetic minus official, in percentage points. Matched basket = official series built from the same INE divisions as the tracker.
- Theil shares split the MSE into bias, variance (scale mismatch) and covariance (unsystematic) parts.
- RW ratio < 1: the synthetic measure beats last month's official inflation (random walk) on the same months.

## In-sample accuracy

| Measure | Region | Target | N | Bias | MAE | RMSE | Corr | Theil bias/var/cov | Direction | Top-3 share of SSE | RW ratio |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Monthly average, MoM | National | Matched basket | 27 | -0.41 | 1.45 | 1.99 | 0.65 | 0.04/0.04/0.91 | 62% | 66% (2026-07 2026-05 2026-06) | 0.64 |
| Monthly average, MoM | National | Overall | 27 | -0.16 | 1.21 | 1.51 | 0.68 | 0.01/0.20/0.78 | 65% | 37% (2026-05 2025-07 2026-06) | 0.87 |
| Monthly average, MoM | LaPaz | Matched basket | 27 | -0.50 | 2.12 | 3.51 | 0.41 | 0.02/0.25/0.73 | 58% | 80% (2026-07 2026-05 2026-06) | 0.67 |
| Monthly average, MoM | Cochabamba | Matched basket | 27 | -0.37 | 1.65 | 2.34 | 0.61 | 0.02/0.12/0.86 | 65% | 69% (2026-07 2026-06 2025-07) | 0.58 |
| Monthly average, MoM | SantaCruz | Matched basket | 27 | -0.25 | 1.11 | 1.35 | 0.78 | 0.03/0.03/0.93 | 65% | 45% (2025-06 2025-12 2024-12) | 0.77 |
| 30-day change to the 15th | National | Matched basket | 27 | -0.44 | 1.41 | 1.96 | 0.66 | 0.05/0.04/0.91 | 69% | 66% (2026-07 2026-05 2026-06) | 0.63 |
| 30-day change to the 15th | National | Overall | 27 | -0.20 | 1.22 | 1.50 | 0.70 | 0.02/0.22/0.76 | 73% | 39% (2026-05 2025-06 2025-07) | 0.87 |
| 30-day change to the 15th | LaPaz | Matched basket | 27 | -0.54 | 2.11 | 3.50 | 0.42 | 0.02/0.25/0.73 | 65% | 81% (2026-07 2026-05 2025-07) | 0.66 |
| 30-day change to the 15th | Cochabamba | Matched basket | 27 | -0.41 | 1.63 | 2.30 | 0.63 | 0.03/0.12/0.85 | 73% | 69% (2026-07 2026-06 2025-07) | 0.57 |
| 30-day change to the 15th | SantaCruz | Matched basket | 27 | -0.28 | 1.12 | 1.43 | 0.76 | 0.04/0.04/0.92 | 58% | 50% (2025-06 2025-12 2025-01) | 0.82 |
| Monthly average, 12-month | National | Matched basket | 16 | -3.86 | 4.25 | 4.87 | 0.98 | 0.63/0.08/0.30 | 93% | 43% (2026-06 2026-11 2026-10) | 1.53 |
| Monthly average, 12-month | National | Overall | 16 | -1.94 | 6.69 | 7.61 | 0.99 | 0.06/0.91/0.03 | 93% | 37% (2026-11 2026-10 2026-06) | 4.26 |
| Monthly average, 12-month | LaPaz | Matched basket | 16 | -5.67 | 5.89 | 7.16 | 0.96 | 0.63/0.10/0.27 | 87% | 61% (2026-06 2026-05 2026-11) | 1.67 |
| Monthly average, 12-month | Cochabamba | Matched basket | 16 | -1.93 | 3.17 | 3.87 | 0.98 | 0.25/0.21/0.55 | 93% | 57% (2026-11 2026-10 2026-09) | 1.16 |
| Monthly average, 12-month | SantaCruz | Matched basket | 16 | -1.10 | 3.06 | 3.41 | 0.97 | 0.10/0.00/0.90 | 87% | 52% (2025-11 2026-03 2025-10) | 0.97 |

## Pseudo out-of-sample nowcasts (national MoM, expanding window, first 12 months for training)

| Measure | Target | Model | N | Bias | MAE | RMSE | RW ratio | DM p vs RW |
|---|---|---|---|---|---|---|---|---|
| Monthly average, MoM | Matched basket | Raw synthetic | 15 | -0.64 | 1.62 | 2.34 | 0.68 | 0.258 |
| Monthly average, MoM | Matched basket | Calibrated synthetic | 15 | +0.02 | 1.53 | 2.35 | 0.68 | 0.203 |
| Monthly average, MoM | Matched basket | Random walk | 15 | -0.04 | 2.21 | 3.43 | 1.00 |  |
| Monthly average, MoM | Matched basket | Expanding mean | 15 | +1.39 | 2.21 | 2.84 | 0.83 | 0.427 |
| Monthly average, MoM | Overall | Raw synthetic | 15 | -0.84 | 1.18 | 1.46 | 0.79 | 0.458 |
| Monthly average, MoM | Overall | Calibrated synthetic | 15 | -0.04 | 0.81 | 1.21 | 0.65 | 0.138 |
| Monthly average, MoM | Overall | Random walk | 15 | -0.01 | 1.24 | 1.86 | 1.00 |  |
| Monthly average, MoM | Overall | Expanding mean | 15 | +0.77 | 1.14 | 1.51 | 0.81 | 0.338 |
| 30-day change to the 15th | Matched basket | Raw synthetic | 15 | -0.63 | 1.60 | 2.31 | 0.67 | 0.246 |
| 30-day change to the 15th | Matched basket | Calibrated synthetic | 15 | +0.06 | 1.51 | 2.32 | 0.68 | 0.194 |
| 30-day change to the 15th | Matched basket | Random walk | 15 | -0.04 | 2.21 | 3.43 | 1.00 |  |
| 30-day change to the 15th | Matched basket | Expanding mean | 15 | +1.39 | 2.21 | 2.84 | 0.83 | 0.427 |
| 30-day change to the 15th | Overall | Raw synthetic | 15 | -0.84 | 1.17 | 1.44 | 0.78 | 0.431 |
| 30-day change to the 15th | Overall | Calibrated synthetic | 15 | -0.01 | 0.80 | 1.20 | 0.65 | 0.130 |
| 30-day change to the 15th | Overall | Random walk | 15 | -0.01 | 1.24 | 1.86 | 1.00 |  |
| 30-day change to the 15th | Overall | Expanding mean | 15 | +0.77 | 1.14 | 1.51 | 0.81 | 0.338 |

## Lag profile (synthetic 30-day change ending `lag` days before the 15th of month M)

| Target | RMSE at lag 0 | Lowest RMSE (lag) | Corr at lag 0 | Highest corr (lag) |
|---|---|---|---|---|
| Matched basket | 1.96 | 1.96 (4d) | 0.66 | 0.66 (4d) |
| Overall | 1.50 | 1.47 (-2d) | 0.70 | 0.70 (4d) |
