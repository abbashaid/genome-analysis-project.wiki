### Nanopore Assembly with Flye

For assembly of the nanopore reads, we used Flye a de novo assembler for long reads.

#### Flye Statistics

|   Variable   |  Value  |
|--------------|---------| 
|Total length  | 16931798|
|Fragments     |       48|
|Fragments N50 |  2069005|
|Largest frg   |  4646231|
|Scaffolds     |        0|
|Mean coverage |      578|

The longest contig size of 4.65 Mb and high N50 size of 2 Mb indicates a strong assembly quality. The very high mean coverage value also suggests extreme deep sequencing, which can help with error correction and assembly completeness.

### Assembly Polishing with Illumina Reads
The short illumina reads were then used to polish the genome assembly from the nanopore reads. The reads were mapped onto the reference genome using the BWA aligner, and then polished through Pilon.  Illumina sequencing provides short reads (typically 50–300 bp) with very high base accuracy (error rates usually <0.1%). These reads are ideal for correcting small-scale errors like single nucleotide mismatches on the nanopore genome assembly, which has a high error rate due to the limitations of the long-read sequencing technology Oxford Nanopore.

### Assembly Quality Evaluation with BUSCO and Quast
The Assembly was then evaluated using busco and quast. 

|   Result                           | Value | Percentage |
|------------------------------------|-------|------------|
|Total BUSCO groups searched         | 425   | -          |
|Complete BUSCOs (C)                 |     43| 10.1%      |
|Complete and single-copy BUSCOs (S) |     37| 8.7%       |
|Complete and duplicated BUSCOs (D)  |     6 | 1.4%       |
|Fragmented BUSCOs (F)               |      1| 0.2%       |
|Missing BUSCOs (M)                  |    381| 89.7%      |

C:10.1%[S:8.7%,D:1.4%],F:0.2%,M:89.7%,n:425
        43      Complete BUSCOs (C)
        37      Complete and single-copy BUSCOs (S)
        6       Complete and duplicated BUSCOs (D)
        1       Fragmented BUSCOs (F)
        381     Missing BUSCOs (M)
        425     Total BUSCO groups searched
