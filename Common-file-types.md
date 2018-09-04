# Split kmer files

## What is a split kmer?
A split kmer is simply two kmers separated by a single base. Searching for exact matches is extremely fast. Searching for split kmers retains this speed, but allows variation in the middle base. Therefore, single nucleotide polymorphisms can be quickly identified between files in cases where the flanking kmers are conserved.

## The split kmer file format
Split kmer files contain each unique split kmer identified within a fasta or fastq file. For fastq files, these have been filtered to attempt to remove noise caused by sequencing error (see [[ska fastq|ska fastq]] for details on filtering).

The first line of the split kmer file is a header that simply contains a hash symbol (#) followed by an integer. This is the split kmer length, k, which was used to create the file.

The rest of the file contains a large string. The first base of this string is the middle base of the first split kmer, and it will be followed by a string of 2k/3 ascii characters representing the split kmer itself. To save space and increase performance, the kmers are compressed by converting each trimer in the kmer into an ascii symbol. This is the reason that the kmer sizes used to create the split kmer files must be divisible by 3.

# Common Input File Types

## Fasta/fastq files
SKA fasta and SKA alleles can create split kmers from [fasta](https://en.wikipedia.org/wiki/FASTA_format) files, while SKA fastq can create them from [fastq](https://en.wikipedia.org/wiki/FASTQ_format) files. SKA annotate, SKA map and SKA type also take fasta files as input.

## File of file names
Many of the SKA subcommands allow input of a list of split kmer files in a file of file names. This is simply a file containing a white-space separated list of split kmer file locations.

## File of sample names
As with the file of file names, many SKA subcommands provide the option to restrict the analysis to a set of samples listed in a file containing a white-space separated list of sample names. This is particularly useful for analysing a subset of samples in a merge split kmer file contianing a large number of samples. SKA distance also outputs clusters in this format in files called <prefix>.cluster.<cluster number>.txt.