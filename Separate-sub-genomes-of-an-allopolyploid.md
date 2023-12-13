!! Under construction !!

- This tutorial should contain the steps of: https://github.com/KamilSJaron/oh-know/wiki/2021_Separate-sub-genomes-of-an-allopolyploid
- But not be dependent on an access to specific servers. 
- BONUS: in a consistent format with all the other tutorials
  - separating theory and excercies, potentially adding more subsecitons for nicer navigation
  - "hidden" right answers included in the exercise; So people can self evaluate; 
  - use of consistent emojis to navigate the content


# TEORY COMING

# A priori - we need to know homeologs. This can be done with synteny. List the homeologs here.

First, we organize our working area.
```
# I like to label folders numerically because it's easy to follow, and once you finish a whole set of analyses and come back to it a few months later, you're able to see the order very clearly.
mkdir 00_data 01_separating_genome 02_jellyfish_counts 03_jellyfish_dumps
```

Second, enter the ./00_data folder and download the publicly available _Scalesia atractyloides_ genome published by [Cerca et al 2022](https://www.nature.com/articles/s41467-022-31280-w).

```
# We move in into the folder
cd 00_data

# We download the genome
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/947/069/175/GCA_947069175.1_scalesia_atractyloides_v1/GCA_947069175.1_scalesia_atractyloides_v1_genomic.fna.gz

# rename it, and unzip it.
mv GCA_947069175.1_scalesia_atractyloides_v1_genomic.fna.gz scalesia.fna.gz
gunzip scalesia.fna.gz

# we move back up.
cd ..
```

Now that we have our data, we are going to separate the fasta file. From a single genome fasta file, we want a file for each of the chromossomes.

If you notice, the fasta has 1,634 sequences (grep -c ">" scalesia.fna), but only 34 chromosomes (grep -c "chr" scalesia.fna). This means that the genome has 34 chromossomes and 1,600 'loose' scaffolds. For our approach we only want the chromosomes.


```
cd 00_data
# NCBI fasta files are 'interleaved' - simply put, the sequence comes in multiple sequences. It's often better to operate with fastas that have a simple and repeated two-line structure (i.e. the first line with the header, starting with ">", and the second with the sequence.
awk '{if(NR==1) {print $0} else {if($0 ~ /^>/) {print "\n"$0} else {printf $0}}}' scalesia.fna > scalesia.deinterleaved.fna

# Now, we obtain a index of the chromosomes, and we modify the names.
grep "chr" scalesia.deinterleaved.fna | sed "s/.*chr/chr/; s/,.*/_/" > ../01_separating_genome/chromosome.ids.tsv

# Look into the file.
head ../01_separating_genome/chromosome.ids.tsv

# It should look like this:
# chr_20_
# chr_28_
# chr_14_
# ...

# Notice, I added an underscore in the end so it is easier to pull out the chromosomes. If we do: grep "chr1", this will fetch: chr1, chr10, chr11, ... , chr19. By having an underscore in the end, we are able to do: grep "chr1_", without pulling all other data.

# Now I will make a while loop, which will work on the genome file (scalesia.deinterleaved.fna), and separate chromosomes into to separate files
while read chr; do echo "Working on $chr" ; grep --no-group-separator -A 1 "$chr" scalesia.deinterleaved.fna > ../01_separating_genome/${chr$}.fa; done < ../01_separating_genome/chromosome.ids.tsv

# Here is the loop dissected
# while read chr; do # This line opens a while loop. This is a slow, but convenient type of loop that will read a file line-by-line. It is reading the file we feed it after the "<". Specifically, ../01_separating_genome/chromosome.ids.tsv
# echo "Working on $chr"; # This line just prints to our screen so we can follow the progress
# grep --no-group-separator -A 1 "$chr" scalesia.deinterleaved.fna > ../01_separating_genome/${chr$}.fa; # This line searches for the variable chr, which was defined in the loop. Then, it saves that line and the line just below (-A 1) into a set of new files.
# done < 01_separating_genome/chromosome.ids.tsv # We close the loop. As explained above, we offer the while look the file to read line-by-line after the <

# we move up, and look at the files we created.
cd ../; ls 01_separating_genome/
# It should look like this:
# chr_10_.fa
# chr_11_.fa
# chr_12_.fa
# ...
# chr_34_.fa
```