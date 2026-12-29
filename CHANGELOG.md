# Changelog

All notable changes to Bitcoin Rolling Quantile Bands are documented in this file.

## 1.2.0 — 2026-12-29

- The live "today" price marker on the chart now shows the extended price with two decimals (for example `$48,558.60`) instead of the compact rounded `$xxK` label.
- Added an application version badge (`Version 1.2.0` / `Versione 1.2.0`) in the Info (i) panel header.
- Updated README, release notes and SHA-256 checksum.

## 1.1.1 — 2026-12-25

- Added a note in Info (i) → invalidation monitor clarifying the difference between the consecutive-close condition below the 0.1% line and the rolling 90-close tail condition.
- Clarified that the 0/3, 1/3, 2/3, 3/3 aggregation counts confirmed conditions only, so a price recovery resets consecutive closes but not older closes still inside the 90-close window.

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
