GitHub Actions is used to perform continuous integration for the mle-loaders project.

See https://github.com/magic-lantern-studio/mle-loaders/actions.

## Continuous Integration Build (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-loaders/actions/workflows/continuous-integration-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-loaders/actions/workflows/continuous-integration-ubuntu-24.04.yml/badge.svg" alt="Build (Ubuntu 24.04)"></a>

The workflow [continuous-integration-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-loaders/blob/main/.github/workflows/continuous-integration-ubuntu-24.04.yml) runs on every push to `main`, and can also be started manually from the Actions page ("Run workflow").

It builds the Release and Debug configurations of the rehearsal, inventor and runtime variants of the loader library:

1. It downloads the latest `mle-atk-ubuntu-24.04-<type>` artifact into `$MLE_ROOT`. The artifact contains the headers and libraries that the loaders depend on.
2. It builds and installs the three variants with CMake.
3. It uploads the installed files as the artifact `mle-loaders-ubuntu-24.04-<type>`.

`<type>` is `Release` or `Debug`.

To build the same variants on your own system, see [CMake Build Instructions](CMake-Build-Instructions).

## Continuous Integration Build (Windows, Visual Studio 2022)

<a href="https://github.com/magic-lantern-studio/mle-loaders/actions/workflows/continuous-integration-windows-msvc17.yml"><img src="https://github.com/magic-lantern-studio/mle-loaders/actions/workflows/continuous-integration-windows-msvc17.yml/badge.svg" alt="Build (Windows, Visual Studio 2022)"></a>

The workflow [continuous-integration-windows-msvc17.yml](https://github.com/magic-lantern-studio/mle-loaders/blob/main/.github/workflows/continuous-integration-windows-msvc17.yml) runs on every push to `main`, and can also be started manually.

It builds the Release x64 configuration of the rehearsal, tools and runtime (cdecl) loader libraries. These are static libraries, which are linked into a title.

1. It downloads the latest `mle-core-mlert-windows-Release` artifact into `%MLE_ROOT%`. The artifact contains the headers of the Runtime Engine and of the Core libraries.
2. It builds `Loaders\build\windows\msvc17\mlloaders.sln` with msbuild.
3. It uploads `%MLE_ROOT%` as the artifact `mle-loaders-windows-Release`.

The unit tests are not run on Windows.

## Unit Tests (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-loaders/actions/workflows/unit-tests-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-loaders/actions/workflows/unit-tests-ubuntu-24.04.yml/badge.svg" alt="Unit Tests (Ubuntu 24.04)"></a>

The workflow [unit-tests-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-loaders/blob/main/.github/workflows/unit-tests-ubuntu-24.04.yml) runs after a successful Ubuntu build, and can also be started manually.

It tests the rehearsal, inventor and runtime variants, each in Release and Debug:

1. It downloads the `mle-loaders-ubuntu-24.04-<type>` artifact of the build that started it (of the newest build, when started manually) into `$MLE_ROOT`.
2. It builds the tests in `Loaders/test/linux/libLoaders-test` with CMake, for one variant (`-DLOADERS_FLAVOR=<variant>`).
3. It runs them with `ctest`.
