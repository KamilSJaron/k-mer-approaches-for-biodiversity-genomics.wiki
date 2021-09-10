Many species show exciting karyotype variations - sex chromosomes differ between sexes, germ-line restricted chromosomes differ between somatic and the germ-line cells, accessory (B) chromosomes differ between different lineages or populations. We can exploit these differences to identify the chromosomes from sequencing reads.

In theory it is enough to look at the heterogametic sex for isolating the chromosmoes - in XY sex-determination species, in males both X and Y have about 1/2 coverage compared to autosomes. However, there are two downsides in using males only - first we would not be able to distingust between X-linked and Y-linked sequences and second, we might mistake sex chromosome duplications for signatures of autosomal linkage. These issues can be avoided if both libraries of sexes are compared instead, which is the most widely used approach in practice.

Here, we will show how sequencing libraries can be compared, how we can identify k-mers belonging to individual chromosomes or subgenomes, and finally how to find these k-mer in a genome assembly.

## 1. Building and plotting 2d k-mer spectra

Input: two sequencing libraries to be compared
Output: 2d k-mer spectra plot

This is in principle the same thing as k-mer spectra. But instead of counting the k-mer coverage of a k-mer in one reads set, we calculate it in both sets of sequencing reads. Then the plot won't be a histogram, but a 2d density plot, where two axis are coverages in respective libraries and the intensity of colour indicate the frequency of k-mers for every combination of coverages.

This plot can be made using [KAT](https://github.com/TGAC/KAT), which is a very handy tool for manipulating k-mers and we will use it several times over this workshop. Comparing of two libraries done by `comp` module.

```
kat comp -n -t 16 -o <output_prefix> '<sample_1_reads_F.fastq.gz> <sample_1_reads_R.fastq.gz>' '<sample_2_reads_F.fastq.gz> <sample_2_reads_R.fastq.gz>'
```

this command generates a `.mx` file (a 2d equvalent of `.hist`), but also a `.png` plot with the visualized histogram. If you would like to replot the 2d histogram you can use following function (without a need to recalculate the `.mx` file)

```
kat plot density <matrix_file>
```


