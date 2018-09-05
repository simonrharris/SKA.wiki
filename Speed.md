## Speed (timings based on a 2.1 GHz AMD Opteron Processor)

### Creating split kmer files from fasta files

Species | Accession # | # Contigs | Total Length | Time Taken
------- |---------------- | ----------------- | ------------- | ----------
*Staphylococcus aureus* | HE681097 | 1 | 2832299 | 5.26336s
*Campylobacter jejuni* | GCA_001879185.1 | 16 | 1629708 | 2.69554s
*Escherichia coli* | GCA_000703365.1 | 7 | 5412686 | 10.0646s

### Creating split kmer files from fastq files

Species | # Paired Files | Mean # Reads | Mean # Bases | Mean Time Taken Per Pair Of Files | Maximum Time Taken
----------------------- |----|-------------| ---------------| -------|-------
*Staphylococcus aureus* | 65 | 1,608,999 | 223,069,930 | 91.39s |
*Campylobacter jejuni* | 22 | 3,361,254 |  | 271.35s | 438.17s
*Escherichia coli* | 9 | 2,122,840 |  | 145.21s | 266.39s