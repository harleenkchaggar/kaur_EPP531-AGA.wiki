# This wiki has commands for running Blast to compare Arabidopsis genome with Zebrafish.
###  Add output/results to this wiki
1. Making a database for blast and running Blast for comparing TAIR10_chr_all.fas (Arabidopsis) with zebrafish.1.protein.faa
```
diamond makedb --in zebrafish.fasta -d zebrafish
```
## To run Diamond:
```
spack find Diamond
```
```
spack load diamond
```

```
diamond blastp -d zebra -q Araport*.fasta -o results.tsv
```

