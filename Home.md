# Taiga for Linux

Taiga for Linux is an experimental Qt port of [Taiga](https://taiga.moe), an anime library and progress tracker. This wiki documents the `linux-port` branch of [Obstinus/taiga](https://github.com/Obstinus/taiga). Upstream Windows releases have a different feature set and release status.

## Guides

- [Getting started](https://github.com/Obstinus/taiga/wiki/Getting-Started)
- [Installation and build](https://github.com/Obstinus/taiga/wiki/Installation-and-Build)
- [Accounts and security](https://github.com/Obstinus/taiga/wiki/Accounts-and-Security)
- [Playback detection](https://github.com/Obstinus/taiga/wiki/Playback-Detection)
- [Settings and sharing](https://github.com/Obstinus/taiga/wiki/Settings-and-Sharing)
- [Torrents](https://github.com/Obstinus/taiga/wiki/Torrents)
- [Troubleshooting](https://github.com/Obstinus/taiga/wiki/Troubleshooting)
- [Development and testing](https://github.com/Obstinus/taiga/wiki/Development-and-Testing)

## Current functionality

- Detect local episodes and supported streaming pages from MPRIS-enabled players and match them
  against the local catalog.
- Display the current episode and update progress at 95% of the reported media duration,
  when identification succeeds and synchronization is enabled.
- Browse and edit your anime list, search the service catalog by season, and review
  history and queued updates.
- Scan local library folders, launch episodes in the desktop player, and export lists.
- Configure appearance, title language, library folders, detection interval, player
  exclusions, HTTP proxy, and cache maintenance.
- Browse and search torrent RSS feeds, filter releases, show SeaDex release coloring,
  and open magnets or downloaded torrent files in the desktop's BitTorrent client.
- Store AniList access tokens in the Linux desktop keyring.
- Optionally show the current episode through Discord Rich Presence and announce
  completed episodes through an HTTP POST endpoint or a standard IRC connection.
  These integrations are disabled individually by default.

The Windows mIRC DDE protocol is not available on Linux; the Linux port uses a standard IRC
connection instead. Torrent transfers are handled by an external client, and releases are not
opened automatically.

## Project links

- [Source code](https://github.com/Obstinus/taiga/tree/linux-port)
- [Linux releases](https://github.com/Obstinus/taiga/releases)
- [Report an issue](https://github.com/Obstinus/taiga/issues)
- [Build workflow](https://github.com/Obstinus/taiga/actions/workflows/linux.yml)
- [License: GPL-3.0-or-later](https://github.com/Obstinus/taiga/blob/linux-port/LICENSE)
