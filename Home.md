# Firepony

Firepony is a C++/CUDA implementation of the GATK BaseRecalibrator algorithm.

## Binary installation instructions

Binary packages for various operating system versions are available at http://packages.shadau.com/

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

Quick install instructions for CentOS 7 and Fedora 21:

    # Obtain the correct repo file for your operating system version
    # CentOS 7:
    sudo curl http://packages.shadau.com/rpm/centos-7/packages.shadau.com.repo > /etc/yum.repos.d/packages.shadau.com.repo
    # Fedora 21:
    sudo curl http://packages.shadau.com/rpm/centos-7/packages.shadau.com.repo > /etc/yum.repos.d/packages.shadau.com.repo

    # Install the package with yum
    sudo yum install firepony

## Using Firepony

### GPU acceleration

GPU acceleration is automatically enabled on supported systems. An NVIDIA GPU (Kepler or higher) with at least 4GB of memory is required. Multiple GPUs are supported and will be enabled automatically.

Note that the NVIDIA driver must be installed in order for Firepony to detect and use the GPUs. This is generally installed as part of the CUDA toolkit installer; if the toolkit is not present, the driver can be downloaded directly from the NVIDIA driver page.

A list of drivers for Linux is available at http://www.nvidia.com/object/unix.html

### Running Firepony

Firepony usage is very straightforward. As inputs, you'll need:

- An alignment file, in BAM or SAM format
- A reference file in FASTA format
- A SNP database file, in VCF or BCF format

The command line for Firepony using default settings should be:

    firepony -r reference.fa -s dbsnp.bcf -o recal_tables.txt input.bam

Firepony will run the recalibration algorithm and write the recalibration tables to recal_tables.txt. This file can be used as input to GATK -T PrintReads to apply the recalibration to a BAM/SAM file.

## Building from source

* [How to build Firepony](https://github.com/broadinstitute/firepony/wiki/Building-Firepony)
