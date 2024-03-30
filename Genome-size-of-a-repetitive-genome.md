### Crayfish example

_Procambarus virginalis_., the marbled crayfish is an asexual triploid with a supererepetitive genome. This is the reason why if fit the model to truncated k-mer spectrum, the estimated genome size is more than 1GB below the expected genome size. The monoploid size is known to be somewhere between 3 - 3.5 Gbp.

Let's try fitting a genome model to this crayfish dataset:

```bash
mkdir -p 01_crayfish

# Let's start with a default genomescope run using 17mers
genomescope.R -i data_for_genomescope/crayfish/P_virginalis_trimmed_turnicated_SRR5115143,SRR5115144,SRR5115145,SRR5115146,SRR5115147,SRR5115148_k17.hist -p 3 -k 17 -o 01_crayfish/ -n P_virginalis_trimmed_turnicated

```

We get the following plot: 

![default crayfish plot](https://kamilsjaron.github.io/peculiar-genomic-observations//assets/2020-01-22-crayfish/Pvir1_turnicated_linear_plot.png)

As we can see here, the model shows very high heteoryzogosity and a VERY small genome size, which we know is much higher. The genome assembly had the correct genome size, therefore we suspected that problem must be introduced somewhere on our side. As the genome size estimated only as a sum of all the genomic kmers divided by ploidy and haploid genome coverage, there are only two possible problems. Either the haploid coverage or the sum are wrong. While the coverage was in agreement with report in the genome assembly, the sum of kmer coverages was smaller than expected. Then we realized that the kmer counter we used (jellyfish) stops counting when it reaches coverage 10000, as kmers with this and higher are unlikely real genomic kmer, but rather adapters or contaminants. However, that applies only for small compact genomes, the crayfish repetitiveness might be, and it is, much higher. 

Let's set a prior on the coverage to one third of previous fit 16x (quite often the real 1ns are 1/2 for diploid / tetraploid species and 1/3 for triploid species)
```
genomescope.R -i data_for_genomescope/crayfish/P_virginalis_trimmed_turnicated_SRR5115143,SRR5115144,SRR5115145,SRR5115146,SRR5115147,SRR5115148_k17.hist -p 3 -k 17 -l 17 -o 01_crayfish/ -n P_virginalis_trimmed_turnicated_l17
```

![P_virginalis_trimmed_turnicated_l17_transformed_linear_plot](https://github.com/KamilSJaron/oh-know/assets/28604909/bbab8609-e07c-445d-a1bb-e3a773121dd3)

The genome size is still just 2.2G, which is a LOT less than what we would expect, let's see how counting all the kmers will help:

This would be the same model, but fit to a histogram that contains 200000 more rows with high all the supererepetitive kmers (coverage >10000x):

```bash
genomescope.R -i data_for_genomescope/crayfish/P_virginalis_trimmed_SRR5115143,SRR5115144,SRR5115145,SRR5115146,SRR5115147,SRR5115148_k17.hist -p 3 -k 17 -l 17 -o 01_crayfish/ -n P_virginalis_trimmed
```
![P_virginalis_trimmed_transformed_linear_plot](https://github.com/KamilSJaron/oh-know/assets/28604909/1ffcbb22-d776-4462-9ca9-3c4ac19348c8)


See the difference in the genome size estimation? this is because now the model is including all those high-coverage kmers from the highly repetitive regions. 

For comparison, you can also check, how much trimming the reads helped to clarify the kmer spectra by fitting the model to the raw kmer spectra

```bash
genomescope.R -i data_for_genomescope/crayfish/P_virginalis_raw_SRR5115143,SRR5115144,SRR5115145,SRR5115146,SRR5115147,SRR5115148_k17.hist -p 3 -k 17 -l 18 -o 01_crayfish/ -n P_virginalis_raw
```
![P_virginalis_raw_transformed_linear_plot](https://github.com/KamilSJaron/oh-know/assets/28604909/798b08cd-99a9-436e-94f8-88ee53ac1962)

What differences do you see between the two previous plots? Did you notice the "clean" reads have a narrower error peak? this allows better separation between "error" k-mers and true ones, and therefore give a better model fit.

Finally, we also provide a histogram of the diploid sister species _P. fallax_. This sequencing library is unfortunately with very low coverage and therefore the model does not converge on the right monoploid coverage without setting a prior. One truly hidden developer's trick for genomes with poor coverage is to add parameter `--num_rounds=1` which somehow makes GenomeScope mimic GenomeScope v1, which works better on these low-coverge genomes. Check this [twitter thread](https://twitter.com/t_rhyker/status/1288863398374014979?s=20).

```bash
genomescope.R -i data_for_genomescope/crayfish/P_fallax_SRR5115152_k17_full.hist -p 2 -k 17 -o 01_crayfish/ -n P_fallax --num_rounds=1
```
![P_fallax_linear_plot](https://github.com/KamilSJaron/oh-know/assets/28604909/1f58b231-4bef-4694-ab8e-b37e59dd6060)

The model says the haploid size is 1.75Gbp, which is about half what we expected, let's also fit a model with smaller prior on coverage

```bash
genomescope.R -i data_for_genomescope/crayfish/P_fallax_SRR5115152_k17_full.hist -p 2 -k 17 -l 15 -o 01_crayfish/ -n P_fallax_l15 --num_rounds=1

```
![P_fallax_l15_transformed_linear_plot](https://github.com/KamilSJaron/oh-know/assets/28604909/dd020aa1-6384-4a88-b7f0-e9c92e91e41e)


This is more like it!

_Bonus question:_ It has been suggested the clonal marbled crayfish turned asexual due to autopolyploidization. Do you think it's plausible/parsimonious given the values of heterozygosities you see?

### What's next
Let's go over the last example of things that can mess with your model fit. Next we will play with the ploidy levels. 

👆 Go back to [[Table of Content|home#table-of-content]]

👉 ⚒ Fit some models of unknown ploidy level organisms [here](https://github.com/KamilSJaron/oh-know/wiki/Wrong-ploidy). 

👉 📖 Read about [Characterization of polyploid genomes using k mer spectra analysis](https://github.com/KamilSJaron/oh-know/wiki/Characterization-of-polyploid-genomes-using-k-mer-spectra-analysis)].