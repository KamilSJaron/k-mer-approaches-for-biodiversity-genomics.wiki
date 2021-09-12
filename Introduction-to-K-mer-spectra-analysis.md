
Most of the genomes sequenced are pandora boxes - completely undescribed genomes. While cytological techniques and flow-cytometry are the best way to generate some general insights about the genome and its structure, they are hard to scale, and unfortunately require additional expertise.

K-mer spectra analysis is an alternative way to infer basic genomic properties directly from sequencing data. It provides us with an elegant way to estimate heterozygosity, genome size and repetitive fractions prior genome assembly. Furthermore, kmer spectra analysis can be also used as a reliable QC of sequencing libraries.

In this module we will first understand the logic behind decomposing reads into kmers and explore the basic properties of the kmer spectra on a variety of genomes.

## 1. Generating k-mer spectra

There are plenty of k-mer counters out there. You can pick your favourite to get your histograms (check the list of k-mer counters in [other k-mer resources](other k-mer resources#K-mer counters) wikipage)... Here we will use [KMC](https://github.com/refresh-bio/KMC), a very well established k-mer counter that is both very fast and quite versatile.

**KMC**

When working with KMC, we need to create for each read set a k-mer database, that can look for example like this

```
ls *.fastq.gz > FILES
# kmer 21, 16 threads, 64G of memory, counting kmer coverages between 1 and 100000x
kmc -k21 -t16 -m64 -ci1 -cs100000 @FILES <data_base_name> <directory_to_write_temporary_files>
```

The important parts are that the `k` is already specified (`-k`), as well as the range of k-mer coverages that are calculated (`-ci` and `-cs`). If the input file name starts with `@` (like `@FILES` in the example), it means that KMC will read a text file `FILES` where it expect to find a list of read files that will be used for the construction of the database. Finally, KMC generates quite a few temporary files, therefore on clusters we recommend to specity `<directory_to_write_temporary_files>` directory on a local disk (in our cluster environment you can specify `$SCRATCH`, which is a directory that is created for each job).

Then we can query the database for various things, such as a k-mer histogram. That would be

```
kmc_tools transform <data_base_name> histogram <name_of_my_histogram_k21.hist> -cx100000
```

Now, let's try to generate the histogram for a range of `k` values for a `Sacharomyces` dataset we already have.


### commands here

**Plotting various k**

Use your favourite plotting method to look at how the spectrum changes with different K.

## 2. Fitting the first k-mer model

There are a bunch of programs to fit [Genomescope 2.0](https://github.com/tbenavi1/genomescope2.0)  [paper](https://www.nature.com/articles/s41467-020-14998-3)

```
conda activate /cluster/projects/nn9458k/oh_know/.conda/kmer_tools
```

## Genomescope is your friend
Basic understanding

## 3. Heterozygosity

Sensitivity to error rates (assumptions of )
hybrids

## 4. Genome Size

How is the estimate made
Genome size estimates for superrepetitive genomes
Firebelly toad
