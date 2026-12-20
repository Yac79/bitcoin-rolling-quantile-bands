# Changelog

All notable changes to Bitcoin Rolling Quantile Bands are documented in this file.

## 1.1.0 — 2026-12-20

- Added a Lightning Network support address (`albatross@cake.cash`) to Info (i) → Support me, with a lightning bolt icon and a dedicated copy button.
- Added Bitcoin (BTC) and Lightning Network labels, independent copy feedback and specific accessible labels for both copy buttons.
- Updated the Support note to mention checking both address and network before sending.
- Updated README Support section, release notes and SHA-256 checksum.

## 1.0.0 — 2026-12-18

- Initial public release as a single-file HTML dashboard.
- Rolling quantile model with 5th-percentile anchor, 50th-percentile fair value and empirical percentile bands.
- Live BTC price with fallback sources (Coinbase, Binance, CoinGecko); daily history from CoinMetrics; block height from mempool.space.
- Protocol strip with block height, epoch, subsidy, supply, issuance and estimated next halving.
- Invalidation monitor with three model-internal conditions and four status states.
- Experimental overlays: Power Law of Lows, Epoch top trend, pre-halving bottom window and post-halving top window.
- English default interface with Italian toggle; light and dark themes; responsive and keyboard-accessible layout.
- Info panel with model notes, statistical limits, data and privacy notes, invalidation rules and BTC support section.
- Repository documentation, screenshots, MIT license and SHA-256 checksum.
