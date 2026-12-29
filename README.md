# Mochy Smart Mix Debug + Deep Mix Pack

Direct download builds for `arm64-v8a` Android devices:

- **[Mochy-SmartMix-arm64-foss-debug.apk](https://github.com/bhavesh2475b-jpg/mochy-smartmix-builds/raw/main/Mochy-SmartMix-arm64-foss-debug.apk)** (86.2 MB)
  - SHA-256: `b7a269360cbda73aee9193478806816f06a711a3c63e15829986c356d107876a`
- **[deepmix-debug.mochypck](https://github.com/bhavesh2475b-jpg/mochy-smartmix-builds/raw/main/deepmix-debug.mochypck)** (21.6 MB)
  - SHA-256: `034d8a3d88a89a0957c4ec44d11a335c6895f6b846d57ae848bbc15b84042f36`
- **[mochy-spotify-mix-smart-reorder.patch](https://github.com/bhavesh2475b-jpg/mochy-smartmix-builds/raw/main/mochy-spotify-mix-smart-reorder.patch)** (101 KB, Mochy-Music diff)
- **[mochy-deepmix-perf.patch](https://github.com/bhavesh2475b-jpg/mochy-smartmix-builds/raw/main/mochy-deepmix-perf.patch)** (5.5 KB, mochy-deepmix diff)

Both the APK and the inner APK of `deepmix-debug.mochypck` are signed with the same debug certificate SHA-256:
`915f86e33f0a93aa16953da14679dbee50b66d6b1ef0b2fe78da4c6ef33cf13c`

## Latest Fixes (Playlist Analysis Speed & Reliability)
- **Fast 60s playlist scan (`analyzeForPlaylist`)**: stops decoding full 4–10 min songs during Smart Mix batch scans, with tight timeouts (`35s` built-in / `80s` pack) and non-destructive disk caching (full-track Transition Editor scans are never overwritten).
- **Parallel batch workers**: 3 concurrent workers for Mochy's built-in engine and 2 for Deep Mix (downloading/decoding overlaps with ONNX inference).
- **Safe engine switching & error visibility**: waits for `crossmixEngineKey` after selecting an engine, shows active track title, failure counts + error reasons, and a **Retry Remaining** button.
- **Deep Mix ONNX optimizations**: multi-threaded ONNX Runtime (up to 4 threads) and cached `OrtSession`s across consecutive songs with automatic 20s idle eviction.

## Credits & License
- Built on top of [Mochy Music](https://github.com/realidkroo/Mochy-Music) by realidkroo (GPL-3.0).
- Deep Mix pack built from [realidkroo/mochy-deepmix](https://github.com/realidkroo/mochy-deepmix) v1.0.0 (GPL-3.0); models: Beat This! (CPJKU, MIT), Open-Unmix UMX-HQ (MIT), ONNX Runtime (Microsoft, MIT).
- AI usage: Gemini (Antigravity coding agent).
