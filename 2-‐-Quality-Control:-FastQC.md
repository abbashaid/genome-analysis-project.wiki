#### Quality Control
The illumina short reads were evaluated using Fast QC. Note this was ran for both forward and reverse sequence reads, but as they gave similar results only the quality evaluation of the reverse reads are shown.
##### Per Base Sequence Quality 
![image](https://github.com/user-attachments/assets/67fa9318-cb4f-471c-a4ea-a1b6acb25451)
The Perbase sequence quality was reliable as we can see from the flat high quality plot above where the median phed scores are all above 30th percentile for all bases, which is typical for short reads. There is a drop in median scores and increase in variablility at the 3' end, but that is expected in illumina reads.

##### Per Sequence Quality Score
![image](https://github.com/user-attachments/assets/893f7f11-f563-4fc0-8d81-b6207a541e12)
On the distribution plot of the mean sequence quality (phed scores) we can observe that the most of the values are above 30, which means that the error rate for them is lower than 1 in 1000 on average.

##### Per Base Sequence Content
![image](https://github.com/user-attachments/assets/1a26db00-d726-42d1-a344-eef0acad0d4f)
Here we observe that the per base sequence content are roughly stable mostly parrallel, except for the first 15 bases, which appear to be quite erratic. This early imbalance is not a cause for concern, as it is common, due to primer/adaptor or random hexamer bias. It can be removed using tools like Trimmomatic which we have applied later on it.

##### Per Sequence GC Content
![image](https://github.com/user-attachments/assets/31e088e1-8ee7-4631-ad2f-d893bc674352)
The distribution of the GC content percentage is also a centered smooth normally distributed plot. Indicating the absence of any contamination in the sequence which would have resulted in multiple peaks, and lack of any major GC bias, which would have shifted the peak significantly.

##### Per base N content
![image](https://github.com/user-attachments/assets/afe7e8ec-ccf8-41cc-b3ea-65b0de3cf9b7)
The per base N content shows a flat line at zero, implying the lack of any ambiguous bases in the reads. This shows that the reads of all bases are of adequete quality.

##### Sequence Length Distribution
![image](https://github.com/user-attachments/assets/be04ffaf-ab65-4e5f-bb2f-517b71ddb649)
The distribution of sequence lengths shows that vast majority of all reads are 150–151 bp in length. This is good, as consistency in read length means no unexpected truncation, trimming, or sequencing failure.

#### Adapter Content
![image](https://github.com/user-attachments/assets/8348cbbb-1cc0-4300-a0aa-946458c37b16)
From the flat line at 0 in the adapter content plot, we can safetly say that the there are no detectable adapter contaminations in the reads.

### Corrections using Trimmomatic
Slight corrections after evaluating the quality were made using trimmomatic in pair end mode, to maintain pair relationship in the illumina reads. The first 15 bases of the illumina reads, which had sequence content imbalance were promptly removed. Moreover a minimum length filter was applied to remove the odd sequences that were shorter than 139 base pairs to ensure read length consistency and preventing short, potentially low-quality reads from contaminating downstream analysis.