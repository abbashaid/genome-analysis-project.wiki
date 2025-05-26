Before annotation, **soft masking** was applied to repetitive sequences using **RepeatMasker**. This step is crucial because many repetitive elements resemble gene sequences. Without masking, these regions might be misidentified as genes during annotation, leading to erroneous gene predictions. **Repeat Masker** was applied through a custom library built for detecting repeats that was made by **Repeat Modeler**

### High Level Summary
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

### Explanation
The 21.78% bases marked show that the genome is relatively compact with low number of repetitions. In the repeats, the LTR content dominates the retroelement content, this is common in many eukaryotes, especially fungi, plants, and some invertebrates. However, over half of the repeat content remain unclassified, this may be due to species specific repeats, degraded elements, or the the custom library used in repeat masker might be incomplete. The low levels of DNA transposons, and only specific superfamilies present, might suggest selective retention or recent silencing/loss.
