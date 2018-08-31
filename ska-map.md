# SKA map
The map subcommand allows alignment of split kmer files to a reference fasta file. The output file will be a fasta file containing one or more sequences of the same length as the concatenated sequences in the reference fasta file. This allows split kmer files to be mapped either individually or in sets and then concatenated to form a multiple sequence alignment.
By default the reference sequence is not included in the output file, but it can be included using the -i flag.

## Usage
```
ska map [options] <split kmer files>

Options:
-a <file>	Map all bases of kmers (Default = just map middle base).
-h		Print this help.
-f <file>	File of split kmer file names. These will be added to or 
		used as an alternative input to the list provided on the 
		command line.
-k <int>	Split Kmer size. The kmer used for searches will be twice 
		this length, with the variable base in the middle. e.g. a 
		kmer of 15 will search for 31 base matches with the middle 
		base being allowed to vary. Must be divisible by 3. 
		Must be the same value used to create the kmer files. 
		[Default = 15]
-i		Include reference sequence in alignment.
-m		Map bases to repeats rather than making them N.
-o <file>	Output file prefix. [Default = mappedkmers]
-r <file>	Reference fasta file name. [Required]
-s <file>	File of sample names to include in the alignment.
-v	Output variant only alignment. [Default = all sites]
```