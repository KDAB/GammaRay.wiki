# Getting GammaRay

## Download Pre-Compiled Packages

Since GammaRay needs to be compiled for exactly the Qt version you are using in the application you are debugging (and on most platforms even with the same compiler and compiler settings), the pre-compiled packages are only useable in combination with the corresponding Qt. For Linux packages that is usually the standard Qt packages of that distribution.

* [OpenSuse, Fedora, Debian, Ubuntu](http://download.opensuse.org/repositories/isv:/KDAB/)

## Building From Source

### Requirements for compiling and using it:

* Qt, only tested with 4.7, 4.6 should work too, 4.5 and earlier most likely not
* Boost, any version should do
* CMake

### Building

Easist way to get the source is cloning the Git repository:

    git clone git://github.com/KDAB/GammaRay.git

A ZIP download is also available:

* Latest Stable Snapshot: <https://github.com/KDAB/GammaRay/zipball/v1.2.0>
* Latest Development Snapshot: <https://github.com/KDAB/GammaRay/zipball/master>
* Past Releases: <https://github.com/KDAB/GammaRay/tags>

Once you have the source code, follow the build instructions in Install.txt.

