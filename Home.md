[[https://github.com/simonrharris/SKA/blob/master/images/ska.png|alt=SKA]]
## Introduction

SKA (Split Kmer Analysis) is a toolkit for prokaryotic (and small, haploid eukaryotic) DNA sequence analysis using split kmers. A split kmer is a pair of kmers in a DNA sequence that are separated by a single base. Split kmers allow rapid comparison and alignment of conserved, small genomes. SKA can produce split kmer files from fasta format assemblies or directly from fastq format read sequences, align them with or without a reference sequence and provide various comparison and summary statistics. Currently all testing has been carried out on high-quality Illumina read data, so results for other platforms may vary.

Compared with most read-mapping or assembly-based approaches for identifying genomic variation, SKA is simple to use, fast, memory efficient (for good quality data from small genomes) and requires relatively little disk space. It also provides an accurate reference-free alignment approach for closely-related bacterial genomes that could aid outbreak investigations where no close reference genome is available. SKA relies on no dependencies other than gnu make and a version of g++ which supports C++11.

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

## Speed (timings based on a 3.5 GHz Intel Core i7 iMac Pro)
Creation of split kmers files from fasta files takes a few seconds for bacterial genomes:

Species | Accession Number | Number of Contigs | Genome Length | Time Taken
------- |---------------- | ----------------- | ------------- | ----------
*Staphylococcus aureus* | HE681097 | 1 | 2832299 | 2.93064s
*Campylobacter jejuni* | GCA_001879185.1 | 16 | 1629708 | 1.73082s
*Escherichia coli* | GCA_000703365.1 | 7 | 5412686 | 6.11423s


## Memory usage

## File sizes

## Subcommands

SKA includes several subcommands to carry out a number of different analysis tasks.
* [[align|ska align]]: Create a reference-free alignment of a set of split kmer files
* [[compare|ska compare]]: Print comparison statistics for a query split kmer file against a set of subject split kmer files
* [[fasta|ska fasta]]: Create a split kmer file from a fasta file
* [[fastq|ska fastq]]: Create a split kmer file from one or two fastq files
* [[map|ska map]]: Align a set of split kmer files against a reference fasta file
* [[summary|ska summary]]: Print some summary statistics for a set of split kmer files
* [[weed|ska weed]]: Remove split kmers from a split kmer file if they are present in a second split kmer file. This is useful for excluding split kmers that match mobile genetic elements, contaminants or adaptor sequences
