# Playback detection

## Requirements

Run Taiga and your player in the same desktop D-Bus session. The player must expose MPRIS; mpv requires an integration such as mpv-mpris. Normal mpv script loading must remain enabled (`--no-config` can prevent integration loading).

Synchronize your list to populate the local catalog. A filename can be parsed without a database entry, but it cannot resolve to an anime ID.

## Automatic progress

Taiga matches the detected title and episode against its local catalog. When identification succeeds, the episode number is valid, synchronization is enabled, and the player reports position and duration, progress is saved at 95% of media duration. The Now Playing panel shows the remaining time to that threshold.

Playing and paused MPRIS services remain available to detection; pausing does not erase the current item. Change polling interval and player exclusions in Settings.

## Browser streaming

Detection can use an HTTP(S) page URL or title exposed through MPRIS and normalizes supported provider suffixes. A recognized provider URL alone does not guarantee that a title and episode can be identified. Actual behavior depends on browser metadata.

## Diagnostics

Build with `-DTAIGA_BUILD_MPRIS_PROBE=ON`, then run these commands in your normal desktop session:

```sh
./bin/taiga --debug
./bin/taiga-mpris-probe --real
```

The debug log records detected title, episode, and matched anime ID. Do not wrap these real-player checks in a separate `dbus-run-session`; isolated test sessions cannot see the desktop player.
