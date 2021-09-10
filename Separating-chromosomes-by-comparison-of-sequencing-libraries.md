Many species show exciting karyotype variations - sex chromosomes differ between sexes, germ-line restricted chromosomes differ between somatic and the germ-line cells, accessory (B) chromosomes differ between different lineages or populations. We can exploit these differences to identify the chromosomes from sequencing reads.

In theory it is enough to look at the heterogametic sex for isolating the chromosmoes - in XY sex-determination species, in males both X and Y have about 1/2 coverage compared to autosomes. However, there are two downsides in using males only - first we would not be able to distingust between X-linked and Y-linked sequences and second, we might mistake sex chromosome duplications for signatures of autosomal linkage. These issues can be avoided if both libraries of sexes are compared instead, which is the most widely used approach in practice.

Here, we will show how sequencing libraries can be compared, how we can identify k-mers belonging to individual chromosomes or subgenomes, and finally how to find these k-mer in a genome assembly.

## 1. Building and plotting 2d k-mer spectra

- Input: two sequencing libraries to be compared
- Output: 2d k-mer spectra plot

This is in principle the same thing as k-mer spectra. But instead of counting the k-mer coverage of a k-mer in one reads set, we calculate it in both sets of sequencing reads. Then the plot won't be a histogram, but a 2d density plot, where two axis are coverages in respective libraries and the intensity of colour indicate the frequency of k-mers for every combination of coverages.

Here we have classical 1d k-mer spectra

TODO

This is a species with two chromosomes haploid chromosomes in males (X), which is the reason why the 1n peak is so large.

This plot can be made using [KAT](https://github.com/TGAC/KAT), which is a very handy tool for manipulating k-mers and we will use it several times over this workshop. Comparing of two libraries done by `comp` module.

```
kat comp -n -t 16 -o <output_prefix> '<sample_1_reads_F.fastq.gz> <sample_1_reads_R.fastq.gz>' '<sample_2_reads_F.fastq.gz> <sample_2_reads_R.fastq.gz>'
```

this command generates a `.mx` file (a 2d equvalent of `.hist`), but also a `.png` plot with the visualized histogram. If you would like to replot the 2d histogram you can use following function (without a need to recalculate the `.mx` file)

```
kat plot density <matrix_file>
```

Here is an example of two globular springtails shown above

TODO

We can clearly see
  - k-mers that are 1n in males and 2n in females (X-linked)
  - k-mers that are 2n in both males and females (A-linked)
  - k-mers that are clearly errors
  - k-mers that are specific to the two individuals (reflecting genetic diversity of the specie4s)

Now, let's do something exciting. We have sequencing reads for 4 males and 4 females of tse-tse flies located at `/cluster/projects/nn9458k/oh_know/teachers/kamil/data/tse-tse/Glossina_*_R[1,2].fastq.gz`. Each sample (12 - 19) has two files - with forward (R1) and reverse (R2) reads.

Great, now let's form 8 teams (numbered by breakout rooms). For `sample1` assigned to your group create k-mer spectra. What do you think, do you have a male or female? Now, gene generate 2d k-mer spectra for `sample1` and `sample2` of assigned to your group.

```
group sample1        sample2
1.    Glossina_12   Glossina_14
2.    Glossina_13   Glossina_15
3.    Glossina_14   Glossina_13
4.    Glossina_15   Glossina_12
5.    Glossina_16   Glossina_18
8.    Glossina_17   Glossina_19
7.    Glossina_18   Glossina_17
6.    Glossina_19   Glossina_16
```

If you get lost, you can run the script

```
sbatch TODO <part_to_sample_1> <part_to_sample_2> <output_pattern>
```

Can you tell which k-mer are which? What do you think, do tse-tse flies have Y chromosomes?



