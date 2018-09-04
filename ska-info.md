# SKA info
The info subcommand prints some summary statistics for one or more split kmer files.

The output can be in a verbose or tabulated (using -t flag) format.

## Output columns in tabulated format

Column | Description
------ | ------------------------------------------------
File| The name of the split kmer file
Kmers Size | The kmer size in the file
\# samples | Number of samples in the file
\# kmers | Number of kmers in the file
\# sample patterns | Number of sample patterns in the file

## Usage

```
ska info [options] <split kmer files>

Options:
-h		Print this help.
-f <file>	File of split kmer file names. These will be added to or 
		used as an alternative input to the list provided on the 
		command line.
-t		Print tabulated output.
```