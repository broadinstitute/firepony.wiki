# GPU drivers

For systems with NVIDIA GPUs, the NVIDIA driver must be installed in order for Firepony to detect and use the GPUs. This is generally installed as part of the CUDA toolkit installer; if the toolkit is not present, the driver can be downloaded directly from the NVIDIA driver page.

A list of drivers for Linux is available at http://www.nvidia.com/object/unix.html

# Using Firepony

Firepony usage is very straightforward. As inputs, you'll need:

- An alignment file, in BAM or SAM format
- A reference file in FASTA format
- A SNP database file, in VCF or BCF format

The command line for Firepony using default settings should be:

    firepony -r reference.fa -s dbsnp.bcf input.bam > output.txt

Firepony will run the recalibration algorithm and print out the recalibration tables to the standard output, which should generally be redirected to a file. This table can be used as input to GATK -T PrintReads to apply the recalibration to the read file.
