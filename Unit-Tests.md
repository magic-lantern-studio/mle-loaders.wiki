The unit tests of **libmlloaders**, the Magic Lantern loaders library, are in the "_Loaders/test/linux/libLoaders-test_" directory of [mle-loaders](https://github.com/magic-lantern-studio/mle-loaders). They use [Google Test](https://github.com/google/googletest) and run on the Linux platform.

## Table of Contents
* [What Is Tested](#what-is-tested)
* [Dependencies](#dependencies)
* [Run the Tests Locally](#run-the-tests-locally)
  * [Using Makefile.tests](#using-makefiletests)
  * [Using CMake](#using-cmake)
  * [Running a Subset of the Tests](#running-a-subset-of-the-tests)
* [Continuous Integration](#continuous-integration)

# What Is Tested

The loaders are built in three variants, each installed in its own directory under "_$MLE_ROOT/lib_": **rehearsal**, **inventor** (both load a Digital Workprint) and **runtime** (loads a Digital Playprint). A loader makes the Sets of a title: the Runtime Engine asks it for a Set by name (workprint) or by index (playprint), and it makes the Set, its properties and its Roles. The tests are built for one flavor and one build type (Release or Debug) at a time, so there are six test builds, each one test program, _loadersTest_. Each Google Test case is registered with ctest under its own name, so a failure names the case that failed and `ctest -R` selects cases.

The number of tests is the same in a Release and in a Debug build:

| Flavor | Tests |
|--------|------:|
| rehearsal | 32 |
| inventor | 19 |
| runtime | 11 |

The following table gives the number of tests of each area, for the rehearsal, Inventor and runtime flavors.

| Area | Tests (rehearsal / inventor / runtime) | Source | What it checks |
|------|-----------------------:|--------|----------------|
| Workprint loaders | 3 / 3 / 0 | _testWorkprintLoaders.cxx_ (`WorkprintLoadersTest`) | a Set is loaded by name from the workprint of the title, a Set that is not in the workprint is not loaded, and with no workprint nothing is loaded |
| Tool loaders | 4 / 0 / 0 | _testWorkprintLoaders.cxx_ (`ToolLoadersTest`, rehearsal only) | the rehearsal player gets its workprints from the authoring tool: a Set is asked of the tool and its workprint is released, a Set that is already loaded is not asked again, nothing is kept of the workprints of the tool, and a tool that gives nothing loads nothing |
| Set loading | 9 / 9 / 0 | _testSetLoading.cxx_ (`SetLoadingTest`) | a Set has its properties when it is initialized; a Set that is loaded is returned and not made again, and a deleted Set is no longer registered; a property that cannot be set or has no name is left out; a Set of an unknown class, without a class, or of a class that makes no Set is not loaded; and a class is loaded from its library (the test makes a small library in "_dso_") |
| Items | 8 / 7 / 0 | _testItems.cxx_ (`ItemsTest`) | finding the items of the workprint (Sets, Groups and Scenes): an item is found by its name, an item that is not there or of another kind is not found, with no name or no workprint nothing is found, releasing an item leaves the workprint of the title, a Group that a Scene refers to is loaded, and a kind without a callback is found in the workprint of the title |
| Tool items | 8 / 0 / 0 | _testToolItems.cxx_ (`ToolItemsTest`, rehearsal only) | the same, through the authoring tool: each kind is asked of the tool by name, the workprint of the title is kept, the title keeps its items after a request of the tool, nothing is kept of the replies, a reply without the item or an empty reply gives nothing, with no reply nothing is given, and the tool serves a title without a workprint |
| Playprint loaders | 0 / 0 / 2 | _testPlayprintLoaders.cxx_ (`PlayprintLoadersTest`) | the loader of Sets by index is installed, and a Set that was made is returned |
| Set chunks | 0 / 0 / 9 | _testPlayprintLoaders.cxx_ (`SetChunkTest`) | a Set is made once from its chunk of the playprint and its position in the playprint is kept; an id out of range, a chunk that is not in the table of contents or is outside the file, a short file and a damaged chunk load nothing; and without a playprint or without a title nothing is loaded |

The test workprints and playprint ("_Empty.dwp_", "_Items.dwp_", "_Properties.dwp_", "_Sets.dwp_" and "_Sets.dpp_" in the test directory) are found by their full path, so the tests can run from any directory. The tests do not need a display.

# Dependencies

To run the tests you need:

| Dependency | Version | Used for |
|------------|---------|----------|
| A C++17 compiler (GCC or Clang) and `make` | | building the tests (`build-essential` on Ubuntu) |
| CMake | 3.14 or greater | configuring the build, and ctest |
| Google Test | | the test framework, with `gtest_main` (`libgtest-dev` on Ubuntu) |
| `libdl` | | linked by the tests (part of the C library on Linux) |
| X11 development files | rehearsal only | the rehearsal libraries call Xlib (`libx11-dev`; CI also installs `libxt-dev`) |
| **libmlloaders** and **libmlert** of the flavor, in "_$MLE\_ROOT/lib/\<flavor\>_" | Release or Debug | the library under test, and the Runtime Engine |
| **libdwp**, **libmlmath** and **libmlutil**, in "_$MLE\_ROOT/lib_" | the same build type | needed by all flavors |
| **libdpp** and **libplayprint**, in "_$MLE\_ROOT/lib_" | the same build type | needed by the runtime flavor only |

On Ubuntu, install the tools and Google Test with:
~~~~
$ sudo apt-get install build-essential cmake libgtest-dev libx11-dev libxt-dev
~~~~

If Google Test is not packaged for your system, or is in a place that CMake does not search, build it from source and add its install directory to `CMAKE_PREFIX_PATH`. See [Setting up Google Test](https://github.com/magic-lantern-studio/mle-documentation/wiki/Unit-Testing-for-Linux-Platform#setting-up-google-test).

The environment variable **MLE_ROOT** names the directory where the libraries are installed. If it is not set, the build uses "_/opt/MagicLantern_". The configuration stops with an error if it cannot find a library (the Debug library has the postfix `d`). Build and install the libraries first, in the build type that you want to test: mle-core-util, mle-core-math, mle-core-dwp, mle-core-dpp (for the runtime flavor) and mle-core-mlert, and then libmlloaders (see the [CMake Build Instructions](CMake-Build-Instructions); the rehearsal variant also needs mle-atk and the parts that it needs).

# Run the Tests Locally

The tests are built in a build directory of their own, for one flavor and one build type. The build type of the tests chooses the libraries that they are linked with: a Release build is linked with the Release libraries, and a Debug build with the libraries with the postfix `d` (each falls back on the other if its own is not installed). Use the same build type for all of the libraries and the tests: the Debug build of the tests defines `MLE_DEBUG`, which changes the layout of some classes of the libraries.

## Using Makefile.tests

From "_$MLE_HOME/build/linux_", with the [Makefile.tests](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests) of mle-core-env:
~~~~
$ make -f Makefile.tests libmlloaders-test          # build all flavors, in Release and Debug
$ make -f Makefile.tests libmlloaders-test_check    # build and run all of them
$ make -f Makefile.tests libmlloaders-test_clobber  # remove the build folders
~~~~

To run one flavor, use `libmlloaders-test_<flavor>`, `libmlloaders-test_<flavor>_check` and `libmlloaders-test_<flavor>_clobber`, and add `_release` or `_debug` for one build type, for example:
~~~~
$ make -f Makefile.tests libmlloaders-test_rehearsal_check_release
~~~~

The build folders, "_libLoaders-test\_\<flavor\>\_release_" and "_libLoaders-test\_\<flavor\>\_debug_", are made in "_$MLE\_HOME/Loaders/test/linux_".

## Using CMake

From the directory of the repository, with `MLE_ROOT` set:
~~~~
$ cmake -S Loaders/test/linux/libLoaders-test -B build/test \
    -DLOADERS_FLAVOR=rehearsal \
    -DCMAKE_BUILD_TYPE=Debug
$ cmake --build build/test --parallel 4
$ ctest --test-dir build/test --output-on-failure
~~~~

`LOADERS_FLAVOR` is `rehearsal` (the default), `inventor` or `runtime`. Use `-DCMAKE_BUILD_TYPE=Release` for the Release libraries. If Google Test is not installed in a standard place, add `-DCMAKE_PREFIX_PATH=<directory>`. `ctest --test-dir` needs CMake 3.20 (in an older version, run `ctest` in the build directory). A successful run takes a few seconds and ends with, for example (the rehearsal flavor):
~~~~
100% tests passed, 0 tests failed out of 32
~~~~

## Running a Subset of the Tests

Each case is a ctest test, so select them by name:
~~~~
$ cd build/test
$ ctest -R SetLoadingTest --output-on-failure
$ ctest -R "ItemsTest|ToolItemsTest" -N     # list the tests without running them
~~~~

Or run _loadersTest_ with a Google Test filter. It needs the libraries of the flavor in the library path:
~~~~
$ export MLE_ROOT=/opt/MagicLantern
$ export LD_LIBRARY_PATH=$MLE_ROOT/lib/rehearsal:$MLE_ROOT/lib
$ ./loadersTest --gtest_list_tests
$ ./loadersTest --gtest_filter='SetLoadingTest.*'
~~~~

# Continuous Integration

Two workflows run these tests:

* [Unit Tests (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-loaders/actions/workflows/unit-tests-ubuntu-24.04.yml) runs after the [Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-loaders/actions/workflows/continuous-integration-ubuntu-24.04.yml) workflow succeeds on the `main` branch, for the same commit (it can also be started by hand). It runs once for each flavor and build type (six jobs): it installs `build-essential`, `cmake`, `libgtest-dev`, `libx11-dev` and `libxt-dev`, downloads the loaders that the build made, with the libraries that they were built with (the artifact `mle-loaders-ubuntu-24.04-Release` or `-Debug`), builds the tests, and runs ctest, as in [Using CMake](#using-cmake).
* [Sanitizers (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-loaders/actions/workflows/sanitizers-ubuntu-24.04.yml) builds the loaders of each flavor and their tests with AddressSanitizer and UndefinedBehaviorSanitizer, and runs the tests under them. A memory error, a leak or undefined behavior fails the job.

See also [Continuous Integration](Continuous-Integration). The tests are not run on Windows.
