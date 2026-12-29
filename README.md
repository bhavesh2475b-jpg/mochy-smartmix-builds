# Mochy Smart Mix Debug + Deep Mix Pack

Direct download builds for `arm64-v8a` Android devices:

- **[Mochy-SmartMix-arm64-foss-debug.apk](https://github.com/bhavesh2475b-jpg/mochy-smartmix-builds/raw/main/Mochy-SmartMix-arm64-foss-debug.apk)** (92 MB)
  - SHA-256: `cef0c4657fcbd9f76a93d0c9a1156043917191f269fcbf9812ed6e2978c9dd85`
- **[deepmix-debug.mochypck](https://github.com/bhavesh2475b-jpg/mochy-smartmix-builds/raw/main/deepmix-debug.mochypck)** (22 MB)
  - SHA-256: `19d03a259538fe17f32207686021511f3a7b1b20167ed16c117fd4fce4c918ef`
- **[mochy-spotify-mix-smart-reorder.patch](https://github.com/bhavesh2475b-jpg/mochy-smartmix-builds/raw/main/mochy-spotify-mix-smart-reorder.patch)** (82 KB, source diff)

Both the APK and the inner APK of `deepmix-debug.mochypck` are signed with the same debug certificate SHA-256:
`915f86e33f0a93aa16953da14679dbee50b66d6b1ef0b2fe78da4c6ef33cf13c`

## How to Use
1. Install `Mochy-SmartMix-arm64-foss-debug.apk`.
2. Open Mochy → **Settings → Module manager → Add modules → Add from a file** → select `deepmix-debug.mochypck` → enable it.
3. Open a playlist → menu → **Mix It** → tap the sparkles **Smart Mix & Reorder** button.
4. Pick **Deep Mix** (or Mochy's built-in Crossmix engine), run **Analyze Remaining**, pick a reorder mode, and tap **Apply Smart Reorder**.

## Changes Included
- Standard DJ Camelot wheel codes (`1A`–`12B`) and short key names exposed from `Harmony` (`KeyFinder.kt`).
- Lightweight `TrackMixMeta` reader in `CrossmixAnalysisRepository` (BPM, key, energy, danceability, scoped to active engine).
- `MixItSmartReorder` with pair compatibility scoring (BPM + half/double-time + Camelot + energy), 5 reorder modes (`Smart Flow`, `Tempo Up`, `Tempo Down`, `Harmonic Wheel`, `Energy Arc`), optional first-track lock, and auto-built Crossmix transitions.
- `MixItSmartMixSheet` UI, BPM/Camelot badges on Mix It track rows, and color-coded compatibility pills on connector rows.

## Credits & License
- Built on top of [Mochy Music](https://github.com/realidkroo/Mochy-Music) by realidkroo (GPL-3.0).
- Deep Mix pack built from [realidkroo/mochy-deepmix](https://github.com/realidkroo/mochy-deepmix) v1.0.0 (GPL-3.0); models: Beat This! (CPJKU, MIT), Open-Unmix UMX-HQ (MIT), ONNX Runtime (Microsoft, MIT).
- AI usage: Gemini (Antigravity coding agent).
