# SKA weed
The weed subcommand allows kmers to be removed (or weeded) from split kmer files. This allows removal of kmers found in DNA sequences that may cause problems for downstream analysis such as mobile genetic elements, DNA from contaminants or adapter sequences.

When using the split kmer files for mapping against a reference, this approach can be used to 'mask' regions of the reference genome.

## Usage

```
ska weed [options] <split kmer files>

Options:
-f <file>	File of split kmer file names. These will be added to or 
		used as an alternative input to the list provided on the 
		command line.
-h		Print this help.
-i <file>	Name of kmer file containing kmers to be weeded. [Required]
-m <int>	Minimum number of samples required to possess a split
		kmer for that kmer to be retained. [Default = 0]
-M <int>	Maximum number of samples required to possess a split
		kmer for that kmer to be retained. 0 = No maximum. [Default = 0]
-p <float>	Minimum proportion of samples required to possess a split
		kmer for that kmer to be retained. [Default = 0.0]
-P <float>	Maximum proportion of samples required to possess a split
		kmer for that kmer to be retained. [Default = 1.0]
```