
## Paper
Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses (Paper 4)

## Project Plan
- Reads preprocessing: trimming + quality check (before and after)
- Genome assembly of Nanopore reads.
- Polish the assembly with Illumina reads
- Assembly quality assessment with Busco and Quast
- Structural and functional annotation
- Differential expression analysis (including different comparisons

- Step 1:
Data quality check using FastQC
- Step 2:
Genome Assembly using repeat masker

| Step 							| Date | Time | Software/Tools |
| - | - | - | -  |
| Data collection and organization 			| 09/4 | 1h | |
| Data quality Control					| 09/4 | 2.5 h | FastQC + Trimmomatic |
| Genome DNA Assembly	  				| 10/4 | 15h | Pilon, RepeatMasker |
| Assembly quality assessment with Busco and Quast	| | |
| Gene Annotation 					|    | | BRAKER |
| Binning with Metabat	 				|	| Metabat |
| Differential Expression with featureCounts 		|    | 12 h |
| Mapping Allignment 					|    | | BWA |
| Genome Assembly Scaffolding 				|    | 1.5 h | Yahs |
| Protein Clustering 					| 28/4 | 1.5h |  Orthofinder |

## Data Quality Control
We will load chromosome 3 and check 

## Protein Clustering
clustered the proteomes of N. japonicum with those of the other 10 published moss genomes (i.e., S. magellanicum, Sphagnum fallax, P. patens, S. caninervis, Ceratodon purpureus, Pohlia nutans, Fontinalis antipyretica, Entodon seductrix, Hypnum curvifolium, and Calohypnum plumiforme)

