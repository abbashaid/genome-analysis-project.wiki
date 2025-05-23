## Repeat Masking

Before annotation, soft masking was applied to repetitive sequences using the tool RepeatMasker. This step is important because many repeats resemble gene sequences. Without masking, these repetitive regions may be mistaken for real genes during annotation, leading to the misannotation of gene structures.

## Structural and Functional Annotation

Structural Annotation was performed using `Braker2`, and Functional annotation was done by using `eggNOGmapper`