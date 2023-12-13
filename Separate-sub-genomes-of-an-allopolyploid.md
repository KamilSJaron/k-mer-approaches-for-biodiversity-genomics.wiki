!! Under construction !!

- This tutorial should contain the steps of: https://github.com/KamilSJaron/oh-know/wiki/2021_Separate-sub-genomes-of-an-allopolyploid
- But not be dependent on an access to specific servers. 
- BONUS: in a consistent format with all the other tutorials
  - separating theory and excercies, potentially adding more subsecitons for nicer navigation
  - "hidden" right answers included in the exercise; So people can self evaluate; 
  - use of consistent emojis to navigate the content


# TEORY
YOUTUBE LINK

# Practical exercise

## Before you start.

What do you need a priori - we need to know homeologs. This can be done with synteny. List the homeologs here.

## 1. First, we organize our working area.
```
# I like to label folders numerically because it's easy to follow, and once you finish a whole set of analyses and come back to it a few months later, you're able to see the order very clearly.
mkdir 00_data 01_separating_genome 02_jellyfish_counts 03_jellyfish_dumps
```

## 2. Second, we download the publicly available _Scalesia atractyloides_ genome published by [Cerca et al 2022](https://www.nature.com/articles/s41467-022-31280-w).

We move in into the folder data, and download the genome.
```
cd 00_data
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/947/069/175/GCA_947069175.1_scalesia_atractyloides_v1/GCA_947069175.1_scalesia_atractyloides_v1_genomic.fna.gz
```

In the interest of having clean and easy-to-read names, let's rename it, and unzip it.

```
mv GCA_947069175.1_scalesia_atractyloides_v1_genomic.fna.gz scalesia.fna.gz
gunzip scalesia.fna.gz* 
```

## 3. Third, we will separate the fasta file.

From a single genome fasta file, we want a file for each of the chromosomes.
If you notice, the fasta has 1,634 sequences (grep -c ">" scalesia.fna), but only 34 chromosomes (grep -c "chr" scalesia.fna). This means that the genome has 34 chromosomes and 1,600 'loose' scaffolds. For our approach, we only want the chromosomes.

NCBI fasta files are 'interleaved' - simply put, the sequence comes in multiple sequences. It's often better to operate with fastas that have a simple and repeated two-line structure (i.e. the first line with the header, starting with ">", and the second with the sequence.
```
awk '{if(NR==1) {print $0} else {if($0 ~ /^>/) {print "\n"$0} else {printf $0}}}' scalesia.fna > scalesia.deinterleaved.fna
```
Now, we obtain a index of the chromosomes, and we modify the names.
```
grep "chr" scalesia.deinterleaved.fna | \
sed "s/.*chr/chr/; s/,.*/_/" > ../01_separating_genome/chromosome.ids.tsv
```

I will also replace the "," by "_" from the headers so we operate with easier characters.
```
sed -i "s/,/_/g" scalesia.deinterleaved.fna
```

Look into the file.
```
head ../01_separating_genome/chromosome.ids.tsv
```
It should look like this:
chr_20_
chr_28_
chr_14_
...

Notice, I added an underscore in the end so it is easier to pull out the chromosomes. If we do: grep "chr1", this will fetch: chr1, chr10, chr11, ... , chr19. By having an underscore in the end, we are able to do: grep "chr1_", without pulling all other data.

Now I will make a while loop, which will work on the genome file (scalesia.deinterleaved.fna), and separate chromosomes into to separate files
```
while read chr; do \
echo "Working on $chr" ; \
grep --no-group-separator -A 1 "$chr" scalesia.deinterleaved.fna > ../01_separating_genome/${chr}.fa; \
done < ../01_separating_genome/chromosome.ids.tsv
```

Take a look at the files we created.
```
ls 01_separating_genome/
```

It should look like this:
chr_10_.fa
chr_11_.fa
chr_12_.fa
...
chr_34_.fa

## 4. Forth, now we do _k-mer_ counting.
Remember that for your own genomes you may want to try different _k-mer_ sizes. I used 13 since there was a lot of divergence in the _Scalesia atractyloides_ subgenomes, and _k-mer_ 25 gave me no results.

For this step we need [Jellyfish](https://github.com/gmarcais/Jellyfish). I used version 2.2.10, but novel versions may be faster.
Here, you may want to play with the parameters. I am using 20 cpus (-t 20), a _k-mer_ size of 13 (-m 13)
Also, notice I used unix to create a new name for the files ("newname"). In essence chr_24_.fa creates chr_24_.jf
The output of jellyfish will be _k-mer_ counts.

```
for i in 01_separating_genome/*fa; do \
echo $i; newname=$(echo ${i#*/} | sed "s/\.fa/.jf/"); \
jellyfish count -m 13 -s 100M -o 02_jellyfish_counts/$newname -t 20 $i; \
done
```

## 5. Fifth, now we do _k-mer_ dumping.

What we are doing now is to retrieve human-readable (also R-readable) data from jellyfish using its "dump" function.
Here, again, you could tweet some of the parameters. I am using a column format (-c), and only _k-mers_ present >100 times. Since the point of subgenome separation is to retrieve transposable elements, we are looking for regions of the genome that have high counts.

```
for i in 02_jellyfish_counts/*jf; do \
echo $i; \
jellyfish dump -c -L 100 $i > 03_jellyfish_dumps/${i#*/}.dumps.larger100.col; \
done
```