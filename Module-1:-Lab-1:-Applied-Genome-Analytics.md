Monday, February 05, 2024

Exercise_1: Introduction to the Terminal

# Course Description 

[Link to class GitHub](https://github.com/Lavadav/EPP531_AGA/wiki/EPP-531-%22Applied-Genome-Analytics%22)


* Downloaded the Fasta files using the link:

– https://drive.google.com/file/d/1hdKcsY2FPshxs19mMpvNB6BSuM-LtNco/view?usp=sharing
– https://drive.google.com/file/d/1aABeXUPSyqpw91kQuxXIsaFwD0-n9eOe/view?usp=sharing
*  Logged on to the Sphinx using my username and password.
```
hkaur3@sphinx.ag.utk.edu
```
* Change to working directory for class:
```
cd /pickett_sphinx/projects/EPP531_AGA/hkaur3
```

* Created a directory in your folder named: Exercise_1
```
mkdir Exercise_1/
```
* Changed into this directory.
``` 
cd Exercise_1/

```
* Transferred the two fasta files from Local to this Directory.
```
scp -r Fasta_*.txt hkaur3@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/hkaur3 

```
▪ Create a nano script to count the number of fasta sequences in the files: script.sh
▪ Ran the script: bash script.sh

Contents of script.sh

```
grep ">" Fasta_*.txt | wc -l

```
**The number of fasta sequences in the fasta files= 15.**