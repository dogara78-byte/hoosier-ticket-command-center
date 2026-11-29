# Patch 37B — Live/Snapshot Cache Parity Fix

This is a targeted patch against the current repository build (v3.2.1). It preserves the current three-screen v3.2.x application and its cost-allocation guard.

## Why this patch exists

The current `app.js` already contains `hasExplicitNegativeCostAllocation()`, which prevents a purchase from being counted twice when the workbook row has both a negative `TotalAmount` and fully allocated negative member columns. The current `index.html`, however, still requests `app.js?v=3.2.0` (and other assets at v3.2.0) while the app itself identifies as v3.2.1. This leaves the resource URL unchanged after replacing `app.js`, allowing a browser/CDN cache to keep serving the previous script.

This patch increments the app to v3.2.2 and updates the version query string on assets/scripts in `index.html` to v3.2.2. The code also retains the existing double-allocation guard.

## Upload

Replace only:
- `index.html`
- `app.js`

Do not replace or overwrite:
- `config.js`
- `data/public-ledger.json`
- `graph-client.js`
- `github-client.js`
- the workbook or any workbook rows

## Test

Open manager mode with a fresh URL:

`https://dogara78-byte.github.io/hoosier-ticket-command-center/?manager=1&v=372b`

The top-right version should read `v3.2.2`. Connect OneDrive and refresh the workbook. For the current ledger rows, Joel and Kyle should both calculate to `$758.70`, matching the published snapshot. Do not re-enter transactions.

## Verification performed

- `node --check app.js` passed.
- `index.html` now requests `app.js?v=3.2.2` and the other versioned app assets at v3.2.2.
- The 2026 calculation was run against the published JSON rows and against the same rows converted to the Graph `values: [[...]]` shape. Both returned identical balances: Dennis `$2,698.20`, Joel `$758.70`, Kyle `$758.70`.
- Running the same calculation with the old double-allocation behavior returned Joel/Kyle `$540.40`, exactly the reported post-connect result.
