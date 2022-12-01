# Getting GammaRay

## Download Pre-Compiled Packages

Since GammaRay needs to be compiled for exactly the Qt version you are using in the application you are debugging (and on most platforms even with the same compiler and compiler settings), the pre-compiled packages are only useable in combination with the corresponding Qt. For Linux packages that is usually the standard Qt packages of that distribution.

* [OpenSuse, Fedora, Debian, Ubuntu](http://download.opensuse.org/repositories/isv:/KDAB/)

Example install script for Ubuntu-18.04 (and Linux Mint Tara)
```
echo "deb https://download.opensuse.org/repositories/isv:/KDAB/xUbuntu_18.04 /" | sudo tee -a /etc/apt/sources.list.d/obs.list
wget -O - https://build.opensuse.org/projects/isv:KDAB/public_key | sudo apt-key add -
sudo apt update
sudo apt install gammaray
```

## Build Recipes for Source-Based Distributions

There are ready made build recipes for a number of source-based distributions, those are usually easier to use than building GammaRay manually.

* Homebrew: https://github.com/KDAB/homebrew-tap
* Yocto: see https://github.com/KDAB/GammaRay/wiki/Cross-compiling-GammaRay
* Buildroot: see https://github.com/KDAB/GammaRay/wiki/Cross-compiling-GammaRay

## Building From Source

### Requirements for compiling and using it:

* Qt (obviously)
   * Supported: 5.5, 5.6, 5.7, 5.8, 5.9, 5.10, 5.11, 5.12, 5.13, 5.14, 5.15, 6.1, 6.2, 6.3, 6.4
   * Older Qt versions (5.2 - 5.4, 4.8) were supported until GammaRay 2.10.
   * Make sure to have private Qt headers installed. That is automatically the case when using the Qt SDK or a self-compiled Qt, but some Linux distributions ship them in separate packages (e.g. qtX5-private-dev on Ubuntu).
* CMake >= 3.4.0
* GCC >= 4.8 or MSVC >= 2013 or Clang >= 3.1, ie. a compiler supporting some basic C++11 features.

The following libraries enable additional features when found on your system at compile time:
* librt (Linux only), enables the timer profiler
* [KDSME](https://github.com/KDAB/KDStateMachineEditor) for runtime QStateMachine visualization

The following libraries enable some rarely needed esoteric features when found at compile time:
* KF5 KCoreAddons, enables the KJob tracker plug-in
* KF5SyntaxHighlighting, enables syntax highlighting in the code editor

The following runtime dependencies are recommended:
* gdb or lldb, enables runtime attaching to already running targets (Linux/Mac only)

For using GammaRay on an embedded device, also see [Cross-compiling GammaRay](https://github.com/KDAB/GammaRay/wiki/Cross-compiling-GammaRay).

### Building

Easiest way to get the source is cloning the Git repository:

    git clone git://github.com/KDAB/GammaRay.git

A ZIP download is also available:

* Latest Stable Snapshot: <https://github.com/KDAB/GammaRay/zipball/v2.11.3>
* Latest Development Snapshot: <https://github.com/KDAB/GammaRay/zipball/master>
* Past Releases: <https://github.com/KDAB/GammaRay/tags>

Once you have the source code, follow the build instructions in Install.txt.
