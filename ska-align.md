# SKA align
The align subcommand allows reference-free alignment of split kmer files.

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