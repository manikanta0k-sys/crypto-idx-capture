# TriSignal — Demo Lab v1.0

A static, private, screenshot-based educational dashboard. No paid API, backend, account login, order placement or network data feed. English UI, responsive layout. This is a rule-based image-analysis prototype, not a trained AI model or a validated predictor.

## Publish on GitHub Pages
1. Extract the ZIP. Create a GitHub repository (public for standard free GitHub Pages).
2. Upload `index.html`, `style.css`, `engine.js`, `app.js`, `.nojekyll`, and optionally this README and `test-engine.js` directly to the repository root. Do not upload only the ZIP.
3. Open Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/ (root)` → Save.
4. Open the URL GitHub displays after deployment. No build command is necessary. On a computer, the extracted `index.html` can also be opened in a browser where local file access is allowed.

## Use
- Set Binomo chart to 1 minute and enable SMA (25, close, 0, simple), VIDYA (10, close, 0), MACD (12, 26, 9).
- Show at least 45 visible candles (44 completed plus the rightmost, excluded as potentially running); preferably show 60–100 candles if they remain readable. Use solid red and green candles on a dark chart. A blue/red option is provided.
- Confirm the 1-minute timeframe once per session. Copy the screenshot and paste with Ctrl+V / Cmd+V. The analyzer runs automatically. On iPhone or browsers that do not expose an image paste event, tap the screenshot area and select an image.
- Capture time is initialized to image receipt time, not OCR-extracted from the screenshot. Correct it if necessary; do not reuse old screenshots. The next candle begins at the minute boundary after capture. The result becomes stale at that boundary; upload a fresh screenshot for the following signal.
- If automatic chart area misses candles, click Select chart area and drag over the entire main price chart (include the rightmost candle, exclude the MACD panel, labels, and buttons). Check the green detection boxes and yellow excluded candle. Reset area restores the automatic crop.
- The engine estimates closes from colored pixel geometry. SMA, EMA-based MACD and VIDYA (assumed CMO period 10, standard adaptive formula) are recalculated from estimated relative prices; initialization, chart scale, colors and platform-specific indicator implementation can differ from actual indicator values. The engine does not read original plotted indicator lines or original OHLC data.
- The score uses weighted directional indicator evidence, not actual probability or confidence calibration. 1–5 minute rows are decaying extrapolations, not separately trained forecasts. The score is withheld on invalid/stale/unreadable input, with WAIT on conflict or weak/volatile evidence. There is no guarantee of a profitable outcome.
- Save the demo signal before its next candle starts. Manually record WIN/LOSS/TIE after the one-minute candle closes. Journal is stored in browser localStorage when available; CSV export is available. No automatic result retrieval.

## Tests and limitations
`node test-engine.js` runs synthetic rising/falling candle and empty-data tests. The supplied indicator-settings-only image was also checked: no candlesticks detected. Chromium UI was tested by loading the HTML, CSS and JS inline (the test environment blocks navigation to local files and localhost); simulated clipboard paste, mobile-width layout, signal, journal, expiry and invalid-image rejection passed. Browser storage was stubbed for the inline test; actual persistent storage, GitHub deployment, iOS paste, actual Binomo chart extraction and accuracy have not yet been verified. The supplied image does not show a price chart; actual chart screenshots are required for further testing and tuning. This software is for demo learning only.
