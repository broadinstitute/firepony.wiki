# Using Firepony

Firepony usage is very straightforward. As inputs, you'll need:

- An alignment file, in BAM or SAM format
- A reference file in FASTA format
- A SNP database file, in VCF or BCF format

The command line for Firepony using default settings should be:

    firepony -r reference.fa -s dbsnp.vcf input.bam > output.txt

Firepony will run the recalibration algorithm and print out the recalibration tables to the standard output, which should generally be redirected to a file. This table can be used as input to GATK -T PrintReads to apply the recalibration to the read file.

## BCF format

BCF is a binary version of VCF that is much more efficient to load. This format is implemented by Gamgee and not in wide use, so Firepony ships with a conversion tool that can generate BCF files from VCF.

To generate a BCF from a VCF, use:

    firepony-vcf-convert input.vcf output.bcf
