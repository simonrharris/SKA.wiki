# SKA summary
The summary subcommand prints some summary statistics for a set of [[split kmer files|split kmer files]].

## Output columns
*File
*Kmer size
*Total kmers
*As
*Cs
*Gs
*Ts
*Ns
*Others
*GC Content

## Notes
You would expect the number of split kmers in each kmer file to be approximately the length of the genome or slightly higher. If the number of split kmers is much lower than the expected genome size, then the sequence data may not be of high enough quality or at high enough depth for the default settings. If the number of split kmers is much larger than the expected 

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