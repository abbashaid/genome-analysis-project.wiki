
## Paper
Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses (Paper 4)

## Project Plan
### Timeline
| Step 							| Day  | Time | Software/Tools |
| - | - | - | -  |
| Data collection and organization 			| 09/4 | 1h | |
| Data quality Control					| 09/4 | 3 h | FastQC + Trimmomatic |
| Genome DNA Assembly	  				| 10/4 | 15 h | Flye |
| Genome DNA Polishing with Illumina Reads	| 10/4 | 15 h | Pilon |
| Genome DNA Assembly Quality Assessment		| 10/4 | 15h | RepeatMasker + RepeatModeler |
| Genome Assembly Scaffolding 				| 27/4 | 1.5 h | Yahs |
| Assembly quality assessment with Busco and Quast	| 10/4 | 0.75 h| Busco and Quast |
| Structural and functional annotation			| 24/4 | 2 h | eggNOGmapper  |
| RNA Mapping Alignment 				| 24/4 | 1 h | BWA |
| Protein Clustering 					| 28/4 | 1.5 h |  Orthofinder |
| Differential Expression with featureCounts 		| 19/5 | 14 h | featureCounts |
| Compiling Results on to the Wiki Page			| 25/5 | 6 h |   |

### Data Quality Control
We will load chromosome 3 and check quality with FastQC, trim it, and then check its quality again using FastQC

### Protein Clustering
Clustered the proteomes of N. japonicum with those of the other 10 published moss genomes (i.e., S. magellanicum, Sphagnum fallax, P. patens, S. caninervis, Ceratodon purpureus, Pohlia nutans, Fontinalis antipyretica, Entodon seductrix, Hypnum curvifolium, and Calohypnum plumiforme)

## Reference
Zhou, X., Peng, T., Zeng, Y., Cai, Y., Zuo, Q., Zhang, L., Dong, S., & Liu, Y. 2023. Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses. Frontiers in Plant Science 14: 1271357; https://doi.org/10.3389/fpls.2023.1271357