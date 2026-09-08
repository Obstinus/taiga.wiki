# Getting started

First [build or install Taiga](https://github.com/Obstinus/taiga/wiki/Installation-and-Build), then start `taiga` (or `./bin/taiga` from a source checkout).

1. Open **Settings → Accounts**, select your service, authenticate, and choose
   **Synchronize** to load your list and its catalog entries. AniList requires the
   keyring setup described below.
2. Add your video directories in **Settings → Library** and scan them from the
   **Library** menu.
3. Play an episode and check the Now Playing panel. Enable synchronization to
   save progress automatically at the 95% completion threshold.

Run Taiga and the player in the same desktop session. The player must expose an
MPRIS interface; mpv needs an MPRIS integration such as mpv-mpris. Detection also
needs matching catalog entries in Taiga's database. Automatic progress updates
require the player to report playback position and duration. Browser streaming
detection depends on the metadata exposed over MPRIS; a recognized provider URL
alone does not guarantee an identifiable title and episode.

For detection diagnostics, run `./bin/taiga --debug`. See
[Linux validation and troubleshooting](https://github.com/Obstinus/taiga/blob/linux-port/tests/LINUX.md) for the MPRIS probe and
remaining desktop acceptance checks.

## Everyday use

Browse and edit your anime list, search the service catalog by season, and review history and queued updates. Add episode folders in Settings → Library, scan from the Library menu, and launch episodes in your desktop player. The Library menu also provides list export.

Check the Now Playing title and episode before relying on automatic updates. Local identification needs a populated catalog; signing in alone is not a substitute for synchronizing the list.
