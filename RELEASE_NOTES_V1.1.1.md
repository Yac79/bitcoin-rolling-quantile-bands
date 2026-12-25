# Bitcoin Rolling Quantile Bands V1.1.1

**Release date:** 2026-12-25

Patch release clarifying how the invalidation monitor counts its conditions.

## Download

Download the release asset:

```text
bitcoin_rolling_quantile_bands.html
```

Open it directly in Microsoft Edge, Google Chrome, Brave or another Chromium-based browser. No installation, account or server is required.

## SHA-256

```text
4cff931b3475e956e56c229d6fbf1c666f83917fcb389e599fc61271036eb495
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

- Added a note in **Info (i) → invalidation monitor** clarifying that consecutive closes below the 0.1% line and the rolling 90-close tail measure different things.
- Clarified that a price recovery returns the consecutive-close condition to OK, while closes still inside the 90-close window keep the 90-close tail condition confirmed until the count drops below 3/90.
- Clarified that the 0/3, 1/3, 2/3, 3/3 aggregation counts confirmed conditions only.
- No changes to the model, data sources, invalidation thresholds or Support section.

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

Optional Lightning Network support (Lightning Address):

```text
albatross@cake.cash
```

Voluntary donations only. Donations do not purchase goods, services, support or a license.
