## Memory Usage

### Creating split kmer files from fasta files (ska fasta)

|Species | Accession Number | # Contigs | Genome Length | Memory Used
|------- |---------------- | ----------------- | ------------- | ----------
|*Staphylococcus aureus* | HE681097 | 1 | 2,832,299 | 197Mb
|*Campylobacter jejuni* | GCA_001879185.1 | 16 | 1,629,708 | 168Mb
|*Escherichia coli* | GCA_000703365.1 | 7 | 5,412,686 | 169Mb
*Listeria monocytogenes* | GCA_001257675.1 | 39 | 2,905,183 | 164Mb
*Salmonella enterica* | |  | 

### Creating split kmer files from fastq files (ska fastq)

Species | # Paired Files | Mean # Reads | Mean # Bases | Maximum Memory | Mean Memory
----------------------- |----|-------------| ---------------| -------|-------
*Staphylococcus aureus* | 65 | 1,608,999 | 223,069,930 | 595Mb | 378Mb
*Campylobacter jejuni* | 22 | 3,361,254 |  | 1,075Mb | 662Mb
*Escherichia coli* | 9 | 2,122,840 |  | 899Mb | 779Mb
*Listeria monocytogenes* | 31 | 3,554,013 | | 639Mb | 470Mb
*Salmonella enterica* | 23 | 3,665,520 |  | 1,050Mb | 725Mb

### Merging split kmer files (ska merge)

Species | # Files | Mean # kmers | Maximum Memory
------- |---------|------------| --------------
*Staphylococcus aureus* | 65 | 2,761,345 | 1,147Mb
*Campylobacter jejuni* | 22 | 1,680,619 | 154Mb
*Escherichia coli* | 9 | 5,116,311 | 794Mb
*Listeria monocytogenes* | 31 | 2,901,968 | 441Mb
*Salmonella enterica* | 23 | 4,660,457 | 743Mb

### Aligning samples from merged files (ska align)

Species | # samples | # kmers | Maximum Memory
------- |---------|------------| --------------
*Staphylococcus aureus* | 65 | 7,256,936 | 1,396Mb
*Campylobacter jejuni* | 22 | 2,702,560 | 176Mb
*Escherichia coli* | 9 | 5,265,848 |  153Mb
*Listeria monocytogenes* | 31 | 2,922,836 | 202Mb
*Salmonella enterica* | 23 | 4,966,894 | 192Mb

### Aligning samples from merged files against a reference (ska map)

Species | Reference | Reference Size | # samples | # kmers | Maximum Memory
------- |-----------|----------------| ----------|---------|------------
*Staphylococcus aureus* | HE681097 | 2.8Mb | 65 | 7,256,936 | 163Mb
*Campylobacter jejuni* | GCA_001879185.1 | 1.6Mb | 22 | 2,702,560 | 
*Escherichia coli* | GCA_000703365.1 | 5.4Mb | 9 | 5,265,848 |  
*Listeria monocytogenes* | GCA_001257675.1 | 2.9Mb | 31 | 2,922,836 | 
*Salmonella enterica* | | | 23 | 4,966,894 | 