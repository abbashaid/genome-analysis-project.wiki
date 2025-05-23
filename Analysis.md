## Repeat Masking

Before annotation, soft masking was applied to repetitive sequences using the tool RepeatMasker. This step is important because many repeats resemble gene sequences. Without masking, these repetitive regions may be mistaken for real genes during annotation, leading to the misannotation of gene structures.

## Structural and Functional Annotation

RNA was mapped onto the genome for three heat treated samples and three control samples using ´hitstat2´. Then structural Annotation was performed using `Braker2`, and functional annotation was done by using `eggNOGmapper`

## Differential Expression

After obtaining the annotations, the number of genes expressed for each sample were counted through ´featureCounts´. This was then analysed via `pydeseq2´ a python wrapper for `DESeq2` (Note: this was done because I was facing some library issues with R on my computer). The results are as follows mentioned below.

![image](https://github.com/user-attachments/assets/417a68dc-5d49-40dd-9660-7678a00cc768)
![image](https://github.com/user-attachments/assets/5d2d2228-0e50-4b5f-87a3-38bb2422bfd4)

The figure is a MA plot where each gene is plotted as per the mean normalised count on a logarithmic scale and shrunken log 2 fold change. The genes are classified and colored in differential expression categories by the level of Log2 Fold change, where higher than 1 value is considered upregulated and higher than 2 is considered highly upregulated and vice versa for down regulation towards negative values, while the rest of the values are deemed as a low fold change. Also any value with an FDR greater than 0.1 is considered not significant.

From the plot we observe that most of the values are clustered around the log2FC=0 line, indicating no or low differential expression. Also the majority of the genes are not significant as seen in the table count below the figure. However, there are a subset of genes that are highly expressed in both as upregulation and downregulation. From the table count we can see that there are more downregulation genes than upregulation genes, but there is the same of highly expressed genes for both up and down regulation. Moreover, moving to the right on the x-axis (higher expression), we find the variability in log2FC to generally decrease, which is expected due to more stable estimates at higher counts. 
