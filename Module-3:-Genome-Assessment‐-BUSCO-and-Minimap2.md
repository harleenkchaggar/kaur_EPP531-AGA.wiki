### making a directory for BUSCO
```
mkdir Busco
cd Busco
```
### Move the fasta file to the current directory
```
mv /pickett_sphinx/projects/EPP531_AGA/hkaur3/busco/Sassafras_V1.0_with_Hi-C_90x_1700_0.4_harleen.hic.hap1.p_ctg.fasta .
```
* In class, we earlier wanted to use "ln -s" to create a soft link of the *hap1* file but singularity does not support symbolic links, so I had to move that file (using the above command) into my working directory. 

### To Check if BUSCO was loaded by singualarity
```
singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco --help
```
### BUSCO was run with the command >> I ran this portion in the lab
```
singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco -i Sassafras_V1.0_with_Hi-
C_90x_1700_0.4_harleen.hic.hap1.p_ctg.fasta -m genome -l embryophyta -c 5 -o busco_results
```
### Busco output
[short_summary.specific.embryophyta_odb10.busco_results.txt](https://github.com/harleenkchaggar/kaur_EPP531-AGA/files/14780050/short_summary.specific.embryophyta_odb10.busco_results.txt)

### in this output, there is a high number of duplication, potential reasons: duplicate assembly, and ploidy


### Remove Mitochondria and Chloroplast genome from the assembly >> Django ran this portion in the lab
```screen -S Chloro
cd /pickett_sphinx/projects/EPP531_AGA/dgrootmy
mkdir MT_CP_removal
cd MT_CP_removal
source ~/.bashrc
spack load minimap2
```

### Map your assembly to Chloroplast Genome
```
minimap2 -t 5 -x asm5 Chloroplast_genome.fasta assembly.fasta > Alignment.paf
```
### Copy the following python scripts to the current directory
```
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Busco/find_scaffolds_by_paf_coverage.py .
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Busco/remove_contigs_by_name.py .
```
### Find the list of mapping scaffolds
```
python3 find_scaffolds_by_paf_coverage.py Alignment.paf Alignment_list.txt
```
### Remove the mapping contigs
```
python remove_contigs_by_name.py Alignment_list.txt assembly.fasta
mv assembly.fasta assembly-CP_filtered.fasta
```
### (HW) Now use the filtered fasta file to remove mitochondria sequence and rerun the BUSCO. >> Alina ran this portion of the lab
* used the filtered file (assembly-CP_filtered.fasta) and find the closest mitochondria sequence