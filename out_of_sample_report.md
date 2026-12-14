# Out-of-Sample Strategy & Inverse-Volatility Model Report (Jan–May 2026)

**Datasets Evaluated:**
- **Normal / In-Sample Period:** `2021-01-01` to `2025-12-31` (`1,240` trading sessions from `NSE_NIFTY, 1D.csv` and `Multi_conditional_directional_spread.ipynb`)
- **Out-of-Sample (OOS) Period:** `2026-01-01` to `2026-05-20` (`93` trading sessions, `20` Tuesday expiry days skipped; `2026-05-21` used for `2026-05-20` exit)
- **Capital:** `₹2,50,00,000` (₹2.5 Cr) | **Slippage:** `0.25 pts/order` | **Brokerage Cost:** `₹0`
- **Contract Lot Size:** `75` in 2021–2025; **`65`** in 2026 (actual NSE Nifty lot size, with margins scaled by `65/75`: `S1 = ₹21,667`, `S2 = ₹30,333`, `S3 = ₹6,50,000`), plus a constant-lot (`75`) apples-to-apples view.

## 1. Individual Strategy Performance: Normal (2021–2025) vs Out-of-Sample (Jan–May 2026)

### Net Performance (0.25 pts/order slippage)

| Strategy | Period (Lot) | Trades | Skipped | Win % | Total Pts | Net ₹ (1 Set) | Ann. Return | Ann. Vol ($\sigma$) | Sharpe | Max DD (₹ / %) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Strategy 1: Long put spread (red) | Normal 2021–25 (75) | 374 | — | 33.4% | 399.80 | ₹1,935 | 1.57% | 17.65% | 0.09 | ₹11,531 (46.1%) |
| Strategy 1: Long put spread (red) | OOS 2026 (65, scaled M) | 26 | 12 | 65.4% | 189.15 | ₹10,605 | 132.63% | 28.22% | 4.70 | ₹552 (2.5%) |
| Strategy 1: Long put spread (red) | OOS 2026 (75, same M) | 26 | 12 | 65.4% | 189.15 | ₹12,236 | 132.63% | 28.22% | 4.70 | ₹638 (2.5%) |
| Strategy 2: Credit spread hedge | Normal 2021–25 (75) | 892 | — | 47.3% | 1,249.44 | ₹26,808 | 15.57% | 15.57% | 1.00 | ₹10,524 (30.1%) |
| Strategy 2: Credit spread hedge | OOS 2026 (65, scaled M) | 68 | 5 | 54.4% | 162.97 | ₹6,173 | 55.14% | 31.12% | 1.77 | ₹4,845 (16.0%) |
| Strategy 2: Credit spread hedge | OOS 2026 (75, same M) | 68 | 5 | 54.4% | 162.97 | ₹7,123 | 55.14% | 31.12% | 1.77 | ₹5,590 (16.0%) |
| Strategy 3: Ratio structure (main) | Normal 2021–25 (75) | 902 | — | 52.9% | 10,775.02 | ₹4,69,877 | 12.73% | 7.16% | 1.78 | ₹67,793 (9.0%) |
| Strategy 3: Ratio structure (main) | OOS 2026 (65, scaled M) | 72 | 1 | 72.2% | 3,321.92 | ₹1,92,525 | 80.26% | 21.32% | 3.76 | ₹62,410 (9.6%) |
| Strategy 3: Ratio structure (main) | OOS 2026 (75, same M) | 72 | 1 | 72.2% | 3,321.92 | ₹2,22,144 | 80.26% | 21.32% | 3.76 | ₹72,011 (9.6%) |

> **OOS Data Notes:** In `2026-01-01` to `2026-05-20`, `S1` had `12` skips (`strike missing` outside the ATM±10 file window), `S2` had `5` skips and `33` trades resolved via the 80% far-OTM credit rule, and `S3` had `1` skip (`2026-03-25` due to missing `09:16` on `2026-03-27`) with `18` away-side 80% estimates and `0` deep-ITM intrinsic exits.

### Gross Reference (Zero Slippage, Actual Lot Size)

| Strategy | Normal Ann. Ret / Vol / Sharpe | OOS 2026 (lot 65) Ann. Ret / Vol / Sharpe |
|---|---|---|
| Strategy 1: Long put spread (red) | 24.37% / 17.80% / 1.37 | 153.76% / 29.31% / 5.25 |
| Strategy 2: Credit spread hedge | 54.41% / 15.71% / 3.46 | 94.63% / 31.26% / 3.03 |
| Strategy 3: Ratio structure (main) | 21.90% / 7.20% / 3.04 | 90.01% / 21.37% / 4.21 |

## 2. Inverse-Volatility Weights: Frozen In-Sample vs Ex-Post OOS

