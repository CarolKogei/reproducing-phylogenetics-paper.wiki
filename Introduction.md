# Reproducing a paper on Phylogenetics and Phenotypic Analysis of _Salmonella enterica Sarovar Weltevreden_.

### Background
This paper involves a detailed study of the _S. Weltevreden_, a bacteria that has been seen to cause  diarheal and invasive diseases to humans specifically in the tropical regions. Furthermore, to understand its genetic diversity, genomics and virulence potential in model systems: a whole genome sequencing was and Bioinformatics analysis was done to determine the structure of the said bacteria.
In summary, the study concludes that there are two phylogenetics clusters, one majorly concentrated in South East Asia and the other one evenly distributed internationally.

### Reproducing a paper 
Reproducibility is explained as a process of conducting analysis with similar methods to get same results. In science, reproducing a paper is a rigorous process of following the written methodology by using the same data and tools to achieve similar conclusions. It is a heavily encouraged practice because;
* It is an evidence of accuracy
* It improves data integrity
* It actualizes new observations or perspective to the study

In addition, scientist are advised to always strive for reproducible research.

## Scope of the Study
The expected time frame is 14 days in which we expect to;

**DNA Sequencing and Assembly**
* Download data from ncbi
* Convert SRA into FastQ for both Illumina and PacBio sequences
* Create a reference Genome
  * Assemble the PacBio reads using Flye to produce a consensus Fasta which is our reference Genome
* Align Illumina sequence reads with the assembled reference genome using sra toolkit
  * Fix mate pairs
  * Sort 
  * Remove dups
* Perform Variant calling 

**Phylogenetic and Phenotypic Analysis**
