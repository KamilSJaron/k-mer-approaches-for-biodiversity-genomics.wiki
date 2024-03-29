This type of kmer analysis is based on the number of times different k-mers occur in a set of sequencing reads. But in order to accurately estimate features based off of the kmer counts, we need pretty good coverage. Exactly how good is pretty good depends on both the specific sample characteristics and the sequencing technology. For example, a higher sequencing error rate means we need higher coverage to compensate. Higher ploidy also requires higher coverage to distinguish the many different peaks. 

As a general rule, about 15x coverage of the haploid genome is sufficient. 

### Mercurialis

The second example is _Mercurialis_, a nice plant from the spurge family with the monoploid genome size expected to be around 640Mbp [[Obbard et al. 2006](http://www.jstor.org/stable/20443250)]. When the genome was originally published[[Veltsos et al. 2019](https://academic.oup.com/genetics/article/214/4/1121/5930543)], it contained the default GenomeScope run as follow

![mecurialis_linear_plot](https://user-images.githubusercontent.com/8181573/218790297-b3f72fb1-c7f6-4f0a-b3e8-8fb5a314a3de.png)


<details> 
  <summary>1. What do you think is wrong with this model? </summary>

What happened here is that the model struggled to converge, because the error, heterozygous and homozygous peaks are blended. If you see a model fit to this-looking k-mer spectra, you should keep in mind it there might be a convergence problem and the best guide is the genome size - which in this particular case is 1/2 of the expectation.

</details>
 
Now that we see GenomeScope probably missed the heterozygosity peak, we would like to help the model to converge. That we can do by specifying a prior for 1n coverage (GenomeScope calls this parameter lambda).

<details> 
  <summary>2. Download the <a href="https://drive.google.com/file/d/1OI_-3MocrVHghAFH5vPXduZZitaWcgii/view?usp=share_link">mecurialis 31-mer spectra</a> and fit there genomescope model with an appropriate coverage prior.</summary>

The coverage prior is specified by parameter `-l`. So the genomescope run will be...

```
genomescope.R -i fastq_countsM1_31.histo -o mecurialis_genomescope_l9 -l 9
```

![linear_plot](https://user-images.githubusercontent.com/8181573/218971052-1d3f71dc-052f-49f9-9840-5fcdbba47fb8.png)

</details>

So, first, this model is a lot closer to the expected genome size, I do think we are getting close. But there is one issue here. By default, GenomeScope discards the several low-coverage bins for the purpose of better convergence. That however makes sometimes estimates problematic in cases when those coverages contain lots of true genomic k-mers, like in this case.

To overwrite GenomeScope behavior and get this model to estimate the hetrozygosity from the low coverages too, we need to add `--num_rounds 1` flag. 

<details> 
  <summary>3. Fit the model so it includes low coverages too. </summary>

```
genomescope.R -i fastq_countsM1_31.histo -o mecurialis_genomescope_l9_r1/ -l9 --num_rounds 1
```

![linear_plot](https://user-images.githubusercontent.com/8181573/218974346-7a204d53-fd3c-4ce7-8062-d3aecdfd0637.png)

</details>

Finally, this looks like a model I can get onboard with. As a matter of fact, this (kind of) model was published as a [correction of the original analysis](https://academic.oup.com/genetics/article/214/4/1121/5930543
). For the record, the analysis back then used a bit different flags because back then the software was still under development.
 
### Beetle

Here we have an example from the Darwin Tree of Life database, of the [Agriotes lineatus beetle](https://tolqc.cog.sanger.ac.uk/darwin/insects/Agriotes_lineatus/). When we initially look at the kmer spectra it appears we have the recommended 15x coverage. However, the model is clearly not fitted properly and we cannot distinuish any peaks. 

![icAgrLine1 k31_linear_plot](https://user-images.githubusercontent.com/43171649/215805445-ef37e9bd-6a61-444c-893f-71f0b27f9ba8.png)

By examining the transformed plot, where the y-axis is frequency*coverage rather than just frequency, we can see that this sample actually has far less coverage than was initially visible. 

![icAgrLine1 k31_transformed_linear_plot](https://user-images.githubusercontent.com/43171649/215805586-365d5eed-e7a8-40d1-8062-64dab5fae430.png)

The first defined peak occurs at ~7x coverage, which is likely not enough to clearly distinguish the heterozygous and homozygous kmer peaks. 


### What's next
Let's look into other examples, next a very homozygous diploid genome.

👆 Go back to [[Table of Content|home#table-of-content]].

👉 ⚒ Adjust the model for a highly homozygous (diploid) genome [here](https://github.com/KamilSJaron/oh-know/wiki/very-homozygous-diploid).

👉 📖 Read about [[Characterization of polyploid genomes using k mer spectra analysis]].