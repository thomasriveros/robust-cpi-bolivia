# Tracking accuracy: Core-5

- Official data through: 2026-11
- Errors are synthetic minus official, in percentage points. Matched basket = official series built from the same INE divisions as the tracker.
- Theil shares split the MSE into bias, variance (scale mismatch) and covariance (unsystematic) parts.
- RW ratio < 1: the synthetic measure beats last month's official inflation (random walk) on the same months.

## In-sample accuracy

| Measure | Region | Target | N | Bias | MAE | RMSE | Corr | Theil bias/var/cov | Direction | Top-3 share of SSE | RW ratio |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Monthly average, MoM | National | Matched basket | 27 | -0.39 | 1.32 | 1.87 | 0.66 | 0.04/0.00/0.95 | 65% | 66% (2026-05 2026-07 2026-06) | 0.68 |
| Monthly average, MoM | National | Overall | 27 | -0.20 | 1.31 | 1.66 | 0.65 | 0.01/0.22/0.76 | 65% | 43% (2026-05 2024-09 2026-06) | 0.96 |
| Monthly average, MoM | LaPaz | Matched basket | 27 | -0.47 | 1.97 | 3.25 | 0.38 | 0.02/0.15/0.83 | 58% | 81% (2026-05 2026-07 2026-06) | 0.71 |
| Monthly average, MoM | Cochabamba | Matched basket | 27 | -0.35 | 1.56 | 2.22 | 0.60 | 0.02/0.03/0.95 | 62% | 64% (2026-06 2026-07 2026-05) | 0.63 |
| Monthly average, MoM | SantaCruz | Matched basket | 27 | -0.25 | 1.09 | 1.32 | 0.82 | 0.03/0.15/0.81 | 73% | 44% (2025-06 2024-12 2025-01) | 0.85 |
| 30-day change to the 15th | National | Matched basket | 27 | -0.43 | 1.31 | 1.85 | 0.67 | 0.05/0.00/0.94 | 77% | 67% (2026-05 2026-07 2026-06) | 0.68 |
| 30-day change to the 15th | National | Overall | 27 | -0.24 | 1.31 | 1.65 | 0.66 | 0.02/0.24/0.74 | 77% | 45% (2026-05 2025-06 2026-07) | 0.95 |
| 30-day change to the 15th | LaPaz | Matched basket | 27 | -0.51 | 1.97 | 3.27 | 0.37 | 0.02/0.15/0.83 | 62% | 82% (2026-05 2026-07 2025-07) | 0.71 |
| 30-day change to the 15th | Cochabamba | Matched basket | 27 | -0.39 | 1.54 | 2.16 | 0.62 | 0.03/0.03/0.94 | 65% | 64% (2026-07 2026-06 2026-05) | 0.62 |
| 30-day change to the 15th | SantaCruz | Matched basket | 27 | -0.28 | 1.17 | 1.49 | 0.78 | 0.04/0.17/0.79 | 62% | 54% (2025-06 2025-01 2024-12) | 0.97 |
| Monthly average, 12-month | National | Matched basket | 16 | -4.11 | 4.41 | 5.40 | 0.98 | 0.58/0.21/0.21 | 100% | 47% (2026-06 2026-11 2026-10) | 1.81 |
| Monthly average, 12-month | National | Overall | 16 | -2.57 | 7.31 | 8.37 | 0.99 | 0.09/0.88/0.03 | 100% | 39% (2026-06 2026-11 2026-10) | 4.68 |
| Monthly average, 12-month | LaPaz | Matched basket | 16 | -5.53 | 5.76 | 7.17 | 0.96 | 0.59/0.16/0.24 | 87% | 59% (2026-06 2026-05 2026-11) | 1.89 |
| Monthly average, 12-month | Cochabamba | Matched basket | 16 | -2.17 | 4.00 | 4.81 | 0.98 | 0.20/0.43/0.37 | 93% | 53% (2026-11 2026-10 2026-09) | 1.53 |
| Monthly average, 12-month | SantaCruz | Matched basket | 16 | -1.87 | 3.03 | 3.55 | 0.98 | 0.28/0.20/0.52 | 87% | 43% (2026-07 2026-08 2026-11) | 1.10 |

## Pseudo out-of-sample nowcasts (national MoM, expanding window, first 12 months for training)

| Measure | Target | Model | N | Bias | MAE | RMSE | RW ratio | DM p vs RW |
|---|---|---|---|---|---|---|---|---|
| Monthly average, MoM | Matched basket | Raw synthetic | 15 | -0.69 | 1.40 | 2.16 | 0.74 | 0.357 |
| Monthly average, MoM | Matched basket | Calibrated synthetic | 15 | +0.04 | 1.32 | 2.08 | 0.71 | 0.241 |
| Monthly average, MoM | Matched basket | Random walk | 15 | -0.03 | 1.91 | 2.92 | 1.00 |  |
| Monthly average, MoM | Matched basket | Expanding mean | 15 | +1.35 | 1.99 | 2.53 | 0.86 | 0.530 |
| Monthly average, MoM | Overall | Raw synthetic | 15 | -0.91 | 1.26 | 1.63 | 0.88 | 0.685 |
| Monthly average, MoM | Overall | Calibrated synthetic | 15 | -0.01 | 0.83 | 1.26 | 0.68 | 0.160 |
| Monthly average, MoM | Overall | Random walk | 15 | -0.01 | 1.24 | 1.86 | 1.00 |  |
| Monthly average, MoM | Overall | Expanding mean | 15 | +0.77 | 1.14 | 1.51 | 0.81 | 0.338 |
| 30-day change to the 15th | Matched basket | Raw synthetic | 15 | -0.69 | 1.39 | 2.15 | 0.73 | 0.353 |
| 30-day change to the 15th | Matched basket | Calibrated synthetic | 15 | +0.07 | 1.31 | 2.08 | 0.71 | 0.237 |
| 30-day change to the 15th | Matched basket | Random walk | 15 | -0.03 | 1.91 | 2.92 | 1.00 |  |
| 30-day change to the 15th | Matched basket | Expanding mean | 15 | +1.35 | 1.99 | 2.53 | 0.86 | 0.530 |
| 30-day change to the 15th | Overall | Raw synthetic | 15 | -0.91 | 1.25 | 1.63 | 0.88 | 0.685 |
| 30-day change to the 15th | Overall | Calibrated synthetic | 15 | +0.01 | 0.82 | 1.26 | 0.68 | 0.156 |
| 30-day change to the 15th | Overall | Random walk | 15 | -0.01 | 1.24 | 1.86 | 1.00 |  |
| 30-day change to the 15th | Overall | Expanding mean | 15 | +0.77 | 1.14 | 1.51 | 0.81 | 0.338 |

## Lag profile (synthetic 30-day change ending `lag` days before the 15th of month M)

| Target | RMSE at lag 0 | Lowest RMSE (lag) | Corr at lag 0 | Highest corr (lag) |
|---|---|---|---|---|
| Matched basket | 1.85 | 1.84 (4d) | 0.67 | 0.67 (4d) |
| Overall | 1.65 | 1.59 (-2d) | 0.66 | 0.67 (4d) |
