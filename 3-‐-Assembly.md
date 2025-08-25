### Nanopore Assembly with Flye

For assembly of the nanopore reads, we used Flye, a de novo assembler for long reads.

#### Flye Statistics

|   Variable   |  Value  |
|--------------|---------| 
|Total length  | 16931798|
|Contigs |       48|
|Contigs N50 |  2069005|
|Largest frg   |  4646231|
|Scaffolds     |        0|
|Mean coverage |      578|

The longest contig size of 4.65 Mb and high N50 size of 2 Mb indicates a strong assembly quality. The very high mean coverage value also suggests extreme deep sequencing, which can help with error correction and assembly completeness.

### Assembly Polishing with Illumina Reads
The short illumina reads were then used to polish the genome assembly from the nanopore reads. The reads were mapped onto the reference genome using the BWA aligner, and then polished through Pilon.  Illumina sequencing provides short reads (typically 50–300 bp) with very high base accuracy (error rates usually <0.1%). These reads are ideal for correcting small-scale errors like single nucleotide mismatches on the nanopore genome assembly, which has a high error rate due to the limitations of the long-read sequencing technology Oxford Nanopore.

### Assembly Quality Evaluation with BUSCO and Quast
#### BUSCO
The Assembly was then evaluated using BUSCO with the Viridiplantae lineage as it was also used in the original paper
##### Result
|   Result                           | Value | Percentage |
|------------------------------------|-------|------------|
|Total BUSCO groups searched         | 425   | -          |
|Complete BUSCOs (C)                 |     43| 10.1%      |
|Complete and single-copy BUSCOs (S) |     37| 8.7%       |
|Complete and duplicated BUSCOs (D)  |     6 | 1.4%       |
|Fragmented BUSCOs (F)               |      1| 0.2%       |
|Missing BUSCOs (M)                  |    381| 89.7%      |

The complete busco percentage appears to be really low, which is to be expected as we are running this experiment only on a single chromosome (Chromosome 3) instead of the entire genome .

##### Assembly Statistics

|   Statistic        | Value   | 
|--------------------|---------|
|Number of scaffolds | 48      |
|Number of contigs   |     48  |
|Total length        | 16992090|
|Percent gaps        | 0.000%  |
|Scaffold N50        |  2 MB   |
|Contigs N50         |  2 MB   |

The total length of ~17 Mb appears to be very small for a plant genome. The scaffold continuity is good, but not meaningful if the content is still not complete. The low number of contigs identifies the assembly as contiguous. No percentage gaps present in the assembly implies no scaffolding.

#### QUAST

|   Statistic        | Value   | 
|-------------------|----------|
|Total length       | 16992090   |
|contigs (>= 0 bp)  | 48 |
|Number of contigs  | 48  |
|Largest contig     | 4655380|
|N50                | 2073012    |
|N75                | 1264877 |
| L50               | 3 |
|GC (%)             |  41.93   |