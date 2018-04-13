# SKA fastq
The fastq subcommand creates a [[split kmer file|split kmer files]] from one or two fastq files.

## Usage
```
ska fastq [options] <fastq files>

Options:
-h		Print this help
-c <float>	Coverage cutoff. Kmers with coverage below this value will 
		be discarded. [Default = 8]
-f <float>	File coverage cutoff. Kmers with coverage below this value 
		in any of the fastq files will be discarded. [Default = 4]
-k <float>	Split Kmer size. The kmer used for searches will be twice 
		this length, with the variable base in the middle. e.g. a 
		kmer of 15 will search for 31 base matches with the middle 
		base being allowed to vary. Must be divisible by 3. 
		[Default = 15]
-m <float>	Minimum allowable minor allele frequency. Kmer alleles below 
		this frequency will be discarded [Default = 0.2]
-o		Output file name [Default = fastq.kmers]
-q <float>	Quality filter for fastq files. No kmers will be created 
		from sequence including quality scores below this cutoff. 
		[Default = 30]
```