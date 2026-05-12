# Binance Leverage Trading Research System

The Python research system for designing and backtesting leveraged strategies
on Binance USDT-M Futures lives in the sibling repository
[`01698215896/ppp`](https://github.com/01698215896/ppp) on branch
`claude/binance-leverage-trading-system-KGPyk`.

This Angular app does not bundle the Python system - they are separate
projects. The note exists only so the branch in this repo records that the
research work is tracked in `ppp`.

## Quick links (in `ppp`)

- `README.md` - architecture, philosophy, install instructions, result tables.
- `src/backtest/engine.py` - event-driven engine modelling isolated margin,
  liquidation, funding, fees, slippage and 1-bar signal delay.
- `src/strategies/adaptive.py` - regime-aware ensemble that proved to be the
  most consistent across bull / bear / chop synthetic regimes.
- `scripts/run_backtest.py` - end-to-end pipeline (data -> features ->
  signals -> backtest -> walk-forward -> Monte Carlo -> HTML report).
- `scripts/compare_strategies.py` - side-by-side leaderboard of all 5
  strategies vs levered buy-and-hold benchmark.

## How to reproduce

```bash
git clone https://github.com/01698215896/ppp
cd ppp
git checkout claude/binance-leverage-trading-system-KGPyk
pip install -r requirements.txt
python -m scripts.run_backtest --synthetic        # offline demo
python -m scripts.run_backtest                    # uses real Binance data
```
