CRYPTO IDX TIME MACHINE V1 — DEMO RESEARCH ONLY
Open index.html in a desktop browser. No installation or external services.
GitHub Pages: upload index.html to a new repository, enable Pages from the main branch / root. This does not modify any previous repository.
On phones, use the image upload control. Browser clipboard support varies.
Load synthetic demo to test functionality; this is simulated data, not actual Crypto IDX data.
CSV format: timestamp,open,high,low,close (ISO 8601 timestamps with zone, consecutive one-minute rows). 20 completed rows for indicators, 200+ for simulations and historical replay, at least 50 matching historical observations for simulation. Exclude final row by default. If verified all completed, uncheck exclusion.
Simulation: 10,000 bootstrap draws of historical horizon returns matching the latest rule regime. Draws are not independent new market information and do not imply live accuracy. Replay uses only data through entry, nonoverlapping horizons, no fees/payout/slippage. It is not out-of-sample validation.
Screenshot analysis: rough color-region detection, not OCR or reliable OHLC. It never generates a numerical forecast from pixels. No broker API, automatic trades, or verified live clock synchronization. Local journal is manual and stored in browser where supported; export to retain a copy.
This is a standalone implementation inspired by the requested workflow, not a port of the Day Trader Skill or modification of the old Fusion dashboard.
