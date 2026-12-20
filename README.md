# Liquidity Risk in a Higher-for-Longer Rate Environment

**Skills:** Google Sheets · treasury analysis · interest rate exposure · liquidity forecasting · scenario analysis

**Keywords:** Liquidity risk · Interest rate exposure · Cash flow forecasting · Stress testing · Treasury analysis

I stress tested United Airlines' liquidity under rates that stay high for two years. The point wasn't whether United runs out of cash (it doesn't). It was how much cash it never gets to build.

**Model (Google Sheets, view only):** [open the model](https://docs.google.com/spreadsheets/d/1MG_1umnTM71S6mpqHAaJkIYeLX4keCICNl4IfOVoda4/edit?usp=sharing)

![Liquidity paths under rate shocks](assets/liquidity_paths.png)

**What I found**
- **$8.4B of United's debt is floating rate.** A +300 bps shock plus softer demand cuts quarterly net cash flow from $0.90B to $0.24B
- **Liquidity still grows to about $19.4B** after 8 quarters, far above the $2B minimum
- **What it costs is about $5.3B less cash after two years** compared with the base case. That's money that could have gone to fleet spending or paying down debt
- A standard liquidity report would show this as fine, because the risk is a slower build, not a shortfall

![Quarterly net cash flow by scenario](assets/quarterly_cash.png)

**How it works:** I took the floating-rate share of United's debt, repriced it under each rate scenario, subtracted only the extra interest from the shock (operating cash flow is already after today's interest), added the weaker-demand adjustment, and projected liquidity over 8 quarters.

**Notes:** the treasury memo is in `memo/` and the full framework is in [METHODOLOGY.md](METHODOLOGY.md).

## Pipeline

```mermaid
flowchart LR
    S0["10-K debt detail<br/>floating vs. fixed"]
    S1["Rate scenarios<br/>base to +300 bps"]
    S2["Quarterly<br/>net cash flow"]
    S3["8-quarter<br/>liquidity path"]
    S4["Gap vs. base<br/>and $2B floor"]
    S0 --> S1 --> S2 --> S3 --> S4
```