| Strategy | Frozen IS Weight (3-Strat) | Ex-Post OOS Weight (2026) | Frozen IS Sets (lot 75 / lot 65) | Frozen IS Weight (S2+S3 Only) |
|---|---:|---:|---:|---:|
| Strategy 1: Long put spread (red) | 21.75% | 30.95% | 217 / 250 | — |
| Strategy 2: Credit spread hedge | 24.66% | 28.07% | 176 / 203 | 31.51% |
| Strategy 3: Ratio structure (main) | 53.59% | 40.97% | 17 / 20 | 68.49% |

## 3. ₹2.5 Cr Portfolio Model Performance: Normal vs Out-of-Sample

| Model / Allocation (Executable Lots, Net) | Period (Lot) | 93d / 5y Profit | Period Return | Ann. Return | Ann. Vol ($\sigma$) | Sharpe | Max DD (₹ / %) |
|---|---|---:|---:|---:|---:|---:|---:|
| **Inverse Vol (S1+S2+S3)** | Normal 2021–25 (75) | ₹1,31,26,004 | 52.50% | 10.67% | 8.33% | 1.28 | ₹44,38,608 (17.75%) |
| **Frozen IS InvVol (S1+S2+S3)** | OOS 2026 (65, scaled M) | ₹77,54,813 | 35.23% | 84.05% | 20.83% | 4.04 | ₹18,87,493 (7.55%) |
| **Frozen IS InvVol (S1+S2+S3)** | OOS 2026 (75, same M) | ₹76,85,318 | 34.88% | 83.30% | 20.64% | 4.04 | ₹18,63,731 (7.45%) |
| **Inverse Vol (S2+S3 Only)** | Normal 2021–25 (75) | ₹1,63,69,083 | 65.48% | 13.31% | 8.00% | 1.66 | ₹34,23,290 (13.69%) |
| **Frozen IS InvVol (S2+S3 Only)** | OOS 2026 (65, scaled M) | ₹66,04,465 | 28.97% | 71.58% | 22.65% | 3.16 | ₹24,38,309 (9.75%) |
| **Equal Weight (1/3 each)** | OOS 2026 (65, scaled M) | ₹80,73,937 | 36.88% | 87.51% | 21.66% | 4.04 | ₹16,11,811 (6.45%) |

## 4. Daily Return Correlation Shift (Normal vs Out-of-Sample)

| Pair | Normal (2021–2025) | Out-of-Sample (Jan–May 2026) |
|---|---:|---:|
| S1 – S2 | 0.39 | 0.42 |
| S1 – S3 | 0.16 | 0.36 |
| S2 – S3 | 0.38 | 0.74 |

## 5. How the Model Performed: Normal Data vs Out-of-Sample

1. **Volatility Regime Expansion (2026 vs 2021–2025):** Jan–May 2026 was a high-volatility selloff/rebound regime (Nifty fell from ~26,200 in Jan to ~22,300 in late March before recovering). Every strategy's annualized volatility rose sharply vs 2021–2025 (`S1: 17.65% -> 28.22%`, `S2: 15.57% -> 31.12%`, `S3: 7.16% -> 21.32%`), driving portfolio volatility from `8.33%` (Normal) to `20.83%` (OOS). However, **S3 remained the lowest-volatility strategy per rupee of margin** in both periods (`7.16%` IS, `21.32%` OOS), so the Inverse-Volatility ranking held out-of-sample.
2. **Why Strategy 1 (Long Put Spread) Transformed from Drag to Hero:** In the 2021–2025 normal dataset, S1 had a `0.09` Net Sharpe (`+1.57%` Ann. Return) because `0.25`-pt/order slippage consumed almost all of its `+1.07`-pt gross average trade. In the bearish/volatile 2026 OOS window, S1 averaged `+7.28` pts gross (`65.4%` win rate, `4.70` Net Sharpe, `₹552` Max DD/set). As a result, keeping S1 in the **3-strategy Inverse-Volatility portfolio** outperformed `S2+S3 Only` out-of-sample (`+₹77.55L` / Sharpe `4.04` / Max DD `7.55%` vs `+₹66.04L` / Sharpe `3.16` / Max DD `9.75%`).
3. **Correlation Convergence Between Credit & Ratio Structures (`S2–S3`: `0.38 -> 0.74`):** Because S2 and S3 both sell OTM spreads in the same daily direction, their daily return correlation doubled to `0.74` during the volatile March–April 2026 swings. S1 (`0.36` corr with S3, `0.42` with S2) provided crucial downside cushioning during sharp overnight drops (e.g., `2026-03-18`, where S3 suffered `-681.80` pts on an ~800-pt overnight drop).
4. **Caution Against Extrapolating 93-Day OOS Returns:** While the frozen In-Sample Inverse-Volatility model earned **`₹77,54,813` (`35.23%` in 93 trading sessions, `4.04` Sharpe)** out-of-sample, option-selling returns in high-IV regimes (elevated premiums in March–April 2026) and a `93`-day sample overstate steady-state CAGR. The `1.28`–`1.66` Sharpe and `8%`–`18%` drawdown range from the 5-year 2021–2025 dataset remains the more realistic long-term expectation, and the `20.83%` OOS portfolio volatility shows why keeping a cash/tail buffer above exchange minimum margin is essential.
