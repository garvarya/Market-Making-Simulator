# Market-Making Simulator (Python)

A simulation of a market maker quoting bid and ask prices against informed and
uninformed traders, studying how spread and inventory management affect
risk-adjusted profit.

## Headline result
Tuning the spread and inventory skew kept average profit the same (189 → 191)
but cut its volatility by **91%** (std 547 → 47), raising the **Sharpe ratio from
0.35 to 4.07** over 1,000 simulated paths.

## Model
- The price follows a random walk with Gaussian steps.
- The market maker quotes around fair value, shifted by inventory skew:
  quote centre = price − k × inventory.
- Informed traders (20% of arrivals) know the next price and only trade when it profits them.
- Uninformed traders trade with probability e^(−half-spread), so wide quotes lose customers.
- Every setting is tested over many simulated paths and compared on mean P&L,
  standard deviation and Sharpe ratio (mean ÷ std).

## Findings
1. **Adverse selection:** as the share of informed traders rises from 0% to 80%, average
   P&L falls from about 550 to about −210.
2. **Spread trade-off:** narrow spreads lose money to informed traders, and wide spreads
   lose customers. Sharpe peaks at a half-spread of 1.5 (Sharpe 2.65).
3. **Profit vs risk:** the most profitable half-spread (1.25) is not the best
   risk-adjusted one (1.5).
4. **Inventory skew:** at a half-spread of 1.5, skewing quotes against inventory raised the
   Sharpe ratio from 0.86 (no skew) to 4.07 (k = 1). Over-skewing (k ≥ 3) makes it negative.
5. **The two interact:** the best skew grows with the spread (see heatmap), so tuning one
   parameter at a time is misleading.

## Charts
![Sharpe vs spread](sharpe_vs_spread.png)
![Sharpe vs skew](sharpe_vs_k.png)
![Heatmap](sharpe_heatmap.png)
