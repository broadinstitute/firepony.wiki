# Firepony

Firepony is a C++/CUDA implementation of the GATK BaseRecalibrator algorithm.

## Binary installation instructions

Ubuntu and Debian packages for various operating system versions are available at http://packages.shadau.com/debian/

Quick install instructions for Ubuntu/Debian-based systems:

    # make sure add-apt-repository is installed
    sudo apt-get install software-properties-common

    # the following line is required only on Ubuntu 12 and 14 systems
    sudo add-apt-repository ppa:ubuntu-toolchain-r/test

    # add the firepony repository and key
    sudo add-apt-repository http://packages.shadau.com/debian
    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-key 285514D704F4CDB7

    # install firepony
    sudo apt-get update
    sudo apt-get install firepony


## Building from source

* [How to build Firepony](https://github.com/broadinstitute/firepony/wiki/Building-Firepony)

## Using Firepony

* [How to run Firepony](https://github.com/broadinstitute/firepony/wiki/Using-Firepony)
