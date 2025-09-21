# Finding crypto price APIs
_Exported on 9/21/2025 at 14:49:29 GMT+3:30 from Cursor (1.6.42)_

---

**User**

@Web Do you know of any publicly-accessible APIs to see different crypto prices at any given time?

---

**Cursor**

### Yes — here are solid, publicly accessible crypto price APIs

- **CoinGecko**: Free, no API key, wide coverage, simple endpoints; rate limits exist, attribution required for some uses. Best free default.
- **CoinMarketCap**: Large dataset and tooling; API key required, tighter free limits.
- **CoinCap**: Lightweight REST + WebSocket, easy for quick realtime; smaller coverage.
- **CoinAPI**: Enterprise-grade REST/WS, great uptime and docs; pricey for higher tiers.
- **CryptoAPIs (Market Data)**: Unified schema across sources; paid, broader scope/complexity.
- **Twelve Data**: Strong time-series/OHLCV, multi-asset (stocks/FX too); paid for serious use.

**Recommendations**
- **Hobby/MVP**: CoinGecko.
- **Tiny realtime demo**: CoinCap.
- **Production/SLA**: CoinAPI or CryptoAPIs.
- **Historical candles/time-series**: Twelve Data or CMC paid tiers.

Quick test:
```bash
curl -s 'https://api.coingecko.com/api/v3/simple/price?ids=bitcoin,ethereum&vs_currencies=usd'
```

- Pick CoinGecko for free/MVP, CoinCap for simple realtime, CoinAPI/CryptoAPIs for production SLAs, Twelve Data/CMC for rich historical time-series.

```shellscript
curl -s 'https://api.coingecko.com/api/v3/simple/price?ids=bitcoin,ethereum&vs_currencies=usd'
```

