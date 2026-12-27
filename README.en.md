# OmniTune · Private music library player

[简体中文](README.md) · English

A Flutter cross-platform music player built on Riverpod and go_router for your own authorized local and private-cloud music files. Connect sources, browse folders/albums, queue tracks and read metadata/lyrics. No bundled public catalog or audio rights.

## Features and platform boundaries

- WebDAV / OpenList, SFTP, FTP, Samba, Tianyi cloud drive and native local folders.
- Multi-directory scan, exclusions, folder/metadata album grouping; play queue, shuffle/repeat, playback cache and media controls.
- Manual/automatic metadata and lyric lookup, favorites and liked tracks.
- Light/dark themes, colors, typography and density; English/Chinese UI and saved-background display.
- Web does not support SFTP, FTP, Samba or native directory source. Tianyi direct access depends on service CORS; account/password and app authorization exist, but TV QR/SMS reading is unfinished. See project progress for actual verified platforms.

## First five minutes

1. Download the build for your platform from [Releases](https://github.com/NornsInteractive/OmniTune/releases). Check signature compatibility before replacing an installed version.
2. Settings → Add source. For a WebDAV server you control, use its actual URL (placeholder: `https://music.example.com/dav/`) and authorized account/password. Choose a small music directory. Never commit real credentials.
3. Scan, browse by folder or album and play an authorized track. Add tracks to the queue, pause, skip or shuffle. Optional artwork/lyric metadata requests contact configured external service(s).
4. On supported native platforms choose your local music directory instead. Web depends on browser-accessible protocols, CORS, authentication and media decoding.
5. Use only your authorized cloud-drive account and supported authentication flow; do not expect the unfinished TV QR/SMS paths or access to commercial music catalogs.

## Downloads and Linux

[GitHub Releases](https://github.com/NornsInteractive/OmniTune/releases) lists Android signed APK/AAB and Linux x86_64 tarball. Linux builds target Debian 12/glibc 2.36+ with GTK3, libsecret, libjsoncpp and libmpv. For Debian 12 / Ubuntu 24.04:

```bash
sudo apt install libgtk-3-0 libsecret-1-0 libjsoncpp25 libmpv2 gnome-keyring
tar -xzf OmniTune-*-linux-x86_64.tar.gz
cd OmniTune-*-linux-x86_64
./music
```

Keep included `lib/` and `data/`; the desktop Secret Service keyring must be available and unlocked. Current Android upload signing differs from old release 1.0.254. Preserve installed user data; rebuild using the matching original signature to upgrade rather than uninstall.

## Source development

```bash
git clone https://github.com/NornsInteractive/OmniTune.git
cd OmniTune
flutter pub get
./scripts/generate_l10n.sh
dart run build_runner build --delete-conflicting-outputs
flutter test
dart analyze
./scripts/build_apk.sh
```

Use the Flutter/Dart versions specified by the project. The APK script increments version and generates APK/AAB. Keep the upload signing file from first build; future signing must match. These are existing commands, not a fresh verified release.

## Troubleshooting

- Connection rejected: check protocol, address, authorization, TLS/network and CORS on Web.
- Empty library: verify read permissions, directory paths, exclusions and supported formats.
- Playback interruption: use a smaller source directory; inspect network, platform decode support and cache.
- Linux credential/launch errors: unlock keyring and retain packages, `lib/` and `data/`.

## Documentation and license

- [PolyForm Noncommercial License 1.0.0](LICENSE): source-available, noncommercial; not an OSI open-source license or automatic commercial-use permission.
- [Privacy Policy](PRIVACY.md): bilingual policy and permissions.
- [App Store Listing Kit](docs/APP_STORE_LISTING.md): metadata and submission details.
- [Development rules](AGENTS.md), [architecture](docs/DEVELOPMENT.md), [progress](docs/PROJECT_PROGRESS.md), [Web deployment](docs/WEB_DEPLOYMENT.md), [changelog](CHANGELOG.md).
