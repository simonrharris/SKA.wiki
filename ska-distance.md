# SKA distance
The distance subcommand allows calculation of pairwise distances between split kmer files and clustering based user-defined SNP and identity cutoffs.

## Distance output columns

Column | Description
------ | ------------------------------------------------
File 1 | The name of the first split kmer file being compared
File 2 | The name of the first split kmer file being compared
Matches | Number of split kmers found in both files where the middle base is an A, C, G or T and matches between files
Mismatches | Number of split kmers found in only one of the files
SNPs | Number of split kmers found in both files where the middle base is an A, C, G or T but differs between files
Ns | Number of split kmers found in both files where the middle base is an N in at least one of the files

## Cluster output columns

Column | Description
------ | ---------------------------------------------
File | The name of the split kmer file
Cluster | An index for the cluster containing the file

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