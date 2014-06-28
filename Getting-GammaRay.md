# Getting GammaRay

## Download Pre-Compiled Packages

Since GammaRay needs to be compiled for exactly the Qt version you are using in the application you are debugging (and on most platforms even with the same compiler and compiler settings), the pre-compiled packages are only useable in combination with the corresponding Qt. For Linux packages that is usually the standard Qt packages of that distribution.

* [OpenSuse, Fedora, Debian, Ubuntu](http://download.opensuse.org/repositories/isv:/KDAB/)

## Building From Source

### Requirements for compiling and using it:

* Qt (obviously)
   * Supported: 4.8, 5.2, 5.3
   * Previously supported (likely to work with older versions, or some extra #ifdefs): 4.7, 5.0, 5.1
   * Untested but might work: 4.6 (older ones wont work for sure)
   * Having a developer build of Qt (with private headers available) will enable more features
* CMake >= 2.8.9

The following libraries enable extra features when found on your system at compile time:
* librt (Linux only), enables the timer profiler
* GraphViz, enables the QStateMachine debugger
* VTK, enables object hierarchy visualization
* KDE4 or KF5 KCoreAddons, enables the KJob tracker plug-in

The following runtime dependencies are recommended:
* gdb or lldb, enables runtime attaching to already running targets (Linux/Mac only)

### Building

Easist way to get the source is cloning the Git repository:

    git clone git://github.com/KDAB/GammaRay.git

A ZIP download is also available:

* Latest Stable Snapshot: <https://github.com/KDAB/GammaRay/zipball/v2.0.0>
* Latest Development Snapshot: <https://github.com/KDAB/GammaRay/zipball/master>
* Past Releases: <https://github.com/KDAB/GammaRay/tags>

Once you have the source code, follow the build instructions in Install.txt.

