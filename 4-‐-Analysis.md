## Repeat Masking

Before annotation, **soft masking** was applied to repetitive sequences using **RepeatMasker**. This step is crucial because many repetitive elements resemble gene sequences. Without masking, these regions might be misidentified as genes during annotation, leading to erroneous gene predictions. **Repeat Masker** was applied through a custom library built for detecting repeats that was made by **Repeat Modeler**

The following shows the high level summary of repeat masker

````
==================================================
file name: out_polished_assembly.fasta
sequences:            48
total length:   16992090 bp  (16992090 bp excl N/X-runs)
GC level:         41.93 %
bases masked:    3700630 bp ( 21.78 %)
==================================================
               number of      length   percentage
               elements*    occupied  of sequence
--------------------------------------------------
Retroelements         1156      1411860 bp    8.31 %
   SINEs:                0            0 bp    0.00 %
   Penelope:             0            0 bp    0.00 %
   LINEs:              217       123343 bp    0.73 %
    CRE/SLACS            0            0 bp    0.00 %
     L2/CR1/Rex          0            0 bp    0.00 %
     R1/LOA/Jockey       0            0 bp    0.00 %
     R2/R4/NeSL          9         4535 bp    0.03 %
     RTE/Bov-B           0            0 bp    0.00 %
     L1/CIN4           208       118808 bp    0.70 %
   LTR elements:       939      1288517 bp    7.58 %
     BEL/Pao             0            0 bp    0.00 %
     Ty1/Copia         131       136823 bp    0.81 %
     Gypsy/DIRS1       487       839792 bp    4.94 %
       Retroviral       43        99228 bp    0.58 %

DNA transposons        464       370702 bp    2.18 %
   hobo-Activator       49        26708 bp    0.16 %
   Tc1-IS630-Pogo       64        36610 bp    0.22 %
   En-Spm                0            0 bp    0.00 %
   MULE-MuDR             0            0 bp    0.00 %
   PiggyBac              0            0 bp    0.00 %
   Tourist/Harbinger     0            0 bp    0.00 %
   Other (Mirage,        0            0 bp    0.00 %
    P-element, Transib)

Rolling-circles          0            0 bp    0.00 %

Unclassified:         5574      1760486 bp   10.36 %

Total interspersed repeats:     3543048 bp   20.85 %


Small RNA:               0            0 bp    0.00 %

Satellites:              0            0 bp    0.00 %
Simple repeats:       2636       124507 bp    0.73 %
Low complexity:        599        33075 bp    0.19 %
==================================================
````

### Plots of analysis through summary:
![image](https://github.com/user-attachments/assets/fbd1e507-06b0-4bec-be23-2aef446ef3cf)
![image](https://github.com/user-attachments/assets/78a5f18b-ddbf-4745-80b1-22b45ad58570)

The 21.78% bases marked show that the genome is relatively compact with low number of repetitions. In the repeats, the LTR content dominates the retroelement content, this is common in many eukaryotes, especially fungi, plants, and some invertebrates. However, over half of the repeat content remain unclassified, this may be due to species specific repeats, degraded elements, or the the custom library used in repeat masker might be incomplete. The low levels of DNA transposons, and only specific superfamilies present, might suggest selective retention or recent silencing/loss.

## Structural and Functional Annotation

RNA sequencing data from **three heat-treated samples** and **three control samples** were mapped to the genome using `hitstat2`. Structural annotation was then performed using `BRAKER2`, while **functional annotation** was carried out with `eggNOG-mapper`.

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

