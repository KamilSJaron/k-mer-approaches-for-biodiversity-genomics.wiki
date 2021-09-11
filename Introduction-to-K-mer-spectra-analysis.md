
Most of the genomes sequenced are pandora boxes - completely undescribed genomes. While cytological techniques and flow-cytometry are the best way to generate some general insights about the genome and its structure, they are hard to scale, and unfortunately require additional expertise. 

K-mer spectra analysis is an alternative way to infer basic genomic properties directly from sequencing data. It provides us with an elegant way to estimate heterozygosity, genome size and repetitive fractions prior genome assembly. Furthermore, kmer spectra analysis can be also used as a reliable QC of sequencing libraries.

In this module we will first understand the logic behind decomposing reads into kmers and explore the basic properties of the kmer spectra on a variety of genomes.

## 1. Generating k-mer spectra

There are plenty of k-mer counters out there. You can pick your favourite to get your histograms: Jellyfish, KMC, KAT, kmergenie...
For our example data, we are going to use two different ones: KMC and Jellyfish.

**KMC**

```
mkdir tmp
ls *.fastq.gz > FILES
# kmer 21, 16 threads, 64G of memory, counting kmer coverages between 1 and 100000x
kmc -k21 -t16 -m64 -ci1 -cs100000 @FILES <data_base_name> <directory_to_write_temporary_files>
kmc_tools transform <data_base_name> histogram <name_of_my_histogram_k21.hist> -cx100000
```


### commands here

## Plotting various k

Use your favourite plotting method to look at how the spectrum changes with different K. 

## 2. Fitting the first k-mer model

## Genomescope is your friend
Basic understanding

## 3. Heterozygosity

Sensitivity to error rates (assumptions of )
hybrids

## 4. Genome Size

How is the estimate made
Genome size estimates for superrepetitive genomes
Firebelly toad
