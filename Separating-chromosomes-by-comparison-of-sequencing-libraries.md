Many species show exciting karyotype variations - sex chromosomes differ between sexes, germ-line restricted chromosomes differ between somatic and the germ-line cells, accessory (B) chromosomes differ between different lineages or populations. We can exploit these differences to identify the chromosomes from sequencing reads.

In theory it is enough to look at the heterogametic sex for isolating the chromosmoes - in XY sex-determination species, in males both X and Y have about 1/2 coverage compared to autosomes. However, there are two downsides in using males only - first we would not be able to distingust between X-linked and Y-linked sequences and second, we might mistake sex chromosome duplications for signatures of autosomal linkage. These issues can be avoided if both libraries of sexes are compared instead, which is the most widely used approach in practice.

Here, we will show how sequencing libraries can be compared, how we can identify k-mers belonging to individual chromosomes or subgenomes, and finally how to find these k-mer in a genome assembly.

As practics we will analyse an exciting dataset - sex chromosomes in tse-tse fly. We have sequencing reads for 8 tse-tse fly samples located at `/cluster/projects/nn9458k/oh_know/teachers/kamil/data/tse-tse/Glossina_*_R[1,2].fastq.gz`. Each sample (12 - 19) has two files - with forward (R1) and reverse (R2) reads. We have 8 samples in total, so let's form 8 groups, and each group will analyse two of the samples. Your group number is the number of breakout group you got rolled into. Remember this number, it will be your group for the rest of your practicals.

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

## 1. Plotting 1d and 2d k-mer spectra

First, every library should be subjected to k-mer spectra analysis - it's a very efficient way how to keep sane (more in TODO LINK). In this case we would also like to find out what are sexes of the samples sequenced, which is often apparent from the k-mer spectra as seen on the following example.

![springtail_kmer_spectra](https://user-images.githubusercontent.com/8181573/132956804-1bd3dabe-2c0c-4511-b164-18d86a117ad6.png)

Here we are looking at the k-mer spectra of male and female globular springtail. In this species males have two chromosomes haploid (X) and 4 chromosomes diploid (autosomes), which is the reason why the 1n peak is so large. Females have all the chromosomes diploid and the small 1n lump is really the heterozygsity.

Note that the genome size and heterozygsity estimates are erased in the male model because they are completelly meanlinless as the basic assumpation of the same ploidy of all chromosomes is violated.

**plotting 1d k-mer spectra**

For `sample1` assigned to your group create k-mer spectra and a k-mer dump (will be needed later). You [already know how to build a KMC database and extract the histogram](https://github.com/KamilSJaron/oh-know/wiki/Introduction-to-K-mer-spectra-analysis#1-generating-k-mer-spectra), you can extract the k-mer dump from the same database. You also need to specify `-ci` and `-cm` parameters that denote are minimal and maximal coverages of k-mers extracted in the dump.

```
kmc_tools transform <kmcdb> -ci<min_cov> -cx<max_cov> dump -s <output_name.dump>
```

What do you think by looking at the kmer spectra, do you have a male or female? One of your group should post the k-mer spectra to #session-2-separating-chromosomes on slack.

**2d k-mer spectra**

2d k-mer spectra is in principle the same thing as k-mer spectra. But instead of counting the k-mer coverage of a k-mer in one reads set, we calculate it in both sets of sequencing reads. Then the plot won't be a histogram, but a 2d density plot, where two axis are coverages in respective libraries and the intensity of colour indicate the frequency of k-mers for every combination of coverages.

This plot can be made using [KAT](https://github.com/TGAC/KAT), which is a very handy tool for manipulating k-mers and we will use it several times over this workshop. Comparing of two libraries done by `comp` module.

```
kat comp -n -t 16 -o <output_prefix> '<sample_1_reads_F.fastq.gz> <sample_1_reads_R.fastq.gz>' '<sample_2_reads_F.fastq.gz> <sample_2_reads_R.fastq.gz>'
```

this command generates a `.mx` file (a 2d equvalent of `.hist`), but also a `.png` plot with the visualized histogram. If you would like to replot the 2d histogram you can use following function (without a need to recalculate the `.mx` file)

```
kat plot density <matrix_file>
```

Here is an example of two globular springtails shown above

![2d_kmer_histogram_spring](https://user-images.githubusercontent.com/8181573/132956940-74deeafb-53ab-4744-8bb0-9e6280f06ac7.png)

We can clearly see
  - k-mers that are 1n in males and 2n in females (X-linked)
  - k-mers that are 2n in both males and females (A-linked)
  - k-mers that are clearly errors
  - k-mers that are specific to the two individuals (reflecting genetic diversity of the species)

Now, gene generate 2d k-mer spectra for `sample1` and `sample2` of assigned to your group.

Can you tell which k-mer are which? What do you think, do tse-tse flies have Y chromosomes?

**rescue**

If you get lost, you can run the script

```
sbatch TODO <part_to_sample_1> <part_to_sample_2> <output_pattern>
```

which will generate both 1d k-mer spectra and 2d k-mer spectra as well as the dump.
