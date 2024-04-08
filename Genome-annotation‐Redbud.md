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
```
/pickett_shared/software/RepeatModeler-2.0.3/RepeatModeler -pa 3 -engine ncbi -database Redbud 2>&1 | tee 00_Redbud_repeatmodeler.log
```
* Note: - pa 3 is running parallel jobs, so if it is 3 here, it is always multiplied by 4; so here I am using 3x4=12 cores