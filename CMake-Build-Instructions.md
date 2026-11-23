This page describes how to build and install the Magic Lantern loaders library (`libmlloaders`, from `mle-loaders`) on Linux using CMake. The CMake builds produce the same files as the autotools builds and install them under `$MLE_ROOT`.

The loaders are built in three variants, each with its own CMake project in `Loaders/build`:

| Variant | Build directory | Sources | Compile definitions |
|---------|-----------------|---------|---------------------|
| rehearsal | `Loaders/build/rehearsal` | `loadDwp.cxx`, `loadSet.cxx` | `MLE_REHEARSAL`, `MLE_DIGITAL_WORKPRINT` |
| inventor | `Loaders/build/inventor` | `loadDwp.cxx`, `loadSet.cxx` | `MLE_DIGITAL_WORKPRINT` |
| runtime | `Loaders/build/runtime` | `loadSet.cxx` | `MLE_DIGITAL_PLAYPRINT` |

The Qt builds under `Loaders/build/qt` are not covered here.

## Prerequisites

### Magic Lantern core

The loaders are built against the headers of the Magic Lantern core. Build and install these into `$MLE_ROOT` first, in this order:

1. `mle-core-util`
2. `mle-core-math`
3. `mle-core-dwp`
4. `mle-core-dpp`
5. `mle-core-mlert`

See the CMake build instructions for each of those repositories.

### Authoring toolkit (rehearsal only)

The rehearsal loader includes `mle/MlePlayer.h`, so `mle-atk` must be built and installed into `$MLE_ROOT` before the rehearsal variant. `mle-atk` in turn needs the `mle-parts` props, mediaref, roles and sets. See *Building mle-atk with CMake* and *Building mle-parts with CMake*.

The inventor and runtime variants need only the core.

### Environment

`MLE_ROOT` is the Magic Lantern installation directory. If it is not set, the builds use `/opt/MagicLantern`.

```bash
export MLE_ROOT=/opt/MagicLantern
```

Pass the same location as `CMAKE_INSTALL_PREFIX` so the library is installed next to the core.

### Tools and packages (Ubuntu 24.04)

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake libx11-dev libxt-dev
```

The X11 packages provide the X11 headers included by the player and by the Magic Lantern runtime headers.

## Building

Replace `<variant>` with `rehearsal`, `inventor` or `runtime`.

```bash
cd mle-loaders
cmake -S Loaders/build/<variant> -B build/libmlloaders-<variant> -G "Unix Makefiles" \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT \
    -DCMAKE_PREFIX_PATH=$MLE_ROOT
cmake --build build/libmlloaders-<variant> --parallel 4
cmake --install build/libmlloaders-<variant>
```

To build and install all three variants:

```bash
for variant in rehearsal inventor runtime; do
    cmake -S Loaders/build/$variant -B build/libmlloaders-$variant -G "Unix Makefiles" \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=$MLE_ROOT \
        -DCMAKE_PREFIX_PATH=$MLE_ROOT
    cmake --build build/libmlloaders-$variant --parallel 4
    cmake --install build/libmlloaders-$variant
done
```

The configure step stops with an error naming the missing file if a required header is not installed in `$MLE_ROOT`:

| Variant | Required headers |
|---------|------------------|
| rehearsal | `mle/mlTypes.h`, `mle/MleLoad.h`, `mle/MleSet.h`, `mle/DwpLoad.h`, `mle/MlePlayer.h` |
| inventor | `mle/mlTypes.h`, `mle/MleLoad.h`, `mle/MleSet.h`, `mle/DwpLoad.h` |
| runtime | `mle/mlTypes.h`, `mle/MleLoad.h`, `mle/MleSet.h` |

### Debug builds

Use `-DCMAKE_BUILD_TYPE=Debug`. A Debug build defines `MLE_DEBUG`, disables optimization, and adds a `d` suffix to the library name (`libmlloadersd.so`), as the other Magic Lantern CMake builds do. Release and Debug can be installed side by side.

### Options

| Option | Default | Description |
|--------|---------|-------------|
| `WITH_LOG4CXX` | `OFF` | Enable log4cxx logging. Requires the `liblog4cxx` package (found with `pkg-config`) and defines `HAVE_LOG4CXX`. This is the CMake counterpart of the autotools `--with-log4cxx`. |

Example:

```bash
cmake -S Loaders/build/rehearsal -B build/libmlloaders-rehearsal -DWITH_LOG4CXX=ON ...
```

## What gets installed

All paths are relative to `$MLE_ROOT`.

| Variant | File | Location |
|---------|------|----------|
| rehearsal | `libmlloaders.so.1.0.0` (with `libmlloaders.so.1` and `libmlloaders.so` links) | `lib/rehearsal` |
| inventor | `libmlloaders.so.1.0.0` (with links) | `lib/inventor` |
| runtime | `libmlloaders.so.1.0.0` (with links) | `lib/runtime` |

The loaders install no header files. Like the autotools build, the library is not linked against the Magic Lantern libraries; the symbols are resolved by the program that loads it.

## Uninstalling

Each build has an `uninstall` target that removes the files listed in `install_manifest.txt`:

```bash
cmake --build build/libmlloaders-rehearsal --target uninstall
```

## Continuous integration

The GitHub Actions workflow `.github/workflows/continuous-integration-ubuntu-24.04.yml` builds the Release and Debug configurations of all three variants on Ubuntu 24.04 on every push to `main`, and can also be started manually.

It downloads the latest `mle-atk-ubuntu-24.04-<type>` artifact (which contains the core, mlert, mle-parts and mle-atk headers) into `$MLE_ROOT`, builds and installs the three variants, and uploads the installed files as `mle-loaders-ubuntu-24.04-<type>`, where `<type>` is `Release` or `Debug`.

## Troubleshooting

| Message | Cause and fix |
|---------|---------------|
| `Could not find .../include/mle/<header>.h` | A core component is not installed in `$MLE_ROOT`. Install it first. |
| `Could not find .../include/mle/MlePlayer.h` (rehearsal) | `mle-atk` is not installed in `$MLE_ROOT`. Build the ATK first, or build only the inventor and runtime variants. |
| `fatal error: X11/...: No such file or directory` | Install `libx11-dev` and `libxt-dev`. |
| `A required package was not found` (mentions `liblog4cxx`) | Only happens with `-DWITH_LOG4CXX=ON`. Install `liblog4cxx-dev`, or leave `WITH_LOG4CXX` off. |
