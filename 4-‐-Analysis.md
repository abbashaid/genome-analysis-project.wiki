## Structural and Functional Annotation

RNA sequencing data from **three heat-treated samples** and **three control samples** were mapped to the genome using `hitstat2`. Structural annotation was then performed using `BRAKER2`, while **functional annotation** was carried out with `eggNOG-mapper`.

Through **AGAT** we were able to get metrics for the gene annotations as follows

´´´´
--------------------------------------------------------------------------------

------------------------------------- mrna -------------------------------------
Number of gene                               238
Number of mrna                               238
Number of cds                                238
Number of exon                               1550
Number of start_codon                        229
Number of stop_codon                         229
Number of exon in cds                        1550
Number of intron in cds                      1312
Number of intron in exon                     1312
Number gene overlapping                      0
Number of single exon gene                   9
Number of single exon mrna                   9
mean mrnas per gene                          1.0
mean cdss per mrna                           1.0
mean exons per mrna                          6.5
mean start_codons per mrna                   1.0
mean stop_codons per mrna                    1.0
mean exons per cds                           6.5
mean introns in cdss per mrna                5.5
mean introns in exons per mrna               5.5
Total gene length (bp)                       670881
Total mrna length (bp)                       670881
Total cds length (bp)                        332811
Total exon length (bp)                       332811
Total start_codon length (bp)                687
Total stop_codon length (bp)                 687
Total intron length per cds (bp)             338070
Total intron length per exon (bp)            338070
mean gene length (bp)                        2818
mean mrna length (bp)                        2818
mean cds length (bp)                         1398
mean exon length (bp)                        214
mean start_codon length (bp)                 3
mean stop_codon length (bp)                  3
mean cds piece length (bp)                   214
mean intron in cds length (bp)               257
mean intron in exon length (bp)              257
Longest gene (bp)                            13753
Longest mrna (bp)                            13753
Longest cds (bp)                             6771
Longest exon (bp)                            3036
Longest start_codon (bp)                     3
Longest stop_codon (bp)                      3
Longest cds piece (bp)                       3036
Longest intron into cds part (bp)            2328
Longest intron into exon part (bp)           2328
Shortest gene (bp)                           174
Shortest mrna (bp)                           174
Shortest cds piece (bp)                      4
Shortest intron into cds part (bp)           78
Shortest intron into exon part (bp)          78

---------------------------------- transcript ----------------------------------
Number of gene                               2950
Number of transcript                         3195
Number of cds                                3195
Number of exon                               17276
Number of intron                             14081
Number of start_codon                        3187
Number of stop_codon                         3188
Number of exon in cds                        17276
Number of intron in cds                      14081
Number of intron in exon                     14081
Number of intron in intron                   11577
Number gene overlapping                      49
Number of single exon gene                   657
Number of single exon transcript             691
mean transcripts per gene                    1.1
mean cdss per transcript                     1.0
mean exons per transcript                    5.4
mean introns per transcript                  4.4
mean start_codons per transcript             1.0
mean stop_codons per transcript              1.0
mean exons per cds                           5.4
mean introns in cdss per transcript          4.4
mean introns in exons per transcript         4.4
mean introns in introns per transcript       3.6
Total gene length (bp)                       7720826
Total transcript length (bp)                 8634955
Total cds length (bp)                        3567164
Total exon length (bp)                       3567164
Total intron length (bp)                     5067791
Total start_codon length (bp)                9561
Total stop_codon length (bp)                 9564
Total intron length per cds (bp)             5067791
Total intron length per exon (bp)            5067791
Total intron length per intron (bp)          1944480
mean gene length (bp)                        2617
mean transcript length (bp)                  2702
mean cds length (bp)                         1116
mean exon length (bp)                        206
mean intron length (bp)                      359
mean start_codon length (bp)                 3
mean stop_codon length (bp)                  3
mean cds piece length (bp)                   206
mean intron in cds length (bp)               359
mean intron in exon length (bp)              359
mean intron in intron length (bp)            167
Longest gene (bp)                            46305
Longest transcript (bp)                      46305
Longest cds (bp)                             11142
Longest exon (bp)                            5046
Longest intron (bp)                          15321
Longest start_codon (bp)                     3
Longest stop_codon (bp)                      3
Longest cds piece (bp)                       5046
Longest intron into cds part (bp)            15321
Longest intron into exon part (bp)           15321
Longest intron into intron part (bp)         3633
Shortest gene (bp)                           166
Shortest transcript (bp)                     166
Shortest cds piece (bp)                      3
Shortest intron into cds part (bp)           41
Shortest intron into exon part (bp)          41
Shortest intron into intron part (bp)        4

transcript have isoforms! Here are the statistics without isoforms shortest isoforms excluded):

Number of gene                               2950
Number of transcript                         2950
Number of cds                                2950
Number of exon                               15299
Number of intron                             12349
Number of start_codon                        2942
Number of stop_codon                         2943
Number of exon in cds                        15299
Number of intron in cds                      12349
Number of intron in exon                     12349
Number of intron in intron                   10059
Number gene overlapping                      47
Number of single exon gene                   660
Number of single exon transcript             660
mean transcripts per gene                    1.0
mean cdss per transcript                     1.0
mean exons per transcript                    5.2
mean introns per transcript                  4.2
mean start_codons per transcript             1.0
mean stop_codons per transcript              1.0
mean exons per cds                           5.2
mean introns in cdss per transcript          4.2
mean introns in exons per transcript         4.2
mean introns in introns per transcript       3.4
Total gene length (bp)                       7720826
Total transcript length (bp)                 7711530
Total cds length (bp)                        3229097
Total exon length (bp)                       3229097
Total intron length (bp)                     4482433
Total start_codon length (bp)                8826
Total stop_codon length (bp)                 8829
Total intron length per cds (bp)             4482433
Total intron length per exon (bp)            4482433
Total intron length per intron (bp)          1716411
mean gene length (bp)                        2617
mean transcript length (bp)                  2614
mean cds length (bp)                         1094
mean exon length (bp)                        211
mean intron length (bp)                      362
mean start_codon length (bp)                 3
mean stop_codon length (bp)                  3
mean cds piece length (bp)                   211
mean intron in cds length (bp)               362
mean intron in exon length (bp)              362
mean intron in intron length (bp)            170
Longest gene (bp)                            46305
Longest transcript (bp)                      46305
Longest cds (bp)                             11142
Longest exon (bp)                            5046
Longest intron (bp)                          15321
Longest start_codon (bp)                     3
Longest stop_codon (bp)                      3
Longest cds piece (bp)                       5046
Longest intron into cds part (bp)            15321
Longest intron into exon part (bp)           15321
Longest intron into intron part (bp)         3633
Shortest gene (bp)                           166
Shortest transcript (bp)                     166
Shortest cds piece (bp)                      3
Shortest intron into cds part (bp)           41
Shortest intron into exon part (bp)          41
Shortest intron into intron part (bp)        4
´´´´

---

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

