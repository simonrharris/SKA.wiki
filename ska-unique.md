# SKA unique
The unique subcommand allows the identification of kmers that are unique to a particular set of split kmer files (the ingroup). This is done by providing a file containing the filenames of these kmer files using the -i flag. The -f flag is used to provide a second file of filenames containing an outgroup set of split kmer files. The output split kmer file will include all kmers that were present in a minimum proportion (defined with the -p flag) of the ingroup split kmer files, but not found in any of the outgroup split kmer files.

If this method is used to define kmers unique to a set of outbreak isolates, the output split kmer file, containing the unique kmers associated with the outbreak, can be used as the input query file in [[ska compare|ska compare]] to rapidly identify if a new isolate is a member of the outbreak.

## Usage
```
ska unique [options]

Options:
-f <file>	File of outgroup split kmer file names. Kmers from these 
		files will be removed from the set found in the ingroup files.
-h		Print this help
-i <file>	File of ingroup split kmer file names. Unique kmers found 
		in these files will be retained.
-o <file>	Output file name [Default = unique.kmers]
-p <float>	Minimum proportion of ingroup isolates required to possess a 
		split kmer for that kmer to be retained. [Default = 0.9]
```