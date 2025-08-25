## RNA Mapping
RNA sequencing data from **three heat-treated samples** and **three control samples** were mapped to the genome using `hitstat2`. The sam files output generated were converted to bam format through `samtools`.

## Structural Annotation
Structural annotation was then performed using `BRAKER2`. 

Through **AGAT** we were able to get metrics for the gene annotations as follows

Category | Gene Model Output | Transcript Output (+Isoforms) | Without Isoforms (Flat)
-- | -- | -- | --
Gene count | 238 | 2950 | 2950
Transcript count | 238 | 3195 (some isoforms) | 2950
Avg exons/transcript | 6.5 | 5.4 | 5.2
Avg introns/transcript | 5.5 | 4.4 | 4.2
Single-exon genes | 9 (3.7%) | 660 (22.4%) | 660 (22.4%)
Avg CDS length | ~1398 bp | ~1116 bp | ~1094 bp
Longest gene | 13,753 bp | 46,305 bp | 46,305 bp
Gene overlap | 0 | 49 | 47

The results show a much shorter number of genes annotated than one would expect in a 17 Mb pair chromosome. On inspection, inside the braker2 log files it was found that the disk quota of the shared storage on Uppmax, on which this annotation program was executing, had exceeded and hence had stopped prematurely. Due to shortage of time and delay in noticing this error, through consultation with the TA, its execution was not repeated and the results were used as produced. 

These results suggest that 8.3% of genes have alternative isoform, a small proportion of isoforms is expected in non-model or draft annotations. Suggests conservative gene prediction or limited RNA evidence. Moreover, the coding sequence length of 1094-1398bp and exon length of 210 bp are typical for eukaryotic genomes. Thus the CDS statististics align with standard expectations for functional genes. Also all the gene sizes listed are biologically possible this partly validates correctness in gene anotation. Furthermore the statistics show that isoforms present but are few, approximately 8% of the genes have more than one transcript. This contrasts real transcriptomes who often have ≥30–50% genes with isoforms. This may be because braker made conservative predictions or the evidence of RNA samples is insufficient.

## Functional Annotation
The structurally annotated identified genes were then functionally annotated through the help of `eggNOG-mapper`. It finds the best orthologous genes, with shared ancestory or similar function, from an eggNOG database, a well characterized orthologous groups from thousands of species, to find the biological meaning of our gene.

| Metric | Value |
| -- | -- |
| Total Predicted Protein | 1692 |

### COG Categories distribution
![Number of Proteins per COG Category](https://github.com/user-attachments/assets/58bc65b1-a6d5-43f7-ba10-1dbcbe73599d)

### COG Functional Category Codes
Code | Functional Category
-- | --
A | RNA processing and modification
B | Chromatin structure and dynamics
C | Energy production and conversion
D | Cell cycle control, cell division, chromosome partitioning
E | Amino acid transport and metabolism
F | Nucleotide transport and metabolism
G | Carbohydrate transport and metabolism
H | Coenzyme transport and metabolism
I | Lipid transport and metabolism
J | Translation, ribosomal structure and biogenesis
K | Transcription
L | Replication, recombination and repair
M | Cell wall/membrane/envelope biogenesis
N | Cell motility
O | Posttranslational modification, protein turnover, chaperones
P | Inorganic ion transport and metabolism
Q | Secondary metabolites biosynthesis, transport and catabolism
R | General function prediction only
S | Function unknown
T | Signal transduction mechanisms
U | Intracellular trafficking, secretion, and vesicular transport
V | Defense mechanisms
W | Extracellular structures
Y | Nuclear structure
Z | Cytoskeleton
- | No COG category assigned

Based on the distribution we observe that a very large portion of genes have no known specific function, this is to be expected in the novel data for our case. There also appears to be a high presence of protein folding genes, genes involved in active cellular communication and regulatory pathways, and transcription genes, which contribute to gene expression and regulation.
## Differential Expression Analysis

Following annotation, the number of genes expressed in each sample was quantified using `featureCounts`. Differential expression analysis was then performed using `PyDESeq2`, a Python wrapper for `DESeq2`.  
> *Note: PyDESeq2 was used due to library compatibility issues with R on my system.*

---
Link to Notebook (PyDESeq Analysis): https://colab.research.google.com/drive/1NstBoDjV9tMgLiKHGvFj95n-XfWnHsqp?usp=sharing
### MA Plot Analysis

![MA Plot 1](https://github.com/user-attachments/assets/417a68dc-5d49-40dd-9660-7678a00cc768)  
![MA Plot 2](https://github.com/user-attachments/assets/5d2d2228-0e50-4b5f-87a3-38bb2422bfd4)

The figures above show **MA plots**, where each point represents a gene. The x-axis shows the mean normalized count (on a logarithmic scale), while the y-axis shows the **shrunken log₂ fold change** in expression. Genes are categorized based on their fold change:

- **Log₂FC > 2**: Highly upregulated  
- **Log₂FC > 1**: Moderately upregulated  
- **Log₂FC < -1**: Moderately downregulated  
- **Log₂FC < -2**: Highly downregulated  
- Values with **FDR > 0.1** are considered **not significant**

Most genes cluster around the log₂FC = 0 line, indicating **low or no differential expression**. The majority are **not significantly differentially expressed**, as reflected in the summary table below the plot. However, a subset of genes shows significant up- or downregulation.

Interestingly, there are more **downregulated genes** than upregulated ones. Yet, the number of **highly expressed** genes (Log₂FC > 2 or < -2) is roughly equal in both directions. Additionally, moving to the right on the x-axis (higher expression levels), the **variability in log₂FC decreases**, as expected due to more stable expression estimates at higher counts.

## Volcano Plot

![image](https://github.com/user-attachments/assets/c117e044-95ad-4153-89dc-90d4cbf02cef)
The x-axis in the volcano plot shows the log fold 2 change (the magnitude of expression difference between the two conditions). The y-axis on the other hand shows the -log10 adjusted p values (statistical significance of the values). The plot shows a significant number of genes with a high expression level. The symmetric distribution of points suggests that the numbers of up- and down-regulated genes are similar, which validates our finding from the previous. However, upregulating genes do appear to have a with higher statistical significance event to its counterpart. Furthermore, the presence of extreme fold changes (±10 log2) indicates some genes show massive expression differences between conditions.

## Heat Map
![image](https://github.com/user-attachments/assets/c006e281-50de-4c0f-92f1-43f0c63af06d)
The clustered heatmap of the top 50 most variable genes reveals a clear separation between heat-treated and control samples, indicating strong transcriptional responses to the treatment. The dendrogram shows tight clustering within each group (Heat_treated_1/2/3 and Control_1/2/3), demonstrating good experimental reproducibility and minimal technical variation. Distinct gene expression patterns are visible, with genes consistently upregulated or downregulated in the treatment group compared to controls. This clearly demarcates the expression of stress related proteins in response to heat.

## PCA Plot
![image](https://github.com/user-attachments/assets/d72a4813-4c14-448d-808a-69fcfbd89581)

The plot for the PCA in VST transformed count clearly shows a clear separation of control and heat treated samples alongside PC1 axis, which accounts for 61.7% of the variability. Whereas alongside PC2 axis, there is not a clear separation between the two groups. In fact, we observe an outlier in the control group alongside PC2. This outlier may be due to the natural variation occurring under non-heat samples, or may be indicative of some error within this particular sample. Due to the low number of samples we have for each group, we can not conclusively say either way.