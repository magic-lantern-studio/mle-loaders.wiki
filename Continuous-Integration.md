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
