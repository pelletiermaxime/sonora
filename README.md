<div align="center">

<img src="./.github/readme-icon.svg" alt="" width="60" height="60">

<h1>Sonora — Max's metal discovery fork</h1>

<p align="center">
  <a href="./CHANGELOG.md">Fork changelog</a>
  ·
  <a href="https://github.com/sonorahq/sonora">Original Sonora</a>
  ·
  <a href="https://sonorahq.org/docs">Upstream docs</a>
  ·
  <a href="https://github.com/pelletiermaxime/sonora/releases">Fork releases</a>
  ·
  <a href="https://sonorahq.org/faq">FAQ</a>
</p>

[![Build](https://img.shields.io/github/actions/workflow/status/pelletiermaxime/sonora/ci.yml?style=flat-square&label=build)](https://github.com/pelletiermaxime/sonora/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/pelletiermaxime/sonora?style=flat-square&label=license)](./COPYING)

### A native, familiar music streaming client

Stream from your favorite services and play local files — all in one **native** app.
</div>

## About this fork

This is [Max's personal fork](https://github.com/pelletiermaxime/sonora) of
[Sonora by sonorahq](https://github.com/sonorahq/sonora). Sonora's contributors created the
native player, streaming integrations, and design system that this fork builds on. The
additional features focus on discovering metal and using my Last.fm history; they may stay
specific to this fork rather than being proposed upstream.

Compared with upstream, this fork adds:

- **Metal release discovery:** browse a week of Metal Archives releases, with full-length,
  all-release, familiar-band, and New to you filters. Data loads automatically and is cached
  for 24 hours. New to you checks bands with at most five personal plays and at least 25,000
  Last.fm listeners.
- **Artist discographies:** load Metal Archives data on demand, separate main albums from
  singles and EPs, see prominent review averages, and open album and review pages in the
  built-in browser. Matching provider covers and hover play controls keep playback in Sonora.
- **Listening charts:** browse and search your all-time top Last.fm artists and albums in
  Discover's Your listening tab, with prominent play counts and the last update time.
  Open artist and album pages through matching links in your active music provider.
  Opening the tab reads your shared cache without making additional requests.
- **Personal listening stats:** show artist plays and genre in the artist header, plus personal
  album plays from a shared Last.fm library imported once. Daily refreshes fetch recent scrobbles
  and update totals only for the albums you listened to, catching up after time away. Generic
  title matching handles punctuation, subtitles, and small spelling differences while leaving
  ambiguous matches unavailable. Edits to older scrobbles are reflected when that album is
  played again; daily sync does not reread the full historical chart.
- **Metal genre and similar-band browsing:** explore [empath](https://www.furia.com/em/index.html)
  genre rankings in Discover and related bands on artist pages, with source snapshot dates.
- **Upcoming releases:** fetch exact dates for recent releases in the background and show
  upcoming dates instead of offering playback for unreleased albums.

Metal Archives requests are spaced two seconds apart and limited to 100 per day. A temporary
native browser handles verification or band selection when necessary; the site may still
refuse a request. Successful results are cached for 24 hours, and a failed refresh retains them.
The fork does not provide an official Metal Archives API.

Connect Last.fm in **Settings → Scrobbling** using your Last.fm API account to use personal
listening history. Playback still uses your selected streaming provider and its access rules.
The app, executable, configuration paths, and package identifiers currently retain the upstream
`Sonora` / `sonora` names, so this fork shares settings with an upstream installation.

The screenshots below show the upstream player; they are not screenshots of the added metal features.

<div align="center">
    <table>
      <tr>
        <td colspan="2">
          <img width="1660" height="1030" alt="Fullscreen lyrics of The Emptiness Machine" src="./.github/screenshots/now-playing.png" />
        </td>
      </tr>
      <tr>
        <td width="50%">
          <img width="1660" height="1030" alt="The Eternal Blue album with the queue open" src="./.github/screenshots/album.png" />
        </td>
        <td width="50%">
          <img width="1660" height="1030" alt="The Kinokoteikoku artist page with romanized lyrics" src="./.github/screenshots/artist.png" />
        </td>
      </tr>
    </table>
</div>
<div align="center">
    <sub>
      Adaptive themes are optional. Everything is (or will be) customizable.
    </sub>
</div>

> [!IMPORTANT]
> **Sonora is not a piracy tool.**
>
> Sonora is not a platform for obtaining or sharing copyrighted material. We will not implement any functions that can be used to export decrypted streams, DRM licenses, content keys, or to convert protected streams into media files.
>
> Sonora is not designed to circumvent subscriptions or other restrictions put in place by music streaming platforms. If the service demands that you have a valid subscription in order to play back their tracks, so will Sonora.
>
> Features aimed at ripping, downloading, distributing, or gaining access to protected streaming content are out of scope for the project.

## Installation

Download builds from [this fork's releases](https://github.com/pelletiermaxime/sonora/releases).
Upstream Homebrew, AUR, Flathub/repository, and Nix binary packages install upstream Sonora and
do not contain this fork's additions. Until a fork release is published, build from source or
download artifacts from a successful manual release workflow run.

### macOS

Download the fork's `sonora-*-macos.dmg`, then drag `Sonora.app` into Applications. The bundle
contains both Apple Silicon and Intel executables and can update itself from this fork's releases.
It is ad hoc signed and not notarized.
If macOS quarantines the downloaded app, remove quarantine after checking its source:

```sh
xattr -dr com.apple.quarantine /Applications/Sonora.app
```

### Linux

Either `pipewire-alsa` or `pulseaudio-alsa` is required, matching your sound server. Sonora
warns you at startup when the one your sound server needs is missing.

#### Flatpak

Download the `.flatpak` bundle for your architecture from this fork and install it locally:

```sh
flatpak install --user ./sonora-*.flatpak
```

Fork bundles are unsigned and are not published to upstream's signed update repository.
Install a newly downloaded fork bundle when updating.

#### AppImage

Download the `x86_64` AppImage from the
[fork releases](https://github.com/pelletiermaxime/sonora/releases), make it executable and run
it:

```sh
chmod +x sonora-*.AppImage
./sonora-*.AppImage
```

An `aarch64` build is published beside it. The AppImage carries no Vulkan driver and no ALSA
bridge, so both still come from your system. It can update itself from this fork's releases.
It also carries update information for
[AppImageUpdate](https://github.com/AppImageCommunity/AppImageUpdate) and AppImage managers
such as [AppManager](https://github.com/kem-a/AppManager).

Linux native builds also need an ALSA bridge matching the sound server (`pipewire-alsa` or
`pulseaudio-alsa`) and a Vulkan driver. The built-in browser needs WebKitGTK 4.1 or 4.0 on
native Linux installations; Flatpak supplies WebKit through its GNOME runtime.

### Nix

Use `github:pelletiermaxime/sonora` as the flake input to build the fork from source.
Building on macOS requires Xcode in the Nix store for the Metal shaders.
The NixOS and Home Manager modules accept the new `settings.toml` tables under
`programs.sonora.settings`, such as `playback.gapless = true`.

### Windows

#### Installer

Download `Sonora-Setup.exe` from [this fork's releases](https://github.com/pelletiermaxime/sonora/releases),
or `Sonora-Setup-arm64.exe` for Windows on ARM. Windows releases are unsigned.

#### Portable

Download the `windows-msvc.exe` for your architecture from [fork releases](https://github.com/pelletiermaxime/sonora/releases).

## Development and release builds

```sh
git clone https://github.com/pelletiermaxime/sonora.git
cd sonora
nix develop                    # optional: provides native development dependencies
cargo run --locked --package sonora
```

Linux builds use the toolchain's default linker.
The Nix flake's default package builds the checked-out fork from source.

The inherited [release workflow](https://github.com/pelletiermaxime/sonora/actions/workflows/release.yml)
builds Linux x86_64 and ARM64 binaries, AppImages and Flatpak bundles, a universal macOS DMG,
and Windows x86_64 and ARM64 executables and installers. It reuses Rust and sccache caches.

- **Build without publishing:** run the `release` workflow manually, select the branch to build,
  and download its artifacts when all jobs finish. Branch builds use the commit hash in filenames.
- **Publish a version:** after validating the fork, update the workspace version and changelog,
  then push the matching `v*` tag. The first fork release is `v1.0.0`. Tags containing a
  hyphen are marked as GitHub prereleases. A successful run publishes packages, SHA-256
  checksums, and license notices to this fork's GitHub Releases.

GitHub Actions must be enabled on the fork. Builds and release uploads use the repository's
`GITHUB_TOKEN`; fork releases do not require upstream's Flatpak GPG key or announcement secrets.
The original signed Flatpak repository and Discord release announcements remain upstream-only.

## Community

Sonora's upstream community is on [Discord](https://discord.gg/a8N8Tx23rV) and
[Matrix](https://matrix.to/#/#sonora:nolight.dev). Report problems with this fork's additions
in this repository rather than asking upstream to support the custom features.

## Translations

<!-- i18n:start -->

| Language | Translated | Coverage |
| --- | --- | --- |
| English (`en-US`) | 1869/1869 | 100% |
| Deutsch (`de`) | 1484/1869 | 79% |
| Español (`es`) | 1673/1869 | 90% |
| Català (`ca`) | 1432/1869 | 77% |
| Français (`fr`) | 1399/1869 | 75% |
| Italiano (`it`) | 1399/1869 | 75% |
| Bahasa Indonesia (`id`) | 1685/1869 | 90% |
| 日本語 (`ja`) | 1399/1869 | 75% |
| 한국어 (`ko`) | 1724/1869 | 92% |
| Русский (`ru`) | 1478/1869 | 79% |
| Українська (`uk`) | 1418/1869 | 76% |
| Polski (`pl`) | 1399/1869 | 75% |
| Čeština (`cs`) | 1500/1869 | 80% |
| Português (Brasil) (`pt-BR`) | 1399/1869 | 75% |
| Português (Portugal) (`pt-PT`) | 1399/1869 | 75% |
| 简体中文 (`zh-CN`) | 1399/1869 | 75% |
| 繁體中文 (`zh-TW`) | 1670/1869 | 89% |
| Türkçe (`tr`) | 1691/1869 | 90% |
| Shqip (`sq`) | 1399/1869 | 75% |
| Tiếng Việt (`vi`) | 1399/1869 | 75% |
| فارسی (`fa`) | 1685/1869 | 90% |

<!-- i18n:end -->

## Star History

<a href="https://www.star-history.com/?repos=sonorahq%2Fsonora&type=date&logscale=&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=sonorahq/sonora&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=sonorahq/sonora&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=sonorahq/sonora&type=date&legend=top-left" />
 </picture>
</a>

## Credits

Sonora is built with the help of some incredible open-source projects, including:

- [Zed](https://github.com/zed-industries/zed) — a wonderful editor (~~ab~~)used by all core team members. Conveniently provides `gpui` — their native Rust rendering stack.
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) — certain YouTube ideas implemented in [ytmusic-rs](https://github.com/sonorahq/ytmusic-rs) :)

## Code signing policy

Free code signing provided by [SignPath.io](https://signpath.io), certificate by
[SignPath Foundation](https://signpath.org).

The Windows executable and installer are built by GitHub Actions from this repository and signed
through SignPath. The macOS app and disk image are built the same way, signed with Sonora's
Developer ID certificate and notarized by Apple.

- Reviewers: members of sonorahq
- Approvers: [@nolight132](https://github.com/nolight132)

What Sonora sends over the network, and to whom, is described in the
[privacy policy](docs/PRIVACY.md).

## License

Copyright (C) 2026 Sonora Contributors.

Sonora is free software, released under the [GNU General Public License version
3 or later](COPYING).

Sonora is an unofficial client.

The binary also embeds the [Inter](https://github.com/rsms/inter) typeface (SIL
Open Font License 1.1) and four interchangeable icon sets:
[Lucide](https://lucide.dev) (ISC), [Iconoir](https://iconoir.com) (MIT),
[Remix Icon](https://remixicon.com) 4.8.0 (Apache 2.0) and the
[Solar](https://www.figma.com/community/file/1166831539721848736) Linear set
(CC BY 4.0, by 480 Design). Each pack keeps its licence beside its files in
`assets/icons`. [`docs/THIRD-PARTY.md`](docs/THIRD-PARTY.md) lists every bundled dependency.
