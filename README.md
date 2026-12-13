# RONINUSDT 1-Minute Historical Kline Dataset

An institutional-grade, open-source archive of cleaned, standardized, and validated **1-minute intraday historical kline data** for **RONINUSDT** (Binance Spot).

---

## 📊 Dataset Specifications
- **Symbol:** `RONINUSDT`
- **Market:** Binance Spot
- **Timeframe:** 1 Minute (`1m`)
- **Total Months:** `35` months
- **Total Candles:** `1,499,670` 1-minute candles
- **Historical Range:** `2024-02-05 13:30:00` to `2026-12-12 23:59:00` (UTC)
- **Schema:** `timestamp, datetime_utc, open, high, low, close, volume, quote_volume, trade_count, taker_buy_volume, taker_buy_quote_volume`

---

## 🏛️ Directory Hierarchy
```text
RONINUSDT-Historical-Data/
├── README.md
└── 1m/
    └── <YYYY>/
        └── <MM>/
            └── RONINUSDT_1m_<YYYY-MM>.csv
```

---

## ⚡ 1-Line Pandas Stream Loader
Load any month directly from GitHub's raw CDN without cloning the repository:

```python
import pandas as pd

url = "https://raw.githubusercontent.com/parshant231234-eng/RONINUSDT-Historical-Data/main/1m/2026/12/RONINUSDT_1m_2026-12.csv"
df = pd.read_csv(url)
print(df.head())
```
