<p align="center"><img src="assets/images/icon.png" width="112" alt="Terz"></p>

<h1 align="center">Terz for iOS</h1>

<p align="center">
  <strong>Created by Onyz Studio · Website: <a href="https://terz-music.vercel.app">terz-music.vercel.app</a></strong><br>
  Free music streaming and downloads for iPhone &amp; iPad.<br>
  Built from the open-source OpenSpot app (MIT) — rebranded, modified and maintained as Terz for iOS.
</p>

---

## What is Terz for iOS?

Terz for iOS streams high-quality music (JioSaavn catalogue + YouTube audio fallback), with offline downloads, playlists, Spotify playlist import, lyrics, home-screen widgets-free clean UI, light/dark themes and 10 languages.

## Install (unsigned IPA)

The IPA is distributed **unsigned** (Apple does not allow app stores like ours on iOS). Sideload it with one of these free tools:

### SideStore (recommended)

1. Install [SideStore](https://sidestore.io/) and complete the one-time computer pairing.
2. Add our source URL and install **Terz** directly:
   `https://raw.githubusercontent.com/MeerTech0/Terz-iOS/main/apps.json`

### AltStore / Sideloadly (any computer)

1. Install [AltStore](https://altstore.io/) or [Sideloadly](https://sideloadly.io/).
2. Download `Terz-iOS.ipa` from [Releases](https://github.com/MeerTech0/Terz-iOS/releases/latest).
3. Sideload it with your Apple ID (free Apple IDs need a refresh every 7 days; SideStore automates this).

## Build it yourself

Push to `main` or run the **“Build Terz iOS Production IPA (unsigned)”** workflow — GitHub Actions builds the IPA on a macOS runner and uploads the `Terz-iOS-IPA` artifact.

```bash
npm install
npx expo prebuild --platform ios --clean
cd ios && pod install && cd ..
# unsigned release archive — see .github/workflows/build-ios.yml
```

## Configuration

Runtime config lives in [`config/`](config/) (served raw from `main`):

- `update-mobile.json` — in-app update feed (version gate + changelog)
- `ytmusicextraapi.json` — extra Invidious instances for the YouTube audio provider
- `apistatus.json` — provider kill-switch
- `spotify-playlist-token.json` — token used for public Spotify playlist import

## Credits &amp; License

- **Terz for iOS** — created by **Onyz Studio**. Brand, icons, config and modifications by Onyz Team.
- Based on **[OpenSpot](https://github.com/BlackHatDevX/openspot-music-app)** by **BlackHatDevX**, used under the **MIT License** — see [LICENSE](LICENSE).
- Android Terz (music player) lives at [MeerTech0/Terz](https://github.com/MeerTech0/Terz) and is **not** part of this repository.
