This type of kmer analysis is based on the number of times different k-mers occur in a set of sequencing reads. But in order to accurately estimate features based off of the kmer counts, we need pretty good coverage. Exactly how good is pretty good depends on both the specific sample characteristics and the sequencing technology. For example, a higher sequencing error rate means we need higher coverage to compensate. Higher ploidy also requires higher coverage to distinguish the many different peaks. 

As a general rule, about 15x coverage of the haploid genome is sufficient. 



### Mercurialis

The second example is _Mercurialis_, a nice plant from the spurge family with the monoploid genome size expected to be around 600Mbp. When the genome was [originally published](https://academic.oup.com/genetics/article/214/4/1121/5930543), it contained the default GenomeScope run as follow

![mecurialis_linear_plot](https://user-images.githubusercontent.com/8181573/218790297-b3f72fb1-c7f6-4f0a-b3e8-8fb5a314a3de.png)


<details> 
  <summary>1. What do you think is wrong with this model? </summary>

What happened here is a different story to the bumblebee - the models struggles to converge, because the error, heterozygous and homozygous peaks are blended.

</details>
 
TODO: add later

### Beetle

Here we have an example from the Darwin Tree of Life database, of the Agriotes lineatus beetle (https://tolqc.cog.sanger.ac.uk/darwin/insects/Agriotes_lineatus/). When we initially look at the kmer spectra it appears we have the recommended 15x coverage. However, the model is clearly not fitted properly and we cannot distinuish any peaks. 

![icAgrLine1 k31_linear_plot](https://user-images.githubusercontent.com/43171649/215805445-ef37e9bd-6a61-444c-893f-71f0b27f9ba8.png)

By examining the transformed plot, where the y-axis is frequency*coverage rather than just frequency, we can see that this sample actually has far less coverage than was initially visible. 

![icAgrLine1 k31_transformed_linear_plot](https://user-images.githubusercontent.com/43171649/215805586-365d5eed-e7a8-40d1-8062-64dab5fae430.png)

The first defined peak occurs at ~7x coverage, which is likely not enough to clearly distinguish the heterozygous and homozygous kmer peaks. 

