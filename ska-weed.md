# SKA weed
The weed subcommand allows kmers to be removed (or weeded) from split kmer files. This allows removal of kmers found in DNA sequences that may cause problems for downstream analysis such as mobile genetic elements, DNA from contaminants or adapter sequences.

When using the split kmer files for mapping against a reference, this approach can be used to 'mask' regions of the reference genome.

## Usage
```
ska weed [options] <split kmer file>

Options:
-h		Print this help
-o		Output file name [Default = weeded.kmers]
-w		Name of kmer file containing kmers to weed [Required]
```