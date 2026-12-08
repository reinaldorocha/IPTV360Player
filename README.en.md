[Português (Brasil)](README.md)

# IPTV360Player

**IPTV360Player is an IPTV application developed for Xbox 360.** It lets users connect their own Xtream Codes account or M3U playlist to browse and play live TV, movies, and series. The application does not provide channels or media.

The public repository currently distributes application binaries. The source code is planned for a future publication.

## Screenshots

The screenshots below show the current IPTV360Player interface in dark theme. Catalog entries and titles are fictional and were supplied by a local demo server; no provider account or credentials appear in the images.

| Home | Settings | IPTV account |
| --- | --- | --- |
| ![Home screen](screenshots/xbox360/home.png) | ![Settings](screenshots/xbox360/settings.png) | ![IPTV account setup](screenshots/xbox360/account-setup.png) |

| TV categories | TV channels and guide | Search |
| --- | --- | --- |
| ![TV categories](screenshots/xbox360/tv-categories.png) | ![Channel list and programme guide](screenshots/xbox360/tv-guide.png) | ![Search](screenshots/xbox360/search.png) |

| Movie categories | Movie catalogue | Movie details |
| --- | --- | --- |
| ![Movie categories](screenshots/xbox360/movie-categories.png) | ![Movie catalogue](screenshots/xbox360/movie-list.png) | ![Movie details](screenshots/xbox360/movie-details.png) |

| Series categories | Series, seasons, and episodes | Favorites |
| --- | --- | --- |
| ![Series categories](screenshots/xbox360/series-categories.png) | ![Series details with seasons and episodes](screenshots/xbox360/series-details.png) | ![Favorites screen](screenshots/xbox360/favorites.png) |

[Português (Brasil)](README.pt-BR.md)

## Features

- Connect with a user-provided Xtream Codes account or M3U playlist.
- Keep multiple local profiles and choose which account to use.
- Browse live TV, movies, and series by category.
- Show poster artwork and available provider metadata, including backdrops, summaries, cast, seasons, and episodes.
- Display a live programme guide when the provider supplies compatible EPG data.
- Save favorites and search within the selected category.
- Use parental controls, light or dark theme, accent color, and layout preferences.
- Play supported streams through FFmpeg. Compatibility depends on the provider, network, media format, and Xbox 360 hardware.
- Verify signed application updates before installing them.

Provider metadata is optional and varies. If artwork, descriptions, cast, episode data, or EPG are missing, the application cannot invent them. M3U playlists usually expose less structured metadata than Xtream.

## Languages

The interface includes English, Brazilian Portuguese, and Spanish. Arabic is partially translated; strings without an Arabic translation fall back to English.

## Download and installation

1. Visit [Releases](https://github.com/reinaldorocha/IPTV360Player/releases) and download the Xbox 360 package.
2. Extract the package to writable Xbox storage.
3. In Aurora, launch `default.xex` and keep the launcher, application XEX, and package files together.
4. In **Settings → Account**, add an Xtream account or M3U playlist, then select it to connect.
5. Follow the release notes for the package-specific installation details.

The release assets may include the application XEX, launcher, Aurora cover art, and SHA-256 checksums.

## How it works

1. The account screen saves the playlist type and connection details in a local profile.
2. Xtream mode authenticates with the provider API and loads live, movie, and series catalogs as the user navigates. M3U mode reads the supplied playlist and its entries.
3. The application loads artwork, available metadata, and guide information from the provider when those endpoints are supported.
4. For playback, it builds the selected stream URL and uses FFmpeg to demultiplex and decode supported media. The Xbox rendering and audio paths present the output.
5. The Xbox launcher checks signed update metadata. The application verifies the signature and package digest before accepting an update.

**Credential storage:** saved provider credentials on Xbox 360 are stored locally without encryption. A provider using plain HTTP does not encrypt credentials or stream traffic. Use only provider addresses and networks you trust. IPTV360Player does not proxy or supply IPTV service.

## Development foundation

The project was adapted from [Tube360](https://github.com/revive360/tube360), an independent Xbox 360 media-player project. IPTV360Player replaces its product navigation and catalog flow with IPTV account, playlist, and provider features.

The development code uses C++20 and CMake. The Xbox 360 build relies on community toolchain components:

- [XSDK](https://github.com/xenosworks/xsdk) — Xbox 360 homebrew SDK and PowerPC toolchain.
- [vulkan4xenon](https://github.com/xenosworks/vulkan4xenon) — Vulkan implementation for Xenon.
- [SDL-xenon](https://github.com/xenosworks/SDL-xenon) — SDL port for Xbox 360.
- [FFmpeg](https://ffmpeg.org/) — media demuxing and decoding.
- [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) and [curl](https://curl.se/) — HTTP/TLS transport components.

The project also uses third-party libraries, fonts, and icons. Their licenses and notices must accompany the corresponding distribution. The public repository does not currently include application source code.

## Limitations

- Provider behavior differs; requests may be rejected or throttled, and metadata may be absent.
- EPG and artwork require provider data and network access.
- M3U playlists may not contain structured category, season, or episode metadata.
- Playback depends on stream compatibility and Xbox 360 hardware limits.
- Application source is not yet included in this repository.

## Links

- [Releases and downloads](https://github.com/reinaldorocha/IPTV360Player/releases)
- [Issues](https://github.com/reinaldorocha/IPTV360Player/issues)
- [Project description](https://github.com/reinaldorocha/IPTV360Player)
