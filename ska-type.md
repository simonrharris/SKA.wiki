# SKA type
The type subcommand allows rapid typing of alleles for a set of loci. If a profile file is provided a combined typing profile can be identified, for example for MLST schemes.

## Input format

The input for the command is a query split kmer file (containing one or more samples), one or more multi-fasta files containing the alleles of a typing locus, and an optional file linking alleles to profiles.

Each locus fasta should have the following format
```
>abc_1
ACTGCTGC
>acc_2
ACTGCAGC
```
Where the string before the underscore (abc) is the name of the locus and the integer after the underscore (1,2,...,N) is the allele number. 

The profiles file should have the following format.

The first row should be a header row and all following rows represent a single profile.

Each row must be tab separated into columns. One column must be labelled "ST" in the header row, and this column should be the sequence type of each profile in the following rows. If a column is labelled "clonal_complex", this will be treated as information on the clonal complex of the sequence type, and not included as an allele. This column can be treated as free text but will not appear in the output. All other column headers are interpreted as locus names, and should match the locus names in the locus fasta files. For all rows following the header row, these columns must be filled with integers representing allele numbers and must correspond with the allele numbers in the appropriate locus fasta file.

### Example profiles input file format
```
ST	abc	def	ghi	jkl	mno	pqr	stu	clonal_complex
1	1	1	1	1	1	1	1	cc 1
2	2	1	5	2	1	1	2	cc 2
...
```

## Output format

## Usage

```
ska type [options] <locus fasta files>

Options:
-h		Print this help.
-f <file>	File of locus fasta file names. These will be added to or 
		used as an alternative input to the list provided on the 
		command line.
-p <file>	tab file containing profile information.
-q <file>	Query split kmer file. This can be a single kmer file.
```