### This wiki has commands for running Blastp to compare Arabidopsis genome with Zebrafish genome.
###  Add output/results to this wiki
1. Making a database for blast and running Blast for comparing TAIR10_chr_all.fas (Arabidopsis) with zebrafish.1.protein.faa
```
diamond makedb --in ebrafish.1.protein.faa -d zebrafish.1.protein.faa
```
## To run Diamond:

```
diamond blastp -d zebrafish.1.protein.faa -q ../commandline_lab/Data/mgProteome.fasta -o mgproteome-vs-zebrafish-diamond.txt
```

Note: Arabidopsis files has trailing spaces throughout because when ran diamond it gave the following error:
```
Error: Error reading input stream at line 167563: Invalid character ( ) in sequence
```
Solution: 
[Found this issue here](https://github.com/bbuchfink/diamond/issues/179);
[Another similar issue:](https://github.com/bbuchfink/diamond/issues/333)
```
I tested out by making a copy of the Araport file and edited it  to keep only a few sequences and deleted everything after the chromosome name (i.e.,  | Symbols: NAC001, NTL10, ANAC001 | NAC domain containing protein 1 | chr1:3760-5630 FORWARD LENGTH=429) and looks like it worked.
```