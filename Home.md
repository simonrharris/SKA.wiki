[[https://github.com/simonrharris/SKA/blob/master/images/ska.png|alt=SKA]]
## Introduction

SKA (Split Kmer Analysis) is a toolkit for prokaryotic (and any other small, haploid) DNA sequence analysis using split kmers. A split kmer is a pair of kmers in a DNA sequence that are separated by a single base. Split kmers allow rapid comparison and alignment of conserved, small genomes, so are particularly suited for bacterial pathogen surveillance or outbreak investigations.  SKA can produce split kmer files from fasta format assemblies or directly from fastq format read sequences, align them with or without a reference sequence, compute pairwise distances, identify clusters and provide various comparison and summary statistics. Currently all testing has been carried out on high-quality Illumina read data, so results for other platforms may vary.

Compared with most read-mapping or assembly-based approaches for identifying genomic variation, SKA is simple to use, [[fast|Speed]], [[memory efficient|Memory Usage]] (for good quality data from small genomes) and requires relatively little [[disk space for file storage|File Sizes]]. It also provides methods for isolate clustering and an accurate reference-free alignment approach for closely-related bacterial genomes that could aid outbreak investigations where no close reference genome is available. SKA relies on no dependencies and simply requires GNU make and a version of g++ which supports C++11.

## Installation
Please see the [readme](https://github.com/simonrharris/SKA) from the SKA github repository for installation instructions.

## Synopsis
Create split kmer files for a set of paired fastq files for a number of DNA samples
```
ska fastq -o sample1.kmers sample1_1.fastq.gz sample1_2.fastq.gz
ska fastq -o sample2.kmers sample2_1.fastq.gz sample2_2.fastq.gz
ska fastq -o sample3.kmers sample3_1.fastq.gz sample3_2.fastq.gz
```
Print a brief summary of the split kmer files to check that they are consistent with the species you were sequencing
```
ska summary sample1.kmers sample2.kmers sample3.kmers
```
Compare split kmers in sample 1 with those in samples 2 and 3
```
ska compare -q sample1.kmers sample2.kmers sample3.kmers
```
Calculate pairwise distances of the three samples and assign them to clusters based on a 25 SNP cutoff and a minimum split kmer identity of 95%
```
ska distance -c clusters.tsv -d distances.tsv -s 25 -i 0.95 sample1.kmers sample2.kmers sample3.kmers
```
Produce a reference-free alignment of split kmers from the three samples
```
ska align -o reference_free.aln sample1.kmers sample2.kmers sample3.kmers
```
Create a split kmer file for mobile elements from a reference genome
```
ska fasta -o MGE.kmers MGE.fasta
```
Weed out the MGE split kmers from each of the sample split kmer files
```
ska weed -o sample1.kmers.weeded sample1_1.kmers
ska weed -o sample2.kmers.weeded sample2_1.kmers
ska weed -o sample3.kmers.weeded sample3_1.kmers
```
Align the weeded kmer files against the reference genome
```
ska map -o reference.aln -r reference.fasta sample1.kmers.weeded sample2.kmers.weeded sample3.kmers.weeded
```
Identify split kmers that are unique to samples 2 and 3 (assuming that they are more similar than either is to sample 1). For this you require a file containing the names of the ingroup split kmer files (sample2.kmers and sample 3.kmers) and a file containing the names of the outgroup split kmer files (sample1.kmers)
```
ska unique -o unique.kmers -f outgroup.fofn -i ingroup.fofn
```
Quickly assess if new samples contains those unique kmers (i.e. seem to be related to samples 2 and 30)
```
ska compare -q unique.kmers sample4.kmers sample5.kmers sample6.kmers
```

## Subcommands

SKA includes several subcommands to carry out a number of different analysis tasks.
* [[align|ska align]]: Create a reference-free alignment of a set of split kmer files
* [[alleles|ska alleles]]: Create a merged split kmer file for all sequenes in one or more multifasta files
* [[annotate|ska annotate]]: Locate/annotate split kmers in a reference fasta/gff file
* [[compare|ska compare]]: Print comparison statistics for a query split kmer file against a set of subject split kmer files
* [[distance|ska distance]]: Calculate pairwise distances and cluster isolates from a set of split kmer files
* [[fasta|ska fasta]]: Create a split kmer file from one or more fasta files
* [[fastq|ska fastq]]: Create a split kmer file from one or more fastq files
* [[info|ska info]]: Print some information about one or more kmer files
* [[map|ska map]]: Align one or more split kmer files against a reference fasta file
* [[merge|ska merge]]: Merge multiple split kmer files into a single file
* [[summary|ska summary]]: Print some summary statistics for one or more split kmer files
* [[type|ska type]]: Type split kmer files using a set of allele fasta files and a profile file
* [[unique|ska unique]]: Extract split kmers that are unique to a subset of samples
* [[version|ska version]]: Just print the version and citation for SKA
* [[weed|ska weed]]: Remove split kmers from a split kmer file if they are present in a second split kmer file. This is useful for excluding split kmers that match mobile genetic elements, contaminants or adaptor sequences
