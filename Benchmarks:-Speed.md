## Speed 
All timings based on a 2.1 GHz AMD Opteron Processor. Other processors have been shown to produce significantly faster results.

### Creating split kmer files from fasta files (ska fasta)

Species | Accession # | # Contigs | Total Length | Time Taken
------- |---------------- | ----------------- | ------------- | ----------
*Staphylococcus aureus* | HE681097 | 1 | 2,832,299 | 5.26336s
*Campylobacter jejuni* | GCA_001879185.1 | 16 | 1,629,708 | 2.69554s
*Escherichia coli* | GCA_000703365.1 | 7 | 5,412,686 | 10.0646s
*Listeria monocytogenes* | GCA_001257675.1 | 39 | 2,905,183 | 5.63315s
*Salmonella enterica* | |  | 

### Creating split kmer files from fastq files (ska fastq)

Species | # Paired Files | Mean # Reads | Mean # Bases | Maximum Time Taken | Mean Time Taken
----------------------- |----|-------------| ---------------| -------|-------
*Staphylococcus aureus* | 65 | 1,608,999 | 223,069,930 | 370.96 | 98.33s
*Campylobacter jejuni* | 22 | 3,361,254 |  | 438.17s | 271.35s
*Escherichia coli* | 9 | 2,122,840 |  | 266.39s | 145.21s
*Listeria monocytogenes* | 31 | 3,554,013 | | 362.34s | 184.29s
*Salmonella enterica* | 23 | 3,665,520 | | 239.31s | 118.14s

### Merging split kmer files (ska merge)

Species | # Files | Mean # kmers | Time Taken
------- |---------|------------| --------------
*Staphylococcus aureus* | 65 | 2,761,345 | 120.62s
*Campylobacter jejuni* | 22 | 1,680,619 | 29.962s
*Escherichia coli* | 9 | 5,116,311 | 41.0218s
*Listeria monocytogenes* | 31 | 2,901,968 | 44.3353s
*Salmonella enterica* | 23 | 4,660,457 | 54.3883s

### Aligning samples from merged files (ska align)

Species | # samples | # kmers | Time Taken
------- |---------|------------| --------------
*Staphylococcus aureus* | 65 | 7,256,936 | 37.3134s
*Campylobacter jejuni* | 22 | 2,702,560 | 10.2949s
*Escherichia coli* | 9 | 5,265,848 | 14.0635s
*Listeria monocytogenes* | 31 | 2,922,836 | 12.5877s
*Salmonella enterica* | 23 | 4,966,894 | 19.2441s

### Aligning samples from merged files against a reference (ska map)

Species | Reference | Reference Size | # samples | # kmers | Time Taken
------- |-----------|----------------| ----------|---------|------------
*Staphylococcus aureus* | HE681097 | 2.8Mb | 65 | 7,256,936 | 22.42s
*Campylobacter jejuni* | GCA_001879185.1 | 1.6Mb | 22 | 2,702,560 | 
*Escherichia coli* | GCA_000703365.1 | 5.4Mb | 9 | 5,265,848 |  
*Listeria monocytogenes* | GCA_001257675.1 | 2.9Mb | 31 | 2,922,836 | 
*Salmonella enterica* | | | 23 | 4,966,894 | 