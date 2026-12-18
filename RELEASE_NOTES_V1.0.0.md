# Bitcoin Rolling Quantile Bands V1.0.0

**Release date:** 2026-12-18

Initial public release of Bitcoin Rolling Quantile Bands: a local-first Bitcoin valuation dashboard in a single HTML file.

## Download

Download the release asset:

```text
bitcoin_rolling_quantile_bands.html
```

Open it directly in Microsoft Edge, Google Chrome, Brave or another Chromium-based browser. No installation, account or server is required.

## SHA-256

```text
a156c4abd5e121603f45a5318ffe6f7843643165d678c998e922bf0b5b7f8f43
```

Verify on Windows PowerShell:

```powershell
(Get-FileHash .\bitcoin_rolling_quantile_bands.html -Algorithm SHA256).Hash
```

Verify on Linux or macOS:

```bash
sha256sum bitcoin_rolling_quantile_bands.html
```

## Highlights

- Single-file rolling quantile dashboard (5th-percentile anchor, 50th-percentile fair value, empirical percentile bands).
- Live BTC price with Coinbase, Binance and CoinGecko fallback; daily CoinMetrics history; mempool.space block height.
- Invalidation monitor with three conditions and four statuses.
- Experimental overlays: Power Law of Lows, Epoch top trend, pre-halving bottom window and post-halving top window.
- English default interface with Italian toggle; light and dark themes; responsive and keyboard-accessible layout.
- Info panel with model notes, statistical limits, data and privacy notes, invalidation rules and BTC support section.

## Notes

- English is the default language; Italian is available from the IT / EN switch in the header.
- Internet access is required for fresh history, live price and block height; a bundled reference snapshot is used as fallback.
- This is an informational and research tool, not financial advice.
- License: MIT. See LICENSE and NOTICE in the repository.

## Support

Optional BTC support:

```text
bc1qegh76fj6e7jew4vuvt2ga0ugmu3yzqmtxjuxnk
```

Voluntary donations only. Donations do not purchase goods, services, support or a license.
