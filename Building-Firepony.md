# Firepony build instructions

Firepony requires the following build-time dependencies:

- NVIDIA CUDA 7 toolkit
- gcc 4.9
- CMake 2.8
- GNU Make
- git
- zlib

## Generic build instructions

1 - Clone the Firepony source tree

`git clone https://github.com/broadinstitute/firepony.git`

2 - Create the CMake build tree

    cd firepony
    mkdir build
    cd build
    cmake ..

3 - Run make

`make -j8`

(Adjust the number of processes according to your system.)

## Building on Ubuntu 14.04

The NVIDIA CUDA toolkit can be installed with the following commands:

    wget http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1404/x86_64/cuda-repo-ubuntu1404_7.0-28_amd64.deb
    sudo dpkg -i cuda-repo-ubuntu1404_7.0-28_amd64.deb
    sudo apt-get update
    sudo apt-get install cuda-toolkit-7-0

As an alternative, installing via the generic .run file installer from NVIDIA will work as well.

Build-time dependencies can be installed by running:

    sudo apt-get install cmake make git zlib1g-dev python-software-properties

This installs everything except for gcc 4.9. To get the compiler installed, use the ubuntu-toolchain-r PPA:

    sudo apt-get install python-software-properties
    sudo add-apt-repository ppa:ubuntu-toolchain-r/test
    sudo apt-get update
    sudo apt-get install gcc-4.9 g++-4.9

Due to a quirk of the build system, gcc 4.9 must be set as the default compiler:

    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.9 20
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.9 20

At this point, you can clone the Firepony repository and build:

    git clone https://github.com/broadinstitute/firepony.git`
    cd firepony
    mkdir build
    cd build
    cmake ..
    make -j8

### Building on Ubuntu 12

The NVIDIA CUDA toolkit can be installed with the following commands:

    wget http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1204/x86_64/cuda-repo-ubuntu1204_7.0-28_amd64.deb
    sudo dpkg -i cuda-repo-ubuntu1204_7.0-28_amd64.deb
    sudo apt-get update
    sudo apt-get install cuda-toolkit-7-0

As an alternative, installing via the generic .run file installer from NVIDIA will work as well.

Install build-time dependencies:

    sudo apt-get install cmake make git zlib1g-dev python-software-properties

Install gcc 4.9 and set it as the default compiler for the system:

    sudo apt-get install python-software-properties
    sudo add-apt-repository ppa:ubuntu-toolchain-r/test
    sudo apt-get update
    sudo apt-get install gcc-4.9 g++-4.9
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.9 20
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.9 20

Clone the Firepony repository and prepare the build directory:

    git clone https://github.com/broadinstitute/firepony.git
    cd firepony
    mkdir build
    cd build

On Ubuntu 12, special CMake flags are required:

    cmake -DFORCE_TSX_OFF=1 ..
    make -j8
