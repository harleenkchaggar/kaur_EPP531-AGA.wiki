# This wiki has commands for running Blast to compare Arabidopsis genome with Zebrafish.

1. Making a database for blast and running Blast for comparing TAIR10_chr_all.fas (Arabidopsis) with zebrafish.1.protein.faa
```
blastp -query TAIR10_chr_all.fas -db zebrafish.1.protein.faa -out arabidopsis-vs-zebrafish_results.txt
```
## To run Diamond:

```
spack find Diamond
```

```
spack load diamond
```