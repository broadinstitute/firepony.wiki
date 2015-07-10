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

## Using Firepony

### GPU drivers

For systems with NVIDIA GPUs, the NVIDIA driver must be installed in order for Firepony to detect and use the GPUs. This is generally installed as part of the CUDA toolkit installer; if the toolkit is not present, the driver can be downloaded directly from the NVIDIA driver page.

A list of drivers for Linux is available at http://www.nvidia.com/object/unix.html

### Running Firepony

Firepony usage is very straightforward. As inputs, you'll need:

- An alignment file, in BAM or SAM format
- A reference file in FASTA format
- A SNP database file, in VCF or BCF format

The command line for Firepony using default settings should be:

    firepony -r reference.fa -s dbsnp.bcf input.bam > output.txt

Firepony will run the recalibration algorithm and print out the recalibration tables to the standard output, which should generally be redirected to a file. This table can be used as input to GATK -T PrintReads to apply the recalibration to the read file.

## Building from source

* [How to build Firepony](https://github.com/broadinstitute/firepony/wiki/Building-Firepony)
