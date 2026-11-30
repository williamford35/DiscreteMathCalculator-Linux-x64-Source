# DiscreteMathCalculator — Linux x86-64 Source Distribution

Complete C++ source distribution of DiscreteMathCalculator
for 64-bit Linux systems.

## Tested Build Environment

- Ubuntu 22.04.5 LTS (x86-64)
- GCC/G++ 11.4.0
- CMake 4.5.1
- Ninja 1.10.1
- GTK 3

## Install Build Prerequisites

    sudo apt update
    sudo apt install -y build-essential git pkg-config \
        autoconf automake libtool m4 perl texinfo \
        ninja-build libgtk-3-dev libgl1-mesa-dev \
        libglu1-mesa-dev

Install a recent version of CMake if necessary:

    sudo snap install cmake --classic

## Configure

From the extracted source directory, execute:

    cmake -S . -B Linux-ReleaseBuild -G Ninja \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_C_COMPILER=/usr/bin/gcc \
        -DCMAKE_CXX_COMPILER=/usr/bin/g++ \
        -DCMAKE_POLICY_VERSION_MINIMUM=3.5

## Build

    cmake --build Linux-ReleaseBuild \
        --target DiscreteMathCalculator --parallel 8

The initial build may take considerable time.

The CMake build incorporates the main application,
bundled third-party libraries and supporting applications.

## Run

    ./Linux-ReleaseBuild/DiscreteMathCalculator

Keep the Resources directory alongside the executable.

## Rebuild After Source Changes

    cmake --build Linux-ReleaseBuild \
        --target DiscreteMathCalculator --parallel 8

## Bundled Libraries

- wxWidgets
- wxShapeFramework
- GMP and GMPXX
- NTL
- Crypto++
- OGDF and COIN
- LEMON
- MIRACL
- nauty
- VFLib

These libraries are included in source form.

## Related Distributions

### Compiled Applications

- [Linux x86-64](https://github.com/williamford35/DiscreteMathCalculator-Linux-x64)
- [macOS ARM64](https://github.com/williamford35/DiscreteMathCalculator-macOS)
- [Windows x86-64](https://github.com/williamford35/DiscreteMathCalculator-Windows)

### Source Distributions

- [macOS ARM64 Source](https://github.com/williamford35/DiscreteMathCalculator-macOS-Source)
- [Windows x86-64 Source](https://github.com/williamford35/DiscreteMathCalculator-Windows-Source)

## Compatibility

An independent source build has been successfully
completed and tested on Ubuntu 22.04.5 LTS.

Other Linux distributions and versions have not been
independently tested.

## License

See the accompanying LICENSE file and third-party
license notices.

## All DiscreteMathCalculator Distributions

| Platform | Compiled Application | Source Code |
|---|---|---|
| macOS ARM64 | [Download](https://github.com/williamford35/DiscreteMathCalculator-macOS) | [Source](https://github.com/williamford35/DiscreteMathCalculator-macOS-Source) |
| Windows x86-64 | [Download](https://github.com/williamford35/DiscreteMathCalculator-Windows) | [Source](https://github.com/williamford35/DiscreteMathCalculator-Windows-Source) |
| Linux x86-64 | [Download](https://github.com/williamford35/DiscreteMathCalculator-Linux-x64) | [Source](https://github.com/williamford35/DiscreteMathCalculator-Linux-x64-Source) |
