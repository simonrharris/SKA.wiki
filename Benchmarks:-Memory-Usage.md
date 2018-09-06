## Memory Usage

### Creating split kmer files from fasta files (ska fasta)

Species | Accession Number | # Contigs | Genome Length | Memory Used
------- |---------------- | ----------------- | ------------- | ----------
*S. aureus* | HE681097 | 1 | 2,832,299 | 197Mb
*C. jejuni* | GCA_001879185.1 | 16 | 1,629,708 | 168Mb
*E. coli* | GCA_000703365.1 | 7 | 5,412,686 | 169Mb
*L. monocytogenes* | GCA_001257675.1 | 39 | 2,905,183 | 164Mb
*S. enterica* | GCA_000439415.1 | 2 | 4,808,805 | 173Mb

### Creating split kmer files from fastq files (ska fastq)

Species | # Paired Files | Mean # Reads | Mean # Bases | Max Memory | Mean Memory
----------------------- |----|-------------| ---------------| -------|-------
*S. aureus* | 65 | 1,608,999 | 223,069,930 | 595Mb | 378Mb
*C. jejuni* | 22 | 3,361,254 |  | 1,075Mb | 662Mb
*E. coli* | 9 | 2,122,840 |  | 899Mb | 779Mb
*L. monocytogenes* | 31 | 3,554,013 | | 639Mb | 470Mb
*S. enterica* | 23 | 3,665,520 |  | 1,050Mb | 725Mb

### Merging split kmer files (ska merge)

Species | # Files | Mean # kmers | Max Memory
------- |---------|------------| --------------
*S. aureus* | 65 | 2,761,345 | 1,147Mb
*S. aureus* outbreak | 45 |  | 424Mb
*C. jejuni* | 22 | 1,680,619 | 154Mb
*E. coli* | 9 | 5,116,311 | 794Mb
*L. monocytogenes* | 31 | 2,901,968 | 441Mb
*S. enterica* | 23 | 4,660,457 | 743Mb

### Aligning samples from merged files (ska align)

Species | # samples | # kmers | Max Memory
------- |---------|------------| --------------
*S. aureus* | 65 | 7,256,936 | 1,396Mb
*S. aureus* outbreak | 45 | 2,788,637 | 194Mb
*C. jejuni* | 22 | 2,702,560 | 176Mb
*E. coli* | 9 | 5,265,848 |  153Mb
*L. monocytogenes* | 31 | 2,922,836 | 202Mb
*S. enterica* | 23 | 4,966,894 | 192Mb

### Aligning samples from merged files against a reference (ska map)

Species | Reference | Reference Size | # samples | # kmers | Max Memory
------- |-----------|----------------| ----------|---------|------------
*S. aureus* | HE681097 | 2.8Mb | 65 | 7,256,936 | 163Mb
*S. aureus* outbreak | HE681097 | 2.8Mb | 45 | 2,788,637 | 179Mb
*C. jejuni* | GCA_001879185.1 | 1.6Mb | 22 | 2,702,560 | 182Mb
*E. coli* | GCA_000703365.1 | 5.4Mb | 9 | 5,265,848 | 179Mb
*L. monocytogenes* | GCA_001257675.1 | 2.9Mb | 31 | 2,922,836 | 177Mb
*S. enterica* |GCA_000439415.1 | 4.8Mb | 23 | 4,966,894 | 846Mb