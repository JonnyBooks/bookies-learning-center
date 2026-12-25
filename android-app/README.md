# The Bookies Offline Learning Center (Android)

Native Android APK containing a fully bundled local learning application. The WebView loads only `file:///android_asset/index.html`; JavaScript and DOM storage are enabled for interactive simulations and local progress. Network loads are blocked in WebView and the manifest intentionally declares no INTERNET permission.

## Build

Requires JDK 17, Android SDK platform 35 and Gradle 8.9.

```sh
cd android-app
gradle assembleDebug
```

APK: `app/build/outputs/apk/debug/app-debug.apk`

## Features
- Trading Floor: continuously evolving synthetic ES/NQ/MNQ/MGC market, chart/heatmap, simulated DOM and tape, GEX/options-flow analytics, CVD, indicators and simulated order execution
- 8 educational learning tracks with foundational lessons
- 10 interactive local simulators
- Original Gamma Exposure, Black–76 Delta Hedging and Gamma Regime concepts preserved and ported into the app
- Local lesson editor, completion tracking, JSON export/import
- No remote content, accounts, telemetry, live market data or live trading. The Trading Floor includes simulated market generation, order execution and options-flow analytics.

All models are illustrative and are not trading signals or representations of actual dealer positioning.
