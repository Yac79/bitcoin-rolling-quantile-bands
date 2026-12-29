# Bitcoin Rolling Quantile Bands

**Bitcoin Rolling Quantile Bands V1.2.0** — a local-first Bitcoin valuation dashboard in a single HTML file.

![Bitcoin Rolling Quantile Bands dashboard — dark theme](docs/hero-dark.png)

Bitcoin Rolling Quantile Bands is a self-contained browser dashboard built around a rolling quantile model with a power-law form. It shows a 5th-percentile anchor, a 50th-percentile fair value, empirical percentile bands, a live BTC price, protocol metrics and a model-internal invalidation monitor. It runs entirely in the browser and does not require an account, an installer, a server or a build step.

## Download

The latest release is available from the GitHub Releases page:

**https://github.com/Yac79/bitcoin-rolling-quantile-bands/releases/latest**

Download `bitcoin_rolling_quantile_bands.html` and open it directly in Microsoft Edge, Google Chrome, Brave or another Chromium-based browser.

- English is the default language; an Italian toggle is available in the header.
- Internet access is required for daily history, live price and block height. A bundled reference snapshot is used as fallback where applicable.
- Preferences and cache stay in the browser (`localStorage`).

### SHA-256

`bitcoin_rolling_quantile_bands.html` — V1.2.0:

```text
99afabfa9aff18129db696072ca3de2cbb3863ca8a0db2cb4bf54a5e364b8f2a
```

Verify the downloaded file on Windows PowerShell:

```powershell
(Get-FileHash .\bitcoin_rolling_quantile_bands.html -Algorithm SHA256).Hash
```

On Linux or macOS:

```bash
sha256sum bitcoin_rolling_quantile_bands.html
```

The release asset and the HTML file in this repository are the same file and share the SHA-256 above. The same checksum is included in `SHA256SUMS.txt` and in the V1.2.0 release notes.

## Screenshots

### Light theme

![Bitcoin Rolling Quantile Bands dashboard — light theme](docs/hero-light.png)

### Pre-halving bottom window and post-halving top window

![Bitcoin Rolling Quantile Bands chart with bottom and top cycle windows enabled](docs/cycle-windows.png)

## Features

- **Rolling quantile model**: 5th-percentile anchor regression with a power-law form in protocol time (block height), expanding window over daily closes.
- **Fair value**: 50th-percentile line and five empirical percentile bands (0.1–15, 15–50, 50–75, 75–95, 95–99.9).
- **Live BTC price**: USD price with 24-hour change and automatic fallback across Coinbase, Binance and CoinGecko. The chart's live-price marker shows the extended price with two decimals instead of a compact `$xxK` label.
- **Protocol strip**: block height, epoch and subsidy, issued supply, annual issuance and estimated next halving date.
- **Invalidation monitor**: three model-internal conditions — consecutive closes below the 0.1% line, cycle lows versus the PL floor, and 90-close tail breadth — aggregated into four states: normal, under watch, stress confirmed, invalidation confirmed. A persistent banner and the Info panel show the three condition chips and the legend.
- **Experimental overlays**:
  - Power Law of Lows (last 5 cycle lows or 9 half-epoch lows);
  - Epoch top trend;
  - pre-halving bottom window (bands 560–480 days before past halvings and the next two halvings);
  - post-halving top window (bands 480–560 days after past halvings and the next estimated halving).
  - Both cycle-window overlays always include one cycle ahead of price.
- **Bilingual interface**: English by default, Italian toggle.
- **Light and dark themes**, responsive layout down to 320 px, keyboard-accessible chart and dialog.
- **Single-file distribution**: no framework, no build step, no external runtime dependencies beyond public data endpoints.

## Data & privacy

- **History**: CoinMetrics community API (`PriceUSD` and `BlkCnt`, daily).
- **Live price**: Coinbase (USD) with Binance (USDT) and CoinGecko (USD) fallbacks.
- **Block height**: mempool.space.
- **No backend, accounts, analytics or tracking**: the dashboard runs in the browser and requests public data endpoints directly. Preferences and cache are stored locally in `localStorage`.
- The reference snapshot of 24 November 2026 is used as fallback when fresh data is unavailable.
- Public third-party endpoints are outside the control of this project; availability and latency may vary. If a live source is blocked or unavailable, the dashboard tries the next configured source.

## Browser support

Verified on V1.2.0:

- Microsoft Edge 159 (Windows) — desktop rendering at 1440 px and responsive layout at 320 px;
- Chromium-based browsers are recommended.

Firefox and Safari were not explicitly tested. Other modern browsers with Canvas, `fetch` and `localStorage` support may work but are not claimed as verified.

## Usage

- Open the HTML file in a browser; no installation or local server is required.
- Use the **IT / EN** control in the header to switch language; English is the default.
- Use the theme button to switch between light and dark.
- Drag or use the mouse wheel / pinch to pan and zoom the chart; double-click for quick zoom.
- With the chart focused, use the arrow keys to pan, `+` / `-` to zoom, and `F` or `0` to fit.
- Click a band chip to show or hide that percentile band.
- Open the **Info (i)** panel for the full model description, fit notes, data and privacy notes, overlay explanations, invalidation rules, statistical limits and the Support section. The panel header shows the current application version.

## Limitations

- Internet access is required for fresh history, live price and block height; the bundled snapshot is only a fallback.
- The model sample covers about four complete cycles and roughly 6,000 daily closes. Extreme tails (0.1% and 99.9%) rest on few episodes, and quantile calibration parameters are recalibrated in-sample on every refit. Bands describe the historical distribution, not out-of-sample validated probabilities.
- The PL floor, Epoch top trend and bottom/top cycle windows are experimental visual overlays. The invalidation monitor uses its own documented rules and the pre-halving bottom window, post-halving top window and Epoch top trend are not invalidation conditions.
- Halving dates, cycle-top dates and cycle-bottom windows are estimates; the 2026 cycle low is provisional.
- Some browser extensions or privacy filters block third-party API domains (for example Coinbase); the dashboard falls back to the next live source, and the browser console may show blocked network requests.
- This is an informational and research tool, not financial advice. It is not a price target and does not guarantee that price will return inside the bands.

## License

Bitcoin Rolling Quantile Bands is released under the **MIT License**. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

No third-party source code or libraries are bundled in the distributed HTML file. At runtime the dashboard fetches public data from third-party services, which remain subject to their own terms and policies. This is an independent project and is not affiliated with or endorsed by any third-party model author or data provider.

## Support

Optional BTC support:

```text
bc1qegh76fj6e7jew4vuvt2ga0ugmu3yzqmtxjuxnk
```

Optional Lightning Network support (Lightning Address):

```text
albatross@cake.cash
```

Voluntary donations only. Donations do not purchase goods, services, support or a license. GitHub renders a copy button on each code block above; in the application, **Info (i) → Support me** includes a copy button for each address (Bitcoin and Lightning Network).

## Repository

Source code, release notes and changelog: **https://github.com/Yac79/bitcoin-rolling-quantile-bands**
