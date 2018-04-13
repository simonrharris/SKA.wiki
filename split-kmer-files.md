# Split kmer files
Under construction!

## What is a split kmer?
A split kmer is simply two kmers separated by a single base. Searching for exact matches is extremely fast. Searching for split kmers retains this speed, but allows variation in the middle base. Therefore, single nucleotide polymorphisms can be quickly identified between files in cases where the flanking kmers are conserved.

## The split kmer file format
Split kmer files contain each unique split kmer identified within a fasta or fastq file. For fastq files, these have been filtered to attempt to remove noise caused by sequencing error (see [[ska fastq|ska fastq]] for details on filtering).

The first line of the split kmer file is a header that simply contains a hash symbol (#) followed by an integer. This is the split kmer length, k, which was used to create the file.

The rest of the file contains a large string. The first base of this string is the middle base of the first split kmer, and it will be followed by a string of 2k/3 ascii characters representing the split kmer itself. To save space and increase performance, the kmers are compressed by converting each trimer in the kmer into an ascii symbol. This is the reason that the kmer sizes used to create the split kmer files must be divisible by 3.