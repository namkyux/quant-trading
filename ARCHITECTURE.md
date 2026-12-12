# Research, backtesting and execution

[The live CLI](live/run.py) selects an operating mode and dispatches to the [live modules](live/). [Broker selection](live/broker_factory.py) and [risk management](live/risk_manager.py) sit in that execution layer.

[Strategy modules](strategies/) define trading rules. [The research pipeline](utils/pipeline.py) brings together universe selection, screening, price history and [the backtest engine](utils/backtest_engine.py).

[Metrics](utils/metrics.py) and [plotting](utils/plotting.py) turn backtest results into reports. The [README](README.md) describes the available modes.

## Verification

There is no tracked automated test suite. `python3 -m py_compile live/run.py utils/pipeline.py` checks syntax without importing the trading modules or connecting to a broker.
