# Hyperliquid Quant Terminal

A zero-setup, single-file browser terminal for tracking real-time Hyperliquid on-chain trades, open positions, liquidation risk, statistical consensus signals, and copy-trade backtests.

**Live Demo:** https://ardaakkus665-cmd.github.io/hyperliquid-quant-terminal/?v=2)/

## Features
- **Live On-Chain Trade Feed:** Fetches real trades directly from `api.hyperliquid.xyz` with direction, leverage, notional size, and leveraged **Margin ROI (%)**.
- **Partial Fill Grouping:** Merges partial fills for the same coin and direction within a 5-second window to reduce feed noise.
- **Open Positions & Liquidation (`pozisyonlar`):** Tracks live unrealized PnL, ROE, margin usage, and distance to liquidation (%) across monitored wallets.
- **Statistical Consensus (`CONSENSUS`):** Highlights when 2+ wallets share the same directional bias, paired with a notional-weighted Long/Short sentiment bar and optional desktop alerts.
- **Consistency Scorer (`quant`):** Ranks Hyperliquid leaderboard wallets (0–100) that remain profitable across 24h, 7d, 30d, and all-time windows, with a filter to exclude high-turnover market makers/bots.
- **Backtest Simulator (`backtest`):** Simulates closed trades (`closedPnl !== 0`) chronologically with an equity curve, Max Drawdown, Profit Factor, Win Rate, Risk/Reward, and simple Sharpe ratio.

## Usage
No installation, backend, or API keys are required. Open the [live demo](https://ardaakkus665-cmd.github.io/hyperliquid-quant-terminal/) or run `index.html` locally in any modern browser. Optional Solana spot tracking can be configured with your own RPC URL under `wallets` (stored locally in your browser's `localStorage`).

## Disclaimer
This project is built strictly for educational, data analysis, and portfolio purposes. It is **not** financial or investment advice.
