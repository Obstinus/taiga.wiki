# Troubleshooting

| Symptom | What to check |
| --- | --- |
| CMake cannot find Qt | Install Qt 6.8+ development components; set `CMAKE_PREFIX_PATH` to your Qt installation if necessary. |
| Compiler errors involving ranges | Use a C++23 compiler and standard library with `std::ranges::to`; GCC 14 needs the documented Anitomy patch. |
| Missing submodule sources | Run `git submodule update --init --recursive`. |
| No player detected | Run Taiga and the player on the same desktop bus; enable MPRIS integration and check player exclusions. |
| Filename parsed but no anime matched | Synchronize the service list to populate the catalog; inspect the debug log. |
| Progress does not update | Check title/episode match, synchronization toggle, reported position and duration, and the 95% threshold. |
| AniList token does not persist | Check `secret-tool` and an unlocked Secret Service provider in the same desktop session. |
| Authentication lost after moving data | AniList keyring entries are scoped to the data directory; authorize again. |
| Torrent or magnet does not open | Configure the desktop default BitTorrent client and file/protocol associations. |
| Proxy change has no effect | Restart Taiga after saving the proxy configuration. |
| Installed application cannot write data | Rebuild with `-DTAIGA_PORTABLE=OFF`. |

## Data locations

Portable builds store data in `data/` beside the executable (`bin/data/` for a normal source build). Nonportable builds use a `data/` subdirectory beneath Qt's application-data location, following the user's XDG setup. Account files contain sensitive information and should not be included in bug reports.

## Report a reproducible issue

Include the commit or release, distribution, compiler/Qt versions for build issues, desktop session, player/browser and MPRIS integration, reproduction steps, and expected versus observed behavior. Review logs and remove tokens, credentials, and private paths before sharing.

## Known validation gaps

Broader graphical-session checks remain for tray behavior, multiple players, pause/resume and episode changes, authentication/list import/queued updates, and translations. The implemented features are experimental; automated coverage does not establish complete desktop or service compatibility.
