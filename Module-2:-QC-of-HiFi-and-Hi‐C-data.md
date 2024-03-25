# Goal: QC of HiFi and Hi-C data

## Made a new directory (1_data) to run this portion of the lab here: /pickett_sphinx/projects/EPP531_AGA/hkaur3/1_data
```
cd /pickett_sphinx/projects/EPP531_AGA/hkaur3/
mkdir 1_data/
cd 1_data/
```

## Symbolically link data to 1_data/
### HiFi Data
```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/m84109_240206_204137_s2.hifi_reads.bc2017.bam .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/m84109_240206_204137_s2.hifi_reads.bc2017.bam.pbi .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/gbru.m84109_240206_204137_s2.hifi_reads.bc2017.bam.md5 .
```
### Hi-C Data
```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R1.fastq.gz .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R2.fastq.gz .
```

## Sassafras Genome Assembly Pipeline
### Step 1: QC of Hifi Data
Edited the bash script by putting the following in my bash script:
```
nano ~/.bashrc
```
```
export PATH=$PATH:/pickett_shared/software/apptainer_unprivileged/bin/
```
### Apply the change:

```
source ~/.bashrc
```

### Test Longqc

```
apptainer exec -B $PWD /sphinx_local/images/longqc_latest.sif* longQC.py --version
```
### Output on the terminal
```
INFO:    Detected Singularity user configuration directory
/root/LongQC/longQC.py:21: DeprecationWarning: 
Pyarrow will become a required dependency of pandas in the next major release of pandas (pandas 3.0),
(to allow more performant data types, such as the Arrow string type, and better interoperability with other libraries)
but was not found to be installed on your system.
If this would cause problems for you,
please provide us feedback at https://github.com/pandas-dev/pandas/issues/54466
        
  import pandas as pd
LongQC 1.2.1

```
### Note: this is not an error. 

### Run LongQC

```
apptainer exec -B $PWD -B /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/ 
/sphinx_local/images/longqc_latest.sif* longQC.py sampleqc -x pb-hifi -p 4 -o longqc_out/ m84109_240206_204137_s2.hifi_reads.bc2017.bam
```
## [LongQc Results]
 
[longqc_outputs.pdf](https://github.com/harleenkchaggar/kaur_EPP531-AGA/files/14410158/longqc_outputs.pdf)
[LongQC_summary_report.pdf](https://github.com/harleenkchaggar/kaur_EPP531-AGA/files/14410200/LongQC_summary_report.pdf)



### Step 2: Convert BAM to Fastq
```
samtools bam2fq m84109_240206_204137_s2.hifi_reads.bc2017.bam > sassafras_samtools_HiFI_reads.fq
```

### HiFi Fastq Data
```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/sassafras_samtools_HiFI_reads.fq .
```

### Step 3: QC of Hi-C Data
To Load FastQC: 
```
spack load fastqc
```
### Ran FastQC on Hi-C Files: 
```
fastqc *fastq.gz -o Hi-C_fastqc
```
## FastQC results:

[R1_fastqc_report.html]
[salbidum01_1334141_S3HiC_R1_fastqc.pdf](https://github.com/harleenkchaggar/kaur_EPP531-AGA/files/14410103/salbidum01_1334141_S3HiC_R1_fastqc.pdf)


[R2_fastqc_report.html]
[salbidum01_1334141_S3HiC_R2_fastqc.pdf](https://github.com/harleenkchaggar/kaur_EPP531-AGA/files/14410102/salbidum01_1334141_S3HiC_R2_fastqc.pdf)





### Step 4: Genome Assembly with Hifi Data (No Hi-C)
```
/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_no_Hi-C \
-t 3 \
--hg-size 800m \
sassafras_samtools_HiFI_reads.fq
```

### Step 5: Genome Assembly with Hifi + Hi-C Data
```
/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_with_Hi-C \
-t 3 \
--hg-size 800m \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz \
sassafras_samtools_HiFI_reads.fq
```

## HiFiasm assembly
* The chromosome number of Sassafras: 2n=48

### 1. Convert Hifiasm output to FASTA file
# convert gfa to fasta - primary haplotype
```
awk '/^S/{print ">"$2;print $3}' \
Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.gfa\
> Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.fasta
```
# convert gfa to fasta - alternative haplotype
```
awk '/^S/{print ">"$2;print $3}' \
Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.gfa\
> Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.fasta
```
### 2. Generate stats for the Hifiasm assembly
/sphinx_local/software/bbmap/stats.sh -Xmx10g \
in=Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.fasta \
> Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.stats.txt

/sphinx_local/software/bbmap/stats.sh -Xmx10g \
in=Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.fasta \
> Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.stats.txt
* Notes on Bbmap stats
N/L50: The length of the shortest contig for which longer and equal length contigs cover at least 50 % of the assembly (L50 gives number of contigs).
N/L90: The length of the shortest contig for which longer and equal length contigs cover at least 90 % of the assembly (L90 gives number of contigs).
* [Hifiasm Initial Stats](https://docs.google.com/spreadsheets/d/1eug3d-GsCbq81uj2KoCKubx7hlf4R3ck/edit?usp=sharing&ouid=107066011727784164153&rtpof=true&sd=true)
### 3. Hifi and Hi-C Data
* Symbolically linking Hi-C Data (R1 and R2 reads) into the current directory:
```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R1.fastq.gz .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R2.fastq.gz .
```
* Symbolically linking 103x Hifi Data:
```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/sassafras_samtools_HiFI_reads.fq .
```