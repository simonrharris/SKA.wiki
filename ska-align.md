# SKA align
The align subcommand allows reference-free alignment of split kmer files.

Running the command creates an alignment of the middle bases of all split kmers that are present in at least a proportion of the split kmer files. This proportion is defined by the user using the -p option and must be between 0 and 1. It should be noted that allowing split kmers that are only found in few samples to be included in the alignment may lead to the addition of noise. However, being too stringent can lose some signal, particularly in datasets which are more diverse.

## Usage
```
ska align [options] <split kmer files>

Options:
-h		Print this help.
-f <file>	File of split kmer file names. These will be added to or 
		used as an alternative input to the list provided on the 
		command line.
-k		Print aligned split kmers to file.
-o <file>	Prefix for output files. [Default = reference_free]
-p <float>	Minimum proportion of isolates required to possess a split 
		kmer for that kmer to be included in the alignment. 
		[Default = 0.9]
-s <file>	File of sample names to include in the alignment.
-v		Output variant only alignment. [Default = all sites]
```