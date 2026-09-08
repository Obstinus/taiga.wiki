# Development and testing

## Automated checks

```sh
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DTAIGA_ENABLE_TRANSLATIONS=OFF \
  -DTAIGA_BUILD_MPRIS_PROBE=ON \
  -DTAIGA_BUILD_TORRENT_TESTS=ON \
  -DTAIGA_BUILD_RECOGNITION_TESTS=ON
cmake --build build --parallel 4 --target all anitomy-tests
dbus-run-session -- ./bin/taiga-mpris-probe --self-test
ctest --test-dir build --output-on-failure
python3 tests/version_test.py
bash tests/run_accounts_security_test.sh --keyring
```

The recognition option enables title, season, and episode matching regressions
and, on Linux, progress-saving tests for the completion threshold, synchronization
toggle, and duplicate-update prevention.
The version tests require Python 3. Torrent tests use temporary files and
loopback HTTP servers. Credential tests use synthetic tokens, a separate D-Bus
session, and temporary keyring storage;
the keyring test also requires `pkg-config` and `gnome-keyring-daemon`.
Use a separate D-Bus session for isolated tests, but run the application normally
to access your real player and desktop keyring.

Additional workflow details: [torrent usage](https://github.com/Obstinus/taiga/blob/linux-port/tests/TORRENTS.md) and
[settings acceptance checks](https://github.com/Obstinus/taiga/blob/linux-port/tests/SETTINGS.md).

## Source map

| Directory | Purpose |
| --- | --- |
| `src/gui/` | Qt application UI and settings/torrent widgets |
| `src/track/` | Playback tracking and sharing |
| `src/media/` | Anime catalog, list, history, and export |
| `src/sync/` | Service integrations |
| `src/taiga/` | Application support, account storage, and data paths |
| `src/v1/` | Legacy code; do not assume Windows features are available in Qt |
| `deps/` | Bundled libraries and submodules |
| `tests/` | Regression tests and desktop acceptance checklists |
| `packaging/` | Distribution recipes and compatibility patches |
| `cmake/` | Build configuration and version discovery |

## Desktop acceptance

Follow [Linux validation](https://github.com/Obstinus/taiga/blob/linux-port/tests/LINUX.md), [settings checks](https://github.com/Obstinus/taiga/blob/linux-port/tests/SETTINGS.md), [torrent checks](https://github.com/Obstinus/taiga/blob/linux-port/tests/TORRENTS.md), and [account storage checks](https://github.com/Obstinus/taiga/blob/linux-port/tests/ACCOUNTS_SECURITY.md). Use isolated accounts/data for manual testing. Keep real-player checks on the desktop bus and synthetic tests in their separate bus.

## Changes and review

Describe the user-visible problem, reproduction steps, and validation in a pull request. Run checks relevant to the changed component, and distinguish automated results from desktop/service checks that were not performed. Never include runtime accounts or real tokens in fixtures.
