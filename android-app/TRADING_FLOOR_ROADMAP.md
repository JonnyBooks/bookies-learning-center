# Trading Floor — Build Notes and Roadmap

The Trading Floor is a fully local, synthetic futures-market environment embedded in the Android Learning Center. It is intentionally separate from live data and exchange connectivity.

## Architecture

- `market-floor.html` is a self-contained offline terminal loaded by the Learning Center through a local WebView iframe.
- A seeded pseudo-random market engine evolves price, volatility regimes, aggressive flow, resting depth, simulated options activity and dealer gamma exposure.
- The same market state feeds the chart, DOM, time-and-sales, CVD, options-flow metrics and simulated trade execution.
- Fixed option strikes are established at market initialization. Synthetic customer option flow changes dealer-side signed gamma inventory; spot moneyness and time remaining also change modeled gamma exposure.
- Price impact responds to the current simulated depth regime. Market orders walk the displayed simulated book; limit orders wait for their price condition.
- All data remains on-device. No network permission or external market feed is used.

## Implemented in the first Trading Floor increment

- ES, NQ, MNQ and MGC synthetic instruments.
- Continuously evolving stochastic market with changing regimes and a fresh random seed for each new market.
- Simulation clock and speed controls.
- 1-second, 5-second, 15-second, 1-minute, 5-minute, 15-minute, 1-hour, 1-day, 1-week, 1-month and 1-year chart aggregation.
- Candlestick and footprint-display modes, including a current-bar bid/ask ladder with imbalance labels.
- Simulated liquidity overlay, large-trade bubbles, DOM and time-and-sales.
- CVD, buy/sell volume, call/put volume, net call-put volume, gamma flow and gamma volume.
- Fixed-strike major/minor GEX levels with modeled time-sensitive gamma and simulated dealer hedge feedback.
- EMA, VWAP and configurable VWAP deviation bands.
- Market/limit entries, position scaling, partial exits, manual flattening, stop loss, take profit, simulated depth-based slippage and commissions.
- Chart background and candle color customization.

## Next development increments

1. **Market-data realism:** time-series liquidity heatmap history, queue depletion/replenishment, iceberg-style replenishment, absorption, sweeps, trapped buyers/sellers, CVD divergences and tape-speed regimes.
2. **Charting:** SMA, stochastic, volume profile, Fibonacci drawing tools, zoom/pan, more robust multi-timeframe history and chart layout controls.
3. **Options engine:** richer strike/expiration chain, separate call/put gamma inventory, delta-hedge accounting, net gamma exposure profiles, strike-level flow and more explicit hedge execution.
4. **Execution and account:** order queue priority, partial fills, stop-market/stop-limit distinctions, bracket orders, account balance, margin, daily risk limits and trade journal.
5. **Learning tools:** replay, saved sessions/seeds, guided exercises, performance review and post-trade explanations that never reveal future information during execution.
6. **Customization:** user-defined indicator sandbox and eventually a PineScript-inspired language. This requires a deliberately restricted runtime and is not part of the initial prototype.

## Modeling boundaries

The simulator is an educational model, not an exchange simulator or a claim about actual dealer books. Synthetic options flow and dealer positioning are generated assumptions. Displayed metrics should be labeled as simulated, and the application must never present them as live market data or trading signals.
