## Background
This paper involves a detailed study of the _S. Weltevreden_, a bacteria that has been seen to cause  diarheal and invasive diseases to humans specifically in the tropical regions. Furthermore, to understand its genetic diversity, genomics and virulence potential in model systems: a whole genome sequencing was and Bioinformatics analysis was done to determine the structure of the said bacteria.
In summary, the study concludes that there are two phylogenetics clusters, one majorly concentrated in South East Asia and the other one evenly distributed internationally.

## Reproducing a paper 
Reproducibility is explained as a process of conducting analysis with similar methods to get same results. In science, reproducing a paper is a rigorous process of following the written methodology by using the same data and tools to achieve similar conclusions. It is a heavily encouraged practice because;
* It is an evidence of accuracy
* It improves data integrity
* It actualizes new observations or perspective to the study

In addition, scientist are advised to always strive for reproducible research.

## Scope of the Study
The expected time frame is 7 days in which we expect to;

**DNA Sequencing and Assembly**
* Download data from [NCBI](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=ERP002199&o=acc_s%3Aa)
* Convert SRA into FASTQ for both Illumina and PacBio sequences
* Create a reference Genome
  * Assemble the PacBio reads using Flye to produce a consensus FASTA which is our reference Genome
* Align Illumina sequence reads with the assembled reference genome using samtools
  * Fix mate pairs
  * Sort 
  * Remove dups
* Called SNPs on the aligned samples 

* Phylogenetic and Phenotypic Analysis

