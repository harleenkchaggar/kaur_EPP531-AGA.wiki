### 1. Download RNAseq Data from NCBI

* Make a SRR-accession list .txt file
```
ERR706845
SRR1909127
SRR1909126
SRR957672
```

* downloaded the data from NCBI: queried SRA > "Cercis"
* Only 4 RNA-seq SRR ids were available (attached screenshot)
<img width="1213" alt="Screenshot 2024-04-17 at 3 46 02 PM" src="https://github.com/harleenkchaggar/kaur_EPP531-AGA/assets/132469822/417989d9-cfb6-4c30-9f66-d84b22452ffa">

```
spack load sratoolkit

for i in $(cat srr_accessions.txt);
do
    prefetch $i && fasterq-dump $i
done
```

### 2. Merge all the fastq files in their respective pairs and compress them.
```
cat all the *_1.fastq into one and *_2.fastq into another file  >> merged_1.fastq
```
### 3. STAR index the masked genome
Copy/softlink your masked genome to current directory

spack load star

STAR \
        --runMode genomeGenerate \
        --genomeDir Hap1 \
        --genomeSAindexNbases 13 \
        --genomeFastaFiles Redbud_Ragtag_Salsa_Hap2.masked.fasta \
        --runThreadN 3
7. STAR Mapping RNAseq Data
STAR \
        --genomeDir Hap1 \
        --readFilesIn Redbud_rnaseq_1.fastq.gz Redbud_rnaseq_2.fastq.gz \
        --readFilesCommand zcat \
        --outFileNamePrefix Redbud_Hap1-rna_ \
        --outSAMtype BAM SortedByCoordinate \
        --outSAMstrandField intronMotif \
        --limitBAMsortRAM 107374182400 \
        --runThreadN 10 \
>& star_hap1.out