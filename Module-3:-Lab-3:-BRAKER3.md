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

## BRAKER codes ran in class
### Input files for BRAKER3
* I copied Dr. Yadav's files because he ran STAR on our RNA-seq data (outputs here: /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri)
```
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Ragtag_Salsa_Hap2.masked.fasta .
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Hap1-rna_Aligned.sortedByCoord.out.bam .
```
* Download the [orthoDB](https://academic.oup.com/nar/article/51/D1/D445/6814468) protein database for plants.
```
wget https://bioinf.uni-greifswald.de/bioinf/partitioned_odb11/Viridiplantae.fa.gz

#gunzip
gunzip Viridiplantae.fa.gz
```
### Set the path for BRAKER and AUGUSTUS config files
```
export BRAKER_SIF=/sphinx_local/images/braker3_latest.sif
export AUGUSTUS_CONFIG_PATH=/home/lyadav/miniconda3/envs/busco/config
echo $AUGUSTUS_CONFIG_PATH
```
### Set path for AUGUSTUS config file in singularity interactive shell
```
singularity shell -B $PWD $BRAKER_SIF
export AUGUSTUS_CONFIG_PATH=/home/lyadav/miniconda3/envs/busco/config
echo $AUGUSTUS_CONFIG_PATH
```
#Exit the interactive shell
```
Ctrl + D
```
* Make a new directory within the current working directory (braker)
```
mkdir braker_hap1
```
### Script for running BBRAKER
```
singularity exec -B $PWD /sphinx_local/images/braker3_latest.sif braker.pl --genome=Redbud_Ragtag_Salsa_Hap2.masked.fasta \
--bam=Redbud_Hap1-rna_Aligned.sortedByCoord.out.bam \
--prot_seq=Viridiplantae.fa \
--workingdir=braker_hap1 \
--threads 20 \
--useexisting \
--gff3 \
--AUGUSTUS_CONFIG_PATH $AUGUSTUS_CONFIG_PATH \
--species=Ccanadensis
```
* Check the stats on gff3 file
```
cat braker.gff3 | awk '{a[$3]++}END{for(k in a){print k,a[k]}}'
```
* Output for the stats on gff3 file
```
mRNA 25370
exon 125188
CDS 125188
intron 99818
gene 21715
start_codon 25354
stop_codon 25364
```
### homework for next week: BUSCO (https://busco.ezlab.org/) (Lab 4?) on protein fasta sequence >> I ran this. 
input file: braker.aa
```
singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco -i braker.aa -m proteins -l embryophyta -c 5 -o busco_results
```
* Result:
<img width="808" alt="Screenshot 2024-04-29 at 3 08 35 PM" src="https://github.com/harleenkchaggar/kaur_EPP531-AGA/assets/132469822/3b728b68-d06e-44ce-ab41-3b92d0b05ed0">
* interpretation of results; C=92.8%, it was close to other groups. All the groups used the -l embryophyta. I also changed flag -m (--mode) to proteins, because the last time we ran BUSCO, we used a nucleotide genome file.   

### EnTap
* The Eukaryotic Non-Model Transcriptome Annotation Pipeline ([EnTAP](https://onlinelibrary.wiley.com/doi/full/10.1111/1755-0998.13106)) is designed to improve the accuracy, speed, and flexibility of functional gene annotation for de novo assembled transcriptomes in non-model eukaryotes. [EnTAP Documentation](https://entap.readthedocs.io/en/v0.8.1-beta/introduction.html)

* Note: We are renaming the BRAKER protein file just to it's easier to recognize it in the future
mv braker.aa Ccanadensis_protein_hap1.fasta (this name was provided by Dr. Yadav; but can be re-named as per needs). 

* Softlink the protein file to EnTAP directory
```
ln -s path_to/Ccanadensis_protein_hap1.fasta .
```
* Load the required dependencies
```
spack load diamond
spack load rsem
spack load interproscan
spack load transdecoder
```
### Run EnTAP
```
/sphinx_local/software/EnTAP-1.0.0/bin/EnTAP \
--runP \
-i Ccanadensis_protein_hap1.fasta \
--ini /sphinx_local/software/EnTAP-1.0.0/entap_config_Oct2023.ini \
-d /sphinx_local/software/EnTAP-1.0.0/bin/uniprot_sprot.dmnd \
-t 5
```
