## RepeatModeler and RepeatMasker
### Dependencies Needed
```
1. Prerequisites: Perl 5.8.0 or higher, Python 3.
2. Databases: [Dfam](https://dfam.org/home), [Repbase](https://www.girinst.org/repbase/)
3. Softwares: [Tandem Repeat Finder (TRF)](https://github.com/Benson-Genomics-Lab/TRF), [RECON](http://eddylab.org/software/recon/), [RMBlast](https://www.repeatmasker.org/rmblast/), [GenomeTools](https://genometools.org/), [LTR_retriever](https://github.com/oushujun/LTR_retriever), [MAFFT](https://mafft.cbrc.jp/alignment/software/), [CD-HIT](https://sites.google.com/view/cd-hit), [NINJA](https://github.com/TravisWheelerLab/NINJA)
4. Search Engine: We will use BLAST.
5. Core Softwares: [RepeatMasker](https://www.repeatmasker.org/RepeatMasker/), [RepeatModeler](https://www.repeatmasker.org/RepeatModeler/)
```

### Input Data: Redbud Genome
```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Genome_Hap2.fasta .
```
### 1. Building Database
# Load the right Perl
```
spack load /ajwoixl
/pickett_shared/software/RepeatModeler-2.0.3/BuildDatabase -name Redbud -engine ncbi Redbud_Genome_Hap2.fasta
```
### 2. RepeatModeler 
* ran by me. Only one person in the group was supposed to run RepeatModeler (took about 2 days to finish) but the group will analyze the outputs together. 
* Why we have repetitive genomes and how they enter the plant genomes? Genome duplication increases repetitive genes but mostly repeats are Transposable elements (TE). 
```
/pickett_shared/software/RepeatModeler-2.0.3/RepeatModeler -pa 3 -engine ncbi -database Redbud 2>&1 | tee 00_Redbud_repeatmodeler.log
```
* Note: - pa 3 is running parallel jobs, so if it is 3 here, it is always multiplied by 4; so here I am using 3x4=12 cores

### Interpretation of Outputs:
RM output directory: RM_83110.MonApr81530502024
Log file:
[Redbud-rmod.log](https://github.com/harleenkchaggar/kaur_EPP531-AGA/files/14936804/Redbud-rmod.log)

### 3. 3. Merge All the repeat libraries
```
cat /pickett_shared/software/RepeatMasker/Libraries/eudicotyledons-rm.fa /pickett_shared/software/RepeatMasker/Libraries/RMRB.fasta /pickett_sphinx/projects/EPP531_AGA/hkaur3/genome_annotation-redbud/Redbud-families.fa >Redbud_totalRepeatLib.fa
```
```
cat Redbud_totalRepeatLib.fa | grep ">" | wc -l
50923, it was different for all groups but somewhat close.  
```
### 4. RepeatMasker 
- Django ran this portion
#Mask our genome
```
/pickett_shared/software/RepeatMasker/RepeatMasker \
-lib Redbud_totalRepeatLib.fa \
-e rmblast \
-pa 3 \
-nolow \
-xsmall \
-gff \
Redbud_chr_all.fasta \
>& Redbud_1.0.0_RMasker.out
```