# SKA summary
The summary subcommand prints some summary statistics for a set of [[split kmer files|split kmer files]].

## Output columns

Column | Description
------ | ------------------------------------------------
File   | The name of the split kmer file being summarised
Kmer size | The split kmer size used to create the file
Total kmers | Total number of distinct kmers in the file
As | Number of split kmers with an A as the middle base
Cs | Number of split kmers with an C as the middle base
Gs | Number of split kmers with an G as the middle base
Ts | Number of split kmers with an T as the middle base
Ns | Number of split kmers with an N as the middle base
Others | Number of split kmers with any other letter as the middle base
GC Content | The GC content of the middle base of all split kmers

## Using SKA summary to QC split kmer files
The summary subcommand is useful for QC purposes. You would expect the number of split kmers in each kmer file to be approximately the length of the genome or slightly higher. If the number of split kmers is much lower than the expected genome size, then the sequence data may not be of high enough quality or at high enough depth for the default settings. If the number of split kmers is much larger than the expected then you may have contamination in your sequencing data, or your data may be of low quality. Similarly, you would expect the GC content of the middle base of the split kmers to be representative of the species being sequenced.

## Usage
```
ska align [options] <split kmer files>

Options:
-h		Print this help
-o		Output file name [Default = reference_free.aln]
-p <float>	Minimum proportion of isolates required to possess a split 
		kmer for that kmer to be included in the alignment. 
		[Default = 0.1]
```