## Class notes
* We will be using the output BAM file obtained from mapping analysis last week as an input for BRAKER3. 
* BRAKER1: only RNA seq data and no protein information; 30-40% RNA prediction. 
* BRAKER2: only protein and no RNA;40%
* BRAKER3: both, and using both it will predict the genes (annotate the genes); 70-80%. 

### Problem with genome annotation
* we will not have a ton of RNA because the sequencing is not very long, and it will not cover the whole gene. For example- RNA seq. is 150 kb (max) and the exon length is at least 300 kb, so that is why, we will not have a ton. 

### BRAKER3 PIPELINE
1. Training your Augustus multiple times (like in case of AI/machine learning). It uses reference database to predict those genes.  
2. GeneMark-ETP Training: anchors from RNA-seq for training. It will include introns, extrons anchored by RNA-seq data. 
3. AUGUSTUS uses RNA-seq for Prediction. RNA assembly not required- do not need to map RNA (?)
4. TSEBRA: looks at genes predicted by both and also not predicted by both. 


### Code to run BRAKER on test dataset provided by Dr. Yadav
```
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Ragtag_Salsa_Hap2.masked.fasta .
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Hap1-rna_Aligned.sortedByCoord.out.bam .
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Viridiplantae.fa .
export BRAKER_SIF=/sphinx_local/images/braker3_latest.sif
export AUGUSTUS_CONFIG_PATH=~/augustus_data
mkdir braker_hap1
singularity exec -B $PWD /sphinx_local/images/braker3_latest.sif braker.pl --genome=Redbud_Ragtag_Salsa_Hap2.masked.fasta \
--bam=Redbud_Hap1-rna_Aligned.sortedByCoord.out.bam \
--prot_seq=Viridiplantae.fa \
--workingdir=braker_hap1 \
--threads 5 \
--useexisting \
--gff3 \
--AUGUSTUS_CONFIG_PATH $AUGUSTUS_CONFIG_PATH \
--species=Ccanadensis
```