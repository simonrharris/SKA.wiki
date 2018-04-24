# SKA distance
The distance subcommand allows calculation of pairwise distances between split kmer files and clustering based on a SNP and identity cutoffs.



## Usage
```
ska distance [options] <split kmer files>

Options:
-c <file>	Clusters output file name (tsv format).
-d <file>	Distances output file name (tsv format).
-h		Print this help
-f <file>	File of split kmer file names. These will be added to or 
		used as an alternative input to the list provided on the 
		command line.
-i <float>	Identity cutoff for defining clusters. Isolates will be 
		clustered if they share at least this proportion of the 
		kmers ot the isolate with fewer kmers and pass the SNP 
		cutoff.
-s <int>	SNP cutoff for defining clusters. Isolates will be clustered 
		if they are separated by fewer than this number of SNPs and 
		pass the identity cutoff
```