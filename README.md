# AlgoVault Free TradingView Pine Script Strategies & Indicators

Free, open-source **TradingView Pine Script** strategies and indicators from [AlgoVault](https://algovault.app): original, clean-room implementations of classic trading concepts, with risk management, bar-close signals and ready-made alerts. Licensed **MPL-2.0**, so you can read, fork and adapt them.

**Keywords:** TradingView · Pine Script · Pine Script v6 · Pine Editor · trading strategy · technical indicator · backtesting · WaveTrend oscillator · Donchian breakout · Z-score mean reversion · algorithmic trading · TradingView alerts

## Included scripts

| Script | Type | Pine | Concept | Links |
|---|---|---|---|---|
| [`wavetrend_oscillator_strategy.pine`](scripts/wavetrend_oscillator_strategy.pine) | Strategy | v5 | WaveTrend (WT1/WT2) crosses in oversold/overbought zones, with ATR/percent stops, R-multiple targets, risk-based sizing and bar-close alerts | [Live on TradingView](https://www.tradingview.com/script/C9cS4sxj-WaveTrend-Oscillator-Strategy/) · [Product page](https://algovault.app/products/wavetrend-oscillator-strategy) |
| [`donchian_breakout_strategy.pine`](scripts/donchian_breakout_strategy.pine) | Strategy | v6 | Donchian channel breakout with optional EMA trend filter and ATR / exit-channel trailing stop | – |
| [`zscore_mean_reversion_indicator.pine`](scripts/zscore_mean_reversion_indicator.pine) | Indicator | v6 | Rolling price Z-score with extreme bands and reversal alerts | – |

> Pine v5 scripts run unchanged in the current TradingView Pine Editor.

## Install in the TradingView Pine Editor

1. Open a chart on [TradingView](https://www.tradingview.com/) and click **Pine Editor** at the bottom.
2. Open the `.pine` file here, click **Raw**, and copy everything.
3. Paste into a new script in the Pine Editor (replace the default code).
4. Click **Add to chart**. Strategies also populate the **Strategy Tester** tab.
5. Use **Create Alert** and pick the script to get notifications. Tune inputs in the script's settings.

## More from AlgoVault

This repo is the free starter set. The full library of **25 TradingView Pine Script strategies and indicators** (with MT5 ports) is at **[algovault.app](https://algovault.app)**.

## Disclaimer

Educational software only. Not financial advice. Backtested or simulated results do not guarantee future performance; trading involves risk of loss.

## License

[Mozilla Public License 2.0](LICENSE). © AlgoVault.
