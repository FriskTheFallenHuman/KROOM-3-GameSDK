<img src="logo.png">

This repository contains an SDK that can be used to create modifications ("mods") for (or port Doom3 mods to) [KROOM 3](https://github.com/FriskTheFallenHuman/KROOM-3).

It contains (mostly) the same source files as the gpl release of Doom 3 BFG, but these are taken from KROOM 3 and **are licensed under GPLv3, not the SDK license**.

## Building

The build is CMake based (CMake 3.20 or newer). The first configure needs an internet connection: the dependencies that are not found on the system are downloaded and built with CMake's FetchContent. Pass `-DUSE_SYSTEM_LIBS=ON` to require system packages instead of downloading them.

### Windows 10/11

* Install Visual Studio either 2019, 2022 or 2026 with the *Desktop development with C++* workload.
* Run **cmake_msvc.cmd** from the root of the repository. It detects the newest Visual Studio and the host architecture (x64 or x86), creates `build\msvc<year>-<arch>\` and generates the solution there. Any extra arguments are passed to CMake, for example `cmake_msvc.cmd -DTOOLS=OFF`.
* Open the solution and build, or run `cmake --build build\msvc2022-x64 --config Release`.

### Windows 7/8/8.1 (untested)

* Install Visual Studio 2019.
* [Download and install the DirectX SDK June 2010](https://www.microsoft.com/en-us/download/details.aspx?id=6812).
* Run **cmake_msvc.cmd** as above.

### Linux (Debian / Ubuntu)

Tested on Ubuntu 24.04 with GCC 13, Clang 18 and wxWidgets 3.2.

* From the **root of the repository** run:
  
  ```
  chmod +x cmake_linux.sh
  ./cmake_linux.sh <gcc|clang|clang-libc++> <debug|release|reldeb>
  ```
  
  for example `./cmake_linux.sh gcc release`. This configures `build/<compiler>/<type>/` with Ninja.

* Build it:
  
  ```
  cmake --build build/gcc/release
  ```

Without the script:

```
cmake -S neo -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```
