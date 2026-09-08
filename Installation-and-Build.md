# Installation and build

## Build from source

Build dependencies:

- CMake 3.21 or newer and Ninja.
- A compiler and standard library with C++23 support, including `std::ranges::to`.
- Qt 6 development packages: Core, Gui, Widgets, Network, Sql, Svg, Concurrent,
  and DBus. LinguistTools is needed if translations are enabled.
- Git, including the repository's submodules.

```sh
git clone --branch linux-port --recurse-submodules https://github.com/Obstinus/taiga.git
cd taiga
```

CMake requires Qt 6.8 or newer. The [Linux CI workflow](https://github.com/Obstinus/taiga/blob/linux-port/.github/workflows/linux.yml)
is configured with GCC 14 and Qt 6.8.3 and applies an Anitomy compatibility patch
for GCC 14. If using that compiler, apply the patch after cloning and before
configuring:

```sh
git -C deps/anitomy apply ../../packaging/patches/anitomy-gcc14.patch
```

Then configure, build, and run:

```sh
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DTAIGA_ENABLE_TRANSLATIONS=OFF
cmake --build build --parallel 4
./bin/taiga
```

For an existing checkout, run `git submodule update --init --recursive` before
configuring. Portable mode is enabled by default and stores application data in
`bin/data/`. Configure with `-DTAIGA_PORTABLE=OFF` to use the user's application
data location instead. Enable translations with `-DTAIGA_ENABLE_TRANSLATIONS=ON`
when LinguistTools is installed.

Common C++ and Qt headers are precompiled by default to speed up application
and GUI compilation. Disable this with `-DTAIGA_ENABLE_PCH=OFF` when checking
header dependencies or using tools that do not support precompiled headers.
Keep the build directory between builds so Ninja only rebuilds changed files.

## Install and package

Linux installs include a desktop entry, the Taiga icon, and AppStream metadata.
For a system installation or package, rebuild with portable mode disabled so
Taiga writes data under your user account instead of beside the installed binary:

```sh
cmake -S . -B build -DTAIGA_PORTABLE=OFF
cmake --build build --parallel 4
```

Install with `sudo cmake --install build` (default prefix: `/usr/local`), or
produce a tarball and a Debian package with CPack:

```sh
cpack --config build/CPackConfig.cmake -G TGZ
cpack --config build/CPackConfig.cmake -G DEB
```

Artifacts are written to `build/packages/`. These packages require compatible
Qt and other runtime libraries on the target system. The Linux workflow builds,
tests, and packages Taiga in both formats for `linux-port` pushes, `v*` tags,
pull requests, and manual runs; its current configuration keeps portable mode enabled.
An Arch Linux recipe is available at [`packaging/arch/PKGBUILD`](https://github.com/Obstinus/taiga/blob/linux-port/packaging/arch/PKGBUILD).

After uploading the workflow artifacts, successful `linux-port` pushes and manual
builds on that branch publish the packages in a GitHub prerelease named
`linux-build-<run-id>`, tagged at the built commit. Reruns update that release's assets. Version tags
(`v*`) publish versioned releases; pull requests only upload workflow artifacts.

## Arch Linux

The tracked recipe builds the `linux-port` branch and derives its package version from Git tags. It enables translations and disables portable mode:

```sh
cd packaging/arch
makepkg -si
```

Review the recipe before building. It requires `base-devel`, CMake, Git, Ninja, and `qt6-tools`; runtime dependencies include `libsecret`, `qt6-base`, and `qt6-svg`. Optional `gnome-keyring` and `mpv-mpris` provide keyring and mpv integration.

## Build versions

Fetch full Git history and tags for version discovery. CMake uses the nearest reachable `v*` tag and falls back to `2.0.1` without one. Override with `-DTAIGA_VERSION=2.1.0-rc.1` or the `TAIGA_VERSION` environment variable; the CMake option takes precedence. Debian prereleases use `~` so the final version sorts newer.
