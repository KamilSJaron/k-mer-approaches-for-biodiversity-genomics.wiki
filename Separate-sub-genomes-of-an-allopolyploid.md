!! Under construction !!

- This tutorial should contain the steps of: https://github.com/KamilSJaron/oh-know/wiki/2021_Separate-sub-genomes-of-an-allopolyploid
- But not be dependent on an access to specific servers. 
- BONUS: in a consistent format with all the other tutorials
  - separating theory and excercies, potentially adding more subsecitons for nicer navigation
  - "hidden" right answers included in the exercise; So people can self evaluate; 
  - use of consistent emojis to navigate the content


# TEORY COMING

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
```