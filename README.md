# FX Historical Data · v1.0

[Download the 9-instrument ZIP](https://github.com/gkleo007/FX-Historical-Data/releases/download/v1.0/ICT-Data-9markets.zip) · [Release notes](https://github.com/gkleo007/FX-Historical-Data/releases/tag/v1.0)

Dukascopy one-minute Bid/Ask OHLC and volume for private backtesting. The snapshot starts January 2021 and ends **30 December 2026 at 14:57 UTC (exclusive)**. December is partial.

| Category | Instruments |
| --- | --- |
| Metals | XAUUSD, XAGUSD |
| US Indices | NAS100, US30, SP500 |
| Forex | GBPUSD, EURUSD |
| Crypto | BTCUSD, ETHUSD |

## Load one month

The release ZIP includes 648 monthly Parquet files, matching JSON quality reports, Gold–Silver coverage and SHA256SUMS.txt. Download the named asset with an authorized GitHub account. Extract it and run Python from the folder containing ICT-Data with pyarrow installed.

```python
import pyarrow.parquet as pq

def load_month(symbol, month):
    path = f'ICT-Data/{symbol}/M1/{month}.parquet'
    return pq.read_table(path).drop_null()

print(load_month('XAUUSD', '2025-01').slice(0, 5))
```

## Backtesting notes

- time_utc marks the candle open. Convert to America/New_York for sessions with daylight saving.
- The example excludes incomplete rows. Check gaps before using adjacent bars. Join Gold and Silver on shared timestamps only.
- Index quotes are CFDs. Minute bars cannot resolve the order of intrabar fills. Use ticks or flag uncertain trades.
- Keep the archive private. No redistribution rights are granted here.
